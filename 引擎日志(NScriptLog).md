### 日志介绍
&ensp;&ensp;&ensp;&ensp;Natasha会跟踪记录编译日志，共有3个种类：成功日志、错误日志、警告日志。  
&ensp;&ensp;&ensp;&ensp;由于核心编译引擎为Roslyn，因此语法检查、词法检查、语义检查等都支持，这样可以很好的为开发者提供错误提示，
Natasha为此增加日志模块(NScriptLog), 在编译流程中，捕获编译信息并持久化。  
  
### 开启日志：
```C#
NScriptLog.UseLog = true;    //(默认：true)
```

### 成功日志：  
![随机类名脚本日志](https://github.com/dotnetcore/Natasha/blob/master/Image/%E6%88%90%E5%8A%9F%E6%97%A5%E5%BF%971.png)
![指定类名脚本日志](https://github.com/dotnetcore/Natasha/blob/master/Image/%E6%88%90%E5%8A%9F%E6%97%A5%E5%BF%972.png)
  
### 失败日志：  
![失败日志](https://github.com/dotnetcore/Natasha/blob/master/Image/%E9%94%99%E8%AF%AF%E6%97%A5%E5%BF%97.png)  
  
### 警告日志：  
![警告日志](https://github.com/dotnetcore/Natasha/blob/master/Image/%E8%AD%A6%E5%91%8A%E6%97%A5%E5%BF%97.png)
