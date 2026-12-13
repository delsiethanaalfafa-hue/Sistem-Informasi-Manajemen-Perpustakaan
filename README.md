# Sistem Informasi Manajemen Perpustakaan

Tugas Besar mata kuliah **Analisis dan Desain Perangkat Lunak (ADPL)**
Program Studi Informatika, Fakultas Sains dan Teknologi, UIN K.H. Abdurrahman Wahid Pekalongan.

- **Kelompok:** 4
- **Dosen pengampu:** Muhammad Sholeh
- **Studi kasus:** Sistem Informasi Manajemen Perpustakaan (fokus pada sirkulasi dan laporan perpustakaan)

## Anggota dan Pembagian Fitur

| Nama | NIM | Kode FR | Fitur |
|---|---|---|---|
| Sausan Aliyah Syarifah | 60225061 | FR-01 | Login dan registrasi pengguna |
| Neysa Alzena | 60225043 | FR-02 | Pengelolaan dan pencarian data buku |
| Delsie Thana Alfafa | 60225069 | FR-03 | Peminjaman, pengajuan, validasi, dan pengembalian buku |
| Melani Nafisa (Ella) | 60225077 | FR-04 | Pengelolaan data anggota, dashboard, dan laporan |

## Status Progres

| Progres | Cakupan | Tag | Status |
|---|---|---|---|
| Progres 1 | Laporan Bab I sampai III dan diagram UML | `v1-progres1` | Selesai |
| Progres 2 | Pengerjaan sampai akhir: laporan lengkap, diagram, prototype, dan screenshot | `v2-progres2` | Selesai |
| Progres 3 | Revisi fitur berdasarkan masukan dosen, antara lain alur peminjaman yang memerlukan validasi petugas | `v3-final` | Selesai |

## Isi Repositori

```
laporan/       Laporan_Tugas_Besar_ADPL_Kelompok4.pdf (Bab I sampai V)
diagram/       Use Case, Class, Activity, dan Sequence dalam JPG
prototype/     sistem_perpustakaan_kampus.html (kode sumber prototype)
screenshot/    Bukti implementasi per anggota (FR-01 sampai FR-04)
```

## Menjalankan Prototype

Buka `prototype/sistem_perpustakaan_kampus.html` di browser (klik dua kali). Tidak perlu instalasi.
Data tersimpan di browser; tombol **Reset data demo** (menu Riwayat, akun petugas atau admin) mengembalikan data awal.

| Username | Password | Peran |
|---|---|---|
| admin | admin123 | Admin |
| petugas | petugas123 | Petugas (pustakawan) |
| budi | budi123 | Anggota S1 (A001) |
| siti | siti123 | Anggota S2 (A002), ada keterlambatan |
| andi | andi123 | Anggota S1 (A003), batas pinjam tercapai |
| dewi | dewi123 | Anggota nonaktif (A004) |
| rina | rina123 | Anggota S1 Skripsi (A005) |
| hendra | hendra123 | Dosen (A006) |

## Referensi Kebutuhan

Aturan sirkulasi (batas pinjam per jenjang, masa pinjam, dan denda) bersumber dari
*Panduan Praktis Perpustakaan UIN K.H. Abdurrahman Wahid Pekalongan Tahun 2024*.
Aturan tambahan kelompok dinyatakan sebagai asumsi pada laporan Bab II subbab 2.6.
