# Лабораторная работа — Конфигурация безопасности коммутатора

## Топология

![Топология](./imgs/topology_lab9.png)

## Таблица адресации

| Устройство | Интерфейс/VLAN | IP-адрес | Маска подсети |
|---|---|---|---|
| R1 | G0/0/1 | 192.168.10.1 | 255.255.255.0 |
| R1 | Loopback 0 | 10.10.1.1 | 255.255.255.0 |
| S1 | VLAN 10 | 192.168.10.201 | 255.255.255.0 |
| S2 | VLAN 10 | 192.168.10.202 | 255.255.255.0 |
| PC A | NIC | DHCP | 255.255.255.0 |
| PC B | NIC | DHCP | 255.255.255.0 |

## Цели
* Часть 1. [Настройка основного сетевого устройства](#часть-1-настройка-основного-сетевого-устройства)
* Часть 2. [Настройка сетей VLAN](#часть-2-настройка-сетей-vlan)
* Часть 3. [Настройки безопасности коммутатора](#часть-3-настройки-безопасности-коммутатора)

### Часть 1. Настройка основного сетевого устройства

- Создать сеть.
    Сделано, согласно топологии, устройства инициализированы.
- Настроить маршрутизатор R1.
    Был использован скрип из методички.
    ```bash
    # Проверка связности
    VPCS> dhcp
    DDORA IP 192.168.10.10/24 GW 192.168.10.1

    VPCS> ping 192.168.10.11 #pc-a

    84 bytes from 192.168.10.11 icmp_seq=1 ttl=64 time=10.030 ms
    84 bytes from 192.168.10.11 icmp_seq=2 ttl=64 time=12.445 ms
    84 bytes from 192.168.10.11 icmp_seq=3 ttl=64 time=11.639 ms
    84 bytes from 192.168.10.11 icmp_seq=4 ttl=64 time=12.648 ms

    ```
- Настроить и проверить основные параметры коммутаторов.
    Произвела базовую настройку, ко всем служебным интерфейсам добавлено описание. Был установлен шлюз для vlan управления.

### Часть 2. Настройка сетей VLAN

- Настроить VLAN 10.
- Настроить SVI для VLAN 10.
- Настроить VLAN 333 с именем Native на S1 и S2.
- Настроить VLAN 999 с именем ParkingLot на S1 и S2.

    ```bash
    vlan 10
    name Management
    interface vlan 10
    ip address 192.168.10.20x 255.255.255.0
    description Management SVI
    no sh
    vlan 333
    name Native
    vlan 999
    name ParkingLot
    ```

### Часть 3. Настройки безопасности коммутатора

- Реализовать магистральные соединения 802.1Q.
    ```bash
    int gi0/2
    switchport trunk encapsulation dot1q
    switchport mode trunk
    switchport trunk native vlan 333
    switchport nonegotiate


    S1#show int gi0/2 switchport | include Negotiation
    Negotiation of Trunking: Off

    ```
- Настроить порты доступа.
    ```bash
    #S1
    interface range gi0/0, gi0/1
    switchport mode access
    switchport access vlan 10
    description Access ports VLAN 10 (Management)
    no sh

    #S2
    interface range gi0/0
    switchport mode access
    switchport access vlan 10
    description Access ports VLAN 10 (Management)
    no sh
    ```
- Обеспечить безопасность неиспользуемых портов коммутатора.
    ```bash
    #S1
    interface range gi0/3
    switchport mode access
    switchport access vlan 999
    description Unused port (ParkingLot)
    sh

    S1#show int status
    Port      Name               Status       Vlan       Duplex  Speed Type
    Gi0/0     Access ports VLAN  connected    10           auto   auto unknown
    Gi0/1     Access ports VLAN  connected    10           auto   auto unknown
    Gi0/2     Link to S2         connected    trunk        auto   auto unknown
    Gi0/3     Unused port (Parki disabled     999          auto   auto unknown

    #S2
    interface range gi0/1, gi0/3
    switchport mode access
    switchport access vlan 999
    description Unused port (ParkingLot)
    sh

    S2#show int status
    Port      Name               Status       Vlan       Duplex  Speed Type
    Gi0/0     Access port VLAN 1 connected    10           auto   auto unknown
    Gi0/1     Unused port (Parki disabled     999          auto   auto unknown
    Gi0/2     Link to S1         connected    trunk        auto   auto unknown
    Gi0/3     Unused port (Parki disabled     999          auto   auto unknown
    ```

- Документировать и реализовать функции безопасности порта (Port Security).
    - На S1 включите защиту порта на gi0/1 со следующими настройками:
        - Максимальное количество записей MAC-адресов: 3
        - Режим безопасности: restrict
        - Aging time: 60 мин.
        - Aging type: неактивный
    - S2 Gi0/0:
        - Максимальное количество записей MAC-адресов: 2
    ```bash
    #S1
    int gi0/1
    switchport port-security
    switchport port-security maximum 3
    switchport port-security violation restrict
    switchport port-security aging time 60
    switchport port-security aging type inactivity
    exit
    ```
| Функция | Значение |
|---|---|
| Защита портов | Enabled |
| Состояние порта | Secure-up |
| Режим проверки на нарушение безопасности | Restrict |
| Aging Time | 60 минут |
| Aging Type | Inactivity |
| Secure Static Address Aging | Disabled |
| Максимальное количество записей MAC-адресов | 3 |
| Всего MAC-адресов | 1 |
| Настроенных MAC-адресов (статических) | 0 |
| Sticky MAC-адресов | 0 |
| Последний источник:Vlan | 0050.7966.6804:10 |
| Счётчик нарушений безопасности | 0 |

 ```bash
    #S2
    int gi0/0
    switchport port-security
    switchport port-security maximum 2
    switchport port-security violation protect
    switchport port-security aging time 60
    switchport port-security mac-address sticky
    end
```

| Функция | Значение |
|---|---|
| Защита портов | Enabled |
| Состояние порта | Secure-up |
| Режим проверки на нарушение безопасности | Protect |
| Aging Time | 60 минут |
| Aging Type | Inactivity |
| Secure Static Address Aging | Disabled |
| Максимальное количество записей MAC-адресов | 2 |
| Всего MAC-адресов | 1 |
| Настроенных MAC-адресов (статических) | 0 |
| Sticky MAC-адресов | 1 |
| Последний источник:Vlan | 0050.7966.6805:10 |
| Счётчик нарушений безопасности | 0 |

- Реализовать безопасность DHCP snooping.
```bash
    conf t
        ip dhcp snooping
        ip dhcp snooping vlan 10
        int gi0/2
            ip dhcp snooping trust
        exit
        int gi0/0
            ip dhcp snooping limit rate 5
        end

    # В общем-то обновление адреса ничего не поменяло. Мне выдал сервер тот же ip.

    VPCS> ip dhcp
    DORA IP 192.168.10.11/24 GW 192.168.10.1

    VPCS>
    VPCS> ip dhcp -x

    VPCS> ip dhcp -r
    DDORA IP 192.168.10.11/24 GW 192.168.10.1

    VPCS> ip dhcp -d
    Opcode: 1 (REQUEST)
    Client IP Address: 0.0.0.0
    Your IP Address: 0.0.0.0
    Server IP Address: 0.0.0.0
    Gateway IP Address: 0.0.0.0
    Client MAC Address: 00:50:79:66:68:05
    Option 53: Message Type = Discover
    Option 12: Host Name = VPCS
    Option 61: Client Identifier = Hardware Type=Ethernet MAC Address = 00:50:79:66:68:05

    Opcode: 2 (REPLY)
    Client IP Address: 0.0.0.0
    Your IP Address: 192.168.10.11
    Server IP Address: 0.0.0.0
    Gateway IP Address: 0.0.0.0
    Client MAC Address: 00:50:79:66:68:05
    Option 53: Message Type = Offer
    Option 54: DHCP Server = 192.168.10.1
    Option 51: Lease Time = 86391
    Option 58: Renewal Time = 43195
    Option 59: Rebinding Time = 75586
    Option 1: Subnet Mask = 255.255.255.0
    Option 3: Router = 192.168.10.1
    Option 15: Domain = CCNA2.Lab-11.6.1

    Opcode: 1 (REQUEST)
    Client IP Address: 192.168.10.11
    Your IP Address: 0.0.0.0
    Server IP Address: 0.0.0.0
    Gateway IP Address: 0.0.0.0
    Client MAC Address: 00:50:79:66:68:05
    Option 53: Message Type = Request
    Option 54: DHCP Server = 192.168.10.1
    Option 50: Requested IP Address = 192.168.10.11
    Option 61: Client Identifier = Hardware Type=Ethernet MAC Address = 00:50:79:66:68:05
    Option 12: Host Name = VPCS

    Opcode: 2 (REPLY)
    Client IP Address: 192.168.10.11
    Your IP Address: 192.168.10.11
    Server IP Address: 0.0.0.0
    Gateway IP Address: 0.0.0.0
    Client MAC Address: 00:50:79:66:68:05
    Option 53: Message Type = Ack
    Option 54: DHCP Server = 192.168.10.1
    Option 51: Lease Time = 86400
    Option 58: Renewal Time = 43200
    Option 59: Rebinding Time = 75600
    Option 1: Subnet Mask = 255.255.255.0
    Option 3: Router = 192.168.10.1
    Option 15: Domain = CCNA2.Lab-11.6.1

    IP 192.168.10.11/24 GW 192.168.10.1

    S2#show ip dhcp snooping binding
    MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
    ------------------  ---------------  ----------  -------------  ----  ----------
    00:50:79:66:68:05   192.168.10.11    86322       dhcp-snooping   10    GigabitEthernet0/0
    Total number of bindings: 1
```
- Реализовать PortFast и BPDU Guard.
```bash
#S1
int gi0/1
    spanning-tree portfast
    spanning-tree bpduguard enable
end
#S2
int gi0/0
    spanning-tree portfast
    spanning-tree bpduguard enable
end
```
- Проверить сквозную связанность. (Все пропинговала)
```bash
VPCS> show ip

NAME        : VPCS[1]
IP/MASK     : 192.168.10.10/24
GATEWAY     : 192.168.10.1
DNS         :
DHCP SERVER : 192.168.10.1
DHCP LEASE  : 83457, 86400/43200/75600
DOMAIN NAME : CCNA2.Lab-11.6.1
MAC         : 00:50:79:66:68:04
LPORT       : 20000
RHOST:PORT  : 127.0.0.1:30000
MTU         : 1500

VPCS> ping 192.168.10.11

84 bytes from 192.168.10.11 icmp_seq=1 ttl=64 time=10.429 ms
84 bytes from 192.168.10.11 icmp_seq=2 ttl=64 time=11.767 ms
84 bytes from 192.168.10.11 icmp_seq=3 ttl=64 time=11.005 ms
84 bytes from 192.168.10.11 icmp_seq=4 ttl=64 time=11.362 ms
84 bytes from 192.168.10.11 icmp_seq=5 ttl=64 time=13.564 ms

VPCS> ping 192.168.10.1

84 bytes from 192.168.10.1 icmp_seq=1 ttl=255 time=10.572 ms
84 bytes from 192.168.10.1 icmp_seq=2 ttl=255 time=10.302 ms
84 bytes from 192.168.10.1 icmp_seq=3 ttl=255 time=9.425 ms
84 bytes from 192.168.10.1 icmp_seq=4 ttl=255 time=9.684 ms
84 bytes from 192.168.10.1 icmp_seq=5 ttl=255 time=10.124 ms

VPCS> ping 192.168.10.202

84 bytes from 192.168.10.202 icmp_seq=1 ttl=255 time=11.784 ms
84 bytes from 192.168.10.202 icmp_seq=2 ttl=255 time=9.689 ms
84 bytes from 192.168.10.202 icmp_seq=3 ttl=255 time=9.465 ms
84 bytes from 192.168.10.202 icmp_seq=4 ttl=255 time=10.790 ms
84 bytes from 192.168.10.202 icmp_seq=5 ttl=255 time=9.112 ms

VPCS> ping 10.10.1.1

84 bytes from 10.10.1.1 icmp_seq=1 ttl=255 time=9.380 ms
84 bytes from 10.10.1.1 icmp_seq=2 ttl=255 time=9.936 ms
84 bytes from 10.10.1.1 icmp_seq=3 ttl=255 time=8.118 ms
84 bytes from 10.10.1.1 icmp_seq=4 ttl=255 time=8.210 ms
84 bytes from 10.10.1.1 icmp_seq=5 ttl=255 time=8.621 ms

VPCS> ping 192.168.10.201

84 bytes from 192.168.10.201 icmp_seq=1 ttl=255 time=10.069 ms
84 bytes from 192.168.10.201 icmp_seq=2 ttl=255 time=5.922 ms
84 bytes from 192.168.10.201 icmp_seq=3 ttl=255 time=6.440 ms
84 bytes from 192.168.10.201 icmp_seq=4 ttl=255 time=8.766 ms
84 bytes from 192.168.10.201 icmp_seq=5 ttl=255 time=6.523 ms

```