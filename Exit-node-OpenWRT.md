# Развертывание OpenFlux на OpenWrt

Технические характеристики стенда:

- Роутер: MediaTek Filogic 820 (ARM64), OpenWrt 22.03 / 24.10+
- Размещение бинарника: `/usr/bin/openflux` (размер ~3.1 МБ после UPX)
- Режим выходной ноды: `--mode=l3` (SNAT/DNAT на сырых IPv4 через SOCK_RAW, только Linux)
- Клиент: OpenFluxAndroid

## ЧАСТЬ 1. Настройка exit-ноды на роутере

### Шаг 1. Передача бинарника на роутер

В Termux на смартфоне или консоли на ПК перейдите в каталог с собранным файлом и передайте его по локальной сети:

```
cd ~/OpenFlux
scp -O openflux root@192.168.1.1:/usr/bin/
```

Примечание: флаг `-O` критичен для OpenWrt — на роутере по умолчанию нет `sftp-server`, и без `-O` scp не сможет работать legacy-протоколом.

### Шаг 2. Настройка прав и проверка

Подключитесь к роутеру по SSH (или откройте Terminal в веб-интерфейсе LuCI):

```
chmod +x /usr/bin/openflux
/usr/bin/openflux --help
```

Успех: на экране появится список аргументов и флагов OpenFlux.

### Шаг 3. Служба автозапуска procd + nftables

В режиме `l3` ядро видит ответные пакеты для соединений, которые оно не открывало, и шлёт RST, разрывая туннельные соединения. В OpenWrt для этого используется nftables.

Создайте файл службы `/etc/init.d/openflux` единым блоком:

```
cat << "EOF" > /etc/init.d/openflux
#!/bin/sh /etc/rc.common

START=99
STOP=10

USE_PROCD=1
PROG=/usr/bin/openflux
URL="https://disk.yandex.ru/i/YOUR_URL"

start_service() {
    # Блокировка отправки kernel-RST через nftables
    nft add table inet openflux_table 2>/dev/null
    nft add chain inet openflux_table output "{ type filter hook output priority 0; }" 2>/dev/null
    nft add rule inet openflux_table output tcp flags rst drop 2>/dev/null

    procd_open_instance
    procd_set_param command $PROG --role=exit --mode=l3 --transport=yandex --url "$URL"
    procd_set_param respawn
    procd_set_param stdout 1
    procd_set_param stderr 1
    procd_close_instance
}

stop_service() {
    nft delete table inet openflux_table 2>/dev/null
}
EOF
```

### Шаг 4. Активация и запуск

```
chmod +x /etc/init.d/openflux
/etc/init.d/openflux enable
/etc/init.d/openflux start
```

### Проверка статуса

1. Процесс:

```
ps | grep openflux
```

В выводе должен быть активный процесс `/usr/bin/openflux --role=exit --mode=l3 ...`.

2. Системный лог:

```
logread -e openflux
```

Должны отображаться строки `Role: exit`, `Mode: l3`, `Transport: yandex` без ошибок связи.

## ЧАСТЬ 2. Настройка клиента на Android

1. Скачайте OpenFluxAndroid из https://github.com/p1neappleXpress/OpenFluxAndroid/releases
2. В приложении нажмите **Ввести вручную**
3. Добавьте название туннеля и ссылку на документ Yandex.Docs
4. Нажмите кнопку подключения и протестируйте

## ЧАСТЬ 3. Важные нюансы

### 1. DNS и "Частный DNS" (Private DNS) на Android

**Причина:** транспорт несёт только TCP. Стандартные DNS-запросы системы идут по UDP (порт 53) или DoT (порт 853), из-за чего система не может отрезолвить домены и блокирует сеть.

**Решение:**

- На Android: Settings → Network → Private DNS → **Off**
- Либо прописать клиенту DNS, который ходит по TCP (DoT/DoH на уровне приложения-клиента — задача OpenFluxAndroid, не exit-ноды)

### 2. Несколько устройств через одну ссылку

**Причина:** Yandex.Docs накладывает лимиты на пропускную способность и частоту кадров (RPS) в рамках одной комнаты совместного редактирования. Если два устройства работают через одну ссылку, их скорость делится, и появляются задержки синхронизации.

**Решение:**

- Для каждого активного устройства создайте отдельный документ на Яндекс.Диске (отдельную ссылку)
- Для роутера можно запустить второй инстанс `openflux` на другой ссылке, добавив дополнительный `procd_open_instance` в `/etc/init.d/openflux`

### 3. Совместимость клиента и exit-ноды

**Важно:** клиент и exit-нода должны использовать один и тот же транспорт **и один и тот же кодек**.

- По умолчанию — `batched` (zstd + склейка пакетов)
- Если у вас старый клиент — добавьте `--codec=legacy` **на обе стороны**

### 4. Альтернативные транспорты

По умолчанию используется `yandex`. Для роутера также подходят:

| Транспорт | Примечание |
|-----------|-----------|
| `mailru` | Mail.ru Docs (WebSocket). Публичный документ cloud.mail.ru |
| `cupsonline` | Cups.online. Exit печатает base64-список комнат, передайте его клиенту через `--url` |

### 5. Производительность на роутере

- Бинарь скомпилирован с `-ldflags "-s -w"` и опционально UPX — важно для ARM64 с ограниченной flash-памятью
- Не запускайте с `--debug`: per-packet логирование на каждом пакете съедает CPU
- На MediaTek Filogic 820 ожидаемая пропускная способность туннеля — десятки Mbps, узкое место — обычно транспорт, не роутер

---

Источник: [#44](https://github.com/p1neappleXpress/OpenFlux/issues/44) — спасибо автору issue
