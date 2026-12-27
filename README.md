# Селюк VPN — Официальные релизы

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Android%20TV%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-B91226)](https://github.com/grgr3v3g44tm/selykvpn-releases/releases)

Официальный публичный репозиторий скомпилированных дистрибутивов, контрольных сумм SHA-256 и манифеста автообновлений [`manifest.json`](https://github.com/grgr3v3g44tm/selykvpn-releases/blob/main/manifest.json) для **Селюк VPN**:
- **Android & Android TV** (Kotlin + Jetpack Compose + Xray Core + VK TURN)
- **Windows x64** (Go + Wails + Svelte 5 + Xray Core + Wintun)
- **macOS Universal 2** (Apple Silicon + Intel)
- **Linux** (amd64 & arm64: `.deb`, `.rpm`, `.tar.gz`)

> Основной Telegram-бот и Mini App: [@selykvpn_bot](https://t.me/selykvpn_bot) (`https://tgapp.selykvpn.xyz`)

> Последнее обновление: `2026-12-27T13:39:15.192Z` *(файл генерируется автоматически при публикации релиза)*

---

## 📱 Android и Android TV — `v2.1.18` (сборка `20118`)

- **Минимальные требования**: Android 7.0+ (API 24), смартфоны, планшеты, Android TV и Google TV
- **Страница релиза**: [`android-v2.1.18`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/android-v2.1.18)

| Архитектура | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 | VirusTotal |
|---|---|---|---|---|
| **ARM64-v8a** *(рекомендуется)* | [`selykvpn-2.1.18-arm64-v8a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.18-arm64-v8a.apk?v=20118) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.18/selykvpn-2.1.18-arm64-v8a.apk) | `b1b61b5ac7be8bfcd12f9378af0dca92b894b73ec758fea8469087dac86ceef8` | [Отчёт](https://www.virustotal.com/gui/file/b1b61b5ac7be8bfcd12f9378af0dca92b894b73ec758fea8469087dac86ceef8) |
| **Universal** *(все CPU / Android TV)* | [`selykvpn-2.1.18-universal.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.18-universal.apk?v=20118) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.18/selykvpn-2.1.18-universal.apk) | `fb350c459e9aba1d1245a5bd0c07966696a1c04d357d3c637248a97f29b4da08` | [Отчёт](https://www.virustotal.com/gui/file/fb350c459e9aba1d1245a5bd0c07966696a1c04d357d3c637248a97f29b4da08) |
| **ARMeabi-v7a** *(32-bit ARM)* | [`selykvpn-2.1.18-armeabi-v7a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.18-armeabi-v7a.apk?v=20118) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.18/selykvpn-2.1.18-armeabi-v7a.apk) | `eda5af1d9336ee86412027b0dca2ccb36a12f1da3db689321a074e18a5f28524` | [Отчёт](https://www.virustotal.com/gui/file/eda5af1d9336ee86412027b0dca2ccb36a12f1da3db689321a074e18a5f28524) |
| **x86_64** *(эмуляторы / ChromeOS)* | [`selykvpn-2.1.18-x86_64.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.18-x86_64.apk?v=20118) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.18/selykvpn-2.1.18-x86_64.apk) | `7a4cd62d3da2c97a3c5fccec58002a6fbd3a3cd3856f199aaf84217cebad68b0` | [Отчёт](https://www.virustotal.com/gui/file/7a4cd62d3da2c97a3c5fccec58002a6fbd3a3cd3856f199aaf84217cebad68b0) |

Файл контрольных сумм: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.18/SHA256SUMS.txt)

---

## 💻 Desktop: Windows, macOS и Linux

### Windows 10 / 11 (x64)
- **Версия**: `v1.5.37` (сборка `49`)
- **Страница релиза**: [`windows-v1.5.37`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/windows-v1.5.37)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.37.exe`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.37.exe?v=49)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.37/SelykVPN-Setup-1.5.37.exe)
- **SHA-256**: `c75fabcecc000a54b4d7aa3cbbe9216a8b2de25ea6780d9e8424d61ee02dbd92`
- **Контрольные суммы**: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.37/SHA256SUMS.txt) · [VirusTotal](https://www.virustotal.com/gui/file/c75fabcecc000a54b4d7aa3cbbe9216a8b2de25ea6780d9e8424d61ee02dbd92)

### macOS (Universal 2: Apple Silicon и Intel)
- **Версия**: `v1.5.37` (сборка `49`)
- **Страница релиза**: [`macos-v1.5.37`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/macos-v1.5.37)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.37.pkg`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.37.pkg?v=49)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.37/SelykVPN-Setup-1.5.37.pkg)
- **SHA-256**: `cd7f0a7ddaa84affc3b62afcab41a4ec3d965dc44f230e367f057fdf5bb3a9fe`
- **Контрольные суммы**: [`SHA256SUMS-macos.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.37/SHA256SUMS-macos.txt)

### Linux (amd64 и arm64)
- **Версия**: `v1.5.35` (сборка `47`)
- **Страница релиза**: [`linux-v1.5.35`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/linux-v1.5.35)

| Пакет | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 |
|---|---|---|---|
| **amd64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.35-amd64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.35-amd64.deb?v=47) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.35/SelykVPN-Setup-1.5.35-amd64.deb) | `64475acfce9c6a9c105424838ac8a5b56ec0059228cea82a386519b0d294e75b` |
| **amd64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.35-x86_64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.35-x86_64.rpm?v=47) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.35/SelykVPN-Setup-1.5.35-x86_64.rpm) | `565c163367c4d9aad9d156dc620fbbf7f0c5efba5b254208861537192017cb95` |
| **amd64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.35-amd64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.35-amd64.tar.gz?v=47) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.35/SelykVPN-Linux-1.5.35-amd64.tar.gz) | `77426d161d60af67570bd4caeb970610df55fa7e79073ac328b5d3b3b4280291` |
| **arm64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.35-arm64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.35-arm64.deb?v=47) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.35/SelykVPN-Setup-1.5.35-arm64.deb) | `16073b1bb77effe82bb80311c107208b33fb0e612a87ff8e7e4b7b9acd400184` |
| **arm64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.35-aarch64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.35-aarch64.rpm?v=47) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.35/SelykVPN-Setup-1.5.35-aarch64.rpm) | `38a6d4ff603d5ed01daf65cd14d1b35c5570f5d018ae18556343aaa0fb9cea8d` |
| **arm64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.35-arm64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.35-arm64.tar.gz?v=47) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.35/SelykVPN-Linux-1.5.35-arm64.tar.gz) | `11e0f5a617475c705d1d9430fdabd4ab927c4076a46f7ebb92460d8dfde68b7a` |

Файл контрольных сумм: [`SHA256SUMS-linux.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.35/SHA256SUMS-linux.txt)

---

## 🔄 Манифест автообновлений и проверка целостности

Актуальные метаданные с контрольными суммами SHA-256 для клиентов публикуются в:
- **CDN**: `https://cdn-1.selykvpn.xyz/apps/manifest.json`
- **GitHub Raw**: `https://raw.githubusercontent.com/grgr3v3g44tm/selykvpn-releases/main/manifest.json`

Проверка скачанного файла перед установкой:
```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
shasum -a 256 SelykVPN-Setup-1.5.37.pkg
```
```powershell
# Windows PowerShell
Get-FileHash .\SelykVPN-Setup-1.5.37.exe -Algorithm SHA256
```
