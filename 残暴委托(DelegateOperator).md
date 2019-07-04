### DelegateOpeartor

&ensp;&ensp;&ensp;&ensp;残暴委托，顾名思义,十分残暴，有委托就能动态。
基于FakeMethodOpeartor,将委托信息反射出来，给Fake操作类调用。

- ##### 使用操作类
```C#
public delegate string GetterDelegate(int value);
```
```C#
 var delegateMethod = DelegateOperator<GetterDelegate>.Create("return value.ToString();",typeof(Sql)....);
```

就这么简单，这么残暴，如果有额外Using的话，就往第二个参数里填。


- ##### 使用字符串扩展
```C#
 var delegateMethod = "return value.ToString();".Create<GetterDelegate>(typeof(Sql)....);
```
如果有额外Using的话，就往Create参数里填，就这么简单，干就完了。