# Featured APIs

[Top]([EN]Table-of-content)
 | [en]([EN]Featured-APIs) 
 | [zh-cn]([CN]Featured-APIs) 
 | [ja-jp]([JP]Featured-APIs)

由于我上要供职于一间七夕都要做成狗的公司, 下要饲养一群萌到哭的师弟妹,
(以上都是废话)
所以维护工作只能采取哪里不会点哪里的方式进行...

所以我非常, 非常, 非常乐意接受 PR !!!  
另外您也可以参与 [feature vote](https://github.com/cuter44/wxpay-sdk/labels/feature%20vote), 我会认真考虑的.

This is the list of featured API, which is indicating that this project is far from FC.
So it is very very appericated to submit a feature patch/PR. Or if you really want some feature, you can pump or a [feature vote](https://github.com/cuter44/wxpay-sdk/labels/feature%20vote) in issue tracking.

## wxpay/微信支付

### 公众号支付

  * 统一下单 [wxdoc↗](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_1) [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxpay/reqs/UnifiedOrder.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxpay/reqs/UnifiedOrder.java)
    * JSAPI [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxpay/reqs/JSAPIUnifiedOrder.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-pay.jsp)
  * 查询订单 [wxdoc↗](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_2) [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxpay/reqs/OrderQuery.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxpay/reqs/OrderQuery.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-order-query.jsp)
  * 关闭订单 [wxdoc↗](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_3) not-yet
  * 申请退款 [wxdoc↗](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_4) [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxpay/reqs/Refund.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxpay/reqs/Refund.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-refund.jsp)
  * 查询退款 [wxdoc↗](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_5) [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxpay/reqs/RefundQuery.html) [src](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxpay/reqs/RefundQuery.html) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-refund-query.jsp)
  * 下载对账单 [wxdoc↗](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_6) not-yet
  * 支付结果通知 [wxdoc↗](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_7) [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxpay/servlet/WxpayNotifyGatewayServlet.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxpay/servlet/WxpayNotifyGatewayServlet.java)
  * 测速上报 [wxdoc↗](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_8not-yet) not-yet

## wxmp/微信公众号功能

2016-03-25: 微信更新了其wiki系统, 以下列出的微信官方文档链接可能

#### 获取接口调用凭据

  * 获取access_token [wxdoc↗](http://mp.weixin.qq.com/wiki/11/0e4b294685f817b95cbed85ba5e82b8f.html) [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/TokenClientCredential.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/TokenClientCredential.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-client-credential.jsp)
  * 获取微信服务器IP地址 [wxdoc↗](http://mp.weixin.qq.com/wiki/0/2ad4b6bfd29f30f71d39616c2a0fcedc.html) not-yet

#### 发送消息

  * 被动回复消息 [wxdoc↗](http://mp.weixin.qq.com/wiki/1/70a29afed17f56d537c833f89be979c9.html) 参见 [wxmsg/微信消息](#wxmsg/微信消息)
  * 客服接口 [wxdoc↗](http://mp.weixin.qq.com/wiki/1/70a29afed17f56d537c833f89be979c9.html)
    * 客服帐号管理 
      * 添加客服帐号 not-yet
      * 修改客服帐号 not-yet
      * 删除客服帐号 not-yet
      * 设置客服帐号的头像 not-yet
      * 获取所有客服账号 not-yet
    * 客服接口-发消息 [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/MessageCustomSend.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/MessageCustomSend.java)
      * 发送文本消息 [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/MessageCustomSendText.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/MessageCustomSendText.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-send-text.jsp)
      * 发送图片消息 [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/MessageCustomSendImage.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/MessageCustomSendImage.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-send-image.jsp)
      * 发送语音消息 not-yet 
      * 发送视频消息 not-yet 
      * 发送音乐消息 not-yet 
      * 发送图文消息 not-yet
      * 发送卡券 not-yet
  * 群发接口 [wxdoc↗](http://mp.weixin.qq.com/wiki/15/5380a4e6f02f2ffdc7981a8ed7a40753.html) not-yet
  * 模板消息接口 [wxdoc↗]() not-yet
  * 获取自动回复规则 [wxdoc↗]() not-yet

#### 素材管理

  * 新增临时素材 [wxdoc↗](http://mp.weixin.qq.com/wiki/5/963fc70b80dc75483a271298a76a8d59.html) [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/MediaUpload.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/MediaUpload.java)
    * image [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/MediaUploadImage.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/MediaUploadImage.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-upload-image.jsp)
    * voice not-yet 
    * video not-yet 
    * thumb not-yet 
  * 获取临时素材 not-yet 
  * 新增永久素材 not-yet 
  * 获取永久素材 not-yet 
  * 删除永久素材 not-yet 
  * 修改永久图文素材 not-yet 
  * 获取素材总数 not-yet 
  * 获取素材列表 not-yet 


#### 用户管理

  * 用户分组管理 [wxdoc↗](http://mp.weixin.qq.com/wiki/0/56d992c605a97245eb7e617854b169fc.html) 
    * 创建分组 [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/GroupsCreate.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/GroupsCreate.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-groups-create.jsp)
    * 查询所有分组 [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/GroupsGet.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/GroupsGet.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-groups-get.jsp)
    * 查询用户所在分组 not-yet
    * 修改分组名 not-yet
    * 移动用户分组 abandoned
    * 批量移动用户分组 [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/GroupsMembersBatchupdate.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/GroupsMembersBatchupdate.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-groups-members-move.jsp)
    * 删除分组 [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/GroupsDelete.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/GroupsDelete.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-groups-get.jsp)
  * 设置用户备注名 [wxdoc↗](http://mp.weixin.qq.com/wiki/1/4a566d20d67def0b3c1afc55121d2419.html) not-yet
  * 获取用户基本信息(UnionID机制) [wxdoc↗](http://mp.weixin.qq.com/wiki/14/bb5031008f1494a59c6f71fa0f319c66.html)
    * 获取用户基本信息 [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/UserInfo.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/UserInfo.java) 
    * 批量获取用户基本信息 not-yet
  * 获取用户列表 [wxdoc↗](http://mp.weixin.qq.com/wiki/0/d0e07720fc711c02a3eab6ec33054804.html) not-yet
  * 获取用户地理位置 [wxdoc↗](http://mp.weixin.qq.com/wiki/8/1b86529d05db9f960e48c3c7ca5be288.html) 参见 [wxmsg/微信消息](#wxmsg/微信消息)
  * 网页授权获取用户基本信息 [wxdoc↗](http://mp.weixin.qq.com/wiki/17/c0f37d5704f0b64713d5d2c37b468d75.html) 
    * OAuth2 Authorize [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/Oauth2Authorize.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/Oauth2Authorize.java) 
    * OAuth2 Access Token [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/SnsOAuthAccessToken.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/SnsOAuthAccessToken.java) 
    * OAuth2 Refresh Token not-yet
    * SNS API User Info [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/SnsUserinfo.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/SnsUserinfo.java) 


#### 自定义菜单管理

  * 自定义菜单创建接口 [wxdoc↗](http://mp.weixin.qq.com/wiki/13/43de8269be54a0a6f64413e4dfa94f39.html) [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/MenuCreate.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/MenuCreate.java)  [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-menu-create.jsp)
  * 自定义菜单查询接口 [wxdoc↗](http://mp.weixin.qq.com/wiki/16/ff9b7b85220e1396ffa16794a9d95adc.html) [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/MenuGet.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/MenuGet.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-menu-get.jsp)
  * 自定义菜单删除接口 [wxdoc↗](http://mp.weixin.qq.com/wiki/16/8ed41ba931e4845844ad6d1eeb8060c8.html) not-yet
  * 自定义菜单事件推送 [wxdoc↗](http://mp.weixin.qq.com/wiki/9/981d772286d10d153a3dc4286c1ee5b5.html) not-yet
  * 获取自定义菜单配置接口 [wxdoc↗](http://mp.weixin.qq.com/wiki/17/4dc4b0514fdad7a5fbbd477aa9aab5ed.html) not-yet


#### 帐号管理

  * 生成带参数的二维码 [wxdoc↗](http://mp.weixin.qq.com/wiki/13/43de8269be54a0a6f64413e4dfa94f39.html) 
    * 创建二维码ticket [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/QrcodeCreate.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/QrcodeCreate.java)  [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-qrcode-create.jsp)
    * 通过ticket换取二维码 [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/Showqrcode.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/Showqrcode.java)   
  * 长链接转短链接接口 [wxdoc↗](http://mp.weixin.qq.com/wiki/10/165c9b15eddcfbd8699ac12b0bd89ae6.html) not-yet
  * 微信认证事件推送 [wxdoc↗](http://mp.weixin.qq.com/wiki/1/7f81dec16b801b34629091094c099439.html) 参见 [wxmsg/微信消息](#wxmsg/微信消息)
  
#### 数据统计接口 
  
  All not yet supported.

#### 数据JS-SDK
  
  * JS-API Ticket [wxdoc↗](http://mp.weixin.qq.com/wiki/7/aaa137b55fb2e0456bf8dd9148dd613f.html#.E9.99.84.E5.BD.951-JS-SDK.E4.BD.BF.E7.94.A8.E6.9D.83.E9.99.90.E7.AD.BE.E5.90.8D.E7.AE.97.E6.B3.95) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/JSSDKGetticket.java)
  
  All not yet supported.

#### 微信小店接口

  All not yet supported.

#### 微信卡券接口

  All not yet supported.

#### 微信门店接口

  All not yet supported.

#### 微信智能接口

  All not yet supported.

#### 设备功能介绍

  All not yet supported.

#### 多客服功能

  All not yet supported.
  For event type support, refer to [wxmsg/微信消息](#wxmsg/微信消息)

#### 摇一摇周边

  All not yet supported.

#### 微信连Wi-Fi

  All not yet supported.

## wxmsg/微信消息

  The message/event mechanism is intergrated into a seperated sub-system. But sharing the same set of config file.
  Here is a quick list for supported msg/reply type. For how this mechanism works, you have to refer another wiki page (still TODO).

#### msg/消息
  
  [wxdoc↗](http://mp.weixin.qq.com/wiki/10/79502792eef98d6e0c6e1739da387346.html)
  
  * text MsgText [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/MsgText.java)
  * image MsgImage [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/MsgImage.java)
  * voice MsgVoice [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/MsgVoice.java)
  * video MsgVideo [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/MsgVideo.java)
  * shortvideo MsgShortvideo [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/MsgShortvideo.java)
  * location MsgLocation [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/MsgLocation.java)
  * link MsgLink [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/MsgLink.java)
  * event EventBase [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/EventBase.java)

  Besides these, unrecognized msgs will fall into the artificial category: 

  * UNKNOWN MsgBase [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/MsgBase.java)

#### event/事件

  [wxdoc↗](http://mp.weixin.qq.com/wiki/2/5baf56ce4947d35003b86a9805634b1e.html)

  * subscribe EventSubscribe [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/EventSubscribe.java)
  * unsubscribe EventUnsubscribe [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/EventUnsubscribe.java)
  * SCAN EventScan [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/EventScan.java)
  * LOCATION EventLocation [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/EventLocation.java)
  * CLICK EventClick [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/EventClick.java)
  * VIEW EventView [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/EventView.java)

  Besides these, unrecognized events (including those mentioned in wxmp/微信公众号功能) will fall into the artificial category: 

  * UNKNOWN MsgBase [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/msg/EventBase.java)

#### reply/回复

  [wxdoc↗](http://mp.weixin.qq.com/wiki/14/89b871b5466b19b3efa4ada8e577d45e.html)

  * success ReplySuccess [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/reply/ReplySuccess.java)
  * text ReplyText [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/reply/ReplyText.java)
  * image ReplyImage [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/reply/ReplyImage.java)
  * voice ReplyVoice [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/reply/ReplyVoice.java)
  * video ReplyVideo [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/reply/ReplyVideo.java)
  * music ReplyMusic [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmsg/reply/ReplyMusic.java)
  * news not-yet

#### 消息加解密

  Cryptograph is not yet supported.

## wxcp/企业号功能

  Currently only few API is supported:

#### 建立连接

  * 获取AccessToken [wxdoc↗](http://qydev.weixin.qq.com/wiki/index.php?title=%E4%B8%BB%E5%8A%A8%E8%B0%83%E7%94%A8) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxcp/reqs/Gettoken.java)

#### 身份验证接口

  * OAuth 验证接口 [wxdoc↗](http://qydev.weixin.qq.com/wiki/index.php?title=%E4%B8%BB%E5%8A%A8%E8%B0%83%E7%94%A8) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-userid-openid.jsp)
    * 企业获取code [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxcp/reqs/Oauth2Authorize.java)
    * 根据code获取成员信息 [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxcp/reqs/Getuserinfo.java)
  * Userid与openid互换接口 [wxdoc↗](http://qydev.weixin.qq.com/wiki/index.php?title=Userid%E4%B8%8Eopenid%E4%BA%92%E6%8D%A2%E6%8E%A5%E5%8F%A3)
    * userid转换成openid接口 [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxcp/reqs/ConvertToOpenid.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-userid-openid.jsp)

#### 微信JS-SDK说明文档
  
  * JS-API Ticket [wxdoc↗](http://qydev.weixin.qq.com/wiki/index.php?title=%E5%BE%AE%E4%BF%A1JS-SDK%E6%8E%A5%E5%8F%A3#.E9.99.84.E5.BD.951-JS-SDK.E4.BD.BF.E7.94.A8.E6.9D.83.E9.99.90.E7.AD.BE.E5.90.8D.E7.AE.97.E6.B3.95) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxcp/reqs/GetJsapiTicket.java)