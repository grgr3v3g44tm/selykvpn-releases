# Селюк VPN — Официальные релизы

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Android%20TV%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-B91226)](https://github.com/grgr3v3g44tm/selykvpn-releases/releases)

Официальный публичный репозиторий скомпилированных дистрибутивов, контрольных сумм SHA-256 и манифеста автообновлений [`manifest.json`](https://github.com/grgr3v3g44tm/selykvpn-releases/blob/main/manifest.json) для **Селюк VPN**:
- **Android & Android TV** (Kotlin + Jetpack Compose + Xray Core + VK TURN)
- **Windows x64** (Go + Wails + Svelte 5 + Xray Core + Wintun)
- **macOS Universal 2** (Apple Silicon + Intel)
- **Linux** (amd64 & arm64: `.deb`, `.rpm`, `.tar.gz`)

> Основной Telegram-бот и Mini App: [@selykvpn_bot](https://t.me/selykvpn_bot) (`https://tgapp.selykvpn.xyz`)

> Последнее обновление: `2027-01-01T20:58:55.069Z` *(файл генерируется автоматически при публикации релиза)*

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

## 💻 Desktop: Windows, macOS и Linux — `v1.5.43` (сборка `55`)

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
- **Версия**: `v1.5.43` (сборка `55`)
- **Страница релиза**: [`linux-v1.5.43`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/linux-v1.5.43)

| Пакет | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 |
|---|---|---|---|
| **amd64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.43-amd64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.43-amd64.deb?v=55) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.43/SelykVPN-Setup-1.5.43-amd64.deb) | `fc405a9d4b4942b01741860375e308302a37e4faa8130f3478d340c151aad5fe` |
| **amd64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.43-x86_64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.43-x86_64.rpm?v=55) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.43/SelykVPN-Setup-1.5.43-x86_64.rpm) | `a533cbb22501d204ddbb1dcf51bf54f776f4b01982d41568df9b4e3e92e7d145` |
| **amd64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.43-amd64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.43-amd64.tar.gz?v=55) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.43/SelykVPN-Linux-1.5.43-amd64.tar.gz) | `4517abc52a3e42592a98c1d20ba015f44705cdab1f5e512c0f9c7d101a8d41f4` |
| **arm64** — Debian / Ubuntu (.deb) | [`SelykVPN-Setup-1.5.43-arm64.deb`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.43-arm64.deb?v=55) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.43/SelykVPN-Setup-1.5.43-arm64.deb) | `c8d1d9aa351f053cd584349177be9da06704df056670da3fd7a1bdf2a4f71ec9` |
| **arm64** — Fedora / RHEL (.rpm) | [`SelykVPN-Setup-1.5.43-aarch64.rpm`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.43-aarch64.rpm?v=55) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.43/SelykVPN-Setup-1.5.43-aarch64.rpm) | `972563b6828ed9af105fe43b9c6ed815f9c2ad56b204dacc5795420229e1fdb7` |
| **arm64** — Портативный архив (.tar.gz) | [`SelykVPN-Linux-1.5.43-arm64.tar.gz`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Linux-1.5.43-arm64.tar.gz?v=55) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.43/SelykVPN-Linux-1.5.43-arm64.tar.gz) | `53602478462d1d4e71487083f4195357e770692dd6dcb7c8f4f33aa2ff4af270` |

Файл контрольных сумм: [`SHA256SUMS-linux.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/linux-v1.5.43/SHA256SUMS-linux.txt)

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
