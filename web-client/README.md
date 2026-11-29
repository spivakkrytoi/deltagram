# DeltaGram Web

Веб-версия DeltaGram — это **Telegram Web A** (`Ajaxy/telegram-tt`), собранная
под DeltaGram и подключённая к нашему MTProto-серверу.

## Дерево

```bash
git clone --depth 1 https://github.com/Ajaxy/telegram-tt.git
cd telegram-tt
npm install
```

## Патчи

Три критичных файла лежат готовыми в `patches/` — их можно применить одной
командой:

```bash
./patches/apply.sh ../telegram-tt
```

1. `src/lib/gramjs/extensions/PromisedWebSockets.ts` — на HTTPS всегда
   подключаться к same-origin `wss://${location.host}/apiws...`, а не к
   `zws*.web.telegram.org`. Важно: код исполняется в Web Worker, поэтому
   использовать `self.location`, а не только `window.location`.
2. `src/lib/gramjs/crypto/RSA.ts` — добавить публичный ключ DeltaGram
   (fingerprint `-7080122280541503745`) с модулем из
   `/var/lib/telesrv/server_rsa.pem`.
3. `src/global/initialState.ts` — `shouldAllowHttpTransport: false`, иначе
   клиент уходит на официальный `apiw1` Telegram и получает FLOOD_WAIT.
4. `src/api/gramjs/methods/settings.ts` — при получении langpack заменять
   видимые `Telegram` на `DeltaGram` (кроме URL).
5. `src/assets/localization/initialStrings.ts` и `fallback.strings` — брендинг
   строк.
6. `src/components/auth/AuthQrCode.tsx` и `Auth.scss` — логотип DeltaGram в
   центре QR.
7. `public/icon-*.png`, `apple-touch-icon.png`, `favicon.*` — иконки DeltaGram.
8. `src/config.ts` — версии кэшей `tt-assets-dg2` / snapshot, чтобы старый
   service worker не отдавал старый брендинг.

## Состояние сборки

Веб-клиент содержит только брендинг DeltaGram и два обязательных патча
подключения (RSA-ключ сервера и same-origin WebSocket).

Иконки (favicon, PWA 192/512, maskable, apple-touch, логотип в центре QR)
сгенерированы из launcher-иконки APK: фон `#000`, foreground
`res/KKv.png` из `DeltaGram-dg15`. Мастер лежит в
`assets/deltagram-app-icon.png`; при обновлении иконки в APK достаточно
перегенерировать PNG/SVG из него. Дополнительные
функции (обводки аватарок, баннеры профиля, страница Settings → DeltaGram,
масштаб интерфейса, iOS-стекло) удалены — оставлена ванильная вёрстка
Telegram Web A.

## Сборка

```bash
TELEGRAM_API_ID=34122536 \
TELEGRAM_API_HASH=8353c14fb75e19919d62f8e74432c51e \
BASE_URL=https://dltagram.duckdns.org/web/ \
APP_NAME='DeltaGram Web' APP_TITLE='DeltaGram Web' \
npm run build:production
```

## Публикация

```bash
rm -rf /opt/caddy/data/web/*
cp -a dist/. /opt/caddy/data/web/
```

Caddy отдаёт `/web/*` и проксирует `/apiws*` в `telesrv:2398`.
