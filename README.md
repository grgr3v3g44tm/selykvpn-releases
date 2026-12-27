# Селюк VPN — Официальные релизы

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Android%20TV%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-B91226)](https://github.com/grgr3v3g44tm/selykvpn-releases/releases)

Официальный публичный репозиторий скомпилированных дистрибутивов, контрольных сумм SHA-256 и манифеста автообновлений [`manifest.json`](https://github.com/grgr3v3g44tm/selykvpn-releases/blob/main/manifest.json) для **Селюк VPN**:
- **Android & Android TV** (Kotlin + Jetpack Compose + Xray Core + VK TURN)
- **Windows x64** (Go + Wails + Svelte 5 + Xray Core + Wintun)
- **macOS Universal 2** (Apple Silicon + Intel)
- **Linux** (amd64 & arm64: `.deb`, `.rpm`, `.tar.gz`)

> Основной Telegram-бот и Mini App: [@selykvpn_bot](https://t.me/selykvpn_bot) (`https://tgapp.selykvpn.xyz`)

> Последнее обновление: `2026-12-27T13:42:43.129Z` *(файл генерируется автоматически при публикации релиза)*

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
