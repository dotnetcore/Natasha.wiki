访问级别反解器可以对反射出的元数据进行解析，并得到“public、private、protect、internal、internal protected”访问级别，
支持对类、字段、方法、手动指定枚举的解析。  

使用方法如下：
```C#
   protected class A{
        public string Name;
        internal void Dosth(){}
   }
```
```C#
Type type = typeof(A);

var field = type.GetField("Name");
var method = type.GetMethod("Dosth");

AccessReverser.GetAccess(type);       //result: protected
AccessReverser.GetAccess(field);      //result: public
AccessReverser.GetAccess(method);     //result: internal
```