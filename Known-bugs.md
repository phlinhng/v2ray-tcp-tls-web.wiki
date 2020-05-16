列出目前己知的 bug，若己解决会移除。    
+ **Debian 10 安装 5.x 加速内核后无法连网**    
解决方法：先更换内核再安装 v2Ray。
+ **电报代理有时候连不上，显示 unreachable**   
解决方法：单纯是线路抽风，过一阵子就好了。我在自用的 Gigsgigscloud HK-Global 上遇到此问题，登入系统检查又发现 mtg 服务运行正常。
+ **v2Ray 错误退出**    
解决方法：domainsokcet 建立失败导致，运行 `systemctl restart tls-shunt-prxoy && sleep 10s && systemctl restart v2ray` 手动重启服务即可。一般发生在换内核或重开机后，之后只要不乱动机子或机房不停电基本上不会出错。
+ **产生的订阅链接 security 设置为 auto 而不是 none**    
v2RayN 的 vmess 格式没办法指定 security，一律默认为 auto。([source](https://github.com/2dust/v2rayN/issues/672)) 想用 `security=none` 必须手动在客户端中指定。