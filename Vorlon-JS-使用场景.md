Vorlon JS

稍微评估下 Vorlon JS 与其他 debug 工具的实用场景

# 1. Vorlon JS 简介
按规矩在这里扯一下：它的创造者David Catuhe在MSDN博客文章中说：“它是一个小型web服务器，你可以在本地机器上运行，也可以架设到服务器上供团队访问，它提供了一套Vorlon.js的控制面板，可以显示所有正在连接的设备”。

Vorlon.js取名自电视节目Babylon 5中的一个古老外星种族，它由Node.js和Socket.IO驱动开发，具有平台无关性。

## 官网介绍：
http://vorlonjs.com/documentation/#introduction
## Git：
https://github.com/MicrosoftDX/Vorlonjs

# 2. 实用场景

## 优势 跨平台
无论是web应用，android，iOS下各种html场景下，只要嵌入一行js，你就可以实现远程调试的梦想
![你的梦想是什么－汪峰](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQp-WUrzvKbjbQyb56m-GNitYi3ocpr8RkEYzCYSKi4J-MIkea6C_NMW-s)
## 安装
* 你可以到git上下载源码，或者使用提供 npm 安装：`$ npm i -g vorlon`
* 运行服务：`$ vorlon`
* 打开控制面板：`http://localhost:1337`

恭喜你，已经安装并运行服务了！

## 调试你的本地项目
第一次使用(好紧张)vorlon调试
1. 在你的页面当中注入：
`<script src="http://localhost:1337/vorlon.js"></script>`

* 当然，如果你是实用移动设备，或者远程调试，请把localhost修改为对应的IP：`http://{host}:1337`

2. 打开页面 `http://localhost:1337/dashboard/default` ，并刷新你需要调试的页面，查看右面 CLIENT LIST 将出现你调试的一项，点击就可以进行调试了

当然，你可以有更多的配置去完善你的工程调试：
1. 修改注入代码：
`<script src="http://localhost:1337/vorlon.autostartdisabled.js"></script>`
你将发现 dashboard 的 CLIENT LIST 没能找到你的页面，你需要配置多一行script：
`VORLON.Core.StartClientSide("http://localhost:1337", "default");`
* 如上配置 `"default"`可以进行修改 e.g. `"hello"` 你将可以通过查看不同的dashboard地址区分不同页面进行 debug `http://localhost:1337/dashboard/hello`
其他细节不在这里啰嗦了，可以查看官网介绍 http://vorlonjs.com/documentation/#vorlonjs-client-advanced-topics

# 3. 不同debug工具间的对比
好了，到了重点，在前端技术百花齐放，各种新技术迸发的年代，调试工具哪家强？

在这里只讨论关于web前端的调试，如有涉及到其他场景再另外陈述。

## 3.1 Web应用
我们有 chrome，有firefox firebug！安装简单，身怀绝技！

## 3.2 Android
我们有 chrome

## 3.3 iOS
//TODO

## 3.4 远程调试
//TODO

# 4. 总结
//TODO