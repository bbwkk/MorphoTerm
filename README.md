# MorphoTerm

[![Version](https://img.shields.io/badge/version-0.3.0-7c3aed)](https://github.com/bbwkk/MorphoTerm/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/bbwkk/MorphoTerm/total)](https://github.com/bbwkk/MorphoTerm/releases)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-2563eb)](https://github.com/bbwkk/MorphoTerm/releases)
[![Source](https://img.shields.io/badge/source-private-gray)](#source-code)

**English** · [Русский](#русский)

MorphoTerm is a desktop workspace for local terminals, remote connections and
file management. It combines persistent tabs, split-screen layouts, saved
sessions, graphical remote desktops, quick commands and resource monitoring in
one application.

> This is the public distribution repository. It contains release binaries,
> release notes and issue tracking;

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

## Features in 0.3.0

- Local shells: `zsh`, `bash`, `sh`, PowerShell and `cmd`.
- SSH with password and RSA/ED25519/PEM key authentication.
- Standalone SFTP and the SFTP browser included with SSH sessions.
- Telnet and FTP sessions.
- RDP and VNC graphical sessions.
- Serial terminals with automatic port discovery.
- WSL sessions on Windows.
- Mosh sessions through a locally installed `mosh` client.
- Sandboxed Browser sessions.
- Local filesystem and AWS S3 browsers.
- File creation, deletion, upload and download operations.
- Persistent tabs and 1/2/3/4-pane split-screen layouts.
- Saved session folders and encrypted secrets using the operating system's
  secure storage.
- SSH CPU, RAM, disk, network and disk-I/O metrics.
- Quick-command macros and terminal themes.

Rsh and Xdmcp are visible as planned protocol placeholders and are not yet
implemented.

## Additional requirements

- Mosh sessions require the `mosh` command to be installed and available in
  `PATH` on macOS or Linux.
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

## Возможности версии 0.3.0

- Локальные оболочки: `zsh`, `bash`, `sh`, PowerShell и `cmd`.
- SSH-аутентификация по паролю и ключам RSA/ED25519/PEM.
- Отдельные SFTP-сессии и SFTP-браузер внутри SSH-сессий.
- Подключения Telnet и FTP.
- Графические сессии RDP и VNC.
- Serial-терминалы с автоматическим поиском портов.
- WSL-сессии на Windows.
- Mosh через локально установленный клиент `mosh`.
- Изолированные Browser-сессии.
- Браузеры локальной файловой системы и AWS S3.
- Создание, удаление, загрузка и скачивание файлов.
- Постоянные вкладки и split-screen на 1/2/3/4 области.
- Папки сохранённых сессий и шифрование секретов средствами операционной
  системы.
- SSH-метрики CPU, RAM, дисков, сети и дискового I/O.
- Макросы быстрых команд и темы терминала.

Rsh и Xdmcp отображаются как запланированные протоколы, но пока не реализованы.

## Дополнительные требования

- Для Mosh требуется команда `mosh`, установленная и доступная в `PATH` на
  macOS или Linux.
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
