# Riset Parlay Semua Variasi — Simulasi Menyeluruh

Tanggal: 16 Desember 2026  
Mode: riset dan paper-trading/edukasi. Bukan rekomendasi bet nyata, bukan copy tipster, bukan eksekusi di 1xBet.

## Interpretasi target

Kalimat terakhir ditafsirkan sebagai: **10 tiket, target profit minimal Rp50.000**. Bila maksudnya berbeda — misalnya total stake Rp50.000 untuk 10 tiket — angka target di bawah perlu dihitung ulang, tetapi peringkat strateginya tidak berubah.

## Hierarki sumber

1. **Paling kuat:** data odds historis lengkap, hasil pertandingan, closing odds, dan catatan bet lengkap dengan timestamp serta stake.
2. **Kuat:** riset akademik/ekonomi tentang margin, bias, kalibrasi, dan closing-line value.
3. **Sedang:** situs data dan analisis pasar yang menunjukkan dataset, metode, dan ukuran sampel.
4. **Lemah:** website operator/promo. Berguna untuk membaca aturan produk, tetapi punya konflik kepentingan.
5. **Paling lemah:** Twitter/X, Telegram, dan tipster. Biasanya hanya tiket menang yang tampil; tiket kalah, total stake, odds saat masuk, dan denominator tidak terlihat. Itu survivorship bias, bukan bukti edge.

## Margin menurut jenis pasar

Data 1.752 pertandingan lima liga top Eropa 2024/25 menunjukkan Asian handicap adalah pasar termurah, disusul over/under 2,5, lalu 1X2. Rata-rata overround pre-match: Asian handicap sekitar 2,57–2,98%, over/under 3,56–4,86%, dan 1X2 3,60–5,79%, tergantung bookmaker.

Peringkat biaya pasar secara umum:

1. Asian handicap / Asian total — margin terendah.
2. Over/under 2,5 — rendah.
3. 1X2 liga besar — rendah-menengah.
4. Draw no bet / double chance — menengah, tergantung harga.
5. BTTS — menengah.
6. Corners, cards, player props — menengah-tinggi.
7. Correct score, first goalscorer, bet builder/same-game parlay — tinggi.
8. Parlay panjang — margin tiap leg dikalikan.

## Semua variasi produk

### Single
Biaya margin hanya sekali. Paling tidak buruk tanpa edge, dan paling mudah diaudit kalibrasi serta CLV-nya.

### Accumulator antarpertandingan
Odds dikalikan, tetapi margin juga dikalikan. Expected return kira-kira \((1-m)^N\). Tiga leg bermargin 5% menyisakan expected return 85,7%; lima leg 77,4%; sepuluh leg 59,9%.

### Favorit/double-chance stacking
Sering menang sehingga terasa aman, tetapi payout kecil. Contoh 3 leg odds 1,30 dengan probabilitas asli 75% per leg: peluang tiket menang 42,2%, tetapi EV tetap -7,3% dari stake.

### Bet Constructor / same-game parlay
Leg dalam pertandingan yang sama berkorelasi. Operator tidak sekadar mengalikan odds; mereka memakai model korelasi yang tidak bisa diaudit pemain dan menambahkan margin yang tidak terlihat karena sisi lawannya tidak dikutip.

### System bet
Misalnya system 2/3: tiga kombinasi 2 leg. Satu leg kalah masih bisa menghasilkan return, tetapi total stake terbagi ke tiga kombinasi dan tiap kombinasi tetap membawa margin dua leg. Lebih tahan varians daripada accumulator 3 leg, bukan sumber profit baru.

### Chain bet
Kemenangan digulirkan ke leg berikutnya. Bila seluruh return selalu digulirkan, matematika akhirnya setara accumulator. Fitur bank/restart pada dasarnya menyediakan modal tambahan setelah kalah, sehingga mirip chasing bila tidak dibatasi.

### Cash out
Menjual tiket kembali ke bandar sebelum selesai. Nilai wajar dapat diestimasi dari odds live, tetapi tawaran bandar dipotong margin tambahan. Rutin cash out karena takut biasanya menggerus EV.

### AdvanceBet
Memakai antisipasi kemenangan accumulator yang belum selesai untuk bet lain. Ini leverage: bila accumulator asal kalah, jumlah yang dipakai tetap menjadi kewajiban/dipotong dari saldo.

### Live/in-play
Margin umumnya lebih lebar, harga bergerak cepat, dan keputusan emosional lebih mudah terjadi. Kecepatan bukan edge kecuali model dan data pemain benar-benar lebih cepat serta terkalibrasi.

### Bonus/rollover
Syarat rollover yang memaksa accumulator minimal 3 leg mengarahkan pemain ke produk bermargin gabungan tinggi. Nilai bonus harus dihitung setelah biaya rollover, bukan dari angka nominal bonus.

## Simulasi target: 10 tiket, profit minimal Rp50.000

Asumsi bankroll awal Rp80.000. Stake Rp8.000/tiket. Perhitungan binomial eksak.

| Strategi | Peluang menang/tiket | Odds gabungan | EV 10 tiket | Peluang profit apa pun | Peluang profit ≥Rp50 ribu |
|---|---:|---:|---:|---:|---:|
| Single 1,90, p=50% | 50,0% | 1,90 | -Rp4.000 | 37,7% | 1,1% |
| Parlay 2 leg | 25,0% | 3,61 | -Rp7.800 | 47,4% | 7,8% |
| Parlay 3 leg | 12,5% | 6,86 | -Rp11.410 | 36,1% | 12,0% |
| Parlay 5 leg | 3,125% | 24,76 | -Rp18.098 | 27,2% | 27,2% |
| Parlay 10 leg | 0,098% | 613,11 | -Rp32.101 | 1,0% | 1,0% |
| Favorit 3 leg @1,30 | 42,2% | 2,20 | -Rp5.851 | 42,3% | 1,8% |
| Favorit 5 leg @1,30 | 23,7% | 3,71 | -Rp9.512 | 43,6% | 6,4% |
| Double chance 3 leg @1,20 | 51,2% | 1,73 | -Rp9.221 | 40,7% | 0,1% |

### Paradoks target besar

Bila targetnya profit Rp50.000 hanya dari 10 tiket, parlay 5 leg justru punya peluang target tertinggi, 27,2%. Tetapi itu bukan strategi terbaik: EV-nya paling buruk di antara pilihan 1–5 leg, dan 72,8% skenario tidak mencapai target. Target besar dalam sampel kecil memaksa pemain membeli varians.

Sebaliknya, profit kecil yang konsisten membutuhkan edge positif yang terbukti, turnover terkendali, dan stake kecil. Tanpa edge, “profit kecil tapi rutin” tidak tersedia; yang rutin adalah biaya margin.

## Rancangan skill Hermes yang masuk akal

Nama kerja: `parlay_analyzer_simulation`

Modul:
1. **Odds intake:** simpan timestamp, pasar, semua sisi odds, sumber, dan status pre-match/live.
2. **Devig:** hitung overround dan probabilitas fair; jangan menilai satu sisi tanpa sisi lawannya.
3. **Model probabilitas:** Elo + Poisson/Dixon–Coles untuk sepak bola; pisahkan model per olahraga.
4. **Kalibrasi:** Brier score, log loss, reliability bins, walk-forward backtest tanpa leakage.
5. **EV gate:** hanya lolos bila probabilitas model melebihi implied probability dengan margin keamanan dan ketidakpastian model diperhitungkan.
6. **Korelasi:** leg satu pertandingan tidak boleh dikalikan seolah independen.
7. **Simulator:** Monte Carlo bankroll, ruin, drawdown, target profit, sensitivitas margin dan stake.
8. **Jurnal paper-trading:** catat closing odds dan CLV; nilai proses, bukan hanya menang/kalah.
9. **Audit klaim tipster:** wajib ledger lengkap, timestamp sebelum event, odds yang benar-benar tersedia, stake, semua tiket kalah, dan minimal ratusan sampel sebelum ROI dibahas.
10. **Risk gate:** batas leg, batas stake sebagai persen bankroll simulasi, stop-loss simulasi, dan larangan chasing/martingale.

## Putusan akhir

- Untuk **biaya terendah:** single Asian handicap/Asian total di liga likuid.
- Untuk **parlay yang paling tidak buruk:** maksimal 2 leg, pasar bermargin rendah, tidak berkorelasi.
- Untuk **target Rp50 ribu dari 10 tiket:** parlay panjang menaikkan peluang target, tetapi memperburuk EV dan risiko.
- Untuk **profit kecil berkelanjutan:** belum ada strategi yang terbukti dari data yang tersedia. Syaratnya edge terkalibrasi dan CLV positif dalam sampel besar, bukan pola dari Twitter atau tiket yang sedang menang.
