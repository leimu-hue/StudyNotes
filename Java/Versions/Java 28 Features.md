---
created: 2026-10-30
updated: 2026-10-30
tags:
  - Java
  - Java28
  - Value Objects
  - 结构化并发
status: 进行中
---

# Java 28 新增特性

> 摘要：Java 28（计划 2027-03-09 正式发布，非 LTS）最受关注的是 Value Objects 首次预览、Structured Concurrency 结束七轮预览转为正式、JDK 内置 Simple JSON API 开始孵化，以及 AOT 把 C2 编译的原生代码缓存进 AOT cache。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。

## 1. Value Objects 预览（JEP 401）

Valhalla 项目（Java 值类型计划）的核心特性首次进入 JDK：用 `value` 修饰符声明**值类**，其实例是**值对象**——不可变、且**没有对象标识（identity）**。

```java
value record Point(int x, int y) {}     // record 天然 final 且字段 final，是最常见的值类写法

Point p = new Point(17, 3);
Objects.hasIdentity(p)                   // false：它是值对象，没有标识
new Point(17, 3) == p                    // true：== 改为按字段值比较
```

关键在于 `==` 的语义变化：对标识对象仍是"是否同一个对象"；对值对象则变成"是否**不可区分**"——同一个值类、各基本类型字段位模式相同、各引用字段递归 `==`。

平台 API 中已有 **30 个类**改为值类，例如 `Integer`、`Long`、`Boolean`、`Optional`、`LocalDate`、`LocalDateTime`、`Duration`、`Instant`、`Period` 等。于是经典谜题被修好了：

```java
Integer x = 1996, y = 1996;
x == y                                   // true（JDK 27 及以前为 false，因为超出 Integer 缓存范围）

LocalDate d1 = LocalDate.of(1996, 1, 23);
d1 == d1.plusYears(30).minusYears(30)    // true
```

不再是"合法"的操作也随之失效——值对象不能用于同步：

```java
synchronized (d1) { }        // 编译错误：required: a type with identity
Object o = d1;
synchronized (o) { }         // 运行期抛 java.lang.IdentityException
```

注意要点：

- 必须开启预览：`javac --release 28 --enable-preview`、`java --enable-preview`；
- 开启预览后，`LocalDate` 等 30 个类**就是**值类版本，无法再选择旧的标识对象版本；
- 声明值类有两个前提：实例不可变（字段全 `final`，`value` 会自动加）、实例可互换（无需区分两个同值实例）；
- `value` 隐含 `final`，因此值类不能被继承，方法也不能被重写；字段类型不限，可以引用其他值对象或普通对象；
- **要判断"是否同一个值"仍应使用 `equals`**：`==` 只保证"不可区分"，某些值类（如内部用 `str`+`start`+`end` 表示子串的类）可以让两个 `==` 为 false 的实例 `equals` 为 true；
- 框架兼容性：`java.lang.ref` 的 Reference 与 `WeakHashMap` 不能用于值对象（会抛 `IdentityException`）；深反射改值对象字段不被支持；非 record 的值类若要序列化，必须自己实现 `writeReplace` / `readResolve`；
- 性能收益来自 JVM 可做**引用扁平化（flattening）**与**标量化（scalarization）**：`LocalDate[]` 的每个元素可直接内联存放"年/月/日 + null 标记"，不必再是指向堆对象的指针。这些是 JVM 自主决定的优化，代码无法直接控制，但用具体值类类型（而非 `Object`）声明变量/字段/参数能提高被优化的概率。

配套的 `java.util.Objects.hasIdentity` / `requireIdentity`、`AccessFlag.IDENTITY`、类文件 `ACC_IDENTITY` 标志也是本 JEP 的一部分。

## 2. Strict Field Initialization 预览（JEP 539）

与 JEP 401 配套的 JVM 层特性，解决"字段在初始化完成前被读到默认值（`0` / `null`）"引发的跨类循环初始化 bug。

- 类文件新增访问标志 `ACC_STRICT_INIT`，被标记的字段保证"构造期一旦可读，读到的就是最终值"；
- **实例字段**由**字节码验证器**静态强制：调用父类 `<init>` 之前不得写入本类字段；
- **静态字段**在运行期动态强制（跟踪 larval 状态），违规则抛异常；
- 它不改变 `javac` 的编译策略，也不是新的 Java 语言修饰符，任何能生成 class 文件的编译器都可以利用；
- Value Objects 的所有字段都会被编译器标记为严格初始化，这是"值对象 final 字段恒读到同一值"的基础。

```bash
javac --enable-preview --release 28 Main.java
java --enable-preview Main
javap -v Main        # 可看到 ACC_STRICT_INIT
```

## 3. Structured Concurrency 正式（JEP 543）

经过 19~27 共七轮预览（JEP 428 → 437 → 453 → 462 → 480 → 499 → 505 → 525 → 533），结构化并发在本版**正式定稿，不再改动**。

```java
Response handle() throws ExecutionException, InterruptedException {
    try (var scope = StructuredTaskScope.open()) {
        Subtask<String> user  = scope.fork(() -> findUser());
        Subtask<Integer> order = scope.fork(() -> fetchOrder());

        scope.join();                 // 任一子任务失败即取消另一个，并在此抛出

        return new Response(user.get(), order.get());   // 两个子任务都已成功
    }
}
```

相比 `ExecutorService` + `Future`，它把"任务-子任务"关系落到词法作用域上，从而自动获得：

- **失败短路**：一个子任务抛异常，其余未完成的子任务被取消（中断）；
- **取消传播**：owner 线程被中断时，退出作用域会自动取消全部子任务；
- **可观测**：`jcmd <pid> Thread.dump_to_file -format=json` 的输出按作用域呈现线程树。

完成策略由 `Joiner` 决定，取代了旧版 `ShutdownOnFailure` / `ShutdownOnSuccess` 那套写法：

```java
// 任一成功即可，常用于多副本冗余服务竞速
try (var scope = StructuredTaskScope.open(Joiner.<T>anySuccessfulOrThrow())) {
    tasks.forEach(scope::fork);
    return scope.join();          // 返回最先成功者的结果
}

// 全部成功，返回结果列表
try (var scope = StructuredTaskScope.open(Joiner.<T>allSuccessfulOrThrow())) {
    tasks.forEach(scope::fork);
    return scope.join();
}

// 带超时与线程工厂
try (var scope = StructuredTaskScope.open(Joiner.<T>allSuccessfulOrThrow(),
                                          cf -> cf.withThreadFactory(factory)
                                                  .withTimeout(Duration.ofSeconds(2)))) {
    tasks.forEach(scope::fork);
    return scope.join();
}
```

注意：`fork` 默认用虚拟线程；`Subtask.get()` 必须在 `join()` 之后调用；`Joiner` 实例不可跨作用域复用。

## 4. Simple JSON API 孵化（JEP 540）

JDK 终于自带 JSON 解析与生成能力，模块名 `jdk.incubator.json`，核心接口是密封的 `JsonValue`（六个子类型对应 JSON 的六种值：`JsonString`、`JsonNumber`、`JsonBoolean`、`JsonNull`、`JsonObject`、`JsonArray`）。

```java
import jdk.incubator.json.Json;
import jdk.incubator.json.JsonValue;

JsonValue json = Json.parse("""
        { "properties": { "periods": [
            { "temperature": 54 }, { "temperature": 48 }, { "temperature": 68 } ] } }
        """);

json.get("properties").get("periods").asList().stream()
    .mapToInt(j -> j.get("temperature").asInt())
    .average()
    .ifPresent(IO::println);          // 56.666666666666664
```

生成 JSON：

```java
JsonValue doc = JsonObject.of(Map.of(
        "providers", JsonArray.of(List.of(JsonString.of("SUN"),
                                          JsonString.of("SunRsaSign")))));
IO.println(doc);                      // {"providers":["SUN","SunRsaSign"]}
IO.println(Json.toDisplayString(doc, "  "));   // 缩进美化版
```

设计取向很明确——**只做最小可用集**：

- 严格遵循 RFC 8259：不支持注释、尾逗号等扩展，重复成员名直接报错（抛 `JsonParseException`）；
- 访问/转换失败抛非检查异常 `JsonValueException`，消息里带路径与行列位置，便于探索未知文档；
- 可选成员用 `tryGet("k")` 返回 `Optional`，JSON null 用 `tryValue()` 过滤；
- `asInt()` / `asLong()` 要求精确可表示，`asDouble()` 会按 IEEE 754 就近舍入，需要无损精度时用 `new BigDecimal(jn.toString())`；
- **不提供**数据绑定（对象映射）与流式 API——这正是它叫"Simple"的原因，复杂场景仍应使用 Jackson 等外部库。

启用方式（编译期与运行期都要加）：

```bash
java --add-modules jdk.incubator.json Weather.java
```

## 5. AOT 代码编译（JEP 544）

在 JDK 24/25/26 的 AOT 工作（JEP 483 类加载与链接、JEP 515 方法 profiling、JEP 516 任意 GC 的对象缓存）基础上再进一步：把 **C2 优化后的原生代码**也写进 AOT cache，生产运行可直接加载，跳过解释与即时编译。

```bash
# 训练运行：生成含原生代码的 AOT cache
java -XX:AOTCacheOutput=app.aot -cp app.jar com.example.App

# 生产运行：直接加载
java -XX:AOTCache=app.aot -cp app.jar com.example.App

# 两步式（沿用 JEP 514 的 record + create 工作流）
java -XX:AOTMode=record -XX:AOTConfiguration=app.aotconf -cp app.jar com.example.App
java -XX:AOTMode=create -XX:AOTConfiguration=app.aotconf -XX:AOTCache=app.aot
```

约束：训练运行与生产运行必须**同 CPU 架构同特性集、同 GC**（缓存的机器码内含 GC 专用屏障），否则给出警告并回退到 JIT。`AOTMode=on` 已改名为 `AOTMode=required`（要求必须成功使用 cache）。

## 6. PEM 编码正式（JEP 542）

经过 25（JEP 470）、26（JEP 524）、27（JEP 538）三轮预览后转正。此前读写 PEM（`-----BEGIN CERTIFICATE-----` 这类文本格式）要自己做 Base64、解析头部、再挑 `KeyFactory`，现在一行搞定：

```java
// 编码：私钥 → PEM 文本；也可加密码做 PKCS#8 加密
PEMEncoder encoder = PEMEncoder.of();
String pem = encoder.encodeToString(privateKey);
String encrypted = encoder.withEncryption(password).encodeToString(privateKey);

// 解码：按类型取，或用 sealed 接口做 switch
PEMDecoder decoder = PEMDecoder.of();
ECPublicKey pub = decoder.decode(pem, ECPublicKey.class);
PrivateKey priv = decoder.withDecryption(password).decode(encrypted, ECPrivateKey.class);
```

支持的对象（`java.security` 下密封接口 `BinaryEncodable` 的许可实现）：`AsymmetricKey`（公/私钥）、`KeyPair`、`PKCS8EncodedKeySpec`、`X509EncodedKeySpec`、`EncryptedPrivateKeyInfo`、`X509Certificate`、`X509CRL`，以及用 `PEM` 类承载的任意 PEM（如 PKCS#10 证书请求）。加密默认算法由安全属性 `jdk.epkcs8.defaultAlgorithm` 控制。

## 7. ZGC：更快启动与自适应堆（JEP 545、JEP 546）

两个 JEP 合起来，让 ZGC 不再需要手工调 `-Xms` / `-Xmx`：

```bash
# JDK 27 及以前：要么启动慢，要么 warmup 慢，需要在 -Xms 上二选一
java -XX:+UseZGC -Xms2M  -Xmx20G -jar app.jar
java -XX:+UseZGC -Xms20G -Xmx20G -XX:+AlwaysPreTouch -jar app.jar

# JDK 28：交给 ZGC 自己决定
java -XX:+UseZGC -XX:+ZAdaptiveHeapSizing -jar app.jar
```

- **JEP 545**：默认初始堆从"物理内存 1/64"降为 **2MB**，内存以 2MB 为单位管理，配合激进扩张与并发预触碰（pre-touch），兼顾启动速度与 warmup；大页在 Linux 6.1+ 可自动升级，无需内核配置。
- **JEP 546**：`-XX:+ZAdaptiveHeapSizing` 开启自适应堆，按 GC 开销在"多占内存"与"多耗 CPU"之间自动权衡；强度可用 `-XX:ZGCIntensity=<n>` 微调（默认 5，值小=更省 CPU/多用内存）；启用后默认最大堆变为物理内存的接近全部（原为 25%）。

## 8. Shenandoah 默认分代（JEP 535）

`-XX:ShenandoahGCMode` 的默认值由 `satb` 改为 `generational`，即开启 Shenandoah 后默认就走分代模式；显式指定 `satb` 仍可用但会打印废弃警告。这是 25 中分代 Shenandoah 正式（JEP 521）之后的收尾动作——不再需要同时维护两套模式。

## 9. 其他

- **弃用 macOS/x64 移植（JEP 541）**：Apple 平台已全面转向 AArch64，该移植自 JDK 27 起无人维护。直接 `./configure` 构建会报错，需显式加 `--enable-deprecated-ports` 才能继续（且会打印警告），预示未来版本将移除。
- **Structured Concurrency 转正后**，配套的 JSON 线程转储、`ScopedValue` 继承语义（子任务继承绑定）也随之成为正式行为。
- **仍在预览/孵化、但本版清单尚未列入的项目**：基本类型模式匹配（27 为 JEP 532 第五轮预览）、Lazy Constants（27 为 JEP 531 第三轮预览）、Vector API（27 为 JEP 537 第十二轮孵化）。按 JEP 流程它们通常会继续推进，但截至本文核对时 JDK 28 的 Features 表未列这些 JEP，因此**不能假定它们在 28 有新的轮次或已转正**；等官方补入清单后再更新本节。

## 更新记录

- 2026-10-30：新建。依据 openjdk.org JDK 28 项目页（2026-10-22 更新）与 JEP 401/535/539/540/541/542/543/544/545/546 页面整理；此时 JDK 28 尚未 GA，标注为「进行中」。
