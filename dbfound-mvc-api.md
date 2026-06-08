# dbfound mvc api

## 1、介绍
- 非springBoot项目，采用纯dbfound进行接口发布，spring项目建议使用dbfound-spring-boot-starter
- ActionController：dbound mvc controller 层接口，定义 controller 需实现此接口
- ActionMapping：用于设置映射路径的注解
- ActionTransactional：用于开启事务的注解

## 2、Controller类

- 编写Controller类，主要涉及注解@ActionMapping @ActionTransactional
- Controller类的跟路径，在dbfound-conf.xml文件中配置

```java

@ActionMapping("sys/role")
public class RoleController implements ActionController {

	public ResponseObject query(Context context) throws Exception {
		return ModelEngine.query(context, "sys/role", null);
	}
	
	@ActionTransactional
	public ResponseObject delete(Context context) throws Exception {
		return ModelEngine.batchExecute(context, "sys/role", "delete");
	}

	public ResponseObject execute(Context context) {
		return null;
	}
}
```

## 3、model文件

-  编写model文件sys/role

```xml
<?xml version="1.0" encoding="UTF-8"?>
<model xmlns="http://dbfound.googlecode.com/model" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
       xsi:schemaLocation="http://dbfound.googlecode.com/model https://raw.githubusercontent.com/nfwork/dbfound/master/tags/model.xsd">

	<query pagerSize="10">
		<sql>
			SELECT
			    r.role_id,
				r.role_code,
				r.role_description,
				r.last_update_by,
				DATE_FORMAT(r.create_date,'%Y-%m-%d') create_date,
				DATE_FORMAT(r.last_update_date,'%Y-%m-%d') last_update_date,
				(select user_code from sys_user where user_id =r.last_update_by) user_code,
			    (select CONCAT(CONCAT(user_code,'-'),user_name) from sys_user where user_id =r.last_update_by) last_update_user
			FROM sys_role r
			#WHERE_CLAUSE#
			order by r.role_code
		</sql>
		<filter name="timefrom" express="create_date &gt;= ${@timefrom} " />
		<filter name="timeto" express="create_date &lt;= ${@timeto} " />
		<filter name="role_code" express="role_code like ${@role_code} " />
		<filter name="user_id" express="last_update_by = ${@user_id} " />
		<filter name="role_description" express="role_description like ${@role_description} " />
	</query>

	<execute name="delete">
		<param name="role_id" dataType="number" />
		<sqls>
			<executeSql>
				delete from sys_role where role_id= ${@role_id}
			</executeSql>
		</sqls>
	</execute>

</model>
```

## 4、请求说明

到这里整个程序就完成了，我们再浏览器输入sys/role.do!query的请求地址 就可以访问对应的java类了。

**sys/role 为mvc中配置的拦截路径。.do为拦截关键字。！后面的为方法名。**

![](http://static.oschina.net/uploads/space/2014/0929/143115_gtoh_448179.jpg)

