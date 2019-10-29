#### 去除Json Key 引号
````
//string pattern = "\"(\\w+)\"(\\s*:\\s*)";
//string replacement = "$1$2";
//System.Text.RegularExpressions.Regex rgx = new System.Text.RegularExpressions.Regex(pattern);
//jsonCategory = rgx.Replace(jsonCategory, replacement);
````
#### 延迟任务，后台线程
https://www.cnblogs.com/51net/archive/2012/02/26/2390455.html
````
/// <sunmary>
///线程挂起测试
/// </ sunmary>
, /// <returns></ returns>
[HttpGet ("TaskCall") ]
public async Task<IActionResult> TaskCallTest ()
var logger = LogManager . GetCur rentClassLogger() ;
logger. Info($"线程挂起测试开始_”+ DateTime . Now . ToLongTimeString()) ;
Thread workThread = new Thread (new Threadstart (TaskCal1)) ;
workThread. IsBackground = true ;
workThread. Start () ;
logger . Info($"主线程返回数据”+ DateTime . Now . ToLongTimeString()) ;
return 0k("我走一步先!") ;
/// <sumnary>
///线程方法
/// </ sunnary>
/// <returns></ returns>
[NonAction]
private static void TaskCall ()
var logger = LogManager . GetCur rentClassLogger() ;
logger . Info($"进入线程等待”+ DateTime . Now . ToLongTimeString()) ;
Thread.sleep (10000) ;
logger . Info($"线程等待结束，执行业务操作”+ DateTime . Now . ToLongTimeString()) ;

````
#### JsonConvert映射及校验特性
````
[JsonProperty("commodityCode")] // 映射字段名称
[JsonRequired] //=> 要求存在此成员且有个不为Null的值
[Display(Name = "商品编号")]
[Required(ErrorMessage = "{0}不能为空")]
public string FYOCode { get; set; }
````

#### InverseProperty特性

````
当两个实体之间不止一种关系的时候，可以使用InverseProperty,反转属性
````
https://blog.csdn.net/li123128/article/details/89151731
#### 递归类目
````
  public CategoryJsonModel GetChildrenNode(CategoryJsonModel input, string parentCode)
        {
            if (input.Children != null)
            {
                var data = input.Children.Where(m => m.Code == parentCode).FirstOrDefault();
                if (data == null)
                {
                    foreach (var item in input.Children)
                    {
                        if (GetChildrenNode(item, parentCode) != null)
                            return GetChildrenNode(item, parentCode);
                    }
                    return null;
                }
                else
                {
                    return data;
                }
            }
            else
            {
                return null;
            }
        }
````
#### 队列遍历类目
````
       public CategoryJsonModel GetParentNode(CategoryJsonModel input, string parentCode)
        {
            Queue<CategoryJsonModel> queueParentCode = new Queue<CategoryJsonModel>();
            CategoryJsonModel data = new CategoryJsonModel();
            queueParentCode.Enqueue(input);
            while (queueParentCode.Count > 0)
            {
                var cache = queueParentCode.Dequeue();
                data = cache.Children.Where(m => m.Code == parentCode).FirstOrDefault();
                if (data == null && cache.Children.Count > 0)
                {
                    foreach (var i in cache.Children)
                    {
                        queueParentCode.Enqueue(i);
                    }
                }
                else
                {
                    return data;
                }
            }
            return data;            
        }
````
#### 设置razor自动编译
````
  services.AddMvc().AddJsonOptions(option=> {
                option.SerializerSettings.DateFormatString = "yyyy-MM-dd";
            }).SetCompatibilityVersion(CompatibilityVersion.Version_2_1).AddRazorOptions(option=>option.AllowRecompilingViewsOnFileChange=true);
````

#### 枚举器
````
数组可以按需提供一个叫做枚举器（enumerator）的对象，枚举器可以依次返回请求的数组中的元素，枚举器知道项的次序并且跟踪它在序列中的位置。依次返回请求的当前项。
对于有枚举器的类型而言，必须有一个方法来获取它这个类型。获取一个对象枚举器的方法是调用对象的GetEnumrator方法，实现GetEnumrator方法的类型叫做可枚举类型。那么数组就是可枚举类型。
var enumerator = customerNames.Select(m => m.Key).GetEnumerator();
while (enumerator.MoveNext()) // .MoveNext是把枚举器位置前进到集合中下一项的方法 如果返回的位置是有效的，方法返回true否则为false。枚举器的原始位置在序列中的第一项之前，因此MoveNext必须在第一次使用Current之前调用。
{
   Console.Write(enumerator.Current); // .Current是返回序列中当前位置项的属性。
}
enumerator.Reset(); //.Reset是把位置重置为原始状态的方法
````
https://www.cnblogs.com/cxq0017/p/5844096.html