### W1-Sen · Scope Inspector

⏱ 3-4 jam (belajar ±1 jam · bangun ±2-3 jam) · 🏷 Harian

**🔎 Overview**

- **Yang dibangun:** Lima script JavaScript kecil. Masing-masing sengaja dibuat untuk memperlihatkan satu perilaku: variabel yang terlihat atau tidak terlihat di suatu blok, hoisting, perbedaan `var`/`let`/`const`, dan closure.
- **Kenapa dibangun:** Banyak bug membingungkan di JavaScript berakar di scope dan closure. Memahaminya lewat eksperimen kecil membuatmu bisa membaca kode orang lain dan jadi fondasi untuk semua project berikutnya.
- **Alur kerja:** pelajari 4 konsep → tulis satu script per perilaku → tebak output sebelum menjalankan → jalankan dan bandingkan → catat tebakan yang meleset.
- **Hasil akhir:** Folder berisi 5 script berkomentar yang bisa dijalankan ulang, plus catatan tebakan yang salah.

**📚 Yang harus dipelajari**

| #   | Topik                          | Cukup sampai kamu bisa…                                                                           | Batas  |
| --- | ------------------------------ | ------------------------------------------------------------------------------------------------- | ------ |
| 1   | Scope: global, function, block | Memprediksi variabel mana yang terlihat di blok mana                                              | 15 mnt |
| 2   | `var` vs `let` vs `const`      | Menyebut 3 beda: scope, boleh di-assign ulang atau tidak, perilaku hoisting                       | 15 mnt |
| 3   | Hoisting dan TDZ               | Menjelaskan kenapa `console.log(x)` sebelum `let x` error, tapi dengan `var` hasilnya `undefined` | 10 mnt |
| 4   | Closure                        | Menulis fungsi `counter()` yang menyimpan state, dan menjelaskan kenapa nilainya bertahan         | 20 mnt |

📖 **Rujukan:** javascript.info (bagian _Variable scope, closure_)
🚫 **Lewati dulu:** `with`, `eval`, garbage collection, module scope

**🚦 Gate**

- [ ] 5 script, masing-masing menunjukkan satu perilaku
- [ ] Output ditebak dulu sebelum dijalankan, dan tebakan benar
- [ ] Closure bisa dijelaskan dengan kata sendiri
