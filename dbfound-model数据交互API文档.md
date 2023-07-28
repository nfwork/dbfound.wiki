dbfound model数据交互API文档

## 1 model 标签

```html
<model persistenceUnit="mysql" xmlns="http://dbfound.googlecode.com/model">
```

描 述：Model 为最顶层 root标签 命名空间为 http://dbfound.googlecode.com/model

属 性：persistenceUnit：用来指定使用那个数据库连接单元，

与 persistence.xml 中对应一致。可以不设置（调用默认单元）。

子标签：<param> 、 <execute> 、 <query>

## 2param标签

```html
<param name="user_id" dataType="number" scope="session" />
```

描 述：param 标签可以在<model>、<execute>、<query>中定义,作为 sql 执行的参数，

modle 中定义的参数为全局的，所有的 execute 和 query 中都能够使用。

属 性：name：必须，作为唯一标示

dataType：声明为那种数据类型（varchar、number、date、file、boolean、collection）

scope： 声明从那个空间里面取值 （session、 request、 param、 outParam、cookie、header）

sourcePath：声明取值的路径，遵循 el 表达式规范 如 session.user.id

autoSession：是否将参数放入到 session 中（true，false）

autoCookie：是否将参数放入到 cookie 中（true，false）

fileSaveType：文件是保存到数据库，还是文件夹（db，disk）

ioType：声明是输入，还是输出参数（in，out）

Value： 指定默认值

注 意：param 取值有两种方式 ${@paramName} 和 #{@paramName}。前者为动

态设值，后者为静态设值。

## 3 query标签

```html
<query name="load" pagerSize="10">
```

描 述：query 为 model 标签的子标签，在 model 中可以定义多个 query，用 name

属性区分， 一个 model 下 面只能有一个默认的 query 对象， 及没有 name 属性。

属 性：name：唯一标示 model 中的多个 query 对象

pagerSize：设置分页大小

子标签：<param>、 <sql> 、<filter>

```html
<sql>
    select * from sys_user where user_id = ${@user_id}
</sql>
```

描 述：sql 为 query 的子标签，用于定义 query 中对应的 sql 语句；

语句中可以用${@param 名}取定义的 param 参数。

## 4 filter标签

```html
<filter name="user_id" express="user_id = ${@user_id}" >
```

描 述：sql 为 query 的子标签，用于定义 query 中对应的过滤条件

属 性：name：作为唯一标示，当前台传过来的参数与 name 属性匹配时

过滤条件生效。

Express：按照值进行过滤，express中可以遵循${@变量名}取值

声 明：express取值默认是从 parameter 里面取值，如果 param 没有，则

寻找 request，如果还是没有，选择 currentPath 里面的值。

#WHERE\_CLAUSE# 和 #ADN\_CLAUSE# 为 express 的落脚处

## 5 execute标签

```html
<execute name="add">
```

描 述：execute 为 model 标签的子标签，在 model 中可以定义多个 execute，

用 name 属性区分，一个 model 下 面只能有一个默认的 execute 对象，

及没有 name 属性。

属 性：name：唯一标示 model 中的多个 execute 对象

子标签：<param>、 <sqls>

## 6 sqls标签

```xml
<sqls>
    <executeSql></executeSql>
    ...子标签...
</sqls>
```

描 述：sqls 为 execute 中需要执行的 sql 集合

属 性：无

子标签：<executeSql>、<batchSql>、<whenSql>、<querySql>、<collisionSql>、

<javaAction>、<execute>、<query>（调用 model 中的 query对象）

## 7 executeSql标签

```xml
<executeSql>
    insert into sys_user(user_id)values(${@user_id})
</executeSql>
```

描 述：executeSql 为 sqls 的子标签，用于定义 execute 执行对应的 sql 语句；

语句中可以用${@param 名}取定义的 param 参数。

属性：generatedKeyParam 自动生成主键 返回值放入对应的param，该param的ioType为out

          affectedCountParam 修改或删除记录对应的条数，放入对应的param，该param的ioType为out

## 8 batchSql 标签

```xml
<batchSql cursor="select * from sys_user">
    <executeSql></executeSql>
    ...子标签...
</batchSql>
```

描 述：把 cursor 作为查询游标，查询出多行记录，然后循环的执行其子标签。

语句中可以用${@param 名}取定义的 param 参数。查询出来的结果

将放入到 outParam 这个 map 中，参数 param 可以取到里面的值。

子标签：<executeSql>、<batchSql>、<whenSql>、<querySql>、<collisionSql>、

<javaAction>、<execute>、<query>（调用 model 中的 query对象）

## 9 whenSql标签

```xml
<whenSql when="${@user_id} = 1">
    <executeSql></executeSql>
    ...子标签...
</whenSql>
```

描 述：把 when 作为条件，当成立的时候执行其子标签。

语句中可以用${@param 名}取定义的 param 参数。

子标签：<executeSql>、<batchSql>、<whenSql>、<querySql>、<collisionSql>、

<javaAction>、<execute>、<query>（调用 model 中的 query对象）

## 10 querysql标签

```xml
<querySql>
    Select * from sys_user
</querySql>
```

描 述：querySql 为 sqls 的子标签，用于定义 execute 执行对应的 sql 语句；

语句中可以用${@param 名}取定义的 param 参数。 查询出来的结果对对应参数

进行赋值操作。

## 11 collisionSql标签

```xml
<collisionSql where="${@user_id} = 1" message="user_id 为 1 的数据已存在！">
```

描 述：把 where 作为条件，当成立的时候抛出 message 定义的消息。

属 性：where：碰撞条件

Message：抛出的错误消息

