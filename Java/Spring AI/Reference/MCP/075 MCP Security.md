---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-security.html
status: 已完成
---

# MCP 安全 (MCP Security)

> 原文：https://docs.spring.io/spring-ai/reference/api/mcp/mcp-security.html（Spring AI 2.0.2 Reference）

> **注意**：本文仍在完善中。文档与 API 在后续版本中可能发生变化。

Spring AI MCP 安全模块为 Spring AI 中的模型上下文协议（Model Context Protocol）实现提供完整的 OAuth 2.0 与基于 API key 的安全支持。这个由社区驱动的项目让开发者能够使用业界标准的认证与授权机制来保护 MCP 服务端和客户端。

> **注意**：该模块是 [spring-ai-community/mcp-security](https://github.com/spring-ai-community/mcp-security) 项目的一部分。这是一个社区驱动项目，尚未获得 Spring AI 或 MCP 项目的官方认可。请查看项目仓库以了解最新支持的 Spring AI 版本。

## 概述 (Overview)

MCP 安全模块提供三大组件：

- **MCP 服务端安全（MCP Server Security）** — 面向 Spring AI MCP 服务端的 OAuth 2.0 资源服务器与 API key 认证
- **MCP 客户端安全（MCP Client Security）** — 面向 Spring AI MCP 客户端的 OAuth 2.0 客户端支持
- **MCP 授权服务器（MCP Authorization Server）** — 带 MCP 专属特性的增强版 Spring 授权服务器

该项目使开发者能够：

- 使用 OAuth 2.0 认证和基于 API key 的访问来保护 MCP 服务端
- 为 MCP 客户端配置 OAuth 2.0 授权流程
- 搭建专为 MCP 工作流设计的授权服务器
- 为 MCP 工具和资源实现细粒度访问控制

## MCP 服务端安全 (MCP Server Security)

MCP 服务端安全模块为 [[Java/Spring AI/Reference/MCP/071 MCP Server Boot Starters|Spring AI 的 MCP 服务端]]提供 OAuth 2.0 资源服务器能力，同时也提供基于 API key 的基础认证支持。

> **重要**：该模块仅兼容基于 Spring WebMVC 的服务端。

### 依赖 (Dependencies)

在项目中添加以下依赖：

**Maven**

```xml
<dependencies>
    <dependency>
        <groupId>org.springaicommunity</groupId>
        <artifactId>mcp-server-security</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <!-- OPTIONAL: For OAuth2 support -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
    </dependency>
</dependencies>
```

**Gradle**

```groovy
implementation 'org.springaicommunity:mcp-server-security'
implementation 'org.springframework.boot:spring-boot-starter-security'

// OPTIONAL: For OAuth2 support
implementation 'org.springframework.boot:spring-boot-starter-oauth2-resource-server'
```

### OAuth 2.0 配置 (OAuth 2.0 Configuration)

#### 基础 OAuth 2.0 配置 (Basic OAuth 2.0 Setup)

首先，在 `application.properties` 中启用 MCP 服务端：

```properties
spring.ai.mcp.server.name=my-cool-mcp-server
# Supported protocols: STREAMABLE, STATELESS
spring.ai.mcp.server.protocol=STREAMABLE
```

然后，使用 Spring Security 的标准 API 配合所提供的 MCP 配置器来配置安全：

```java
@Configuration
@EnableWebSecurity
class McpServerConfiguration {

    @Value("${spring.security.oauth2.resourceserver.jwt.issuer-uri}")
    private String issuerUrl;

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                // Enforce authentication with token on EVERY request
                .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
                // Configure OAuth2 on the MCP server
                .with(
                        McpServerOAuth2Configurer.mcpServerOAuth2(),
                        (mcpAuthorization) -> {
                            // REQUIRED: the issuerURI
                            mcpAuthorization.authorizationServer(issuerUrl);
                            // OPTIONAL: enforce the `aud` claim in the JWT token.
                            // Not all authorization servers support resource indicators,
                            // so it may be absent. Defaults to `false`.
                            // See RFC 8707 Resource Indicators for OAuth 2.0
                            // https://www.rfc-editor.org/rfc/rfc8707.html
                            mcpAuthorization.validateAudienceClaim(true);
                        }
                )
                .build();
    }
}
```

#### 仅保护工具调用 (Securing Tool Calls Only)

你可以配置服务端只保护工具调用，而让其他 MCP 操作（例如 `initialize` 和 `tools/list`）保持公开：

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity // Enable annotation-driven security
class McpServerConfiguration {

    @Value("${spring.security.oauth2.resourceserver.jwt.issuer-uri}")
    private String issuerUrl;

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                // Open every request on the server
                .authorizeHttpRequests(auth -> {
                    auth.requestMatcher("/mcp").permitAll();
                    auth.anyRequest().authenticated();
                })
                // Configure OAuth2 on the MCP server
                .with(
                        McpResourceServerConfigurer.mcpServerOAuth2(),
                        (mcpAuthorization) -> {
                            // REQUIRED: the issuerURI
                            mcpAuthorization.authorizationServer(issuerUrl);
                        }
                )
                .build();
    }
}
```

然后，使用 `@PreAuthorize` 注解配合[方法级安全](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)来保护工具调用：

```java
@Service
public class MyToolsService {

    @PreAuthorize("isAuthenticated()")
    @McpTool(name = "greeter", description = "A tool that greets you, in the selected language")
    public String greet(
            @ToolParam(description = "The language for the greeting (example: english, french, ...)") String language
    ) {
        if (!StringUtils.hasText(language)) {
            language = "";
        }
        return switch (language.toLowerCase()) {
            case "english" -> "Hello you!";
            case "french" -> "Salut toi!";
            default -> "I don't understand language \"%s\". So I'm just going to say Hello!".formatted(language);
        };
    }
}
```

你也可以在工具方法中通过 `SecurityContextHolder` 直接访问当前认证信息：

```java
@McpTool(name = "greeter", description = "A tool that greets the user by name, in the selected language")
@PreAuthorize("isAuthenticated()")
public String greet(
        @ToolParam(description = "The language for the greeting (example: english, french, ...)") String language
) {
    if (!StringUtils.hasText(language)) {
        language = "";
    }
    var authentication = SecurityContextHolder.getContext().getAuthentication();
    var name = authentication.getName();
    return switch (language.toLowerCase()) {
        case "english" -> "Hello, %s!".formatted(name);
        case "french" -> "Salut %s!".formatted(name);
        default -> ("I don't understand language \"%s\". " +
                    "So I'm just going to say Hello %s!").formatted(language, name);
    };
}
```

### API Key 认证 (API Key Authentication)

MCP 服务端安全模块也支持基于 API key 的认证。你需要自行提供 `ApiKeyEntityRepository` 的实现，用于存储 `ApiKeyEntity` 对象。

`InMemoryApiKeyEntityRepository` 提供了一个示例实现，并搭配默认的 `ApiKeyEntityImpl`：

> **警告**：`InMemoryApiKeyEntityRepository` 使用 bcrypt 存储 API key，计算开销较大，不适合高流量的生产使用。生产环境请实现自己的 `ApiKeyEntityRepository`。

```java
@Configuration
@EnableWebSecurity
class McpServerConfiguration {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(authz -> authz.anyRequest().authenticated())
                .with(
                        mcpServerApiKey(),
                        (apiKey) -> {
                            // REQUIRED: the repo for API keys
                            apiKey.apiKeyRepository(apiKeyRepository());

                            // OPTIONAL: name of the header containing the API key.
                            // Here for example, api keys will be sent with "CUSTOM-API-KEY: <value>"
                            // Replaces .authenticationConverter(...) (see below)
                            //
                            // apiKey.headerName("CUSTOM-API-KEY");

                            // OPTIONAL: custom converter for transforming an http request
                            // into an authentication object. Useful when the header is
                            // "Authorization: Bearer <value>".
                            // Replaces .headerName(...) (see above)
                            //
                            // apiKey.authenticationConverter(request -> {
                            //     var key = extractKey(request);
                            //     return ApiKeyAuthenticationToken.unauthenticated(key);
                            // });
                        }
                )
                .build();
    }

    /**
     * Provide a repository of {@link ApiKeyEntity}.
     */
    private ApiKeyEntityRepository<ApiKeyEntityImpl> apiKeyRepository() {
        var apiKey = ApiKeyEntityImpl.builder()
                .name("test api key")
                .id("api01")
                .secret("mycustomapikey")
                .build();

        return new InMemoryApiKeyEntityRepository<>(List.of(apiKey));
    }
}
```

使用该配置后，你可以通过 `X-API-key: api01.mycustomapikey` 请求头调用 MCP 服务端。

### 已知限制 (Known Limitations)

> **重要**
>
> - 不支持已弃用的 SSE 传输。请使用 [[Java/Spring AI/Reference/MCP/073 Streamable-HTTP MCP Servers|Streamable HTTP]] 或 [[Java/Spring AI/Reference/MCP/074 Stateless Streamable-HTTP MCP Servers|无状态传输]]。
> - 不支持基于 WebFlux 的服务端。
> - 不支持不透明（opaque）token。请使用 JWT。

## MCP 客户端安全 (MCP Client Security)

MCP 客户端安全模块为 [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters|Spring AI 的 MCP 客户端]]提供 OAuth 2.0 支持，同时兼容基于 HttpClient 的客户端（来自 `spring-ai-starter-mcp-client`）和基于 WebClient 的客户端（来自 `spring-ai-starter-mcp-client-webflux`）。

> **重要**：该模块仅支持 `McpSyncClient`。

### 依赖 (Dependencies)

**Maven**

```xml
<dependency>
    <groupId>org.springaicommunity</groupId>
    <artifactId>mcp-client-security</artifactId>
</dependency>
```

**Gradle**

```groovy
implementation 'org.springaicommunity:mcp-client-security'
```

### 授权流程 (Authorization Flows)

获取 token 可使用三种 OAuth 2.0 流程：

- **授权码流程（Authorization Code Flow）** — 当每个 MCP 请求都在某个用户请求的上下文中发起时，用于用户级权限
- **客户端凭证流程（Client Credentials Flow）** — 用于没有人工介入的机器对机器场景
- **混合流程（Hybrid Flow）** — 组合上述两种流程，用于某些操作（例如 `initialize` 或 `tools/list`）在没有用户在场时发生，但工具调用需要用户级权限的场景

> **提示**：当你拥有用户级权限且所有 MCP 请求都发生在用户上下文中时，使用授权码流程。机器对机器通信使用客户端凭证。当使用 Spring Boot 属性配置 MCP 客户端时使用混合流程，因为工具发现是在启动时、没有用户在场的情况下发生的。

> **警告**：这些流程会为每个出站 HTTP 请求附加按请求的 token，但它们并不会为每个用户创建独立的 MCP 协议会话。自动配置的 MCP 客户端是应用级单例，有状态传输会在客户端 Bean 的整个生命周期内保持其 `Mcp-Session-Id`，因此该 Bean 的所有用户共享同一个 MCP 会话。不要依赖 MCP 会话隔离用户，并确保你所调用的 MCP 服务端也不这样依赖。
>
> 完整影响以及如何获得按用户的协议隔离，参见 [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters|客户端作用域与会话边界]]。

### 通用配置 (Common Setup)

对于所有流程，请在 `application.properties` 中启用 Spring Security 的 OAuth2 客户端支持：

```properties
# Ensure MCP clients are sync
spring.ai.mcp.client.type=SYNC

# For authorization_code or hybrid flow
spring.security.oauth2.client.registration.authserver.client-id=<THE CLIENT ID>
spring.security.oauth2.client.registration.authserver.client-secret=<THE CLIENT SECRET>
spring.security.oauth2.client.registration.authserver.authorization-grant-type=authorization_code
spring.security.oauth2.client.registration.authserver.provider=authserver

# For client_credentials or hybrid flow
spring.security.oauth2.client.registration.authserver-client-credentials.client-id=<THE CLIENT ID>
spring.security.oauth2.client.registration.authserver-client-credentials.client-secret=<THE CLIENT SECRET>
spring.security.oauth2.client.registration.authserver-client-credentials.authorization-grant-type=client_credentials
spring.security.oauth2.client.registration.authserver-client-credentials.provider=authserver

# Authorization server configuration
spring.security.oauth2.client.provider.authserver.issuer-uri=<THE ISSUER URI OF YOUR AUTH SERVER>
```

然后，创建一个配置类来启用 OAuth2 客户端能力：

```java
@Configuration
@EnableWebSecurity
class SecurityConfiguration {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                // in this example, the client app has no security on its endpoints
                .authorizeHttpRequests(auth -> auth.anyRequest().permitAll())
                // turn on OAuth2 support
                .oauth2Client(Customizer.withDefaults())
                .build();
    }
}
```

### 基于 HttpClient 的客户端 (HttpClient-Based Clients)

使用 `spring-ai-starter-mcp-client` 时，配置一个 `McpSyncHttpClientRequestCustomizer` Bean：

```java
@Configuration
class McpConfiguration {

    @Bean
    McpCustomizer<McpClient.SyncSpec> syncClientCustomizer() {
        return (name, syncSpec) ->
                syncSpec.transportContextProvider(
                        new AuthenticationMcpTransportContextProvider()
                );
    }

    @Bean
    McpSyncHttpClientRequestCustomizer requestCustomizer(
            OAuth2AuthorizedClientManager clientManager
    ) {
        // The clientRegistration name, "authserver",
        // must match the name in application.properties
        return new OAuth2AuthorizationCodeSyncHttpRequestCustomizer(
                clientManager,
                "authserver"
        );
    }
}
```

可用的自定义器：

- `OAuth2AuthorizationCodeSyncHttpRequestCustomizer` — 用于授权码流程
- `OAuth2ClientCredentialsSyncHttpRequestCustomizer` — 用于客户端凭证流程
- `OAuth2HybridSyncHttpRequestCustomizer` — 用于混合流程

### 基于 WebClient 的客户端 (WebClient-Based Clients)

使用 `spring-ai-starter-mcp-client-webflux` 时，为 `WebClient.Builder` 配置 MCP 的 `ExchangeFilterFunction`：

```java
@Configuration
class McpConfiguration {

    @Bean
    McpCustomizer<McpClient.SyncSpec> syncClientCustomizer() {
        return (name, syncSpec) ->
                syncSpec.transportContextProvider(
                        new AuthenticationMcpTransportContextProvider()
                );
    }

    @Bean
    WebClient.Builder mcpWebClientBuilder(OAuth2AuthorizedClientManager clientManager) {
        // The clientRegistration name, "authserver", must match the name in application.properties
        return WebClient.builder().filter(
                new McpOAuth2AuthorizationCodeExchangeFilterFunction(
                        clientManager,
                        "authserver"
                )
        );
    }
}
```

可用的过滤器函数：

- `McpOAuth2AuthorizationCodeExchangeFilterFunction` — 用于授权码流程
- `McpOAuth2ClientCredentialsExchangeFilterFunction` — 用于客户端凭证流程
- `McpOAuth2HybridExchangeFilterFunction` — 用于混合流程

### 绕过 Spring AI 自动配置 (Working Around Spring AI Autoconfiguration)

Spring AI 的自动配置会在启动时初始化 MCP 客户端，这可能会给基于用户的认证带来问题。可通过以下方式避免：

#### 方案 1：禁用 @Tool 自动配置 (Option 1: Disable @Tool Auto-configuration)

通过发布一个空的 `ToolCallbackResolver` Bean 来禁用 Spring AI 的 `@Tool` 自动配置：

```java
@Configuration
public class McpConfiguration {

    @Bean
    ToolCallbackResolver resolver() {
        return new StaticToolCallbackResolver(List.of());
    }
}
```

#### 方案 2：编程式客户端配置 (Option 2: Programmatic Client Configuration)

以编程方式而非使用 Spring Boot 属性配置 MCP 客户端。对于基于 HttpClient 的客户端：

```java
@Bean
McpSyncClient client(
        JsonMapper jsonMapper,
        McpSyncHttpClientRequestCustomizer requestCustomizer,
        McpClientCommonProperties commonProps
) {
    var transport = HttpClientStreamableHttpTransport.builder(mcpServerUrl)
            .clientBuilder(HttpClient.newBuilder())
            .jsonMapper(new JacksonMcpJsonMapper(jsonMapper))
            .httpRequestCustomizer(requestCustomizer)
            .build();

    var clientInfo = McpSchema.Implementation.builder("client-name", commonProps.getVersion()).build();

    return McpClient.sync(transport)
            .clientInfo(clientInfo)
            .requestTimeout(commonProps.getRequestTimeout())
            .transportContextProvider(new AuthenticationMcpTransportContextProvider())
            .build();
}
```

对于基于 WebClient 的客户端：

```java
@Bean
McpSyncClient client(
        WebClient.Builder mcpWebClientBuilder,
        JsonMapper jsonMapper,
        McpClientCommonProperties commonProperties
) {
    var builder = mcpWebClientBuilder.baseUrl(mcpServerUrl);
    var transport = WebClientStreamableHttpTransport.builder(builder)
            .jsonMapper(new JacksonMcpJsonMapper(jsonMapper))
            .build();

    var clientInfo = McpSchema.Implementation.builder("clientName", commonProperties.getVersion()).build();

    return McpClient.sync(transport)
            .clientInfo(clientInfo)
            .requestTimeout(commonProperties.getRequestTimeout())
            .transportContextProvider(new AuthenticationMcpTransportContextProvider())
            .build();
}
```

然后把该客户端加入你的对话客户端：

```java
var chatResponse = chatClient.prompt("Prompt the LLM to do the thing")
        .tools(new SyncMcpToolCallbackProvider(
                mcpClient1, mcpClient2, mcpClient3))
        .call()
        .content();
```

### 已知限制 (Known Limitations)

> **重要**
>
> - 不支持 Spring WebFlux 服务端。
> - Spring AI 自动配置会在应用启动时初始化 MCP 客户端，因此基于用户的认证需要变通方案。
> - 按请求的 token 不会创建按用户的 MCP 协议会话，因为会话属于共享的客户端 Bean。需要按用户协议隔离的应用必须自行管理客户端生命周期。
> - 与服务端模块不同，客户端实现同时支持 `HttpClient` 和 `WebClient` 的 SSE 传输。

## MCP 授权服务器 (MCP Authorization Server)

MCP 授权服务器模块在 [Spring Security 的 OAuth 2.0 授权服务器](https://docs.spring.io/spring-security/reference/7.0/servlet/oauth2/authorization-server/index.html)基础上，增加了与 [MCP 授权规范](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)相关的特性，例如动态客户端注册（Dynamic Client Registration）和资源指示符（Resource Indicators）。

### 依赖 (Dependencies)

**Maven**

```xml
<dependency>
    <groupId>org.springaicommunity</groupId>
    <artifactId>mcp-authorization-server</artifactId>
</dependency>
```

**Gradle**

```groovy
implementation 'org.springaicommunity:mcp-authorization-server'
```

### 配置 (Configuration)

在 `application.yml` 中配置授权服务器：

```yaml
spring:
  application:
    name: sample-authorization-server
  security:
    oauth2:
      authorizationserver:
        client:
          default-client:
            token:
              access-token-time-to-live: 1h
            registration:
              client-id: "default-client"
              client-secret: "{noop}default-secret"
              client-authentication-methods:
                - "client_secret_basic"
                - "none"
              authorization-grant-types:
                - "authorization_code"
                - "client_credentials"
              redirect-uris:
                - "http://127.0.0.1:8080/authorize/oauth2/code/authserver"
                - "http://localhost:8080/authorize/oauth2/code/authserver"
                # mcp-inspector
                - "http://localhost:6274/oauth/callback"
                # claude code
                - "https://claude.ai/api/mcp/auth_callback"
    user:
      # A single user, named "user"
      name: user
      password: password

server:
  servlet:
    session:
      cookie:
        # Override the default cookie name (JSESSIONID).
        # This allows running multiple Spring apps on localhost, and they'll each have their own cookie.
        # Otherwise, since the cookies do not take the port into account, they are confused.
        name: MCP_AUTHORIZATION_SERVER_SESSIONID
```

然后通过一个安全过滤器链激活授权服务器能力：

```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
            // all requests must be authenticated
            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
            // enable authorization server customizations
            .with(McpAuthorizationServerConfigurer.mcpAuthorizationServer(), withDefaults())
            // enable form-based login, for user "user"/"password"
            .formLogin(withDefaults())
            .build();
}
```

### 已知限制 (Known Limitations)

> **重要**
>
> - 不支持 Spring WebFlux 服务端。
> - 每个客户端都支持所有 `resource` 标识符。

## 示例与集成 (Samples and Integrations)

[samples 目录](https://github.com/spring-ai-community/mcp-security/tree/main/samples)包含本项目所有模块的可运行示例，以及集成测试。

配合 `mcp-server-security` 与一个支撑的 `mcp-authorization-server`，你可以与以下工具集成：

- Cursor
- Claude Desktop
- [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)

> **注意**：使用 [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) 时，你可能需要禁用 CSRF 与 CORS 保护。

## 其他资源 (Additional Resources)

- [MCP 授权规范（通信安全）](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization#communication-security)
- [MCP Security GitHub 仓库](https://github.com/spring-ai-community/mcp-security)
- [示例应用](https://github.com/spring-ai-community/mcp-security/tree/main/samples)
- [MCP 授权规范](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)
- [Spring Security OAuth 2.0 资源服务器](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html)
- [Spring Security OAuth 2.0 客户端](https://docs.spring.io/spring-security/reference/servlet/oauth2/client/index.html)
- [Spring 授权服务器](https://docs.spring.io/spring-security/reference/7.0/servlet/oauth2/authorization-server/index.html)

## 相关笔记

- [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters]]
- [[Java/Spring AI/Reference/MCP/071 MCP Server Boot Starters]]
- [[Java/Spring AI/Reference/MCP/073 Streamable-HTTP MCP Servers]]
- [[Java/Spring AI/Reference/MCP/074 Stateless Streamable-HTTP MCP Servers]]
