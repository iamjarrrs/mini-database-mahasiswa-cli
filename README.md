# 💻 Mini Database Mahasiswa (CLI)

![C](https://img.shields.io/badge/language-C-blue)
![CLI](https://img.shields.io/badge/interface-CLI-green)
![Status](https://img.shields.io/badge/status-finished-brightgreen)

## Tentang Proyek

**Mini Database Mahasiswa** adalah aplikasi terminal untuk mengelola data akademik menggunakan bahasa C. Program ini menyediakan perintah bergaya SQL sederhana agar pengguna dapat melihat dan mengubah data mahasiswa tanpa perlu menjalankan database server.

Proyek ini menunjukkan alur pengelolaan data secara menyeluruh: membaca data saat program dimulai, memproses perintah, menjaga data di memori, lalu menyimpan perubahan ke file `.dat`. Data mencakup mahasiswa, program studi, mata kuliah, dan nilai; perintah `SHOW JOIN;` menggabungkan informasi tersebut dalam satu tampilan.

### Alur Penggunaan

1. Program memuat data dari file di folder `data/`.
2. Pengguna menjalankan perintah seperti `SHOW`, `INSERT`, `UPDATE`, atau `DELETE`.
3. Program memvalidasi input dan memperbarui data.
4. Perubahan disimpan kembali ke file sehingga tersedia saat program dijalankan lagi.

### Hal yang Ditunjukkan Proyek Ini

- Pemodelan data dengan `struct` dan pengelolaan record menggunakan array di C.
- Parsing perintah dan implementasi operasi CRUD.
- File I/O untuk penyimpanan data lokal tanpa database eksternal.
- Pemeriksaan duplikasi pada identitas data dan validasi mata kuliah saat menambahkan nilai.
- Pengurutan data mahasiswa dan mata kuliah ketika record baru dimasukkan.
- Penggabungan data lintas tabel serta tampilan tabel CLI berwarna.

---

## 👨‍💻 Author
Afit Fajar Rianto

---

## 🚨 SEBELUM ANDA MULAI

📌 **Harap baca dokumentasi query terlebih dahulu:**

## 📖 Documentation

Full query guide available here:  
👉 [QUERY_GUIDE.md](QUERY_GUIDE.md)

Tanpa mengikuti format query yang benar, program tidak akan berjalan dengan baik.

---

## ✨ Features

- Mengelola data mahasiswa, program studi, mata kuliah, dan nilai dengan perintah `SHOW`, `INSERT`, `UPDATE`, dan `DELETE`.
- Menampilkan daftar tabel dan bantuan melalui `SHOW TABLES;` dan `SHOW HELP;`.
- Menggabungkan data mahasiswa, prodi, mata kuliah, dan nilai melalui `SHOW JOIN;`.
- Menyimpan data secara lokal dalam file `.dat` dan memuatnya kembali saat program dimulai.
- Mencegah data duplikat untuk identitas utama; nilai hanya dapat ditambahkan jika kode mata kuliah tersedia.
- Menyisipkan data mahasiswa dan mata kuliah secara terurut.
- Menampilkan hasil dalam tabel CLI dengan warna untuk membantu keterbacaan.

---

## 🖼️ Program Preview

Berikut beberapa tampilan program:

![Tampilan awal](preview/TampilanAwal.png)
![Menampilkan data mahasiswa](preview/SHOW%20MAHASISWA.png)
![Menampilkan data mata kuliah](preview/SHOW%20MK.png)
![Menampilkan data nilai](preview/SHOW%20NILAI.png)
![Menampilkan hasil join](preview/SHOW%20JOIN.png)
![Insert mahasiswa](preview/INSERT%20MAHASISWA.png)
![Insert mata kuliah](preview/INSERT%20MK.png)
![Insert nilai](preview/INSERT%20NILAI.png)
![Update mahasiswa](preview/UPDATE%20MAHASISWA.png)
![Delete mahasiswa](preview/DELETE%20Mahasiswa.png)

---

## 🗄️ Database Structure

- **MAHASISWA**
  - NIM (Primary Key)
  - Nama
  - ID Prodi
  - Kode MK

- **MK**
  - Kode MK (Primary Key)
  - Nama MK
  - SKS

- **NILAI**
  - NIM
  - Kode MK
  - Nilai
  - Grade  
  - *(Composite Key: NIM + Kode MK)*

- **PRODI**
  - ID Prodi (Primary Key)
  - Nama Prodi

---

## 📂 Project Structure

```bash
.
├── data/
│   ├── mahasiswa.dat
│   ├── mataKuliah.dat
│   ├── nilai.dat
│   └── prodi.dat
│
├── src/
│   ├── main.c
│   ├── machine.c
│   ├── design.c
│   └── header.h
│
├── preview/
│
├── QUERY_GUIDE.md
└── README.md