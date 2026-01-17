
## Part 1. Инструмент ipcalc

### 1.1 Сети и маски

- Выполнена команда `ipcalc 192.167.38.54/13`
  - Вывод команды показал, что адрес `192.160.0.0/13`

- Выполнена команда `ipcalc 192.167.38.54 255.255.255.0`
  - Вывод команды показал, что префиксная `/24`, двоичная `11111111.11111111.11111111.00000000`

- Выполнена команда `ipcalc 192.167.38.54/15`
  - Вывод команды показал, что обычная `255.254.0.0`, двоичная `11111111.11111110.00000000.00000000`

- Выполнена команда `ipcalc 192.167.38.54 255.255.255.240`
  - из двоичной я перевёл в десятичную руками, так как `ipcalc` не принимает в двоичной системе
  - Вывод команды показал, что префиксная `/28`

- Выполнена команда `ipcalc 12.167.38.4/8`
  - Вывод команды показал, что минимальный хост `12.0.0.1`, максимальный хост `12.255.255.254`

- Выполнена команда `ipcalc 12.167.38.4/16`
  - Вывод команды показал, что минимальный хост `12.167.0.1`, максимальный хост `12.167.255.254`

- Выполнена команда `ipcalc 12.167.38.4 255.255.254.0`
  - Вывод команды показал, что минимальный хост `12.167.38.1`, максимальный хост `12.167.39.254`

- Выполнена команда `ipcalc 12.167.38.4/4`
  - Вывод команды показал, что минимальный хост `0.0.0.1`, максимальный хост `15.255.255.254`

### 1.2 localhost

- Выполнена команда `ipcalc 194.34.23.100`
  - Вывод команды показал, что адрес `194.34.23.100` принадлежит сети `194.34.23.0/24`, он не входит в диапозон `127.0.0.0/8`, поэтому обращение к приложению, запущенному на `localhost`, через этот ip невозможно.

- Выполнена команда `ipcalc 127.0.0.2`
  - Вывод команды показал, что адрес `127.0.0.2` принадлежит сети `127.0.0.0/24`, он входит в диапозон `127.0.0.0/8`, поэтому обращение к приложению, запущенному на `localhost`, через этот ip возможно.

- Выполнена команда `ipcalc 127.1.0.1`
  - Вывод команды показал, что адрес `127.1.0.0` принадлежит сети `127.1.0.0/24`, он входит в диапозон `127.0.0.0/8`, поэтому обращение к приложению, запущенному на `localhost`, через этот ip возможно.

- Выполнена команда `ipcalc 128.0.0.1`
  - Вывод команды показал, что адрес `128.0.0.1` принадлежит сети `128.0.0.0/24`, он не входит в диапозон `127.0.0.0/8`, поэтому обращение к приложению, запущенному на `localhost`, через этот ip невозможно.

### 1.3 Диапазоны и сегменты сетей

- `ipcalc` частные сети подписывает как `Private Internet`
- Частные IP: `10.0.0.45`, `192.168.4.2`, `172.20.250.4`, `172.16.255.255`, `10.10.10.10`
- Публичные IP: `134.43.0.2`, `172.0.2.1`, `192.172.0.1`, `172.68.0.2`, `192.169.168.1`

- Определяем границы сети `10.10.0.0/18`
- `ipcalc 10.10.0.0/18` показал, что все допустимые IP-адреса хостов и шлюзов в этой сети от `10.10.0.1` до `10.10.63.254`
- адрес `10.0.0.1` не может быть IP-шлюзом `10.10.0.0/18`, так как относится к другой сети
- адрес `10.10.0.2` может быть IP-шлюзом `10.10.0.0/18`, так как нахожится в допустимом диапозоне
- адрес `10.10.10.10` может быть IP-шлюзом `10.10.0.0/18`, так как нахожится в допустимом диапозоне
- адрес `10.10.100.1` не может быть IP-шлюзом `10.10.0.0/18`, так как относится к другой сети
- адрес `10.10.1.255` может быть IP-шлюзом `10.10.0.0/18`, так как нахожится в допустимом диапозоне

## Part 2. Статическая маршрутизация между двумя машинами

- В `VirtualBox` были запущены две виртуальные машины
- К каждой машине подключено два сетевых интерфейса
  - `enp0s3` - NAT (для доступа в интернет, используется DHCP)
  - `enp0s8` - Internal Network (для прямого соединения между машинами)

- Выполнена команда `ip a`
  - Вывод `ip a` первой виртуальной машины

  ![ip a](images/Part2_ip_a-ws1.jpg)

  - Вывод `ip a` второй виртуальной машины

  ![ip a](images/Part2_ip_a-ws2.jpg)

- Описал ситевой интерфейc и задал следующие адреса и маски: для первой виртуальной машины

  - Первая виртуальная машина

  ![netplan-ws1](images/Part2_netplan-ws1.png)

  - Вторая виртуальная машина

  ![netplan-ws2](images/Part2_netplan-ws2.png)

- Выполнена команда `sudo netplan apply`

  - Вывод первой виртуальной машины

  ![netplan_apply-ws1](images/Part2_netplan_apply-ws1.png)

  - Вывод второй виртуальной машины

  ![netplan_apply-ws2](images/Part2_netplan_apply-ws2.png)

- Добавляю статический маршрут вручную
  - для первой машины с помощью команды `sudo ip route add 172.16.0.0/12 dev enp0s8`

  ![ip route-ws1](images/Part2_ip_route-ws1.jpg)

  - для второй `sudo ip route add 192.168.0.0/16 dev enp0s8`

  ![ip route-ws2](images/Part2_ip_route-ws2.jpg)

- Выполнена команда на первой виртуальной машине `ping -c 2 172.24.116.8`
  - пинг прошёл успешно, скриншот вывода

  ![ping-ws1](images/Part2_ping-ws1.png)

- Выполнена команда на второй виртуальной машине `ping -c 2 192.168.100.10`
  - пинг прошёл успешно, скриншот вывода

  ![ping-ws2](images/Part2_ping-ws2.png)

- Добовляю статический маршрут с сохранением

- Перезапсукаю виртуальные машины с помощью `sudo reboot`

- Добавляю статический маршрут от одной машины до другой с помощью файла `/etc/netplan/00-installer-config.yaml`
  - файл первой виртуальной машины

  ![netplan_save-ws1](images/Part2_netplan_save-ws1.png)

  - файл второй виртуальной машины

  ![netplan_save-ws2](images/Part2_netplan_save-ws2.png)

- Пингую соединение между машинами
  - пинг прошёл успешно
  - Вывод пинга первой виртальной машины

  ![ping-ws1](images/Part2_ping_save-ws1.png)

  - Вывод пинга второй виртальной машины

  ![ping-ws2](images/Part2_ping_save-ws2.png)

## Part 3. Утилита iperf3

### 3.1 Скорость соединения

- 8 Mbps = 1 MB/s
- 100 MB/s = 800,000 Kbps
- 1 Gbps = 1000 Mbps

### 3.2 Утилита ipref3

- Запускаем сервер с помощью `iperf3 -s` на первой виртуальной машине

![Запуск сервера на ws1](images/Part3_iperf3_s.png)

- Запускаем клиент на второй виртуальной машине с помощью `iperf3 -c 192.168.100.10`
  
![Запуск клиента на ws2](images/Part3_iperf3_c.png)

## Part 4. Сетевой экран

### 4.1 Утилита iptables

- Создал файл `/etc/firewall.sh`, имитирующий файрвол, на `ws1` и `ws2`
- Файл на `ws1`

![firewall.sh ws1](images/Part4_firewall_ws1.jpeg)

- Файл на `ws2`

![firewall.sh ws1](images/Part4_firewall_ws2.png)

- Запустил файлы на обеих машинах командами `chmod +x /etc/firewall.sh` и `sudo /etc/firewall.sh`.

- На первой виртуальной машине

![start firewall ws1](images/Part4_firewall_start_ws1.png)

- На второй виртуальной машине 

![start firewall ws2](images/Part4_firewall_start_ws2.png)

- В `ws1` используется стратегия "запрещающее правило выше": сначала идёт `DROP`, потом `ACCEPT`. Так как правила в `iptables` обрабатываются сверху вниз и применяется первое совпадение, пакет `ICMP` блокируется правилом `DROP`, а до `ACCEPT` он уже не доходит. В итоге машина не пингуется.

- В `ws2` наоборот — сначала `ACCEPT`, потом `DROP`. При обработке пакета первое правило `ACCEPT` сразу разрешает `ICMP`, и до нижнего `DROP` он не доходит. В итоге машина пингуется.

### 4.2 Утилита nmap

- не пингуется `ws1`

![ws1 ping](images/Part4_ping_ws1.png)

- Вывод `nmap`

![ws1 nmap](images/Part4_nmap_ws1.png)

## Part 5. Статическая маршрутизация сети

### Настройка адресов машин

- Настраиваю конфигурацию машин в `etc/netplan/00-installer-config.yaml` согласно сети на рисунке.

- `ws11`

![netplan ws11](images/Part5_netplan1_ws11.png)

- `ws21`

![netplan ws21](images/Part5_netplan1_ws21.png)

- `ws22`

![netplan ws22](images/Part5_netplan1_ws22.png)

- `r1`

![netplan r1](images/Part5_netplan1_r1.png)

- `r2`

![netplan r1](images/Part5_netplan1_r2.png)

- Перезапустил сервис сети командой `sudo netplan apply`

- Вывод:
  - `ws11`

  ![netplan ws11](images/Part5_netplan1_apply_ws11.png)

  - `ws21`

  ![netplan ws21](images/Part5_netplan1_apply_ws21.png)

  - `ws22`

  ![netplan ws22](images/Part5_netplan1_apply_ws22.png)

  - `r1`

  ![netplan r1](images/Part5_netplan1_apply_r1.png)

  - `r2`

  ![netplan r1](images/Part5_netplan1_apply_r2.png)

- командой `ip -4 a` проверил, что адрес машины задан верно

- Вывод `ip -4 a`:
  - `ws11`

  ![netplan ws11](images/Part5_ip_a_ws11.jpeg)

  - `ws21`

  ![netplan ws21](images/Part5_ip_a_ws21.jpeg)

  - `ws22`

  ![netplan ws22](images/Part5_ip_a_ws22.png)

  - `r1`

  ![netplan r1](images/Part5_ip_a_r1.png)

  - `r2`

  ![netplan r1](images/Part5_ip_a_r2.png)

  - ping `ws22` c `ws21`

  ![ping ws22 c ws21](images/Part5_ping_ws21.png)

  - ping `r1` c `ws11`

  ![ping r1 c ws11](images/Part5_ping_ws11.png)

### Включение переадресации IP-адресов

- `r1` и `r2` выволняем команду `sysctl -w net.ipv4.ip_forward=1`
  - Вывод:
  - `r1` 

  ![ip_forward](images/Part5_ip_forward_r1.png)

  - `r2`

  ![ip_forward](images/Part5_ip_forward_r2.png)

- Включаю постоянную переадресацию для этого открываем файл `/etc/sysctl.conf` и меняем его
  - `r1` 

  ![ip_forward](images/Part5_ip_forward2_r1.png)

  - r2 

  ![ip_forward](images/Part5_ip_forward2_r2.png)

### Установка маршрута по умолчанию

- Настроил маршрут по умолчанию (шлюз) для рабочих станций. Для этого добавил `default` перед IP-роутера в файле конфигураций
- `ws11`

![netplan ws11](images/Part5_netplan2_ws11.png)

- `ws21`

![netplan ws21](images/Part5_netplan2_ws21.png)

- `ws22`

![netplan ws22](images/Part5_netplan2_ws22.png)

- Вывод `ip r`
- `ws11`

![ip r ws11](images/Part5_ip_r_ws11.png)

- `ws21`

![ip r ws21](images/Part5_ip_r_ws21.png)

- `ws22`

![ip r ws22](images/Part5_ip_r_ws22.png)

- Пропинговал с `ws11` на `r2` 

- Вывод пинг:

![ping ws11](images/Part5_ping3_ws11.png)

- Вывод `tcpdump -tn -i eth0`:

![ping r2](images/Part5_tcpdump_r2.png)

### Добавление статических маршрутов

- Добавил в роутеры `r1` и `r2` статические маршруты в файле конфигураций.
- `r1`

![netplan r1](images/Part5_netplan2_r1.png)

- `r2`

![netplan r2](images/Part5_netplan2_r2.png)

- Вывод команды `ip r`
- `r1`

![ip r r1](images/Part5_ip_r_r1.png)

- `r2`

![ip r r1](images/Part5_ip_r_r2.png)

- Запускаем `ip r list 10.10.0.0/18` на `ws11`

![ip_r_list](images/Part5_ip_r_list1_ws11.png)

- Запускаем `ip r list 0.0.0.0/0`

![ip_r_list](images/Part5_ip_r_list2_ws11.png)

- Для сети `10.10.0.0/18` выбран отдельный маршрут, потому что он более специфичен (маска /18), чем маршрут по умолчанию (/0). Linux использует самый точный совпадающий маршрут, а default route применяется только к адресам, которые не попадают под более специфичные маршруты.

### Построение списка маршрутизаторов

- Выполняем команду `traceroute -n 10.20.0.10` на `ws11`
- Вывод:

  - ![traceroute](images/Part5_traceroute_ws11.png)

- Выполняем команду `tcpdump -tnv -i eth0` на `r1`

  - ![tcpdump](images/Part5_tcpdump_r1.png)

  - `traceroute` определяет маршрут до узла, постепенно увеличивая `TTL` (время жизни пакета): Отправляет первый `ICMP-запрос` с `TTL = 1`, первый маршрутизатор (R1) его отбрасывает и отвечает `ICMP Time Exceeded`. Увеличивает `TTL до 2`, пакет доходит до `R2 → R2` тоже отправляет `Time Exceeded`. `TTL = 3`, пакет доходит до `WS21` → тот отвечает обычным `ICMP Echo Reply` (ответ на пинг). Таким образом, `traceroute` определяет все промежуточные узлы по их ответам.

### Использование протокола ICMP при маршрутизации

- Выполняем команду `tcpdump -n -i eth0 icmp` на `r1`:
  - Вывод:
    
   - ![tcpdump2](images/Part5_tcpdump2_r1.png)

- Пропинговал с `ws11` несуществующий `IP` (например, 10.30.0.111) с помощью команды:
`ping -c 1 10.30.0.111`

  - ![ping ws11](images/Part5_ping2_ws11.png)

## Part 6. Динамическая настройка IP с помощью DHCP

- Для r2 настраиваю в файле `/etc/dhcp/dhcpd.conf` конфигурацию службы `DHCP`
- скриншот настройки:

![dhcp r2](images/Part6_dhcp_r2.png)

- В файле `resolv.conf` прописал `nameserver 8.8.8.8`

![resolv.conf](images/Part6_resolv_r2.png)

- Перезагрузил службу DHCP командой `sudo systemctl restart isc-dhcp-server`
- Машину `ws21` перезагрузил при помощи `sudo reboot`
- Через `ip a` показываю, что она получила адрес

![ip a ws21](images/Part6_ip_a_ws21.png);

- ping c `ws21` на `ws22`

![ping c ws21 на ws22](images/Part6_ping_ws21.png)

- На ws11 в `etc/netplan/00-installer-config.yaml` добавляем строки: `macaddress: 10:10:10:10:10:BA`, `dhcp4: true`

![netplan ws11](images/Part6_netplan_ws11.png)

- Для `r1` настраиваю в файле `/etc/dhcp/dhcpd.conf` конфигурацию службы `DHCP`:

![dhcp r1](images/Part6_dhcp_r1.png)

- В файле `resolv.conf` прописал `nameserver 8.8.8.8`

![resolv.conf](images/Part6_resolv_r1.png)

- Перезагрузил службу DHCP командой `sudo systemctl restart isc-dhcp-server`
- Машину ws11 перезагрузил при помощи `sudo reboot`
- Через `ip a` показываю, что она получила адрес

![ip a ws11](images/Part6_ip_a_ws11.png);

- ping c `ws11` на `r1`

![ping c ws11 на r1](images/Part6_ping_ws11.png)

- Запрашиваем с `ws21` обновление IP-адреса:

- `ip a` до обновления

![ip a ws21](images/Part6_ip_a2_ws21.png);

- Освобождаем текущий адрес командой `sudo dhclient -r eth0`
- Запрашиваем новый адрес `sudo dhclient -v eth0`
- Новый `ip a`

![ip a ws21](images/Part6_ip_a3_ws21.png);

- Использованные опции `DHCP-сервера`
  - `range` — определяет диапазон выдаваемых IP-адресов клиентам в локальной сети.
  - `option routers` — задаёт адрес маршрутизатора по умолчанию (шлюз для выхода в другие сети).
  - `option domain-name-servers` — указывает адрес DNS-сервера, который будет автоматически прописан клиенту.
  - `host` и `hardware ethernet` — использовались при настройке R1 для выдачи `IP-адреса` с жёсткой привязкой к `MAC-адресу` клиента `WS11`.
  - `subnet` и `netmask` — определяют сеть, внутри которой работает `DHCP-сервер`, и параметры распределения адресов.
  - В конфигурации `/etc/resolv.conf` на маршрутизаторах был прописан DNS-сервер Google.
  - `systemctl restart isc-dhcp-server` — перезапуск службы;
  - `sudo dhclient -r eth0` и `sudo dhclient -v eth0` — освобождение и обновление IP-адреса на `WS21`

## Part 7. NAT

- В файле `/etc/apache2/ports.conf` на `ws22` и `r1` изменил строку `Listen 80` на `Listen 0.0.0.0:80`

- файл `/etc/apache2/ports.conf` на `r1`

![ports.conf](images/Part7_ports_r1.png)

- файл `/etc/apache2/ports.conf` на `ws22`

![ports.conf](images/Part7_ports_ws22.png)

- Запустил веб-сервер `Apache` командой `service apache2 start` на `ws22` и `r1`.

- Запуск `service apache2 start` на `r1`

![ports.conf](images/Part7_apache_start_r1.png)

- Запуск `service apache2 start` на `ws22`

![ports.conf](images/Part7_apache_start_ws22.png)

- Создаю фаервол на `r2`
- фаервол

![ports.conf](images/Part7_faerwall_r2.png)

- даю права файлу командой `sudo chmod +x /etc/firewall.sh` 
- запускаю фаервол `sudo /etc/firewall.sh`
- скриншот запуска

![ports.conf](images/Part7_faerwall_start_r2.png)

- Проверяю соединение между `ws22` и `r1` командой `ping`

![ports.conf](images/Part7_ping_ws22.png)

- Добавь в файл ещё одно правило:
  - Разрешить маршрутизацию всех пакетов протокола `ICMP`.
  - обновлёный фаервол

 ![ports.conf](images/Part7_faerwall2_r2.png)

- запускаю фаервол `sudo /etc/firewall.sh`

- Проверяю соединение между `ws22` и `r1` командой `ping`
  - ping прошёл

 ![ports.conf](images/Part7_ping2_ws22.png)

- Добавил в файл ещё два правила:
  - Включил `SNAT`, а именно маскирование всех локальных IP из локальной сети, находящейся за `r2`
  - Включил `DNAT` на `8080` порт машины `r2` и добавить к веб-серверу `Apache`, запущенному на `ws22`, доступ извне сети.
  - обновлёный фаервол

 ![ports.conf](images/Part7_faerwall3_r2.png)

- запускаю фаервол `sudo /etc/firewall.sh`

- Проверяю соединение по `TCP` для `SNAT`: для этого с `ws22` подключился к серверу `Apache` на `r1` командой `telnet 10.100.0.11 80`

![ports.conf](images/Part7_telnet_ws22.png)

- Проверяю соединение по `TCP` для `DNAT`: для этого с `r1` подключился к серверу `Apache` на `ws22` командой `telnet 10.100.0.12 8080`

![ports.conf](images/Part7_telnet_r1.png)

## Part 8. Дополнительно. Знакомство с SSH Tunnels

- Запустил на `r2` фаервол с правилами из Части 7 командой `sudo /etc/firewall.sh`

- В файле `/etc/apache2/ports.conf` изменил строку `Listen 80` на `Listen localhost:80`

![изменил строку Listen 80 на Listen localhost:80](images/Part8_apache2_ws22.png)

- перезапутил `Apache` командой `sudo systemctl restart apache2`

- Получаем доступ к веб-серверу на `ws22` с `ws21` командой `sudo ssh -L 8080:localhost:80 speltmav@10.20.0.20`

![sudo ssh -L 8080:localhost:80 speltmav@10.20.0.20](images/Part8_local.png)

- проверяю командой `telnet 127.0.0.1 8080`

![telnet 127.0.0.1 8080](images/Part8_local_telnet.png)

-  Получаем доступ к веб-серверу на `ws22` с `ws11` командой `sudo ssh -R 9090:localhost:80 speltmav@10.10.0.2`

![sudo ssh -R 9090:localhost:80 speltmav@10.10.0.2](images/Part8_remote.png)

- проверяю командой `telnet 127.0.0.1 9090`

![telnet 127.0.0.1 9090](images/Part8_remote_telnet.png)