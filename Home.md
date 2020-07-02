Welcome to the hexo-images-watermark wiki!

## 问题

安装 `hexo-images-watermark` 出现问题：

- sharp
- libvips
- phantomjs

主要原因就是：sharp 实时下载后面两个文件，而这两个文件都在github relese 上，导致国内无法下载。

## 解决方法

### libvips

- 将下载的 libvips-8.9.1-win32-x64.tar.gz 文件 放到 C:\Users${your name}\AppData\Roaming\npm-cache_libvips 下
- 去淘宝镜像下载对应版本 https://npm.taobao.org/mirrors/sharp-libvips/
- 或者设置 npm config set sharp_dist_base_url "https://npm.taobao.org/mirrors/sharp-libvips/v8.9.1/"


### phantomjs
- 配置npm 即可，将 npm 配置设置为 npm config set phantomjs_cdnurl https://npm.taobao.org/mirrors/phantomjs
