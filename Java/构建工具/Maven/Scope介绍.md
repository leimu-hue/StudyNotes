---
创建日期: 2026-05-20
更新时间: 2026-05-20
标签:
  - Maven
  - Java
  - 依赖管理
状态: 已完成
---

# Maven `<scope>` 标签介绍

> 本文介绍 Maven `pom.xml` 中依赖 `<dependency>` 的 `<scope>` 取值，用于控制依赖在编译、测试、运行各阶段的可见性与传递行为。

## 一、作用概述

`<scope>` 决定了一个依赖在 Maven 构建的三个 classpath 中是否可见：

| classpath | 说明 |
| --- | --- |
| compile classpath | 编译主源码（`src/main/java`）时可用 |
| test classpath | 编译与运行测试代码（`src/test/java`）时可用 |
| runtime classpath | 运行主代码时可用（不需要出现在编译期） |

`<scope>` 还影响**传递性依赖**：A 依赖 B，B 依赖 C，C 的 scope 决定 A 是否能间接拿到 C。

## 二、六种取值详解

### 1. `compile`（默认）

- 三个 classpath 全部可见。
- 可参与打包（进入 `target/*.jar` 的依赖或 fat jar）。
- 传递性依赖会继续向下传递。

```xml
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.14.0</version>
    <!-- 不写 scope 即为 compile -->
</dependency>
```

### 2. `provided`

- 编译期可见，测试期可见，**运行期不可见**（容器已提供）。
- 不参与打包，不会随应用发布。
- 典型场景：`servlet-api`、`jsp-api`、`lombok`、Spring Boot 的 `spring-boot-starter` 开发期部分依赖。

```xml
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <version>6.0.0</version>
    <scope>provided</scope>
</dependency>
```

> 注意：`provided` 依赖**不会传递**给依赖方——如果库 A 以 `provided` 引入 X，那么依赖 A 的工程不会自动获得 X。

### 3. `runtime`

- 编译期**不可见**（源码不能 `import` 它），测试与运行期可见。
- 参与打包。
- 典型场景：JDBC 驱动（代码只依赖 `java.sql` 接口，驱动在运行时提供）、SLF4J 的具体实现绑定。

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>8.4.0</version>
    <scope>runtime</scope>
</dependency>
```

### 4. `test`

- 仅测试代码可见（编译 + 运行测试）。
- 不参与打包，不参与传递。
- 典型场景：JUnit、Mockito、Testcontainers。

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.2</version>
    <scope>test</scope>
</dependency>
```

### 5. `system`

- 与 `provided` 类似：编译期可见、运行期不可见、不参与打包。
- 区别：依赖不是从仓库解析，而是指向**本地文件系统**的 jar，必须配合 `<systemPath>` 使用。
- 已被 Maven 官方标记为**不推荐**，尽量用 `install:install-file` 装入本地仓库后按普通依赖引用。

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>local-lib</artifactId>
    <version>1.0.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/lib/local-lib.jar</systemPath>
</dependency>
```

### 6. `import`

- 只能用在 `<dependencyManagement>` 中，用于**导入 BOM**（Bill of Materials），统一管理依赖版本。
- 不影响 classpath（本身不参与编译/运行），只把对方 pom 中的版本与仲裁信息拉进来。

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.3.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

## 三、对照速查表

| scope | compile | test | runtime | 参与打包 | 可传递 | 典型用途 |
| --- | :-: | :-: | :-: | :-: | :-: | --- |
| `compile`（默认） | ✅ | ✅ | ✅ | ✅ | ✅ | 普通业务依赖 |
| `provided` | ✅ | ✅ | ❌ | ❌ | ❌ | 容器/编译期提供（servlet-api、lombok） |
| `runtime` | ❌ | ✅ | ✅ | ✅ | ✅ | JDBC 驱动、日志实现 |
| `test` | ❌ | ✅ | ❌ | ❌ | ❌ | JUnit、Mockito |
| `system` | ✅ | ✅ | ❌ | ❌ | ❌ | 本地 jar（不推荐） |
| `import` | — | — | — | — | — | 导入 BOM，仅限 dependencyManagement |

## 四、常见组合示例

```xml
<dependencies>
    <!-- 业务代码直接使用：默认 compile -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.32</version>
        <scope>provided</scope>
    </dependency>

    <!-- 运行时才需要 -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version>8.4.0</version>
        <scope>runtime</scope>
    </dependency>

    <!-- 只在测试用 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

## 五、常见误区

1. **`provided` ≠ 不需要**：编译时必须在 classpath 上，否则源码编译报错；只是发布时由运行环境提供。
2. **`runtime` 不能在代码里 import**：编译期看不到，写了 `import com.mysql...` 会编译失败。
3. **`test`/`provided` 依赖不会传递**：下游工程拿不到，需要时下游要自行声明。
4. **`import` 只管版本不管可用性**：它不会把依赖"加进来"，只是引入版本管理信息。
5. **scope 与 `<optional>` 不同**：`optional=true` 表示"传递给下游但下游不自动启用"，与 scope 是两个独立维度，可组合使用。

## 六、结论与待办

- 日常 90% 的依赖不写 scope 即可（`compile`）；重点区分 `provided`、`runtime`、`test` 三者。
- 排查"运行时 ClassNotFound / 编译期找不到类"时，先用 `mvn dependency:tree -Dscope=运行时` 检查 scope 是否配错。

## 更新记录

- 2026-05-20：初版创建。
