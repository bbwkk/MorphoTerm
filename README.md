# MorphoTerm

[English](#english) · [Русский](#русский)

---

## English

**MorphoTerm** is a modern terminal client for macOS with local terminals, SSH, SFTP, tabs, split-screen layouts, macros, and remote server monitoring.

### Features

- Local `zsh` and `bash` terminals.
- SSH connections with password or private-key authentication.
- Integrated SFTP browser.
- Multiple simultaneous terminal tabs.
- Split-screen layouts: single, two panes, three columns, or a 2×2 grid.
- Saved connections organized into folders.
- Reusable macros and quick commands.
- Remote CPU, RAM, disk, network, and Disk I/O monitoring.
- Dracula, Ubuntu, and Matrix terminal themes.
- Native secret encryption using macOS Keychain.

### System requirements

- macOS 12 Monterey or newer.
- Apple Silicon or Intel Mac.
- Network access to the remote server for SSH and SFTP connections.

### Download

Open the [latest release](../../releases/latest) and download the DMG matching your Mac:

| Mac processor | Architecture | Download |
| --- | --- | --- |
| Apple M1, M2, M3, M4, or newer | `arm64` | `MorphoTerm-*-arm64.dmg` |
| Intel Core i5, i7, i9, or another Intel CPU | `x64` | `MorphoTerm-*-x64.dmg` |

To check your Mac architecture, open Terminal and run:

```bash
uname -m
```

- `arm64` means Apple Silicon.
- `x86_64` means Intel.

### Installation

1. Download the correct `.dmg` from Releases.
2. Open the downloaded disk image.
3. Drag **MorphoTerm.app** into **Applications**.
4. Start MorphoTerm from Applications or Launchpad.

### If macOS blocks the application

If a build is not signed with an Apple Developer ID certificate, macOS may report that it cannot verify the developer.

Use the standard macOS procedure:

1. Open **System Settings → Privacy & Security**.
2. Find the message about the blocked MorphoTerm application.
3. Click **Open Anyway**.
4. Confirm that you want to open the application.

You can also right-click **MorphoTerm.app**, select **Open**, and confirm the launch.

Do not disable Gatekeeper globally.

### Quick start

1. Click **Session** in the top toolbar.
2. Select SSH and enter the Host, Port, and Username.
3. Select Password or SSH Key authentication.
4. Save the session and connect.
5. Use tabs and the **Split** menu to work with multiple terminals.

### Security

MorphoTerm uses a restricted Electron architecture:

- The Renderer has no direct access to Node.js.
- Context isolation and the Chromium sandbox are enabled.
- IPC operations pass through a restricted preload API.
- SSH passwords and key passphrases are encrypted using `safeStorage` and macOS Keychain.
- Private SSH keys are read locally and are not copied into the application storage.

Connect only to servers you trust. The current version does not yet provide a dedicated interface for verifying and saving SSH host key fingerprints.

### Updating

MorphoTerm does not currently update automatically.

To install a newer version:

1. Close MorphoTerm.
2. Download the new DMG from Releases.
3. Replace the existing `MorphoTerm.app` in Applications.

Saved sessions, settings, and macros are stored in the macOS user data directory and normally remain available after replacing the application.

### Uninstalling

Delete `MorphoTerm.app` from Applications.

User settings can be kept for a future installation. To remove saved credentials safely, delete saved sessions from the application before uninstalling it.

### Reporting an issue

When creating an Issue, include:

- MorphoTerm version;
- macOS version;
- Mac architecture: `arm64` or `x86_64`;
- connection type: Local, SSH, or SFTP;
- steps required to reproduce the problem;
- error messages with all sensitive information removed.

Never publish passwords, private keys, tokens, internal IP addresses, or confidential logs.

### Project status

MorphoTerm is under active development. The interface, settings format, and individual features may change between releases. Additional protocols will be introduced gradually.

---

## Русский

**MorphoTerm** — современный терминальный клиент для macOS с локальными терминалами, SSH, SFTP, вкладками, разделением экрана, макросами и мониторингом удалённых серверов.

### Возможности

- Локальные терминалы `zsh` и `bash`.
- SSH-подключения по паролю или приватному ключу.
- Встроенный SFTP-браузер.
- Несколько одновременных терминальных вкладок.
- Разделение экрана: один терминал, две панели, три колонки или сетка 2×2.
- Сохранённые подключения с группировкой по папкам.
- Пользовательские макросы и быстрые команды.
- Мониторинг CPU, RAM, дисков, сети и Disk I/O удалённого сервера.
- Терминальные темы Dracula, Ubuntu и Matrix.
- Нативное шифрование секретов через macOS Keychain.

### Системные требования

- macOS 12 Monterey или новее.
- Mac с процессором Apple Silicon или Intel.
- Для SSH и SFTP требуется сетевой доступ к удалённому серверу.

### Скачать

Откройте [последний релиз](../../releases/latest) и скачайте DMG для своего Mac:

| Процессор Mac | Архитектура | Какой файл скачивать |
| --- | --- | --- |
| Apple M1, M2, M3, M4 или новее | `arm64` | `MorphoTerm-*-arm64.dmg` |
| Intel Core i5, i7, i9 или другой Intel | `x64` | `MorphoTerm-*-x64.dmg` |

Чтобы проверить архитектуру Mac, откройте Terminal и выполните:

```bash
uname -m
```

- `arm64` означает Apple Silicon.
- `x86_64` означает Intel.

### Установка

1. Скачайте подходящий `.dmg` из Releases.
2. Откройте загруженный образ диска.
3. Перетащите **MorphoTerm.app** в папку **Applications**.
4. Запустите MorphoTerm из Applications или Launchpad.

### Если macOS блокирует приложение

Если сборка не подписана сертификатом Apple Developer ID, macOS может сообщить, что не удалось проверить разработчика.

Используйте стандартный способ macOS:

1. Откройте **System Settings → Privacy & Security**.
2. Найдите сообщение о заблокированном MorphoTerm.
3. Нажмите **Open Anyway**.
4. Подтвердите запуск приложения.

Также можно нажать правой кнопкой мыши на **MorphoTerm.app**, выбрать **Open** и подтвердить запуск.

Не отключайте Gatekeeper целиком.

### Быстрый старт

1. Нажмите **Session** в верхней панели.
2. Выберите SSH и заполните Host, Port и Username.
3. Выберите авторизацию Password или SSH Key.
4. Сохраните сессию и подключитесь.
5. Используйте вкладки и меню **Split** для работы с несколькими терминалами.

### Безопасность

MorphoTerm использует ограниченную архитектуру Electron:

- Renderer не имеет прямого доступа к Node.js.
- Включены изоляция контекста и Chromium sandbox.
- IPC-операции проходят через ограниченный preload API.
- SSH-пароли и passphrase ключей шифруются с помощью `safeStorage` и macOS Keychain.
- Приватные SSH-ключи читаются локально и не копируются в хранилище приложения.

Подключайтесь только к доверенным серверам. В текущей версии ещё нет отдельного интерфейса проверки и сохранения SSH host key fingerprint.

### Обновление

MorphoTerm пока не обновляется автоматически.

Чтобы установить новую версию:

1. Закройте MorphoTerm.
2. Скачайте новый DMG из Releases.
3. Замените существующий `MorphoTerm.app` в Applications.

Сохранённые сессии, настройки и макросы находятся в пользовательской директории macOS и обычно сохраняются после замены приложения.

### Удаление

Удалите `MorphoTerm.app` из папки Applications.

Пользовательские настройки можно оставить для будущей установки. Чтобы безопасно удалить сохранённые учётные данные, перед удалением приложения удалите сохранённые сессии через его интерфейс.

### Сообщить о проблеме

При создании Issue укажите:

- версию MorphoTerm;
- версию macOS;
- архитектуру Mac: `arm64` или `x86_64`;
- тип подключения: Local, SSH или SFTP;
- последовательность действий для воспроизведения проблемы;
- текст ошибки без конфиденциальной информации.

Никогда не публикуйте пароли, приватные ключи, токены, внутренние IP-адреса и конфиденциальные журналы.

### Статус проекта

MorphoTerm находится в активной разработке. Интерфейс, формат настроек и отдельные функции могут меняться между релизами. Поддержка дополнительных протоколов будет добавляться постепенно.

---

© 2026 MorphoTerm. All rights reserved.
