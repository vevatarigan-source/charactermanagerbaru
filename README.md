# Character Manager — TP14 Sprint-6
---

## Deskripsi Proyek

Character Manager merupakan aplikasi berbasis Java yang digunakan untuk mengelola data karakter. Aplikasi ini dikembangkan menggunakan konsep Object-Oriented Programming (OOP) dan Java Swing sebagai antarmuka pengguna.

Pada TP14, aplikasi dikembangkan dengan menambahkan `CharacterFormPanel` sebagai form input karakter dan meningkatkan validasi pada View maupun Model.

Pengembangan ini bertujuan agar aplikasi mampu menangani input yang tidak valid, mencegah nama karakter duplikat, membatasi level karakter, serta menampilkan pesan kesalahan yang mudah dipahami pengguna.

## Struktur Folder

```text
CharacterManager/
│
├── src/
│   ├── model/
│   │   ├── Character.java
│   │   ├── CharacterType.java
│   │   └── CharacterManager.java
│   │
│   └── view/
│       ├── CharacterFormPanel.java
│       ├── MainWindow.java
│       └── AppTheme.java
│
├── screenshots/
│   ├── tp3.png
│   ├── tp5.png
│   ├── tp8-sebelum.png
│   ├── tp8-sesudah.png
│   ├── tp10-sebelum.png
│   ├── tp10-sesudah.png
│   ├── tp12-awal.png
│   ├── tp12-kecil.png
│   ├── tp12-lebar.png
│   ├── tp14-error-duplikat.png
│   ├── tp14-error-kosong.png
│   ├── tp14-error-spasi-ganda.png
│   ├── tp14-minichallenge.png
│   └── tp14-sukses.png
│
├── README.md
```

---

## Implementasi CharacterFormPanel

Pada TP14, dibuat `CharacterFormPanel` di package `view` dengan tiga komponen utama:

| Komponen | Fungsi |
|---|---|
| JTextField | Menginput nama karakter |
| JComboBox<CharacterType> | Memilih jenis karakter |
| JSpinner | Menginput level karakter dari 1 sampai 99 |

Form menggunakan validasi agar data yang dimasukkan pengguna sesuai dengan ketentuan aplikasi.

## Validasi Nama

Method `validateName` melakukan pemeriksaan secara berurutan:

1. Kelengkapan: memastikan nama tidak kosong.
2. Panjang: memastikan nama tidak melebihi batas yang ditentukan.
3. Format: memastikan nama mengikuti aturan penulisan.
4. Keunikan: memastikan nama belum digunakan karakter lain.

Input nama dibersihkan menggunakan `trim()` sebelum diproses.

Method `validateName` hanya bertugas mengembalikan pesan kesalahan atau `null` jika input valid, bukan mengubah komponen Swing.

## Validasi Model

Validasi pada Model dilakukan melalui konstruktor `Character`.

Konstruktor menolak:
- Nama kosong.
- Role bernilai `null`.
- Level kurang dari 1.
- Level lebih dari 99.

Jika data tidak memenuhi aturan, Model melempar `IllegalArgumentException`.

Selain itu, `CharacterManager` memiliki method `isNameTaken()` untuk memeriksa nama karakter yang sudah digunakan.

Package `model` tidak menggunakan import `javax.swing` maupun `java.awt`, sehingga Model tetap terpisah dari antarmuka pengguna.

##  Mini-Challenge: Batas Level MAGE

Aturan tambahan diterapkan pada Model:

**Karakter dengan role MAGE tidak boleh memiliki level di atas 60.**

Jika pengguna memasukkan MAGE dengan level lebih dari 60, Model akan melempar `IllegalArgumentException` dengan pesan kesalahan yang sesuai.

Pesan tersebut ditampilkan oleh form melalui `ex.getMessage()` tanpa perlu mengubah aturan validasi di `CharacterFormPanel`.

## Dua Aturan Validasi Tambahan

### Aturan 1 — Larangan Spasi Ganda

Nama karakter tidak boleh memiliki dua spasi berurutan.

Contoh:
- `Dark Knight` → valid.
- `Dark  Knight` → tidak valid.

**Lapisan:** View.

Alasan: aturan ini berkaitan dengan format penulisan input pengguna sehingga lebih tepat diperiksa pada form.

### Aturan 2 — Maksimal 20 Karakter dalam Daftar

Jumlah karakter yang dapat disimpan dibatasi maksimal 20 karakter.

**Lapisan:** Model (`CharacterManager`).

Alasan: batas jumlah karakter merupakan aturan pengelolaan data yang harus tetap berlaku meskipun data ditambahkan dari sumber lain, bukan hanya melalui form.

---

## Screenshot TP14
Error nama kosong (pesan inline merah, border merah, kursor kembali ke field nama):
![alt text](<TP14 error-kosong.png>)

Error nama sudah dipakai (deteksi duplikat case-insensitive):
![alt text](<TP14 error-duplikat.png>)

Input valid berhasil disimpan (kartu baru langsung muncul & pesan hijau):
![alt text](<TP14 sukses.png>)

Bukti Mini-Challenge (aturan konsistensi MAGE maksimal level 60 dari Model):
![alt text](<TP14 Minichallege.png>)

Bukti aturan baru (larangan spasi ganda di View):
![alt text](<TP14 error-spasi-ganda.png>)

## Tabel Uji (Matriks Input)
No	Input	Hasil Diharapkan	Hasil Nyata	Lapisan yang Menangkap
1	Nama: (kosong)	Pesan "Nama wajib diisi", border merah di field nama, kursor kembali ke field	Sesuai harapan; jumlah karakter tetap 8[cite: 6]	View (validateName — kelengkapan)[cite: 1]
2	Nama: "   " (hanya spasi)	Dianggap kosong setelah trim(), pesan "Nama wajib diisi"	Sesuai harapan; spasi tepi dibersihkan lalu ditolak[cite: 1]	View (trim() + validateName)[cite: 1]
3	Nama: Ab (2 huruf)	Pesan "Nama harus 3-20 karakter", border merah	Sesuai harapan; ditolak sebelum masuk Model[cite: 1]	View (validateName — panjang)[cite: 1]
4	Nama: Arjuna123	Pesan "Nama hanya huruf dan spasi", border merah	Sesuai harapan; angka ditolak oleh regex [A-Za-z ]+[cite: 1]	View (validateName — format)[cite: 1]
5	Nama: arjuna (huruf kecil)	Pesan "Nama sudah dipakai", border merah	Sesuai harapan; terdeteksi sama dengan "Arjuna"[cite: 7]	Model (CharacterManager.isNameTaken)[cite: 1]
6	Nama: Bima, Role: MAGE, Level: 8	Tersimpan; kartu baru muncul di daftar; pesan hijau "Tersimpan: Bima"; form di-reset	Sesuai harapan; total karakter naik menjadi 9[cite: 5]	Lolos semua lapisan (Sukses)[cite: 1]
7	Nama: 21 huruf (Abcdefghijklmnopqrstu)	Pesan "Nama harus 3-20 karakter", border merah	Sesuai harapan; melebihi batas maksimal 20 karakter[cite: 1]	View (validateName — panjang)[cite: 1]
8	Nama: "  Bima Sakti  "	Tersimpan sebagai "Bima Sakti" tanpa spasi berlebih di awal/akhir	Sesuai harapan; spasi tepi dibuang oleh trim()[cite: 1]	View (trim()) 
→
 Model
9	Level: ketik 500 di JSpinner lalu Simpan	Tidak ada karakter level > 99 yang masuk ke daftar	Saat Simpan ditekan, commitEdit() otomatis mengembalikan nilai spinner ke batas maksimum 99 sehingga level 500 tidak pernah terkirim	View (SpinnerNumberModel + commitEdit())[cite: 1]
10	Nama: Aurora, Role: MAGE, Level: 61 (Mini-Challenge)	Ditolak dengan pesan "Level MAGE maksimal 60" dan border merah pada level	Sesuai harapan; pesan dari Model tampil otomatis tanpa mengubah CharacterFormPanel[cite: 1, 4]	Model (Konstruktor Character)[cite: 1]
11	Nama: Bima  Sakti (Aturan Baru 1 — spasi ganda)	Pesan "Nama tidak boleh mengandung spasi ganda", border merah pada nama	Pesan error tampil dan karakter ditolak, namun teks pada messageLabel terpotong menjadi "Nama tidak boleh mengandung s..." karena lebar panel kiri 250px[cite: 8]	View (validateName — format)
12	Tambah karakter ke-16 saat daftar berisi 15 karakter (Aturan Baru 2)	Ditolak dengan pesan "Daftar penuh (maksimal 15 karakter)"	Sesuai harapan; penambahan dibatalkan dan pesan dari Model tampil di form	Model (CharacterManager.addCharacter)

## Identitas & Analisis Bagian D
Nama : Veva Br tarigan

Nim : 253303621280

Analisis Input & Validasi (Google Docs):
[https://docs.google.com/document/d/1qE5KV1aexD1IsVRLbnMK0WE2_hyvP6VkfhXgVlIfvO8/edit?usp=sharing]