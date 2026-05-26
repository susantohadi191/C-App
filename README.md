# 💰 C-App

> Aplikasi keuangan sederhana berbasis C++ dengan penyimpanan data menggunakan file teks.

---

## 📖 Tentang Proyek

**C-App** adalah aplikasi keuangan sederhana yang dibangun menggunakan **C++** sebagai eksplorasi awal pemrograman berorientasi objek dan manajemen file. Aplikasi ini berjalan di terminal/command-line dan memungkinkan pengguna untuk mencatat transaksi keuangan, melihat saldo, serta mengelola data pelanggan.

Proyek ini dibuat sebagai latihan penerapan konsep dasar C++ seperti struktur data, file I/O, dan logika program sederhana.

---

## ✨ Fitur Utama

- 💳 Pencatatan saldo dan transaksi keuangan
- 👥 Manajemen data pelanggan
- 📁 Penyimpanan data persisten menggunakan file teks (`.txt`)
- 🖥️ Antarmuka berbasis command-line yang sederhana
- 🔄 Operasi dasar: tambah, lihat, dan kelola catatan keuangan

---

## 🛠️ Teknologi yang Digunakan

| Komponen | Detail |
|---|---|
| Bahasa | C++ |
| Penyimpanan | File teks (`bookSaldo.txt`, `dataPelanggan.txt`) |
| Compiler | G++ / MinGW |
| Platform | Windows (tersedia `.exe`) |

---

## 🗂️ Struktur File

```
C-App/
├── UjiCoba.cpp         # Source code utama aplikasi
├── UjiCoba.exe         # File executable (Windows)
├── bookSaldo.txt       # File penyimpanan data saldo & transaksi
└── dataPelanggan.txt   # File penyimpanan data pelanggan
```

---

## 🚀 Cara Menjalankan

**Opsi 1 — Jalankan langsung (Windows):**
```bash
# Klik dua kali file UjiCoba.exe
# atau jalankan via Command Prompt:
./UjiCoba.exe
```

**Opsi 2 — Compile dari source code:**
```bash
# Clone repository
git clone https://github.com/susantohadi191/C-App.git
cd C-App

# Compile dengan G++
g++ UjiCoba.cpp -o UjiCoba

# Jalankan
./UjiCoba
```

---

## 💡 Pengalaman Pengerjaan

Proyek ini adalah salah satu proyek pertama yang dikerjakan menggunakan C++ dan menjadi titik awal pemahaman tentang bagaimana program berinteraksi dengan sistem file. Tantangan utama yang dihadapi adalah mengelola data secara persisten tanpa database — solusinya menggunakan file `.txt` sebagai media penyimpanan sederhana.

Dari proyek ini, didapatkan pemahaman mendalam tentang:
- **File I/O di C++** menggunakan `fstream`
- **Struktur logika program** dengan kondisi dan perulangan
- **Manajemen memori** dan pointer dasar di C++
- Pentingnya **validasi input** agar program tidak crash saat menerima data yang tidak sesuai

---

## 👤 Developer

**Hadi Susanto** — [linkedin.com/in/hadisusanto191](https://linkedin.com/in/hadisusanto191)
