---
title: Swagger
linkTitle: "Swagger"
description: Swagger는 Restful 서비스의 문서화를 자동으로 지원하는 도구로, API 서버의 스펙과 주고받는 데이터를 명확하게 문서화할 수 있다. 수동으로 문서를 작성하고 유지보수하는 데 드는 시간과 비용을 줄여주며, API 스펙 변경 시 문서도 자동으로 업데이트된다. 이를 통해 Restful 서비스의 문서 작성과 유지보수를 효율적으로 관리할 수 있다.
url: /egovframe-runtime/integration-layer/swagger/
menu:
    depth:
        name: Swagger
        weight: 6
        parent: "integration-layer"
        
---
# Swagger

## 개요

Swagger는 Restful 서비스 사용시 구현된 서비스에 대한 문서화를 지원하는 도구이다.<br/>
표준프레임워크에서는 [springdoc-openapi](https://springdoc.org/v2/)를 사용하여 컨트롤러 소스로부터 OpenAPI 3 명세를 생성하고, 생성된 명세를 Swagger UI로 제공한다.

실행환경 4.x 이하 가이드에서 사용한 springfox는 2020년 7월 3.0.0 버전 이후 새 버전이 배포되지 않았다.
springfox는 `javax.servlet` 패키지를 기반으로 하므로 `jakarta.servlet` 패키지를 사용하는 Spring Framework 6.x, Spring Boot 3.x 환경에서 동작하지 않는다.<br/>
따라서 실행환경 5.x 기반 프로젝트에서는 springdoc-openapi를 사용한다.

## 설명

### 목적

Restful 서비스를 구현한 경우 해당 API서버가 어떤 스펙을 가지고 있고 어떤 데이터를 주고 받는지에 대한 문서작업은 꼭 필요하다.<br/>
하지만 이런 문서작업은 상당한 시간을 사용하여 작성하여야 하고 API서버의 스펙이 변경되면 문서도 수정해 주어야 하기 때문에 관리가 여간 어려운게 아니다.<br/>
따라서 API 서버의 서비스를 작성하는 것 외에 문서의 작성과 유지보수를 위해 많은 시간과 비용이 발생한다.<br/>
Swagger는 이러한 Restful서비스의 문서작성과 유지보수에 대한 효율성을 높일 수 있다.

### 특징

#### 간단한 설정으로 Swagger UI를 구동시킬 수 있다.

![Swagger Intro01](./images/swagger_intro_01.png)

#### 그룹별로 정리할 수 있으며 간단한 정보를 안내할 수 있다.

그룹별로 정리되기 위해서는 URL경로가 업무별로 구분가능하고 정리되어 있어야 한다.<br/>
해당 서비스에 대해 기본적인 정보를 안내할 수 있다.

![Swagger Intro02](./images/swagger_intro_02.png)

#### UI에서 전문의 각항목의 정의명을 표시해 줄 수 있다.

![Swagger Definition](./images/swagger_def_01.png)

#### UI에서 테스트를 수행할 수 있다. 각 항목의 입력은 물론 파일 업로드까지 테스트가 가능하다.

![Swagger Test01](./images/swagger_test_01.png)

#### 테스트 결과가 UI에서 즉시 표시된다.

![Swagger Test02](./images/swagger_test_02.png)

## 설정방법

### pom.xml 설정

실행환경 5.1.0 이상의 표준프레임워크 Boot Parent(`egovframe-boot-starter-parent`)는 springdoc-openapi 버전을 관리하므로 버전을 생략한다.<br/>
실행환경 5.1.0의 Boot Parent는 springdoc-openapi 2.8.17 버전을 사용한다.

```xml
    <dependency>
        <groupId>org.springdoc</groupId>
        <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    </dependency>
```

실행환경 5.0.x의 Boot Parent는 springdoc-openapi 버전을 관리하지 않는다.
5.0.x Boot Parent를 사용하거나 Boot Parent를 사용하지 않는 프로젝트는 버전을 직접 지정한다.

```xml
    <dependency>
        <groupId>org.springdoc</groupId>
        <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
        <version>2.8.17</version>
    </dependency>
```

springdoc-openapi는 Spring Boot 버전에 따라 사용할 수 있는 버전이 정해져 있다.
실행환경 5.1.0이 사용하는 Spring Boot 3.5.x에는 2.8.x ~ 2.10.x 버전을 사용한다.<br/>
springdoc-openapi 3.x 버전은 Spring Boot 4.x용이므로 사용하지 않는다.

| Spring Boot | Spring Framework | springdoc-openapi |
|---|---|---|
| 3.5.x | 6.2.x | 2.8.x ~ 2.10.x |
| 3.4.x | 6.2.x | 2.7.x ~ 2.8.x |
| 4.x | 7.x | 3.x |

Spring Boot를 사용하지 않는 프로젝트는 사용하는 Spring Framework 버전에 해당하는 행을 기준으로 버전을 고른다.
Spring Framework 6.2.x는 두 행에 해당하므로 실행환경 5.1.0 Boot Parent와 같은 Spring Boot 3.5.x 행을 기준으로 한다.

### Spring Boot 기반 프로젝트

Spring Boot 기반 프로젝트는 의존성을 추가하면 자동 설정으로 Swagger UI가 동작한다. 별도의 `@Enable...` 어노테이션은 필요하지 않다.

#### application.properties 설정

```properties
# OpenAPI 명세 경로 (기본값 /v3/api-docs)
springdoc.api-docs.path=/v3/api-docs
# Swagger UI 경로 (기본값 /swagger-ui.html, 접속하면 /swagger-ui/index.html로 이동한다)
springdoc.swagger-ui.path=/swagger-ui.html
# 태그와 API를 이름순으로 정렬한다
springdoc.swagger-ui.tags-sorter=alpha
springdoc.swagger-ui.operations-sorter=alpha
```

#### SpringDocConfig 작성

`OpenAPI` 빈으로 문서의 기본 정보를 설정하고, `GroupedOpenApi` 빈으로 API를 그룹별로 나눈다.<br/>
그룹이 하나뿐이라면 `GroupedOpenApi` 빈을 만들지 않고 `springdoc.packages-to-scan`, `springdoc.paths-to-match` 프로퍼티로 대상을 지정해도 된다.

```java
@Configuration
public class SpringDocConfig {

    @Bean
    public OpenAPI openAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("표준프레임워크 DeviceAPI 연계서비스")
                        .description("표준프레임워크 DeviceAPI 연계서비스 Rest 서비스")
                        .version("5.1.0")
                        .license(new License()
                                .name("Apache License Version 2.0")
                                .url("https://www.apache.org/licenses/LICENSE-2.0")));
    }

    @Bean
    public GroupedOpenApi allApi() {
        return GroupedOpenApi.builder()
                .group("00. All Device API REST Service")
                .pathsToMatch("/**")
                .build();
    }

    @Bean
    public GroupedOpenApi acceleratorApi() {
        return GroupedOpenApi.builder()
                .group("01. Accelerator Guide Program Service")
                .pathsToMatch("/acl/**")
                .build();
    }
}
```

설정 후 애플리케이션을 실행하면 다음 주소에서 결과를 확인할 수 있다.

| 주소 | 내용 |
|---|---|
| `/swagger-ui.html` | Swagger UI (`/swagger-ui/index.html`로 이동) |
| `/v3/api-docs` | 전체 OpenAPI 명세(JSON) |
| `/v3/api-docs/{그룹명}` | 그룹별 OpenAPI 명세(JSON) |

### web.xml 기반 프로젝트 (Spring Boot 미사용)

Spring Boot를 사용하지 않는 프로젝트는 Spring Boot가 자동으로 등록하는 springdoc-openapi 설정 클래스를 직접 빈으로 등록한다.<br/>
springdoc-openapi는 이 방식을 [Spring Boot를 사용하지 않는 프로젝트의 연동 방법](https://springdoc.org/v2/#how-to-integrate-open-api-3-with-spring-project-not-spring-boot)으로 안내한다.

#### pom.xml 설정 (Spring Boot 미사용)

`springdoc-openapi-starter-webmvc-ui` 의존성은 `spring-boot-autoconfigure`와 함께 `spring-boot-starter-validation`을 거쳐 `spring-boot-starter-logging`(Logback)을 전이 의존성으로 포함한다.<br/>
Log4j2를 사용하는 프로젝트에서 Logback이 함께 등록되면 SLF4J 구현체가 두 개가 되어 Log4j2 설정이 적용되지 않을 수 있으므로 `spring-boot-starter-logging`을 제외한다.

```xml
    <dependency>
        <groupId>org.springdoc</groupId>
        <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
        <version>2.8.17</version>
        <exclusions>
            <exclusion>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-logging</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
```

Spring Framework 6.1 이상에서 이름을 지정하지 않은 `@RequestParam`, `@PathVariable`을 사용하려면 `-parameters` 옵션으로 컴파일해야 한다.
Boot Parent를 사용하지 않는 프로젝트는 maven-compiler-plugin의 `parameters`를 `true`로 설정한다.

```xml
    <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <configuration>
            <parameters>true</parameters>
        </configuration>
    </plugin>
```

#### swagger-servlet.xml 설정

`DelegatingWebMvcConfiguration`은 `@EnableWebMvc`가 등록하는 설정 클래스이다.
springdoc-openapi는 `mvcConversionService` 빈과 `WebMvcConfigurer` 방식의 리소스 설정을 사용하므로, Swagger 전용 DispatcherServlet의 설정 파일에는 `<mvc:annotation-driven/>` 대신 이 빈을 등록한다.<br/>
Swagger용 DispatcherServlet은 `/`에 매핑되어 컨테이너의 기본 서블릿을 대신하므로, `<mvc:default-servlet-handler/>`로 CSS, JavaScript, 이미지 같은 정적 리소스 요청을 기본 서블릿에 넘긴다.
이 설정에는 `mvc` 네임스페이스 선언이 필요하다.<br/>
`component-scan`의 범위는 문서화할 API 컨트롤러와 SpringDocConfig가 있는 패키지로 좁힌다.
업무 컨트롤러가 함께 등록되면 `.do`로 끝나지 않는 요청을 업무용 DispatcherServlet의 인터셉터를 거치지 않고 Swagger용 DispatcherServlet이 처리할 수 있다.
다음 예시는 API 컨트롤러가 `egovframework.hyb.acl.web` 패키지에, SpringDocConfig가 `egovframework.hyb.config` 패키지에 있는 경우이다.

```xml
    <context:component-scan base-package="egovframework.hyb.acl.web, egovframework.hyb.config">
        <context:include-filter type="annotation" expression="org.springframework.stereotype.Controller"/>
        <context:include-filter type="annotation" expression="org.springframework.context.annotation.Configuration"/>
        <context:exclude-filter type="annotation" expression="org.springframework.stereotype.Service"/>
        <context:exclude-filter type="annotation" expression="org.springframework.stereotype.Repository"/>
    </context:component-scan>

    <!-- @EnableWebMvc 가 등록하는 설정 -->
    <bean class="org.springframework.web.servlet.config.annotation.DelegatingWebMvcConfiguration"/>

    <!-- 정적 리소스 요청을 컨테이너의 기본 서블릿에 넘긴다 -->
    <mvc:default-servlet-handler/>

    <!-- springdoc-openapi 설정 -->
    <bean class="org.springdoc.core.configuration.SpringDocConfiguration"/>
    <bean class="org.springdoc.core.properties.SpringDocConfigProperties"/>
    <bean class="org.springdoc.core.configuration.SpringDocSpecPropertiesConfiguration"/>
    <bean class="org.springdoc.webmvc.core.configuration.SpringDocWebMvcConfiguration"/>
    <bean class="org.springdoc.webmvc.core.configuration.MultipleOpenApiSupportConfiguration"/>
    <bean class="org.springdoc.webmvc.ui.SwaggerConfig"/>
    <bean class="org.springdoc.core.properties.SwaggerUiConfigProperties"/>
    <bean class="org.springdoc.core.properties.SwaggerUiOAuthProperties"/>
    <bean class="org.springframework.boot.autoconfigure.web.WebProperties"/>
    <bean class="org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties"/>
```

SpringDocConfig(`@Configuration`)는 이 설정 파일의 컨텍스트에서 스캔되어야 한다.
`use-default-filters="false"`로 스캔한다면 `@Configuration` include-filter가 필요하다.<br/>
Spring Boot를 사용하지 않는 프로젝트는 `application.properties`를 자동으로 읽지 않는다.
읽은 프로퍼티 값을 `@ConfigurationProperties` 클래스에 넣어 주지도 않는다.
springdoc 프로퍼티를 사용하려면 앞에서 작성한 SpringDocConfig에 `@PropertySource`와 `@EnableConfigurationProperties`를 추가한다.
새 클래스를 만들지 않고 같은 클래스에 어노테이션 두 개만 더한다.
프로퍼티는 `@PropertySource`로 지정한 파일(다음 예시의 `springdoc.properties`)에 작성한다.

```java
@Configuration
@EnableConfigurationProperties
@PropertySource("classpath:springdoc.properties")
public class SpringDocConfig {
    // openAPI(), allApi(), acceleratorApi() 빈은 앞의 예시와 같다.
}
```

`@EnableConfigurationProperties`가 없으면 위 빈 목록의 프로퍼티 클래스에 값이 들어가지 않는다.
`SpringDocConfigProperties`(`springdoc.*`), `SwaggerUiConfigProperties`(`springdoc.swagger-ui.*`)가 이에 해당한다.
`SwaggerUiOAuthProperties`(`springdoc.swagger-ui.oauth.*`)도 같다.
예를 들어 `springdoc.swagger-ui.tags-sorter`, `springdoc.swagger-ui.operations-sorter`를 지정해도 Swagger UI에 적용되지 않는다.<br/>
이 클래스들은 위 빈 목록에서 이미 등록하므로 `@EnableConfigurationProperties`에는 클래스를 지정하지 않는다.
클래스를 지정하면 같은 타입의 빈이 두 개 등록된다.

#### web.xml 설정

이 절의 설정은 업무용 DispatcherServlet이 `*.do`로 매핑된 프로젝트를 기준으로 한다.
Swagger용 DispatcherServlet을 `/`로 추가 등록하고, 설정 파일로 swagger-servlet.xml을 지정한다.

업무용 DispatcherServlet이 `*.do`로 매핑된 경우 요청은 다음과 같이 나뉜다.

```mermaid
flowchart LR
    REQ1["/acl/selectAcceleratorList.do"] -->|"*.do"| BIZ["업무용 DispatcherServlet"]
    REQ2["/swagger-ui.html"] -->|"/"| SW["Swagger용 DispatcherServlet (swagger-servlet.xml)"]
    REQ3["/v3/api-docs"] -->|"/"| SW
    REQ4["/css/*.css 등 정적 리소스"] -->|"/"| SW
    SW -->|"mvc:default-servlet-handler"| DEF["컨테이너 기본 서블릿"]
```

Swagger용 DispatcherServlet은 다음과 같이 등록한다.

```xml
  <servlet>
    <servlet-name>swagger</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <init-param>
      <param-name>contextConfigLocation</param-name>
      <param-value>/WEB-INF/config/egovframework/springmvc/swagger-servlet.xml</param-value>
    </init-param>
    <load-on-startup>2</load-on-startup>
  </servlet>
  <servlet-mapping>
    <servlet-name>swagger</servlet-name>
    <url-pattern>/</url-pattern>
  </servlet-mapping>
```

### 어노테이션 작성

springdoc-openapi는 별도 설정이 없어도 `@RestController`, `@RequestMapping` 정보로 API 문서를 생성한다.<br/>
설명을 추가하려면 `io.swagger.v3.oas.annotations` 패키지의 OpenAPI 3 어노테이션을 사용한다.

```java
@RestController
@Tag(name = "가속도 API", description = "가속도 정보 조회 및 등록")
public class EgovAcceleratorAPIController {

    @Operation(summary = "가속도 정보 목록 조회", description = "기기 식별번호로 가속도 정보 목록을 조회한다.")
    @ApiResponse(responseCode = "200", description = "조회 성공")
    @GetMapping("/acl/selectAcceleratorList.do")
    public List<AcceleratorVO> selectAcceleratorList(
            @Parameter(description = "기기 식별번호", required = true) @RequestParam String uuid) {
        ...
    }

    @Operation(summary = "가속도 측정 파일 등록", description = "가속도 측정 결과 파일을 업로드한다.")
    @PostMapping(value = "/acl/uploadAcceleratorFile.do", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public String uploadAcceleratorFile(
            @Parameter(description = "기기 식별번호", required = true) @RequestParam String uuid,
            @Parameter(description = "측정 결과 파일", required = true) @RequestPart MultipartFile file) {
        ...
    }
}
```

```java
@Schema(description = "가속도 정보")
public class AcceleratorVO {

    @Schema(description = "기기 식별번호", example = "A1B2C3", requiredMode = Schema.RequiredMode.REQUIRED)
    private String uuid;

    @Schema(description = "X축 가속도", example = "0.12")
    private double accelX;

    ...
}
```

#### springfox 어노테이션 대응표

springfox(Swagger 2)에서 springdoc-openapi(OpenAPI 3)로 전환할 때는 다음과 같이 어노테이션을 교체한다.

| springfox (`io.swagger.annotations`) | springdoc-openapi (`io.swagger.v3.oas.annotations`) |
|---|---|
| `@Api` | `@Tag` |
| `@ApiIgnore` | `@Hidden`, `@Operation(hidden = true)`, `@Parameter(hidden = true)` |
| `@ApiOperation(value = "foo", notes = "bar")` | `@Operation(summary = "foo", description = "bar")` |
| `@ApiParam` | `@Parameter` |
| `@ApiImplicitParam` | `@Parameter` |
| `@ApiImplicitParams` | `@Parameters` |
| `@ApiModel` | `@Schema` |
| `@ApiModelProperty` | `@Schema` |
| `@ApiModelProperty(allowEmptyValue = true)` | `@Schema(nullable = true)` |
| `@ApiResponse(code = 404, message = "foo")` | `@ApiResponse(responseCode = "404", description = "foo")` |

springfox 2.9.2는 모델 속성의 `allowEmptyValue`를 명세에 반영하지 않았다.
`@Schema(nullable = true)`로 옮기면 명세에 null 허용 표시가 새로 생기고 생성되는 클라이언트 모델 타입이 달라질 수 있으므로, 기존 명세와 같게 유지하려면 이 속성은 옮기지 않는다.

응답 문서화 방식은 다음과 같이 다르다.

| 항목 | springfox | springdoc-openapi |
|---|---|---|
| 자동으로 추가되는 응답 | 모든 API에 401, 403, 404 응답을 추가하고, POST에는 201 응답도 추가한다. | 401, 403, 404, 201 응답을 일괄 추가하지 않는다. `@ApiResponse`가 없으면 반환 타입으로 200 응답을 만들고, `@ControllerAdvice`의 `@ExceptionHandler`(`@ResponseStatus` 지정) 응답은 모든 API에 추가한다. 이 동작은 `springdoc.override-with-generic-response=false`로 끌 수 있다. |
| `@ApiResponse`의 응답 스키마 | 지정한 `response` 타입만 표시한다. | `content`를 지정하지 않으면 메서드 반환 타입을 응답 스키마로 사용한다. |

오류 응답처럼 본문 형식이 다른 경우에는 `content`를 직접 지정한다. 본문 스키마를 표시하지 않으려면 다음과 같이 `content = @Content`를 지정한다.

```java
@ApiResponse(responseCode = "400", description = "입력값 오류", content = @Content)
```

설정 클래스는 다음과 같이 변경한다.

| springfox | springdoc-openapi |
|---|---|
| `@EnableSwagger2` | 필요 없음 |
| `Docket` 빈 (그룹 여러 개) | `GroupedOpenApi` 빈 |
| `Docket` 빈 (그룹 하나) | `springdoc.packages-to-scan`, `springdoc.paths-to-match` 프로퍼티 |
| `ApiInfo`, `ApiInfoBuilder` | `OpenAPI` 빈의 `Info` |
| `PathSelectors.regex("/acl.*")` | `pathsToMatch("/acl/**")` |
| `RequestHandlerSelectors.basePackage(...)` | `packagesToScan(...)` |
| `/v2/api-docs` | `/v3/api-docs` |

### springfox에서 전환할 때 확인할 사항

#### 경로 변경과 접근 제어 규칙

springdoc-openapi는 springfox와 다른 경로로 명세와 화면 리소스를 제공한다.
Spring Security 설정, 인터셉터 제외 목록, 서블릿 필터, 웹 서버나 게이트웨이의 경로 규칙에 springfox 경로가 등록되어 있다면 다음과 같이 새 경로로 옮긴다.

| springfox 경로 | springdoc-openapi 경로 |
|---|---|
| `/swagger-ui.html` | `/swagger-ui.html` (`/swagger-ui/index.html`로 이동한다) |
| `/webjars/**` (Swagger UI 정적 리소스) | `/swagger-ui/**` |
| `/swagger-resources`, `/swagger-resources/**` | `/v3/api-docs/swagger-config` |
| `/v2/api-docs`, `/v2/api-docs?group={그룹명}` | `/v3/api-docs`, `/v3/api-docs/{그룹명}` |
| (없음) | `/v3/api-docs.yaml`, `/v3/api-docs.yaml/{그룹명}` |

springfox 경로에만 설정한 접근 제한은 새 경로에 적용되지 않는다. 기존 규칙을 그대로 두면 명세와 화면이 제한 없이 공개될 수 있으므로, 제한 대상 경로를 새 경로로 변경한다.

다음 그림은 아래 예시의 경로 목록(`SWAGGER_PATHS`)이 springdoc-openapi의 각 경로에 적용되는 관계를 나타낸다.
YAML 형식의 명세(`/v3/api-docs.yaml`)는 `/v3/api-docs/**` 패턴에 포함되지 않으므로 별도로 지정한다.

```mermaid
flowchart LR
    subgraph RULES["SWAGGER_PATHS"]
        R1["/swagger-ui.html"]
        R2["/swagger-ui/**"]
        R3["/v3/api-docs"]
        R4["/v3/api-docs/**"]
        R5["/v3/api-docs.yaml"]
        R6["/v3/api-docs.yaml/**"]
    end
    subgraph PATHS["springdoc-openapi 경로"]
        P1["/swagger-ui.html"]
        P2["/swagger-ui/index.html 등 화면 리소스"]
        P3["/v3/api-docs"]
        P4["/v3/api-docs/{그룹명}"]
        P5["/v3/api-docs/swagger-config"]
        P6["/v3/api-docs.yaml"]
        P7["/v3/api-docs.yaml/{그룹명}"]
    end
    R1 --> P1
    R2 --> P2
    R3 --> P3
    R4 --> P4
    R4 --> P5
    R4 -. "포함되지 않음" .-> P6
    R5 --> P6
    R6 --> P7
```

```java
private static final String[] SWAGGER_PATHS = {
        "/swagger-ui.html", "/swagger-ui/**",
        "/v3/api-docs", "/v3/api-docs/**",
        "/v3/api-docs.yaml", "/v3/api-docs.yaml/**"
};

// SecurityFilterChain 설정
http.authorizeHttpRequests(auth -> auth
        .requestMatchers(SWAGGER_PATHS).hasRole("ADMIN")
        // 이하 기존 규칙
        .anyRequest().authenticated());
```

`springdoc.api-docs.path`나 `springdoc.swagger-ui.path`를 변경했다면 위 목록도 같은 경로로 변경한다.

#### 명세 형식과 operationId

명세를 읽는 클라이언트 코드 생성기, API 게이트웨이, 테스트 도구를 사용한다면 다음 차이를 확인하고 대응한다.

| 항목 | springfox | springdoc-openapi 2.x | 대응 방법 |
|---|---|---|---|
| 명세 형식 | Swagger 2.0 | OpenAPI 3.1 | OpenAPI 3.1을 지원하지 않는 도구는 `springdoc.api-docs.version=openapi_3_0` 프로퍼티로 OpenAPI 3.0 형식을 생성한다. Swagger 2.0 형식은 생성할 수 없다. |
| operationId | `selectAcceleratorListUsingGET` (메서드 이름 뒤에 HTTP 메서드 추가) | `selectAcceleratorList` (메서드 이름 그대로) | 명세로 생성한 클라이언트 코드를 다시 생성한다. 기존 이름을 유지해야 하는 API는 `@Operation(operationId = "selectAcceleratorListUsingGET")`으로 지정한다. |
| 파일 업로드 요청 | 일반 파라미터와 파일 모두 `formData` (파일은 `type: file`) | 일반 파라미터는 `query`, 파일은 `multipart/form-data` 요청 본문(`requestBody`) | 서버 동작은 같다. 명세로 생성한 클라이언트 코드는 업로드 메서드 형식이 달라지므로 다시 생성한다. |

### 운영 환경 설정

springdoc-openapi는 기본으로 `/v3/api-docs`와 Swagger UI를 공개한다. 운영 환경에서는 다음 프로퍼티로 두 기능을 비활성화한다.

```properties
springdoc.api-docs.enabled=false
springdoc.swagger-ui.enabled=false
```

Spring Boot 기반 프로젝트는 운영용 프로파일(application-prod.properties 등)에 설정한다.
기본값을 비활성으로 두고 문서가 필요한 환경에서만 환경 변수로 활성화하는 방식도 사용할 수 있다.

```properties
springdoc.api-docs.enabled=${SPRINGDOC_ENABLED:false}
springdoc.swagger-ui.enabled=${SPRINGDOC_ENABLED:false}
```

web.xml 기반 프로젝트는 같은 이름의 JVM 시스템 프로퍼티(`-Dspringdoc.api-docs.enabled=false`)로 지정할 수 있다.<br/>
운영 환경에서도 문서를 제공해야 한다면 앞의 "경로 변경과 접근 제어 규칙"에 있는 경로 전체의 접근 권한을 Spring Security 등으로 제한한다.

## 참고자료

- [springdoc-openapi v2 문서](https://springdoc.org/v2/)
- [Migrating from SpringFox](https://springdoc.org/v2/#migrating-from-springfox)
- [How to Integrate Open API 3 with Spring project (not Spring Boot)](https://springdoc.org/v2/#how-to-integrate-open-api-3-with-spring-project-not-spring-boot)
- [springdoc-openapi와 Spring Boot 버전 대응표](https://springdoc.org/v2/#what-is-the-compatibility-matrix-of-springdoc-openapi-with-spring-boot)
- [Swagger 2.X Annotations](https://github.com/swagger-api/swagger-core/wiki/Swagger-2.X---Annotations)
