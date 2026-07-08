### MPLS/L2VPN (VPLS) на OLT Huawei MA5800

Теперь сделаем всё тоже самое, что и в предыдущем посте, но уже на OLT Huawei.

Подключаем клиента к OLT. Выглядит схема теперь так:

<div align="center">
<img src="schema.png" alt="schema"/>
</div>

Настроим коммутатор SW1.
```
[SW1] mpls ldp remote-peer 10.0.0.6
[SW1-mpls-ldp-remote-10.0.0.6] remote-ip 10.0.0.6
[SW1-mpls-ldp-remote-10.0.0.6] quit
[SW1] vsi QINQ4046
[SW1-vsi-QINQ4046] pwsignal ldp
[SW1-vsi-QINQ4046-ldp] vsi-id 40460000
[SW1-vsi-QINQ4046-ldp] peer 10.0.0.6
[SW1] interface XGigabitEthernet 0/0/16
[SW1-XGigabitEthernet0/0/16] undo portswitch
[SW1-XGigabitEthernet0/0/16] quit
[SW1] int XGigabitEthernet 0/0/16.4046
[SW1-XGigabitEthernet0/0/16.4046] qinq stacking vid 50 to 100 pe-vid 4046
[SW1-XGigabitEthernet0/0/16.4046] l2 binding vsi QINQ4046
```

Теперь идём на OLT, там настраивается немного по другому. Но принцип тот же. Создадим qinq vlan 4046, и подадим на абонента.

```
SW6_OLT(config)# vlan 4046
SW6_OLT(config)# vlan attrib 4046 q-in-q
```

Создаём ldp peer с коммутатором.

```
SW6_OLT(config)# mpls ldp remote-peer 10.0.0.1
SW6_OLT(config-mpls-ldp-remote-10.0.0.1)# remote-ip 10.0.0.1
SW6_OLT(config-mpls-ldp-remote-10.0.0.1)# remote-ip auto-dod-request
```

Создаём VSI.

```
SW6_OLT(config)# vsi QINQ4046
SW6_OLT(config-vsi-QINQ4046)# pwsignal ldp
SW6_OLT(config-vsi-QINQ4046-ldp)# vsi-id 40460000
SW6_OLT(config-vsi-QINQ4046-ldp)# quit
SW6_OLT(config-vsi-QINQ4046)# quit
SW6_OLT(config)# pw-para pwindex 1
SW6_OLT(config-pw-para-index-1)# service-type vpls
SW6_OLT(config-pw-para-index-1)# pwid 40460000
SW6_OLT(config-pw-para-index-1)# peer-address 10.0.0.1
SW6_OLT(config-pw-para-index-1)# pw-type ethernet tagged
SW6_OLT(config-pw-para-index-1)# quit
SW6_OLT(config)# vsi QINQ4046
SW6_OLT(config-vsi-QINQ4046)# pwsignal ldp
SW6_OLT(config-vsi-QINQ4046-ldp)# vsi-pw-binding pwindex 1
SW6_OLT(config-vsi-QINQ4046-ldp)# quit
SW6_OLT(config-vsi-QINQ4046)# vsi-ac-binding vlan 4046
SW6_OLT(config-vsi-QINQ4046)# quit
```

Здесь конфигурация замудрённей чем на коммутаторах.

Теперь настроим ONT. На абонентский порт подадим антагом 63 влан, который мы заворачиваем в vlan 4046.

Сервис и линейные порты самые стандартные.

```
SW6_OLT(config)# dba-profile add profile-id 10 profile-name «100Mb» type4 max 102400
SW6_OLT(config)# ont-lineprofile epon profile-id 1
SW6_OLT(config-epon-lineprofile-1)# llid dba-profile-id 10
SW6_OLT(config-epon-lineprofile-1)# commit
SW6_OLT(config)# ont-srvprofile epon profile-id 1
SW6_OLT(config-epon-srvprofile-1)# ont-port eth 1
SW6_OLT(config-epon-srvprofile-1)# port vlan eth 1 transparent
SW6_OLT(config-epon-srvprofile-1)# commit
```

Моя тестовая ONU находится на порту 0/1/15, заходим в конфигурацию порта и регистрируем её на ОЛТе. После этого создаём сервис порт в котором уже прописываем вланы.

```
SW6_OLT(config)# interface epon 0/1
SW6_OLT(config-if-epon-0/1)# ont add 15 0 mac-auth 0425-C5E2-37D6 oam ont-lineprofile-id 1 ont-srvprofile-id 1 desc
SW6_OLT(config-if-epon-0/1)# quit
SW6_OLT(config)# service-port 0 vlan 4046 epon 0/1/15 ont 0 tag-transform add-double inner-vlan 63 inner-priority 0
```

Смотрим display vsi. И видим, что VSI поднялся.

<div align="center">
<img src="display_vsi.png" alt="display_vsi"/>
</div>

Заходим на клиентский коммутатор 192.168.63.144 и пингуем соседа 192.168.63.100

<div align="center">
<img src="ping.png" alt="ping"/>
</div>

Пинги ходят, vpls работает.