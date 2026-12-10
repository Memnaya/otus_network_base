# Лабораторная работа. Настройка протокола OSPFv2 для одной области

## Топология

![Топология](./imgs/topology_lab10.png)

## Таблица адресации

| Устройство | Интерфейс | IP-адрес | Маска подсети |
|---|---|---|---|
| R1 | e0/0 | 10.53.0.1 | 255.255.255.0 |
|  | Loopback 1 | 172.16.1.1 | 255.255.255.0 |
| R2 | e0/0 | 10.53.0.2 | 255.255.255.0 |
|  | Loopback 1 | 192.168.1.1 | 255.255.255.0 |

## Цели
* Часть 1. [Создание сети и настройка основных параметров устройства](#часть-1-создание-сети-и-настройка-основных-параметров-устройства)
* Часть 2. [Настройка и проверка базовой работы протокола OSPFv2 для одной области](#часть-2-настройка-и-проверка-базовой-работы-протокола-ospfv2-для-одной-области)
* Часть 3. [Оптимизация и проверка конфигурации OSPFv2 для одной области](#часть-3-оптимизация-и-проверка-конфигурации-ospfv2-для-одной-области)

## Часть 1. Создание сети и настройка основных параметров устройства
Создала сеть согласно топологии. Базовая настройка маршрутизаторов/коммутаторов:
```bash
en
conf t
hostname R1
no ip domain-lookup
no ip routing #только на коммутаторах, чтобы они работали как l2 устройства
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

## Часть 2. Настройка и проверка базовой работы протокола OSPFv2 для одной области

```bash
# Настройка адресов интерфейсов на каждом маршрутизаторе, как в таблице адресации.
                                    int e0/0
#                R1                                      R2
ip address 10.53.0.1 255.255.255.0      ip address 10.53.0.2 255.255.255.0
exit                                    exit
int loopback 1                          int loopback 1
ip address 172.16.1.1 255.255.255.0     ip address 192.168.1.1 255.255.255.0
exit                                    exit

# Настройка конфигурации OSPF с идентификатором процесса 56. Настройка статических идентификаторов, области и инструкций сетей.

                            router ospf 56
router-id 1.1.1.1                       router-id 2.2.2.2
network 10.53.0.0 0.0.0.255 area 0      network 10.53.0.0 0.0.0.255 area 0
end                                     network 192.168.1.0 0.0.0.255 area 0
                                        exit

# Проверка связности. R2 является DR, R1 - BDR соответственно. Приоритет равный, 2.2.2.2 > 1.1.1.1

R1#show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/DR         00:00:33    10.53.0.2       Ethernet0/0

R2#show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/BDR        00:00:38    10.53.0.1       Ethernet0/0

# Проверка присутствия loopback1 на R2 в таблице маршрутизации
R1#show ip route ospf
<...>
Gateway of last resort is not set

      192.168.1.0/32 is subnetted, 1 subnets
O        192.168.1.1 [110/11] via 10.53.0.2, 00:13:01, Ethernet0/0

# Проверка связности R1 -> R2 lo1

R1#ping 192.168.1.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 2/2/3 ms

```

## Часть 3. Оптимизация и проверка конфигурации OSPFv2 для одной области

```bash
# Настройка приоритета на R1 OSPF интерфейса e0/0 на 50, чтобы убедиться, что R1 является назначенным маршрутизатором.

#                   R1                               R2
int e0/0
ip ospf priority 50

# Настройка таймера OSPF на e0/0 каждого маршрутизатора для таймера приветствия, составляющего 30 секунд

                            ip ospf hello-interval 30

# Настройка статического маршрута по умолчанию на R1, который использует интерфейс Lo1 в качестве интерфейса выхода и распространение маршрута по умолчанию в OSPF.

ip route 0.0.0.0 0.0.0.0 Loopback 1
router ospf 56
default-information originate

# Добавление в конфигурацию, необходимую OSPF для обработки R2 Loopback 1 как сети точка-точка. Это приводит к тому, что OSPF объявляет Loopback 1 использует маску подсети интерфейса. 

interface Loopback 1
ip ospf network point-to-point

# Только на R2 добавьте конфигурацию, необходимую для предотвращения отправки объявлений OSPF в сеть Loopback 1.

router ospf 56
passive-interface Loopback 1

# Измение базовой пропускной способности для ОБОИХ маршрутизаторов и перезапуск OSPF. 

auto-cost reference-bandwidth 1000

# % OSPF: Reference bandwidth is changed.
#       Please ensure reference bandwidth is consistent across all routers.

clear ip ospf process

# *Dec 10 17:21:51.205: %OSPF-5-ADJCHG: Process 56, Nbr 2.2.2.2 on Ethernet0/0 from LOADING to FULL, Loading Done

```
### Провекрка выполненной оптимизации

```bash
# Приоритет интерфейса установлен равным 50, а временные интервалы — Hello 30, Dead 120, а тип сети по умолчанию — Broadcast.

R1#show ip ospf int e0/0
Ethernet0/0 is up, line protocol is up
  Internet Address 10.53.0.1/24, Area 0, Attached via Network Statement
  Process ID 56, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 100
  Topology-MTID    Cost    Disabled    Shutdown      Topology Name
        0           100       no          no            Base
  Transmit Delay is 1 sec, State BDR, Priority 50
  Designated Router (ID) 2.2.2.2, Interface address 10.53.0.2
  Backup Designated router (ID) 1.1.1.1, Interface address 10.53.0.1
  Timer intervals configured, Hello 30, Dead 120, Wait 120, Retransmit 5
    oob-resync timeout 120
    Hello due in 00:00:02

# R2 Loopback1 присутствует в таблице маршрутизации.

R1#show ip route ospf
<...>

Gateway of last resort is 0.0.0.0 to network 0.0.0.0
O     192.168.1.0/24 [110/101] via 10.53.0.2, 00:22:12, Ethernet0/0

# Единственная информация о маршруте OSPF  распространяемая по умолчанию маршрута R1
R2#show ip route ospf
<...>

Gateway of last resort is 10.53.0.1 to network 0.0.0.0
O*E2  0.0.0.0/0 [110/1] via 10.53.0.1, 00:24:06, Ethernet0/0

# Ping R2 -> R1 lo1

R2#ping 172.16.1.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 172.16.1.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 2/3/4 ms

```

- Почему стоимость OSPF для маршрута по умолчанию отличается от стоимости OSPF в R1 для сети 192.168.1.0/24?

Ответ: 192.168.1.0/24 - внутренний маршрут OSPF (O). Его стоимость накапливается по пути - cost выходного интерфейса R1 (e0/0) + cost, объявленный R2 для Loopback 1.

0.0.0.0/0 - внешний маршрут OSPF типа E2 (O*E2). Для E2 стоимость не накапливается.  Берётся знач-е, объявленное ASBR (R1) в LSA Type 5, без добавления внутренней стоимости пути до R1.

```bash
R1
Gateway of last resort is 0.0.0.0 to network 0.0.0.0

O     192.168.1.0/24 [110/101] via 10.53.0.2, 05:59:01, Ethernet0/0

# 1000 / 10 = 100 + 1 (cost, объявленный R2) = 101

R2
Gateway of last resort is 10.53.0.1 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 10.53.0.1, 06:00:28, Ethernet0/0
R2>

# Выполнение команды default-information originate выполнялось без указания метрики. По умолчанию это 1.
```