# Селюк VPN — Официальные релизы

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Android%20TV%20%7C%20Windows%20%7C%20macOS-B91226)](https://github.com/grgr3v3g44tm/selykvpn-releases/releases)

Официальный публичный репозиторий скомпилированных дистрибутивов, контрольных сумм SHA-256 и манифеста автообновлений [`manifest.json`](https://github.com/grgr3v3g44tm/selykvpn-releases/blob/main/manifest.json) для **Селюк VPN**:
- **Android & Android TV** (Kotlin + Jetpack Compose + Xray Core + VK TURN)
- **Windows x64** (Go + Wails + Svelte 5 + Xray Core + Wintun)
- **macOS Universal 2** (Apple Silicon + Intel)

> Основной Telegram-бот и Mini App: [@selykvpn_bot](https://t.me/selykvpn_bot) (`https://tgapp.selykvpn.xyz`)

> Последнее обновление: `2026-12-23T11:49:25.173Z` *(файл генерируется автоматически при публикации релиза)*

---

## 📱 Android и Android TV — `v2.1.16` (сборка `20116`)

- **Минимальные требования**: Android 7.0+ (API 24), смартфоны, планшеты, Android TV и Google TV
- **Страница релиза**: [`android-v2.1.16`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/android-v2.1.16)

| Архитектура | CDN (основная ссылка) | GitHub Releases (резерв) | SHA-256 | VirusTotal |
|---|---|---|---|---|
| **ARM64-v8a** *(рекомендуется)* | [`selykvpn-2.1.16-arm64-v8a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.16-arm64-v8a.apk?v=20116) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.16/selykvpn-2.1.16-arm64-v8a.apk) | `55fc4c900fd2399a5162ead619704dca6d16a14f85af3d12b91af5767433d8da` | [Отчёт](https://www.virustotal.com/gui/file/55fc4c900fd2399a5162ead619704dca6d16a14f85af3d12b91af5767433d8da) |
| **Universal** *(все CPU / Android TV)* | [`selykvpn-2.1.16-universal.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.16-universal.apk?v=20116) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.16/selykvpn-2.1.16-universal.apk) | `3b0e587d55b0df8fa092743ca3e4926eb6491ef068011495dfc5b1cee63d05ef` | [Отчёт](https://www.virustotal.com/gui/file/3b0e587d55b0df8fa092743ca3e4926eb6491ef068011495dfc5b1cee63d05ef) |
| **ARMeabi-v7a** *(32-bit ARM)* | [`selykvpn-2.1.16-armeabi-v7a.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.16-armeabi-v7a.apk?v=20116) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.16/selykvpn-2.1.16-armeabi-v7a.apk) | `fae84ea07794fd34270851ca1a8c29866902ffce2ef8d2e439ceebe44ff0d2b1` | [Отчёт](https://www.virustotal.com/gui/file/fae84ea07794fd34270851ca1a8c29866902ffce2ef8d2e439ceebe44ff0d2b1) |
| **x86_64** *(эмуляторы / ChromeOS)* | [`selykvpn-2.1.16-x86_64.apk`](https://cdn-1.selykvpn.xyz/apps/selykvpn-2.1.16-x86_64.apk?v=20116) | [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.16/selykvpn-2.1.16-x86_64.apk) | `7a10780a9406d3ff9992317ebc69530d52b006022de9738b2d2797f8760dcdad` | [Отчёт](https://www.virustotal.com/gui/file/7a10780a9406d3ff9992317ebc69530d52b006022de9738b2d2797f8760dcdad) |

Файл контрольных сумм: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/android-v2.1.16/SHA256SUMS.txt)

---

## 💻 Desktop: Windows и macOS — `v1.5.31` (сборка `43`)

### Windows 10 / 11 (x64)
- **Версия**: `v1.5.31` (сборка `43`)
- **Страница релиза**: [`windows-v1.5.31`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/windows-v1.5.31)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.31.exe`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.31.exe?v=43)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.31/SelykVPN-Setup-1.5.31.exe)
- **SHA-256**: `33a741a60b4ab2e878046c9f046e310aeae3741b0e136382e3f27920268acf25`
- **Контрольные суммы**: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.31/SHA256SUMS.txt) · [VirusTotal](https://www.virustotal.com/gui/file/33a741a60b4ab2e878046c9f046e310aeae3741b0e136382e3f27920268acf25)

### macOS (Universal 2: Apple Silicon и Intel)
- **Версия**: `v1.5.31` (сборка `43`)
- **Страница релиза**: [`macos-v1.5.31`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/macos-v1.5.31)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.31.pkg`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.31.pkg?v=43)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.31/SelykVPN-Setup-1.5.31.pkg)
- **SHA-256**: `9bdb6f966d4e70473d39fe19664422fb3d5c5a4717d16925f1a94d69075c4379`
- **Контрольные суммы**: [`SHA256SUMS-macos.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.31/SHA256SUMS-macos.txt)

---

## 🔄 Манифест автообновлений и проверка целостности

Актуальные метаданные с контрольными суммами SHA-256 для клиентов публикуются в:
- **CDN**: `https://cdn-1.selykvpn.xyz/apps/manifest.json`
- **GitHub Raw**: `https://raw.githubusercontent.com/grgr3v3g44tm/selykvpn-releases/main/manifest.json`

Проверка скачанного файла перед установкой:
```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
shasum -a 256 SelykVPN-Setup-1.5.31.pkg
```
```powershell
# Windows PowerShell
Get-FileHash .\SelykVPN-Setup-1.5.31.exe -Algorithm SHA256
```
