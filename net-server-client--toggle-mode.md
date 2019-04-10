Сетевая конфигурация

бывает двух типов

1) ECWS: **eth.client; wifi.server** - по дефолту
2) ESWC: **eth.server; wifi.client**

* `net.mode` - отображает текущее состояние
* `net.mode.eth.server run` - активация ESWC - только проверка
* `net.mode.eth.client run` - активация ECWS - только проверка 
* `net.mode.eth.server save` - активация ESWC - изменение запись
* `net.mode.eth.client save` - активация ECWS - изменение запись
* `net.mode.toggle save` - переключатель ECWS <=> ESWC - изменение запись

NOTE!

конфигурация сети вынесена из `/etc/rc.local` в  `/etc/rc.local.d/20_network_mode.sh`

в `/etc/rc.local` только базовые настройки

`/etc/rc.local.d/20_network_mode.sh` - скрипт сетевой конфигурации - управляется через `net.mode*`

