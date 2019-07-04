#### CloneOperator
&ensp;&ensp;&ensp;&ensp;您可以使用Natasha进行深度克隆.


```C#
var a = new A();
var b = CloneOperator.Clone(a);
```

```C#
Using Natasha.Clone;
var a = new A();
var b = a.Clone();
```

就这么简单。