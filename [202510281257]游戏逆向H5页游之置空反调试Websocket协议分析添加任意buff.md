![cover_image](https://mmbiz.qpic.cn/mmbiz_jpg/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3ThZ18pUw3ZU49adBbhrXxOYrzfrvg1kiaxLicpp6moLI5nAHWH30mX6Cg/0?wx_fmt=jpeg)

#  【游戏逆向】H5页游之置空反调试+Websocket协议分析+添加任意buff

原创  挖个洞先  挖个洞先  [ 挖个洞先 ](javascript:void\(0\);)

_2025年10月28日 12:57_ __ _ _ _ _ _ 北京  _

在小说阅读器读本章

去阅读

** ** ** “  ** 如果黑洞能吞下一百亿个太阳，我就是一百亿零一。

不可能这三个字，你说的太多啦！《星游记》S1E05 ”  ** **  

  

  

  

  

  

01

—

  

  

环境版本

  

环境：

电脑，Windows 11 专业版 23H2

  * 

    
    
    https://github.com/JiaoSuInfoSec/JiaoSuInfoSec_T00ls_Win11

  

软件：

Chrome，  141.0.7390.77

  * 

    
    
    https://www.google.com/intl/zh-CN/chrome/

  

  

  

02

—  

  

操作步骤

  

  

1、  页面右键，F12都没有反应，在地址栏中F12开启控制台触发debugger

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3TmDrj6CzCLQgH85GImDNAxOGlKf1IrEUqFLHdDErqNwssBlyvC5wibZg/640?wx_fmt=png&from=appmsg)

  

2、  跟调用堆栈到doCheck，可以看到屏蔽 F12，屏蔽ctrl+shift+i，自定义右键

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3TYdyeMCjmrBG4C2vDjdNUYZohEovyib7RomxjAOFeyAUK9Jfr8W2bZbA/640?wx_fmt=png&from=appmsg)

  

3、  Sources-Overrides，新建目录，置空disableTools.js

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3TLDR4zYRIS3lB1qBBFvChwn0IEeZ8CehSDjFWCBQ1eia8lFlpiaINI93A/640?wx_fmt=png&from=appmsg)

  

4、  还有一个反调试，调用堆栈跟进去置空

AntiindulgenceDisableTools.js，正常进入页面

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3TyUQgjatc2HLMCUaKQiazUcaFcw2TSic7wYAHpAW31ttib6n2q6bQk9j3g/640?wx_fmt=png&from=appmsg)

  

5、  从日志和Fetch/XHR中可以看到cocos游戏引擎特征，Websocket协议

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3T9evPib7dJXo0lRwKfwU2C1LseDq1Nv51cCZS6k93gTyylULghOXYxvg/640?wx_fmt=png&from=appmsg)

  

6、  日志看到加buff关键字，跟进去断点

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3TI87lE3Gvf2cHaLAMs7ibJqibdzAOBjIMZSmmhaoqNEIC29jg5TRbkSfA/640?wx_fmt=png&from=appmsg)

  

7、  进入addBuff函数断点，看到t就是之前传入的buff值2000802，调用findById可以看到name: '无敌', text:
'身体虚无不受任何攻击，持续∞秒'，结合游戏逻辑2000802代表角色出生的一段无敌时间

  *   * 

    
    
    this.mGameLogic.mPlayers[0][f].addBuffdataApi.buff.findById(t)

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3TqMDxRUTdVTgjaoXYxZXj7HmS1sOZ3EEicfptINhicrhGrpGXBgONcg1A/640?wx_fmt=png&from=appmsg)

  

8、  输出dataApi.buff复制出来，可以看到无敌有多种buff，当前的2000802应该是新手引导的无限时间无敌，其余无敌buff都只能持续几秒

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3T68uVyvYBIpbUriceJRSuuYtJXV8h4ITcic5iaMQs33DwdLnJCrdtvQa2A/640?wx_fmt=png&from=appmsg)

  

9、  从dataApi.buff选择一个明显的buff比如13000701护盾，导出玩家对象到全局，然后调用addBuff函数传入100个

  *   * 

    
    
    window.myPlayer = this.mGameLogic.mPlayers[0][f];myPlayer.addBuff(13000701, null, 100);

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3T7ic4eICPfCRTFErnKiawwAJibh2sR3rLM8SR2ibOzsoRZlXrxU2lJiaFzdA/640?wx_fmt=png&from=appmsg)

  

10、  可以看到每次只能增加35护盾，  调用其他护盾buff可以继续增加护盾，还可以加特效，  让小怪打一下不掉血只掉护盾

![](https://mmbiz.qpic.cn/mmbiz_png/l0h9T8I4fFviasYc6TrUfYeQF53iarvs3TO37erKeY5xC36ApLkT8HX1BshHWp0DVVPcoGgVX3URkEmup3tEOJOQ/640?wx_fmt=png&from=appmsg)

  

  

  

  

  

  

  

  

  

预览时标签不可点

阅读









****



****



****





__









