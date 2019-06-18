声明反解器可以对元数据进行声明还原，看如下示例：  

```C#
public class TestB{
   public string Name;
   void SetName(){}
   protected static string GetName(int index,string value){}
}
```

```C#
var method1 = typeof(TestB).GetMethod("SetName");
DeclarationReverser.GetMethodDeclaration(method1);    //result： internal void SetName()

var method2 = typeof(TestB).GetMethod("GetName");
DeclarationReverser.GetMethodDeclaration(method2);    //result： protected static String GetName(Int32 index,String value)
```