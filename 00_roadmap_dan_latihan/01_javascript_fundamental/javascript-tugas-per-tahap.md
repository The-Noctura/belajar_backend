# Tugas & Proyek JavaScript — Per Tahap

Pendamping **javascript-pareto-roadmap-v2.md**. Setiap tahap punya **2 tugas**. File ini **tidak berisi jawaban**; semua jawaban diverifikasi oleh AI.

## Cara Pakai

1. Kerjakan tugas **tanpa melihat solusi dan tanpa bantuan AI**.
2. Kirim jawabanmu ke AI dengan format:
   `Tahap X.X — Tugas N` + kode / jawabanmu + (opsional) bagian yang kamu ragukan.
3. AI akan memeriksa benar/salah, memberi umpan balik, dan memberi tahu apakah gerbang tahap itu sudah lulus.
4. Kalau belum lulus, perbaiki dan kirim ulang. Jangan lanjut tahap berikutnya dulu.
5. Untuk soal prediksi: **tulis prediksimu dan alasannya dulu**, baru jalankan kodenya untuk mengecek.

## Aturan Keselarasan Materi

- Setiap tugas **hanya boleh memakai materi dari tahap itu dan tahap sebelumnya** di roadmap.
- Di bawah judul tiap tahap ada baris **Materi tersedia**: itu daftar tambahan materi baru di tahap tersebut. Hal di luar daftar itu (dan di luar tahap sebelumnya) **belum boleh dipakai**.
- Tidak ada rekursi, library, atau fitur di luar roadmap.

## Cara Menjalankan Kode

- Tahap 1.1 sampai 2.3: HTML kosong dengan `<script>`, atau langsung di console DevTools browser.
- Tahap 2.4 (modul): jalankan lewat server lokal sederhana (misal ekstensi Live Server di VS Code), karena modul tidak jalan jika file dibuka langsung.
- Tahap 2.5 dan seterusnya: HTML + JavaScript di browser.

**Aturan umum:** tulis kode sendiri, beri nama variabel yang jelas, dan setiap jawaban harus bisa kamu jelaskan baris demi baris.

---

# LEVEL 1 — Beginner

## Tahap 1.1 — Nilai dan Variabel

**Materi tersedia:** `let`, `const`, tipe data, `typeof`, operator, `==` vs `===`, truthy/falsy, string dasar (`.length`, `[i]`, `.toLowerCase()`, `.toUpperCase()`, penggabungan string).

### Tugas 1 — Prediksi Ekspresi

Prediksi hasil dan **tipe data** dari tiap ekspresi, lengkap dengan alasan:

1. `"5" + 3`
2. `"5" - 3`
3. `"10" / "2"`
4. `true + 1`
5. `"" == false`
6. `null == undefined`
7. `null === undefined`
8. `typeof null`
9. `0.1 + 0.2 === 0.3`
10. `NaN === NaN`
11. `!!"0"`
12. `!!""`

**Selesai jika:** semua prediksi ditulis sebelum dijalankan, dan alasanmu mencakup type coercion atau aturan truthy/falsy yang relevan.

### Tugas 2 — Kasir Tiket Bioskop (Logika Penerapan)

Hanya variabel dan operator (tanpa function dan tanpa loop):

- Harga tiket Rp 50.000, jumlah tiket 3, diskon member 10%, biaya layanan tetap Rp 2.500 per transaksi.
- Hitung total bayar dan kembalian jika uang yang diberikan Rp 200.000.
- Tentukan mana yang pakai `const` dan mana yang pakai `let`, dan jelaskan alasannya.
- Tampilkan struk berupa satu string gabungan, misalnya nama pembeli, total, dan kembalian.

**Selesai jika:** hasil hitungan benar, tidak ada angka "ajaib" yang ditulis langsung di rumus, dan pilihan `let`/`const` bisa dijelaskan.

---

## Tahap 1.2 — Alur Program

**Materi tersedia (tambahan):** `if / else`, ternary, `for`, `while`, `for...of` (termasuk untuk menelusuri string).

### Tugas 1 — Tiga Soal Percabangan

1. Konversi nilai angka (0–100) ke grade A–E dengan rentang yang kamu tentukan sendiri. Tangani juga input di luar 0–100.
2. Tentukan apakah suatu tahun adalah tahun kabisat.
3. Dari tiga angka, temukan yang terbesar **tanpa** `Math.max`.

Angka dan tahun diambil dari variabel yang kamu ubah-ubah sendiri.

**Selesai jika:** semua soal diuji dengan minimal 5 nilai berbeda per soal, termasuk kasus batas (misal nilai 80 tepat, tahun 1900 dan 2000).

### Tugas 2 — Lima Soal Perulangan

Semua soal memakai **perulangan biasa** (bukan rekursi), tanpa function. Input diambil dari variabel.

1. Jumlahkan semua bilangan ganjil dari 1 sampai 100.
2. Hitung faktorial suatu angka (misal 5 dan 10).
3. Cetak pola segitiga bintang dengan tinggi `n`; tiap baris dibangun dengan menggabungkan string.
4. Hitung jumlah huruf vokal dalam sebuah kalimat (teks di variabel, abaikan beda huruf besar/kecil).
5. Balik sebuah string dengan menyusun string baru lewat perulangan.

**Selesai jika:** kelima soal berjalan benar dan kamu bisa menjelaskan kenapa memilih `for`, `for...of`, atau `while` di tiap soal.

---

## Tahap 1.3 — Function

**Materi tersedia (tambahan):** deklarasi function, parameter (termasuk nilai default), `return`, arrow function.

### Tugas 1 — Sepuluh Function Kecil

Buat 10 function berikut, masing-masing **mengembalikan** nilai (bukan sekadar mencetak):

1. `kuadrat(n)`
2. `apakahGenap(n)`
3. `terbesar(a, b, c)`
4. `luasLingkaran(r)` (pakai 3.14 sebagai pi)
5. `sapa(nama)` dengan nilai default jika nama tidak diberikan
6. `jumlahDari(a, b)` menjumlahkan semua bilangan bulat dari `a` sampai `b`
7. `hurufPertamaBesar(kata)` mengembalikan huruf pertama kata dalam huruf besar
8. `apakahPalindrom(teks)`
9. `rataRata(a, b, c)`
10. `hitungKemunculan(teks, huruf)` menghitung berapa kali satu huruf muncul dalam teks

**Selesai jika:** semua function diuji, dan kamu bisa menjawab: apa hasil memanggil function yang tidak punya `return`, dan kenapa?

### Tugas 2 — Konverter dan Validator

Buat satu set function:

- Konversi suhu Celsius, Fahrenheit, Kelvin (semua arah).
- Satu function validasi yang menolak input yang bukan angka dan mengembalikan pesan yang jelas.
- Tulis ulang minimal dua function di atas dalam bentuk **arrow function** dan pastikan hasilnya identik.

**Selesai jika:** tidak ada logika yang terduplikasi, dan function kecil dipakai ulang oleh function yang lebih besar.

---

## Tahap 1.4 — Array dan Object

**Materi tersedia (tambahan):** array, object, `push`, `pop`, `map`, `filter`, `find`, `includes`, destructuring, spread.

### Tugas 1 — Data Siswa

Buat array berisi minimal 8 object siswa (`nama`, `kelas`, `nilai`, `lulus`). Lalu:

1. Hitung rata-rata nilai dengan perulangan, lalu ambil semua siswa yang nilainya di atas rata-rata (`filter`).
2. Buat array baru berisi hanya nama siswa, huruf besar semua (`map`).
3. Cari satu siswa berdasarkan nama (`find`).
4. Cek apakah ada siswa yang tidak lulus (`find` atau `filter`).
5. Gunakan destructuring saat membaca properti object.

**Selesai jika:** soal 1–4 memakai method array yang disebut (kecuali penghitungan rata-rata), dan data asli tidak berubah.

### Tugas 2 — Inventaris Toko

Buat inventaris berupa array of object (`id`, `nama`, `stok`, `harga`). Buat function untuk:

- Menambah barang baru.
- Menghapus barang berdasarkan `id`.
- Mengubah stok satu barang.
- Menghitung total nilai seluruh stok.

Tiga operasi pertama **tidak boleh mengubah array lama**; kembalikan array baru (pakai spread, `filter`, atau `map`).

**Selesai jika:** array asli terbukti tidak berubah setelah tiap operasi (buktikan lewat `console.log`).

---

## Tahap 1.5 — Debugging

**Materi tersedia (tambahan):** membaca error message, `console.log`, DevTools (breakpoint).

### Tugas 1 — Berburu Bug

Setiap potongan kode di bawah **punya bug**. Temukan penyebabnya, jelaskan, lalu perbaiki.

```js
// Soal A: harusnya mencetak 1 sampai 5
for (let i = 1; i < 5; i++) {
  console.log(i);
}

// Soal B: harusnya menghitung total harga
const harga = [10000, 25000, 5000];
let total = "";
for (const h of harga) {
  total += h;
}
console.log(total);

// Soal C: harusnya mengembalikan nama yang diawali huruf "A"
const nama = ["Ayu", "Budi", "Ani"];
const hasil = nama.filter((n) => {
  n[0] === "A";
});
console.log(hasil);

// Soal D: harusnya menampilkan umur tahun depan
const orang = { nama: "Rani", umur: 20 };
console.log(orang.Umur + 1);

// Soal E: harusnya menampilkan pesan peringatan jika b tidak diberikan atau 0
function bagi(a, b) {
  return a / b;
}
console.log(bagi(10));
```

**Selesai jika:** untuk tiap bug kamu menuliskan: gejala, dugaan, bukti (hasil `console.log` / DevTools), dan perbaikan.

### Tugas 2 — Buku Catatan Debugging

Ambil satu kode buatanmu dari Tahap 1.1–1.4. Minta AI membuat **3 bug tersembunyi** di dalamnya (tanpa diberi tahu letaknya), lalu cari sendiri memakai **breakpoint di DevTools**, bukan menebak.

**Selesai jika:** kamu punya catatan tertulis berisi langkah pencarian tiap bug, dan setidaknya satu bug ditemukan lewat breakpoint.

---

# LEVEL 2 — Intermediate

## Tahap 2.1 — Scope dan Closure

**Materi tersedia (tambahan):** block scope vs function scope, closure.

### Tugas 1 — Prediksi Scope

Prediksi output (dan error, jika ada) beserta alasannya:

```js
// Soal A
let x = 1;
{
  let x = 2;
  console.log(x);
}
console.log(x);

// Soal B
function luar() {
  const pesan = "halo";
  function dalam() {
    return pesan;
  }
  return dalam;
}
console.log(luar()());

// Soal C
{
  const a = 5;
}
console.log(typeof a);

// Soal D
const fungsi = [];
for (let i = 0; i < 3; i++) {
  fungsi.push(() => i);
}
console.log(fungsi.map((f) => f()));
```

**Selesai jika:** semua prediksi ditulis sebelum dijalankan, dan Soal D bisa dijelaskan kenapa hasilnya begitu.

### Tugas 2 — Pabrik Closure

1. Buat `buatCounter()` yang mengembalikan object berisi `tambah()`, `kurang()`, `nilai()`. Nilai counter tidak boleh bisa diubah langsung dari luar.
2. Buat `buatGeneratorId(prefix)` yang menghasilkan ID unik berurutan (misal `INV-1`, `INV-2`), dengan counter terpisah untuk tiap generator. Gabungkan string dengan operator `+`.

**Selesai jika:** dua counter berbeda terbukti tidak saling memengaruhi, dan kamu bisa menjelaskan di mana nilai counter "disimpan".

---

## Tahap 2.2 — Array Lanjut dan Fungsi sebagai Nilai

**Materi tersedia (tambahan):** `reduce`, `sort`, `some`, `every`, callback, higher-order function.

### Tugas 1 — Olah Data dengan `reduce` dan `sort`

Pakai data transaksi (buat minimal 10 object: `kategori`, `jumlah`, `tanggal`). Tulis `tanggal` sebagai teks berformat `YYYY-MM-DD` sehingga bisa dibandingkan langsung.

1. Total jumlah seluruh transaksi (`reduce`).
2. Total per kategori (hasil berupa object).
3. Frekuensi kemunculan tiap kategori.
4. Urutkan berdasarkan tanggal terbaru; jika tanggal sama, urutkan jumlah terbesar.
5. Cek apakah ada transaksi di atas batas tertentu (`some`) dan apakah semua bernilai positif (`every`).

**Selesai jika:** tidak ada loop manual, dan data asli tidak termutasi oleh `sort`.

### Tugas 2 — Tulis Ulang Method Bawaan

Buat sendiri `myMap`, `myFilter`, dan `myReduce` sebagai function yang menerima array dan callback (tanpa memakai method bawaan yang sama di dalamnya).

**Selesai jika:** hasilnya identik dengan versi bawaan pada minimal 5 kasus uji, termasuk array kosong.

---

## Tahap 2.3 — `this` dan Object

**Materi tersedia (tambahan):** aturan `this`, arrow vs function biasa, method pada object, `class` dasar.

### Tugas 1 — Prediksi `this`

Asumsikan kode dijalankan sebagai **script biasa di browser**, tanpa `"use strict"` dan bukan sebagai modul. Prediksi output dan alasannya:

```js
// Soal A
const o1 = {
  n: "A",
  tampil() {
    return this.n;
  },
};
console.log(o1.tampil());

// Soal B
const f = o1.tampil;
console.log(f());

// Soal C
const o2 = { n: "B", tampil: () => this.n };
console.log(o2.tampil());

// Soal D
const o3 = {
  n: "C",
  tampil() {
    return [1, 2].map(() => this.n);
  },
};
console.log(o3.tampil());

// Soal E
const o4 = {
  n: "D",
  tampil() {
    return [1, 2].map(function () {
      return this.n;
    });
  },
};
console.log(o4.tampil());

// Soal F
const o5 = { n: "E" };
function sapa() {
  return this.n;
}
o5.sapa = sapa;
console.log(o5.sapa());

// Soal G
class K {
  constructor() {
    this.n = "F";
  }
  tampil() {
    return this.n;
  }
}
const { tampil } = new K();
console.log(tampil());

// Soal H
const p = {
  n: "G",
  tampil() {
    return this.n;
  },
};
const q = { n: "H", tampil: p.tampil };
console.log(q.tampil());
```

**Selesai jika:** minimal 7 dari 8 benar dan alasan setiap jawaban menyebut aturan `this` yang berlaku.

### Tugas 2 — Class Rekening Bank

Buat `class RekeningBank` dengan: `setor`, `tarik`, `cekSaldo`, riwayat transaksi, dan penolakan penarikan melebihi saldo (kembalikan pesan, belum perlu error). Lalu:

1. Simpan method `cekSaldo` ke sebuah variabel lalu panggil, dan buktikan `this` hilang.
2. Perbaiki dengan **dua cara berbeda**, keduanya memakai materi tahap ini.

**Selesai jika:** kamu bisa menjelaskan kenapa `this` hilang di kasus tersebut dan kenapa tiap cara perbaikannya berhasil.

---

## Tahap 2.4 — Error dan Modul

**Materi tersedia (tambahan):** `try / catch / finally / throw`, ES Modules (`import` / `export`).

### Tugas 1 — Validasi dengan Error

Buat `daftarkanUser(data)` yang memvalidasi `nama`, `umur`, `email`. Aturannya:

- Setiap pelanggaran melempar error dengan pesan jelas.
- Beda jenis pelanggaran dibedakan lewat properti tambahan pada object error (misal `jenis`), tanpa membuat class baru.
- Email dianggap valid jika mengandung `@` dan `.`.
- Pemanggil menangkap error dengan `try / catch` dan menampilkan pesan yang ramah.
- Gunakan `finally` untuk satu hal yang masuk akal.

**Selesai jika:** diuji dengan minimal 6 input (valid dan tidak valid), dan tiap jenis error bisa dibedakan di `catch`.

### Tugas 2 — Pecah Jadi Modul

Ambil program inventaris dari Tahap 1.4 dan pecah menjadi minimal 3 file modul (misal: data, operasi, tampilan/log) dengan `import` / `export`.

**Selesai jika:** tidak ada variabel global yang bocor, tiap modul punya satu tanggung jawab, dan kamu bisa menjelaskan beda `export default` dengan named export.

---

## Tahap 2.5 — DOM dan Event

**Materi tersedia (tambahan):** `querySelector`, mengubah teks/atribut/class, event listener, event delegation.

### Tugas 1 — Tab dan Accordion

Dari halaman HTML kosong, buat dua komponen terpisah:

1. **Tab** (3 tab, hanya satu isi tampil).
2. **Accordion** (3 bagian, bisa buka-tutup).

Tanpa library, tanpa copy-paste.

**Selesai jika:** kedua komponen berfungsi, status aktif dikontrol lewat class, dan tidak ada `onclick` inline di HTML.

### Tugas 2 — To-Do dengan Modal

Buat aplikasi to-do di browser:

- Tambah tugas lewat **modal** (buka, tutup lewat tombol, klik luar, dan tombol Escape).
- Hapus dan tandai selesai memakai **event delegation** (satu listener pada parent).
- Tampilkan jumlah tugas tersisa.

**Selesai jika:** hanya ada satu listener untuk daftar tugas (bukan satu per item), dan item yang baru ditambahkan langsung bisa diklik.

---

## Tahap 2.6 — Asynchronous

**Materi tersedia (tambahan):** callback (termasuk `setTimeout`), Promise, `async/await`, `fetch`, JSON.

### Tugas 1 — Gambar Urutan Eksekusi

Prediksi urutan output dan **gambar alurnya di kertas**:

```js
// Soal A
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");

// Soal B
async function a() {
  console.log("A1");
  await b();
  console.log("A2");
}
async function b() {
  console.log("B");
}
a();
console.log("C");

// Soal C
const p = new Promise((resolve) => {
  console.log("P1");
  resolve("P2");
});
p.then((v) => console.log(v));
console.log("P3");
```

**Selesai jika:** semua urutan benar dan kamu bisa menjelaskan kenapa tiap baris muncul di posisinya.

### Tugas 2 — Aplikasi Data dari API Publik

Buat halaman yang mengambil daftar data dari API publik gratis (misal JSONPlaceholder) dan menampilkannya.

- Tampilkan status **loading**, **sukses**, dan **error** dengan jelas.
- Tangani kasus respons gagal (status bukan 2xx) dan jaringan putus.
- Tambah kolom pencarian yang memfilter data yang sudah diambil.

**Selesai jika:** memakai `async/await` dengan `try/catch`, ketiga status tampil benar, dan kamu bisa mensimulasikan error untuk membuktikannya.

---

# LEVEL 3 — Advanced

## Tahap 3.1 — Event Loop

**Materi tersedia (tambahan):** call stack, task queue, microtask queue, `queueMicrotask`.

### Tugas 1 — Prediksi Snippet Campuran

Prediksi urutan output kelima snippet berikut dan jelaskan:

```js
// Soal A
setTimeout(() => console.log("T1"), 0);
setTimeout(() => console.log("T2"), 0);
Promise.resolve().then(() => console.log("P1"));

// Soal B
Promise.resolve()
  .then(() => {
    console.log("1");
    setTimeout(() => console.log("2"), 0);
  })
  .then(() => console.log("3"));

// Soal C
(async () => {
  console.log("a");
  await null;
  console.log("b");
})();
Promise.resolve().then(() => console.log("c"));
console.log("d");

// Soal D
setTimeout(() => {
  console.log("x");
  Promise.resolve().then(() => console.log("y"));
}, 0);
setTimeout(() => console.log("z"), 0);

// Soal E
console.log("s");
queueMicrotask(() => console.log("m"));
setTimeout(() => console.log("t"), 0);
console.log("e");
```

**Selesai jika:** minimal 4 dari 5 benar dengan penjelasan memakai istilah call stack, microtask queue, dan task queue.

### Tugas 2 — Halaman yang Membeku

1. Buat halaman dengan tombol yang menjalankan perulangan berat (misal jutaan iterasi) dan observasi apa yang terjadi pada UI.
2. Jelaskan kenapa itu terjadi, lalu perbaiki dengan memecah pekerjaan menjadi potongan kecil agar UI tetap responsif.

**Selesai jika:** ada perbandingan sebelum/sesudah yang bisa dibuktikan (misal animasi atau input tetap bisa dipakai saat proses berjalan).

---

## Tahap 3.2 — Prototype dan Class

**Materi tersedia (tambahan):** prototype chain, `extends`, `super`, perbedaan `class` dengan prototype.

### Tugas 1 — Hierarki Class

Buat `Hewan` → `Kucing` dan `Anjing` (pakai `extends` dan `super`), masing-masing dengan method yang di-_override_. Lalu:

- Telusuri rantai prototype salah satu instance dengan `Object.getPrototypeOf` sampai ujung.
- Tulis penjelasan: dari mana method yang dipanggil sebuah instance berasal?

**Selesai jika:** rantai prototype tertulis lengkap dan penjelasanmu tidak sekadar "karena extends".

### Tugas 2 — Versi Prototype Manual

Buat ulang salah satu class di atas **tanpa** sintaks `class`, hanya dengan constructor function dan `.prototype`. Bandingkan keduanya.

**Selesai jika:** perilaku kedua versi identik, dan kamu bisa menyebut minimal dua hal yang membedakan `class` dengan constructor function biasa.

---

## Tahap 3.3 — Async Lanjut

**Materi tersedia (tambahan):** `Promise.all`, `allSettled`, `race`, `AbortController`, race condition.

### Tugas 1 — Fetch yang Tangguh

Buat `fetchTangguh(url, { timeout, retry })`:

- Dibatalkan otomatis jika melewati batas waktu (pakai `AbortController`).
- Mengulang percobaan sesuai jumlah `retry` dengan jeda yang meningkat.
- Hanya mengulang untuk error yang memang layak diulang.

**Selesai jika:** kamu bisa mensimulasikan timeout dan kegagalan jaringan, dan perilaku retry-nya bisa dibuktikan lewat log.

### Tugas 2 — Banyak Request dan Race Condition

1. Ambil 5 URL sekaligus, sebagian sengaja gagal. Tampilkan hasil dengan `Promise.all` dan `Promise.allSettled`, lalu jelaskan kapan memilih yang mana.
2. Buat kolom pencarian yang memanggil API setiap kali mengetik. Pastikan hasil dari request lama **tidak menimpa** hasil request terbaru.

**Selesai jika:** race condition terbukti ada sebelum diperbaiki, dan hilang setelah diperbaiki.

---

## Tahap 3.4 — Pola dan Struktur Kode

**Materi tersedia (tambahan):** pemisahan tanggung jawab, pola module dan observer, immutability, fungsi murni.

### Tugas 1 — Refactor Aplikasi Level 2

Ambil aplikasi dari Tahap 2.6 (Tugas 2) dan rapikan:

- Pisahkan jadi lapisan: pengambilan data, logika, dan tampilan.
- Hilangkan duplikasi dan nama yang ambigu.
- Perilaku aplikasi **tidak boleh berubah**.

**Selesai jika:** kamu bisa menunjukkan sebelum/sesudah dan menjelaskan satu alasan di balik tiap perubahan besar.

### Tugas 2 — Event Emitter dan Store Sederhana

1. Buat `EventEmitter` sendiri dengan `on`, `off`, `emit`.
2. Buat store state kecil yang memakai emitter tersebut: state hanya berubah lewat function murni dan **tanpa mutasi** (immutability), setiap perubahan memicu notifikasi ke pendengar.

**Selesai jika:** `off` terbukti benar-benar menghentikan notifikasi, dan state lama tidak pernah termutasi (buktikan dengan perbandingan referensi).

---

## Tahap 3.5 — Kualitas dan Performa

**Materi tersedia (tambahan):** debounce, throttle (`setTimeout`, `Date.now()`), memory leak di event listener, test manual.

### Tugas 1 — Debounce dan Throttle dari Nol

Buat `debounce(fn, delay)` dan `throttle(fn, interval)` tanpa library. Terapkan pada: kolom pencarian (debounce) dan event scroll/resize (throttle).

**Selesai jika:** kamu bisa membuktikan lewat log berapa kali `fn` benar-benar terpanggil, dan menjelaskan beda perilaku keduanya.

### Tugas 2 — Perburuan Memory Leak dan Test Manual

1. Buat sebuah halaman yang **sengaja** membocorkan memori (misal event listener yang tidak pernah dilepas pada elemen yang dihapus).
2. Buktikan kebocorannya lewat DevTools (tab Memory/Performance), lalu perbaiki dan buktikan hasilnya.
3. Buat fungsi `assert(kondisi, pesan)` sendiri dan pakai untuk menguji minimal 5 function dari tugas-tugas sebelumnya.

**Selesai jika:** ada bukti sebelum/sesudah dari DevTools, dan test manualmu bisa gagal dengan benar saat kode sengaja dirusak.

---

## Catatan Penutup

- Total: **16 tahap × 2 tugas = 32 tugas**.
- Tidak ada target waktu. Tahap dinyatakan lulus hanya setelah AI memverifikasi jawabanmu **dan** kamu bisa menjelaskannya tanpa melihat kode.
- Kalau satu tugas terasa terlalu berat, itu sinyal untuk kembali ke tahap sebelumnya, bukan memaksa lanjut.
