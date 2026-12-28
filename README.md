# Селюк VPN — Официальные релизы

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Android%20TV%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-B91226)](https://github.com/grgr3v3g44tm/selykvpn-releases/releases)

Официальный публичный репозиторий скомпилированных дистрибутивов, контрольных сумм SHA-256 и манифеста автообновлений [`manifest.json`](https://github.com/grgr3v3g44tm/selykvpn-releases/blob/main/manifest.json) для **Селюк VPN**:
- **Android & Android TV** (Kotlin + Jetpack Compose + Xray Core + VK TURN)
- **Windows x64** (Go + Wails + Svelte 5 + Xray Core + Wintun)
- **macOS Universal 2** (Apple Silicon + Intel)
- **Linux** (amd64 & arm64: `.deb`, `.rpm`, `.tar.gz`)

> Основной Telegram-бот и Mini App: [@selykvpn_bot](https://t.me/selykvpn_bot) (`https://tgapp.selykvpn.xyz`)

> Последнее обновление: `2026-12-28T16:58:52.808Z` *(файл генерируется автоматически при публикации релиза)*

---

## 📱 Android и Android TV — `v2.1.21` (сборка `20121`)

- **Минимальные требования**: Android 7.0+ (API 24), смартфоны, планшеты, Android TV и Google TV
- **Страница релиза**: [`android-v2.1.21`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/android-v2.1.21)

| Архитектура | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 | VirusTotal |
|---|---|---|---|---|
| **ARM64-v8a** *(рекомендуется)* | [`selykvpn-2.1.21-arm64-v8a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.21-arm64-v8a.apk?v=20121) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.21/selykvpn-2.1.21-arm64-v8a.apk) | `b74e6a8f956686cca4ac437202f65ee58f2983b16d28d73ca8167f88866b52f8` | [Отчёт](https://www.virustotal.com/gui/file/b74e6a8f956686cca4ac437202f65ee58f2983b16d28d73ca8167f88866b52f8) |
| **Universal** *(все CPU / Android TV)* | [`selykvpn-2.1.21-universal.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.21-universal.apk?v=20121) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.21/selykvpn-2.1.21-universal.apk) | `7eb189b2243ef08ef37db1a36765138da92455183f47c1d220df7becc9f8463e` | [Отчёт](https://www.virustotal.com/gui/file/7eb189b2243ef08ef37db1a36765138da92455183f47c1d220df7becc9f8463e) |
| **ARMeabi-v7a** *(32-bit ARM)* | [`selykvpn-2.1.21-armeabi-v7a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.21-armeabi-v7a.apk?v=20121) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.21/selykvpn-2.1.21-armeabi-v7a.apk) | `16dd84b4b45837b0894215c4f5acd00c27490cba5b0dbdc9b1ff54cb3339e374` | [Отчёт](https://www.virustotal.com/gui/file/16dd84b4b45837b0894215c4f5acd00c27490cba5b0dbdc9b1ff54cb3339e374) |
| **x86_64** *(эмуляторы / ChromeOS)* | [`selykvpn-2.1.21-x86_64.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.21-x86_64.apk?v=20121) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.21/selykvpn-2.1.21-x86_64.apk) | `7c5ec921dd205481013da42d0f24508e56d97b66d8de944ea79ebf0389ea7ad1` | [Отчёт](https://www.virustotal.com/gui/file/7c5ec921dd205481013da42d0f24508e56d97b66d8de944ea79ebf0389ea7ad1) |

Файл контрольных сумм: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.21/SHA256SUMS.txt)

---

## 💻 Desktop: Windows, macOS и Linux — `v1.5.40` (сборка `52`)

### Windows 10 / 11 (x64)
- **Версия**: `v1.5.40` (сборка `52`)
- **Страница релиза**: [`windows-v1.5.40`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/windows-v1.5.40)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.40.exe`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.40.exe?v=52)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.40/SelykVPN-Setup-1.5.40.exe)
- **SHA-256**: `cfad237dd8d26dff1d488258b984c3f59e3a3ac9121942f060bd9cf78dcc8a24`
- **Контрольные суммы**: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.40/SHA256SUMS.txt) · [VirusTotal](https://www.virustotal.com/gui/file/cfad237dd8d26dff1d488258b984c3f59e3a3ac9121942f060bd9cf78dcc8a24)

### macOS (Universal 2: Apple Silicon и Intel)
- **Версия**: `v1.5.40` (сборка `52`)
- **Страница релиза**: [`macos-v1.5.40`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/macos-v1.5.40)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.40.pkg`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.40.pkg?v=52)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.40/SelykVPN-Setup-1.5.40.pkg)
- **SHA-256**: `955b959380f1adce32ee598e718f4e7be233ed349f0506e132b5223a6aeff0b3`
- **Контрольные суммы**: [`SHA256SUMS-macos.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.40/SHA256SUMS-macos.txt)

### Linux (amd64 и arm64)
- **Версия**: `v1.5.40` (сборка `52`)
- **Страница релиза**: [`linux-v1.5.40`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/linux-v1.5.40)

| Пакет | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 |
|---|---|---|---|
| **amd64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.40-amd64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.40-amd64.deb?v=52) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.40/SelykVPN-Setup-1.5.40-amd64.deb) | `27a03a8858de024795b5b1490b36efdcc50d4b7ec10380387f45860c5049f7d8` |
| **amd64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.40-x86_64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.40-x86_64.rpm?v=52) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.40/SelykVPN-Setup-1.5.40-x86_64.rpm) | `560a8e5795787521041a948d8bfd1285ff47251345b42b39aef118148cfd1c1b` |
| **amd64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.40-amd64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.40-amd64.tar.gz?v=52) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.40/SelykVPN-Linux-1.5.40-amd64.tar.gz) | `9f5f159e5857f928ada9ae75777fb249ef1833df46fa272f84975b425eb57fae` |
| **arm64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.40-arm64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.40-arm64.deb?v=52) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.40/SelykVPN-Setup-1.5.40-arm64.deb) | `9e0a1a58f2829d08073f9e7068562770709937b0aa848e55f2fbd86e7a0306b6` |
| **arm64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.40-aarch64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.40-aarch64.rpm?v=52) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.40/SelykVPN-Setup-1.5.40-aarch64.rpm) | `2804e1f483375449b558678a2c76e4aa440aad83a3cc7e903ab209c0858330d9` |
| **arm64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.40-arm64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.40-arm64.tar.gz?v=52) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.40/SelykVPN-Linux-1.5.40-arm64.tar.gz) | `9690d5093c4eee678ac6fe41cb8e2c98b5507d9f0f83e5925b858c9a6ce80a91` |

Файл контрольных сумм: [`SHA256SUMS-linux.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.40/SHA256SUMS-linux.txt)

---

## 🔄 Манифест автообновлений и проверка целостности

Актуальные метаданные с контрольными суммами SHA-256 для клиентов публикуются в:
- **CDN**: `https://cdn-1.selykvpn.xyz/apps/manifest.json`
- **GitHub Raw**: `https://raw.githubusercontent.com/grgr3v3g44tm/selykvpn-releases/main/manifest.json`

Проверка скачанного файла перед установкой:
```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
shasum -a 256 SelykVPN-Setup-1.5.40.pkg
```
```powershell
# Windows PowerShell
Get-FileHash .\SelykVPN-Setup-1.5.40.exe -Algorithm SHA256
```
