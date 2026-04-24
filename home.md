# dbfound

`dbfound` 是一个以 `Model XML + Context + Java API / HTTP API` 为核心的数据接口开发框架，适合用较低的样板代码成本，快速构建后台管理、报表查询、批量处理、数据导入导出等场景。

如果你是第一次接触 `dbfound`，建议先不要从旧版 JSP/UI 标签开始阅读，而是优先理解下面 4 个核心概念：

- `modelName`：一个 XML model 的路径标识，例如 `sys/user`
- `query`：查询接口
- `execute`：写操作接口
- `Context`：参数与上下文数据载体

---

## 从这里开始

### 第一次使用 dbfound

1. 阅读 [环境搭建](https://github.com/nfwork/dbfound/wiki/dbfound-environment-setup)
2. 跑通 [官方示例](https://github.com/nfwork/dbfound/wiki/dbfound-example)
3. 阅读 [dbfound model api](https://github.com/nfwork/dbfound/wiki/dbfound-model-api)
4. 阅读 [dbfound java api](https://github.com/nfwork/dbfound/wiki/dbfound-java-api)
5. 再根据需要查看适配器、MVC 或其他专题文档

### 如果你在 Spring Boot 项目中使用

优先建议阅读：

- [dbfound model api](https://github.com/nfwork/dbfound/wiki/dbfound-model-api)
- [dbfound model adapter](https://github.com/nfwork/dbfound/wiki/dbfound-model-adapter)
- [dbfound-spring-boot-starter](https://github.com/nfwork/dbfound-spring-boot-starter)

建议的理解顺序是：

1. 如何引入 starter
2. model 文件如何组织
3. Java 中如何通过 `ModelExecutor` 调用 query / execute
4. 如何通过 adapter 扩展 query / execute

### 如果你在使用旧版 JSP / MVC 能力

请重点阅读：

- [dbfound mvc api](https://github.com/nfwork/dbfound/wiki/dbfound-mvc-api)
- [dbfound ui api](https://github.com/nfwork/dbfound/wiki/dbfound-ui-api)

首页不再展开旧版 JSP UI 组件的完整 API，避免新用户一进入 wiki 就误判主学习路径。相关能力仍可继续保留在专项文档中。

---

## dbfound 能解决什么问题

`dbfound` 适合下面这些典型场景：

- 后台管理系统的列表查询、详情查询、表单保存
- 带动态过滤条件的 SQL 查询
- 批量插入、批量更新、导入导出
- 通过 XML 快速暴露 HTTP 数据接口
- 在 Java 中通过统一 API 调用数据模型
- 通过 adapter 对查询结果或执行过程做增强

如果你的项目希望：

- 减少重复 Controller / Service / DAO / Mapper / 样板代码
- 把大部分数据接口逻辑直接收敛到 model 中
- 同时保留 Java 层的扩展与编排能力

那么 `dbfound` 会比较合适。

---

## 核心文档导航

### 1. 入门

- [环境搭建](https://github.com/nfwork/dbfound/wiki/dbfound-environment-setup)
- [官方示例](https://github.com/nfwork/dbfound/wiki/dbfound-example)

适合第一次接触 `dbfound` 的用户，先把项目跑起来，再理解框架基本结构。

### 2. Model 核心能力

- [dbfound model api](https://github.com/nfwork/dbfound/wiki/dbfound-model-api)

这是最核心的文档，建议重点关注：

- `model / param / query / execute`
- `filter`
- `sqlPart`
- `collisionSql`
- `batchExecuteSql`
- `Context`
- `HTTP 调用` 与 `Java API 调用`

### 3. 扩展能力

- [dbfound model adapter](https://github.com/nfwork/dbfound/wiki/dbfound-model-adapter)

适合以下场景：

- 查询前参数预处理
- 查询后结果增强
- execute 前后做权限校验、日志记录或补充逻辑

### 4. MVC / JSP 场景

- [dbfound mvc api](https://github.com/nfwork/dbfound/wiki/dbfound-mvc-api)
- [dbfound ui api](https://github.com/nfwork/dbfound/wiki/dbfound-ui-api)

如果你正在维护旧版 JSP、标签式页面、数据集绑定等场景，请从这里进入。

### 5. model开发调试

- [dbfound model debug](https://github.com/nfwork/dbfound/wiki/dbfound-model-debug)
---

## 建议的学习路径

### 路径一：只想尽快写一个查询接口

1. 看 [官方示例](https://github.com/nfwork/dbfound/wiki/dbfound-example)
2. 看 [dbfound model api](https://github.com/nfwork/dbfound/wiki/dbfound-model-api) 中的 `query / filter / Context`
3. 写一个最简单的 `model.xml`
4. 通过 HTTP 或 Java API 调用它

### 路径二：想在 Spring Boot 里正式落地

1. 看 [dbfound-spring-boot-starter](https://github.com/nfwork/dbfound-spring-boot-starter)
2. 看 [dbfound model api](https://github.com/nfwork/dbfound/wiki/dbfound-model-api)
3. 看 [dbfound java api](https://github.com/nfwork/dbfound/wiki/dbfound-java-api)
4. 理解 `modelName / queryName / executeName / Context`
5. 再看 [dbfound model adapter](https://github.com/nfwork/dbfound/wiki/dbfound-model-adapter)

### 路径三：你维护的是旧版 JSP / 标签项目

1. 看 [dbfound mvc api](https://github.com/nfwork/dbfound/wiki/dbfound-mvc-api)
2. 看 [dbfound ui api](https://github.com/nfwork/dbfound/wiki/dbfound-ui-api)
3. 再按需查阅 model api

---

## 最小心智模型

如果你刚开始接触 `dbfound`，先记住下面这几件事就够了：

### 1. model 文件就是能力单元

一个 XML 文件通常对应一组相关的数据接口，例如：

- 用户查询
- 用户新增/更新
- 报表统计
- 批量导入

### 2. 一个 model 里通常有两类能力

- `query`：查数据
- `execute`：写数据

### 3. 参数都通过 Context 进入

`dbfound` 通过 `Context` 承载参数与上下文数据，常见数据区包括：

- `param`
- `request`
- `session`
- `header`
- `cookie`
- `outParam`

### 4. modelName 来自文件路径

例如：

- `classpath:model/sys/user.xml` -> `sys/user`
- `classpath:model/report/daily.xml` -> `report/daily`

### 5. 复杂 SQL 不等于必须回到 Java

很多动态查询、批量 SQL、导入导出、条件校验都可以直接在 model 中完成；只有跨查询增强、复杂业务编排时，才更适合交给 Java 或 adapter。

---

## 常见使用方式

### HTTP 方式

适合快速暴露接口：

- `{modelName}.query`
- `{modelName}.query!{queryName}`
- `{modelName}.execute`
- `{modelName}.execute!{executeName}`

### Java API 方式

适合在应用内部按服务方式调用：

- `queryList`
- `queryOne`
- `query`
- `execute`
- `batchExecute`

如果你在 Spring Boot 中使用，通常会通过 `ModelExecutor` 来完成这些调用。

- 更多详细用法请阅读 [dbfound java api](https://github.com/nfwork/dbfound/wiki/dbfound-java-api)

