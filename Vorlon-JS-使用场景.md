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

![你的梦想是什么](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQp-WUrzvKbjbQyb56m-GNitYi3ocpr8RkEYzCYSKi4J-MIkea6C_NMW-s)
## 安装
* 你可以到git上下载源码，或者使用提供 npm 安装：`$ npm i -g vorlon`
* 运行服务：`$ vorlon`
* 打开控制面板：`http://localhost:1337`

恭喜你，已经安装并运行服务了！

## 调试你的本地项目
第一次使用vorlon调试 (好紧张)

### 在你的页面当中注入：
`<script src="http://localhost:1337/vorlon.js"></script>`

* 当然，如果你是实用移动设备，或者远程调试，请把localhost修改为对应的IP：`http://{host2}:1337`

### 打开页面： 
`http://localhost:1337/dashboard/default` ，并刷新你需要调试的页面，查看右面 CLIENT LIST 将出现你调试的一项，点击就可以进行调试了

当然，你可以有更多的配置去完善你的工程调试：
* 修改注入代码：
`<script src="http://localhost:1337/vorlon.autostartdisabled.js"></script>`

你将发现 dashboard 的 CLIENT LIST 没能找到你的页面，你需要配置多一行script：
`VORLON.Core.StartClientSide("http://localhost:1337", "default");`

* 如上配置 `"default"`可以进行修改 e.g. `"hello"` 你将可以通过查看不同的dashboard地址区分不同页面进行 debug `http://localhost:1337/dashboard/hello`

其他细节不在这里啰嗦了，可以查看官网介绍 http://vorlonjs.com/documentation/#vorlonjs-client-advanced-topics

# 3. 不同debug工具使用场景
好了，到了重点，在前端技术百花齐放，各种新技术迸发的年代，调试工具哪家强？

在这里只讨论关于web前端的调试，如有涉及到其他场景再另外陈述。

## 3.1 Web应用
我们有 chrome，有firefox firebug！安装简单，身怀绝技！随时，随地，随便测！

## 3.2 Android
我们有 chrome插件！ 调试模式下 `chrome://inspect/#devices` 舍我其谁！
嗯？看不了吗？我说，你为什么不打个开发包？

## 3.3 iOS
我们有 Safari 开发模式！
呃...虽然我打开很麻烦，但先要连接上设备(or 虚拟机)，什么？你没mac玩什么iOS开发？
不是mac基本上很难用，并且看不到首页加载log。。。

## 3.4 远程调试
vorlon：终于轮到我了。

> 无论是游戏控制台，还是移动设备，甚或是一个接入物联网的冰箱，你都可以远程连接至多50台设备并在这些设备中执行JavaScript代码。开发团队可以一起调试——每个人都可以编写代码，结果对所有人可见。———— Catuhe

Vorlon.js有三个核心插件：[控制台](http://vorlonjs.com/documentation/#console)、[DOM检查器](http://vorlonjs.com/documentation/#dom-explorer)、[Modernizr](http://vorlonjs.com/documentation/#modernizr)。控制台将控制台信息从客户端传递到控制面板，可在上面进行调试。所有使用console.log()、console.warn()或者console.error()记录的信息都将在控制面板上呈现。

* 不得不提一下 Modernizr，他本身是一个开源JS库，可以检测当前浏览器(移动设备)是否支持CSS3的特性，比如 @font-face、border-radius、 border-image、box-shadow、rgba() 等。在vorlon中，点击dashboard下的Modernizr，就可以很直观地查看。

# 4. Vorlon 优缺
## 亮点
* vorlon解决方案最大亮点在于跨平台远程调试，通过js方案解决不同平台之间调试的鸿沟造成程序猿们的痛点。
* dashboard 可配置，安装插件。[可配置界面与插件安装](http://vorlonjs.com/documentation/#vorlonjs-server-advanced-topics)
* 非开发包(e.g. android apk)依然能调试

## 不尽人意
经过对 iOS，android的调试评测，发现有一些新痛点。
* 慢：毕竟是通过网络远程调试，在复杂dom扫描下打开html节点速度上相当乏力(特别是chrome,打不开节点loading状态比较常见)

`注：测试用的是Safari & chrome，Mac mini & mbp，设备有限请海涵`


# 4. 总结
上述。
vorlon确实是一个不错的调试工具，不分场景与设备，支持远程调试，是比较通用的前端调试解决方案。
但是在使用体验上，暂不尽如人意。比较推荐解决调试iOS设备debug问题。