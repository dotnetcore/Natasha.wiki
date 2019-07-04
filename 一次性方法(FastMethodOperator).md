### FastMethodOperator


- ##### 简单构建

有时候你只想要一个动态方法，比如orm的映射，比如一个简单的类型映射，我推荐您使用FastMethodOperator操作类来构建您的代码。

```C#
//构建一个1+1=2的代码

var action = FastMethodOperator.New
                .MethodBody("return 1+1;")
                .Return<int>()
                .Complie<Func<int>>();

action(); //result: 2

```
这里您可以在根目录下看到日志：
![test](https://github.com/dotnetcore/Natasha/blob/master/Image/Core2.2Test1.png)  
是的，您根本不用关心它生成了什么，只要返回的委托你能用，就得了。

- ##### 复杂构建  

需要注意的是，如果复杂的逻辑，您需要指定Using，动态编译棘手点，Using.
```C#
//严格要求Using,是构建成功的基础

var action = FastMethodOperator.New
                .Using(typeof(StaticC))
                .Using<BrithConvert>()
                .Param<A>("instanceA")
                .Param<B>("instanceB")
                .MethodBody($@"
                       instanceA.Name = instanceB.Name+Guid.NewGuid();
                       instanceA.Sex = StaticC.Hanlder(instanceB.LisenceNo);
                       instanceA.Brith = new BrithConvert(instanceB.Age); 
                 ")
                .Return()
                .Complie<Action<A,B>>();

action(instanceA,instanceB);
```