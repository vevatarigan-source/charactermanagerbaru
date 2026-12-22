# TP10 — Character Manager Sprint #4
## AppTheme, Styling, dan Mini-Challenge

---

## 1. Deskripsi Proyek

TP10 merupakan pengembangan aplikasi Character Manager pada Sprint #4 dengan menerapkan tema visual menggunakan class `AppTheme.java`.

Pada tahap ini, tampilan aplikasi diperbaiki agar lebih menarik, konsisten, dan mudah digunakan. Pengaturan warna, font, dan border dipusatkan di dalam `AppTheme`, sehingga `MainWindow` tidak perlu membuat pengaturan tampilan secara berulang.

Selain itu, aplikasi dikembangkan dengan menambahkan variasi karakter berdasarkan role dan level, serta menerapkan Mini-Challenge untuk memberikan tampilan khusus kepada karakter dengan level tinggi.
## Screenshot sebelum (v0.3) dan sesudah (v0.4)

Sebelum (v0.3):
![alt text](<Sebelum v03 TP10.png>)

Sesudah (v0.4):
![alt text](<Sesudah V04 TP10.png>)

## Mengapa Warna Disimpan di AppTheme dan Bukan di Character?

Warna disimpan di dalam AppTheme karena warna merupakan bagian dari tampilan aplikasi atau View, bukan bagian dari data karakter. Class Character seharusnya hanya bertanggung jawab menyimpan informasi seperti nama, role, level, HP, dan Attack Power. Dengan memisahkan pengaturan warna, kode program menjadi lebih terstruktur dan mudah dikelola. Selain itu, perubahan tema tidak perlu mengubah class Model sehingga prinsip pemisahan tanggung jawab dalam MVC tetap terjaga.

## 2. Struktur Project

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
│                   ├── MainWindow.java
│                   └── AppTheme.java
│
└── README.md
```

## 3. Implementasi AppTheme

Class `AppTheme.java` digunakan sebagai pusat pengaturan tampilan aplikasi.

Komponen yang diterapkan meliputi:

- Minimal tiga warna untuk tampilan aplikasi.
- Tiga jenis font untuk judul, isi, dan informasi karakter.
- Border untuk memperindah kartu karakter.
- Method `colorFor()` untuk menentukan warna berdasarkan role karakter.

Dengan adanya `AppTheme`, pengaturan tampilan menjadi lebih terorganisasi dan mudah diperbarui.

## 4. Implementasi MainWindow v0.4

Pada versi v0.4, `MainWindow` menggunakan pengaturan tema dari `AppTheme`.

Beberapa perubahan yang dilakukan:

1. Kartu karakter memiliki warna sesuai role masing-masing.
2. Komponen Swing menggunakan `setOpaque(true)` agar warna latar dapat terlihat.
3. Pengaturan ukuran jendela menggunakan `pack()`.
4. Warna, font, dan border diambil dari `AppTheme`.
5. Tampilan karakter dibuat lebih rapi dan konsisten.

Nama Lengkap: [Veva Br Tarigan]

NIM: [253303621280]

Program Studi: Sistem Informasi

Universitas: Universitas Prima Indonesia

Mata Kuliah: Java Visual

Tugas: TP10 — Character Manager

## Link Google Docs:

[https://drive.google.com/file/d/131aAg4BB_KGFURBv_Vdb29IWTWuy1Dmu/view?usp=drive_link]
