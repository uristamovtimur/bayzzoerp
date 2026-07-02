# BAYZZO ERP — десктоп + мобайл (Tauri v2)

Одна кодовая база — приложения под **macOS**, **Windows**, **Linux**, плюс **PWA** для телефонов
(Android/iPhone). Нативная оболочка вокруг веб-ERP: отдельное приложение, своя иконка, окно без
браузерного интерфейса, полноэкранный режим, печать, уведомления, автообновление. macOS-сборка —
один universal-бинарь под **Apple Silicon (M1–M4)** и **Intel**.

> Мобильная версия (PWA + путь к нативным Android/iOS) — в **`pwa/README-mobile.md`**.
> Автосборка всех десктоп-ОС разом — через GitHub Actions (**`.github/workflows/release.yml`**).

---

## Что нужно на маке (один раз)

1. **Xcode Command Line Tools**
   ```bash
   xcode-select --install
   ```
2. **Rust**
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   source "$HOME/.cargo/env"
   rustup target add aarch64-apple-darwin x86_64-apple-darwin
   ```
3. **Node.js 18+** (для CLI Tauri) — https://nodejs.org

---

## Шаг 1. Указать свой домен

Открой **`src-tauri/src/lib.rs`** и поменяй адрес:

```rust
const APP_URL: &str = "https://bayzzoerp.kg";   // ← ваш домен ERP
```

Если внутренний хост не `*.bayzzoerp.kg` — поправь функцию `is_internal()` там же
(она решает, что открывать внутри приложения, а что — во внешнем браузере).

## Шаг 2. (по желанию) Своя иконка

Иконка уже есть в `src-tauri/icons/`. Чтобы заменить на реальный логотип —
положи PNG 1024×1024 и выполни:

```bash
npm install
npm run icon -- путь/к/logo-1024.png
```

Команда сгенерирует весь набор (`.icns`, `.ico`, png-размеры).

## Шаг 3. Собрать .dmg

```bash
./build-dmg.sh
```

или вручную:

```bash
npm install
npm run build:universal
```

Готовый установщик появится тут:

```
src-tauri/target/universal-apple-darwin/release/bundle/dmg/BAYZZO ERP_1.0.0_universal.dmg
```

`.app` рядом — в `.../bundle/macos/`.

> Первая сборка тянет и компилирует Rust-зависимости — это 5–15 минут. Дальше быстро.

---

## Сборка под Windows и Linux

**Та же команда, но запускать на соответствующей ОС** (Tauri собирает бандлы под текущую систему):

```bash
npm install
npm run build            # Windows: .exe (NSIS) + .msi | Linux: .AppImage + .deb
```

- **Windows** — установщик в `src-tauri/target/release/bundle/nsis/` и `.../msi/`.
  Нужны: Node, Rust (`rustup`), Microsoft C++ Build Tools, WebView2 Runtime (в Win11 уже есть).
- **Linux** — пакеты в `src-tauri/target/release/bundle/appimage/` и `.../deb/`.
  Зависимости сборки (Ubuntu/Debian):
  ```bash
  sudo apt install libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf libssl-dev
  ```

Иконка `.ico` (Windows) и `.png` (Linux) уже лежат в `src-tauri/icons/`.

## Собрать всё разом (без своих маков/виндов) — GitHub Actions

В репозитории есть `.github/workflows/release.yml`. Он на каждый git-тег `vX.Y.Z`
поднимает раннеры macOS + Windows + Linux, собирает установщики под все ОС и
складывает их в черновик релиза GitHub.

```bash
git tag v1.0.0
git push origin v1.0.0
# → вкладка Actions соберёт всё; готовые .dmg/.exe/.msi/.AppImage/.deb — в разделе Releases
```

Секреты подписи (Apple, ключ апдейтера) добавляются в Settings → Secrets репозитория —
плейсхолдеры уже размечены в workflow.

## Мобильная версия

См. **`pwa/README-mobile.md`**. Кратко: PWA включается за час (скопировать `pwa/` в корень
сайта + вставить сниппет в `<head>`), нативные Android/iOS — по необходимости через Tauri Mobile.

---

## Что уже работает из коробки

| Требование | Как реализовано |
|---|---|
| Отдельное `.app` | Tauri bundle (`dmg` + `app`) |
| Своя иконка | `src-tauri/icons/` |
| Окно без браузера | Нативное окно WKWebView, без адресной строки |
| Полноэкранный режим | Штатный fullscreen macOS (зелёная кнопка / Cmd+Ctrl+F) |
| Работа через домен | Окно грузится с `APP_URL` |
| Сохранение авторизации | WKWebView хранит cookies/localStorage per-app между запусками |
| Уведомления | Плагин notification + мост Web `Notification` → нативные |
| Внешние ссылки в браузере | Перехват кликов (`target=_blank` и чужой хост) → системный браузер |
| Загрузка/скачивание файлов | Штатные загрузки WKWebView (в `~/Downloads`), плагины `dialog`/`fs` |
| Печать документов | Cmd+P → нативный диалог печати |
| Apple Silicon + Intel | `--target universal-apple-darwin` |

---

## Подпись и нотаризация (для раздачи вне своего мака)

Без подписи `.app` запустится только через ПКМ → «Открыть» (Gatekeeper ругнётся).
Для нормальной раздачи и для работы автообновления нужен **Apple Developer ID**.

Перед сборкой выстави переменные окружения:

```bash
export APPLE_SIGNING_IDENTITY="Developer ID Application: Название (TEAMID)"
export APPLE_ID="your@appleid.com"
export APPLE_PASSWORD="app-specific-password"   # создаётся на appleid.apple.com
export APPLE_TEAM_ID="TEAMID"
```

Tauri сам подпишет и отправит на нотаризацию при сборке. Проверить готовый .app:

```bash
codesign -dv --verbose=4 "BAYZZO ERP.app"
spctl -a -vv "BAYZZO ERP.app"
```

---

## Автообновление

Работает по схеме: приложение при старте дёргает `latest.json` на сервере,
сравнивает версию, и если новее — скачивает и ставит подписанный апдейт.

**Настройка (один раз):**

1. Сгенерируй пару ключей:
   ```bash
   npm run tauri signer generate -- -w ~/.tauri/bayzzo.key
   ```
   Приватный ключ храни в секрете. Публичный — вставь в `src-tauri/tauri.conf.json`
   в `plugins.updater.pubkey`.

2. В `src-tauri/src/lib.rs` поставь `const ENABLE_AUTO_UPDATE: bool = true;`,
   а в `src-tauri/tauri.conf.json` — `"createUpdaterArtifacts": true`
   (по умолчанию false, чтобы первая сборка шла без ключей).

3. Поправь endpoint в `tauri.conf.json` (`plugins.updater.endpoints`) на свой URL,
   например `https://bayzzoerp.kg/updates/latest.json`.

4. Собирай подписанные апдейты (ключ передаётся через env):
   ```bash
   export TAURI_SIGNING_PRIVATE_KEY="$(cat ~/.tauri/bayzzo.key)"
   export TAURI_SIGNING_PRIVATE_KEY_PASSWORD="пароль-ключа"
   npm run build:universal
   ```
   В `bundle/` появятся `.app.tar.gz` и `.app.tar.gz.sig`.

5. Размести на сервере `latest.json`:
   ```json
   {
     "version": "1.0.1",
     "notes": "Что нового",
     "pub_date": "2026-01-01T00:00:00Z",
     "platforms": {
       "darwin-universal": {
         "signature": "СОДЕРЖИМОЕ_ФАЙЛА_.sig",
         "url": "https://bayzzoerp.kg/updates/BAYZZO-ERP_1.0.1_universal.app.tar.gz"
       }
     }
   }
   ```

Дальше выпуск обновления = поднять `version`, собрать, залить архив + обновить `latest.json`.

---

## Разработка (без сборки .dmg)

```bash
npm install
npm run dev
```

Откроется окно приложения на живом домене с автоперезагрузкой Rust-изменений.

---

## Структура

```
bayzzo-erp-desktop/
├── package.json
├── build-dmg.sh
├── dist/index.html          # заглушка (окно грузится с домена)
└── src-tauri/
    ├── Cargo.toml
    ├── build.rs
    ├── tauri.conf.json       # домен апдейтера, иконки, бандл
    ├── capabilities/default.json
    ├── icons/                # .icns .ico .png
    └── src/
        ├── main.rs
        └── lib.rs            # ← домен, внешние ссылки, печать, уведомления, апдейт
```
