## v2Ray TCP+TLS+Web 一键脚本
```
bash <(curl -sL https://raw.githubusercontent.com/phlinhng/v2ray-tcp-tls-web/master/install.sh) && v2script
```
## 特色
+ **全网第一个 TCP+TLS+Web 一键脚本**
+ **默认采用**[**Domain Socket**](https://guide.v2fly.org/advanced/tcp_tls_shunt_proxy.html#domain-socket)
  + 是的，这是一个 v2Ray TCP TLS Web DS 一键脚本
+ **设置**[**电报代理**](./电报代理)
+ **生成全客户端订阅链接**
+ **集成常用VPS指令**: 开启swap、安装TCP加速内核、测速脚本、卸载阿里云盾

## 公告
### 2020-05-12
发现API转换后的其他软件订阅链接不好用（能用但是不好用），由于本人现在无力另外造API，之后会写个远程订阅转换器供Quantumult X用户使用，写好发后教程在本项目wiki页面。
### 2020-05-11
新版本己发布，版本号v1.0。不兼容v0.x版本，建议使用旧版本的用户重装系统后再安装新版。
### 2020-05-06
新版本开发中，预计5/12上线。会将nginx换成caddy v1，并增加一键卸载阿里云盾、设置电报代理、支持其他客户端的订阅链接等功能。

## 教程
[v2Ray-TCP-TLS-WEB一键脚本-指南](./v2Ray-TCP-TLS-WEB一键脚本-指南)

## 电报交流群
https://t.me/v2rayAgent

## 公益电报代理 (使用方法: 复制链接到任意TG对话框中然后点击)
+ tg://proxy?server=open.appleid.nctu.me&port=443&secret=eea38dc785b04daa7e80b801d6a366ae0a70332e6d757369632e3132362e6e6574

ps1. 公益电报代理使用大陆域名作为伪装header，在代理软件中被判断为直连是正常现象    
ps2. 公益电报代理係灵车vps改装而成，随时可能因作者不想续费或IP被牆而失效，能用就用，不能用就算了