### FakeMethodOperator

- ##### 一个正常的方法包装
&ensp;&ensp;&ensp;&ensp;有现成的方法，我们可不可以拿过来用呢？必然可以。

```C#
 //一个简单的例子
 var action = FakeMethodOperator.New
                .UseMethod<TestB>("TestMethod")
                .MethodContent($@"Console.WriteLine(""Hello World!"");")
                .Complie<Action>();  

//The class script : 
//           using System;public class Nc9750057286945a7b0f66a57d3412a5e{
//           public void TestMethod(){Console.WriteLine("Hello World!");}}

//The method Script:
//           public void TestMethod(){Console.WriteLine("Hello World!");}
```  
在[UT测试](https://github.com/dotnetcore/Natasha/blob/master/NatashaUT/DynamicMethodTest.cs#L52-L107)里，您可以看到一些用法。

- ##### 一个静态的委托随便用   

```C#
 //一个简单的例子
 var action = FakeMethodOperator.New
                .UseMethod<TestB>("TestMethod")
                .StaticMethodContent($@"Console.WriteLine(""Hello World!"");")
                .Complie<Action>();  

//The class script : 
//           using System;public static class N725cad8401e44280a647120d12efe942
//           {public static void TestMethod(){Console.WriteLine("Hello World!");}}

//The method Script:
//           public static void TestMethod(){Console.WriteLine("Hello World!");}
```  
当它变成静态类的时候，你就可以毫无估计的拿出来用了。