
## 动态sql使用，sqlPart分为if和for两类，分别对于if逻辑判断、for循环场景

### 场景一

query中使用sqlPart动态生成sql； 根据fields参数判断查询那些字段，根据sort判断是否需要排序

```xml
<query>
    <sql>
        select user_id
        <sqlPart type="for" begin="," sourcePath="fields" separator="," item="item">
            #{@item}
        </sqlPart>
        from user
        <sqlPart type="if" condition="${@sort} is not null">
            order by #{@sort}
        </sqlPart>
    </sql>
</query>
```
请求参数
```json
{
	"fields":["user_code","user_name"],
	"sort":"user_code desc"
}
```

- 注意：param参数 空字符串默认会当成null处理，所以在判断sort参数时，我们只需要判断 ${@sort} is not null， 不需要额外判断 ${@sort} != ‘’ 。具体参加param相关文档emptyAsNull属性。


### 场景二

execute中使用sqlPart批量新增，新增的用户数据放入到userList数组中

```xml
<execute>
    <sqls>
        <executeSql>
            INSERT INTO user
            (user_code,
             user_name,
             password,
             create_by,
             create_date)
            VALUES
            <sqlPart type="for" sourcePath="userList">
               (${@user_code},
                ${@user_name},
                ${@password},
                1,
                NOW())
            </sqlPart>
            ON DUPLICATE KEY update user_name = values(user_name)
        </executeSql>
    </sqls>
</execute>

```
请求参数
```json
{
    "userList": [{
        "user_name":"xiaoming",
        "user_code":"xiaoming5",
        "password":123
    },{
        "user_name":"xiaoming",
        "user_code":"xiaoming6",
        "password":123
    }]
}
```

### 场景三

关于动态分组查询问题
有两种方式，传入参数 group_fields 为一个字符串数组 ["role_id","sex"]； 
当group_fields 不可能为空时，使用集合参数的方式，更为简单，也就是代码示例一；
当group_fields可能为空的时候，则使用sqlPart方式；

```xml
<query name="getGroup">
    <sql>
        select count(user_id) as num,
              #{@group_fields}
        from user
        group by #{@group_fields}
    </sql>
</query>

<query name="getGroup1">
    <sql>
        select count(user_id) as num
        <sqlPart type="for" begin="," sourcePath="group_fields" separator="," item="item">
            #{@item}
        </sqlPart>
        from user
        <sqlPart type="for" begin="group by " sourcePath="group_fields" item="item">
            #{@item}
        </sqlPart>
    </sql>
</query>
```

### 场景四

if elseif else用法（版本3.6.0之后，才开始支持elseif和else）

```xml
<query>
    <sql>
         select
            <sqlPart type="if" sourcePath="fields">
                #{@fields}
            </sqlPart>
            <sqlPart type="elseif" sourcePath="code_field">
                 #{@code_field}
            </sqlPart>
            <sqlPart type="elseif" sourcePath="name_field">
                 #{@name_field}
            </sqlPart>
            <sqlPart type="else">
               *
            </sqlPart>
         from sys_user
    </sql>
</query>
```

-  注意：这里sqlPart中的sourcePath="code_field" 效果等同于 condition="${@code_field} is not null"


### 场景五

动态update语句，根据值是否为空判断是否需要更新，结合autoClearComma="true"属性去掉首位多余逗号

```xml
<execute name="update">
    <param name="user_name" dataType="varchar" emptyAsNull="false" />
    <sqls>
        <executeSql>
            update user
            set
                <sqlPart condition="${@user_name} is not null" autoClearComma="true">
                    user_name = ${@user_name},
                </sqlPart>
                <sqlPart condition="${@user_code} is not null" autoClearComma="true">
                    user_code = ${@user_code},
                </sqlPart>
            where user_id = ${@user_id}
        </executeSql>
    </sqls>
</execute>
```

-  注意：参数user_name设置了emptyAsNull属性，这样user_name可以接收空字符串更新入库，否知空字符串当场null处理，无法更新

### 场景六

动态update语句，根据值是否为空判断是否需要更新，结合sqlTrim标签去掉首位多余逗号。

```xml
<execute name="update">
    <param name="user_name" dataType="varchar" emptyAsNull="false" />
    <sqls>
        <executeSql>
            update user
               set
                <sqlTrim>
                    <sqlPart condition="${@user_name} is not null">
                        user_name = ${@user_name},
                    </sqlPart>
                    <sqlPart condition="${@user_code} is not null">
                        user_code = ${@user_code},
                    </sqlPart>
                </sqlTrim>
            where user_id = ${@user_id}
        </executeSql>
    </sqls>
</execute>
```

-  注意：sqlTrim比autoClearComma更灵活，autoClearComma只支持连续的一组sqlPart标签，而sqlTrim可以分多组，通常情况下也更推荐使用sqlTrim来实现
-  同样此处user_name设置了emptyAsNull="false"，即允许user_name修改为空字符串，而user_code不允许。


### 场景七

sqlPart跟在 #WHERE_CLAUSE# 或 #AND_CLAUSE# 后面实现自动补全where或and关键字
 
```xml
<query>
    <sql>
        select  *
        from user
        #WHERE_CLAUSE#
        <sqlPart type="if" sourcePath="user_name" autoCompletion="true">
            user_name like ${@user_name}
        </sqlPart>
        <sqlPart type="if" sourcePath="user_code" autoCompletion="true">
            user_code = ${@user_code}
        </sqlPart>
    </sql>
</query>
```

-  注意：此处sqlPart设置了autoCompletion="true"来声明需要补全，该属性一定要放在 #WHERE_CLAUSE# 或 #AND_CLAUSE# 后才能生效。
