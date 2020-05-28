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

## 公告
### 2020-05-27
1. v1.1.0 发布，现在可以开启 CDN 了。
2. CDN 注意事项
+ 要使用 CDN，需要将子域名托管在 Cloudlfare 上并将开关设置为 "DNS Only" ( 也就是**不用**点亮云朵 )
+ 再次强调，**不要点亮云朵**
+ 设置 CDN 后，可以用两种方式连接: TCP+TLS, WSS+CDN。订阅链接会显示两个节点    
![](https://raw.githubusercontent.com/phlinhng/v2ray-tcp-tls-web/master/image/IMG_8059.jpg)
+ 这个 CDN 是 WS+TLS+CDN，其速度和表现均与 WS+TLS+CDN 相同
3. 由于此版本更新了配置文件格式，老版本的用户升级后请运行 `管理订阅 -> 生成/更新订阅` 写入新的配置，否则`显示 vmess 链接`会显示null。
### 2020-05-26
1. v1.0.8 发布
+ Caddy 改为单独运行，不再依赖 docker 以增加伪装站稳定性与減少内存占用
+ 重新安装三件套时不再覆盖现有 V2Ray 配置文件
+ 增加`更新 TLS分流器`的选项
+ 增加 Oldking 的测速脚本
2. 有些人问要怎么更新脚本。只要再运行一次 `install.sh` 即可
```
bash <(curl -sL https://raw.githubusercontent.com/phlinhng/v2ray-tcp-tls-web/master/install.sh)
```
3. 使用 v1.0.8 脚本重新安装三件套时，会自动卸载旧版本的 docker caddy，不过不会卸载 docker 本身。不想继续用 docker 可以手动关闭 docker 服务 (`systemctl stop docker && systemctl disable docker`) 或重装系统。 
4. 电报代理与订阅 API 依赖于 docker，若您设置了其中一项，请勿停用 docker 服务。
### 2020-05-25
1. 修复伪装站有时候连不上的问题
2. 增加[精简版](./精简版)供有需要的人使用
3. 根据回报，使用加速脚本安装的 5.5 内核有时会遇到断流，可用 BBRPlus 代替
### 2020-05-16
1. v1.0.7 发布，修复使用非 root 用户安装时遇到的权限问题。
2. wiki 增加[端口转发](./端口转发)的说明。
### 2020-05-15
v1.0.6 版本，优化侦测 docker 掉链子的逻辑，加速安装流程。
### 2020-05-14
将VPS工具内的加速脚本换成 [@ylx2016](https://github.com/ylx2016) 维护的新版本 [@ylx2016/Linux-NetSpeed](https://github.com/ylx2016/Linux-NetSpeed)，新版加速脚本可以一键安装 bbr/bbr2/bbrplus/锐速/xanmod 内核并开启优化加速。系统为 Ubuntu 18.04 的亦可参考[此教程](./Ubuntu-18.04-升级内核至-5.3-并开启新版-BBR)，不靠脚本手动开启原版 BBR。根据[测试](https://roov.org/2020/03/bbr-bbrplus-bbr2/)，新版 BBR 在 5.x 内核上的表现大幅贏过 BBRPlus@4.14。
### 2020-05-13
v1.0.4 发布，解决设置电报代理或订阅 API 后 mtg/caddy/subconverter 不会自动重启的问题。
### 2020-05-12
v1.0.2 发布，修复 API 产生的配置文件内链接错误的 bug。安装 v1.0 版本的可以用以下指令手动修复
```
wget -q https://raw.githubusercontent.com/phlinhng/v2ray-tcp-tls-web/master/config/pref.ini -O /tmp/pref.ini
sed -i "s/FAKECONFIGPREFIX/https:\/\/$(jq --raw-output '.sub.api.tlsHeader' '/usr/local/etc/v2script/config.json' | tr -d '\n')/g" /tmp/pref.ini
mv /tmp/pref.ini /usr/local/etc/v2script/pref.ini
docker rm $(docker stop $(docker ps -q --filter ancestor=tindy2013/subconverter) 2>/dev/null) 2>/dev/null
docker run -d --restart=always -p 127.0.0.1:25500:25500 -v /usr/local/etc/v2script/pref.ini:/base/pref.ini tindy2013/subconverter:latest
```
### 2020-05-11
新版本己发布，版本号 v1.0。不兼容 v0.x 版本，建议使用旧版本的用户重装系统后再安装新版。
### 2020-05-06
新版本开发中，预计 5/12 上线。会将 nginx 换成 caddy v1，并增加一键卸载阿里云盾、设置电报代理、支持其他客户端的订阅链接等功能。

## 教程
[v2Ray TCP+TLS+WEB 一键脚本 指南](./v2Ray-TCP-TLS-WEB-一键脚本-指南)

## 电报交流群
https://t.me/v2rayAgent

## 公益电报代理 (使用方法: 复制链接到任意 TG 对话框中然后点击)
+ tg://proxy?server=open.appleid.nctu.me&port=443&secret=ee7ac4c0e9655dd95e2ec34776b2a1483d61706d312e6d757369632e3136332e636f6d
+ tg://proxy?server=23.106.143.214&port=8443&secret=eef228c13a2f9f3638561363d1c827f2107777772e62616964752e636f6d

ps1. 公益电报代理使用大陆域名作为伪装 sni，在代理软件中被判断为直连是正常现象    
ps2. 公益电报代理係灵车 vps 改装而成，随时可能因作者不想续费或IP被牆而失效，能用就用，不能用就算了