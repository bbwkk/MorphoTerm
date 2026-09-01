<!--
  Release-only README for the public MorphoTerm repository.
  Copy this file there as README.md together with assets/morphoterm-icon.png.
  Keep the version, feature list and release asset names in sync with
  package.json and the latest GitHub Release.
-->

<p align="center">
  <img src="assets/morphoterm-icon.png" alt="MorphoTerm application icon" width="160">
</p>

<h1 align="center">MorphoTerm</h1>

<p align="center">
  <strong>A cross-platform workspace for terminals, remote desktops and files.</strong>
</p>

<p align="center">
  <a href="https://github.com/bbwkk/MorphoTerm/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/bbwkk/MorphoTerm?include_prereleases&sort=semver&style=for-the-badge&label=release&color=7c3aed"></a>
  <a href="https://github.com/bbwkk/MorphoTerm/releases"><img alt="Total downloads" src="https://img.shields.io/github/downloads/bbwkk/MorphoTerm/total?style=for-the-badge&color=2563eb"></a>
  <a href="https://github.com/bbwkk/MorphoTerm/releases/latest"><img alt="Latest release date" src="https://img.shields.io/github/release-date/bbwkk/MorphoTerm?style=for-the-badge&color=0891b2"></a>
</p>

<p align="center">
  <a href="https://github.com/bbwkk/MorphoTerm/releases"><img alt="macOS" src="https://img.shields.io/badge/macOS-Apple_Silicon_%7C_Intel-111827?style=flat-square&logo=apple&logoColor=white"></a>
  <a href="https://github.com/bbwkk/MorphoTerm/releases"><img alt="Windows" src="https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows11&logoColor=white"></a>
  <a href="https://github.com/bbwkk/MorphoTerm/releases"><img alt="Linux" src="https://img.shields.io/badge/Linux-AppImage_%7C_DEB-FCC624?style=flat-square&logo=linux&logoColor=111827"></a>
  <img alt="Architectures" src="https://img.shields.io/badge/architectures-arm64_%7C_x64-475569?style=flat-square">
</p>

<p align="center">
  <img alt="Electron 43" src="https://img.shields.io/badge/Electron-43-47848F?style=flat-square&logo=electron&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white">
  <img alt="TypeScript 7" src="https://img.shields.io/badge/TypeScript-7-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Vite 8" src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white">
  <img alt="xterm.js" src="https://img.shields.io/badge/xterm.js-6-111827?style=flat-square">
</p>

<p align="center">
  <img alt="SSH" src="https://img.shields.io/badge/SSH-terminal-0f766e?style=flat-square&logo=gnubash&logoColor=white">
  <img alt="SFTP" src="https://img.shields.io/badge/SFTP-files-0284c7?style=flat-square">
  <img alt="RDP" src="https://img.shields.io/badge/RDP-desktop-2563eb?style=flat-square&logo=windows11&logoColor=white">
  <img alt="VNC" src="https://img.shields.io/badge/VNC-desktop-7c3aed?style=flat-square">
  <img alt="Serial" src="https://img.shields.io/badge/Serial-COM_%7C_TTY-b45309?style=flat-square">
  <img alt="Mosh" src="https://img.shields.io/badge/Mosh-mobile_shell-16a34a?style=flat-square">
</p>

<p align="center">
  <img alt="Telnet" src="https://img.shields.io/badge/Telnet-terminal-475569?style=flat-square">
  <img alt="FTP" src="https://img.shields.io/badge/FTP-files-475569?style=flat-square">
  <img alt="AWS S3" src="https://img.shields.io/badge/AWS_S3-browser-FF9900?style=flat-square&logo=amazons3&logoColor=white">
  <img alt="WSL" src="https://img.shields.io/badge/WSL-terminal-0f172a?style=flat-square&logo=linux&logoColor=white">
  <img alt="Browser" src="https://img.shields.io/badge/Browser-sandboxed-0891b2?style=flat-square">
  <img alt="Local files" src="https://img.shields.io/badge/Local_files-browser-334155?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/bbwkk/MorphoTerm/issues"><img alt="GitHub issues" src="https://img.shields.io/github/issues/bbwkk/MorphoTerm?style=flat-square&logo=github"></a>
  <img alt="Active development" src="https://img.shields.io/badge/status-active_development-16a34a?style=flat-square">
  <img alt="English and Russian" src="https://img.shields.io/badge/interface-English_%7C_Русский-f59e0b?style=flat-square">
  <img alt="Private source" src="https://img.shields.io/badge/source-private-64748b?style=flat-square&logo=github">
</p>

<p align="center">
  <a href="https://boosty.to/bbwk/donate"><img alt="Support MorphoTerm on Boosty" src="https://img.shields.io/badge/❤_Support_on_Boosty-f15f2c?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="#community-and-enterprise-editions">Community / Enterprise</a> ·
  <a href="#download">Download</a> ·
  <a href="#features-in-060">Features</a> ·
  <a href="#updates">Updates</a> ·
  <a href="#security-notes">Security</a> ·
  <a href="https://github.com/bbwkk/MorphoTerm/issues">Report an issue</a>
</p>

<p align="center"><strong>English</strong> · <a href="#русский">Русский</a></p>

MorphoTerm is a desktop workspace for local terminals, remote connections and
file management. It combines persistent tabs, split-screen layouts, saved
sessions, graphical remote desktops, quick commands and resource monitoring in
one application.

## Community and Enterprise editions

MorphoTerm uses a Freemium Open Core model. The Community Edition is free and
contains the complete day-to-day terminal and connection workflow. An offline
signed license activates Enterprise Edition without sending the key to an
activation server.

| Capability | Community Free | Enterprise |
| --- | ---: | ---: |
| Simultaneously open sessions | Up to 8 | Unlimited |
| Saved or active SSH tunnels | Up to 2 | Unlimited |
| Saved macros | Up to 4 | Unlimited |
| Company logo and welcome message | — | Included |
| Local-terminal startup script | — | Included |
| Password-free master deployment config | — | Included |

License keys are verified locally using a publisher public key. A successfully
activated key is encrypted by the operating system credential store before it
is saved. MorphoTerm never stores the signing private key in the application.

> This is the public distribution repository. It contains release binaries,
> release notes and issue tracking; the application source code is developed in
> a private repository.

## Download

Download the newest build from [GitHub Releases](https://github.com/bbwkk/MorphoTerm/releases/latest).

Choose the asset for your platform and CPU architecture:

| Platform | Asset | Notes |
| --- | --- | --- |
| macOS Apple Silicon | `MorphoTerm-<version>-arm64.dmg` | M1, M2, M3, M4 and newer Apple chips |
| macOS Intel | `MorphoTerm-<version>-x64.dmg` | Intel-based Macs |
| Windows installer | `MorphoTerm-<version>-x64-setup.exe` | Standard NSIS installer |
| Windows portable | `MorphoTerm-<version>-x64-portable.exe` | Runs without installation |
| Linux | `.AppImage` or `.deb` | Use the package available for your distribution |

An asset is available only when it is attached to the corresponding release.

## Installation

### macOS

1. Download the correct `.dmg` for `arm64` or `x64`.
2. Open the image and drag MorphoTerm into **Applications**.
3. Launch MorphoTerm from **Applications**.

Development builds may not be notarized. If macOS blocks the first launch,
right-click MorphoTerm and choose **Open**, or allow it under **System Settings →
Privacy & Security**. Only bypass this warning for a file downloaded from this
repository.

### Windows

Download and run the NSIS installer, or use the portable executable. Windows
builds are produced on a Windows machine because MorphoTerm includes native
terminal modules.

### Linux

Install the `.deb` package through your package manager, or make the AppImage
executable and launch it:

```bash
chmod +x MorphoTerm-*.AppImage
./MorphoTerm-*.AppImage
```

## Updates

MorphoTerm checks official GitHub Releases after launch and periodically while
it is running. You can disable this under **Settings → General → Automatically
check for updates**, or start a manual check with **Check for Updates**.
Updates are downloaded only after confirmation. The Windows portable build
must be updated manually. Automatic checks use the stable channel by default.
Users who want preview builds can select **Settings → General → Update Channel
→ Pre-release builds**. The updater still offers only versions newer than the
installed version.

## Features in 0.6.0

<p>
  <img alt="MultiExec" src="https://img.shields.io/badge/MultiExec-synchronized_input-dc2626?style=flat-square">
  <img alt="SSH tunnels" src="https://img.shields.io/badge/SSH_tunnels-Local_%7C_Remote_%7C_SOCKS-0f766e?style=flat-square">
  <img alt="Terminal search" src="https://img.shields.io/badge/Terminal_search-Cmd%2FCtrl%2BF-2563eb?style=flat-square">
  <img alt="Session logs" src="https://img.shields.io/badge/Session_logs-ANSI_clean-7c3aed?style=flat-square">
  <img alt="AI assistant" src="https://img.shields.io/badge/AI-API_only-f59e0b?style=flat-square">
  <img alt="MCP server" src="https://img.shields.io/badge/MCP-local_HTTP-0f766e?style=flat-square">
</p>

- API-only AI assistant for OpenAI, Anthropic, Ollama HTTP API and custom
  OpenAI-compatible providers. MorphoTerm does not download model weights or
  run local inference.
- `Cmd+K` / `Ctrl+K` command generation inserts the result for review without
  executing it, while selected terminal errors can be explained from the
  context menu.
- Persistent independent chats with history, Markdown, highlighted code, and
  review-only insertion into the focused terminal. HTTP and tokenless access
  both require explicit opt-in in the provider settings.
- Resizable session, terminal and AI panels remember their visibility and
  widths. Visible terminals automatically refit while a divider is dragged.
- Provider, network and timeout failures are shown in the AI chat and always
  stop its loading indicator.
- Optional loopback-only MCP server protected by a bearer token for controlled
  access to sessions, macros, terminal buffers, SSH/SFTP and tunnels.
- The file sidebar reliably follows the focused session in split-screen mode.

- MultiExec synchronized input for open SSH and local terminals, with a red
  safety indicator while broadcasting is enabled.
- Visual SSH tunnel manager for local, remote and dynamic SOCKS forwarding.
- Terminal search with next/previous navigation using `Cmd+F` or `Ctrl+F`.
- Optional readable session logs with ANSI color sequences removed.

- First-launch setup, English/Russian localization and light/dark application themes.
- A welcome screen with local-terminal actions and six recent saved sessions.
- Configurable terminal typography, wrap mode and keyboard shortcuts.
- Native adaptive icon appearances on macOS Tahoe.
- Optional automatic update checks through official GitHub Releases.

- Local shells: `zsh`, `bash`, `sh`, PowerShell and `cmd`.
- SSH with password and RSA/ED25519/PEM key authentication.
- Standalone SFTP and the SFTP browser included with SSH sessions.
- Telnet and FTP sessions.
- RDP and VNC graphical sessions.
- Serial terminals with automatic port discovery.
- WSL sessions on Windows.
- Mosh sessions through a locally installed `mosh` client.
- Rsh sessions through a locally installed `rsh` client.
- XDMCP launch through the operating system's X server.
- Sandboxed Browser sessions.
- Local filesystem and AWS S3 browsers.
- File creation, deletion, upload and download operations.
- Persistent tabs and 1/2/3/4-pane split-screen layouts.
- Saved session folders and encrypted secrets using the operating system's
  secure storage.
- SSH CPU, RAM, disk, network and disk-I/O metrics.
- Quick-command macros and terminal themes.

XDMCP requires XQuartz on macOS, X.Org on Linux, or Xming/VcXsrv on Windows.
Rsh and XDMCP traffic is not encrypted; use them only on trusted networks.

## Additional requirements

- Mosh sessions require the `mosh` command to be installed and available in
  `PATH` on macOS or Linux.
- Rsh sessions require the `rsh` command to be installed and available in `PATH`.
- WSL sessions are available only on Windows with WSL installed.
- Remote services and cloud storage require credentials supplied by the user.

## Security notes

- Saved SSH passwords and key passphrases are protected by the operating
  system's secure storage instead of being stored as plaintext.
- AI API keys use the same OS-backed encrypted storage and are never exposed
  back to the renderer after saving. On Linux, MorphoTerm refuses to persist an
  API key when Electron can provide only the insecure `basic_text` backend.
- The optional MCP server listens only on `127.0.0.1`, validates localhost
  requests and requires its generated bearer token. Treat that token as a
  password because MCP tools can type commands and modify remote files.
- Telnet and plain FTP do not encrypt traffic. Prefer SSH/SFTP on untrusted
  networks.
- Browser sessions allow HTTPS addresses and HTTP loopback addresses only.
- SSH `known_hosts` verification is not implemented yet. Review this limitation
  before using MorphoTerm for production infrastructure.
- Never download MorphoTerm binaries from unofficial mirrors.

## Feedback and bug reports

Please use [GitHub Issues](https://github.com/bbwkk/MorphoTerm/issues). Include:

- MorphoTerm version;
- operating system and CPU architecture;
- protocol involved;
- reproduction steps;
- relevant logs with passwords, keys, access tokens and server addresses
  removed.

## Source code

MorphoTerm is currently developed as closed-source software. This repository is
used only to distribute official builds and collect feedback. Binary
dependencies retain their respective third-party licenses.

---

## Русский

MorphoTerm — десктопное рабочее пространство для локальных терминалов,
удалённых подключений и управления файлами. Приложение объединяет постоянные
вкладки, split-screen, сохранённые сессии, графические удалённые рабочие столы,
быстрые команды и мониторинг ресурсов.

## Community и Enterprise

MorphoTerm распространяется по модели Freemium Open Core. Бесплатная редакция
Community содержит основной рабочий процесс терминала и подключений. Подписанный
лицензионный ключ активирует Enterprise полностью офлайн, без отправки ключа на
сервер активации.

| Возможность | Community Free | Enterprise |
| --- | ---: | ---: |
| Одновременно открытые сессии | До 8 | Без ограничений |
| Сохранённые или активные SSH-туннели | До 2 | Без ограничений |
| Сохранённые макросы | До 4 | Без ограничений |
| Логотип компании и текст приветствия | — | Включено |
| Стартовый скрипт локального терминала | — | Включено |
| Master-конфиг без паролей для развёртывания | — | Включено |

Лицензия проверяется локально встроенным публичным ключом. После успешной
активации ключ шифруется системным хранилищем учётных данных. Приватный ключ
подписи никогда не входит в приложение.

> Это публичный репозиторий для распространения приложения. Здесь публикуются
> готовые сборки, описания релизов и принимаются сообщения об ошибках. Исходный
> код разрабатывается в приватном репозитории.

## Скачать

Последняя версия находится в разделе [GitHub Releases](https://github.com/bbwkk/MorphoTerm/releases/latest).

Выберите файл для своей платформы и архитектуры:

| Платформа | Файл | Примечание |
| --- | --- | --- |
| macOS Apple Silicon | `MorphoTerm-<version>-arm64.dmg` | Mac с M1, M2, M3, M4 и более новыми Apple-чипами |
| macOS Intel | `MorphoTerm-<version>-x64.dmg` | Mac на базе Intel |
| Windows — установщик | `MorphoTerm-<version>-x64-setup.exe` | Обычный NSIS-установщик |
| Windows — portable | `MorphoTerm-<version>-x64-portable.exe` | Запуск без установки |
| Linux | `.AppImage` или `.deb` | Используйте доступный пакет для своего дистрибутива |

Файл для конкретной платформы доступен только тогда, когда он приложен к
соответствующему релизу.

## Установка

### macOS

1. Скачайте `.dmg` для архитектуры `arm64` или `x64`.
2. Откройте образ и перетащите MorphoTerm в папку **Applications**.
3. Запустите MorphoTerm из **Applications**.

Тестовые сборки могут быть не нотаризованы Apple. Если macOS блокирует первый
запуск, нажмите правой кнопкой на MorphoTerm и выберите **Open / Открыть** либо
разрешите запуск в **System Settings → Privacy & Security**. Обходите это
предупреждение только для файла, скачанного из данного репозитория.

### Windows

Скачайте и запустите NSIS-установщик либо используйте portable-версию. Сборки
для Windows создаются непосредственно на Windows-машине, поскольку MorphoTerm
содержит нативные терминальные модули.

### Linux

Установите `.deb` через пакетный менеджер либо выдайте AppImage право на запуск:

```bash
chmod +x MorphoTerm-*.AppImage
./MorphoTerm-*.AppImage
```

## Обновления

После запуска MorphoTerm периодически проверяет официальные GitHub Releases.
Проверку можно отключить в **Настройки → Основные → Автоматически проверять
обновления** или запустить вручную кнопкой **Проверить обновления**. Загрузка
начинается только после подтверждения пользователя. Portable-сборку Windows
необходимо обновлять вручную. По умолчанию используется стабильный канал.
Для получения тестовых сборок выберите **Настройки → Основные → Канал
обновлений → Предварительные версии**. Даже в этом канале предлагаются только
версии новее установленной.

## Возможности версии 0.6.0

<p>
  <img alt="MultiExec" src="https://img.shields.io/badge/MultiExec-synchronized_input-dc2626?style=flat-square">
  <img alt="SSH-туннели" src="https://img.shields.io/badge/SSH_tunnels-Local_%7C_Remote_%7C_SOCKS-0f766e?style=flat-square">
  <img alt="Поиск в терминале" src="https://img.shields.io/badge/Terminal_search-Cmd%2FCtrl%2BF-2563eb?style=flat-square">
  <img alt="Логи сессий" src="https://img.shields.io/badge/Session_logs-ANSI_clean-7c3aed?style=flat-square">
  <img alt="ИИ-помощник" src="https://img.shields.io/badge/AI-API_only-f59e0b?style=flat-square">
  <img alt="MCP-сервер" src="https://img.shields.io/badge/MCP-local_HTTP-0f766e?style=flat-square">
</p>

- ИИ-помощник для OpenAI, Anthropic, HTTP API Ollama и произвольных
  OpenAI-совместимых провайдеров. MorphoTerm не скачивает веса моделей и не
  запускает локальный инференс.
- Генерация команд через `Cmd+K` / `Ctrl+K` вставляет результат для проверки,
  но не выполняет его; выделенные ошибки можно объяснить через контекстное меню.
- Независимые ИИ-чаты с постоянной историей, Markdown, подсветкой кода и
  безопасной вставкой в активный терминал. HTTP и доступ без токена включаются
  только явно в настройках провайдера.
- Левая, терминальная и AI-панели изменяются перетаскиванием границ;
  их видимость и ширина восстанавливаются после перезапуска.
- Ошибки провайдера, сети и таймауты видны в AI-чате и всегда снимают
  индикатор ожидания.
- Опциональный MCP-сервер только на loopback, защищённый bearer-токеном, для
  сессий, макросов, терминальных буферов, SSH/SFTP и туннелей.
- Файловая панель в split-screen надёжно следует за выбранной сессией.

- MultiExec для синхронного ввода в открытые SSH- и локальные терминалы с
  красной индикацией активного режима.
- Визуальный менеджер локальных, удалённых и динамических SOCKS-туннелей SSH.
- Поиск по терминалу с переходом между совпадениями через `Cmd+F` или `Ctrl+F`.
- Опциональные читаемые логи с удалением цветовых ANSI-последовательностей.

- Настройка при первом запуске, русский/английский и светлая/тёмная темы.
- Приветственный экран с запуском локального терминала и 6 недавними сессиями.
- Настройка типографики терминала, переноса строк и горячих клавиш.
- Нативные адаптивные варианты иконки для macOS Tahoe.
- Отключаемая автоматическая проверка обновлений через официальные GitHub Releases.

- Локальные оболочки: `zsh`, `bash`, `sh`, PowerShell и `cmd`.
- SSH-аутентификация по паролю и ключам RSA/ED25519/PEM.
- Отдельные SFTP-сессии и SFTP-браузер внутри SSH-сессий.
- Подключения Telnet и FTP.
- Графические сессии RDP и VNC.
- Serial-терминалы с автоматическим поиском портов.
- WSL-сессии на Windows.
- Mosh через локально установленный клиент `mosh`.
- Rsh через локально установленный клиент `rsh`.
- Запуск XDMCP через системный X-сервер.
- Изолированные Browser-сессии.
- Браузеры локальной файловой системы и AWS S3.
- Создание, удаление, загрузка и скачивание файлов.
- Постоянные вкладки и split-screen на 1/2/3/4 области.
- Папки сохранённых сессий и шифрование секретов средствами операционной
  системы.
- SSH-метрики CPU, RAM, дисков, сети и дискового I/O.
- Макросы быстрых команд и темы терминала.

Для XDMCP необходим XQuartz в macOS, X.Org в Linux или Xming/VcXsrv в Windows.
Rsh и XDMCP не шифруют трафик; используйте их только в доверенных сетях.

## Дополнительные требования

- Для Mosh требуется команда `mosh`, установленная и доступная в `PATH` на
  macOS или Linux.
- Для Rsh требуется команда `rsh`, доступная в `PATH`.
- WSL доступен только на Windows с установленным Windows Subsystem for Linux.
- Для удалённых сервисов и облачных хранилищ пользователь должен предоставить
  собственные данные подключения.

## Безопасность

- Сохранённые SSH-пароли и passphrase ключей защищаются безопасным хранилищем
  операционной системы и не записываются открытым текстом.
- API-ключи ИИ используют то же зашифрованное хранилище ОС и после сохранения
  не передаются обратно в Renderer. В Linux MorphoTerm откажется сохранять ключ,
  если Electron предоставляет только небезопасный backend `basic_text`.
- Опциональный MCP-сервер слушает только `127.0.0.1`, проверяет localhost-запросы
  и требует сгенерированный bearer-токен. Храните его как пароль: MCP-инструменты
  могут вводить команды и изменять удалённые файлы.
- Telnet и обычный FTP не шифруют трафик. В недоверенных сетях используйте
  SSH/SFTP.
- Browser-сессии разрешают HTTPS-адреса и HTTP только на loopback-адресах.
- Проверка SSH-серверов через `known_hosts` пока не реализована. Учитывайте это
  перед использованием MorphoTerm в production-инфраструктуре.
- Не скачивайте сборки MorphoTerm с неофициальных зеркал.

## Обратная связь и ошибки

Используйте [GitHub Issues](https://github.com/bbwkk/MorphoTerm/issues). Укажите:

- версию MorphoTerm;
- операционную систему и архитектуру процессора;
- используемый протокол;
- шаги воспроизведения;
- относящиеся к проблеме логи без паролей, ключей, токенов и адресов серверов.

## Исходный код

Сейчас MorphoTerm разрабатывается как приложение с закрытым исходным кодом.
Этот репозиторий используется только для публикации официальных сборок и сбора
обратной связи. На бинарные зависимости распространяются их собственные
лицензии.
