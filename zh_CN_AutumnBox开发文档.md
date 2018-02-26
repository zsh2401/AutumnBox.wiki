# 未编辑完成
# 超快速入门
1. 下载SDK
2. 新建项目,并引用SDK中的所有dll
3. 在项目中创建一个public类,并且继承自AutumnBox.OpenFramework.Extension.AutumnBoxExtension类 
4. 开始编写代码 
```C#
public class ExsampleExtension:AutumnBoxExtension
{
    public override string Name=>"示例模块";
    public override string Desc=>"说明:此模块将重启你的手机到Fastboot模式";
    /*
      OnStartCommand()必须被强制要求覆写,当用户点击 运行此模块按钮时此方法将被调用
      所有操作必须在这个函数内完成,一旦函数结束将会被视为执行完成
    */
    public override void OnStartCommand(StartArgs args){
        /*调用这个方法将重启手机到Fastboot状态
          AutumnBox.Basic内还有大量的封装类和静态函数可供调用
          适当的组合将创造奇迹
        */
        Rebooter.Reboot(args.Device.Serial,RebootOptions.Fastboot);
    }
}
```
# 生成模块
当你点击生成后,将会在生成目录产生大量的文件
但当你只需要将其中的核心dll文件即可
# 基础
现在的你,已经可以编写一个重启手机的拓展模块了!
但你一定想让你的拓展模块能做更多事情吧?
那就让我们进入本章的学习吧!
## 所有模块的父类AutumnBoxExtension
当你编写一个模块后,AutumnBox如何知道你这个模块时干啥的呢?
很简单,覆写AutumnBoxExtension的相关属性即可
### 定义模块的具体信息
```C#
public override string Auth=>"zsh2401";//模块开发者
public override string Description=>"这里是说明";//模块说明
public override MailAddress ContactMail => new MailAddress("zsh2401@163.com");//模块开发者的联系邮箱
public override Version Version=>new Version("1.0.0.0");//模块版本
//声明这个模块所需的设备状态
//下面这行代码说明了当前模块可以在设备开机或设备处于Recovery模式时使用
public override DeviceState RequiredDeviceState=>DeviceState.Poweron | DeviceState.Recovery;
```
### 拓展模块生命周期
当我设计拓展模块时,借鉴了android的一些开发思想,引入了类生命周期的概念
当模块处于不同状态时,不同的函数将会被调用.
而开发者可以通过覆写拓展模块的虚方法来进行一些自定义操作
接下来我们介绍一下拓展模块中的虚方法   
`bool InitAndCheck(InitArgs args)`   
&nbsp;&nbsp;这个方法将在模块初始化时调用,如果返回false或抛出异常,那么模块管理器将会认为此模块不可用,并且不会添加该模块到已加载模块列表,用户也就看不到这个拓展模块   
`void OnStartCommand(StartArgs args)`   
&nbsp;&nbsp;当用户点击运行此模块按钮时,将调用此函数,请在此函数内完成一切你要做的操作,当此函数结束,AutumnBox将会认模块的为此次执行完成,如果你所做的事实际上并未完成,将可能导致模块甚至是AutumnBox主程序崩溃   
`bool OnStopCommand()`  
&nbsp;&nbsp;当用户主动停止当前模块时调用,你必须在其中停止所有OnStartCommand()中进行的操作,但如果你没有办法停止,请返回false,GUI将告诉用户此模块无法停止   
`void OnFinish()`   
&nbsp;&nbsp;当OnStartCommand()执行完成时调用   
`void OnDestory()`   
&nbsp;&nbsp;当模块管理器销毁此模块时发生   
好了,到这里,你已经对AutumnBoxExtension类了如指掌了,
我们讲会开始进阶的学习!
## 进阶
### 使用AutumnBox.Basic中的静态函数


