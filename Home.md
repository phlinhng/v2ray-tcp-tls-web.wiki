## V2Ray TCP+TLS+Web , V2Ray WSS+CDN , Trojan-Go 三合一脚本
```sh
bash <(curl -sL https://raw.githubusercontent.com/phlinhng/v2ray-tcp-tls-web/master/install.sh) && v2script
```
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
### 2020-08-02
v1.3.0 发布，配合 TLS分流器更新，现在不再依赖 caddy 进行 https 跳转并支持 ecc 证书。
### 2020-06-28
v1.2.1 发布，修复 Trojan-Go 路径 bug。Trojan-Go 不能启动的人请更新脚本后用新版脚本更新 Trojan-Go。 ( 感谢 [@wangfeng35](https://github.com/wangfeng35) )

## 支持系统
+ Debian 9+
+ Ubuntu 16.04+
+ 推荐使用 Ubuntu 18.04