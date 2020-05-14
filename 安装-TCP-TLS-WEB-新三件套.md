设置好域名解析后，就可以开始进行 TCP+TLS+WEB 新三件套的安装。    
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
2) 更新v2Ray-core
3) 卸载TCP+TLS+WEB
4) 显示vmess链接
5) 管理订阅
6) 设置电报代理
7) VPS工具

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