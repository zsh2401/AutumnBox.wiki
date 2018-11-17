# 什么是秋之盒拓展？
实现了[IClassExtension](https://github.com/zsh2401/AutumnBox/blob/master/AutumnBox.OpenFramework/Extension/IClassExtension.cs)的类，便会被视为秋之盒拓展，在秋之盒主程序启动时，将会被扫描并加载。并在用户调用时被运行`IClassExtension.Run()`方法。
# 什么是秋之盒标准拓展？
[AutumnBoxExtension抽象类](https://github.com/zsh2401/AutumnBox/tree/master/AutumnBox.OpenFramework/Extension)实现了IClassExtension，并且提供了大量的API供开发者调用。   
继承并实现[AutumnBoxExtension抽象类](https://github.com/zsh2401/AutumnBox/tree/master/AutumnBox.OpenFramework/Extension)是最快捷方便的开发秋之盒模块的方式。   
而这样开发出来的拓展模块类，被称为**秋之盒标准拓展**
