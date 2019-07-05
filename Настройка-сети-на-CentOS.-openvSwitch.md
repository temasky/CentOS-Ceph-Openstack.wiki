Для настройки сети на OpenvSwitch сначала необходимо установить нужные пакеты.


# Обычная установка и настройка(без DPDK)

```
yum install https://rdoproject.org/repos/rdo-release.rpm
yum install openvswitch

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

Настройка OVS с DPDK(на примере адаптеров intel )

Установка пакета openvswitch из репозитория RDO производится вместе с пакетом DPDK
```
yum install https://rdoproject.org/repos/rdo-release.rpm
yum install openvswitch

```
Добавить модуль ядра для работы драйвера DPDK
modprobe uio_pci_generic

driverctl - утилита, управляющая драйверами устройств в linux.

yum install -y driverctl

Необходимо узнать адрес PCI шины устройства, которое нужно пробросить с помощью DPDK
```
driverctl -v list-devices | grep -i net
```
После того как необходимое устройство определено, необходимо заменить его драйвер на драйвер DPDK (в примере это устройство 0000:0b:00.0)
```
driverctl set-override 0000:0b:00.0 uio_pci_generic
```
Так же необходимо добавить модуль ядра в автозагрузку(дописать значение в файл /etc/modules-load.d/dpdk.conf)

```
cat <<EOF > /etc/modules-load.d/dpdk.conf
uio_pci_generic
EOF
```

Для корректной работы openvswitch потребуется добавить его в selinux.
 
yum install policycoreutils-python

grep ovsdb-server /var/log/audit/audit.log | audit2allow -M ovsdb-server
semodule -i ovsdb-server.pp

grep ovs-appctl /var/log/audit/audit.log | audit2allow -M ovs-appctl
semodule -i ovs-appctl.pp

vi /etc/default/grub
grub2-mkconfig -o /boot/grub2/grub.cfg 
reboot

mount -t hugetlbfs nodev /mnt/huge
driverctl --list

ovs-vsctl add-bond br-dpdk dpdkbond p0 p1 lacp=active bond_mode=balance-tcp -- set Interface p0 type=dpdk options:dpdk-devargs=0000:0b:00.0     -- set Interface p1 type=dpdk options:dpdk-devargs=0000:0b:00.1

ovs-vsctl set port dpdkbond lacp=active
ovs-vsctl set port dpdkbond  bond_mode=balance-tcp
ovs-appctl bond/show dpdkbond


## openvswitch with selinux
Необходимо установить утилиты для работы с selinux
```
yum install policycoreutils-python
```
Создать правило для базы данных openvswitch и применить его
```
grep ovsdb-server /var/log/audit/audit.log | audit2allow -M ovsdb-server
semodule -i ovsdb-server.pp
```
Создать правило для утилиты управления openvswitch и применить его
```
grep ovs-appctl /var/log/audit/audit.log | audit2allow -M ovs-appctl
semodule -i ovs-appctl.pp
```