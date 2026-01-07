### dbfound集合参数介绍
#### 通常情况使用在sql的in场景，如传入ids参数[10001,10002,10003],根据数组删除对于的记录。
```xml
<execute>
   <sqls>
      <executeSql>
         delete from sys_user where user_id in (${@ids}) 
      </executeSql>
   </sqls>
</execute>
```

#### 很多情况下我们需要判断ids是否为空或者空数组，然后再删除。集合参数无法直接判断是否为空，一般衍生一个size参数，根据size是否大于1来判断是否为空
```xml
<execute>
   <param name="ids_size" sourcePath="param.ids.size" dataType="number" value="0" />
   <sqls>
      <collisionSql where="${@ids_size} &lt; 1" message="选择用户数据不能为空" />
      <executeSql>
         delete from sys_user where user_id in (${@ids})
      </executeSql>
   </sqls>
</execute>
```