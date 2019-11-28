## 前言

    本章主要说明model实体如何接受与处理前端传过来的参数；dbfound的参数全部存储于Context中，model根据路径从Context中获取；Context的数据存储结构是怎么样，model中如何接受这个参数，又如何传送到sql中 进行执行；本章逐个进行介绍。

## Context数据存储模型

    前端http请求的参数在创建context时 就自动传送到了context中；以 **/** 为跟路径，下面分为几个子域：session、param、header、cookie、outParam

        session：存储http session中的数据，以map的方式存储键值对；

        param：存储http get或post参数，以map的方式存储键值对；

        header：存储http header参数，以map的方式存储键值对；

        cookie：存储http cookie参数，以map的方式存储键值对；

        outParam：用于存放model的输出参数，即执行第一个execute后 把参数传给第二个 execute；

      比如我们session里面保持了一个User对象，user对象有一个属性name，哪他的数据路径即为 session.user.name； 后面model获取参数就根据这个路径来；

## model参数接受之param标签

    在model文件中，我们需要接受参数就必须使用param参数，在query中还可以使用filter标签，他继承于param，属于一种特殊的param参数；

    如下代码，我们定义了三个param；

    第一个啥都没指定 那他的sourcePath为 当前路径currentPath+name  默认的当前路径为param，所以sourcePath为 param.teacher_id; 

    第二个我们指定了scope为session，即从session里面取值，所以sourcePath为 session.user_id;

    第三个就很直白了，直接声明sourcePath为session.role_id;

```xml
<param name="teacher_id" dataType="number" />
<param name="user_id" dataType="number" scope="session" />
<param name="role_id" dataType="number" sourcePath="session.role_id"/>
```

## 当前路径currentPath 定义与处理

    对于直接http rest接口调用model的情况下，currentPath默认为param，所以默认是从param取值，sourcePath为 param. 开头；

    有一种特殊的处理，即param参数中 如果有一个GridData参数，而且是一个JsonArray 这个时候，会默认调用batchExecute 即是批量执行，这个时候默认的currentPath为 param.GridData\[0\].  第一条为param.GridData\[0\]， 第二条为param.GridData\[1\] 以次类推；

    框架还内置了一个特殊的execute name为 addOrUpdate，当调用这个execute时，会根据每一行上的 \_status字段，自动映射到 add 或者update；\_status的值为NEW时为 add，值为OLD时为update；

    如我们提供的demo环境中，比如用户管理功能，如下截图：

    ![](https://oscimg.oschina.net/oscnet/up-effece79392de4cf2c2a937ca6a844f0a7b.png)

    当点击保存时，传递的参数如下，10086为修改\_status为OLD，10087为新增\_status为NEW

    ![](https://oscimg.oschina.net/oscnet/up-e4d088cc14bb448dfd346a52b871679743f.png)

    如果是在Java中 调用model，直接在调用的时候，指定currentPath即可；

```java
    @Transactional
	public void save(Context context) {
		modelExecutor.execute(context, modelName, executeName, currentPath);
		modelExecutor.query(context, modelName, queryName, currentPath, autoPaging)
		modelExecutor.batchExecute(context, modelName, executeName, currentPath)
	}
```

## sql中如何接受参数

    dbfound model提供了两种参数接受的方式 #{@param\_name} 和 ${@param\_name} ;  

    一般情况下 我们推荐使用${@param_name}方式，这种可以防止sql注入风险，使用jdbc prepareSatament，不论参数的内容是啥 就只是当成参数，不影响sql语法；

```xml
	<execute name="update">
		<param name="user_name" dataType="varchar" />
		<param name="role_id" dataType="number" />
		<param name="password" dataType="varchar" />
		<param name="status" dataType="varchar" />
		<param name="user_id" dataType="number" scope="session" />
		<param name="uid" sourcePath="user_id" dataType="number" />
		<sqls>
			<executeSql>
			  <![CDATA[
				update sys_user set 
					user_name = ${@user_name} ,
					role_id =${@role_id},
					password = ${@password} ,
					status =${@status},
					last_update_by = ${@user_id} ,
					last_update_date = NOW() 
				where user_id = ${@uid} 
			  ]]>
			</executeSql>
		</sqls>
	</execute>
```

    在特殊场景下，我们偶尔也需要使用 #{@param_name} ，这种属于静态传参，即参数内容是啥 就进行字符串替换，会有sql注入的风险； 比如我们要动态指定排序条件，或者需要使用 in查询时，就需要用上了； 如 select * from table where id in （#{@ids}）

```xml
	<query>
		<param name="sort"/>
		<sql>
		 <![CDATA[
			SELECT
				u.user_id,
				u.user_name,
				u.role_id,
				u.user_code,
				u.password
			FROM SYS_USER u
			#WHERE_CLAUSE#
			#{@sort}
		 ]]>
		</sql>
		<filter name="timefrom" express="create_date &gt;= ${@timefrom}" />
		<filter name="timeto" express="create_date &lt;= ${@timeto}" />
		<filter name="user_name" express="user_name like ${@user_name}" />
		<filter name="role_id" express="role_id = ${@role_id}" />
		<filter name="status_code" express="status = ${@status_code}" />
	</query>

```