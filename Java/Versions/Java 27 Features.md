---
created: 2026-10-30
updated: 2026-10-30
tags:
  - Java
  - Java27
  - 后量子密码
  - 结构化并发
  - GC
status: 已完成
---

# Java 27 新增特性

> 摘要：Java 27（2026-09-15，非 LTS）：TLS 1.3 默认启用后量子混合密钥交换，G1 与紧凑对象头双双成为默认，JFR 默认脱敏敏感参数。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。

> JDK 27 同样是非 LTS 版本；本版多数改动是「把前几版验证过的特性设为默认」，代码迁移成本低但默认行为变化明显。

## 1. Lazy Constants（第三轮预览，JEP 531）

惰性常量的基本模型在 JDK 26 已定型：`LazyConstant.of(...)` 持有单个值，首次 `get()` 时由计算函数求出，多线程下最多求值一次；把惰性常量放进 `final` 字段，JVM 就能对它做常量折叠。

本轮（第三轮预览）的调整是**补齐集合形态并收紧接口**：新增 `Set.ofLazy(...)`，于是 `List` / `Set` / `Map` 三种基本集合都有惰性版本；同时删除了 `isInitialized()` 与 `orElse(...)`，官方给出的理由是这两个方法可能被以违背 API 设计目标的方式使用——惰性常量只应保证「取值前必定已初始化」，而不该被用来窥探状态、做条件分支。

```java
class Application {

    enum Option { VERBOSE, DRY_RUN, STRICT }

    // 判断某个开关是否开启可能很贵（解析命令行、读配置文件、查库）
    private static boolean isEnabled(Option option) {
        return switch (option) {
            case VERBOSE -> Boolean.getBoolean("app.verbose");
            case DRY_RUN -> Boolean.getBoolean("app.dryRun");
            case STRICT  -> !Boolean.getBoolean("app.lenient");
        };
    }

    // 集合成员状态各自惰性求值，且最多算一次
    static final Set<Option> OPTIONS =
            Set.ofLazy(EnumSet.allOf(Option.class), Application::isEnabled);

    static void process() {
        if (OPTIONS.contains(Option.DRY_RUN)) {   // 只对真正查询过的元素付代价
            return;
        }
        // 实际处理逻辑
    }
}
```

惰性列表与惰性映射的写法不变，元素（或 value）各自独立初始化：

```java
static final List<OrderController> POOL =
        List.ofLazy(8, _ -> new OrderController());

static final Map<String, OrderController> BY_TENANT =
        Map.ofLazy(Set.of("customers", "internal"), _ -> new OrderController());
```

预览 API，编译与运行都要加参数：

```bash
javac --release 27 --enable-preview Main.java
java --enable-preview Main
```

## 2. Structured Concurrency（第七轮预览，JEP 533）

结构化并发用词法作用域约束子任务生命周期，`StructuredTaskScope` 已经把 fork / join / 取消 / 异常处理收进同一个 `try`-with-resources 块。本轮是第七轮预览，核心变化是**给 `join()` 抛出的异常加了类型参数**：`StructuredTaskScope<T, R, R_X>` 与 `Joiner<T, R, R_X>` 都多了一个 `R_X extends Throwable`，`join()` 声明为 `throws R_X`。这样调用方能精确声明或捕获自己关心的异常类型，而不必统一面对一个笼统的异常。

```java
public sealed interface StructuredTaskScope<T, R, R_X extends Throwable>
        extends AutoCloseable {
    static <T> StructuredTaskScope<T, Void, ExecutionException> open();
    static <T, R, R_X extends Throwable> StructuredTaskScope<T, R, R_X> open(
            Joiner<? super T, ? extends R, R_X> joiner);
    <U extends T> Subtask<U> fork(Callable<? extends U> task);
    R join() throws R_X, InterruptedException;
    void close();
}
```

配套的语义调整：`Joiner` 的 `allSuccessfulOrThrow()`、`anySuccessfulOrThrow()`、`awaitAllSuccessfulOrThrow()` 现在让 `join()` 抛出受检的 `ExecutionException`（并新增接收 `Function` 的重载，允许自定义要抛出的异常）；`awaitAll()` 被移除；原先的 `onTimeout()` 被 `timeout()` 取代，超时取消时抛出以 `CancelledByTimeoutException` 为 cause 的异常。

```java
// 所有子任务全部成功，直接拿到结果列表；失败时 join() 抛 ExecutionException
<T> List<T> runAll(Collection<Callable<T>> tasks)
        throws ExecutionException, InterruptedException {
    try (var scope = StructuredTaskScope.open(Joiner.<T>allSuccessfulOrThrow())) {
        tasks.forEach(scope::fork);
        return scope.join();
    }
}

// 竞速取最快成功的那个结果
<T> T race(Collection<Callable<T>> tasks)
        throws ExecutionException, InterruptedException {
    try (var scope = StructuredTaskScope.open(Joiner.<T>anySuccessfulOrThrow())) {
        tasks.forEach(scope::fork);
        return scope.join();
    }
}

// 超时：join() 抛 ExecutionException，cause 是 CancelledByTimeoutException
<T> List<T> runWithTimeout(Collection<Callable<T>> tasks, Duration timeout)
        throws ExecutionException, InterruptedException {
    try (var scope = StructuredTaskScope.open(Joiner.<T>allSuccessfulOrThrow(),
                                              cf -> cf.withTimeout(timeout))) {
        tasks.forEach(scope::fork);
        return scope.join();
    }
}
```

自定义策略时也要带上异常类型参数；`result()` 与 `timeout()` 都声明 `throws R_X`：

```java
class CollectingJoiner<T> implements Joiner<T, List<T>, CompletionException> {

    private final Queue<T> results = new ConcurrentLinkedQueue<>();

    public boolean onComplete(Subtask<T> subtask) {          // 可能被多线程并发调用
        if (subtask.state() == Subtask.State.SUCCESS) {
            results.add(subtask.get());
        }
        return false;
    }

    public List<T> result() {
        return List.copyOf(results);
    }

    public List<T> timeout() {
        throw new CompletionException(new StructuredTaskScope.CancelledByTimeoutException());
    }
}
```

预览 API，需要 `--enable-preview`。

## 3. TLS 1.3 后量子混合密钥交换（正式，JEP 527）

「先收集、后解密」（harvest now, decrypt later）是现实威胁：攻击者今天录下 TLS 流量，等量子计算机成熟再解密。混合密钥交换把抗量子算法与传统算法组合，只要其中一个没被攻破就仍然安全。

JDK 27 为 TLS 1.3 实现三种混合方案，并加入「命名组」（named groups，TLS 中称呼密钥交换方案的方式）名单：

| 名称 | 组成 |
| --- | --- |
| `X25519MLKEM768` | X25519 + ML-KEM-768 |
| `SecP256r1MLKEM768` | secp256r1 ECDHE + ML-KEM-768 |
| `SecP384r1MLKEM1024` | secp384r1 ECDHE + ML-KEM-1024 |

**默认行为已经改变**：`X25519MLKEM768` 被排到默认列表最前面，完整顺序为 `X25519MLKEM768`、`x25519`、`secp256r1`、`secp384r1`、`secp521r1`、`x448`、`ffdhe2048`、`ffdhe3072`、`ffdhe4096`。因此只要原代码没有显式指定密钥交换方案，升级到 JDK 27 就自动获得抗量子能力，无需改代码。

```java
import javax.net.ssl.*;

// 按需调整命名组优先级（也可用 -Djdk.tls.namedGroups=... 全局设置）
SSLSocket socket = (SSLSocket) SSLContext.getDefault()
        .getSocketFactory()
        .createSocket("example.com", 443);

SSLParameters params = socket.getSSLParameters();
params.setNamedGroups(new String[] {
        "SecP256r1MLKEM768", "X25519MLKEM768", "secp256r1", "x25519"
});
socket.setSSLParameters(params);
socket.startHandshake();
```

注意 `SecP256r1MLKEM768` 与 `SecP384r1MLKEM1024` **不在**默认列表中，需要上面这样显式启用。本特性只覆盖 `javax.net.ssl` 的 TLS 1.3；纯 ML-KEM（非混合）方案暂未实现。

## 4. G1 成为所有环境的默认 GC（正式，JEP 523）

自 JDK 9（JEP 248）起 G1 是**服务器环境**的默认收集器，但在「单核或物理内存不足 1792 MB」的受限环境中，JVM 会自动退回 Serial。随着 G1 在吞吐、延迟、内存占用上的持续改进（[JDK 26 的 JEP 522](<Java 26 Features.md#8-其他>) 把最大吞吐拉近 Serial），这一退让已无必要。

JDK 27 起，**只要命令行没有指定收集器，JVM 一律选择 G1**，与处理器数量、可用物理内存无关。

```bash
# 什么都不指定 → G1（JDK 27 起在所有环境都成立）
java -jar app.jar

# 受限环境仍想用 Serial，必须显式指定
java -XX:+UseSerialGC -jar app.jar

# 观察实际使用的收集器
java -Xlog:gc -jar app.jar | head -3
```

对容器、Serverless、边缘小实例这类「受限环境」的影响最直接：默认 GC 变了，停顿特征与内存占用随之改变。容器内存极小且对启动时间极敏感的场景，仍可显式选用 Serial。

## 5. 紧凑对象头成为默认（正式，JEP 534）

紧凑对象头在 JDK 24（JEP 450）引入、JDK 25（JEP 519）成为正式产品特性，但一直需要 `-XX:+UseCompactObjectHeaders` 手动开启。它把 64 位平台上的对象头从 96 位压到 64 位，从而降低堆占用、提升部署密度与数据局部性。

JDK 27 把它设为**默认布局**，不再需要开关；需要旧布局时可显式关闭：

```bash
# JDK 27 默认就是紧凑对象头，无需任何参数
java -jar app.jar

# 需要回退到旧的 96 位对象头布局时
java -XX:-UseCompactObjectHeaders -jar app.jar
```

收益有公开数据支撑：SPECjbb2015 场景下堆占用减少 22%、CPU 时间减少 8%；G1 与 Parallel 下的 GC 次数减少 15%；高并行 JSON 解析器耗时减少约 10%。已为 Valhalla 预留 4 个对象头位。旧布局暂未移除，但计划在未来版本废弃。

## 6. JFR 进程内数据脱敏（正式，JEP 536）

JFR 录音中的 `jdk.JVMInformation`、`jdk.InitialSystemProperty`、`jdk.InitialEnvironmentVariable` 等事件会原样记录命令行参数、环境变量与系统属性——口令、token 就这样进了 `dump.jfr`，一旦共享或上传支持工单就泄露了。

JDK 27 让 JFR **在数据离开进程之前**完成脱敏，默认即生效，命中项写成 `[REDACTED]`。新增 `-XX:FlightRecorderOptions` 的两个子选项：`redact-argument`（过滤命令行参数）与 `redact-key`（过滤环境变量与系统属性的 key）。匹配大小写不敏感、支持 `*` / `?` 通配，多条过滤用 `;` 分隔。

```bash
# 默认过滤器已经覆盖 *password*、*secret*、*token* 等常见命名
java -XX:StartFlightRecording:filename=dump.jfr \
     -Djavax.net.ssl.keyStorePassword=SECRET_PASSWORD \
     -jar app.jar --dbpassword ANOTHER_SECRET_PASSWORD

# 追加自定义过滤（前缀 + 表示在默认列表之上追加）
java -XX:FlightRecorderOptions:'redact-key=+confidential;@keys.txt,redact-argument=https://*:*@*' \
     -XX:StartFlightRecording:filename=dump.jfr -jar app.jar

# 值写在下一个参数里的选项：用空格 + 通配表示「连同下一个参数一起脱敏」
java -XX:FlightRecorderOptions:'redact-argument=--password *' ...

# 排查哪些参数被脱敏
java -Xlog:jfr+redact=debug ...

# 完全关闭脱敏（回到旧行为）
java -XX:FlightRecorderOptions:'redact-argument=none,redact-key=none' ...
```

过滤器也可以从文件读取（`@文件名`，每行一条，启动时加载）。验证方式：

```bash
jfr print --events JVMInformation,InitialSystemProperty,InitialEnvironmentVariable dump.jfr
```

## 7. 基本类型模式匹配（第五轮预览，JEP 532）

本轮**与 JDK 26 相比没有语义变化**，仍是预览，目的是再收集一轮反馈。特性本身是让模式匹配覆盖所有基本类型：`instanceof` 兼作「安全转换」判断，`switch` 可用于 `long` / `float` / `double` / `boolean`，基本类型模式还能嵌在 record 模式里自动做有损检查。

```java
sealed interface JsonValue {
    record JsonString(String s) implements JsonValue { }
    record JsonNumber(double d) implements JsonValue { }
}

// 组件是 double，但模式里可以写 int：只在能精确收窄时才匹配
boolean isSmallAge(JsonValue v) {
    return v instanceof JsonNumber(int age) && age < 18;
}

// 浮点选择器：case 常量必须是 float 字面量，避免隐式有损转换
String grade(float score) {
    return switch (score) {
        case 0f -> "缺考";
        case float x when x >= 90f -> "优秀";
        case float x when x >= 60f -> "及格";
        case float x -> "不及格：" + x;
    };
}

// instanceof 只做类型/取值安全测试，不执行转换
boolean fitsInByte(int v) {
    return v instanceof byte;
}
```

需要注意支配性规则的连锁影响：`long q` 支配 `int i`，`case float f` 之后的 `case 16_777_216` 会因为「该常量可无条件精确转为 float」而被判为被支配（编译错误）；反过来，`case int _` 这类无条件模式之后不允许再有任何 `case`。

```bash
javac --release 27 --enable-preview Main.java
java --enable-preview Main
```

## 8. PEM 编码（第三轮预览，JEP 538）

第三轮预览的形态调整较多，写代码时容易踩坑，要点如下：

- `DEREncodable` **更名为 `BinaryEncodable`**（更准确地描述「PEM 里装的是二进制数据」），且 permitted 列表不再穷尽——对其做 `switch` 时必须保留 `default` 或 `case BinaryEncodable`。
- `PEM` 从 record 变成**普通类**，新增接收 `byte[]` 形式 Base64 内容的构造器；`content()` 返回 `byte[]`（不再返回 `String`）。
- `PEMDecoder.withFactory(...)` 更名为 **`withFactoriesOf(...)`**。
- `EncryptedPrivateKeyInfo.getKey` / `getKeyPair` 新增接收 `Key` 的重载（原先的 `Provider` 重载取消）。
- 新增 **`CryptoException`**，表示运行期无法恢复的加解密失败（不强制受检捕获）。

```java
import java.security.*;
import java.security.cert.X509Certificate;

PEMEncoder encoder = PEMEncoder.of();
byte[] pemBytes  = encoder.encode(privateKey);                    // ISO-8859-1 字节
String publicPem = encoder.encodeToString(publicKey);
String encrypted = encoder.withEncryption(password).encodeToString(privateKey);

PEMDecoder decoder = PEMDecoder.of();
BinaryEncodable decoded = decoder.decode(publicPem);
if (decoded instanceof PEM pr) {           // 没有对应 Java API 的 PEM 类型会落到 PEM
    System.out.println(pr.type() + " / " + pr.content().length + " 字节");
}

// 类型已知：直接指定目标类，省去模式匹配
X509Certificate cert = decoder.decode(certPem, X509Certificate.class);
ECPrivateKey key = decoder.withDecryption(password).decode(encrypted, ECPrivateKey.class);

// 指定 provider 的 key/certificate factory
PEMDecoder withProvider = decoder.withFactoriesOf(provider);
```

需要自定义加密参数时走 `EncryptedPrivateKeyInfo`：

```java
var epki = EncryptedPrivateKeyInfo.encrypt(privateKey, password);
byte[] pem = PEMEncoder.of().encode(epki);

// 逆向：解码到 EncryptedPrivateKeyInfo 再解密（口令或 Key 均可）
EncryptedPrivateKeyInfo info =
        PEMDecoder.of().decode(pem, EncryptedPrivateKeyInfo.class);
PrivateKey restored = info.getKey(password);
```

预览 API，需要 `--enable-preview`。

## 9. 其他

- **Vector API（第十二轮孵化，JEP 537）**：`jdk.incubator.vector` 模块，本轮**无 API 变化**，仅把 ARM / RISC-V 向量数学 intrinsic 所用的 SLEEF 从 3.6.1 升到 3.9.0。要等 Valhalla 相关特性可用后才可能转预览，因此仍是孵化：

```java
import jdk.incubator.vector.FloatVector;
import jdk.incubator.vector.VectorSpecies;

static final VectorSpecies<Float> SPECIES = FloatVector.SPECIES_PREFERRED;

static void vectorComputation(float[] a, float[] b, float[] c) {
    int i = 0;
    int upperBound = SPECIES.loopBound(a.length);
    for (; i < upperBound; i += SPECIES.length()) {
        var va = FloatVector.fromArray(SPECIES, a, i);
        var vb = FloatVector.fromArray(SPECIES, b, i);
        var vc = va.mul(va)              // a[i] * a[i]
                   .add(vb.mul(vb))      // + b[i] * b[i]
                   .neg();               // * -1.0f
        vc.intoArray(c, i);
    }
    for (; i < a.length; i++) {          // 尾部标量收尾
        c[i] = (a[i] * a[i] + b[i] * b[i]) * -1.0f;
    }
}
```

```bash
javac --add-modules jdk.incubator.vector Main.java
java --add-modules jdk.incubator.vector Main
```

- 本轮全部 9 个 JEP 中，正式（无预览标记）的是 JEP 523、527、534、536；预览的是 JEP 531（第三轮）、532（第五轮）、533（第七轮）、538（第三轮）；孵化的是 JEP 537（第十二轮）。
- 版本演进轨迹见 [Java 26](<Java 26 Features.md>)、[Java 25](<Java 25 Features.md>)、[Java 24](<Java 24 Features.md>)。

## 更新记录

- 2026-10-30：新建。依据 openjdk.org 的 JDK 27 特性清单逐条核对，覆盖全部 9 个 JEP。
