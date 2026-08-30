<!--
  Release-only README for the public MorphoTerm repository.
  Copy this file there as README.md together with assets/morphoterm-icon.png.
  Keep the version, feature list and release asset names in sync with
  package.json and the latest GitHub Release.
-->

# MorphoTerm

<p align="center">
  <img src="assets/morphoterm-icon.png" alt="MorphoTerm application icon" width="160">
</p>

[![Version](https://img.shields.io/badge/version-0.4.0-7c3aed)](https://github.com/bbwkk/MorphoTerm/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/bbwkk/MorphoTerm/total)](https://github.com/bbwkk/MorphoTerm/releases)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-2563eb)](https://github.com/bbwkk/MorphoTerm/releases)
[![Source](https://img.shields.io/badge/source-private-gray)](#source-code)

**English** · [Русский](#русский)

MorphoTerm is a desktop workspace for local terminals, remote connections and
file management. It combines persistent tabs, split-screen layouts, saved
sessions, graphical remote desktops, quick commands and resource monitoring in
one application.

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

## Features in 0.4.0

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
- Telnet and plain FTP do not encrypt traffic. Prefer SSH/SFTP on untrusted
  networks.
- Browser sessions allow HTTPS addresses and HTTP loopback addresses only.
- SSH `known_hosts` verification is not implemented yet. Review this limitation
  before using MorphoTerm for production infrastructure.
- Never download MorphoTerm binaries from unofficial mirrors.

## Support MorphoTerm

If MorphoTerm is useful to you, you can support its continued development with
a donation on [Boosty](https://boosty.to/bbwk/donate).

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

## Возможности версии 0.4.0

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
- Telnet и обычный FTP не шифруют трафик. В недоверенных сетях используйте
  SSH/SFTP.
- Browser-сессии разрешают HTTPS-адреса и HTTP только на loopback-адресах.
- Проверка SSH-серверов через `known_hosts` пока не реализована. Учитывайте это
  перед использованием MorphoTerm в production-инфраструктуре.
- Не скачивайте сборки MorphoTerm с неофициальных зеркал.

## Поддержать MorphoTerm

Если MorphoTerm оказался вам полезен, вы можете поддержать дальнейшую
разработку пожертвованием на [Boosty](https://boosty.to/bbwk/donate).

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
