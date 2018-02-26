# 未编辑完成
# 入门
1. 下载SDK
2. 新建项目,并引用SDK中的所有dll
3. 在项目中创建一个public类,并且继承自AutumnBox.OpenFramework.Extension.AutumnBoxExtension类 
4. 开始编写代码 
```C#
public class ExsampleExtension:AutumnBoxExtension
{
    public override string Name=>"示例模块";
    public override string Desc=>"说明:此模块将重启你的手机到Fastboot模式";
    //声明该模块可在以下几个设备状态时运行,如果不覆写,默认只能在开机状态下运行
    public override DeviceState=>DeviceState.Poweron | DeviceState.Recovery | DeviceState.Fastboot;
    //更多可覆写属性请查看AutumnBoxExtension源代码
   
    /*
      OnStartCommand()必须被强制要求覆写,当用户点击 运行此模块按钮时此方法将被调用
      所有操作必须在这个函数内完成,一旦函数结束将会被视为执行完成
    */
    public override void OnStartCommand(StartArgs args){
        /*调用这个方法将重启手机到Fastboot状态
          AutumnBox.Basic内还有大量的封装类和静态函数可供调用
          适当的组合将创造奇迹
        */
        Rebooter.Reboot(args.Device.Serial,RebootOptions.Fastboot)
    }
}
```
