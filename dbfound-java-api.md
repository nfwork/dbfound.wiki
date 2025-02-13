## Context类
- 用于定义上下文，参数传递，事务管理等

**属性**
| 修饰符和类型 | Field | 描述 |
| --- | --- | --- |
| public final HttpServletRequest | request | 请求 |
| public final HttpServletResponse | response | 响应 |
| private int | pagerSize | 查询的分页大小 |
| private long | startWith | 查询的分页游标 |
| private final Map<String, Object> | rootDatas | 请求的所有类型参数 |
| private Map<String, Object> | paramDatas | 请求 request 的 parameter 参数 |
| private Map<String, Object> | requestDatas | 请求 request 的 attribute 参数 |
| private Map<String, Object> | sessionDatas | 请求的 session 参数 |
| private Map<String, Object> | cookieDatas | 请求的 cookie 参数 |
| private Map<String, Object> | headerDatas | 请求的 header 参数 |
| private Map<String, Object> | outParamDatas | 用于存放自定义数据 outParam 参数，通常是 model 的 query 返回设置的 |
| private Transaction | transaction | 事务管理，如果需要编程式事务，建议使用 TransactionUtil |

**方法**
| 修饰符和类型 | 方法 | 描述 |
| --- | --- | --- |
| public static Context | getCurrentContext(HttpServletRequest request, HttpServletResponse response) | 获取当前请求的 Context |
| public Object | getData(String express) | 返回指定 el 表达式路径中的参数，参数空间包括：param, request, session, outParam, cookie, header |
| public <T> T | getData(String express, Class<T> class1) | getData 并做类型转换 |
| public String | getString(String express) | getData 并转换为 String；<br>类似的方法还有：getInt、getLong、getFloat、getDouble、getBoolean、getMap、getList |
| public Map<String, Object> | getDatas() | 获取rootDatas；<br>类似的方法还有：getParamDatas、getRequestDatas、getOutParamDatas、getSessionDatas、getCookieDatas、getHeaderDatas |
| public void | setData(String name, Object object) | 设置参数到指定路径中；<br>类似的方法还有：setParamData、setOutParamData、setRequestData、setSessionData |
| public void | addCookie(Param param) | 在请求响应中添加 cookie |

```java
// 从当前请求的 Context 中获取参数
Object userId = context.getData("param.user_id");
// 使用 getInt 转换类型
Integer userId = context.getInt("param.user_id");

// 设置参数到 paramDatas 中
context.setData("param.user_id", userId);
// 或
context.setParamData("user_id", userId);
```

## ModelEngine 
- 用于执行 model，非 Spring 项目使用
- query 返回对象的映射方式默认为 下划线 转 驼峰
- 可用 @Column （com.nfwork.dbfound.model.reflector） 注解在实体类指定映射的字段名

**方法**
| 修饰符和类型 | 方法 | 描述 |
| --- | --- | --- |
| public static <T> QueryResponseObject<T> | query(Context context,<br>String modelName,<br>String queryName,<br>String currentPath,<br>boolean autoPaging,<br>Class<T> clazz) | **查询方法**<br>- currentPath：指定 model 获取参数的当前路径（默认为 param）<br>- autoPaging：表示是否分页（默认为 true，但是 context 中没有设置分页参数时不会生效）<br>- clazz：指定返回的类型（默认为 Map<String,Object>）<br>- 注：有重载方法可省略 currentPath、autoPaging、clazz 参数 |
| public static ResponseObject | batchExecute(Context context,<br>String modelName,<br>String executeName,<br>String sourcePath) | **批量执行操作**<br>- sourcePath：表示批量执行的数组参数的路径（默认为 param.GridData）<br>- 注：有重载方法可省略 sourcePath 参数 |
| public static ResponseObject | execute(Context context,<br>String modelName,<br>String executeName,<br>String currentPath) | **执行操作**<br>- currentPath：指定当前路径（默认为 param）<br>- 注：有重载方法可省略 currentPath 参数 |


## ModelExecutor
- dbfound-spring-boot-starter中的类，用于springboot项目，代替 ModelEngine，加入 spring 的事务管理
- 实例由spring容器管理
- 查询参数的映射方式默认为 驼峰 转 下划线
- query返回对象的映射方式默认为 下划线 转 驼峰
可用 @Column （com.nfwork.dbfound.model.reflector） 注解在实体类指定映射的字段名

**方法**
| 修饰符和类型 | 方法 | 描述 |
| --- | --- | --- |
| public ResponseObject | execute(Context context, String modelName,<br>String executeName, String currentPath)<br><br>execute(String modelName, String executeName,<br>Object param) | **execute 方法用于执行 execute 标签**<br>- currentPath：指定当前路径<br>- param：设置参数<br>- 注：有重载方法，可省略 currentPath 参数（默认为 param）<br>- 注：context 和 param 需传其一 |
| public ResponseObject | batchExecute(Context context, String modelName,<br>String executeName, String currentPath)<br><br>batchExecute(String modelName, String executeName,<br>List&lt;?&gt; dataList) | **batchExecute 方法用于批量执行 execute 标签**<br>- currentPath：指定批量执行的数组参数的路径<br>- dataList：设置遍历的数组参数<br>- 注：有重载方法，可省略 currentPath 参数（默认为 param.GridData）<br>- 注：context 和 dataList 需传其一 |
| public &lt;T&gt; List&lt;T&gt; | queryList(Context context, String modelName,<br>String queryName, Class&lt;T&gt; class1)<br><br>queryList(String modelName, String queryName,<br>Object param, Class&lt;T&gt; class1) | **queryList 方法用于执行 query 标签，并返回 List**<br>- class1：指定返回的类型 |
| public &lt;T&gt; T | queryOne(Context context, String modelName,<br>String queryName, Class&lt;T&gt; class1)<br><br>queryOne(String modelName, String queryName,<br>Object param, Class&lt;T&gt; class1) | **queryOne 方法用于执行 query 标签，并返回单个实体类**<br>- class1：指定返回的类型 |
| public &lt;T&gt; QueryResponseObject&lt;T&gt; | query(Context context, String modelName,<br>String queryName, String currentPath,<br>boolean autoPaging, Class&lt;T&gt; class1)<br><br>query(String modelName, String queryName,<br>Object param, int start, int limit, Class&lt;T&gt; class1) | **query 方法用于执行 query 标签，并返回 QueryResponseObject**<br>- class1：指定返回的类型 |

