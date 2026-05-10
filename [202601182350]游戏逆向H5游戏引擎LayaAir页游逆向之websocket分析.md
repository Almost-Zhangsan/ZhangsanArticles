![cover_image](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8VPza8UjVbZibdAdicZOhOo4vIOQdt7mGiaYlHrO7KwESHTY8pG4265thw/0?wx_fmt=jpeg)

#  【游戏逆向】H5游戏引擎LayaAir页游逆向之websocket分析

原创  挖个洞先  挖个洞先  [ 挖个洞先 ](javascript:void\(0\);)

_2026年01月18日 23:50_ __ _ _ _ _ _ 北京  _

在小说阅读器读本章

去阅读

** ** ** “  ** 扣两亿分，纠缠不清的男生不受欢迎哦。——《夏日幽灵》  ** ”  ** ** **  

  

  

  

  

  

01

—

  

  

1、  Network-Socket发现十六进制消息，判断使用websocket网络通信

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8yBGibeXo0GI62EPpLV8FgFkGrQ2O0sIq9s8dkCP792zdBXJIDqST4icQ/640?wx_fmt=png&from=appmsg)

  

2、  调用堆栈发现LayaAir游戏引擎特征

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8pHM1H3enBm8da6YvmyNCTWEVZLgARSVzbEPNxjZ0Xu6AQIOm8Cyl4A/640?wx_fmt=png&from=appmsg)

  

3、LayaAir官网文档查看数据与通信-Byte二进制读写

  * 

    
    
    https://ldc2.layabox.com/doc/?nav=zh-js-1-6-2

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8sXygZtvrNxbsaM43iaOo2ic3IVNdrDJmHR2ModVO5mDw2d94LMgn3z1g/640?wx_fmt=png&from=appmsg)

  

4、  在bundle-e850420a9f.js搜索writeInt32/writeInt16协议号定位到class $，打上断点

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce82UGyWNCPkErB3NSHmaZwTuBWWXq3F9WvBWzBrTjAjD7W6VvGzxzwiaA/640?wx_fmt=png&from=appmsg)

  

5、  刷新网页，进入服务器触发断点，i.serverNum是服务器10区

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8dGicjfrGvGQx75M7jmGQ7BhQsAbA951ESJz5T8mLd0ID9CLRotlLIjg/640?wx_fmt=png&from=appmsg)

  

6、  跟调用堆栈进入sendLogin，修改serverNum为未创建角色的服务器3

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8yNARFHRvhAJRfyMicCYhZUicCo24vESecmfjUvAvyNayyfNphuYIXBOQ/640?wx_fmt=png&from=appmsg)

  

7、  提示创建角色说明成功修改了请求

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8MLQB3YHfPzeuUByh961VSvEWWZ0lqXibfaPicGsYHsRciaxtwdIYOHLibg/640?wx_fmt=png&from=appmsg)

  

8、控制台输入ce.protoCodec，发现getRequestEncoder是请求，

getResponseDecoder是响应，进入getResponseDecoder

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8TNB49uFlWylTcysVt6QBeKQ8U9mHeCjoUvdZ9ta3spQIehjcSVBt3A/640?wx_fmt=png&from=appmsg)

  

9、断点跟调用堆栈

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8CIlY6icC073upupKD4hXBej1m02v2oGGibnBz9ehACkaMdwkhSW7CWrQ/640?wx_fmt=png&from=appmsg)

  

10、发现响应解码方法ce.protoCodec.getResponseDecoder().decode

，第一个参数是消息类型，第二个参数是服务器响应

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8yLyQjmjRzcUnzyNzdwHERbW96JbUkHU8f6HzNxvWCyHSvqA9rniboNg/640?wx_fmt=png&from=appmsg)

  

11、  演示一个漏洞，领取福利需要观看完整广告

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8icDMzVEMa9hbbuf7PJ2fpRJiaHfblrfj7j1ic4OaJu6vYdicvLYOWYn4TQ/640?wx_fmt=png&from=appmsg)

  

12、  console日志定位到观看广告函数webShowAd，

如果e.code==10001，就调用

at.onRewardArrived(ot.adRewardJson)发放奖励

  *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   * 

    
    
    static webShowAd(t) {                ot.adRewardJson = t,                r.window.H5API.callPlayAd(function(t) {                    console.log("是否可播放广告", t.canPlayAd, "剩余次数", t.remain),                    t.canPlayAd && t.remain > 0 ? e.H5API.playAd(function(e) {                        console.log("播放状态", e.code, e.message),                        1e4 == e.code || (10001 == e.code ? (at.onRewardArrived(ot.adRewardJson),                        at.onAdClose(),                        ot.adRewardJson = "") : 10010 == e.code ? (at.onVideoError(),                        ot.adRewardJson = "") : (e.code,                        at.onAdClose(),                        ot.adRewardJson = ""))                    }) : me.getInstance().sendNotification("PROMPTED_INFO_SHOW", {                        info: "今日可观看广告次数已用完，请明日再试。"                    })                })            }

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8EJ1zTMowRV96oUoibWLpibzLO9MUUDOb2T6mIseQbVBCopjsB5IZ5Ezg/640?wx_fmt=png&from=appmsg)

  

13、  点击广告马上关闭，断点修改e.code==10001

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8gOgaiby7cU11LkiaJb5hibyNJGCXI02QrKNAiaBwru9Vp35iaS7ia2koF8QQ/640?wx_fmt=png&from=appmsg)

  

14、  成功领取奖励

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce814Qibn4ibU0VCWKJD4BckltjgxkXFicicBrk70NTyPCiba9NsXT0UoHIVdA/640?wx_fmt=png&from=appmsg)

  

15、  也可以直接调用at.onRewardArrived(ot.adRewardJson)领取奖励

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce82DcaWKIHxn18vHMT5IGjYzw8oRZNSW6ATtn77qKKnI8ib9KUTONiaA5Q/640?wx_fmt=png&from=appmsg)

  

  

  

  

  

  

  

  

  

  

预览时标签不可点

阅读









****



****



****





__









