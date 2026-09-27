# OpenFlux Exit Node — Windows Setup Guide

---

Это гайд по **выходной ноде** на Windows. Если вам нужен именно **клиент**
на Windows (в том числе новый режим полного туннеля через Wintun,
`--inbound=tun`) — см. [Client Setup](Client-Setup-ru).

---

## GUI

Доступно десктоп-приложение: https://github.com/p1neappleXpress/OpenFluxDesktop/releases
Выходную ноду можно развернуть через него, без ручной работы с флагами.

---

## Что реально работает на Windows

У выходной ноды ровно **два** бэкенда, выбираются флагом `--mode` на exit-ноде (не на клиенте):

| `--mode` | Что делает | Требует | Платформы |
|----------|------------|---------|-----------|
| `l3` | SNAT/DNAT сырых IPv4 через SOCK_RAW + conntrack | root / CAP_NET_RAW | **только Linux** |
| `l4` | Терминирует TCP в userspace-стеке gVisor, затем `net.Dial` к реальному серверу | ничего | Linux, macOS, **Windows** |

**На Windows работает только `l4`.** Бэкенд `l3` через WinDivert пока не подключён (см. `tunnel/l3/backend_windows.go` — заглушка). Поэтому на Windows:

- не нужен администратор
- не нужен `WinDivert.dll` / `WinDivert64.sys`
- не нужно отключать антивирус
- не нужен kernel-драйвер

Всё, что нужно — обычный `.exe` и запуск без прав администратора.

---

## Требования

| Пункт | Описание |
|-------|----------|
| **ОС** | Windows 10 / 11 (x64) |
| **Права** | обычный пользователь (админ **не нужен**) |
| **Бинарник** | `openflux-windows-amd64.exe` |
| **Библиотеки** | не требуются |

---

## Шаг 1. Скачать релиз

Откройте https://github.com/p1neappleXpress/OpenFlux/releases и скачайте файл:

- `openflux-windows-amd64.exe`

Если ассет называется иначе — возьмите тот, что в списке релиза подходит под Windows x64. Проверить список можно и через API:

```
curl -s https://api.github.com/repos/p1neappleXpress/OpenFlux/releases/latest | jq -r ".assets[].name"
```

---

## Шаг 2. Сложить в папку

Создайте папку `C:\OpenFlux\` и положите туда бинарник:

```
C:\OpenFlux\
└── openflux-windows-amd64.exe
```

Переименуйте в `openflux.exe`, если хотите короче:

```
cd C:\OpenFlux
ren openflux-windows-amd64.exe openflux.exe
```

---

## Шаг 3. Получить URL документа Yandex.Docs

Нужен URL публичного документа Yandex.Docs.

1. Откройте https://docs.yandex.ru/
2. Создайте новую таблицу
3. Сделайте её публичной (доступ по ссылке)
4. **Переключитесь на старый редактор** — «Try the new editor» должен быть выключен
5. Скопируйте URL документа, например:

```
https://disk.yandex.ru/i/XXXXXXXXXXXXXXXX
```

Альтернатива — Mail.ru Docs (WS). Загрузите документ на cloud.mail.ru, сделайте публичным, передайте либо голый weblink (`AbCdEfGh1/IjKlMnOp2`), либо полный URL `https://cloud.mail.ru/public/AbCdEfGh1/IjKlMnOp2`.

---

## Шаг 4. Запуск

1. Откройте **PowerShell** или **Командную строку** (от админа **не обязательно**)
2. Перейдите в папку:

```
cd C:\OpenFlux
```

3. Запустите exit-ноду в режиме l4:

```
.\openflux.exe --role=exit --mode=l4 --transport=yandex --url="https://disk.yandex.ru/i/YOUR_URL"
```

Для другого транспорта замените `--transport=yandex` на `mailru`, `vyandex` или `oneme` (для oneme потребуются `--maxToken` и `--maxUid`).

**Первый запуск:**

- SmartScreen может предупредить — **Подробнее** → **Выполнить в любом случае**
- Если антивирус ругается — добавьте `C:\OpenFlux\` в исключения (Go-бинарь иногда ложно срабатывает как `PUA`)
- UAC **не появится** — админ не нужен, `l4` работает в userspace

---

## Шаг 5. Проверка

Ожидаемый вывод:

```
=== OpenFlux ===
Role: exit
Transport: yandex
Exit mode: l4
Running as EXIT NODE (mode=l4)
```

Когда подключатся клиенты, пойдут строки про TCP-сессии (в `--debug`).

Если в логе `operation not permitted` — это про `l3`, на `l4` такого быть не должно. Значит, где-то в команде остался `--mode=l3`.

---

## Шаг 6. Оставить работать

- **Не** закрывайте окно терминала
- **Не** давайте компьютеру уйти в сон (Параметры → Система → Питание → Сон → Никогда)
- Для долгосрочной работы — оформите как Windows Service через [NSSM](https://nssm.cc/):

```
nssm install OpenFlux "C:\OpenFlux\openflux.exe" "--role=exit --mode=l4 --transport=yandex --url=https://disk.yandex.ru/i/YOUR_URL"
nssm start OpenFlux
```

---

## Решение проблем

| Ошибка | Решение |
|--------|---------|
| `l3: no raw packet backend on this platform` | Вы запустили `--mode=l3` на Windows. Используйте `--mode=l4` |
| `transport not connected` | Проверьте URL документа: публичный и в старом редакторе |
| Ошибки Yandex transport | Yandex.Docs блокирует, или документ не публичный. Создайте новый |
| Нода работает, но клиенты не подключаются | Проверьте Windows Firewall, и что клиент и exit используют один `--codec` |
| SmartScreen блокирует `.exe` | **Подробнее** → **Выполнить в любом случае**, или разблокируйте через свойства файла |
| Антивирус ругается на `.exe` | Добавьте `C:\OpenFlux\` в исключения. Это Go-бинарь, не malware |
| Клиент подключается, но DNS не работает | Транспорт несёт только TCP. На Android отключите Private DNS; UDP/53 и DoT (853) через туннель не ходят |

---

## Справка по флагам

| Флаг | Короткий | Описание |
|------|----------|----------|
| `--role=exit` | `-r` | Режим выходной ноды |
| `--mode=l4` | `-m` | Бэкенд выхода (на Windows только `l4`) |
| `--transport` | `-t` | `yandex` \| `vyandex` \| `oneme` \| `cupsonline` \| `mailru` |
| `--url` | `-u` | URL документа |
| `--codec` | `-c` | `batched` (по умолчанию) \| `legacy` |
| `--maxToken` | | Токен MAX Messenger (для `--transport=oneme`) |
| `--maxUid` | | ID пользователя MAX Messenger |
| `--debug` | `-d` | Подробное per-packet логирование (только для отладки) |

**Пример с MAX Messenger:**

```
.\openflux.exe --role=exit --mode=l4 --transport=oneme --maxToken="YOUR_TOKEN" --maxUid="YOUR_UID"
```

**Пример с Mail.ru Docs:**

```
.\openflux.exe --role=exit --mode=l4 --transport=mailru --url="AbCdEfGh1/IjKlMnOp2"
```

---

## TODO — L3 на Windows (WinDivert)

Бэкенд `l3` на Windows пока не реализован: пакет `tunnel/windivert/` есть (реализация через WinDivert), но к L3-форвардеру не подключён. Когда это будет сделано, на Windows станет доступен `--mode=l3`, и потребуются:

- права администратора
- `WinDivert.dll` + `WinDivert64.sys` рядом с `.exe`
- исключения в антивирусе (WinDivert использует kernel-драйвер, антивирусы могут ругаться как на `HackTool`/`PUA`)

До тех пор используйте `--mode=l4` — он полностью рабочий, без админа и без драйверов.

---

## Примечания

- **Wi-Fi** работает, но **Ethernet стабильнее**
- Yandex.Docs имеет лимиты. При большом трафике возможны блокировки
- Не используйте exit-ноду для незаконных действий — вы несёте ответственность за весь трафик через неё
