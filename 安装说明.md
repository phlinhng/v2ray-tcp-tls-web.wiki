## TCP+TLS+WEB 
先安装 curl (`-qq` 是 quiet mode 的意思)
```
sudo apt-get install curl -y -qq
```
下载并執行脚本
```
bash <(curl -sL https://raw.githubusercontent.com/phlinhng/v2ray-tcp-tls-web/master/install.sh) && v2script
```
出现以下选单时，输入 1 然后回车
```
v2Ray TCP+TLS+WEB automated script v1.0
author: phlinhng

1) 安装TCP+TLS+WEB
2) 显示vmess链接
3) 管理订阅
4) 设置CDN
5) 设置电报代理
6) VPS工具
7) 更新v2ray-core
8) 更新tls-shunt-proxy
9) 卸载TCP+TLS+WEB

选择操作[输入任意值或按Ctrl+C退出]: 1
```
输入设置好 A 纪录的子域名，Enter 【将 www.exapmle.com 换成你的子域名】
```
解析到本 VPS 的域名: www.example.com
```
大约 1 分钟后会出现以下信息，代表安装完成。
```
安装TCP+TLS+WEB成功!
www.exapmle.com:443
8bded7dd-95d2-434d-aead-6579c480aedd (aid: 0)    

vmess://eyJhZGQiOiJ3d3cuZXhhcG1sZS5jb20iLCJhaWQiOiIwIiwiaG9zdCI6IiIsImlkIjoiOGJkZWQ3ZGQtOTVkMi00MzRkLWFlYWQtNjU3OWM0ODBhZWRkIiwibmV0IjoiIiwicGF0aCI6IiIsInBvcnQiOiI0NDMiLCJwcyI6Ind3dy5leGFwbWxlLmNvbTo0NDMiLCJ0bHMiOiJ0bHMiLCJ0eXBlIjoibm9uZSIsInYiOiIyIn0=
```
如果域名解析正确，此时可以用浏灠器打开 `www.exapmle.com`，出现伪装站点代表安装成功。若域名解析打错了，只要再執行一次`安装TCP+TLS+WEB`即可，脚本会自动检验有没有安装过 v2Ray 和 tls分流器，若己安装过就不会重复安装。

## WSS+CDN
虽然 TCP+TLS 不支持 CDN，我们可以另外设置一个 WS+TLS+CDN 与 TCP+TLS 共存，达到在同一台服务器上搭建 CDN 梯子的效果。设置 CDN 前需满足以下条件：
1. TCP+TLS 己安装 ( 不支持单独设置没有 CDN 的 WS+TLS，因为不会比较快 )
2. TCP+TLS 使用的域名己解析到 Cloudflare 上且**关闭** CDN 云朵    
    
这里用到 Cloudflare 和 V2Ray 客户端的特性，让 V2Ray 在 CDN 开关关闭的情况下还能走 CDN，若点亮云朵会导致 TCP+TLS 无法连接，所以请务必关闭云朵。   

### 方法1: 安装 TCP+TLS+WEB 后直接设置 CDN
安装完 TCP+TLS+WEB 后，脚本会询问`是否设置CDN?`，输入 y 即可开启 CDN。
### 方法2: 手动设置 CDN
运行脚本内的`设置CDN`选项。    
    
设置好 CDN 后，订阅链接会同步更新，脚本内的`显示 vmess 链接`功能也会同时显示两种方式的 vmess 链接。