继访问级别反解之后，便是特殊修饰符;  
例如static、abstract等，支持对类、方法元数据、字段元数据、手动枚举进行反解;  
使用方式如下：  

```C#
public abstract class A{
   public virtual string GetName(){}
   public readonly int Age;
}
```

```C#
ModifierReverser.GetModifier(typeof(A));                          //result:  abstract
ModifierReverser.GetModifier(typeof(A).GetField("Age"));          //result:  readonly 
ModifierReverser.GetModifier(typeof(A).GetMethod("GetName"));     //result:  virtual 
```