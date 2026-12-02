---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html
status: 已完成
---

# ETL 管道 (ETL Pipeline)

> 原文：https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **`TokenTextSplitter` 新增可选的块重叠**：`TokenTextSplitter.builder().withChunkOverlap(int)` 让每个块以上一个块的最后若干 token 开头，块边界附近的文本至少在某个块中完整。默认重叠为 `0`（行为不变）；重叠必须 ≥ 0 且小于块大小；覆盖 `doSplit(String, int)` 的子类需改调 `doSplit(String, int, int)` 才能生效。
> - **（2.0.3）`TikaDocumentReader` 文本提取上限**：最多提取 `DEFAULT_MAX_CHARACTERS`（10,000,000）字符，超出抛 `IllegalStateException`；可传显式上限或 `-1` 恢复旧行为。

提取、转换和加载（Extract, Transform, and Load，ETL）框架是检索增强生成（RAG）用例中数据处理的骨干。

ETL 管道编排从原始数据源到结构化向量存储的流动过程，确保数据处于最适合 AI 模型检索的格式。

RAG 用例通过从一批数据中检索相关信息来增强生成式模型的能力，从而提升生成输出的质量与相关性。

## API 概览 (API Overview)

ETL 管道负责创建、转换和存储 `Document` 实例。

![Spring AI 消息 API](https://docs.spring.io/spring-ai/reference/_images/spring-ai-document1-api.jpg)

`Document` 类包含文本、元数据，并可选择性地包含图像、音频和视频等附加媒体类型。

ETL 管道有三个主要组件：

- 实现 `Supplier<List<Document>>` 的 `DocumentReader`
- 实现 `Function<List<Document>, List<Document>>` 的 `DocumentTransformer`
- 实现 `Consumer<List<Document>>` 的 `DocumentWriter`

`Document` 类的内容是在 `DocumentReader` 的帮助下从 PDF、文本文件和其他文档类型创建出来的。

要构建一个简单的 ETL 管道，你可以把每种类型的一个实例串联起来。

![ETL 管道](https://docs.spring.io/spring-ai/reference/_images/etl-pipeline.jpg)

假设我们有如下这三个 ETL 类型的实例：

- `PagePdfDocumentReader`，`DocumentReader` 的一个实现
- `TokenTextSplitter`，`DocumentTransformer` 的一个实现
- `VectorStore`，`DocumentWriter` 的一个实现

要把数据基本加载到向量数据库中以配合检索增强生成模式使用，请使用以下 Java 函数式风格的代码。

```java
vectorStore.accept(tokenTextSplitter.apply(pdfReader.get()));
```

或者，你也可以使用在领域上更具表现力的方法名：

```java
vectorStore.write(tokenTextSplitter.split(pdfReader.read()));
```

## ETL 接口 (ETL Interfaces)

ETL 管道由以下接口及其实现构成。详细的 ETL 类图见 [ETL 类图](#etl-类图-etl-class-diagram)一节。

### DocumentReader

提供来自多种来源的文档。

```java
public interface DocumentReader extends Supplier<List<Document>> {

    default List<Document> read() {
		return get();
	}
}
```

### DocumentTransformer

作为处理工作流的一部分，对一批文档进行转换。

```java
public interface DocumentTransformer extends Function<List<Document>, List<Document>> {

    default List<Document> transform(List<Document> transform) {
		return apply(transform);
	}
}
```

### DocumentWriter

管理 ETL 流程的最后阶段，为文档存储做准备。

```java
public interface DocumentWriter extends Consumer<List<Document>> {

    default void write(List<Document> documents) {
		accept(documents);
	}
}
```

### ETL 类图 (ETL Class Diagram)

以下类图展示了 ETL 的各个接口与实现。

![ETL 类图](https://docs.spring.io/spring-ai/reference/_images/etl-class-diagram.jpg)

## 文档读取器 (DocumentReaders)

> **警告**：下文描述的大多数 `DocumentReader` 与 `DocumentWriter` 实现都是通过 `Resource` 或资源模式构造的，并在内部使用 `DefaultResourceLoader` 或其变体来访问存储。应当注意不要直接使用用户提供的 URL 来构造这类实例，因为这存在安全隐患。

### JSON

`JsonReader` 处理 JSON 文档，把它们转换为 `Document` 对象列表。

#### 示例 (Example)

```java
@Component
class MyJsonReader {

	private final Resource resource;

    MyJsonReader(@Value("classpath:bikes.json") Resource resource) {
        this.resource = resource;
    }

	List<Document> loadJsonAsDocuments() {
        JsonReader jsonReader = new JsonReader(this.resource, "description", "content");
        return jsonReader.get();
	}
}
```

#### 构造器选项 (Constructor Options)

`JsonReader` 提供若干构造器选项：

1. `JsonReader(Resource resource)`
2. `JsonReader(Resource resource, String... jsonKeysToUse)`
3. `JsonReader(Resource resource, JsonMetadataGenerator jsonMetadataGenerator, String... jsonKeysToUse)`

#### 参数 (Parameters)

- `resource`：指向 JSON 文件的 Spring `Resource` 对象。
- `jsonKeysToUse`：JSON 中应作为结果 `Document` 对象文本内容使用的键数组。
- `jsonMetadataGenerator`：可选的 `JsonMetadataGenerator`，用于为每个 `Document` 创建元数据。

#### 行为 (Behavior)

`JsonReader` 按如下方式处理 JSON 内容：

- 它既能处理 JSON 数组，也能处理单个 JSON 对象。
- 对于每个 JSON 对象（无论位于数组中还是单个对象）：
  - 它根据指定的 `jsonKeysToUse` 提取内容。
  - 如果未指定任何键，则使用整个 JSON 对象作为内容。
  - 它使用所提供的 `JsonMetadataGenerator`（若未提供则使用空的生成器）生成元数据。
  - 它用提取出的内容和元数据创建 `Document` 对象。

#### 使用 JSON Pointer (Using JSON Pointers)

`JsonReader` 现在支持使用 JSON Pointer 检索 JSON 文档的特定部分。该特性让你能够轻松地从复杂的 JSON 结构中提取嵌套数据。

##### `get(String pointer)` 方法

```java
public List<Document> get(String pointer)
```

该方法允许你使用 JSON Pointer 检索 JSON 文档的特定部分。

###### 参数 (Parameters)

- `pointer`：一个 JSON Pointer 字符串（按照 RFC 6901 定义），用于定位 JSON 结构中期望的元素。

###### 返回值 (Return Value)

- 返回一个 `List<Document>`，其中包含由指针所定位的 JSON 元素解析出的文档。

###### 行为 (Behavior)

- 该方法使用所提供的 JSON Pointer 导航到 JSON 结构中的特定位置。
- 如果指针有效且指向一个存在的元素：
  - 对于 JSON 对象：返回包含单个 Document 的列表。
  - 对于 JSON 数组：返回 Document 列表，数组中每个元素对应一个。
- 如果指针无效或指向不存在的元素，则抛出 `IllegalArgumentException`。

###### 示例 (Example)

```java
JsonReader jsonReader = new JsonReader(resource, "description");
List<Document> documents = this.jsonReader.get("/store/books/0");
```

#### 示例 JSON 结构 (Example JSON Structure)

```json
[
  {
    "id": 1,
    "brand": "Trek",
    "description": "A high-performance mountain bike for trail riding."
  },
  {
    "id": 2,
    "brand": "Cannondale",
    "description": "An aerodynamic road bike for racing enthusiasts."
  }
]
```

在这个示例中，如果 `JsonReader` 把 `"description"` 配置为 `jsonKeysToUse`，它就会创建内容为数组中每辆自行车 "description" 字段值的 `Document` 对象。

#### 说明 (Notes)

- `JsonReader` 使用 Jackson 进行 JSON 解析。
- 它通过为数组使用流式处理，能够高效地处理大型 JSON 文件。
- 如果在 `jsonKeysToUse` 中指定了多个键，内容将是这些键对应值的拼接。
- 该读取器很灵活，通过定制 `jsonKeysToUse` 与 `JsonMetadataGenerator`，可以适配各种 JSON 结构。

### 文本 (Text)

`TextReader` 处理纯文本文档，把它们转换为 `Document` 对象列表。

#### 示例 (Example)

```java
@Component
class MyTextReader {

    private final Resource resource;

    MyTextReader(@Value("classpath:text-source.txt") Resource resource) {
        this.resource = resource;
    }

	List<Document> loadText() {
		TextReader textReader = new TextReader(this.resource);
		textReader.getCustomMetadata().put("filename", "text-source.txt");

		return textReader.read();
    }
}
```

#### 构造器选项 (Constructor Options)

`TextReader` 提供两个构造器选项：

1. `TextReader(String resourceUrl)`
2. `TextReader(Resource resource)`

#### 参数 (Parameters)

- `resourceUrl`：表示要读取资源 URL 的字符串。
- `resource`：指向文本文件的 Spring `Resource` 对象。

#### 配置 (Configuration)

- `setCharset(Charset charset)`：设置读取文本文件所使用的字符集。默认为 UTF-8。
- `getCustomMetadata()`：返回一个可变的 map，你可以向其中添加文档的自定义元数据。

#### 行为 (Behavior)

`TextReader` 按如下方式处理文本内容：

- 它把文本文件的全部内容读入单个 `Document` 对象。
- 文件内容成为 `Document` 的内容。
- 元数据会被自动添加到 `Document`：
  - `charset`：读取文件所使用的字符集（默认："UTF-8"）。
  - `source`：源文本文件的文件名。
- 通过 `getCustomMetadata()` 添加的任何自定义元数据都会被包含在 `Document` 中。

#### 说明 (Notes)

- `TextReader` 会把整个文件内容读入内存，因此可能不适合非常大的文件。
- 如果你需要把文本切分为更小的分块，可以在读取文档之后使用 `TokenTextSplitter` 这样的文本切分器：

```java
List<Document> documents = textReader.get();
List<Document> splitDocuments = TokenTextSplitter.builder().build().apply(this.documents);
```

- 该读取器使用 Spring 的 `Resource` 抽象，因此可以从多种来源读取（classpath、文件系统、URL 等）。
- 可以使用 `getCustomMetadata()` 方法为读取器创建的所有文档添加自定义元数据。

### HTML（JSoup）(HTML (JSoup))

`JsoupDocumentReader` 使用 JSoup 库处理 HTML 文档，把它们转换为 `Document` 对象列表。

#### 依赖 (Dependencies)

使用 Maven 或 Gradle 向项目添加依赖。

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-jsoup-document-reader</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-jsoup-document-reader'
}
```

#### 示例 (Example)

```java
@Component
class MyHtmlReader {

    private final Resource resource;

    MyHtmlReader(@Value("classpath:/my-page.html") Resource resource) {
        this.resource = resource;
    }

    List<Document> loadHtml() {
        JsoupDocumentReaderConfig config = JsoupDocumentReaderConfig.builder()
            .selector("article p") // Extract paragraphs within <article> tags
            .charset("ISO-8859-1")  // Use ISO-8859-1 encoding
            .includeLinkUrls(true) // Include link URLs in metadata
            .metadataTags(List.of("author", "date")) // Extract author and date meta tags
            .additionalMetadata("source", "my-page.html") // Add custom metadata
            .build();

        JsoupDocumentReader reader = new JsoupDocumentReader(this.resource, config);
        return reader.get();
    }
}
```

`JsoupDocumentReaderConfig` 让你可以自定义 `JsoupDocumentReader` 的行为：

- `charset`：指定 HTML 文档的字符编码（默认为 "UTF-8"）。
- `selector`：一个 JSoup CSS 选择器，用于指定从哪些元素中提取文本（默认为 "body"）。
- `separator`：用于连接来自多个被选中元素的文本的字符串（默认为 "\n"）。
- `allElements`：若为 `true`，则提取 `<body>` 元素中的所有文本，忽略 `selector`（默认为 `false`）。
- `groupByElement`：若为 `true`，则为 `selector` 匹配的每个元素分别创建一个 `Document`（默认为 `false`）。
- `includeLinkUrls`：若为 `true`，则提取绝对链接 URL 并加入元数据（默认为 `false`）。
- `metadataTags`：要从中提取内容的 `<meta>` 标签名列表（默认为 `["description", "keywords"]`）。
- `additionalMetadata`：允许你为所有创建的 `Document` 对象添加自定义元数据。

#### 示例文档：my-page.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Web Page</title>
    <meta name="description" content="A sample web page for Spring AI">
    <meta name="keywords" content="spring, ai, html, example">
    <meta name="author" content="John Doe">
    <meta name="date" content="2024-01-15">
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Welcome to My Page</h1>
    </header>
    <nav>
        <ul>
            <li><a href="/">Home</a></li>
            <li><a href="/about">About</a></li>
        </ul>
    </nav>
    <article>
        <h2>Main Content</h2>
        <p>This is the main content of my web page.</p>
        <p>It contains multiple paragraphs.</p>
        <a href="https://www.example.com">External Link</a>
    </article>
    <footer>
        <p>&copy; 2024 John Doe</p>
    </footer>
</body>
</html>
```

行为：

`JsoupDocumentReader` 处理 HTML 内容，并根据配置创建 `Document` 对象：

- `selector` 决定使用哪些元素进行文本提取。
- 若 `allElements` 为 `true`，`<body>` 内的所有文本会被提取到单个 `Document` 中。
- 若 `groupByElement` 为 `true`，每个匹配 `selector` 的元素都会创建一个单独的 `Document`。
- 若 `allElements` 与 `groupByElement` 都不为 `true`，则所有匹配 `selector` 的元素文本会用 `separator` 连接起来。
- 文档标题、指定 `<meta>` 标签的内容，以及（可选的）链接 URL 会被加入 `Document` 元数据。
- 用于解析相对链接的 base URI 会从 URL 资源中提取。

该读取器保留被选中元素的文本内容，但会移除其中的所有 HTML 标签。

### Markdown

`MarkdownDocumentReader` 处理 Markdown 文档，把它们转换为 `Document` 对象列表。

#### 依赖 (Dependencies)

使用 Maven 或 Gradle 向项目添加依赖。

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-markdown-document-reader</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-markdown-document-reader'
}
```

#### 示例 (Example)

```java
@Component
class MyMarkdownReader {

    private final Resource resource;

    MyMarkdownReader(@Value("classpath:code.md") Resource resource) {
        this.resource = resource;
    }

    List<Document> loadMarkdown() {
        MarkdownDocumentReaderConfig config = MarkdownDocumentReaderConfig.builder()
            .withHorizontalRuleCreateDocument(true)
            .withIncludeCodeBlock(false)
            .withIncludeBlockquote(false)
            .withAdditionalMetadata("filename", "code.md")
            .build();

        MarkdownDocumentReader reader = new MarkdownDocumentReader(this.resource, config);
        return reader.get();
    }
}
```

`MarkdownDocumentReaderConfig` 让你可以自定义 MarkdownDocumentReader 的行为：

- `horizontalRuleCreateDocument`：设为 `true` 时，Markdown 中的水平分隔线会创建新的 `Document` 对象。
- `includeCodeBlock`：设为 `true` 时，代码块会被包含在与周围文本相同的 `Document` 中。为 `false` 时，代码块会创建单独的 `Document` 对象。
- `includeBlockquote`：设为 `true` 时，引用块会被包含在与周围文本相同的 `Document` 中。为 `false` 时，引用块会创建单独的 `Document` 对象。
- `additionalMetadata`：允许你为所有创建的 `Document` 对象添加自定义元数据。

#### 示例文档：code.md

````markdown
This is a Java sample application:

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

Markdown also provides the possibility to `use inline code formatting throughout` the entire sentence.

---

Another possibility is to set block code without specific highlighting:

```
./mvnw spring-javaformat:apply
```
````

行为：MarkdownDocumentReader 处理 Markdown 内容，并根据配置创建 Document 对象：

- 标题会成为 Document 对象中的元数据。
- 段落会成为 Document 对象的内容。
- 代码块可以被分离到各自的 Document 对象中，也可以与周围文本一起包含。
- 引用块可以被分离到各自的 Document 对象中，也可以与周围文本一起包含。
- 水平分隔线可用于把内容拆分为单独的 Document 对象。

该读取器会在 Document 对象的内容中保留内联代码、列表和文本样式等格式。

### PDF 页 (PDF Page)

`PagePdfDocumentReader` 使用 Apache PdfBox 库解析 PDF 文档。

#### 依赖 (Dependencies)

使用 Maven 或 Gradle 向项目添加依赖。

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-pdf-document-reader</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-pdf-document-reader'
}
```

#### 示例 (Example)

```java
@Component
public class MyPagePdfDocumentReader {

	List<Document> getDocsFromPdf() {

		PagePdfDocumentReader pdfReader = new PagePdfDocumentReader("classpath:/sample1.pdf",
				PdfDocumentReaderConfig.builder()
					.withPageTopMargin(0)
					.withPageExtractedTextFormatter(ExtractedTextFormatter.builder()
						.withNumberOfTopTextLinesToDelete(0)
						.build())
					.withPagesPerDocument(1)
					.build());

		return pdfReader.read();
    }

}
```

### PDF 段落 (PDF Paragraph)

`ParagraphPdfDocumentReader` 使用 PDF 目录（例如 TOC）信息把输入的 PDF 拆分为文本段落，并为每个段落输出一个 `Document`。

> **注意**：并非所有 PDF 文档都包含 PDF 目录。

#### 依赖 (Dependencies)

使用 Maven 或 Gradle 向项目添加依赖。

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-pdf-document-reader</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-pdf-document-reader'
}
```

#### 示例 (Example)

```java
@Component
public class MyPagePdfDocumentReader {

	List<Document> getDocsFromPdfWithCatalog() {

        ParagraphPdfDocumentReader pdfReader = new ParagraphPdfDocumentReader("classpath:/sample1.pdf",
                PdfDocumentReaderConfig.builder()
                    .withPageTopMargin(0)
                    .withPageExtractedTextFormatter(ExtractedTextFormatter.builder()
                        .withNumberOfTopTextLinesToDelete(0)
                        .build())
                    .withPagesPerDocument(1)
                    .build());

	    return pdfReader.read();
    }
}
```

### Tika（DOCX、PPTX、HTML 等）(Tika (DOCX, PPTX, HTML...))

`TikaDocumentReader` 使用 Apache Tika 从多种文档格式中提取文本，例如 PDF、DOC/DOCX、PPT/PPTX 和 HTML。受支持格式的完整列表请参阅 [Tika 文档](https://tika.apache.org/3.1.0/formats.html)。

#### 依赖 (Dependencies)

使用 Maven 或 Gradle 向项目添加依赖。

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-tika-document-reader</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-tika-document-reader'
}
```

#### 示例 (Example)

```java
@Component
class MyTikaDocumentReader {

    private final Resource resource;

    MyTikaDocumentReader(@Value("classpath:/word-sample.docx")
                            Resource resource) {
        this.resource = resource;
    }

    List<Document> loadText() {
        TikaDocumentReader tikaDocumentReader = new TikaDocumentReader(this.resource);
        return tikaDocumentReader.read();
    }
}
```

## 转换器 (Transformers)

### TextSplitter

`TextSplitter` 是一个抽象基类，帮助把文档切分以适配 AI 模型的上下文窗口。

### TokenTextSplitter

`TokenTextSplitter` 是 `TextSplitter` 的一个实现，它基于 token 数量把文本切分成块。它支持可配置的编码类型（例如 `CL100K_BASE`、`P50K_BASE`、`O200K_BASE`），默认使用 `CL100K_BASE`。

#### 用法 (Usage)

##### 基本用法 (Basic Usage)

```java
@Component
class MyTokenTextSplitter {

    public List<Document> splitDocuments(List<Document> documents) {
        TokenTextSplitter splitter = TokenTextSplitter.builder().build();
        return splitter.apply(documents);
    }

    public List<Document> splitCustomized(List<Document> documents) {
        TokenTextSplitter splitter = TokenTextSplitter.builder()
            .withChunkSize(1000)
            .withMinChunkSizeChars(400)
            .withMinChunkLengthToEmbed(10)
            .withMaxNumChunks(5000)
            .withKeepSeparator(true)
            .build();
        return splitter.apply(documents);
    }
}
```

##### 自定义编码类型 (Custom Encoding Type)

你可以配置分词所使用的编码类型。当使用采用不同分词器的模型时，这很有用：

```java
TokenTextSplitter splitter = TokenTextSplitter.builder()
    .withEncodingType(EncodingType.O200K_BASE)
    .withChunkSize(1000)
    .build();
```

##### 自定义标点符号 (Custom Punctuation Marks)

你可以自定义用于把文本切分成具有语义意义的块时所使用的标点符号。这在国际化场景中尤其有用：

```java
@Component
class MyInternationalTextSplitter {

    public List<Document> splitChineseText(List<Document> documents) {
        // Use Chinese punctuation marks
        TokenTextSplitter splitter = TokenTextSplitter.builder()
            .withChunkSize(800)
            .withMinChunkSizeChars(350)
            .withPunctuationMarks(List.of('。', '？', '！', '；'))  // Chinese punctuation
            .build();

        return splitter.apply(documents);
    }

    public List<Document> splitWithCustomMarks(List<Document> documents) {
        // Mix of English and other punctuation marks
        TokenTextSplitter splitter = TokenTextSplitter.builder()
            .withChunkSize(800)
            .withPunctuationMarks(List.of('.', '?', '!', '\n', ';', ':', '。'))
            .build();

        return splitter.apply(documents);
    }
}
```

#### 配置 (Configuration)

使用 `TokenTextSplitter.builder()` 创建实例。所有构造器都已弃用，推荐使用 builder。

#### 参数 (Parameters)

- `encodingType`：要使用的分词器编码类型（默认：`CL100K_BASE`）。支持的取值包括 `CL100K_BASE`、`P50K_BASE` 和 `O200K_BASE`。
- `chunkSize`：每个文本块的目标大小（以 token 计，默认：800）。
- `minChunkSizeChars`：每个文本块的最小大小（以字符计，默认：350）。
- `minChunkLengthToEmbed`：块被纳入所需的最小长度（默认：5）。
- `maxNumChunks`：从一段文本中生成的最大块数（默认：10000）。
- `keepSeparator`：是否在块中保留分隔符（例如换行符）（默认：true）。
- `punctuationMarks`：用作切分句子边界的字符列表（默认：`.`、`?`、`!`、`\n`）。

#### 行为 (Behavior)

`TokenTextSplitter` 按如下方式处理文本内容：

1. 它使用 CL100K_BASE 编码把输入文本编码为 token。
2. 它根据 `chunkSize` 把编码后的文本切分为块。
3. 对于每个块：
   1. 它把块解码回文本。
   2. **仅当 token 总数超过块大小时**，它才会尝试在 `minChunkSizeChars` 之后寻找合适的断点（使用所配置的 `punctuationMarks`）。
   3. 如果找到断点，就在该处截断块。
   4. 它对块进行修剪，并根据 `keepSeparator` 设置选择性地移除换行符。
   5. 如果得到的块长度超过 `minChunkLengthToEmbed`，就把它加入输出。
4. 该过程持续进行，直到所有 token 都被处理，或达到 `maxNumChunks`。
5. 任何剩余文本，如果长度超过 `minChunkLengthToEmbed`，就作为最后一个块加入。

> **重要**：基于标点的切分只在 token 数量超过块大小时适用。恰好等于或小于块大小的文本会作为单个块返回，不做基于标点的截断。这可以防止对较小的文本进行不必要的切分。

#### 示例 (Example)

```java
Document doc1 = new Document("This is a long piece of text that needs to be split into smaller chunks for processing.",
        Map.of("source", "example.txt"));
Document doc2 = new Document("Another document with content that will be split based on token count.",
        Map.of("source", "example2.txt"));

TokenTextSplitter splitter = TokenTextSplitter.builder().build();
List<Document> splitDocuments = splitter.apply(List.of(doc1, doc2));

for (Document doc : splitDocuments) {
    System.out.println("Chunk: " + doc.getContent());
    System.out.println("Metadata: " + doc.getMetadata());
}
```

#### 说明 (Notes)

- `TokenTextSplitter` 使用 `jtokkit` 库的 CL100K_BASE 编码，它与较新的 OpenAI 模型兼容。
- 该切分器尽量在句子边界处断开，以生成具有语义意义的块。
- 原始文档的元数据会被保留，并复制到由该文档派生的所有块中。
- 如果 `copyContentFormatter` 设为 `true`（默认行为），原始文档的内容格式化器（若已设置）也会被复制到派生块中。
- 该切分器对于为有 token 上限的大语言模型准备文本特别有用，可确保每个块都在模型的处理能力范围内。
- **自定义标点符号**：默认标点符号（`.`、`?`、`!`、`\n`）对英文文本效果良好。对于其他语言或专门内容，请使用 builder 的 `withPunctuationMarks()` 方法自定义标点符号。
- **性能考量**：虽然该切分器可以处理任意数量的标点符号，但为获得最佳性能，建议让列表保持较小（少于 20 个字符），因为每个块都要检查每个符号。
- **可扩展性**：`getLastPunctuationIndex(String)` 方法是 `protected` 的，允许子类为特定用例覆盖标点检测逻辑。
- **小文本处理**：从 2.0 版本开始，小文本（token 数量等于或小于块大小）不再按标点切分，从而避免对已经在尺寸限制内的内容进行不必要的碎片化。

### ContentFormatTransformer

确保所有文档的内容格式统一。

### KeywordMetadataEnricher

`KeywordMetadataEnricher` 是一个 `DocumentTransformer`，它使用生成式 AI 模型从文档内容中提取关键词，并把它们添加为元数据。

#### 用法 (Usage)

```java
@Component
class MyKeywordEnricher {

    private final ChatModel chatModel;

    MyKeywordEnricher(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    List<Document> enrichDocuments(List<Document> documents) {
        KeywordMetadataEnricher enricher = KeywordMetadataEnricher.builder(chatModel)
                .keywordCount(5)
                .build();

        // Or use custom templates
        KeywordMetadataEnricher enricher = KeywordMetadataEnricher.builder(chatModel)
               .keywordsTemplate(YOUR_CUSTOM_TEMPLATE)
               .build();

        return enricher.apply(documents);
    }
}
```

#### 构造器选项 (Constructor Options)

`KeywordMetadataEnricher` 提供两个构造器选项：

1. `KeywordMetadataEnricher(ChatModel chatModel, int keywordCount)`：使用默认模板并提取指定数量的关键词。
2. `KeywordMetadataEnricher(ChatModel chatModel, PromptTemplate keywordsTemplate)`：使用自定义模板进行关键词提取。

#### 行为 (Behavior)

`KeywordMetadataEnricher` 按如下方式处理文档：

1. 对于每个输入文档，它使用文档内容创建一个提示词。
2. 它把该提示词发送给所提供的 `ChatModel` 以生成关键词。
3. 生成的关键词会以 "excerpt_keywords" 为键加入文档元数据。
4. 返回增强后的文档。

#### 自定义 (Customization)

你可以使用默认模板，也可以通过 `keywordsTemplate` 参数自定义模板。默认模板为：

```java
\{context_str}. Give %s unique keywords for this document. Format as comma separated. Keywords:
```

其中 `{context_str}` 会被替换为文档内容，`%s` 会被替换为指定的关键词数量。

#### 示例 (Example)

```java
ChatModel chatModel = // initialize your chat model
KeywordMetadataEnricher enricher = KeywordMetadataEnricher.builder(chatModel)
                .keywordCount(5)
                .build();

// Or use custom templates
KeywordMetadataEnricher enricher = KeywordMetadataEnricher.builder(chatModel)
                .keywordsTemplate(new PromptTemplate("Extract 5 important keywords from the following text and separate them with commas:\n{context_str}"))
                .build();

Document doc = new Document("This is a document about artificial intelligence and its applications in modern technology.");

List<Document> enrichedDocs = enricher.apply(List.of(this.doc));

Document enrichedDoc = this.enrichedDocs.get(0);
String keywords = (String) this.enrichedDoc.getMetadata().get("excerpt_keywords");
System.out.println("Extracted keywords: " + keywords);
```

#### 说明 (Notes)

- `KeywordMetadataEnricher` 需要一个可用的 `ChatModel` 来生成关键词。
- 关键词数量必须大于等于 1。
- 该增强器会为每个被处理的文档添加 "excerpt_keywords" 元数据字段。
- 生成的关键词以逗号分隔的字符串形式返回。
- 该增强器对于提升文档可搜索性以及为文档生成标签或分类特别有用。
- 在 Builder 模式中，如果设置了 `keywordsTemplate` 参数，则 `keywordCount` 参数会被忽略。

### SummaryMetadataEnricher

`SummaryMetadataEnricher` 是一个 `DocumentTransformer`，它使用生成式 AI 模型为文档创建摘要，并把摘要添加为元数据。它可以为当前文档以及相邻文档（前一个和后一个）生成摘要。

#### 用法 (Usage)

```java
@Configuration
class EnricherConfig {

    @Bean
    public SummaryMetadataEnricher summaryMetadata(OpenAiChatModel aiClient) {
        return new SummaryMetadataEnricher(aiClient,
            List.of(SummaryType.PREVIOUS, SummaryType.CURRENT, SummaryType.NEXT));
    }
}

@Component
class MySummaryEnricher {

    private final SummaryMetadataEnricher enricher;

    MySummaryEnricher(SummaryMetadataEnricher enricher) {
        this.enricher = enricher;
    }

    List<Document> enrichDocuments(List<Document> documents) {
        return this.enricher.apply(documents);
    }
}
```

#### 构造器 (Constructor)

`SummaryMetadataEnricher` 提供两个构造器：

1. `SummaryMetadataEnricher(ChatModel chatModel, List<SummaryType> summaryTypes)`
2. `SummaryMetadataEnricher(ChatModel chatModel, List<SummaryType> summaryTypes, String summaryTemplate, MetadataMode metadataMode)`

#### 参数 (Parameters)

- `chatModel`：用于生成摘要的 AI 模型。
- `summaryTypes`：`SummaryType` 枚举值列表，指示要生成哪些摘要（PREVIOUS、CURRENT、NEXT）。
- `summaryTemplate`：用于生成摘要的自定义模板（可选）。
- `metadataMode`：指定生成摘要时如何处理文档元数据（可选）。

#### 行为 (Behavior)

`SummaryMetadataEnricher` 按如下方式处理文档：

1. 对于每个输入文档，它使用文档内容和指定的摘要模板创建一个提示词。
2. 它把该提示词发送给所提供的 `ChatModel` 以生成摘要。
3. 根据指定的 `summaryTypes`，它会为每个文档添加以下元数据：
   - `section_summary`：当前文档的摘要。
   - `prev_section_summary`：前一个文档的摘要（若存在且被请求）。
   - `next_section_summary`：后一个文档的摘要（若存在且被请求）。
4. 返回增强后的文档。

#### 自定义 (Customization)

可以通过提供自定义的 `summaryTemplate` 来自定义摘要生成提示词。默认模板为：

```java
"""
Here is the content of the section:
{context_str}

Summarize the key topics and entities of the section.

Summary:
"""
```

#### 示例 (Example)

```java
ChatModel chatModel = // initialize your chat model
SummaryMetadataEnricher enricher = new SummaryMetadataEnricher(chatModel,
    List.of(SummaryType.PREVIOUS, SummaryType.CURRENT, SummaryType.NEXT));

Document doc1 = new Document("Content of document 1");
Document doc2 = new Document("Content of document 2");

List<Document> enrichedDocs = enricher.apply(List.of(this.doc1, this.doc2));

// Check the metadata of the enriched documents
for (Document doc : enrichedDocs) {
    System.out.println("Current summary: " + doc.getMetadata().get("section_summary"));
    System.out.println("Previous summary: " + doc.getMetadata().get("prev_section_summary"));
    System.out.println("Next summary: " + doc.getMetadata().get("next_section_summary"));
}
```

所提供的示例展示了预期行为：

- 对于包含两个文档的列表，两个文档都会得到一个 `section_summary`。
- 第一个文档会得到一个 `next_section_summary`，但没有 `prev_section_summary`。
- 第二个文档会得到一个 `prev_section_summary`，但没有 `next_section_summary`。
- 第一个文档的 `section_summary` 与第二个文档的 `prev_section_summary` 相匹配。
- 第一个文档的 `next_section_summary` 与第二个文档的 `section_summary` 相匹配。

#### 说明 (Notes)

- `SummaryMetadataEnricher` 需要一个可用的 `ChatModel` 来生成摘要。
- 该增强器可以处理任意大小的文档列表，并正确处理首个和最后一个文档的边界情况。
- 该增强器对于创建上下文感知的摘要特别有用，有助于更好地理解序列中文档之间的关系。
- `MetadataMode` 参数可以控制现有元数据如何被纳入摘要生成过程。

## 写入器 (Writers)

### 文件 (File)

`FileDocumentWriter` 是一个 `DocumentWriter` 实现，它把一组 `Document` 对象的内容写入文件。

#### 用法 (Usage)

```java
@Component
class MyDocumentWriter {

    public void writeDocuments(List<Document> documents) {
        FileDocumentWriter writer = new FileDocumentWriter("output.txt", true, MetadataMode.ALL, false);
        writer.accept(documents);
    }
}
```

#### 构造器 (Constructors)

`FileDocumentWriter` 提供三个构造器：

1. `FileDocumentWriter(String fileName)`
2. `FileDocumentWriter(String fileName, boolean withDocumentMarkers)`
3. `FileDocumentWriter(String fileName, boolean withDocumentMarkers, MetadataMode metadataMode, boolean append)`

#### 参数 (Parameters)

- `fileName`：要写入文档的文件名。
- `withDocumentMarkers`：是否在输出中包含文档标记（默认：false）。
- `metadataMode`：指定要写入文件的文档内容（默认：MetadataMode.NONE）。
- `append`：若为 true，数据将写入文件末尾而非开头（默认：false）。

#### 行为 (Behavior)

`FileDocumentWriter` 按如下方式处理文档：

1. 它为指定的文件名打开一个 FileWriter。
2. 对于输入列表中的每个文档：
   1. 若 `withDocumentMarkers` 为 true，它写入一个包含文档索引与页码的文档标记。
   2. 它根据指定的 `metadataMode` 写入文档的格式化内容。
3. 所有文档写入完成后关闭文件。

#### 文档标记 (Document Markers)

当 `withDocumentMarkers` 设为 true 时，写入器会为每个文档包含如下格式的标记：

```none
### Doc: [index], pages:[start_page_number,end_page_number]
```

#### 元数据处理 (Metadata Handling)

写入器使用两个特定的元数据键：

- `page_number`：表示文档的起始页码。
- `end_page_number`：表示文档的结束页码。

它们在写入文档标记时被使用。

#### 示例 (Example)

```java
List<Document> documents = // initialize your documents
FileDocumentWriter writer = new FileDocumentWriter("output.txt", true, MetadataMode.ALL, true);
writer.accept(documents);
```

这会把所有文档写入 "output.txt"，包含文档标记、使用所有可用元数据，并在文件已存在时追加写入。

#### 说明 (Notes)

- 写入器使用 `FileWriter`，因此它使用操作系统的默认字符编码写入文本文件。
- 如果在写入过程中发生错误，会抛出一个以原始异常为 cause 的 `RuntimeException`。
- `metadataMode` 参数可以控制现有元数据如何被纳入所写入的内容。
- 该写入器对于调试或创建文档集合的人类可读输出特别有用。

### VectorStore

提供与各种向量存储的集成。完整列表参见[[084 Vector Databases|向量数据库文档]]。

## 相关笔记

- [[081 Retrieval Augmented Generation (RAG)]]
- [[084 Vector Databases]]
- [[032 Embedding Models]]
- [[002 AI Concepts]]
