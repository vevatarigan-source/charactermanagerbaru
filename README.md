# TP8 — Character Manager GUI (Java Swing)

## A. Implementasi Dasar

Pada TP8 ini, aplikasi Character Manager dikembangkan menggunakan Java Swing untuk menampilkan data karakter dalam bentuk GUI (Graphical User Interface).

Implementasi yang dilakukan meliputi:

1. Membuat `MainWindow.java` di dalam package `view`.
2. Menggunakan `JFrame` sebagai jendela utama aplikasi.
3. Mengatur judul jendela dan ukuran tampilan agar sesuai.
4. Menampilkan daftar karakter secara dinamis menggunakan perulangan (`loop`).
5. Menggunakan `SwingUtilities.invokeLater()` pada `Main.java` untuk menjalankan GUI pada Event Dispatch Thread (EDT).

## B. Perluasan Data dan Mini-Challenge

Pada bagian ini dilakukan penambahan minimal dua karakter baru sehingga jumlah keseluruhan menjadi minimal lima karakter.

### 2. Mini-Challenge: Rata-rata Level

Mini-Challenge pada TP8 adalah menambahkan JLabel yang menampilkan statistik rata-rata level seluruh karakter.

Rumus yang digunakan:

Rata-rata Level = Total Seluruh Level / Jumlah Karakter

Nilai rata-rata dihitung berdasarkan data karakter yang tersedia di dalam aplikasi, sehingga hasil statistik akan berubah secara otomatis ketika data karakter ditambahkan atau diubah.

## Screenshot MainWindow
Sebelum data diubah (Gandalf level 7, rata-rata level 4.20):

![alt text](<sebelum TP8.png>)

Sesudah data diubah (Gandalf level 10, rata-rata level 4.80):

![alt text](<Sesudah TP8.png>)

### Struktur File

```text
CharacterManager/
│
├── src/
│   └── com/
│       └── unpri/
│           └── charactermanager/
│               ├── Main.java
│               │
│               ├── model/
│               │   ├── Character.java
│               │   ├── CharacterType.java
│               │   └── CharacterManager.java
│               │
│               └── view/
│                   └── MainWindow.java
│
├── screenshots/
│   ├── TP8-Sebelum.png
│   └── TP8-Sesudah.png
│
└── README.md
```

Identitas Mahasiswa

Nama Lengkap: [veva Br Tarigan]

NIM: [253303621280]

Program Studi: Sistem Informasi

Universitas: Universitas Prima Indonesia

Mata Kuliah: Java Visual

Tugas: TP8 — Character Manager

## Link Google Docs:

[https://drive.google.com/file/d/1DqS4m4wmzCzyVjb0N3m2f1O-tNe1Z3UA/view?usp=drive_link]

