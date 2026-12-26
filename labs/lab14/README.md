# Лабораторная работа — Настройка протоколов CDP, LLDP и NTP

## Топология

![Топология](./imgs/topology_lab14.png)

## Таблица адресации

| Устройство | Интерфейс | IP-адрес | Маска подсети | Шлюз по умолчанию |
|---|---|---|---|---|
| R1 | Loopback1 | 172.16.1.1 | 255.255.255.0 | — |
| R1 | e0/0 | 10.22.0.1 | 255.255.255.0 | — |
| S1 | SVI VLAN 1 | 10.22.0.2 | 255.255.255.0 | 10.22.0.1 |
| S2 | SVI VLAN 1 | 10.22.0.3 | 255.255.255.0 | 10.22.0.1 |

## Задачи

* Часть 1. [Создание сети и настройка основных параметров устройства](#часть-1-создание-сети-и-настройка-основных-параметров-устройства)
* Часть 2. [Обнаружение сетевых ресурсов с помощью протокола CDP](#часть-2-обнаружение-сетевых-ресурсов-с-помощью-протокола-cdp)
* Часть 3. [Обнаружение сетевых ресурсов с помощью протокола LLDP](#часть-3-обнаружение-сетевых-ресурсов-с-помощью-протокола-lldp)
* Часть 4. [Настройка и проверка NTP](#часть-4-настройка-и-проверка-ntp)

## Создание сети и настройка основных параметров устройства
### Базовая настройка сетевых устройств

```bash
R1

en
conf t
hostname R1
no ip domain-lookup
enable secret class
line console 0
password cisco
login
exit
line vty 0 4
password cisco
login
exit
service password-encryption
banner motd #Authorized access only!#
int e0/0
ip add 10.22.0.1 255.255.255.0
no sh
exit
int lo1
ip add 172.16.1.1 255.255.255.0
end
copy run start

```

```bash
S1 - 2

en
conf t
hostname <name>
no ip domain-lookup
enable secret class
line console 0
password cisco
login
exit
line vty 0 4
password cisco
login
exit
service password-encryption
banner motd #Authorized access only!#
int vlan 1
ip add 10.22.0.x 255.255.255.0
no sh
exit
int range e0/1 - 3
shut
exit
ip default-gateway 10.22.0.1
end
copy run start
```
## Обнаружение сетевых ресурсов с помощью протокола CDP
```bash
R1#show cdp interface 

 cdp enabled interfaces : 4
 interfaces up          : 1
 interfaces down        : 3
R1#
```
> **Сколько интерфейсов участвует в объявлениях CDP? Какие из них активны?**
    4 порта учавствуют, 1 активен

> **Какая версия IOS используется на  S1?**
    Version 15.2
```bash
R1#show cdp entry S1
-------------------------
Device ID: S1
Entry address(es): 
  IP address: 10.22.0.2
Platform: Linux Unix,  Capabilities: Router Switch IGMP 
Interface: Ethernet0/0,  Port ID (outgoing port): Ethernet0/1
Holdtime : 162 sec
Second Port Status: Unknown

Version :
Cisco IOS Software, Linux Software (I86BI_LINUXL2-ADVENTERPRISEK9-M), Version 15.2(CML_NIGHTLY_20151103) ...ETC

```
> **Сколько пакетов имеет выход CDP?** - 37

```bash
R1#show cdp traffic 
CDP counters :
        Total packets output: 37, Input: 48
        Hdr syntax: 0, Chksum error: 0, Encaps failed: 0
        No memory: 0, Invalid packet: 0, 
        CDP version 1 advertisements output: 0, Input: 0
        CDP version 2 advertisements output: 37, Input: 48
```

Далее командой `no cdp run` отключаем протокол на всех устройствах.

## Обнаружение сетевых ресурсов с помощью протокола LLDP

Включаем везде lldp.
> **Что такое chassis ID  для коммутатора S2?**
    - уникальный идентификатор самого устройства

```bash
S1#show lldp entry S2

Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other
------------------------------------------------
Local Intf: Et0/0
Chassis id: aabb.cc00.2000   
Port id: Et0/0
Port Description: Ethernet0/0
System Name: S2

System Description: 
Cisco IOS Software, Linux Software (I86BI_LINUXL2-ADVENTERPRISEK9-M), Version 15.2(CML_NIGHTLY_20151103)FLO_DSGS7, EARLY DEPLOYMENT DEVELOPMENT BUILD, synced to  FLO_DSGS7_POSTCOLLAPSE_TEAM_TRACK_DSGS_PI5
Technical Support: http://www.cisco.com/techsuppor

Time remaining: 94 seconds
System Capabilities: B,R
Enabled Capabilities: R
Management Addresses:
    IP: 10.22.0.3
Auto Negotiation - not supported
Physical media capabilities - not advertised
Media Attachment Unit type - not advertised
Vlan ID: - not advertised
          
          
Total entries displayed: 1
```

## Настройка и проверка NTP
### Настройка сервера
`show clock` вывела нам `*00:25:20.438 UTC Sat Dec 26 2026`. Устанавливаем время `clock set 03:27:00 26 Dec 2026`. Делаем R1 главным сервером: `ntp master 4`.
### Настройка клиента
Текущее время:
|Switch | Date | Time | Day |
| - | - | - | - |
| S1 | Dec 26 2026 | 00:29:38.976 | Sat |
| S1 | Dec 26 2026 | 00:32:09.707 | Sat |

Настройка клиентов:
```bash
ntp server 10.22.0.1
ntp update-calendar

Проверка

S1#show ntp associations

  address         ref clock       st   when   poll reach  delay  offset   disp
*~10.22.0.1       127.127.1.1      4     23     64     1  1.000 27976.4 3939.0
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured

Проверка 2 - Есть небольшое расхождение, но в рамках нормы

R1#show clock detail 
03:38:02.384 UTC Sat Dec 26 2026
Time source is NTP


S1#show clock detail
03:37:37.942 UTC Sat Dec 26 2026
Time source is NTP
```
#### Вопрос для повторения
> **Для каких интерфейсов в пределах сети не следует использовать протоколы обнаружения сетевых ресурсов? Поясните ответ.**
    - Не следует использовать протокол на тех интерфейсах, что подключены в сторону чужой AS. Так же там, где невозможно гарантировать доверие к подключённому устройству (конечные хосты)
