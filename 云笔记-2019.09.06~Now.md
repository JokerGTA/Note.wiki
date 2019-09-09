#### 命令行部署.net core
````
cd d:
d:
cd D:\Repos\FestivalGifts\bin\Debug\netcoreapp2.1
dotnet FestivalGifts.dll --urls="http://*:44352" --ip="192.168.0.107" --port="44352"
````
###### 注意congfig：不能根据配置调整环境（默认为production），需将connectionString等配置参数写进appsettings.json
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
                Tags = new string[] { }, // 扩展参数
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

