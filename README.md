# Селюк VPN — Официальные релизы

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Android%20TV%20%7C%20Windows%20%7C%20macOS-B91226)](https://github.com/grgr3v3g44tm/selykvpn-releases/releases)

Официальный публичный репозиторий скомпилированных дистрибутивов, контрольных сумм SHA-256 и манифеста автообновлений [`manifest.json`](https://github.com/grgr3v3g44tm/selykvpn-releases/blob/main/manifest.json) для **Селюк VPN**:
- **Android & Android TV** (Kotlin + Jetpack Compose + Xray Core + VK TURN)
- **Windows x64** (Go + Wails + Svelte 5 + Xray Core + Wintun)
- **macOS Universal 2** (Apple Silicon + Intel)

> Основной Telegram-бот и Mini App: [@selykvpn_bot](https://t.me/selykvpn_bot) (`https://tgapp.selykvpn.xyz`)

> Последнее обновление: `2026-12-21T17:31:57.513Z` *(файл генерируется автоматически при публикации релиза)*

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

## 💻 Desktop: Windows и macOS — `v1.5.29` (сборка `41`)

### Windows 10 / 11 (x64)
- **Версия**: `v1.5.29` (сборка `41`)
- **Страница релиза**: [`windows-v1.5.29`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/windows-v1.5.29)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.29.exe`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.29.exe?v=41)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.29/SelykVPN-Setup-1.5.29.exe)
- **SHA-256**: `e1b694f219d3b05b74c6ad49298589d3c74b1672e94d7bde62a7993d4796983a`
- **Контрольные суммы**: [`SHA256SUMS.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/windows-v1.5.29/SHA256SUMS.txt) · [VirusTotal](https://www.virustotal.com/gui/file/e1b694f219d3b05b74c6ad49298589d3c74b1672e94d7bde62a7993d4796983a)

### macOS (Universal 2: Apple Silicon и Intel)
- **Версия**: `v1.5.29` (сборка `41`)
- **Страница релиза**: [`macos-v1.5.29`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/tag/macos-v1.5.29)
- **Установщик (CDN)**: [`SelykVPN-Setup-1.5.29.pkg`](https://cdn-1.selykvpn.xyz/apps/SelykVPN-Setup-1.5.29.pkg?v=41)
- **Резерв (GitHub)**: [Скачать с GitHub](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.29/SelykVPN-Setup-1.5.29.pkg)
- **SHA-256**: `8098624e3edd3904be98b764c4296571bf29f9674a1f79a14be6c5dd8c9e6dee`
- **Контрольные суммы**: [`SHA256SUMS-macos.txt`](https://github.com/grgr3v3g44tm/selykvpn-releases/releases/download/macos-v1.5.29/SHA256SUMS-macos.txt)

---

## 🔄 Манифест автообновлений и проверка целостности

Актуальные метаданные с контрольными суммами SHA-256 для клиентов публикуются в:
- **CDN**: `https://cdn-1.selykvpn.xyz/apps/manifest.json`
- **GitHub Raw**: `https://raw.githubusercontent.com/grgr3v3g44tm/selykvpn-releases/main/manifest.json`

Проверка скачанного файла перед установкой:
```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
shasum -a 256 SelykVPN-Setup-1.5.29.pkg
```
```powershell
# Windows PowerShell
Get-FileHash .\SelykVPN-Setup-1.5.29.exe -Algorithm SHA256
```
