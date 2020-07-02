Welcome to the hexo-images-watermark wiki!

## 问题

安装 `hexo-images-watermark` 出现问题：

- sharp
- libvips
- phantomjs

主要原因就是：sharp 实时下载后面两个文件，而这两个文件都在github relese 上，导致国内无法下载。

## 先前条件

首先一定要全局安装 `windows-build-tools` 其中会带有 `python2` `MSBuild Tools` 两个，当然也顺带安装 [`choco` 工具](https://blog.spiritling.cn/posts/4cb12659/).

需要注意的是，`MSBuild Tools` 是 vs2017 版本，如果你有安装 2019， 请卸载或者查看谷歌如何解决两个同时存在的问题。

## 解决方法

### libvips

- 将下载的 libvips-8.9.1-win32-x64.tar.gz 文件 放到 C:\Users${your name}\AppData\Roaming\npm-cache_libvips 下
- 去淘宝镜像下载对应版本 https://npm.taobao.org/mirrors/sharp-libvips/
- 或者设置 npm config set sharp_dist_base_url "https://npm.taobao.org/mirrors/sharp-libvips/v8.9.1/"


### phantomjs
- 配置npm 即可，将 npm 配置设置为 npm config set phantomjs_cdnurl https://npm.taobao.org/mirrors/phantomjs
