# Featured APIs

[Top]([EN]Table-of-content)
 | [en]([EN]Featured-APIs) 
 | [zh-cn]([CN]Featured-APIs) 
 | [ja-jp]([JP]Featured-APIs)

由于我上要供职于一间七夕都要做成狗的公司, 下要饲养一群萌到哭的师弟妹,
(以上都是废话)
所以维护工作只能采取哪里不会点哪里的方式进行...

所以我非常, 非常, 非常乐意接受 PR !!!  
另外您也可以发 ISSUE 建议我先点哪里, 我会认真考虑的.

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

#### 获取接口调用凭据
  * 获取access_token [wxdoc↗](http://mp.weixin.qq.com/wiki/11/0e4b294685f817b95cbed85ba5e82b8f.html) [javadoc↗](http://cuter44.github.io/wxpay-sdk/javadoc/0.6.5.0-dev/com/github/cuter44/wxmp/reqs/TokenClientCredential.html) [src](https://github.com/cuter44/wxpay-sdk/blob/master/src/com/github/cuter44/wxmp/reqs/TokenClientCredential.java) [demo](https://github.com/cuter44/wxpay-sdk/blob/master/web/demo-client-credential.jsp)
  * 获取微信服务器IP地址 [wxdoc↗](http://mp.weixin.qq.com/wiki/0/2ad4b6bfd29f30f71d39616c2a0fcedc.html) not-yet

#### 发送消息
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


 [wxdoc↗]() [javadoc↗]() [src]() [demo]()