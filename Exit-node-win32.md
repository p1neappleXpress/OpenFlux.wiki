OpenFlux Exit Node — Windows Setup Guide

English | Русский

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