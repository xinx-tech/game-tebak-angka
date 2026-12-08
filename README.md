# game-tebak-angka
tugas pemrograman

```mermaid
flowchart TD
    A([Mulai]) --> B[Tampilkan Menu Utama]
    B --> C{Pilih Menu}

    C -->|1. Mulai Game| D[Buat Angka Rahasia 1-100]
    C -->|2. Cara Bermain| E[Tampilkan Aturan Permainan]
    C -->|3. Keluar| Z([Selesai])
    C -->|Pilihan tidak valid| B

    E --> B

    D --> F[Atur Percobaan = 0<br/>Maksimal = 7]
    F --> G[Masukkan Angka Tebakan]

    G --> H{Input Valid?}
    H -->|Tidak| I[Tampilkan Pesan Kesalahan]
    I --> G
    H -->|Ya| J[Tambah Jumlah Percobaan]

    J --> K{Periksa Tebakan}

    K -->|Benar| L[Hitung Skor]
    L --> M[Tampilkan Jumlah Percobaan dan Skor]
    
    K -->|Terlalu Kecil| N[Tampilkan Petunjuk: Terlalu Kecil]
    K -->|Terlalu Besar| O[Tampilkan Petunjuk: Terlalu Besar]

    N --> P{Percobaan < 7?}
    O --> P

    P -->|Ya| G
    P -->|Tidak| Q[Tampilkan Angka Rahasia dan Skor 0]

    Q --> R{Mau Bermain Lagi?}
    M --> R

    R -->|Ya| B
    R -->|Tidak| Z
```

## 1. Pendahuluan

Game Tebak Angka adalah aplikasi permainan sederhana berbasis teks yang dibuat menggunakan bahasa pemrograman Python. Komputer memilih sebuah angka rahasia secara acak dari 1 sampai 100, kemudian pemain berusaha menebaknya.

Pemain memiliki maksimal tujuh percobaan. Setiap tebakan akan diperiksa oleh program. Jika tebakan belum tepat, program memberikan petunjuk apakah angka yang dimasukkan terlalu kecil atau terlalu besar. Jika pemain berhasil, program menampilkan jumlah percobaan dan skor. Jika kesempatan habis, program menampilkan angka rahasia dan skor nol.

Proyek ini juga menjadi sarana praktik pemrograman Python serta kolaborasi pengembangan perangkat lunak menggunakan Git dan GitHub.

## 2. Fitur Utama

1. **Menu utama** — pilihan untuk memulai permainan, melihat cara bermain, atau keluar.
2. **Angka rahasia acak** — komputer memilih angka 1–100 menggunakan modul `random`.
3. **Tujuh kesempatan** — pemain memiliki maksimal tujuh kali percobaan.
4. **Petunjuk tebakan** — program memberi tahu jika tebakan terlalu kecil atau terlalu besar.
5. **Validasi input** — input harus berupa bilangan bulat dalam rentang 1–100. Input nonangka atau di luar rentang akan diminta ulang.
6. **Sistem skor** — skor dihitung dari sisa kesempatan: `sisa_percobaan × 10`. Skor tertinggi adalah 70 dan skor terendah jika berhasil adalah 10.
7. **Informasi hasil** — menampilkan jumlah percobaan dan skor pemain.
8. **Bermain kembali** — pemain dapat memilih `y` untuk kembali bermain atau `n` untuk berhenti.

## 3. Panduan Instalasi

