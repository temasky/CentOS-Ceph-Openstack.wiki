# Описание проблемы

После установки драйверов NVIDIA и переазагрузки гостевой Windows10 видеокарта не запускается т.к драйвера NVIDIA 
проверяют является ли Машина - Виртуальной. Для решения этой проблемы в qemu имеются параметры, скрывающие признаки виртуализации для гостевой ОС. В libvirt'e же, на данный момент, не риализованны некоторые из них.И т.к 
Openstack ипользует libvirt для создания экземпляров необходимо добавить скрипт, который будет добавлять эти параметры при запуске ВМ.

# Необходимые условия для работы видеокарты в гостевой Windows10


1. ```qemu... -cpu ... kvm=off,hv_vendor_id=Some_Coffee ```
2. Чипсет VM должен быть один из q35(проверено на pc-q35-rhel7.6.0).Все возможные можно просмотреть так:
```
virsh capabilities | grep machine
```
3. В XML VM параметр, скрывающий от гостя виртуализацию
```
 <kvm>
   <hidden state='on'/>
 </kvm>
```
4. OC должна быть установленна с UEFI. И ВМ,соответственно, запускалась с UEFI

# Восможности Openstack
Образу Glance можно задать свойтва на [запуск с UEFI](https://github.com/temasky/CentOS-Ceph-Openstack/wiki/%5B%D0%97%D0%B0%D0%BC%D0%B5%D1%82%D0%BA%D0%B0-0003%5D%D0%A3%D1%82%D1%81%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-OVMF(UEFI),-Openstack-UEFI) а как же задать чипсет создаваемой вм ``hw_machine_type=x86_64=pc-q35-rhel7.6.0`` и задать  ``img_hide_hypervisor_id=true`` для добавления в XML *``<hidden state='on'/>``*

* При создании
```
openstack image create --property hw_machine_type=x86_64=pc-q35-rhel7.6.0 --property img_hide_hypervisor_id=true ...
```
* Изменение уже существующего
```
openstack image create --property hw_machine_type=x86_64=pc-q35-rhel7.6.0 --property img_hide_hypervisor_id=true
```

Так же в конфиге nova на вычислительных узлах можно указать чипсет по умолчанию
``vi /etc/nova/nova.conf``
```
[libvirt]
...
hw_machine_type= x86_64=q35
```

## Openstack не в силах

Для выполнения необходимого пункта 1

1. Перемещаем файл ``qemu-kvm`` в ``qemu-kvm.origin``. На cemtos он находится по пути ``/usr/libexec/qemu-kvm``
2. На место qemu-kvm ставим [скрипт](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/qemu-kvm) и даём права на исполнение
```
# chmod 755 /usr/libexec/qemu-kvm
```
3. Перезагружаем libvirt
```
# systemctl restart libvirtd
```
 