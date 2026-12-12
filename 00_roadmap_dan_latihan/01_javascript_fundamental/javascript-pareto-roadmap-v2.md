# Roadmap JavaScript — Pareto 80/20 (Versi Pelan & Kokoh)

> **Prinsip: "Apa yang dibangun terlalu cepat akan selalu runtuh."**

## Aturan Dasar

1. **Tanpa tenggat waktu.** Pindah tahap hanya setelah lulus _gerbang penguasaan_, bukan karena waktu habis.
2. **Gerbang penguasaan:** kamu bisa (a) menjelaskan konsepnya dengan kata sendiri, (b) menulis ulang tanpa melihat contoh, (c) memprediksi hasil kode sebelum menjalankannya.
3. **Satu konsep dalam satu waktu.** Jangan buka konsep baru kalau yang lama masih goyah.
4. **Ulang sebelum maju.** Setiap sesi dimulai dengan menulis ulang satu hal dari tahap sebelumnya.
5. **Ruang lingkup:** hanya JavaScript (bahasa + browser). Tanpa TypeScript, backend, database, framework, atau deployment.
6. **Kode ditulis tangan.** Tidak copy-paste, tidak dibantu AI saat latihan inti.

---

## Level 1 — Beginner: Fondasi Bahasa

### Tahap 1.1 — Nilai dan Variabel

- `let`, `const`; tipe data (string, number, boolean, null, undefined); `typeof`
- String dasar: `.length`, akses karakter `[i]`, `.toLowerCase()`, `.toUpperCase()`, penggabungan string
- Operator dan `===` vs `==`
- Truthy / falsy
- **Gerbang:** prediksi hasil 10 ekspresi (termasuk `"5" + 3`, `"5" - 3`, `"" == false`) dengan benar.

### Tahap 1.2 — Alur Program

- `if / else`, ternary
- `for`, `while`, `for...of`
- **Gerbang:** selesaikan 10 soal logika kecil (FizzBuzz, hitung vokal, balik string) tanpa melihat solusi.

### Tahap 1.3 — Function

- Deklarasi, parameter (termasuk nilai default), return, arrow function
- Beda _mencetak_ dengan _mengembalikan_ nilai
- **Gerbang:** tulis 10 function kecil; jelaskan kenapa function tanpa `return` menghasilkan `undefined`.

### Tahap 1.4 — Array dan Object

- Akses, ubah, tambah, hapus data
- `push`, `pop`, `map`, `filter`, `find`, `includes` (untuk array dan string)
- Destructuring dan spread
- **Gerbang:** olah array berisi object (filter, ubah bentuk, cari) tanpa melihat dokumentasi.

### Tahap 1.5 — Debugging

- Membaca error message, `console.log`, DevTools (breakpoint)
- **Gerbang:** temukan dan perbaiki 5 bug yang sengaja dibuat, dengan metode, bukan menebak.

**Proyek penutup Level 1:** To-do list di console (tambah, hapus, tandai selesai, filter) hanya dengan array, object, dan function.

---

## Level 2 — Intermediate: Memahami Cara Kerja

### Tahap 2.1 — Scope dan Closure

- Block scope vs function scope
- Closure: function yang "mengingat" lingkungannya
- **Gerbang:** buat counter dengan closure dan jelaskan kenapa nilainya tersimpan.

### Tahap 2.2 — Array Lanjut dan Fungsi sebagai Nilai

- `reduce`, `sort`, `some`, `every`
- Callback, higher-order function
- **Gerbang:** tulis ulang `map` dan `filter` sendiri dari nol.

### Tahap 2.3 — `this` dan Object

- Aturan `this`, perbedaan arrow vs function biasa
- Method pada object, `class` dasar
- **Gerbang:** prediksi nilai `this` pada 8 kasus berbeda.

### Tahap 2.4 — Error dan Modul

- `try / catch / finally / throw`
- ES Modules: `import` / `export` (dijalankan lewat server lokal sederhana)
- **Gerbang:** pecah satu program menjadi beberapa file modul yang rapi.

### Tahap 2.5 — DOM dan Event

- `querySelector`, mengubah teks/atribut/class
- Event listener, event delegation
- **Gerbang:** buat tab, accordion, dan modal dari nol.

### Tahap 2.6 — Asynchronous (tahap paling rawan, jangan buru-buru)

- Callback (termasuk `setTimeout`) → Promise → `async/await`
- `fetch` dan JSON
- **Gerbang:** gambar urutan eksekusi kode async di kertas, lalu cocokkan dengan hasil asli.

**Proyek penutup Level 2:** Aplikasi web kecil dengan data dari API publik (`fetch`), tampilan dinamis via DOM, data tersimpan di `localStorage`, penanganan error yang jelas.

---

## Level 3 — Advanced: Kedalaman JavaScript

### Tahap 3.1 — Event Loop

- Call stack, task queue, microtask queue
- Kenapa `setTimeout(..., 0)` tidak langsung jalan
- **Gerbang:** prediksi urutan output dari 5 snippet campuran `setTimeout` dan Promise.

### Tahap 3.2 — Prototype dan Class

- Prototype chain, inheritance, perbedaan `class` dengan prototype
- **Gerbang:** buat hierarki class kecil dan jelaskan alurnya lewat prototype.

### Tahap 3.3 — Async Lanjut

- `Promise.all`, `allSettled`, `race`
- `AbortController`, penanganan race condition
- **Gerbang:** bangun fetch dengan timeout, retry, dan pembatalan.

### Tahap 3.4 — Pola dan Struktur Kode

- Pemisahan tanggung jawab, modul, pola umum (module, observer)
- Immutability dan fungsi murni
- **Gerbang:** refactor aplikasi Level 2 menjadi struktur yang lebih bersih tanpa mengubah perilakunya.

### Tahap 3.5 — Kualitas dan Performa

- Debounce, throttle (memakai `setTimeout` dan `Date.now()`), memory leak di event listener
- Menulis test sederhana secara manual (fungsi `assert` buatan sendiri)
- **Gerbang:** temukan dan perbaiki satu memory leak lewat DevTools.

**Proyek penutup Level 3:** Aplikasi vanilla JavaScript yang lebih besar (misal task manager dengan filter, pencarian, undo/redo, dan penyimpanan lokal) dengan struktur modul bersih.

---

## Yang Sengaja Tidak Dimasukkan

TypeScript, Node.js/backend, database, framework (React dkk.), Git lanjutan, deployment. Semua itu baru masuk akal setelah JavaScript murni benar-benar kokoh.

## Tanda Fondasi Sudah Kuat

- Bisa membaca kode JavaScript orang lain dan menjelaskan alurnya.
- Saat error, kamu tahu **di mana** harus mencari, bukan panik.
- Bisa membangun fitur dari layar kosong tanpa tutorial.
