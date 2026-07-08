### MPLS/L2VPN (BGP Kompella) на коммтуторах Huawei

Модифицируем схему. Теперь у клиента 3 точки включения. Что бы подключить несколько точек по VPLS Martini, нужно городить Full Mesh между всеми коммутаторами, чего делать не хочется. Здесь воспользуемся Kompella Mode. Все сервисные метки будут анонситься через BGP, более подробней опишу отдельно.

<div align="center">
<img src="schema.png" alt="schema"/>
</div>

Транспорт остался тот же, за основу возьмём тот же BGP из MPLS/L2VPN и добавим в него новую Address Family.

Настроим SW1.

```
[SW1] bgp 65000
[SW1-bgp-af-l2vpn-ad] reflector cluster-id 1
[SW1-bgp-af-l2vpn-ad] policy vpn-target
[SW1-bgp-af-l2vpn-ad] peer 10.0.0.2 signaling vpls
[SW1-bgp-af-l2vpn-ad] peer AS65000 enable
[SW1-bgp-af-l2vpn-ad] peer AS65000 reflect-client
[SW1-bgp-af-l2vpn-ad] peer AS65000 signaling vpls
[SW1-bgp-af-l2vpn-ad] peer 10.0.0.3 enable
[SW1-bgp-af-l2vpn-ad] peer 10.0.0.3 group AS65000
[SW1-bgp-af-l2vpn-ad] peer 10.0.0.4 enable
[SW1-bgp-af-l2vpn-ad] peer 10.0.0.4 group AS65000
[SW1-bgp-af-l2vpn-ad] peer 10.0.0.5 enable
[SW1-bgp-af-l2vpn-ad] peer 10.0.0.5 group AS65000
[SW1-bgp-af-l2vpn-ad] peer 10.0.0.6 enable
[SW1-bgp-af-l2vpn-ad] peer 10.0.0.6 group AS65000
```

SW1 и SW2 это RR. На SW2 настройки аналогичные.

Настройки SW4

```
[SW4] bgp 65000
[SW4-bgp-af-l2vpn-ad] policy vpn-target
[SW4-bgp-af-l2vpn-ad] signaling vpls
[SW4-bgp-af-l2vpn-ad] peer 10.0.0.1 enable
[SW4-bgp-af-l2vpn-ad] peer 10.0.0.2 enable
```

Теперь создадим VSI.

SW1

```
[SW1] vsi TEST
[SW1-vsi-TEST] mac-withdraw enable
[SW1-vsi-TEST] pwsignal bgp
[SW1-vsi-TEST-bgp] route-distinguisher 65000:559
[SW1-vsi-TEST-bgp] vpn-target 65000:559 both
[SW1-vsi-TEST-bgp] site 0 range 3 default-offset 0
```

SW2

```
[SW2] vsi TEST
[SW2-vsi-TEST] mac-withdraw enable
[SW2-vsi-TEST] pwsignal bgp
[SW2-vsi-TEST-bgp] route-distinguisher 65000:559
[SW2-vsi-TEST-bgp] vpn-target 65000:559 both
[SW2-vsi-TEST-bgp] site 1 range 3 default-offset 0
```

SW4

```
[SW4] vsi TEST
[SW4-vsi-TEST] mac-withdraw enable
[SW4-vsi-TEST] pwsignal bgp
[SW4-vsi-TEST-bgp] route-distinguisher 65000:559
[SW4-vsi-TEST-bgp] vpn-target 65000:559 both
[SW4-vsi-TEST-bgp] site 2 range 3 default-offset 0
```

VSI поднялся.

<div align="center">
<img src="display_vsi.png" alt="display_vsi"/>
</div>

Командой display vpls connection так же можно увидеть что VSI поднялся, и ещё можно увидеть какие метки для нашего VPN назначили коммутаторы.

<div align="center">
<img src="display_vpls.png" alt="display_vpls"/>
</div>

<div align="center">
<img src="wireshark.jpg" alt="wireshark"/>
</div>