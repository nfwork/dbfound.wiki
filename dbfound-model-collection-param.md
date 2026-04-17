### dbfound集合参数使用介绍

#### 场景一

通常情况使用在sql的in场景，如传入ids参数[10001,10002,10003],根据数组删除对于的记录。

```xml
<execute>
   <sqls>
      <executeSql>
         delete from sys_user where user_id in (${@ids}) 
      </executeSql>
   </sqls>
</execute>
```

如果传入的是一个对象数组users = [{"user_id":10001},{"user_id":10002}] ，我们可以声明param设置innerPath属性，用来声明获取数组中对象哪一个字段
```xml
<execute>
   <param name="users" dataType="collection" innerPath="user_id" />
   <sqls>
      <executeSql>
         delete from sys_user where user_id in (${@users}) 
      </executeSql>
   </sqls>
</execute>
```

#### 场景二

很多情况下我们需要判断ids是否为空或者空数组，然后再删除。集合参数无法直接判断是否为空，一般衍生一个size参数，根据size是否小于1来判断是否为空.  

- 下面说明为何不能直接判空，sql语句如下，传入ids为[100,101,102]
```sql
${@ids} is null
```

- 集合参数解析后，参数自动展开，sql语法就出问题了
```sql
?,?,? is null
```

- 正确的做法如下
```xml
<execute>
   <param name="ids_size" sourcePath="ids.size" dataType="number" value="0" />
   <sqls>
      <collisionSql where="${@ids_size} &lt; 1" message="选择用户数据不能为空" />
      <executeSql>
         delete from sys_user where user_id in (${@ids})
      </executeSql>
   </sqls>
</execute>
```
- 注意，我们给ids_size设置了一个默认值value="0"，这样当前端传过来的数组为空或者为null时，该值默认为0，方便sql里面直接判断。


#### 场景三

集合参数也支撑根据逗号分隔的字符串自动转换，如传入ids参数为String类型，值为10001,10002,10003，只要我们强制声明dataType为collection就会强制转化为集合参数。
```xml
<execute>
   <param name="ids" dataType="collection" />
   <sqls>
      <executeSql>
         delete from sys_user where user_id in (${@ids}) 
      </executeSql>
   </sqls>
</execute>
```

#### 场景四

根据传入字段数组，动态查询返回所需内容，如传入fields参数为String[]类型，值为["user_name","user_code"]

```xml
<query>
    <sql>
        select
            <sqlPart type="if" sourcePath="fields">
                #{@fields},
            </sqlPart>
            user_id
        from user
    </sql>
</query>
```

-  注意：此处加了一个sqlPart实现当fields有值时才将其内容放入，否则只返回user_id一个字段

