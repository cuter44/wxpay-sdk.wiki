# Getting Start

[Top]([EN]Table-of-content)
 | [en]([EN]Getting-start) 
 | [zh-cn]([CN]Getting-start) 
 | [ja-jp]([JP]Getting-start)


Here are instructions for getting things work. To take practice, you should at least attained a subscribe-account which can be registered via https://mp.weixin.qq.com/. A verified account is perfered, as there are tons of limitations for an unverified.  
Some APIs requires Internet IP for callback, some even requires domain name. For detailed information, please head to the [original offical wiki](https://mp.weixin.qq.com/). They are out of topic here.

## Setup for single-account

1. Acquire source  
   Owe to the damn GFW, we can not upload binary distributions to Github. Thus you need to compile from source on your own.  
   Releases can be found on https://github.com/cuter44/wxpay-sdk/releases . Source are now compatible with JDK6.

2. Build  
   Comes along with the source, there is a Maven's pom.xml file. You are supposed to build using the `mvn package` command.
   Currently we are not in Maven Central, you need to mannally install or distribute it on using. For how to do please google by yourself. 
   There is a dependency which is also not in Maven Central, which named [nyafx](https://github.com/cuter44/nyafx). Wxpay need some snippet for cryptography/text-building ability. If you feel that is annoying you can tweak it by DIY or with Apache Commons.

3. Config and apply  
   Install the dependency into your project so your build system can use it.
   Additional conf files are required in `doc` dir. Just open them with your editor and follow the comments.
   `wxcp` requires `wxcp.properties`; `wxmp` and `wxpay` requires `wxmp.properties`.

   There is an issue about using SHA-1 under JDK8, see ISSUE #23 for details.

## Setup for multi-account

Through sample code(introduced below) you can find how our factory works, this if for typical single-account use. You are supposed to imitate that to make your own one. A multi-account factory are mostly specialized for specific use-case, hence we don't provide one. Though that, we have made many things to aid you in the base class. See you there. 

## Setup for demo

Altering `POM.project.packaging` to `war` (from `jar`) will build to a JSP application, deploy it onto your server then you can play through provided demos(located in `src/main/webapp`).
