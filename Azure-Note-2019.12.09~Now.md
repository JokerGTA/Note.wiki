#### 通过导航属性延迟联查
###### 声明：将导航属性设置为IQueryable类型，使其允许延迟加载
````
  /// <summary>
        /// 订单关联表
        /// </summary>
        [NotMapped]
        public virtual IQueryable<Coupon> ICoupons { get; set; }
        [NotMapped]
        public Func<int, IQueryable<Coupon>, bool> BackNumLamda
        {
            get
            {
                return (m, n) => m - (n == null ? 0 : n.Count(u => u.State == EnumCouponState.已领取.ToString())) > 0;
            }
        }

        [NotMapped]
        public Func<int, ICollection<Coupon>, int> aa
        {
            get
            {

                ParameterExpression p1 = Expression.Parameter(typeof(int), "x");
                ParameterExpression p2 = Expression.Parameter(typeof(ICollection<Coupon>), "y");
                Expression e2 = Expression.Subtract(p1, p2);
                LambdaExpression l2 = Expression.Lambda(e2, new ParameterExpression[] { p1, p2 });
                Delegate d2 = l2.Compile();
                Func<int, ICollection<Coupon>, int> f2 = (Func<int, ICollection<Coupon>, int>)d2;
                return f2;

                //Expression expRes = null;
            //var m_Parameter = Expression.Parameter(typeof(Service), "x");
            //MemberExpression member = Expression.PropertyOrField(m_Parameter, "ContractId");
            //expRes = Expression.Equal(member, Expression.Constant(contractId, typeof(int)));
            //Expression<Func<Service,int, bool>> l2 = Expression.Lambda<Func<Service,int, bool>>(expRes, new ParameterExpression[] { m_Parameter });
            }
        }
````
###### 调用
`  var query = _context.Services.Where(r => r.ContractId == contractId 
            && r.BackNumLamda(r.PackageQuantity,r.ICoupons));`

#### Redis模糊匹配Key
````
            var conn =  ConnectionMultiplexer.Connect("redis.dev.fairhr.com:6379,password=HelloWorld2004");
            
            var db = conn.GetDatabase(60);          
            //遍历集群内服务器
            foreach (var endPoint in conn.GetEndPoints())
            {
                //获取指定服务器
                var server = conn.GetServer(endPoint);
                //在指定服务器上使用 keys 或者 scan 命令来遍历key
                foreach (var key in server.Keys(60, $"FestivalGiftsdev_{nameof(Package)}{Package.Id}*"))//key前面有可能会添加实例名称，可用*查询全部keys
                {
                    //获取key对于的值
                    try {
                        var val = db.HashValues(key)[0].ToString(); //stringGet(key)异常是因为value格式有可能不是string需要使用对应类型方法取出value
                        Debug.Write($"key: {key}, value: {val}");
                       // var a = db.KeyExists("FestivalGiftsdev_Package1_1_6");
                        var isHasKey = db.KeyExists(key);
                        db.KeyDelete(key);
                       
                    }
                    catch (Exception ex)
                    {
                    }
                }
            }
````
https://www.cnblogs.com/stulzq/archive/2018/08/30/9559786.html


