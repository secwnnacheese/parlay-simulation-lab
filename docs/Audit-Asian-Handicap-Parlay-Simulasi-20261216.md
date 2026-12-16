# Audit Asian Handicap + Verdict Squad Value

Tanggal: 16 Desember 2026  
Mode: riset dan simulasi. Bukan rekomendasi bet nyata. Hermes belum dilibatkan.

## Asian handicap closing, 8.908 pertandingan

ROI flat 1 unit pada odds rata-rata pasar closing, settlement push/half-win/half-loss dihitung benar.

| Sisi | ROI | CI 95% |
|---|---:|---:|
| Home | -5,48% | -7,29% s.d. -3,67% |
| Away | -1,51% | -3,33% s.d. +0,31% |

Sisi away memang jauh lebih murah daripada home, dan itu konsisten dengan dugaan bias harga ke tim kandang. Tetapi interval kepercayaannya masih mencakup nol dan nilai negatif. Belum bisa disebut edge.

## Per garis handicap

Tidak ada satu garis pun yang CI 95%-nya seluruhnya di atas nol.

Contoh sel yang tampak positif tetapi tidak meyakinkan:

- Away pada garis home -2,0: ROI +13,17%, n=138, CI -0,72% s.d. +27,05%.
- Away pada garis home +0,25: ROI +4,27%, n=961, CI -1,18% s.d. +9,72%.
- Away pada garis home -1,5: ROI +3,79%, n=354, CI -6,17% s.d. +13,76%.

Dengan 15 garis × 2 sisi yang diuji, beberapa sel positif memang diharapkan muncul karena kebetulan. Itu multiple testing, bukan sinyal.

## Per liga dan musim

- Serie A away: +2,78%, CI -1,13% s.d. +6,68%. Liga lain away semuanya negatif.
- Away per musim: 2021/22 +0,02%, 2022/23 -4,66%, 2023/24 +0,09%, 2024/25 +3,76%, **2025/26 -6,71%**.
- Tanda ROI away berbalik antar-musim. Pola yang tidak stabil seperti ini tidak layak dipromosikan jadi strategi.

## Per band odds

| Odds sisi yang dipilih | n seleksi | ROI | CI 95% |
|---|---:|---:|---:|
| 1,70–1,85 | 4.066 | -5,30% | -7,81% s.d. -2,79% |
| 1,85–2,00 | 9.323 | -2,67% | -4,45% s.d. -0,89% |
| 2,00–2,20 | 4.406 | -3,60% | -6,31% s.d. -0,88% |

Semua band odds utama negatif dengan CI seluruhnya di bawah nol. Ini bukti paling bersih bahwa Asian handicap closing rata-rata pasar tetap produk bermargin, bukan celah gratis.

## Squad value: verdict sumber data

- **Transfermarkt** tidak punya API publik resmi dan terms-nya melarang akses/copy dengan bot, spider, dan screen scraping. Dataset komunitas hasil scrape yang mengklaim CC0 tidak menyembuhkan hak upstream-nya. Keputusan: **tidak dipakai**.
- **CIES Football Observatory** menerbitkan estimasi nilai skuad dan interval nilai pemain big-5 secara gratis di laporan/website, tetapi tidak ditemukan jalur unduhan historis point-in-time yang bersih untuk backtest; akses mendalam bersifat konsultansi/subskripsi. Keputusan: **diparkir**, hanya boleh dipakai bila ada jalur resmi yang jelas.
- Akibatnya fitur squad value belum masuk pipeline. Mengarang atau men-scrape diam-diam akan melanggar gate data yang sudah ditetapkan.

## Putusan

1. Asian handicap adalah pasar termurah yang terukur, tetapi tetap -EV di semua band odds utama.
2. Bias harga home vs away nyata secara deskriptif, belum terbukti bisa dieksploitasi sesudah margin dan ketidakpastian statistik.
3. Squad value belum punya sumber gratis yang sah dan point-in-time.
4. Belum ada edge yang terbukti. Pipeline tetap di mode riset/simulasi.
