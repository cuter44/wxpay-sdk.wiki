# Home

> Yet another wheel of Weixin (╯‵д′)╯︵┻━┻

## Introduction

Hello and thank you for taking a look in wxpay-sdk, presented by [@cuter44](https://github.com/cuter44/) and [@scau-sidc](https://github.com/scau-sidc/).  
This project provide low-level encapuslation of Weixin(a.k.a WeChat) API for JavaWeb, to make it ease for further development. It is new-coming, fast-growing to cover all provided endpoint documented by wx's wiki. (Yep, we've NOT covered all of those yet).  
Notice that project does not provide full-feature module, e.g. forward-raffle, e-retail, customer-serving, etc. You are able to compose those using this sdk, or pay someone to develop such art work for you.

感谢使用 wxpay-sdk, [@cuter44](https://github.com/cuter44/) & [@scau-sidc](https://github.com/scau-sidc/) 提  供   
此项目为微信 API 提供底层封装, 以便在其上快捷地开发完整功能. 这是个微信的 **新** 轮子, 我们会逐步完善它以覆盖所有的 API...嗯, 它 **现在还没有** 覆盖全部 API .  
这个项目不提供完整功能模块(比如转发抽奖, 线上零售, 客户服务)的封装, 您可以利用这个 SDK 自行设计和实现这些功能, 或者聘请专业人员来满足您的需求.

## Feature

* Mininum configuration: Only one configuration file needed.
* Extendable: if you adapt the source...
* Multi-account support: It is designed to do that, native support for multi-account handling in a same web-app.
* Simple & swift: All functions are performed in req-resp mode, only few LOC to complete a command.
* Fully documented: Errr, we promise that.

* 轻量配置: <del>只有一个配置文件</del>现在是两个, 算上企业号的话, 而且非常少配置项.
* 可扩展: 只要您愿意读源代码...
* 多帐号: 原生支持在一个 web-app 里支持多个公众号.
* 多快好省: 谁用谁知道!
* 文档: 自带吐槽而且很萌(重点错)

## Table of Content

[en]([EN]Table-of-content) | 
[zh-cn]([CN]Table-of-content) |
[ja-jp]([JP]Table-of-content) | 

## Kind Warnings

Wxpay-sdk (including all modules in repo) is still in development. It changes rapidly. It means your version is NOT Long-Term-Maintained. Once a version is dated, it will no longer receives any bugfix or patch.  
Another stuff is, in most time, this project is maintained by ONE person(@cuter44). If he is dead, this project is dead (if no one takes place).

wxpay-sdk (以及其子模块 wxmp, wxcp, wxmsg) 仍处于开发阶段, API 以及完成度时刻都在变更. 因此目前我们只能维护一个 codebase. 一旦有新版本号发布, 之前的版本号便不再更新, 也不会收到任何补丁. 使用这个库你将可能付出教繁重的维护代价.  
另外, 虽然自称"我们", 但大多数时间这个项目只由一个人(@cuter44)在业余时间维护. 如果我领便当了, 那么...

## Support

1. If you are looking for javadoc: https://cuter44.github.io/wxpay-sdk/javadoc/ , but not seriously updated.
2. ... so you can help yourself: `ant javadoc` after you acquired the source.
3. If you're talky: [![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/cuter44/wxpay-sdk)
4. Issues or pull requests: I am always with my eyes on Github. 
5. If you are really on an emergency: okay, send me mail. Be aware to write longer, or it is probably junk-filtered.
