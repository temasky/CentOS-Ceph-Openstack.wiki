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
Пример настройки физического интерфейса для коммутатора br-ext-main с MTU 9000:
```
cat /etc/sysconfig/network-scripts/ifcfg-eth0
```
```
TYPE=OVSPort
OVS_BRIDGE=br-ext-main
DEVICE=eth0
DEVICETYPE=ovs
ONBOOT=yes
HOTPLUG=no
OVS_EXTRA="set int $DEVICE mtu_request=9000"
ZONE=public
```
Пример настройки физического коммутатора br-ext-main с MTU 9000:
```
DEVICE=br-ext-main
DEVICETYPE=ovs
TYPE=OVSBridge
BOOTPROTO=none
OVS_EXTRA="set int $DEVICE mtu_request=9000"
ONBOOT=yes
HOTPLUG=no
ZONE=public
```
Пример настройки ip интерфейса в 162 VLAN коммутатора br-ext-main с MTU 9000:
```
TYPE=OVSIntPort
DEVICETYPE=ovs
DEVICE=mgmt0
ONBOOT=yes
OVS_BRIDGE=br-ext-main
OVS_OPTIONS="tag=162"
BOOTPROTO=static
IPADDR=172.17.2.X
DNS1=172.17.1.10
GATEWAY=172.17.2.1
OVS_EXTRA="set int $DEVICE mtu_request=9000"
NOZEROCONF=yes
PREFIX=24
HOTPLUG="no"
ZONE=public
```

ip link set dev eth0.162 down && ip link delete eth0.162; ip link set dev eth0 down; systemctl restart network
