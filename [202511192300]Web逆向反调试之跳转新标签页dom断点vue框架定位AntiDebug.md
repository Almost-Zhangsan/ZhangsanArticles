![cover_image](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFuAtQoyicT16d8FN2LJ9rMu0m7sibpMYJaA6w0lEhicxu9V7rvXoicHkrL73kgcGDNMYuA5NIFWYSIcIA/0?wx_fmt=jpeg)

#  【Web逆向】反调试之跳转新标签页+dom断点vue框架定位+AntiDebug_Breaker绕过

原创  挖个洞先  挖个洞先  [ 挖个洞先 ](javascript:void\(0\);)

_2025年11月19日 23:00_ __ _ _ _ _ _ 北京  _

在小说阅读器读本章

去阅读

** ** ** “  ** 电次君，乡下的老鼠和城里的老鼠，你更喜欢哪边？

电次君，其实我也没上过学。——《电锯人剧场版：蕾塞篇》  ** ”  **

  

  

  

  

  

  

01

—

  

操作步骤

  

  

1、  右键，F12没有反应，点一下地址栏再按F12开启控制台，  发现页面自动跳转到新标签页

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFuAtQoyicT16d8FN2LJ9rMu0pInzibDicKdibEib4hlcIxQbsTsuEuibP00ApZKHGzicf50vVDEbWYvNlW3w/640?wx_fmt=png&from=appmsg)

  

2、  Network禁用缓存，限制网速为3G

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFuAtQoyicT16d8FN2LJ9rMu0D5d1dFdibUsJKIGPqiaWSib2wYjh7VSDRMJx0VNMIOl8N9rW5ZRo2ias1g/640?wx_fmt=png&from=appmsg)

  

3、  事件断点在Script First Statement，F8直到vue框架渲染出来

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFuAtQoyicT16d8FN2LJ9rMu0zOpIBgKxx5SpObcdATiaepY3icQZIsLRmibcYWKxNFua6CDkBUoywiaP3g/640?wx_fmt=png&from=appmsg)

  

4、  dom断点在id="app"的div标签，node removal

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFuAtQoyicT16d8FN2LJ9rMu0Z7YkvhbCd8hlj711exzbREGxicfbibhHMAcgoeQTo1Tr11tK5gicByHQQ/640?wx_fmt=png&from=appmsg)

  

5、  触发断点在了t.removeChild(e)

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFuAtQoyicT16d8FN2LJ9rMu0mENQKv9SdsRbh1wlFXnt4jJfrvibzgfHdia8spyu3uKjwk2UGwxqjibsQ/640?wx_fmt=png&from=appmsg)

  

6、  跟调用堆栈到app.b70157bc0ab20666e979.js

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFuAtQoyicT16d8FN2LJ9rMu0h8IV4zqzPMrpko8uEcKBw1FYdyyQU89pk0LEuZdhkkHCTuichysBckA/640?wx_fmt=png&from=appmsg)

  

7、  搜索新标签页关键字about:blank定位到ondevtoolopen函数

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFuAtQoyicT16d8FN2LJ9rMu0Ya4co9xpxYFWVU55ibdMvK8Jnibaia20PSkjialT9zg1zB0kGcN3ZTtjTg/640?wx_fmt=png&from=appmsg)

  

8、  本地js覆盖，直接删掉window.location = "about:blank"，  刷新页面没有跳转，绕过反调试

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFuAtQoyicT16d8FN2LJ9rMu0GyMLPOk53ygvuj044ew78LbUy9WQ28gpnPNts5JBZ1TlGouPLE82LA/640?wx_fmt=png&from=appmsg)

  

9、  取消本地js替换，使用插件，反调试开关都打开，成功绕过

  * 

    
    
    https://github.com/0xsdeo/AntiDebug_Breaker

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFuAtQoyicT16d8FN2LJ9rMu0B0ydhKwDsNPnqW9LdL3J2w21Ohc23grElwg2g38CLrJcrceVKPLyVg/640?wx_fmt=png&from=appmsg)

  

  

  

  

  

  

  

  

  

预览时标签不可点

阅读









****



****



****





__









