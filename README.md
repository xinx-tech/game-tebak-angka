# game-tebak-angka
tugas pemrograman

 D --> F[Atur Percobaan Maksimal 7]
    F --> G[Masukkan Tebakan]
    G --> H{Apakah Tebakan Benar?}
    
    H -->|Ya| I[Menampilkan Pesan Menang]
    H -->|Tidak| J{Tebakan Terlalu Besar?}
    
    J -->|Ya| K[Tampilkflowchart TD
    A([Mulai]) --> B[Menampilkan Main Menu]
    B --> C{Pilih Menu}
    
    C -->|1. Mulai Game| D[Komputer Menghasilkan Angka Rahasia]
    C -->|2. Cara Bermain| E[Menampilkan Instruksi Permainan]
    C -->|3. Keluar| Z([Selesai])
    C -->|Pilihan Tidak Valid| B
    
    E --> Ban Petunjuk Terlalu Besar]
    J -->|Tidak| L[Tampilkan Petunjuk Terlalu Kecil]
    
    K --> M{Percobaan Masih Tersedia?}
    L --> M
    
    M -->|Ya| G
    M -->|Tidak| N[Menampilkan Angka Rahasia]
    I --> O[Menampilkan Hasil Permainan]
    N --> O
    
    O --> P{Bermain Lagi?}
    P -->|Ya| D
    P -->|Tidak| B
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

