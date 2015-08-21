# 首先, 您要有一个...

[Top]([EN]Table-of-content)
 | [en]([EN]Getting-start) 
 | [zh-cn]([CN]Getting-start) 
 | [ja-jp]([JP]Getting-start)

首先您要有一个公众号, 最好是已经认证的. 您能用多少功能取决于您的公众号类型, 这个sdk并不能改变这个现实.  
然后您要有一个主机, 最好还能绑定一个域名. 某些功能(具体体现就是demos)只能在达成这些条件时才能运作, 即便是我也不能改变这个现实.  

达成这些条件之后就可以开始撸了.

## 单服务号

1. 取得源代码  
   最好是从 [release](https://github.com/cuter44/wxpay-sdk/releases) 取得源代码, 另外也可以从仓库 checkout. 我们不提供二进制包(.jar), 要怪就怪在 GFW 头上吧.  
   生产环境建议总是使用最新的版本, 目前 API 已经比较稳定了, (应该)不会再引入大范围不向下兼容的更新.  

2. 构建  
   随源代码提供了一个由 ant 利用的 `build.xml`, 所以您还要有一个 ant. Eclipse 通常都已经带有 ant, 如果您用 Eclipse 那么将仓库作为 `Ant Project` 载入即可.
   然后使用 `ant jar` 进行构建, 完毕后会生成 `wxpay-x.y.z.jar`, xyz是版本号.

3. 配置和应用
   提取 `wxpay-x.y.z.jar` 和 `lib` 目录中的文件置于您目标项目的 classpath 下. 依赖的库 _通常_ 都可以随意更换, 如果和您的目标项目相冲突的话. 但在您动手前请确保了解 [语义化版本](http://semver.org)  
   `doc/wxpay.properties.sample`(对应wxpay, wxmp, wxmsg) 和 `doc/wxcp.properties.sample`(对应wxcp) 提供了配置文件的样本, 请按其内注释的指引修改, 完成后去掉 `.sample` 后缀并置于您目标项目的 classpath 下.  
   wxpay-sdk 使用独立于运行环境的 SSLContext. 这需要两个证书, 其一是微信服务器的根证书, 已包含在源代码且打包到jar中. 其二是您的私有证书, 仅有 wxpay 的出帐类功能需要该证书, 因此是可选的. 您可以参考配置文件里的信息自行调整这些证书.
   
## 多服务号(平台型应用)

准备步骤和单服务号的过程大体一致, 但因为参数不能共用需要在运行时注入. 这些将在另文提及.  

## 演示

如果您只是想尝试下 wxpay-sdk 的话, 可以以演示模式进行部署.

1. 取得源代码
   同上

2. 配置
   基本同上. 但可以将证书和配置文件放在 `src` 目录下, 将会随构建过程部署.

3. 构建
   执行 `ant build-web`, 构建输出将被放置于 `web/WEB-INF/classes`, 此时 `web` 目录可以作为 Servlet 3.0 的 webapp 进行部署.  
   
4. 部署
   以您惯常的方法部署这个 webapp , `web` 目录下的 `demo-*.jsp` 即为可用的 demos. Enjoy.


> Hint: 第一次构建会报告缺目录, 请自行补完.
