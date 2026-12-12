---
title: "一个逗号就能绕过 MCP 只读模式：工具服务器的三层信任边界"
date: 2026-12-11 09:30:00
updated: 2026-12-11 09:30:00
permalink: daily/mcp-readonly-trust-boundary/
categories:
  - 技术动态
tags:
  - MCP
  - Agent
  - AI 安全
  - 沙箱
description: "MCP 服务器常把「只读模式」当成安全边界，但正则与工具标签挡不住解析差异和越权；本文从一条逗号绕过只读的公告出发，讲清入参、授权与进程网络三层边界该怎么划。"
---

2026 年公开的 GHSA-5648-rgj9-v224 值得每个自建 MCP 服务器的人读一遍：@zereight/mcp-gitlab 把「只读模式、项目白名单、传输鉴权」当作三道安全控制，但它的写操作检测是一条正则——GraphQL 忽略逗号，于是一段以逗号开头的 `,mutation{...}` 被判成只读查询，写操作照常执行（CVSS 8.1，2.1.30 修复）。随后，Jupyter MCP Server 又展示了另一种缺口：/mcp 端点认真校验了令牌，同样能改变状态的 /api/connect 与 /api/stop 却完全没设防（CVE-2026-77318，1.0.3 修复）。两起公告指向同一个问题：只读是工具层的声明，真正的权限在解析器、凭据和进程里。本文拆开这三层边界。

<!-- more -->

## 问题/矛盾：只读挡的是误操作，不是越权

MCP 服务器通常是一个持有长期凭据的进程，把数据库、代码仓库或集群包装成工具暴露给模型。模型生成的参数可能被网页、工单、CI 日志里的间接注入影响，调用方应视为不可信。但多数实现把安全压在三个「看起来像边界」的地方：

- **工具注册表的只读标签**：把 `execute_graphql` 放进 readOnlyTools 列表，界面上标一个只读徽章。
- **文本级检查**：用正则或字符串包含判断「这是不是写操作」。
- **传输开关**：配了 token 就认为鉴权完成，没配就当作本地可信。

这三样都在「声明」层面，实际执行用的却是另一套语义：发请求的客户端、解析 GraphQL 的库、持有权限的令牌。声明与执行只要有一处不一致，控制就失效。GHSA 里的 F1 正是如此：检测器先去掉注释和字符串，再用 `(?:^|[};]\s*)(mutation|subscription)\b` 匹配；而 GraphQL 规范里逗号是忽略符号，`,mutation{...}` 对解析器是合法写操作，对正则却不是。更糟的是，`execute_graphql` 的处理器没有调用项目范围检查，白名单也被一并绕过——一条逗号同时打穿两道控制。

只读还有一个更根本的问题：读本身就能造成泄露。同一公告的 F5 把 CI 日志原样交给模型，日志里的指令可以反过来驱动 Agent；CVE-2026-61560 则是 SSE 模式无鉴权加 `file_path` 未净化，攻击者读 `/proc/self/environ` 就拿到 `GITLAB_PERSONAL_ACCESS_TOKEN`。只读限制了「改」，但没限制「看」和「带出去」。

这不是 AI 特有的新漏洞。2026 年 8 月 25 日到 9 月 15 日，NVD 收录了 23 条 MCP 生态漏洞，其中 9 月 15 日单日 17 条、6 条 critical，最高 CVSS 10.0（MySQL MCP Server 以 SSE 绑定 0.0.0.0 且无鉴权）。这些几乎都能在 Web 安全的老清单里找到对应项。变化在于暴露面：过去藏在运维脚本和内网接口里的逻辑，被包成「随时可调用」的服务，默认值一改，老账集中到期。

## 技术解析：三层边界

### 第一层：语法边界，用解析器而不是正则

先看被绕过的检测逻辑（简化后）：

```python
import re

def is_write_operation(query: str) -> bool:
    stripped = strip_comments_and_strings(query)
    return re.search(r'(?:^|[};]\s*)(mutation|subscription)\b', stripped) is not None
```

它在「文本」上判断，执行端却在「语法树」上执行。两者对逗号、注释、块字符串、别名、片段的理解不同，攻击者只需找到一个两边解释不一致的输入。修复方式不是把正则写得更复杂，而是让判定和执行共用同一个解析器：

```python
from graphql import parse
from graphql.language import OperationType

def assert_read_only(document: str) -> None:
    ast = parse(document)
    for definition in ast.definitions:
        operation = getattr(definition, "operation", None)
        if operation is not None and operation != OperationType.QUERY:
            raise PermissionError("only query operations are allowed")
```

解析失败或未知操作类型直接拒绝，只放行 query。若要限制「能查哪些项目」，不要从 GraphQL 参数里提取 project 字段——交给下一层的凭据与白名单。

这条原则可以迁移到所有「检查输入」的场景：校验器看到的输入，必须就是执行器使用的输入。CVE-2026-58485 是同一错误的网络版：先校验 hostname 字符串，随后操作系统又解析一次 DNS，公网域名解析到回环地址就绕过了；CVE-2026-57441 则是路径版：在大小写不敏感的文件系统上，`.GIT` 实际指向 `.git`，却通过了只比对小写名的过滤器。正则、字符串前缀、一次解析，都是「近似」。

### 第二层：授权边界，让只读落在凭据上

只读标签是给模型看的提示，不是给内核看的权限。真正的授权位置在「请求携带什么凭据」：如果 MCP 进程拿着一把 api scope 的 PAT，那么所有工具共享同一份权限，任何一个参数注入都能用到这把钥匙的全部能力。

可行的做法是把权限拆到凭据和进程上，而不是拆在工具描述里：

- 读服务只拿 read_api scope 的令牌，写服务拿独立令牌，两者不同进程、不同端口；
- 项目白名单在 HTTP 客户端这一层强制，所有工具共用同一个出口，避免某个处理器漏调检查；
- 高风险写操作要求二次审批，审批绑定规范化后的参数哈希，参数一变即失效。

```python
class ScopedGitLabClient:
    def __init__(self, http, token: str, allowed_projects: set[str]):
        self.http, self.token, self.allowed = http, token, allowed_projects

    def request(self, method: str, path: str, **kwargs):
        if method not in ("GET", "HEAD"):
            raise PermissionError("read-only credential")
        project = project_of(path)
        if project not in self.allowed:
            raise PermissionError(f"project not allowed: {project}")
        return self.http.request(
            method, path, headers={"PRIVATE-TOKEN": self.token}, **kwargs
        )
```

注意 read_api 仍能读该用户可见的所有项目，白名单必须在代码里而不是约定里；令牌被 SSRF 带走时，scope 决定损失上限。

Jupyter 的案例补上了另一半：**保护一个端点不等于保护一个服务**。CVE-2026-77318 中，/mcp 校验 MCP_TOKEN，/api/connect 却可以无认证替换 runtime_url 与 document_url，让服务器把 Jupyter 流量发往攻击者控制的后端；CVE-2026-77359（CVSS 9.3）则是 /mcp 有 Host/Origin 校验，管理路由没有，恶意网页用 DNS 重绑定就能打到本机端口。修复不能靠「再补一条 if」，而要让所有路由默认经过同一个中间件，并从路由表自动生成鉴权覆盖清单。

### 第三层：进程与网络边界，让 OS 兜底

前两层都在应用代码里，仍可能被下一个解析差异绕过。最后一道边界应该由进程和网络给出：

- 默认只绑 127.0.0.1；远程部署用 Streamable HTTP，并按 [MCP 规范](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports) 校验 Origin（规范把这一条写成 MUST，因为 DNS 重绑定让浏览器成为打本机端口的跳板）；
- 非 root 运行、只读根文件系统、禁用 docker socket 与云元数据地址、出站走白名单；
- 每个 MCP 服务独立凭据、最小 scope、定期轮换；
- 读工具也有资源边界：能读 `/proc/self/environ`、CI 日志、任意目录的工具，只读只是把泄露面包装成功能。

一个最小的 Host/Origin 校验中间件长这样：

```python
from starlette.responses import JSONResponse

ALLOWED_HOSTS = {"127.0.0.1:3002", "localhost:3002"}
ALLOWED_ORIGINS = {"http://127.0.0.1:3002"}

async def origin_guard(request, call_next):
    host = request.headers.get("host", "")
    origin = request.headers.get("origin")
    if host not in ALLOWED_HOSTS:
        return JSONResponse({"error": "bad host"}, status_code=403)
    if origin is not None and origin not in ALLOWED_ORIGINS:
        return JSONResponse({"error": "bad origin"}, status_code=403)
    return await call_next(request)
```

它不替代鉴权，只负责把「浏览器里的恶意页面」挡在门外。

## 实践：把边界写进上线门禁

把上面三层落成六个可勾选项，缺一项就不要上线：

1. **路由清单**：启动时打印实际注册的全部路由，逐条确认经过鉴权；管理路由与 MCP 路由共用中间件，不靠手工维护白名单。
2. **传输与绑定**：默认 loopback；远程用 Streamable HTTP 加显式鉴权；旧 SSE 实现要么下线，要么强制 token 与 Origin 校验。MySQL MCP 的 10.0 分漏洞，起因就是 SSE 加 0.0.0.0 加无鉴权。
3. **凭据**：读服务与写服务分离，各自最小 scope；启动时断言「只读工具只能拿到只读凭据」，写成测试而不是注释。
4. **入参**：路径先 realpath，再按路径段比对并折叠大小写；URL 先解析、再做 IP pinning、禁止跟随重定向；host、proxy、insecure 不暴露给模型。
5. **资源上限**：SSE 缓冲、会话数、超时都要有上限。GHSA 的 F4 用长度和字符集检查冒充令牌校验，1000 个垃圾 initialize 就能占满会话槽。
6. **可观测**：记录工具名、参数哈希、凭据 scope 与决策结果；只读凭据上出现非 GET 请求时应当告警，而不是留在日志里。

## 对比与权衡：三种只读怎么选

| 做法 | 挡误操作 | 挡注入/越权 | 挡解析差异 | 主要代价 |
| --- | --- | --- | --- | --- |
| 工具注册表标只读 | 是 | 否 | 否 | 几乎零成本，但只是提示 |
| 网关按语法/方法过滤 | 部分 | 部分 | 取决于是否用同一解析器 | 要理解每种协议的语义，容易漏 |
| 只读凭据 + 白名单 + 沙箱 | 是 | 是（限制影响面） | 是（不依赖文本判定） | 要拆进程、拆凭据、做权限治理 |

三者不是替代关系，但承重墙在第三行。工具标签和网关过滤能降低误操作概率、给模型更清晰的工具面，却不能作为唯一控制；真正决定「注入成功后能造成多大破坏」的，是令牌能碰到什么、进程能读到什么、网络能连到哪里。拆读写服务的成本是真实的，小团队至少应做到：读服务用 read_api 令牌、独立进程、默认 loopback，写操作走人工确认。

## 小结

- 只读模式是工具层的声明，权限在解析器、凭据、进程和网络里；声明不能替代授权。
- 所有基于文本的安全判定都要先问：它和真正执行的解析器是不是同一个？逗号、大小写、重定向、二次 DNS 解析，都是同一种失败。
- 保护一个端点不等于保护一个服务；管理路由、SSE 默认值、loopback 绑定都要算进攻击面。
- 给 MCP 服务器独立且最小 scope 的凭据，读写分离；高风险写操作绑定参数审批。
- 把「默认安全」做成上线门禁：路由、绑定、鉴权、Origin/Host、入参、凭据六项逐条打勾。