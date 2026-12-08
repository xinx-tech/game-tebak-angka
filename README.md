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
