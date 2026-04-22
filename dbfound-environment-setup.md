
## dbfound环境搭建

- 当前dbfound分两个大版本进行开发，dbfound 3.x系列对应javax-servlet，dbfound 4.x对应yakarta-servlet，下面都以javax为例子说明；

- 首先我们说一下环境基本要求，jdk1.8或更高版本，运行环境tomcat8或更高版本、或其他servlet容器；

- 在创建好maven项目后，我们第一步就是要在pom.xml中引入dbfound依赖（非maven项目就自己把依赖jar导入到lib），因为web项目编译需要，我们也引入了servlet和jsp相关依赖；

```xml
<dependencies>

  <dependency>
     <groupId>com.github.nfwork</groupId>
     <artifactId>dbfound</artifactId>
     <version>3.6.6</version>
  </dependency>

</dependencies>
```
- 在classpath下创建model文件夹，用于存放model xml文件
- 然后在classpath下创建dbfound-conf.xml；
- 配置文件dbfound-conf.xml内如如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<dbfound xmlns="http://dbfound.googlecode.com/conf" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://dbfound.googlecode.com/conf https://raw.githubusercontent.com/nfwork/dbfound/master/tags/conf.xsd">

 <system>
    <openLog>true</openLog>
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

- 然后再web.xml中加入dbfound启动配置如下：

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

- 如果需要使用dbfoundui，我们把DBFoundUI资源包放入到webapp跟目录下面；
- 这样我们就完成了dbfound的环境搭建；
- 环境样例demo及源码请从 [https://github.com/nfwork/dbfound-demo](https://github.com/nfwork/dbfound-demo) 下载；


## dbfound+springboot环境搭建

- 首先我们说一下环境基本要求，jdk1.8或更高版本，运行环境tomcat8或更高版本、或其他servlet容器；
- dbfound 3.x系列对应 springboot 2.x，dbfound 4.x系列对应springboot 3.x，使用时注意版本；
- 在创建好maven项目后，首席引入dbfound-spring-boot-starter依赖，如下：

```xml
<dependencies>
  <dependency>
     <groupId>com.github.nfwork</groupId>
     <artifactId>dbfound-spring-boot-starter</artifactId>
     <version>3.6.6</version>
  </dependency>
  <dependency>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
  <dependency>
     <groupId>org.apache.tomcat.embed</groupId>
     <artifactId>tomcat-embed-jasper</artifactId>
  </dependency>
 </dependencies>
```

然后在springboot的配置文件中，加入dbfound的配置：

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

- 然后在web跟目录webapp下面放入DBFoundUI资源包（如果不使用dbfoundui，该步可以省去）；
- 在claspath下面创建model文件夹，存放model文件；
- 这样我们就完成了dbfound+springboot环境搭建；
- 环境样例demo及源码（含dbfoundui）请到 https://github.com/nfwork/dbfound-springboot-demo 下载；
- 前后端分离，纯api项目请到 https://github.com/nfwork/dbfound-world 下载；


## dbfound配置参数说明
spring项目配置application.yaml文件，非springboot项目使用dbfound-conf.xml文件进行配置，下面以application.yaml对参数进行说明。如果默认值
```yaml
dbfound:
  system:
    open-log: true #是否打开dbfound日志,默认打开
    log-with-param-sql: false #是否将完整参数融合打印在sql语句里面，而非 ? ，默认false
    model-root-path: ${@classpath}/model #model文件的根目录，默认 ${@classpath}/model
    model-modify-check: false #是否实时检查model xml文件是否更新，实现热加载，默认false
  web:
    open-session: true #是否打开session，默认true。关闭后再不获取session中的数据，如项目中不使用session建议关闭。
    base-path: ${@contextPath}  #dbfoundui静态资源的跟路径，一般设置为${@contextPath}，也可以不设置。
    json-string-auto-cover: true #get和post参数，如果是json字符串，是否自动转化为json对象，默认true。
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
- 通常情况下使用默认参数就可以了，如有特殊要求时再进行配置声明。  
- 在开发过程中，我们通常在application-dev.yaml配置相应的测试参数，以实现model文件自动热加载
```yaml
dbfound:
  system:
    model-modify-check: true
    #在idea环境下设置model文件的路径为src下，避免修改后文件没有自动同步到target，导致热加载失效
    model-root-path: ${@projectRoot}/src/main/resources/model
```


