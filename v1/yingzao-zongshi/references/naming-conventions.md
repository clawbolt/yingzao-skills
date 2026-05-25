# 命名约定模板

## 定名分原则

同一概念在代码库中只能有一个名称。以下为常见领域概念的标准命名参考。

## 通用模式

| 领域概念 | 推荐命名 | 反模式 |
|---------|---------|-------|
| 数据访问 | Repository | Manager, Handler |
| 业务逻辑 | Service | Business, Logic |
| 数据传输 | DTO / Request / Response | Data, Info |
| 事件 | EventHandler / Listener | Callback, Hook |
| 工厂 | Factory / Builder | Creator, Maker |
| 策略 | Strategy / Policy | Rule, Config |
| 值对象 | Value / VO | Model, Entity |
| 聚合根 | Aggregate | Root, Main |

## 缩写登记表

仅允许以下缩写无需登记：URL, HTTP, HTTPS, ID, API, DTO, DAO, CRUD, JSON, XML, HTML, CSS, SQL, ORM, SDK, CLI, CI, CD, PR, MR.
