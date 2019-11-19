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
#### .NET Core分布式事件总线 CAP

**Published**=>  
Scheduled:发布者执行完publish，但是方法体还未执行完  
Success：发布者执行完方法体  
**Received**=>  
Scheduled:订阅者进入方法体，但为执行完  
Success：订阅者执行完方法体、未进入方法体（待确认）  
Fail：订阅者方法体内部出现异常，且超出重试次数  
**CallBack**=>  
Success:订阅者消费完事件后，自动在Published拆入一条发布者的回调topic记录，状态为Success  
Scheduled:订阅者消费完事件后，自动在Received拆入一条发布者的回调topic记录，状态为Scheduled  

 1),自动提交事务时，PublishAsync应放在最后面  
  
 2),PublishAsync<T>(string name,T object, string callBackName)中的callBackName是一个回调，当失败重试超过重试限制次数（默认50次：FailedRetryCount）时，  
    会触发此回调函数  
    回调函数委托签名：FailCallBack(DotNetCore.CAP.Models.MessageType messageType,string messageName,string messageContent)      
  
 3),框架无法做到100%确保消息只执行一次，所以在一些关键场景消息端在方法实现的过程中自己注意业务去重      
  
 4),一个订阅方法可以订阅多个Topic，但多个方法订阅了相同的topic+group时，只会有一个订阅方法消费到同一条消息      
  
 5),支持内存消息队列(2.5版本)，需要引入DotNetCore.CAP.InMemoryStorage，并UseInMemoryStorage，此模式用于开发环境下没有Kafka或者RabbitMQ时，可以使用内存队列来模拟      
  
 6),开启.AddDbContext<AppDbContext>()用于支持EF时，无需再配置UseSqlServer或者UseMySql      
  
 7),支持Cap版本隔离(2.4版本)，通过本地数据表的Version字段进行版本隔离      
  
 8),Cap会自动创建"Published", "Received"两个本地数据库表      
  
 9),如果多个微服务使用同一个数据库实例，可以通过指定Schema（SqlServer）或者TableNamePrefix（MySql）来隔离不同的微服务之间的本地消息 记录     
  
 10),StatusName为Failed会不断进行重试，直到达到重试上线      
  
 11),Successed的消息会在根据该消息的ExpiresAt时间进行清理（默认24小时），每1小时执行一次清理任务；Failed失败的信息会在15天后过期并进行清理      
  
 12),SqlServer2008版本的数据库需要在UseSqlServer()的配置方法中调用UseSqlServer2008()，因为Cap的UseDashboard在SqlServer2012+版本上使用了新的语法Format内置函数      
  
 13),Cap中Kafka订阅者是IConsumer<Null, string>，如果你要使用.NET Framework向Cap的订阅者推消息，需要注意是<Null,string>      
  
 14),回调函数，PublishAsync/Publish中的callbackName参数是一个回调，这是一个topic的值，你可以在服务端订阅这个topic用于处理客户端消费完信息后的回调，注意，如果callbackName不为空，那么这个客户端的订阅方法必须有返回值，返回值将传参回调回去，详细参考【回调函数】      
  
 15),Cap文档http://cap.dotnetcore.xyz/user-guide-cn/getting-started/      
  
 16),Cap GitHub https://github.com/dotnetcore/CAP      
  
 17),Cap作者博文https://www.cnblogs.com/savorboard/  
 
https://www.cnblogs.com/cmliu/p/11767343.html
#### img显示base64图片
`
 <img src="data:images/gif;base64,@Model.PictureUrls" id="Img" style="width:130px; height:130px">
`
#### 获取文件哈希值
````
private string GetHash(IFormFile file)
{
    var hash = SHA1.Create();
    var stream = file.OpenReadStream();
    byte[] hashByte = hash.ComputeHash(stream);
    stream.Close();
    return BitConverter.ToString(hashByte).Replace("-", "").ToLower();
}
````
