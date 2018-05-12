# Установка CentOS - minimal
![Alt text](// "Можно задать title")

# Настройка Сети



   IP         |  type
------------- | -------------
172.17.2.XX   | public network
172.17.3.XX   | cluster network
172.17.1.xx   | DNS



## 1. Редактируем конфиги устройств
```
sudo vi /etc/sysconfig/network-scripts/ifcfg-eth0
```
----
```
TYPE=Ethernet
NAME=eth0
DEVICE=eth0
ONBOOT=yes
SLAVE=yes
MASTER=bond0
ZONE=public
```
----
```
sudo vi /etc/sysconfig/network-scripts/ifcfg-eth1
```
----
```
TYPE=Ethernet
NAME=eth1
DEVICE=eth1
ONBOOT=yes
SLAVE=yes
MASTER=bond0
ZONE=public
```
----
## 2. Создаём Bond-интерфейс

```
sudo vi /etc/sysconfig/network-scripts/ifcfg-bond0
```
----
```
TYPE=Bond
BONDING_MASTER=yes
NAME=bond0
DEVICE=bond0
BONDING_OPTS="mode=4 miimon=100"
ONBOOT=yes
ZONE=public
```
----
## 3 Создание мостов

----
```
sudo vi /etc/sysconfig/network-scripts/ifcfg-br0
```
>Так же создаём и br1
----
```
TYPE=Bridge
DEVICE=br0
ONBOOT=yes
BOOTPROTO=static
IPADDR=172.17.2.x1
DNS1=172.17.1.xx
GATEWAY=172.17.2.1
NAME=br0
PREFIX=24
ZONE=public
```
>в конфиге br1 заменяем меняем IPADDR на 172.17.3.x1 и поля DEVICE & NAME на br1
----
----


