## 前言：

    如互联网行业，管理后台具有一些明显的特点，1、系统多；2、系统小；3、开发周期短，上线快，4、需求变化快。为了满足这些个性化的要求，我们需要一套快速应用开发平台，来满足这些快速迭代需求。

    dbfound是笔者在2011年开始起草的一个持久层框架，2012年发布1.0版本，在googlecode开源；2015年迁移到github；目前最新版本3.3.6。

    框架最初的想法是提供一个容器，把sql以xml载体，部署运行在容器中，就可以对外提供curd等接口服务；这就是dbfound的起源；dbfound为快捷而生。

    期初的dbfound只提供了rest http接口来操控数据库，在1.3版本后出现了一个新的灵感，如果有一套UI框架 也像配置sql一样 来配置界面，并且能与保存sql的xml绑定，而进行自动的增删改查，那会是一个怎么样的东西；于是有了dbfoundui。dbfoundui为款速ui开发而生，极大的简化了web前端编程的难度。

    最初的dbfound结合后面的dbfoundui，组成了现在的dbfound；dbfound为快捷而生。dbfound注重后端的数据库编程，简化编程技术难点、缩减编程时间成本，对于管理后台类的数据接口非常实用；dbfoundui注重前端界面编码，以标签可配置的方式 提供简介的界面开发，在管理后台领域得到广泛认可。

## dbfound 编程案例

```xml
<?xml version="2.0" encoding="UTF-8"?>
<model xmlns="http://dbfound.googlecode.com/model" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://dbfound.googlecode.com/model https://dbfound.googlecode.com/svn/tags/v2/model.xsd">
    <query adapter="com.gomo.admin.adapter.UserAdapter">
        <sql>
            SELECT
                user_id,
                username,
                nick_name,
                password,
                enabled,
                create_time,
                update_time,
                roles
            FROM SYS_USER u
            #WHERE_CLAUSE#
            <sqlPart type="if" condition="${@sort} is not null">
                order by #{@sort}
            </sqlPart>
        </sql>
        <filter name="username" dataType="varchar" express="username like concat('%', ${@username}, '%')" />
        <filter name="nick_name" dataType="varchar" express="nick_name like concat('%', ${@nick_name}, '%') " />
        <filter name="enabled" dataType="number" express="enabled = ${@enabled}" />
    </query>
</model>
```

    上述为一个查询 表 fnd\_teacher 的一个 model 文件,目录：model/sys/user.xml，有六个过滤条件 timefrom、timeto、user\_code、user\_name、role\_id、status_code。当前台传入这些参数时，过滤条件生效。

我们可以通过 http://localhost:8080/dbfound/sys/user.query 访问。得到如同下图的 json 数据。执行 sql 自动根据传输过来的参数，拼接过滤条件。

[![](http://static.oschina.net/uploads/space/2014/0929/092556_Ki9C_448179.jpg)](http://static.oschina.net/uploads/space/2014/0929/092556_Ki9C_448179.jpg)


## 更多案列
https://github.com/nfwork/dbfound/wiki/dbfound%E5%90%8E%E7%AB%AFapi%E6%8E%A5%E5%8F%A3%E5%BC%80%E5%8F%91%E5%AE%9E%E6%88%98%E6%A1%88%E4%BE%8B