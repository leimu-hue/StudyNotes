---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java8
  - Lambda
  - Stream
status: 已完成
---

# Java 8 新增特性

> 摘要：Java 8（2014-03-18 发布，LTS）是 Java 历史上最重要的版本之一，引入了 Lambda 表达式、Stream API、Optional、默认方法和全新的日期时间 API，奠定了现代 Java 的函数式编程基础。

## 1. Lambda 表达式

把「行为」当作参数传递给方法，用 `参数 -> 表达式/代码块` 的形式替代匿名内部类。

```java
// 旧写法：匿名内部类
Runnable r1 = new Runnable() {
    @Override
    public void run() {
        System.out.println("hello");
    }
};

// 新写法：Lambda
Runnable r2 = () -> System.out.println("hello");

// 带参数的 Lambda
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
names.sort((a, b) -> a.compareToIgnoreCase(b));
```

常见形态：

```java
() -> 1                      // 无参，返回 1
a -> a * 2                   // 单参，表达式体
(a, b) -> a + b              // 多参
(a, b) -> { return a + b; }  // 多参，代码块体
```

## 2. 方法引用

方法引用是 Lambda 的简写，四种形式：

```java
// 1) 静态方法引用  ClassName::staticMethod
Function<String, Integer> f1 = Integer::parseInt;

// 2) 实例方法引用  instance::method
String str = "hello";
Supplier<Integer> f2 = str::length;

// 3) 任意对象的实例方法引用  ClassName::method
Function<String, String> f3 = String::toLowerCase;

// 4) 构造方法引用  ClassName::new
Supplier<List<String>> f4 = ArrayList::new;
```

在 Stream 中使用：

```java
List<String> upper = names.stream()
        .map(String::toUpperCase)
        .collect(Collectors.toList());
```

## 3. 函数式接口

只能有一个抽象方法的接口（可有多个默认/静态方法），可配合 Lambda 使用。核心定义在 `java.util.function` 包：

| 接口 | 方法签名 | 说明 |
| --- | --- | --- |
| `Predicate<T>` | `boolean test(T t)` | 断言 |
| `Function<T, R>` | `R apply(T t)` | 转换 |
| `Consumer<T>` | `void accept(T t)` | 消费 |
| `Supplier<T>` | `T get()` | 提供 |
| `UnaryOperator<T>` | `T apply(T t)` | 一元运算 |

```java
Predicate<Integer> isEven = n -> n % 2 == 0;
List<Integer> evens = Arrays.asList(1, 2, 3, 4).stream()
        .filter(isEven)
        .collect(Collectors.toList());   // [2, 4]

Function<String, Integer> len = String::length;
int size = len.apply("hello");           // 5
```

自定义函数式接口用 `@FunctionalInterface` 校验：

```java
@FunctionalInterface
public interface Converter<F, T> {
    T convert(F from);
}
```

## 4. Stream API

对集合进行声明式的链式操作（筛选、转换、聚合），支持惰性求值与并行。分为中间操作（返回 Stream，惰性）与终端操作（产生结果）。

```java
List<String> result = Arrays.asList("alice", "bob", "charlie", "david").stream()
        .filter(s -> s.length() > 3)          // 过滤
        .map(s -> s.substring(0, 1).toUpperCase() + s.substring(1))  // 转换
        .distinct()                           // 去重
        .sorted()                             // 排序
        .collect(Collectors.toList());        // 收集：["Alice", "Charlie", "David"]
```

归约与聚合：

```java
int sum = IntStream.rangeClosed(1, 100).sum();          // 5050
int sum2 = IntStream.rangeClosed(1, 100).reduce(0, Integer::sum);

Optional<Integer> max = Arrays.asList(3, 1, 4, 1, 5).stream()
        .max(Integer::compareTo);
```

分组与分区：

```java
Map<Integer, List<String>> byLength = names.stream()
        .collect(Collectors.groupingBy(String::length));

Map<Boolean, List<Integer>> partition = Arrays.asList(1, 2, 3, 4).stream()
        .collect(Collectors.partitioningBy(n -> n % 2 == 0));
```

其他常用操作：

```java
// flatMap：一对多展平
List<List<String>> nested = ...;
List<String> flat = nested.stream().flatMap(Collection::stream).collect(Collectors.toList());

// 并行流
long count = names.parallelStream().filter(s -> s.startsWith("A")).count();
```

## 5. Optional

用显式容器类型替代 `null` 传值，减少 `NullPointerException` 与样板式判空。

```java
Optional<String> opt = Optional.ofNullable(findByName("Alice"));

// 取值：三选一
String a = opt.orElse("default");            // 总是求值
String b = opt.orElseGet(() -> loadDefault()); // 惰性求值
String c = opt.orElseThrow(() -> new IllegalArgumentException("missing"));

// 链式处理
String upper = Optional.ofNullable(user)
        .map(User::getName)                  // 相当于 null 时跳过
        .map(String::toUpperCase)
        .orElse("UNKNOWN");

// 判断与消费
opt.ifPresent(name -> System.out.println(name));
boolean has = opt.isPresent();
```

## 6. 接口默认方法与静态方法

接口可以有带实现的 `default` 方法与 `static` 方法，解决已有接口升级时的兼容性问题。

```java
public interface Payable {
    default BigDecimal tax() {
        return BigDecimal.ZERO;
    }

    default BigDecimal payable(BigDecimal base) {
        return base.add(tax());
    }

    static Payable free() {
        return new Payable() {};   // 匿名实现
    }
}
```

多接口 default 冲突时必须显式重写：

```java
class C implements Payable, Discountable {
    @Override
    public BigDecimal tax() {
        return Payable.super.tax();   // 显式指定调用哪个接口
    }
}
```

## 7. 新日期时间 API（java.time）

取代设计缺陷的 `Date` / `Calendar`，核心类均不可变、线程安全。

```java
LocalDate date = LocalDate.of(2026, 9, 28);
LocalDate nextWeek = date.plusWeeks(1);
boolean sameMonth = date.getMonth() == Month.SEPTEMBER;

LocalTime time = LocalTime.of(14, 30, 0);
LocalDateTime dateTime = LocalDateTime.of(date, time);

// 时区
ZonedDateTime tokyo = dateTime.atZone(ZoneId.of("Asia/Tokyo"));

// 时长计算
Duration d = Duration.between(LocalTime.of(9), LocalTime.of(10, 30));  // PT1H30M
Period p = Period.between(date, nextWeek);                              // P7D

// 格式化
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
String text = dateTime.format(fmt);           // "2026-09-28 14:30:00"
LocalDate parsed = LocalDate.parse("2026-09-28");
```

## 8. CompletableFuture

异步编程增强，支持编排、组合、回调，弥补 `Future` 只能 `get()` 阻塞等待的不足。

```java
CompletableFuture<String> future = CompletableFuture
        .supplyAsync(() -> queryUser(id))          // 异步执行
        .thenApply(User::getName)                  // -> CompletableFuture<String>
        .thenCompose(name -> queryOrders(name))    // 串联另一个异步操作（扁平化）
        .exceptionally(e -> "fallback");           // 异常兜底

// 两个任务都完成后合并结果
CompletableFuture<String> combined = future.thenCombine(
        loadConfig(), (userPart, config) -> userPart + ":" + config);

// 等待全部完成
CompletableFuture.allOf(f1, f2, f3).join();
```

## 9. 其他改进

- **Base64**：`java.util.Base64` 提供编解码工具，替代手写实现。
- **HashMap**：内部优化——链表长度达 8 时转为红黑树（树化），且此时容量至少扩到 64，避免大量碰撞时性能崩塌。
- **并行排序**：`Arrays.parallelSort()`。
- **永久代（PermGen）移除**：类的元数据改存到元空间（Metaspace），使用本地内存而非堆内存。
- **Nashorn JavaScript 引擎（JEP 174）**：JDK 内置的 JavaScript 引擎，可通过 `javax.script` 调用，也可用命令行工具 `jjs`（JDK 15 已移除）。
  ```java
  ScriptEngine engine = new ScriptEngineManager().getEngineByName("nashorn");
  System.out.println(engine.eval("'hello ' + 'world'"));   // hello world
  ```
- **类型注解（JEP 104）**：注解可以写在类型使用处（`ElementType.TYPE_USE`），例如 `List<@NonNull String>`，配合 Checker Framework 等工具做编译期静态检查。
- **重复注解（JEP 120）**：同一注解可在同一元素上写多次；容器注解用 `@Repeatable` 声明。
  ```java
  @Repeatable(Schedules.class)
  @interface Schedule { String day(); }

  @Schedule(day = "MON")
  @Schedule(day = "FRI")
  class Meeting { }
  ```
- **运行时参数名（JEP 118）**：用 `javac -parameters` 编译后，反射可通过 `Parameter.getName()` 拿到真实形参名，不再只有 `arg0`。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（补 Nashorn、类型注解、重复注解、运行时参数名四项 JEP 174 / 104 / 120 / 118）。
