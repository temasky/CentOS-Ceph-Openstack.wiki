# OVMF

OVMF-проект с открытым исходным кодом, реализующий UEFI для виртуальных машин.

## Установка компонентов

1. Добавляем репозиторий 
```
cd /etc/yum.repos.d/ && wget http://www.kraxel.org/repos/firmware.repo
```
# 
2. Устанавливаем пакет
```
sudo yum install edk2.git-ovmf-x64 -y
```
После этого в каталоге ``/usr/share/edk2.git/ovmf-x64/`` должны появиться прошивки и переменные для них 

3. Прошивке необходимо хранить переменные для каждой ВМ, для этого в конфигурации libvirt'a можно пропоисать следующее */etc/libvirt/qemu.conf*
```
nvram = [
"/usr/share/edk2.git/ovmf-x64/OVMF-pure-efi.fd:/usr/share/edk2.git/ovmf-x64/OVMF_VARS-pure-efi.fd",
"/usr/share/edk2.git/ovmf-x64/OVMF-need-smm.fd:/usr/share/edk2.git/ovmf-x64/OVMF_VARS-need-smm.fd",
"/usr/share/edk2.git/ovmf-x64/OVMF-with-csm.fd:/usr/share/edk2.git/ovmf-x64/OVMF_VARS-with-csm.fd",
"/usr/share/edk2.git/ovmf-x64/OVMF_CODE-need-smm.fd:/usr/share/edk2.git/ovmf-x64/OVMF_VARS-need-smm.fd",
]
```
Затем перезагрузить **libvirt**

```
# systemctl restart libvirtd
```
После чего для каждой ВМ будет производиться копирование файла переменных из ``/usr/share/edk2.git/ovmf-x64/`` в 
``/var/lib/libvirt/qemu/nvram/``

# Openstack-UEFI 

## Конфигурирование компонентов 

Openstack использует файл прошивки  по пути ``/usr/share/OVMF/OVMF_CODE.fd`` при создании UEFI экземпляров. Поэтому нам необходимо преместить прошивку, либо сделать ссылку на нужный файл прошивки

```
sudo ln -sf /usr/share/edk2.git/ovmf-x64/OVMF-pure-efi.fd /usr/share/OVMF/OVMF_CODE.fd
```

Так же необходимо добавить в список nvram из **/etc/libvirt/qemu.conf** следующую строку 

```
nvram = [
...
...
"/usr/share/OVMF/OVMF_CODE.fd:/usr/share/edk2.git/ovmf-x64/OVMF_VARS-pure-efi.fd",
]

```
## Openstack-образ

Параметр ``hw_firmware_type=uefi`` отвечающий за создание VM с UEFI записывается в информацию об образе в Glance 

При создании 

```
openstack image create --property hw_firmware_type=uefi  ...
```
После создания

```
openstack image set --property hw_firmware_type=uefi
```
