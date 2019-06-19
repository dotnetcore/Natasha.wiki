### 编译基类(IComplier)

编译基类直接与编译引擎相链接，是核心编译引擎的包装，用户只关系编译方式以及编译结果即可。  

UseFileComplie方法可以指定编译类型，即内存流或文件流，其区别在于，文件流可以让编译结果持久化进dll,并永久加载，可供运行时复用。

从资源角度来看：  

内存流： <img src="https://github.com/dotnetcore/Natasha/blob/master/Image/memory.png" height="300" width="250" alt="程序集内存流编译"/>
文件流： <img src="https://github.com/dotnetcore/Natasha/blob/master/Image/file.png" height="300" width="250" alt="程序集文件编译"/>  
  


用户可以使用GetAssemblyByScript直接获取脚本编译后的程序集，并加以使用。  

我希望当您构建一个属于自己的Builder时，涉及到自定义编译的，您可以自定义个编译类并继承它，再添加到您的Builder中。