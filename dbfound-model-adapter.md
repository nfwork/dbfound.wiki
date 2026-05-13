### dbfound适配器adapter介绍

主要用于对model功能适配增强，分为QueryAdapter和ExecuteAdapter两类

#### 场景一：参数预处理
在调用query之前，我们需要对个别参数进行特定的处理，解决参数格式转化问题

```xml
<query adapter="com.dbfound.world.adapter.CollectionParamAdapter">
	<param name="user_ids" dataType="collection" />
	<sql>
		SELECT
			u.user_id,
			u.user_name,
			u.user_code,
			'sing,dance,chess' tags
		FROM user u
		where user_id in (${@user_ids})
	</sql>
</query>
```

```java
/**
 * 集合参数适配器，让集合参数支持(分号、空格、回车、退格)等分割府；
 * 默认情况下 只支持英文逗号分隔的字符串
 */
@Component
public class CollectionParamAdapter implements ObjectQueryAdapter {
    @Override
    public void beforeQuery(Context context, Map<String, Param> params) {
        for(Param param : params.values()){
            if(param.getDataType() == DataType.COLLECTION && param.getValue() instanceof String){
                String value = param.getStringValue();
                value = value.replaceAll("[\\s,;]+",",");
                param.setValue(value);
            }
        }
    }
}
```

- 上述例子中，我们将字符间隔的字符串统一转化为逗号分隔，以适配collection集合参数。



#### 场景二：格式化输出

在调用query之后，我们需要对返回的数据进行定制化处理，以实现格式化输出。

```xml
<query adapter="com.dbfound.world.adapter.UserAdapter">
	<sql>
		SELECT
			u.user_id,
			u.user_name,
			u.user_code,
			u.tags
		FROM user u
	</sql>
</query>
```

```java
@Component
public class UserAdapter implements QueryAdapter<User> {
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

- 例子中tags保存在数据库中是一个逗号分割的字符串，返回前端接口时，我们需要转换为tagArray数组。
- 注意这里我们在适配器里面指定了泛型为User，所以查询回来的结果会是User对象。

#### 场景三：权限校验与行为日志

在调用删除之前，我们需要确认用户权限，并记录行为日志

```xml
<execute adapter="com.dbfound.world.adapter.DeleteRecordAdapter">
	<sqls>
		<executeSql>
			delete from user where user_code = ${@user_code}
		</executeSql>
	</sqls>
</execute>
```

```java
@Component
public class DeleteRecordAdapter implements ExecuteAdapter {

    @Override
    public void beforeExecute(Context context, Map<String, Param> params) {
        String userRole =context.getString("session.role_code");
        if(!"admin".equals(userRole)){
            throw new RuntimeException("只有管理员才能删除");
        }
    }

    @Override
    public void afterExecute(Context context, Map<String, Param> params) {
        String userCode = context.getString("session.user_code");
        String deleteCode = context.getString("param.user_code");
        System.out.printf("用户%s删除了一行记录,被删除用户为%s",userCode,deleteCode);
    }
}
```
- 例子中，我们先确认当前登录用户是不是admin，如果不是则报错处理。删除后打印了一行日志，记录删除情况。


#### 场景四：缓存处理

在高频查询接口且数据很少变化，希望对查询添加cache缓存功能，避免每次都去查数据库。  
在`dbfound 3.7.1 或（4.4.1）`之后，`Adapter`扩展了`handleQuery`方法，主要用于解决缓存类似问题。

```xml
<query name="info" adapter="com.dbfound.world.adapter.UserInfoCacheAdapter">
	<sql>
		SELECT
			u.user_id,
			u.user_name,
			u.user_code
		FROM user u
		where user_id = ${@user_id}
	</sql>
	<verifier express="isNull(${@user_id})" message="user_id 不能为空" />
</query>
```

```java

@Component
public class UserInfoCacheAdapter implements MapQueryAdapter {

    private final Cache<String, QueryResponseObject<Map<String, Object>>> userInfoCache = Caffeine.newBuilder()
            .expireAfterWrite(1, TimeUnit.MINUTES)
            .initialCapacity(50)
            .maximumSize(500)
            .build();

    @Override
    public QueryResponseObject<Map<String, Object>> handleQuery(Context context, Map<String, Param> params) {
        String userId = context.getString("param.user_id");
        if (DataUtil.isNull(userId)){
            return null;
        }
        QueryResponseObject<Map<String, Object>> info = userInfoCache.getIfPresent(userId);
        if(info!=null){
            LogUtil.info("get user info from cache, user_id: " + userId);
        }
        return info; // 如果info不为空，将直接返回info，query停止执行
    }

    @Override
    public void afterQuery(Context context, Map<String, Param> params, QueryResponseObject<Map<String, Object>> responseObject) {
        String userId = context.getString("param.user_id");
        userInfoCache.put(userId, responseObject);
    }
}

```

- 注意：`handleQuery`方法，如果返回结果info不为空，将直接返回info，query停止继续向下执行

