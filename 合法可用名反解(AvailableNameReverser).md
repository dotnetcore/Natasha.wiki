当程序集被持久化到文件中时，文件需要遵从操作系统的命名规则，显然list<>，int[]等均不是正确的命名。  
因此需要有一个机制对dll命名进行处理，使用示例如下：  
```c#

typeof(List<int>).GetAvailableName();                          //result:  List_Int32_
typeof(Dictionary<int,double>).GetAvailableName();             //result： Dictionary_Int32_Double_
typeof(Dictionary<int,double>[]).GetAvailableName();           //result： Dictionary_Int32_Double___
typeof(Dictionary<int[],TestB<string>>).GetAvailableName();    //result： Dictionary_Int32___TestB_String__

```