# 🗺️ Roadmap Backend Developer 6 Bulan

![Durasi](https://img.shields.io/badge/durasi-6%20bulan-blue)
![Pendekatan](https://img.shields.io/badge/pendekatan-project--based-green)
![Stack](https://img.shields.io/badge/stack-JS%20%7C%20TS%20%7C%20Node%20%7C%20Express%20%7C%20PostgreSQL-orange)

Roadmap berbasis **project dan hasil**. Setiap unit kerja punya satu tujuan: **project selesai dan lolos Gate**, bukan "materi sudah dibaca".

| | |
|---|---|
| **Stack** | JavaScript, TypeScript, Node.js, Express.js, PostgreSQL |
| **Durasi** | 24 minggu |
| **Waktu per minggu** | Senin-Jumat 3-4 jam/hari, Sabtu-Minggu 6 jam/hari (±30 jam) |
| **Titik awal** | Bisa menulis JavaScript, teori kurang; HTML dasar, DOM dan CSS lemah |

## Daftar Isi

- [Cara Memakai](#cara-memakai)
- [Aturan Batas Belajar](#aturan-batas-belajar)
- [Template Lembar Kerja](#template-lembar-kerja)
- [Ikhtisar](#ikhtisar)
- [Bulan 1: Fondasi](#bulan-1-fondasi)
- [Bulan 2: Express dan PostgreSQL](#bulan-2-express-dan-postgresql)
- [Bulan 3: Auth, Testing, dan Kualitas](#bulan-3-auth-testing-dan-kualitas)
- [Bulan 4: Project Besar dengan Kompleksitas Data](#bulan-4-project-besar-dengan-kompleksitas-data)
- [Bulan 5: Topik Lanjutan Backend](#bulan-5-topik-lanjutan-backend)
- [Bulan 6: Capstone dan Siap Kerja](#bulan-6-capstone-dan-siap-kerja)
- [Portofolio Akhir](#portofolio-akhir)

---

## Cara Memakai

Setiap project punya **lembar kerja** dengan format yang sama. Alurnya:

1. **Pelajari** hanya yang ada di tabel "Yang harus dipelajari", dalam batas waktunya.
2. **Bangun** project sampai semua kotak Gate tercentang.
3. **Refleksi 15 menit:** jelaskan dengan kata-katamu sendiri apa yang terjadi di dalam project. Bagian yang tidak bisa kamu jelaskan masuk ke `LEARNING-DEBT.md`.

> [!NOTE]
> Waktu di lembar adalah **perkiraan beban kerja**, bukan jadwal wajib. Yang mengikat adalah Gate. Terlambat satu atau dua hari wajar; terlambat sampai seminggu, potong ruang lingkup, jangan tambah jam belajar.

Project bertanda **`[PORTOFOLIO]`** punya repository GitHub sendiri, README jelas (apa ini, cara menjalankan, contoh request), commit rapi, dan (kalau API) sudah di-deploy.

## Aturan Batas Belajar

Bagian belajar adalah yang paling mudah melebar jadi berjam-jam. Lima aturan untuk mencegahnya:

1. **Time-box.** Setiap topik punya batas waktu. Pasang timer. Waktu habis, berhenti.
2. **Garis berhenti.** Kolom *"Cukup sampai kamu bisa…"* adalah syarat pindah ke fase bangun. Begitu tercapai, lanjut membangun walau belum "paham 100%".
3. **Daftar lewati.** Baris *"🚫 Lewati dulu"* berisi hal yang sengaja ditunda, walau menarik.
4. **Rujukan tunggal.** Baca hanya rujukan yang disebut. Jangan membuka tab baru untuk "sekadar membandingkan".
5. **Utang belajar.** Topik menarik yang kamu lewati atau yang belum kamu pahami dicatat di `LEARNING-DEBT.md`, lalu dijadwalkan setelah Gate lolos. Boleh kembali belajar saat buntu ketika membangun, maksimal **30 menit per kebuntuan**.

> [!TIP]
> Kalau di tengah belajar kamu bertanya "apakah ini dibutuhkan untuk lolos Gate hari ini?" dan jawabannya tidak, catat ke utang belajar lalu lanjut.

## Template Lembar Kerja

```markdown
### Kode · Judul Project

⏱ Waktu total (belajar ±X · bangun ±Y) · 🏷 Tipe

**🔎 Overview**

- **Yang dibangun:** wujud konkret project, ditulis jelas
- **Kenapa dibangun:** masalah yang diselesaikan dan kaitannya dengan project lain
- **Alur kerja:** langkah 1 → langkah 2 → langkah 3
- **Hasil akhir:** apa yang bisa dijalankan atau ditunjukkan

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | ...   | ...                     | 20 mnt |

📖 **Rujukan:** ...
🚫 **Lewati dulu:** ...

**🚦 Gate** (selesai hanya jika SEMUA terpenuhi)

- [ ] kriteria yang bisa diuji
```

**Kode lembar:** `W{minggu}-{hari}`, misalnya `W1-Sen`. Akhir pekan ditulis `Sab-Min` (±12 jam gabungan).

## Ikhtisar

| Bulan | Fokus | Project Portofolio |
|-------|-------|--------------------|
| 1 | JS teori, DOM dan CSS, TypeScript, Node, HTTP | Portfolio Hub, `devlog` |
| 2 | Express, REST, PostgreSQL, Docker, deploy | `snip.link` |
| 3 | Auth, otorisasi, testing, CI/CD | `taskboard-api` |
| 4 | Transaksi, konkurensi, performa | `bookly` |
| 5 | Real-time, antrian, caching, desain sistem | `pulse`, `snip.link` v4 |
| 6 | Capstone dan persiapan karier | Capstone |

---

## Bulan 1: Fondasi

**Tujuan:** menutup lubang teori JavaScript, DOM dan CSS secukupnya, lalu TypeScript, Node, dan HTTP.

### Minggu 1: JavaScript Under the Hood

Project mingguan: `devlog`, CLI catatan harian developer.

### W1-Sen · Scope Inspector

⏱ 3-4 jam (belajar ±1 jam · bangun ±2-3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Lima script JavaScript kecil. Masing-masing sengaja dibuat untuk memperlihatkan satu perilaku: variabel yang terlihat atau tidak terlihat di suatu blok, hoisting, perbedaan `var`/`let`/`const`, dan closure.
- **Kenapa dibangun:** Banyak bug membingungkan di JavaScript berakar di scope dan closure. Memahaminya lewat eksperimen kecil membuatmu bisa membaca kode orang lain dan jadi fondasi untuk semua project berikutnya.
- **Alur kerja:** pelajari 4 konsep → tulis satu script per perilaku → tebak output sebelum menjalankan → jalankan dan bandingkan → catat tebakan yang meleset.
- **Hasil akhir:** Folder berisi 5 script berkomentar yang bisa dijalankan ulang, plus catatan tebakan yang salah.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Scope: global, function, block | Memprediksi variabel mana yang terlihat di blok mana | 15 mnt |
| 2 | `var` vs `let` vs `const` | Menyebut 3 beda: scope, boleh di-assign ulang atau tidak, perilaku hoisting | 15 mnt |
| 3 | Hoisting dan TDZ | Menjelaskan kenapa `console.log(x)` sebelum `let x` error, tapi dengan `var` hasilnya `undefined` | 10 mnt |
| 4 | Closure | Menulis fungsi `counter()` yang menyimpan state, dan menjelaskan kenapa nilainya bertahan | 20 mnt |

📖 **Rujukan:** javascript.info (bagian *Variable scope, closure*)
🚫 **Lewati dulu:** `with`, `eval`, garbage collection, module scope

**🚦 Gate**

- [ ] 5 script, masing-masing menunjukkan satu perilaku
- [ ] Output ditebak dulu sebelum dijalankan, dan tebakan benar
- [ ] Closure bisa dijelaskan dengan kata sendiri

### W1-Sel · Function Toolkit

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Kumpulan fungsi utilitas yang kamu tulis sendiri (`map`, `filter`, `reduce`, `debounce`, `once`), semacam lodash versi mini.
- **Kenapa dibangun:** Menulis ulang fungsi yang biasa dipakai membuka cara kerja higher-order function, closure, dan `this`. `debounce` dan `once` juga dipakai nyata di aplikasi.
- **Alur kerja:** pelajari function sebagai nilai, `this`, dan `bind` → tulis tiap fungsi → tes dengan `console.assert` → bandingkan dengan versi bawaan.
- **Hasil akhir:** Satu modul utilitas dengan tes sederhana yang semuanya lolos.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Function sebagai nilai | Mengirim fungsi sebagai argumen dan mengembalikannya dari fungsi lain | 10 mnt |
| 2 | Higher-order function dan callback | Menulis fungsi yang menerima callback | 15 mnt |
| 3 | `map`, `filter`, `reduce` | Memakai ketiganya masing-masing pada satu kasus nyata | 20 mnt |
| 4 | `this`: 4 aturan (global, method, `new`, eksplisit) dan arrow function | Menebak nilai `this` di 4 contoh tanpa menjalankannya | 20 mnt |
| 5 | `call`, `apply`, `bind` | Menjelaskan beda ketiganya dalam satu kalimat | 10 mnt |

📖 **Rujukan:** javascript.info (*Function binding, Arrow functions*), MDN `Array.prototype.reduce`
🚫 **Lewati dulu:** currying lanjut, function composition, library functional programming

**🚦 Gate**

- [ ] `map`, `filter`, `reduce`, `debounce`, `once` ditulis sendiri
- [ ] Tiap fungsi dites dengan `console.assert`
- [ ] Nilai `this` di 3 situasi berbeda bisa dijelaskan

### W1-Rab · Object Playground

⏱ 3-4 jam (belajar ±1,5 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Modul `Note` berbasis class (membuat, mengubah, dan menyalin catatan) dan satu script kecil yang memperlihatkan rantai prototype.
- **Kenapa dibangun:** `Note` adalah model data inti `devlog`. Memahami bahwa class berdiri di atas prototype mencegah kebingungan saat membaca error atau kode lama.
- **Alur kerja:** pelajari prototype → class → destructuring dan spread → tulis `Note` → uji bahwa data masuk tidak termutasi.
- **Hasil akhir:** File `Note` yang akan dipakai langsung di `devlog` v1, dan gambar rantai prototype di kertas.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Object literal dan akses property | Membuat, membaca, dan menghapus property, termasuk dengan key dinamis | 10 mnt |
| 2 | Prototype dan prototype chain | Menggambar rantai dari objek ke `Object.prototype` dan menjelaskan kenapa method ditemukan | 25 mnt |
| 3 | `class`: constructor, method, `static`, `extends` | Menjelaskan bahwa `class` adalah sintaks di atas prototype | 25 mnt |
| 4 | Destructuring, spread, rest | Memakai ketiganya untuk menyalin dan menggabungkan objek | 15 mnt |
| 5 | Immutability: shallow copy vs deep copy, `Object.freeze` | Menjelaskan kenapa spread hanya menyalin satu level | 15 mnt |

📖 **Rujukan:** javascript.info (*Prototypes, Classes*)
🚫 **Lewati dulu:** `Proxy`, `Reflect`, `Symbol`, mixin, private field detail, `Object.defineProperty`

**🚦 Gate**

- [ ] Modul `Note` dengan class dan minimal 3 method berjalan
- [ ] Rantai prototype digambar di kertas
- [ ] Tidak ada mutasi langsung pada data masuk

### W1-Kam · Async Timeline

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Satu script yang menjalankan beberapa operasi async (misalnya membaca beberapa file atau timer) secara berurutan, lalu paralel, lengkap dengan penanganan error.
- **Kenapa dibangun:** Hampir semua kode backend bersifat async, dan salah paham urutan eksekusi adalah sumber bug yang paling sering.
- **Alur kerja:** pelajari event loop → Promise → `async`/`await` → tulis versi berurutan → tulis versi paralel → sengaja buat satu operasi gagal.
- **Hasil akhir:** Script dengan dua versi dan diagram urutan eksekusi yang cocok dengan hasil nyata.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Call stack, task queue, microtask queue | Memprediksi urutan output campuran `setTimeout`, `Promise.then`, dan kode sinkron | 25 mnt |
| 2 | Callback dan callback hell | Menjelaskan kenapa callback bersarang menyulitkan error handling | 10 mnt |
| 3 | Promise: `then`, `catch`, `finally`, tiga state | Membungkus fungsi callback menjadi Promise | 15 mnt |
| 4 | `async`/`await` dan `try`/`catch` | Mengubah rantai `.then` menjadi `async`/`await` | 15 mnt |
| 5 | `Promise.all` dan `Promise.allSettled` | Memilih mana yang tepat jika satu operasi boleh gagal | 10 mnt |

📖 **Rujukan:** javascript.info (*Promises, async/await*), video Jake Archibald *In the Loop*
🚫 **Lewati dulu:** generator, async iterator, Web Workers, implementasi Promise sendiri

**🚦 Gate**

- [ ] Operasi berurutan dan paralel keduanya berjalan
- [ ] Error ditangani tanpa *unhandled rejection*
- [ ] Urutan eksekusi digambar di kertas dan cocok dengan hasil nyata

### W1-Jum · Module Refactor

⏱ 3-4 jam (belajar ±35 menit · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Hasil kerja Senin sampai Kamis dipecah menjadi modul-modul terpisah (satu file satu tanggung jawab) dengan satu file masuk.
- **Kenapa dibangun:** `devlog` akan terdiri dari banyak file. Membiasakan memecah modul sekarang mencegah kode menumpuk di satu file.
- **Alur kerja:** pelajari ES Modules → tentukan pembagian modul → pindahkan kode → jalankan semua script lama untuk memastikan masih berfungsi.
- **Hasil akhir:** Struktur folder rapi yang menjadi dasar `devlog`.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | ES Modules: named vs default export, `import` | Memecah satu file jadi dua modul yang saling import | 15 mnt |
| 2 | CommonJS: `require`, `module.exports` | Membedakan keduanya saat melihat kode orang lain | 10 mnt |
| 3 | Mengaktifkan ESM di Node (`"type": "module"`, ekstensi `.js` pada import) | Menjalankan project ESM tanpa error | 10 mnt |

📖 **Rujukan:** javascript.info (*Modules*), dokumentasi Node *ECMAScript modules*
🚫 **Lewati dulu:** bundler (Webpack, Vite), dynamic `import()` detail, circular dependency

**🚦 Gate**

- [ ] Semua kode berada di modul terpisah
- [ ] Tidak ada variabel global yang bocor
- [ ] Semua script lama masih jalan

### W1-Sab-Min · devlog CLI v1 `[PORTOFOLIO]`

⏱ ±12 jam (belajar ±2 jam · bangun ±10 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** `devlog`, aplikasi command line untuk mencatat apa yang kamu pelajari atau kerjakan. Perintahnya: `add`, `list`, `search`, `delete`, `tag`. Data disimpan di file JSON di folder home.
- **Kenapa dibangun:** Ini project nyata pertama dan bisa kamu pakai tiap hari selama roadmap untuk mencatat refleksi dan utang belajar. Ia juga mempraktikkan seluruh materi minggu 1 dalam satu project utuh.
- **Alur kerja:** rancang perintah dan format data → buat penyimpanan JSON → implementasi tiap perintah satu per satu → tangani error (file rusak, argumen kurang) → tulis README → push ke GitHub.
- **Hasil akhir:** Repo `devlog` yang bisa dijalankan dengan `node`, lengkap dengan README dan riwayat commit rapi.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `fs/promises`: `readFile`, `writeFile`, `mkdir`, cek file ada | Membaca dan menulis file JSON, membuat file jika belum ada | 30 mnt |
| 2 | `process.argv` dan exit code | Membaca argumen dan keluar dengan kode 0 atau 1 | 20 mnt |
| 3 | `JSON.parse`/`stringify` dan file JSON rusak | Menangani file kosong atau rusak tanpa crash | 20 mnt |
| 4 | Routing perintah sederhana (`switch` atau objek handler) | Menjalankan fungsi berbeda per perintah | 20 mnt |
| 5 | `os.homedir()` dan `path.join` | Menyimpan data di folder yang konsisten | 10 mnt |

📖 **Rujukan:** dokumentasi Node (*File system, Process*)
🚫 **Lewati dulu:** library CLI (commander, yargs), warna terminal, interaktif prompt

**🚦 Gate**

- [ ] Perintah `add`, `list`, `search`, `delete`, `tag` berjalan
- [ ] Data bertahan setelah program ditutup
- [ ] README ada dan repo sudah di GitHub

### Minggu 2: DOM, CSS, dan Portfolio Hub

Project mingguan: Portfolio Hub, situs portofoliomu sendiri.

### W2-Sen · Halaman Profil Semantik

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Satu halaman profil statis (nama, deskripsi singkat, daftar skill, kontak) dengan HTML semantik dan CSS dasar.
- **Kenapa dibangun:** Ini kerangka awal Portfolio Hub sekaligus latihan box model dan posisi, area yang kamu rasa lemah.
- **Alur kerja:** tulis struktur HTML dulu tanpa CSS → tambahkan CSS box model → atur `display` dan `position` → periksa hasilnya di DevTools.
- **Hasil akhir:** Halaman profil yang rapi di desktop dan menjadi kerangka Portfolio Hub.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | HTML semantik: `header`, `nav`, `main`, `section`, `article`, `footer` | Memilih tag yang tepat untuk tiap bagian halaman | 15 mnt |
| 2 | Box model: content, padding, border, margin, `box-sizing: border-box` | Menjelaskan kenapa lebar elemen kadang lebih besar dari yang ditulis | 20 mnt |
| 3 | `display`: `block`, `inline`, `inline-block`, `none` | Menjelaskan beda `block` dan `inline` | 10 mnt |
| 4 | `position`: `static`, `relative`, `absolute` | Menempatkan satu elemen di pojok elemen induk | 15 mnt |

📖 **Rujukan:** MDN *Learn web development → CSS first steps*
🚫 **Lewati dulu:** `float`, `z-index` detail, animasi, preprocessor (Sass), framework CSS

**🚦 Gate**

- [ ] Halaman tampil rapi di desktop
- [ ] Memakai tag semantik
- [ ] Tidak ada elemen bertumpuk tanpa sengaja

### W2-Sel · Layout Flexbox

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Navbar dan baris kartu (misalnya kartu project) yang tersusun dengan Flexbox.
- **Kenapa dibangun:** Flexbox adalah alat layout sehari-hari, dan komponen navbar serta kartu ini akan dipakai ulang di Portfolio Hub.
- **Alur kerja:** latihan Flexbox Froggy → buat navbar → buat baris kartu dengan `flex-wrap` dan `gap` → rapikan tipografi.
- **Hasil akhir:** Komponen navbar dan kartu yang dipakai di hari-hari berikutnya.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Flexbox: `flex-direction`, `justify-content`, `align-items`, `gap`, `flex-wrap` | Menjelaskan sumbu utama vs sumbu silang dan menyelesaikan level game latihan | 30 mnt |
| 2 | `flex: 1` dan `flex-shrink` | Membuat kolom yang membagi sisa ruang | 10 mnt |
| 3 | Tipografi: `font-family`, ukuran `rem`, `line-height`, kontras warna | Membuat teks yang nyaman dibaca | 15 mnt |

📖 **Rujukan:** Flexbox Froggy (latihan), MDN *Flexbox*
🚫 **Lewati dulu:** `order`, `align-content`, font custom, variable font

**🚦 Gate**

- [ ] Navbar dan daftar kartu tersusun dengan Flexbox
- [ ] Spacing dan font konsisten
- [ ] Kamu bisa menjelaskan sumbu utama dan sumbu silang

### W2-Rab · Layout Grid dan Responsif

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Galeri kartu project berbasis CSS Grid yang menyesuaikan jumlah kolom dengan lebar layar (satu kolom di ponsel, beberapa kolom di desktop).
- **Kenapa dibangun:** Situs portofoliomu akan sering dibuka dari ponsel, jadi responsif bukan pilihan tambahan.
- **Alur kerja:** latihan Grid Garden → grid 3 kolom → `auto-fit` dan `minmax` → media query → uji di mode responsif DevTools.
- **Hasil akhir:** Galeri responsif yang menggantikan susunan kartu manual.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | CSS Grid: `grid-template-columns`, `fr`, `repeat`, `gap` | Membuat grid 3 kolom sama lebar | 25 mnt |
| 2 | `repeat(auto-fit, minmax())` | Membuat grid yang menyesuaikan jumlah kolom otomatis | 10 mnt |
| 3 | Media query dan pendekatan mobile-first | Mengubah layout di breakpoint tertentu | 15 mnt |
| 4 | Unit relatif: `rem`, `%`, `vw`, `fr` | Memilih unit untuk lebar, font, dan spacing | 10 mnt |

📖 **Rujukan:** CSS Grid Garden (latihan), MDN *Grid layout*
🚫 **Lewati dulu:** `grid-template-areas` kompleks, subgrid, container query

**🚦 Gate**

- [ ] Galeri tampil baik di ponsel dan desktop
- [ ] Memakai Grid, bukan `float` atau posisi manual
- [ ] Diuji di mode responsif DevTools

### W2-Kam · DOM Interaktif

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Fitur filter pada galeri: klik sebuah tag (misalnya "API" atau "CLI") dan hanya kartu bertag itu yang tampil, tanpa reload.
- **Kenapa dibangun:** Ini pertama kalinya HTML dan JavaScript saling terhubung. DOM adalah titik lemah yang ingin kamu tutup.
- **Alur kerja:** pelajari `querySelector` dan event → beri `data-tag` pada kartu → pasang satu listener di container → tampilkan atau sembunyikan kartu → cek console.
- **Hasil akhir:** Galeri yang bisa difilter dan siap dipasang di Portfolio Hub.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | DOM sebagai pohon dan `querySelector`/`querySelectorAll` | Memilih elemen dengan selector CSS dari JavaScript | 15 mnt |
| 2 | Mengubah DOM: `textContent`, `classList`, `createElement`, `append`, `remove` | Membuat kartu dari data lalu menambahkannya ke halaman | 25 mnt |
| 3 | `addEventListener` dan objek event (`event.target`) | Merespons klik dan membaca elemen yang diklik | 15 mnt |
| 4 | Event delegation dan `data-*` attribute | Memasang satu listener di container untuk banyak tombol | 20 mnt |

📖 **Rujukan:** javascript.info (*Document, Events*)
🚫 **Lewati dulu:** framework (React, Vue), `MutationObserver`, shadow DOM, `innerHTML` untuk data dari luar (risiko XSS)

**🚦 Gate**

- [ ] Klik tag memfilter kartu tanpa reload
- [ ] Hanya satu event listener di container
- [ ] Tidak ada error di console

### W2-Jum · Fetch ke API Publik

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Bagian halaman yang menampilkan data repo GitHub-mu (nama, bahasa, bintang) dari API publik GitHub, dengan tampilan loading dan error.
- **Kenapa dibangun:** Ini pertama kalinya kodemu berbicara ke server lewat HTTP, dasar untuk semua API yang akan kamu buat.
- **Alur kerja:** pelajari anatomi HTTP → coba request di DevTools → `fetch` dengan `res.ok` dan `json()` → render kartu → simulasikan error (URL salah atau jaringan mati).
- **Hasil akhir:** Komponen "repo saya" yang akan dipakai di Portfolio Hub.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Anatomi HTTP: method, URL, header, status, body | Menyebut bagian request dan response dari contoh nyata di DevTools | 20 mnt |
| 2 | Kelompok status code: 2xx, 3xx, 4xx, 5xx | Menyebut arti 200, 201, 301, 400, 401, 404, 500 | 10 mnt |
| 3 | `fetch`, `res.ok`, `res.json()` | Mengambil JSON dan menangani status bukan 2xx | 20 mnt |
| 4 | Tab Network di DevTools | Menemukan request, header, dan response suatu halaman | 10 mnt |

📖 **Rujukan:** MDN *Using Fetch*, dokumentasi GitHub REST API (*Repositories*)
🚫 **Lewati dulu:** CORS detail (dibahas W5), Axios, WebSocket, caching HTTP

**🚦 Gate**

- [ ] Data dari API publik tampil di halaman
- [ ] Ada tampilan loading dan error state
- [ ] Request terlihat dan bisa dibaca di tab Network

### W2-Sab-Min · Portfolio Hub v1 `[PORTOFOLIO]`

⏱ ±12 jam (belajar ±1,5 jam · bangun ±10 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Situs portofoliomu: profil, daftar project (dibaca dari satu file JSON), filter tag, dan data repo GitHub, lalu di-deploy online.
- **Kenapa dibangun:** Situs ini jadi etalase semua project berikutnya; project baru cukup ditambah satu entri JSON. Ia juga membuktikan DOM dan CSS-mu cukup untuk mendemokan karya.
- **Alur kerja:** gabungkan hasil Senin sampai Jumat → pindahkan daftar project ke JSON → render dari data → rapikan responsif → deploy ke GitHub Pages atau Netlify → uji dari ponsel.
- **Hasil akhir:** URL publik portofolio dan repo-nya.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Deploy situs statis (GitHub Pages atau Netlify) | Mempublikasikan folder HTML ke URL publik | 30 mnt |
| 2 | Render dari data: array/JSON → kartu di halaman | Menambah project baru hanya dengan mengedit satu file data | 30 mnt |
| 3 | Meta dasar: `viewport`, `title`, `description`, favicon | Halaman tampil benar di ponsel dan punya judul tab | 15 mnt |

📖 **Rujukan:** dokumentasi GitHub Pages atau Netlify (*Deploy a static site*)
🚫 **Lewati dulu:** framework, Tailwind, mode gelap, animasi, domain kustom

**🚦 Gate**

- [ ] Profil, daftar project (dari file JSON), dan filter tag ada
- [ ] Tampil baik di ponsel
- [ ] Sudah online dengan URL publik

### Minggu 3: TypeScript

Project mingguan: `devlog` v2.

### W3-Sen · Type Dasar

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Satu file JavaScript lama (dari `devlog` atau latihan minggu 1) dikonversi ke TypeScript tanpa `any`.
- **Kenapa dibangun:** Mengonversi kode nyata mengajarkan type lebih baik daripada contoh buku, dan langsung menunjukkan manfaatnya: error ketahuan sebelum kode jalan.
- **Alur kerja:** pasang TypeScript dan `tsconfig` → ganti ekstensi → beri type pada parameter dan nilai balik → perbaiki error satu per satu.
- **Hasil akhir:** Satu file `.ts` yang lolos `tsc` dalam mode strict.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Apa itu TypeScript: dikompilasi ke JS, type hanya ada saat development | Menjelaskan apa yang terjadi saat `tsc` dijalankan | 10 mnt |
| 2 | `tsconfig.json`: `target`, `module`, `strict`, `outDir` | Menyiapkan `tsconfig` untuk project Node | 20 mnt |
| 3 | Anotasi type: `string`, `number`, `boolean`, array, tuple | Memberi type pada variabel dan parameter fungsi | 20 mnt |
| 4 | Type inference | Tahu kapan anotasi tidak perlu ditulis | 10 mnt |
| 5 | `any` vs `unknown` | Menjelaskan kenapa `unknown` lebih aman | 15 mnt |

📖 **Rujukan:** TypeScript Handbook (*The Basics, Everyday Types*)
🚫 **Lewati dulu:** `enum`, `namespace`, decorator, type tingkat lanjut (conditional, mapped)

**🚦 Gate**

- [ ] Satu file JS berhasil dikonversi tanpa `any`
- [ ] `tsc` lolos tanpa error
- [ ] Kamu bisa menjelaskan apa itu type inference

### W3-Sel · Interface, Type Alias, Union

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Definisi type untuk model `Note` dan `Command` di `devlog`, termasuk union untuk perintah-perintah yang berbeda.
- **Kenapa dibangun:** Model data yang jelas membuat sisa kode lebih mudah ditulis, dan file ini langsung dipakai di akhir pekan.
- **Alur kerja:** tulis `Note` → tulis `Command` sebagai discriminated union → gunakan `switch` dengan narrowing → uji kasus tak terduga.
- **Hasil akhir:** File `types.ts` yang dipakai `devlog` v2.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `interface` vs `type` | Memilih salah satu dengan alasan | 15 mnt |
| 2 | Union dan literal type (`"add" \| "list"`) | Membatasi nilai yang boleh dipakai | 15 mnt |
| 3 | Narrowing: `typeof`, `in`, pengecekan `null` | Mempersempit union di dalam `if` | 20 mnt |
| 4 | Discriminated union | Memodelkan perintah dengan field `type` sebagai pembeda | 25 mnt |

📖 **Rujukan:** TypeScript Handbook (*Narrowing, Object Types*)
🚫 **Lewati dulu:** intersection kompleks, declaration merging, `satisfies`

**🚦 Gate**

- [ ] `Note` dan `Command` terdefinisi
- [ ] Minimal satu discriminated union dengan narrowing yang bekerja
- [ ] Kamu bisa menjelaskan kapan memakai `interface` atau `type`

### W3-Rab · Generics

⏱ 3-4 jam (belajar ±1 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** `Storage<T>`, class penyimpanan JSON generik yang bisa menyimpan `Note` maupun tipe data lain.
- **Kenapa dibangun:** Kode penyimpanan akan dipakai ulang (catatan, tag, pengaturan). Generic menghindarkanmu dari menulis ulang atau memakai `any`.
- **Alur kerja:** tulis fungsi generik kecil → bungkus logika baca-tulis JSON dalam `Storage<T>` → uji dengan dua tipe berbeda.
- **Hasil akhir:** Modul `Storage<T>` untuk `devlog` v2.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Generic function (`function first<T>(arr: T[]): T`) | Menulis satu fungsi yang bekerja untuk banyak tipe | 20 mnt |
| 2 | Generic interface dan class | Menulis `Storage<T>` | 20 mnt |
| 3 | Constraint (`T extends ...`) | Membatasi `T` agar punya properti tertentu | 15 mnt |

📖 **Rujukan:** TypeScript Handbook (*Generics*)
🚫 **Lewati dulu:** conditional type, `infer`, mapped type, generic default yang rumit

**🚦 Gate**

- [ ] `Storage<T>` bekerja untuk minimal dua tipe data
- [ ] Tidak ada `any` di dalamnya
- [ ] Kamu bisa menjelaskan kenapa generic lebih baik dari `any`

### W3-Kam · Utility Types dan Error Bertipe

⏱ 3-4 jam (belajar ±1 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Perapian type di `devlog` memakai utility types, dan hierarki error sendiri (misalnya `NotFoundError`, `ValidationError`).
- **Kenapa dibangun:** Error bertipe membuat pesan ke pengguna lebih jelas, dan polanya akan kamu pakai lagi di API Express.
- **Alur kerja:** cari tempat yang cocok untuk `Partial`, `Pick`, `Omit` → buat error class → tangkap dengan `instanceof` → tulis type guard untuk data JSON.
- **Hasil akhir:** File `errors.ts` dan type yang lebih ramping di `devlog`.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `Partial`, `Pick`, `Omit`, `Record`, `Readonly` | Memakai tiap satu pada kasus nyata di `devlog` | 30 mnt |
| 2 | `class X extends Error` dan `instanceof` | Membuat dan menangkap error bertipe | 20 mnt |
| 3 | Type guard buatan sendiri (`x is Note`) | Memeriksa data hasil `JSON.parse` dengan aman | 15 mnt |

📖 **Rujukan:** TypeScript Handbook (*Utility Types*)
🚫 **Lewati dulu:** `ReturnType`, `Awaited`, library validasi (Zod dibahas W5)

**🚦 Gate**

- [ ] Minimal 3 utility type dipakai dengan alasan jelas
- [ ] Error `devlog` punya tipe sendiri
- [ ] Pesan error ramah pengguna

### W3-Jum · Tooling

⏱ 3-4 jam (belajar ±45 menit · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Lingkungan kerja TypeScript: skrip `dev`, `build`, `lint`, `format`, dan konfigurasi ESLint serta Prettier.
- **Kenapa dibangun:** Setiap project berikutnya dimulai dari kerangka ini. Sekali dibuat rapi, bisa disalin.
- **Alur kerja:** pasang `tsx` → tambah ESLint → tambah Prettier → buat skrip npm → jalankan semuanya dan perbaiki temuan.
- **Hasil akhir:** Template project TypeScript yang bisa dipakai ulang.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `tsx` (atau `ts-node`) | Menjalankan file `.ts` langsung | 10 mnt |
| 2 | ESLint dengan `typescript-eslint` | Menjalankan lint dan memperbaiki satu temuan | 20 mnt |
| 3 | Prettier dan `scripts` di `package.json` | Membuat `npm run lint`, `format`, `build` | 15 mnt |

📖 **Rujukan:** dokumentasi `typescript-eslint` (*Getting Started*)
🚫 **Lewati dulu:** aturan ESLint kustom, Husky, lint-staged, monorepo

**🚦 Gate**

- [ ] `npm run lint` bersih
- [ ] `npm run build` bersih
- [ ] Format kode otomatis berjalan

### W3-Sab-Min · devlog v2 `[PORTOFOLIO]`

⏱ ±12 jam (belajar ±1 jam · bangun ±11 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** `devlog` ditulis ulang dalam TypeScript strict dengan type, `Storage<T>`, dan error bertipe, ditambah dua fitur baru: export catatan ke Markdown dan statistik catatan per minggu.
- **Kenapa dibangun:** Ini menyatukan seluruh materi minggu 3 dalam project nyata. Menambah fitur membuktikan bahwa type benar-benar membantu saat kode berubah.
- **Alur kerja:** migrasi file satu per satu → aktifkan strict penuh → tambahkan export Markdown → tambahkan statistik → perbarui README.
- **Hasil akhir:** Repo `devlog` v2 yang lolos lint dan build.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Flag strict: `noImplicitAny`, `strictNullChecks` | Menjelaskan error yang muncul saat strict menyala | 20 mnt |
| 2 | `import type` dan struktur folder (`src/`, `dist/`) | Memisahkan source dan hasil build | 15 mnt |
| 3 | Membaca error TypeScript dari bawah ke atas | Menemukan akar masalah dari pesan error panjang | 15 mnt |

📖 **Rujukan:** TypeScript Handbook (*TSConfig Reference*, bagian `strict`)
🚫 **Lewati dulu:** project references, path alias, declaration files

**🚦 Gate**

- [ ] Seluruh kode TypeScript strict mode
- [ ] Fitur baru: export ke Markdown dan statistik catatan per minggu
- [ ] README diperbarui

### Minggu 4: Node.js Inti dan HTTP

Project mingguan: `devlog` di npm dan server HTTP mentah.

### W4-Sen · Node Runtime

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Script yang menelusuri sebuah folder, membaca banyak file secara async, dan merangkum hasilnya (misalnya jumlah baris per file).
- **Kenapa dibangun:** Node adalah runtime semua backend-mu. Memakainya langsung, tanpa Express, menunjukkan apa yang terjadi di bawahnya.
- **Alur kerja:** pelajari event loop Node → `readdir`, `stat`, `readFile` → proses secara paralel dengan `Promise.all` → tangani file yang hilang.
- **Hasil akhir:** Script analisis folder yang menangani error dengan benar.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Gambaran Node: V8, libuv, event loop | Menjelaskan kenapa Node bisa menangani banyak I/O dengan satu thread | 20 mnt |
| 2 | `fs/promises`: `readdir`, `stat`, `readFile` | Menelusuri folder dan membaca banyak file | 20 mnt |
| 3 | `path` dan `os` | Menyusun path lintas sistem operasi | 10 mnt |
| 4 | Global Node: `process`, `__dirname` (dan padanannya di ESM) | Mendapatkan lokasi file yang sedang berjalan | 10 mnt |

📖 **Rujukan:** dokumentasi Node (*About Node.js*, *fs*, *path*)
🚫 **Lewati dulu:** `worker_threads`, `cluster`, addon native, internal libuv

**🚦 Gate**

- [ ] Script memproses banyak file secara async dengan benar
- [ ] Path ditulis dengan `path`, tidak digabung manual
- [ ] Error file tidak ditemukan ditangani

### W4-Sel · Stream dan Buffer

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Script yang menyalin dan mengubah file besar (lebih dari 100 MB) memakai stream, dengan pengukuran memori dibandingkan `readFile`.
- **Kenapa dibangun:** Stream adalah cara Node menangani data besar (upload, log, respons HTTP), dan angka hasil ukur membuktikan manfaatnya.
- **Alur kerja:** buat file besar uji → tulis versi `readFile` → tulis versi stream → ukur memori keduanya → catat.
- **Hasil akhir:** Dua script dan catatan perbandingan memori.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Readable, writable, transform stream | Menjelaskan beda `readFile` dan `createReadStream` | 20 mnt |
| 2 | `pipe` dan `stream/promises` `pipeline` | Menyalin file besar dengan `pipeline` | 20 mnt |
| 3 | `Buffer` dasar | Mengubah buffer ke string dan sebaliknya | 10 mnt |
| 4 | Backpressure (konsep saja) | Menjelaskan masalah yang dipecahkan `pipe` | 10 mnt |

📖 **Rujukan:** dokumentasi Node (*Stream*, bagian pengantar)
🚫 **Lewati dulu:** menulis stream custom, object mode, async iterator stream

**🚦 Gate**

- [ ] File besar (>100 MB) diproses tanpa lonjakan memori
- [ ] Perbedaan stream dan `readFile` bisa dijelaskan
- [ ] Ada bukti penggunaan memori (hasil ukur)

### W4-Rab · HTTP dari Nol

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Server HTTP memakai modul `http` bawaan: tiga endpoint (salah satunya `POST` yang membaca body JSON), tanpa Express.
- **Kenapa dibangun:** Setelah ini Express akan terasa seperti jalan pintas yang kamu pahami, bukan kotak ajaib.
- **Alur kerja:** buat server → routing manual lewat `req.method` dan `req.url` → baca body → atur status dan header → uji dengan `curl`.
- **Hasil akhir:** Server mentah yang menjadi dasar `devlog-sync`.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `http.createServer`, `req.method`, `req.url` | Menjalankan server yang membalas berbeda per URL | 20 mnt |
| 2 | Header dan `Content-Type` | Mengirim JSON dengan header yang benar | 10 mnt |
| 3 | Membaca body `POST` (mengumpulkan chunk) | Membaca body JSON dari request | 20 mnt |
| 4 | Status code yang tepat per kasus | Memilih antara 200, 201, 400, 404, 405 | 10 mnt |

📖 **Rujukan:** dokumentasi Node (*HTTP*), MDN *HTTP Overview*
🚫 **Lewati dulu:** HTTP/2, keep-alive detail, cookie, upload multipart

**🚦 Gate**

- [ ] 3 endpoint berjalan, termasuk satu `POST` dengan body JSON
- [ ] Status code sesuai kasus
- [ ] Diuji dengan `curl`

### W4-Kam · Dasar Jaringan Secukupnya

⏱ 3-4 jam (belajar ±1,5 jam · bangun ±1,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Satu halaman catatan (Markdown) yang menjelaskan dengan kata-katamu apa yang terjadi saat mengetik URL di browser, dilengkapi bukti dari `dig` dan `curl -v`.
- **Kenapa dibangun:** Ini bagian teori jaringan yang kamu ragukan manfaatnya, jadi dibatasi pada yang benar-benar dipakai saat debugging API dan deploy.
- **Alur kerja:** pelajari DNS → IP dan port → TCP vs HTTP → HTTPS → jalankan `dig` dan `curl -v` pada satu situs → cocokkan tiap bagian output dengan penjelasanmu.
- **Hasil akhir:** Catatan satu halaman yang jadi acuan saat debugging nanti.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | DNS: domain → IP | Memakai `dig` atau `nslookup` dan membaca hasilnya | 20 mnt |
| 2 | IP dan port | Menjelaskan beda alamat IP dan port | 10 mnt |
| 3 | TCP vs HTTP (lapisan) | Menyebut bahwa HTTP berjalan di atas TCP dan menjelaskan peran masing-masing | 20 mnt |
| 4 | HTTPS dan TLS (garis besar) | Menjelaskan fungsi sertifikat dan enkripsi tanpa detail kriptografi | 20 mnt |
| 5 | `curl -v` | Membaca output: koneksi, TLS, header request, header response | 20 mnt |

📖 **Rujukan:** MDN *How the Web works*, artikel Cloudflare *What is DNS*
🚫 **Lewati dulu:** routing BGP, subnetting, detail handshake TCP/TLS, IPv6, HTTP/3

**🚦 Gate**

- [ ] Alur "ketik URL sampai halaman muncul" bisa dijelaskan
- [ ] Sebagian alur dibuktikan lewat `curl -v`
- [ ] Ada catatan satu halaman dengan kata-katamu sendiri

### W4-Jum · Environment dan Konfigurasi

⏱ 3-4 jam (belajar ±30 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Konfigurasi server yang dibaca dari environment (port, mode, dan nilai lain), dengan `.env`, `.env.example`, dan pemeriksaan yang gagal dengan pesan jelas jika ada yang hilang.
- **Kenapa dibangun:** Setiap project backend-mu akan memakai pola ini, dan kebocoran secret adalah kesalahan pemula yang paling umum.
- **Alur kerja:** baca `process.env` → pasang `.env` → buat `.env.example` → tambahkan ke `.gitignore` → buat pemeriksaan konfigurasi saat server start.
- **Hasil akhir:** Modul `config.ts` yang bisa disalin ke project lain.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `process.env` dan file `.env` (`--env-file` atau `dotenv`) | Membaca konfigurasi dari environment | 15 mnt |
| 2 | `.gitignore` dan `.env.example` | Memastikan secret tidak ikut ke Git | 10 mnt |
| 3 | Prinsip memisahkan konfigurasi dari kode (12-factor, bagian Config) | Menjelaskan kenapa secret tidak boleh di kode | 5 mnt |

📖 **Rujukan:** dokumentasi Node (*Environment variables*), 12factor.net (bagian *Config*)
🚫 **Lewati dulu:** secret manager (Vault), konfigurasi berlapis, feature flag

**🚦 Gate**

- [ ] Port dan setting lain dibaca dari environment
- [ ] `.env` tidak masuk Git, ada `.env.example`
- [ ] Server gagal dengan pesan jelas jika konfigurasi wajib hilang

### W4-Sab-Min · devlog di npm + devlog-sync `[PORTOFOLIO]`

⏱ ±12 jam (belajar ±1,5 jam · bangun ±10 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Dua hal: (1) `devlog` dikemas dan dipublikasikan ke npm sehingga bisa dijalankan dengan `npx`; (2) `devlog-sync`, server HTTP kecil untuk menyimpan dan mengirim catatan.
- **Kenapa dibangun:** Mempublikasikan paket adalah pengalaman dunia nyata pertama (versi, rilis). `devlog-sync` memakai server mentah dari hari Rabu, sehingga menyatukan seluruh materi bulan 1.
- **Alur kerja:** siapkan `package.json` (`bin`, `files`) → `npm pack` dan periksa isinya → publish → bangun endpoint `devlog-sync` → hubungkan `devlog` ke server (opsional) → tulis README.
- **Hasil akhir:** Paket `devlog` di npm dan repo `devlog-sync`.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `package.json` paket publik: `bin`, `files`, `version`, shebang | Menjalankan `devlog` dari terminal setelah `npm link` | 30 mnt |
| 2 | Semantic versioning | Menentukan kapan menaikkan major, minor, patch | 10 mnt |
| 3 | `npm pack` dan `npm publish` | Memeriksa isi paket sebelum publish | 20 mnt |
| 4 | REST sederhana untuk sinkronisasi (GET daftar, POST tambah) | Mendesain 2-3 endpoint `devlog-sync` | 20 mnt |

📖 **Rujukan:** dokumentasi npm (*Creating and publishing*), semver.org
🚫 **Lewati dulu:** monorepo, bundling (esbuild/tsup), CI untuk publish otomatis, scope paket

**🚦 Gate**

- [ ] `devlog` bisa dijalankan lewat `npx`
- [ ] `devlog-sync` menyimpan dan mengirim catatan lewat endpoint
- [ ] Kedua repo punya README

> [!NOTE]
> **Hasil akhir Bulan 1:** teori JS lebih solid, DOM dan CSS tidak lagi jadi titik lemah, TypeScript nyaman dipakai, HTTP dipahami di level yang terpakai sehari-hari.

---

## Bulan 2: Express dan PostgreSQL

**Tujuan:** membangun REST API sungguhan dengan database. Project berjalan: `snip.link`, URL shortener dengan analitik klik.

### Minggu 5: Express dan REST

### W5-Sen · Express Dasar

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Kerangka `snip.link`: server Express dengan TypeScript, route `GET /health`, struktur folder, dan hot reload.
- **Kenapa dibangun:** Ini titik awal project API pertamamu, memakai template TypeScript dari W3-Jum.
- **Alur kerja:** pasang Express dan type-nya → buat server → route `health` → coba `req.params`, `query`, dan `body` lewat route percobaan → siapkan hot reload.
- **Hasil akhir:** Repo `snip.link` kosong yang sudah berjalan.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `express()`, `app.get/post`, `app.listen` | Menjalankan server dengan 2 route | 15 mnt |
| 2 | `req.params`, `req.query`, `req.body` dan `express.json()` | Membaca ketiganya di route | 20 mnt |
| 3 | `res.status().json()` | Membalas JSON dengan status code yang benar | 10 mnt |
| 4 | Konsep middleware (`next`) | Menjelaskan apa yang terjadi saat `next()` dipanggil | 15 mnt |

📖 **Rujukan:** expressjs.com (*Hello world, Routing, Using middleware*)
🚫 **Lewati dulu:** template engine, `express.Router` bersarang, Express 5 vs 4 (ikuti versi yang kamu pasang), WebSocket

**🚦 Gate**

- [ ] Server berjalan dengan `GET /health`
- [ ] TypeScript strict tanpa error
- [ ] Hot reload di development

### W5-Sel · Desain REST

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Dokumen spesifikasi API `snip.link`: daftar endpoint, bentuk request dan response, dan format error, ditulis sebelum kode.
- **Kenapa dibangun:** Merancang dulu menghindarkanmu dari endpoint yang tidak konsisten, dan dokumen ini jadi acuan implementasi serta dokumentasi.
- **Alur kerja:** tulis daftar kebutuhan → rancang resource dan method → tentukan status code → tentukan format error → baca ulang dan sederhanakan.
- **Hasil akhir:** File `API.md` (atau tabel di README) yang dipakai sepanjang minggu.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Resource dan penamaan (kata benda jamak, bukan kata kerja) | Mengubah `/createLink` menjadi `POST /links` | 15 mnt |
| 2 | Method: `GET`, `POST`, `PUT`/`PATCH`, `DELETE` dan sifat idempotent | Menjelaskan beda `PUT` dan `PATCH`, serta kenapa `DELETE` idempotent | 20 mnt |
| 3 | Status code yang tepat (200, 201, 204, 400, 401, 403, 404, 409, 422) | Memilih status untuk 5 skenario | 20 mnt |
| 4 | Format response dan error yang konsisten | Mendefinisikan satu format error untuk seluruh API | 15 mnt |

📖 **Rujukan:** Microsoft *REST API design best practices*, MDN *HTTP response status codes*
🚫 **Lewati dulu:** HATEOAS, GraphQL, gRPC, versioning API

**🚦 Gate**

- [ ] Dokumen spesifikasi (endpoint, request, response, error) selesai
- [ ] Semua endpoint memakai penamaan konsisten
- [ ] Spesifikasi dipakai sebagai acuan di hari berikutnya

### W5-Rab · Validasi dan Error Handling

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Lapisan validasi (Zod) untuk semua input API dan error middleware yang menghasilkan response error seragam.
- **Kenapa dibangun:** Input pengguna tidak boleh dipercaya, dan format error yang konsisten membuat API mudah dipakai dan dites.
- **Alur kerja:** definisikan skema Zod → buat middleware validasi → buat class `AppError` → buat error middleware → uji input yang salah.
- **Hasil akhir:** Middleware `validate` dan `errorHandler` yang bisa dipakai ulang.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Zod: `z.object`, `z.string().url()`, `safeParse`, `z.infer` | Memvalidasi body request dan mendapat type TypeScript otomatis | 25 mnt |
| 2 | Error middleware Express (4 parameter) | Menangkap semua error di satu tempat | 15 mnt |
| 3 | Custom error class (`AppError` dengan status) | Melempar error dari service dan diterjemahkan jadi response | 15 mnt |
| 4 | Error async di Express | Memastikan error di `async` route sampai ke error middleware | 10 mnt |

📖 **Rujukan:** dokumentasi Zod (*Basic usage*), expressjs.com (*Error handling*)
🚫 **Lewati dulu:** `z.transform` rumit, `refine` bersarang, library validasi lain (Joi, Yup), i18n pesan error

**🚦 Gate**

- [ ] Semua input divalidasi
- [ ] Semua error berformat sama
- [ ] Error internal tidak membocorkan stack trace ke klien

### W5-Kam · Middleware dan Logging

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Middleware yang mencatat setiap request (method, path, status, durasi) dengan `pino`, dan konfigurasi CORS yang membatasi origin.
- **Kenapa dibangun:** Log adalah mata pertamamu saat debugging, dan CORS adalah error pertama yang ditemui hampir semua pemula saat frontend memanggil API.
- **Alur kerja:** pelajari urutan middleware → pasang `pino` → tulis middleware durasi → atur CORS → uji dari halaman HTML di origin berbeda.
- **Hasil akhir:** API yang tercatat rapi dan hanya bisa dipanggil dari origin yang diizinkan.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Urutan middleware | Menjelaskan kenapa middleware error harus di paling akhir | 15 mnt |
| 2 | Logging dengan `pino` (level, JSON log) | Mencatat method, path, status, dan durasi tiap request | 20 mnt |
| 3 | CORS: same-origin policy, preflight, header utama | Menjelaskan kenapa browser memblokir request lintas origin dan cara mengizinkannya | 25 mnt |

📖 **Rujukan:** MDN *CORS*, dokumentasi `pino` (*Getting started*), paket `cors`
🚫 **Lewati dulu:** log aggregation (ELK), tracing terdistribusi, CORS dengan kredensial rumit

**🚦 Gate**

- [ ] Setiap request tercatat di log
- [ ] CORS hanya mengizinkan origin yang dipilih
- [ ] Urutan middleware bisa dijelaskan

### W5-Jum · Redirect dan Kode Pendek

⏱ 3-4 jam (belajar ±45 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Fitur inti `snip.link`: membuat kode pendek unik untuk sebuah URL dan mengarahkan `GET /:kode` ke URL aslinya (data masih di memori).
- **Kenapa dibangun:** Ini logika bisnis terpenting project. Dibuat sederhana dulu supaya database bisa ditambahkan dengan rapi minggu depan.
- **Alur kerja:** buat generator kode → simpan di `Map` → route redirect → atur status 301 atau 302 → tangani kode yang tidak dikenal.
- **Hasil akhir:** Redirect yang bekerja dari awal sampai akhir di memori.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Redirect: 301 vs 302 vs 307/308 | Memilih status dan menjelaskan dampaknya pada cache browser | 15 mnt |
| 2 | Generasi ID acak (`crypto.randomBytes`, `nanoid`) dan peluang tabrakan | Membuat kode 7 karakter dan menjelaskan strategi saat tabrakan | 20 mnt |
| 3 | Basis 62 (konsep) | Menjelaskan kenapa kode pendek memakai huruf dan angka | 10 mnt |

📖 **Rujukan:** MDN *Redirections in HTTP*, dokumentasi `nanoid`
🚫 **Lewati dulu:** hash seperti MD5/SHA untuk kode pendek, custom alias, kedaluwarsa link

**🚦 Gate**

- [ ] Redirect berfungsi
- [ ] Kode pendek unik dan tidak mudah ditebak berurutan
- [ ] Kapan memakai 301 atau 302 bisa dijelaskan

### W5-Sab-Min · snip.link v1 (in-memory)

⏱ ±12 jam (belajar ±1 jam · bangun ±11 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** `snip.link` v1: API lengkap untuk membuat, membaca, dan menghapus link, dengan validasi, error handling, logging, dan redirect. Data disimpan di memori.
- **Kenapa dibangun:** Ini menyatukan semua materi minggu 5 menjadi satu API utuh. Data in-memory sengaja dipilih agar fokus pada HTTP dan desain API, bukan database.
- **Alur kerja:** implementasikan endpoint sesuai spesifikasi → pasang validasi dan error handling → uji dengan `curl` → tulis README dengan contoh request.
- **Hasil akhir:** Repo dengan API yang berjalan dan README.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Struktur folder Express (`routes`, `middleware`, `config`) | Menaruh tiap hal di tempat yang konsisten | 20 mnt |
| 2 | Menulis README API: endpoint, contoh `curl`, format error | Orang lain bisa mencoba API dari README | 20 mnt |
| 3 | `Map` untuk penyimpanan sementara | Menyimpan dan mengambil link dengan kunci kode pendek | 10 mnt |

📖 **Rujukan:** spesifikasi hasil W5-Sel milikmu sendiri
🚫 **Lewati dulu:** database (mulai W6), autentikasi, statistik klik

**🚦 Gate**

- [ ] Endpoint buat, baca, dan hapus link jalan
- [ ] Redirect berfungsi
- [ ] Dokumentasi endpoint ada di README

### Minggu 6: PostgreSQL dan SQL

### W6-Sen · SQL Dasar

⏱ 3-4 jam (belajar ±1,5 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Kumpulan 20 query latihan di PostgreSQL (membaca, memfilter, mengurutkan, menambah, mengubah, menghapus) yang disimpan sebagai file `.sql`.
- **Kenapa dibangun:** SQL adalah alat utama backend. Latihan di database contoh membuatmu nyaman sebelum menyentuh skema `snip.link`.
- **Alur kerja:** pasang PostgreSQL → ikuti SQLBolt atau pgexercises → tulis query ke file → ulangi beberapa tanpa melihat contoh.
- **Hasil akhir:** File `latihan.sql` dan PostgreSQL lokal yang berjalan.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Memasang PostgreSQL (lokal atau Docker) dan `psql` dasar | Terhubung ke database dan membuat tabel | 20 mnt |
| 2 | `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, operator (`AND`, `OR`, `IN`, `LIKE`) | Menulis query filter dan urut tanpa melihat contoh | 30 mnt |
| 3 | `INSERT`, `UPDATE`, `DELETE` dan klausa `RETURNING` | Mengubah data dan membaca hasilnya langsung | 20 mnt |
| 4 | `NULL` dan `IS NULL` | Menjelaskan kenapa `= NULL` tidak bekerja | 10 mnt |

📖 **Rujukan:** SQLBolt (pelajaran 1-12), pgexercises.com (bagian *Basic*)
🚫 **Lewati dulu:** window function, CTE, view, stored procedure, trigger

**🚦 Gate**

- [ ] 20 latihan query selesai dan tersimpan di file `.sql`
- [ ] PostgreSQL berjalan lokal
- [ ] Perbedaan `WHERE` dan `HAVING` bisa dijelaskan

### W6-Sel · Desain Tabel

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Skema database `snip.link`: tabel `links` dan `clicks` dengan tipe data, kunci, constraint, dan ERD sederhana.
- **Kenapa dibangun:** Skema yang salah mahal diperbaiki nanti, dan merancangnya dengan sadar adalah keterampilan inti backend.
- **Alur kerja:** daftar data yang perlu disimpan → tentukan tabel dan kolom → pilih tipe → tambahkan constraint → gambar ERD → tulis SQL `CREATE TABLE`.
- **Hasil akhir:** File skema SQL dan gambar ERD.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Tipe data penting: `text`, `integer`, `bigint`, `boolean`, `timestamptz`, `uuid` | Memilih tipe untuk tiap kolom dengan alasan | 20 mnt |
| 2 | Primary key dan foreign key (`ON DELETE`) | Menghubungkan `clicks` ke `links` | 20 mnt |
| 3 | Constraint: `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT` | Mencegah data tidak valid di level database | 15 mnt |
| 4 | Normalisasi dasar (1NF-3NF secara intuitif) | Menjelaskan kenapa data tidak diulang di banyak tabel | 20 mnt |

📖 **Rujukan:** PostgreSQL Tutorial (*Data types, Constraints*), dokumentasi PostgreSQL (*DDL*)
🚫 **Lewati dulu:** BCNF dan bentuk normal lanjut, partisi tabel, tipe `jsonb` detail, extension

**🚦 Gate**

- [ ] Skema `links` dan `clicks` selesai
- [ ] Ada ERD sederhana
- [ ] Constraint dipakai dengan alasan jelas

### W6-Rab · JOIN dan Agregasi

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Query statistik klik: jumlah klik per link per hari, memakai `JOIN`, `GROUP BY`, dan `date_trunc`.
- **Kenapa dibangun:** Statistik adalah fitur nyata `snip.link` dan cara terbaik berlatih agregasi.
- **Alur kerja:** isi data uji → tulis query satu tabel → tambah `JOIN` ke `links` → kelompokkan per hari → cocokkan dengan hitungan manual.
- **Hasil akhir:** Query statistik yang siap dipakai endpoint.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `INNER JOIN` vs `LEFT JOIN` | Menjelaskan beda hasil keduanya dengan contoh data | 25 mnt |
| 2 | `GROUP BY` dan fungsi agregat (`COUNT`, `SUM`, `AVG`, `MAX`) | Menghitung jumlah klik per link | 25 mnt |
| 3 | `HAVING` | Memfilter hasil agregasi | 10 mnt |
| 4 | `date_trunc` untuk mengelompokkan per hari | Menghasilkan statistik harian | 15 mnt |

📖 **Rujukan:** SQLBolt (JOIN, agregat), pgexercises.com (*Joins and Subqueries, Aggregates*)
🚫 **Lewati dulu:** `RIGHT`/`FULL JOIN`, subquery korelasi, window function

**🚦 Gate**

- [ ] Query statistik klik per link per hari berjalan
- [ ] Hasil diverifikasi dengan data uji kecil
- [ ] Beda `INNER` dan `LEFT JOIN` bisa dijelaskan

### W6-Kam · Index dan EXPLAIN

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Eksperimen performa: tabel `clicks` dengan 100 ribu baris, query sebelum dan sesudah index, dicatat dengan `EXPLAIN ANALYZE`.
- **Kenapa dibangun:** Angka nyata membuatmu paham index, bukan sekadar hafal bahwa "index bikin cepat".
- **Alur kerja:** isi data besar → jalankan query lambat → baca `EXPLAIN` → tambah index → ukur ulang → catat hasilnya.
- **Hasil akhir:** Catatan hasil ukur satu halaman.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Index B-tree: apa yang dilakukannya dan biayanya (tulis lebih lambat, ruang) | Menjelaskan kapan index membantu dan kapan tidak | 20 mnt |
| 2 | `EXPLAIN ANALYZE`: Seq Scan vs Index Scan | Membaca satu rencana query dan menemukan jenis scan serta waktunya | 25 mnt |
| 3 | Index komposit dan urutan kolom (garis besar) | Memilih urutan kolom untuk satu query nyata | 15 mnt |

📖 **Rujukan:** dokumentasi PostgreSQL (*Indexes*, *Using EXPLAIN*), use-the-index-luke.com (bagian awal)
🚫 **Lewati dulu:** GIN/GiST, partial index, tuning `postgresql.conf`, vacuum

**🚦 Gate**

- [ ] 100 ribu baris data terisi
- [ ] Waktu query sebelum dan sesudah index tercatat
- [ ] Kapan index justru merugikan bisa dijelaskan

### W6-Jum · Koneksi dari Node

⏱ 3-4 jam (belajar ±45 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Satu endpoint `snip.link` yang membaca dari PostgreSQL lewat `pg` dengan connection pool dan query berparameter.
- **Kenapa dibangun:** Ini jembatan pertama antara API dan database, sekaligus tempat memahami SQL injection secara langsung.
- **Alur kerja:** pasang `pg` → buat `Pool` dari `DATABASE_URL` → tulis query berparameter → demonstrasikan injection pada versi yang menggabungkan string → perbaiki.
- **Hasil akhir:** Endpoint yang membaca data nyata dan catatan demo injection.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Driver `pg`: `Pool`, `pool.query` | Menjalankan query dari Node dan membaca `rows` | 20 mnt |
| 2 | Parameterized query (`$1`, `$2`) | Menjelaskan kenapa string concatenation berbahaya (SQL injection) dan mendemonstrasikannya | 20 mnt |
| 3 | Connection string via environment | Menaruh kredensial di `.env` | 5 mnt |

📖 **Rujukan:** dokumentasi `node-postgres` (*Pooling, Queries*)
🚫 **Lewati dulu:** ORM (W7), `LISTEN/NOTIFY`, prepared statement manual, SSL detail

**🚦 Gate**

- [ ] Endpoint membaca data dari PostgreSQL
- [ ] Semua query memakai parameter
- [ ] Kenapa itu mencegah SQL injection bisa dijelaskan

### W6-Sab-Min · snip.link v2 (PostgreSQL)

⏱ ±12 jam (belajar ±1 jam · bangun ±11 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** `snip.link` v2: seluruh penyimpanan dipindah ke PostgreSQL, klik dicatat di tabel `clicks`, dan ada endpoint statistik.
- **Kenapa dibangun:** Data kini bertahan setelah server mati dan project mulai menyerupai produk. Ini juga pertama kalinya skema dikelola lewat file migrasi.
- **Alur kerja:** buat migrasi skema → ganti penyimpanan memori dengan query → catat klik saat redirect → buat endpoint statistik → uji restart server.
- **Hasil akhir:** API berbasis PostgreSQL dengan data yang bertahan.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Pola mencatat klik tanpa menunda redirect (catat setelah respons dikirim) | Menjelaskan trade-off menunggu vs tidak menunggu insert | 20 mnt |
| 2 | `ON CONFLICT` untuk menangani kode pendek bentrok | Menangani bentrok tanpa crash | 20 mnt |
| 3 | `INSERT ... RETURNING` | Mengambil data baru tanpa query kedua | 10 mnt |

📖 **Rujukan:** dokumentasi PostgreSQL (*INSERT*, bagian `ON CONFLICT`)
🚫 **Lewati dulu:** caching (W19), geolokasi IP, parsing user-agent

**🚦 Gate**

- [ ] Data bertahan setelah restart server
- [ ] Klik tercatat di tabel `clicks`
- [ ] Endpoint statistik berjalan dan skema dibuat lewat file migrasi

### Minggu 7: Migrasi, Transaksi, dan Arsitektur

### W7-Sen · Migrasi Database

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Sistem migrasi untuk `snip.link`: skema dibangun dari nol lewat file berurutan, masing-masing punya `up` dan `down`.
- **Kenapa dibangun:** Di tim dan production, skema tidak boleh diubah manual. Migrasi membuat perubahan bisa ditinjau dan diulang.
- **Alur kerja:** pilih satu tool → pindahkan skema ke migrasi pertama → buat satu migrasi tambahan → coba rollback → jalankan dari database kosong.
- **Hasil akhir:** Satu perintah untuk membangun seluruh skema.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Konsep migrasi: file berurutan, `up` dan `down`, tabel riwayat | Menjelaskan kenapa skema tidak diubah manual | 15 mnt |
| 2 | Satu tool saja (`node-pg-migrate` atau Drizzle Kit) | Membuat, menjalankan, dan me-rollback satu migrasi | 30 mnt |
| 3 | Aturan migrasi aman (jangan ubah migrasi yang sudah jalan) | Menyebut 3 aturan dasar | 15 mnt |

📖 **Rujukan:** dokumentasi tool pilihanmu (*Getting started*)
🚫 **Lewati dulu:** zero-downtime migration, migrasi data besar, membandingkan banyak tool

**🚦 Gate**

- [ ] Skema bisa dibuat ulang dari nol dengan satu perintah
- [ ] Ada migrasi yang bisa di-rollback
- [ ] Semua perubahan skema lewat migrasi

### W7-Sel · Query Builder atau ORM

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Satu modul `snip.link` ditulis ulang dengan Drizzle atau Prisma, dan catatan perbandingan dengan SQL mentah.
- **Kenapa dibangun:** Banyak lowongan memakai ORM. Mencobanya pada kode yang sudah kamu pahami membuat penilaianmu adil.
- **Alur kerja:** definisikan skema di tool → tulis ulang 3 query → bandingkan kode dan type → catat plus dan minusnya.
- **Hasil akhir:** Satu modul yang memakai tool baru dan catatan keputusan.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Definisi skema di kode dan type otomatis | Mendapat type TypeScript dari skema | 25 mnt |
| 2 | Query dasar: select, insert, update, delete, join | Menulis ulang 3 query `pg` lama dengan tool baru | 35 mnt |
| 3 | Kapan memakai SQL mentah dibanding ORM | Menyebut 2 kasus yang lebih baik memakai SQL mentah | 15 mnt |

📖 **Rujukan:** dokumentasi Drizzle atau Prisma (*Quick start*, *CRUD*)
🚫 **Lewati dulu:** relasi kompleks, extension, multi-schema, perbandingan 5 ORM

**🚦 Gate**

- [ ] Satu modul dimigrasi ke tool pilihanmu
- [ ] Ada catatan kelebihan dan kekurangannya
- [ ] Type data dari database terbaca di TypeScript

### W7-Rab · Transaksi

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Operasi multi-langkah yang dibungkus transaksi (misalnya membuat link sekaligus catatan awalnya) dengan helper `withTransaction` dan test kegagalan.
- **Kenapa dibangun:** Transaksi mencegah data setengah jadi, dan konsep ini jadi inti `bookly` nanti.
- **Alur kerja:** pelajari ACID → coba `BEGIN` dan `ROLLBACK` di `psql` → tulis helper di Node → paksa kegagalan di tengah → pastikan semuanya batal.
- **Hasil akhir:** Helper transaksi yang bisa dipakai ulang dan test yang membuktikan rollback.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | ACID: atomicity, consistency, isolation, durability | Menjelaskan tiap huruf dengan satu contoh nyata (transfer saldo) | 20 mnt |
| 2 | `BEGIN`, `COMMIT`, `ROLLBACK` di `psql` | Menjalankan transaksi manual dan membatalkannya | 15 mnt |
| 3 | Transaksi dari Node (`client` dari pool, `try/catch/finally`) | Menulis helper `withTransaction` | 20 mnt |
| 4 | Isolation level (hanya nama dan masalah yang dicegah) | Menyebut apa itu dirty read dan non-repeatable read | 5 mnt |

📖 **Rujukan:** dokumentasi PostgreSQL (*Transactions*), dokumentasi `node-postgres` (*Transactions*)
🚫 **Lewati dulu:** MVCC internal, serializable detail, two-phase commit, savepoint

**🚦 Gate**

- [ ] Ada operasi multi-langkah dalam satu transaksi
- [ ] Kegagalan di tengah membatalkan seluruh operasi (dibuktikan dengan test)
- [ ] ACID bisa dijelaskan dengan contoh

### W7-Kam · Arsitektur Berlapis

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Refactor `snip.link` menjadi lapisan route → service → repository, tanpa SQL di route.
- **Kenapa dibangun:** Kode berlapis mudah dites dan diubah, dan pola ini akan kamu temui di hampir semua codebase kerja.
- **Alur kerja:** gambar diagram lapis → pindahkan SQL ke repository → pindahkan logika ke service → route hanya menerjemahkan HTTP.
- **Hasil akhir:** Struktur folder berlapis dan diagramnya.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Lapisan: route/controller → service → repository | Menyebut tanggung jawab tiap lapis dan apa yang tidak boleh ada di dalamnya | 25 mnt |
| 2 | Dependency injection sederhana (kirim dependency lewat parameter/constructor) | Mengganti repository asli dengan versi palsu untuk test | 25 mnt |
| 3 | Pemisahan DTO (bentuk request) dan model database | Menjelaskan kenapa tidak mengirim baris database mentah ke klien | 10 mnt |

📖 **Rujukan:** artikel *Layered architecture* (Martin Fowler atau setara), contoh struktur proyek Express yang populer
🚫 **Lewati dulu:** DDD, hexagonal/clean architecture penuh, framework DI (InversifyJS, NestJS)

**🚦 Gate**

- [ ] Tidak ada query SQL di route
- [ ] Tiap lapis punya satu tanggung jawab
- [ ] Diagram lapis digambar

### W7-Jum · Pagination dan Filter

⏱ 3-4 jam (belajar ±45 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Endpoint daftar link yang mendukung halaman, pencarian, dan pengurutan dengan parameter tervalidasi.
- **Kenapa dibangun:** Daftar tanpa pagination akan jebol saat data bertambah, dan pola ini ada di hampir setiap API.
- **Alur kerja:** buat versi offset → ukur masalahnya → buat versi cursor → validasi parameter → whitelist kolom pengurutan.
- **Hasil akhir:** Endpoint daftar yang siap menangani data besar.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Offset pagination (`LIMIT`/`OFFSET`) dan kelemahannya | Menjelaskan kenapa offset besar lambat | 15 mnt |
| 2 | Cursor/keyset pagination | Menulis query keyset sederhana | 20 mnt |
| 3 | Whitelist kolom untuk `ORDER BY` | Mencegah injeksi lewat parameter pengurutan | 10 mnt |

📖 **Rujukan:** use-the-index-luke.com (*Pagination*, bagian *Fast by Keyset*)
🚫 **Lewati dulu:** full-text search, Elasticsearch, GraphQL connection

**🚦 Gate**

- [ ] Pagination, pencarian, dan pengurutan berjalan
- [ ] Parameter divalidasi
- [ ] Kapan cursor lebih baik dari offset bisa dijelaskan

### W7-Sab-Min · snip.link v3 (refactor)

⏱ ±12 jam (belajar ±1 jam · bangun ±11 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** `snip.link` v3: seluruh kode berlapis, skema lewat migrasi, operasi penting dalam transaksi, dan daftar dengan pagination.
- **Kenapa dibangun:** Minggu ini membersihkan fondasi sebelum deploy. Refactor bertahap adalah keterampilan kerja nyata.
- **Alur kerja:** catat perilaku lama dengan daftar `curl` → refactor satu endpoint per langkah → jalankan `curl` setelah tiap langkah → commit kecil-kecil.
- **Hasil akhir:** Perilaku sama seperti sebelumnya, tetapi struktur jauh lebih rapi.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Refactor bertahap: satu endpoint per langkah, test manual setelah tiap langkah | Menyebut urutan refactor yang menjaga aplikasi tetap jalan | 20 mnt |
| 2 | Karakterisasi perilaku lama sebelum diubah (catat input dan output endpoint) | Punya daftar `curl` sebagai pengaman | 20 mnt |
| 3 | Commit kecil dan pesan commit yang jelas | Riwayat Git bisa dibaca sebagai cerita | 10 mnt |

📖 **Rujukan:** dokumentasi Git (*Commit guidelines*), `Conventional Commits` (singkat)
🚫 **Lewati dulu:** menulis ulang dari nol, ganti framework, fitur baru

**🚦 Gate**

- [ ] Struktur kode berlapis
- [ ] Migrasi berjalan dari database kosong
- [ ] Semua endpoint lama tetap bekerja

### Minggu 8: Finishing dan Deploy Pertama

### W8-Sen · Dokumentasi API

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Halaman dokumentasi interaktif untuk `snip.link` memakai OpenAPI (Swagger UI atau Scalar).
- **Kenapa dibangun:** API tanpa dokumentasi sulit dipakai orang lain dan terlihat kurang matang di portofolio.
- **Alur kerja:** baca contoh OpenAPI → tulis skema endpoint → tampilkan lewat Swagger UI → coba tiap endpoint dari halaman.
- **Hasil akhir:** Halaman `/docs` yang bisa dicoba langsung.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Struktur OpenAPI: `paths`, `components`, `schemas`, `responses` | Membaca satu file OpenAPI orang lain | 25 mnt |
| 2 | Swagger UI atau Scalar untuk menampilkan dokumentasi | Menampilkan dokumentasi dari file OpenAPI | 15 mnt |
| 3 | Menghasilkan dokumentasi dari skema Zod (opsional, hanya jika mudah) | Memutuskan menulis manual atau otomatis | 20 mnt |

📖 **Rujukan:** swagger.io (*OpenAPI Guide*), dokumentasi `swagger-ui-express`
🚫 **Lewati dulu:** generator SDK klien, OpenAPI 3.1 vs 3.0 perbedaan halus, mock server

**🚦 Gate**

- [ ] Halaman dokumentasi interaktif tersedia
- [ ] Semua endpoint, request, dan response terdokumentasi
- [ ] Contoh request bisa dicoba dari halaman itu

### W8-Sel · Rate Limiting dan Keamanan Dasar

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Perlindungan dasar API: header keamanan (`helmet`), pembatasan laju request, dan penolakan URL tujuan berbahaya.
- **Kenapa dibangun:** URL shortener rawan disalahgunakan, dan ini pertama kalinya kamu memikirkan API dari sisi penyerang.
- **Alur kerja:** pasang `helmet` → pasang rate limit → tulis validasi skema URL → uji dengan request beruntun dan URL `javascript:`.
- **Hasil akhir:** API yang menolak penyalahgunaan sederhana.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `helmet`: header keamanan yang diaktifkan | Menyebut 3 header yang ditambahkan dan fungsinya | 15 mnt |
| 2 | Rate limiting (`express-rate-limit`): window, limit, per IP | Membatasi endpoint pembuatan link | 20 mnt |
| 3 | Validasi URL tujuan (hanya `http`/`https`, tolak `javascript:`) | Menolak skema berbahaya | 15 mnt |
| 4 | `trust proxy` (kenapa IP klien terlihat salah di belakang proxy) | Menjelaskan kapan perlu diaktifkan | 10 mnt |

📖 **Rujukan:** dokumentasi `helmet`, OWASP *Unvalidated Redirects Cheat Sheet*
🚫 **Lewati dulu:** WAF, CAPTCHA, DDoS mitigation, rate limit terdistribusi (Redis, dibahas W19)

**🚦 Gate**

- [ ] Endpoint dibatasi (dibuktikan dengan permintaan beruntun)
- [ ] Header keamanan terpasang
- [ ] URL berskema berbahaya ditolak

### W8-Rab · Docker Dasar

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** `Dockerfile` untuk API dan `docker-compose.yml` yang menjalankan API dan PostgreSQL sekaligus dengan volume.
- **Kenapa dibangun:** Docker membuat lingkungan yang sama di mana saja dan dipakai di hampir semua deployment.
- **Alur kerja:** jalankan PostgreSQL di container → tulis `Dockerfile` → tulis file compose → uji `docker compose up` dari kondisi bersih.
- **Hasil akhir:** Seluruh stack berjalan dengan satu perintah.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Image vs container, `docker run`, `docker ps`, `docker logs` | Menjalankan PostgreSQL dalam container dan terhubung dari host | 20 mnt |
| 2 | `Dockerfile`: `FROM`, `WORKDIR`, `COPY`, `RUN`, `CMD`, `.dockerignore` | Membangun image dari project Node | 25 mnt |
| 3 | `docker compose`: service, `depends_on`, volume, environment | Menjalankan API dan database dengan satu file compose | 25 mnt |
| 4 | Multi-stage build (konsep) | Menjelaskan kenapa image akhir bisa lebih kecil | 5 mnt |

📖 **Rujukan:** dokumentasi Docker (*Get started*, *Compose*)
🚫 **Lewati dulu:** Kubernetes, Docker Swarm, jaringan Docker lanjut, registry privat

**🚦 Gate**

- [ ] `docker compose up` menjalankan API dan database
- [ ] Image dibangun dengan multi-stage atau cukup ramping
- [ ] Data database bertahan lewat volume

### W8-Kam · Deploy (Bagian 1)

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Persiapan production: akun platform, database terkelola, environment variable, dan satu deploy percobaan.
- **Kenapa dibangun:** Deploy sering membuat pemula mentok, jadi dibagi dua hari agar tidak terburu-buru.
- **Alur kerja:** pilih platform → buat database → isi environment variable → atur perintah build dan start → deploy percobaan → perbaiki error pertama.
- **Hasil akhir:** Aplikasi yang sudah bisa berjalan di platform, meski belum final.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Memilih satu platform (Railway, Render, Fly.io, atau VPS) | Memilih dengan 3 alasan, lalu berhenti membandingkan | 15 mnt |
| 2 | Database terkelola vs menjalankan sendiri | Menjelaskan trade-off singkat | 10 mnt |
| 3 | Environment variable di platform | Menyetel `DATABASE_URL` dan secret lain di platform | 15 mnt |
| 4 | Build dan start command untuk project Node | Mengonfigurasi `build` dan `start` | 20 mnt |

📖 **Rujukan:** dokumentasi platform pilihanmu (*Deploy a Node app*)
🚫 **Lewati dulu:** domain kustom, load balancer, multi-region, infrastructure as code

**🚦 Gate**

- [ ] Database production aktif
- [ ] Secret tidak ada di repository
- [ ] Deploy percobaan berhasil

### W8-Jum · Deploy (Bagian 2)

⏱ 3-4 jam (belajar ±45 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Deploy final: migrasi production, log, health check, dan URL publik yang berfungsi.
- **Kenapa dibangun:** Ini yang membuat `snip.link` benar-benar bisa dicoba orang lain.
- **Alur kerja:** jalankan migrasi production → verifikasi tiap endpoint → baca log → atur health check → catat URL di README.
- **Hasil akhir:** API yang online.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Menjalankan migrasi di production dengan aman | Menjalankan migrasi saat deploy atau sebagai langkah terpisah | 20 mnt |
| 2 | Membaca log production | Menemukan penyebab satu error dari log platform | 15 mnt |
| 3 | Health check dan restart otomatis | Menyetel `GET /health` sebagai health check platform | 10 mnt |

📖 **Rujukan:** dokumentasi platform (*Logs, Health checks*)
🚫 **Lewati dulu:** blue-green/canary deployment, auto-scaling, APM berbayar

**🚦 Gate**

- [ ] API bisa diakses lewat URL publik
- [ ] Migrasi production berjalan
- [ ] `GET /health` dipantau

### W8-Sab-Min · snip.link Online + Frontend Tipis `[PORTOFOLIO]`

⏱ ±12 jam (belajar ±1 jam · bangun ±11 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Halaman web sederhana dengan formulir yang memanggil API `snip.link` production untuk memendekkan link, tombol salin, dan entri di Portfolio Hub.
- **Kenapa dibangun:** Pengunjung portofolio ingin mencoba, bukan membaca dokumentasi. Frontend tipis juga menutup siklus dari input sampai redirect.
- **Alur kerja:** buat formulir → panggil API (atur CORS) → tampilkan hasil → tambahkan tombol salin → tulis README → tambahkan ke Portfolio Hub.
- **Hasil akhir:** Demo publik dan README project yang lengkap.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Memanggil API sendiri dari browser (`fetch` + CORS) | Memanggil API production dari halaman statis tanpa error CORS | 25 mnt |
| 2 | Menyalin ke clipboard (`navigator.clipboard`) | Menambahkan tombol "salin link" | 10 mnt |
| 3 | Menulis README untuk project portofolio (masalah, demo, stack, cara jalan) | Orang asing paham project dalam 2 menit | 25 mnt |

📖 **Rujukan:** MDN *Clipboard API*, README project populer sebagai contoh
🚫 **Lewati dulu:** framework frontend, autentikasi pengguna, desain rumit

**🚦 Gate**

- [ ] Orang lain bisa memendekkan link lewat browser
- [ ] README berisi URL demo dan dokumentasi API
- [ ] Project tampil di Portfolio Hub

> [!NOTE]
> **Hasil akhir Bulan 2:** REST API dengan Express dan PostgreSQL, online dan terdokumentasi.

---

## Bulan 3: Auth, Testing, dan Kualitas

**Tujuan:** backend yang aman, teruji, dan siap dipakai banyak user. Project dua minggu: `taskboard-api`, backend aplikasi kanban multi-user (mirip Trello versi sederhana). Kamu bisa memakainya sendiri untuk mengelola roadmap ini.

### Minggu 9: Akun dan Sesi

### W9-Sen · Password dan Hashing

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Endpoint register dan login untuk `taskboard-api` dengan password yang di-hash (bcrypt atau argon2).
- **Kenapa dibangun:** Menyimpan password dengan salah adalah kesalahan paling serius yang bisa dibuat backend developer.
- **Alur kerja:** pelajari hash dan salt → buat tabel `users` → endpoint register → endpoint login → pesan error yang tidak membocorkan informasi.
- **Hasil akhir:** Akun yang bisa dibuat dan diperiksa dengan aman.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Hash vs enkripsi, kenapa password di-hash | Menjelaskan beda keduanya dalam dua kalimat | 15 mnt |
| 2 | Salt dan cost factor pada bcrypt atau argon2 | Menjelaskan kenapa hash MD5/SHA biasa tidak cukup | 20 mnt |
| 3 | Alur register dan login | Menggambar alur data dari form sampai database | 15 mnt |
| 4 | Pesan error yang tidak membocorkan (enumerasi user) | Memberi pesan login gagal yang sama untuk email salah dan password salah | 10 mnt |

📖 **Rujukan:** OWASP *Password Storage Cheat Sheet*, dokumentasi `bcrypt` atau `argon2`
🚫 **Lewati dulu:** implementasi hash sendiri, MFA, login sosial (OAuth), passkey

**🚦 Gate**

- [ ] Register dan login berjalan
- [ ] Password tidak pernah tersimpan polos
- [ ] Pesan error login tidak membocorkan apakah email terdaftar

### W9-Sel · JWT

⏱ 3-4 jam (belajar ±1,25 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Login mengembalikan access token (JWT), dan middleware yang memverifikasinya untuk melindungi route.
- **Kenapa dibangun:** Autentikasi stateless adalah pola dominan di API modern.
- **Alur kerja:** pecah satu JWT di jwt.io → tanda tangani saat login → tulis middleware verifikasi → lindungi satu route → uji tanpa token, token rusak, dan token kedaluwarsa.
- **Hasil akhir:** Route terproteksi yang bekerja.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Struktur JWT: header, payload, signature | Memecah satu token di jwt.io dan menjelaskan tiap bagian | 20 mnt |
| 2 | Access token (singkat) vs refresh token (panjang) | Menjelaskan kenapa dua token dipakai | 20 mnt |
| 3 | Menandatangani dan memverifikasi (`jsonwebtoken` atau `jose`) | Menulis middleware yang memverifikasi token | 20 mnt |
| 4 | Kelemahan JWT (tidak bisa dicabut, jangan simpan data sensitif di payload) | Menyebut 3 kelemahan dan mitigasinya | 15 mnt |

📖 **Rujukan:** jwt.io *Introduction*, OWASP *JSON Web Token Cheat Sheet*
🚫 **Lewati dulu:** enkripsi JWT (JWE), kunci asimetris RS256, OAuth/OIDC, JWKS

**🚦 Gate**

- [ ] Login menghasilkan token
- [ ] Route terproteksi menolak request tanpa token valid
- [ ] Kelemahan JWT bisa dijelaskan

### W9-Rab · Refresh Token dan Logout

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Refresh token (disimpan sebagai hash di database dan dikirim lewat cookie `httpOnly`), rotasi token, dan logout yang benar-benar mencabut sesi.
- **Kenapa dibangun:** Access token yang pendek membatasi kerusakan jika bocor, sementara refresh token membuat pengguna tidak perlu login ulang terus.
- **Alur kerja:** buat tabel refresh token → endpoint refresh dengan rotasi → deteksi pemakaian ulang → endpoint logout → uji seluruh alur.
- **Hasil akhir:** Siklus sesi yang lengkap.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Menyimpan refresh token di database (hash-nya) | Menjelaskan kenapa token disimpan sebagai hash | 15 mnt |
| 2 | Rotasi refresh token dan deteksi pemakaian ulang | Menggambar alur rotasi | 20 mnt |
| 3 | Cookie `httpOnly`, `secure`, `sameSite` | Menyebut fungsi tiap atribut | 15 mnt |
| 4 | Revoke saat logout | Memastikan token lama tidak bisa dipakai | 10 mnt |

📖 **Rujukan:** OWASP *Session Management Cheat Sheet*, MDN *Set-Cookie*
🚫 **Lewati dulu:** sesi server-side dengan Redis (bahas bersama W19), single sign-on, device management

**🚦 Gate**

- [ ] Token bisa diperbarui
- [ ] Logout benar-benar mencabut sesi
- [ ] Refresh token yang dipakai ulang ditolak

### W9-Kam · Skema Database Taskboard

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Skema `taskboard-api`: `users`, `boards`, `board_members` (dengan peran), dan `tasks`, lewat migrasi.
- **Kenapa dibangun:** Relasi banyak-ke-banyak dengan peran adalah inti aplikasi kolaborasi.
- **Alur kerja:** tentukan relasi → gambar ERD → pilih aturan hapus → tulis migrasi → isi data uji.
- **Hasil akhir:** Skema final dan ERD.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Relasi one-to-many dan many-to-many | Menunjuk tiap relasi pada ERD taskboard | 20 mnt |
| 2 | Tabel pivot dengan kolom tambahan (`role` di `board_members`) | Menjelaskan kenapa `role` ada di tabel pivot | 15 mnt |
| 3 | `ON DELETE CASCADE` vs `RESTRICT` | Memilih aturan hapus untuk tiap relasi | 15 mnt |
| 4 | Soft delete (`deleted_at`) | Menjelaskan kapan memakainya | 10 mnt |

📖 **Rujukan:** PostgreSQL Tutorial (*Foreign key*), contoh skema Trello/Kanban
🚫 **Lewati dulu:** multi-tenancy tingkat lanjut, row-level security, audit trigger, event sourcing

**🚦 Gate**

- [ ] Tabel `users`, `boards`, `board_members`, `tasks` selesai
- [ ] Migrasi berjalan dari database kosong
- [ ] ERD diperbarui

### W9-Jum · CRUD Board

⏱ 3-4 jam (belajar ±30 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Endpoint membuat, melihat, mengubah, dan menghapus board, yang hanya mengembalikan board milik atau diikuti pengguna yang login.
- **Kenapa dibangun:** Ini menerapkan autentikasi pada data nyata dan memulai kebiasaan menyaring data per pemilik.
- **Alur kerja:** ambil `userId` dari token → query dengan filter keanggotaan → validasi input → uji akses oleh user lain.
- **Hasil akhir:** CRUD board yang terisolasi per pengguna.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Autentikasi vs otorisasi | Menjelaskan beda keduanya dengan contoh | 10 mnt |
| 2 | Mengambil `userId` dari token dan memfilter query berdasarkan pemilik | Menulis query yang selalu menyertakan `owner/member` | 20 mnt |

📖 **Rujukan:** OWASP *Authorization Cheat Sheet* (bagian awal)
🚫 **Lewati dulu:** policy engine (Casbin, OPA), ABAC, permission per field

**🚦 Gate**

- [ ] CRUD board berjalan
- [ ] User A tidak bisa membaca board user B
- [ ] Validasi input lengkap

### W9-Sab-Min · CRUD Task dan Urutan

⏱ ±12 jam (belajar ±1,5 jam · bangun ±10 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** CRUD task di dalam board: buat, ubah, pindah antar kolom, urutkan ulang, dan hapus, dengan akses terbatas pada anggota.
- **Kenapa dibangun:** Urutan dan pemindahan adalah masalah desain yang tidak sepele, dan ini fitur inti kanban.
- **Alur kerja:** pilih strategi `position` → endpoint CRUD → endpoint pindah dalam transaksi → uji urutan setelah banyak perpindahan.
- **Hasil akhir:** Papan kanban yang bisa dikelola lewat API.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Strategi menyimpan urutan: kolom `position` integer vs fractional index | Memilih satu strategi dan menjelaskan kelemahannya | 30 mnt |
| 2 | Memindahkan item dalam transaksi | Memindah task tanpa urutan ganda | 20 mnt |
| 3 | Optimistic locking (`version` atau `updated_at`) sebagai konsep | Menjelaskan masalah dua orang mengedit task yang sama | 20 mnt |

📖 **Rujukan:** artikel *Implementing reordering* (fractional indexing), catatan hasil W7-Rab sendiri
🚫 **Lewati dulu:** CRDT, collaborative editing real-time, drag-and-drop frontend

**🚦 Gate**

- [ ] Task bisa dibuat, diubah, dipindah, dihapus
- [ ] Urutan task konsisten setelah dipindah
- [ ] Semua dibatasi oleh kepemilikan

### Minggu 10: Otorisasi dan Fitur Tim

### W10-Sen-Sel · RBAC (2 hari)

⏱ 6-8 jam (belajar ±2 jam · bangun ±5 jam) · 🏷 Mini-mingguan

**🔎 Overview**

- **Yang dibangun:** Peran `owner`, `admin`, dan `member` dengan hak berbeda, middleware otorisasi, dan tabel peran × aksi di README.
- **Kenapa dibangun:** Tim butuh batas siapa boleh apa, dan kesalahan di sini adalah sumber kebocoran data nomor satu.
- **Alur kerja:** tulis tabel peran × aksi → buat middleware `requireRole` → terapkan ke route → tulis test untuk setiap sel tabel.
- **Hasil akhir:** Otorisasi yang terdokumentasi dan teruji.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | RBAC: peran, izin, dan pemetaannya | Membuat tabel peran × aksi untuk taskboard | 30 mnt |
| 2 | Middleware otorisasi per route (`requireRole`) | Memasang pemeriksaan peran di route | 30 mnt |
| 3 | IDOR/BOLA (akses objek milik orang lain lewat ID) | Menjelaskan serangan dan cara mencegahnya | 30 mnt |
| 4 | Prinsip least privilege | Menjelaskan alasan peran default adalah yang terendah | 10 mnt |

📖 **Rujukan:** OWASP *Authorization Cheat Sheet*, OWASP API Security Top 10 (*BOLA*)
🚫 **Lewati dulu:** ABAC, policy engine, izin dinamis dari database

**🚦 Gate**

- [ ] Tiga peran berjalan dengan hak berbeda
- [ ] Aturan akses tercatat dalam tabel di README
- [ ] Setiap aturan diuji

### W10-Rab · Undang Anggota

⏱ 3-4 jam (belajar ±45 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Fitur mengundang orang ke board lewat token undangan yang kedaluwarsa dan sekali pakai, dikirim lewat email (ke Mailpit lokal).
- **Kenapa dibangun:** Ini mengubah board pribadi menjadi board tim, sekaligus melatih penanganan token yang aman.
- **Alur kerja:** buat tabel undangan → hasilkan token acak → kirim email ke Mailpit → endpoint terima undangan → uji kedaluwarsa.
- **Hasil akhir:** Alur undang dan terima yang berfungsi.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Token undangan acak, kedaluwarsa, sekali pakai | Menghasilkan token yang aman dan menyimpan hash-nya | 20 mnt |
| 2 | Mengirim email (dummy dulu: log ke console atau Mailpit) | Mengirim undangan ke inbox lokal tanpa layanan berbayar | 20 mnt |

📖 **Rujukan:** dokumentasi `nodemailer`, Mailpit (*Getting started*)
🚫 **Lewati dulu:** template email canggih, penyedia email transaksional, SPF/DKIM

**🚦 Gate**

- [ ] Undangan lewat email atau kode berfungsi
- [ ] Undangan kedaluwarsa tidak bisa dipakai
- [ ] Peran awal anggota bisa ditentukan

### W10-Kam · Komentar dan Riwayat Aktivitas

⏱ 3-4 jam (belajar ±45 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Komentar pada task dan riwayat aktivitas (siapa mengubah apa dan kapan) yang ditulis dalam transaksi yang sama dengan perubahannya.
- **Kenapa dibangun:** Riwayat aktivitas umum di produk kolaborasi, dan fitur ini melatih konsistensi data.
- **Alur kerja:** buat tabel `comments` dan `activities` → catat aktivitas di service → baca riwayat dengan pagination.
- **Hasil akhir:** Komentar dan riwayat yang konsisten.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Pola audit log (tabel `activities`: siapa, apa, kapan, objek) | Merancang tabel yang cukup untuk menampilkan riwayat | 20 mnt |
| 2 | Menulis log aktivitas dalam transaksi yang sama dengan perubahan | Menjelaskan kenapa harus satu transaksi | 15 mnt |
| 3 | Kolom `jsonb` untuk detail perubahan | Menyimpan dan membaca satu objek JSON | 10 mnt |

📖 **Rujukan:** dokumentasi PostgreSQL (*JSON types*, bagian pengantar)
🚫 **Lewati dulu:** event sourcing, CDC, trigger database untuk audit

**🚦 Gate**

- [ ] Komentar bisa ditambah dan dihapus oleh pemiliknya
- [ ] Perubahan task tercatat di riwayat
- [ ] Riwayat bisa dibaca dengan pagination

### W10-Jum · Audit Keamanan

⏱ 3-4 jam (belajar ±1,5 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Audit keamanan atas API-mu sendiri memakai OWASP API Security Top 10, dengan daftar temuan dan perbaikannya.
- **Kenapa dibangun:** Melihat kode sendiri dari sisi penyerang adalah cara tercepat memahami keamanan.
- **Alur kerja:** baca Top 10 → periksa tiap item terhadap kodemu → catat temuan → perbaiki minimal 3 → uji ulang.
- **Hasil akhir:** Dokumen `SECURITY-AUDIT.md`.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | OWASP API Security Top 10: baca daftar dan satu paragraf tiap item | Menyebut 10 item dan mana yang paling relevan untuk API-mu | 40 mnt |
| 2 | XSS, CSRF, SQL injection | Menjelaskan satu skenario serangan tiap jenis dan pencegahannya | 30 mnt |
| 3 | Mass assignment | Menunjukkan di kodemu bahwa field `role` tidak bisa diisi dari body | 20 mnt |

📖 **Rujukan:** owasp.org (*API Security Top 10*, *Cheat Sheet Series*)
🚫 **Lewati dulu:** penetration testing tool (Burp, ZAP) mendalam, kriptografi lanjut, compliance (SOC2, ISO)

**🚦 Gate**

- [ ] Daftar periksa OWASP diisi untuk API-mu
- [ ] Minimal 3 temuan diperbaiki
- [ ] Temuan dan perbaikannya dicatat

### W10-Sab-Min · taskboard-api v1 `[PORTOFOLIO]`

⏱ ±12 jam (belajar ±1 jam · bangun ±11 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Rilis pertama `taskboard-api` v1.0.0: seluruh fitur minggu 9 dan 10, di-deploy, dengan dokumentasi API dan diagram.
- **Kenapa dibangun:** Project portofolio ini menunjukkan auth, otorisasi, dan relasi data yang kompleks.
- **Alur kerja:** uji seluruh alur → perbaiki bug → deploy → tulis changelog dan diagram → buat rilis di GitHub.
- **Hasil akhir:** URL online dan rilis v1.0.0.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Git tag dan GitHub Releases | Membuat rilis `v1.0.0` | 15 mnt |
| 2 | Menulis changelog singkat | Mencatat fitur dan perbaikan rilis | 10 mnt |
| 3 | Menulis diagram sederhana (Mermaid di README) | Menampilkan ERD atau alur auth di README GitHub | 20 mnt |

📖 **Rujukan:** dokumentasi GitHub (*Mermaid diagrams*, *Releases*)
🚫 **Lewati dulu:** semantic-release otomatis, dokumentasi situs terpisah

**🚦 Gate**

- [ ] Semua fitur Minggu 9-10 berjalan
- [ ] Sudah di-deploy
- [ ] Dokumentasi API lengkap

### Minggu 11: Testing

### W11-Sen · Unit Test

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Unit test untuk service utama (auth, board, task) dengan repository palsu.
- **Kenapa dibangun:** Test membuatmu berani mengubah kode, dan unit test adalah dasar dari semua jenis test lain.
- **Alur kerja:** pasang Vitest → test fungsi murni → mock repository → test service → pastikan semua jalan dengan satu perintah.
- **Hasil akhir:** Suite unit test.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Vitest (atau Jest): `describe`, `it`, `expect` | Menjalankan test dan membaca hasilnya | 20 mnt |
| 2 | Pola arrange-act-assert | Menulis test dengan tiga bagian yang jelas | 10 mnt |
| 3 | Mock dan stub (`vi.fn`, `vi.mock`) | Mengganti repository dengan versi palsu | 25 mnt |
| 4 | Apa yang layak di-unit-test | Menyebut 3 hal yang layak dan 2 yang tidak | 5 mnt |

📖 **Rujukan:** dokumentasi Vitest (*Getting Started*, *Mocking*)
🚫 **Lewati dulu:** TDD ketat, mutation testing, snapshot testing, test coverage 100%

**🚦 Gate**

- [ ] Service utama punya unit test
- [ ] Test berjalan dengan satu perintah
- [ ] Kapan mock berlebihan bisa dijelaskan

### W11-Sel · Integration Test

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Integration test untuk endpoint auth lewat Supertest ke database test yang terpisah.
- **Kenapa dibangun:** Unit test tidak menangkap masalah antar lapis, sedangkan integration test membuktikan alur yang sebenarnya.
- **Alur kerja:** siapkan database test → buat helper reset data → test register, login, refresh, dan logout → baca hasilnya.
- **Hasil akhir:** Test auth dari ujung ke ujung.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Supertest: memanggil app Express tanpa membuka port | Menulis test `POST /auth/login` | 20 mnt |
| 2 | Database test terpisah (database berbeda atau container Testcontainers) | Menjalankan test di database yang tidak menyentuh data development | 25 mnt |
| 3 | Membersihkan atau me-reset data antar test (truncate, transaksi rollback) | Memastikan test tidak mengotori satu sama lain | 15 mnt |

📖 **Rujukan:** dokumentasi Supertest, dokumentasi Testcontainers (opsional)
🚫 **Lewati dulu:** contract testing, end-to-end browser (Playwright), performance test

**🚦 Gate**

- [ ] Endpoint auth teruji end-to-end
- [ ] Database test terpisah dari development
- [ ] Database dibersihkan antar test

### W11-Rab · Test Data

⏱ 3-4 jam (belajar ±45 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Factory data uji (user, board, task) dan pola agar test tidak saling mengganggu.
- **Kenapa dibangun:** Data uji yang berantakan membuat test rapuh dan membingungkan.
- **Alur kerja:** tulis factory → ganti data manual di test → jalankan test dengan urutan acak → perbaiki yang saling bergantung.
- **Hasil akhir:** Test yang stabil.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Factory fungsi (`createUser`, `createBoard`) | Membuat data uji dengan satu pemanggilan | 20 mnt |
| 2 | Fixture vs seed | Menjelaskan kapan memakai tiap pendekatan | 10 mnt |
| 3 | Test yang deterministik (waktu, acak, urutan) | Menghilangkan satu sumber flakiness dari test-mu | 15 mnt |

📖 **Rujukan:** dokumentasi `@faker-js/faker` (opsional)
🚫 **Lewati dulu:** library factory berat, snapshot database, fuzzing

**🚦 Gate**

- [ ] Test bisa dijalankan berulang dengan hasil sama
- [ ] Urutan test tidak memengaruhi hasil
- [ ] Ada factory untuk user, board, dan task

### W11-Kam · Test Otorisasi

⏱ 3-4 jam (belajar ±30 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Test yang membuktikan batas akses: user A tidak bisa menyentuh data user B, dan tiap peran hanya bisa melakukan aksi yang diizinkan.
- **Kenapa dibangun:** Bug otorisasi paling berbahaya dan paling mudah luput, dan test adalah satu-satunya pengaman.
- **Alur kerja:** tulis daftar skenario negatif → buat test tabel (`it.each`) → jalankan → perbaiki celah yang ketahuan.
- **Hasil akhir:** Matriks RBAC yang teruji.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Skenario negatif (apa yang tidak boleh terjadi) | Membuat daftar 10 skenario akses terlarang | 20 mnt |
| 2 | Test tabel (`it.each`) untuk matriks peran × aksi | Menguji seluruh matriks RBAC dengan satu blok | 10 mnt |

📖 **Rujukan:** tabel RBAC buatanmu di W10, dokumentasi Vitest (*test.each*)
🚫 **Lewati dulu:** property-based testing, generator kasus uji otomatis

**🚦 Gate**

- [ ] Test membuktikan user A tidak bisa menyentuh data user B
- [ ] Setiap peran punya test untuk aksi terlarang
- [ ] Semua test hijau

### W11-Jum · Coverage dan CI

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Workflow GitHub Actions yang menjalankan lint, build, dan test (dengan PostgreSQL) di setiap push, plus laporan coverage dan badge.
- **Kenapa dibangun:** CI membuat kualitas terjaga otomatis, dan badge hijau menunjukkan disiplinmu di portofolio.
- **Alur kerja:** tulis workflow dasar → tambahkan service PostgreSQL → tambahkan coverage → pasang badge di README.
- **Hasil akhir:** CI yang hijau di setiap push.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | GitHub Actions: workflow, job, step, trigger `push` dan `pull_request` | Menulis workflow yang menjalankan `npm test` | 30 mnt |
| 2 | Service container untuk PostgreSQL di CI | Menjalankan integration test di CI | 20 mnt |
| 3 | Coverage (`vitest --coverage`) dan cara membacanya | Menyebut kenapa coverage tinggi tidak menjamin kualitas | 10 mnt |

📖 **Rujukan:** dokumentasi GitHub Actions (*Quickstart*, *PostgreSQL service containers*)
🚫 **Lewati dulu:** matrix build, self-hosted runner, reusable workflow, layanan coverage pihak ketiga

**🚦 Gate**

- [ ] Test jalan otomatis di setiap push
- [ ] Laporan coverage tersedia
- [ ] Badge CI ada di README

### W11-Sab-Min · Lengkapi Test dan Perbaiki Bug

⏱ ±12 jam (belajar ±1 jam · bangun ±11 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Test tambahan di area paling berisiko dan perbaikan bug yang ditemukan, masing-masing dengan test regresi.
- **Kenapa dibangun:** Yang dikejar adalah kualitas, bukan angka coverage, jadi area berisiko dikerjakan lebih dulu.
- **Alur kerja:** daftar area berisiko → tulis test → temukan bug → tulis test yang gagal → perbaiki → pastikan hijau.
- **Hasil akhir:** Alur kritis yang teruji dan CI yang hijau.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Menentukan area berisiko (uang, data pengguna lain, transaksi, auth) | Membuat daftar 5 area dan prioritasnya | 20 mnt |
| 2 | Test regresi: tulis test yang gagal dulu, baru perbaiki bug | Mereproduksi satu bug dengan test sebelum memperbaikinya | 20 mnt |

📖 **Rujukan:** catatan temuan W10-Jum milikmu sendiri
🚫 **Lewati dulu:** mengejar angka coverage, menguji kode pihak ketiga

**🚦 Gate**

- [ ] Alur kritis (auth, otorisasi, pemindahan task) teruji
- [ ] Bug yang ditemukan diperbaiki dan punya test regresi
- [ ] CI hijau

### Minggu 12: Operasional

### W12-Sen · Logging dan Observability Dasar

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Request ID di setiap log, penyaringan data sensitif, dan health check yang memeriksa database.
- **Kenapa dibangun:** Saat terjadi error di production, log adalah satu-satunya bukti yang kamu punya.
- **Alur kerja:** buat middleware request ID → sertakan di log → redaksi field sensitif → buat health check dengan query ringan.
- **Hasil akhir:** Satu request bisa ditelusuri lewat log.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Structured logging dan level log | Menjelaskan kapan memakai `info`, `warn`, `error` | 15 mnt |
| 2 | Request ID (`AsyncLocalStorage` atau `pino-http` `genReqId`) | Menyertakan ID di semua log satu request | 25 mnt |
| 3 | Health check yang bermakna (cek database, bukan hanya "ok") | Menulis `/health` yang gagal jika database mati | 10 mnt |
| 4 | Apa yang tidak boleh masuk log (password, token, data pribadi) | Menyaring field sensitif dari log | 10 mnt |

📖 **Rujukan:** dokumentasi `pino` (*Redaction*), dokumentasi Node (*AsyncLocalStorage*)
🚫 **Lewati dulu:** OpenTelemetry, Prometheus/Grafana, tracing terdistribusi

**🚦 Gate**

- [ ] Setiap request punya ID di log
- [ ] Satu request bisa ditelusuri dari awal sampai akhir
- [ ] Health check memeriksa koneksi database

### W12-Sel · Error Global dan Graceful Shutdown

⏱ 3-4 jam (belajar ±45 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Penanganan sinyal `SIGTERM` dan `SIGINT` yang menutup server dan pool database dengan rapi, ditambah penanganan error global.
- **Kenapa dibangun:** Platform sering me-restart aplikasi saat deploy, dan tanpa ini request yang sedang berjalan bisa terputus.
- **Alur kerja:** tangkap sinyal → hentikan penerimaan request baru → tunggu yang berjalan selesai → tutup pool → keluar.
- **Hasil akhir:** Server yang berhenti dengan rapi.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Sinyal proses: `SIGTERM`, `SIGINT` | Menjelaskan kapan platform mengirim `SIGTERM` | 15 mnt |
| 2 | `server.close()` dan menutup pool database | Menunggu request berjalan selesai sebelum keluar | 20 mnt |
| 3 | `unhandledRejection` dan `uncaughtException` | Mencatat error dan keluar dengan kode non-nol | 10 mnt |

📖 **Rujukan:** dokumentasi Node (*Process events*), dokumentasi `http.Server.close`
🚫 **Lewati dulu:** process manager (PM2), cluster, zero-downtime reload

**🚦 Gate**

- [ ] Server menyelesaikan request berjalan sebelum berhenti
- [ ] Koneksi database ditutup dengan benar
- [ ] Error tak terduga tercatat

### W12-Rab · Backup Database

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Prosedur backup dan restore database production yang sudah kamu coba, dicatat langkah demi langkah.
- **Kenapa dibangun:** Backup yang belum pernah dites belum bisa disebut backup.
- **Alur kerja:** buat dump → pulihkan ke database kosong → periksa datanya → cek fitur backup platform → tulis catatan.
- **Hasil akhir:** Runbook backup di dokumentasi.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | `pg_dump` dan `pg_restore` | Membuat dump dan memulihkannya ke database kosong | 25 mnt |
| 2 | Backup otomatis platform dan restore point | Menemukan pengaturan backup di platform-mu | 15 mnt |
| 3 | Batas koneksi database dan ukuran pool | Menjelaskan kenapa terlalu banyak koneksi bisa menjatuhkan database | 15 mnt |

📖 **Rujukan:** dokumentasi PostgreSQL (*Backup and Restore*), dokumentasi platform
🚫 **Lewati dulu:** WAL archiving, point-in-time recovery detail, replikasi, PgBouncer

**🚦 Gate**

- [ ] Backup pernah dibuat
- [ ] Restore pernah dicoba dan berhasil
- [ ] Langkahnya dicatat di dokumentasi

### W12-Kam · CI/CD

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Pipeline otomatis: push ke `main` menjalankan test, dan jika lulus aplikasi langsung di-deploy.
- **Kenapa dibangun:** Deploy manual rawan salah, dan otomasi adalah kebiasaan kerja profesional.
- **Alur kerja:** tambahkan job deploy dengan `needs` → simpan secret → picu deploy → uji dengan test yang sengaja dibuat gagal.
- **Hasil akhir:** Deploy otomatis yang aman.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | CI vs CD (continuous delivery vs deployment) | Menjelaskan beda keduanya | 10 mnt |
| 2 | Dependensi antar job (`needs`) dan kondisi branch | Membuat deploy hanya jalan setelah test lulus di `main` | 25 mnt |
| 3 | Secret di GitHub Actions | Menyimpan token deploy sebagai secret | 10 mnt |
| 4 | Mekanisme deploy platform (deploy hook atau integrasi Git) | Memicu deploy dari workflow | 15 mnt |

📖 **Rujukan:** dokumentasi GitHub Actions (*Using secrets*, *Using jobs*), dokumentasi platform
🚫 **Lewati dulu:** Terraform, ArgoCD, rollback otomatis, environment approval

**🚦 Gate**

- [ ] Push ke `main` menjalankan test lalu deploy
- [ ] Deploy dibatalkan jika test gagal
- [ ] Secret disimpan di pengaturan CI, bukan di kode

### W12-Jum · Frontend Tipis Taskboard

⏱ 3-4 jam (belajar ±30 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Halaman sederhana yang login ke API, menampilkan board dan task, serta bisa menambah task.
- **Kenapa dibangun:** Orang memahami produk lewat tampilan, dan demo lebih meyakinkan daripada daftar endpoint.
- **Alur kerja:** buat halaman login → simpan token dengan aman → tampilkan daftar board → tampilkan daftar task → buat form tambah → tampilkan error dari API.
- **Hasil akhir:** Demo yang bisa dipakai.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Menyimpan token di sisi klien (memori vs cookie `httpOnly`) | Menjelaskan risiko `localStorage` untuk token | 15 mnt |
| 2 | `fetch` dengan header `Authorization` dan `credentials` | Memanggil endpoint terproteksi dari halaman | 15 mnt |

📖 **Rujukan:** MDN *Fetch: credentials*, OWASP *HTML5 Security Cheat Sheet* (bagian storage)
🚫 **Lewati dulu:** framework frontend, state management, drag-and-drop, desain pixel-perfect

**🚦 Gate**

- [ ] Login, daftar board, dan daftar task tampil
- [ ] Task bisa ditambah dari UI
- [ ] Error dari API ditampilkan dengan jelas

### W12-Sab-Min · taskboard-api Siap Produksi `[PORTOFOLIO]`

⏱ ±12 jam (belajar ±1 jam · bangun ±11 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Dokumentasi final `taskboard-api`: diagram arsitektur, ADR tentang keputusan teknis, dan penambahan ke Portfolio Hub.
- **Kenapa dibangun:** Alasan di balik keputusan teknis yang membedakan portofolio dari sekadar kumpulan kode.
- **Alur kerja:** gambar diagram → tulis 3 ADR → rapikan README → deploy final → tambahkan ke Portfolio Hub.
- **Hasil akhir:** `taskboard-api` yang siap ditunjukkan ke perekrut.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Menulis *Architecture Decision Record* (ADR) singkat | Menulis 3 ADR: keputusan, alasan, alternatif yang ditolak | 30 mnt |
| 2 | Diagram arsitektur (Mermaid) | Menggambar komponen dan alur request | 20 mnt |

📖 **Rujukan:** adr.github.io (*Introduction*), dokumentasi Mermaid
🚫 **Lewati dulu:** model C4 lengkap, dokumen desain panjang, situs dokumentasi terpisah

**🚦 Gate**

- [ ] README berisi diagram arsitektur dan alasan keputusan teknis
- [ ] CI/CD, test, dan monitoring dasar aktif
- [ ] Project masuk ke Portfolio Hub

> [!NOTE]
> **Hasil akhir Bulan 3:** backend dengan auth, otorisasi, test, dan CI/CD.

---

## Bulan 4: Project Besar dengan Kompleksitas Data

**Tujuan:** satu project besar yang menyentuh masalah backend nyata: transaksi, konsistensi data, dan performa.

> [!NOTE]
> Mulai bulan ini lembar kerja berskala **mingguan** (±30 jam). Di awal minggu, pecah sendiri menjadi target harian dan tulis di bagian atas lembar. Waktu belajar per minggu dibatasi ±8 jam; sisanya untuk membangun.

### Project: bookly, backend sistem reservasi `[PORTOFOLIO]`

Pilih bisnis jasa yang kamu kenal (barbershop, studio foto, lapangan olahraga) supaya kebutuhannya nyata dan bisa kamu tanyai.

### W13 · Desain dan Fondasi

⏱ ±30 jam (belajar ±7 jam · bangun ±23 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Fondasi `bookly`: hasil wawancara kebutuhan dengan calon pengguna nyata, model data jadwal dan booking, ERD final, migrasi awal, dan dokumen desain 1 halaman.
- **Kenapa dibangun:** Reservasi lebih rumit dari kelihatannya (waktu, zona waktu, tumpang tindih jadwal), dan desain yang salah di awal mahal diperbaiki.
- **Alur kerja:** wawancara pemilik bisnis → daftar kebutuhan → model jadwal → ERD → migrasi → dokumen desain.
- **Hasil akhir:** Desain dan skema yang siap dibangun.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Mewawancarai satu calon pengguna (pemilik bisnis) dan menulis 10 kebutuhan | Punya daftar kebutuhan bernomor dengan prioritas | 90 mnt |
| 2 | Memodelkan jadwal: jam buka, durasi layanan, istirahat, hari libur | Menggambar model data untuk `availability` | 90 mnt |
| 3 | `timestamptz`, zona waktu, dan penyimpanan UTC | Menjelaskan kenapa waktu disimpan UTC dan ditampilkan lokal | 45 mnt |
| 4 | Desain skema relasional untuk booking | Menyelesaikan ERD dengan relasi dan constraint | 90 mnt |
| 5 | Menulis dokumen desain 1 halaman | Menjelaskan masalah, keputusan, dan alternatif | 45 mnt |

📖 **Rujukan:** dokumentasi PostgreSQL (*Date/Time Types*), artikel *Storing time zones*
🚫 **Lewati dulu:** kalender berulang (RRULE), multi-cabang, sistem pembayaran, multi-bahasa

**🚦 Gate**

- [ ] ERD final untuk `businesses`, `services`, `availability`, `bookings`, `users`
- [ ] Migrasi awal berjalan
- [ ] Dokumen desain 1 halaman selesai

### W14 · Logika Inti dan Konkurensi

⏱ ±30 jam (belajar ±8 jam · bangun ±22 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Pencarian slot kosong dan pemesanan slot, dengan jaminan bahwa database mencegah double booking walau banyak request datang bersamaan.
- **Kenapa dibangun:** Ini inti `bookly` sekaligus masalah konkurensi nyata yang sering ditanyakan saat wawancara.
- **Alur kerja:** reproduksi double booking → exclusion constraint → penguncian baris → endpoint → test konkurensi 20 request.
- **Hasil akhir:** Endpoint yang aman dari race condition dan dibuktikan oleh test.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Race condition: skenario dua request memesan slot yang sama | Mereproduksi double booking dengan skrip sederhana | 60 mnt |
| 2 | Tipe `tstzrange` dan exclusion constraint (`EXCLUDE USING gist`) | Membuat constraint yang menolak rentang waktu bertumpuk | 90 mnt |
| 3 | Row locking: `SELECT ... FOR UPDATE` | Menjelaskan kapan lock baris cukup dan kapan tidak | 60 mnt |
| 4 | Menghitung slot kosong dari jadwal dan booking yang ada | Menulis query atau fungsi yang menghasilkan daftar slot | 90 mnt |
| 5 | Menulis test konkurensi (`Promise.all` untuk banyak request) | Menjalankan 20 request bersamaan dan hanya satu yang berhasil | 60 mnt |

📖 **Rujukan:** dokumentasi PostgreSQL (*Range Types*, *Explicit Locking*)
🚫 **Lewati dulu:** advisory lock, distributed lock, sagas, isolasi `SERIALIZABLE` mendalam

**🚦 Gate**

- [ ] Endpoint cari slot kosong dan pesan slot berjalan
- [ ] Test konkurensi membuktikan dua request bersamaan tidak bisa memesan slot sama
- [ ] Kenapa database, bukan kode aplikasi, penjaga terakhir bisa dijelaskan

### W15 · Fitur Pendukung

⏱ ±30 jam (belajar ±7 jam · bangun ±23 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Alur lengkap booking: email konfirmasi, upload gambar layanan, pembatalan beserta aturan refund, dan pengingat otomatis.
- **Kenapa dibangun:** Ini melengkapi `bookly` menjadi produk dan melatih job terjadwal, penanganan file, dan mesin status.
- **Alur kerja:** gambar diagram status → email konfirmasi → pembatalan dan refund → upload → pengingat terjadwal → test seluruh alur.
- **Hasil akhir:** Alur dari pesan sampai batal yang berjalan dari ujung ke ujung.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Upload file dengan `multer`: batas ukuran, validasi tipe MIME | Menerima gambar dengan batas 2 MB dan hanya tipe gambar | 60 mnt |
| 2 | Menyimpan file: disk lokal vs object storage (S3-compatible) | Memilih satu dan menjelaskan alasannya | 60 mnt |
| 3 | Email transaksional (`nodemailer`, template sederhana) | Mengirim email konfirmasi ke Mailpit | 60 mnt |
| 4 | Job terjadwal (`node-cron` atau tabel job + polling) | Menjalankan pengingat 24 jam sebelum booking | 60 mnt |
| 5 | Mesin status booking (`pending`, `confirmed`, `cancelled`, `completed`) | Menggambar diagram status dan transisi yang diizinkan | 45 mnt |
| 6 | Aturan pembatalan dan refund (tulis sebagai aturan bisnis eksplisit) | Menuliskan 3 aturan dan mengujinya | 30 mnt |

📖 **Rujukan:** dokumentasi `multer`, dokumentasi `nodemailer`, dokumentasi `node-cron`
🚫 **Lewati dulu:** integrasi pembayaran, SMS/WhatsApp, template email HTML rumit, pemrosesan gambar lanjut

**🚦 Gate**

- [ ] Konfirmasi booking terkirim lewat email
- [ ] Pembatalan dan aturan refund berjalan
- [ ] Pengingat otomatis berjalan
- [ ] Seluruh alur teruji

### W16 · Performa dan Penyelesaian

⏱ ±30 jam (belajar ±7 jam · bangun ±23 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Optimasi performa `bookly` dan laporan pendapatan untuk pemilik bisnis, dengan catatan angka sebelum dan sesudah, lalu deploy final.
- **Kenapa dibangun:** Performa dan pelaporan yang membedakan project mainan dari produk.
- **Alur kerja:** isi data besar → temukan query lambat → perbaiki N+1 dan index → ukur ulang → buat laporan → deploy → tulis README.
- **Hasil akhir:** `bookly` online dengan bukti performa.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Menemukan query lambat (`pg_stat_statements` atau log durasi) | Menemukan 3 query paling lambat | 60 mnt |
| 2 | Membaca `EXPLAIN ANALYZE` untuk query dengan `JOIN` | Menyebut node paling mahal dan alasannya | 75 mnt |
| 3 | Masalah N+1 dan cara mengatasinya (join atau batch `IN`) | Menemukan dan memperbaiki satu N+1 di kodemu | 60 mnt |
| 4 | Index komposit dan *covering index* | Menambah index yang terbukti mempercepat query laporan | 60 mnt |
| 5 | Query laporan: agregasi per periode | Menulis laporan pendapatan bulanan | 45 mnt |
| 6 | Mengukur dengan benar (data cukup besar, ulangi beberapa kali) | Mencatat angka sebelum dan sesudah dengan data 100 ribu+ baris | 30 mnt |

📖 **Rujukan:** dokumentasi PostgreSQL (*Performance Tips*), use-the-index-luke.com
🚫 **Lewati dulu:** materialized view, partisi tabel, replika baca, tuning memori database

**🚦 Gate**

- [ ] Optimasi query utama dengan catatan sebelum dan sesudah (angka)
- [ ] Laporan pendapatan untuk pemilik bisnis berjalan
- [ ] Project di-deploy dengan README lengkap dan masuk ke Portfolio Hub

> [!NOTE]
> **Hasil akhir Bulan 4:** project besar yang menunjukkan kemampuan menangani data kompleks.

---

## Bulan 5: Topik Lanjutan Backend

**Tujuan:** pengetahuan yang membedakan backend developer junior yang kuat dari yang biasa saja. Waktu belajar per minggu dibatasi ±8 jam.

### Project: pulse, notifikasi dan chat real-time `[PORTOFOLIO]`

### W17 · WebSocket

⏱ ±30 jam (belajar ±8 jam · bangun ±22 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Fitur real-time di `taskboard-api`: perubahan task dan komentar baru langsung muncul di browser anggota board lain lewat WebSocket.
- **Kenapa dibangun:** Fitur real-time sering diminta, dan ini melatih koneksi persisten serta autentikasinya.
- **Alur kerja:** pilih teknologi → buat server WebSocket → autentikasi saat handshake → room per board → kirim event dari service → uji dengan dua klien.
- **Hasil akhir:** Dua browser yang tersinkron.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | HTTP polling vs long polling vs SSE vs WebSocket | Memilih satu untuk 3 skenario dan menjelaskan alasannya | 60 mnt |
| 2 | Siklus koneksi WebSocket (handshake, frame, ping/pong, close) | Menggambar siklus dari upgrade sampai tutup | 45 mnt |
| 3 | `ws` atau Socket.IO: koneksi, event, broadcast | Mengirim pesan dari server ke semua klien | 90 mnt |
| 4 | Room/channel (kirim hanya ke anggota board tertentu) | Mengirim notifikasi hanya ke anggota board terkait | 60 mnt |
| 5 | Autentikasi koneksi (token saat handshake) | Menolak koneksi tanpa token valid | 60 mnt |
| 6 | Reconnect dan pesan yang terlewat | Menjelaskan strategi saat klien putus sementara | 45 mnt |

📖 **Rujukan:** MDN *WebSockets API*, dokumentasi Socket.IO atau `ws`
🚫 **Lewati dulu:** skalabilitas multi-server (adapter Redis), WebRTC, protokol biner kustom

**🚦 Gate**

- [ ] Dua browser terbuka saling melihat perubahan tanpa reload
- [ ] Koneksi tanpa token valid ditolak
- [ ] Kapan memilih SSE daripada WebSocket bisa dijelaskan

### W18 · Background Job dan Antrian

⏱ ±30 jam (belajar ±8 jam · bangun ±22 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Antrian job (BullMQ dan Redis) untuk email dan notifikasi, dengan worker terpisah, retry otomatis, dan dashboard pemantau.
- **Kenapa dibangun:** Pekerjaan lambat tidak boleh menahan request, dan idempotency penting agar job yang diulang tidak membuat efek ganda.
- **Alur kerja:** pasang Redis → buat queue dan worker → pindahkan pengiriman email → atur retry dan backoff → pastikan idempotent → pasang dashboard.
- **Hasil akhir:** Pekerjaan latar belakang yang tangguh.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Redis dasar: string, hash, list, TTL, `redis-cli` | Menyimpan, membaca, dan mengatur kedaluwarsa kunci | 60 mnt |
| 2 | Kenapa antrian: memisahkan pekerjaan lambat dari request | Menjelaskan manfaatnya dengan contoh kirim email | 30 mnt |
| 3 | BullMQ: queue, worker, job, opsi `attempts` dan `backoff` | Menjalankan worker terpisah yang memproses job | 90 mnt |
| 4 | Retry dan idempotency | Memastikan job yang diulang tidak mengirim email ganda | 75 mnt |
| 5 | Dead letter dan job gagal | Menemukan dan memutar ulang job yang gagal | 45 mnt |
| 6 | Dashboard antrian (Bull Board) | Memantau antrian dari browser | 30 mnt |

📖 **Rujukan:** dokumentasi Redis (*Data types tutorial*), dokumentasi BullMQ (*Guide*)
🚫 **Lewati dulu:** Kafka, RabbitMQ, event streaming, Redis Cluster, Lua script

**🚦 Gate**

- [ ] Job gagal dicoba ulang otomatis
- [ ] Job tidak diproses dua kali dengan efek ganda
- [ ] Ada dashboard sederhana untuk memantau antrian

### Project: snip.link v4, versi tahan beban `[PORTOFOLIO]`

### W19 · Caching dan Uji Beban

⏱ ±30 jam (belajar ±8 jam · bangun ±22 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** `snip.link` v4 dengan cache Redis pada redirect, rate limit di Redis, dan laporan uji beban sebelum dan sesudah.
- **Kenapa dibangun:** Redirect didominasi operasi baca, jadi cache sangat tepat dan hasilnya bisa diukur.
- **Alur kerja:** ukur baseline dengan k6 → terapkan cache-aside → atur invalidasi → ukur lagi → tulis laporan.
- **Hasil akhir:** Angka RPS dan latensi sebelum dan sesudah, di README.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Pola cache-aside, TTL, dan *cache invalidation* | Menggambar alur baca dan tulis dengan cache | 60 mnt |
| 2 | Cache di Redis: `GET`/`SET` dengan TTL dari Node | Menyimpan hasil lookup link dengan TTL | 60 mnt |
| 3 | Cache stampede (konsep) dan mitigasinya | Menjelaskan masalah dan satu solusi | 45 mnt |
| 4 | Load testing dengan k6 atau autocannon | Menjalankan skenario 50 pengguna bersamaan | 75 mnt |
| 5 | Membaca hasil: RPS, latensi p50/p95/p99, error rate | Menjelaskan kenapa p95 lebih penting dari rata-rata | 45 mnt |
| 6 | Rate limiting terdistribusi dengan Redis | Memindahkan rate limit dari memori ke Redis | 45 mnt |

📖 **Rujukan:** dokumentasi Redis (*Caching patterns*), dokumentasi k6 (*Running k6*)
🚫 **Lewati dulu:** CDN, cache multi-lapis, Memcached, benchmark perbandingan banyak tool

**🚦 Gate**

- [ ] Redirect memakai cache
- [ ] Uji beban sebelum dan sesudah dengan angka (request per detik, latensi)
- [ ] Laporan hasil masuk ke README

### W20 · Desain Sistem

⏱ ±30 jam (belajar ±10 jam · bangun ±20 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Dokumen desain sistem `snip.link` untuk skala 10 juta link: estimasi kapasitas, arsitektur multi-instance, replikasi, dan keputusan beserta alternatifnya.
- **Kenapa dibangun:** Ini melatih pola pikir sistem dan kemampuan menjelaskan keputusan teknis.
- **Alur kerja:** estimasi kapasitas → rancang arsitektur → gambar diagram → tulis trade-off → latihan menjelaskan 10 menit.
- **Hasil akhir:** Dokumen desain dan penjelasan lisan yang runtut.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Estimasi kapasitas kasar (penyimpanan, RPS, bandwidth) | Menghitung kebutuhan untuk 10 juta link dan 100 redirect/detik | 75 mnt |
| 2 | Service stateless dan horizontal scaling | Menjelaskan kenapa state tidak boleh di memori server | 60 mnt |
| 3 | Load balancer (konsep) | Menggambar posisinya dalam arsitektur | 30 mnt |
| 4 | Replikasi database (primary dan replica) | Menjelaskan trade-off membaca dari replica | 60 mnt |
| 5 | Teorema CAP dan konsistensi (garis besar) | Menjelaskan satu keputusan konsistensi vs ketersediaan di sistemmu | 60 mnt |
| 6 | Mengomunikasikan desain (diagram, alur, trade-off) | Menyiapkan penjelasan 10 menit | 75 mnt |

📖 **Rujukan:** bab pengantar buku *System Design Interview* atau artikel setara tentang desain URL shortener
🚫 **Lewati dulu:** sharding mendalam, consensus (Raft/Paxos), microservices, service mesh

**🚦 Gate**

- [ ] Dokumen desain lengkap dengan diagram
- [ ] Setiap keputusan punya alasan dan alternatif yang ditolak
- [ ] Desain dijelaskan dalam 10 menit tanpa catatan

> [!NOTE]
> **Hasil akhir Bulan 5:** pengalaman real-time, antrian, caching, dan pola pikir sistem.

---

## Bulan 6: Capstone dan Siap Kerja

**Tujuan:** satu project pamungkas sebagai andalan portofolio, lalu merapikan semuanya untuk melamar kerja.

### Capstone: pilih satu masalah nyata yang kamu temui sendiri `[PORTOFOLIO]`

**Syarat:** ada pengguna nyata (minimal 3 orang), memakai auth, PostgreSQL, test, CI/CD, dan setidaknya satu fitur lanjutan dari Bulan 5.

**Contoh ide:**

- Manajemen klien dan invoice untuk freelancer
- Sistem inventaris dan kasir untuk toko kecil
- Platform kuis atau tryout dengan penilaian otomatis
- Pelacak kebiasaan dan keuangan pribadi dengan laporan

### W21 · Perencanaan dan Fondasi

⏱ ±30 jam (belajar ±6 jam · bangun ±24 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Fondasi capstone: dokumen kebutuhan dengan user story, penentuan MVP, ERD, daftar endpoint, repo dengan CI, dan fitur terpenting pertama.
- **Kenapa dibangun:** Perencanaan yang baik membedakan project yang selesai dari yang berantakan.
- **Alur kerja:** pilih masalah nyata → tulis user story → tentukan MVP → rancang ERD → siapkan kerangka → bangun fitur pertama.
- **Hasil akhir:** Kerangka project dengan satu fitur yang sudah berjalan.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Menulis user story dan kriteria penerimaan | Menulis 8-10 user story dengan kriteria uji | 90 mnt |
| 2 | Menentukan MVP (apa yang harus ada di versi pertama) | Memangkas daftar fitur sampai satu minggu kerja | 60 mnt |
| 3 | Merancang skema dan endpoint dari user story | Menyelesaikan ERD dan daftar endpoint | 120 mnt |
| 4 | Template project (struktur, lint, test, CI) | Memakai kembali kerangka dari `taskboard-api` | 60 mnt |

📖 **Rujukan:** catatan dan template dari proyek sebelumnya
🚫 **Lewati dulu:** estimasi story point, framework Scrum, dokumentasi bisnis panjang

**🚦 Gate**

- [ ] Dokumen kebutuhan, ERD, dan desain endpoint selesai
- [ ] Fitur terpenting versi pertama berjalan
- [ ] Repo, CI, dan migrasi sudah siap

### W22 · Fitur Inti

⏱ ±30 jam (belajar ±5 jam · bangun ±25 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Seluruh alur utama capstone, dicoba oleh satu pengguna nyata tanpa dibantu, dengan umpan balik yang dicatat.
- **Kenapa dibangun:** Umpan balik nyata jauh lebih berharga daripada tebakanmu sendiri.
- **Alur kerja:** bangun fitur inti → uji sendiri → minta satu orang mencoba → amati tanpa membantu → catat.
- **Hasil akhir:** Alur utama yang berjalan dan daftar umpan balik berprioritas.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Hanya hal yang dibutuhkan fitur inti project-mu (catat apa yang kamu pelajari) | Maksimal 3 topik baru, tiap topik dibatasi 60 mnt | 3 jam |
| 2 | Cara mengamati orang memakai produkmu (tanpa membantu) | Mencatat 5 hal yang membingungkan pengguna | 60 mnt |
| 3 | Mencatat umpan balik secara terstruktur | Punya daftar umpan balik berprioritas | 30 mnt |

📖 **Rujukan:** dokumentasi dari teknologi yang kamu pilih untuk fitur inti
🚫 **Lewati dulu:** fitur "bagus kalau ada", refactor besar, optimasi dini

**🚦 Gate**

- [ ] Semua alur utama berjalan dan teruji
- [ ] Satu orang nyata sudah mencobanya
- [ ] Umpan balik pertama dicatat

### W23 · Penyempurnaan dan Peluncuran

⏱ ±30 jam (belajar ±4 jam · bangun ±26 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Peluncuran capstone: tindak lanjut umpan balik, monitoring, pelacakan error, URL yang stabil, dan dokumentasi lengkap.
- **Kenapa dibangun:** Produk dengan pengguna nyata adalah bukti terkuat bagi perekrut.
- **Alur kerja:** perbaiki berdasarkan umpan balik → pasang monitoring → jalankan checklist peluncuran → deploy → minta 3 orang memakainya → lengkapi dokumentasi.
- **Hasil akhir:** Produk yang online dan sudah dipakai orang.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Monitoring dasar: uptime check, alert sederhana | Mendapat notifikasi saat `/health` gagal | 60 mnt |
| 2 | Pelacakan error (Sentry atau log terstruktur) | Melihat satu error production beserta konteksnya | 60 mnt |
| 3 | Checklist peluncuran (domain/URL, HTTPS, backup, secret, README) | Mencentang 10 item checklist | 45 mnt |
| 4 | Menulis catatan rilis dan menyampaikan ke pengguna | Menulis pengumuman peluncuran singkat | 30 mnt |

📖 **Rujukan:** dokumentasi layanan uptime gratis (misalnya UptimeRobot), dokumentasi Sentry (*Node*)
🚫 **Lewati dulu:** analitik produk, A/B testing, SEO, monetisasi

**🚦 Gate**

- [ ] Umpan balik pengguna ditindaklanjuti
- [ ] Di-deploy dengan URL stabil
- [ ] Minimal 3 orang pernah memakainya
- [ ] README dan dokumentasi arsitektur lengkap

### Minggu 24: Persiapan Karier

### W24-Sen · Rapikan Semua Repository

⏱ 3-4 jam (belajar ±30 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Seluruh repository portofolio dirapikan sehingga setiap README bisa dipahami orang asing.
- **Kenapa dibangun:** Perekrut biasanya menilai dalam hitungan menit, dan README adalah halaman pertama yang mereka lihat.
- **Alur kerja:** audit tiap README → tambahkan bagian yang kurang → periksa secret di riwayat Git → bersihkan file sampah.
- **Hasil akhir:** Repository yang konsisten dan bersih.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Struktur README yang baik (apa, kenapa, demo, cara jalan, stack, lisensi) | Menulis README dengan 6 bagian itu | 20 mnt |
| 2 | Memeriksa riwayat Git untuk secret yang bocor | Memastikan tidak ada kunci atau password di riwayat | 10 mnt |

📖 **Rujukan:** README dari proyek open source populer sebagai contoh
🚫 **Lewati dulu:** badge berlebihan, situs dokumentasi, mengganti nama repo massal

**🚦 Gate**

- [ ] Setiap project punya README yang bisa dipahami dalam 2 menit
- [ ] Setiap README punya cara menjalankan dan contoh penggunaan
- [ ] Tidak ada secret atau file sampah di repo

### W24-Sel · Perbarui Portfolio Hub

⏱ 3-4 jam (belajar ±30 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Portfolio Hub versi final: semua project dengan deskripsi singkat (masalah, solusi, hasil terukur), stack, tautan demo, dan tautan kode.
- **Kenapa dibangun:** Portfolio Hub adalah pintu masuk utama yang akan kamu berikan ke perekrut.
- **Alur kerja:** tulis 3 kalimat per project → perbarui data JSON → periksa tampilan di ponsel → tambahkan tautan kontak.
- **Hasil akhir:** Situs portofolio final.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Menceritakan project: masalah, solusi, hasil terukur | Menulis 3 kalimat per project | 30 mnt |

📖 **Rujukan:** portofolio developer yang kamu kagumi (lihat strukturnya saja)
🚫 **Lewati dulu:** mendesain ulang situs, framework baru, blog

**🚦 Gate**

- [ ] Setiap project punya deskripsi, tech stack, tautan demo, dan tautan kode
- [ ] Situs tampil baik di ponsel
- [ ] Ada tautan GitHub, LinkedIn, dan kontak

### W24-Rab · CV dan Profil

⏱ 3-4 jam (belajar ±45 menit · bangun ±3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** CV satu halaman dan profil GitHub serta LinkedIn yang diperbarui.
- **Kenapa dibangun:** CV yang berisi hasil terukur lebih meyakinkan daripada daftar teknologi.
- **Alur kerja:** tulis pencapaian dengan pola aksi, hasil, angka → pilih satu template → rapikan → perbarui profil online.
- **Hasil akhir:** CV satu halaman dan profil yang konsisten.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Menulis pencapaian terukur (aksi + hasil + angka) | Menulis 3 poin per project dengan angka | 30 mnt |
| 2 | Format CV satu halaman yang mudah dibaca ATS | Memakai satu template sederhana | 15 mnt |

📖 **Rujukan:** contoh CV developer junior (pilih satu, jangan bandingkan banyak)
🚫 **Lewati dulu:** CV multi-versi, desain grafis, surat rekomendasi

**🚦 Gate**

- [ ] CV satu halaman selesai
- [ ] Setiap project di CV punya hasil terukur
- [ ] Profil GitHub dan LinkedIn diperbarui

### W24-Kam · Latihan Wawancara Teknis

⏱ 3-4 jam (belajar ±1,5 jam · bangun ±2 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Sesi latihan wawancara teknis: 30 pertanyaan (JavaScript, HTTP dan REST, SQL dan desain API) dijawab dengan lantang.
- **Kenapa dibangun:** Menjelaskan secara lisan berbeda dengan paham di kepala, dan hanya bisa dilatih dengan berbicara.
- **Alur kerja:** kumpulkan pertanyaan → jawab lantang tanpa catatan → tandai jawaban yang goyah → perbaiki → ulangi.
- **Hasil akhir:** Daftar jawaban yang sudah lancar dan penjelasan 3 menit untuk tiap project.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Pertanyaan JavaScript (closure, event loop, `this`, Promise) | Menjawab 10 pertanyaan tanpa catatan | 30 mnt |
| 2 | Pertanyaan HTTP dan REST (status code, idempotency, CORS) | Menjawab 10 pertanyaan tanpa catatan | 30 mnt |
| 3 | Pertanyaan SQL dan desain API (join, index, transaksi, pagination) | Menjawab 10 pertanyaan tanpa catatan | 30 mnt |

📖 **Rujukan:** catatan refleksimu dari setiap project, daftar pertanyaan wawancara backend junior
🚫 **Lewati dulu:** pertanyaan algoritma tingkat lanjut, desain sistem skala besar, bahasa lain

**🚦 Gate**

- [ ] 30 pertanyaan dijawab dengan lantang tanpa catatan
- [ ] Jawaban yang goyah dicatat dan diperbaiki
- [ ] Setiap project bisa dijelaskan dalam 3 menit

### W24-Jum · Latihan Soal Logika Dasar

⏱ 3-4 jam (belajar ±1 jam · bangun ±2,5 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Sepuluh soal logika dasar (array, string, hash map) di satu platform latihan.
- **Kenapa dibangun:** Sebagian wawancara memuat soal dasar, dan sepuluh soal cukup untuk terbiasa dengan polanya.
- **Alur kerja:** pelajari pola hash map dan two pointers → kerjakan soal Easy → jelaskan kompleksitas → ulangi soal yang gagal.
- **Hasil akhir:** Sepuluh solusi dengan penjelasan kompleksitas.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Pola hash map (hitung frekuensi, cari pasangan) | Menyelesaikan satu soal dengan pola itu | 20 mnt |
| 2 | Pola two pointers dan sliding window | Menyelesaikan satu soal dengan pola itu | 25 mnt |
| 3 | Notasi Big-O untuk waktu dan memori | Menyebut kompleksitas solusimu | 15 mnt |

📖 **Rujukan:** daftar soal *Easy* di platform latihan pilihanmu (satu platform saja)
🚫 **Lewati dulu:** dynamic programming, graf, tree lanjut, soal *Hard*

**🚦 Gate**

- [ ] 10 soal dasar selesai
- [ ] Kompleksitas tiap solusi bisa dijelaskan
- [ ] Soal yang gagal dikerjakan ulang

### W24-Sab-Min · Mulai Melamar `[PORTOFOLIO]`

⏱ ±12 jam (belajar ±1 jam · bangun ±11 jam) · 🏷 Mingguan

**🔎 Overview**

- **Yang dibangun:** Pengiriman minimal 10 lamaran kerja, atau satu kontribusi pertama ke proyek open source.
- **Kenapa dibangun:** Semua yang dibangun sebelumnya baru bernilai jika dilihat orang. Menunggu merasa siap 100% tidak akan pernah selesai.
- **Alur kerja:** tulis surat lamaran dasar → sesuaikan per lowongan → kirim → catat hasilnya; atau cari issue pemula → kerjakan → ajukan pull request.
- **Hasil akhir:** Lamaran terkirim atau satu pull request.

**📚 Yang harus dipelajari**

| # | Topik | Cukup sampai kamu bisa… | Batas |
|---|-------|-------------------------|-------|
| 1 | Menyesuaikan surat lamaran singkat per lowongan | Menulis 3 paragraf: minat, bukti, ajakan | 30 mnt |
| 2 | Mencari issue pemula (`good first issue`) di open source | Menemukan 3 issue yang mungkin kamu kerjakan | 30 mnt |

📖 **Rujukan:** GitHub (*good first issue* label), lowongan backend junior di portal kerja pilihanmu
🚫 **Lewati dulu:** menunggu "siap 100%", mengubah CV tanpa henti, membandingkan puluhan perusahaan

**🚦 Gate**

- [ ] Minimal 10 lamaran terkirim, atau
- [ ] Satu kontribusi pertama ke proyek open source selesai

---

## Portofolio Akhir

| # | Project | Menunjukkan |
|---|---------|-------------|
| 1 | **Portfolio Hub** | DOM dan CSS dasar, deploy statis |
| 2 | **devlog** | CLI TypeScript di npm |
| 3 | **snip.link** | REST API, PostgreSQL, Docker, deploy, caching, laporan performa |
| 4 | **taskboard-api** | Auth, RBAC, test, CI/CD |
| 5 | **bookly** | Transaksi, konkurensi, logika bisnis kompleks |
| 6 | **pulse** | WebSocket dan background job |
| 7 | **Capstone** | Produk nyata dengan pengguna nyata |

---

<sub>Aturan emas: Gate lolos **dan** kamu bisa menjelaskan kenapa kodenya jalan. Kalau salah satu belum, project belum selesai.</sub>
