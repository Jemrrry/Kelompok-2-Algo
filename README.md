# Kelompok-2-Algo
# NilaiSort (C++17)

Aplikasi konsol berbasis C++17 untuk mengelola, mencari, dan memeringkatkan nilai siswa menggunakan algoritma **Selection Sort**. Proyek ini disusun untuk memenuhi Ujian Akhir Semester (UAS) mata kuliah Algoritma dan Pemrograman Dasar (RKS103), Kelas RKS 1A, Politeknik Negeri Jakarta.

## Fitur Program (Menu `0`–`7`)
1. **Tampilkan daftar nilai siswa** — menampilkan tabel ID, nama, kelas, nilai, huruf mutu (`A`–`E`), dan status (`Lulus`/`Remedial`, KKM `75`).
2. **Tambah data siswa** — menambahkan data siswa baru dengan ID otomatis dan validasi input.
3. **Ubah data nilai siswa** — memperbarui nama, kelas, dan nilai berdasarkan ID siswa.
4. **Hapus data siswa** — menghapus data siswa berdasarkan ID.
5. **Urutkan nilai siswa (Selection Sort)** — mendukung mode *Descending* (tertinggi ke terendah) dan *Ascending* (terendah ke tertinggi), dilengkapi opsi jejak iterasi serta statistik jumlah perbandingan dan pertukaran.
6. **Cari data siswa** — pencarian *case-insensitive* berdasarkan potongan nama atau kelas.
7. **Laporan nilai tertinggi dan peringkat** — menampilkan ringkasan statistik kelas (nilai tertinggi, terendah, rata-rata, jumlah lulus/remedial) dan tabel peringkat langsung di terminal.
0. **Keluar program** — menutup aplikasi dengan aman.

## Cara Kompilasi dan Menjalankan
Pastikan kompiler `g++` (GCC/MinGW dengan dukungan C++17) sudah terpasang:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic NilaiSort.cpp -o NilaiSort
./NilaiSort
```

Pada Windows PowerShell / CMD:
```powershell
g++ -std=c++17 -Wall -Wextra -pedantic NilaiSort.cpp -o NilaiSort.exe
.\NilaiSort.exe
```

## Anggota Kelompok (RKS 1A)
- Raihan Ade Sulaiman
- Gathan Abieza
- Nicola Al Ghifarri Sumbogo
- Ilyas Khalifaturrahman
- Rifki Fadlurahman
- Ghufron Abdullah Afifi
- Faidza Ramadhani Nurul H
