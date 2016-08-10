確認
---

```
less /proc/sys/vm/swappiness
```

設定
---

```
echo 0 > /proc/sys/vm/swappiness
```

恒久的な設定
---

```
vi /etc/sysctl.conf
vm.swappiness = 0
sysctl -p
```
