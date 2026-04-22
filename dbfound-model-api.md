## model http 调用
使用http接口直接调用model内的query和execute对象，快速暴露http api接口  
- **请求地址：** query请求地址为：{modelName}.query 或 {modelName}.query!{queryName} ， execute请求地址为：{modelName}.execute 或 {modelName}.execute!{executeName} 。  
- **请求方式：** http请求可以使用form表单，也可以使用application/json方式。  
- **请求示例：** 如user.xml文件，放在model根目录的sys目录下，那model_name为sys/user，model中有一个匿名的query对象，那么使用http://localhost:8080/sys/user.query 调用该接口，如果model内有多个query对象，则采用不同的命名，如name=“list”，那么使用地址http://localhost:8080/sys/user.query!list 调用该接口，execute请求地址风格一致。
  
## model 数据交互

model数据交互以Context为载体，分六大数据存储分区。

| 分区 | 说明 |
| --- | --- |
| param | 对应前台传过来的参数 |
| request | 对应 http request 中设置的属性 |
| session | 对应 http session 中设置的属性 |
| outParam | 对应 dbfound Model中的 out 参数，将其返回到客户端 |
| cookie | 对应 http cookie中的参数 |
| header | 对应 http header中的参数 |


1、前端传递了user 和 role两个对象到服务器端。  
```javascript
{
  "user": {"code": "10000", "name": "john" },
  "role": {"code": "ADMIN", "name": "admin"}
}
```

2、在服务器端，我们在Context中可以得到传输过来的数据。
```java
public ResponseObject test(Context context) throws Exception {
    LogUtil.info("path /: "+context.getDatas());
    LogUtil.info("path /param: "+context.getData("param"));
    LogUtil.info("path /param/user: "+context.getData("param.user"));
    LogUtil.info("path /param/user/name: "+context.getData("param.user.name"));
    ResponseObject ro = new ResponseObject();
    ro.setMessage("success");
    ro.setSuccess(true);
    return ro;
}
```

打印出来的数据：

```java
2013-06-02 16:16:41,270 INFO [dbfound] - path /:{session={role_id=3, user_code=admin, user_id=2},param={role={name=admin, code=ADMIN}, user={name=john, code=10000}}}
2013-06-02 16:16:41,270 INFO [dbfound] - path /param:{role={name=admin, code=ADMIN}, user={name=john, code=10000}}
2013-06-02 16:16:41,270 INFO [dbfound] - path /param/user:{name=john, code=10000}
2013-06-02 16:16:41,270 INFO [dbfound] - path /param/user/name:john
```

3、model中用param标签来接受参数
-  在默认情况下参数从param域下面取值；我们可以指定sourcePath 和 scope来指定取值路径；
-  如果在java侧调用，在没有指定currentPath的情况下，默认也是从param域下面取值

```xml
<param name="user_code" dataType="varchar" /> <!-- 路径：param.user_code -->
<param name="user_name" dataType="varchar" sourcePath="param.user.name" /> <!-- 路径：param.user.name -->
<param name="user_id" dataType="number" scope="session" /> <!-- 路径：session.user_id -->
```

## model 标签

- model标签是model文件的根标签

| 属性 | 说明 |
| --- | --- |
| connectionProvide  | 可选属性，指定 model 文件的数据源，根据配置文件 dbfound.datasource.db*.provide-name 参数匹配。通常情况下允许一个数据源不配置provide-name，作为默认数据源，则model文件不写connectionProvide与之对应；<br> 也可以为参数形式，如设置为param.provide，来实现参数动态获取 |
| xmlns | 命名空间，固定值 http://dbfound.googlecode.com/model |

```xml
<model xmlns="http://dbfound.googlecode.com/model" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://dbfound.googlecode.com/model https://raw.githubusercontent.com/nfwork/dbfound/master/tags/model.xsd">

</model>
```
- model语法约束文件：https://raw.githubusercontent.com/nfwork/dbfound/master/tags/model.xsd 编写过程应严格遵循。

***子标签***

1.  param
2.  query
3.  execute

-  注意：为了让xml有更好的可读性，全局 param 应集中声明在xml最上面，然后 再写query、execute。


## param 标签
- param 标签用于接受参数，供sql语句中使用。  
- param 可以声明在model中作为全局参数，也可以声明在具体的query或execute中作为局部参数。
- 取值有两种方式 ${@paramName} 和 #{@paramName}。前者为动态设值，后者为静态设值。 

| 属性 | 说明 | 取值范围 |
| --- | --- | --- |
| name | 必须，唯一标示。通常情况下name作为参数名从context进行取值 |   |
| dataType | 声明参数类型 | varchar、number、date、boolean、collection、file|
| scope | 声明从哪个空间里面取值 | session、request、param、outParam、cookie、header|
| sourcePath | 声明取值路径，优先级高于name参数名取值 | 遵循 el 表达式规范，如 session.user.id |
| value | 指定默认值 |   |
| autoCookie | 是否将参数放入到 cookie 中 | true、false |
| autoSession | 是否将参数放入到 session 中 | true、false |
| emptyAsNull | 空字符串当成null处理，默认开启 | true、false |
| ioType | 声明是输入，还是输出参数| out、in、both |
| UUID | 是否 UUID，默认flase，已过时，不建议使用 | true、false |
| innerPath | collection 类型的内部取值路径 |   |
| batchAssign | 在for循环中是否需要重新赋值，主要用于sqlPart、batchSql等场景，默认true | true、false |
| fileNameParam | 当param的dataType为file、ioType为out时，指定下载文件名。已过时 |   |
 
```xml
<param name="user_id" dataType="number" scope="session"/>
```

- 注意：  
  1、通常情况下，param标签不需要声明，参数会根据使用情况自动生成。除非有特殊要求，比如取值从session域获取，需声明scope="session"。  
  2、param参数 空字符串默认会当成null处理，所以在判断参数时，我们只需要判断 ${@param} is not null， 不需要额外判断 ${@param} != ‘’ 。如果业务场景确实需要传入空字符串时需设置 emptyAsNull = false 。  
  3、集合参数对应数据类型为数组或List，一般用于 user_id in (${@user_ids}) 或 select #{@fields} from user。更多collection集合参数用法请参考：https://github.com/nfwork/dbfound/wiki/dbfound-model-collection-param

## query 标签

-  定义查询接口，用于以 modelName.query 或 modelName.query!queryName 的http请求，或java api请求。

| 属性 | 说明 |
| --- | --- |
| name | 唯一标示，每个 model 文件，最多允许一个 query 的 name 为空，作为默认查询 |
| adapter | QueryAdapter的全包名类路径，可以配置多个，用 换行符或逗号 分隔 |
| connectionProvide | 指定查询使用的数据库 |
| entity | 查询返回的实体类，对应只返回一个字段的情况，可以填简单类型如 java.lang.String |
| exportSize | 导出的最大行数 |
| maxPagerSize | 查询的最大行数，默认 10000 |
| pagerSize | 分页大小的默认值 |
| queryTimeout | 查询超时秒数 |

- 注意：adapter属性用于配置适配器，主要用于功能适配与增强，具体用法请参加 https://github.com/nfwork/dbfound/wiki/dbfound-model-adapter

```xml
<query>
   <sql>
      SELECT *
        FROM sys_user
   </sql>
</query>
```

***系统内置分页参数***

| 参数名 | 说明 |
| --- | --- |
| limit | 用于分页定义分页大小，当检查到limit参数后，将自动分页处理 |
| start | 分页查询起始位置，默认0。 |
| count | 固定值 required 或 not_required，定义是否需要count返回总条数，默认返回 |

***子标签***

1.  param
2.  sql
3.  filter
4.  verifier

-  注意：为了让xml有更好的可读性，子标签应严格遵循先后顺序：param、sql、filter、verifier 。


## filter 标签

-   用于定义 sql 中的过滤条件
-   filter是否生效有三种情况：  
    1、一般情况下不指定condition，filter name对应的参数有值就会生效，即参数不为null、空字符串、空数组的情况下生效；  
    2、指定condition的情况，按condition中声明的sql表达式决定是否生效；  
    3、指定active为true，则表示默认自动生效；  

-   **#WHERE_CLAUSE#** 和 **#AND_CLAUSE#** 为 express 的挂载处，在sql中已经存在where的情况下使用 **#AND_CLAUSE#** 进行挂载；

| 属性 | 说明 |
| --- | --- |
| name | 必填，唯一标示。sourcePath为空情况下，name作为路径从context进行取值 |
| express | 必填，插入的 sql |
| scope | 取值空间 |
| dataType | 参数类型，同 param |
| value | 默认值 |
| condition | express 生效条件，默认为同名参数存在及生效 |
| active | boolean 值，为 true 时总是生效 |
| sourcePath | 声明取值的路径 |
| innerPath | collection 类型的内部取值路径 |

```xml
<query>
	<sql>
		SELECT *
		FROM sys_logger
		#WHERE_CLAUSE#
	</sql>
	<filter name="type" dataType="number" express="type = ${@type}"/>
	<filter name="user_ids" dataType="collection" express="user_id in (${@user_ids})"/>
</query>
```
-  注意：filter继承于param，声明一个filter也相当于声明了一个同名的param，这个param可供sql语句中使用，如express语句中的 type = ${@type}。

## verifier 标签

-   query 的子标签，用于参数检测的标签，当 express 属性中的判断条件生效时抛出异常。
-   注意 verifier标签 为query独有的子标签，execute中不能使用。execute中需要校验数据时使用collisionSql代替。

| 属性 | 说明 |
| --- | --- |
| express | 必填，判断条件，使用 SQL 语法，但不可查询数据库。条件生效时抛出异常 com.nfwork.dbfound.exception.VerifyException |
| message | 必填，VerifyException 中的 messag 内容 |
| code | VerifyException 中的 code 内容|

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

-   query 的子标签，用于执行 sql

**子标签**

1.  sqlPart
2.  sqlTrim


## sqlPart 标签

-   根据参数生成 sql 代码块
-   if类型除condition外，从3.5.3开始新增sourcePath属性支持，当路径下参数值不为空 且不为空数组时生效
-   从3.6.0开始支持elseif、else类型

| 属性 | 说明 |
| --- | --- |
| type | if 、elseif、else或者 for，默认为 if |
| condition | if 、elseif类型代码块生效条件，如 condition="${@flag}=1" |
| sourcePath | if 、elseif类型，当参数值不为空 且不为空数组时生效；for类型，参数路径，获取集合进行循环迭代 |
| separator | for 类型，代码分隔符 |
| begin | for 类型，代码开始符号 |
| end | for 类型，代码结束符号 |
| item | for 类型，子元素 |
| index | for 类型，游标 |
| autoClearComma | 自动清除结尾多余逗号 |
| autoCompletion | 自动补全 where 或者 and；若part中已经存在and，则按实际情况替换为where 或直接原样返回 |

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

- 更多sqlPart用法与示例请参考：https://github.com/nfwork/dbfound/wiki/dbfound-model-sqlPart

## sqlTrim 标签

-   sqlTrim 为 一个特殊的sqlPart子类，主要用于去除sqlPart拼接后，前后多余的逗号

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

- 注意如果使用sqlTrim来去掉多余逗号，那么sqlPart中无需再声明autoClearComma=true。只有在不使用sqlTrim的情况下，才使用autoClearComma，两者效果一致，具体参加sqlPart说明。


## execute 标签

-  定义增删改接口，用于以 modelName.execute 或 modelName.execute!executeName 的http请求，或java api请求。

| 属性 | 说明 |
| --- | --- |
| name | 必填，唯一标识。多个execute以name为区分 |
| connectionProvide | 指定数据源 |
| adapter | ExecuteAdapter的全包名类路径，可以配置多个，用换行符或逗号分隔|

- 注意：adapter属性用于配置适配器，主要用于功能适配与增强，具体用法请参加 https://github.com/nfwork/dbfound/wiki/dbfound-model-adapter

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


***子标签***

1.  param
2.  sqls


## sqls 标签

-   sqls 为 execute 中需要执行的 sql 集合

| 子标签 | 说明 |
| --- | --- |
| collisionSql| 用于参数检测 sql 标签，当 where 属性中的判断条件生效时抛出异常 |
| executeSql | 执行 sql 代码 |
| querySql| 执行查询的 sql 代码|
| batchExecuteSql| 动态拼接数组参数，并分批次执行 sql 代码 |
| batchSql| 批量执行标签内容 |
| query | 执行指定的 query 标签 |
| execute | 执行指定的 execute 标签 |
| java | 执行 Java 代码 |
| whenSql | 当 when 属性中的判断条件生效时，执行的子标签 |
| otherwiseSql | 当 whenSql 标签没有生效时，执行的子标签，需配合 whenSql 使用 |
| excelReader | 读取excel数据，并将数据放入到context中 |
| printContext | 打印当前context中的所有数据 |
| setContextData | 设置数据到context中  |


## collisionSql 标签

-   用于参数检测 sql 标签，当 where 属性中的判断条件生效时抛出异常

| 属性 | 说明 |
| --- | --- |
| where | 必填，执行的查询 sql，返回值不等于 0 时，标签生效，抛出异常 com.nfwork.dbfound.exception.CollisionException |
| message | 必填，CollisionException 中的 messag 内容 |
| code | CollisionException 中的 code 内容|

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

-   执行 sql 代码

| 属性 | 说明 |
| --- | --- |
| generatedKeyParam | 自动生成的主键，返回值放入对应 param |
| affectedCountParam | 修改或删除记录的行数，返回值放入对应 param |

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

- 注意：这里如果使用http请求，outParam里面会包含out参数user_id，返回给终端使用。如果使用java调用，获取user_id可以使用下面方式。
```java
ResponseObject responseObject = modelExecutor.execute(context,"user","add");
        responseObject.getOutParam().get("user_id");  //方式一，从ResponseObject获取
        context.getLong("outParam.user_id");  //方式二，从context中获取
```

## querySql 标签

-   一般用于在执行executeSql时，有部分参数是需要从数据库获取的，先将参数查询出来，然后再插入
    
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

-   动态拼接数组参数，并分批次执行 sql 代码
-   在 sql 内，**#BATCH\_TEMPLATE\_BEGIN#** 和 **#BATCH\_TEMPLATE\_END#** 内的 sql 块会根据数组参数批量生成，使用逗号分隔

| 属性 | 说明 |
| --- | --- |
| affectedCountParam | 修改或删除记录的行数，返回值放入对应 param |
| sourcePath | 参数路径，参数类型需要为数组 |
| batchSize | 单次执行遍历的数组元素数量，默认 100 |
| item | for循环下，子元素；3.5.6开始支持 |
| index | for循环下，游标；3.5.6开始支持 |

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

-   批量执行，数据集可以是参数，也可以从数据库查询
-   sourcePath 和 cursor 不能同时为空
-   batchSql下可以嵌入executeSql、collisionSql等，如逐行对参数进行insert插入，或是逐行对数据格式进行校验

| 属性 | 说明 |
| --- | --- |
| sourcePath | 参数路径，参数类型需要为数组|
| cursor | 查询 sql，返回接口将作为数据集使用 |
| cursorRootPath | 游标路径，设置了 cursor 时，不能为空 |
| item | for循环下，子元素；3.5.6开始支持 |
| index | for循环下，游标；3.5.6开始支持 |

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

-   主要用于excel导入，读取excel文件数据，支持xls、xlsx、csv格式文件
-   excel第一行为表头，支持中文，每一个sheet读取后转化为一个 List<Map<String,Object>>

| 属性 | 说明 |
| --- | --- |
| sourceParam | 读取excel文件的参数名 |
| rootPath | 数据读取后放入context的位置 |
| requiredDataType | 返回的数据格式 list 或者 map，为list的情况返回一个List<List<Map<String,Object>>，map返回一个HashMap，key为sheet名字，每个sheet数据为value |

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

- 注意：如果因项目规范不允许在sql里面写中文，那么在form表单提交时，参数可以多传入一个columns字段，值为一个json字符串，对列名和列标题进行映射关系声明。当然也可以使用dbfound java api进行ExcelColumn定义

```json
{
  "columns": [
    {"name": "user_code","title": "用户账号"},
    {"name": "user_name","title": "用户昵称"}
  ]
}
```

## sqls -> query 、execute、java 标签

-   sqls 内的 query 和 execute 标签，可以执行其他 query 标签 或 execute 标签的内容
-   java 标签可以执行 Java 代码（已过时不推荐使用，建议使用Adapter方式）
-   query 标签可以调用其他的query对象，并将数据放入到rootPath对应的路径中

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

-   当 whenSql 标签中 when 属性中的判断条件生效时，会执行 whenSql 内的代码 
-   当 when 条件没有命中时，执行 otherwiseSql 中的代码
-   caseSql 用于包裹一个 whenSql、otherwiseSql 标签组合，可以省略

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