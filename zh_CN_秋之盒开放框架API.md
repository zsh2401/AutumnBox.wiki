# 未编辑完成
### 本文档依照SDKV7版本进行编写
# 目录
## <a href="#a1">1、主要命名空间说明</a>
## <a href="#a2">2、Context上下文</a>
## <a href="#a3">3、界面接口</a>
   <a href="#a3_1">3.1 选择窗口</a>   
   <a href="#a3_2">3.2 消息窗口</a>   
   <a href="#a3_3">3.3 加载窗口</a>   
   <a href="#a3_4">3.4 在界面线程运行代码</a>   
   <a href="#a3_5">3.5 获取秋之盒主界面窗口</a>   
   <a href="#a3_6">3.6 获取秋之盒公共资源</a>   
   <a href="#a3_7">3.7 获取主界面语言代码</a>   
   <a href="#a3_8">3.8 显示调试窗口</a>   
   <a href="#a3_9">3.9 重启秋之盒</a>   
   <a href="#a3_10">3.10 关闭APP</a>   
   <a href="#a3_11">3.11 刷新拓展模块列表</a>   
   <a href="#a3_12">3.12 判断当前程序是否以管理员模式运行</a>   
## <a href="#a4">4、调试</a>
## <a href="#a5">5、临时文件</a>
## <a href="#a6">6、内嵌资源提取器</a>
## <a href="#a7">7、拓展模块管理器</a>
## <a href="#a8">8、兼容性处理</a>
## <a href="#a9">9、封装的OS API</a>
## <a id="a1" name="a1"/>1、主要命名空间说明
| 命名空间 | 简要说明 | 代表 |
| - | :-: | -: |
|`A.O` | 存放开放框架共用的东西| `Context`抽象类，`BuildInfo`静态信息类 |
|`A.O.Extension` | 秋之盒标准拓展相关的接口和抽象类 | `AutumnBoxExtension` |
| `A.O.Internal` | 整个A.O的管理层,普通模块无法对其进行操作 | `FrameworkManager`|
| `A.O.Open` | 提供给拓展的所有API都在此处 | `OpenApi.Log`,`OpenApi.Gui` |
| `A.O.Script` | 秋之盒脚本拓展相关的借口和管理类 | `ABEScript` |

## <a id="a2" name="a2"/>2、Context上下文
开放框架的所有API都需要传入`Context`作为首个参数,这个参数的主要作用在于验证API调用者身份
不过,所有秋之盒标准拓展都继承自`Context`抽象类,也就是说,你可以传this进去   
示例:    
```C#
//获取秋之盒主窗口,调用者是本模块
OpenApi.Gui.GetMainWindow(this);
```
## <a id="a3" name="a3"/>3、界面接口
其实我更建议去阅读[IGuiApi接口定义](https://github.com/zsh2401/AutumnBox/blob/master/AutumnBox.OpenFramework/Open/IGuiApi.cs)
以下所有静态函数均位于`A.O.Open.OpenApi.Gui`下
以下用`O.G`代称`OpenApi.Gui`
### <a id="a3_1" name="a3_1"/>3.1 选择窗口
显示一个选择窗口
调用此API将堵塞至用户做出选择
```C#
var result = O.G.ShowChoiceBox(this,"标题","内容","左按钮文本(可选,默认取消)","右按钮文本(可选,默认确定)");
```
### <a id="a3_2" name="a3_2"/>3.2 消息窗口
这个很好理解吧?
调用此API将堵塞至用户关闭消息窗口
``` C#
O.G.ShowMessageBox(this,"标题","内容");
```
### <a id="a3_3" name="a3_3"/>3.3 加载窗口
住:此处的`ICompletable`参数请自行阅读`AutumnBox.Basic.FlowFramework`源代码
```C#
O.G.ShowLoadingBox(this,可完成的对象);
```
### <a id="a3_4" name="a3_4"/>3.4 在界面线程运行代码
拓展模块运行在非界面线程中,也就是说,在进行与界面相关操作时,会因线程不安全抛出异常,因此可以使用此API来实现在UI线程运行代码
```C#
O.G.RunOnUIThread(this,()=>{
    new Window().Show();
});
```
另外,你也可以使用标准拓展模块的保护方法,这样就无需传入Context   
(其内部仍然是调用上面的API,只不过会自动传入this作为Context)
```C#
RunOnUIThread(()=>{
    new Window().Show();
});
```
### <a id="a3_5" name="a3_5"/>3.5 获取秋之盒主界面窗口
```C#
var window = O.G.GetMainWindow(this);
```
### <a id="a3_6" name="a3_6"/>3.6 获取秋之盒公共资源
此处获取的"公共资源"也就是秋之盒的资源词典中的资源    
语言资源键值可查看[中文语言资源](https://github.com/zsh2401/AutumnBox/blob/master/AutumnBox.GUI/I18N/Langs/zh-CN.xaml)
```C#
var appName = (string)O.G.GetPublicResouce(this,"AppName");
//appName: 秋之盒
```
如果你不想进行丑陋的显示转换,也可以使用同名的泛型方法
```C#
var appName = O.G.GetPublicResource<string>(this,"AppName");
```
### <a id="a3_7" name="a3_7"/>3.7 获取主界面语言代码
```C#
var strCode = O.G.CurrentLanguageCode;
//中文环境下,strCode为zh-CN
//其它环境可自行搜索语言地区代码
```
### <a id="a3_8" name="a3_8"/>3.8 显示调试窗口
```C#
O.G.ShowDebugWindow(this);
```
### <a id="a3_9" name="a3_9"/>3.9 重启秋之盒
调用此函数,将会询问用户是否同意,如果用户不同意,则抛出`UserDeniedException`
```C#
O.G.RestartApp(this);
```
另外,你还可以尝试以管理员模式重启秋之盒
```C#
O.G.RestartAppAsAdmin(this);
```
### <a id="a3_10" name="a3_10"/>3.10 关闭APP
同样的,会询问用户,用户不同意就抛出异常
```C#
O.G.ShutdownApp(this);
```
### <a id="a3_11" name="a3_11"/>3.11 刷新拓展模块列表
此API效果不用我说了
```C#
O.G.RefreshExtensionList(this);
```
### <a id="a3_12" name="a3_12"/>3.12 判断当前程序是否以管理员模式运行
```C#
var bl = O.G.IsRunAsAdmin(this);
//bl 如果为true,则说明当前程序正在以管理员模式运行
```
## <a id="a4" name="a4"/>4、调试API
待编辑
## <a id="a5" name="a5"/>5、临时文件
待编辑
## <a id="a6" name="a6"/>6、内嵌资源提取器
待编辑
## <a id="a7" name="a7"/>7、拓展模块管理器
待编辑
## <a id="a8" name="a8"/>8、兼容性处理
待编辑
## <a id="a9" name="a9"/>9、封装的OS API
待编辑