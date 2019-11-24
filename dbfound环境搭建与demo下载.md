## 前言

    本章主要介绍怎么去搭建dbfound开发环境，从两个方面进行讲述：

        1、dbfound开发环境搭建；

        2、dbfound+springboot环境搭建；

## dbfound开发环境搭建

    首先我们说一下环境基本要求，jdk1.6或更高版本，运行环境tomcat6或更高版本、或其他servlet容器；

    在创建好maven项目后，我们第一步就是要在pom.xml中引入dbfound依赖（非maven项目就自己把依赖jar导入到lib），因为web项目编译需要，我们也引入了servlet和jsp相关依赖；

```xml
<dependencies>

  <dependency>
     <groupId>com.github.nfwork</groupId>
     <artifactId>dbfound</artifactId>
     <version>2.4.6</version>
  </dependency>

</dependencies>
```

    然后在classpath下面 创建dbfound-conf.xml 、dbfound-mvc.xml、model文件夹；

    配置文件dbfound-conf.xml内如如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<dbfound xmlns="http://dbfound.googlecode.com/conf" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://dbfound.googlecode.com/conf https://raw.githubusercontent.com/nfwork/dbfound/master/tags/conf.xsd">

 <system>
    <openLog>true</openLog>
    <modeRootPath>${@classpath}/model</modeRootPath>
 </system>

 <database>
     <dataSourceConnectionProvide className="org.apache.commons.dbcp.BasicDataSource" dialect="MySqlDialect">
        <properties>
            <property name="driverClassName" value="com.mysql.jdbc.Driver" />
            <property name="url" value="jdbc:mysql://192.168.1.111/dbfound?useUnicode=true&amp;characterEncoding=utf8" />
            <property name="username" value="dbfound" />
            <property name="password" value="dbfound" />
        </properties>
     </dataSourceConnectionProvide>

   </database>
</dbfound>
```

配置文件dbfound-mvc.xml内容如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<dbfound-mvc xmlns="http://dbfound.googlecode.com/mvc" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://dbfound.googlecode.com/mvc https://raw.githubusercontent.com/nfwork/dbfound/master/tags/mvc.xsd">

    <devMode value="true" />
    <action name="sys/role" class="com.nfwork.demo.sys.RoleControl" />
</dbfound-mvc>
```

然后再web.xml中加入dbfound启动配置如下：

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

    最后我们把DBFoundUI资源包放入到webapp跟目录下面；

    这样我们就完成了dbfound的环境搭建，如下图：

![](https://oscimg.oschina.net/oscnet/cc27440faec3c61fd646ba31ea31de1de69.jpg)

    环境样例demo及源码请从 [https://github.com/nfwork/dbfound-demo](https://github.com/nfwork/dbfound-demo) 下载；

## dbfound+springboot环境搭建

    首先我们说一下环境基本要求，jdk1.8或更高版本，运行环境tomcat8或更高版本、或其他servlet容器；

    在创建好maven项目后，首席引入dbfound-spring-boot-starter依赖，如下：

```xml
<dependencies>
  <dependency>
     <groupId>com.github.nfwork</groupId>
     <artifactId>dbfound-spring-boot-starter</artifactId>
     <version>2.1.0</version>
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

```java
server.servlet.jsp.init-parameters.development=true

spring.jackson.date-format=yyyy-MM-dd HH:mm:ss
spring.jackson.time-zone=GMT+8

dbfound.web.openSession=true
dbfound.datasource.db0.url=jdbc:mysql://127.0.0.1:3306/dbfound
dbfound.datasource.db0.username=dbfound
dbfound.datasource.db0.password=dbfound
dbfound.datasource.db0.dialect=MySqlDialect
```

  然后在web跟目录webapp下面放入DBFoundUI资源包（如果不使用dbfoundui，该步可以省去）；在claspath下面创建model文件夹，存放model文件；

  这样我们就完成了dbfound+springboot环境搭建，如下图：

![](https://oscimg.oschina.net/oscnet/9f3ca5ca1177131b15f90c9ef0cb4e51f18.jpg)

环境样例demo及源码请到 [https://github.com/nfwork/dbfound-springboot-demo](https://github.com/nfwork/dbfound-springboot-demo) 下载；