# 📒 Learning Debt

Catatan topik yang **sengaja dilewati**, **belum dipahami**, atau **membuatku buntu** saat mengerjakan roadmap. Tujuannya: tidak ada rasa takut ketinggalan saat melanjutkan project, dan tidak ada yang hilang begitu saja.

> [!NOTE]
> Mencatat ke sini berarti "ditunda dengan sadar", bukan "dilupakan". Topik di sini punya jadwal pelunasan.

## Daftar Isi

- [Aturan Singkat](#aturan-singkat)
- [Jenis dan Prioritas](#jenis-dan-prioritas)
- [Utang Aktif](#utang-aktif)
- [Utang Lunas](#utang-lunas)
- [Ritual Tinjau](#ritual-tinjau)
- [Template Entri](#template-entri)

---

## Aturan Singkat

1. Catat **saat itu juga** (maksimal 1 menit), lalu kembali ke project. Jangan mencari tahu sekarang.
2. Satu kebuntuan boleh dibahas **maksimal 30 menit** saat membangun. Lewat dari itu, catat di sini dan cari jalan memutar.
3. Tulis **pertanyaan yang spesifik**, bukan "belajar X". Contoh: "Kenapa `this` jadi `undefined` di callback?" lebih baik dari "pelajari `this`".
4. Utang **dilunasi setelah Gate project lolos**, bukan di tengah project.
5. Utang yang tidak disentuh 30 hari dan tidak relevan boleh **diarsipkan** (pindah ke Lunas dengan status `Dibuang`), bukan dibiarkan menumpuk.

## Jenis dan Prioritas

**Jenis**

| Ikon | Jenis       | Arti                                                                          |
| ---- | ----------- | ----------------------------------------------------------------------------- |
| 🚫   | Dilewati    | Menarik, tapi ada di daftar "Lewati dulu" atau tidak dibutuhkan Gate hari ini |
| ❓   | Belum paham | Kodenya jalan, tapi aku belum bisa menjelaskan kenapa                         |
| 🧱   | Buntu       | Terhenti lebih dari 30 menit, ditinggalkan dengan solusi sementara            |

**Prioritas**

| Kode | Arti                          | Dilunasi                                 |
| ---- | ----------------------------- | ---------------------------------------- |
| P1   | Menghambat project berikutnya | Sebelum project berikutnya dimulai       |
| P2   | Berguna dalam waktu dekat     | Dalam 1-2 minggu                         |
| P3   | Rasa ingin tahu               | Saat ada waktu luang atau di akhir bulan |

## Utang Aktif

| #   | Tanggal    | Dari lembar | Jenis | Pertanyaan / Topik                                                                              | Prioritas | Jadwal lunas |
| --- | ---------- | ----------- | ----- | ----------------------------------------------------------------------------------------------- | --------- | ------------ |
| 1   | YYYY-MM-DD | W1-Sen      | ❓    | _(contoh, hapus baris ini)_ Kenapa closure bisa mengingat variabel setelah fungsi luar selesai? | P2        | Minggu depan |
| 2   |            |             |       |                                                                                                 |           |              |
| 3   |            |             |       |                                                                                                 |           |              |
| 4   |            |             |       |                                                                                                 |           |              |
| 5   |            |             |       |                                                                                                 |           |              |

> [!TIP]
> Kalau daftar aktif lebih dari **10 entri**, berhenti menambah project baru sampai minimal 3 entri P1 atau P2 lunas.

## Utang Lunas

| #   | Tanggal lunas | Topik                               | Status | Yang kupahami sekarang (1-2 kalimat)                                                |
| --- | ------------- | ----------------------------------- | ------ | ----------------------------------------------------------------------------------- |
| 1   | YYYY-MM-DD    | _(contoh, hapus baris ini)_ Closure | Lunas  | Fungsi dalam menyimpan referensi ke scope tempat ia dibuat, bukan salinan nilainya. |
| 2   |               |                                     |        |                                                                                     |
| 3   |               |                                     |        |                                                                                     |

**Status:** `Lunas` (sudah bisa dijelaskan sendiri) · `Dibuang` (tidak relevan lagi) · `Dipindah` (jadi project atau catatan sendiri)

## Ritual Tinjau

**Mingguan (Minggu sore, ±20 menit)**

- [ ] Baca ulang seluruh Utang Aktif
- [ ] Naikkan atau turunkan prioritas yang berubah
- [ ] Pilih 1-2 entri untuk dilunasi minggu depan, tulis di kolom "Jadwal lunas"
- [ ] Pindahkan yang sudah lunas ke tabel Utang Lunas

**Bulanan (akhir bulan, ±45 menit)**

- [ ] Arsipkan entri yang tidak disentuh 30 hari
- [ ] Hitung: berapa ditambah, berapa lunas bulan ini?
- [ ] Tulis satu pola yang kamu lihat (misalnya "utang terbanyak di topik async")
- [ ] Putuskan: apakah perlu menambah porsi belajar topik itu di bulan depan?

**Catatan pola bulan ini:**

```
Bulan 1:
Bulan 2:
Bulan 3:
Bulan 4:
Bulan 5:
Bulan 6:
```

## Template Entri

Salin ke baris baru di tabel Utang Aktif, atau tulis detail di bawah ini kalau butuh lebih panjang.

```markdown
### #N · Judul singkat

- **Tanggal:** YYYY-MM-DD
- **Dari lembar:** W?-???
- **Jenis:** 🚫 / ❓ / 🧱
- **Pertanyaan spesifik:** ...
- **Konteks:** apa yang sedang kukerjakan saat ini muncul
- **Solusi sementara (jika buntu):** ...
- **Prioritas:** P1 / P2 / P3
- **Rencana pelunasan:** sumber yang akan dibaca, hasil yang diharapkan
- **Bukti lunas:** penjelasan 2 kalimat dengan kata-kata sendiri, atau kode kecil yang membuktikan
```

---

<sub>Utang dianggap lunas hanya jika kamu bisa menjelaskannya tanpa melihat catatan.</sub>
