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
## Устанавливаем ceph-deploy.
```
sudo apt install ceph-deploy
```
>далее этот хост будем называть административным.

## Создание файла конфигурации ceph

```
ceph-deploy new --cluster-network 172.17.3.0/24 --public-network 172.17.2.0/24 cluster1{1,2,3}
```
## Установка ceph version 12.2.4 luminous на cluster11, cluster12, cluster13
```
ceph-deploy install --release luminous cluster1{1,2,3}
```
### Проверка устрановленной версии
Необходимо убедиться, что на всех хостах поставилась одна версия.
```
sudo ceph -s
```
## Cоздание мониторов 
### настройка firewalld
Для того что бы создать мониторы ,необходимо открыть порты, через которые общаются службы мониторов
```
sudo firewall-cmd --permanent --add-ports 6789/tcp
```
Что бы потом не возвращаться к настройкам firewalld откроем сразу порты дял Ceph Metadata Server 

```
sudo firewall-cmd --add-port 6800-7300/tcp
```
### Установка мониторов
1.`ceph-deploy mon create-initial` 

2.`ceph-deploy gatherkeys cluster1{1,2,3}`

## Создание OSD 
Для создания OSD нужно знать название дисков на которых будут расположены OSD
Для вывода всех доступных дисков можно использовать утилиту fdisk
```
sudo fdisk -l
```

----
ниже представлен диск sdd

![](https://user-images.githubusercontent.com/32914555/39956709-92dc2484-55ee-11e8-97e3-93c20abfe40e.png?raw=true "Optional Title")

Не трогаем тот диск ,где расположена система, вывод для него выглядит так
![](https://user-images.githubusercontent.com/32914555/39956713-9a69e768-55ee-11e8-847f-758324687a9e.png?raw=true "Optional Title")

### Форматируем диски 
>В данном случае диски называются sda,sdb,sdd **НА ВСЕХ 3х ХОСТАХ**
```
ceph-deploy disk zap cluster1{1,2,3}:sd{a,b,d}
```

### Создаём OSD
```
ceph-deploy osd create cluster1{1,2,3}:sd{a,b,d}
```
## Создание ceph-mgr
> Создаём на каждом хосте ($name заменяем на своё имя)
### Создание ключа доступа для CephX
```
ceph auth get-or-create mgr.$name mon 'allow profile mgr' osd 'allow *' mds 'allow *'
```
### Запуск mgr
```
ceph-mgr -i $name
```


## проверяем статус ceph

```
sudo ceph -s
```

----
![](https://user-images.githubusercontent.com/32914555/39956858-40c4e3b8-55f1-11e8-9006-191c3fee4d01.png?raw=true "Optional Title")

----
