# Лабораторная работа — Конфигурация безопасности коммутатора

## Топология

![Топология](./imgs/topology_lab12.png)

## Таблица адресации

| Устройство | Интерфейс | IP-адрес | Маска подсети | Шлюз по умолчанию |
|---|---|---|---|---|
| R1 | G0/0/1 | — | — | — |
| R1 | G0/0/1.20 | 10.20.0.1 | 255.255.255.0 | — |
| R1 | G0/0/1.30 | 10.30.0.1 | 255.255.255.0 | — |
| R1 | G0/0/1.40 | 10.40.0.1 | 255.255.255.0 | — |
| R1 | G0/0/1.1000 | — | — | — |
| R1 | Loopback1 | 172.16.1.1 | 255.255.255.0 | — |
| R2 | G0/0/1 | 10.20.0.4 | 255.255.255.0 | — |
| S1 | VLAN 20 | 10.20.0.2 | 255.255.255.0 | 10.20.0.1 |
| S2 | VLAN 20 | 10.20.0.3 | 255.255.255.0 | 10.20.0.1 |
| PC-A | NIC | 10.30.0.10 | 255.255.255.0 | 10.30.0.1 |
| PC-B | NIC | 10.40.0.10 | 255.255.255.0 | 10.40.0.1 |

## Таблица VLAN

| VLAN | Имя | Назначенный интерфейс |
|---|---|---|
| 20 | Management | S2: Et0/1 |
| 30 | Operations | S1: Et0/2 |
| 40 | Sales | S2: Et0/2 |
| 999 | ParkingLot | S1, S2: Et0/3 |
| 1000 | Собственная | — |

## Задачи

* Часть 1. [Создание сети и настройка основных параметров устройства](#часть-1-создание-сети-и-настройка-основных-параметров-устройства)
* Часть 2. [Настройка и проверка списков расширенного контроля доступа](#часть-2-настройка-и-проверка-списков-расширенного-контроля-доступа)

## Создание сети и настройка основных параметров устройств

### Настройка Vlan на коммутаторах:
```bash
====   S1 и S2 ====
vlan 20
name Management
exit
vlan 30
name Operations
exit
vlan 40
name Sales
exit
vlan 999
name ParkingLot
exit
vlan 1000
name Native
exit

=====  S1 =====                         ===== S2 =====

int range e0/3                          int e0/1
sw mode acc                             sw mode acc
sw acc vlan 999                         sw acc vlan 20
sh                                      no sh
exit                                    exit
int e0/2                                int e0/2
sw mode acc                             sw mode acc
sw acc vlan 30                          sw acc vlan 40
no sh                                   no sh
exit                                    exit
int range e0/0 - 1                      int e0/3
sw tr encapsulation dot1q               sw mode acc 
sw mode tr                              sw acc vlan 999
sw tr native vlan 1000                  sh
sw tr allowed vlan 20,30,40,1000        exit
                                        int e0/0 - транк, настройки аналогично с S1
```
### Настройка SVI 
```bash
int vlan 20
ip address 10.20.0.x 255.255.255.0
no sh
exit
ip default-gateway 10.20.0.1
```

> Выводы проверок не стала в лабораторную добавлять, но все корректно.

### Настройка маршрутизации
```bash
==== R1 ====
int e0/1.20
description Def-Gateway vlan 20
encapsulation dot1Q 20
ip address 10.20.0.1 255.255.255.0
exit
int e0/1.30
description Def-Gateway vlan 30
encapsulation dot1Q 30
ip address 10.30.0.1 255.255.255.0
exit
int e0/1.40
description Def-Gateway vlan 40
encapsulation dot1Q 40
ip address 10.40.0.1 255.255.255.0
exit
int e0/1.1000
description Native vlan
encapsulation dot1Q 1000
exit
int loopback1
ip add 172.16.1.1 255.255.255.0
exit
int e0/1
description Trunk to S1
no sh
exit

===== R2 ====
int e0/1
ip add 10.20.0.4 255.255.255.0
no sh
```

### Настройка удаленного доступа

```bash
===== На всех сетевых устройствах =====
conf t
username SSHadmin secret $cisco123!
ip domain-name ccna-lab.com
crypto key generate rsa modulus 1024
line vty 0 4
no password
transport input ssh
login local
```

### Включение защищенной веб-службы с проверкой подлинности на R1
```bash
ip http secure-server
ip http authentication local
```

### Настройка ip на PC и проверка связности

```bash
==== PC-A ====

PC-B> ping 10.40.0.10
84 bytes from 10.40.0.10 icmp_seq=1 ttl=63 time=3.551 ms
... (5 пакетов, все успешны)

PC-B> ping 10.20.0.1
84 bytes from 10.20.0.1 icmp_seq=1 ttl=255 time=1.840 ms
... (5 пакетов, все успешны)

==== PC-B ====
VPCS> ping 10.30.0.10
84 bytes from 10.30.0.10 icmp_seq=1 ttl=63 time=4.188 ms
... (5 пакетов, все успешны)

VPCS> ping 10.20.0.1
84 bytes from 10.20.0.1 icmp_seq=1 ttl=255 time=2.191 ms
... (5 пакетов, все успешны)

VPCS> ping 172.16.1.1
84 bytes from 172.16.1.1 icmp_seq=1 ttl=255 time=3.090 ms
... (5 пакетов, все успешны)

# https

VPCS> ping 10.20.0.1 -3 -p 443
Connect   443@10.20.0.1 seq=1 ttl=255 time=4.090 ms
SendData  443@10.20.0.1 seq=1 ttl=255 time=3.643 ms
... (5 попыток, Connect/SendData проходят)

VPCS> ping 172.16.1.1 -3 -p 443
Connect   443@172.16.1.1 seq=1 ttl=255 time=3.844 ms
SendData  443@172.16.1.1 seq=1 ttl=255 time=3.397 ms
... (5 попыток, все проходят)

ssh
VPCS> ping 10.20.0.1 -3 -p 22
Connect   22@10.20.0.1 seq=1 ttl=255 time=4.803 ms
SendData  22@10.20.0.1 seq=1 ttl=255 time=8.180 ms
Close     22@10.20.0.1 seq=1 ttl=255 time=97.868 ms
... (5 попыток, Connect/SendData проходят)

VPCS> ping 172.16.1.1 -3 -p 22
Connect   22@172.16.1.1 seq=1 ttl=255 time=4.149 ms
SendData  22@172.16.1.1 seq=1 ttl=255 time=2.766 ms
Close     22@172.16.1.1 timeout(59.072ms)
... (5 попыток, Connect/SendData проходят)
```
## Настройка и проверка списков расширенного контроля доступа

### Настройка списков

```bash
object-group network R1_INTs
 host 10.20.0.1
 host 10.30.0.1
 host 10.40.0.1
 exit

ip access-list extended Sales_Politics
#1 Сеть Sales не может использовать SSH в сети Management (но в  другие сети SSH разрешен). 
deny tcp 10.40.0.0 0.0.0.255 10.20.0.0 0.0.0.255 eq 22 log
#2 Сеть Sales не имеет доступа к IP-адресам в сети Management с помощью любого веб-протокола (HTTP/HTTPS). Сеть Sales также не имеет доступа к интерфейсам R1 с помощью любого веб-протокола. Разрешён весь другой веб-трафик (обратите внимание — Сеть Sales  может получить доступ к интерфейсу Loopback 1 на R1).
permit ip 10.40.0.0 0.0.0.255 host 172.16.1.1

deny tcp 10.40.0.0 0.0.0.255 object-group R1_INTs eq 80 log
deny tcp 10.40.0.0 0.0.0.255 object-group R1_INTs eq 443 log

#3 Сеть Sales не может отправлять эхо-запросы ICMP в сети Operations или Management. Разрешены эхо-запросы ICMP к другим адресатам. 
deny icmp 10.40.0.0 0.0.0.255 10.20.0.0 0.0.0.255 echo

permit ip any any
exit

int e0/1.40
ip access-group Sales_Politics in
exit

#4 Cеть Operations  не может отправлять ICMP эхозапросы в сеть Sales. Разрешены эхо-запросы ICMP к другим адресатам. 
ip access-list extended Operations_Politics
deny icmp 10.30.0.0 0.0.0.255 10.40.0.0 0.0.0.255 echo
permit ip any any
exit

int e0/1.30
ip access-group Operations_Politics in
exit

```
### Проверка политик

```bash
==== PC-A ====

VPCS> ping 10.40.0.10

*10.30.0.1 icmp_seq=1 ttl=255 time=2.044 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.30.0.1 icmp_seq=2 ttl=255 time=1.780 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.30.0.1 icmp_seq=3 ttl=255 time=2.223 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.30.0.1 icmp_seq=4 ttl=255 time=1.569 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.30.0.1 icmp_seq=5 ttl=255 time=2.174 ms (ICMP type:3, code:13, Communication administratively prohibited)

VPCS> ping 10.20.0.1 

84 bytes from 10.20.0.1 icmp_seq=1 ttl=255 time=1.027 ms
84 bytes from 10.20.0.1 icmp_seq=2 ttl=255 time=1.390 ms
84 bytes from 10.20.0.1 icmp_seq=3 ttl=255 time=1.593 ms
84 bytes from 10.20.0.1 icmp_seq=4 ttl=255 time=1.724 ms
84 bytes from 10.20.0.1 icmp_seq=5 ttl=255 time=1.382 ms

==== PC-B ====

VPCS> ping 10.30.0.10 

В таблице указано, что должен быть сбой, но в требованиях не указано, что должен быть реализован запрет на icmp И в Operations, И в Sales. Я выбрала повесить запрет только на Sales. Можно было бы повесить запрет 51 строчкой, так как на 60 у меня общее правило для всего остального трафика: 60 permit ip any any (10 matches)

51 deny icmp 10.40.0.0 0.0.0.255 10.30.0.0 0.0.0.255 echo


84 bytes from 10.30.0.10 icmp_seq=1 ttl=63 time=3.119 ms
84 bytes from 10.30.0.10 icmp_seq=2 ttl=63 time=3.206 ms
84 bytes from 10.30.0.10 icmp_seq=3 ttl=63 time=3.424 ms
84 bytes from 10.30.0.10 icmp_seq=4 ttl=63 time=2.889 ms
84 bytes from 10.30.0.10 icmp_seq=5 ttl=63 time=3.499 ms

VPCS> ping 10.20.0.1 

*10.40.0.1 icmp_seq=1 ttl=255 time=2.421 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.40.0.1 icmp_seq=2 ttl=255 time=2.154 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.40.0.1 icmp_seq=3 ttl=255 time=2.065 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.40.0.1 icmp_seq=4 ttl=255 time=2.241 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.40.0.1 icmp_seq=5 ttl=255 time=2.069 ms (ICMP type:3, code:13, Communication administratively prohibited)

VPCS> ping 172.16.1.1 

84 bytes from 172.16.1.1 icmp_seq=1 ttl=255 time=2.682 ms
84 bytes from 172.16.1.1 icmp_seq=2 ttl=255 time=2.061 ms
84 bytes from 172.16.1.1 icmp_seq=3 ttl=255 time=1.886 ms
84 bytes from 172.16.1.1 icmp_seq=4 ttl=255 time=2.453 ms
84 bytes from 172.16.1.1 icmp_seq=5 ttl=255 time=1.946 ms

VPCS> ping 10.20.0.1 -3 -p 443 

*10.40.0.1 tcp_seq=1 ttl=255 time=2.954 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.40.0.1 tcp_seq=3 ttl=255 time=2.361 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.40.0.1 tcp_seq=5 ttl=255 time=2.321 ms (ICMP type:3, code:13, Communication administratively prohibited)

VPCS> ping 172.16.1.1 -3 -p 443

Connect   443@172.16.1.1 seq=1 ttl=255 time=2.570 ms
SendData  443@172.16.1.1 seq=1 ttl=255 time=2.562 ms
Close     443@172.16.1.1 seq=1 ttl=255 time=343.766 ms
Connect   443@172.16.1.1 seq=2 ttl=255 time=2.502 ms
SendData  443@172.16.1.1 seq=2 ttl=255 time=4.043 ms
Close     443@172.16.1.1 seq=2 ttl=255 time=5.188 ms
Connect   443@172.16.1.1 seq=3 ttl=255 time=6.167 ms
SendData  443@172.16.1.1 seq=3 ttl=255 time=3.626 ms
Close     443@172.16.1.1 seq=3 ttl=255 time=3.161 ms
Connect   443@172.16.1.1 seq=4 ttl=255 time=6.245 ms
SendData  443@172.16.1.1 seq=4 ttl=255 time=2.669 ms
Close     443@172.16.1.1 seq=4 ttl=255 time=5.213 ms
Connect   443@172.16.1.1 seq=5 ttl=255 time=5.726 ms
SendData  443@172.16.1.1 seq=5 ttl=255 time=3.373 ms
Close     443@172.16.1.1 seq=5 ttl=255 time=1.682 ms

VPCS> ping 10.20.0.4 -3 -p 22

*10.40.0.1 tcp_seq=1 ttl=255 time=3.745 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.40.0.1 tcp_seq=3 ttl=255 time=2.978 ms (ICMP type:3, code:13, Communication administratively prohibited)
*10.40.0.1 tcp_seq=5 ttl=255 time=2.833 ms (ICMP type:3, code:13, Communication administratively prohibited)


VPCS> ping 172.16.1.1 -3 -p 22

Connect   22@172.16.1.1 seq=1 ttl=255 time=3.945 ms
SendData  22@172.16.1.1 seq=1 ttl=255 time=3.876 ms
Close     22@172.16.1.1 timeout(22.130ms)
Connect   22@172.16.1.1 seq=2 ttl=255 time=11.209 ms
SendData  22@172.16.1.1 seq=2 ttl=255 time=5.083 ms
Close     22@172.16.1.1 timeout(15.688ms)
Connect   22@172.16.1.1 seq=3 ttl=255 time=9.368 ms
SendData  22@172.16.1.1 seq=3 ttl=255 time=4.947 ms
Close     22@172.16.1.1 timeout(13.359ms)
Connect   22@172.16.1.1 seq=4 ttl=255 time=10.522 ms
SendData  22@172.16.1.1 seq=4 ttl=255 time=3.756 ms
Close     22@172.16.1.1 timeout(10.106ms)
Connect   22@172.16.1.1 seq=5 ttl=255 time=7.186 ms
SendData  22@172.16.1.1 seq=5 ttl=255 time=4.302 ms
Close     22@172.16.1.1 timeout(13.566ms)

```