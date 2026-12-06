# Panduan Pasang Tracker Tim PKM-KC

Hasil akhir: tracker punya link sendiri berbentuk `https://USERNAME.github.io/tracker-pkm/`
(tidak ada tulisan Muse), dan semua anggota tim bisa membuka link yang sama lalu ikut
mengisi — data tersinkron otomatis lewat database Firebase gratis.

Total waktu pasang: sekitar 15–20 menit. Semua langkah dilakukan oleh pemilik akun
(Rahmasari) dari browser.

---

## Langkah 1 — Buat project Firebase (database bersama)

1. Buka https://console.firebase.google.com dan login dengan akun Google.
2. Klik **Add project** / **Create a project**, beri nama misalnya `tracker-pkm`, lanjutkan
   sampai selesai (Google Analytics boleh dimatikan).
3. Di halaman project, klik ikon web **`</>`** untuk mendaftarkan aplikasi web.
   Beri nama `tracker-pkm`, lalu klik **Register app**.
4. Firebase akan menampilkan `firebaseConfig` — biarkan tab ini terbuka, nilainya dipakai
   di Langkah 3.
5. Di menu kiri, buka **Build → Firestore Database → Create database**.
   Pilih lokasi server (mis. asia-southeast2 / Jakarta bila tersedia), lalu pilih
   **Start in test mode** → **Create**.
   - Test mode membuat database bisa dibaca/ditulis siapa pun yang punya link selama
     30 hari. Cukup untuk masa penyusunan proposal. Setelah 30 hari, perpanjang dari
     menu **Firestore Database → Rules** dengan mengubah tanggal `expiresAt`, atau
     ganti aturan menjadi:
     `allow read, write: if true;` (terbuka penuh — hanya untuk data tidak sensitif).

## Langkah 2 — Buat repository GitHub

1. Buka https://github.com dan login (buat akun gratis dulu bila belum punya).
2. Klik **+ → New repository**. Nama repository: `tracker-pkm`.
   Visibilitas: **Public** (syarat GitHub Pages gratis). Klik **Create repository**.
3. Di halaman repository, klik **uploading an existing file**, lalu unggah file
   `index.html` dari folder ini. Klik **Commit changes**.

## Langkah 3 — Isi konfigurasi Firebase ke index.html

1. Di repository, klik file `index.html`, lalu klik ikon pensil (Edit).
2. Cari bagian `const firebaseConfig = {` di dekat bawah file.
3. Ganti semua nilai `ISI_DARI_FIREBASE` dengan nilai dari Langkah 1 nomor 4
   (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId) —
   salin persis, termasuk tanda kutipnya.
4. Klik **Commit changes**.

## Langkah 4 — Aktifkan GitHub Pages

1. Di repository, buka **Settings → Pages**.
2. Di bagian **Build and deployment → Source**, pilih **Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`. Klik **Save**.
4. Tunggu 1–2 menit, refresh halaman Settings → Pages. Link tracker kamu muncul di situ:
   `https://USERNAME.github.io/tracker-pkm/`

## Langkah 5 — Bagikan ke tim

Kirim link itu ke grup tim. Semua anggota bisa langsung membuka dan mengisi:
menambah nama anggota, menggeser progres bagian pekerjaan, mengubah status fase
timeline, dan menambah tugas. Perubahan dari satu orang langsung terlihat di layar
yang lain (pastikan indikator di bagian atas halaman berbunyi
"Tersambung — data tersinkron untuk semua anggota tim").

---

## Catatan

- Selama konfigurasi Firebase belum diisi, tracker tetap bisa dibuka dalam
  **Mode demo**: data hanya tersimpan di browser masing-masing dan TIDAK sinkron.
  Jangan pakai mode ini untuk kerja tim beneran.
- Data yang tersimpan di Firestore hanyalah isi tracker (nama anggota, progres,
  tugas). Tidak ada data pribadi sensitif — tetap jangan menulis hal rahasia di sini.
- Mengubah tampilan/isi daftar bagian: edit daftar `CATEGORIES` dan `PHASES`
  di dalam `index.html`. Item yang sudah terisi progresnya di database tidak
  otomatis berubah — untuk tim yang sudah berjalan, lebih aman menambah tugas
  lewat Papan Tugas di halaman tracker.
