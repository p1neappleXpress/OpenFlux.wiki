# OpenFlux Exit Node — Windows Setup Guide

---

## GUI
Доступно приложение для desktop: https://github.com/p1neappleXpress/OpenFluxDesktop/releases
Выходную ноду можно развернуть через него

## Требования

| Пункт | Описание |
|-------|----------|
| **ОС** | Windows 10 / 11 (x64) |
| **Права** | Администратор |
| **Бинарник** | `universal-bypass-tool-windows-amd64.exe` |
| **Библиотеки** | `WinDivert.dll` + `WinDivert64.sys` |

---

## Шаг 1. Скачать релиз

Открой https://github.com/p1neappleXpress/OpenFlux/releases и скачай три файла:

- `universal-bypass-tool-windows-amd64.exe`
- `WinDivert.dll`
- `WinDivert64.sys`

Если файлов WinDivert нет в релизе — скачай их отдельно с официального сайта:

    https://reqrypt.org/download/WinDivert-2.2.2-A.zip

Из архива возьми:

- `x64/WinDivert.dll`
- `x64/WinDivert64.sys`

---

## Шаг 2. Сложить файлы в одну папку

Создай папку `C:\OpenFlux\` и положи туда все три файла:

    C:\OpenFlux\
    ├── universal-bypass-tool-windows-amd64.exe
    ├── WinDivert.dll
    └── WinDivert64.sys

> ⚠️ **Важно:** все три файла должны быть в одной папке. Без `WinDivert.dll` и `WinDivert64.sys` нода не запустится.

---

## Шаг 3. Добавить исключения в антивирус

WinDivert использует kernel-драйвер, который перехватывает сетевые пакеты. Антивирусы могут ругаться на него как на `HackTool` или `PUA`. **Это ложное срабатывание.**

Добавь папку `C:\OpenFlux\` в исключения:

| Антивирус | Путь |
|-----------|------|
| **Windows Defender** | Настройки → Защита от вирусов → Управление параметрами → Исключения → Добавить папку |
| **Kaspersky** | Настройки → Угрозы и исключения → Управление исключениями → Добавить |
| **ESET** | Настройка → Защита компьютера → Исключения |
| **Avast / AVG** | Настройки → Основные → Исключения |

---

## Шаг 4. Получить URL документа Yandex Docs

Нужен URL публичного документа Yandex Docs.

1. Зайди на https://docs.yandex.ru/
2. Создай новый документ
3. Сделай его публичным (доступ по ссылке)
4. **Переключись на старый редактор** — новый не поддерживается
5. Скопируй URL документа, например:

       https://disk.yandex.ru/i/XXXXXXXXXXXXXXXX

---

## Шаг 5. Запуск от администратора

1. Открой **PowerShell** или **Командную строку** от имени **Администратора**

   > Пуск → набери `powershell` → правый клик → **Запуск от имени администратора**

2. Перейди в папку:

       cd C:\OpenFlux

3. Запусти выходную ноду:

       .\universal-bypass-tool-windows-amd64.exe --exit-node --url "https://disk.yandex.ru/i/ТВОЙ_URL" --debug

**Первый запуск:**

- Windows UAC попросит подтверждение — жми **Да**
- WinDivert автоматически установит kernel-драйвер *(разово)*
- Если появится SmartScreen — жми **Подробнее** → **Выполнить в любом случае**

---

## Шаг 6. Проверка

Ожидаемый вывод:

    === Universal Bypass Tool ===
    Mode: EXIT NODE
    Transport: yandex
    [WD] Interface: IP=192.168.1.x MAC=xx:xx:xx:xx:xx:xx
    Running as EXIT NODE

Когда подключатся клиенты:

    [WD-NIC2] <- 60 bytes: TCP 10.10.10.2:xxxxx -> yyy.yyy.yyy.yyy:443 [SYN ACK]
    [WD-NIC2] -> 40 bytes: TCP 192.168.1.x:xxxxx -> yyy.yyy.yyy.yyy:443 [ACK]

> ✅ Если пакеты ходят туда-обратно и **нет RST** — нода работает.

---

## Шаг 7. Оставить работать

- ❌ **Не** закрывай окно терминала
- ❌ **Не** давай компьютеру уйти в сон

  > *(Параметры → Система → Питание → Сон → Никогда)*

- ⚙️ Для долгосрочного использования — настрой как **Windows Service** или используй [NSSM](https://nssm.cc/)

---

## Решение проблем

| Ошибка | Решение |
|--------|---------|
| `windivert open: The calling application does not have Administrator privileges` | Запусти PowerShell от администратора |
| `windivert open: The driver files WinDivert32.sys or WinDivert64.sys were not found` | Положи `WinDivert64.sys` рядом с `.exe` |
| `windivert open: invalid packet filter string` | Проверь `--url` — должен быть валидный публичный URL |
| Ошибки Yandex transport | Yandex Docs блокирует, или документ не публичный. Создай новый |
| Kaspersky блокирует драйвер | Отключи Kaspersky Network Monitor, или добавь папку в доверенные |
| Нода работает, но клиенты не подключаются | Проверь Windows Firewall, или сам транспорт не работает |
| SmartScreen блокирует `.exe` | **Подробнее** → **Выполнить в любом случае**, или разблокируй через свойства файла |

---

## Справка по флагам

| Флаг | Описание |
|------|----------|
| `--exit-node` | Режим выходной ноды |
| `--url` | URL документа Yandex Docs |
| `--maxToken` | Токен MAX Messenger |
| `--maxUid` | ID пользователя MAX Messenger |
| `--transport` | `yandex` или `oneme` |
| `--debug` | Подробное логирование |

**Пример с MAX Messenger:**

    .\universal-bypass-tool-windows-amd64.exe --exit-node --transport oneme --maxToken "ТВОЙ_ТОКЕН" --debug

---

## Примечания

- Нода требует **сырой доступ** к сетевым пакетам. На Linux — root; на Windows — **WinDivert + админ**.
- **Wi-Fi** работает, но **Ethernet стабильнее**.
- Yandex Docs имеет **лимиты**. При большом трафике возможны блокировки.
- ⚠️ **Не используй** ноду для незаконных действий — ты несёшь ответственность за весь трафик через неё.

