#### Ef Core Query To Dictionary
`var lstLogisticCompany = _boProvider._context.LogisticCompanyDics.ToDictionary(u => u.Company, j => j.Code);`
#### 字符串补零
` bill.Code = "FZD" + (++iKey).ToString().PadLeft(6, '0'); // 账单编号`
#### 获取随机数
````
 public static string GetNumRandom()
        {
            Random ro = new Random();
            int iResult;
            int iUp = 9999;
            int iDown = 1000;
            iResult = ro.Next(iDown, iUp);            
            return iResult.ToString().Trim();
        }
````
#### 价格分隔符
` resultPrice = string.Format("{0:N}", price);`
#### List To string
` customerIds = string.Join(',', customerInfos.Data.Select(u => u.Id));`
#### 导出账单明细.xlsx
````
 public byte[] ExportBillExcel()
        {
            byte[] result = new byte[] { };
            var logger = NLog.LogManager.GetCurrentClassLogger();
            try
            {
                // 消费数据
                var lstConsumeOrder = _boProvider._context.Orders.Where(u => u.Contract.Id == Bill.ContractId
                && u.State != EnumOrderState.已撤单.ToString() && u.State != EnumOrderState.未领取.ToString())
                .OrderBy(u => System.Web.HttpUtility.UrlEncode(u.PeopleName, e)).ToList();

                // 退费数据
                var lstBackService = _boProvider._context.Services.Where(r => r.ContractId == Bill.ContractId
                && (r.PackageQuantity - r.Orders.Count(u => u.State != EnumOrderState.已撤单.ToString() && u.State != EnumOrderState.未领取.ToString())) > 0).ToList();

                // 模板路径
                var tempPath = _boProvider._environment.WebRootPath + string.Format("/uploads/{0}/{1}", "template", "BillTemplate.xlsx");

                //读取excel模板文件
                FileInfo file = new FileInfo(tempPath);
                using (ExcelPackage pck = new ExcelPackage(file))
                {
                    //定义sheet值
                    ExcelWorksheet ws1 = pck.Workbook.Worksheets[1];
                    ExcelWorksheet ws2 = pck.Workbook.Worksheets[2];
                    ExcelWorksheet ws3 = pck.Workbook.Worksheets[3];

                    #region sheet--汇总表

                    ws1.Cells["A" + 1].LoadFromArrays(new List<string[]>() { new string[] { Bill.Contract.CustomerName + Bill.Name } });
                    ws1.Cells["A" + 3].LoadFromArrays(new List<string[]>() { new string[] { Bill.PurchaseQuantity.ToString(),Bill.ConsumeQuantity.ToString(),
                        Bill.RemainQuantity.ToString(),Bill.SumPrice.ToString(),Bill.ConsumePrice.ToString(),"-"+Bill.RefundPrice.ToString(),Bill.CreateTime.ToString("yyyy-MM-dd") } });

                    #endregion

                    #region sheet--消费明细

                    ws2.Cells["A" + 1].LoadFromArrays(new List<string[]>() { new string[] { Bill.Contract.CustomerName + " 账单消费明细" } });
                    ws2.Row(2).Height = 28;
                    int i = 1, j = 3;
                    foreach (var item in lstConsumeOrder)
                    {
                        //ws2.Cells[j, 2, j, 7].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));                 
                        ws2.Row(j).Height = 28;
                        ws2.Cells["A" + j].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                        ws2.Cells["B" + j].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                        ws2.Cells["C" + j].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                        ws2.Cells["D" + j].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                        ws2.Cells["E" + j].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                        ws2.Cells["F" + j].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));

                        ws2.Cells["A" + j].LoadFromArrays(new List<string[]>() { new string[] {i.ToString(),item.PeopleName,item.PeopleIdNum,item.Service.PackageName,
                            Convert.ToDateTime(item.ChooseTime).ToString("yyyy-MM-dd"),item.Service.DiscountPrice.ToString()}});
                        i++;
                        j++;
                    }
                    ws2.Row(j).Height = 28;
                    ws2.Cells[j, 1, j, 5].Merge = true;
                    ws2.Cells[j, 1].Style.Font.Bold = true;
                    ws2.Cells[j, 1, j, 5].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                    ws2.Cells[j, 6].Style.Font.Bold = true;
                    ws2.Cells[j, 6].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                    ws2.Cells["A" + j].LoadFromArrays(new List<string[]>() { new string[] { "合计" } });
                    ws2.Cells["F" + j].LoadFromArrays(new List<string[]>() { new string[] { Bill.ConsumePrice.ToString() } });

                    #endregion

                    #region sheet--退费明细

                    ws3.Cells["A" + 1].LoadFromArrays(new List<string[]>() { new string[] { Bill.Contract.CustomerName + " 账单退费明细" } });
                    ws3.Row(2).Height = 28;
                    int s = 1, d = 3;
                    foreach (var item in lstBackService)
                    {
                        ws3.Row(d).Height = 28;
                        ws3.Cells["A" + d].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                        ws3.Cells["B" + d].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                        ws3.Cells["C" + d].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                        ws3.Cells["D" + d].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                        ws3.Cells["E" + d].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));

                        ws3.Cells["A" + d].LoadFromArrays(new List<string[]>() { new string[] {s.ToString(),item.PackageName,item.DiscountPrice.ToString(),
                            item.BackNum.ToString(),(item.DiscountPrice* item.BackNum).ToString() }});
                        s++;
                        d++;
                    }
                    ws3.Row(d).Height = 28;
                    ws3.Cells[d, 1, d, 3].Merge = true;
                    ws3.Cells[d, 1].Style.Font.Bold = true;
                    ws3.Cells[d, 1, d, 3].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                    ws3.Cells[d, 4].Style.Font.Bold = true;
                    ws3.Cells[d, 4].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                    ws3.Cells[d, 5].Style.Font.Bold = true;
                    ws3.Cells[d, 5].Style.Border.BorderAround(ExcelBorderStyle.Thin, Color.FromArgb(0, 0, 0));
                    ws3.Cells["A" + d].LoadFromArrays(new List<string[]>() { new string[] { "合计" } });
                    ws3.Cells["D" + d].LoadFromArrays(new List<string[]>() { new string[] { Bill.RemainQuantity.ToString() } });
                    ws3.Cells["E" + d].LoadFromArrays(new List<string[]>() { new string[] { "-" + Bill.RefundPrice.ToString() } });

                    #endregion

                    result = pck.GetAsByteArray();
                }
            }
            catch (Exception ex)
            {
                logger.Debug($"******导出Excel异常******：{ex.Message.ToString()}");
            }
            return result;
        }
 var result = BillBo.ExportBillExcel();
 return File(result, "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", $"{BillBo.Bill.Contract.CustomerName}-{BillBo.Bill.Name}.xlsx");
````
#### 循环读取Excel数据
````
  ws.Cells["A" + j].Value="FFFFFF";
  for (int i = 3; i <= rowCount; i++)
                {
                    if (ws.Cells[i, 2].Value == null && ws.Cells[i, 3].Value == null) continue;
                    var dto = new AddOrderDto
                    {
                        PeopleName = ws.Cells[i, 2].GetValue<string>(), //姓名
                        PeopleIdType = ws.Cells[i, 3].GetValue<string>(),//证件类型
                        PeopleIdNum = ws.Cells[i, 4].GetValue<string>(),//证件号
                        PeopleSex = ws.Cells[i, 5].GetValue<string>(),//性别
                        Telephone = ws.Cells[i, 6].GetValue<string>()//手机号码
                    };
                    resultList.Add(dto);
                }
````
#### 下载文件
````
 MemoryStream m = new MemoryStream(pck.GetAsByteArray());
                string desktopPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
                FileStream fs = new FileStream($"{desktopPath}\\{fileName}Replace{RandomHelper.GetNumRandom()}.xlsx", FileMode.OpenOrCreate);
                m.WriteTo(fs);
                m.Close();
                fs.Close();
````
#### 枚举转下拉框
````
 public static IReadOnlyList<dynamic> EnumDropDownList(Type t)
        {
            List<dynamic> list = new List<dynamic>();
            //list.Add(new { id = "", text = "--请选择--" });
            foreach (var item in Enum.GetValues(t))
            {
                var model = new
                {
                    id = Convert.ToString(Enum.Parse(t, item.ToString())),
                    text = item.ToString()
                };
                list.Add(model);
            }
            return list;
        }
````
#### 汉字排序
````
order by convert(name using gbk) asc;  // sql 写法
Encoding.RegisterProvider(CodePagesEncodingProvider.Instance);// 需要注册实例
Encoding e = Encoding.GetEncoding("GB2312");
query = query.OrderBy(u => System.Web.HttpUtility.UrlEncode(u.PeopleName, e));
````
#### Mysql 字段类型转换
````
MySQL 的CAST()和CONVERT()函数可用来获取一个类型的值，并产生另一个类型的值。两者具体的语法如下：

CAST(value as type);
CONVERT(value, type);
就是CAST(xxx AS 类型), CONVERT(xxx,类型)。

可以转换的类型是有限制的。这个类型可以是以下值其中的一个：

二进制，同带binary前缀的效果 :BINARY[(N)]
字符型，可带参数 : CHAR[(N)]
日期 : DATE
时间: TIME
日期时间型 : DATETIME
浮点数 : DECIMAL
整数 : SIGNED
无符号整数 : UNSIGNED
假如给定了随意长度N，则 BINARY[N] 使cast使用该参数的不多于   N   个字节。同样的，CHAR[N]会使cast使用该参数的不多于N   个字符。

CAST()   and   CONVERT(...   USING   ...)   是标准SQL语法。CONVERT()的非USING   格式是ofis   ODBC语法。
带有USING的CONVERT()   被用来在不同的字符集之间转化数据。在MySQL中,   自动译码名和相应的字符集名称相同。例如。   这个语句将服务器的默认字符集中的字符串   'abc'转化为utf8字符集中相应的字符串：
SELECT   CONVERT('abc'   USING   utf8);
````
https://www.cnblogs.com/wxb-km/p/4977287.html
#### Mysql 中的bit类型
https://blog.csdn.net/ldb987/article/details/83312825 
#### Mysql 从一张表复制数据到另一张表
INSERT INTO book_copy SELECT * FROM book (全部复制);
MySQL将一张表的某些列数据，复制到另外一张表，并且修改某些内容。方法同上， 只是查询的时候使用REPLACE(str,from_str,to_str) 函数:
INSERT INTO t_topic_content(content,topicId)  SELECT REPLACE(content, 'aa', 'bb'),id FROM t_topic