要使用这个脚本，你需要一点基本的Linux操作技能、了解怎么购买VPS和域名并设置DNS解析，最重要的是拥有不怕折騰的心和自己动手解决问题的想法。相信能找到这个脚本的人应该不需要看教程也知道怎么用了，然而Project V 项目惠我良多，遂作此教程帮助后来者，希望能帮助更多人看到完整的世界。

## 前置准备
### 1. 购买VPS
想要建自己的梯子，购买一个线路好的VPS是必要的。以下是几个目前(2020)状况不错的推荐线路与有卖该线路商家，供参考。列出的商家只代表他们有卖该产品，不做任何推荐。
#### 三网友好
+ **美西洛杉矶CN2 GIA**: Gigsgigscloud, Bandwagonhost, Hostdare, Dmit.io, HKServersolution
+ **美西圣何塞CN2 GIA**: Kuaichedao, Tripodcloud, hostyun
+ **俄罗斯伯力CN2 GIA**: Rfchost, Gcore, OLVPS
+ **日本东京都CN2 GIA**: Gigsgigscloud
#### 联通友好
联通只要是条线路都跑得起来，日本机房表现优秀，相较于电信和移动多了一些选择。
+ **日本IIJ**: OneVPS
+ **日本Softbank**: Gigsgigscloud
+ 谷歌云东京机房、谷歌云大阪机房
#### 移动友好
移动以线路香港和台湾机房表现最好。但是移动奇葩在于是别家的好线路他家绕路，他家的好线路别家绕路，所以移动最好选移动友好机房或三网CN2 GIA。
+ **香港方向**: Gigsgiscloud (HK-Global系列足矣), Kuaichedao, HKServersolution, Bandwagonhost, Dmit.io
+ **台湾方向**: Kuaichedao
+ 谷歌云香港机房 (谷歌云台湾机房绕香港，不推荐)   
 
ps. 移动和香港PCCW有说不清道不明的py交易关系
#### 灵车三巨头
Cloudcone, Pacifirack, RackNerd 这三家都属价格低廉、超售严重且使用体验非常差勁的商家，虽然便宜但是买了等于把钱丢水沟，俗称灵车。~~很适合建公益节点给朋友用~~
#### 被玩坏三巨头
DigitalOcean, Linode, Vultr 这三家己经被广大人民群众玩坏了，是功夫王(GFW)重点关注清单，基本上很难开出能用的IP。
### 2. 购买域名
++ 付费域名
  + [Namecheap](https://www.namecheap.com/)
  + [Godaddy](https://www.godaddy.com/)
  + [Google Domains](https://domains.google/)
  + 不要购买国内域名提供商的域名，你懂的。
++ 免费域名
  + [Freenom免费域名](https://www.freenom.com/) 一次免费12个月，可以无限续期。需要全程挂美国IP全局梯子注冊，建议用手机操作。
  + [NCTU.ME domain](https://nctu.me/) 台湾交通大学提供的永久免费域名服务，注冊需要台湾身份证号码(输入号码验证即可)或交大学生身份
### 3. 设置解析
买完域名后，需要添加A纪录解析到VPS的IP，具体操作请搜索【DNS A纪录 教程】。
#### DNS服务推荐
因为TCP+TLS没办法套CDN，所以用域名服务商提供的DNS就好。如果要追求解析速度和稳定性可以将域名绑定到第三方DNS服务
+ [Cloudflare](https://www.cloudflare.com/): 即使不开CDN，Cloudflare依然可以作为一个优秀的DNS托管商，记得不要开启Proxied。
+ [DNSPod国际版](https://www.dnspod.com/): 需要挂代理+英文浏览器语言注冊，只要提供邮箱即可注冊。无论解析生效和查询速度皆比Freenom的预设DNS快很多，强烈推荐给用Freenom域名的人。
+ [DNSLA](https://www.dns.la/), [DNSDun](https://www.dnsdun.com/): 国内的免费智能DNS托管，注冊不用实名认证，绑定到国外主机不需要备案。    
    
ps. Cloudflare自2020年4月开始限制Freenom的tlD使用API，会影响自动申请证书，所以Freenom域名(即使是付费买的)无法搭配Cloudflare使用。

## [安装TCP+TLS+WEB新三件套](./安装TCP-TLS-WEB新三件套)
设置好域名解析后，就可以开始进行TCP+TLS+WEB新三件套的安装。    
先安装wget
```
sudo apt-get install wget -y
```
下载并執行脚本
```
wget -N --no-check-certificate https://raw.githubusercontent.com/phlinhng/v2ray-tcp-tls-web/master/v2.sh && chmod +x v2.sh && ./v2.sh
```
出现以下选单时，输入1然后回车
```
v2Ray TCP+TLS+WEB automated script v0.3.1
author: phlinhng

1) 安装TCP+TLS+WEB
2) 更新v2Ray-core
3) 卸载TCP+TLS+WEB
4) 显示vmess链接
5) 生成订阅
6) 更新订阅
7) 安装加速脚本
8) 设置Swap

选择操作[输入任意值或按Ctrl+C退出]: 1
```
输入设置好A纪录的子域名，Enter 【将 www.exapmle.com 换成你的子域名】
```
解析到本VPS的域名: www.example.com
```
大约30秒后会出现以下信息，代表安装完成。
```
安装TCP+TLS+WEB成功!
www.exapmle.com:443
8bded7dd-95d2-434d-aead-6579c480aedd (aid: 0)
vmess://eyJhZGQiOiJ3d3cuZXhhcG1sZS5jb20iLCJhaWQiOiIwIiwiaG9zdCI6IiIsImlkIjoiOGJkZWQ3ZGQtOTVkMi00MzRkLWFlYWQtNjU3OWM0ODBhZWRkIiwibmV0IjoiIiwicGF0aCI6IiIsInBvcnQiOiI0NDMiLCJwcyI6Ind3dy5leGFwbWxlLmNvbTo0NDMiLCJ0bHMiOiJ0bHMiLCJ0eXBlIjoibm9uZSIsInYiOiIyIn0=
```
如果域名解析正确，此时可以用浏灠器打开`www.exapmle.com`，出现伪装站点代表安装成功。若域名解析打错了，只要再執行一次`安装TCP+TLS+WEB`即可，脚本会自动检验有没有安装过v2Ray和tls分流器，若己安装过就不会重复安装。

## 其他功能
其他功能的用法就不教了，简单介绍一下。
1) **安装TCP+TLS+WEB**: 就是安装，如果域名解析打错或是想要修改可以執行此行重新生成配置。
2) **更新v2Ray-core**: 使用v2Ray官方脚本更新v2Ray-core二进制文件
3) **卸载TCP+TLS+WEB**: 完全卸载v2Ray-core, tls-shunt-prxoy, nginx并删除所有依赖与配置文件。（目前卸载nginx后再重装会有玄学问题，未来考虑用docker版本替代dkpg版来解决）
4) **显示vmess链接**: 显示v2rayN格式的vmess链接，适用v2RayNG, Shadowrocket, Pharos Pro
5) **生成订阅**: 生成v2rayN格式的订阅链接，托管在v2Ray自身VPS的网站上，您的节点不会被偷
6) **更新订阅**: 修改现有订阅链接的名称，也适用于手动修改`/etc/v2ray/config.json`后更新订阅(只支持读取本脚本所建立的预设格式)
7) **安装加速脚本**: 安装[@chiakge/Linux-NetSpeed](/chiakge/Linux-NetSpeed)提供的四合一加速脚本，感谢加速脚本作者。
8) **设置Swap**: 在预设没有开启swap的VPS上开启swap，对增加谷歌云稳定性与让谷歌云不再提示升配置有奇效

## 补充
### aid和security的选择
2020开始的主流梯子，无论是v2Ray的TCP+TLS, WS+TLS, H2+TLS还是trojan都靠TLS保持伪装性和安全性。过去设置vmess的aid和加密方式是为了加密传输主体和避免被分析出协议特征，现在由于封包己由TLS加密，内部的vmess再设置加密己经没太大意义和好处。设置`aid=0`可以減少服务端内存占用、支持更多用户同时连接，`security=none`可以減少客户端耗电和因解密产生的延时。
### TCP加速算法要选哪个
经评测BBRPlus和锐速效果最好，由于锐速是商业软件而且用的多倍发包算法会消耗更多流量，强烈推荐BBRPlus。
### 安装加速脚本，重开机后服务器ssh失联
加速脚本的重开机指令和Ubuntu 18.04不相容，不要用脚本的重开机，用`sudo shutdown -r`自行重开即可解决。若问题依旧，请改用与脚本相容的Debian 9或Ubuntu 16.04系统。
### vmess链接复制后无法导入
有些网页SSH(说的就是某GCP)会强制将过长文本分行造成复制出错，把vmess链接内容拼回同一行即可。
### 能加入其他软件的订阅链接吗
有这个规划，未来版本会加上
### 我有很多节点要怎么管理
安利我自己写的另一个工具 [Shawdowrockets 訂閱鏈接編輯器](https://www.phlinhng.com/b64-url-editor/)
### 脚本有bug/想让作者加的新功能要怎么反馈
提[issue](/phlinhng/v2ray-tcp-tls-web/issues)
### 新三件套是什么
老三件套: WS+TLS+WEB。新三件套: TCP+TLS+WEB。
### TCP+TLS相比WS+TLS有什么好处
[README](/phlinhng/v2ray-tcp-tls-web/blob/master/README.md)有写
### 新白话文教程说TLS分流器和v2Ray沟通采用DS效率更高，会考虑增加DS支持吗
短期内不会，长期有可能。因为不同系统版本需要修改的`v2ray.service`内容都不一样，会增加编写和测试的工作量，等未来v2Ray官方脚本集成DS支持后再来做。
### 有WSS+WEB+CDN的脚本吗
[@phlinhng/v2ray-caddy-cf](/phlinhng/v2ray-caddy-cf)
### WSS是什么意思
WSS就是WS+TLS的简称
### 为什么REAME是英文
编程时用英语输入法比较方便，懒得切成中文
### 为什么用繁体字
為什麼要問這個問題

## 特别感谢
v2Fly官方电报群、v2Fly官方水群

