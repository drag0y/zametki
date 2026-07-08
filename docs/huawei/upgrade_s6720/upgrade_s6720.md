### Обновление коммутатора Huawei S6720

Пытаясь подружить Python с консолью Huawei, обнаружил проблему с SSH ключами, на старой прошивке коммутатора. За неимением новых прошивок, решил стащить прошивку с другого такого же коммутатора, но с более свежей версией. Поэтому сначала включим FTP сервер на коммутаторе с которого будем тянуть прошивку, у меня это SW5, и зальём его на коммутатор SW4.

На коммутаторе с именем SW5 у нас версия s6720ei-v200r021c00spc100

На коммутаторе SW4, который будем обновлять версия s6720ei-v200r019c10spc500

Настроим на SW5 FTP сервер, что бы стащить прошивку.
```
[SW5] aaa
[SW5-aaa] local-user admin service-type ssh ftp
[SW5-aaa] local-user admin ftp-directory flash:
[SW5-aaa] quit
[SW5] ftp server enable
[SW5] ftp server-source all-interface
```
Теперь идём на SW4 и подключаемся к SW5. Вводим логин/пароль.

<div align="center">
<img src="connect_ftp.png" alt="ftp connect"/>
</div>

Копируем прошивку командой get + имя файла.

<div align="center">
<img src="copy_soft.png" alt="copy soft"/>
</div>

Копируем патч.

<div align="center">
<img src="copy_patch.png" alt="copy patch"/>
</div>

Посмотреть файлы на коммутаторе можно командой dir.

<div align="center">
<img src="show_dir.png" alt="show dir"/>
</div>

Видим, что образ и патч на месте.

И далее указываем коммутатору с какого образа грузиться.
```
<SW4> startup system-software s6720ei-v200r021c00spc100.cc
<SW4> startup patch s6720ei-v200r021sph1b0.pat
```

<div align="center">
<img src="startup_soft.png" alt="startup_soft"/>
</div>

<div align="center">
<img src="startup_patch.png" alt="startup_patch"/>
</div>

Происходит перезагрузка.

Заходим и смотрим display version.

<div align="center">
<img src="display_version.png" alt="display_version"/>
</div>