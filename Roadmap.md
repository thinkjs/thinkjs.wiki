

## 2.3

* 重构模型，并从 ThinkJS 里剥离出来，作为 Adapter 来注册
* 将自动编译、自动更新功能剥离，作为插件存在
* 提供一种将 express 和 koa 中间件转为 ThinkJS 中间件的方案
* 不再支持 ES5 模式。
* 默认创建的项目为 mode=normal 模式，建议使用多级控制器
