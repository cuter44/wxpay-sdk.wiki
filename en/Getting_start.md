# Getting Start

Here are instructions for getting things work. To attempt this, you should at least attained a subscribe-account which can be registered via https://mp.weixin.qq.com/. A verified account is perfered, as there are tons of limitations for an unverified.  
Some APIs requires Internet IP for callback, some even requires domain. For detailed information, please head to the [original offical wiki](https://mp.weixin.qq.com/). They are out of topic here.

## Setup for single-account

1. Accquire source  
   Owe to the damn GFW, we can not upload binary distributions to Github. Thus you need to compile from source on your own.
   Releases can be found on https://github.com/cuter44/wxpay-sdk/. While we wrote this line, we are working on 0.4. As [semantic versioning](http://semver.org/) defined, 0.x means changing exposed interfaces. And, 0.4 is backward incompatiable with 0.3 (which is already trial for months). Codebase of version 0.3 is no longer maintained and supported, so do not download.

2. Compile  
   Along with source, we provide a `build.xml` used by Apache Ant. So you need to install Ant for corresponding OS.  
   Just take up your console and execute `ant jar` will get almost everything done(you will be properly warned missing dirs, just create them as prompt). A `wxsdk-x.y.z.jar` will be produced in the project home.

3. Config and apply  
   Add the `wxsdk-x.y.z.jar` to your target project's classpath.  
   There are some dependencies provided in the `lib/`, add them to your classpath as well.

   Then you need to prepare configuraion. Open `doc/wxpay.properties.sample`, follow the comments in-file to fill all parameter you got from mp.weixin. Save it as `wxpay.properties` and also add to your classpath.

   Wxpay-sdk requires certificates to work on SSL. One is wx's server root CA(`GeoTrustGlobalCA.crt`), which is already packed in the jar file. Another is your private certificates, which is issued by wx when you apply for pay service. It is needed only if you are using refund API.

## Setup for multi-account

It is exactly the same on step 1 & 2 as above. But it is different in config and composing requests. We will explain them in next article.

## Setup for demo

We have provided sample code for developers. It requires a demo build if you want to play with them.  

1. Acquire source  
   As mentioned aboved.

2. Config  
   Fill config file as mentioned above. Then save as `src/wxpay.properties`.
   If you want to play refund demo, also propare your private certificate in `src/`.

3. Compile  
   Need Ant, but execute `ant build-web` instead. Binary are compiled into `web/WEB-INF/classes`

4. Deploy
   You now get a JSP webapp in `web/`. And you should also noticed there are several `demo-*.jsp`. Deploy as JSP and view those pages.


