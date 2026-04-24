## model开发调试
model开发相对简单，但偶尔也会遇到参数传递问题，下面将举例说明，dbfound model如何调试

### execute调试
**注意，execute调试，日志格式化输出从 dbfound 3.6.7 或 4.3.5 及以后版本开始支持**  
1、定义一个execute接口，添加printContext标签，在执行sql前打印下context信息
```xml
<execute name="update">
	<sqls>
		<printContext/>
		<executeSql>
			update user set
				user_name = ${@user_name}
			where user_id = ${@user_id}
		</executeSql>
	</sqls>
</execute>
```
2、控制台日志输出，可以看到context执行的当前路径currentPath: param 以及当前的数据data结构。我们再结合日志中param的sourcePath情况，就可以轻松排查取值情况
- 比如参数user_name，sourcePath 为 param.user_name ，我们就可以直接看一下 context 的数据，发现该路径下有值且为“小明”
```text
2026-04-24 15:42:41.359  INFO 73279 --- [nio-8080-exec-1] dbfound   : -----------------------execute begin------------------------------------
2026-04-24 15:42:41.377  INFO 73279 --- [nio-8080-exec-1] dbfound   : Execute info (modelName:user, executeName:update, provideName:_default)
2026-04-24 15:42:41.379  INFO 73279 --- [nio-8080-exec-1] dbfound   : Context infos:
currentPath: param
data: {
  "param" : {
    "user_id" : "7",
    "user_name" : "小明"
  },
  "header" : {
    "host" : "localhost:8080",
    "connection" : "keep-alive",
    "content-type" : "application/x-www-form-urlencoded",
    "accept" : "*/*"
  }
}
2026-04-24 15:42:41.388  INFO 73279 --- [nio-8080-exec-1] dbfound   : Execute executeSql: update user set user_name = ? where user_id = ?
2026-04-24 15:42:41.388  INFO 73279 --- [nio-8080-exec-1] dbfound   :   paramName: user_name, value: 小明, dataType: varchar, sourcePath: param.user_name
2026-04-24 15:42:41.388  INFO 73279 --- [nio-8080-exec-1] dbfound   :   paramName: user_id, value: 7, dataType: varchar, sourcePath: param.user_id
2026-04-24 15:42:41.388  INFO 73279 --- [nio-8080-exec-1] dbfound   : -----------------------execute end--------------------------------------
```

3、**最后大家注意，调试完记得去掉printContext标签，避免不必要的资源浪费**  

### query调试 
**注意，query调试需要 dbfound 3.6.7 或 4.3.5后开始支持**  
1、定义一个query接口，添加printContext属性，在执行sql前打印下context信息
```xml
<query printContext="true">
	<sql>
		SELECT * FROM user u
		#WHERE_CLAUSE#
	</sql>
	<filter name="user_code" dataType="varchar" express="user_code like ${@user_code}" />
</query>
```
2、控制台日志输出，可以看到context执行的当前路径currentPath: param 以及当前的数据data结构。我们再结合日志中param的sourcePath情况，就可以轻松排查取值情况
```text
2026-04-24 15:52:53.818  INFO 73279 --- [nio-8080-exec-6] dbfound   : -----------------------query begin--------------------------------------
2026-04-24 15:52:53.819  INFO 73279 --- [nio-8080-exec-6] dbfound   : Context infos:
currentPath: param
data: {
  "param" : {
    "user_code" : "xiaoming"
  },
  "header" : {
    "host" : "localhost:8080",
    "connection" : "keep-alive",
    "content-type" : "application/x-www-form-urlencoded",
    "accept" : "*/*"
  }
}
2026-04-24 15:52:53.820  INFO 73279 --- [nio-8080-exec-6] dbfound   : Query info (modelName:user, queryName:_default, provideName:_default)
2026-04-24 15:52:53.823  INFO 73279 --- [nio-8080-exec-6] dbfound   : Execute querySql: SELECT * FROM user u where user_code like ?
2026-04-24 15:52:53.823  INFO 73279 --- [nio-8080-exec-6] dbfound   :   paramName: user_code, value: xiaoming, dataType: varchar, sourcePath: param.user_code
2026-04-24 15:52:53.823  INFO 73279 --- [nio-8080-exec-6] dbfound   : -----------------------query end----------------------------------------
```

3、**最后大家注意，调试完记得去掉printContext属性，避免不必要的资源浪费**  

   
  
