# smstools3

Конфигурация SMS-шлюза на OpenWrt:
- модем: ZTE MF833V (`19d2:0016`, AT-порт — интерфейс `1.2`);
- сервис: `smstools3` (`smsd`);
- приём входящих SMS с отправкой уведомлений в [ntfy](https://ntfy.sh);
- стабильный симлинк `/dev/ttySMS` вместо жёстко заданного `/dev/ttyUSB2`;
- watchdog со сбросом USB-модема и перезапуском `smstools3`;
- очередь повторной отправки уведомлений при недоступности ntfy;
- стандартный backup OpenWrt через `sysupgrade` / LuCI.

## Структура

Файлы повторяют пути на роутере и находятся в каталоге `files/`:

| Файл в репозитории | Путь на роутере |
| --- | --- |
| `files/etc/smsd.conf` | `/etc/smsd.conf` |
| `files/etc/sysupgrade.conf` | `/etc/sysupgrade.conf` |
| `files/etc/crontabs/root` | `/etc/crontabs/root` |
| `files/etc/hotplug.d/tty/90-sms-modem` | `/etc/hotplug.d/tty/90-sms-modem` |
| `files/etc/init.d/smstools3` | `/etc/init.d/smstools3` |
| `files/usr/local/sbin/sms2ntfy` | `/usr/local/sbin/sms2ntfy` |
| `files/usr/local/sbin/sms-retry` | `/usr/local/sbin/sms-retry` |
| `files/usr/local/sbin/sms-watchdog` | `/usr/local/sbin/sms-watchdog` |

## Что делает каждая часть

- `90-sms-modem` — по VID/PID и интерфейсу `1.2` создаёт `/dev/ttySMS`; при смене номера `ttyUSB*` обновляет симлинк и перезапускает `smstools3`.
- `sms-watchdog` — запускается из cron каждую минуту, проверяет симлинк, процесс `smsd`, актуальность открытого tty и heartbeat в `/tmp/spool/sms/smsd.log`; при проблеме делает `unbind/bind` модема и перезапускает сервис.
- `sms2ntfy` — обрабатывает входящие SMS, отправляет в ntfy; после успешной отправки удаляет файл из `incoming`; при ошибке складывает его в `/tmp/sms-retry`.
- `sms-retry` — раз в 5 минут повторяет отправку сообщений из `/tmp/sms-retry` (очередь в RAM, не пишет на flash и очищается при перезагрузке).
- `sysupgrade.conf` — включает конфиги и скрипты SMS-шлюза в стандартный backup OpenWrt (LuCI Backup/Flash Firmware или `sysupgrade -b`).

## Развёртывание

Скопировать файлы на роутер и выставить права:

```sh
tar -C files -cf - . | ssh root@10.15.25.1 'tar -C / -xf -'
ssh root@10.15.25.1 '
  chmod 600 /etc/smsd.conf /etc/crontabs/root
  chmod 755 /etc/hotplug.d/tty/90-sms-modem /etc/init.d/smstools3
  chmod 700 /usr/local/sbin/sms2ntfy /usr/local/sbin/sms-retry /usr/local/sbin/sms-watchdog
  /etc/init.d/smstools3 restart
  /etc/init.d/cron restart
'
```

Перед развёртыванием в `files/usr/local/sbin/sms2ntfy` нужно указать реальные `NTFY_TOPIC` и `NTFY_TOKEN` (в репозитории они заменены на placeholder). На рабочем роутере используются фактические значения.

Проверка backup:

```sh
ssh root@10.15.25.1 'sysupgrade -l'
```
