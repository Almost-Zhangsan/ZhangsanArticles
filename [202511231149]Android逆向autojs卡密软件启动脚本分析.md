![cover_image](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94GIbAuyfFZqZrnHwvnBfcSDjfXJ5FQDQtHc85Z4ok8Wq3ukzMVqZIrQ/0?wx_fmt=jpeg)

#  【Android逆向】autojs卡密软件启动脚本分析

原创  挖个洞先  挖个洞先  [ 挖个洞先 ](javascript:void\(0\);)

_2025年11月23日 11:49_ __ _ _ _ _ _ 北京  _

在小说阅读器读本章

去阅读

** ** ** “  ** 如果再看你一眼是否还会有感觉。——《素颜》  ** ”  ** ** **  

  

  

  

  

  

01

—

  

操作步骤

  

  

1、  初始页面，启动脚本按钮不可用

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94Lh1chqXZpSYy5E52oibrtp2SBRUf9jMkPJzwdvBn6ztmeLKj2WZiavuQ/640?wx_fmt=png&from=appmsg)

  

2、  点击试用，启动脚本按钮可用

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI943uXKmxSNCicZic6yKxHWkt4hNGa7nf0nQWfdE5nTmIbW4DR6Y3dYoLCg/640?wx_fmt=png&from=appmsg)

  

3、  点击启动脚本按钮效果，看起来像autojs

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94ia2aZ0oIjibFVZbX0cMiamHteY7NNorg2Cdr0cqXfFAesaLiajgtRllaHA/640?wx_fmt=png&from=appmsg)

  

4、  adb自动连接夜神模拟器

  *   *   *   *   *   * 

    
    
    $adb = "adb"$ports = Get-NetTCPConnection -LocalAddress 127.0.0.1 -State Listen |         Where-Object { $_.LocalPort -ge 62000 -and $_.LocalPort -le 63000 } |         Select-Object -ExpandProperty LocalPort -Uniqueforeach ($p in $ports) { & $adb connect "127.0.0.1:$p" }& $adb devices

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94D9uiaLY2StibKyP8T2OjTO5cBsic4CJcpNUMRicBULUsNvMACHqeMnKj8Q/640?wx_fmt=png&from=appmsg)

  

5、  adb dump当前app页面，查看按钮id

  *   * 

    
    
    adb shell uiautomator dump /sdcard/view.xmladb pull /sdcard/view.xml .

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94ShlsMUpib0YFkUWH7ZUsyCAUbvEcj2xibqnrZ7Oa0BqswxrQ3xGn3Ribw/640?wx_fmt=png&from=appmsg)

  

6、  格式化view.xml 后查看没有发现Button，TextView等Android原生控件

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94yQ4jeKqwooWIg4RQn8eSsnHVOtKHJdIn7kialgFxhOBia9c8M6s7YL8A/640?wx_fmt=png&from=appmsg)

  

7、  mt管理器查看未加固

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94Zlm1859cq8MVICIp334pVKUhDbiaQKKChhAM3rqcnxJOufkia55NKwXg/640?wx_fmt=png&from=appmsg)

  

8、  前面判断为autojs，主要逻辑一般在assets/project/main.js

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94ttU0LWkPNFf7H4GIWHE5ZOHAibHbWfKGrkVhd24ic8icic3DgINZBQY1KQ/640?wx_fmt=png&from=appmsg)

  

9、  查看main.js加密了

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94xF5ZbmNudBFaq8tv38z1zaL0QkWcxhVZmCicDrps60oqlUibIgYyEdxA/640?wx_fmt=png&from=appmsg)

  

10、发现  main.js.bak没有加密

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI9428MqRt8JmIia5c5QGbtZpFbBhobfSTIib3Su6vEyJfuvRlsHvz9cgOlA/640?wx_fmt=png&from=appmsg)  
11、  分析main.js.bak，第一个参数如果是true就判断为已经激活卡密登录成功
![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI949jNIicVNCkTHA4lGB6bZMoAib5tH4OXKpUcWl9ibFH0fYTF81hJzHhvIw/640?wx_fmt=png&from=appmsg)  
12、  搜索updateLoginStatus全局改成true
![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94SqubBvqn7WFZDmzGv9k2NRky0M19aTtUyxHuwSDkLG6ia4ibk7S2Kgog/640?wx_fmt=png&from=appmsg)
![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94cJjCE1NMiasBJqzN9sXzVu43uurzcLZOP1icIvDuw03KqaTln2MZQ28g/640?wx_fmt=png&from=appmsg)  
13、  直接重命名main.js.bak为main.js，重新打包自动签名
![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94icBv77JMzd49ic6rG0Rict3bicbicBkZH1Znf2fQGezq8JDVSZ2y8WSiarXQ/640?wx_fmt=png&from=appmsg)  
14、  点击启动脚本按钮，启动成功
![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtOQ9ibk5wD5Im4qGuUvJI94rKM35ibxVvtjVX4DXLibNhYZibWkxb7Q9F1YoYbZd5AaicibcqbCJ5KiakQQ/640?wx_fmt=png&from=appmsg)  

  

  

  

  

  

  

  

  

  

  

预览时标签不可点

阅读









****



****



****





__









