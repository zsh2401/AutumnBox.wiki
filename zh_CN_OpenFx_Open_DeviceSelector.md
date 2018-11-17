设备选择器是一个[服务](https://github.com/zsh2401/AutumnBox/wiki/zh_CN_OpenFx_Service)，你首先需要[获取服务](https://github.com/zsh2401/AutumnBox/wiki/zh_CN_OpenFx_GetService)
```C#
IDeviceSelector devSelector = 
    (IDeviceSelector)serviceManager.GetServiceByName(ServicesNames.DEVICE_SELECTOR);
```
接下来便可以使用了
[查看接口注释](https://github.com/zsh2401/AutumnBox/blob/master/AutumnBox.OpenFramework/Open/IDeviceSelector.cs)