---
created: 2026-09-28
updated: 2026-09-28
tags:
  - Java
  - Records
  - Sealed
  - 模式匹配
status: 已完成
---

# Java 12-17 新增特性

> 摘要：Java 12 ~ 17 是「语法现代化」的高峰期：switch 表达式、文本块、records、sealed、instanceof 模式匹配相继从预览走向正式，17 更是继 8、11 之后的又一个 LTS。本篇按版本分节，标注每个特性的预览/正式状态与 JEP 编号。
>
> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。

## 一、Java 12（2019-03-19）

### 1. switch 表达式（预览，JEP 325）

switch 首次从「语句」扩展为「表达式」，用 `->` 替代 `break`，避免忘写 break 导致的贯穿 bug。

```java
// 旧写法
String result;
switch (day) {
    case "MON":
    case "TUE":
        result = "work";
        break;
    default:
        result = "rest";
}

// Java 12 预览（-> 形式，无贯穿）
result = switch (day) {
    case "MON", "TUE", "WED", "THU", "FRI" -> "work";
    case "SAT", "SUN"                       -> "rest";
    default                                 -> "unknown";
};
```

> 13 起可用 `yield` 从代码块返回值（JEP 354 第二轮预览）；[14 正式定型（JEP 361）](#1-switch-表达式正式jep-361)。

### 2. Teeing 收集器

把一个流的元素「分流给两个收集器，再合并结果」。

```java
List<Integer> nums = Arrays.asList(1, 2, 3, 4, 5);
var stats = nums.stream().collect(
        Collectors.teeing(
                Collectors.maxBy(Integer::compareTo),
                Collectors.minBy(Integer::compareTo),
                (max, min) -> "max=" + max.orElse(0) + ", min=" + min.orElse(0)));
// "max=5, min=1"
```

### 3. 其他

- `String.indent(n)`、`String.transform(f)`
- 紧凑数字格式：`NumberFormat.getCompactNumberInstance(Locale.CHINA, NumberFormat.Style.SHORT)` → `1.2万`。
- **动态 CDS 归档（JEP 350）**：CDS 即 Class Data Sharing（类数据共享），把类的元数据预先打包，让 JVM 启动时不必重新处理；动态模式下应用运行时自动生成归档，加速下次启动。

## 二、Java 13（2019-09-17）

### 文本块（预览，JEP 355）

用三个双引号 `"""` 包裹多行字符串，自动处理换行与缩进，告别 `\n` 拼接和转义。

```java
// 旧写法
String json = "{\n" +
              "  \"name\": \"Alice\",\n" +
              "  \"age\": 18\n" +
              "}";

// Java 13 预览
json = """
        {
          "name": "Alice",
          "age": 18
        }
        """;
```

> 13 引入（预览），14 第二轮预览并新增两个转义序列：`\s` 与行尾反斜杠续行（JEP 368），[15 正式（JEP 378）](#1-文本块正式jep-378)。

## 三、Java 14（2020-03-17）

### 1. switch 表达式正式（JEP 361）

```java
int numCode = switch (letter) {
    case 'A', 'B', 'C' -> 1;
    case 'X', 'Y', 'Z' -> 2;
    default            -> 0;
};
```

### 2. Records（预览，JEP 359）

不可变的「数据载体」类，自动生成构造器、`equals` / `hashCode` / `toString` 与访问器。

```java
record Point(int x, int y) {}

Point p = new Point(3, 4);
p.x();              // 访问器方法名是 x()，不是 getX()
p.y();
p.toString();       // "Point[x=3, y=4]"
p.equals(new Point(3, 4));   // true

// 紧凑构造器：校验逻辑
record Age(int value) {
    Age {                       // 注意：不能写修饰符与参数列表
        if (value < 0 || value > 150) {
            throw new IllegalArgumentException("invalid age: " + value);
        }
    }
}
```

### 3. Helpful NullPointerExceptions（JEP 358）

NPE 异常信息直接指出是哪个变量为 null。

```java
user.getAddress().getCity().getName();
// 旧：NullPointerException
// 新：Cannot invoke "Address.getCity()" because the return value of "User.getAddress()" is null
```

无需开关，所有 NPE 默认生效（`-XX:+ShowCodeDetailsInExceptionMessages` 可关闭）。

### 4. Pattern Matching for instanceof（预览，JEP 305）

`instanceof` 同时完成类型判定与强转、变量绑定。

```java
// 旧写法
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// Java 14 预览
if (obj instanceof String s) {
    System.out.println(s.length());
}
```

> 15 第二轮预览（JEP 375），[16 正式（JEP 394）](#2-instanceof-模式匹配正式jep-394)。

### 5. 打包工具 jpackage（孵化，JEP 343）

`jpackage` 工具把应用打包为平台安装包（.exe / .msi / .dmg / .deb），[16 正式（JEP 392）](#4-jpackage-正式jep-392)。

## 四、Java 15（2020-09-15）

### 1. 文本块正式（JEP 378）

```java
String html = """
        <html>
            <body><p>hello</p></body>
        </html>
        """;

// 行尾反斜杠：去掉该换行，把下一行直接拼接上来
String sql = """
        SELECT id, name \
        FROM user
        """;          // "SELECT id, name FROM user\n"

// \s：字面量空格，不会被“行尾空白剥离”规则吃掉，可用来保留行尾空格
String padded = """
        abc\s
        def""";       // "abc \ndef"（保留了 abc 后面的空格）
```

### 2. Sealed 类（预览，JEP 360）

显式限制哪些类/接口可以继承自己，与 `permits`、`non-sealed`、`sealed` 配合，让编译器知道继承体系的全集（配合模式匹配 switch 非常有用）。

```java
public sealed interface Shape
        permits Circle, Rectangle, Triangle {}

final class Circle implements Shape {
    final double radius;
    Circle(double radius) { this.radius = radius; }
}

final class Rectangle implements Shape {
    final double width, height;
    Rectangle(double width, double height) { this.width = width; this.height = height; }
}

// 不想被约束？用 non-sealed，继承链在此处重新变为开放
non-sealed class Triangle implements Shape {}
```

> 约束：被许可的子类必须与父类同包/同模块，且只能是 `final`、`sealed`、`non-sealed` 三者之一。16 第二轮预览（JEP 397），[17 正式（JEP 409）](#1-sealed-正式jep-409)。

### 3. 其他

- **隐藏类（Hidden Classes，JEP 371）**：运行时动态生成、不可被常规类加载器发现，供 Lambda/代理等框架使用。
- 移除 Nashorn JS 引擎（15）；移除 RMI Activation 系为 17（见 [17 移除与清理](#3-移除与清理)）。

## 五、Java 16（2021-03-16）

### 1. Records 正式（JEP 395）

```java
record User(String name, int age) {}

// record 可以实现接口、但不能继承其他类（隐式 extends java.lang.Record）
record Student(String name, int age) implements Person {
    // 可以定义额外方法与静态字段
    String greeting() { return "hi, " + name; }
}
```

### 2. instanceof 模式匹配正式（JEP 394）

预览标记移除，正式可用。

### 3. Stream.toList()

`Stream.toList()` 成为 `collect(Collectors.toList())` 的便捷替代，返回不可修改的列表：

```java
List<String> list = names.stream()
        .filter(n -> n.length() > 3)
        .toList();      // 不可变（与 Collectors.toList() 的可变结果不同）
```

### 4. jpackage 正式（JEP 392）

```bash
jpackage --name myapp --input lib --main-jar app.jar --type app-image
```

### 5. 其他

- **强封装 JDK 内部 API**（JEP 396）：默认拒绝反射访问非公开内部 API，`--illegal-access` 参数不再默认开启（17 彻底移除该参数）。
- **基于嵌套的访问控制（Nest-Based Access Control）**：同巢类间私有成员访问不再依赖访问器合成。

## 六、Java 17（2021-09-14，LTS）

### 1. Sealed 正式（JEP 409）

```java
public sealed interface Shape
        permits Circle, Rectangle, Triangle {}

record Circle(double r) implements Shape {}
record Rectangle(double w, double h) implements Shape {}
record Triangle(double base, double height) implements Shape {}

static double area(Shape s) {
    return switch (s) {               // 编译器知道 Shape 只有三种，default 可省略
        case Circle c      -> Math.PI * c.r() * c.r();
        case Rectangle r   -> r.w() * r.h();
        case Triangle t    -> 0.5 * t.base() * t.height();
    };
}
```

### 2. Pattern Matching for switch（预览，JEP 406）

switch 支持对任意类型做模式匹配，含守卫条件（`when`）：

```java
static String classify(Object obj) {
    return switch (obj) {
        case null                 -> "null";
        case Integer i when i > 0 -> "正整数 " + i;
        case Integer i            -> "整数 " + i;
        case String s             -> "字符串[" + s + "]";
        case int[] arr            -> "数组，长度 " + arr.length;
        default                   -> "其他";
    };
}
```

> 18 第二轮预览（JEP 420），21 正式（JEP 441）。

### 3. 移除与清理

- **移除 RMI Activation**（JEP 407）。
- **移除实验性 AOT/JIT 编译器**（JEP 410）。AOT = Ahead-Of-Time（提前编译），JIT = Just-In-Time（边运行边编译）；此处指 JDK 11 引入的实验性 Graal 编译器，17 起彻底移除。
- **上下文反序列化过滤器**（JEP 415）。
- **恢复「始终严格」浮点语义**（默认浮点计算不再受 `strictfp` 控制、始终严格）。

### 4. LTS 升级提示

17 相比 11 的主要不兼容点：强封装 JDK 内部 API（`--add-opens` 仅临时开）、GC（垃圾收集）默认参数调整、移除实验特性。

## 更新记录

- 2026-09-28：初稿，覆盖 Java 12 ~ 17，JEP 状态已对照 openjdk.org 核实。
