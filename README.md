<div align="center">

# 📚 Perpustakaan Digital
### SD Negeri Cancung 1 Bubulan — Kabupaten Bojonegoro

**Katalog Literasi & Buku Resmi Berbasis Tautan (Hemat Penyimpanan Drive)**

[![Live Demo](https://img.shields.io/badge/Demo%20Live-GitHub%20Pages-0F766E?style=for-the-badge)](https://idhenovian.github.io/perpustakaan/)
[![Backend](https://img.shields.io/badge/Database-Google%20Sheets-16A34A?style=for-the-badge)](https://workspace.google.com/products/sheets/)
[![Automation](https://img.shields.io/badge/API-Google%20Apps%20Script-D97706?style=for-the-badge)](https://developers.google.com/apps-script)
[![Sekolah](https://img.shields.io/badge/Satuan%20Pendidikan-SDN%20Cancung%201%20Bubulan-1E293B?style=for-the-badge)](#)

</div>

---

## ✨ Gambaran Umum

**Perpustakaan Digital SD Negeri Cancung 1 Bubulan** dirancang agar siswa dapat menjelajahi koleksi bacaan digital secara cepat dan terstruktur **tanpa menyimpan file PDF/buku berukuran besar di Google Drive sekolah**. Sistem bekerja sebagai katalog terkurasi (*curated link*) yang mengarahkan langsung ke sumber bacaan resmi sekaligus mencatat **Jurnal Baca** siswa ke Google Sheets.

---

## 🖼️ Tampilan Aplikasi & Galeri

> *Catatan: Pastikan file gambar tersedia di folder `screenshots/` pada repositori ini (atau ganti path gambar ke URL gambar yang valid).*

| Tampilan Katalog Utama | Pencarian & Filter Kategori / Kelas |
| :---: | :---: |
| ![Tampilan Katalog Perpustakaan Digital](screenshots/katalog-utama.png) | ![Pencarian dan Filter Buku](screenshots/filter-katalog.png) |
| Halaman utama katalog buku dengan kartu sampul & tombol baca | Filter cepat berdasarkan judul, kategori, dan jenjang/kelas |

| Formulir Jurnal Baca Siswa | Sumber Bacaan Resmi (Budi Kemendikdasmen) |
| :---: | :---: |
| ![Formulir Jurnal Baca](screenshots/jurnal-baca.png) | ![Portal Buku Digital Budi](screenshots/portal-budi.png) |
| Pencatatan nama, kelas, judul buku, dan pesan moral siswa | Akses langsung ke buku cerita rakyat, petualangan, dan literasi |

---

## 🚀 Fitur Utama

* **Hemat Kuota Penyimpanan:** Tidak menyimpan file buku di Google Drive; database hanya menyimpan metadata dan tautan baca.
* **Pencarian & Filter Dinamis:** Cari berdasarkan judul atau penulis, serta saring otomatis berdasarkan **Kategori** (*Cerita Rakyat*, *Petualangan*, dll.) dan **Kelas / Jenjang**.
* **Akses Bacaan Resmi:** Terhubung ke tautan buku digital resmi seperti **Budi Kemendikdasmen**, **SIBI**, dan **Let's Read**.
* **Jurnal Baca Terintegrasi:** Siswa dapat mengisi kesimpulan/pesan moral singkat yang otomatis masuk ke sheet `JurnalBaca` pada Google Sheets.
* **Mudah Diperbarui:** Menambah atau mengubah daftar buku cukup melalui Google Sheets tanpa perlu mengubah kode tampilan.

---

## 🏗️ Arsitektur Sistem

```text
[ Google Sheets: Buku & JurnalBaca ]
                 ▲
                 │  JSON (doGet) / Simpan Jurnal (doPost)
                 ▼
[ Google Apps Script Web App (/exec) ]
                 ▲
                 │  Fetch API
                 ▼
[ Frontend HTML/CSS/JS (GitHub Pages) ] ──► [ Portal Buku Resmi (Tab Baru) ]
