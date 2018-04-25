![](https://www.atmb.top/images/header.png)
# 目录
## <a href="#a0">0、前言</a>
## <a href="#a1">1、入门-Hello AutumnBox!</a> 
## <a href="#a2">2、基础-所有模块的父类AutumnBoxExtension</a> 
   <a href="#a2_1">2.1 重写属性,声明信息</a>   
   <a href="#a2_2">2.2 重写方法,完善逻辑</a>    
## <a href="#a3">3、更多的探索</a> 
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
# <a id="a3" name="a3" />3、更多的探索
什么?就没了?   
怎么可能!看看右边的Sidebar,还有一堆东西等着你呢!!!!