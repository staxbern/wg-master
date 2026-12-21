# WG-Мастер

Бесплатный генератор конфигов **AmneziaWG** и **WireGuard** для своего VPS.
Один HTML-файл, без бэкенда и регистрации: ключи считаются прямо в браузере
и никуда не отправляются.

## Что делает

- генерирует ключи X25519 (Curve25519) и пресшеред-ключи;
- собирает серверный конфиг и скрипт `install.sh` (Ubuntu 22.04/24.04 для
  AmneziaWG, любой Linux для WireGuard): установка пакетов, NAT, автозапуск;
- выпускает до 10 клиентских `.conf` с QR-кодами для импорта с телефона;
- подбирает случайные параметры обфускации AmneziaWG (`Jc/Jmin/Jmax/S1/S2/H1–H4`);
- показывает пошаговые инструкции для Windows, Android, iOS, macOS и Linux.

## Как открыть

- Онлайн: `index.html` на любом статическом хостинге (GitHub Pages и т.п.).
- Офлайн: скачайте `wg-master.html` и откройте двойным кликом — интернет не нужен.

## Реклама

Все рекламные ссылки собраны в одном месте — в начале скрипта `app.html`:

```js
var CONFIG = {
  botUrl: 'https://t.me/trust_vpn_robot?start=wg_master',
  channelUrl: 'https://t.me/trust_vpn_robot?start=wg_master_channel'
};
```

Ссылки подставляются во все блоки с атрибутом `data-ad="bot"` или `data-ad="channel"`:
кнопка в шапке, большой блок после генератора, закреплённая плашка снизу и футер.

## Сборка

`src/app.html` — исходник со ссылками на `vendor/nacl-fast.min.js` (TweetNaCl,
public domain) и `vendor/qrcode.js` (qrcode-generator, MIT, Kazuhiko Arase).
`dist/index.html` и `dist/wg-master.html` — те же файлы со встроенными
библиотеками (полностью автономны).

## Ограничения

- Скрипт установки AmneziaWG рассчитан на Ubuntu 22.04/24.04 (официальный PPA
  `ppa:amnezia/ppa`). Для Debian или других систем используйте режим WireGuard.
- Генератор не выдаёт VPN-подписки и не подключает к чужим серверам: он
  настраивает только ваш собственный VPS.
- В сетях с «белыми списками» UDP-протоколы (WireGuard/AmneziaWG) могут не
  работать — там нужны VLESS Reality или Hysteria2.
