# CahayaLangit

Repository produksi animasi Cahaya Langit berbasis **Stick3D Pack v22**.

## Status bootstrap

Repository ini disiapkan untuk menjalankan rendering melalui GitHub Actions. Engine dan aset karakter belum disalin ke repository pada commit bootstrap ini.

### Tambahkan pack sumber

Unggah file `stick3dpack-v22.zip` dari percakapan ini ke root repository dengan nama persis:

`Stick3D-Pack-v22.zip`

ZIP tersebut harus berisi folder tingkat atas `Stick3D-Pack/` seperti arsip asli. Workflow akan mengekstraknya saat job berjalan, tanpa mengubah struktur ZIP sumber.

### Menyiapkan satu video

Di dalam pack, setiap folder video berada di `02-videos/<nama-video>/`. Untuk render, folder video harus memiliki minimal:

- `voice.mp3`
- `words.json`
- `script.json`
- komposisi React di `engine/src/videos/<CompId>.tsx`

File tambahan seperti `shots.json`, `sfx-events.json`, dan `mood.json` mengikuti pipeline audio yang tersedia di pack.

### Menjalankan render

1. Buka tab **Actions**.
2. Pilih **CahayaLangit — Render (4 chunks)**.
3. Klik **Run workflow**.
4. Isi `video` dengan nama folder di `02-videos/`.
5. Isi `comp` dengan ID komposisi Remotion.
6. Unduh artifact `<video>-final` setelah workflow berhasil.

Workflow membagi render menjadi empat chunk paralel, lalu menyambung video dan memasang audio.

## Catatan

- Runner GitHub menggunakan software rendering Chromium (tanpa GPU khusus); durasi render bergantung pada kompleksitas scene.
- Artifact video final disimpan 14 hari.
- Jangan commit `node_modules/`, `out/`, atau file render sementara.
- Render pertama belum bisa dijalankan sampai pack ZIP dan input video tersedia.
