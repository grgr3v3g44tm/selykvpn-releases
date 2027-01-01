# Селюк VPN — Официальные релизы

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Android%20TV%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-B91226)](https://github.com/grgr3v3g44tm/selykvpn-releases/releases)

Официальный публичный репозиторий скомпилированных дистрибутивов, контрольных сумм SHA-256 и манифеста автообновлений [`manifest.json`](https://github.com/grgr3v3g44tm/selykvpn-releases/blob/main/manifest.json) для **Селюк VPN**:
- **Android & Android TV** (Kotlin + Jetpack Compose + Xray Core + VK TURN)
- **Windows x64** (Go + Wails + Svelte 5 + Xray Core + Wintun)
- **macOS Universal 2** (Apple Silicon + Intel)
- **Linux** (amd64 & arm64: `.deb`, `.rpm`, `.tar.gz`)

> Основной Telegram-бот и Mini App: [@selykvpn_bot](https://t.me/selykvpn_bot) (`https://tgapp.selykvpn.xyz`)

> Последнее обновление: `2027-01-01T20:46:27.660Z` *(файл генерируется автоматически при публикации релиза)*

---

## 📱 Android и Android TV — `v2.1.23` (сборка `20123`)

- **Минимальные требования**: Android 8.0+ (API 26), смартфоны, планшеты, Android TV и Google TV
- **Страница релиза**: [`android-v2.1.23`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/android-v2.1.23)

| Архитектура | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 | VirusTotal |
|---|---|---|---|---|
| **ARM64-v8a** *(рекомендуется)* | [`selykvpn-2.1.23-arm64-v8a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.23-arm64-v8a.apk) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.23/selykvpn-2.1.23-arm64-v8a.apk) | `6955da83fcb488fe4aef6521740f8b9ae91674736d93bae46aa477030c2bea4f` | [Отчёт](https://www.virustotal.com/gui/file/6955da83fcb488fe4aef6521740f8b9ae91674736d93bae46aa477030c2bea4f) |
| **Universal** *(все CPU / Android TV)* | [`selykvpn-2.1.23-universal.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.23-universal.apk) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.23/selykvpn-2.1.23-universal.apk) | `a2c4df54798613da1f50fe24786d557933aa82029230f974a4dbb7db67415c0f` | [Отчёт](https://www.virustotal.com/gui/file/a2c4df54798613da1f50fe24786d557933aa82029230f974a4dbb7db67415c0f) |
| **ARMeabi-v7a** *(32-bit ARM)* | [`selykvpn-2.1.23-armeabi-v7a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.23-armeabi-v7a.apk) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.23/selykvpn-2.1.23-armeabi-v7a.apk) | `082cf2a32417db7b177595564ee2bafe612afbd6ef8590ccc2061c6fda092f4c` | [Отчёт](https://www.virustotal.com/gui/file/082cf2a32417db7b177595564ee2bafe612afbd6ef8590ccc2061c6fda092f4c) |
| **x86_64** *(эмуляторы / ChromeOS)* | [`selykvpn-2.1.23-x86_64.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.23-x86_64.apk) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.23/selykvpn-2.1.23-x86_64.apk) | `405082bddc6e8db79b8c9ea7bcbe424e0fe34287af3fe082adc08215deb0fd0c` | [Отчёт](https://www.virustotal.com/gui/file/405082bddc6e8db79b8c9ea7bcbe424e0fe34287af3fe082adc08215deb0fd0c) |

Файл контрольных сумм: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.23/SHA256SUMS.txt)

---

## 💻 Desktop: Windows, macOS и Linux

### Windows 10 / 11 (x64)
- **Версия**: `v1.5.43` (сборка `55`)
- **Страница релиза**: [`windows-v1.5.43`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/windows-v1.5.43)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.43.exe`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.43.exe?v=55)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.43/SelykVPN-Setup-1.5.43.exe)
- **SHA-256**: `be294ee898fce5e821100f2af318c2d09426aeaa317bf66f434f702aff79cfd4`
- **Контрольные суммы**: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.43/SHA256SUMS.txt) · [VirusTotal](https://www.virustotal.com/gui/file/be294ee898fce5e821100f2af318c2d09426aeaa317bf66f434f702aff79cfd4)

### macOS (Universal 2: Apple Silicon и Intel)
- **Версия**: `v1.5.43` (сборка `55`)
- **Страница релиза**: [`macos-v1.5.43`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/macos-v1.5.43)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.43.pkg`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.43.pkg?v=55)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.43/SelykVPN-Setup-1.5.43.pkg)
- **SHA-256**: `0ef21b83bb7d20355d72f05648dd4f5eaa5e2dd01fb02faf72a3871c9e4ee535`
- **Контрольные суммы**: [`SHA256SUMS-macos.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.43/SHA256SUMS-macos.txt)

### Linux (amd64 и arm64)
- **Версия**: `v1.5.42` (сборка `54`)
- **Страница релиза**: [`linux-v1.5.42`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/linux-v1.5.42)

| Пакет | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 |
|---|---|---|---|
| **amd64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.42-amd64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.42-amd64.deb?v=54) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.42/SelykVPN-Setup-1.5.42-amd64.deb) | `f3e6105e951bdb797e3c44047cccc6d84e1cf0809f19cf590f5aaff1209133f3` |
| **amd64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.42-x86_64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.42-x86_64.rpm?v=54) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.42/SelykVPN-Setup-1.5.42-x86_64.rpm) | `0b45043411cc9e7f84b4f2dfbdad0698f37e07b0df1cd50b05e2cf247669e20d` |
| **amd64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.42-amd64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.42-amd64.tar.gz?v=54) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.42/SelykVPN-Linux-1.5.42-amd64.tar.gz) | `285fa45a3a9d381db3b5cf748642b89fbb3f62bc00090ed40c4781e0ecc3d208` |
| **arm64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.42-arm64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.42-arm64.deb?v=54) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.42/SelykVPN-Setup-1.5.42-arm64.deb) | `721c39abd27c29a284b2f695252d478991231a6b06bc6a8d271921c710e933e9` |
| **arm64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.42-aarch64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.42-aarch64.rpm?v=54) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.42/SelykVPN-Setup-1.5.42-aarch64.rpm) | `f75d32112450d2f1b82bf183fb720b09e1ea4170d7066b5476b6d60a83186d48` |
| **arm64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.42-arm64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.42-arm64.tar.gz?v=54) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.42/SelykVPN-Linux-1.5.42-arm64.tar.gz) | `f6097b53ea8eb65d8b2048d04c1080091aee5d0a60789751130cda32ca205076` |

Файл контрольных сумм: [`SHA256SUMS-linux.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.42/SHA256SUMS-linux.txt)

---

## 🔄 Манифест автообновлений и проверка целостности

Актуальные метаданные с контрольными суммами SHA-256 для клиентов публикуются в:
- **CDN**: `https://cdn-1.selykvpn.xyz/apps/manifest.json`
- **GitHub Raw**: `https://raw.githubusercontent.com/grgr3v3g44tm/selykvpn-releases/main/manifest.json`

Проверка скачанного файла перед установкой:
```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
shasum -a 256 SelykVPN-Setup-1.5.43.pkg
```
```powershell
# Windows PowerShell
Get-FileHash .\SelykVPN-Setup-1.5.43.exe -Algorithm SHA256
```
