---
created: 2026-09-28
updated: 2026-09-28
tags:
  - Java
  - Java14
  - Records
status: 已完成
---

# Java 14 新增特性

> 摘要：Java 14（2020-03-17）：switch 表达式转正，records 与 instanceof 模式匹配首次预览，NPE 报错信息变友好。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. switch 表达式正式（JEP 361）

```java
int numCode = switch (letter) {
    case 'A', 'B', 'C' -> 1;
    case 'X', 'Y', 'Z' -> 2;
    default            -> 0;
};
```

## 2. Records（预览，JEP 359）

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

## 3. Helpful NullPointerExceptions（JEP 358）

NPE 异常信息直接指出是哪个变量为 null。

```java
user.getAddress().getCity().getName();
// 旧：NullPointerException
// 新：Cannot invoke "Address.getCity()" because the return value of "User.getAddress()" is null
```

无需开关，所有 NPE 默认生效（`-XX:+ShowCodeDetailsInExceptionMessages` 可关闭）。

## 4. Pattern Matching for instanceof（预览，JEP 305）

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

> 15 第二轮预览（JEP 375），[16 正式（JEP 394）](<Java 16 Features.md#2-instanceof-模式匹配正式jep-394>)。

## 5. 打包工具 jpackage（孵化，JEP 343）

`jpackage` 工具把应用打包为平台安装包（.exe / .msi / .dmg / .deb），[16 正式（JEP 392）](<Java 16 Features.md#4-jpackage-正式jep-392>)。