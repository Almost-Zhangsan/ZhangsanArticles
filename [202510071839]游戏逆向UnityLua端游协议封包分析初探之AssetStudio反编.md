![cover_image](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFtY5w8Qw1ECwgXkK2n8XGpAcjuvTMkEfXSc1IJdaUJKPFra2qH1IqiaPo7byE2FDYGgSvrvC4V9bCg/0?wx_fmt=jpeg)

#  【游戏逆向】Unity+Lua端游协议封包分析初探之AssetStudio反编译Lua

原创  挖个洞先  挖个洞先  [ 挖个洞先 ](javascript:void\(0\);)

_2025年10月07日 18:39_ __ _ _ _ _ _ 北京  _

在小说阅读器读本章

去阅读

** ** ** “  ** 从来没有一只耳朵被嘴巴真正的说服。——《我的团长我的团》E29  ** ”  ** ** **  

  

  

  

  

  

01

—

  

  

环境版本

  

环境：  

电脑，Windows 11 专业版 23H2

  * 

    
    
    https://github.com/JiaoSuInfoSec/JiaoSuInfoSec_T00ls_Win11

  

软件：  

dnSpy  ，  6.1.8

  * 

    
    
    https://github.com/dnSpy/dnSpy/releases

  

AssetStudio，0.16.47

  * 

    
    
    https://github.com/Perfare/AssetStudio/releases

WinsockPacketEditor，2.0.0.23

  * 

    
    
     https://github.com/x-nas/WinsockPacketEditor

  

  

  

  

  

02

—  

  

操作步骤

  

  

1、  端游目录中发现Assembly-CSharp.dll，判断为Unity引擎

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFswaUZCpiblx9F3VksZcaaPoGicOU5W54b9dxjDDPNxQCK2vwag2XKUsRLHibVPibq3XYOqarichVyXSJA/640?wx_fmt=png&from=appmsg)

  

2、  使用dnSpy反编译Assembly-CSharp.dll，看到LuaInterface判断业务逻辑都在Lua

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFswaUZCpiblx9F3VksZcaaPo48YQ68I9QV4VxbzIYB5KAqampEElcsiawZhp2PBmXXUZ6MxS3AcmFPA/640?wx_fmt=png&from=appmsg)

  

3、  搜索Lua关键字定位到lua目录，看到protocol关键字判断为协议处理，使用010 Editor查看文件头为UnityFS未加密

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtY5w8Qw1ECwgXkK2n8XGpAA9sEnpIduDXODpjSMeqbrVoNMoEP8hGohBz8yIV6Rudzibptx2CYv9g/640?wx_fmt=png&from=appmsg)

  

4、  使用AssetStudio反编译lua目录，看到lua代码

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFswaUZCpiblx9F3VksZcaaPoAHBDiaNkQgHR6CicIQT3juByPqOpeZEr5N9iblmqQ4A4gKMEyYaPYviaPQ/640?wx_fmt=png&from=appmsg)

  

5、世界频道查看玩家资料，抓包，这个游戏不涉及多进程之间的通信，过滤掉127的ip

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFswaUZCpiblx9F3VksZcaaPo0Y1kneHDHkYYvOOibpr3BGtd9Uozol49DIUclrKiaTMcyJDSThOtCuow/640?wx_fmt=png&from=appmsg)

  

6、  分析1722长度接收包头和包体，协议id为1412

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFswaUZCpiblx9F3VksZcaaPo7WdKVAOEQ7eTticwbKrgXRaUyW5j3GIXQNNhLskdzKdyN5qO1VFCDWw/640?wx_fmt=png&from=appmsg)

  

7、  玩家昵称赶路人编码后在封包中搜索到结果，说明未加密

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFswaUZCpiblx9F3VksZcaaPoYSxYyEoriciau2WQY1Y7GpBz2zvg2XiakkyicgeI5AeKngh1QCx2krFYXQ/640?wx_fmt=png&from=appmsg)

  

8、protocol中搜索1412协议id，定位到

SCGetRoleBaseInfoAck:Decode()查询玩家信息返回函数，之后可以根据参数构造数据包测试

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFswaUZCpiblx9F3VksZcaaPoO36mCfFshyydd5qehqL40PLadia1TS0BsldTSHXdDp4iaiaJJcD6aS6bg/640?wx_fmt=png&from=appmsg)

  

9、  记录坐骑功能  发包  ，可以重放

  *   * 

    
    
    上马，08 00 00 00 8E 12 00 00 01 00 00 00下马，08 00 00 00 8E 12 00 00 00 00 00 00

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtY5w8Qw1ECwgXkK2n8XGpA1eSAiceYyroYqbLT3YHsUs9yHaXepJDdCJMsDGvmzIuTVhykic8e2UibA/640?wx_fmt=png&from=appmsg)  

10、协议号8E 12 00 00转为十进制是  4750，lua代码中搜索定位到坐骑函数CSGoonMount

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFtY5w8Qw1ECwgXkK2n8XGpAjTFXaz9x4icfF2eMFOU4VjDOW7v2g6jShNbhHr7D4b7ibtvo9EqxZT8g/640?wx_fmt=png&from=appmsg)

  

  

  

  

  

  

预览时标签不可点

阅读









****



****



****





__









