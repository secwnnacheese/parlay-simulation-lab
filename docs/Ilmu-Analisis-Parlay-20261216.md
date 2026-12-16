# Ilmu Analisis Parlay Muse — Fondasi Simulasi

Tanggal: 16 Desember 2026  
Status: basis pengetahuan kerja Muse. Hermes belum dilibatkan pada tahap ini.  
Mode: riset, backtest, dan paper-trading/simulasi. Bukan rekomendasi bet nyata, bukan copy tipster, bukan login atau eksekusi di 1xBet.

## 1. Prinsip utama

Ahli analisis bukan orang yang selalu punya pilihan. Ahli analisis adalah orang yang bisa membedakan tiga hal:

1. probabilitas hasil;
2. harga/odds yang ditawarkan;
3. ketidakpastian estimasi probabilitasnya sendiri.

Untuk odds desimal \(d\) dan probabilitas asli \(p\):

\[
EV = p \times d - 1
\]

Titik impasnya adalah \(p = 1/d\). Bila estimasi probabilitas tidak cukup akurat untuk melewati titik impas setelah margin dan ketidakpastian, keputusan analitis yang benar adalah **tidak mengambil posisi**, termasuk dalam simulasi.

Akses real-time, akses akun, swarm agen, dan mengikuti tipster tidak otomatis menciptakan edge. Edge hanya ada bila probabilitas kita secara berulang lebih akurat daripada harga pasar setelah semua biaya.

## 2. Odds, margin, dan devig

Implied probability mentah adalah \(1/d\). Jumlah implied probability semua hasil biasanya lebih dari 1; selisihnya adalah overround/margin kasar.

Devig adalah proses mengubah odds menjadi probabilitas fair yang jumlahnya 1. Metode yang harus dibandingkan, bukan dipilih berdasarkan kebiasaan:

- **Proportional/multiplicative:** membagi tiap implied probability dengan booksum. Sederhana, tetapi dapat menyisakan favourite–longshot bias.
- **Power:** menaikkan implied probability ke pangkat yang membuat jumlahnya 1; mengambil margin lebih banyak dari longshot.
- **Shin:** berasal dari model bookmaker yang melindungi diri dari bettor berinformasi; dalam beberapa studi sepak bola menghasilkan probabilitas yang lebih tidak bias daripada normalisasi biasa.
- **Additive:** mengurangi margin yang sama ke tiap hasil; mudah menghasilkan probabilitas negatif pada longshot ekstrem sehingga tidak dijadikan metode utama.

Koning & Zijm (2023) menemukan metode Shin menghasilkan estimasi yang tidak bias pada Premier League dalam sampel mereka, sedangkan normalisasi dan Shin sama-sama masih menyisakan favourite bias di La Liga. Artinya, metode devig terbaik bergantung pada liga/pasar dan harus diuji pada data sendiri.

Sumber: https://link.springer.com/article/10.1007/s10479-022-04722-3

## 3. Favourite–longshot bias

Pola klasiknya: probabilitas favorit cenderung diremehkan oleh implied probability, sedangkan probabilitas longshot cenderung dibesar-besarkan. Dengan kata lain, margin sering tidak dibagi rata; longshot menanggung beban margin lebih besar.

Konsekuensi analitis:

- Odds besar bukan berarti “value”.
- Parlay berisi longshot menggandakan bagian pasar yang paling mahal.
- Favorit yang sering menang juga belum tentu +EV; payout-nya bisa terlalu kecil.
- Kalibrasi harus dilihat per bin probabilitas, bukan hanya akurasi total.

## 4. Pasar sebagai lawan utama

Benchmark terkuat bukan intuisi Muse, model Elo, atau tipster. Benchmark terkuat adalah **closing odds setelah devig**, karena harga penutup telah menyerap informasi lineup, cedera, uang pasar, dan koreksi antar-bookmaker.

Model hanya membawa informasi baru bila, pada pertandingan yang sama dan secara out-of-sample, model atau blend model-pasar mengalahkan closing market pada proper scoring rules seperti log loss, Brier score, dan ranked probability score.

Akurasi argmax saja tidak cukup. Model bisa lebih sering menebak pemenang tetapi lebih buruk probabilitasnya, terutama ketika terlalu percaya diri pada hasil yang salah.

## 5. Closing-line value

CLV membandingkan harga yang diambil dalam simulasi dengan harga penutup yang fair. Secara sederhana, kandidat yang berulang kali memperoleh harga lebih baik daripada closing fair price menunjukkan proses yang mungkin punya edge, walaupun hasil jangka pendek masih bisa kalah karena varians.

CLV bukan bukti mutlak:

- closing price dari satu bookmaker bisa basi atau salah;
- definisi CLV harus konsisten;
- sampel kecil tetap berisik;
- CLV positif yang diperoleh dari harga yang tidak benar-benar tersedia tidak bernilai.

Karena itu jurnal paper-trading wajib mencatat timestamp, semua sisi odds, sumber harga, probabilitas model, closing odds, dan hasil.

## 6. Model probabilitas sepak bola

### Baseline pasar

Probabilitas fair dari odds adalah model pertama. Setiap model lain harus mengalahkan atau menambah informasi di atas baseline ini.

### Elo

Elo memberi rating kekuatan tim, memperhitungkan home advantage, dan memperbarui rating sesudah pertandingan. Elo bagus sebagai baseline transparan, tetapi satu angka kekuatan tidak membedakan gaya menyerang/bertahan dan tidak langsung menghasilkan distribusi skor.

### Poisson dan Dixon–Coles

Model Dixon–Coles memberi tiap tim parameter attack dan defence, ditambah home advantage. Expected goals tuan rumah dan tandang menghasilkan distribusi skor Poisson, dengan koreksi dependensi untuk skor rendah 0-0, 1-0, 0-1, dan 1-1. Hasil lama diberi bobot lebih kecil melalui time decay.

Model ini adalah baseline akademik yang kuat untuk 1X2, over/under, both teams to score, dan handicap. Namun hasil historis Dixon–Coles pada era 1990-an tidak membuktikan model yang sama mengalahkan pasar modern yang jauh lebih efisien.

Sumber model: Dixon & Coles (1997), https://doi.org/10.1111/1467-9876.00065

### xG dan data event

Expected goals, shot quality, pressing, dan data event dapat menambah informasi di atas hasil akhir, terutama untuk memisahkan performa dari keberuntungan penyelesaian akhir. Risiko utamanya adalah leakage, perubahan definisi provider, sampel kecil, dan fitur yang sebenarnya sudah tercermin di odds.

### Berita, cedera, dan lineup

Informasi tim hanya berguna bila:

- sumber dan timestamp-nya jelas;
- diketahui sebelum titik keputusan;
- dampak pemain diestimasi dari data, bukan dari nama besar;
- pasar belum sepenuhnya memasukkan informasi itu ke harga.

Berita yang sudah viral biasanya sudah masuk odds.

## 7. Evaluasi yang benar

Setiap model dinilai secara walk-forward:

1. latih hanya dengan data sebelum pertandingan;
2. prediksi pertandingan berikutnya;
3. catat probabilitas sebelum hasil diketahui;
4. baru sesudah itu update model;
5. ulangi tanpa mengubah aturan di tengah jalan.

Metrik utama:

- **Log loss:** menghukum keras probabilitas kecil yang diberikan pada hasil yang benar-benar terjadi.
- **Brier score:** rata-rata kuadrat selisih probabilitas dan hasil.
- **Ranked probability score:** cocok untuk urutan hasil H-D-A.
- **Kalibrasi per bin:** hasil yang diprediksi 30% harus terjadi kira-kira 30% dalam sampel besar.
- **CLV:** kualitas harga relatif terhadap penutup.
- **ROI simulasi:** metrik terakhir, karena paling berisik.

ROI positif dalam 20, 50, atau bahkan 100 tiket belum membuktikan edge. Sebaliknya, ROI negatif jangka pendek juga belum membuktikan prosesnya buruk bila kalibrasi dan CLV kuat. Keduanya harus dibaca bersama ukuran sampel dan interval kepercayaan.

## 8. Matematika parlay

Untuk leg independen:

\[
P(\text{parlay menang}) = \prod_i p_i
\]

\[
Odds_{\text{parlay}} = \prod_i d_i
\]

\[
EV_{\text{parlay}} = \prod_i (p_i d_i) - 1
\]

Bila tiap leg mempunyai expected return 95% karena margin, maka:

- 2 leg: \(0{,}95^2 = 90{,}25\%\)
- 3 leg: \(85{,}74\%\)
- 5 leg: \(77{,}38\%\)
- 10 leg: \(59{,}87\%\)

Parlay tidak menciptakan edge dari leg yang masing-masing -EV. Parlay hanya mengalikan EV factor dan variansnya. Bila tiap leg benar-benar +EV dan independen, parlay dapat menaikkan EV per unit, tetapi peluang menang turun tajam dan risiko ruin naik. Karena itu single harus dibuktikan dulu; parlay maksimal 2 leg adalah batas pengujian utama dalam protokol Muse.

## 9. Korelasi dan same-game parlay

Leg dalam pertandingan yang sama biasanya tidak independen. Contohnya tim menang, over gol, dan penyerang mencetak gol cenderung bergerak bersama. Mengalikan probabilitas leg seolah independen akan salah.

Bookmaker memodelkan kombinasi itu secara langsung melalui simulasi pertandingan, matriks korelasi, atau copula, lalu menambahkan margin. Sisi lawan same-game parlay tidak dikutip, sehingga margin totalnya tidak bisa diaudit dari layar. Inilah alasan Bet Constructor/same-game parlay berada di kelompok produk paling tidak transparan.

Sumber penjelasan mekanisme: https://parlayledger.com/learn/why-are-same-game-parlay-odds-different

## 10. Bankroll dan Kelly

Kelly menentukan fraksi bankroll berdasarkan edge dan odds:

\[
f^* = \frac{p d - 1}{d - 1}
\]

Rumus itu mengasumsikan \(p\) diketahui dengan benar. Dalam praktik, \(p\) adalah estimasi yang berisik. Overestimasi edge membuat full Kelly terlalu besar dan dapat mengubah edge positif kecil menjadi pertumbuhan log negatif.

Untuk simulasi Muse:

- stake awal 0,5–1% bankroll simulasi;
- fractional Kelly hanya dibahas sesudah edge terbukti;
- tidak ada martingale;
- tidak ada chasing;
- tidak ada target profit harian yang memaksa tiket;
- drawdown dan ruin dilaporkan bersama EV.

Stake kecil tidak mengubah -EV menjadi +EV. Stake kecil hanya membuat proses belajar tidak cepat habis oleh varians.

## 11. Audit tipster

Klaim tipster hanya bisa diaudit bila tersedia:

- semua tiket, termasuk yang kalah;
- timestamp sebelum event;
- odds yang benar-benar tersedia saat itu;
- stake tiap tiket;
- aturan void/cash-out;
- total turnover;
- closing odds;
- sampel ratusan sampai ribuan tiket.

Screenshot tiket menang tanpa denominator adalah survivorship bias. Mengikuti tipster secara real-time juga menghadapi harga yang sudah bergerak, limit akun, dan kemungkinan tipster memperoleh keuntungan dari afiliasi, bukan dari tiketnya.

## 12. Checklist keputusan simulasi

Kandidat paper-trading hanya lolos bila semua jawaban berikut ya:

1. Semua sisi pasar dan timestamp odds tersedia?
2. Probabilitas model dibuat sebelum event dan tanpa leakage?
3. Probabilitas fair pasar dihitung dengan metode devig yang telah divalidasi?
4. Selisih probabilitas model terhadap titik impas lebih besar daripada ketidakpastian model?
5. Kandidat tidak bergantung pada berita yang belum terverifikasi?
6. Leg parlay benar-benar independen?
7. Stake simulasi berada dalam batas protokol?
8. Kandidat tetap dicatat walaupun akhirnya kalah?
9. Closing odds akan dicatat untuk CLV?
10. Keputusan yang sama akan diambil bila tidak ada target harian?

Bila satu saja tidak, kandidat ditolak atau ditandai sebagai observasi, bukan tiket simulasi.

## 13. Kegagalan yang harus dihindari

- Menganggap pola dari hasil terakhir sebagai hukum.
- Melatih dan menguji model pada data yang sama.
- Memilih strategi terbaik dari ratusan backtest tanpa koreksi multiple testing.
- Mengubah aturan sesudah melihat hasil.
- Menilai model dari akurasi saja.
- Menganggap closing odds selalu benar sempurna.
- Menganggap model yang mengalahkan pasar di satu liga pasti bekerja di liga lain.
- Menambah leg untuk mengejar target nominal.
- Menaikkan stake sesudah kalah.
- Menganggap kemenangan awal sebagai bukti keahlian.

## 14. Peta pematangan Muse

1. **Baseline pasar:** margin, devig, kalibrasi, favourite–longshot bias.
2. **Model dasar:** Elo walk-forward melawan closing market.
3. **Model skor:** Poisson/Dixon–Coles walk-forward.
4. **Blend:** uji apakah model menambah informasi di atas pasar.
5. **Pasar turunan:** over/under dan Asian handicap sesudah 1X2 dipahami.
6. **Paper-trading:** jurnal terdaftar sebelum event dan CLV.
7. **Parlay simulasi:** maksimal 2 leg independen dari single yang lolos.
8. **Verifikasi Hermes:** nanti, sesudah fondasi Muse selesai dan dapat diaudit.

Putusan fondasi: pasar adalah guru sekaligus lawan. Tugas Muse bukan mengarang keyakinan, melainkan mengukur apakah ada celah yang benar-benar tersisa sesudah margin, korelasi, varians, dan ketidakpastian diperhitungkan.
