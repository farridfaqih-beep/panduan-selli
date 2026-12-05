# Panduan Orang Ke-4: Memasukkan File, Commit, dan Pull Request

**Project:** BookingAPI Project Based 2  
**Tugas:** Memasukkan file awal dokumentasi dan pengujian ke repository GitHub menggunakan branch sendiri.

Panduan ini digunakan setelah menerima file `Paket-Orang-4.zip` dari ketua kelompok. Ikuti langkah secara berurutan agar file masuk ke repository dengan struktur yang benar dan commit tercatat menggunakan akun GitHub masing-masing.

---

## 1. File yang diterima

File ZIP berisi empat aset berikut:

1. `openapi.yaml`
2. `package.json`
3. Postman Collection `BookingAPI Project Based 2`
4. `postman/environments/local.environment.yaml`

Struktur di dalam ZIP seharusnya seperti berikut. Pertahankan nama dan ekstensi asli file Collection.

```text
Paket-Orang-4/
├── openapi.yaml
├── package.json
└── postman/
    ├── collections/
    │   └── BookingAPI Project Based 2 [ekstensi asli]
    └── environments/
        └── local.environment.yaml
```

## 2. Ekstrak ZIP

1. Cari file `Paket-Orang-4.zip` yang diterima.
2. Klik kanan file tersebut.
3. Pilih **Extract All...**.
4. Tentukan lokasi ekstraksi, lalu klik **Extract**.
5. Buka folder `Paket-Orang-4` dan periksa bahwa keempat aset tersedia.

Jangan mengubah nama atau ekstensi file.

## 3. Buka project BookingAPI dan perbarui branch `main`

1. Buka VS Code.
2. Pilih **File → Open Folder**.
3. Buka folder project BookingAPI yang sudah ada di komputer.
4. Buka terminal melalui **Terminal → New Terminal**.
5. Pastikan terminal berada di root project, yaitu folder yang berisi `server-bookings.js` dan `package.json`.

Periksa apakah ada perubahan lokal:

```bash
git status
```

Jika terdapat pekerjaan sendiri yang belum disimpan, commit atau amankan dahulu. Jangan menghapus perubahan yang masih diperlukan.

Ambil versi terbaru dari GitHub:

```bash
git fetch origin
git switch main
git pull origin main
```

Jika `git switch main` gagal karena branch lokal `main` belum tersedia, jalankan:

```bash
git switch -c main --track origin/main
```

Kemudian buat branch khusus pekerjaan orang ke-4:

```bash
git switch -c fitur-testing-dokumentasi
```

Periksa branch aktif:

```bash
git branch
```

Pastikan tanda `*` berada di depan `fitur-testing-dokumentasi`.

> Jika branch `fitur-testing-dokumentasi` sudah pernah dibuat, jangan membuatnya lagi. Pindah ke branch tersebut dengan `git switch fitur-testing-dokumentasi`, lalu sinkronkan dengan `main` sesuai kondisi branch.

## 4. Salin file ke lokasi project

Buka dua jendela File Explorer:

- Jendela pertama: folder hasil ekstraksi `Paket-Orang-4`.
- Jendela kedua: folder project BookingAPI.

Salin file menggunakan **Copy** dan **Paste**. Jangan gunakan Cut agar salinan aslinya tetap tersedia.

Tempatkan aset dengan susunan berikut:

| File dari ZIP | Lokasi tujuan di project |
|---|---|
| `openapi.yaml` | Root project |
| `package.json` | Root project, setelah dibandingkan dengan file yang sudah ada |
| Postman Collection | `postman/collections/` |
| `local.environment.yaml` | `postman/environments/` |

Contoh struktur hasil akhir:

```text
Project_Based-1/
├── server-bookings.js
├── client-bookings.js
├── package.json
├── openapi.yaml
└── postman/
    ├── collections/
    │   └── BookingAPI Project Based 2 [ekstensi asli]
    └── environments/
        └── local.environment.yaml
```

### Perhatian khusus untuk `package.json`

Jangan langsung menimpa `package.json` yang sudah ada tanpa pemeriksaan.

1. Buka `package.json` dari project aktif.
2. Buka `package.json` dari ZIP.
3. Bandingkan keduanya menggunakan fitur **Select for Compare** dan **Compare with Selected** di VS Code, atau periksa perbedaannya secara manual.
4. Pertahankan script dan dependency project yang masih diperlukan.
5. Gabungkan hanya perubahan yang memang dibutuhkan.
6. Simpan satu `package.json` final di root project.

Jika dependency berubah, jalankan:

```bash
npm.cmd install
```

Periksa apakah `package-lock.json` ikut berubah. Jika berubah karena penyesuaian dependency yang memang diperlukan, sertakan perubahan tersebut dalam commit. Jangan mengganti atau menghapus `package-lock.json` tanpa alasan.

## 5. Periksa konfigurasi rahasia

Sebelum mengunggah file, buka:

`postman/environments/local.environment.yaml`

Pastikan file tersebut tidak memuat:

- API Key asli atau rahasia;
- password akun;
- JWT atau access token aktif;
- kredensial pribadi lainnya.

Gunakan placeholder atau nilai kosong untuk variabel rahasia. Setiap anggota dapat mengisi nilai lokalnya sendiri di komputer masing-masing. Jangan menambahkan file `.env` ke commit.

## 6. Periksa perubahan sebelum commit

Kembali ke terminal VS Code dan jalankan:

```bash
git status
git diff
git diff --stat
git diff --check
```

Pastikan file berada di lokasi yang benar dan tidak ada perubahan yang tidak berkaitan dengan tugas ini.

Periksa juga bahwa `.env`, token, password, API Key asli, `node_modules`, dan file rahasia lainnya tidak akan diunggah.

## 7. Pastikan identitas Git milik sendiri

Periksa nama dan email Git:

```bash
git config user.name
git config user.email
```

Pastikan nama dan email sesuai identitas akun GitHub milik sendiri. Email yang digunakan untuk commit harus sudah ditambahkan dan diverifikasi pada akun GitHub tersebut.

Apabila perlu mengatur identitas hanya untuk repository ini, jalankan:

```bash
git config user.name "Nama Lengkap"
git config user.email "Email GitHub"
```

Ganti kedua nilai contoh dengan identitas sendiri.

## 8. Masukkan file ke staging

Jalankan:

```bash
git add openapi.yaml package.json
git add postman/collections/
git add postman/environments/local.environment.yaml
```

Jika `package-lock.json` memang berubah akibat pembaruan dependency yang diperlukan, tambahkan juga:

```bash
git add package-lock.json
```

Periksa file yang sudah masuk staging:

```bash
git status
git diff --cached --stat
git diff --cached
```

Jangan lanjut sebelum memastikan tidak ada file atau informasi rahasia yang ikut masuk staging.

## 9. Buat commit

Jika semua perubahan sudah benar, jalankan:

```bash
git commit -m "Tambahkan OpenAPI dan konfigurasi Postman"
```

Periksa commit terakhir:

```bash
git log -1 --format=fuller
```

Pastikan bagian **Author** menampilkan nama dan email Git milik sendiri.

## 10. Push branch ke GitHub

Jalankan:

```bash
git push -u origin fitur-testing-dokumentasi
```

Jika push berhasil, branch `fitur-testing-dokumentasi` akan tersedia di GitHub.

## 11. Buat Pull Request

1. Buka repository BookingAPI di GitHub.
2. Pilih pemberitahuan **Compare & pull request** jika muncul. Jika tidak muncul, buka tab **Pull requests**, lalu pilih **New pull request**.
3. Atur tujuan dan sumber branch:
   - **Base:** `main`
   - **Compare:** `fitur-testing-dokumentasi`
4. Gunakan judul:

   `Penambahan OpenAPI dan Konfigurasi Postman`

5. Gunakan deskripsi berikut:

   ```text
   Menambahkan dan menyiapkan aset awal untuk dokumentasi dan pengujian BookingAPI Project Based 2:

   - openapi.yaml
   - Penyesuaian package.json
   - Postman Collection BookingAPI Project Based 2
   - Postman Environment local.environment.yaml

   Selanjutnya dilakukan pemeriksaan dokumentasi dan pengujian API berdasarkan implementasi server terbaru.
   ```

6. Klik **Create pull request**.
7. Beri tahu ketua kelompok bahwa Pull Request sudah dibuat.

Jangan melakukan merge sendiri apabila review dan merge merupakan tanggung jawab ketua kelompok.

## 12. Setelah Pull Request dibuat

Sampaikan kepada ketua kelompok bahwa pekerjaan penyerahan file sudah selesai. Setelah Pull Request ditinjau dan digabungkan ke `main`, lanjutkan tugas orang ke-4:

1. Memvalidasi `openapi.yaml` melalui Swagger Editor.
2. Memeriksa dan mengimpor Postman Collection.
3. Menyiapkan Environment lokal tanpa membagikan secret.
4. Menguji REST API V1 dan V2.
5. Menguji API Key, login, JWT, serta hak akses role.
6. Menguji query dan mutation GraphQL.
7. Menguji integrasi Refnusa dan BMKG, termasuk penanganan kegagalan layanan jika tersedia pada implementasi.
8. Menjalankan Postman Collection Runner dan menyimpan hasil pengujian.
9. Menguji client console.
10. Mengumpulkan bukti dan melengkapi dokumentasi laporan.

---

## Checklist akhir

- [ ] ZIP berhasil diekstrak.
- [ ] Project berhasil diperbarui dari `origin/main`.
- [ ] Branch `fitur-testing-dokumentasi` dibuat atau digunakan.
- [ ] `openapi.yaml` ditempatkan di root project.
- [ ] `package.json` dibandingkan dan disesuaikan tanpa menghilangkan konfigurasi penting.
- [ ] Postman Collection ditempatkan di `postman/collections/`.
- [ ] Environment ditempatkan di `postman/environments/`.
- [ ] Tidak ada API Key, password, JWT, atau secret yang ikut diunggah.
- [ ] Identitas Git menggunakan nama dan email akun sendiri.
- [ ] Perubahan diperiksa sebelum staging dan commit.
- [ ] Commit berhasil dibuat.
- [ ] Branch berhasil di-push ke GitHub.
- [ ] Pull Request dibuat dari `fitur-testing-dokumentasi` menuju `main`.
- [ ] Ketua kelompok sudah diberi tahu untuk melakukan review.

**Hasil yang harus diserahkan:** branch `fitur-testing-dokumentasi`, satu atau beberapa commit yang sesuai, dan Pull Request menuju `main`.
