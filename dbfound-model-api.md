# Model调用说明

## model http api 调用
可以通过 `HTTP` 接口直接调用 `model` 内的 `query` 和 `execute` 对象，从而快速暴露 `HTTP API` 接口。
- **请求地址：** `query` 请求地址为：`{modelName}.query` 或 `{modelName}.query!{queryName}`；`execute` 请求地址为：`{modelName}.execute` 或 `{modelName}.execute!{executeName}`。
- **请求方式：** `HTTP` 请求可以使用 `form` 表单，也可以使用 `application/json` 方式。
- **请求示例：** 例如 `user.xml` 文件放在 `model` 根目录的 `sys` 目录下，则 `modelName` 为 `sys/user`。当 `model` 中只有一个匿名 `query` 对象时，可使用 `http://localhost:8080/sys/user.query` 调用该接口；如果 `model` 内有多个 `query` 对象，则需要使用不同的 `name` 区分，例如 `name="list"` 时，使用 `http://localhost:8080/sys/user.query!list` 调用。`execute` 请求地址风格一致。

## model http api 访问控制
- 通常情况下所有的`query`和`execute`都可以通过http接口访问，3.x版本3.7.0（4.x版本4.4.0）之后支持配置参数`dbfound.web.api-allow-urls`来配置白名单，配置后只有配置了的api才能通过http访问。该参数不配置的情况，所有的都可以访问。该参数不影响java api调用。

```yaml
dbfound:
  web:
    api-allow-urls: 
      - /sys/user.query
      - /sys/user.execute!add
      - /sys/role.query
      - /sys/function.query
      - /sys/function.export
      - /sys/function.execute!add
```

## model 数据交互

`model` 数据交互以 `Context` 为载体，主要分为六个数据存储分区。

| 分区 | 说明 |
| --- | --- |
| `param` | 对应前端传入的参数 |
| `request` | 对应 `HTTP request` 中设置的属性 |
| `session` | 对应 `HTTP session` 中设置的属性 |
| `outParam` | 对应 `dbfound Model` 中的 `out` 参数，会返回到客户端 |
| `cookie` | 对应 `HTTP cookie` 中的参数 |
| `header` | 对应 `HTTP header` 中的参数 |


1、前端传递了 `user` 和 `role` 两个对象到服务端。
```javascript
{
  "user": {"code": "10000", "name": "john" },
  "role": {"code": "ADMIN", "name": "admin"}
}
```

2、在服务端 `Context` 中的数据结构如下。
```javascript
{
  "param"   : {
    "user": {"code": "10000", "name": "john" },
    "role": {"code": "admin", "name": "admin"}
  },
  "request" : {},
  "session" : {
    "current_user_code":"admin"  // 设定用户登录后，设置了一个 session 值
  },
  "cookie"  : {},
  "header"  : {},
  "outParam": {}
}
```

3、`model` 中使用 `param` 标签接收参数。
- `HTTP` 调用时，默认从 `param` 域取值；也可以通过 `sourcePath` 和 `scope` 指定取值路径；
- `Java` 侧调用时，如果没有指定参数路径（`currentPath`/`sourcePath`），默认也从 `param` 域取值；

```xml
<param name="user_code" dataType="varchar" /> <!-- 路径：param.user_code，当前context找不到对应的数据-->
<param name="user_name" dataType="varchar" sourcePath="param.user.name" /> <!-- 路径：param.user.name ，可以找到数据-->
<param name="current_user_code" dataType="varchar" scope="session" /> <!-- 路径：session.current_user_code，可以找到数据 -->
```

## Java API 调用
- Java 调用方式详情参加`java api`中`ModelExecutor`用法说明与使用案例。
- Java 参数传递参加`java api`中`Context`用法说明与使用案例。

---

# 标签用法说明

## model 标签

- `model` 标签是 `model` 文件的根标签。

| 属性 | 说明 |
| --- | --- |
| `connectionProvide` | 可选属性，用于指定 `model` 文件的数据源，根据配置文件 `dbfound.datasource.db*.provide-name` 参数匹配。通常允许一个数据源不配置 `provide-name`，作为默认数据源，此时 `model` 文件不需要写 `connectionProvide`；<br>也可以写成参数形式，例如设置为 `param.provide`，实现按参数动态获取数据源 |
| `xmlns` | 命名空间，固定值 `http://dbfound.googlecode.com/model` |

```xml
<model xmlns="http://dbfound.googlecode.com/model" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://dbfound.googlecode.com/model https://raw.githubusercontent.com/nfwork/dbfound/master/tags/model.xsd">

</model>
```
- `model` 语法约束文件：https://raw.githubusercontent.com/nfwork/dbfound/master/tags/model.xsd ，编写时应严格遵循。

**子标签**

1.  param
2.  query
3.  execute

-  注意：为了让 `XML` 有更好的可读性，全局 `param` 应集中声明在 `XML` 最上方，然后再编写 `query`、`execute`。


## param 标签
- `param` 标签用于接收参数，供 `SQL` 语句使用。
- `param` 可以声明在 `model` 中作为全局参数，也可以声明在具体的 `query` 或 `execute` 中作为局部参数。
- 取值有两种方式：`${@paramName}` 和 `#{@paramName}`。前者为动态设值，后者为静态设值。

| 属性 | 说明 | 取值范围 |
| --- | --- | --- |
| `name` | 必填，唯一标识。通常情况下，`name` 会作为参数名从 `context` 中取值 |   |
| `dataType` | 声明参数类型 | `varchar`、`number`、`date`、`boolean`、`collection`、`file` |
| `scope` | 声明从哪个空间取值 | `session`、`request`、`param`、`outParam`、`cookie`、`header` |
| `sourcePath` | 声明取值路径，优先级高于按 `name` 参数名取值 | 遵循 `EL` 表达式规范，如 `session.user.id` |
| `value` | 指定默认值 |   |
| `autoCookie` | 是否将参数放入 `cookie` 中 | `true`、`false` |
| `autoSession` | 是否将参数放入 `session` 中 | `true`、`false` |
| `emptyAsNull` | 是否将空字符串按 `null` 处理，默认开启 | `true`、`false` |
| `ioType` | 声明参数是输入参数还是输出参数 | `out`、`in`、`both` |
| `UUID` | 是否生成 `UUID`，默认 `false`，已过时，不建议使用 | `true`、`false` |
| `innerPath` | `collection` 类型的内部取值路径 |   |
| `batchAssign` | 在 `for` 循环中是否需要重新赋值，主要用于 `sqlPart`、`batchSql` 等场景，默认 `true` | `true`、`false` |
| `fileNameParam` | 当 `param` 的 `dataType` 为 `file` 且 `ioType` 为 `out` 时，用于指定下载文件名。已过时 |   |

```xml
<param name="user_id" dataType="number" scope="session"/>
```

- **注意：**

  1、通常情况下，`param` 标签不需要显式声明，参数会根据使用情况自动生成。只有存在特殊要求时才需要声明，例如需要从 `session` 域取值时，应声明 `scope="session"`。

  2、`param` 参数的空字符串默认会按 `null` 处理。因此判断参数时，只需要判断 `${@param} is not null`，不需要额外判断 `${@param} != ''`。如果业务场景确实需要传入空字符串，需要设置 `emptyAsNull="false"`。

  3、`param` 参数支持下划线到驼峰的自动映射（反过来不行）。例如输入参数名为 `userName`，在 `XML` 中使用 `${@user_name}` 也可以获取到值。

  4、集合参数对应的数据类型为数组或 `List`，一般用于 `user_id in (${@user_ids})` 或 `select #{@fields} from user`。更多 `collection` 集合参数用法请参考：https://github.com/nfwork/dbfound/wiki/dbfound-model-collection-param

## query 标签

-  定义查询接口，可通过 `modelName.query`、`modelName.query!queryName` 形式的 `HTTP` 请求调用，也可以通过 `Java API` 调用。

| 属性 | 说明 |
| --- | --- |
| `name` | 唯一标识。每个 `model` 文件最多允许一个 `query` 的 `name` 为空，作为默认查询 |
| `adapter` | `QueryAdapter` 的全包名类路径，可以配置多个，用换行符或逗号分隔 |
| `connectionProvide` | 指定查询使用的数据源 |
| `entity` | 查询返回的实体类。对于只返回一个字段的情况，也可以填写简单类型，如 `java.lang.String` |
| `exportSize` | 导出的最大行数 |
| `maxPagerSize` | 查询的最大行数，默认 `10000` |
| `pagerSize` | 分页大小的默认值 |
| `queryTimeout` | 查询超时秒数 |
| `printContext` | 是否开启调试模式，将 `context` 数据打印到控制台，默认 `false` |

- 注意：`adapter` 属性用于配置适配器，主要用于功能适配与增强，具体用法请参考 https://github.com/nfwork/dbfound/wiki/dbfound-model-adapter

```xml
<query>
   <sql>
      SELECT *
        FROM sys_user
   </sql>
</query>
```

**系统内置分页参数**

| 参数名 | 说明 |
| --- | --- |
| `limit` | 用于定义分页大小。检查到 `limit` 参数后，将自动进行分页处理 |
| `start` | 分页查询起始位置，默认 `0` |
| `count` | 固定值为 `required` 或 `not_required`，用于定义是否需要 `count` 返回总条数，默认返回 |

**子标签**

1.  param
2.  sql
3.  filter
4.  verifier

-  注意：为了让 `XML` 有更好的可读性，子标签应严格遵循先后顺序：`param`、`sql`、`filter`、`verifier`。


## filter 标签

-   用于定义 `SQL` 中的过滤条件。
-   `filter` 是否生效有三种情况：  
    1、一般情况下不指定 `condition`，`filter name` 对应的参数有值时就会生效，即参数不为 `null`、空字符串、空数组时生效；  
    2、指定 `condition` 时，按 `condition` 中声明的 `SQL` 表达式决定是否生效；  
    3、指定 `active="true"` 时，表示默认自动生效。  

-   `#WHERE_CLAUSE#` 和 `#AND_CLAUSE#` 是 `express` 的挂载位置。当 `SQL` 中已经存在 `where` 时，使用 `#AND_CLAUSE#` 进行挂载。

| 属性 | 说明 |
| --- | --- |
| `name` | 必填，唯一标识。`sourcePath` 为空时，`name` 会作为路径从 `context` 中取值 |
| `express` | 必填，需要插入的 `SQL` 片段 |
| `scope` | 取值空间 |
| `dataType` | 参数类型，同 `param` |
| `value` | 默认值 |
| `condition` | `express` 生效条件，默认按同名参数存在且有效来判断 |
| `active` | `boolean` 值，为 `true` 时总是生效 |
| `sourcePath` | 声明取值路径 |
| `innerPath` | `collection` 类型的内部取值路径 |

```xml
<query>
	<sql>
		SELECT *
		FROM sys_logger
		#WHERE_CLAUSE#
	</sql>
	<filter name="type" dataType="number" express="type = ${@type}"/>
	<filter name="ids" dataType="collection" express="id in (${@ids})"/>
</query>
```
-  上例中，`filter` 继承于 `param`。声明一个 `filter`，也相当于声明了一个同名 `param`，这个 `param` 可供 `SQL` 语句使用，例如 `express` 语句中的 `type = ${@type}`。`ids`则实现了集合参数的`in`操作。

```xml
<query name="activeUser">
    <sql>
        SELECT *
          FROM sys_user
         WHERE deleted = 0
        #AND_CLAUSE#
    </sql>
    <filter name="status" express="status = ${@status}"/>
    <filter name="user_id" scope="session" active="true" express="creat_by = ${@user_id}"/>
</query>
```

- 上例中，`status` 只有在传入有效值时才生效；`user_id` 使用 `session` 域参数，并通过 `active="true"` 固定追加，只能查询自己创建的记录。

```xml
<query name="activeUser">
    <sql>
        SELECT *
          FROM sys_user
         WHERE deleted = 0
        #AND_CLAUSE#
    </sql>
    <filter name="role_type_f1" condition="${@role_type} = 1" express="role = 'admin'"/>
    <filter name="role_type_f2" condition="${@role_type} in (2,3,4)" express="role = 'student'"/>
</query>
```

- 上例中，实现基于`role_type`的分组过滤查询，当`role_type = 1` 查询管理员，当`role_type in （2,3,4）`时查询学生。


## verifier 标签

-   `query` 的子标签，用于参数检测。当 `express` 属性中的判断条件生效时抛出异常。
-   注意：`verifier` 标签是 `query` 独有的子标签，`execute` 中不能使用。`execute` 中需要校验数据时，可使用 `collisionSql` 代替。

| 属性 | 说明 |
| --- | --- |
| `express` | 必填，判断条件，使用 `SQL` 语法，但不可查询数据库。条件生效时抛出异常 `com.nfwork.dbfound.exception.VerifyException` |
| `message` | 必填，`VerifyException` 中的 `message` 内容 |
| `code` | `VerifyException` 中的 `code` 内容 |

```xml
<query>
    <sql>
       select *
         from query_table 
        where hour = ${@hour}
    </sql>
    <verifier express="${@hour} is not null and ${@hour} not between 0 and 23" message="小时数必须在0-23之间"/>
 </query>
```

## sql 标签

-   `query` 的子标签，用于执行 `SQL`。

**子标签**

1.  sqlPart
2.  sqlTrim


## sqlPart 标签

-   根据参数动态生成 `SQL` 代码块。
-   `if` 类型除 `condition` 外，从 `3.5.3` 开始新增 `sourcePath` 属性支持，当路径下参数值不为空且不为空数组时生效。
-   从 `3.6.0` 开始支持 `elseif`、`else` 类型。

| 属性 | 说明 |
| --- | --- |
| `type` | `if`、`elseif`、`else` 或 `for`，默认为 `if` |
| `condition` | `if`、`elseif` 类型代码块的生效条件，如 `condition="${@flag}=1"` |
| `sourcePath` | `if`、`elseif` 类型中，当参数值不为空且不为空数组时生效；`for` 类型中，作为获取集合并循环迭代的参数路径 |
| `separator` | `for` 类型的代码分隔符 |
| `begin` | `for` 类型的代码开始符号 |
| `end` | `for` 类型的代码结束符号 |
| `item` | `for` 类型的子元素 |
| `index` | `for` 类型的游标 |
| `autoClearComma` | 自动清除结尾多余逗号 |
| `autoCompletion` | 自动补全 `where` 或 `and`；若 `part` 中已经存在 `and`，则按实际情况替换为 `where` 或直接原样返回 |

```xml
	<execute name="update">
		<sqls>
			<executeSql>
				update sys_user
				set
					<sqlPart condition="${@user_name} is not null" autoClearComma="true">
						user_name = ${@user_name},
					</sqlPart>
					<sqlPart condition="${@status} is not null" autoClearComma="true">
						status = ${@status},
					</sqlPart>
					<sqlPart condition="${@password} is not null" autoClearComma="true">
						password = ${@password},
					</sqlPart>
				where user_id = ${@user_id}
			</executeSql>
		</sqls>
	</execute>
 
	<query name="group">
		<sql>
			select count(user_id) as num
			<sqlPart type="for" begin="," sourcePath="group_fields" separator="," item="field">
   				#{@field}
			</sqlPart>
			from t_user
			<sqlPart type="if" sourcePath="group_fields">
    			group by #{@group_fields}
			</sqlPart>
		</sql>
	</query>
```

- 更多 `sqlPart` 用法与示例请参考：https://github.com/nfwork/dbfound/wiki/dbfound-model-sqlPart

## sqlTrim 标签

-   `sqlTrim` 是一个特殊的 `sqlPart` 子类，主要用于去除 `sqlPart` 拼接后前后多余的逗号。

```xml
<execute name="add">
     <sqls>
         <executeSql>
            update user set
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

- 注意：如果使用 `sqlTrim` 去掉多余逗号，`sqlPart` 中无需再声明 `autoClearComma="true"`。只有在不使用 `sqlTrim` 的情况下，才需要使用 `autoClearComma`，两者效果一致，具体请参考 `sqlPart` 说明。


## execute 标签

-  定义增删改接口，可通过 `modelName.execute`、`modelName.execute!executeName` 形式的 `HTTP` 请求调用，也可以通过 `Java API` 调用。

| 属性 | 说明 |
| --- | --- |
| `name` | 必填，唯一标识。多个 `execute` 通过 `name` 区分 |
| `connectionProvide` | 指定数据源 |
| `adapter` | `ExecuteAdapter` 的全包名类路径，可以配置多个，用换行符或逗号分隔 |

- 注意：`adapter` 属性用于配置适配器，主要用于功能适配与增强，具体用法请参考 https://github.com/nfwork/dbfound/wiki/dbfound-model-adapter

```xml
<execute name="add">
	<param name="username" dataType="varchar" sourcePath="request.user.username"/>
	<sqls>
       <collisionSql where="EXISTS (select 1 from sys_conf where name = ${@name})" message="配置 #{@name} 已经存在"/>
       <executeSql>
			insert into sys_conf (
                        name,
                        value,
                        created_by
                        create_time)
                values (
                        ${@name},
                        ${@value},
			            ${@username},
			             now())
       </executeSql>
	</sqls>
</execute>
```


**子标签**

1.  param
2.  sqls


## sqls 标签

-   `sqls` 是 `execute` 中需要执行的 `SQL` 集合。

| 子标签 | 说明 |
| --- | --- |
| `collisionSql` | 用于参数检测的 `SQL` 标签，当 `where` 属性中的判断条件生效时抛出异常 |
| `executeSql` | 执行 `SQL` 代码 |
| `querySql` | 执行查询 `SQL` 代码 |
| `batchExecuteSql` | 动态拼接数组参数，并分批次执行 `SQL` 代码 |
| `batchSql` | 批量执行标签内容 |
| `query` | 执行指定的 `query` 标签 |
| `execute` | 执行指定的 `execute` 标签 |
| `java` | 执行 `Java` 代码 |
| `whenSql` | 当 `when` 属性中的判断条件生效时，执行其子标签 |
| `otherwiseSql` | 当 `whenSql` 标签没有生效时，执行其子标签，需配合 `whenSql` 使用 |
| `excelReader` | 读取 `Excel` 数据，并将数据放入 `context` 中 |
| `printContext` | 打印当前 `context` 中的所有数据 |
| `setContextData` | 设置数据到 `context` 中 |


## collisionSql 标签

-   用于参数检测的 `SQL` 标签。当 `where` 属性中的判断条件生效时，会抛出异常。

| 属性 | 说明 |
| --- | --- |
| `where` | 必填，执行的查询 `SQL`。返回值不等于 `0` 时标签生效，并抛出异常 `com.nfwork.dbfound.exception.CollisionException` |
| `message` | 必填，`CollisionException` 中的 `message` 内容 |
| `code` | `CollisionException` 中的 `code` 内容 |

```xml
<execute name="add">
    <param name="username" dataType="varchar" sourcePath="request.user.username"/>
    <sqls>
        <collisionSql where="isNull(${@value}) or isNull(${@name})" message="参数不允许为空"/>
        <collisionSql where="EXISTS (select 1 from sys_conf where name = ${@name})" message="配置 #{@name} 已经存在"/>
        <executeSql>
             insert into ...
        </executeSql>
    </sqls>
</execute>
```

## executeSql 标签

-   执行 `SQL` 代码。

| 属性 | 说明 |
| --- | --- |
| `generatedKeyParam` | 自动生成的主键，返回值放入对应 `param` |
| `affectedCountParam` | 修改或删除记录的行数，返回值放入对应 `param` |

```xml
<execute name="add">
    <param name="user_id" scope="outParam" dataType="number" ioType="out"/>
    <sqls>
         <executeSql generatedKeyParam="user_id">
             insert into sys_user (
                            name,
                            password)
                    values (
                            ${@name},
                            ${@password})
        </executeSql>
    </sqls>
</execute>
```

- 注意：如果这里使用 `HTTP` 请求，`outParam` 中会包含 `out` 参数 `user_id`，并返回给前端使用。如果使用 `Java` 调用，可以通过下面两种方式获取 `user_id`。
```java
ResponseObject responseObject = modelExecutor.execute(context,"user","add");
responseObject.getOutParam().get("user_id");  //方式一，从ResponseObject获取
context.getLong("outParam.user_id");  //方式二，从context中获取
```

## querySql 标签

-   一般用于在执行 `executeSql` 前，先从数据库查询部分参数，再供后续 `executeSql` 使用。

```xml
<execute name="add">
    <param name="token" dataType="varchar"/>
    <sqls>
        <querySql>
           select value as token form sys_param where code = 'token'
        </querySql>
        <executeSql>
            insert into table (token) values (${@token})
        </executeSql>
     </sqls>
</execute>
```

## batchExecuteSql 标签

-   用于大量数据 `SQL` 批处理，并支持分批次执行 `SQL` 代码。
-   在 `SQL` 内，`#BATCH_TEMPLATE_BEGIN#` 和 `#BATCH_TEMPLATE_END#` 包裹的 `SQL` 块会根据数组参数批量生成，并使用逗号分隔。

| 属性 | 说明 |
| --- | --- |
| `affectedCountParam` | 修改或删除记录的行数，返回值放入对应 `param` |
| `sourcePath` | 参数路径，参数类型需要为数组 |
| `batchSize` | 单次执行遍历的数组元素数量，默认 `100` |
| `item` | `for` 循环下的子元素；`3.5.6` 开始支持 |
| `index` | `for` 循环下的游标；`3.5.6` 开始支持 |

```xml
<execute name="batchAdd">
   <sqls>
        <batchExecuteSql sourcePath="logs">
            insert into adm_access_log(user_id, uri, create_time)
                 values
            #BATCH_TEMPLATE_BEGIN#
                (${@user_id}, ${@uri}, now())
            #BATCH_TEMPLATE_END#
        </batchExecuteSql>
   </sqls>
</execute>
```

## batchSql 标签

-   批量循环执行，相当于 `for` 语句。
-   `batchSql` 下可以嵌入 `executeSql`、`collisionSql` 等标签，例如逐行对参数进行 `insert` 插入，或逐行对数据格式进行校验。

| 属性 | 说明 |
| --- | --- |
| `sourcePath` | 参数路径，参数类型需要为数组或 `List` |
| `item` | `for` 循环下的子元素；`3.5.6` 开始支持 |
| `index` | `for` 循环下的游标；`3.5.6` 开始支持 |
| `cursor` | 查询 `SQL`，返回结果将作为数据集使用，已过时 |
| `cursorRootPath` | 存放路径，`cursor SQL` 执行结果放入 `context` 的路径，已过时 |

```xml
<execute name="copyUserConfig">
    <sqls>
        <batchSql sourcePath="param.users" >
            <collisionSql where="${@user_id} is null" message="user_id不能为空" />
            <collisionSql where="exists (select 1 from adm_user_prod_config where user_id = ${@user_id} and prod_id = ${@prod_id})" message="数据已经存在" />
            <executeSql>
                 insert into adm_user_prod_config(user_id, prod_id)
                 values (${@user_id}, ${@prod_id})
            </executeSql>
        </batchSql>
    </sqls>
</execute>
```

## excelReader 标签

-   主要用于 `Excel` 导入，读取 `Excel` 文件数据，支持 `xls`、`xlsx`、`csv` 格式文件。
-   `Excel` 第一行为表头，支持中文。每一个 `sheet` 读取后都会转换为一个 `List<Map<String,Object>>`。

| 属性 | 说明 |
| --- | --- |
| `sourceParam` | 读取 `Excel` 文件的参数名 |
| `rootPath` | 数据读取后放入 `context` 的位置 |
| `requiredDataType` | 返回的数据格式，可选 `list` 或 `map`。为 `list` 时返回 `List<List<Map<String,Object>>>`；为 `map` 时返回 `HashMap`，`key` 为 `sheet` 名称，每个 `sheet` 的数据为对应 `value` |

```xml
<execute name="import">
	<param name="add_num" dataType="number" ioType="out" />
	<param name="users_file" dataType="file" />
	<sqls>
		<excelReader sourceParam="users_file" rootPath="users"/>
		<batchExecuteSql sourcePath="users[0]" affectedCountParam="add_num">
			insert ignore into user
				(user_code, user_name, password, create_date)
			values
			#BATCH_TEMPLATE_BEGIN#
				(${@用户账号}, ${@用户昵称}, 1, now())
			#BATCH_TEMPLATE_END#
		</batchExecuteSql>
	</sqls>
</execute>
```

- 注意：如果项目规范不允许在 `SQL` 中写中文，可以在 `form` 表单提交时额外传入一个 `columns` 字段。该字段值为 `JSON` 字符串，用于声明列名和列标题的映射关系。也可以使用 `dbfound Java API` 进行 `ExcelColumn` 定义。

```json
{
  "columns": [
    {"name": "user_code","title": "用户账号"},
    {"name": "user_name","title": "用户昵称"}
  ]
}
```

## sqls -> query 、execute、java 标签

-   `sqls` 内的 `query` 和 `execute` 标签，可以执行其他 `query` 标签或 `execute` 标签的内容。
-   `java` 标签可以执行 `Java` 代码（已过时，不推荐使用，建议使用 `Adapter` 方式）。
-   `query` 标签可以调用其他 `query` 对象，并将数据放入 `rootPath` 对应的路径中。

```xml
 <execute name="template">
     <sqls>
        <execute modelName="modelName" name="executeName"/>
        <query modelName="modelName" name="queryName" rootPath="param.datas"/>
        <java className="" method=""/>
     </sqls>
 </execute>
```

## sqls -> caseSql、whenSql、otherwiseSql 标签

-   当 `whenSql` 标签中 `when` 属性的判断条件生效时，会执行 `whenSql` 内的代码。
-   当 `when` 条件没有命中时，执行 `otherwiseSql` 中的代码。
-   `caseSql` 用于包裹一个 `whenSql`、`otherwiseSql` 标签组合，可以省略。

```xml
<execute name="when">
    <sqls>
         <whenSql when="${@flag} = 1">
             <execute modelName="user" name="add" />
         </whenSql>
    </sqls>
</execute>

<execute name="whenOtherwise">
    <sqls>
        <whenSql when="${@flag} = 1">
             <execute modelName="user" name="add" />
        </whenSql>
        <otherwiseSql>
             <execute modelName="user" name="delete" />
        </otherwiseSql>
    </sqls>
</execute>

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

## printContext 标签
-  该标签主要用于 `model` 开发调试，会将当前 `Context` 中的数据打印到控制台，便于快速定位问题。
```xml
<execute name="debug">
   <sqls>
        <printContext/>
   </sqls>
</execute>
```
更多用法请参考 https://github.com/nfwork/dbfound/wiki/dbfound-model-debug



