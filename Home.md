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
### 2020-06-28
v1.2.1 发布，修复 Trojan-Go 路径 bug。Trojan-Go 不能启动的人请更新脚本后用新版脚本更新 Trojan-Go。 ( 感谢 [@wangfeng35](https://github.com/wangfeng35) )
### 2020-06-11
v1.1.9 发布，电报代理现在不再依赖 docker，大幅減少内存占用。
### 2020-06-08
v1.1.8 发布，修复了 V2Ray 新官方脚本带来的一些问题。 ( 感谢 [@goodffd](https://github.com/goodffd) 协助测试 )

## 支持系统
+ Debian 9+
+ Ubuntu 16.04+
+ 推荐使用 Ubuntu 18.04

## 公益电报代理 (使用方法: 复制链接到任意 TG 对话框中然后点击)
+ tg://proxy?server=open.appleid.nctu.me&port=8443&secret=ee48bfcfc521e4d5a9bb8ba55b2222e01a72702e6870706c61792e636e
+ tg://proxy?server=23.106.143.214&port=8443&secret=eef228c13a2f9f3638561363d1c827f2107777772e62616964752e636f6d

ps1. 公益电报代理使用大陆域名作为伪装 sni，在代理软件中被判断为直连是正常现象    
ps2. 公益电报代理係灵车 vps 改装而成，随时可能因作者不想续费或IP被牆而失效，能用就用，不能用就算了