# 🚌 Sistem Transportasi Kota (Graph + Priority Queue) Kelompok 3 PTI B 2024

![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![Algorithm](https://img.shields.io/badge/Algorithm-Dijkstra-orange?style=flat-square)
![Structure](https://img.shields.io/badge/Data%20Structure-Graph%20%26%20Heap-blue?style=flat-square)

> **Aplikasi penentu rute tercepat dalam kota menggunakan implementasi Graph dan optimasi Priority Queue.**

---

## 📖 Deskripsi Project

Sistem ini adalah simulasi navigasi kota yang dirancang untuk menentukan rute paling efisien antara dua lokasi. Aplikasi ini memodelkan peta kota sebagai **Graph**, di mana lokasi adalah simpul (node) dan jalan adalah sisi (edge) dengan bobot tertentu (jarak atau waktu).

Inti dari proyek ini adalah implementasi **Algoritma Dijkstra** yang dikombinasikan dengan **Min-Heap (Priority Queue)** untuk menjamin pencarian jalur terpendek yang cepat dan akurat.

### 🎯 Tujuan Project
* Mengimplementasikan algoritma pencarian jalur terpendek (**Dijkstra**).
* Mengelola data rute dan kota secara terstruktur dan efisien.
* Mendemonstrasikan penggunaan struktur data lanjut dalam kasus nyata.

---

## 🛠️ Struktur Data

Project ini dibangun menggunakan konsep fundamental berikut:

| Komponen | Implementasi | Fungsi |
| :--- | :--- | :--- |
| **Graph Berbobot** | Adjacency List | Representasi peta (Simpul = Lokasi, Edge = Jarak). |
| **Priority Queue** | Min-Heap | Optimasi pemilihan node dengan bobot terkecil pada Dijkstra. |
| **Node (Vertex)** | Struct/Class | Menyimpan data nama kota/lokasi. |
| **Edge** | Struct/Class | Menyimpan bobot jarak antar kota. |

---

## 🚀 Fitur Utama

Berikut adalah fitur kapabilitas utama dari aplikasi ini:
*  Tambah kota (node)
*  Tambah jalan (edge) dengan bobot jarak
*  Cari rute tercepat antar dua lokasi
*  Tampilkan jalur dan total jarak

---

## 💻 Contoh Penggunaan

Simulasi alur program ketika dijalankan di terminal:

```text
========================================
  SISTEM NAVIGASI TRANSPORTASI KOTA
       (Algoritma Dijkstra)
========================================
  1. Tambah Kota Baru
  2. Tambah Jalan Antar Kota
  3. Cari Rute Tercepat
  4. Lihat Semua Kota
  5. Lihat Semua Jalan
  6. Keluar
========================================
Pilihan: 1

-> Masukkan Nama Kota: Jombang

[OK] Kota 'Jombang' berhasil ditambahkan.
...
========================================
  SISTEM NAVIGASI TRANSPORTASI KOTA
       (Algoritma Dijkstra)
========================================
  1. Tambah Kota Baru
  2. Tambah Jalan Antar Kota
  3. Cari Rute Tercepat
  4. Lihat Semua Kota
  5. Lihat Semua Jalan
  6. Keluar
========================================
Pilihan: 2

-> Kota Asal: Jombang
-> Kota Tujuan: Mojokerto
-> Jarak (km): 29
[OK] Jalan Jombang <-> Mojokerto (29 km) berhasil ditambahkan.
...
========================================
  SISTEM NAVIGASI TRANSPORTASI KOTA
       (Algoritma Dijkstra)
========================================
  1. Tambah Kota Baru
  2. Tambah Jalan Antar Kota
  3. Cari Rute Tercepat
  4. Lihat Semua Kota
  5. Lihat Semua Jalan
  6. Keluar
========================================
Pilihan: 2

-> Kota Asal: Jombang
-> Kota Tujuan: Lamongan
-> Jarak (km): 69
[OK] Jalan Jombang <-> Lamongan (69 km) berhasil ditambahkan.
...
========================================
  SISTEM NAVIGASI TRANSPORTASI KOTA
       (Algoritma Dijkstra)
========================================
  1. Tambah Kota Baru
  2. Tambah Jalan Antar Kota
  3. Cari Rute Tercepat
  4. Lihat Semua Kota
  5. Lihat Semua Jalan
  6. Keluar
========================================
Pilihan: 3

-> Kota Awal: Surabaya
-> Kota Tujuan: Jombang

========================================
       RUTE TERCEPAT DITEMUKAN
========================================
Dari: Surabaya
Ke  : Jombang
----------------------------------------
Total Jarak: 85 km
Jumlah Kota: 4 kota
----------------------------------------
Jalur:
  1. surabaya ->
  2. sidoarjo ->
  3. mojokerto ->
  4. jombang
...
========================================
  SISTEM NAVIGASI TRANSPORTASI KOTA
       (Algoritma Dijkstra)
========================================
  1. Tambah Kota Baru
  2. Tambah Jalan Antar Kota
  3. Cari Rute Tercepat
  4. Lihat Semua Kota
  5. Lihat Semua Jalan
  6. Keluar
========================================
Pilihan: 4

========================================
       DAFTAR KOTA TERDAFTAR
========================================
  1. gresik (2 koneksi)
  2. jombang (2 koneksi)
  3. lamongan (4 koneksi)
  4. mojokerto (3 koneksi)
  5. pasuruan (1 koneksi)
  6. sidoarjo (3 koneksi)
  7. surabaya (3 koneksi)
...
========================================
  SISTEM NAVIGASI TRANSPORTASI KOTA
       (Algoritma Dijkstra)
========================================
  1. Tambah Kota Baru
  2. Tambah Jalan Antar Kota
  3. Cari Rute Tercepat
  4. Lihat Semua Kota
  5. Lihat Semua Jalan
  6. Keluar
========================================
Pilihan: 5

========================================
         DAFTAR JALAN (EDGE)
========================================
  1. gresik <-> surabaya (21 km)
  2. gresik <-> lamongan (24 km)
  3. jombang <-> mojokerto (29 km)
  4. jombang <-> lamongan (69 km)
  5. lamongan <-> surabaya (45 km)
  6. lamongan <-> mojokerto (66 km)
  7. mojokerto <-> sidoarjo (30 km)
  8. pasuruan <-> sidoarjo (32 km)
  9. sidoarjo <-> surabaya (26 km)
...
========================================
  SISTEM NAVIGASI TRANSPORTASI KOTA
       (Algoritma Dijkstra)
========================================
  1. Tambah Kota Baru
  2. Tambah Jalan Antar Kota
  3. Cari Rute Tercepat
  4. Lihat Semua Kota
  5. Lihat Semua Jalan
  6. Keluar
========================================
Pilihan: 6

========================================
  Terima kasih telah menggunakan
  Sistem Navigasi Transportasi!
========================================
 ``` 
Sekian dari Kelompok 3 PTI B 2024 (038,059,062) Terima Kasih ~
