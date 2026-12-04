# Codex CLI Linux

Launcher untuk menjalankan komponen Codex melalui lingkungan Ubuntu
`proot-distro` di Termux/Android.

## Menjalankan

Pastikan Ubuntu dan Copilot CLI sudah terpasang, lalu jalankan:

```sh
./bin/codex-copilot-ui
```

Perintah tersebut masuk ke container Ubuntu dan menjalankan UI dari
`/root/copilot-CLI-agenty`. UI hanya listen pada `127.0.0.1`.

Untuk menjalankan shell Ubuntu:

```sh
proot-distro login ubuntu
```

Untuk menjalankan Gemini CLI dari Codex:

```sh
./bin/codex-gemini
```

Untuk mengatur API key provider secara lokal:

```sh
./bin/codex-provider-setup
```

Key disimpan di `~/.config/codex/providers.env` dalam Ubuntu dengan permission
`600` dan tidak pernah dimasukkan ke Git.

Untuk membuat backup Codex tersaring dan mengunggahnya ke MEGA:

```sh
./bin/codex-backup-mega
```

Login MEGA dengan prompt aman:

```sh
./bin/codex-mega-login
```

Untuk menyimpan OpenAI API key secara lokal:

```sh
./bin/codex-openai-key
```

Script mengecualikan kredensial, lock, log, dan database sesi. Login MEGA harus
sudah aktif di Ubuntu sebelum menjalankan script.

Termux:X11 bersifat opsional untuk aplikasi grafis. Gemini CLI berjalan di
terminal dan memakai `GEMINI_API_KEY` dari lingkungan Ubuntu.

Di Termux, gunakan `bin/codex-listen` untuk transkripsi suara. Jalankan tanpa
argumen untuk menampilkan hasil, atau gunakan `-o FILE` untuk menyimpan hasil.

## Komponen

- `copilot-CLI-agenty` menyediakan UI lokal dan ACP bridge.
- `otodobot` dicatat sebagai komponen sumber terpisah; repositorinya saat ini
  hanya berisi README dan lisensi.
- Gemini CLI dijalankan dari Ubuntu melalui launcher Codex.

## Lisensi

Kode launcher dan dokumentasi di repositori ini dibuat untuk proyek Codex CLI
Linux oleh Tomi Vier. Komponen pihak ketiga tetap tunduk pada lisensi aslinya;
lihat `THIRD-PARTY-NOTICES.md`.
