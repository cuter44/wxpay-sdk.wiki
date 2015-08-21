# Basic procedure

[Top]([EN]Table-of-content)
 | [en]([EN]Basic-procedure) 
 | [zh-cn]([CN]Basic-procedure) 
 | [ja-jp]([JP]Basic-procedure)

Inherited from [alipay-sdk](https://github.com/cuter44/alipay-sdk) , wxpay-sdk also applied to the simpliest 3-steps life-cycle (but more advanced).
In short, most API is invoked like this:

        new WxRequest()
            .setProperty(name, value)
            ...
            .build()
            .sign()
            .execute();

... which returns the corresponding class of WxResponse, values can be extracted from that.

For concrete samples, please refer to the provided `demo-*.jsp`. We are not giving unneeded details here.

## Factory mode

For wxpay/wxcp/wxmp there is a Factory class. They takes a `Properties` as parameter to construct, then produces concrete request instances.  
In short, it features like this:

        UnifiedOrder order = (UnifiedOrder)WxpayFactory.getDefaultInstance().instantiate(UnifiedOrder.class)
            .setBody            (needString(req, BODY)                      )
            .setTotalFee        (needDouble(req, TOTAL_FEE)                 )
            .setOpenid          (needString(req, OPENID)                    )
            .setOutTradeNo      ("test"+Long.toString(new Date().getTime()) )
            .setSpbillCreateIp  (req.getRemoteAddr()                        )
            .setTradeType       (TradeType.JSAPI                            )
            .build()
            .sign();

Factories help you with injecting config, preparing SSL context, managing short-living identity (the `access_token`), etc.  

You can also work without factories, just construct instances by using the `new` keyword, like showing above.

## Client side execute

Some URL is supposed to execute on client-side, like `Snsapi`.
They are invoked like this:

        String url = new Oauth2Authorize.SnsapiUserinfo(this.getAppid(req), thisUrl)
            .build()
            .toURL();

        resp.sendRedirect(url);

Just tweak `.execute()` with `.toURL()`.  

> Notice that wxmp requests need not sign, so there is no `.sign()` for them.

## Multi-account

In fact, Factories are not suitable for multi-account application, as it load certificates from file, which makes heavy I/O.
In such case you may probably store config in database, or cache them in memory.
You'd better extend the origin factory or implement your own one to fit your usage.  

Requests are always run isolatedly. The only exception is the SSL context. By default, Factories config SSL context in module scope. You can config it to use separated context, but as stated above it performs poorly.

