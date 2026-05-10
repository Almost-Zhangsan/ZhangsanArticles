![cover_image](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8OyFbiasUdBaukystoqLTRan9QZxpKFgUnmS9zJ69AUn5zFWR1PJibibsQ/0?wx_fmt=jpeg)

#  【AI安全】Yak Mcp query_http_flow工具+chrome-devtools-mcp+TRAE自动化渗透初体验

原创  挖个洞先  挖个洞先  [ 挖个洞先 ](javascript:void\(0\);)

_2026年01月19日 00:53_ __ _ _ _ _ _ 北京  _

在小说阅读器读本章

去阅读

** ** ** “  ** 一边坏，一边蠢，就是这里正在发生的事。还有假眼睛，假嘴巴，都说贴着难受，为什么还要贴，就因为别人也贴吗？——《大护法》  **
”  ** ** **  

  

  

  

  

  

01

—

  

  

环境版本

  

环境：  

电脑，Windows 11 专业版 23H2

  * 

    
    
    https://github.com/JiaoSuInfoSec/JiaoSuInfoSec_T00ls_Win11

  

软件：  

Yakit，v1.4.6-0116

  * 

    
    
    https://yaklang.com/

node，  v24.12.0

  * 

    
    
    https://nodejs.org/zh-cn/download

inspector，0.18.0

  * 

    
    
    https://github.com/modelcontextprotocol/inspector

trae  ，  3.3.21

  * 

    
    
    https://www.trae.cn/

chrome-devtools-mcp，0.13.0

  * 

    
    
    https://github.com/ChromeDevTools/chrome-devtools-mcp

  

  

  

02

—  

  

Yak Mcp配置

  

  

1、Yakit免配置启动-更多参数

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8MIhRIWPY1a816Q8SIoUG0V2hRfe3hWbCFwBxRIw67Bjz0Zjowt9vpA/640?wx_fmt=png&from=appmsg)

  

2、添加新参数，保存

  *   * 

    
    
    --remote-debugging-port9222

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8VPcF23nmUyEQBrh0vrKybbwQyiaCwYCWDialwUbZoYGfbR8LX9QXVVKw/640?wx_fmt=png&from=appmsg)

  

3、启动免配置Chrome，edge浏览器可以看到Remote Target

  * 

    
    
    edge://inspect/#devices

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8cEdv5yL7eiaX8H3S6Ir0ueVq1QSeNz5N9wW5KuMY5yEcjL4McI6rtVQ/640?wx_fmt=png&from=appmsg)

  

4、Yak Mcp

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8wiaZs8ibH6zHjQvYv3v4agUBwmSFoAvU7miaetndfNmW6cdOq7xd66E2w/640?wx_fmt=png&from=appmsg)

  

5、启用

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8JG24hCeNVebRvqKr6IMee7NSAckNMrqw7cqyyPErjBokSxRib35SQcQ/640?wx_fmt=png&from=appmsg)

  

6、启动inspector服务

  * 

    
    
    npx @modelcontextprotocol/inspector http://127.0.0.1:11432/sse

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce88VXc70d2NX6Kd63hfw5ak7ftppia6DTS2kXYvxY59gNPc0MsuialC9qA/640?wx_fmt=png&from=appmsg)

  

7、Type选择SSE，输入Yak Mcp URL，连接

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8yHfOqibqREf2pL38S1W85wRQDTAvrxcxxJ5qACkuJibKk0uLhabiaUudA/640?wx_fmt=png&from=appmsg)

  

8、Tools-List Tools

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8wicDOibibcvdu8mm5ibIlMAgsNyXo14hIh9T5OzyH8DDF2Xz0Euib37Xy9w/640?wx_fmt=png&from=appmsg)

  

9、run query_http_flow工具

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8pFwcFacFJDMPYpbYwB36Cia8bV0tVH8IibMD8Lew20qyHo9t8JZx5CwQ/640?wx_fmt=png&from=appmsg)

  

10、实时获取当前流量请求响应

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8ic6BokahHwoFzSPHVuiajV7kMT6j4EH85W8cfymLSV6ibO9nicbUCoXeGg/640?wx_fmt=png&from=appmsg)

  

  

  

03

—  

  

TRAE配置

  

11、安装  chrome-devtools-mcp服务

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8OS0U6YLK9GNf8YK48pZA4VdZOjIpGHOsrLjJH48p5UXz3EHsUEI1tQ/640?wx_fmt=png&from=appmsg)

  

12、在  trae中配置mcp服务

  *   *   *   *   * 

    
    
    {    "mcpServers": {        "yak": {            "command": "npx",            "args": [                "-y",                "mcp-remote",                "http://127.0.0.1:11432/sse"            ],            "env": {},            "disabled": false        },        "Chrome DevTools MCP": {            "command": "npx",            "args": [                "-y",                "chrome-devtools-mcp@latest",                "--browserUrl",                "http://127.0.0.1:9222"            ],            "env": {},            "fromGalleryId": "byted-m-volcengine.chrome-devtools-mcp"        }    }}

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8efkdkzOVsSz4qlzSTt1IEJns3AoNBRYqeH0Dde7k17p1XsdRaicVeyw/640?wx_fmt=png&from=appmsg)

  

13、尝试自动登录成功

  * 

    
    
    使用Chrome DevTools MCP调试--remote-debugging-port 9222，当前进程正在浏览 http://192.168.0.112/pikachu/vul/burteforce/bf_form.php ，识别登录表单并且使用账号密码admin/123456登录

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8M5bwL0OR5NtLkYo5vJXVBiaHGQykAmsYGKFlaliaDYq2sD1ibCncoNDOw/640?wx_fmt=png&from=appmsg)

  

14、  调用yak mcp的query_http_flow工具

  * 

    
    
    调用yak mcp的query_http_flow工具找到刚才login success的数据包，保存请求和响应数据包到C:\Users\Administrator\Desktop\trae\1.txt

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8fKLtmS9hweiaFsEXbPrXRQcrsIcv1XibRsUgy3AX3oXSGlFzVL68X0ag/640?wx_fmt=png&from=appmsg)

  

15、与实际数据包一致

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFvynR70vBZljUJBOhDS9Ce8IMUxcAADQvxrKtb6Wf44brz5iaE73n7ibX4RCePK5GiaauN8Lp3Iv562g/640?wx_fmt=png&from=appmsg)

  

  

预览时标签不可点

阅读









****



****



****





__









