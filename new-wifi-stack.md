!!! НОВЫЙ СТЕК WIFI

* `wifi.mod`    - отображает текущее активный режим работы wifi 
* `wifi.status` - статус wifi  
* `wifi.ap`      - активация AP режима
* `wifi.ap.stop` - деактивация AP режима
* `wifi.ap.clients` - список активных клиентов в AP
* `wifi.client`  - активация STA/client режима
* `wifi.scan`    - сканирование сети вывод списка видимых станций
* `wifi.client.test` - проверка подключения 
* `wifi.client.test "NETWORK NAME" "PASSWORD"` - проверка
* `add=1 wifi.client.test "NETWORK NAME" "PASSWORD"` - проверка и добавление станции в случае успеха 
* `wifi.disconnect` - временное отключение
* `wifi.connect`    - возобновление подключения
* `wifi.config`     - составление списка станций доступных для wifi соединения 
* `wifi.config -reset` - очистить весь список станций
* `wifi.config "NETWORK NAME " "PASSWORD"` - добавить станцию
* `wifi.config` - отобразить конфигурацию станций`
* `wifi.logs` - вывод лога
* `wifi.off`  - полная де активация wifi 
* `wifi.on`   - активация wifi адаптера
* `wifi.off.on` - полная ре активация wifi адаптера
* `wifi.reconfig` - внесение новых параметров конфигурации в активном client / STA режиме
* `wifi.restart`  - перезапуск wifi демонов
* `wifi.signal` - вывод информации по сигналу
* `wifi.stop`  - завершение работы wifi демонов / без выключения wifi адаптера
* `wifi.start`  - использовать wifi.ap или wifi.client
