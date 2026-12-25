# Лабораторная работа — Настройка NAT для IPv4

## Топология

![Топология](./imgs/topology_lab13.png)

## Таблица адресации

| Устройство | Интерфейс | IP-адрес | Маска подсети |
|---|---|---|---|
| R1 | e0/0 | 209.165.200.230 | 255.255.255.248 |
| R1 | e0/1 | 192.168.1.1 | 255.255.255.0 |
| R2 | e0/0 | 209.165.200.225 | 255.255.255.248 |
| R2 | Lo1 | 209.165.200.1 | 255.255.255.224 |
| S1 | VLAN 1 | 192.168.1.11 | 255.255.255.0 |
| S2 | VLAN 1 | 192.168.1.12 | 255.255.255.0 |
| PC-A | NIC | 192.168.1.2 | 255.255.255.0 |
| PC-B | NIC | 192.168.1.3 | 255.255.255.0 |

## Цели

* Часть 1. [Создание сети и настройка основных параметров устройств](#часть-1-создание-сети-и-настройка-основных-параметров-устройств)
* Часть 2. [Настройка и проверка NAT для IPv4](#часть-2-настройка-и-проверка-nat-для-ipv4)
* Часть 3. [Настройка и проверка PAT для IPv4 2](#часть-3-настройка-и-проверка-pat-для-ipv4-2)
* Часть 4. [Настройка и проверка статического NAT для IPv4](#часть-4-настройка-и-проверка-статического-nat-для-ipv4)

## Создание сети и настройка основных параметров устройств
```bash
en
conf t
hostname <name>
no ip domain-lookup
no ip route - только для коммутаторов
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
end
copy run start
```
НА R1
```bash
int e0/0                             
ip add 209.165.200.230 255.255.255.248 
exit 
int e0/1
ip add 192.168.1.1 255.255.255.0
R1(config-if)#exit
```

```bash R2
R2(config)#int e0/0
R2(config-if)#ip add 209.165.200.225 255.255.255.248
R2(config-if)#exit
R2(config)#int lo1
R2(config-if)#exit
*Dec 20 17:33:40.471: %LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback1, changed state to up
R2(config-if)#exit
R2(config)#int lo1
R2(config-if)#ip add 209.165.200.1 255.255.255.254
% Warning: use /31 mask on non point-to-point interface cautiously
R2(config-if)#ip add 209.165.200.1 255.255.255.224
R2(config-if)#exit
R2(config)# ip route 0.0.0.0 0.0.0.0 209.165.200.230
```

## Часть 2. Настройка и проверка NAT для IPv4

### Настройка NAT на R1

```bash
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat pool PUBLIC_ACCESS 209.165.200.226 209.165.200.228 netmask 255.255.255.248 

ip nat inside source list 1 pool PUBLIC_ACCESS

int e0/1
    ip nat inside
interface e0/0
    ip nat outside
```

### Проверка
```bash
VPCS> ping 209.165.200.1

209.165.200.1 icmp_seq=1 timeout
84 bytes from 209.165.200.1 icmp_seq=2 ttl=254 time=3.791 ms
84 bytes from 209.165.200.1 icmp_seq=3 ttl=254 time=2.848 ms
84 bytes from 209.165.200.1 icmp_seq=4 ttl=254 time=3.922 ms
84 bytes from 209.165.200.1 icmp_seq=5 ttl=254 time=2.746 ms

```
> **Во что был транслирован внутренний локальный адрес PC-B?**
    - Внутренний локальный ip был транслирован в 209.165.200.226
    
> **Какой тип адреса NAT является переведенным адресом?**
    - inside global 209.165.200.226

Ping c PC-A идет без проблем. Так же в выводе `show ip nat translations` видим новый транслированный `ip 209.165.200.227`

```bash
S1#ping 209.165.200.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 209.165.200.1, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)

# После проверок Очищаем NAT
```

## Настройка и проверка PAT для IPv4 2

```bash
# Удаляем команду преобразования на R1
no ip nat inside source list 1 pool PUBLIC_ACCESS 

# Добавляем PAT на R1
ip nat inside source list 1 pool PUBLIC_ACCESS overload

# Проверка:

VPCS> ping 209.165.200.1 -t  

209.165.200.1 icmp_seq=1 timeout
84 bytes from 209.165.200.1 icmp_seq=2 ttl=254 time=3.152 ms
84 bytes from 209.165.200.1 icmp_seq=3 ttl=254 time=3.477 ms
84 bytes from 209.165.200.1 icmp_seq=4 ttl=254 time=3.413 ms
84 bytes from 209.165.200.1 icmp_seq=5 ttl=254 time=3.353 ms
```
> **Во что был транслирован внутренний локальный адрес PC-B?**
    - 209.165.200.228

> **Какой тип адреса NAT является переведенным адресом?**
    - inside global 209.165.200.228
    
> **Чем отличаются выходные данные команды show ip nat translations из упражнения NAT?**
    До PAT: внизу вывода была сводка привязок Inside global - Inside local.
    После PAT: сводки нет (нет фиксированной привязки), записи живут только во время активного трафика и быстро исчезают.

Генерируем трафик с нескольких устройств для наблюдения PAT.

```bash
R1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
icmp 209.165.200.228:14513 192.168.1.2:14513 209.165.200.1:14513 209.165.200.1:14513
icmp 209.165.200.228:14769 192.168.1.2:14769 209.165.200.1:14769 209.165.200.1:14769
icmp 209.165.200.228:15025 192.168.1.2:15025 209.165.200.1:15025 209.165.200.1:15025
icmp 209.165.200.228:1024 192.168.1.2:15281 209.165.200.1:15281 209.165.200.1:1024
icmp 209.165.200.228:1025 192.168.1.2:15537 209.165.200.1:15537 209.165.200.1:1025
icmp 209.165.200.228:1026 192.168.1.2:15793 209.165.200.1:15793 209.165.200.1:1026
```
Действительно, внутренний глобальный адрес одинаков для обоих сеансов.

> Как маршрутизатор отслеживает, куда идут ответы?
    - По портам

```bash
# Снова все очищаем, добавляем PAT overload, указав внешний интерфейс.
ip nat inside source list 1 interface e0/0 overload

# Проверка
R1#show ip nat translations                             
Pro Inside global      Inside local       Outside local      Outside global
icmp 209.165.200.230:1024 192.168.1.2:18611 209.165.200.1:18611 209.165.200.1:1024
icmp 209.165.200.230:1025 192.168.1.2:18867 209.165.200.1:18867 209.165.200.1:1025
<...>
icmp 209.165.200.230:15795 192.168.1.3:15795 209.165.200.1:15795 209.165.200.1:15795
icmp 209.165.200.230:16051 192.168.1.3:16051 209.165.200.1:16051 209.165.200.1:16051
icmp 209.165.200.230:16307 192.168.1.3:16307 209.165.200.1:16307 209.165.200.1:16307

# Видим, что теперь все внутренние глобальные адреса сопоставляются с IP-адресом интерфейса e0/0
```

## Настройка и проверка статического NAT для IPv4

```bash
# Настройка статического сопоставления 

ip nat inside source static 192.168.1.2 209.165.200.229

# Проверка
R1#show ip nat translations  
Pro Inside global      Inside local       Outside local      Outside global
--- 209.165.200.229    192.168.1.2        ---                ---

# Запускаем пинг с R2
R2#ping 209.165.200.229       
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 209.165.200.229, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 2/3/6 ms

# Видим преобразование с 192.168.1.2 на 209.165.200.229, которое мы настроили ранее. Работает :)

R1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
icmp 209.165.200.229:0 192.168.1.2:0      209.165.200.225:0  209.165.200.225:0
--- 209.165.200.229    192.168.1.2        ---                ---

```