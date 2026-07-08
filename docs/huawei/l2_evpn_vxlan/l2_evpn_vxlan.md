### L2 EVPN/VXLAN на коммутаторах Huawei s6330

### Схема включения коммутаторов:

<div align="center">
<img src="schema.jpg" alt="schema"/>
</div>

Для тестов я выбрал схему где спайны в одной AS, а лифы каждый в своей.\
Спайн всего один, т.к. не хватило коммутаторов для полноценной топологии, тестирую на реальном оборудовании, а не симуляторе.

Хост 1 и хост 2 - просто коммутаторы с ip адресом на влан интерфейсе, имитируют клиента.\
Я пропущу настройку портов и ip адресов, т.к. тут всё стандартно. Для связности запущен IS-IS.\
Начну с настройки BGP EVPN.

### Spine1:
```
bgp 65000
 peer 1.1.1.1 as-number 65001
 peer 1.1.1.1 ebgp-max-hop 255
 peer 1.1.1.1 connect-interface LoopBack0
 peer 2.2.2.2 as-number 65002
 peer 2.2.2.2 ebgp-max-hop 255
 peer 2.2.2.2 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  undo peer 1.1.1.1 enable
  undo peer 2.2.2.2 enable
 #
 l2vpn-family evpn
  undo policy vpn-target
  peer 1.1.1.1 enable
  peer 1.1.1.1 next-hop-invariable        
  peer 2.2.2.2 enable                     
  peer 2.2.2.2 next-hop-invariable
```

Здесь в настройках address family evpn мы отключаем проверку RT (undo policy vpn-target). Без этого коммутатор будет отбрасывать маршруты с vpn которых нет на саммом коммутаторе. А учитывая, что это спайн, клиентов у него нет, и отбрасывать он будет всё.

Далее для пиров мы указываем next-hop-invariable, для того что бы коммутатор не менял next-hop при рассылке маршрутов. Если как в классическом eBGP он будет указывать себя, то пакеты на нём будут дропаться, т.к. он не в курсе не про какие VXLANы.

### Leaf1:

```
bgp 65001
 peer 11.11.11.11 as-number 65000         
 peer 11.11.11.11 ebgp-max-hop 255
 peer 11.11.11.11 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  undo peer 11.11.11.11 enable
 #
 l2vpn-family evpn
  policy vpn-target
  peer 11.11.11.11 enable
```

### Leaf2:

```
bgp 65002
 peer 11.11.11.11 as-number 65000
 peer 11.11.11.11 ebgp-max-hop 255        
 peer 11.11.11.11 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  undo peer 11.11.11.11 enable
 #
 l2vpn-family evpn
  policy vpn-target
  peer 11.11.11.11 enable
```

Переходим к VXLAN.\
Создаём интерфейс nve на лифе 1:
```
interface Nve1
 source 1.1.1.1
 vni 10010 head-end peer-list protocol bgp
```

nve это vxlan интерфейс, в нём указываем source адрес VTEPа, а так же vni, и то, что передаются они через протокол BGP.


Далее создаём впн инстанс:
```
evpn vpn-instance evpn10 bd-mode
 route-distinguisher 1.1.1.1:10010        
 vpn-target 100:10 export-extcommunity
 vpn-target 100:10 import-extcommunity
```

Бридж домен
```
bridge-domain 10
 vxlan vni 10010
 evpn binding vpn-instance evpn10
```

Настраиваем интерфейс куда подключен хост1

```
interface XGigabitEthernet0/0/17
 port link-type trunk
 undo port trunk allow-pass vlan 1
 
interface XGigabitEthernet0/0/17.10 mode l2
 encapsulation dot1q vid 10
 bridge-domain 10
```

Со стороны лифа 2 делаем такие же настройки. Пробуем пингануть хост 1 с хоста 2.\

```
Sending 5, 100-byte ICMP Echoes to 192.168.10.1, timeout is 2 seconds:
  < press Ctrl+C to break >
!!!!!
```
Пинги ходят.

Посмотрим маки
<div align="center">
<img src="display_macs.jpg" alt="display_macs"/>
</div>

Здесь мы видим маки двух хостов в bridge-domain 10. Один мак находится на локальном интерфейсе, другой - на удалённом. Можно так же дополнить команду - `display mac-address bridge-domain 10` для более точного вывода.

Смотрим vxlan peer между VTEPами:
`display vxlan peer`
<div align="center">
<img src="display_vxlan_peer.jpg" alt="display_vxlan_peer"/>
</div>


`display vxlan tunnels`
<div align="center">
<img src="display_vxlan_tunnels.jpg" alt="display_vxlan_tunnels"/>
</div>

Команда `display vxlan vni` показывает, что VNI поднялся.
<div align="center">
<img src="display_vxlan_vni.jpg" alt="display_vxlan_vni"/>
</div>