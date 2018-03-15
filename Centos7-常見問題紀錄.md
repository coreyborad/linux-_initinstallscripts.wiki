## 1. 網卡未開啟

先找到網卡名稱

`ip a`

編輯network的config

`vi /etc/sysconfig/network-scripts/網卡名稱`

有一行設定為yes

`ONBOOT = yes`

重開機即可生效

`reboot`