类名反解器，通过对类型的解析，将运行时类型解析成C#语言;    

采用递归模式完全解析各种嵌套类型，高度还原开发者代码。  

用法如下：  

```C#
  Type type = typeof(int);
  type.GetDevelopName();              //result: Int32
  ClassNameReverser.GetName(type);    //result: Int32

  typeof(Dictionary<List<string>,int>).GetDevelopName();        //result: Dictionary<List<String>,Int32>
  typeof(Dictionary<List<string>[],int[]>[]).GetDevelopName();  //result: Dictionary<List<String>[],Int32[]>[]
```