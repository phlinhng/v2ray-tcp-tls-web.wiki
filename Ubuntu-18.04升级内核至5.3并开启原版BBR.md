ubuntu 18.04.4版本开始默认采用5.3版内核，若你的VPS提供的Ubuntu 18.04模版还在使用4.15版内核，可以用`apt-get`升级到新版内核后再开启原版BBR加速。

## 更换5.3版内核
1.检查目前所用的内核版本。若己经是5.x版本，则不需要更换。
```
uname -r
```
2. 安装新版内核
```
apt-get install --install-recommends linux-generic-hwe-18.04
```
3. 重启VPS
```
reboot
```

## 开启原版BBR
```sh
modprobe tcp_bbr
echo "tcp_bbr" >> /etc/modules-load.d/modules.conf
echo "net.core.default_qdisc=cake" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
```