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

## Komponen

- `copilot-CLI-agenty` menyediakan UI lokal dan ACP bridge.
- `otodobot` dicatat sebagai komponen sumber terpisah; repositorinya saat ini
  hanya berisi README dan lisensi.

## Lisensi

Kode launcher dan dokumentasi di repositori ini dibuat untuk proyek Codex CLI
Linux oleh Tomi Vier. Komponen pihak ketiga tetap tunduk pada lisensi aslinya;
lihat `THIRD-PARTY-NOTICES.md`.
