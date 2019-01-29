## Установка/сборка необходимых компонентов

* Установка [Open vSwitch](https://github.com/temasky/CentOS-Ceph-Openstack/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D1%81%D0%B5%D1%82%D0%B8-%D0%BD%D0%B0-CentOS.-openvSwitch)

### Установка DPDK

* Скачиваем архив и распаковываем его
> * &#35; - superuser
> * $ - user
```
$ cd /usr/src/
# wget http://fast.dpdk.org/rel/dpdk-18.11.tar.xz
$ tar xf dpdk-18.11.tar.xz
$ export DPDK_DIR=/usr/src/dpdk-18.11
$ cd $DPDK_DI
```
Ставим настройки для компиляции

```
sudo vi $DPDK_DIR/config/common_base.
```
Ищем и пишем
```
CONFIG_RTE_BUILD_SHARED_LIB=y
```

