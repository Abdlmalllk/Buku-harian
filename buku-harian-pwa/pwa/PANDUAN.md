# Buku Harian — Panduan Pemasangan

Paket ini berisi aplikasi web (PWA) yang bisa dipasang di HP seperti aplikasi biasa,
dengan data tersimpan **langsung di HP kamu** (tidak lewat Claude lagi).

## Isi paket
- `index.html` — aplikasinya
- `manifest.json` — info aplikasi (nama, ikon, warna)
- `service-worker.js` — supaya bisa dipakai offline & bisa dipasang
- `icons/` — ikon aplikasi
- `PANDUAN.md` — file ini

Supaya bisa dipasang di HP, file-file ini perlu di-*hosting* dulu di alamat web
(https://...). Tidak bisa langsung dipasang dari file di HP tanpa di-hosting.
Berikut 2 cara termudah dan gratis.

---

## Cara 1 — Netlify Drop (paling cepat, tanpa install apa-apa)

1. Ekstrak (unzip) folder ini di laptop/komputer.
2. Buka **https://app.netlify.com/drop** di browser laptop/komputer.
3. Seret (drag) seluruh folder hasil ekstrak ke kotak "Drag and drop" di halaman itu.
4. Tunggu beberapa detik — kamu akan dapat link seperti `https://nama-acak.netlify.app`.
5. Buka link itu di HP kamu.
6. *(Opsional tapi disarankan)* Daftar akun Netlify (gratis) dan klik "Claim this site"
   supaya link tidak hilang dalam 24 jam.

## Cara 2 — GitHub Pages (gratis, permanen, perlu akun GitHub)

1. Buat akun di **github.com** kalau belum punya.
2. Buat repository baru (public), misalnya beri nama `buku-harian`.
3. Upload semua file dalam paket ini ke repository tersebut
   (drag-drop lewat tombol "Add file → Upload files" di web GitHub).
4. Buka menu **Settings → Pages** di repository itu.
5. Di bagian "Source", pilih branch `main` folder `/ (root)`, lalu Save.
6. Setelah 1-2 menit, aplikasi akan aktif di
   `https://namakamu.github.io/buku-harian/`.

---

## Memasang ke layar utama HP

Setelah aplikasi bisa dibuka lewat link di atas, buka link itu **di browser HP**:

**Android (Chrome):**
Buka link → menu titik tiga di pojok kanan atas → "Instal aplikasi" atau
"Tambahkan ke layar Utama". Nanti akan muncul beberapa detik notifikasi/tombol
"Pasang" otomatis juga di dalam aplikasinya.

**iPhone (Safari):**
Buka link → tombol Share (kotak dengan panah ke atas) → "Add to Home Screen" /
"Tambah ke Layar Utama".

Setelah dipasang, ikon aplikasi akan muncul di layar utama seperti aplikasi lain,
dan terbuka tanpa address bar browser.

---

## Tentang penyimpanan data

- Data (kebiasaan & pendapatan) disimpan **di penyimpanan browser HP itu sendiri**
  (localStorage), bukan di server atau akun manapun.
- Artinya: data **tidak otomatis muncul** kalau dibuka dari HP/browser lain.
  Aplikasi ini murni untuk satu perangkat.
- Kalau HP di-reset, cache browser dibersihkan total, atau aplikasi di-uninstall,
  data ikut hilang. Belum ada fitur backup/export otomatis — kalau butuh itu,
  tinggal minta ditambahkan.
