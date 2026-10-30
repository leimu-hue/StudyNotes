---
created: 2026-10-30
updated: 2026-10-30
tags:
  - Java
  - Java26
  - 惰性常量
  - 结构化并发
  - AOT
status: 已完成
---

# Java 26 新增特性

> 摘要：Java 26（2026-03-17，非 LTS）：HTTP/3 进入标准 HTTP Client，Lazy Constants 更名重预览，AOT 对象缓存摆脱 GC 限制，final 字段开始收紧。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。

> JDK 26 是非 LTS 版本，仅提供约半年的常规更新，生产环境建议等待下一个 LTS。

## 1. Lazy Constants（第二轮预览，JEP 526）

「惰性常量」把 `final` 字段的不可变性（JVM 可做常量折叠，即把已初始化的值当成真常量优化）与非 `final` 字段的初始化时机自由结合起来：值在首次 `get()` 时才计算，且**多线程下最多计算一次**。

与 JDK 25 的第一次预览相比，本轮改动很大：API 由 `StableValue` 更名为 `LazyConstant`（更贴合「单个惰性常量」的高层语义）；删除了 `orElseSet` / `setOrThrow` / `trySet` 等底层方法，只保留接收「计算函数」的工厂方法；惰性集合的工厂方法移入 `List` / `Map` 接口；不再允许计算函数返回 `null`。

```java
class OrderController {

    // 字段必须是 final，JVM 才能对该值做常量折叠
    private final LazyConstant<Logger> logger =
            LazyConstant.of(() -> Logger.create(OrderController.class));

    void submitOrder(User user, List<Product> products) {
        logger.get().info("order started");   // 首次 get() 才真正创建，且只创建一次
        logger.get().info("order submitted");
    }
}

class Application {
    // 惰性列表：每个元素独立初始化，size 在创建时固定
    static final List<OrderController> POOL =
            List.ofLazy(8, _ -> new OrderController());

    // 惰性映射：key 在构造时给定，value 按需计算
    static final Map<String, OrderController> BY_TENANT =
            Map.ofLazy(Set.of("customers", "internal"), _ -> new OrderController());
}
```

启动性能因此可以「按需付费」：没有被访问到的组件永远不会被构造。这是预览 API，编译与运行都要加参数：

```bash
javac --release 26 --enable-preview Main.java
java --enable-preview Main
```

## 2. Structured Concurrency（第六轮预览，JEP 525）

结构化并发把「一组相关子任务」当成一个工作单元：子任务的生命周期被限制在 `try`-with-resources 的代码块内，任一子任务失败会自动取消其余子任务，父任务被中断时取消会向下传播，线程转储也能显示父子层次。

自 JDK 25（JEP 505）起，`StructuredTaskScope` 的公开构造器已被静态工厂方法 `open()` 取代——旧的 `new StructuredTaskScope.ShutdownOnFailure()` 写法不再存在。

```java
Response handle() throws InterruptedException {
    try (var scope = StructuredTaskScope.open()) {   // 默认策略：任一子任务失败即整体失败
        Subtask<String> user   = scope.fork(() -> findUser());
        Subtask<Integer> order = scope.fork(() -> fetchOrder());

        scope.join();                                   // 统一等待；失败时抛出异常

        return new Response(user.get(), order.get());    // join 之后 get() 不会阻塞
    } catch (StructuredTaskScope.FailedException e) {
        throw new RuntimeException(e.getCause());
    }
}
```

本轮（JEP 525）的改动很小，但会影响写法：`Joiner` 新增 `onTimeout()`，超时也能返回结果；`Joiner::allSuccessfulOrThrow()` 改为直接返回结果 `List`（而非子任务流）；`anySuccessfulResultOrThrow()` 更名为 `anySuccessfulOrThrow()`；带配置的 `open` 方法，其第二个参数类型由 `Function` 改为 `UnaryOperator`。

```java
// 全部成功才返回，直接拿到结果列表
<T> List<T> runAll(Collection<Callable<T>> tasks) throws InterruptedException {
    try (var scope = StructuredTaskScope.open(Joiner.<T>allSuccessfulOrThrow())) {
        tasks.forEach(scope::fork);
        return scope.join();
    }
}

// 竞速：任一成功即取消其余；顺便设置超时
<T> T race(Collection<Callable<T>> tasks, Duration timeout) throws InterruptedException {
    try (var scope = StructuredTaskScope.open(Joiner.<T>anySuccessfulOrThrow(),
                                              cf -> cf.withTimeout(timeout))) {
        tasks.forEach(scope::fork);
        return scope.join();
    }
}
```

同样是预览 API，需要 `--enable-preview`。

## 3. HTTP/3 支持（正式，JEP 517）

标准 HTTP Client 终于支持 HTTP/3（基于 QUIC，走 UDP + TLS 1.3）。**默认协议版本仍是 HTTP/2**，使用 HTTP/3 需要显式选择，且客户端在服务器不支持时会自动降级。

```java
import java.net.http.*;

// 方式一：整个 client 偏好 HTTP/3
HttpClient client = HttpClient.newBuilder()
        .version(HttpClient.Version.HTTP_3)
        .build();

// 方式二：只对单个请求指定
HttpRequest request = HttpRequest.newBuilder(URI.create("https://openjdk.org/"))
        .version(HttpClient.Version.HTTP_3)
        .GET()
        .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.statusCode() + " " + response.version());
```

因为无法预知目标服务器是否支持 HTTP/3（HTTP/1.1 与 HTTP/2 走 TCP，也无法「升级」为 QUIC 连接），JDK 提供四种发现策略：直接先试 HTTP/3（请求级指定时）、HTTP/3 与传统连接并行竞速（仅 client 级指定时）、先走 HTTP/2 再看 `Alt-Svc` 响应头（`H3_DISCOVERY` 请求选项取 `ALT_SVC`）、只允许 HTTP/3 且失败即失败（取 `HTTP_3_URI_ONLY`）。服务端实现不在本 JEP 范围内，第三方 JSSE provider 也暂不支持。

## 4. 基本类型模式匹配（第四轮预览，JEP 530）

`instanceof` 与 `switch` 现在可以处理**所有**基本类型：`instanceof` 变成「这次强制转换安全吗」的通用前置判断，`switch` 支持 `long` / `float` / `double` / `boolean`。

```java
int i = 1000;

if (i instanceof byte b) {          // 转换有损 → 不匹配，不会静默截断
    System.out.println(b);
}
if (i instanceof byte) {            // 只测试安全性，不做转换
    byte b = (byte) i;
}

double d = 1000.0d;
boolean exact1 = d instanceof int;    // true：1000.0 可精确转为 int
boolean exact2 = d instanceof byte;   // false：超出 byte 范围

// switch 基本类型模式：default 变成能拿到值的 case
String describe(long v) {
    return switch (v) {
        case 0L -> "zero";
        case long x when x > 0 -> "positive: " + x;
        case long x -> "negative: " + x;
    };
}

// boolean 选择器（天然穷尽，不能带 default）
int code(boolean loggedIn) {
    return switch (loggedIn) {
        case true  -> 1;
        case false -> { System.out.println("匿名用户"); yield 0; }
    };
}
```

判定依据是「精确转换」：类型间转换在编译期可证无损的称为**无条件精确**（如 `byte` → `int`），否则在运行时逐值检查（如 `int` → `byte`、`int` → `float`）。本轮相比 JDK 25 有两处变化：无条件精确的定义被增强（`byte` / `short` / `char` → 浮点、`int` → `double` 等更多转换升级为无条件精确）；`switch` 的**支配性（dominance）检查更严格**，因此少量原本能编译的 `switch` 现在会报错，例如无条件模式之后还跟着其他 `case`。

```bash
javac --release 26 --enable-preview Main.java
java --enable-preview Main
```

## 5. 让 final 真正等于 final（正式，JEP 500）

自 JDK 5 起，深度反射（`Field::setAccessible` + `Field::set`）可以任意改写 `final` 字段，这既破坏正确性推理，也让 JVM 无法信任 `final` 做常量折叠。JDK 26 开始收紧：**默认行为是仍然允许，但会打印警告**，为将来默认抛异常铺路。

```java
class C {
    final int x;
    C() { x = 100; }
}

var f = C.class.getDeclaredField("x");
f.setAccessible(true);
var obj = new C();
f.set(obj, 200);   // JDK 26：成功，但向 stderr 输出 WARNING；=deny 时抛 IllegalAccessException
```

两个新启动参数：

```bash
# 为一组模块（ALL-UNNAMED 表示 classpath 上的全部代码）开启改写 final 字段的能力
java --enable-final-field-mutation=ALL-UNNAMED MyApp

# 控制非法改写的后果：allow / warn（26 的默认）/ debug / deny
java --illegal-final-field-mutation=deny MyApp
```

迁移建议：先用 `--illegal-final-field-mutation=deny` 跑一遍，把将来会被拒绝的代码找出来；也可开启 JFR 的 `jdk.FinalFieldMutation` 事件定位调用方。序列化库不应要求用户加参数，而应改用 `sun.reflect.ReflectionFactory`；依赖注入 / mock 框架应改用构造器注入等无需改写 `final` 的设计。

## 6. PEM 编码（第二轮预览，JEP 524）

把密钥、证书、CRL 与 PEM 文本（Base64 内容加 `-----BEGIN ...-----` 头尾）互转，从「几十行手写代码」变成一行调用。API 仿照 `HexFormat` 与 `Base64.Encoder` / `Decoder` 拆分：编码器与解码器各自独立，实例不可变、线程安全、可复用。

```java
import java.security.*;
import java.security.cert.X509Certificate;

// 编码
PEMEncoder encoder = PEMEncoder.of();
String publicPem  = encoder.encodeToString(publicKey);
String privatePem = encoder.withEncryption(password).encodeToString(privateKey);

// 解码：类型未知时用模式匹配分派
PEMDecoder decoder = PEMDecoder.of();
DEREncodable obj = decoder.decode(publicPem);
switch (obj) {
    case PublicKey pk  -> System.out.println("公钥 " + pk.getAlgorithm());
    case PrivateKey sk -> System.out.println("私钥 " + sk.getAlgorithm());
    default            -> throw new IllegalArgumentException("未预期的 PEM 类型");
}

// 类型已知时直接指定目标类；加密私钥需提供口令
ECPrivateKey key = decoder.withDecryption(password).decode(privatePem, ECPrivateKey.class);
X509Certificate cert = decoder.decode(certPem, X509Certificate.class);
```

本轮的变化点：`PEMRecord` 更名为 `PEM`，并新增 `decode()` 返回 Base64 解码后的字节；`EncryptedPrivateKeyInfo` 的 `encryptKey` 更名为 `encrypt`，参数放宽为 `DEREncodable`（可加密 `KeyPair`、`PKCS8EncodedKeySpec`），并新增 `getKeyPair`；加解密支持范围扩展到 `KeyPair`。需要自定义加密算法或参数时，先生成 `EncryptedPrivateKeyInfo` 再编码：

```java
var epki = EncryptedPrivateKeyInfo.encrypt(privateKey, password);
byte[] pem = PEMEncoder.of().encode(epki);
```

新增的类型是 `java.security` 包中的 `DEREncodable`、`PEMEncoder`、`PEMDecoder` 与 `PEM`；其中 `DEREncodable` 是 sealed 空接口，用于标识「能以 DER / 标准二进制形式互转」的密码学对象，其 permitted 列表包含 `AsymmetricKey`、`X509Certificate`、`X509CRL`、`KeyPair`、`javax.crypto.EncryptedPrivateKeyInfo`、`PKCS8EncodedKeySpec`、`X509EncodedKeySpec` 与 `PEM`。预览 API，需 `--enable-preview`。

## 7. AOT 对象缓存可用于任意 GC（正式，JEP 516）

JDK 24 的 AOT 缓存（把训练运行中加载与链接的类固化下来，加速启动与预热）此前只能与 Serial、Parallel、G1 配合，**不能用于 ZGC**——因为缓存中的对象按 GC 特有的内存布局存放。这让应用被迫在「GC 停顿导致的尾延迟」与「启动导致的尾延迟」之间二选一。

JEP 516 让对象可以按**与 GC 无关的中立格式**缓存：对象引用不再存内存地址，而存逻辑下标；缓存打开时由后台线程把对象逐个「流式」物化进堆，再通过侧表把逻辑下标还原成引用。于是 ZGC 也能享受 AOT 缓存。

```bash
# 训练：录制运行数据并生成缓存（训练用的 GC 可以与生产不同）
java -XX:AOTMode=record -XX:AOTConfiguration=app.aotconf -jar app.jar
java -XX:AOTMode=create -XX:AOTConfiguration=app.aotconf -XX:AOTCache=app.aot -jar app.jar

# 生产：任意 GC 都可直接使用这份缓存
java -XX:AOTMode=auto -XX:AOTCache=app.aot -XX:+UseZGC -jar app.jar

# 显式要求以「可流式、GC 无关」的格式缓存对象（默认由训练环境启发式决定）
java -XX:+AOTStreamableObjects -XX:AOTCache=app.aot -jar app.jar
```

JDK 自带两份基线缓存（GC 无关格式与 GC 特定格式各一），应用不提供缓存时按环境自动选择：映射（map）适合热启动；流式（stream）适合冷启动，能掩盖读盘延迟，代价是多占一个 CPU 核。

## 8. 其他

- **Vector API（第十一轮孵化，JEP 529）**：仍是 `jdk.incubator.vector` 模块，需 `--add-modules jdk.incubator.vector`；要等 Valhalla 的值类可用后才可能转为预览。代码形态与第十二轮孵化一致，示例见 [Java 27 的对应小节](<Java 27 Features.md#9-其他>)。
- **G1 降低同步开销（JEP 522）**：引入第二张 card table，应用线程无同步地写第一张表，优化线程处理另一张，需要时原子交换。x64 上的写屏障从约 50 条指令降到 12 条；大量修改引用字段的应用观测到 5%–15% 吞吐提升，其它应用最多 5%。仍可用 `-XX:-G1UseConcRefinement`、`-XX:G1ConcRefinementThreads=<n>` 调整优化线程。
- **移除 Applet API（JEP 504）**：`java.applet` 整包（`Applet`、`AppletContext`、`AppletStub`、`AudioClip`）连同 `java.beans.AppletInitializer`、`javax.swing.JApplet` 一并删除，`java.beans.Beans`、`javax.swing.RepaintManager` 中的相关成员也已移除。自 JDK 11 移除 `appletviewer`、JDK 24 永久禁用 Security Manager 之后，Applet 已无处可运行。以下代码在 JDK 26 上直接编译失败：

```java
import java.applet.Applet;          // 编译错误：程序包 java.applet 不存在
public class Legacy extends Applet { }
```

- 想了解各特性的历史轨迹，可对照 [Java 25](<Java 25 Features.md>)、[Java 24](<Java 24 Features.md>)；下一个版本的演化见 [Java 27](<Java 27 Features.md>)。

## 更新记录

- 2026-10-30：新建。依据 openjdk.org 的 JDK 26 特性清单逐条核对，覆盖全部 10 个 JEP。
