# Quiet Reader — Static Landing Page & Privacy Policy (GitHub Pages)

Folder `site/` ini berisi website statis super ringan (tanpa framework, tanpa tracker) yang punya 2 fungsi sekaligus:
1. **`index.html`** — Landing page + showcase screenshot (auto-detect bahasa **ID / EN**) + tombol **Join Android Beta** untuk dipasang di bio Instagram, Threads, TikTok, X, dan Reddit.
2. **`privacy-policy.html`** — Halaman Privacy Policy publik yang wajib dimasukkan ke Google Play Console.

> **Status Hak Cipta Aset:** Seluruh **7 screenshot (`01`–`07`)** di `site/assets/screenshots/` sekarang **100% aman hak cipta** — hanya menampilkan 4 karya klasik Domain Publik (*Pride and Prejudice*, *The Art of War*, *Walden*, *Meditations*) dengan ilustrasi cover orisinal.

---

## Cara Deploy Gratis ke GitHub Pages (5 Menit)

Karena repo utama `quiet_reader` bersifat **private**, buat 1 repo publik khusus untuk website ini (gratis selamanya di GitHub Pages):

1. **Pasang Link Form Waitlist:**
   - Buat form 2 kolom di [Tally.so](https://tally.so) atau Google Forms (kolom: *Gmail Play Store* + *Format buku favorit*).
   - Buka `site/index.html`, cari baris `const WAITLIST_FORM_URL = "https://tally.so/r/YOUR_FORM_ID";` lalu ganti dengan URL form kamu.

2. **Push Isi Folder `site/` ke Repo Publik Baru:**
   - Buat repo publik baru di GitHub, misalnya: `alisabani86/quiet-reader-web`.
   - Salin seluruh isi folder `site/` (`index.html`, `privacy-policy.html`, dan folder `assets/`) ke root repo tersebut lalu push ke branch `main`.

3. **Aktifkan GitHub Pages:**
   - Masuk ke **Settings → Pages** di repo `quiet-reader-web`.
   - Pada **Source**, pilih **Deploy from a branch** → branch `main` → folder `/ (root)` → **Save**.
   - Tunggu ~1 menit. URL aktif:
     - **Landing Page (Link Bio Sosmed):** `https://alisabani86.github.io/quiet-reader-web/`
     - **Privacy Policy (Play Console):** `https://alisabani86.github.io/quiet-reader-web/privacy-policy.html`

---

## Cara Menambahkan Screenshot `01_bookshelf.png` & `07_calm_stats.png` Setelah Re-Shoot

1. Ambil ulang screenshot bersih menggunakan buku Domain Publik (*Meditations*, *Walden*, *The Art of War*, *Pride and Prejudice*).
2. Salin hasil framing terbaru ke `site/assets/screenshots/01_bookshelf.png` dan `site/assets/screenshots/07_calm_stats.png`.
3. Di `site/index.html`, hapus tanda komentar `<!-- ... -->` di sekitar kedua tag `<figure class="shot-card">` pada bagian `.gallery-track`.
4. Commit & push ulang ke repo `quiet-reader-web`.
