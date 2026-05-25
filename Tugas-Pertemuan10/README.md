# Tugas Pertemuan 10 - Database dengan Migration Tabel Kategori dan Model Accessor & Scope 

**Nama:** Isnaeni Kholifatun  
**NIM:** 60324075  
**Prodi:** Informatika  
**Semester: 4 Repository:** [https://github.com/isnaenikholifatun/Tugas-Pertemuan-10-Database-dengan-Migration-dan-Model]

---

## Tugas 1 - Konfigurasi Database & Tabel Kategori

Berikut adalah langkah-langkah teknis yang dilakukan untuk membangun struktur database:

### Daftar Command Artisan yang Digunakan:

* `php artisan make:migration create_kategori_table` — *Inisiasi file skema tabel kategori.*
* `php artisan make:model Kategori` — *Pembuatan model Eloquent untuk entitas Kategori.*
* `php artisan make:seeder KategoriSeeder` — *Pembuatan seeder untuk pengisian data awal.*
* `php artisan migrate` — *Eksekusi migrasi tabel ke dalam database.*
* `php artisan db:seed --class=KategoriSeeder` — *Proses injeksi data dummy ke tabel kategori.*

---

### Dokumentasi Visual (Screenshoot):

#### 1. Perintah Pembuatan Migration 
![Screenshot 1](screenshots/kategori_tabel.png)

#### 2. Perintah Make Model
![Screenshot 2](screenshots/model_kategori.png)

#### 3. Perintah Make Seeder
![Screenshot 3](screenshots/membuat_seeder.png)

---

## Tugas 2 - Model Accessor & Scope

### Accessor yang dibuat:

* `getStatusStokBadgeAttribute()` - Badge warna berdasarkan stok buku
* `getTahunLabelAttribute()` - Label Buku Baru / Buku Lama
* `getStatusBadgeAttribute()` - Badge Aktif / Nonaktif anggota
* `getKategoriUsiaAttribute()` - Kategori Remaja / Dewasa / Senior

### Scope yang dibuat:

* `scopeStokMenipis()` - Filter buku dengan stok < 5
* `scopeHargaRange($min, $max)` - Filter buku berdasarkan range harga
* `scopeTerbaru()` - Filter buku tahun >= 2024
* `scopeJenisKelamin($jk)` - Filter anggota berdasarkan jenis kelamin
* `scopeTerdaftarBulanIni()` - Filter anggota terdaftar bulan ini

---

### Dokumentasi Visual (Screenshot):

1. **Implementasi Accessor** — Menampilkan *Status Stok* dan *Label Tahun* pada semua data buku (`/test-accessor-scope`)
![Hasil Accessor](screenshots/semua_buku.png)

2. **Filter Local Scope** — Menampilkan hasil pemfilteran data untuk *Buku Terbaru* dan *Buku dengan Stok Menipis*
![Hasil Scope Buku](screenshots/buku_terbaru.png)

3. **Data Anggota** — Menampilkan list *Semua Anggota* beserta filter *Terdaftar Bulan Ini*
![Hasil Data Anggota](screenshots/semua_anggota.png)