OpenFlux Exit Node — Windows Setup Guide

ТРЕБОВАНИЯ

    Windows 10 / 11 (x64)

    Права администратора

    Бинарник universal-bypass-tool-windows-amd64.exe

    Библиотеки WinDivert: WinDivert.dll и WinDivert64.sys

ШАГ 1. СКАЧАТЬ РЕЛИЗ

Открой https://github.com/p1neappleXpress/OpenFlux/releases и скачай три файла:

    universal-bypass-tool-windows-amd64.exe

    WinDivert.dll

    WinDivert64.sys

Если файлов WinDivert нет в релизе — скачай их отдельно с официального сайта:

https://reqrypt.org/download/WinDivert-2.2.2-A.zip

Из архива возьми:

    x64/WinDivert.dll

    x64/WinDivert64.sys

ШАГ 2. СЛОЖИТЬ ФАЙЛЫ В ОДНУ ПАПКУ

Создай папку C:\OpenFlux\ и положи туда все три файла:

C:\OpenFlux
universal-bypass-tool-windows-amd64.exe
WinDivert.dll
WinDivert64.sys

Важно: все три файла должны быть в одной папке. Без WinDivert.dll и WinDivert64.sys нода не запустится.


ШАГ 4. ПОЛУЧИТЬ URL ДОКУМЕНТА YANDEX DOCS

Нужен URL публичного документа Yandex Docs.

    Зайди на https://docs.yandex.ru/

    Создай новый документ (лучше таблицу)

    Сделай его публичным (доступ по ссылке)

    Переключись на старый редактор — новый не поддерживается

    Скопируй URL документа, например:

https://disk.yandex.ru/i/XXXXXXXXXXXXXXXX

ШАГ 5. ЗАПУСК ОТ АДМИНИСТРАТОРА

    Открой PowerShell или Командную строку от имени Администратора

    Пуск → набери powershell → правый клик → Запуск от имени администратора

    Перейди в папку:

cd C:\OpenFlux

    Запусти выходную ноду:

.\universal-bypass-tool-windows-amd64.exe --exit-node --url "[https://disk.yandex.ru/i/ТВОЙ_URL](https://disk.yandex.ru/i/%D0%A2%D0%92%D0%9E%D0%99_URL)" --debug