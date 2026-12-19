# SpectraHub — Official Releases

[Русский](#русский) | [English](#english)

Official binary distribution repository for **SpectraHub** — the desktop launcher by **SpectraLabGames** for installing, updating, and launching games (including *VoxelEvolution*).

> **Note:** This repository contains **compiled release artifacts only** (installers, portable update archives, and checksums). Source code is maintained privately by SpectraLabGames.

- **Official Website:** https://spectralabgames.github.io
- **Downloads Page:** https://spectralabgames.github.io/downloads
- **Support & Feedback:** https://spectralabgames.github.io/support
- **Contact Email:** spectralabgames@gmail.com

---

## Русский

### О репозитории

Здесь публикуются официальные сборки **SpectraHub** для Windows. Для удобного скачивания последней рекомендуемой версии лучше всего использовать страницу загрузок на официальном сайте: [spectralabgames.github.io/downloads](https://spectralabgames.github.io/downloads).

### Состав каждого релиза

В разделе **Releases** к каждой версии прикрепляются:

| Файл | Назначение |
| :--- | :--- |
| `SpectraHub-<версия>-Setup.exe` | **Основной установщик Windows (64-bit).** Полностью автономный — все необходимые компоненты для работы лаунчера уже вшиты внутрь, отдельно устанавливать .NET не требуется. |
| `SpectraHub-<версия>-win-x64.zip` | **Портативный архив.** Используется самим лаунчером для тихого фонового самообновления, а также подходит для ручного запуска без установки. |
| `checksums.txt` | **Контрольные суммы SHA-256** для проверки целостности и подлинности скачанных файлов. |

*(Дополнительно в этом репозитории могут публиковаться служебные пакеты рантаймов с тегом `runtime-*`, которые SpectraHub скачивает автоматически при установке игр.)*

### Системные требования

- **ОС:** Windows 10 / Windows 11 (64-bit, `x64`)
- **Дополнительное ПО:** не требуется (лаунчер автономен)
- **Доступ в интернет:** для загрузки игр, обновлений и облачной синхронизации Spectra Account (установленные игры можно запускать в автономном режиме)

### Каналы обновлений

- **Stable (Release)** — проверенные стабильные версии, рекомендуемые всем игрокам.
- **Beta / Pre-release** (`-beta`, `-rc*`) — предварительные сборки с новыми функциями для тестирования. В настройках SpectraHub можно свободно переключать канал обновлений.

### Проверка контрольной суммы (SHA-256)

Чтобы убедиться, что файл не повреждён и не был подменён, выполните в PowerShell:

```powershell
Get-FileHash .\SpectraHub-<версия>-Setup.exe -Algorithm SHA256
```

Сравните полученный хэш со значением из файла `checksums.txt` в соответствующем релизе.

### Поддержка

Если вы нашли ошибку или хотите предложить улучшение, напишите через форму на сайте [spectralabgames.github.io/support](https://spectralabgames.github.io/support), через раздел «Написать разработчику» внутри SpectraHub или на почту **spectralabgames@gmail.com**.

---

## English

### About This Repository

This repository hosts official compiled releases of **SpectraHub** for Windows. For the simplest download experience, visit the official downloads page: [spectralabgames.github.io/downloads](https://spectralabgames.github.io/downloads).

### Release Artifacts

Each release in the **Releases** section includes:

| File | Description |
| :--- | :--- |
| `SpectraHub-<version>-Setup.exe` | **Primary Windows Installer (64-bit).** Fully self-contained — all required runtime components for the launcher are bundled; no separate .NET installation is needed. |
| `SpectraHub-<version>-win-x64.zip` | **Portable Archive.** Used internally by SpectraHub for silent background self-updates, and available for portable manual use. |
| `checksums.txt` | **SHA-256 checksums** to verify file integrity and authenticity. |

*(Auxiliary runtime packages tagged `runtime-*` may also be hosted here and are fetched automatically by SpectraHub when installing games.)*

### System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit, `x64`)
- **Dependencies:** None required for the launcher (self-contained)
- **Internet:** Required for downloading games, updates, and Spectra Account cloud sync (installed games support offline launch)

### Release Channels

- **Stable (Release)** — tested builds recommended for all players.
- **Beta / Pre-release** (`-beta`, `-rc*`) — early builds for testing upcoming features. You can switch update channels directly in SpectraHub settings.

### Verifying Checksums (SHA-256)

Run the following command in PowerShell and compare the output with `checksums.txt`:

```powershell
Get-FileHash .\SpectraHub-<version>-Setup.exe -Algorithm SHA256
```

### Support & Feedback

Found a bug or have a suggestion? Reach out via [spectralabgames.github.io/support](https://spectralabgames.github.io/support), the built-in feedback dialog in SpectraHub, or email **spectralabgames@gmail.com**.

---

© 2026 SpectraLabGames. All rights reserved. See [LICENSE](LICENSE) for distribution and usage terms.
