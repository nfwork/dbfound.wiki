
## 动态sql使用，dbfound在3.3.6之前对动态sql支持较差，3.3.6引入sqlPart标签，实现动态sql
sqlPart分为if和for两类，分别对于if逻辑判断、for循环场景

### 1、query中使用sqlPart动态生成sql； 根据fields参数判断查询那些字段，根据sort判断是否需要排序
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


### 2、execute中使用sqlPart批量新增，新增的用户数据放入到userList数组中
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

### 3、关于动态分组查询问题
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

### 4、if elseif else用法
**3.6.0之后才开始支持elseif和else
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


### 具体案例代码参考dbfound-world项目中的usePart.xml
https://github.com/nfwork/dbfound-world
