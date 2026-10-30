---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java22
  - FFM
status: 已完成
---

# Java 22 新增特性

> 摘要：Java 22（2024-03-19）：匿名变量与模式、FFM API 转正，super 前语句、Stream Gatherers 等进入预览。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. 匿名变量与模式（Unnamed Variables & Patterns，正式，JEP 456）

用 `_` 声明「我不关心」的变量与模式组件，编译器保证同作用域内 `_` 可重复出现。

```java
try (var _ = openLock()) {          // 不关心返回的资源
    // ...
} catch (IOException _) {           // 不关心异常内容
    // ignore
}

for (var _ : list) {               // 纯遍历，不使用元素
    // ...
}

if (obj instanceof Point(_, int y)) {   // 只关心 y
    System.out.println(y);
}
```

## 2. super(...) 之前的语句（预览，JEP 447）

构造器允许在调用 `super(...)` / `this(...)` 之前执行语句（但不能引用 `this`），便于统一前置校验与计算。

```java
class Parent {
    final int value;
    Parent(int value) { this.value = value; }
}

class Child extends Parent {
    Child(int raw) {
        if (raw < 0) throw new IllegalArgumentException();  // super 之前做校验
        super(compute(raw));        // 以前：super() 必须是第一条语句
    }

    static int compute(int raw) { return raw * 2; }
}
```

> 预览特性：编译与运行需加 `--enable-preview`。

> 该特性经 23（JEP 482）、24（JEP 492）两轮预览后，于 [25 正式（JEP 513，更名为 Flexible Constructor Bodies）](<Java 25 Features.md#3-可变构造器flexible-constructor-bodies正式jep-513>)。

## 3. Foreign Function & Memory API（正式，JEP 454）

JNI（Java Native Interface，Java 调用 C 代码的老接口）的现代替代品：类型安全地操作堆外内存、调用 C 函数库，此前经过多轮孵化与三轮预览（JDK 19~21）。

```java
// 调用 C 库的 strlen
Linker linker = Linker.nativeLinker();
MethodHandle strlen = linker.downcallHandle(
        linker.defaultLookup().find("strlen").orElseThrow(),
        FunctionDescriptor.of(ValueLayout.JAVA_LONG, ValueLayout.ADDRESS));

try (Arena arena = Arena.ofConfined()) {
    MemorySegment str = arena.allocateFrom("hello");   // 分配并写入 C 字符串
    long len = (long) strlen.invoke(str);              // 5
}

// 堆外内存读写
try (Arena arena = Arena.ofConfined()) {
    MemorySegment seg = arena.allocate(4 * ValueLayout.JAVA_INT.byteSize());
    for (int i = 0; i < 4; i++) {
        seg.set(ValueLayout.JAVA_INT, i * 4L, i + 1);
    }
    int first = seg.get(ValueLayout.JAVA_INT, 0);       // 1
}
```

> 在未命名模块中使用原生访问会收到警告，后续 JDK 将默认禁止；正式环境请加 `--enable-native-access=ALL-UNNAMED`（或将代码放入命名模块）。

## 4. Class-File API（预览，JEP 457）

官方字节码读写 API，替代第三方 ASM（广泛使用的字节码操作库）。

```java
ClassFile cf = ClassFile.of();
ClassModel model = cf.parse(classBytes);                        // 解析字节码
byte[] out = cf.transformClass(model, ClassTransform.ACCEPT_ALL); // 变换后重新生成
// 也可用 ClassTransform.dropping / transformingMethods 等按需修改
```

> 预览特性：编译与运行需加 `--enable-preview`。

## 5. 多文件源码直接启动（JEP 458）

```bash
java Main.java      # Main.java 引用的其他 .java 源文件会一并编译运行
```

## 6. String Templates 第二轮预览（JEP 459）

```java
String msg = STR."Hello \{name}, age is \{age}";
```

> 预览特性：编译与运行需加 `--enable-preview`。

> 状态：[21 首轮（JEP 430）](<Java 21 Features.md#5-string-templates预览jep-430>)、22 次轮后**未在 23+ 继续推进**，处于暂停状态，勿在生产中依赖。原计划在 23 交付的第三轮预览 [JEP 465](https://openjdk.org/jeps/465) 已撤回（Status: Closed / Withdrawn），该特性至今未转正。

## 7. 其他

| JEP | 特性 | 状态 |
| --- | --- | --- |
| 461 | Stream Gatherers | 预览（[24 正式](<Java 24 Features.md#1-stream-gatherers正式jep-485>)） |
| 462 | Structured Concurrency（结构化并发） | 第二轮预览 |
| 463 | 隐式声明类与实例 main 方法 | 第二轮预览（[25 正式](<Java 25 Features.md#2-紧凑源文件与实例-main-方法正式jep-512>)） |
| 464 | Scoped Values（作用域值） | 第二轮预览（[25 正式](<Java 25 Features.md#4-scoped-values-正式jep-506>)） |
| 460 | Vector API（向量运算 API） | 第七次孵化 |
| 423 | G1 垃圾收集器的 Region 固定 | JNI 临界区不再禁止整个 GC，改为固定相关 Region，减少停顿 |

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（修正 JEP 423 解释为 JNI 临界区 Region Pinning；FFM 改为多轮孵化 + 19~21 三轮预览；JEP 465 字符串模板标注为已撤回）。
