# T-Flipper OS — web flasher

Статичен сайт с флашър за **T-Flipper OS** (LilyGO T-Embed CC1101, ESP32-S3): `esp-web-tools` през
Web Serial, като флашъра на Bruce.

## Флашване

1. Отвори GitHub Pages адреса в **Chrome/Edge на компютър**.
2. Свържи платката по USB-C.
3. Натисни „Свържи и флашни“ и избери порта (при нужда задръж енкодера при включване).

Адреси (manifest.json): bootloader `0x0`, partition table `0x8000`, firmware `0x20000`
(OTA layout с два слота — виж `partitions.csv` в основния проект). Flash mode **DIO / 80 MHz**.

## След флаша

- Екран: `PHONE: http://<ip>/` + 6-цифрен `CODE`; панелът е в браузъра (без приложение).
- Bluetooth: `T-Flipper`, сдвояване с код от екрана.
- Меню: енкодер + OK, BK назад, дълъг BK = размер на шрифта, дълъг OK = self-test.

## OTA през Wi-Fi

```
curl -c cookies.txt -H 'Content-Type: application/json' \
  -d '{"token":"123456"}' http://<ip>/api/login
curl -b cookies.txt -H 'X-TF-Confirm: yes' \
  --data-binary @tflipper_hybrid.bin http://<ip>/api/update
```

## Спецификация и SEO

- Страницата е **само за LilyGO T-Embed CC1101** (ESP32-S3, N16R8) — има видима таблица
  „Спецификация и съвместимост“ и списък „Не е за“ (Flipper Zero, Cardputer, T-Deck и др.).
- SEO: `title`, `meta description`, `keywords`, `canonical`, Open Graph + Twitter, `robots.txt`,
  `sitemap.xml`, JSON-LD `@graph` = **SoftwareApplication + HowTo + FAQPage** (видима FAQ секция).
- Проверка: `python tmp/validate_site.py site/index.html` → JSON-LD parse ok, 1×h1, spec table,
  FAQ ≥5 въпроса, canonical, OG/Twitter.

## Източник

Фърмуерът и документацията са в основния проект `workspace/t-flipper` на работната среда
(`HANDOFF.md`, `MENU_AND_REMOTE.md`, `APPLICATIONS.md`, ADR-0006…0011).
