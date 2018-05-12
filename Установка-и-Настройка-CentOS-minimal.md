# Установка CentOS - minimal
Установщик CentOS выглядит так.

![Alt text](https://user-images.githubusercontent.com/32914555/39954930-90f1dd26-55d0-11e8-8490-4a04a516f9eb.png?raw=true "Optional Title")

После настройки времени и языка переходим в раздел **INSTALLATION DESTINATION**
где выбираем диск, на который хотим поставить CentOS

![Alt text](https://user-images.githubusercontent.com/32914555/39954991-c28fbc30-55d1-11e8-8c4e-5410c6ad2777.png?raw=true "Optional Title")

далее нажимаем Delete all и Reclaim all

![Alt text](https://user-images.githubusercontent.com/32914555/39955027-20efd724-55d2-11e8-906f-1495e3748879.png?raw=true "Optional Title")

Затем преходим в раздел **NETWORK & HOSTNAME**,где выбираем имя хоста

![Alt text](https://user-images.githubusercontent.com/32914555/39955126-bb657e8a-55d2-11e8-878d-19d4175d0ce5.png?raw=true "Optional Title")

![Alt text](https://user-images.githubusercontent.com/32914555/39955158-00e06dee-55d3-11e8-944a-45858d93487a.png?raw=true "Optional Title")
Нажимаем на Done и затем на Begin Installation

В раздели Root выбираем пароль для рута 

В разделе user не забываем сделать пользователя - администратором
![Alt text](https://user-images.githubusercontent.com/32914555/39955140-d9217e92-55d2-11e8-8e8e-0fdd4abd5508.png?raw=true "Optional Title")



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
## Созданём vlan-интерфейсы 

```
sudo vi /etc/sysconfig/network-scripts/ifcfg-vlan162
```
----
```
VLAN=yes
VLAN_NAME_TYPE=VLAN_PLUS_VID_PAD
VLAN_ID=162
NAME=vlan162
DEVICE=vlan162
PHYSDEV=bond0
ZONE=public
BRIDGE=br0
```
----
```
sudo vi /etc/sysconfig/network-scripts/ifcfg-vlan163
```
----
```
VLAN=yes
VLAN_NAME_TYPE=VLAN_PLUS_VID_PAD
VLAN_ID=163
NAME=vlan163
DEVICE=vlan163
PHYSDEV=bond0
ZONE=public
BRIDGE=br1
```
----
Перезагружаем службу сети

```
sudo systemctl restart network
``` 

# Добавляем имена хостов в файл hosts 

```
sudo vi /etc/hosts
```
----
```
172.17.2.x1   cluster11
172.17.2.x2   cluster12
172.17.2.x3   cluster13
172.17.3.x1   cluster11
172.17.3.x2   cluster12
172.17.3.x3   cluster13
```
>это необходимо сделать на всех хостах 
----
# Беспарольное ssh-подключение
Создание ssh-ключей, чтобы не вводить пароль каждый раз, при подключении к другому хосту по ssh:
1. `ssh keygen`
2. `ssh-copy-id cluster1{1,2,3}`
>Это необходимо сделать только на том хосте, где будет стоять ~~ceph-deploy~~






