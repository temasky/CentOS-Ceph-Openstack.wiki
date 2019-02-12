## Установка/сборка необходимых компонентов

* Установка [Open vSwitch](https://github.com/temasky/CentOS-Ceph-Openstack/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D1%81%D0%B5%D1%82%D0%B8-%D0%BD%D0%B0-CentOS.-openvSwitch)

### Установка DPDK
> * &#35; - superuser
> * $ - user
```
# yum install dpdk-17.11-15.el7.x86_64 dpdk-devel-17.11-15.el7.x86_64
# yum install openvswitch-dpdk
```

## Создаём виртуальный коммутатор
```
# ovs-vsctl add-br dpdk-br0 -- set bridge dpdk-br0 datapath_type=netdev
```


### Создаём мост 

```
# ovs-vsctl add-br dpdk-br -- set bridge dpdk-br datapath_type=netdev 
```


### Модифицируем ядро
* Добавляем подгрузку модулей при старте системы в 
```
# vi /etc/modules-load.d/dpdk-ovs.conf

uio_pci_generic
uio
virtio
```
```
### Задаём драйвер управления для NIC по умолчанию
```
sudo driverctl set-override 0000:00:04.0 uio_pci_generic
```

