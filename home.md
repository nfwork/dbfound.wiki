## 前言：

    如互联网行业，管理后台具有一些明显的特点，1、系统多；2、系统小；3、开发周期短，上线快，4、需求变化快。为了满足这些个性化的要求，我们需要一套快速应用开发平台，来满足这些快速迭代需求。

    dbfound是笔者在2011年开始起草的一个持久层框架，2012年发布1.0版本，在googlecode开源；2015年迁移到github；目前最新版本3.6.0。

    框架最初的想法是提供一个容器，把sql以xml载体，部署运行在容器中，就可以对外提供curd等接口服务；这就是dbfound的起源；dbfound为快捷而生。

    期初的dbfound只提供了rest http接口来操控数据库，在1.3版本后出现了一个新的灵感，如果有一套UI框架 也像配置sql一样 来配置界面，并且能与保存sql的xml绑定，而进行自动的增删改查，那会是一个怎么样的东西；于是有了dbfoundui。dbfoundui为款速ui开发而生，极大的简化了web前端编程的难度。

    最初的dbfound结合后面的dbfoundui，组成了现在的dbfound；dbfound为快捷而生。dbfound注重后端的数据库编程，简化编程技术难点、缩减编程时间成本，对于管理后台类的数据接口非常实用；dbfoundui注重前端界面编码，以标签可配置的方式 提供简介的界面开发，在管理后台领域得到广泛认可。

## dbfound 编程案例

创建文件user.xml放入到resources下的model目录，定义用户查询接口，可以根据user_name、user_code进行查询； limit和start控制分页逻辑；

```xml
<?xml version="2.0" encoding="UTF-8"?>
<model xmlns="http://dbfound.googlecode.com/model" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
xsi:schemaLocation="http://dbfound.googlecode.com/model https://raw.githubusercontent.com/nfwork/dbfound/master/tags/model.xsd">
    <query>
        <sql>
            SELECT
                u.user_id,
                u.user_name,
                u.user_code,
                u.create_date,
                u.create_by
            FROM user u
            #WHERE_CLAUSE#
        </sql>
        <filter name="user_code" express="user_code = ${@user_code}"/>
        <filter name="user_name" express="user_name like ${@user_name}"/>
    </query>
</model>
```

我们可以通过 http://localhost:8080/dbfound/user.query 访问。
```json
{
    "user_name" : "小明",
    "limit"     : 10,
    "start"     : 0
}
```

返回结构如下：
```json
{
    "success": true,
    "message": "success",
    "outParam": null,
    "datas": [
        {
            "create_by": 1,
            "password": "123456123",
            "user_code": "xiaoming",
            "user_id": 1,
            "user_name": "小明",
            "create_date": "2021-08-01 00:00:00"
        }
    ],
    "totalCounts": 1
}
```

## dbfound model api 文档
https://github.com/nfwork/dbfound/wiki/dbfound-model-api

## dbfound ui api 文档
https://github.com/nfwork/dbfound/wiki/dbfound-ui-api

## dbfound java api 文档
https://github.com/nfwork/dbfound/wiki/dbfound-java-api

## dbfound mvc api 文档
https://github.com/nfwork/dbfound/wiki/dbfound-mvc-api

## dbfound 环境搭建
https://github.com/nfwork/dbfound/wiki/dbfound-environment-setup

## dbfound example 使用案列
https://github.com/nfwork/dbfound/wiki/dbfound-model-example
