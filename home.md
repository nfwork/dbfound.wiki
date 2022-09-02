## 前言：

    如互联网行业，管理后台具有一些明显的特点，1、系统多；2、系统小；3、开发周期短，上线快，4、需求变化快。为了满足这些个性化的要求，我们需要一套快速应用开发平台，来满足这些快速迭代需求。

    dbfound是笔者在2011年开始起草的一个持久层框架，2012年发布1.0版本，在googlecode开源；2015年迁移到github；目前最新版本2.6.6。

    框架最初的想法是提供一个容器，把sql以xml载体，部署运行在容器中，就可以对外提供curd等接口服务；这就是dbfound的起源；dbfound为快捷而生。

    期初的dbfound只提供了rest http接口来操控数据库，在1.3版本后出现了一个新的灵感，如果有一套UI框架 也像配置sql一样 来配置界面，并且能与保存sql的xml绑定，而进行自动的增删改查，那会是一个怎么样的东西；于是有了dbfoundui。dbfoundui为款速ui开发而生，极大的简化了web前端编程的难度。

    最初的dbfound结合后面的dbfoundui，组成了现在的dbfound；dbfound为快捷而生。dbfound注重后端的数据库编程，简化编程技术难点、缩减编程时间成本，对于管理后台类的数据接口非常实用；dbfoundui注重前端界面编码，以标签可配置的方式 提供简介的界面开发，在管理后台领域得到广泛认可。

## dbfound 编程案例

```xml
<?xml version="2.0" encoding="UTF-8"?>
<model xmlns="http://dbfound.googlecode.com/model" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://dbfound.googlecode.com/model https://dbfound.googlecode.com/svn/tags/v2/model.xsd">
    <query>
        <sql>
         <![CDATA[
            SELECT
                u.user_id,
                u.user_name,
                u.role_id,
                u.user_code,
                u.status,
                DATE_FORMAT(u.create_date,'%Y-%m-%d') create_date,
                DATE_FORMAT(u.last_update_date,'%Y-%m-%d') last_update_date,
                (select CONCAT(CONCAT(user_code,'-'),user_name) from sys_user where user_id =u.last_update_by) last_update_user,
                u.create_date date,
                u.password
            FROM SYS_USER u
            #WHERE_CLAUSE#
            order by u.user_code
         ]]>
        </sql>
        <filter name="timefrom" express="create_date &gt;= ${@timefrom}" />
        <filter name="timeto" express="create_date &lt;= ${@timeto}" />
        <filter name="user_code" express="user_code like '#{@user_code}'" />
        <filter name="user_name" express="user_name like ${@user_name}" />
        <filter name="role_id" express="role_id = ${@role_id}" />
        <filter name="status_code" express="status = ${@status_code}" />
    </query>
</model>
```

    上述为一个查询 表 fnd\_teacher 的一个 model 文件,目录：model/sys/user.xml，有六个过滤条件 timefrom、timeto、user\_code、user\_name、role\_id、status_code。当前台传入这些参数时，过滤条件生效。

我们可以通过 http://localhost:8080/dbfound/sys/user.query 访问。得到如同下图的 json 数据。执行 sql 自动根据传输过来的参数，拼接过滤条件。

[![](http://static.oschina.net/uploads/space/2014/0929/092556_Ki9C_448179.jpg)](http://static.oschina.net/uploads/space/2014/0929/092556_Ki9C_448179.jpg)


## 更多案列
[ https://github.com/nfwork/dbfound/wiki/dbfound-world-%E5%90%8E%E5%8F%B0%E6%8E%A5%E5%8F%A3%E5%8D%81%E5%A4%A7%E5%9C%BA%E6%99%AF%E6%A1%88%E4%BE%8B%EF%BC%8C%E5%8E%9F%E6%9D%A5%E5%90%8E%E5%8F%B0%E5%8F%AF%E4%BB%A5%E5%A6%82%E6%AD%A4%E7%AE%80%E5%8D%95）](https://github.com/nfwork/dbfound/wiki/dbfound-%E5%90%8E%E5%8F%B0%E6%8E%A5%E5%8F%A3%E5%BC%80%E5%8F%91-%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8%E6%A1%88%E4%BE%8B)