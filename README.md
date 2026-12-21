# WG-Мастер: генератор конфигов AmneziaWG и WireGuard

**Открыть онлайн: [staxbern.github.io/wg-master](https://staxbern.github.io/wg-master/)**

Бесплатный генератор конфигов **AmneziaWG** и **WireGuard** для своего VPS: ключи, готовый скрипт установки, клиентские `.conf` и QR-коды. Один HTML-файл, без бэкенда и регистрации: ключи считаются прямо в браузере и никуда не отправляются.

> **Реклама.** Не хотите арендовать VPS и настраивать сервер вручную? Попробуйте **[Trust VPN](https://t.me/trust_vpn_robot?start=seo)**: 40+ серверов в 9 странах, протоколы VLESS Reality и Hysteria2 для обхода белых списков, **3 дня бесплатно**.

## Что умеет

- генерирует ключи X25519 (Curve25519), пресшеред-ключи и до 10 клиентских конфигов;
- собирает серверный конфиг и `install.sh` для Ubuntu 22.04/24.04 (AmneziaWG) или любого Linux (WireGuard): пакеты, NAT, автозапуск;
- подбирает случайные параметры обфускации AmneziaWG (`Jc`, `Jmin`, `Jmax`, `S1`, `S2`, `H1–H4`);
- рисует QR-коды для импорта на телефон;
- работает офлайн: скачайте [`wg-master.html`](https://staxbern.github.io/wg-master/wg-master.html) и открывайте двойным кликом;
- поддерживает Windows, Android, iOS, macOS и Linux: с пошаговыми подсказками для каждой ОС.

## Гайды

На сайте собраны подробные инструкции:

- [Как настроить AmneziaWG на VPS за 5 минут](https://staxbern.github.io/wg-master/guides.htmlkak-nastroit-amneziawg-na-vps.html)
- [AmneziaWG на Windows](https://staxbern.github.io/wg-master/guides.htmlamneziawg-windows.html) · [Android](https://staxbern.github.io/wg-master/guides.htmlamneziawg-android.html) · [iOS](https://staxbern.github.io/wg-master/guides.htmlamneziawg-ios.html) · [macOS](https://staxbern.github.io/wg-master/guides.htmlamneziawg-macos.html) · [Linux](https://staxbern.github.io/wg-master/guides.htmlamneziawg-linux.html)
- [Почему WireGuard не работает в России](https://staxbern.github.io/wg-master/guides.htmlpochemu-ne-rabotaet-wireguard.html)
- [Белые списки и VPN: что работает](https://staxbern.github.io/wg-master/guides.htmlbelye-spiski-vpn.html)
- [AmneziaWG или VLESS Reality](https://staxbern.github.io/wg-master/guides.htmlamneziawg-ili-vless-reality.html)
- [Все гайды](https://staxbern.github.io/wg-master/guides.html)

## Другие проекты

- [Все проекты](https://staxbern.github.io/tools/): хаб всех инструментов.

- [Reality-Мастер](https://staxbern.github.io/reality-master/): генератор конфигов VLESS Reality для Xray и 7 гайдов.
- [mt-proxy.world](https://mt-proxy.world/) — бесплатные MTProto-прокси для Telegram с ежечасной проверкой.
- [Trust VPN](https://t.me/trust_vpn_robot?start=seo) — готовый VPN без настройки: VLESS Reality, Hysteria2, 40+ серверов, 3 дня бесплатно.
- [VPN-Панель](https://staxbern.github.io/vpn-panel/): веб-управление AmneziaWG / WireGuard сервером.
- [Пароль-Мастер](https://staxbern.github.io/password-master/): генератор паролей и проверка стойкости.
- [DPI-Тест](https://staxbern.github.io/dpi-test/): проверка доступности сервисов.
- [IP-Доктор](https://staxbern.github.io/ip-doctor/): проверка IP и утечек WebRTC.
- [Trust VPN Гид](https://staxbern.github.io/trust-vpn-guide/): статьи о белых списках.

## Как открыть

- Онлайн: [staxbern.github.io/wg-master](https://staxbern.github.io/wg-master/)
- Офлайн: скачайте `wg-master.html` со страницы генератора или из этого репозитория.

## Реклама и интеграции

Все рекламные ссылки собраны в одном месте: в начале скрипта `src/app.html`:

```js
var CONFIG = {
  botUrl: 'https://t.me/trust_vpn_robot?start=seo',
  channelUrl: 'https://t.me/trust_vpn_robot?start=seo'
};
```

На каждой странице сайта есть блоки Trust VPN: кнопка в шапке, баннер после генератора или статьи, закреплённая плашка снизу и футер.

## Сборка

```bash
python3 sitegen/build.py   # пересобирает гайды, sitemap, robots.txt, llms.txt в dist/
```

- `src/app.html`: исходник генератора (ссылки на `vendor/nacl-fast.min.js` и `vendor/qrcode.js`);
- `sitegen/content_part1.py`, `sitegen/content_part2.py`: тексты гайдов;
- `sitegen/build.py`: генератор статических страниц, JSON-LD, sitemap и т.д.;
- `dist/`: готовый сайт для GitHub Pages (все библиотеки встроены).

## Ограничения

- Скрипт установки AmneziaWG рассчитан на Ubuntu 22.04/24.04 (официальный PPA `ppa:amnezia/ppa`). Для Debian и других систем используйте режим WireGuard.
- Генератор настраивает только ваш собственный VPS и не выдаёт VPN-подписки.
- В сетях с «белыми списками» UDP-протоколы (WireGuard/AmneziaWG) могут не работать: там нужны VLESS Reality или Hysteria2.

## Лицензия

MIT. Встроенные библиотеки: TweetNaCl (public domain), qrcode-generator (MIT, Kazuhiko Arase).

---

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): готовый VPN за минуту: VLESS Reality, Hysteria2, 40+ серверов, 3 дня бесплатно.
