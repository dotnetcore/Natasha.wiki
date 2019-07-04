### SnapshotOperator
&ensp;&ensp;&ensp;&ensp; 在深度克隆的基础上，增加了实体快照的功能，目前对嵌套复杂的实体类还需要完善。简单的实体类快照是完全没有问题的。
实体快照先做深度克隆，然后在比对当前节点以及克隆节点的不同。
这个使用场景我就不多说了，在之后的ORM项目里，如果要做到根据改动的字段进行更新，那么这个功能真的很方便。
具体案例可参见[UT测试](https://github.com/dotnetcore/Natasha/blob/master/NatashaUT/DynamicSnapshotTest.cs)

```C#

Using Natasha.Snapshot;


var instanceA = new A();
instanceA.MakeSnapshot();
//do sth
var result = instanceA.Compare();
```