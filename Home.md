https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Access_control_CORS#Access-Control-Allow-Headers
1跨域问题的由来
     跨域问题，简单地理解就是因为JavaScript同源策略的限制引起的无法获取其他源信息的问题。首先我们引入“同源政策”这一概念，即通信的两个网页协议相同、域名相同、端口相同，在同源政策下a.com 域名下的js无法操作b.com或是c.a.com域名下的对象。这是由于JavaScript出于安全方面的考虑，不允许跨域调用其他页面的对象，这样在安全限制的同时也给注入iframe或是ajax应用上带来了不少麻烦。这里把涉及到跨域的一些问题简单地整理一下。
总的来说，同源政策的目的是保护用户信息数据安全防止被窃取，但是带来一些麻烦，包括下面这些情况：
                （1） Cookie、LocalStorage 和 IndexDB 无法读取。
             （2） DOM 无法获得。
             （3） AJAX 请求不能发送。
下面详细介绍cookie跨域访问和ajax跨域请求的实现方式。
2 cookie
      cookie是服务器写入浏览器的一小段信息，只有同源的网页才能共享。在不同域名的情况下如何做到共享呢？
      首先了解一下域名的概念。一个完整的域名由二个或二个以上部分组成，各部分之间用英文的句号"."来分隔，最后一个"."的右边部分称为顶级域名，一级域名中只含有一个“.”，且“.”左边要有内容字段。
一级域名增加一个字段就是二级域名，二级域名的左边部分称为三级域名，以此类推，每一级的域名控制它下一级域名的分配。例如：
（
    .com .top 顶级域名
    baidu .com     baidu.top 一级域名
    www.baidu .com 二级域名
    bbs.baidu .com 二级域名
    tieba.baidu .com 二级域名
）
对于两个网页一级域名相同，二级域名不同的情况，要想共享cookie信息，document.domain=""可以解决此类跨域问题
for example：
                      a网页：http://lvyou.sankuai.com/a.html
                      b网页：http://lvxing.sankuai.com/b.html
a,b网页之间无法共享cookie
                    在a，b网页添加设置：document.domain='sankuai.com'
 a网页设置cookie：document.cookie = “test=hello”
                    b网页可以获取cookie：var allCookie = document.cookie
另：服务器设置cookie时可以直接为其设置所属域名为一级域名：
                   set-cookie: key = value; domain = .sankuai,com; path=/
                   这样，二级域名不同的页面都可以共享此cookie

方案－跨域资源共享 CORS
第一步：预检请求时，服务端在请求头中添加字段
 
（1）Access-Control-Allow-Origin
 
该字段是必须的。它的值要么是请求时Origin字段的值，要么是一个*，表示接受任意域名的请求。
 
（2）Access-Control-Allow-Credentials
该字段可选。它的值是一个布尔值，表示是否允许发送Cookie。
 
 
@Override
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
    HttpServletResponse resp = (HttpServletResponse)response;
    resp.setHeader("Access-Control-Allow-Origin", LionConfigUtils.getProperty(LION_CROSS_ORIGIN));
    resp.setHeader("Access-Control-Allow-Credentials", "true");
//  resp.setHeader("Access-Control-Allow-Headers", "edper");   //在实际的请求中,可以使用的自定义HTTP请求头
 
    HttpServletRequest req = (HttpServletRequest) request;
    if (req.getMethod().equals("OPTIONS")) {
        resp.setStatus(200);
        resp.flushBuffer();
    } else {
        chain.doFilter(request,response);
    }
}
 
第二步：客户端需要在XMLHttpRequest 请求中设置withCredentials属性为true
 
var xhr = new XMLHttpRequest();
xhr.withCredentials = true;
 
第三步：设置document.cookie
在XMLHttpRequest 请求发出之前设置 document.cookie="edper=xxx"
 
2 使用jsonp 跨域
 
  JSONP是JSON with Padding的略称。它是一个非官方的协议，它允许在服务器端集成Script tags返回至客户端，通过javascript callback的形式实现跨域访问。JSONP也叫填充式JSON，是应用JSON的一种新方法，只不过是被包含在函数调用中的JSON，例如：callback({"message":"success"})。JSONP由两部分组成：回调函数和数据。回调函数是当响应到来时应该在页面中调用的函数，而数据就是传入回调函数中的JSON数据。
 
---它的原理简述为三点：
 
1、浏览器的同源策略把跨域请求都禁止了；
 
2、HTML的<script>标签是例外，可以突破同源策略从其他来源获取数据；
 
3、由上可得，我们可以通过<script>标签引入jsonp文件，然后通过一系列JS操作获取数据。
 
---这个原理体现在：
 
      我们在前端页面经常会看到类似的片段：
 
<script type="text/javascript" src="http://code.jquery.com/jquery-2.1.1.min.js“></script>
 
      这行代码引入了不同源的网址的js文件，依然能正常访问到网址中的内容，原因在于<script>标签的src属性并不被同源策略所约束，所以可以获取任何服务器上脚本并执行，这也就解释了JSONP跨域的原理所在。
 
JSONP的简单模型：
 
 
a网页：
<script type="text/javascript">
    function addScriptTag(src) {
        var script = document.createElement('script');
        script.setAttribute("type","text/javascript");
        script.src = src;
         document.body.appendChild(script);
    }
    window.onload = function () {
         addScriptTag('http://example.com/ip?callback=foo');
    }
 
    function foo(data) {
        alert(data.message);
    };
</script>
  
b网页：
<script type="text/javascript">
    foo({"message": "success"});
</script>
 
 
       js文件载入成功后会执行我们在url参数中指定的函数，并且会把我们需要的json数据作为参数传入。所以jsonp是需要服务器端的页面进行相应的配合的。其中，foo为回调函数，获取不同源的数据。说明下为什么要将addScriptTag方法放入到window.onload的方法里，原因是addScriptTag方法中有句document.body.appendChild(script);，这个script标签是被添加到body里的，由于我们写的javascript代码是在head标签中，document.body还没有初始化完毕呢，所以我们要通过window.onload方法先初始化页面，这样才不会出错。
  该方式其实是利用<script>可以跨域的特性
   A 发出一个这样格式的js 文件请求 xxx.js?callback=functionName
      然后定义一个全局的functionName
  C 对这样的js 专门写对应的接口渲染一份JS代码,
    先根据请求做对应处理, 把返回结果拿出来
    接着渲染一个分js代码 $functionName(xx,yyy,zz); 这样的格式
   其中xx,yy,zz 最好是json格式
  缺点: 仅支持get请求
3 在A使用ajax 向C请求,提交,上传资源
   这个需要在C服务器端配置 response.setHeader("Access-Control-Allow-Origin",  A站域名); 
   缺点: 老版IE貌似不支持
4 A使用flash 跨域请求C资源
  利用flash 请求一些跨域资源,然后回调A的JS
  需要在C根目录 crossdomain.xml (这个属于flash通讯协议的范畴)配置A的域名 
 缺点: 需要引用flash, 常见于一些flash云组件,例如美图秀秀, 还有flash属于慢慢淘汰的东西
 
以下是需要A与C要保持长期联络的方式 (不考虑短轮询jsonp方式)
 
5 使用iframe场景2： 使用url hash 变化来通讯
 hash  是值 url 中 带#的一段, 例如 http://localhost/aaa/#name=xiaoming, 然后可以用interval 与 监控这个url是否改变
  A 使用iframe调用C页面, 然后监听iframe url中的变化, 也可以通过改变iframe的url 的hash值来通知C
  C 则也同时监听监听iframe url中的变化，也可以通过改变iframe的url 的hash值来通知A
缺点:实现起来有点复杂
遇到的问题
 问题1  服务端拿不到cookie,  客户端没有发送cookie
 
 解决方法
 
 依赖的模块设置了这个条件 credentials: "include" ＝> xhr.withCredentials = true  客户端发送cookie
 
 问题2 客户端发送了cookie，但服务端只能拿到两个字段，edper和catBrowserName拿不到
 

 
 
 

 
 
 
如果第三步不做 edper和catBrowserName都没有
 

 

 
说明这是cookie所在域的问题。
 
解决方法
 
跨域请求时，如果要发送cookie,有两点需要注意：
 
1   Access-Control-Allow-Origin不能设为星号，必须指定明确的、与请求网页一致的域名。
 
2       Cookie依然遵循同源政策，只有用服务器域名设置的Cookie才会上传，其他域名的Cookie并不会上传，并且网页代码中的document.cookie也无法读取服务器域名下的Cookie。
 

 
pc端cookie的domain 配置在lion 上 avatar-biz.CookieDomain  值为.51ping.com
 
在客户端设置cookie时，需要指定服务器端可访问cookie的路径,  设置cookie.domain 与服务器域名一致（.51ping.com）和 cookie.path 为根路径
 
 
 

 

