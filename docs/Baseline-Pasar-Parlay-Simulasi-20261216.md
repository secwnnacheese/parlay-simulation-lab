# Baseline Pasar Sepak Bola — Hasil Empiris Muse

Tanggal analisis: 16 Desember 2026  
Mode: riset, backtest, dan paper-trading/simulasi. Bukan rekomendasi bet nyata, bukan copy tipster, bukan login atau eksekusi di 1xBet.

## Dataset

- Sumber: CSV publik football-data.co.uk.
- Liga: Premier League, La Liga, Serie A, Bundesliga, Ligue 1.
- Musim: 2021/22 sampai 2025/26.
- Pertandingan: **8.908**.
- Rentang tanggal: 6 Agustus 2021 sampai 24 Mei 2026.
- Pasar utama: 1X2 dengan odds rata-rata pasar (`Avg`) pre-closing dan closing.
- Pembanding tambahan: Bet365 dan odds maksimum antar-bookmaker (`Max`).
- Script reproduksi: `~/workspace/parlay-simulation/baseline_market.py`
- Ringkasan mesin: `~/workspace/parlay-simulation/results/baseline_summary.json`

Catatan: `Max` adalah harga terbaik untuk tiap hasil dari bookmaker yang bisa berbeda-beda. Itu bukan harga satu bookmaker dan tidak otomatis bisa diambil bersamaan dalam praktik.

## 1. Margin pasar

| Harga | N pertandingan | Overround rata-rata |
|---|---:|---:|
| Avg pre-closing | 8.907 | 4,87% |
| Avg closing | 8.908 | 4,73% |
| Bet365 pre-closing | 8.907 | 5,46% |
| Bet365 closing | 8.908 | 5,57% |
| Max pre-closing | 8.907 | 0,74% |
| Max closing | 8.908 | -0,12% |

Overround closing `Avg` per liga:

| Liga | Overround rata-rata |
|---|---:|
| Premier League | 4,32% |
| Bundesliga | 4,75% |
| La Liga | 4,75% |
| Serie A | 4,88% |
| Ligue 1 | 4,98% |

Interpretasi: pasar 1X2 liga besar memang relatif efisien, tetapi margin sekitar 4–5% tetap besar bila dikalikan dalam parlay. Tiga leg dengan expected return 95,3% per leg hanya menyisakan kira-kira \(0{,}953^3 = 86{,}6\%\) expected return sebelum varians dipertimbangkan.

## 2. Closing odds lebih pintar daripada pre-closing

Probabilitas fair dihitung dengan devig Shin.

| Harga Avg | Log loss | Brier | RPS | Akurasi argmax |
|---|---:|---:|---:|---:|
| Pre-closing | 0,97022 | 0,57709 | 0,19525 | 53,76% |
| Closing | 0,96813 | 0,57573 | 0,19461 | 54,25% |

Semakin kecil log loss, Brier, dan RPS semakin baik. Closing odds menang di semua metrik. Ini bukti empiris dalam dataset Muse bahwa informasi yang masuk menjelang pertandingan benar-benar memperbaiki probabilitas pasar.

Konsekuensinya, model yang hanya mengalahkan odds awal belum tentu punya edge. Lawan yang harus dikalahkan adalah closing market.

## 3. Metode devig

Pada odds `Avg` closing:

| Metode devig | Log loss | Brier | RPS |
|---|---:|---:|---:|
| Proportional | 0,96865 | 0,57599 | 0,19475 |
| Shin | 0,96813 | 0,57573 | 0,19461 |
| Power | 0,96808 | 0,57570 | 0,19459 |

Power sedikit lebih baik daripada Shin pada dataset ini, tetapi selisih log loss-nya hanya sekitar 0,00005. Itu terlalu kecil untuk dinyatakan sebagai keunggulan pasti tanpa uji signifikansi dan pengujian per liga/musim.

Pelajaran yang aman: proportional adalah metode terlemah di antara tiga metode ini; power dan Shin sama-sama kandidat serius. Muse tidak akan mengunci satu metode hanya dari selisih sekecil ini.

## 4. Kalibrasi closing market

Probabilitas fair memakai devig Shin pada odds `Avg` closing. Setiap pertandingan menyumbang tiga pilihan H/D/A, jadi jumlah pilihan adalah 26.724.

| Bin probabilitas fair | N pilihan | Prediksi rata-rata | Frekuensi aktual | Selisih aktual-prediksi |
|---|---:|---:|---:|---:|
| 0–5% | 149 | 3,84% | 4,70% | +0,86 pp |
| 5–10% | 846 | 7,95% | 6,15% | -1,80 pp |
| 10–15% | 1.592 | 12,73% | 11,62% | -1,11 pp |
| 15–20% | 2.540 | 17,71% | 18,03% | +0,32 pp |
| 20–30% | 9.780 | 25,62% | 25,57% | -0,04 pp |
| 30–40% | 4.371 | 34,08% | 33,45% | -0,63 pp |
| 40–50% | 2.843 | 44,70% | 45,37% | +0,67 pp |
| 50–60% | 2.091 | 54,85% | 55,48% | +0,63 pp |
| 60–70% | 1.351 | 64,73% | 65,51% | +0,77 pp |
| 70–80% | 832 | 74,34% | 75,60% | +1,27 pp |
| 80–100% | 329 | 84,22% | 84,80% | +0,58 pp |

Pasar closing terkalibrasi cukup baik, terutama di bin tengah. Namun pola favourite–longshot masih terlihat: longshot 5–15% terjadi lebih jarang daripada probabilitas fair-nya, sedangkan favorit 40–80% terjadi sedikit lebih sering.

## 5. Harga longshot paling mahal

Tabel berikut adalah diagnostik: seolah-olah semua pilihan dalam bin dibet 1 unit pada odds `Avg` closing. Pilihan dalam satu pertandingan saling tumpang tindih, jadi ini bukan strategi dan bukan portofolio yang realistis. Tujuannya hanya mengukur beban margin per kelompok probabilitas.

| Bin probabilitas fair | N pilihan | Odds rata-rata | ROI flat diagnostik |
|---|---:|---:|---:|
| 0–10% | 995 | 12,64 | -28,15% |
| 10–20% | 4.132 | 6,01 | -10,20% |
| 20–30% | 9.780 | 3,73 | -6,02% |
| 30–40% | 4.371 | 2,82 | -6,55% |
| 40–50% | 2.843 | 2,16 | -2,11% |
| 50–60% | 2.091 | 1,77 | -2,13% |
| 60–70% | 1.351 | 1,50 | -1,77% |
| 70–80% | 832 | 1,31 | -0,94% |
| 80–100% | 329 | 1,16 | -1,76% |

Longshot adalah bagian pasar termahal. Favorit kuat lebih murah, tetapi tetap negatif. “Sering menang” tidak sama dengan +EV, dan “odds besar” jauh lebih buruk lagi bila dijadikan bahan parlay.

Sebagai pembanding diagnostik yang sama, membet semua pilihan menghasilkan ROI flat:

- Avg closing: **-6,43%**
- Bet365 closing: **-7,23%**
- Max closing: **-1,04%**

Harga terbaik antar-bookmaker mengurangi biaya secara besar, tetapi dalam diagnostik ini tetap belum positif. Ini juga belum memperhitungkan limit, perubahan harga, dan ketersediaan nyata.

## 6. Elo Muse melawan pasar

Model Elo dijalankan walk-forward:

- rating awal tim baru 1.475;
- home advantage 65 poin;
- K-factor 20 dengan multiplier selisih gol;
- rating diregresi 25% ke mean antar-musim;
- pemetaan rating ke probabilitas H/D/A dilatih hanya dari pertandingan sebelumnya;
- prediksi dicatat sebelum rating diperbarui;
- evaluasi dimulai sesudah 1.000 pertandingan pertama.

Perbandingan dilakukan pada subset yang sama, 7.908 pertandingan.

| Model | Log loss | Brier | RPS | Akurasi argmax |
|---|---:|---:|---:|---:|
| Elo Muse | 0,99242 | 0,59180 | 0,20242 | 52,50% |
| Avg closing, devig Shin | 0,96707 | 0,57513 | 0,19479 | 54,41% |
| Blend 75% pasar + 25% Elo | 0,96985 | 0,57699 | 0,19565 | 53,95% |
| Blend 50% pasar + 50% Elo | 0,97489 | 0,58039 | 0,19721 | 53,60% |

Putusan: Elo versi ini kalah jauh dari closing market. Menambahkannya ke probabilitas pasar justru memperburuk semua metrik. Artinya, dalam implementasi ini Elo tidak membawa informasi tambahan di atas closing odds.

Ini bukan bukti semua model Elo pasti gagal. Parameter Elo belum dituning secara sistematis dan modelnya tidak memakai xG, lineup, cedera, jadwal, atau kekuatan skuad. Tetapi hasil ini menutup klaim bahwa rating tim sederhana saja cukup untuk mengalahkan pasar.

## 7. Apa yang sekarang benar-benar dipahami Muse

1. Closing market adalah benchmark yang kuat dan terkalibrasi cukup baik.
2. Margin 1X2 rata-rata sekitar 4,73% pada closing; margin itu menjadi sangat mahal ketika leg parlay ditambah.
3. Longshot menanggung biaya paling besar; parlay longshot adalah kombinasi terburuk.
4. Favorit kuat lebih murah tetapi tetap -EV dalam diagnostik historis.
5. Power dan Shin lebih baik daripada devig proportional, tetapi perbedaan power vs Shin masih sangat kecil.
6. Elo sederhana tidak menambah informasi di atas closing odds.
7. Belum ada edge yang ditemukan. Mengaku sudah ahli atau sudah punya sistem profit dari hasil ini akan menjadi klaim palsu.

## 8. Langkah pematangan berikutnya

1. Implementasikan Poisson/Dixon–Coles walk-forward dan bandingkan pada subset yang sama.
2. Uji devig power vs Shin per liga dan per musim, lengkap dengan interval kepercayaan selisih log loss.
3. Tambahkan pasar over/under 2,5 dan Asian handicap untuk mengukur margin serta kalibrasi di luar 1X2.
4. Baru sesudah itu nilai apakah data xG/event dan lineup memberi informasi tambahan di atas pasar.
5. Hermes tetap nanti; ia baru dilibatkan sebagai verifikator independen sesudah baseline Muse selesai diaudit.

Kesimpulan baseline: pasar masih lebih pintar daripada model pertama Muse. Itu hasil yang berguna, karena sekarang target pematangannya jelas dan terukur, bukan sekadar merasa yakin.
