## Excel 数据导出

`dbfound` 的所有 `query` 都可以通过 HTTP API 直接导出为文件。导出接口复用 `model` 中已有的 `query` 定义，查询条件、`filter`、`param`、`adapter` 等逻辑与普通 `.query` 请求一致；区别是请求地址使用 `.export`，响应结果不再是 JSON，而是浏览器可下载的文件。

相关示例可以参考 [dbfound example](https://github.com/nfwork/dbfound/wiki/dbfound-example) 中的 Excel 导出示例；如果需要在 Java 代码中手动导出，可以参考 [dbfound java api](https://github.com/nfwork/dbfound/wiki/dbfound-java-api) 中的 `ExcelWriter`。

### 1、请求地址

默认 `query` 的导出地址：

```text
http://localhost:8080/user.export
```

指定命名 `query` 的导出地址：

```text
http://localhost:8080/user.export!getByIds
```

请求地址规则与 `.query` 基本一致：

* `/user.query` 对应 `/user.export`
* `/user.query!getByIds` 对应 `/user.export!getByIds`
* `user` 为 `modelName`，`getByIds` 为 `queryName`
* `queryName` 为空时，执行当前 `model` 中默认的 `query`

例如有如下 `model`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<model xmlns="http://dbfound.googlecode.com/model"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://dbfound.googlecode.com/model https://raw.githubusercontent.com/nfwork/dbfound/master/tags/model.xsd">
    <query>
        <sql>
            SELECT
                u.user_id,
                u.user_name,
                u.user_code,
                u.create_date,
                u.create_by
            FROM user u
            #WHERE_CLAUSE#
        </sql>
        <filter name="time_from" dataType="date" express="create_date &gt;= ${@time_from}" />
        <filter name="time_to" dataType="date" express="create_date &lt;= ${@time_to}" />
        <filter name="user_code" dataType="varchar" express="user_code like ${@user_code}" />
        <filter name="user_name" dataType="varchar" express="user_name like ${@user_name}" />
    </query>
</model>
```

普通查询访问：

```text
http://localhost:8080/user.query
```

导出访问：

```text
http://localhost:8080/user.export
```

### 2、请求参数

导出接口至少需要传入 `columns`，用于声明导出的列。查询条件可以直接放在请求参数中，也可以统一放在 `parameters` 中。

推荐使用 `Content-Type: application/json` 方式提交：

```json
{
  "parameters": {
    "user_name": "小明",
    "user_code": "",
    "time_from": "2022-05-08",
    "time_to": ""
  },
  "columns": [
    { "name": "user_code", "title": "用户编号", "width": 150 },
    { "name": "user_name", "title": "用户名称", "width": 150 },
    { "name": "create_date", "title": "创建时间", "width": 180, "format": "yyyy-MM-dd HH:mm:ss" }
  ]
}
```

也可以把查询条件直接放在根参数中：

```json
{
  "user_name": "小明",
  "user_code": "",
  "time_from": "2022-05-08",
  "time_to": "",
  "columns": [
    { "name": "user_code", "title": "用户编号", "width": 150 },
    { "name": "user_name", "title": "用户名称", "width": 150 }
  ]
}
```

使用 `parameters` 时，导出逻辑会先把 `parameters` 中的内容合并到当前请求参数中，再执行 `query`。因此上面两种写法对 `model` 中的 `${@user_name}`、`filter name="user_name"` 等参数读取效果相同。

### 3、columns 列配置

`columns` 是一个数组，每个元素表示一列：

* `name`：必填。对应查询结果中的字段名，可以是 `Map` 的 key，也可以是 JavaBean 属性名。
* `title`：必填。导出的表头名称。老版本也兼容 `content`，新文档建议统一使用 `title`。
* `width`：可选。列宽，默认值为 `100`。
* `mapper`：可选。字段值映射，用于把数据库值转换成展示值。
* `format`：可选。单元格格式，常用于日期、时间、数字等字段。

`mapper` 示例：

```json
{
  "columns": [
    {
      "name": "status",
      "title": "用户状态",
      "width": 120,
      "mapper": {
        "1": "正常",
        "0": "禁用"
      }
    }
  ]
}
```

如果字段值是集合，或者字符串中包含逗号，`mapper` 会逐项转换。例如 `role_codes` 的值为 `"admin,user"`，并配置了 `admin` 和 `user` 的映射值，导出时会转换成对应的展示文本。

### 4、导出文件类型

通过 `export_type` 指定导出格式：

```json
{
  "export_type": "xlsx",
  "columns": [
    { "name": "user_code", "title": "用户编号" },
    { "name": "user_name", "title": "用户名称" }
  ]
}
```

当前支持：

* `xlsx`：默认格式，适合大多数 Excel 导出场景。
* `xls`：兼容旧版 Excel。
* `csv`：导出 CSV 文本文件。

也可以通过 URL 参数传入：

```text
http://localhost:8080/user.export?export_type=csv
```

### 5、导出文件名

通过 `export_filename` 指定下载文件名：

```json
{
  "export_type": "xlsx",
  "export_filename": "用户列表.xlsx",
  "columns": [
    { "name": "user_code", "title": "用户编号" },
    { "name": "user_name", "title": "用户名称" }
  ]
}
```

注意：`export_filename` 的后缀必须与 `export_type` 一致。例如 `export_type` 为 `xlsx` 时，文件名必须以 `xlsx` 结尾；否则导出会失败。

如果不传 `export_filename`，默认文件名为：

```text
export.xlsx
```

当 `export_type=csv` 时，默认文件名为：

```text
export.csv
```

### 6、完整请求示例

使用 `curl` 导出默认 `query`：

```bash
curl -X POST "http://localhost:8080/user.export" \
  -H "Content-Type: application/json" \
  -o "用户列表.xlsx" \
  -d '{
    "parameters": {
      "user_name": "小明",
      "user_code": "",
      "time_from": "2022-05-08",
      "time_to": ""
    },
    "export_type": "xlsx",
    "export_filename": "用户列表.xlsx",
    "columns": [
      { "name": "user_code", "title": "用户编号", "width": 150 },
      { "name": "user_name", "title": "用户名称", "width": 150 },
      { "name": "create_date", "title": "创建时间", "width": 180, "format": "yyyy-MM-dd HH:mm:ss" }
    ]
  }'
```

导出命名 `query`：

```bash
curl -X POST "http://localhost:8080/user.export!getByIds" \
  -H "Content-Type: application/json" \
  -o "用户列表.xlsx" \
  -d '{
    "parameters": {
      "ids": [14, 15]
    },
    "columns": [
      { "name": "user_id", "title": "用户ID", "width": 100 },
      { "name": "user_code", "title": "用户编号", "width": 150 },
      { "name": "user_name", "title": "用户名称", "width": 150 }
    ]
  }'
```

导出 CSV：

```bash
curl -X POST "http://localhost:8080/user.export?export_type=csv" \
  -H "Content-Type: application/json" \
  -o "用户列表.csv" \
  -d '{
    "export_filename": "用户列表.csv",
    "parameters": {
      "user_name": "小明"
    },
    "columns": [
      { "name": "user_code", "title": "用户编号" },
      { "name": "user_name", "title": "用户名称" }
    ]
  }'
```

### 7、前端调用示例

浏览器端一般需要按二进制方式接收响应，然后从 `Content-Disposition` 中读取文件名。

```javascript
async function exportUser() {
  const response = await fetch('/user.export', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      parameters: {
        user_name: '小明'
      },
      export_type: 'xlsx',
      export_filename: '用户列表.xlsx',
      columns: [
        { name: 'user_code', title: '用户编号', width: 150 },
        { name: 'user_name', title: '用户名称', width: 150 },
        { name: 'create_date', title: '创建时间', width: 180, format: 'yyyy-MM-dd HH:mm:ss' }
      ]
    })
  });

  if (!response.ok) {
    throw new Error('导出失败');
  }

  const blob = await response.blob();
  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');
  link.href = url;
  link.download = '用户列表.xlsx';
  link.click();
  URL.revokeObjectURL(url);
}
```

跨域场景下，`dbfound` 会暴露 `Content-Disposition` 响应头，方便前端读取服务端设置的文件名。

### 8、导出数据量限制

导出时不会使用普通查询分页参数 `start`、`limit`，而是按照 `query` 的 `exportSize` 控制最大导出行数。

`exportSize` 默认值为 `200000`，也就是最多导出 20 万行。可以在 `query` 上配置：

```xml
<query exportSize="50000">
    <sql>
        SELECT
            u.user_id,
            u.user_name,
            u.user_code,
            u.create_date
        FROM user u
        #WHERE_CLAUSE#
    </sql>
</query>
```

如果确认某个导出接口不需要限制，可以配置为 `-1`：

```xml
<query exportSize="-1">
    <sql>
        SELECT * FROM user
    </sql>
</query>
```

不建议在大数据量接口上取消限制。导出过程需要先执行查询并生成临时文件，数据量过大时会增加数据库、应用内存和磁盘 IO 压力。

### 9、执行流程

HTTP 导出的核心流程如下：

1. `DispatcherFilter` 根据请求路径找到 `ExportActionHandler`。
2. `ExportActionHandler` 解析 `modelName` 和 `queryName`。
3. 执行导出权限检查和 `exportInterceptor`。
4. `ExcelWriter` 将 `parameters` 合并到请求参数，并读取 `columns`。
5. `ModelEngine.query` 执行对应的 `query`，此时 `Context` 会被标记为导出状态。
6. 根据 `export_type` 选择 `xlsx`、`xls` 或 `csv` 写出文件。
7. 响应头设置 `Content-Disposition`，浏览器按附件下载。

导出接口最终响应的是文件流，因此正常情况下不会返回 `success`、`message`、`datas` 这样的 JSON 结构。只有发生异常或权限检查失败时，才会按框架异常处理逻辑返回错误信息。

### 10、常见问题

**提示 `can not found param columns`**

请求中没有传 `columns`，或者 `columns` 没有被解析成数组。推荐使用 `Content-Type: application/json` 提交请求；如果使用 URL 或表单参数，请把 `columns` 作为合法 JSON 字符串传入。

**提示 `Excel Column name is null`**

`columns` 中某一列缺少 `name`。

**提示 `Excel Column title is null`**

`columns` 中某一列缺少 `title`。老版本兼容 `content`，但新接口建议使用 `title`。

**提示文件名后缀不匹配**

`export_filename` 必须与 `export_type` 保持一致。例如：

```json
{
  "export_type": "csv",
  "export_filename": "用户列表.csv"
}
```

**导出的数据和 `.query` 返回数据不一致**

优先检查导出请求中的查询参数是否与 `.query` 请求一致。使用 `parameters` 时，查询条件应该放在 `parameters` 对象内部；不使用 `parameters` 时，查询条件直接放在请求根对象中。

**导出行数少于预期**

检查 `query` 上的 `exportSize` 配置。默认最多导出 20 万行，如果需要更多数据，可以按业务场景适当调大。
