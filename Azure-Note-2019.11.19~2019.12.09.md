#### Redis
###### 缓存穿透
````
1、参数传入对象主键ID
2、根据key从缓存中获取对象
3、如果对象不为空，直接返回
4、如果对象为空，进行数据库查询
5、如果从数据库查询出的对象不为空，则放入缓存（设定过期时间）
想象一下这个情况，如果传入的参数为-1，会是怎么样？这个-1，就是一定不存在的对象。就会每次都去查询数据库，而每次查询都是空，每次又都不会进 
行缓存。假如有恶意攻击，就可以利用这个漏洞，对数据库造成压力，甚至压垮数据库。即便是采用UUID，也是很容易找到一个不存在的KEY，进行攻击。

解决方案：
1、采用缓存空值的方式，也就是【代码流程】中第5步，如果从数据库查询的对象为空，也放入缓存，只是设定的缓存过期时间较短，比如设置为60秒。  
这样可以防止攻击用户反复用同一个id暴力攻击  
2、接口层增加校验，如用户鉴权校验，id做基础校验，id<=0的直接拦截；
````

###### 缓存雪崩
````
缓存雪崩，是指在某一个时间段，缓存集中过期失效，而查询数据量巨大，引起数据库压力过大甚至down机。

产生雪崩的原因之一，比如马上就要到双十二零点，很快就会迎来一波抢购，这波商品时间比较集中的放入了缓存，假设缓存一个小时。那么到了凌晨一 
点钟的时候，这批商品的缓存就都过期了。而对这批商品的访问查询，都落到了数据库上，对于数据库而言，就会产生周期性的压力波峰。  
其实集中过期，倒不是非常致命，比较致命的缓存雪崩，是缓存服务器某个节点宕机或断网。因为自然形成的缓存雪崩，一定是在某个时间段集中创建缓 
存，那么那个时候数据库能顶住压力，这个时候，数据库也是可以顶住压力的。无非就是对数据库产生周期性的压力而已。而缓存服务节点的宕机，  
对数据库服务器造成的压力是不可预知的，很有可能瞬间就把数据库压垮。  
 缓存击穿指并发查同一条数据，缓存雪崩是不同数据都过期了，很多数据都查不到从而查数据库。  
  
解决方案：  
1、例如电商项目，一般是采取不同分类商品，缓存不同周期。在同一分类中的商品，加上一个随机因子（使过期时间随机）。这样能尽可能分散 
缓存过期时间，而且，热门类目的商品缓存时间长一些，冷门类目的商品缓存时间短一些，也能节省缓存服务的资源。  
2、缓存数据的过期时间设置随机，防止同一时间大量数据过期现象发生。  
3、如果缓存数据库是分布式部署，将热点数据均匀分布在不同搞得缓存数据库中。  
4、设置热点数据永远不过期。  
````

###### 缓存击穿
````
缓存击穿，是指一个key非常热点，在不停的扛着大并发，大并发集中对这一个点进行访问，当这个key在失效的瞬间，持续的大并发就穿破缓存，直接请 
 求数据库，就像在一个屏障上凿开了一个洞。  
其实，大多数情况下这种爆款很难对数据库服务器造成压垮性的压力。达到这个级别的公司没有几家的。所以，务实主义的小编，对主打商品都是早早的 
做好了准备，让缓存永不过期。即便某些商品自己发酵成了爆款，也是直接设为永不过期就好了。  
缓存击穿是指缓存中没有但数据库中有的数据（一般是缓存时间到期），这时由于并发用户特别多，同时读缓存没读到数据，又同时去数据库去取数据，引起数据库压力瞬间增大，造成过大压力。

解决方案：  
1、设置热点数据永远不过期。  
2、加互斥锁。
````
#### 锁
````
在多线程中，为了使数据保持一致性必须要对数据或是访问数据的函数加锁，在数据库中这是很常见的，但是在程序中由于大部分都是单线程的程序，所以没有加锁的必要，但是在多线程中，为了保持数据的同步，一定要加锁，好在Framework中已经为我们提供了三个加锁的机制，分别是Monitor类、Lock关键字和Mutex类。
````  
  
##### 为什么只能锁定引用不能锁定值类型
`他要的就是引用类型，如果你传一个值类型，会装箱，下次代码运行到这里，又会装箱，两次不是同一个对象，所以锁不住`  
  
##### lock和Monitor的区别
````
一、lock的底层本身是Monitor来实现的，所以Monitor可以实现lock的所有功能。  
二、Monitor有TryEnter的功能，可以防止出现死锁的问题，lock没有。
````  
  
###### Mutex
````
定义：
Mutex跨多个线程同步访问的类。只有一个线程能获得互斥锁定，访问受互斥保护的同步代码区域。
说明：
在Mutex类的构造函数中，可以指定互斥是否最初应由主调线程拥有，定义互斥的名称，获得互斥是否已存在的信息。
实例如下：
//引用命名空间
using System.Threading;

bool flag = false;
Mutex mutex = new Mutex(false, “MainForm”, out flag);
其中：
第一个参数：指定互斥是否最初应由主调线程拥有。
第二个参数：MainForm为互斥量的名字，操作系统中只有一个命名为MainForm的互斥量的mutex，如果一个线程得到这个MainForm的互斥锁，其他线程就无法得到这个互斥锁了，必须等待那个线程对这个进程释放。
第三个参数：定义为输出参数，接收一个表示互斥是否为新建的布尔值。如果返回的值是false，就表示互斥已经定义，互斥可以在另一个进程中定义，因为操作系统能够识别有名称的互斥，它由不同的进程共享。如果没有给互斥指定名称，互斥就是未命名的，不在不同的进程之间共享。
````  
##### Mutex和其他两者的区别
````
个人测试三个都是在限制线程之外的互斥，线程之内，都不限制，同一个线程如果被lock两次。是不会出现死锁的。所以Mutex本身可以实现lock和 
Monitor所有的操作。至少从功能上讲是这样的。  
但是Mutex是内核级别的，消耗较大的资源，不适合频繁的操作，会降低操作的效率。所以一般被调用部分的资源锁，常常用lock或者Monitor，可以提 
高效率。而线程和线程间的协调，可以用Mutex，因为相互互斥切换的机会会大大的降低，效率就不再那么的重要了。  
Mutex本身是可以系统级别的，所以是可以跨越进程的。比如我们要实现一个软件不能同时打开两次，那么Mutex是可以实现的，而lock和monitor是无 
法实现的
````
#### Static
````
用static声明的变量或函数，都是属于类的，而不属于类对象，所以最好不要在类的构造函数中为static变量初始化（不需要初始化的就不用顾忌了， 
因为c#默认会给static变量初化得，比如staitc整型变量，会初始化为0）。如果在类的构造函数中初始化static变量，那只有在你new过该类的对象 
后，static变量的初始化才起作用。  
static修饰符可用于类、字段、方法、属性、运算符、事件和构造函数，但不能用于索引器、析构函 数或类以外的类型
初始化：如果不显式初始化，那么将被隐式初始化为0。它始终驻留在全局数据区，直到程序运行结束。但其作用域为局部作用域，当定义它的函数或  
语句块结束时，其作用域随之结束。
````  

###### 执行顺序
````
类的静态变量
↓
类的静态构造函数
↓
类的普通变量
↓
基类的静态变量
↓
基类的静态构造函数
↓
基类的普通变量
↓
基类的构造函数
↓
类的构造函数

ps:静态字段初始值设定项在第一次使用该类的静态字段之前先被执行  
   静态构造方法会在<静态成员>第一被使用之前执行 一次 一次 一次  
  
````
````
　　1、静态构造函数既没有访问修饰符，也没有参数。因为是.NET调用的，所以像public和private等修饰符就没有意义了。 
　　 
　　2、是在创建第一个类实例或任何静态成员被引用时，.NET将自动调用静态构造函数来初始化类，也就是说我们无法直接调用静态构造函数，也就无法控制什么时候执行静态构造函数了。 

　　3、一个类只能有一个静态构造函数。 

　　4、无参数的构造函数可以与静态构造函数共存。尽管参数列表相同，但一个属于类，一个属于实例，所以不会冲突。 

　　5、最多只运行一次。 

　　6、静态构造函数不可以被继承。 

　　7、如果没有写静态构造函数，而类中包含带有初始值设定的静态成员，那么编译器会自动生成默认的静态构造函数。
````
###### 总结：若显示存在静态构造函数，在调用静态方法前要执行静态构造函数，而初始化静态字段要早于构造，则顺序为初始化静态字段->静态构造函数（若在静态构造函数内部重新对静态字段赋值，则会覆盖静态字段初始化时的值）->静态方法，若没有静态构造函数，则顺序为静态方法调用静态字段->初始化静态字段->执行静态方法(若方法内部没有引用静态字段则不会初始化静态字段，若只是引用了其中一个静态字段，则其他静态字段也会被初始化)；先引用的静态字段先分配内存后赋值，且省缺值为0，后分配内存的字段先赋值；入口（Main）在哪个类，哪个类先分配内存，后赋值、调用静态构造；
````
    class A
    {
        public static int X=B.Y+2;
        public static int Z =  2;
        static A()
        {
            X = B.Y + 1;
        }
        //public static void aa()
        //{
        //    Debug.WriteLine("X={0}, Y={1}", A.X, B.Y);
        //}

    }
    class B
    {
        public static int Y = 1;
        static B()
        {
        }
        //public static void bb()
        //{
        //    Debug.WriteLine("Y={0}, Z={1}", B.Y,A.Z );
        //}
        public static void bbc()
        {
            Debug.WriteLine("11111");
            Debug.WriteLine(A.X);
        }
    }
````
https://www.cnblogs.com/xinaixia/p/4554280.html  
https://www.cnblogs.com/arxive/p/5869627.html
https://www.cnblogs.com/xinaixia/p/5768148.html
https://www.iteye.com/blog/willzh-305583

#### JWT
###### JWT(json web token)基于开放标准（RFC 7519)，是一种无状态的分布式的身份验证方式，主要用于在网络应用环境间安全地传递声明。它是基于JSON的，所以它也像json一样可以在.Net、JAVA、JavaScript,、PHP等多种语言使用。
##### 为什么要使用JWT？
###### 传统的Web应用一般采用Cookies+Session来进行认证。但对于目前越来越多的App、小程序等应用来说，它们对应的服务端一般都是RestFul 类型的无状态的API，再采用这样的的认证方式就不是很方便了。而JWT这种无状态的分布式的身份验证方式恰好符合这样的需求。
###### StartUp配置：
````
 services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
               .AddJwtBearer(options =>
               {
                   options.TokenValidationParameters = new TokenValidationParameters
                   {
                       ValidateIssuer = true,
                       ValidateAudience = true,
                       ValidateLifetime = true,
                       ValidateIssuerSigningKey = true,
                       ValidAudience = "FestivalGifts",
                       ValidIssuer = "FestivalGifts",
                       IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("12138121381213812138")),
                       ClockSkew = TimeSpan.FromSeconds(30)
                   };
                   options.Events = new JwtBearerEvents
                   {
                       OnAuthenticationFailed = context =>
                       {
                           if (context.Exception.GetType() == typeof(SecurityTokenExpiredException))
                           {
                               context.Response.Headers.Add("act", "expired"); // 通知客户端是否为过期令牌
                           }
                           return Task.CompletedTask;
                       }
                   };
               });

app.UseAuthentication(); //在usingMVC()或route之前

````
###### 生成令牌类及方法
````
 public static class JwtHelper
    {
        public static string WriteToken(Dictionary<string, string> claimDict, DateTime exp)
        {
            var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("12138121381213812138"));
            var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
            var token = new JwtSecurityToken(
                issuer: "FestivalGifts",
                audience: "FestivalGifts",
                claims: claimDict.Select(x => new Claim(x.Key, x.Value)),
                expires: exp,
                signingCredentials: creds);
            var jwt = new JwtSecurityTokenHandler().WriteToken(token);
            return jwt;
        }
    }
````
###### 发放访问令牌
````
   [HttpGet]
        public void Test()
        {
            var dict = new Dictionary<string, string>();
            dict.Add("userKey", "晴天");
            var jwt = JwtHelper.WriteToken(dict, DateTime.Now.AddMinutes(3));
            HttpContext.Response.Cookies.Append("FGCookies", jwt, new CookieOptions
            {
                Expires = DateTime.Now.AddMinutes(10)
            });
        }
````
###### 验证令牌  [Authorize]
###### 从令牌中获取用户信息
````
 public void OnAuthorization(AuthorizationFilterContext context)
        {

            var fgCookies = context.HttpContext.Request.Headers["Authorization"];
            var userInfo = new JwtSecurityTokenHandler().ReadJwtToken(fgCookies.ToString().Replace("Bearer ",""));
}
````
###### 令牌刷新
https://www.cnblogs.com/CreateMyself/p/11273732.html
###### 优缺点
https://www.cnblogs.com/yuanrw/p/10089796.html
https://www.jianshu.com/p/af8360b83a9f