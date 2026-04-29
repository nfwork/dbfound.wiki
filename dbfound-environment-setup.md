## dbfound环境搭建

- 当前 `dbfound` 分为两个主要版本系列：`dbfound 3.x` 对应 `javax-servlet`，`dbfound 4.x` 对应 `jakarta-servlet`。下面示例均以 `javax` 版本为例进行说明；

- 环境基本要求：`JDK 1.8` 或更高版本，运行环境为 `Tomcat 8` 或更高版本，也可以使用其他兼容的 `Servlet` 容器；

- 创建好 `Maven` 项目后，第一步是在 `pom.xml` 中引入 `dbfound` 依赖。非 `Maven` 项目需要手动将相关 `jar` 包导入到 `WEB-INF/lib` 目录；

```xml
<dependencies>

  <dependency>
     <groupId>com.github.nfwork</groupId>
     <artifactId>dbfound</artifactId>
     <version>3.6.8</version>
  </dependency>

</dependencies>
```

- 在 `classpath` 下创建 `model` 文件夹，用于存放 `model xml` 文件；
- 然后在 `classpath` 下创建 `dbfound-conf.xml` 配置文件；
- 一个常见的资源目录结构如下：

```text
src/main/resources/
+-- dbfound-conf.xml
`-- model/
    `-- demo.xml
```

- `dbfound-conf.xml` 配置文件内容示例如下：
- 注意：这里配置了`camelCaseToUnderscore=true`要求java对象序列化时，驼峰转化为下划线。但是ResponseObject的outParam、totalCount不受影响，主要为了适配`dbfoundui`，即在纯dbfound项目中，该配置对ResponseObject不生效。spring项目中不受该参数影响，项目使用spring的序列化机制。
 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<dbfound xmlns="http://dbfound.googlecode.com/conf" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://dbfound.googlecode.com/conf https://raw.githubusercontent.com/nfwork/dbfound/master/tags/conf.xsd">

 <system>
    <openLog>true</openLog>
    <camelCaseToUnderscore>true</camelCaseToUnderscore> <!-- java对象序列化时，驼峰转化为下划线 -->
 </system>

 <database>
    <dataSourceConnectionProvide className="com.zaxxer.hikari.HikariDataSource" dialect="MySqlDialect">
	<properties>
	    <property name="driverClassName" value="com.mysql.cj.jdbc.Driver" />
	    <property name="jdbcUrl" value="jdbc:mysql://127.0.0.1/dbfound?useUnicode=true&amp;characterEncoding=utf8" />
	    <property name="username" value="dbfound" />
	    <property name="password" value="dbfound" />
	</properties>
     </dataSourceConnectionProvide>
  </database>

  <web>
     <interceptor>com.nfwork.demo.interceptor.AccessCheckInterceptor</interceptor>
     <controllerPaths>com.nfwork.demo.controller</controllerPaths>
  </web>

</dbfound>
```

- 然后在 `web.xml` 中加入 `dbfound` 启动配置。该配置会注册 `DispatcherFilter`，用于接管请求并分发到 `dbfound` 的处理流程中：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns="http://java.sun.com/xml/ns/javaee"
 xmlns:jsp="http://java.sun.com/xml/ns/javaee/jsp"
 xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
 version="2.5">
 
  <filter>
     <filter-name>DBFound</filter-name>
     <filter-class>com.nfwork.dbfound.web.DispatcherFilter</filter-class>
  </filter>
  <filter-mapping>
     <filter-name>DBFound</filter-name>
     <url-pattern>/*</url-pattern>
  </filter-mapping>
 
</web-app>
```

- 如果需要使用 `dbfoundui`，将 `DBFoundUI` 资源包放入 `webapp` 根目录下；
- 到这里，普通 `Servlet` 项目的 `dbfound` 环境就搭建完成了；
- 环境样例 `demo` 及源码请从 [https://github.com/nfwork/dbfound-demo](https://github.com/nfwork/dbfound-demo) 下载；

---

## dbfound+springboot环境搭建

- 环境基本要求：`JDK 1.8` 或更高版本，运行环境为 `Tomcat 8` 或更高版本，也可以使用其他兼容的 `Servlet` 容器；
- `dbfound 3.x` 系列对应 `Spring Boot 2.x`，`dbfound 4.x` 系列对应 `Spring Boot 3.x`，使用时请注意版本匹配；
- 创建好 `Maven` 项目后，首先引入 `dbfound-spring-boot-starter` 依赖。通常还需要引入 `spring-boot-starter-web`，用于提供基础的 `Web` 运行能力：

```xml
<dependencies>
  <dependency>
     <groupId>com.github.nfwork</groupId>
     <artifactId>dbfound-spring-boot-starter</artifactId>
     <version>3.6.8</version>
  </dependency>
  <dependency>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
 </dependencies>
```

然后在 `Spring Boot` 的配置文件中加入 `dbfound` 配置，例如 `application.yaml`：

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

- 然后在 `webapp` 根目录下放入 `DBFoundUI` 资源包。如果不使用 `dbfoundui`，该步骤可以省略；
- 在 `classpath` 下创建 `model` 文件夹，用于存放 `model` 文件；
- 一个常见的 `Spring Boot` 资源目录结构如下：

```text
src/main/resources/
+-- application.yaml
`-- model/
    `-- demo.xml
```

- 到这里，`dbfound + Spring Boot` 环境就搭建完成了；
- 环境样例 `demo` 及源码（含 `dbfoundui`）请到 [https://github.com/nfwork/dbfound-springboot-demo](https://github.com/nfwork/dbfound-springboot-demo) 下载；
- 前后端分离、纯 `api` 项目请到 [https://github.com/nfwork/dbfound-world](https://github.com/nfwork/dbfound-world) 下载；

---

## dbfound配置参数说明

`Spring Boot` 项目通常使用 `application.yaml` 文件进行配置，非 `Spring Boot` 项目使用 `dbfound-conf.xml` 文件进行配置。下面以 `application.yaml` 为例说明常用参数及默认值：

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

**配置技巧**
- 通常情况下使用默认参数即可，有特殊要求时再显式声明配置项；
- 开发过程中，通常会在 `application-dev.yaml` 中配置测试环境参数，以实现 `model` 文件自动热加载；

```yaml
dbfound:
  system:
    model-modify-check: true
    # 在idea环境下设置model文件的路径为src下，避免修改后文件没有自动同步到target，导致热加载失效
    model-root-path: ${@projectRoot}/src/main/resources/model
```


