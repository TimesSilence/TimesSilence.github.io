---
title: "CPU 利用率之外：用 PSI 压力指标判断任务到底在等什么"
date: 2026-12-05 09:30:00
updated: 2026-12-05 09:30:00
permalink: daily/psi-cpu-pressure-diagnosis/
categories:
  - 技术动态
tags:
  - 高性能
  - 可观测
  - 性能优化
  - Kubernetes
description: "用三个可复现实验拆解 PSI 的 some/full 语义、kubelet 暴露路径与判读方法，区分资源忙和任务在等，并给出争抢与节流两条排障路径。"
---

同一块两核 CPU 被跑满，`kubectl top` 都显示 2001m，但一个场景几乎不排队，另一个场景 99% 的时间都有任务在等 CPU。利用率回答的是「忙不忙」，PSI（Pressure Stall Information）回答的是「等不等」。本文拆开 PSI 的 some/full 语义与 kubelet 的暴露路径，用三个可复现实验说明它如何在利用率失真时指出真正的瓶颈。

<!-- more -->

## 问题/矛盾：利用率是一个掩盖等待的平均数

线上排查性能问题，第一眼通常是 CPU 利用率、load average、`kubectl top`。这些指标有一个共同缺陷：它们描述资源被占用了多少，却不描述任务为了拿到资源等了多久。

构造一个极端对照：一台两核机器跑两个死循环，两个核都 100% 忙，但没有任何任务排队；同样的两核跑六个死循环，利用率仍然是 100%，可三分之二的任务永远在等。两个场景在监控图上几乎一样，用户体验却完全不同。

更隐蔽的是 CPU 限额。容器设了 `limits.cpu: 500m`，节点还有大量空闲核，`kubectl top` 会显示利用率很低，但容器里的线程在调度周期内用完 quota 后会被强制挂起，直到下一个周期。从容器内部看，这不是「资源充足」，而是持续被 throttle。

于是需要第三个视角：等待。Linux 的 PSI 把「任务因为资源不可用而停住」的时间直接记账，Kubernetes 从 v1.36 起把它的指标转为稳定（[Kubernetes 官方博客公布的实验](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/)）。理解 PSI 的关键不是背指标名，而是分清「资源忙」和「任务等」是两种不同的病。

## 技术解析：PSI 如何给等待记账

PSI 在内核里跟踪三类资源：CPU、内存、IO。对每类资源，它输出两行：

- `some`：至少有一个任务因为该资源而停住的时间占比；
- `full`：所有可运行任务都停住的时间占比。对 CPU 而言，系统级 `full` 恒为 0——只要还有任务能跑，CPU 就不算「全员停顿」；但在 cgroup 视图里，一个受限组的 `full` 可以非零。

每个数值附带 `avg10`、`avg60`、`avg300` 三个滑动平均（百分比），以及一个累计的 `total`（微秒）。`avg10` 反应快，适合观察当前状态；`total` 适合算区间比例，做告警。

数据可以从三层拿到：

```bash
#宿主机全局
cat /proc/pressure/cpu

#cgroup v2 层级，每个 pod / 容器一个目录
cat /sys/fs/cgroup/kubepods.slice/.../cpu.pressure

#kubelet Summary API：节点与 Pod 的 CPU 使用量和 PSI 放在一起
kubectl get --raw "/api/v1/nodes/<node>/proxy/stats/summary" \
  | jq '{cores: (.node.cpu.usageNanoCores / 1e9), psi: .node.cpu.psi}'
```

如果已经在用 Prometheus，kubelet 的 `/metrics/cadvisor` 暴露了同一信号：`container_pressure_cpu_waiting_seconds_total`。它按容器维度累计等待 CPU 的秒数，`rate()` 之后就是每秒的等待占比，等价于 `some`。

官方博客用三个实验把「利用率骗人」演示得很干净。实验在 kind 集群里把 worker 节点限制到两个 CPU：

| 场景 | 节点 CPU 使用 | CPU PSI `some.avg10` | 说明 |
| --- | --- | --- | --- |
| A：1 个 Pod，2 个死循环 | 2001m | 0.33% | 两个核刚好够用，几乎不排队 |
| B：3 个 Pod，6 个死循环 | 2001m | 99.63% | 同样满载，但绝大多数时间有人在等 |
| C：1 个 Pod，2 个死循环，limit 500m | 517m | 75.23% | 节点空了四分之三，容器被自己的限额卡住 |

三个数字值得逐条读：

1. A 与 B 的利用率完全相同，压力却从 0.33% 跳到 99.63%。利用率只能证明「核没闲着」，PSI 才能证明「活干不完」。
2. B 里每个 Pod 的 `kubectl top` 只有 616m 到 708m，低于 A 中单 Pod 的 1991m。数字变小不是需求变小，而是六个循环在分两个核；这段等待在利用率里完全不可见，Pod 级 PSI 却分别是 69%、99.73%、99.79%。
3. C 是最容易误判的一类：节点只用了 12% 的 CPU，压力却有 75%。原因是 500m 的 quota 把两个循环限制住了，容器在 CFS 周期里被反复节流，实验里累计 1905 个被节流的周期。此时加机器没用，改 limit 才有用。

还有一个观察口径的坑：实验里 `kubectl top nodes` 一直显示 `CPU(%) 50%`，因为节点容量按宿主机四核计算，而实际可用只有两核。利用率的分母错了，百分比就没有解释力，这也是 PSI 这种以绝对时间记账的指标更抗口径变化的原因。

## 实践：把 PSI 接进排障流程

复现这套实验只需要一台 Linux 主机（cgroup v2、内核开启 PSI）和 kind。关键步骤是先确认环境，再把 worker 钉到两个 CPU 上：

```bash
stat -fc %T /sys/fs/cgroup        # 期望输出 cgroup2fs
cat /proc/pressure/cpu            # 期望能看到 some / full 两行

kind create cluster --name psi-demo --image kindest/node:v1.36.1 \
  --config kind-config.yaml
docker update --cpuset-cpus="0,1" psi-demo-control-plane
docker update --cpuset-cpus="2,3" psi-demo-worker
```

工作负载就是 busybox 死循环，用 `WORKERS` 控制并发数：先单副本跑两个循环，再扩到三副本共六个循环，最后给单副本加 500m limit。每次变更后等一分钟让滑动平均稳定，再连续采样 12 次取均值：

```bash
for i in $(seq 12); do
  kubectl get --raw /api/v1/nodes/psi-demo-worker/proxy/stats/summary \
    | jq '.node.cpu.psi.some.avg10'
  sleep 10
done | jq -s 'add / length'
```

在真实集群里，更实用的是两条 PromQL：一条看「等」，一条看「被掐」。

```promql
#每个容器的 CPU 等待占比，约等于 some，持续偏高值得追查
rate(container_pressure_cpu_waiting_seconds_total{container!=""}[5m])

#CFS 节流比例：被节流的周期 / 总周期
rate(container_cpu_cfs_throttled_periods_total[5m])
  / rate(container_cpu_cfs_periods_total[5m])
```

把两者和节点利用率放在同一张图上，排障路径就清晰了：

| 现象 | 最可能的病因 | 下一步 |
| --- | --- | --- |
| 利用率高，PSI 低 | 资源确实在用，任务不排队 | 通常不是瓶颈，别急着扩容 |
| 利用率高，PSI 也高 | 节点上可运行任务多于 CPU | 看同节点其他负载、requests 与调度分布 |
| 利用率低，Pod 级 PSI 高 | 容器被自己的 limit 掐住 | 查节流比例，评估放宽 limit |
| 利用率低，PSI 也低，延迟仍高 | 瓶颈不在 CPU | 转向内存、IO PSI、下游调用与锁竞争 |

几个容易踩的注意点：

- **不要设统一阈值**。批处理任务 50% 的压力可能完全正常，延迟敏感的在线服务 10% 就可能意味着尾延迟恶化。正确做法是和自身基线比，并观察压力上升是否与 P99、队列深度同步。
- **PSI 只回答「等了多久」，不回答「为什么等」**。CPU 压力可能来自邻居争抢，也可能来自 cgroup 限额，必须结合节流指标与调度位置判断。
- **本地 kind 测试里的节点级 PSI 不是宿主机视角**。kind 的节点本身是容器，读取的是该容器的 cgroup，所以本地实验能看到非零的 `full`；而宿主机 `/proc/pressure/cpu` 的 `full` 恒为 0。
- **内存和 IO 的 `full` 比 CPU 更有信息量**。这两个资源上，`full` 表示所有任务都卡在回收或块设备上，往往直接对应业务停摆，值得单独设告警。

## 启示/对比与权衡

把几个常用指标放在一起看，各自的职责其实很清楚：

| 指标 | 回答的问题 | 盲区 |
| --- | --- | --- |
| CPU 利用率 / `kubectl top` | 资源被占用了多少 | 不区分忙与排队；容量口径可能失真 |
| load average | 有多少任务可运行或不可中断 | 不区分 CPU、IO、锁；时间窗口固定 |
| CFS 节流计数 | 容器是否被 quota 掐断 | 只覆盖限额场景，看不到节点争抢 |
| PSI | 任务因资源不可用停了多久 | 不定位根因；需要基线与关联分析 |
| 应用延迟 / 队列深度 | 用户实际感受 | 只能说明慢，不能说明慢在哪一层 |

这张表背后的工程启示，可以迁移到所有资源治理上：**容量问题要分「争抢」与「限制」两条线**。争抢是同一层里任务太多，解法是调度、隔离或扩容；限制是上层给的天花板太低，解法是调整配额。利用率把两者混在一起，PSI 加上节流指标才能把它们分开。

另一个启示是监控的「分母意识」。`kubectl top` 在实验里把两核显示成 50%，提醒我们任何百分比都可能因为容量口径、cgroup 层级、采样窗口而失去意义。PSI 以时间记账，天然避开了分母问题，这也是它在异构节点、混部集群里更有价值的原因。

最后，PSI 并不替代现有指标，而是补上「等待」这个维度。可靠的排障仍然是三件事对齐：资源侧看压力，运行时侧看节流，业务侧看延迟与队列；三者指向同一个方向时，结论才站得住。

## 小结

- 利用率回答「资源忙不忙」，PSI 回答「任务等不等」；同样是两核满载，压力可以从 0.33% 到 99.63%。
- CPU PSI 的 `some` 是至少一个任务等待的时间占比；系统级 `full` 恒为 0，cgroup 级才可能非零。
- 低利用率也可能高压力：容器被自己的 CPU limit 节流时，加机器无效，必须看节流指标与 limit 设置。
- kubelet 从 v1.36 起稳定暴露 PSI：Summary API 看节点与 Pod，cadvisor 的 `container_pressure_cpu_waiting_seconds_total` 看容器。
- 排障时把争抢和限制分开：PSI 高且邻居满载是争抢，PSI 高且节点空闲是限制；阈值要和自身基线比，不要跨业务套用。