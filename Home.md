## V2Ray TCP+TLS+Web , V2Ray WSS+CDN , Trojan-Go 三合一脚本
```sh
bash <(curl -sL https://raw.githubusercontent.com/phlinhng/v2ray-tcp-tls-web/master/install.sh) && v2script
```
內存低於 512M 的机器可以使用不含其余部件的[精简版](./精简版)
## 特色
+ **支持的配置 ( 可共存 )**
  + V2Ray TCP+TLS+Web
  + V2Ray WSS+Web+CDN
  + Trojan-Go
+ **默认采用** [**Domain Socket**](https://guide.v2fly.org/advanced/tcp_tls_shunt_proxy.html#domain-socket)
+ **自动更新 TLS 证书**
+ **自动更新 geoip.dat, geosite.dat**
+ **自动校正 VPS 时间**
+ **设置**[**电报代理**](./电报代理) **( 带 TLS 混淆 )**
+ **生成全客户端订阅链接**
+ **集成常用 VPS 指令**
   + 开启 swap、安装 TCP 加速内核、测速脚本、卸载阿里云盾

## 最新公告
### 2020-06-8
v1.1.8 发布，修复了 V2Ray 新官方脚本带来的一些问题。 ( 感谢 [@goodffd](https://github.com/goodffd) 协助测试 )
### 2020-06-07
v1.1.6 发布
1. 增加证书状态查看功能   
2. 更改 Trojan-go 配置文件为 v0.6+ 格式，请先[升级脚本](./升级脚本)再升级 Trojan-go。

### 2020-05-31
1. v1.1.5 发布，修复域名解析检测。
2. [phlinhng/v2ray-tcp-tls-web#11](https://github.com/phlinhng/v2ray-tcp-tls-web/issues/11)

## 支持系统
+ Debian 9+
+ Ubuntu 16.04+
+ 推荐使用 Ubuntu 18.04

## 电报交流群
https://t.me/v2rayAgent

## 公益电报代理 (使用方法: 复制链接到任意 TG 对话框中然后点击)
+ tg://proxy?server=open.appleid.nctu.me&port=443&secret=ee98b2cc408d44b7ce657affbf9e07d3ce74766178312e73696e61696d672e636e
+ tg://proxy?server=23.106.143.214&port=8443&secret=eef228c13a2f9f3638561363d1c827f2107777772e62616964752e636f6d

ps1. 公益电报代理使用大陆域名作为伪装 sni，在代理软件中被判断为直连是正常现象    
ps2. 公益电报代理係灵车 vps 改装而成，随时可能因作者不想续费或IP被牆而失效，能用就用，不能用就算了