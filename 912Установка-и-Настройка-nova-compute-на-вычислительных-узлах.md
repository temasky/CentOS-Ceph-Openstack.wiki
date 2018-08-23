## Установите и сконфигурируйте компоненты на вычислительных узлах
```
sudo yum install openstack-nova-compute
```
Отредактируйте файл `/etc/nova/nova.conf`
```
[DEFAULT]
...
my_ip = 172.17.2.XX
enabled_apis = osapi_compute,metadata
transport_url = rabbit://openstack:RABBIT_PASS@controller
use_neutron = True
firewall_driver = nova.virt.firewall.NoopFirewallDriver

[api]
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
username = nova
password = NOVA_PASS

[vnc]
...
enabled = True
vncserver_listen = 0.0.0.0
vncserver_proxyclient_address = $my_ip
novncproxy_base_url = http://controller:6080/vnc_auto.html

[glance]
...
api_servers = http://controller:9292


[oslo_concurrency]
...
lock_path = /var/lib/nova/tmp

[placement]
...
os_region_name = RegionOne
project_domain_name = Default
project_name = service
auth_type = password
user_domain_name = Default
auth_url = http://controller-virt:35357/v3
username = placement
password = PLACEMENT_PASS
```

Завершите установку

```
sudo systemctl enable libvirtd.service openstack-nova-compute.service
sudo systemctl start libvirtd.service openstack-nova-compute.service
```

Если вы выполнили пункт 11, то проверка осуществляется командой
```
openstack compute service list
```
Вывод должен быть таким

![](https://user-images.githubusercontent.com/32914555/40067319-9ab8a984-586e-11e8-88ca-6f3fef2bbbe8.png)

