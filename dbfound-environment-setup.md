## dbfound 环境搭建

本文介绍两种接入方式：

- **Spring Boot 项目**：通过 `application.yaml` 配置。
- **原生 Web 项目**：通过 `dbfound-conf.xml` 和 `web.xml` 配置。

当前 `dbfound` 分为两个主要版本系列。下面的示例都以 `jakarta`（4.x）为例。

| 系列 | Servlet 规范 | 对应 Spring Boot |
| --- | --- | --- |
| `dbfound 3.x` | `javax-servlet` | `Spring Boot 2.x` |
| `dbfound 4.x` | `jakarta-servlet` | `Spring Boot 3.x` |

接入时请按上表匹配版本。

### dbfound springboot 项目搭建

**环境要求**

- `JDK 17` 或更高版本。
- 运行环境为 `Tomcat 10` 或更高版本，也可以使用其他兼容的 `Servlet` 容器。

**1. 引入依赖**

创建好 `Maven` 项目后，先引入 `dbfound-spring-boot-starter`。通常还需要引入 `spring-boot-starter-web`，用来提供基础的 `Web` 运行能力：

```xml
<dependencies>
  <dependency>
    <groupId>com.github.nfwork</groupId>
    <artifactId>dbfound-spring-boot-starter</artifactId>
    <version>4.4.6</version>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
</dependencies>
```

**2. 添加配置**

在 `Spring Boot` 的配置文件中加入 `dbfound` 配置，例如 `application.yaml`：

```yml
dbfound:
  system:
    model-modify-check: true
  web:
    base-path: ${@contextPath}
  datasource:
    db0:
      url: jdbc:mysql://127.0.0.1/dbfound?useUnicode=true&characterEncoding=utf8&serverTimezone=GMT%2B8
      driver-class-name: com.mysql.cj.jdbc.Driver
      username: dbfound
      password: dbfound
      dialect: MySqlDialect
```

**3. 准备目录**

- 使用 `dbfoundui` 时，把 `DBFoundUI` 资源包放到 `webapp` 根目录。不使用 `dbfoundui` 可以跳过这一步。
- 在 `classpath` 下创建 `model` 目录，用来存放 `model` 文件。

常见的 `Spring Boot` 资源目录如下：

```text
src/main/resources/
├── application.yaml
└── model/
    └── demo.xml
```

到这里，`dbfound` 的 `Spring Boot` 环境就搭建完成了。

**示例工程**

- 含 `dbfoundui` 的环境样例及源码：[dbfound-springboot-demo](https://github.com/nfwork/dbfound-springboot-demo)
- 前后端分离、纯 API 项目：[dbfound-world](https://github.com/nfwork/dbfound-world)

### dbfound 原生 web 项目搭建

**环境要求**

- `JDK 11` 或更高版本。
- 运行环境为 `Tomcat 10` 或更高版本，也可以使用其他兼容的 `Servlet` 容器。

**1. 引入依赖**

创建好 `Maven` 项目后，在 `pom.xml` 中引入 `dbfound`。非 `Maven` 项目需要手动把相关 `jar` 放到 `WEB-INF/lib`。

```xml
<dependency>
  <groupId>com.github.nfwork</groupId>
  <artifactId>dbfound</artifactId>
  <version>4.4.6</version>
</dependency>
```

**2. 准备目录**

- 在 `classpath` 下创建 `model` 目录，用来存放 `model` 的 XML 文件。
- 在 `classpath` 下创建 `dbfound-conf.xml`。

常见的资源目录如下：

```text
src/main/resources/
├── dbfound-conf.xml
└── model/
    └── demo.xml
```

**3. 编写 dbfound-conf.xml**

下面的示例把 `camelCaseToUnderscore` 设为 `true`：Java 对象序列化时，驼峰会转成下划线。`ResponseObject` 的 `outParam`、`totalCount` 不受这个参数影响，主要是为了适配 `dbfoundui`。Spring 项目不受该参数影响，因为序列化使用 Spring 自己的机制。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<dbfound xmlns="http://dbfound.googlecode.com/conf" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://dbfound.googlecode.com/conf https://raw.githubusercontent.com/nfwork/dbfound/master/tags/conf.xsd">

  <system>
    <camelCaseToUnderscore>true</camelCaseToUnderscore> <!-- java对象序列化时，驼峰转化为下划线 -->
  </system>

  <database>
    <dataSourceConnectionProvide className="com.zaxxer.hikari.HikariDataSource" dialect="MySqlDialect">
      <properties>
        <property name="driverClassName" value="com.mysql.cj.jdbc.Driver" />
        <property name="jdbcUrl" value="jdbc:mysql://127.0.0.1/dbfound?useUnicode=true&characterEncoding=utf8" />
        <property name="username" value="dbfound" />
        <property name="password" value="dbfound" />
      </properties>
    </dataSourceConnectionProvide>
  </database>

  <web>
    <interceptor>com.nfwork.demo.interceptor.AccessCheckInterceptor</interceptor>
    <controllerPaths>com.nfwork.demo.controller</controllerPaths>
    <basePath>${@contextPath}</basePath>
  </web>

</dbfound>
```

**4. 注册过滤器**

在 `web.xml` 中加入 `dbfound` 的启动配置。该配置会注册 `DispatcherFilter`，由它接管请求并分发到 `dbfound` 的处理流程：

```xml
<filter>
  <filter-name>DBFound</filter-name>
  <filter-class>com.nfwork.dbfound.web.DispatcherFilter</filter-class>
</filter>
<filter-mapping>
  <filter-name>DBFound</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
```

使用 `dbfoundui` 时，把 `DBFoundUI` 资源包放到 `webapp` 根目录。

到这里，普通 `Servlet` 项目的 `dbfound` 环境就搭建完成了。环境样例及源码见 [dbfound-demo](https://github.com/nfwork/dbfound-demo)。

---

## dbfound配置参数说明

`Spring Boot` 项目使用 `application.yaml`，非 `Spring Boot` 项目使用 `dbfound-conf.xml`。下面以 `application.yaml` 说明常用参数和默认值：

```yaml
dbfound:
  system:
    open-log: true # 是否打开dbfound日志，默认打开
    log-with-param-sql: false # 是否将完整参数合并打印到sql语句中，而不是使用 ? 占位，默认false
    model-root-path: ${@classpath}/model # model文件根目录，默认 ${@classpath}/model
    model-modify-check: false # 是否实时检查model xml文件更新，用于实现热加载，默认false
    underscore-to-camel-case: false #查询默认使用map返回数据时，是否需要将下划线转化为驼峰，默认false
  web:
    open-session: true # 是否打开session，默认true。关闭后不再获取session中的数据，如项目中不使用session建议关闭。
    base-path: ${@contextPath}  # dbfoundui静态资源的根路径，一般设置为${@contextPath}，也可以不设置。
    json-string-auto-cover: true # get和post参数如果是json字符串，是否自动转化为json对象，默认true。
  datasource:
    db0:
      url: jdbc:mysql://127.0.0.1:3306/dbfound?useUnicode=true&characterEncoding=utf8&serverTimezone=GMT%2B8
      driver-class-name: com.mysql.cj.jdbc.Driver
      username: dbfound
      password: dbfound
      dialect: MySqlDialect
    db1:
      url: jdbc:mysql://127.0.0.1:4306/dbfound?useUnicode=true&characterEncoding=utf8&serverTimezone=GMT%2B8
      driver-class-name: com.mysql.cj.jdbc.Driver
      username: dbfound
      password: dbfound
      dialect: MySqlDialect # 数据库方言，主要用于分页等逻辑
      provide-name: slave  # 数据库连接池名，第一个一般作为默认，不进行设置。多数据源时，用该字段进行区分。
```

### 配置技巧

- 通常使用默认参数即可，有特殊要求时再显式声明。
- 开发过程中，通常在 `application-dev.yaml` 中配置测试环境参数，以实现 `model` 文件自动热加载：

```yaml
dbfound:
  system:
    model-modify-check: true
    # 在idea环境下设置model文件的路径为src下，避免修改后文件没有自动同步到target，导致热加载失效
    model-root-path: ${@projectRoot}/src/main/resources/model
```

- `${@projectRoot}` 无法正确定位路径时，可以直接写绝对路径，用 JVM 参数指定：

```properties
-Ddbfound.system.model-root-path=/Users/john/git/dbfound-world/src/main/resources/model
```
