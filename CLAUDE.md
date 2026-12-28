# Finance (Kas Pribadi)

Aplikasi keuangan pribadi milik pemilik repo. Bahasa pengguna dan semua teks UI: **Bahasa Indonesia**. Jawab pemilik dalam Bahasa Indonesia yang sederhana; ia bukan programmer.

## Gambaran singkat

- Web app tanpa framework (JS modul biasa + CSS), dibundel dengan **esbuild** ke `dist/`.
- Login & data: **Firebase** (Authentication email/password + Cloud Firestore dengan cache offline).
- Baca screenshot transaksi: **Gemini lewat Firebase AI Logic** (tingkat gratis, `src/scan-gemini.js`).
- Dipublikasikan oleh **GitHub Actions** (`.github/workflows/build.yml`) setiap push ke `main`:
  - versi web → GitHub Pages: https://agusgohol.github.io/Finance/
  - APK Android (Capacitor) → GitHub Releases, nama `Finance-1.0.<run_number>.apk`.
- **APK memuat versi web live** (`scripts/live-config.mjs` mengisi `server.url`), jadi perubahan web langsung sampai ke Android tanpa memasang APK baru. Butuh internet saat dibuka; offline menampilkan `src/offline.html`.

## Struktur

```
src/app.js            seluruh UI & logika (render string HTML, satu objek state S, D = data turunan)
src/data-firebase.js  lapisan data Firebase (watch, save, patch, remove, saveMany, patchMany)
src/scan-gemini.js    pembaca screenshot (model, skema JSON, batas waktu, fallback model)
src/main.js           titik masuk: membuat data + scanner, memanggil startApp
src/styles.css        token warna terang/gelap di :root, komponen; palet kategori --c1..--c9, tema kartu .t-*
src/index.html        kerangka halaman (login, aplikasi, lembar formulir)
src/sw.js             service worker versi web
scripts/build.mjs     build ke dist/ (font lokal, sw, offline.html)
scripts/prepare-android.mjs, scripts/live-config.mjs  langkah Android di CI
resources/android/    ikon & splash Android
test/                 data & pembaca tiruan untuk uji tampilan tanpa Firebase
firestore.rules       aturan: users/{uid}/** hanya pemiliknya
```

## Model data (Firestore, di `users/{uid}/`)

- `tx`: transaksi. `tipe` = masuk | keluar | transfer | setor | tarik; `akun`, `keAkun`, `tabungan`, `bisnis`, `kategori`, `jumlah`, `biaya`, `tanggal` (YYYY-MM-DD), `bulan` (YYYY-MM), `catatan`, `dibuat`.
- `akun`: rekening. `nama`, `jenis` (bank/ewallet/tunai/lain), `warna` (tema kartu), `saldoAwal` per `saldoTgl`, `arsip`.
- `tabungan`, `rencana`, `bisnis`, `settings/anggaran`, `settings/kategori` (kategori buatan sendiri `{keluar:[{id,nama,arsip}], masuk:[...]}`).
- Saldo rekening = `saldoAwal` + transaksi sejak `saldoTgl` (lihat `countsFor` di app.js). Jangan ubah aturan ini tanpa alasan kuat.

## Perintah

```bash
npm install            # dependensi (firebase dibatasi <13, capacitor 8, esbuild)
npm run build          # build ke dist/
node test/make.mjs     # buat test/index.html (data & pembaca tiruan, tanpa Firebase)
python3 -m http.server 8765   # lalu buka http://localhost:8765/test/index.html
```

Parameter uji `test/index.html`: `?out` (layar login), `?empty`, `?legacy`, `?native`, `?scanerr`, `?slow`, `?limit=N` (simulasi batas per menit Gemini), dan `#beranda|#transaksi|#rekening|#tabungan|#bisnis`.

Selalu cek tampilan di lebar HP (~390px) dan komputer, tema terang dan gelap, dan pastikan halaman tidak bergeser ke samping.

## Aturan kerja

- Push ke `main` = rilis ke pemilik (web + APK). Uji dulu dengan data tiruan sebelum push. Untuk perubahan yang tidak menyentuh aplikasi (mis. dokumen), tambahkan `[skip ci]` di pesan commit.
- Pesan commit dalam Bahasa Indonesia.
- Jangan commit file kunci (`*.keystore`, `*.jks`). Kunci tanda tangan APK ada di GitHub Secrets `KEYSTORE_BASE64` dan `KEYSTORE_PASSWORD`; kunci harus tetap sama agar APK bisa dipasang di atas versi lama.
- `firebase-config.json` memang publik; keamanan data dijaga oleh login + `firestore.rules`.
- Warna selalu lewat token CSS (terang & gelap). Teks UI singkat, jelas, dari sudut pandang pengguna.
- Gemini tingkat gratis: data yang dikirim bisa dipakai Google. Jangan kirim data selain screenshot yang dipilih pengguna.
