•Настройка хоста:
Скачайте [Termux](https://f-droid.org/repo/com.termux_1001.apk) (https://f-droid.org/repo/com.termux_1001.apk)


pkg update && pkg upgrade
pkg install proot-distro

apt update && apt install wget

proot-distro install debian

proot-distro login debian

wget -O openflux https://github.com/p1neappleXpress/OpenFlux/releases/download/0.0.3/openflux-linux-arm64

chmod +x openflux
./openflux --role=exit --mode=l4 \
    --transport=yandex \
    -u "YOUR_YANDEX_DOC_URL" -legacy
В уведомлениях термукса нажмите "Acquire wakelock"

•Настройка клиента: 

Укажите любое название;
Транспорт: Yandex Docs;
HTTPS-ссылка на документ: «ваша ссылка»;
Сохраните профиль, запустите соединение