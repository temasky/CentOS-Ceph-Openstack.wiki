Для настройки сети на OpenvSwitch сначала необходимо установить нужные пакеты.


Обычная
```
yum install https://rdoproject.org/repos/rdo-release.rpm
yum install openvswitch
```

С dpdk 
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
В случае необходимости настройки Bound интерфейсов, настраивать нужно по другому. Физические интерфейсы настраиваются как обычные сетевые интерфейсы, а bound настраивается как специальный интерфейс OpenvSwitch, но объединяющий эти интерфейсы.

Пример настройки Bound интерфейса для OpenvSwitch объединяющего порты ```enp7s0f0``` и ```enp7s0f1```. В настройках bound интерфейсов MTU не указывается, а берется из настрйоки физических интерфейсов.
```
cat /etc/sysconfig/network-scripts/ifcfg-enp7s0f0
```
```
TYPE=Ethernet
DEVICE=enp7s0f0
ONBOOT=yes
MTU=9000
ETHTOOL_OPTS="-K ${DEVICE} rx off tx off; -K ${DEVICE} tso off; -K ${DEVICE} gso off"
ZONE=public
```
```
cat /etc/sysconfig/network-scripts/ifcfg-bond0
```
```
TYPE=OVSBond
DEVICETYPE=ovs
NAME=bond0
DEVICE=bond0
ONBOOT=yes
BOOTPROTO=none
OVS_BRIDGE=br-ext-main
BOND_IFACES="enp7s0f0 enp7s0f1"
OVS_OPTIONS="bond_mode=balance-tcp lacp=active"
NOZEROCONF=yes
HOTPUG=no
```


ip link set dev eth0.162 down && ip link delete eth0.162; ip link set dev eth0 down; systemctl restart network
