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
### 2020-05-31
1. v1.1.5 发布，修复域名解析检测。
2. [phlinhng/v2ray-tcp-tls-web#11](https://github.com/phlinhng/v2ray-tcp-tls-web/issues/11)
### 2020-05-30
1. v1.1.2 发布，现在支持 trojan-go 了
2. 现有用户直接升级脚本就可以安装 trojan-go
3. V2Ray 和 trojan 是可以共存的，小孩子才做选择 ( 再次感谢神一般的 TLS分流器 )
4. 之后主页只会发布最新公告，旧的公告移到[公告](./公告)页面

## 支持系统
+ Debian 9+
+ Ubuntu 16.04+
+ 推荐使用 Ubuntu 18.04

## 电报交流群
https://t.me/v2rayAgent

## 公益电报代理 (使用方法: 复制链接到任意 TG 对话框中然后点击)
+ tg://proxy?server=open.appleid.nctu.me&port=443&secret=ee9f5be78dd50a2b2fd95a1f827e491629683576762e766964656f2e71712e636f6d
+ tg://proxy?server=23.106.143.214&port=8443&secret=eef228c13a2f9f3638561363d1c827f2107777772e62616964752e636f6d

ps1. 公益电报代理使用大陆域名作为伪装 sni，在代理软件中被判断为直连是正常现象    
ps2. 公益电报代理係灵车 vps 改装而成，随时可能因作者不想续费或IP被牆而失效，能用就用，不能用就算了