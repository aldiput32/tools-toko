# Dashboard Tools Toko (Versi Online + Penyimpanan GitHub)

Paket ini berisi file siap upload ke **GitHub Pages** agar semua 10 tool toko bisa dibuka secara online dari HP maupun komputer, dan data **Bot Stok** serta **Daftar Promo** bisa disimpan & disinkronkan langsung ke repository GitHub (`data/toko_db.json`).

## File yang Harus Diupload ke GitHub

Upload **semua file berikut** ke repository GitHub kamu (di root / folder utama repo):

1. `index.html` (dari folder `github-upload/`)
2. `data/toko_db.json` (dari folder `github-upload/data/`)
3. `TOOLTOKO3333v3.HTML` (copy dari folder `c:\Users\Impossible\Documents\ss9a\TOOLTOKO3333v3.HTML` — file utama berisi 10 modul tool)
4. `README.md` (opsional)

> **Catatan:** Jangan ubah nama file `TOOLTOKO3333v3.HTML` karena `index.html` membacanya otomatis dari folder yang sama.

---

## Langkah 1: Upload ke GitHub & Aktifkan GitHub Pages

1. Buka [github.com](https://github.com) lalu buat repository baru (misal: `tools-toko`).
   - Bisa pilih **Public** (gratis untuk GitHub Pages).
2. Di halaman repository, klik **Add file** -> **Upload files**.
3. Tarik/pilih file `index.html`, folder `data` (berisi `toko_db.json`), dan file `TOOLTOKO3333v3.HTML`.
4. Klik **Commit changes**.
5. Buka menu **Settings** -> **Pages** (di sidebar kiri).
6. Pada bagian **Build and deployment** -> **Source**, pilih **Deploy from a branch**.
7. Pilih branch **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
8. Tunggu 1–2 menit, lalu buka link online kamu:
   `https://<username-kamu>.github.io/<nama-repo>/`

---

## Langkah 2: Aktifkan Penyimpanan Online di GitHub (Simpan & Sinkron Data)

Agar tombol **⬆️ Simpan ke GitHub** bisa menyimpan data stok & promo ke `data/toko_db.json`:

1. Buka GitHub -> klik foto profil (kanan atas) -> **Settings**.
2. Gulir ke bawah -> klik **Developer settings** -> **Personal access tokens** -> **Fine-grained tokens**.
3. Klik **Generate new token**:
   - **Token name**: `Tools Toko Sync`
   - **Expiration**: pilih masa aktif (misal 90 hari atau 1 tahun)
   - **Repository access**: pilih **Only select repositories** -> pilih repo `tools-toko` kamu
   - **Permissions** -> **Repository permissions** -> **Contents**: ubah ke **Read and write**
4. Klik **Generate token**, lalu **copy** token yang muncul (`github_pat_...`).
5. Buka web online kamu (`https://<username>.github.io/<repo>/`), klik **⚙️ Pengaturan** di bagian atas:
   - **Username / Owner GitHub** & **Nama Repository** biasanya sudah terisi otomatis.
   - Tempel token tadi di kolom **GitHub Personal Access Token (PAT)**.
   - Centang **Auto-ambil data dari GitHub saat web dibuka** (agar HP/PC lain langsung dapat data terbaru).
   - Opsional: centang **Auto-simpan ke GitHub otomatis tiap ada perubahan stok / promo**.
   - Klik **💾 Simpan Pengaturan**.

> **Keamanan:** Token **hanya tersimpan di browser perangkat masing-masing** (`localStorage`) dan **tidak pernah diupload** ke repository GitHub.

---

## Cara Pakai Sehari-hari

- **Upload stok / tambah promo di komputer:** setelah selesai, klik **☁️ Simpan GitHub** (di bar atas) — atau otomatis jika *Auto-simpan* aktif.
- **Buka dari HP (misal untuk Scan Promo kamera):** data stok & promo terbaru otomatis terambil dari GitHub (atau klik **⬇️ Ambil Data** kapan saja).
- Karena dijalankan lewat **HTTPS** GitHub Pages, fitur **Kamera Scan Barcode di HP** langsung berjalan lancar tanpa error izin kamera.

