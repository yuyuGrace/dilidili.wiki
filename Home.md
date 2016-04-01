hi~!
http://www.cnblogs.com/kingcat/archive/2011/12/23/2299823.html
@@TranCount
ROLLBACK TRAN
sql 中的三大范式http://www.cnblogs.com/haofaner/archive/2011/12/20/2294461.html
和笛卡尔乘积http://www.360doc.com/content/14/1229/21/7635_436727229.shtml
SQL 使用 Join 好还是多次 Select 好，还有不用join，三者效率比较（算法详细）
创建window service——http://www.cnblogs.com/xiaopin/archive/2011/11/09/2242180.html

lock（http://www.cnblogs.com/apsnet/archive/2012/07/08/2581475.html）和using (TransactionScope transcation = new TransactionScope(TransactionScopeOption.Required, new TransactionOptions() { IsolationLevel = System.Transactions.IsolationLevel.ReadCommitted }))
                    {transcation.Complete();
                    }的区别


设计模式：http://www.cnblogs.com/BoyXiao/archive/2010/05/07/1729376.html?login=1
网站缓存分类:
http://dcross.iteye.com/blog/721468
客户端缓存：浏览器缓存、网关或代理服务器缓存,服务器端缓存：页面缓存、数据缓存、数据库缓存



Git——http://blog.jobbole.com/25775/     http://www.oschina.net/news/12542/git-and-svn    
SqlTransaction.Rollback();——http://www.cnblogs.com/tylerdonet/archive/2013/04/06/3002920.html
sqlbulkcopy——http://www.cnblogs.com/zfanlong1314/archive/2013/02/05/2892998.html
C#中的Timer类http://www.cnblogs.com/goody9807/archive/2011/11/28/2266374.html
Asp.net集成Windows域账户登陆（AD登录）http://www.cnblogs.com/tengs2000/articles/1370345.html

HTML5 FileReader——http://blog.csdn.net/yaoyuan_difang/article/details/38582697

https://developer.mozilla.org/zh-CN/docs/Web/API/FileReader

session和cookie的区别：session总是有过期时间（默认20分钟），
而cookie：
如果不设置过期时间，则表示这个cookie生命周期为浏览器会话期间，只要关闭浏览器窗口，cookie就消失了。
这种生命期为浏览会话期的cookie被称为会话cookie。会话cookie一般不保存在硬盘上而是保存在内存里。
如果设置了过期时间，浏览器就会把cookie保存到硬盘上，关闭后再次打开浏览器，这些cookie依然有效直到超过设定的过期时间。存储在硬盘上的cookie可以在不同的浏览器进程间共享，比如两个IE窗口。而对于保存在内存的cookie，不同的浏览器有不同的处理方式。
cookie.setmaxage设置为0时，会马上在浏览器上删除指定的cookie
cookie.setmaxage设置为-1时，代表关闭当前浏览器即失效。

数据库第一范式，第二范式……———http://www.zhihu.com/question/24696366，
第一范式：列只占一行，即不能有某些属性有子属性；
第二范式：非主键必须完全依赖于主键，不能只依赖主键的一部分；
第三范式：列中不能有传递依赖；

哈希表和dictionary的区别：http://www.cnblogs.com/akwwl/p/3680376.html
C#值类型和引用类型http://www.cnblogs.com/siqing99/archive/2012/04/03/2430918.html

Network Monitor(获取http包和里面的tcp包具体信息，不能获取https的包，而用fiddler可以)
Debug Diagnose抓dump工具，然后用windebug分析。
性能优化：最常用的为iis log分析——http://www.qdexun.cn/jsp/news/shownews.do?method=GetqtnewsdetailAction&id=936

解析一次http请求的最优http://www.tuicool.com/articles/BZRJn2y
DNS解析http://blog.csdn.net/sat472291519/article/details/7386646 还有 http://www.zhihu.com/topic/19581904/top-answers    
DOM树-Render树-RenderLayer树 对应关系——http://blog.csdn.net/tuhuolong/article/details/7742058还有更好的：http://www.w3school.com.cn/htmldom/  
 
前端页面渲染部分：http://www.zhihu.com/question/20117417  
聚集索引和非聚集索引的区别——http://jingyan.baidu.com/article/e73e26c0f1e82d24acb6a75d.html  
主键与聚集索引的区别——http://blog.csdn.net/zhangsuiwen/article/details/5087154
SQL Server 查询性能优化——http://blog.jobbole.com/85480/（理解），其他http://www.cnblogs.com/chillsrc/archive/2012/09/04/2671092.html 
B树 ——http://www.cnblogs.com/syxchina/archive/2011/03/02/2197251.html


cookie的相关操作：http://www.cnblogs.com/newsouls/archive/2012/11/12/2766567.html

function switchVersion(version) {
    deleteCookie("VersionType");
    addCookie("VersionType", version, 720);
    location.reload();
}

function addCookie(name, value, expiresHours) {
    var cookieString = name + "=" + escape(value);
    //判断是否设置过期时间 
    if (expiresHours > 0) {
        var date = new Date();
        date.setTime(date.getTime() + expiresHours * 3600 * 1000);
        cookieString = cookieString + "; expires=" + date.toGMTString() + ";  path=/";
    }
    document.cookie = cookieString;
}
function getCookie(name) {
    var strCookie = document.cookie;
    var arrCookie = strCookie.split("; ");
    for (var i = 0; i < arrCookie.length; i++) {
        var arr = arrCookie[i].split("=");
        if (arr[0] == name) return arr[1];
    }
    return "";
}

function deleteCookie(name) {
    var date = new Date();
    date.setTime(date.getTime() - 10000);
    document.cookie = name + "=v; expires=" + date.toGMTString();
}

站长工具：非常有用的工具：http://tool.chinaz.com/tools/hash.aspx（http://seo.chinaz.com/?m=&host=www.vipabc.com）
哈希算法，加密算法：http://www.cnblogs.com/leoo2sk/archive/2010/10/01/hash-and-encrypt.html
散列算法，散列与哈希（http://blog.csdn.net/forgotaboutgirl/article/details/7258109）

在ASP.NET4.0之前，开发人员经常使用Response.Redirect()方法，用编程的手法，将对老的URL的请求转到新的URL上。

但许多开发人员没有意识到的是，Response.Redirect()方法发的是个 HTTP 302 Found (临时转向) 回复，会在用户尝试访问

老的URL时，导致多余的HTTP往返。搜索引擎一般不会跟随多个重新转向跳转，意味着使用一个临时转向会负面影响你的网页排名。

随着ASP.NET的发展，在ASP.NET 4中引进了一个新的Response.RedirectPermanent(string url)辅助方法，可以用来做一

个HTTP 301 (永久性重定向)重新定向。这会导致能识别永久性重新定向的搜索引擎和其他用户代理保存和使用与内容相关联的

新URL。这会使你的内容编入索引，你的搜索引擎页面排名得到提高。

其实，早在ASP.NET MVC 中也有类似的代码：Response.RedirectToRoute(string routeName) 和

Response.RedirectToRoutePermanent(string routeName)辅助方法，可以用来通过URL导向引擎做临时或永久性的重新定向。

现在已经用到ASP.NET 4.0 Web Forms中。通常用Response.RedirectPermanent() 方法来进行SEO网站优化。

多语系：
http://www.cnblogs.com/kim01/archive/2013/02/16/2913539.html
务必要判!=null
cookiehelper(泛型方法的使用！！！)http://www.cnblogs.com/Youhei/archive/2010/05/16/1736844.html
 public static T Get<T>(string cookieName)
        {
            try
            {
                if (HttpContext.Current.Request.Cookies[cookieName] != null)
                {
                    string source = HttpContext.Current.Request.Cookies[cookieName].Value;
                    if (!String.IsNullOrEmpty(source))
                    {
                        try
                        {
                            return JsonConvert.DeserializeObject<T>(source);
                        }
                        catch (Exception ex)
                        {
                            _logger.Error("{0}：DeserializeObject ERROR!!!\tCookieName:{1}\t，source:{2}\t,Exception:{3}", "Get", cookieName, source, ex.ToString());
                        }
                    }
                }
            }
            catch (Exception ex)
            {
                _logger.Error("{0}：ERROR!!!\tCookieName:{1}\t，Exception:{2}", "Get", cookieName, ex.ToString());
            }
            return default(T);
        }





protected void ExecuteReader(string cmdStr, CommandType cmdType, List<SqlParameter> sqlParams, string connectionString, Action<SqlDataReader> action, int cmdTimeout = 30)
        {
            string parameter = "";
            Stopwatch watch = new Stopwatch();
            watch.Start();
            try
            {
                using (SqlConnection conn = new SqlConnection())
                using (SqlCommand cmd = new SqlCommand())
                {
                    if (String.IsNullOrEmpty(connectionString))
                    {
                        connectionString = _muchnewdb;
                    }
                    conn.ConnectionString = connectionString;
                    cmd.CommandText = cmdStr;
                    cmd.CommandType = cmdType;
                    cmd.CommandTimeout = cmdTimeout;
                    cmd.Connection = conn;
                    if (sqlParams != null && sqlParams.Count > 0)
                        cmd.Parameters.AddRange(sqlParams.ToArray());
                    conn.Open();
                    using (var rd = cmd.ExecuteReader())
                    {
                        while (rd.Read())
                        {
                            action(rd);
                        }
                    }
                }
            }
            catch (Exception ex)
            {
                var sb = new StringBuilder();
                sb.AppendLine("[ExecuteReader Error]");
                sb.AppendLine(connectionString);
                sb.AppendLine(cmdStr);
                if (sqlParams != null && sqlParams.Count > 0)
                foreach (var sqlParam in sqlParams)
                {
                    sb.AppendLine(string.Format("{0}, {1}", sqlParam.ParameterName, sqlParam.Value));
                }
                sb.AppendLine("Exception:" + ex.ToString());
                _logger.Error(sb.ToString(), ex);
                throw ex;
            }
            finally
            {
                watch.Stop();
                if (sqlParams != null && sqlParams.Count > 0)
                foreach (var sqlParam in sqlParams)
                {
                    parameter += string.Format(" {0}:{1} ,", sqlParam.ParameterName, sqlParam.Value);
                }
                for (int i = 0; i < 200; i++)
                {
                    cmdStr = cmdStr.Replace("  ", " ");
                    cmdStr = cmdStr.Replace("\t", " ");
                }
                _loggerPerformance.Trace("{0} ms - {2} {1}", watch.ElapsedMilliseconds.ToString().PadLeft(8, ' '), cmdStr.Replace("\r\n", ""), parameter);
            }
        }