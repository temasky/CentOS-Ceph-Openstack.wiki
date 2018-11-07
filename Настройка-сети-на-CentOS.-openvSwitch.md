Для настройки сети на OpenvSwitch сначала необходимо установить нужные пакеты.

```
yum install -y dpdk-17.11.4-1.x86_64.rpm dpdk-devel-17.11.4-1.x86_64.rpm \
openvswitch-selinux-policy-2.9.2-1.el7.noarch.rpm openvswitch-2.9.2-1.el7.x86_64.rpm
```

Далее необходимо запустить службу openvswitch и добавить её в автозапуск

```
systemctl enable openvswitch
systemctl start openvswitch
```

Чтобы интерфейсы запускались автоматически, и им можно было присовить IP необходимо создать файлы настройки сети и отключить NetworkManager
```
systemctl disable NetworkManager
systemctl stop NetworkManager
```

