# 是的,你没听错,就是C#的脚本
此技术的实现基于[CSScript](https://github.com/oleg-shilo/cs-script)   
# HelloWorld
```C#
//Test.cs
using AutumnBox.OpenFramework.Open;
using AutumnBox.OpenFramework.Script;
public static void Main(ScriptArgs args)
{
    OpenApi.Gui.ShowMessageBox(args.Context,"Hello!","Hello world!");
}
```
# 编写"对应方法",完善脚本功能
注意: 所有对应方法都是可选编写的   
   

```C#
/*编写此方法,返回的值将会作为脚本名
 *不编写默认为文件名
 */
public static string __Name(){
    return "测试脚本"
}
```
```C#
/*编写此方法,返回的值将会作为脚本名
 *默认为文件名*/
public static string __Auth()
{
    return "zsh2401"
}
```
```C#
/*编写此方法,返回的值将会作为脚本版本
 *默认为1.0.0.0*/
public static string __Version()
{
    return "zsh2401"
}
```
```C#
//说明
public static string __Desc(){
    return "说明";
}
```
```C#
/*需要引用AutumnBox.Basic.Device
 *表明此脚本运行所需设备状态
 *如下表示此脚本需要开机或Fastboot时才可运行*/
public static DeviceState__ReqState(){
    return DeviceState.Poweron | DeviceState.Fastboot;
}
```
```C#
/*此方法将在脚本初始化时调用
* 抛出异常或返回false,此脚本将不会被加载
*/
public static bool InitAndCheck(){
   return true;
}
```
```C#
/*此方法将在脚本被用户要求停止时调用
* 也就是说,此方法只可能在Main方法后调用
* 如果你没有办法停止Main中的操作,请返回false
* 默认返回false
*/
public static bool OnStop(){
   return true;
}
```