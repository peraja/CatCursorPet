<div align="center">

# 🐾 Cat Cursor Pet (ID / EN)

**Bahasa Indonesia** | **English**

[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D6?style=flat-square&logo=windows&logoColor=white)](#download--platform)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20M1--M4-000000?style=flat-square&logo=apple&logoColor=white)](#download--platform)
[![Linux](https://img.shields.io/badge/Linux-x64%20(GTK%2FX11)-FCC624?style=flat-square&logo=linux&logoColor=black)](#download--platform)
[![Rust](https://img.shields.io/badge/Rust-Native-DEA584?style=flat-square&logo=rust&logoColor=black)](#fitur-utama--features)
[![Language](https://img.shields.io/badge/Language-ID%20%7C%20EN-22c55e?style=flat-square)](#opsi-bahasa--language-option)
[![Release](https://img.shields.io/github/v/release/peraja/CatCursorPet?style=flat-square&color=3b82f6)](https://github.com/peraja/CatCursorPet/releases/latest)

</div>

<p align="center">
  <img src="docs/demo.gif" alt="Cat Cursor Pet — Live 3D Demo" width="760" />
</p>

| 12 Kucing 3D Prosedural / 12 Procedural 3D Cats | Panel Kontrol (ID) | Quick Control Panel (EN) |
| :---: | :---: | :---: |
| <img src="docs/preview.png" alt="12 Procedural 3D Cats" width="440" /> | <img src="docs/panel-id.png" alt="Panel Kontrol Bahasa Indonesia" width="210" /> | <img src="docs/panel-en.png" alt="Quick Control Panel English" width="210" /> |

**Cat Cursor Pet** adalah aplikasi desktop pet kucing 3D super ringan berbasis **Rust Native** untuk **Windows 10/11 (x64)**, **macOS Apple Silicon (M1–M4)**, dan **Linux (x64)**. Si meong 3D ini mengikuti kursor mouse secara mulus di multi-monitor, bisa bermain bola benang 3D, lengkap dengan **12 pilihan kucing 3D & klasik**, **opsi ganti bahasa `ID` / `EN`**, serta **fitur update langsung dari dalam aplikasi**!

---

## ⬇️ Download & Platform

Unduh rilis terbaru melalui halaman **[Releases](https://github.com/peraja/CatCursorPet/releases/latest)**:

| Platform | Paket / Package | Status | Cara Jalankan / Quick Start |
| :--- | :--- | :---: | :--- |
| **Windows 10 / 11 (x64)** | [`CatCursorPet-Windows-x64.zip`](https://github.com/peraja/CatCursorPet/releases/latest) | ✅ Tersedia | Ekstrak lalu klik dua kali **`CatCursorPet.exe`** (pastikan `WebView2Loader.dll` tetap satu folder) |
| **macOS Apple Silicon (M1–M4)** | [`CatCursorPet-macOS-M4.dmg`](https://github.com/peraja/CatCursorPet/releases/latest) | ✅ Tersedia | Buka `.dmg` → seret **`CatCursorPet.app`** ke folder **Applications** |
| **Linux (x64)** | [`CatCursorPet-Linux-x64.tar.gz`](https://github.com/peraja/CatCursorPet/releases/latest) | ✅ Tersedia | Ekstrak lalu jalankan **`./CatCursorPet`** (`libwebkit2gtk-4.1-0` & `libayatana-appindicator3-1`) |

> 💡 **Catatan untuk macOS (M1–M4):**
> - **Bahasa Indonesia:** Saat pertama kali dibuka, klik kanan `CatCursorPet.app` → **Open** (atau *System Settings → Privacy & Security → Open Anyway*), lalu aktifkan izin **Accessibility** (*System Settings → Privacy & Security → Accessibility → CatCursorPet*) agar klik global, scroll trackpad, dan pintasan `Ctrl + 1..9` berfungsi penuh.
> - **English:** On first launch, right-click `CatCursorPet.app` → **Open**, then grant **Accessibility** permission once (*System Settings → Privacy & Security → Accessibility → CatCursorPet*) to enable global clicks, trackpad scrolling, and `Ctrl + 1..9` hotkeys.

---

## 🌐 Opsi Bahasa / Language Option

Cukup **1 aplikasi** untuk semua bahasa!
- Klik tombol **`ID`** atau **`EN`** di pojok kanan atas **Panel Kontrol Cepat**.
- Seluruh antarmuka (**Panel Kontrol**, **Menu System Tray / Menu Bar**, **Tooltip**, **Label Monitor**, dan **Notifikasi Toast**) langsung berubah seketika dan otomatis tersimpan.

---

## ✨ Fitur Utama / Features

- **12 Kucing 3D & Klasik**:
  - **6 Kucing 3D Baru**: *Kitsune 2 Ekor*, *Mochi Lipat*, *Belang Tiga*, *Ragdoll Lebat*, *BSH Gembul*, *Kucing Galaksi*
  - **6 Warna Klasik**: *Hitam*, *Oren*, *Putih*, *Abu*, *Krem*, *Tuxedo*
- **Ringan & Responsif (Rust Native)**: Tanpa perlu install runtime tambahan di Windows 10/11 maupun macOS.
- **Mode Aktivitas**: *Ikuti kursor / Follow*, *Jalan-jalan / Roam*, dan *Tidur Zzz / Sleep Zzz*.
- **Interaktif**: Bola benang 3D yang bisa ditarik, suara kucing, reaksi klik & scroll, dukungan multi-monitor, serta dukungan model `.vrm`.
- **Update Langsung di Aplikasi (In-App Updater)**: Cek dan pasang pembaruan langsung lewat tombol **`Cek Update` / `Check Update`** di Panel Kontrol (terhubung ke GitHub Releases untuk Windows, macOS, & Linux).

---

## ⌨️ Pintasan Keyboard Global (`Ctrl + 1..9`)

- `Ctrl + 1` — Meow!
- `Ctrl + 2` — Dengkur / Purr
- `Ctrl + 3` — Pusing / Dizzy
- `Ctrl + 4` — Regang / Stretch
- `Ctrl + 5` — Lempar bola wol / Toss yarn
- `Ctrl + 6` — Ganti warna bulu / Next coat
- `Ctrl + 7` — Ganti mode (Ikuti kursor / Jalan-jalan / Tidur)
- `Ctrl + 8` — Loading
- `Ctrl + 9` — Tampilkan / Sembunyikan kucing
