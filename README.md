# Character Manager — TP12 (Java Swing v0.5)

## Deskripsi Project

Character Manager merupakan aplikasi desktop berbasis Java Swing yang digunakan untuk mengelola dan menampilkan data karakter berdasarkan nama, role, level, HP, dan attack power.

Pada TP12, aplikasi dikembangkan dengan menerapkan berbagai Layout Manager agar tampilan lebih terstruktur, responsif ketika ukuran jendela berubah, serta mudah digunakan.

## Struktur Project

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
├── screenshots/
│   ├── TP12-Ukuran-Awal.png
│   ├── TP12-Jendela-Dilebarkan.png
│   └── TP12-Jendela-Dikecilkan.png
│
└── README.md
```

| Wilayah | Komponen | Fungsi |
|---|---|---|
| NORTH | Header | Menampilkan judul aplikasi |
| CENTER | JScrollPane | Menampilkan daftar kartu karakter |
| EAST | Panel Legenda | Menampilkan kategori role karakter |
| SOUTH | Status Bar | Menampilkan informasi status aplikasi |

**Implementasi daftar karakter:**
- Daftar karakter ditampilkan menggunakan `JScrollPane`.
- Kartu karakter dimasukkan ke dalam panel pembungkus.
- Panel pembungkus dimasukkan ke dalam `JScrollPane`.
- `scroll.setPreferredSize()` digunakan untuk menentukan ukuran awal area scroll.

**Implementasi legenda:**
- Menggunakan `BoxLayout` dengan arah `Y_AXIS`.
- Menggunakan `Box.createVerticalStrut()` untuk memberikan jarak.
- Menggunakan `Box.createVerticalGlue()` untuk mengatur ruang kosong.
- Data legenda dibuat secara dinamis menggunakan `CharacterType.values()`.

**Ketentuan tambahan:**
- Tidak menggunakan `setLayout(null)`.
- Tidak menuliskan warna dan font secara hardcode di `MainWindow`.
- Package `model` tidak mengalami perubahan pada TP12.

#### 1. Mini-Challenge Status Bar

Status bar dikembangkan agar menampilkan dua informasi, yaitu:
- Sebelah kiri: informasi jumlah karakter atau status aplikasi.
- Sebelah kanan: tulisan `v0.5`.

Dengan menggunakan pengaturan layout yang tepat, kedua informasi dapat ditampilkan pada sisi yang berbeda.

#### 3. Panel Tambahan

Panel tambahan yang digunakan adalah panel statistik dengan layout `GridLayout` 2x2.

Panel ini digunakan untuk menampilkan informasi statistik karakter, seperti:
- Total karakter.
- Jumlah Warrior.
- Jumlah Mage.
- Jumlah Archer dan Healer.

**Alasan memilih GridLayout:**

GridLayout dipilih karena dapat membagi komponen menjadi baris dan kolom dengan ukuran yang sama sehingga informasi statistik terlihat rapi dan mudah dibaca.

**Layout yang ditolak:**

FlowLayout tidak dipilih karena komponen akan disusun mengikuti ruang horizontal yang tersedia dan dapat berpindah baris ketika ukuran jendela berubah. Untuk panel statistik, GridLayout lebih sesuai karena posisi informasi tetap teratur dalam bentuk tabel.

#### 4. Pengujian Resize Window

Pengujian dilakukan dengan mengubah ukuran jendela aplikasi untuk melihat perilaku Layout Manager.

| Pengujian | Prediksi | Hasil Pengamatan |
|---|---|---|
| Ukuran awal | Semua panel terlihat dengan susunan normal. | Diisi berdasarkan screenshot |
| Jendela dilebarkan | Area daftar karakter memperoleh ruang lebih luas. | Diisi berdasarkan screenshot |
| Jendela dikecilkan | Area daftar karakter menjadi lebih sempit dan scrollbar dapat digunakan. | Diisi berdasarkan screenshot |

#### Screenshot 

**A. Tampilan Ukuran Awal**

Masukkan screenshot aplikasi dengan ukuran jendela awal.

![alt text](<TP12 awal.png>)

**B. Tampilan Jendela Dikecilkan**

Masukkan screenshot aplikasi setelah jendela dilebarkan.

![alt text](<TP12 kecil.png>)

**C. Tampilan Jendela Dilebarkan**

Masukkan screenshot aplikasi setelah jendela dikecilkan hingga scrollbar terlihat.

![alt text](<TP12 lebar.png>)

### 6. Struktur Panel Bersarang

Aplikasi Character Manager menggunakan struktur panel bersarang agar setiap bagian tampilan memiliki fungsi masing-masing. Panel utama menggunakan `BorderLayout` untuk mengatur posisi header, daftar karakter, legenda, dan status bar. Di dalam area daftar karakter terdapat panel pembungkus yang menampung seluruh kartu karakter sebelum dimasukkan ke dalam `JScrollPane`. Sementara itu, panel legenda menggunakan `BoxLayout` agar kategori karakter tersusun secara vertikal dan rapi.

Nama Lengkap: [Veva Br Tarigan]

NIM: [253303621280]
## Link Google Docs:

[https://drive.google.com/file/d/1-w-3W_OrsRWNl7dHDvfXjfuEaTqBI2gd/view?usp=sharing]

