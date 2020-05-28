## V2Ray TCP+TLS+Web 一键脚本
```
bash <(curl -sL https://raw.githubusercontent.com/phlinhng/v2ray-tcp-tls-web/master/install.sh) && v2script
```
內存低於 512M 的机器可以使用不含其余部件的[精简版](./精简版)
## 特色
+ **全网第一个 TCP+TLS+Web 一键脚本**
+ **默认采用** [**Domain Socket**](https://guide.v2fly.org/advanced/tcp_tls_shunt_proxy.html#domain-socket)
  + 是的，这是一个 v2Ray TCP TLS Web DS 一键脚本
+ **支持的配置 ( 可共存 )**
  + TCP+TLS+Web
  + WS+TLS+Web+CDN
+ **设置**[**电报代理**](./电报代理)
+ **生成全客户端订阅链接**
+ **集成常用 VPS 指令**: 开启 swap、安装 TCP 加速内核、测速脚本、卸载阿里云盾

## 支持系统
+ Debian 9+
+ Ubuntu 16.04+
+ 推荐使用 Ubuntu 18.04

## 教程
[v2Ray TCP+TLS+WEB 一键脚本 指南](./v2Ray-TCP-TLS-WEB-一键脚本-指南)

## 电报交流群
https://t.me/v2rayAgent

## 公益电报代理 (使用方法: 复制链接到任意 TG 对话框中然后点击)
+ tg://proxy?server=open.appleid.nctu.me&port=443&secret=ee7ac4c0e9655dd95e2ec34776b2a1483d61706d312e6d757369632e3136332e636f6d
+ tg://proxy?server=23.106.143.214&port=8443&secret=eef228c13a2f9f3638561363d1c827f2107777772e62616964752e636f6d

ps1. 公益电报代理使用大陆域名作为伪装 sni，在代理软件中被判断为直连是正常现象    
ps2. 公益电报代理係灵车 vps 改装而成，随时可能因作者不想续费或IP被牆而失效，能用就用，不能用就算了