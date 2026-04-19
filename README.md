# Finite State Machine 
Deployed website: https://locelyy.github.io/FiniteStateMachine/

Anggota Kelompok 5:
- Kartika Nana Naulita (5025241021)
- Safa Mashita (5025241022)
- Acquirell Kriswanto (5025241035)

Program ini dibuat untuk memenuhi tugas mata kuliah Teori Bahasa dan Otomata.
Tujuan dari program ini adalah untuk membantu memahami konsep Finite State Machine (FSM) dalam menentukan apakah suatu string termasuk dalam bahasa formal tertentu.

### Program ini memeriksa apakah sebuah string biner termasuk dalam bahasa:
```
L = { x ∈ (0+1)⁺ | x berakhir dengan 1 dan tidak mengandung substring "00" }
```
Artinya:

Sebuah string akan diterima (accepted) jika:

- Hanya terdiri dari karakter 0 dan 1
- Berakhir dengan karakter 1
- Tidak memiliki substring "00"

Jika salah satu kondisi tidak terpenuhi, maka string akan ditolak (rejected).

### Konsep yang Digunakan

Program ini mengimplementasikan:

Deterministic Finite Automaton (DFA)
State:
S → Start state
A → Pernah membaca 0
B → State penerima (accept state)
C → Trap state (jika ditemukan "00")
Transition function:
```
S: { 0 → A, 1 → B }
A: { 0 → C, 1 → B }
B: { 0 → A, 1 → B }
C: { 0 → C, 1 → C }
```

### Fitur Program
- Cek string secara langsung
- Visualisasi FSM (diagram state)
- State trace (langkah perpindahan state)
- Contoh string (accepted & rejected)
- History input
- Statistik hasil (accepted vs rejected)

### Cara Menggunakan
1. Masukkan string biner (hanya 0 dan 1)
2. Klik tombol Check
3. Program akan menampilkan:
- Hasil (Accepted / Rejected)
- Alasan
- Jalur state (trace)
