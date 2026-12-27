# Селюк VPN — Официальные релизы

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Android%20TV%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-B91226)](https://github.com/grgr3v3g44tm/selykvpn-releases/releases)

Официальный публичный репозиторий скомпилированных дистрибутивов, контрольных сумм SHA-256 и манифеста автообновлений [`manifest.json`](https://github.com/grgr3v3g44tm/selykvpn-releases/blob/main/manifest.json) для **Селюк VPN**:
- **Android & Android TV** (Kotlin + Jetpack Compose + Xray Core + VK TURN)
- **Windows x64** (Go + Wails + Svelte 5 + Xray Core + Wintun)
- **macOS Universal 2** (Apple Silicon + Intel)
- **Linux** (amd64 & arm64: `.deb`, `.rpm`, `.tar.gz`)

> Основной Telegram-бот и Mini App: [@selykvpn_bot](https://t.me/selykvpn_bot) (`https://tgapp.selykvpn.xyz`)

> Последнее обновление: `2026-12-27T14:20:04.320Z` *(файл генерируется автоматически при публикации релиза)*

---

## 📱 Android и Android TV — `v2.1.19` (сборка `20119`)

- **Минимальные требования**: Android 7.0+ (API 24), смартфоны, планшеты, Android TV и Google TV
- **Страница релиза**: [`android-v2.1.19`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/android-v2.1.19)

| Архитектура | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 | VirusTotal |
|---|---|---|---|---|
| **ARM64-v8a** *(рекомендуется)* | [`selykvpn-2.1.19-arm64-v8a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.19-arm64-v8a.apk?v=20119) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.19/selykvpn-2.1.19-arm64-v8a.apk) | `f1b4f885b852e7b40d6f22540ab133cf3b2afe6a53306d8266b665e1db4fbd5e` | [Отчёт](https://www.virustotal.com/gui/file/f1b4f885b852e7b40d6f22540ab133cf3b2afe6a53306d8266b665e1db4fbd5e) |
| **Universal** *(все CPU / Android TV)* | [`selykvpn-2.1.19-universal.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.19-universal.apk?v=20119) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.19/selykvpn-2.1.19-universal.apk) | `93aa260e8f03fa2144f967badc04092feebfe8bc7e07f6e03b84a9b6d5808aed` | [Отчёт](https://www.virustotal.com/gui/file/93aa260e8f03fa2144f967badc04092feebfe8bc7e07f6e03b84a9b6d5808aed) |
| **ARMeabi-v7a** *(32-bit ARM)* | [`selykvpn-2.1.19-armeabi-v7a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.19-armeabi-v7a.apk?v=20119) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.19/selykvpn-2.1.19-armeabi-v7a.apk) | `3972c3db7364df5c4eac8dfad29bb34585d4b62cec0fe04dc4ffbc1094c7b5d2` | [Отчёт](https://www.virustotal.com/gui/file/3972c3db7364df5c4eac8dfad29bb34585d4b62cec0fe04dc4ffbc1094c7b5d2) |
| **x86_64** *(эмуляторы / ChromeOS)* | [`selykvpn-2.1.19-x86_64.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.19-x86_64.apk?v=20119) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.19/selykvpn-2.1.19-x86_64.apk) | `5a2520879e967b8a8503847dda94ff812cbea3b9e0978a5c751593a9ec4bf70c` | [Отчёт](https://www.virustotal.com/gui/file/5a2520879e967b8a8503847dda94ff812cbea3b9e0978a5c751593a9ec4bf70c) |

Файл контрольных сумм: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.19/SHA256SUMS.txt)

---

## 💻 Desktop: Windows, macOS и Linux — `v1.5.38` (сборка `50`)

### Windows 10 / 11 (x64)
- **Версия**: `v1.5.38` (сборка `50`)
- **Страница релиза**: [`windows-v1.5.38`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/windows-v1.5.38)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.38.exe`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.38.exe?v=50)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.38/SelykVPN-Setup-1.5.38.exe)
- **SHA-256**: `cabf9e3ea46dd11ba157b5830b1bb9adb20884d9d5a65c7940d52710a59a2cdb`
- **Контрольные суммы**: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.38/SHA256SUMS.txt) · [VirusTotal](https://www.virustotal.com/gui/file/cabf9e3ea46dd11ba157b5830b1bb9adb20884d9d5a65c7940d52710a59a2cdb)

### macOS (Universal 2: Apple Silicon и Intel)
- **Версия**: `v1.5.38` (сборка `50`)
- **Страница релиза**: [`macos-v1.5.38`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/macos-v1.5.38)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.38.pkg`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.38.pkg?v=50)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.38/SelykVPN-Setup-1.5.38.pkg)
- **SHA-256**: `8ada293e95def8fcf18dfd55218edd0c5406a953a61d2e86f4f091233d06e536`
- **Контрольные суммы**: [`SHA256SUMS-macos.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.38/SHA256SUMS-macos.txt)

### Linux (amd64 и arm64)
- **Версия**: `v1.5.38` (сборка `50`)
- **Страница релиза**: [`linux-v1.5.38`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/linux-v1.5.38)

| Пакет | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 |
|---|---|---|---|
| **amd64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.38-amd64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.38-amd64.deb?v=50) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.38/SelykVPN-Setup-1.5.38-amd64.deb) | `f0b2f081be3aa8c1328cad97e107d21d4797d5e882e4d9a77d7142dcd214fd05` |
| **amd64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.38-x86_64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.38-x86_64.rpm?v=50) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.38/SelykVPN-Setup-1.5.38-x86_64.rpm) | `2a2c56ea689bf03c5b77ebc5261d107e85805b2fa83b050e753ab57719e68e64` |
| **amd64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.38-amd64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.38-amd64.tar.gz?v=50) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.38/SelykVPN-Linux-1.5.38-amd64.tar.gz) | `aecedddd93a2e45d24cc50d446a24dfe63fa2cf97144ba886c20e893c832d9a7` |
| **arm64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.38-arm64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.38-arm64.deb?v=50) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.38/SelykVPN-Setup-1.5.38-arm64.deb) | `81eea107cc8b5efaac1cfbd0b357e2b342d27e1b3a27866a8a095ca228fb2f2e` |
| **arm64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.38-aarch64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.38-aarch64.rpm?v=50) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.38/SelykVPN-Setup-1.5.38-aarch64.rpm) | `1130c5ed443c667d03c2f74f18872e5ea7a155069028df496d1d9704c2444b80` |
| **arm64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.38-arm64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.38-arm64.tar.gz?v=50) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.38/SelykVPN-Linux-1.5.38-arm64.tar.gz) | `4fd120e27ed27f1ebf3b7afc32ed62e8736a77c23c533b17214f9bbab126e22d` |

Файл контрольных сумм: [`SHA256SUMS-linux.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.38/SHA256SUMS-linux.txt)

---

## 🔄 Манифест автообновлений и проверка целостности

Актуальные метаданные с контрольными суммами SHA-256 для клиентов публикуются в:
- **CDN**: `https://cdn-1.selykvpn.xyz/apps/manifest.json`
- **GitHub Raw**: `https://raw.githubusercontent.com/grgr3v3g44tm/selykvpn-releases/main/manifest.json`

Проверка скачанного файла перед установкой:
```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
shasum -a 256 SelykVPN-Setup-1.5.38.pkg
```
```powershell
# Windows PowerShell
Get-FileHash .\SelykVPN-Setup-1.5.38.exe -Algorithm SHA256
```
