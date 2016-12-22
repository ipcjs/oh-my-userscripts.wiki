## 问&答

### 如何安装脚本？

1. 使用脚本前必须安装扩展，各浏览器对应的扩展见这个页面：[如何安装用户脚本](https://greasyfork.org/zh-CN/help/installing-user-scripts)。  
2. 对于国内的360极速浏览器、猎豹浏览器等其实上就是Chrome加个壳，安装[Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)就行了。  
3. 打不开那个链接的同学可以这个页面下载：[常用Crx离线安装包下载](https://yurl.sinaapp.com/crx2.php)。下载下来的crx文件可能不能直接安装，手动需要拖到扩展管理界面（一般为`chrome://extensions/`）中，应该就能安装成功了。



### 安装脚本后打开番剧视频的播放页面变卡？

1. 因为该脚本是通过拦截获取视频地址的请求，从另一个服务器获取真实视频地址的方式实现的。获取真实视频地址的操作是在主线程中进行的，所以必然会卡一下。。。不过大家请放心，在不需要替换视频地址的页面是不会去进行这些操作的。

### 安装脚本后无效？

0. 确定你使用的播放器是HTML5版的。Flash版请在播放器界面的右上角切换成HTML5版。
1. 确定你打开的页面的域名是`bangumi.bilibili.com`开头的，当前该脚本只在这个域名下开启了。以京吹为例，在[这个页面](http://bangumi.bilibili.com/anime/5551/)下点开的链接就是`bangumi.bilibili.com`域名下的。  
2. 如果还是无效的话，大概是因为获取真实地址的请求失败了。。。我服务器太渣的原因。。一般多刷新几下应该就可以了。。。  
3. 如果依然无效，可能确实是这个脚本的问题了，请反馈给我：[解除B站区域限制 - 反馈](https://greasyfork.org/zh-CN/scripts/25718-%E8%A7%A3%E9%99%A4b%E7%AB%99%E5%8C%BA%E5%9F%9F%E9%99%90%E5%88%B6/feedback)

### 想要帮忙维护？

1. 源码仓库：[ipcjs/bilibili-helper at user.js](https://github.com/ipcjs/bilibili-helper/tree/user.js)
