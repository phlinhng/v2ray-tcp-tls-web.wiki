最新版脚本己经尽力解决Docker容器没有自动重启的问题了，如果还是有脚本未涵盖到的场景发生导致容器没有自动重启，可以试着用以下步骤自行排错。docker指令需要以sudo权限运行。

## 检查运行中的容器
```sh
docker container ls -a
```
检查`abiosoft/caddy`、`nineseconds/mtg`、`tindy2013/subconverter`是否都己经启动了。    
也可以利用`grep`过滤
```sh
docker container ls -a | grep "caddy"
```
出现结果代表container运行中。

## 重启Caddy
```sh
docker rm $(docker stop $(docker ps -q --filter ancestor=abiosoft/caddy) 2>/dev/null) 2>/dev/null ; \
docker run -d --restart=always -v /usr/local/etc/Caddyfile:/etc/Caddyfile -v $HOME/.caddy:/root/.caddy -p 80:80 abiosoft/caddy
```
caddy没有重启只会影响伪装站(在地址栏输入域名自动跳转https)，不会影响v2Ray使用。
## 重启电报代理
```sh
docker rm $(docker stop $(docker ps -q --filter ancestor=nineseconds/mtg) 2>/dev/null) 2>/dev/null ; \
$(jq '.mtproto.installed' /usr/local/etc/v2script/config.json) == "true" 2>/dev/null \
&& docker run -d --restart=always --name mtg --ulimit nofile=51200:51200 -p 127.0.0.1:3128:3128 \ 
nineseconds/mtg:latest run "$(jq --raw-output '.mtproto.secret' /usr/local/etc/v2script/config.json 2>/dev/null | tr -d '\n')"
```
## 重启订阅API
```sh
docker rm $(docker stop $(docker ps -q --filter ancestor=tindy2013/subconverter) 2>/dev/null) 2>/dev/null ; \
$(jq '.sub.api.installed' /usr/local/etc/v2script/config.json) == "true" 2>/dev/null \
&& docker run -d --restart=always -p 127.0.0.1:25500:25500 \
-v /usr/local/etc/v2script/pref.ini:/base/pref.ini tindy2013/subconverter:latest
```