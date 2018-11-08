## Назначение Watchert ##
Watcher позволяет оптимизировать использование ресурсов на разных серверах. Такая необходимость может возникнуть при резком повышения потребления ресурсов одними ВМ, при понижении использования ресурсов другими ВМ.
Является некоторым аналогом vmware DRS для инфраструктуры openstack.
### Живая миграция ВМ ###
Для начала необходимо разрешить живую миграцию Виртуальных машин между хостами



### Установка Watcher ###
Сами службы watcher доступны к установки из официального репозитория openstack, но cli клиент и плагин для Horizon необходимо устанавливать отдельно.

## Установка служб watcher ##
```
yum install -y python-watcher openstack-watcher-api openstack-watcher-applier openstack-watcher-common openstack-watcher-decision-engine
```
# Настройка параметров работы Watcher#

# Запуск служб#
```
systemctl enable openstack-watcher-api.service   openstack-watcher-decision-engine.service   openstack-watcher-applier.service
systemctl start openstack-watcher-api.service   openstack-watcher-decision-engine.service   openstack-watcher-applier.service
```

## Установка cli клиента ##
Cli клиент доступен к установке через python pip, но устанавливать его нужно без зависимостей, так как обновление зависимых пакетов может негативно сказаться на работе остальных компонентов.

pip install python-watcherclient --no-deps

## Установка плагина для Dashboard ##
Плагин для Dashboard ставится напрямую из исходников.

1. необходимо скачать необходимый пакет с помощью git(необходимо указать версию скачиваемого пакета, иначе будет загружена последняя разрабатываемая версия)

```
cd ~/
git clone https://github.com/openstack/watcher-dashboard -b stable/queens --depth=1
```
2. Перейти в директорию со скачанным пакетом, и собрать пакет для установки
```
cd /root/watcher-dashboard/ 
```
```
python setup.py sdist
```
3. Перейти в каталог со скриптами enabled, и скопировать их в директорию, в которую установлен horizon(для установки из пакета это путь - ```/usr/share/openstack-dashboard/openstack_dashboard/local/```)
```
cd /root/watcher-dashboard/watcher_dashboard/local/
```
```
cp -rv enabled /usr/share/openstack-dashboard/openstack_dashboard/local/
```
4. Выполнить установку пакета с файлами плагина
```
cd /root/watcher-dashboard/ 
pip install dist/package.tar.gz dist/watcher-dashboard-0.0.0.tar.gz --no-deps
```

Для применения изменений перезапустить соответствующие сервисы
```
systemctl restart httpd memcached
```