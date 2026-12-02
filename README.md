# REST API Akademik — UTS Praktikum Database Client-Server (Kelas Karyawan)

REST API PHP native (tanpa framework) untuk mengelola data **jurusan** dan **mahasiswa**
(GET list/search/detail, POST, PUT, DELETE) di atas MySQL.

## Identitas

| | |
|---|---|
| Nama | Hadiansyah |
| NIM | 2511520015 |
| Kelas | Karyawan |
| Database | `pdcs_hadiansyah` |

## Link Repo

- Repo 1 — REST API (repo ini): https://github.com/hadiansyah66122-rgb/repo1-be-uas
- Repo 2 — Aplikasi Android: https://github.com/hadiansyah66122-rgb/repo2-fe-uas

## Stack

PHP native, MySQLi (prepared statement), XAMPP (Apache + MySQL).

## Cara Menjalankan

1. Clone repo ini ke folder web server, contoh `htdocs/be`:
   ```
   git clone https://github.com/hadiansyah66122-rgb/repo1-be-uas.git be
   ```
2. Salin `config.example.php` menjadi `config.php`, sesuaikan `$host`, `$user`, `$pass`, `$db`
   dengan MySQL di komputer Anda (default XAMPP: `root` tanpa password).
3. Import `database/pdcs.sql` lewat phpMyAdmin (tab Import) atau:
   ```
   mysql -uroot < database/pdcs.sql
   ```
4. Jalankan Apache + MySQL (XAMPP), lalu pastikan `http://localhost/be/api/mahasiswa.php`
   menampilkan JSON di browser.
5. Koleksi Postman tersedia di `postman/mhs-api-uts-hadiansyah.postman_collection.json`.

## Struktur

```
be/
├── api/
│   ├── mahasiswa.php
│   └── jurusan.php
├── helpers/        response.php, db.php, input.php
├── database/        pdcs.sql
├── postman/          koleksi Postman
├── config.example.php
└── config.php        (tidak ikut repo, lihat .gitignore)
```

## Kontrak API

### `api/mahasiswa.php`

| Aksi | Request | Sukses | Gagal |
|---|---|---|---|
| List / search | `GET ?search=` | 200, `data` = array (gabungan data jurusan) | - |
| Detail | `GET ?id=` | 200, `data` = objek | 404 id tidak ditemukan |
| Tambah | `POST` body JSON `nama`, `nim`, `jurusan_id` | 201 | 409 nim terdaftar, 404 jurusan_id tidak ada, 400 validasi |
| Ubah | `PUT ?id=` body sama | 200 | 404 / 409 / 400 |
| Hapus | `DELETE ?id=` | 200 | 404 |

### `api/jurusan.php`

| Aksi | Request | Sukses | Gagal |
|---|---|---|---|
| List / search | `GET ?search=` | 200, `data` = array | - |
| Detail | `GET ?id=` | 200, `data` = objek | 404 id tidak ditemukan |
| Tambah | `POST` body JSON `kode_jurusan`, `nama_jurusan`, `fakultas` | 201 | 409 kode_jurusan terdaftar, 400 validasi |
| Ubah | `PUT ?id=` body sama | 200 | 404 / 409 / 400 |
| Hapus | `DELETE ?id=` | 200 | 404 id tidak ditemukan, 409 masih dipakai mahasiswa/matakuliah |

Data uji memakai NIM sendiri: **Hadiansyah — 2511520015** (jurusan_id 1, Teknik Informatika).

## Daftar Screenshot (`screenshots/`)

### Jurusan

| File | Keterangan |
|---|---|
| `jurusan-get-semua.png` | `GET jurusan.php` — semua jurusan (200) |
| `jurusan-get-by-id.png` | `GET jurusan.php?id=` — detail satu jurusan (200) |
| `jurusan-get-search.png` | `GET jurusan.php?search=` — pencarian kode/nama/fakultas (200) |
| `jurusan-get-id-tidak-ada.png` | `GET jurusan.php?id=` dengan id yang tidak ada (404) |
| `jurusan-post-tambah.png` | `POST jurusan.php` berhasil menambah data (201) |
| `jurusan-post-kode-kembar.png` | `POST jurusan.php` ditolak karena `kode_jurusan` sudah terdaftar (409) |
| `jurusan-post-tanpa-fakultas.png` | `POST jurusan.php` ditolak karena field `fakultas` kosong (400) |
| `jurusan-put-ubah.png` | `PUT jurusan.php?id=` berhasil mengubah data (200) |

### Mahasiswa

| File | Keterangan |
|---|---|
| `mahasiswa-get-semua.png` | `GET mahasiswa.php` — semua mahasiswa (200) |
| `mahasiswa-get-by-id.png` | `GET mahasiswa.php?id=` — detail satu mahasiswa (200) |
| `mahasiswa-get-search.png` | `GET mahasiswa.php?search=` — pencarian nama/NIM (200) |
| `mahasiswa-get-id-tidak-ada.png` | `GET mahasiswa.php?id=` dengan id yang tidak ada (404) |
| `mahasiswa-post-tambah.png` | `POST mahasiswa.php` berhasil menambah data (201) |
| `mahasiswa-post-nim-kembar.png` | `POST mahasiswa.php` ditolak karena NIM sudah terdaftar (409) |
| `mahasiswa-post-tanpa-nim.png` | `POST mahasiswa.php` ditolak karena field `nim` kosong (400) |
| `mahasiswa-put-ubah.png` | `PUT mahasiswa.php?id=` berhasil mengubah data (200) |
| `mahasiswa-delete-hapus.png` | `DELETE mahasiswa.php?id=` berhasil menghapus data (200) |
| `mahasiswa-delete-sudah-terhapus.png` | `DELETE mahasiswa.php?id=` untuk id yang sudah terhapus (404) |
| `mahasiswa-patch-tidak-didukung.png` | Method `PATCH` ditolak karena tidak didukung routing (405) |

**Penjelasan kasus gagal utama:**
- **409 (nim/kode_jurusan kembar):** server menolak `POST`/`PUT` karena kolom unik (`nim` pada
  `mahasiswa`, `kode_jurusan` pada `jurusan`) sudah dipakai data lain.
- **404 (id tidak ditemukan):** `GET`/`PUT`/`DELETE` dengan `id` yang tidak ada di tabel.
- **400 (validasi):** field wajib (`nim`, `fakultas`, dll) kosong atau melebihi panjang maksimum.
- **405 (method tidak didukung):** HTTP method selain `GET/POST/PUT/DELETE` (contoh `PATCH`)
  ditolak oleh routing di `api/*.php`.
