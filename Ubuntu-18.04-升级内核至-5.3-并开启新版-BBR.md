ubuntu 18.04.4 版本开始默认采用 5.3 版内核，若你的 VPS 提供的 Ubuntu 18.04 模版还在使用 4.15 版内核，可以用 `apt-get` 升级到新版内核后再开启新版 BBR 加速。

## 更换 5.3 版内核
1. 检查目前所用的内核版本。若己经是 5.x 版本，则不需要更换。
```sh
uname -r
```
2. 安装新版内核（以下两者择一）
+ 官方 5.3
```sh
apt-get install --install-recommends linux-generic-hwe-18.04
```
+ 第三方內核 xanmod （目前最新为 `5.7.9-xanmod1`）
```sh
apt-get install gnupg2 -y
echo 'deb http://deb.xanmod.org releases main' | tee /etc/apt/sources.list.d/xanmod-kernel.list && wget -qO - https://dl.xanmod.org/gpg.key | apt-key add -
apt update && apt install linux-xanmod -y
```
3. 重启 VPS
```sh
reboot
```
4. 移除旧版内核
```sh
apt-get update && apt-get upgrade -y && apt-get autoremove -y --purge
```

## 开启原版 BBR
`xanmod` 内核安装完即自动开启 bbr，此步骤可跳过。
```sh
modprobe tcp_bbr
echo "tcp_bbr" >> /etc/modules-load.d/modules.conf
echo "net.core.default_qdisc=cake" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
```

## 检查 BBR 是否生效
```sh
sysctl net.core.default_qdisc
sysctl net.ipv4.tcp_congestion_control
sysctl net.ipv4.tcp_available_congestion_control
```