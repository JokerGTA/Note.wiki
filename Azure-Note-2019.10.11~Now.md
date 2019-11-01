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
return 0k("子线程继续执行") ;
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
#### Expression And Or
````
 var predicate = PredicateExtensions.False<v_ProductAll>();
            var query = _repository.Where(u => 1 == 1);

            // 过滤价格区间
            if (input.RangeComb != null && input.RangeComb.Count() > 0)
            {
                foreach (var item in input.RangeComb)
                {
                    predicate = predicate.Or(p => ((item.MinFYUPrice == null) || p.FYUPrice >= item.MinFYUPrice)
                       && ((item.MaxFYUPrice == null) || p.FYUPrice < item.MaxFYUPrice)); 
                }
                query = query.Where(predicate);
            }
 public static class PredicateExtensions
    {
        /// <summary>
        /// 机关函数应用True时：单个AND有效，多个AND有效；单个OR无效，多个OR无效；混应时写在AND后的OR有效。即，设置为True时所有or语句应该放在and语句之后，否则无效
        /// </summary>
        public static Expression<Func<T, bool>> True<T>() { return f => true; }

        /// <summary>
        /// 机关函数应用False时：单个AND无效，多个AND无效；单个OR有效，多个OR有效；混应时写在OR后面的AND有效。 即，设置为False时所有or语句应该放在and语句之前，否则无效
        /// 设置为False，所有and条件都应该放在or之后，如where (type=1 or type=14) and status==0   
        /// </summary>
        public static Expression<Func<T, bool>> False<T>() { return f => false; }

        public static Expression<Func<T, bool>> Or<T>(this Expression<Func<T, bool>> expression1,
           Expression<Func<T, bool>> expression2)
        {
            var invokedExpression = Expression.Invoke(expression2, expression1.Parameters
                    .Cast<Expression>());  // 指定表达式所用参数

            return Expression.Lambda<Func<T, bool>>(Expression.Or(expression1.Body, invokedExpression),
            expression1.Parameters);
        }

        public static Expression<Func<T, bool>> And<T>(this Expression<Func<T, bool>> expression1,
              Expression<Func<T, bool>> expression2)
        {
            var invokedExpression = Expression.Invoke(expression2, expression1.Parameters
                 .Cast<Expression>());

            return Expression.Lambda<Func<T, bool>>(Expression.And(expression1.Body,
                   invokedExpression), expression1.Parameters);
        }
    }

原理就是拼装表达式目录树时，通过在where后面加True或False再拼装其他条件 以此控制生成的sql的查询逻辑
Where true or....and... 查询到所有，查询条件没起作用
where false or...and... and跟在or后面起作用
where false and...or... and不起作用
where true and ...or... or跟在and后面起作用
````
#### IEnumerable拼接属性
````
       /// <summary>
        /// 获取商品属性
        /// </summary>
        /// <param name="input"></param>
        /// <returns></returns>
        public static string GetProductAttribute(string input)
        {
            if (IsJson(input))
            {
                var Attribute = JsonConvert.DeserializeObject<List<JsonAttribute>>(input).ToDictionary(m => m.key, m => m.value);
                return string.Join('、', Attribute.Select(k => $"{k.Key}:{k.Value}"));
            }
            return input;
        }
````
#### Select() && SelectMany()
`
Select()  返回一个与源集合具有相同元素数目的集合。
`
`
SelectMany()官方解释为将序列的每个元素投影到 IEnumerable<TResult> 并将结果序列合并为一个序列
`
https://blog.csdn.net/xuchen_wang/article/details/91824945