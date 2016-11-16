Welcome to the wx wiki!
# 微信初试
## 微信介绍：
小程序是一种新的开放能力，可以在微信内被便捷地获取和传播，同时具有出色的使用体验。开发者可以根据平台提供的能力，快速地开发一个小程序。

##  微信小程序接入流程准备
1. 注册微信公众平台账号 
2. 注册公众号（测试号即可） 
3. 在微信公众平台注册小程序，完成注册后可以同步进行信息完善和开发（注册范围：企业，政府，媒体，其他） 
4. 下载开发者工具 
5. 小程序设计指南 
https://mp.weixin.qq.com/debug/wxadoc/design/index.html?nettype=WIFI&fontScale=100&pass_ticket=%2FBaBO2Kv%2Fl%2BXNS6wcXm%2B%2Bq4wuWVO%2BQ51t5igSsWvBnS337At8j3d1n%2BVfCov979E
6. 简易教程：https://mp.weixin.qq.com/debug/wxadoc/dev/index.html?t=20161109
7. 发布流程--------（未进行）
## 小程序简介
微信小程序使用前端技术栈 JavaScript/WXML/WXSS。
1. javaScript：微信小程序的JavaScript运行环境非Browser,非Node.js.他运行在微信APP的上下文中，不能操作Browser context 下的 DOM，也不能通过 Node.js 相关接口访问操作系统 API，所以虽然开发过程中使用的技术栈和H5相同，但小程序非H5。
2. WXML: 作为微信小程序的展示层，并不是使用 Html，而是自己发明的基于 XML 语法的描述。
3. WXSS: 用来修饰展示层的样式。官方的描述是 “ WXSS (WeiXin Style Sheets) 是一套样式语言，用于描述 WXML 的组件样式。
4. 微信小程序运行在三端：iOS、Android 和 用于调试的开发者工具
在 iOS 上，小程序的 javascript 代码是运行在 JavaScriptCore 中
在 Android 上，小程序的 javascript 代码是通过 X5 内核来解析
在 开发工具上， 小程序的 javascript 代码是运行在 NW.js（chrome内核） 中
(微信小程序开发工具就是使用 nwjs 开发的。nwjs 合并 Browser 和 Node.js 的运行时，可以使用前端开发技术来开发跨平台的应用程序。借助 Node.js 访问操作系统原生 API 的能力，可以开发中跨平台的应用程序。类似的有：Electron)


## 构建小程序
1. 页面基本架构
小程序包含一个描述整体程序的 app 和多个描述各自页面的 page。
* 主体部分必须置于根目录下：app.js(必填，小程序逻辑)  app.json（必填，小程序公共设计） app.wxss（非必填，公共样式表）
* 一个小程序页面有四个文件组成，规定四个文件必须具有相同路径与文件名：js（必填，页面逻辑） wxml（必填，页面结构） wxss（非必填，页面样式表）json（非必填，页面配置）
2. 开发小程序
     登陆开发者工具---创建项目----开发----预览-----上传代码----代码审核与发布----配置功能页面
     教程--查看本文demo--各种页面API-----详情见官方文档

【预览-上传-审核-配置：由于我的环境没有内测账号，所以在上传区域显示的是项目未关联 AppID， 如果有了测试账号，就会显示你的 AppID 了。 目前只有内测账号才能够上传小程序。】

## 完善小程序信息并发布
1. 完成注册后，微信小程序信息完善步骤和开发可同步进行。
选择对公打款的用户，完成汇款验证后，可以补充小程序名称信息，上传小程序头像，填写小程序介绍并选择服务范围。


