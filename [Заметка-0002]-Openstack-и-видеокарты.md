## Openstack имеет возможность создавать инстансы с пробросом PCI устройств 

Для этого необходимо 

* 1 Создать алиас на на нужную нам видеокарту(ы)

находим нашу карту по шине 

```
lspci -n | grep [.*:.*] | awk 'BEGIN{print "PCI_BUSS VEND:PROD"}{print $1"  "$3}'
```

в  /etc/nova/nova.conf
```
[pci]
alias = { "vendor_id":"VENDOR_ID", "product_id":"PRODUCT_ID", "device_type":"type-PCI", "name":"new_alias" }

[filter_scheduler]
enabled_filters = RetryFilter, AvailabilityZoneFilter, ComputeFilter, ComputeCapabilitiesFilter, ImagePropertiesFilter, ServerGroupAntiAffinityFilter, ServerGroupAffinityFilter, PciPassthroughFilter
available_filters = nova.scheduler.filters.all_filters
```

* 2 На узлах с картами настроить nova-compute для взаимодействия с nova-scheduler
в  /etc/nova/nova.conf
```
[pci]
passthrough_whitelist = { "vendor_id": "VENDOR_ID", "product_id": "PRODUCT_ID" }
```

* 3 Задать параметры flavor'у

```
openstack flavor set flavor_name --property "pci_passthrough:alias"="new_alias:COUNT_DEV"
```

> COUNT_DEV количество устройств
