# Селюк VPN — Официальные релизы

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Android%20TV%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-B91226)](https://github.com/grgr3v3g44tm/selykvpn-releases/releases)

Официальный публичный репозиторий скомпилированных дистрибутивов, контрольных сумм SHA-256 и манифеста автообновлений [`manifest.json`](https://github.com/grgr3v3g44tm/selykvpn-releases/blob/main/manifest.json) для **Селюк VPN**:
- **Android & Android TV** (Kotlin + Jetpack Compose + Xray Core + VK TURN)
- **Windows x64** (Go + Wails + Svelte 5 + Xray Core + Wintun)
- **macOS Universal 2** (Apple Silicon + Intel)
- **Linux** (amd64 & arm64: `.deb`, `.rpm`, `.tar.gz`)

> Основной Telegram-бот и Mini App: [@selykvpn_bot](https://t.me/selykvpn_bot) (`https://tgapp.selykvpn.xyz`)

> Последнее обновление: `2027-01-02T00:19:51.876Z` *(файл генерируется автоматически при публикации релиза)*

---

## 📱 Android и Android TV — `v2.1.24` (сборка `20124`)

- **Минимальные требования**: Android 8.0+ (API 26), смартфоны, планшеты, Android TV и Google TV
- **Страница релиза**: [`android-v2.1.24`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/android-v2.1.24)

| Архитектура | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 | VirusTotal |
|---|---|---|---|---|
| **ARM64-v8a** *(рекомендуется)* | [`selykvpn-2.1.24-arm64-v8a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.24-arm64-v8a.apk?v=20124) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.24/selykvpn-2.1.24-arm64-v8a.apk) | `7a57085f952c86fa49ef5e473f5febdbdddf22f654c863f83921acc52c8a6bd5` | [Отчёт](https://www.virustotal.com/gui/file/7a57085f952c86fa49ef5e473f5febdbdddf22f654c863f83921acc52c8a6bd5) |
| **Universal** *(все CPU / Android TV)* | [`selykvpn-2.1.24-universal.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.24-universal.apk?v=20124) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.24/selykvpn-2.1.24-universal.apk) | `8c39dd79dd1ddd5b08896befd7664e7e0a76437e415b5ae3f1b0979034cf6cca` | [Отчёт](https://www.virustotal.com/gui/file/8c39dd79dd1ddd5b08896befd7664e7e0a76437e415b5ae3f1b0979034cf6cca) |
| **ARMeabi-v7a** *(32-bit ARM)* | [`selykvpn-2.1.24-armeabi-v7a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.24-armeabi-v7a.apk?v=20124) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.24/selykvpn-2.1.24-armeabi-v7a.apk) | `8357371a7a5a9b421dfdee91b2d5d00a3882be43d752d8153ec56149480c8259` | [Отчёт](https://www.virustotal.com/gui/file/8357371a7a5a9b421dfdee91b2d5d00a3882be43d752d8153ec56149480c8259) |
| **x86_64** *(эмуляторы / ChromeOS)* | [`selykvpn-2.1.24-x86_64.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.24-x86_64.apk?v=20124) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.24/selykvpn-2.1.24-x86_64.apk) | `44b3f0203c458c87fd2b49d374feb026177c9236625bd35949f081b5462b6177` | [Отчёт](https://www.virustotal.com/gui/file/44b3f0203c458c87fd2b49d374feb026177c9236625bd35949f081b5462b6177) |

Файл контрольных сумм: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.24/SHA256SUMS.txt)

---

## 💻 Desktop: Windows, macOS и Linux — `v1.5.44` (сборка `56`)

### Windows 10 / 11 (x64)
- **Версия**: `v1.5.44` (сборка `56`)
- **Страница релиза**: [`windows-v1.5.44`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/windows-v1.5.44)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.44.exe`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.44.exe?v=56)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.44/SelykVPN-Setup-1.5.44.exe)
- **SHA-256**: `41fe017ac18cde1f181f26cdb194b9f1b94c6c7aebb522185e41222fc84db1bb`
- **Контрольные суммы**: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.44/SHA256SUMS.txt) · [VirusTotal](https://www.virustotal.com/gui/file/41fe017ac18cde1f181f26cdb194b9f1b94c6c7aebb522185e41222fc84db1bb)

### macOS (Universal 2: Apple Silicon и Intel)
- **Версия**: `v1.5.44` (сборка `56`)
- **Страница релиза**: [`macos-v1.5.44`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/macos-v1.5.44)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.44.pkg`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.44.pkg?v=56)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.44/SelykVPN-Setup-1.5.44.pkg)
- **SHA-256**: `09a6843b3bc416464e3ca6dd2bfe83ddc6960c0d016ab8886b6c7d1a2e58797d`
- **Контрольные суммы**: [`SHA256SUMS-macos.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.44/SHA256SUMS-macos.txt)

### Linux (amd64 и arm64)
- **Версия**: `v1.5.44` (сборка `56`)
- **Страница релиза**: [`linux-v1.5.44`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/linux-v1.5.44)

| Пакет | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 |
|---|---|---|---|
| **amd64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.44-amd64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.44-amd64.deb?v=56) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.44/SelykVPN-Setup-1.5.44-amd64.deb) | `2b45f72d751b3f451d580d750a844635f8e349de143bd9ec58af836477b6a718` |
| **amd64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.44-x86_64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.44-x86_64.rpm?v=56) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.44/SelykVPN-Setup-1.5.44-x86_64.rpm) | `bee3c98f08c981f8f69e7fa9f5e4a87731aeda8bc3e54be246d74ee327802c8b` |
| **amd64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.44-amd64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.44-amd64.tar.gz?v=56) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.44/SelykVPN-Linux-1.5.44-amd64.tar.gz) | `73939c4922eebb51c0c650d2d7a6a4a2120384a8ac77ef3748a20a78eea313b2` |
| **arm64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.44-arm64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.44-arm64.deb?v=56) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.44/SelykVPN-Setup-1.5.44-arm64.deb) | `5550b18f230468ce3e91e60149bc923902b934e99bacbf23d01ef7964df7d31e` |
| **arm64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.44-aarch64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.44-aarch64.rpm?v=56) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.44/SelykVPN-Setup-1.5.44-aarch64.rpm) | `f5ffa81bb093cc3165ef6f16abf3965bde42c6757fe345e5a56d8e66ff3cedea` |
| **arm64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.44-arm64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.44-arm64.tar.gz?v=56) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.44/SelykVPN-Linux-1.5.44-arm64.tar.gz) | `ee7d960bfff2fee5bd9d5b33965f337fa98f218fb7570051b7efe900d9ac32a6` |

Файл контрольных сумм: [`SHA256SUMS-linux.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.44/SHA256SUMS-linux.txt)

---

## 🔄 Манифест автообновлений и проверка целостности

Актуальные метаданные с контрольными суммами SHA-256 для клиентов публикуются в:
- **CDN**: `https://cdn-1.selykvpn.xyz/apps/manifest.json`
- **GitHub Raw**: `https://raw.githubusercontent.com/grgr3v3g44tm/selykvpn-releases/main/manifest.json`

Проверка скачанного файла перед установкой:
```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
shasum -a 256 SelykVPN-Setup-1.5.44.pkg
```
```powershell
# Windows PowerShell
Get-FileHash .\SelykVPN-Setup-1.5.44.exe -Algorithm SHA256
```
