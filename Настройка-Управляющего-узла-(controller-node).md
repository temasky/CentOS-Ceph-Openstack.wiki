# Настройка базы данных 
Большинство сервисов OpenStack используют базу данных SQL для хранения информации. База данных обычно располагается на управляющем узле. Операции в этом руководстве используют MySQL

## Установка и настройка компонентов

Создаём и редактируем файл `/etc/my.cnf.d/openstack.cnf`:

```
[mysqld]
bind-address = 172.17.2.x4

default-storage-engine = innodb
innodb_file_per_table
max_connections = 4096
collation-server = utf8_general_ci
character-set-server = utf8
```
### Завершите установку

 Запускаем сервис баз данных и ставим его автоматический запуск при загрузке системы
```
sudo systemctl enable mariadb.service
sudo systemctl start mariadb.service
```
 Ставим пароль на root к базе данных.
```
sudo mysql_secure_installation
```

----


## Настройка 'очереди сообщений'

OpenStack использует понятие ‘очереди сообщений’ для координации производимых операций и информации о статусах между сервисами.

### Установка и настройка компонентов

```
sudo yum install rabbitmq-server
```

Запускаем сервис очереди сообщений и ставим его автоматический запуск при загрузке системы

```
sudo systemctl enable rabbitmq-server.service
sudo systemctl start rabbitmq-server.service
```

Добавляем пользователя **openstack**

```
sudo rabbitmqctl add_user openstack RABBIT_PASS
```
>Заменяем RABBIT_PASS на свой пароль

Разрешаем изменение настроек, запись и чтение для пользователя openstack:

```
sudo rabbitmqctl set_permissions openstack ".*" ".*" ".*"
```

## Memcached

Механизм идентификатора по аутентификации сервисов использует Memcached для кэширования токенов.

### Установка и настройка компонентов

```
sudo yum install memcached python-memcached
```

Редактируем файл `/etc/sysconfig/memcached`.

```
PORT="11211"
USER="memcached"
MAXCONN="1024"
CACHESIZE="64"
OPTIONS="-l 172.17.2.X4"
```

Запускаем сервис Memcached и ставим его автоматический запуск при загрузке системы

```
sudo systemctl enable memcached.service
sudo systemctl start memcached.service
```


