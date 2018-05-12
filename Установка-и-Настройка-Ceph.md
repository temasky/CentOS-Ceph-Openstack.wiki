# Настройка CentOS для работы Ceph cluster

## Беспарольный доступ к `sudo`
Для работы ceph нужен беспарольный доступ к `sudo` 
1. Создаём файл в `/etc/sudoers.d/`
```
sudo vi /etc/sudoers.d/cephadmin
```
2. Пишем в нём 
```
cephadmin ALL=(ALL:ALL) NOPASSWD: ALL
```