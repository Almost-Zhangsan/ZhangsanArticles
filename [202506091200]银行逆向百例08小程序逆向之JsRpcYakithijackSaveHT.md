![cover_image](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhiaXqb8Kmic5zia1vVIQgwaDNqa2UHyufPHPI2icS08hB3My2DUgglyiatnA/0?wx_fmt=jpeg)

#  【银行逆向百例】08小程序逆向之JsRpc+Yakit hijackSaveHTTPFlow热加载实现明文流量显示

原创  挖个洞先  挖个洞先  [ 挖个洞先 ](javascript:void\(0\);)

_2025年06月09日 12:00_ __ _ _ _ _ _ 北京  _

在小说阅读器读本章

去阅读

** ** ** “  ** 不自量力地还手，直至死方休。——《山丘》  ** ”  ** ** **  

  

  

> [原创]【银行逆向百例】08小程序逆向之JsRpc+Yakit hijackSaveHTTPFlow热加载实现明文流量显示
>
> https://bbs.kanxue.com/thread-287164.htm

  

  

  

  

  

  

01

—

  

  

环境版本

  

环境：

电脑，Windows 10 专业版 23H2

  

软件：

Yakit，v1.4.1-0606

微信，Windows 3.9.10.19

WeChatOpenDevTools-Python，0.3.2

  

  

  

02

—  

  

操作步骤

  

  

1、Yakit抓包请求响应加密

  * 

    
    
    https://www.yaklang.com/

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUh06cIJM1LxlNfib951yT5OG9w013MOXH056pfVCN0LufHoFrg9qkZYIQ/640?wx_fmt=other&from=appmsg)

  

2、注入WechatOpenDevTools-Python打开控制台

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhS9d9Ru8dWunq68IiaNKTXFnK4dD3vBWiaQSuyTsK6vmRw0W9XiaecuVGQ/640?wx_fmt=other&from=appmsg)

  

  

03

—

  

解密函数

  

3、控制台输出调试语句日志，跟进secretRequestData

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhGJGYLvG9CGjIGZh5ufBjDkOxoxBrsibc0cWOs0fgyLibsibfwbTBR7eGg/640?wx_fmt=other&from=appmsg)

  

4、跟调用堆栈

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUh9TicL2Kv4ibianE6d1xibcQuDibBJswbCoiak5NRrnDyibpKE0D0XYzsoEpdQ/640?wx_fmt=other&from=appmsg)

  

5、搜索decrypt关键字定位到解密函数

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhgC8ZgR5ATVu2zJLrXyGiaZDKfs8kpFoz0pVibgQwyDRKs0vY0bp8IhvQ/640?wx_fmt=other&from=appmsg)

  

6、e是密文，t是密钥，n是undefined，不用n也可以，h(e, t, 0)得到明文

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhLU4lJBhDPzO113zIHbhT2bMCVQWZibLaVrf9p5Wtick478oRUXmHw2qg/640?wx_fmt=other&from=appmsg)

  

7、小程序使用globalThis将h解密，t密钥，n导出到全局

globalThis.h = h;

globalThis.t = t;

globalThis.n = n;

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhZYEcyOV4CC7KxUmvv3bxPQY4ZsX8yQtib9aicNxqDW02a98q9D2rIYLw/640?wx_fmt=other&from=appmsg)

  

  

04

—

  

配置JsRpc

  

  

8、  取消断点，注入JsRpc环境，注意用WeChat小程序版本

  * 

    
    
    https://github.com/jxhczhl/JsRpc/blob/main/resouces/WeChat_Dev.js

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUh4QAgQtrU1ia4AZPPXaaZF3alh2LbxQQIkibXKUX6vvr0XUE16dCCAHPg/640?wx_fmt=other&from=appmsg)

  

9、开启JsRpc，连接通信

  * 

    
    
    var demo = new Hlclient("ws://192.168.14.158:12080/ws?group=zzz");

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhTCEsTUJaywzr6sQx1DfgMib8UgQLZUT3yDC5UnYkuszyBic9NbSMbWKA/640?wx_fmt=other&from=appmsg)

  

10、  注册解密方法，param参数即传入的密文，调用h(param, t, 0, n)返回明文即可

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhIWGSnFBZRC94Vl8QVaDltGS912cNYvymRfM3VploO2sV2yVDSNCujg/640?wx_fmt=other&from=appmsg)

  

11、  测试JsRpc正常，得到明文

  * 

    
    
    http://192.168.14.158:12080/go?group=zzz&action=decrypt&param=1faxxx

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUh6DgaD8YfWG2ZQUaicfnXrbiaMjv8SUs79SbSsWcIr7kzVk6yRMXNj8lA/640?wx_fmt=other&from=appmsg)

  

  

05

—

  

Yakit 热加载

  

  

12、  以/api/v1/datasheet/get_configs为例，请求的requestData和响应的responseData是密文

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhOH30wCSROBPibLG4via44Ivgicpia2QPja8SJCc0N4xt2KwF2kO0oB9VtA/640?wx_fmt=other&from=appmsg)

  

13、
目前需求是查看明文数据包不做修改，所以使用hijackSaveHTTPFlow在发送请求之后，数据包存入数据库之前调用JsRpc获取明文替换requestData和responseData，这样所有数据包就显示为明文且不影响请求

  *   *   *   *   * 

    
    
    hijackSaveHTTPFlow = func(flow /* *yakit.HTTPFlow */, modify /* func(modified *yakit.HTTPFlow) */, drop/* func() */) {    req = str.Unquote(flow.Request)~    rsp = str.Unquote(flow.Response)~    // ================================    // 解密 requestData    // ================================    if str.Contains(req, "\"requestData\":\"") {        parts := str.Split(req, "\"requestData\":\"")        if len(parts) >= 2 {            encPart := parts[1]            encValue := str.Split(encPart, "\"")[0]            // 发送解密请求            rsp2, req2 = poc.HTTP(`GET /go?group=zzz&action=decrypt&param={{params(paramStr)}} HTTP/1.1Host: 192.168.14.158:12080User-Agent: Mozilla/5.0Accept: */*Connection: close`, poc.params({                "paramStr": encValue,            }))~            rspIns2 = poc.ParseBytesToHTTPResponse(rsp2)~            body2 = io.ReadAll(rspIns2.Body)~            // 提取明文            parts2 := str.Split(body2, "\"data\":\"")            if len(parts2) >= 2 {                dataPart2 := parts2[1]                dataEnd := str.Split(dataPart2, "\",\"group\"")[0]                plainData := str.ReplaceAll(dataEnd, "\\", "")                req = str.ReplaceAll(req, encValue, plainData)            }        }    }    // ================================    // 解密 responseData    // ================================    if str.Contains(rsp, "\"responseData\":\"") {        parts := str.Split(rsp, "\"responseData\":\"")        if len(parts) >= 2 {            encPart := parts[1]            encValue := str.Split(encPart, "\"")[0]            // 发送解密请求            rsp2, req2 = poc.HTTP(`GET /go?group=zzz&action=decrypt&param={{params(paramStr)}} HTTP/1.1Host: 192.168.14.158:12080User-Agent: Mozilla/5.0Accept: */*Connection: close`, poc.params({                "paramStr": encValue,            }))~            rspIns2 = poc.ParseBytesToHTTPResponse(rsp2)~            body2 = io.ReadAll(rspIns2.Body)~            // 提取明文            parts2 := str.Split(body2, "\"data\":\"")            if len(parts2) >= 2 {                dataPart2 := parts2[1]                dataEnd := str.Split(dataPart2, "\",\"group\"")[0]                plainData := str.ReplaceAll(dataEnd, "\\", "")                rsp = str.ReplaceAll(rsp, encValue, plainData)            }        }    }    // 写回并保存入库    flow.Request = str.Quote(req)    flow.Response = str.Quote(rsp)    flow.AddTag("decrypted")    modify(flow)}

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhia6DZJP3MiaN0HzzuzMLbT736RUbc4icqXOa8JP6tviaOhP3q9RLIvQArw/640?wx_fmt=other&from=appmsg)

  

14、  测试第一步发送验证码请求，得到明文请求响应

![](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvyenxgoCBLMiaKSFuhMWgUhMmtsibh6S2fHrStzRyeYLq23Vol32owsGAUIGS1u5zjbTkOk0NJdp1A/640?wx_fmt=other&from=appmsg)

  

  

  

  

  

  

  

  

  

  

  

预览时标签不可点

[ 阅读原文 ](javascript:;)

阅读









****



****



****





__









