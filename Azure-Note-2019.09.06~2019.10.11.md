#### 命令行部署.net core
````
cd d:
d:
cd D:\Repos\FestivalGifts\bin\Debug\netcoreapp2.1
dotnet FestivalGifts.dll --urls="http://*:44352" --ip="192.168.0.107" --port="44352" --weight=6
或者在地址栏输入cmd，或者shit+右键打开powershell
````
###### 注意congfig：不能根据配置调整环境（默认为production），需将connectionString等配置参数写进appsettings.json
###### 若发生除Home页外都报404的情况，则用dotnet run --project PointsMall.csproj --urls="https://*:44352"指令
###### 遇到的问题：未经处理的异常：System.Net.Sockets.SocketException: 以一种访问权限不允许的方式做了一个访问套接字的尝试
###### 原因&解决：端口冲突
###### 支持命令行参数：
````
Main:
 var config = new ConfigurationBuilder()
                .SetBasePath(Directory.GetCurrentDirectory())
                .AddCommandLine(args)
                .Build();
之后可在config中读取参数urls、ip、port（IConfiguration _configuration->_configuration["ip"]）
````
#### Consul
###### 1、下载：https://www.consul.io/download.html
###### 2、启动：cmd到exe所在目录下->consul agent -dev
###### 3、访问：localhost：8500（默认端口）
###### 4、nuget：安装consul
###### 5、服务注册到consul，配置各种参数及心跳检测：
````
 public static void RegistConsul(this IConfiguration _configuration)
        {
            #region 注册Consul
            var ip = _configuration["ip"] ?? "localhost"; // 服务部署Ip地址
            // 服务部署端口号
            int port = string.IsNullOrWhiteSpace(_configuration["port"]) ? 44351 : int.Parse(_configuration["port"]); 

            // 创建consul实例
            ConsulClient client = new ConsulClient(obj =>
            {
                obj.Address = new Uri("http://localhost:8500"); // consul启动地址
                obj.Datacenter = "dc1"; 
            });

            // 向Consul注册服务
            Task<WriteResult> result = client.Agent.ServiceRegister(new AgentServiceRegistration()
            {
                ID = "FestivalGifts_100", // 服务在consul中的编号，不能重复
                Name = "FestivalGifts", // 服务名称（分组，对调用者公开的名称）
                Address = ip, 
                Port = port,
                Tags = new string[] {_configuration["weight"] }, // 扩展参数
                Check = new AgentServiceCheck() {
                    DeregisterCriticalServiceAfter = TimeSpan.FromSeconds(5), // 服务停止多久后反注册
                    Interval = TimeSpan.FromSeconds(10), // 心跳检测间隔
                    HTTP = $"http://{ip}:{port}/api/bill/test", // 心跳检测api地址
                    Timeout = TimeSpan.FromSeconds(5) // 超时
                }
            }) ;
````
###### 6、startup启动consul注册
` Configuration.RegistConsul();`

#### 服务消费
````
[HttpGet("show")]
        public IActionResult Show()
        {
            using (ConsulClient consulClient = new ConsulClient(c => c.Address = new Uri("http://localhost:8500")))
            {
                Dictionary<string, AgentService> services = consulClient.Agent.Services().Result.Response;
                foreach (var item in services)
                {
                    _logger.Debug($"{item.Key},{item.Value.Address},{item.Value.ID},{item.Value.Service},{item.Value.Port},{string.Join(',', item.Value.Tags)}");
                }

                // 获取名为“FestivalGifts”的服务
                var agentServices = services.Where(s => s.Value.Service.Equals("FestivalGifts", StringComparison.CurrentCultureIgnoreCase)).Select(s => s.Value);

                // 1、通过TickCount对服务器个数取模，随机取出一个服务，避免轮询的负载均衡策略需要计数加锁问题
                // var agentService = agentServices.ElementAt(Environment.TickCount % agentServices.Count());
                // _logger.Debug($"{agentService.Address},{agentService.ID},{agentService.Service},{agentService.Port}");

                // 2、通过权重策略挑选服务
                var serviceWeight = agentServices.Select(s =>
                {
                    int weight = 1;
                    if (s.Tags != null && s.Tags.Length > 0 && int.TryParse(s.Tags[0], out weight)) // todo:A
                    {
                        // int i = -1;
                        // bool b = int.TryParse(null, out i);
                        // 执行完毕后，b等于false，i等于0，而不是等于-1，切记。

                        // int i = -1;
                        // bool b = int.TryParse("123", out i);
                        // 执行完毕后，b等于true，i等于123；
                        // 1、(int)是一种类型转换；当我们觟nt类型到long,float,double,decimal类型，可以使用隐式转换，但是当我们从 
                        // long类型到int类型就需要使用显式转换，否则会产生编译错误。

                        // 2、int.Parse()是一种类容转换；表示将数字内容的字符串转为int类型。  

                        // 如果字符串为空，则抛出ArgumentNullException异常；  
                        // 如果字符串内容不是数字，则抛出FormatException异常；  
                        // 如果字符串内容所表示数字超出int类型可表示的范围，则抛出OverflowException异常；

                        // 3、int.TryParse与 int.Parse 又较为类似，但它不会产生异常，转换成功返回 true，转换失败返回 false。  
                        // 最后一个参数为输出值，如果转换失败，输出值为 0，如果转换成功，输出值为转换后的int值
                    }
                    KeyValuePair<AgentService, int> keyValuePair = new KeyValuePair<AgentService, int>(s, weight);
                    return keyValuePair;
                });
                // select=>对比list.ForEach 参数为带有返回值的方法或委托
                List<AgentService> servicesList = new List<AgentService>();
                foreach (var item in serviceWeight)
                {
                    for (int i = 0; i < item.Value; i++)
                    {
                        servicesList.Add(item.Key);
                    }
                }
                int total = serviceWeight.Sum(s => s.Value);
                Random r = new Random();
                int index = r.Next(0, total);
                var agentService = servicesList[index];
                _logger.Debug($"{agentService.Address},{agentService.ID},{agentService.Service},{agentService.Port}");
                // 3、利用用户ip策略

            }

            return Ok();
        }
````
#### 服务调用
````
 [HttpGet("invoke")]
        public IActionResult Invoke()
        {
            string strDefault = $"http://FestivalGifts/api/bill/test"; // 准备调用的接口
            // consul的作用就是将“http://FestivalGifts/api/bill/test”替换为“http://192.168.0.107:44352api/bill/test”
            string urlTarget = ResolveUrlAsync(strDefault);
            using (HttpClient httpClient = new HttpClient())
            {
                // todo:建议名称快捷键
                HttpRequestMessage requestMessage = new HttpRequestMessage();
                requestMessage.Method = HttpMethod.Get;
                requestMessage.RequestUri = new Uri(urlTarget);
                var result = httpClient.SendAsync(requestMessage).Result;
                _logger.Debug(result.Content.ReadAsStringAsync().Result); // todo:B
            }

            return Ok();
        }

        private string ResolveUrlAsync(string strDefault)
        {
            Uri uri = new Uri(strDefault);
            string serviceName = uri.Host;
            string rootUrl = GetServiceAddress(serviceName);
            return uri.Scheme + "://" + rootUrl + uri.PathAndQuery;
        }

        private string GetServiceAddress(string serviceName)
        {
            using (ConsulClient consulClient = new ConsulClient(c => c.Address = new Uri($"http://localhost:8500")))
            {
                Dictionary<string, AgentService> services = consulClient.Agent.Services().Result.Response;
                var agentServices = services.Where(s => s.Value.Service.Equals(serviceName, StringComparison.CurrentCultureIgnoreCase)).Select(s => s.Value);
                var agentService = agentServices.ElementAt(Environment.TickCount % agentServices.Count());
                return $"{agentService.Address}:{agentService.Port}";
            }
        }
````
#### EF Core SaveChanges(bool acceptAllChangesOnSuccess)
````
true=>在保存到基础数据库之前发现对实体实例的任何更改
SaveChanges()->SaveChanges(bool acceptAllChangesOnSuccess)
````
#### Ocelot
````
1、Nuget引入Ocelot
2、设置Program.cs配置文件路径
   public static IWebHostBuilder CreateWebHostBuilder(string[] args) =>
            WebHost.CreateDefaultBuilder(args)
                .UseStartup<Startup>()
            .ConfigureAppConfiguration(cfg=> {
                cfg.AddJsonFile("configuration.json", optional: false, reloadOnChange: true);
            });
3、添加配置文件
  "ReRoutes": [
    {
      "DownstreamPathTemplate": "/api/{url}", //下游请求地址模板
      "DownstreamScheme": "http", //请求协议，目前应该是支持http和https
      "DownstreamHostAndPort": [
        {
          "Host": "localhost",
          "Port": 5726
        }
      ],
      "UpstreamPathTemplate": "/T5726/{URL}", //请求路径模板
      "UpstreamHttpMethod": [ //请求方法数组
        "Get",
        "Post"
      ]
    },
    {
      "DownstreamPathTemplate": "/api/{url}", //下游请求地址模板 //下游真实地址
      "DownstreamScheme": "http", //请求协议，目前应该是支持http和https
      "DownstreamHostAndPorts": [
        {
          "Host": "localhost",
          "Port": 5726
        }
      ],
      "UpstreamPathTemplate": "/T5726/{URL}", //请求路径模板 //上游调用地址
      "UpstreamHttpMethod": [ //请求方法数组
        "Get",
        "Post"
      ]
    }
  ]
    {
      "DownstreamPathTemplate": "/api/{url}", //下游请求地址模板
      "DownstreamScheme": "http", //请求协议，目前应该是支持http和https
      "UseServiceDiscovery": true,
      "ServiceName": "FestivalGifts", //服务名称，服务发现时必填
      "UpstreamPathTemplate": "/T5727/{url}", //请求路径模板
      "UpstreamHttpMethod": [ //请求方法数组
        "Get",
        "Post"
      ],
      "GlobalConfiguration": {
        "BaseUrl": "localhost:9527",
        "ServiceDiscoveryProvider": {
          "Host": "localhost",
          "Port": "8500"
        },
        "Type":"Consul" 
      }
    }
<a href="https://www.cnblogs.com/yotsuki/p/7928095.html">https://www.cnblogs.com/yotsuki/p/7928095.html</a>（设置始终复制）
4、设置StartUp配置
  public void ConfigureServices(IServiceCollection services)
        {
            //services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
            services.AddOcelot(Configuration).AddConsul();
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        [Obsolete]
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }
            else
            {
                app.UseHsts();
            }
            app.UseOcelot().Wait(); // 异步
            //app.UseHttpsRedirection();
            //app.UseMvc();
        }
5、启动
dotnet OcelotGetway.dll --urls="http://*:9527" --ip="192.168.0.107" --port="9527" 
6、调用 
http://localhost:9527/T5726/bill/test
调用失败原因（上下参数{Url}区分大小写）
7、添加服务发现
Nuget安装Ocelot.provider.consul
````
#### Host映射端口文件
位置：C:\Windows\System32\drivers\etc\HOSTS
Example: 180.76.76.76 www.baidu.com
1、设置Consul域名或端口
2、设置Consul调用策略
#### WCF与WebApi
SOAP  
SOAP(Simple Object Access Protocol)是微软所提出的用于创建在因特网上传输的结构化格式数据或消息的协议。SOAP是使用WCF和XML格式的主要   基础。Web Service构建用于提供有关服务数据信息的WSDL(Web Services Description Language)文件。WSDL文件用于客户端理解服务中可用的方 
法。  

REST  
REST(Representational State Transfer)并非是像SOAP那样的协议。它是用来构建Web Services的一种架构设计模式。Web API使用这种模式来构建Web服务。从根本上讲，Web API是一种给客户端暴露服务终结点的资源驱动型架构。Web API支持完整的REST风格，它使用GET, PUT, POST, DELETE与客户端进行通讯。  

交互性  
RESTful服务（例如Web API）的特点是简单、轻量级、支持HTTP请求，而且易于客户端获取。它不像SOAP那样，需要客户端理解WSDL来实现服务。WSDL使用额外的配置和要求附加逻辑，这样可能对于很多设备例如手机、智能电视、平板电脑等就不是那么的便利。正是因为WCF支持多种协议，所以它能够被众多使用不同协议（HTTP、TCP、MSMQ等）的客户端消费。  

配置管理  
相对于Web API，客户端需要使用更多的配置来获取WCF的服务。WCF使用了更多的配置项（例如终结点、行为等）来暴露服务。但是Web API有更多规范来为客户端定制服务。

速度  
由于RESTful服务使用HTTP协议和HTTP的请求/响应较SOAP轻巧，因此如果你打算为低流量设备或手机端构建服务，Web API会是最佳之选。相较于SOAP，HTTP的请求/响应可读性更高，因为SOAP包含了header、body等更为复杂的元素。

安全  
WCF提供了企业级别的高级别的安全等级，它使用了WS-I标准来提供安全服务。Web API使用了Web标准的安全措施，例如基本验证、token验证和更复杂的OAuth，Web API显得更加灵活。如果你需要验证外部服务例如谷歌、facebook等，那么使用SOAP。
https://www.cnblogs.com/herizai/p/7144384.html  
https://blog.csdn.net/maydayAsh/article/details/88306241  
https://www.cnblogs.com/bad-man/p/7746550.html  
#### MVC与WebApi
https://www.cnblogs.com/cjm123/p/8067109.html
#### OAuth2.0 -- 鉴权协议，给予token
#### OpenID jwt
#### IdentityServer4
是实现了OAuth2.0和OpenId规范的一套框架  
````
1、安装IdentityServer4
2、配置
  public void ConfigureServices(IServiceCollection services)
        {
            InMemoryConfiguration.Configuration = this.Configuration;
            services.AddIdentityServer()
                .AddDeveloperSigningCredential() // 临时证书 AddSigningCredential正式证书 
                .AddTestUsers(InMemoryConfiguration.GetUsers().ToList()) // 用户
                .AddInMemoryClients(InMemoryConfiguration.GetClient()) // 客户端
                .AddInMemoryApiResources(InMemoryConfiguration.GetApiResource()); // 接口
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }
            else
            {
                // The default HSTS value is 30 days. You may want to change this for production scenarios, see https://aka.ms/aspnetcore-hsts.
                app.UseHsts();
            }
            app.UseIdentityServer();
            //app.UseHttpsRedirection();
            //app.UseMvc();
        }

        public class InMemoryConfiguration
        {
            public static IConfiguration Configuration { get; set; }

            public static IEnumerable<ApiResource> GetApiResource()
            {
                return new[] {
                    new ApiResource("clientservice","CAS Client Service"),
                     new ApiResource("productservice","CAS Product Service"),
                      new ApiResource("agentservice","CAS Agent Service")
                };

            }

            public static IEnumerable<Client> GetClient()
            {
                return new[]
                {
                    new Client{
                        ClientId = "client.api.service",
                        ClientSecrets = new []{new Secret("clientsecret".Sha256()) },
                       AllowedGrantTypes = new[]{GrantType.ClientCredentials,GrantType.ResourceOwnerPassword} ,
                       AllowedScopes = new[]{"clientservice" }
                    },
                    new Client{
                        ClientId = "product.api.service",
                        ClientSecrets = new []{new Secret("productsecret".Sha256()) },
                       AllowedGrantTypes = new[]{GrantType.ClientCredentials,GrantType.ResourceOwnerPassword} ,
                       AllowedScopes = new[]{"clientservice" , "productservice" }
                    },
                     new Client{
                        ClientId = "agent.api.service",
                        ClientSecrets = new []{new Secret("agentsecret".Sha256()) },
                       AllowedGrantTypes = new[]{GrantType.ClientCredentials,GrantType.ResourceOwnerPassword} ,
                       AllowedScopes = new[]{"clientservice" , "productservice" , "agentservice" }
                    }
                };
            }

            public static IEnumerable<TestUser> GetUsers()
            {
                return new[]
                {
                    new TestUser
                    {
                        SubjectId="10001",
                        Username="470733450@qq.com",
                        Password = "470733450"
                    },
                    new TestUser
                    {
                        SubjectId="10002",
                        Username="470733450@qq.com",
                        Password = "470733450"
                    },
                      new TestUser
                    {
                        SubjectId="10003",
                        Username="470733450@qq.com",
                        Password = "470733450"
                    }
                };
            }
        }
3、localhost:12333/.well-known/openId-configuration
4、post: http://localhost:12333/connect/token
5、QuickstartUI
6、公钥解密验证正确性，请求认证服务校验有效性
7、memory or nosql
8、详细文档：https://www.cnblogs.com/edisonchou/p/identityserver4_foundation_and_quickstart_02.html  
https://www.cnblogs.com/stulzq/p/8726002.html
````