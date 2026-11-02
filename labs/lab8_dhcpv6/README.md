# Лабораторная работа - Реализация DHCPv4
## ![топология](./imgs/topology_lab8_dhcpv6.png)
## Таблица адресации

| Устройство | Интерфейс | IPv6-адрес |
|---|---|---|
| R1 | Gi0/0 | 2001:db8:acad:2::1/64 |
| R1 | Gi0/0 | fe80::1 |
| R1 | Gi0/1 | 2001:db8:acad:1::1/64 |
| R1 | Gi0/1 | fe80::1 |
| R2 | Gi0/0 | 2001:db8:acad:2::2/64 |
| R2 | Gi0/0 | fe80::2 |
| R2 | Gi0/1 | 2001:db8:acad:3::1/64 |
| R2 | Gi0/1 | fe80::1 |
| PC-A | NIC | DHCP |
| PC-B | NIC | DHCP |

## Задачи:

* Часть 1. [Создание сети и настройка основных параметров устройства](#создание-сети-и-настройка-основных-параметров-устройства)
* Часть 2. [Проверка назначения адреса SLAAC от R1](#проверка-назначения-адреса-slaac-от-r1)
* Часть 3. [Настройка и проверка сервера DHCPv6 без гражданства на R1](#настройка-и-проверка-сервера-dhcpv6-без-гражданства-на-r1)
* Часть 4. [Настройка и проверка состояния DHCPv6 сервера на R1](#настройка-и-проверка-состояния-dhcpv6-сервера-на-r1)
* Часть 5. [Настройка и проверка DHCPv6 Relay на R2](#настройка-и-проверка-dhcpv6-relay-на-r2)

## Создание сети и настройка основных параметров устройства

Базовая настройка маршрутизаторов:

```bash
en
conf t
hostname R1
no ip domain-lookup
enable secret class
line console 0
 password cisco
 login
line vty 0 4
 password cisco
 login
service password-encryption
banner motd @Authorized access only!@
ipv6 unicast-routing
do copy run start
```

Настройка интерфейсов и маршрутизации для обоих маршрутизаторов

```bash
=== R1 ===
int gi0/0
ipv6 address 2001:db8:acad:2::1/64
ipv6 address fe80::1 link-local
no sh
exit
int gi0/1
ipv6 address 2001:db8:acad:1::1/64
ipv6 address fe80::1 link-local
no sh
exit

ipv6 route ::/0 2001:db8:acad:2::2


=== R2 ===
int gi0/0
ipv6 address 2001:db8:acad:2::2/64
ipv6 address fe80::2 link-local
no sh
exit
int gi0/1
ipv6 address 2001:db8:acad:3::1/64
ipv6 address fe80::1 link-local
no sh
exit

ipv6 route ::/0 2001:db8:acad:2::1
```
## Проверка назначения адреса SLAAC от R1

```bash
=== PC-A ===
VPCS> show ipv6

NAME              : VPCS[1]
LINK-LOCAL SCOPE  : fe80::250:79ff:fe66:6801/64
GLOBAL SCOPE      : 2001:db8:acad:1:2050:79ff:fe66:6801/64
DNS               :
ROUTER LINK-LAYER : 50:00:00:05:00:01
MAC               : 00:50:79:66:68:01
LPORT             : 20000
RHOST:PORT        : 127.0.0.1:30000
MTU:              : 1500

```
Откуда взялась часть адреса с идентификатором хоста? - создалась автоматически по EUI-64 из мак адреса

## Настройка и проверка сервера DHCPv6 без гражданства на R1

```bash
ipv6 dhcp pool R1-STATELESS
    dns-server 2001:db8:acad::254
    domain-name STATELESS.com
    exit
int gi0/1
    ipv6 nd other-config-flag 
    ipv6 dhcp server R1-STATELESS
```
Перезапускаем PC-A. К сожалению, ничего не поменялось. Проверка на PC-A (VPCS) не отображает полученные по DHCPv6 параметры DNS из-за ограничений эмулятора VPCS, который не поддерживает полноценный клиент Stateless DHCPv6. Работоспособность сервера подтверждена выводом show ipv6 int g0/1 на R1, где присутствует строка "Hosts use DHCP to obtain other configuration".

Проверяем связность до gi0/1 R2.

```bash
VPCS> ping 2001:db8:acad:3::1

2001:db8:acad:3::1 icmp6_seq=1 ttl=63 time=31.886 ms
2001:db8:acad:3::1 icmp6_seq=2 ttl=63 time=17.035 ms
2001:db8:acad:3::1 icmp6_seq=3 ttl=63 time=13.911 ms
2001:db8:acad:3::1 icmp6_seq=4 ttl=63 time=12.573 ms
^C

```

## Настройка и проверка состояния DHCPv6 сервера на R1

```bash
ipv6 dhcp pool R2-STATEFUL
    address prefix 2001:db8:acad:3:aaa::/80
    dns-server 2001:db8:acad::254
    domain-name STATEFUL.com
    exit
interface gi0/0
    ipv6 dhcp server R2-STATEFUL
    exit
do copy run start

R1#show ipv6 dhcp pool
DHCPv6 pool: R1-STATELESS
  DNS server: 2001:DB8:ACAD::254
  Domain name: STATELESS.com
  Active clients: 0
DHCPv6 pool: R2-STATEFUL
  Address allocation prefix: 2001:DB8:ACAD:3:AAA::/80 valid 172800 preferred 86400 (0 in use, 0 conflicts)
  DNS server: 2001:DB8:ACAD::254
  Domain name: STATEFUL.com
  Active clients: 0

```

```bash
VPCS> show ipv6

NAME              : VPCS[1]
LINK-LOCAL SCOPE  : fe80::250:79ff:fe66:6802/64
GLOBAL SCOPE      : 2001:db8:acad:3:2050:79ff:fe66:6802/64
DNS               :
ROUTER LINK-LAYER : 50:00:00:06:00:01
MAC               : 00:50:79:66:68:02
LPORT             : 20000
RHOST:PORT        : 127.0.0.1:30000
MTU:              : 1500
```
## Настройка и проверка DHCPv6 Relay на R2

```bash
int gi0/1
    ipv6 nd managed-config-flag
    ipv6 dhcp relay destination 2001:db8:acad:2::1 gi0/0
    exit
do copy run start

show ipv6 dhcp int gi0/1
GigabitEthernet0/1 is in relay mode
  Relay destinations:
    2001:DB8:ACAD:2::1
    2001:DB8:ACAD:2::1 via GigabitEthernet0/0

```

```bash
VPCS> ping 2001:db8:acad:1::1

2001:db8:acad:1::1 icmp6_seq=1 ttl=63 time=48.317 ms
2001:db8:acad:1::1 icmp6_seq=2 ttl=63 time=11.622 ms
2001:db8:acad:1::1 icmp6_seq=3 ttl=63 time=16.687 ms
2001:db8:acad:1::1 icmp6_seq=4 ttl=63 time=8.081 ms
2001:db8:acad:1::1 icmp6_seq=5 ttl=63 time=12.867 ms

```