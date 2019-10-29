# Установка CentOS - minimal
Установщик CentOS 7 выглядит так.

![Alt text](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/images/1.%20%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0%20%D0%B8%20%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0%20CentOS%20minimal/1.png "Optional Title")

После настройки времени и языка переходим в раздел **INSTALLATION DESTINATION**
где выбираем диск, на который хотим поставить CentOS. Кроме того, выделите чекбокс "I will configure partiotioning".

![Alt text](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/images/1.%20%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0%20%D0%B8%20%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0%20CentOS%20minimal/2.png "Optional Title")

Нажмите Done. Перед вами появится меню настройки разделов. Нажмите "Click here to create them automatically", чтобы создать стандартную разметку.

![Alt text](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/images/1.%20%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0%20%D0%B8%20%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0%20CentOS%20minimal/2_1.png "Optional Title")

Перед вами появится следующая картина

![Alt text](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/images/1.%20%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0%20%D0%B8%20%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0%20CentOS%20minimal/3.png "Optional Title")

Создайте следующую разметку

![Alt text](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/images/1.%20%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0%20%D0%B8%20%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0%20CentOS%20minimal/4.png "Optional Title")

Нажмите Done

![Alt text](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/images/1.%20%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0%20%D0%B8%20%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0%20CentOS%20minimal/5.png "Optional Title")

И подтвердите изменения, нажав Accept Changes.

![Alt text](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/images/1.%20%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0%20%D0%B8%20%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0%20CentOS%20minimal/6.png "Optional Title")

Затем преходим в раздел **NETWORK & HOSTNAME**,где выбираем имя хоста

![Alt text](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/images/1.%20%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0%20%D0%B8%20%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0%20CentOS%20minimal/7.png "Optional Title")

![Alt text](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/images/1.%20%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0%20%D0%B8%20%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0%20CentOS%20minimal/8.png "Optional Title")

Нажимаем на Done и затем на Begin Installation

В разделе user не забываем сделать пользователя - администратором
![Alt text](https://github.com/temasky/CentOS-Ceph-Openstack/blob/master/images/1.%20%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0%20%D0%B8%20%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0%20CentOS%20minimal/9.png "Optional Title")

> Сделайте на всех узлах пользователя cephadmin. Пароль взять из KeePass





