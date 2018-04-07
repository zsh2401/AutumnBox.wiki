# 未编辑完成
# 目录
## <a href="#a0">0、前言</a>
## <a href="#a1">1、入门-Hello AutumnBox!</a> 
## <a href="#a2">2、基础-所有模块的父类AutumnBoxExtension</a> 
   <a href="#a2_1">2.1 重写属性,声明信息</a>   
   <a href="#a2_2">2.2 重写方法,完善逻辑</a>    
## <a href="#a3">3、基础-了解AutumnBox.OpenFramework</a>
   <a href="#a3_1">3.1 Context</a>    
   <a href="#a3_2">3.2 界面API</a>   
   <a href="#a3_3">3.3 日志API</a>   
   <a href="#a3_4">3.4 临时目录API</a>   
   <a href="#a3_5">3.5 兼容性API</a>   
## <a href="#a4">4、进阶-使用AutumnBox.Basic</a>   
   <a href="#a4_1">4.1 DeviceSerial</a>    
   <a href="#a4_2">4.2 DeviceState</a>    
   <a href="#a4_3">4.3 DeviceBasicInfo</a>    
   <a href="#a4_4">4.4 一切都需要指定设备</a>    
   <a href="#a4_5">4.5 命令对象</a>   
   <a href="#a4_6">4.6 调用静态方法</a>    
   <a href="#a4_7">4.7 调用封装类,执行ADB命令</a>   
   <a href="#a4_8">4.8 获取设备信息</a>   
   <a href="#a4_9">4.9 更多的探索</a>   
 ## <a href="#a5">5、完美的封装-使用FunctionFlow-功能流程
 <a href="#a5_1">5.1 功能流程的基本思路</a>   
 <a href="#a5_2">5.2 使用AutumnBox封装的标准功能流程</a>   
 <a href="#a5_3">5.3 编写自己的功能流程</a>   
## <a href="#a6">6、其它
***
# <a id="a0" name="a0" />0、前言
阅读本文档并开发AutumnBox拓展,你需要的前置知识(**门槛**)
* 熟练的C#开发能力(如果你是C#新手,也不要放弃,在探索中不断前进更能让你变得强大)
* 了解如何使用ADB([adb中文说明书](https://github.com/mzlogin/awesome-adb))

当你将本篇文档完全阅读并学习后,你将可以获得的**知识点**:
* 如何制作一个AutumnBox拓展
* 了解使用`AutumnBox.Basic`的门道

是的,本篇文章只能带你进行简单的入门,因为**最好的文档是代码注释以及代码**,在入门后你可以通过VS的对象浏览器来阅读sdk中所带dll的代码注释,也可以直接github阅读源代码,但**不要惊慌**,所有的代码注释都是**中文**的,而代码思路也很**简洁**,我相信你的能力!   
<br/>
另外,你可以加入**AutumnBox开发者交流群[153424015]**
***
# <a id="a1" name="a1" />1、入门-Hello AutumnBox!
1. [下载SDK](https://pan.baidu.com/s/1nf1xsYVppD7q26QLzyhx8A)
2. 新建项目(C#.net类库),并引用SDK中的所有dll
3. 在项目中创建一个public类,并且继承自AutumnBoxExtension类
4. 开始编写代码
```C#
public class ExampleExtension:AutumnBoxExtension
{
    public override string Name=>"示例模块";//模块名
    public override string Description=>"Hello AutumnBox";//模块说明
    //运行此模块所需的设备状态,以下代码的含义是即便没有连接设备,此模块也可运行
    public override DeviceState RequiredDeviceState=>DeviceState.None;
    /*
      OnStartCommand()是抽象方法,当用户点击 运行此模块按钮时此方法将被调用
      所有操作必须在这个函数内完成,一旦函数结束将会被视为执行完成
    */
    public override void OnStartCommand(StartArgs args){
        //调用GUI显示一个信息窗,标题为模块名,内容为Hello world!
        OpenApi.Gui.ShowMessageBox(this,Name,"Hello world!");
    }
}
```
5. 生成模块 当你点击生成后,将会在生成目录产生大量的文件,但当你只需要发布其中的主dll文件即可
6. 安装你刚编写的拓展,运行一下试试吧!
***
# <a id="a2" name="a2" />2、基础-所有模块的父类AutumnBoxExtension
现在的你,已经成功的在AutumnBox拓展内调用Api并显示了一句Hello world!   
但你一定想让你的拓展模块能做更多事情吧?   
那就让我们进入本章的学习吧!    
## <a id="a2_1" name="a2_1" />2.1 重写属性,声明信息
```C#
public override string Auth=>"zsh2401";//模块开发者
public override string Description=>"这里是说明";//模块说明
public override MailAddress ContactMail => new MailAddress("zsh2401@163.com");//模块开发者的联系邮箱
public override Version Version=>new Version("1.0.0.0");//模块版本
/*声明这个模块所需的设备状态
下面这行代码说明了当前模块可以在设备开机或设备处于Recovery模式时使用*/
public override DeviceState RequiredDeviceState=>DeviceState.Poweron | DeviceState.Recovery;
```
##  <a id="a2_2" name="a2_2" />2.2 重写方法,完善逻辑
当模块处于不同状态时,不同的函数将会被调用.
而开发者可以通过重写拓展模块的虚方法来进行一些自定义操作
接下来我们介绍一下拓展模块中的虚方法
```C#
/*
这个方法将在AutumnBox启动时时调用.
如果该函数返回false或抛出异常,那么模块管理器将会认为此模块不可用,而用户将看不到这个拓展模块
*/
bool InitAndCheck(InitArgs args);
``` 
```C#
/*
当用户点击运行此模块按钮时,将调用此函数,请在此函数内完成一切你要做的操作.
当此函数结束,AutumnBox将会认模块的为此次执行完成.
但如果你所做的事实际上并未完成,将可能导致模块甚至是AutumnBox主程序崩溃
*/
void OnStartCommand(StartArgs args);
```   
```C#
/*
当用户主动停止当前模块时调用,你必须在其中停止所有OnStartCommand()中进行的操作,
但如果你没有办法停止,请返回false
*/
bool OnStopCommand(StopArgs args);
``` 
```C#
/*
当OnStartCommand()执行完成时调用
*/  
void OnFinished();
```   
```C#
/*
当模块管理器销毁此模块时发生,通常是用户关闭AutumnBox时才会发生
你必须在这个方法内释放模块调用的所有资源
*/
void OnDestory(DestoryArgs args);
```
***
# <a id="a3" name="a3" />3、基础-了解AutumnBox.OpenFramework
到这里,你一定已经了解了AutumnBoxExtension的工作机制了   
接下来让我们了解AutumnBox.OpenFramework中的API用法
注意:
* 所有开放API都在AutumnBox.Openframework.Open中,请勿使用任何在其它命名空间中的方法与类!!
* AutumnBox.OpenFramework中不包含任何与ADB有关的封装方法与类
##  <a id="a3_1" name="a3_1" />3.1 Context
`AutumnBox.OpenFramework.Context`是上下文对象,在使用AutumnBox.Framework中的API时,Context是非常重要的,他的主要作用在于表明调用者身份!   
另外,**拓展模块的父类也是Context**,因此你在使用Api时,传this进去就行
##  <a id="a3_2" name="a3_2" />3.2 界面API
```C#
//显示一个信息窗,将会阻塞至用户点下确认按钮
OpenApi.Gui.ShowMessageBox(this,"标题","内容);
```
```C#
//显示一个选择窗口,将会阻塞至用户完成操作
OpenApi.Gui.ShowChoiceBox(this,"标题","内容","左按钮文字(默认取消)","右按钮文字(默认确定)");
```
```C#
/*显示一个加载窗口
参数是一个"有完成事件并且可由外部停止的"任何实例
当这个实例完成时,加载窗也会消失
*/
OpenApi.Gui.ShowLoadingWindow(this,ICompletable completable);
```
```C#
/*在GUI主线程运行一段代码*/
OpenApi.Gui.RunOnUIThread(this,()=>{new Window().ShowDialog()});
```
```C#
/*获取AutumnBox的主窗口对象*/
OpenApi.Gui.GetMainWindow(this);
```
```C#
/*获取AutumnBox.GUI中的资源,具体的key请自行阅读源代码*/
OpenApi.Gui.GetPublicResource(this,"msgKey");
```
```C#
/*获取AutumnBox.GUI的当前语言代码,如zh-CN*/
string code = OpenApi.Gui.CurrentLanguageCode;
```
##  <a id="a3_3" name="a3_3" />3.3 日志API
目前提供了两种方法:
- 使用拓展模块的保护方法`Log("Hello world");`
- 使用OpenApi
```C#
OpenApi.Log.Info(this,string message);
OpenApi.Log.Warn(this,string message,Exception e);
```
##  <a id="a3_4" name="a3_4" />3.4 临时目录API
在许多应用场景下,可能需要临时目录才存取临时文件
为了清洁与统一,建议开发者使用Space api来进行临时目录管理
```C#
/*由AutumnBox根据传入的上下文(Context)
*分配一个临时目录并返回其路径
*/
var path = Space.GetTempDir(context);
```   
```C#
/*清空上下文对应的临时目录*/
Space.CleanTempDir(context);
```
AutumnBox不会主动清理临时目录,因此请在必要时自行执行清理操作
例如:
```C#
public override void OnDestory(DestoryArgs args)
{
    Space.CleanTempDir(this);
}
```
##  <a id="a3_5" name="a3_5" />3.5 兼容性API
某一天,小红基于SDKV5开发了一个拓展模块.为了便捷,其中用到了SDKV5才有的新API,小红编译并发布了这个拓展模块
后来,小明使用着基于SDKV4版本的秋之盒下载了这个模块,他点击了运行,哦,不!这个模块报错了!日志显示模块抛出了MissingMethodException
毕竟SDKV4中并没有SDKV5的特性...   
怎么办呢?
在安卓中,我们可以通过以下方式解决
```Java
//如果当前运行时SDK版本为安卓4.4及以上
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT) {
//Do something
}  
```
但经过我的测试,C#中似乎无法使用这样的代码   
假设Fuck.Test()是SDKV5中加入的函数,开发者使用,编译并进行了发布
```C#
public void Fuck(){
   Console.WriteLine("Fuck");
   if(BuildInfo.SDK_VERSION >5)
    {
        Fuck.Test();
    }
}

```
但如果用户的秋之盒版本仅支持SDKV4,那么整个函数都无法运行   
因为.NET似乎会在执行前检测方法的字节码内是否有不存在的函数,如果有则抛出MissingMethodException,而不会像安卓中那样,如果不执行该行代码就不会抛出异常   
所以当上述代码被调用时,会直接抛出异常,也就是说,连```Console.WriteLine("Fuck");```也不会被执行,这将导致严重的兼容性问题
为此,我加入了新的API(此API仅在SDKV6有)
```C#
public override void OnStartCommand(StartArgs args){
    Log("Ok");
    if(Comp.SdkVersion >= 5)
    {
       Comp.RunMaybeMissingMethod(()=>
       {
           Test.Fuck();
       })
    }
    Log("Fuck");
}
```
当以上代码在SDKV5及以上版本中执行时,将会调用Test.Fuck()   
在SDKV5以下版本时也不会抛出异常,但不可能调用Test.Fuck()  
***
# <a id="a4" name="a4" />4、进阶-使用AutumnBox.Basic
_AutumnBox.Basic是对ADB工具箱进行的C#封装,实现方法请自行阅读源代码_   
想要进行基于ADB的高端操作,你需要使用AutumnBox.Baic中的封装类与函数
让我们开始学习使用AutumnBox.Basic吧
## <a id="a4_1" name="a4_1" />4.1 DeviceSerialNumber
`AutumnBox.Basic.Device.DeviceSerialNumber`是对设备序列号的面向对象封装
在ADB调试时,任何设备都有SerialNumber(SN),这个SN可以用来在执行ADB命令时指定具体设备   
在AutumnBox.Basic中的用途也是这个   
##  <a id="a4_2" name="a4_2" />4.2 DeviceState
`AutumnBox.Basic.Device.DeviceState`是一个描述设备状态的枚举
- DeviceState.Poweron代表设备开机状态   
- DeviceState.Recovery代表设备处于恢复模式
- 更多枚举请自行在VS内按F12跳转到定义

##  <a id="a4_3" name="a4_3" />4.3 DeviceBasicInfo
众所周知,adb devices命令将会输出已连接的设备

输出示例:   
```sh
List of devices attached
0xfeaac recovery
192.168.0.5:5555 device
```   
而AutumnBox.Basic中,会将每条已连接设备的信息解析为`DeviceBasicInfo`对象

| 属性       | 类型                    | 用途                      |   
|------------|------------------------|---------------------------|   
| Serial     |   `DeviceSerialNumber` | 设备序列号(也可能是IP之类的)|   
| State      |    `DeviceState`       | 设备当前状态               |   

* 你无需关心如何获取`DeviceBasicInfo`结构体对象

```C#
public override void OnStartCommand(StartArgs args)
{
    //你可以在args对象中获取目标设备的信息
    DeviceBasicInfo deviceInfo = args.Device;
}
```

##  <a id="a4_4" name="a4_4" />4.4 一切都要指定设备
须知: [adb中文说明书-为adb命令指定目标设备](https://github.com/mzlogin/awesome-adb#%E4%B8%BA%E5%91%BD%E4%BB%A4%E6%8C%87%E5%AE%9A%E7%9B%AE%E6%A0%87%E8%AE%BE%E5%A4%87)   
在AutumnBox.Basic设计之初就考虑到了多设备连接的需求,因此在做大部分操作时都需要指定具体的设备
```C#
//将指定设备重启到fastboot模式
Rebooter.Reboot(deviceSN,RebootOptions.Fastbot);
   
//获取设备Product信息
var buildGetter = new DeviceBuildPropGetter(deviceSN);
string product = buildGetter.GetProduct();
Console.WriteLine(product);//MI 6
```
##  <a id="a4_5" name="a4_5" />4.5 命令对象
`AutumnBox.Basic.Executer.Command`是对命令的封装   

用法示例:  
将`adb -s 0fx0fecc reboot`命令转化为Command对象   
```C#
var cmd = Command.MakeForAdb(deviceSerialNumber,"reboot");
```
更多用法,请自行在VS内按F12前往代码定义查看注释

##  <a id="a4_6" name="a4_6" />4.6 调用静态方法
```C#
//检测包名为com.miui.fm的应用是否已安装
//一切都要指定设备
PackageManager.IsInstall(deviceSN,"com.miui.fm");
```
##  <a id="a4_7" name="a4_7" />4.7 调用封装类,执行ADB命令
现在，我们要执行一条命令:`adb -s 某个设备的SN install xxx.apk`   
1. 构建一个Command对象
```C#
var command = Command.MakeForAdb(deviceSN,"install xxx.apk");
```
2. 构建一个命令执行器对象
```C#
var executer = new CommandExecuter();
```
3. 执行命令并获取完整输出以及返回值
```C#
var output = executer.Execute(command);
```
4. 打印返回值
```C#
Console.WriteLine(output.ToString());
/*
Install successful!
*/
```
##  <a id="a4_8" name="a4_8" />4.8 获取设备信息
我封装了一些对象用于获取设备信息，但是可能不够，到时就看你自己实现了   

示例： 获取安卓版本   
```C#
/*在安卓中，安卓版本等信息存储在/system/build.prop中   
  而你可以使用DeviceBuildPropGetter对象来进行获取*/
var getter = new BuildPropGetter(deviceSN);
Version version = getter.GetAndroidVersion();
Log(version.ToString());//8.0.0
```
##  <a id="a4_9" name="a4_9" />4.9 更多的探索
读到这里，你是否已经了解了AutumnBox.Basic的使用门道了呢？   
记住：
* 任何于设备相关的操作都需要指定设备
* AutumnBox.Basic中有大量基于ADB实现的类和方法可供调用
* 想要玩的更好，一定要去阅读AutumnBox.Basic的注释或源代码，相信我，不难！

***
# <a id="a5" name="a5" />5、完美的封装-使用FunctionFlow-功能流程
## <a id="a5_1" name="a5_1" />5.1 功能流程的基本思路</a>   
功能流程是我设计的一种抽象化的功能的流程
## <a id="a5_2" name="a5_2" />5.2 使用AutumnBox封装的标准功能流程</a>   
待编辑
## <a id="a5_3" name="a5_3" />5.3 编写自己的功能流程</a>   
待编辑
# <a id="a6" name="a6" />6、其它
待编辑
