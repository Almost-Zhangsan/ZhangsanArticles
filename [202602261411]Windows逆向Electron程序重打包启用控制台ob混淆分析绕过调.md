![cover_image](https://mmbiz.qpic.cn/mmbiz_jpg/vRTpz13XcL8lMvqxZDiaT8sqmVM3nMOHcTXwbs9HlgdJb3uTiamf7wib3iawzjibrgtdRUNCWrs68HFpkje2uaatar3O7YE3XRHRfvrnSbdhRIGI/0?wx_fmt=jpeg)

#  【Windows逆向】Electron程序重打包启用控制台+ob混淆分析+绕过调试检测

原创  挖个洞先  挖个洞先  [ 挖个洞先 ](javascript:void\(0\);)

_2026年02月26日 14:11_ __ _ _ _ _ _ 北京  _

在小说阅读器读本章

去阅读

** ** ** “  ** “就算你是它最初的主人，可不过是短命蜉蝣的你，哪能抵得过我们六生五世的强命？”

“强大的命运吸引着因果，可星火燎原，无数渺小的集合所蕴含的命运，就是无限因果，就是此刻彼时之人。”

——《日月同错》67回  ** ”  ** ** **  

  

  

  

  

  

01

—

  

  

环境版本

  

环境：  

Windows 11 专业版 23H2

  * 

    
    
    https://github.com/JiaoSuInfoSec/JiaoSuInfoSec_T00ls_Win11

  

软件：

VScode，1.109.3

  * 

    
    
    https://code.visualstudio.com/download

npm，  11.8.0

  * 

    
    
    https://nodejs.org/zh-cn/download

  

  

02

—  

  

操作步骤

  

  

1、  exe加上参数--remote-debugging-port打开程序失败，日志中有security关键字

  * 

    
    
    Remote debugging is not allowed,  runWithDebug: --remote-debugging-port

![](https://mmbiz.qpic.cn/mmbiz_png/vRTpz13XcLibQBorfYylLhIDL5b1ThWuYxZL4jT58gYx8zwLAMYs0ZibK7GPh9BmR46qvy0cAFoQVtaI4Wo1CTKVsrauzGRJraMhTTAztY87A/640?wx_fmt=png&from=appmsg)

  

2、  安装asar

  * 

    
    
    npm i -g asar

![](https://mmbiz.qpic.cn/mmbiz_png/vRTpz13XcL956GBto2jtA6ib97iauuqOBrjlcO2ofibt33Ft00RbiaKabAVJBYqAFLrrX7vnDLgm1HNiaYcgOS7AQoBfjakxF1Hibb9sY8PHiaC0jM/640?wx_fmt=png&from=appmsg)

  

3、  进入resources目录，备份app.asar

  * 

    
    
    copy app.asar app.asar.bak

![](https://mmbiz.qpic.cn/mmbiz_png/vRTpz13XcLibiaOjibMPVtYFbL8kX3At50QZEILfPlluXDJMkHa6l12oBCyRHpWdEia8VpjcW2UHhiaIic0TX1FEWENjOyTSScG4SFZaDCsdf6fU8/640?wx_fmt=png&from=appmsg)

  

4、  解包 app.asar

  *   * 

    
    
    if (Test-Path .\app_extracted) { Remove-Item -Recurse -Force .\app_extracted }asar extract app.asar app_extracted

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcLicbiaDrExpsl6iaJEicVJu0tsOU5hKNETK6yuzxG94IfB5uWbBY5ROMDibIcdIt9T0icEAYAIpOZyBseJlYKHuibmnGMBBw49FUEApv4/640?wx_fmt=png&from=appmsg)

  

5、  \app_extracted\public\electron\config\config.default.js中

webPreferences添加devTools: !![]

![]是false，!![]是true

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcL8ibuXDPFcWToPeZ1NmLJhLnHrET8ud0apjllWN93teYhK98y3aBfT1h1wvlxQMAbIoVtafngCeQzAwMhfdN4q8DiadWT7TYJE2g/640?wx_fmt=png&from=appmsg)

  

6、  config.default.js中openDevTools: ![]改为openDevTools: !![]

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcL9c9niaw8VibuKxLHiboUKSQLFG3neyKuYSQicq6icKgeoUx5Vu7uibsa7YicgiaEOmvy0U3s4XPtIjOicBGUL2JZtqRGAD6v9jibGbQ8NiaY/640?wx_fmt=png&from=appmsg)

  

7、  config.prod.js中openDevTools: ![]改为openDevTools: !![]

![](https://mmbiz.qpic.cn/mmbiz_png/vRTpz13XcLiblLQHXwGibvbx0SzoDx5brmNpBArrVSELJzvygf1t2dzCIpsXKRLpfMnJlKceSSWShXzSN7hDib4EOSFLbSeDoTcrfoOVibe5dGo/640?wx_fmt=png&from=appmsg)

  

8、
\app_extracted\public\electron\preload\lifecycle.js中getMainWindow()获取主窗口后赋值给_0x33e148

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcLibgqbhGWJcMZVenERpdXzsfNwklFVEOC76nnNkiaDqAtNFzCB7UD8OJeKavXbk2esVnRK21sibwLKv0tz7OYaYtVkIDs4vFVWmlE/640?wx_fmt=png&from=appmsg)

  

9、  添加代码，_0x33e148.webContents监听did-finish-load事件，在主窗口页面加载完成后自动调用
openDevTools()打开控制台

  *   *   * 

    
    
    _0x33e148["webContents"]["on"]("did-finish-load", () => {    _0x33e148["webContents"]["openDevTools"]();});

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcLibHrg7E4WTsY4jSaNRMdqjVVgVmrZLN1picXx9uenaJhEYJdKE4ogS1dAXI36xHlzOcN70AeZMMRKpLUWFbkGQzV6AC23M6icEEg/640?wx_fmt=png&from=appmsg)  

10、  \app_extracted\public\electron\service\os\security.js，_0x131e返回密文字符串数组

![](https://mmbiz.qpic.cn/mmbiz_png/vRTpz13XcLicJqkcJvhwoEibA4y0uWySECGJlxymXHgjDTEgrQahDa3OJ1eP6ibZRFicgr9xA1l2CIsEeDPBySjiaZuh7vsRQ7EMGpVOe4ibibDzkE/640?wx_fmt=png&from=appmsg)

  

11、  函数开头_0x1650有两个参数，定义_0x9c1d75拿到_0x131e()返回值

![](https://mmbiz.qpic.cn/mmbiz_png/vRTpz13XcLibswur1H7jtqYFdJCExhCUAThm0iciaf8e6icsjjbCrSlvLfCIjrnyEj3zjjM2xQyicNzrnrXyPRRYY5icOicMdX4aV6XH8LeGmp8BHQ/640?wx_fmt=png&from=appmsg)

  

12、  第一个参数_0x345e8e = _0x345e8e - 0x1c8，第二个参数_0x5cf592是密钥

_0x409c94 = _0x9c1d75[_0x345e8e]，把参数_0x345e8e做偏移后当_0x131e数组下标取值

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcLibthcjTA80vamEU9fU9DupJ3Sr4oIVumtEmkNJJm5LvHJlmgvgDnyTGccje4c420opDUANH9VSnCEbSNv6IfIpJnljaRibPBdk0/640?wx_fmt=png&from=appmsg)

  

13、  _0x1650["KdGhwJ"]未定义，初始化走_0x3ccc56解码分支base64/url处理_0x131e数组

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcLicFh5tAYB0PyOuiaJic0TtlwLYGFv12ZDYhoiaxtYSEjy3zSO217qSnUhD0kd9sMH6xPicmssaAkeXdMZMkRIWWPNBspzjrhTZr9GI/640?wx_fmt=png&from=appmsg)

  

14、然后_0x1650["KdGhwJ"] = !![]下次不走base64/url分支

解密函数_0x404485赋值给_0x1650，后面直接复用

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcLibeYqv4SEyPI3wbgZ8bfuBlhwXVhMmz0v7zOFcIzicxdibHKJDvHtzR4qQOuOMOQdrrhYFasyd240SA9uI2kiabfWx3JYvw75VibMU/640?wx_fmt=png&from=appmsg)

  

15、缓存明文，避免重复解密

_0x2a3af9 = _0x9c1d75[盐值]

_0x5a6a5f = _0x345e8e + _0x2a3af9

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcL9tsNBwDtBgX8uo7bib02GU3YKgBVy3oyEU9Boib5cHxdoiaxRx3hCzuxez0IjRjFAjh2loDuFMsFSUmUictOTzqZnsUgmIibywvLhI/640?wx_fmt=png&from=appmsg)

  

16、查询缓存，如果这个位置已经有值，直接调用不再解密。

_0x3455bd = _0x310b6a[_0x5a6a5f]

![](https://mmbiz.qpic.cn/mmbiz_png/vRTpz13XcL90jNWf9FozgHKLcpfeBnENEmwO69kCGFic8taqobeASCFm4FQicpQMiaW6HdqnYr0ZOEDuLv5DGPaGNDMZ6QCfEtd3Cx3C6oAdnk/640?wx_fmt=png&from=appmsg)

  

17、取到的密文字符串+密钥给_0x1650["SdWjpH"]也就是_0x404485解密函数得到明文

_0x409c94 = _0x1650["SdWjpH"](_0x409c94, _0x5cf592)

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcLicGaEeiaomN4m5VB2TOEWumHeLwuUEm1PAj2X89qibNibzfXqarDtnp2cMsy0QcgfAsPibTCWPH1B8PlntsfwEs0WHOhmWiaaJfvEno/640?wx_fmt=png&from=appmsg)

  

18、  还原为明文，检测到调试参数就调用quit()，那么只需要在打印日志后面return绕过argv检查逻辑

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcL83OKEHWNfe92DscFkiaDnGWr41pDgVxGviaFfMRkycpwoV00o4E8Hia1onSRAicFrYiaHjF9rKToT2wMaox6dJswvY0GXQsI4hNq28/640?wx_fmt=png&from=appmsg)

  

19、  在线网站解混淆测试，逻辑基本一致

  * 

    
    
    https://obf-io.deobfuscate.io/

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcLic9A1k2HmaKFpkoIN14lx9Mc671bnAoG0Qr0Y3vUEnER1PuRdZ4jSjy6FULtveGTJ1ZJk6hZbm2MP00FxhWiablHnrc2yiayE0Hk/640?wx_fmt=png&from=appmsg)

  *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   *   * 

    
    
    "use strict";const {  logger} = require("ee-core/log");const {  app: electronApp} = require("electron");class SecurityService {  ["create"]() {    logger.info("[security] load");    const _0x1ca79f = process.argv.find(function (_0x234380) {      let _0x2f1b78 = _0x234380.includes("--inspect") || _0x234380.includes("--inspect-brk") || _0x234380.includes("--remote-debugging-port");      return _0x2f1b78;    });    if (_0x1ca79f) {      logger.error("[error] Remote debugging is not allowed,  runWithDebug:", _0x1ca79f);      electronApp.quit();    }  }}SecurityService.toString = () => "[class SecurityService]";module.exports = {  securityService: new SecurityService()};

  

20、  回到security.js中在logger后面return

![](https://mmbiz.qpic.cn/mmbiz_png/vRTpz13XcL8OEXJiaVxZkuf4AE0ciajFTpA1gf3hVskcJ64U9XTaX2JI20NViaahUGH8a9Pk7DibOwGaXJXS8RqKRsNhRqIs7ryOR4xxRLyZTLc/640?wx_fmt=png&from=appmsg)

  

21、  重打包

  * 

    
    
    asar pack app_extracted app.asar

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcLibwibHVeIK7V4Sew6duNgmgQUTxqlBSFuS1zuUdhP5X4ajFu5O58WUKUk7kFYvic3JcN2wAmhmJ71dmIIPusfI597icPjEHUFwLT0/640?wx_fmt=png&from=appmsg)

  

22、  成功开启控制台

![](https://mmbiz.qpic.cn/sz_mmbiz_png/vRTpz13XcLibh06ica1QJvbMrTpkpUmYkbFn1oP9TLJhhJBSGS6Btyl9xD28MgOTib9rtsjbW8AOqapGKYIZ5HjH6v45U4UEEUh4SA6bxYkubU/640?wx_fmt=png&from=appmsg)

  

  

预览时标签不可点

阅读

修改于









****



****



****





__









