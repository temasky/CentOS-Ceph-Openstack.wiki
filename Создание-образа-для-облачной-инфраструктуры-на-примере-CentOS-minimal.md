# Порядок действий

1. Создать диск необходимого размера
2. Загрузить iso
3. Создать виртуальную машину
4. Произвести установку ОС
5. Установить пакет ``cloud-init`` 
6. Настроить ``cloud-init`` и ОС


## 1. Создание диска

```
 qemu-img create -f qcow2 /tmp/disk.qcow2 4G
```

## 2. Скачиваем iso  

## 3. Создание виртуальной машины

```
sudo virt-install -n VM_NAME --ram 4096 --arch=x86_64 --vcpus=1 --cpu host --check-cpu --os-type linux --os-variant=rhel7 --boot cdrom,hd,menu=on --hvm --cdrom=PATH_TO_ISO --disk /tmp/disk.qcow2,format=qcow2 --network=bridge:br0 --graphics vnc,port='5900',listen=0.0.0.0,password=PASSWD --noautoconsole --autostart;
```

## 4. Установка ОС 
[Процесс аналогичен данному, за исключением одного](https://github.com/temasky/CentOS-Ceph-Openstack/wiki/1.%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-CentOS-minimal). 
Необходимо вручную разметить диск без lvm. 

## 5. Установить пакет ``cloud-init``

В **виртуальной машине** устанавливаем пакеты

```
sudo yum install cloud-init cloud-utils-growpart
```

## 6. Настройка ``cloud-init`` и ОС

### Конфигурация ОС

Необходимо 

1. Отключить firewall
2. Добавить строку в файл `/etc/sysconfig/network`
```
# echo "NOZEROCONF=yes" >> /etc/sysconfig/network
```
3. Настроить консоль

`sudo vi /etc/default/grub`

В строке `GRUB_CMDLINE_LINUX` необходимо удалить **rhgb**  **quiet** и добавить **console=tty0** **console=ttyS0,115200n8**

Затем перезаписать grub файл
```
grub2-mkconfig -o /boot/grub2/grub.cfg
```


