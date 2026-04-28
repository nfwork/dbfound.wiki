## Context
- 用于定义上下文，参数传递，事务管理等

**属性**
| 修饰符和类型 | Field | 描述 |
| --- | --- | --- |
| public final HttpServletRequest | request | 请求 |
| public final HttpServletResponse | response | 响应 |
| private int | pageLimit | 查询的分页大小 |
| private long | pageStart | 查询的分页游标 |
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
| public Context | withParam("user_name", userName) | 设置单个参数 |
| public Context | withBeanParam(user) | 使用javaBean构建context参数，将bean的属性逐一放入到context |
| public Context | withMapParam(map) | 使用map构建context参数，将map所有的键值对放入到context |


```java
//使用with方法构建Context（从3.6.2开始支持）
Context context = new Context()
        .withParam("user_code", userCode)
        .withParam("user_name", userName)
        .withBeanParam(user) //使用javaBean构建context参数，将bean的属性逐一放入到context
        .withMapParam(map) //使用map构建context参数，将map所有的键值对放入到context
        .withPageStart(start) //设置分页参数start
        .withPageLimit(limit); //设置分页参数limit
return modelExecutor.query(context, "user", "");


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
| public static ResponseObject | batchExecute(Context context,<br>String modelName,<br>String executeName,<br>String sourcePath) | **批量执行操作**<br>- sourcePath：表示批量执行的数组参数的路径（默认为 param.GridData）<br>- 此方法仅为单纯的for循环处理，不具备sql批处理能力。如果大量数据需要批处理，请使用model api中的batchExecuteSql <br>- 注：有重载方法可省略 sourcePath 参数 |
| public static ResponseObject | execute(Context context,<br>String modelName,<br>String executeName,<br>String currentPath) | **执行操作**<br>- currentPath：指定当前路径（默认为 param）<br>- 注：有重载方法可省略 currentPath 参数 |

**代码示例**
```java
//返回内容为Map的reponse (数据 + 总行数)
QueryResponseObject<Map<String,Object>> r1 = ModelEngine.query(context, "user", "");
//返回内容为User对象的Response (数据 + 总行数)
QueryResponseObject<User> r2 = ModelEngine.query(context, "user", "", User.class);

//以map格式返回一行记录
Map<String,Object> map = ModelEngine.queryOne(context, "user", "");
//以User对象返回一行记录
User user = ModelEngine.queryOne(context, "user", "",User.class);

//以List<Map>格式返回数据
List<Map<String,Object>> list = ModelEngine.queryList(context, "user", "");
//以List<User>对象返回数据
List<User> users = ModelEngine.queryList(context, "user", "",User.class);

//修改数据
ResponseObject responseObject = ModelEngine.execute(context, "user", "update");

```

- 注意： dbfound框架查询，支持数据库字段到JavaBean自动下划线转驼峰，即数据库为user_id，而Java中为userId，无需额外设置。dbfound.system.underscore-to-camel-case是用于返回为Map类型时，是否需要把下划线转为驼峰，与JavaBean对象无关。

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
| public ResponseObject | batchExecute(Context context, String modelName,<br>String executeName, String currentPath)<br><br>batchExecute(String modelName, String executeName,<br>List&lt;?&gt; dataList) | **batchExecute 方法用于批量执行 execute 标签**<br>- currentPath：指定批量执行的数组参数的路径<br>- dataList：设置遍历的数组参数<br>- 注：有重载方法，可省略 currentPath 参数（默认为 param.GridData）<br>- 注：context 和 dataList 需传其一 <br>- 此方法仅为单纯的for循环处理，不具备sql批处理能力。如果大量数据需要批处理，请使用model api中的batchExecuteSql |
| public &lt;T&gt; List&lt;T&gt; | queryList(Context context, String modelName,<br>String queryName, Class&lt;T&gt; class1)<br><br>queryList(String modelName, String queryName,<br>Object param, Class&lt;T&gt; class1) | **queryList 方法用于执行 query 标签，并返回 List**<br>- class1：指定返回的类型 |
| public &lt;T&gt; T | queryOne(Context context, String modelName,<br>String queryName, Class&lt;T&gt; class1)<br><br>queryOne(String modelName, String queryName,<br>Object param, Class&lt;T&gt; class1) | **queryOne 方法用于执行 query 标签，并返回单个实体类**<br>- class1：指定返回的类型 |
| public &lt;T&gt; QueryResponseObject&lt;T&gt; | query(Context context, String modelName,<br>String queryName, String currentPath,<br>boolean autoPaging, Class&lt;T&gt; class1)<br><br>query(String modelName, String queryName,<br>Object param, int start, int limit, Class&lt;T&gt; class1) | **query 方法用于执行 query 标签，并返回 QueryResponseObject**<br>- class1：指定返回的类型 |

**代码示例**
```java
//返回内容为Map的reponse (数据 + 总行数)
QueryResponseObject<Map<String,Object>> r1 = modelExecutor.query(context, "user", "");
//返回内容为User对象的Response (数据 + 总行数)
QueryResponseObject<User> r2 = modelExecutor.query(context, "user", "", User.class);

//以map格式返回一行记录
Map<String,Object> map = modelExecutor.queryOne(context, "user", "");
//以User对象返回一行记录
User user = modelExecutor.queryOne(context, "user", "",User.class);

//以List<Map>格式返回数据
List<Map<String,Object>> list = modelExecutor.queryList(context, "user", "");
//以List<User>对象返回数据
List<User> users = modelExecutor.queryList(context, "user", "",User.class);

//修改数据
ResponseObject responseObject = modelExecutor.execute(context, "user", "update");

```

- 注意： dbfound框架查询，支持数据库字段到JavaBean自动下划线转驼峰，即数据库为user_id，而Java中为userId，无需额外设置。dbfound.system.underscore-to-camel-case是用于返回为Map类型时，是否需要把下划线转为驼峰，与JavaBean对象无关。

## ResponseObject
- modelExecute反应实体对象

| 修饰符和类型 | Field | 描述 |
| --- | --- | --- |
| private boolean | success | 请求是否成功 |
| private String | message | 响应描述 |
| private String | code | 响应码 |
| private Map&lt;String,Object&gt; | outParam | 返回参数，在 model 中将 param 的 ioType 设置为 out，scope 设置为 outParam，返回值会自动填入此字段 |

## QueryResponseObject
- 继承 ResponseObject
- query的响应体

**属性**
| 修饰符和类型 | Field | 描述 |
| --- | --- | --- |
| private boolean | success | 请求是否成功 |
| private String | message | 响应描述 |
| private String | code | 响应码 |
| private Map&lt;String,Object&gt; | outParam | 返回参数 |
| private List&lt;T&gt; | datas | 查询的返回数据 |
| private long | totalCounts | 查询返回的行数 |

**方法**
| 修饰符和类型 | 方法 | 描述 |
| --- | --- | --- |
| public T | get() | 获取 datas 的第一个元素 |
| public Map&lt;String,T&gt; | getMap(String keyProperty) | 将 datas 转换为 Map，参数为 key 的字段名 |
| public Object | getProperty(String propertyName) | 获取 datas 的第一个元素中某个字段的值，参数为字段名 |
| public String | getString(String propertyName) | getProperty 并将类型转换为 String；<br>类似的方法还有：getInt、getLong、getDouble、getFloat |
| public List&lt;Object&gt; | getPropertyList(String propertyName) | 获取 datas 中所有元素的指定字段的值，参数为字段名 |
| public List&lt;String&gt; | getStringList(String propertyName) | getPropertyList 并将类型转换为 String；<br>类似的方法还有：getIntList、getLongList、getDoubleList、getFloatList |
| public void | join(QueryResponseObject joinData,<br>String joinField) | 合并 2 个 QueryResponseObject 的 data，<br>joinField 指定用于关联的字段名 |

## SqlDialect
- 用于设置数据库方言，支持配置query标签中的自动分页，和collisionSql标签、when标签中的条件判断SQL的执行方式
- 目前内置的方言有 MySql、Oracle、SqlServer、Informix，默认为 MySql
- 自定义的SqlDialect可以通过配置文件中数据库的dialect属性配置，如 dialect: com.gomo.admin.dialect.PostgreSQLDialect

## QueryAdapter

| 修饰符和类型 | 方法 | 描述 |
| --- | --- | --- |
| default void | beforeQuery(Context context,<br>Map&lt;String, Param&gt; params) | query sql 执行前调用 |
| default void | beforeCount(Context context,<br>Map&lt;String, Param&gt; params,<br>Count count) | count sql 执行前调用 |
| default void | afterQuery(Context context,<br>Map&lt;String, Param&gt; params,<br>QueryResponseObject&lt;T&gt; responseObject) | query sql 执行后调用 |

**使用场景介绍**
- 实现 QueryAdapter 需要填写泛型，如果不需要此泛型，可以改为实现 MapQueryAdapter，默认使用 Map
- beforeCount 可以修改 Count SQL

```java
public class CountAdapter implements MapQueryAdapter {
 
    @Override
    public void beforeCount(Context context, Map<String, Param> params, Count count) {
        // 获取当前的 count sql
        String countSql = count.getCountSql();
        // ... 优化 count sql ...
        // 优化后设置新的 count sql
        count.setCountSql(newCountSql);
    }
}
```

- 可以在 beforeQuery 中修改 param 的值
- xml 中定义了 param 标签，或者在 SQL 中使用了对应 param，则 params 参数中就会有相应的 Param 对象
- 可以在 afterQuery 中修改查询结果

```java
@Component
public class UserQueryAdapter implements MapQueryAdapter {
 
    @Autowired
    private ModelExecutor modelExecutor;
 
 
    @Override
    public void beforeQuery(Context context, Map<String, Param> params) {
        if (params.get("type").getIntValue() == 1) {
            params.get("country").setValue("CN")
        }
    }
 
    @Override
    public void afterQuery(Context context, Map<String, Param> params, QueryResponseObject<Map<String, Object>> responseObject) {
        if (responseObject.getDatas().size() < 1) {
            return;
        }
        List<Integer> userIds = responseObject.getIntList("user_id");
        Context context = new Context();
        context.setParamData("userIds", userIds);
        QueryResponseObject<Map<String, Object>> userDevice = modelExecutor.query(context, "user/user_device", "findByUserIds");
        responseObject.join(userDevice, "user_id");
    }
 
}
```

## ExecuteAdapter
| 修饰符和类型 | 方法 | 描述 |
| --- | --- | --- |
| default void | beforeExecute(Context context,<br>Map&lt;String, Param&gt; params) | execute sql 执行前调用 |
| default void | afterExecute(Context context,<br>Map&lt;String, Param&gt; params) | execute sql 执行后调用 |

**场景介绍**
- adapter 和 sql 执行在同一个事物中

```java
@Component
public class ConfigUpdateAdapter implements ExecuteAdapter {
 
    @Autowired
    private ModelExecutor modelExecutor;
 
    @Override
    public void beforeExecute(Context context, Map<String, Param> params) {
        GuildConfig query = modelExecutor.query("/user/guild", "findByUserId", ImmutableMap.of("user_id", params.get("user_id").getValue()), GuildConfig.class).get();
        context.request.setAttribute("oldEnableValue", query.getEnable());
    }
    @Override
    public void afterExecute(Context context, Map<String, Param> params) {
        Integer userId = params.get("user_id").getIntValue();
        GuildConfig query = modelExecutor.query("/user/guild", "findByUserId", ImmutableMap.of("user_id", userId), GuildConfig.class).get();
        Boolean enable = query.getEnable();
        Object oldEnableValue = context.request.getAttribute("oldEnableValue");
        if (enable && Objects.equals(oldEnableValue, false)) {
            // 由禁用 改为 启用
            // ...
        } else if (!enable && Objects.equals(oldEnableValue, true)) {
            // 由启用 改为 禁用
            // ...
        }
    }
}
```

## MapQueryAdapter 和 ObjectQueryAdapter
- 继承 QueryAdapter，默认设置 QueryResponseObject 类型为 Map 或 Object


## ExcelWriter

| 修饰符和类型 | 方法 | 描述 |
| --- | --- | --- |
| public static void | excelExport(Context context,<br>String modelName,<br>String queryName) | 导出 Excel，context 需设置 param.columns 属性，<br>类型为 ExcelColumn 数组 |
| public static void | setExportFilename(Context context,<br>String filename) | 设置这个 context 导出的文件名，<br>该文件名会设置到响应头 Content-Disposition 中 |
| public static void | excelExport(Context context,<br>List&lt;?&gt; dataList,<br>List&lt;ExcelColumn&gt; columns) | 导出 Excel，自定义数据和表头 |

**介绍**
```java
static final ExcelColumn COLUMN1 = new ExcelColumn("user_id", "用户ID", 180);
static final ExcelColumn COLUMN2 = new ExcelColumn("name", "用户名", 180);
static final ExcelColumn COLUMN3 = new ExcelColumn("status", "用户状态", 160);
static final ExcelColumn COLUMN4 = new ExcelColumn("create_time", "创建时间", 180);
static final List<ExcelColumn> EXCEL_COLUMNS = Lists.newArrayList(COLUMN1, COLUMN2, COLUMN3, COLUMN4);
 
static {
    // 字段映射
    COLUMN3.setMapper(ImmutableMap.of("1", "正常", "0", "注销"));
    // 设置格式
    COLUMN4.setFormat("yyyy-MM-dd");
}
 
public void export(Context context) throws Exception {
    List<Map<String, Object>> result = ModelEngine.query(context, "user/user", "excel", false).getDatas();
    ExcelWriter.excelExport(context, result, EXCEL_COLUMNS);
}
```

## ExcelReader

| 修饰符和类型 | 方法 | 描述 |
| --- | --- | --- |
| public static List&lt;List&lt;Map&lt;String, Object&gt;&gt;&gt; | readExcel(InputStream input,<br>String type) | 读取输入的 excel 文件，<br>支持格式：xls、xlsx、csv |
| public static Map&lt;String, List&lt;Map&lt;String, Object&gt;&gt;&gt; | readExcelForMap(InputStream input,<br>String type) | 读取为 Map 格式 |

```java
    //3.6.3后支持定义columns配置，避免sql中需要写中文；不配置column时，需要写成 ${@用户账号} 获取参数，配置后 ${@user_code}
    public ResponseObject importData(FilePart filePart) {
        List<ExcelColumn> columns = Lists.newArrayList(
                new ExcelColumn("user_code", "用户账号"),
                new ExcelColumn("user_name", "用户昵称")
        );
        List<List<Map<String, Object>>> datas = ExcelReader.readExcel(filePart, columns);
        Context context = new Context().withParam("userList", datas.get(0));
        return modelExecutor.execute(context, "userExcel", "");
    }
```

## ExcelColumn
| 修饰符和类型 | Field | 描述 |
| --- | --- | --- |
| private String | name | 映射的字段名 |
| private String | title | 表头 |
| private Integer | width | 列宽，默认 100 |
| private Map&lt;String,Object&gt; | mapper | 字段值和展示内容的映射，如果值中包含逗号，自动按逗号分隔再匹配 |
| private String | format | 格式 |

## TransactionUtil
- 一般用于非springboot项目的事务管理，特殊情况下不能使用注解的情况下可以使用
```java
TransactionUtil.executeWithoutResult(context, () -> {
    ResponseObject res = ModelEngine.execute(context, "table/table_1", "add");
    // 获取自增 ID
    Integer id = Integer.parseInt(res.getOutParam().get("id").toString());
    Table2Entity entity = new Table2Entity(id);
    ModelEngine.execute("table/table_2", "add", entity);
});
```

