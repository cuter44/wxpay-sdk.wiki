# 调用方法

[Top]([EN]Table-of-content)
 | [en]([EN]Basic-procedure) 
 | [zh-cn]([CN]Basic-procedure) 
 | [ja-jp]([JP]Basic-procedure)

每次单独的 API 调用都被显式分成两个部分, **请求** 和 **响应**. 这和 HTTP 的流程是一致的所以很好理解.  

## 构造请求

沿用 [alipay-sdk](https://github.com/cuter44/alipay-sdk) 的设计风格, wxpay-sdk 同样使用三步式的请求构造流程(而且更成熟了).
In short, most API is invoked like this:

    new WxRequest()
        .setProperty(name, value)   // 配置请求参数
        ...
        .build()                    // 组装参数, 某些 API 要求强格式化的参数(比如 XML/JSON)在这里进行组装
        .sign()                     // 计算签名
        .execute();                 // 执行请求

执行请求时将返回相应类型的响应(或者抛出异常), 继而可以从响应中析出您需要的字段.

更详细的代码请参照源代码中提供的 `demo-*.jsp`, 在此不再累赘.

## 工厂模式

嗯..我们提供了工厂模式支持.  
大概就是这样:  

    UnifiedOrder order = (UnifiedOrder)WxpayFactory.getDefaultInstance().instantiate(UnifiedOrder.class)    // 实例化请求并注入配置文件内容
        .setBody            (needString(req, BODY)                      )
        .setTotalFee        (needDouble(req, TOTAL_FEE)                 )
        .setOpenid          (needString(req, OPENID)                    )
        .setOutTradeNo      ("test"+Long.toString(new Date().getTime()) )
        .setSpbillCreateIp  (req.getRemoteAddr()                        )
        .setTradeType       (TradeType.JSAPI                            )
        .build()
        .sign();

工厂模式能协助您完成 SSL 配置, 共用参数注入, 自动刷新凭证(比如`access_token`)等功能.  

当然视乎您的业务环境, 您可以(有时候是 _必需_ )不采用工厂方法.

> Yooo! 某些高频参数被作为命名参数, 他们有自己的访问器, 并且提供额外的验证和/或转型.

## 客户端执行

某些 API 们需要在客户端通过跳转执行, 举个栗子, Snsapi 系列.
大概就是这样:

    String url = new Oauth2Authorize.SnsapiUserinfo(this.getAppid(req), thisUrl)
        .build()
        .toURL();

    resp.sendRedirect(url);

(其实只是把 `.execute()` 换成 `toURL()` 而已  

> Yoooo! wxmp 不需要签名, 所以它没有 `.sign()` 方法.

> Yooooo! 如果妄图使用不对的尾巴, 您会受到 `UnsupportedOperationException` 的打击.

## 多帐号支持(平台型应用)

其实内置的工厂并不太适合平台级应用, 因为相互之间会发生 SSL 串扰. 虽然我们提供了用于支持这种用例的接口. 但虑及平台级应用会将配置文件存储于数据库, 要求 wxpay-sdk 兼差读取数据库中的配置显然是极不靠谱的事情.  
所以呢, 您可以扩展现有的工厂, 或者自己造一个轮子. 为了您的切身利益这些付出是必需的.  

所有请求都是瞬态且独立执行的, 您不应该缓存或者在线程间共用他们.  
另外还有个问题是 SSL 串扰(如上所述), 大概我会在之后再写一篇 wiki 来解释这个问题.

