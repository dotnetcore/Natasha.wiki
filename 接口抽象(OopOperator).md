### OopOperator
&ensp;&ensp;&ensp;&ensp;对接口和抽象类进行实现，简单残暴。

```c#
    public abstract class TestAbstract
    {
        public int Name;
        public int Age;
        public abstract int GetAge();
        public abstract string GetName();
    }
```

```C#
        OopOperator<TestAbstract> abstractBuilder = new OopOperator<TestAbstract>();
        abstractBuilder.ClassName("UTestClass");
        abstractBuilder["GetName"] = "return Name;";
        abstractBuilder["GetAge"] = "return Age;";
        abstractBuilder.Compile();
        var test = abstractBuilder.Create("UTestClass");
```  

对于接口，这里有[UT测试](https://github.com/dotnetcore/Natasha/blob/master/NatashaUT/DynamicInterfaceTest.cs)