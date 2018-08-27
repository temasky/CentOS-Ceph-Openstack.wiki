# Установка и настройка Управляющего узла

## Создаём базу данных 
```
mysql -u root -p
```
```
MariaDB [(none)]>CREATE DATABASE neutron;
MariaDB [(none)]>GRANT ALL PRIVILEGES ON neutron.* TO 'neutrondb'@'localhost' \
  IDENTIFIED BY 'NEUTRON_DBPASS';
MariaDB [(none)]>GRANT ALL PRIVILEGES ON neutron.* TO 'neutrondb'@'%' \
  IDENTIFIED BY 'NEUTRON_DBPASS';
```
>Заменяем NEUTRON_DBPASS
```
. admin-openrc
```
Для создания служебных учётных данных, выполните следующие шаги:

```
openstack user create --domain default --password-prompt neutron

User Password:
Repeat User Password:
+---------------------+----------------------------------+
| Field               | Value                            |
+---------------------+----------------------------------+
| domain_id           | default                          |
| enabled             | True                             |
| id                  | 319f34694728440eb8ffcb27b6dd8b8a |
| name                | neutron                          |
| password_expires_at | None                             |
+---------------------+----------------------------------+
```
```
openstack role add --project service --user neutron admin
```

```
openstack service create --name neutron \
  --description "OpenStack Networking" network

+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | OpenStack Networking             |
| enabled     | True                             |
| id          | f71529314dab4a4d8eca427e701d209e |
| name        | neutron                          |
| type        | network                          |
+-------------+----------------------------------+
```

Создайте конечные точки API для сервиса Сетей:
```
openstack endpoint create --region RegionOne \
  network public http://controller-virt:9696

+--------------+----------------------------------+
| Field        | Value                            |
+--------------+----------------------------------+
| enabled      | True                             |
| id           | 85d80a6d02fc4b7683f611d7fc1493a3 |
| interface    | public                           |
| region       | RegionOne                        |
| region_id    | RegionOne                        |
| service_id   | f71529314dab4a4d8eca427e701d209e |
| service_name | neutron                          |
| service_type | network                          |
| url          | http://controller:9696           |
+--------------+----------------------------------+

 openstack endpoint create --region RegionOne \
  network internal http://controller-virt:9696

+--------------+----------------------------------+
| Field        | Value                            |
+--------------+----------------------------------+
| enabled      | True                             |
| id           | 09753b537ac74422a68d2d791cf3714f |
| interface    | internal                         |
| region       | RegionOne                        |
| region_id    | RegionOne                        |
| service_id   | f71529314dab4a4d8eca427e701d209e |
| service_name | neutron                          |
| service_type | network                          |
| url          | http://controller:9696           |
+--------------+----------------------------------+

 openstack endpoint create --region RegionOne \
  network admin http://controller-virt:9696

+--------------+----------------------------------+
| Field        | Value                            |
+--------------+----------------------------------+
| enabled      | True                             |
| id           | 1ee14289c9374dffb5db92a5c112fc4e |
| interface    | admin                            |
| region       | RegionOne                        |
| region_id    | RegionOne                        |
| service_id   | f71529314dab4a4d8eca427e701d209e |
| service_name | neutron                          |
| service_type | network                          |
| url          | http://controller:9696           |
+--------------+----------------------------------+
```
Установка необходимых компонентов
```
yum install openstack-neutron openstack-neutron-ml2 \
  openstack-neutron-linuxbridge ebtables
```
Отредактируйте файл `/etc/neutron/neutron.conf`
```
[database]
...
connection = mysql+pymysql://neutrondb:NEUTRON_DBPASS@controller-virt/neutron

[DEFAULT]
...
core_plugin = ml2
service_plugins =
transport_url = rabbit://openstack:RABBIT_PASS@controller-virt
auth_strategy = keystone
notify_nova_on_port_status_changes = True
notify_nova_on_port_data_changes = True

[keystone_authtoken]
...
auth_uri = http://controller-virt:5000
auth_url = http://controller-virt:35357
memcached_servers = controller-virt:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = neutron
password = NEUTRON_PASS

[nova]
...
auth_url = http://controller-virt:35357
auth_type = password
project_domain_name = Default
user_domain_name = Default
region_name = RegionOne
project_name = service
username = nova
password = NOVA_PASS

[oslo_concurrency]
lock_path = /var/lib/neutron/tmp
```
Настраиваем плагин Modular Layer 2 (ML2).
Для этого редактируем файл `/etc/neutron/plugins/ml2/ml2_conf.ini`

```
[ml2]
...
type_drivers = flat,vlan
tenant_network_types =
mechanism_drivers = linuxbridge
extension_drivers = port_security

[ml2_type_flat]
...
flat_networks = provider

[securitygroup]
...
enable_ipset = True
```
Настраиваем Linux Bridge агента

Редактируем файл `/etc/neutron/plugins/ml2/linuxbridge_agent.ini`

```
[linux_bridge]
physical_interface_mappings = provider:eth0

[vxlan]
enable_vxlan = False

[securitygroup]
...
enable_security_group = True
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver
```

Настройка DHCP агента.
Редактируем файл `/etc/neutron/dhcp_agent.ini`

```
[DEFAULT]
...
interface_driver = neutron.agent.linux.interface.BridgeInterfaceDriver
dhcp_driver = neutron.agent.linux.dhcp.Dnsmasq
enable_isolated_metadata = True
```

Настройка агента метаданных.
Генерируем uuid: `uuidgen`

Редактируем файл `/etc/neutron/metadata_agent.ini`

```
nova_metadata_ip = controller
metadata_proxy_shared_secret = UUIDGEN_REZ
```
>Заменить NEUTRON_PASS and UUIDGEN_REZ

## Настройка вычислительной службы для использования сетевой службы

Редактируем `/etc/nova/nova.conf`

```
[neutron]
...
url = http://controller-virt:9696
auth_url = http://controller-virt:35357
auth_type = password
project_domain_name = Default
user_domain_name = Default
region_name = RegionOne
project_name = service
username = neutron
password = NEUTRON_PASS
service_metadata_proxy = True
metadata_proxy_shared_secret =UUIDGEN_REZ
```
>Заменить NEUTRON_PASS and UUIDGEN_REZ

Завершаем установку на управляющем узле
логинимся от root'a 
```
sudo su
```

Создаём ссылку
```
ln -s /etc/neutron/plugins/ml2/ml2_conf.ini /etc/neutron/plugin.ini
```

Заполняем базу данных
```
su -s /bin/sh -c "neutron-db-manage --config-file /etc/neutron/neutron.conf \
  --config-file /etc/neutron/plugins/ml2/ml2_conf.ini upgrade head" neutron
```

выходим из root'a

Перезапустите API сервис вычислительных ресурсов:
```
sudo systemctl restart openstack-nova-api.service
```
Запустите сервисы службы Сети и настройте их автоматический запуск при загрузке системы.
Для обеих сетевых опций:

```
sudo systemctl enable neutron-server.service \
  neutron-linuxbridge-agent.service neutron-dhcp-agent.service \
sudo systemctl start neutron-server.service neutron-l3-agent.service\
  neutron-linuxbridge-agent.service neutron-dhcp-agent.service \
  neutron-metadata-agent.service neutron-l3-agent.service
```

# Установка и настройка на compute-node

```
yum install openstack-neutron-linuxbridge ebtables ipset
```

Редактируем `/etc/neutron/neutron.conf`
```
[DEFAULT]
...
transport_url = rabbit://openstack:RABBIT_PASS@controller-virt
auth_strategy = keystone

[keystone_authtoken]
...
auth_uri = http://controller-virt:5000
auth_url = http://controller-virt:35357
memcached_servers = controller-virt:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = neutron
password = NEUTRON_PASS

[oslo_concurrency]
...
lock_path = /var/lib/neutron/tmp
```

Редактируем  `/etc/neutron/plugins/ml2/linuxbridge_agent.ini`

```
[linux_bridge]
bridge_mappings = provider:br0

[vxlan]
enable_vxlan = False

[securitygroup]
...
enable_security_group = True
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver
```
## Настраиваем вычислительную службу для использования сетевой службы

Редактируем файл `/etc/nova/nova.conf`

```
[neutron]
...
url = http://controller-virt:9696
auth_url = http://controller-virt:35357
auth_type = password
project_domain_name = Default
user_domain_name = Default
region_name = RegionOne
project_name = service
username = neutron
password = NEUTRON_PASS
```
> Заменить NEUTRON_PASS

Завершите установку¶


```
sudo systemctl restart openstack-nova-compute.service
```

```
sudo systemctl enable neutron-linuxbridge-agent.service
sudo systemctl start neutron-linuxbridge-agent.service 
```

# Решение проблемы с отсутствием сети на узлах

Чтобы просмотреть список введенных напрямую правил использовать команду
```
firewall-cmd --get-all-rules --direct
```
Чтобы обеспечить сеть на узлах для виртуальных машин, нужно добавить правило:
```
sudo firewall-cmd --permanent --direct --add-rule ipv4 filter FORWARD 0 -j ACCEPT
```
В случае работы с Linuxbridge и VXLAN на узле контроллера необходимо разрешить порт 8472/udp
```
firewall-cmd --add-port 8472/udp --permanent
firewall-cmd --reload
```