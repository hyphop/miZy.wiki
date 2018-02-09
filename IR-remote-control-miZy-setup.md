# Настроика IR пульта для miZy

![IR setup mizy](https://github.com/hyphop/miZy/blob/master/pics/wiki/ir.2.jpg)

Можно использовать стандартную плату расширения (я ее использую для тестов ) - а можно и самим изготовить 

![IR setup mizy](https://github.com/hyphop/miZy/blob/master/pics/wiki/ir.3.jpg)

используем orange_pi_zero_miZy-music_box-mpd-net-SPI-beta_test сборку от сюда https://github.com/hyphop/miZy/releases

### заходим на miZy

`ssh root@10.1.1.1`

Проверка модулей ядра необходимых для работы ir пульта

`lsmod | grep ir`

```
ir_lirc_codec           3685  0 
ir_nec_decoder          1556  0 
lirc_dev                7846  1 ir_lirc_codec
rc_core                12751  4 ir_nec_decoder,ir_lirc_codec,sunxi_cir
sunxi_cir               1601  0 
```
если они не загружены тогда загружаем

`ir.setup`

если все нормально тогда видим такой вывод
```
rc-core
sunxi-cir
lirc_dev
ir-lirc-codec
ir-nec-decoder
```

### Проверка и настроика пульта

перед началом останавливаем работающего IR демона `ir.daemon kill`

### тестируем работоспособность

`ir.test`

```
Input driver version is 1.0.1
Input device ID: bus 0x19 vendor 0x1 product 0x1 version 0x100
Input device name: "sunxi-ir"
Supported events:
  Event type 0 (EV_SYN)
  Event type 1 (EV_KEY)
    Event code 152 (KEY_SCREENLOCK)
  Event type 4 (EV_MSC)
    Event code 4 (MSC_SCAN)
Key repeat handling:
  Repeat type 20 (EV_REP)
    Repeat code 0 (REP_DELAY)
      Value    500
    Repeat code 1 (REP_PERIOD)
      Value    125
Properties:
Testing ... (interrupt to exit)
```

теперь берем пульт и начинаем нажимать попочереди нажимать все кнопки

первый мой пульт выдаст такой результат
```
Event: time 1518168150.690725, type 4 (EV_MSC), code 4 (MSC_SCAN), value b2dc
Event: time 1518168150.690737, -------------- SYN_REPORT ------------
Event: time 1518168152.644422, type 4 (EV_MSC), code 4 (MSC_SCAN), value b288
Event: time 1518168152.644431, -------------- SYN_REPORT ------------
Event: time 1518168153.132177, type 4 (EV_MSC), code 4 (MSC_SCAN), value b282
Event: time 1518168153.132186, -------------- SYN_REPORT ------------
Event: time 1518168154.052017, type 4 (EV_MSC), code 4 (MSC_SCAN), value b2ca
Event: time 1518168154.052026, -------------- SYN_REPORT ------------
Event: time 1518168154.690017, type 4 (EV_MSC), code 4 (MSC_SCAN), value b299
Event: time 1518168154.690026, -------------- SYN_REPORT ------------
Event: time 1518168155.252939, type 4 (EV_MSC), code 4 (MSC_SCAN), value b2ce
Event: time 1518168155.252948, -------------- SYN_REPORT ------------
Event: time 1518168155.820354, type 4 (EV_MSC), code 4 (MSC_SCAN), value b2c1
Event: time 1518168155.820363, -------------- SYN_REPORT ------------
Event: time 1518168156.527590, type 4 (EV_MSC), code 4 (MSC_SCAN), value b2d2
Event: time 1518168156.527599, -------------- SYN_REPORT ------------
Event: time 1518168157.178380, type 4 (EV_MSC), code 4 (MSC_SCAN), value b2c5
Event: time 1518168157.178389, -------------- SYN_REPORT ------------
Event: time 1518168157.872560, type 4 (EV_MSC), code 4 (MSC_SCAN), value b29a
Event: time 1518168157.872569, -------------- SYN_REPORT ------------
Event: time 1518168158.599942, type 4 (EV_MSC), code 4 (MSC_SCAN), value b281
Event: time 1518168158.599952, -------------- SYN_REPORT ------------
Event: time 1518168160.026597, type 4 (EV_MSC), code 4 (MSC_SCAN), value b280
Event: time 1518168160.026607, -------------- SYN_REPORT ------------
```

если события появляются тогда пульт пригоден для использования

### IR Daemon

читаем встроенный хелп - для IR демона - он нам как раз теперь и понадобится 

`ir.daemon --help`

```
ir.daemon - simple ir daemon

ABOUT
	run cmd by code, work without lircd 

USAGE
	[verbose=1] ir.daemon [test|monitor]

EXAMPLE	

	ir.daemon			- run in daemon mode & restart reconfig old process
	ir.daemon test			- test mode
	ir.daemon monitor		- full monitor
	ir.daemon config		- print config
	daemon= verbose=1 ir.daemon	- debug foreground mode
	ir.daemon kill			- stop daemon

CONFIG FILES

	/tmp/ir.daemon.pid		- pid file
	./ir.daemon.conf 		- config 
	./ir.daemon.conf.example	- config example
	/etc/ir.daemon.conf		- config

CONFIG SYNTAX

	# comment
	# CODE CMD 		# comment
	83e303 echo START	# START/STOP
	83e330 play start.ogg 	# PLAY

REQUIRE
	evtest
```

## настроика пульта

запускаем 
`ir.daemon test`
а теперь поочередно жмем кнопки 
видим такой вывод - из кодов(сканкод) для кнопок

```
b2dc
b288
b282
b2ca
b2ce
b2d2
b2c5
b29a
b281
b280
```

далее заносим их в `/etc/ir.daemon.conf`

синтаксис `/etc/ir.daemon.conf`

каждая строчка имеет вид

> IR_CODE CMD

где IR_CODE код для кнопки пульта, а CMD это обычная linux комманда которая вызывается при нажатии кномпи с этим кодом

комментарии # 

используем встроенный редактор `nano /etc/ir.daemon.conf`

### пример /etc/ir.daemon.conf

`ir.daemon config` - вывод конфига

```
## rc config two

b2dc echo START		# START/STOP
b288 audio.vol.toggle	# MUTE
b282 echo HOME		# HOME
b2ca mpc volume +	# UP
b299 mpc prev	        # LEFT
b2ce mpc play   	# SET/OK
b2c1 mpc next	        # RIGHT
b2d2 mpc volume -	# DOWN
b2c5 wifi.toggle	# MENU
b29a echo BACK		# BACK
b281 audio.vol.down	# VOL DOWN
b280 audio.vol.up	# VOL UP
```

Тестируем конфиг 

`daemon=0 verbose=1 ir.daemon`

нажимаем кнопки и проверяем как оно работает)

если все отрабатывает как надо тогда запускаем IR демона `ir.daemon`

### Одновременное использование нескольких пультов

![IR setup mizy](https://github.com/hyphop/miZy/blob/master/pics/wiki/ir.1.jpg)

тут у нас никаких проблемм - у меня используются сразу два разных пульта (сканкоды у них разные)
и поэтому нужно дублировать комманду для каждого - например:

`root@miZy:~# ir.daemon config | grep LEFT`

```
83e363 mpc prev # LEFT
b299 mpc prev	# LEFT
```

