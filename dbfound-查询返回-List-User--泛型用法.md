# 一、首先我们写一个model文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<model xmlns="http://dbfound.googlecode.com/model" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://dbfound.googlecode.com/model https://dbfound.googlecode.com/svn/tags/v2/model.xsd">
	
	<query pagerSize="10" >
		<sql>
		 <![CDATA[
			SELECT
				u.user_id,
				u.user_name,
				u.role_id,
				u.user_code,
				u.status
				u.create_date date,
				u.password
			FROM SYS_USER u
			#WHERE_CLAUSE#
			order by u.user_code
		 ]]>
		</sql>

	</query>
</model>
```

二、然后写一个User的dto对象，当数据库表字段与java类熟悉不一致时，我们使用@Column进行映射

```java
import java.util.Date;

import com.nfwork.dbfound.model.reflector.Column;
import com.nfwork.dbfound.util.JsonUtil;

public class User {

	@Column(name="user_name")
	String userName;
	
	String password;
	
	@Column(name="create_date")
	Date createDate;

	public String getUserName() {
		return userName;
	}

	public void setUserName(String userName) {
		this.userName = userName;
	}

	public String getPassword() {
		return password;
	}

	public void setPassword(String password) {
		this.password = password;
	}
	
	public String toString(){
		return JsonUtil.beanToJson(this);
	}

	public Date getCreateDate() {
		return createDate;
	}

	public void setCreateDate(Date createDate) {
		this.createDate = createDate;
	}
	
}
```

三、最后写一个测试类

在springboot+dbfound的架构中，我们使用ModelExecutor类来实现model文件的操控；

在单独的dbfound项目中，我们使用ModelEngine工具类来实现model文件的操控；

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.github.nfwork.dbfound.starter.ModelExecutor;
import com.nfwork.dbfound.core.Context;

@Service
public class TestService {
	
	@Autowired
	ModelExecutor modelExecutor;
	
	public Object query(Context context) {
		Object object = modelExecutor.query(context, "sys/user", null, User.class); 
		return object;
	}
	
}

```

```java
public class TestUser {

	public static void main(String[] args) {
		
		DBFoundConfig.init("${@classpath}/model-test.xml");

		Context context = new Context();
		
		List<User> users =  ModelEngine.query(context, "sys/user", null, User.class).getDatas();
		System.out.println(users);
		
	}
}
```