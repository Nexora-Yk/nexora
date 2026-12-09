# Nexora

**Pengelola banyak akun dalam satu aplikasi Android** — login banyak akun layanan AI, pesan, dan sosial media dalam satu tempat, masing-masing dengan sesi web yang terisolasi.

Nexora adalah fork dari [multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager) (lisensi Apache-2.0) yang dikembangkan ulang untuk pengguna Indonesia oleh [Nexora Paper](https://lynk.id/nexorapaper).

## Fitur

- **Banyak akun, satu aplikasi** — tiap akun punya sesi WebView terisolasi (cookie & penyimpanan terpisah), jadi bisa login beberapa akun layanan yang sama sekaligus.
- **Provider bawaan**: Muse, ChatGPT, Claude, Meta AI, Grok, Perplexity, Copilot, Poe, DeepSeek, WhatsApp & WhatsApp Bisnis (WhatsApp Web), Telegram, Instagram, Facebook, TikTok, X, ChatGPT·Dot, situs custom, dan agen API/CLI.
- **Impor cookie** untuk layanan yang memblokir login di WebView (mis. login Google) — tempel cookie dari browser yang sudah login.
- **Proxy & zona waktu per akun** — atur rute dan zona waktu yang dilihat situs untuk tiap akun, lengkap dengan tombol "Tes & cek IP".
- **Sinkronisasi terenkripsi** AES-256-GCM antarperangkat dan cadangan berkas terenkripsi.
- **Grup chat multi-akun** — tanya beberapa akun AI sekaligus dalam satu grup.
- **Antarmuka Bahasa Indonesia**, tema "Simpel" bawaan (Teal Violet, Pixel Pastel, Kertas Ceria tersedia di menu Tampilan).

## Unduh

APK siap instal ada di halaman **[Releases](../../releases)**. Unduh `nexora-v2.1.apk` lalu instal di Android 7.0+ (API 24, arm64). Instal menimpa versi lama — akun dan sesi tetap tersimpan.

## Catatan penting

- Kanal Muse bawaan proyek asal adalah hasil rekayasa balik tidak resmi dan bisa berhenti bekerja sewaktu-waktu; mode WebView tersedia sebagai cadangan.
- Cookie impor setara token sesi — jaga seperti kata sandi, jangan bagikan ke siapa pun.
- WhatsApp memakai WhatsApp Web per slot akun (maks. 4 perangkat tertaut per nomor); notifikasi dan panggilan tetap paling baik di aplikasi resmi.
- Beberapa layanan (Instagram/Facebook/TikTok/X) kadang meminta verifikasi tambahan di WebView — gunakan impor cookie bila login terhalang.

## Komunitas

- Grup Telegram: https://t.me/+266Q0t8zab04OTVl
- Telegram: [@NexoraPaper](https://t.me/NexoraPaper)
- Toko: https://lynk.id/nexorapaper
- Instagram: [@nexorapaper](https://www.instagram.com/nexorapaper/)

## Lisensi

Apache-2.0. Proyek ini adalah fork dari multi-agent-account-manager oleh ldjx7; atribusi proyek asal dipertahankan di berkas NOTICE.

## NexoraTalk 💬

NexoraTalk kini punya repo sendiri: [Nexora-Yk/NexoraTalk](https://github.com/Nexora-Yk/NexoraTalk) — semua akun Muse dalam satu aplikasi Android. Unduh rilisnya di sana.
