要使用这个脚本，你需要一点基本的 Linux 操作技能、了解怎么购买 VPS 和域名并设置 DNS 解析，最重要的是拥有不怕折騰的心和自己动手解决问题的想法。相信能找到这个脚本的人应该不需要看教程也知道怎么用了，然而 Project V 项目惠我良多，遂作此教程帮助后来者，希望能帮助更多人看到完整的世界。

## 前置准备
### 1. 购买 VPS
想要建自己的梯子，购买一个线路好的VPS是必要的。以下是几个目前 (2020) 状况不错的推荐线路与有卖该线路商家，供参考。列出的商家只代表他们有卖该产品，不做任何推荐。
#### 三网友好
+ **美西洛杉矶  CN2 GIA**: Gigsgigscloud, Bandwagonhost, Dmit.io, Moecloud
+ **美西圣何塞  CN2 GIA**: Kuaichedaom, Moecloud
+ **德法兰克福  CN2 GIA**: Kuaichedao, Moecloud
+ **英格兰伦敦  CN2 GIA**: Moecloud
+ **俄罗斯伯力  CN2 GIA**: Rfchost, Gcore, OLVPS
+ **日本东京都  CN2 GIA**: Gigsgigscloud
+ **日本东京都 Softbank**: Gigsgigscloud, Tmhhost

#### 电信友好
+ **美西圣何塞 CN2 GIA**: hostyun

#### 联通友好
联通只要是条线路都跑得起来，日本机房表现优秀，相较于电信和移动多了一些选择。
+ **日本 IIJ**: OneVPS
+ **日本 Softbank**: Gigsgigscloud
+ 谷歌云东京机房、谷歌云大阪机房
#### 移动友好
移动以线路香港和台湾机房表现最好。但是移动奇葩在于是别家的好线路他家绕路，他家的好线路别家绕路，所以移动最好选移动友好机房或三网 CN2 GIA。
+ **香港方向**: Gigsgiscloud ( HK-Global 系列足矣), Kuaichedao, HKServersolution, Bandwagonhost, Dmit.io
+ **台湾方向**: Kuaichedao
+ 谷歌云香港机房 (谷歌云台湾机房绕香港，不推荐)   
 
ps. 移动和香港 PCCW 有说不清道不明的 py 交易关系
#### 灵车三巨头
Cloudcone, Pacifirack, RackNerd 这三家都属价格低廉、超售严重且使用体验非常差勁的商家，虽然便宜但是买了等于把钱丢水沟，俗称灵车。~~很适合建公益节点给朋友用~~
#### 被玩坏三巨头
DigitalOcean, Linode, Vultr 这三家己经被广大人民群众玩坏了，是功夫王 (GFW) 重点关注清单，基本上很难开出能用的 IP。
### 2. 购买域名
+ 付费域名
  + [Namecheap](https://www.namecheap.com/)
  + [Namesilo](https://www.namesilo.com/)
  + [Godaddy](https://www.godaddy.com/)
  + [Google Domains](https://domains.google/)
  + 不要购买国内域名提供商的域名，你懂的。
+ 免费域名
  + [Freenom免费域名](https://www.freenom.com/) 一次免费12个月，可以无限续期。需要全程挂美国 IP 全局梯子注冊，建议用手机操作。
  + [NCTU.ME domain](https://nctu.me/) 台湾交通大学提供的永久免费域名服务，注冊需要台湾身份证号码(输入号码验证即可)或交大学生身份
### 3. 设置解析
买完域名后，需要添加 A 纪录解析到 VPS 的 IP，具体操作请搜索【DNS A纪录 教程】。
#### DNS 服务推荐
因为 TCP+TLS 没办法套 CDN，所以用域名服务商提供的 DNS 就好。如果要追求解析速度和稳定性可以将域名绑定到第三方 DNS 服务
+ [Cloudflare](https://www.cloudflare.com/) 即使不开 CDN，Cloudflare 依然可以作为一个优秀的 DNS 托管商，记得不要开启 Proxied。
+ [DNSPod国际版](https://www.dnspod.com/) 注冊需要挂代理+英文浏览器语言，只要提供邮箱即可。无论解析生效和查询速度皆比 Freenom 的预设 DNS 快很多，强烈推荐给用 Freenom 域名的人。
+ [DNSLA](https://www.dns.la/), [DNSDun](https://www.dnsdun.com/) 国内的免费智能 DNS 托管，注冊不用实名认证，绑定到国外主机不需要备案。

## [安装 TCP+TLS+WEB 新三件套](./安装说明)
设置好域名解析后，就可以开始进行 TCP+TLS+WEB 新三件套的安装。    
先安装 curl
```
sudo apt-get install curl -y -qq
```
安装并執行脚本
```
bash <(curl -sL https://raw.githubusercontent.com/phlinhng/v2ray-tcp-tls-web/master/install.sh) && v2script
```
之后只需要输入 `v2script` 就可以再次呼叫脚本
```
v2script
```

## 功能简介
### v2script
0) **安装 V2Ray TCP+TLS+WEB**: 就是安装 V2Ray，如果域名解析打错或是想要修改可以執行此行重新生成配置。    
1) **安装 Trojan-go**: 安装 trojan-go，可以单独安装也能和 V2Ray 共存。     
2) **显示 vmess 链接**: 显示 v2rayN 格式的 vmess 链接，适用 v2RayNG, Shadowrocket, Pharos Pro
3) **订阅管理**: 进入订阅管理工具
4) **设置 CDN**: 开启 V2Ray 的 Cloudflare CDN 支持
5) **设置电报代理**: 设置电报代理
6) **VPS 工具**: 进入 VPS 工具箱
7) **更新 v2Ray-core**: 使用v2Ray官方脚本更新 v2Ray-core 二进制文件
8) **更新 tls-shunt-proxy**: 更新 tls-shunt-proxy 二进制文件
9) **更新 trojan-go**: 更新 trojan-go 二进制文件
10) **卸载脚本**: 完全卸载 v2Ray-core, trojan-go, tls-shunt-prxoy, caddy, docker containers 并删除所有依赖与配置文件。
### v2sub
1) **生成订阅**: 生成 v2rayN 格式的订阅链接，托管在 v2Ray 自身 VPS 的网站上，您的节点不会被偷
2) **更新订阅**: 修改现有订阅链接的名称，也适用于手动修改 `/etc/v2ray/config.json `后更新订阅 (只支持读取本脚本所建立的预设格式)
3) **显示订阅**: 显示订阅连接 (生成全平台订阅连接需要安装 API，若未安装会询问是否要安装 API)
### VPS工具箱
1) **安装加速**: 安装 [@chiakge/Linux-NetSpeed](https://github.com/chiakge/Linux-NetSpeed) 提供的四合一加速脚本，感谢加速脚本作者。
2) **设置Swap**: 在预设没有开启 swap 的 VPS 上开启 swap，对增加谷歌云稳定性与让谷歌云不再提示升配置有奇效
3) **卸载阿里云盾**: 卸载阿里云安骑士相关组件，仅在阿里云VPS上有效
4) **性能测试 (LemonBench)**: 使用 [@LemonBench/LemonBench](https://github.com/LemonBench/LemonBench) 提供的测试脚本进行性能测试，感谢测速脚本作者。    
5) **性能测试 (Oldking)**: 使用 [@Oldking/Superbench](https://www.oldking.net/350.html) 提供的测试脚本进行性能测试，感谢测速脚本作者。

## 特别感谢
v2Fly 官方电报群、v2Fly 官方电报水群、其他在 README 页面提到的个人或团体 与 愿意使用这个脚本的你们

