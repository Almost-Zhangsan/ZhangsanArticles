![cover_image](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFsc2DyjhlZibDEFhLq3Vj51bS1egz71Xgk4RCpXy5OA3sVqefUcViaJ17bw3a3VAGp0ruzN0Ufuc9LQ/0?wx_fmt=jpeg)

#  【银行逆向百例】06小程序逆向之WeChatOpenDevTools-Python开启Devtools+跟踪调用堆栈

原创  挖个洞先  挖个洞先  [ 挖个洞先 ](javascript:void\(0\);)

_2025年05月29日 18:24_ __ _ _ _ _ _ 北京  _

在小说阅读器读本章

去阅读

** ** ** “  ** 说不定我是为了跟你相遇才彷徨了一万几千年。——《JOJO的奇妙冒险》S1E23  ** ”  ** ** **  

  

  

  

  

  

01

—

  

  

环境版本

  

环境：

电脑，Windows 10 专业版 23H2

  

软件：

微信，Windows 3.9.10.19

WeChatOpenDevTools-Python，0.3.2

  

  

02

—  

  

操作步骤

  

  

1、下载安装v3.9.10.19版本微信

  * 

    
    
    https://github.com/tom-snow/wechat-windows-versions/releases/tag/v3.9.10.19

  

2、下载安装0.3.2版本

WeChatOpenDevTools-Python

  * 

    
    
    https://github.com/JaveleyQAQ/WeChatOpenDevTools-Python/releases/tag/0.3.2

  

3、请求响应加密

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsRqiaKQTCnw8rDBzMZsNIcymfNTp6kKpicjfaXwicfdlOyanLqgFR02u2Tdic1jQs2GE6Cib3Z38D4ujQ/640?wx_fmt=png&from=appmsg)

  

4、注入微信

  * 

    
    
    WechatOpenDevTools-Python.exe -x

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsRqiaKQTCnw8rDBzMZsNIcyI97jnGRlcJlUKXdAtbtG1ZRhl5Dz4riaN9l3HlSnicJ3Wo01o1nFMTag/640?wx_fmt=png&from=appmsg)

  

5、出现DevTools

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsRqiaKQTCnw8rDBzMZsNIcynW0CMbO2Q2rn0w6yicSiaicwZXJrxW89FZp0tiaXWqvlU2iaQp4Idk8vU8Q/640?wx_fmt=png&from=appmsg)

  

  

03

—  

  

请求分析

  

  

6、Network-Fetch/XHR，点击Initiator查看请求的调用堆栈

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsc2DyjhlZibDEFhLq3Vj51bLDPreuJkdkUCv5tUSSadI8I6w5PiayDW2j4J2GVpKBs9Za4UdZReRLg/640?wx_fmt=png&from=appmsg)

  

7、从调用栈顶部开始逐步向下看，第一个堆栈断点查看h为密文

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsc2DyjhlZibDEFhLq3Vj51beqvyc1nPbOr9YMDE3NuFjuek40AQME7QXdCK8ZmpyTsjZMGmPoZOgw/640?wx_fmt=png&from=appmsg)

  

8、从上往下依次点击堆栈请求，跟到这一步发现n为密文，e.data为明文

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsc2DyjhlZibDEFhLq3Vj51bpFZoNSic8PHIunPE1xibRHKu5cicjdeia0iafictQ0bP0libRKyibutoXO1daA/640?wx_fmt=png&from=appmsg)

  

9、定位到加密函数l，n是明文，f是随机生成密钥

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsc2DyjhlZibDEFhLq3Vj51bPk1C0tqOos5FncrEr11ylhIeULs39jCCamib5qwWWYmHjnic1R2NNMxQ/640?wx_fmt=png&from=appmsg)

  

10、进到l函数内部，断点

encryptData_ECB，t中包含搜索关键字

name=支行，h即返回的加密结果

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsc2DyjhlZibDEFhLq3Vj51bY1rgWRia1eEOpfQaeZNgbHRwzicj5NicfdQPxCo7IoWkES4Azb1AoWoIA/640?wx_fmt=png&from=appmsg)

  

11、对比网络请求一致

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsc2DyjhlZibDEFhLq3Vj51bicDBXoP2ib0x8O7dD1SNKYGicl1LZfQQA5VSI02FXO8hrbTl0ap8Gpszg/640?wx_fmt=png&from=appmsg)

  

  

  

04

—  

  

响应分析

  

  

  

12、发现s.decryptData_ECB即为解密方法，i为密文，s为随机密钥

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsc2DyjhlZibDEFhLq3Vj51bzPmgcOMuqKQXhpMTnYGn6ByBb1NVsr3oo646fbCKMvmNzGdGhcOOnA/640?wx_fmt=png&from=appmsg)

  

13、先在加密处断点拿到随机密钥

  * 

    
    
    n._k_='LmjIbxGOGdz5jPhO'

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsc2DyjhlZibDEFhLq3Vj51barryaXbGuvibqA3gPXsoZRAxbD3hQQiartCG8xTrmZBBYCIicSiaHScIOw/640?wx_fmt=png&from=appmsg)

  

14、再断点解密对比密钥一致，也就是说加密时生成随机密钥，拼接密钥和密文o+h请求服务器，服务器返回密文响应，然后使用加密时的随机密钥进行解密

  * 

    
    
    s=n._k_='LmjIbxGOGdz5jPhO'

  

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFsc2DyjhlZibDEFhLq3Vj51blzic40wLDFJqicM6TaQ3aA0aCe7aWia3NkVddVxVFIYmLNtuyhQg7KrfQ/640?wx_fmt=png&from=appmsg)

  

  

  

  

  

  

  

  

  

  

  

预览时标签不可点

阅读

修改于









****



****



****





__









