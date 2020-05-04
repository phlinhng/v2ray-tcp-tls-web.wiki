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