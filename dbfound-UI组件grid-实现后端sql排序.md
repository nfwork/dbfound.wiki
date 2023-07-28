## grid前端排序

    通常情况下grid组件设置么一列sortable=_"true"，这样我们就可以点击这一列的header进行排序了；代码如下：_

```html
<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>
<%@ taglib uri="dbfound-tags" prefix="d"%>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
	<head>
		<d:includeLibrary />
	</head>
	<body>
		<d:grid id="functionGrid" height="400" selectFirstRow="false" title="功能列表"  model="sys/function" autoQuery="true">
			<d:columns>
				<d:column name="function_code" sortable="true" prompt="功能编号" width="100" />
				<d:column name="function_des" sortable="true" prompt="功能描述" width="120" />
				<d:column name="jsp_pager" prompt="对应jsp页面" width="160" />
				<d:column name="priority" sortable="true" align="right" prompt="优先级" width="60" />
				<d:column name="create_date" align="center" prompt="创建日期" width="100" />
				<d:column name="last_update_user" align="center" prompt="最后经手人" width="100" />
			</d:columns>
		</d:grid>
	</body>
</html>
```

点击支持排序列的header，就可以排序了，实现的效果如下：

![](https://oscimg.oschina.net/oscnet/d093116b1f066c295e1dca4ad59be435595.jpg)

## grid后端sql排序

    前面说到的排序_，仅仅是当前页的数据排序；如果要实现后端sql全表排序，我们就需要额外再加点代码去实现了；_

_    首先我们在jsp，添加一个排序事件，然后传递排序参数，代码如下：_

```html
<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>
<%@ taglib uri="dbfound-tags" prefix="d"%>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
	<head>
		<d:includeLibrary />
	</head>
	<body>
		<d:grid id="functionGrid" height="400" selectFirstRow="false" title="功能列表"  model="sys/function" autoQuery="true">
			<d:columns>
				<d:column name="function_code" sortable="true" prompt="功能编号" width="100" />
				<d:column name="function_des" sortable="true" prompt="功能描述" width="120" />
				<d:column name="jsp_pager" prompt="对应jsp页面" width="160" />
				<d:column name="priority" sortable="true" align="right" prompt="优先级" width="60" />
				<d:column name="create_date" align="center" prompt="创建日期" width="100" />
				<d:column name="last_update_user" align="center" prompt="最后经手人" width="100" />
			</d:columns>
		</d:grid>
		<script type="text/javascript">
			functionGrid.on("sortchange",function(grid,sortInfo){
				functionGrid.getStore().baseParams["orderby"] = "order by "+ sortInfo.field +" " + sortInfo.direction;
				functionGrid.query();
			})
		</script>
	</body>
</html>

```

    然后再model文件function.xml定义一个param去接收这个参数，并进行排序；代码如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<model xmlns="http://dbfound.googlecode.com/model" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	 xsi:schemaLocation="http://dbfound.googlecode.com/model https://raw.githubusercontent.com/nfwork/dbfound/master/tags/model.xsd">
	<query>
		<param name="orderby" dataType="varchar" />
		<sql>
		 <![CDATA[
			SELECT *
			  FROM SYS_FUNCTION
			  #{@orderby}
		  ]]>
		</sql>
	</query>
</model>
```

点击支持排序列的header，就可以后端sql排序了，实现的效果如下：

![](https://oscimg.oschina.net/oscnet/3a31989c59cc102e6b73e0c7fc639bd2eb5.jpg)