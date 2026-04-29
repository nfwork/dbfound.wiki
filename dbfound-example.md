### 准备工作
创建一个 `Spring Boot` 项目，引入 `dbfound-spring-boot-start` 依赖，并编写好启动类。

然后创建数据库表 `user`，并配置好 `dbfound` 的数据库连接信息。本文后续示例都会基于这张表展开。
```sql
CREATE TABLE `user` (
  `user_id` int(11) NOT NULL AUTO_INCREMENT,
  `user_code` varchar(100) NOT NULL,
  `user_name` varchar(200) NOT NULL,
  `password` varchar(50) NOT NULL,
  `create_date` datetime NOT NULL,
  `create_by` int(11) NOT NULL,
  PRIMARY KEY (`user_id`),
  UNIQUE KEY  (`user_code`) 
);
```
### 1、查询案例
在 `resources/model` 目录下创建 `user.xml`，用于定义用户查询接口。

该接口支持按 `user_name`、`user_code`、`time_from`、`time_to` 过滤数据；`limit` 和 `start` 用于控制分页。
```xml
<?xml version="1.0" encoding="UTF-8"?>
<model xmlns="http://dbfound.googlecode.com/model" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://dbfound.googlecode.com/model https://raw.githubusercontent.com/nfwork/dbfound/master/tags/model.xsd">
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
        <filter name="time_from" dataType="date" express="create_date &gt;= ${@time_from}" />
        <filter name="time_to" dataType="date" express="create_date &lt;= ${@time_to}" />
        <filter name="user_code" dataType="varchar" express="user_code like ${@user_code}" />
        <filter name="user_name" dataType="varchar" express="user_name like ${@user_name}" />
    </query>
</model>
```
请求地址为 `http://localhost:8080/user.query`。示例中使用 `Content-Type: application/json` 方式提交参数：
```json
{
    "user_name" : "小明",
    "user_code" : "",
    "time_from" : "2022-05-08",
    "time_to"   : "",
    "limit"     : 10,
    "start"     : 0
}
```
返回结构如下：
```json
{
    "success": true,
    "message": "success",
    "out_param": null,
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
    "total_counts": 1
}
```
### 2、新增案例
在案例 1 创建的 `user.xml` 中，新增一个名为 `add` 的 `execute`，用于添加用户。

正常业务中，`create_by` 通常会从登录 `session` 中获取；为了让示例更简单，这里直接写成 `1`。
```xml
<execute name="add">
    <sqls>
        <collisionSql
            where="exists (select 1 from user where user_code= ${@user_code})"
            message="用户编号:#{@user_code} 已经使用！" />
        <executeSql>
        INSERT INTO user
               (user_code,
                user_name,
                password,
                create_by,
                create_date)
            VALUES
                (${@user_code},
                ${@user_name},
                ${@password},
                1,
                NOW())
        </executeSql>
    </sqls>
</execute>
```
请求地址为 `http://localhost:8080/user.execute!add`，传入如下参数：
```json
{
	"user_name" : "小明",
	"user_code" : "xiaoming",
	"password"  : "123456123"
}
```
返回结果如下：
```json
{
    "success": true,
    "message": "success",
    "out_param": null
}
```
### 3、修改案例
创建一个名为 `update` 的 `execute`，用于根据 `user_id` 修改用户名称。
```xml
<execute name="update">
    <sqls>
        <executeSql>
            update user set 
                user_name = ${@user_name}
            where user_id = ${@user_id} 
        </executeSql>
    </sqls>
</execute>
```
请求地址为 `http://localhost:8080/user.execute!update`，请求参数如下：
```json
{
	"user_name" : "小明1",
	"user_id" : 1
}
```
### 4、删除案例
创建一个名为 `delete` 的 `execute`，用于删除用户。这里通过 `batchSql` 支持批量删除，每次循环处理 `userList` 中的一条数据。
```xml
<execute name="delete">
    <sqls>
        <batchSql sourcePath="userList">
            <executeSql>
                delete from user where user_id= ${@user_id}
            </executeSql>
        </batchSql>
    </sqls>
</execute>
```
请求地址为 `http://localhost:8080/user.execute!delete`，请求参数如下：
```json
{
	"userList":[
		{"user_id":1},
		{"user_id":2}
	]
}
```
### 5、保存案例
创建一个名为 `save` 的 `execute`，用于统一处理新增和修改。

当 `user_id` 为空时调用新增逻辑；否则调用修改逻辑。注意：`otherwiseSql` 需要 `dbfound 3.0.1` 及以上版本才支持。
```xml
<execute name="save">
    <sqls>
        <whenSql when="${@user_id} is null">
            <execute name="add"/>
        </whenSql>
        <otherwiseSql>
            <execute name="update" />
        </otherwiseSql>
    </sqls>
</execute>
```
新增时可以不传 `user_id`：
```json
{
    "user_name" : "小李",
    "user_code" : "xiaoli",
    "password"  : "123456123"
}
```

修改时传入 `user_id` 即可：
```json
{
    "user_id"   : 1,
    "user_name" : "小明1"
}
```

### 6、批量导入用户
创建 `userBatch.xml` 文件，用于定义批量导入接口。

该示例使用 `batchExecuteSql` 一次性生成批量插入语句；如果 `user_code` 已存在，则通过 `ON DUPLICATE KEY update` 更新用户名。
```xml
<?xml version="1.0" encoding="UTF-8"?>
<model xmlns="http://dbfound.googlecode.com/model" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://dbfound.googlecode.com/model https://raw.githubusercontent.com/nfwork/dbfound/master/tags/model.xsd">
    <execute>
        <sqls>
            <batchExecuteSql sourcePath="userList">
                 INSERT INTO user
                       (user_code,
                        user_name,
                        password,
                        create_by,
                        create_date)
                    VALUES
                    #BATCH_TEMPLATE_BEGIN#
                        (${@user_code},
                        ${@user_name},
                        ${@password},
                        1,
                        NOW())		
                    #BATCH_TEMPLATE_END#	
                    ON DUPLICATE KEY update user_name = values(user_name)
            </batchExecuteSql>
        </sqls>
    </execute>
</model>
```
请求地址为 `http://localhost:8080/userBatch.execute`，请求参数如下：
```json
{
  "userList":[
    {
      "user_name" : "小明",
      "user_code" : "xiaoming",
      "password"  : "123456123"
    },
    {
      "user_name" : "小杨",
      "user_code" : "xiaoyang",
      "password"  : "123456123"
    }
  ]
}
```
### 7、批量查询案例
有些页面初始化时，需要同时加载多个下拉框或基础数据。如果逐个请求接口，前端需要发起多次请求；这里可以通过一个 `execute` 一次性返回多组查询结果。

在 `userBatch.xml` 中添加一个名为 `batchGet` 的 `execute`：
```xml
<execute name="batchGet">
    <sqls>
        <query modelName="user" name="" rootPath="outParam.data1"/>
        <query modelName="user" name="" rootPath="outParam.data2"/>
    </sqls>
</execute>
```
请求接口地址为 `http://localhost:8080/userBatch.execute!batchGet`。

返回结果如下：
```json
{
    "success": true,
    "message": "success",
    "out_param": {
        "data2": [
            {
                "create_by": 1,
                "user_code": "xiaoming",
                "user_id": 2,
                "user_name": "小明",
                "create_date": "2022-05-29 10:53:19"
            },
            {
                "create_by": 1,
                "user_code": "xiao杨",
                "user_id": 3,
                "user_name": "小杨",
                "create_date": "2022-05-29 10:53:19"
            }
        ],
        "data1": [
            {
                "create_by": 1,
                "user_code": "xiaoming",
                "user_id": 2,
                "user_name": "小明",
                "create_date": "2022-05-29 10:53:19"
            },
            {
                "create_by": 1,
                "user_code": "xiao杨",
                "user_id": 3,
                "user_name": "小杨",
                "create_date": "2022-05-29 10:53:19"
            }
        ]
    }
}
```
### 8、批量添加 有 `user_id` 就修改，没有就新增；
在 `userBatch.xml` 中新增一个名为 `batchAdd` 的 `execute`，用于批量保存用户。

每条数据都会先判断是否存在 `user_id`：有 `user_id` 时调用 `user.xml` 中的 `update`，没有 `user_id` 时调用 `user.xml` 中的 `add`。
```xml
<execute name="batchAdd">
<sqls>
    <batchSql sourcePath="userList">
        <whenSql when="${@user_id} is null">
            <execute modelName="user" name="add"/>
        </whenSql>
        <otherwiseSql>
            <execute modelName="user" name="update"/>
        </otherwiseSql>
    </batchSql>
</sqls>
</execute>
```
请求地址为 `http://localhost:8080/userBatch.execute!batchAdd`，请求参数如下：
```json
{
	"userList":[
		{
			"user_name" : "小明",
			"user_id" : "1"
		},
		{
			"user_name" : "小李",
			"user_code" : "xiaoli",
			"password"  : "123456123"
		}
	]
}
```
### 9、`dbfound` 内置批量新增 `GridData`
当提交数据中包含 `GridData` 数组时，会触发 `dbfound` 内置的批量保存能力。

框架内置了一个特殊的 `execute` 名称：`addOrUpdate`。它会根据每条数据的 `_status` 属性动态判断是新增还是修改：

- `_status` 为 `new` 时，表示新增数据，会调用当前 `model` 中名为 `add` 的 `execute`。
- `_status` 为 `old` 时，表示已有数据，会调用当前 `model` 中名为 `update` 的 `execute`。

以 `user.xml` 为例，请求地址为 `http://localhost:8080/user.execute!addOrUpdate`，请求参数如下：
```json
{
  "GridData": [
    {
      "user_name" : "小明",
      "user_code" : "xiaoming",
      "password"  : "123456123",
      "_status"   : "new"
    },
    {
      "user_name" : "小杨",
      "user_id" : "2",
      "password"  : "123456123",
      "_status"   : "old"
    }
  ]
}
```

### 10、多表插入 第一张表自动生成主键 `id`，作为第二张表的外键
有些业务需要先插入主表，再把主表生成的主键作为子表外键继续插入。可以通过 `generatedKeyParam` 获取第一条 `executeSql` 生成的主键，并写入到输出参数 `user_id` 中。

下面示例中，先向 `user` 表插入数据，再将生成的 `user_id` 写入 `table2`：
```xml
<execute name="addTwoTable">
    <param name="user_id" ioType="out"/>
    <sqls>
        <executeSql generatedKeyParam="user_id">
            INSERT INTO user
               (user_code,
                user_name,
                password,
                create_by,
                create_date)
            VALUES
                (${@user_code},
                ${@user_name},
                ${@password},
                1,
                NOW())
        </executeSql>
        <executeSql>
            insert into table2(user_id)
            values (${@user_id})
        </executeSql>
    </sqls>
</execute>
```
请求参数示例：
```json
{
    "user_name" : "小明",
    "user_code" : "xiaoming",
    "password"  : "123456123"
}
```

执行成功后，`outParam.user_id` 中会包含新生成的用户主键：
```json
{
    "success": true,
    "message": "success",
    "out_param": {
        "user_id": 1
    }
}
```

### 11、集合参数
`dbfound 2.6.1` 之后支持 `dataType="collection"`，用于处理 `SQL` 中的集合参数，常见场景是 `in` 查询。
```xml
<query name="getByIds">
    <sql>
        SELECT
            u.user_id,
            u.user_name,
            u.user_code,
            u.create_date,
            u.create_by
        FROM user u
        where u.user_id in (${@ids})
    </sql>
</query>
```
请求参数如下：
```json
{
	"ids":[14,15]
}
```
返回结果如下：
```json
{
    "success": true,
    "message": "success",
    "out_param": {},
    "datas": [
        {
            "create_by": 1,
            "user_code": "xiaoyang",
            "user_id": 14,
            "user_name": "小杨",
            "create_date": "2022-06-29 16:12:24"
        },
        {
            "create_by": 1,
            "user_code": "xiaoming1",
            "user_id": 15,
            "user_name": "小明",
            "create_date": "2022-07-09 09:02:22"
        }
    ],
    "total_counts": 2
}
```
注意：普通类型的集合可以直接使用。如果集合元素是对象，则需要额外指定属性路径。

例如集合中每个元素都是一个 `User` 对象，但实际查询只需要取 `user_id`，可以这样声明：
```xml
<param name="ids" dataType="collection" innerPath="user_id"/>
```

### 12、适配器
框架为 `query` 和 `execute` 提供了适配器，用于在执行前后进行数据适配。

下面示例为 `query` 配置了 `UserAdapter`，并在查询完成后将 `tags` 字符串拆分成数组，方便前端直接使用。
```xml
<query adapter="com.dbfound.world.UserAdapter">
    <sql>
        SELECT
            u.user_id,
            u.user_name,
            u.user_code,
            'sing,dance,chess' tags
        FROM user u
        #WHERE_CLAUSE#
    </sql>
</query>
```

```java

@Component
public class UserAdapter implements QueryAdapter<User> {

    @Override
    public void beforeQuery(Context context, Map<String, Param> params) {
    }

    @Override
    public void beforeCount(Context context, Map<String, Param> params, Count count) {
    }

    @Override
    public void afterQuery(Context context, Map<String, Param> params, QueryResponseObject<User> responseObject) {
        List<User> dataList = responseObject.getDatas();

        for (User user : dataList){
            if(DataUtil.isNotNull(user.getTags())){
                String[] tags = user.getTags().split(",");
                user.setTagArray(tags);
            }
        }
    }
}
```
### 13、`caseWhen` 条件判断案例
`caseSql` 可以用于多分支条件判断，效果类似程序中的 `if / else if / else`。

下面示例会根据 `flag` 的值调用不同的 `execute`：
```xml
<execute name="caseWhen">
    <sqls>
        <caseSql>
            <whenSql when="${@flag} = 1">
                <execute modelName="user" name="add" />
            </whenSql>
            <whenSql  when="${@flag} = 2">
                <execute modelName="user" name="update" />
            </whenSql>
            <otherwiseSql>
                <execute modelName="user" name="delete" />
            </otherwiseSql>
        </caseSql>
    </sqls>
</execute>
```
请求参数示例：
```json
{
    "flag": 1,
    "user_name" : "小明",
    "user_code" : "xiaoming",
    "password"  : "123456123"
}
```

### 14、`id` 集合删除，并返回成功删除的条数
通过 `affectedCountParam` 可以把 `SQL` 影响的行数写入输出参数。下面示例会批量删除指定 `user_id`，并返回实际删除成功的条数。

```xml
<execute name="deleteByList">
    <param name="delete_num" ioType="out" dataType="number" />
    <sqls>
        <executeSql affectedCountParam="delete_num">
            delete from user where user_id in( ${@user_id_list})
        </executeSql>
    </sqls>
</execute>
```
请求参数如下：
```json
{
  "user_id_list":[1,2,3,18]
}
```
响应体如下：
```json
{
    "success": true,
    "message": "success",
    "code": null,
    "out_param": {
        "delete_num": 1
    }
}
```

### 15、查询返回 `List<Integer>` 数据
通常情况下，`query` 返回的是对象列表；但有些场景只需要返回简单类型列表，例如只返回一组用户 `ID`。

`dbfound 3.3.5` 之后开始支持这种写法，可以通过 `entity` 指定返回元素类型：
```xml
<query name="getAll" entity="java.lang.Integer">
    <sql>
        SELECT u.user_id FROM user u order by user_id
    </sql>
</query>
```
返回如下：
```json
{
    "datas": [
        1,
        2,
        3,
        4,
        5,
        6,
        17,
        18
    ],
    "success": true,
    "message": "success",
    "total_counts": 8
}
```

### 16、`Excel` 数据导出
所有 `query` 对象都支持 `Excel` 导出。以 `user.xml` 中的默认 `query`（即没有配置 `name` 的 `query`）为例，只需要将请求地址中的 `.query` 换成 `.export` 即可。

访问地址为 `http://localhost:8080/user.export`。导出时需要传入查询参数和 `Excel` 列配置：
```json
{
  "parameters": {
    "user_name" : "小明",
    "user_code" : "",
    "time_from" : "2022-05-08",
    "time_to"   : ""
  },
  "columns": [
    {"name": "user_code","title": "用户编号", "width": 150},
    {"name": "user_name","title": "用户名称", "width": 150}
  ]
}
```

### 演示案例完整源代码
请参加项目：https://github.com/nfwork/dbfound-world 

---



