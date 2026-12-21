# TP5 — Character Manager
## Implementasi Core, Mini-Challenge, dan Fitur Analitik

---

## 1. Deskripsi Project

Character Manager merupakan program sederhana berbasis Java yang digunakan untuk mengelola data karakter. Program ini menerapkan konsep Object-Oriented Programming (OOP), khususnya penggunaan class, object, constructor, encapsulation, reference, static variable, dan method.

Project ini dikembangkan sebagai implementasi materi AP6 dengan tujuan memahami bagaimana objek dikelola melalui sebuah class manager serta bagaimana menjaga keamanan data agar tidak dapat diubah secara langsung dari luar class.

## 2.Fitur mandiri getTypeSummary()
getTypeSummary() merangkum jumlah karakter untuk setiap tipe (WARRIOR, MAGE, ARCHER, HEALER) dalam satu String, misalnya untuk ditampilkan di GUI pada sprint berikutnya. Method ini mengembalikan String, bukan characterList atau salinannya, karena String tidak dapat diubah dari luar. Pemanggil hanya menerima hasil hitungan dan tidak pernah memegang reference ke list internal, sehingga Encapsulation terjaga dan perubahan data hanya bisa lewat addCharacter() dan removeCharacter(). Method memakai CharacterType.values(), sehingga jika kelak ditambah tipe baru seperti NECROMANCER, method ini otomatis ikut menghitungnya tanpa perlu diubah.

## 3.Screenshot Hasil Program
Berikut merupakan bukti hasil program Character Manager yang berhasil dijalankan melalui terminal
![alt text](<Hasil Terminal TP5.png>)

## 4. Struktur Folder Project

Struktur folder project:

```text
CharacterManager/
│
├── src/
│   └── com/
│       └── unpri/
│           └── charactermanager/
│               ├── model/
│               │   ├── Character.java
│               │   ├── CharacterType.java
│               │   └── CharacterManager.java
│               │
│               └── Main.java
│
└── README.md
```

---

Nama Lengkap: [Veva Br Tarigan]
NIM: [253303621280]
Program Studi: Sistem Informasi
Universitas: Universitas Prima Indonesia
Mata Kuliah: Java Visual
Tugas: TP5 — Character Manager

## 5. Dokumentasi Analisis Desain & Ekosistem Java
Dokumen analisis Bagian D dapat diakses melalui Google Docs berikut:

Link Google Docs: [https://drive.google.com/file/d/1blpPkhsRcbJVtXTYbbwyqhOFc7aUapwC/view?usp=drive_link]


