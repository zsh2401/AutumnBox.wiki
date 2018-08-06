程序世界的一切开始,都是Hello world.   
以下是秋之盒拓展模块的Hello AutumnBox示例
```C#
//该特性定义了该拓展的名字
[ExtName("Hello world!")]
//秋之盒会保证拓展模块只会在连接设备处于指定状态时启动
//这个特性决定了该拓展只会在无设备连接时才可以被用户使用
[ExtRequiredDeviceSates(DeviceState.None)]
public class HelloExt : AutumnBoxExtension{
    /*当用户点击运行时,该方法将会被在新的线程调用
    请在这个函数内完成所有事情,当该函数结束,秋之盒会认为拓展模块已经运行完毕
    */
    public override int Main(){
         App.RunOnUIThread(()=>{
             App.ShowMessageBox("Hello","Hello AutumnBox");
         });
         //运行完毕,返回数字作为运行结果
         //0为无错误,1为有错误,以后将定义更多返回码
         //是不是想起了C语言?哈哈
         return 0;
    }
}
```