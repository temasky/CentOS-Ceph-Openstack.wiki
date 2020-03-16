# Порядок действий

1. Создать диск необходимого размера
2. Загрузить iso
3. Создать виртуальную машину
4. Произвести установку ОС
5. Установить пакет ``cloud-init`` 
6. Настроить ``cloud-init`` и ОС
7. Добавить Образ  в glance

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

В строке `GRUB_CMDLINE_LINUX` необходимо удалить **rhgb**  **quiet** и добавить **console=tty0** **console=ttyS0,115200n8** т.к. именно к этой консоли будет привязан монитор получаемый *dashboard'oм*

Затем перезаписать grub файл
```
grub2-mkconfig -o /boot/grub2/grub.cfg
```

### Конфигурация Cloud-init

Редактируем файл `/etc/cloud/cloud.cfg`.
Файл конфигурации использует язык разметки *yaml*

```
# добавляем группу
groups:
  - students

# добавляем пользователя
users:
 - name: student
   gecos: Bonch's student
   groups: students
   lock_passwd: false
   passwd: $6$SALT$HASH
# запись в sudoerc.
   sudo: ALL=(ALL:ALL) NOPASSWD:ALL

disable_root: 0
# Возможность подключиться по паролю 
ssh_pwauth:   1

resize_rootfs: True
disable_root: 0

# Расширение корневого раздела. Можно так же указать через файл блочного устройства /dev/sdb
growpat:
  mode: auto
  devices: ['/']

datasource:
 OpenStack:
  metadata_urls: ["http://169.254.169.254"]
  max_wait: -1
  timeout: 10
  retries: 5
  apply_network_config: True


mount_default_fields: [~, ~, 'auto', 'defaults,nofail,x-systemd.requires=cloud-init.service', '0', '2']
resize_rootfs_tmp: /dev
ssh_deletekeys:   0
ssh_genkeytypes:  ~
syslog_fix_perms: ~

cloud_init_modules:
 - disk_setup
 - migrator
 - bootcmd
 - write-files
 - growpart
 - resizefs
 - set_hostname
 - update_hostname
 - update_etc_hosts
- rsyslog
 - users-groups
 - ssh

cloud_config_modules:
 - mounts
 - locale
 - set-passwords
 - rh_subscription
 - yum-add-repo
 - package-update-upgrade-install
 - timezone
 - puppet
 - chef
 - salt-minion
 - mcollective
 - disable-ec2-metadata
 - runcmd

cloud_final_modules:
 - rightscale_userdata
 - scripts-per-once
 - scripts-per-boot
 - scripts-per-instance
 - scripts-user
 - ssh-authkey-fingerprints
 - keys-to-console
 - phone-home
 - final-message
 - power-state-change

system_info:
  default_user:
    name: centos
    lock_passwd: true
    gecos: Cloud User
    groups: [wheel, adm, systemd-journal]
    sudo: ["ALL=(ALL) NOPASSWD:ALL"]
    shell: /bin/bash
  distro: rhel
  paths:
    cloud_dir: /var/lib/cloud
    templates_dir: /etc/cloud/templates
  ssh_svcname: sshd


```
## 7 Добавление образа в glance

1. Изменяем формат образа
```
sudo qemu-img convert -f qcow2 -O raw /tmp/disk.qcow2 /tmp/disk.raw 
```

2. Загружаем в glance
```
openstack image create --disk-format raw --container-format bare --public --file /tmp/disk.raw NAME
``` 

# Обнуление состояния cloud-init

При изменении образа с настроенным cloud-init. Необходимо удалить папку, которую создаёт cloud-init при первом включении, для того что бы cloud-init отрабатывал в созданных из образа ВМ.
```
rm -rf /var/lib/cloud
```