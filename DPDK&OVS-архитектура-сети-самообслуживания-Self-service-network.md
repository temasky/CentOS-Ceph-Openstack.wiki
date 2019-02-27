## Установка/сборка необходимых компонентов

* Установка [Open vSwitch](https://github.com/temasky/CentOS-Ceph-Openstack/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D1%81%D0%B5%D1%82%D0%B8-%D0%BD%D0%B0-CentOS.-openvSwitch)

### Установка DPDK
> * &#35; - superuser
> * $ - user
```
# yum install dpdk-17.11-15.el7.x86_64 dpdk-devel-17.11-15.el7.x86_64
# yum install openvswitch-dpdk
# yum install driverctl
```

## Задаём количество 2048М-hugepage при запуске

```
# echo COUNT > /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages 
# mount -t hugetlbfs nodev /mnt/huge/
# vi /etc/fstab
### Добавляем строку
nodev /mnt/huge hugetlbfs defaults 0 0
###

# echo 'vm.nr_hugepages=COUNT' > /etc/sysctl.d/hugepages.conf
# sysctl -w vm.nr_hugepages=COUNT
```
>Заменяем COUNT на необходимое число страниц по 2МБ

## Модифицируем ядро
* Добавляем подгрузку модулей при старте системы в 
```
# vi /etc/modules-load.d/dpdk-ovs.conf

uio_pci_generic
uio
virtio
```
### Задаём драйвер управления для NIC по умолчанию
```
sudo driverctl set-override BUS_ADDR uio_pci_generic
```

## Добавляем поддержку dpdk в ovs
```
# ovs-vsctl --no-wait set Open_vSwitch . other_config:dpdk-init=true
```


## Создаём виртуальный коммутатор
```
# ovs-vsctl add-br dpdk-br0 -- set bridge dpdk-br0 datapath_type=netdev
```

### Создаём порт моста
```
ovs-vsctl add-port dpdk-br dpdk0 -- set Interface dpdk0 type=dpdk options:dpdk-devargs=BUS_ADDR
```

## Конфигурация neutron

Необходимо добавить параметр openvswitch агента на всех узлах, где будет использоваться ovs

``sudo vi /etc/neutron/plugins/ml2/openvswitch-agent.ini``

```
datapath_type = netdev
```

## Конфигурация libvirt
меняем группу при запуска qemu 
``#vi /etc/libvirt/qemu.com``

```
...

group = "hugetlbfs"
```
```
#chmod 772 /var/run/openvswitch
```




