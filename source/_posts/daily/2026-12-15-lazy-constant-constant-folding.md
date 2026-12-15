---
title: "从双重检查锁到 LazyConstant：延迟初始化如何重新获得常量折叠"
date: 2026-12-15 12:30:00
updated: 2026-12-15 12:30:00
permalink: daily/lazy-constant-constant-folding/
categories:
  - 技术动态
tags:
  - Java新特性
  - JVM
  - 并发
  - 性能优化
description: "JDK 28 的第四次预览把 LazyConstant 推到台前；本文拆解它如何用 @Stable 信任链与 acquire/release 屏障，同时拿到至多一次初始化与常量折叠，并说明错误状态与不该使用它的场景。"
---

Java 里想要「只算一次」，过去只能在 final 的过早初始化和手写懒加载之间二选一：前者拖慢启动，后者丢掉 JIT 的常量折叠。JDK 28 已于 12 月 3 日进入 Rampdown 第一阶段，JEP 547 把 Lazy Constants 带到第四次预览（[JEP 547](https://openjdk.org/jeps/547)、[JDK 28 日程](https://openjdk.org/projects/jdk/28/)）。本文从 final、双重检查锁与 holder 惯用法的代价讲起，拆解它如何用 `@Stable` 与内存屏障把两种好处并到一起，以及它的错误状态为什么不可逆。

<!-- more -->

## 问题/矛盾：final 与可变之间缺一档

Java 的不可变承诺长期只有一档：final。`static final` 在类初始化时赋值，final 实例字段在构造器结束前赋值；JVM 对 final 字段有特殊信任，JIT 可以据此消除重复读取、做常量折叠，某些情况下甚至省掉内存屏障。代价是初始化时机被钉死：类加载或对象创建时就必须算完，哪怕这个值在整个生命周期里根本用不到。

对一个服务来说，这笔账并不小：配置、连接池、规则引擎，任何一项都可能建立连接或解析大文件，启动时全部做完，冷启动就随依赖数量变长。更隐蔽的是顺序耦合：A 的静态初始化要用 B，B 又要用 A，类初始化锁会把问题放大成互相等待。

于是有了第二档：可变懒加载。字段去掉 final，首次访问判空再赋值。写法简单，但代价有四层：值不再是 final，不可变性只剩约定；JIT 失去折叠依据；访问必须绕道 getter；多线程下还要自己解决可见性与重复初始化。`synchronized` getter 每次读都过锁；双重检查锁把锁挪到慢路径，但字段必须 `volatile`，本地变量的拷贝也不能省，写错任何一个都只在低概率并发下暴露。

Holder 惯用法把值放进一个只在 `get()` 时被首次触碰的静态内部类，借类初始化锁保证至多一次，读路径是一次静态字段访问。它正确、无锁，但只适用于静态值，每次访问仍要过一次类初始化检查，对实例字段无能为力。

四条路各有妥协，缺的是同一档能力：时机由调用方定、只算一次、之后 JVM 敢当常量。

## 技术解析：只算一次的容器，如何让 JIT 继续折叠

### API：把 holder 放进 final 字段

```java
public final class PricingService {
    private final LazyConstant<RuleSet> rules =
        LazyConstant.of(this::loadRulesFromDatabase);   // 构造时不算

    public BigDecimal price(Order order) {
        return rules.get().apply(order);                 // 首次 get() 才算
    }
}
```

`LazyConstant.of(Supplier)` 返回未初始化的容器，计算函数此时不执行；`get()` 首次调用才执行并缓存结果。容器放在 `final` 字段里很关键：final 锁住的是「引用指向哪个容器」，容器内容则由 `@Stable` 承诺「初始化后不再变化」，两者叠加才凑出接近 final 的优化条件。

### 状态机与失败语义

一个 Lazy Constant 有四个状态：未初始化、计算中、已初始化、错误。首个进入的线程执行计算函数，其余线程在监视器上等待；成功之后，后续读取只是一次带 acquire 语义的字段读。失败语义最容易被忽略：计算函数返回 null 或抛出非受检异常时，常量进入错误态，`get()` 抛出 `NoSuchElementException`，cause 是原始异常（null 对应 `NullPointerException`）；此后每次 `get()` 都抛同样的异常，不会重算。

这个行为在 JDK 27 定型（[JDK-8376811](https://bugs.openjdk.org/browse/JDK-8376811)），和 JDK 26 不同：26 里计算函数的异常直接抛给调用方，下一次 `get()` 会重试。原因和不可变容器的语义一致：允许重试，同一个容器就可能在不同时刻给出不同内容，「常量」便不成立。代价是任何可能瞬时失败的远程调用都不适合直接放进去。

同一个版本还移除了 `isInitialized()` 与 `orElse(T)`，API 只剩 `of` 与 `get`（[JEP 531](https://openjdk.org/jeps/531)）。设计意图是不要根据「是否初始化」分支：一旦能观察状态，调用方迟早写出两条路径，懒加载省下的启动成本又被分支成本抵消。

### 内部实现：@Stable 加屏障，没有新指令

实现完全在 Java 层，没有改编译器、字节码或 JVM（[JEP 502](https://openjdk.org/jeps/502) 的实现 PR 只动库代码）。内容存在一个普通字段里，标注 JDK 内部的 `@Stable`（`jdk.internal.vm.annotation.Stable`），告诉 JIT：这个字段在初始化后不会再变，可以放心折叠。初始化用 `synchronized` 保证至多一次，可见性由 `Unsafe` 提供的 acquire/release 屏障收尾。

自己包一层做不到同样效果：`@Stable` 与 `Unsafe` 都是内部 API，业务代码要用得开 `--add-exports`，且不保证未来不变。

### 折叠的前提：信任链要落在 final 上

JIT 不会凭空相信一个普通字段。折叠的起点是「容器引用本身不变」——类级单例写成 `static final`，实例级写成 final 字段且接收者能被证明是常量。容器被信任后，`get()` 内联、内容按 `@Stable` 折叠，整条调用才可能退化成一次直接调用。若 holder 放在会被重新赋值的字段里，JIT 只能保留检查，收益回到普通懒加载。

这是投机优化：先跑出 profile，热点方法再被 C2 优化，折叠不是语言保证，而是「允许 JIT 这么做」的契约。压测没看到收益，先确认 holder 是否 final、访问是否真在热点路径上。

| 方案 | 线程安全 | JIT 折叠 | 静态/实例 | 主要代价 |
| --- | --- | --- | --- | --- |
| `static final` | 类初始化锁 | 可能 | 两者 | 初始化过早、顺序耦合 |
| `synchronized` getter | 是 | 否 | 两者 | 每次读都过锁 |
| DCL + `volatile` | 是（写对时） | 否 | 两者 | volatile 读、易写错 |
| holder 惯用法 | 类初始化锁 | 有限 | 仅静态 | 每次查类初始化 |
| `LazyConstant` | 是 | 是（holder 为 final 时） | 两者 | 预览 API、错误态不可逆 |

## 实践：典型用法与真实约束

三个集合工厂覆盖了 List、Set、Map，元素级至多一次、线程安全，返回的集合不可变，`add`/`set`/`remove` 抛 `UnsupportedOperationException`；`subList()`、`reversed()` 派生出的仍是惰性视图。

```java
// 每个租户的配置只在首次访问时加载
Map<TenantId, TenantConfig> configs =
    Map.ofLazy(activeTenants, this::loadTenantConfig);

// 特性开关：候选集合固定，是否开启按需查询
Set<String> enabled = Set.ofLazy(candidates, this::isFeatureEnabled);

// 惰性列表：第 i 个元素第一次被访问时才计算
List<HeavyResource> resources = List.ofLazy(size, this::loadResource);
```

真正落地时有几条硬约束需要提前算清：

- **首次访问的线程承担计算，其余线程等锁。** 计算函数里放个五秒的远程调用，并发首请求全部排队，表现为「启动快了、首峰更慢」。延迟敏感的服务应在就绪探针里预热关键常量。
- **错误态不可逆。** 网络超时、限流这类可恢复失败一旦发生，常量就被永久污染。要么把重试、超时、熔断封进计算函数，只让它返回确定结果；要么这类值别交给 LazyConstant。
- **只支持工厂初始化。** JDK 26 删掉了 `setOrThrow`、`trySet`、`orElseSet` 一族底层写入方法，值的计算必须由容器发起。「先建空容器、稍后由框架注入」的 late-set 模型不再支持，依赖注入仍走框架生命周期。
- **不要形成环。** A 的计算里调 `B.get()`，B 的计算里又调 `A.get()`，两个线程分别进入就会互等监视器；同线程递归则会重复执行计算函数。
- **不允许 null。** 用 `Optional` 表达「可能没有」；null 会和未初始化状态混淆，API 直接拒绝。
- **预览开关是硬约束。** `javac` 与 `java` 都要加 `--enable-preview`，预览 class 文件只接受产生它的那个 JDK 版本，升级必须整体重编译。
- **实例字段要看生命周期。** 每个实例各算一次，适合长生命周期、字段可能不被使用的对象；对每个请求新建的对象，懒加载只多了一层容器和一次判空，不如直接算。

```bash
javac --release 28 --enable-preview PricingService.java
java --enable-preview PricingService
```

## 对比与权衡：它替代的不是 final，而是手写懒加载

- **对比 `Suppliers.memoize` / `computeIfAbsent`**：两者都保证至多一次，但返回普通 Supplier，JIT 不知道内容不可变，折叠无从谈起；LazyConstant 的差异在 JVM 的信任。
- **对比 holder 惯用法**：holder 更短、无需预览，但只适合静态值；LazyConstant 支持实例字段与惰性集合，失败语义也更明确。
- **对比双重检查锁**：DCL 仍适用于值由外部写入的场景（例如框架在回调里赋值），而这正是 LazyConstant 明确不覆盖的 late-set 模型。
- **对比 final**：final 承诺「何时可见就一定是最终值」；LazyConstant 承诺「第一次可见时一定是最终值，此后不再变」。前者管引用何时钉死，后者管内容何时算、算完钉死。

同一个版本里，JEP 539 严格字段初始化也在推进：字段在被读取前必须赋值，永远观察不到 0 或 null。一个在 JVM 层收紧 final，一个在库层把懒初始化纳入同一套语义——让「不可变」从程序员的自律，变成编译器可以依赖的契约。

## 小结

- LazyConstant 把「至多一次初始化 + 初始化后不可变」做成容器；holder 放在 final 字段时，JIT 才有机会把它当常量折叠。
- 实现没有新指令：`@Stable` 字段 + `synchronized` 初始化 + `Unsafe` 屏障；自己包一层做不到，因为这两个都是内部 API。
- 失败即终态：null 或非受检异常让常量永久进入错误态，`get()` 抛 `NoSuchElementException` 且不重试。
- 初始化由首个调用线程承担，其余线程等锁；慢计算会把启动成本搬成首峰延迟，需要预热或降级。
- 它替代的是手写懒加载，不是 final；不支持 late-set，不适合每请求对象，且仍是预览 API。
