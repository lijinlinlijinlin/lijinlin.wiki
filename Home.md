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

