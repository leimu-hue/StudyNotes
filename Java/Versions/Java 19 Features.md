---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java19
  - 虚拟线程
status: 已完成
---

# Java 19 新增特性

> 摘要：Java 19（2022-09-20）：虚拟线程与 Record Patterns 首次预览，FFM API 首次预览。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. 虚拟线程（预览，JEP 425）

由 JVM 调度、不占用平台线程的轻量级线程，让「每个任务一个线程」的同步阻塞风格回归。

> 预览特性：编译与运行需加 `--enable-preview`。

```java
// 创建并启动虚拟线程
Thread vt = Thread.ofVirtual().start(() -> {
    System.out.println("running on " + Thread.currentThread());
});

// 工厂写法
ThreadFactory factory = Thread.ofVirtual().factory();
Thread t = new Thread(factory, task);

// 批量执行
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 10_000).forEach(i -> executor.submit(() -> {
        Thread.sleep(Duration.ofSeconds(1));   // 阻塞不占平台线程
        return i;
    }));
}
// 1 万个任务约 1 秒完成；若用平台线程则受线程数限制
```

> 20 第二轮预览（JEP 436），[21 正式（JEP 444）](<Java 21 Features.md#1-虚拟线程正式jep-444>)。

## 2. Record Patterns（预览，JEP 405）

在模式中解构 record 的组件：

> 预览特性：编译与运行需加 `--enable-preview`。

```java
record Point(int x, int y) {}
record Line(Point start, Point end) {}

static void print(Line line) {
    if (line instanceof Line(Point(var x1, var y1), Point(var x2, var y2))) {
        System.out.printf("(%d,%d) -> (%d,%d)%n", x1, y1, x2, y2);
    }
}
```

> 20 第二轮预览（JEP 432），[21 正式（JEP 440）](<Java 21 Features.md#3-record-patterns-正式jep-440>)。

## 3. 其他

- Foreign Function & Memory API 首次预览（JEP 424，[22 正式](<Java 22 Features.md#3-foreign-function--memory-api正式jep-454>)）。
- Structured Concurrency（结构化并发：子任务随父任务一起启动、取消、汇总）首次孵化（JEP 428）。
- Pattern Matching for switch 第三轮预览（JEP 427）。
- Vector API（向量运算 API）第四次孵化（JEP 426）。
- JDK 移植到 Linux/RISC-V 硬件架构（JEP 422）。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（为虚拟线程 JEP 425 与 Record Patterns JEP 405 补 --enable-preview 提示；补 Vector API 第四次孵化 JEP 426）。
