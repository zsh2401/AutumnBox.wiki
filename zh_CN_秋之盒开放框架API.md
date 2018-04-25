# 主要命名空间说明

| 命名空间 | 简要说明 | 代表 |
| - | :-: | -: |
|`A.O` | 存放开放框架共用的东西| `Context`抽象类，`BuildInfo`静态信息类 |
|`A.O.Extension` | 秋之盒标准拓展相关的接口和抽象类 | `AutumnBoxExtension` |
| `A.O.Internal` | 整个A.O的管理层,普通模块无法对其进行操作 | `FrameworkManager`|
| `A.O.Open` | 提供给拓展的所有API都在此处 | `OpenApi.Log`,`OpenApi.Gui` |
| `A.O.Script` | 秋之盒脚本拓展相关的借口和管理类 | `ABEScript` |