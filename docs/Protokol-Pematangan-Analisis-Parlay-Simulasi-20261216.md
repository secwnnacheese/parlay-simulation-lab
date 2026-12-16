# Protokol Pematangan Analisis Parlay — Muse sebagai Analis Utama

Tanggal: 16 Desember 2026  
Mode: riset, backtest, dan paper-trading/simulasi saja.

## Pembagian peran

- **Muse — analis utama dan reviewer.** Bisa diakses dari mana saja, jadi Muse yang memegang metodologi, audit angka, perbandingan model, dan putusan apakah suatu klaim edge benar-benar terbukti.
- **Hermes — verifikator independen dan pekerja lokal.** Hermes mengulang perhitungan dari nol dengan script-nya sendiri dan, bila laptop hidup, menjalankan pengumpulan snapshot data terjadwal. Hasil Hermes tidak diterima hanya karena Hermes bilang benar; harus cocok dengan artefak dan output script.
- Keunggulan Muse yang bisa diakses dari mana saja adalah keunggulan operasional. Itu **bukan** edge probabilitas, bukan alasan untuk login ke akun taruhan, dan bukan jalan pintas menuju profit.

## Batas yang tidak berubah

Pematangan ini tidak mencakup:

- login ke 1xBet atau menerima username, password, OTP, maupun session akun;
- scrape akun, saldo, riwayat tiket, Twitter/X, atau website tipster;
- menyalin bet parlayer/tipster secara real-time;
- memberi pilihan bet nyata harian;
- deposit atau eksekusi bet;
- menjanjikan profit.

Yang dimatangkan adalah kemampuan mengukur probabilitas dan membuktikan atau membantah edge secara jujur.

## Definisi “matang”

Analisis dianggap matang hanya bila semua gate berikut lolos. Merasa yakin, pernah menang, atau punya akses real-time tidak dihitung sebagai bukti.

### Gate 1 — Baseline pasar

1. Setiap pasar dicatat dengan semua sisinya, timestamp, liga, dan fase odds.
2. Odds di-devig untuk memperoleh probabilitas fair dan margin bandar.
3. Margin diukur per liga dan per jenis pasar, bukan ditebak dari satu tiket.
4. Closing odds dipakai sebagai benchmark utama karena biasanya paling efisien.

### Gate 2 — Dataset historis tanpa leakage

1. Data pertandingan, hasil, dan odds historis disusun dalam tabel yang bisa diaudit.
2. Backtest memakai walk-forward: model hanya boleh memakai data sebelum pertandingan yang diprediksi.
3. Lineup, cedera, atau berita yang baru diketahui sesudah kickoff tidak boleh masuk fitur pre-match.
4. Dataset, script, seed, dan versi model disimpan agar hasil bisa diulang.

### Gate 3 — Model probabilitas

Urutan model yang diuji:

1. Baseline probabilitas fair dari pasar setelah devig.
2. Elo tim dengan home advantage dan decay waktu.
3. Poisson/Dixon–Coles untuk skor dan pasar turunan sepak bola.
4. Blend model hanya bila terbukti lebih baik di data out-of-sample.

Model dinilai dengan Brier score, log loss, dan reliability/calibration bins. Model yang tidak mengalahkan baseline pasar secara out-of-sample tidak boleh mengklaim edge.

### Gate 4 — Paper-trading yang terdaftar sebelum event

Setiap kandidat simulasi dicatat sebelum pertandingan dengan:

- timestamp keputusan;
- pertandingan, pasar, dan semua sisi odds;
- probabilitas model dan ketidakpastiannya;
- implied probability dan margin;
- EV simulasi;
- alasan fitur utama;
- closing odds dan closing-line value (CLV);
- hasil akhir dan profit/loss simulasi.

Tidak ada kuota wajib 10 tiket per hari. Bila tidak ada kandidat yang lolos gate, hasil hari itu adalah **nol tiket**, dan itu keputusan yang sah. Kuota harian memaksa model mengambil harga buruk.

Tahap awal minimal 300 kandidat paper-trading untuk membaca kalibrasi dan CLV secara kasar. Klaim edge baru boleh dibahas sesudah sekitar 1.000 kandidat atau lebih, dengan interval kepercayaan, bukan hanya ROI sesaat.

### Gate 5 — Konstruksi parlay simulasi

Parlay hanya diuji sesudah single-nya lolos:

1. Maksimal 2 leg untuk pengujian utama.
2. Leg harus dari pertandingan berbeda dan tidak berkorelasi secara material.
3. Same-game parlay/Bet Constructor tidak dimodelkan dengan perkalian probabilitas independen.
4. Stake simulasi awal 0,5–1% bankroll simulasi per tiket, bukan 10%.
5. Martingale, chasing, dan menaikkan stake karena target harian dilarang dalam protokol.
6. Hasil parlay dibandingkan selalu terhadap single yang sama; parlay harus membuktikan nilai tambahnya, bukan hanya payout yang lebih besar.

### Gate 6 — Muse vs Hermes head-to-head

1. Muse dan Hermes menerima dataset serta definisi tugas yang sama.
2. Masing-masing menulis dan menjalankan script sendiri.
3. Angka dibandingkan per metrik: margin, Brier score, log loss, kalibrasi, CLV, EV, ruin, dan drawdown.
4. Selisih hasil ditelusuri ke asumsi atau bug, bukan dimenangkan oleh siapa yang terdengar lebih yakin.
5. Reviewer akhir memeriksa artefak dan output script, bukan ringkasan klaim.

## Kriteria promosi dan penolakan

Model boleh disebut punya indikasi edge hanya bila semuanya terpenuhi:

- Brier score dan log loss out-of-sample lebih baik daripada baseline pasar setelah devig;
- kalibrasi berada dalam toleransi yang ditetapkan sebelum pengujian;
- rata-rata CLV paper-trading positif dan interval kepercayaannya tidak sekadar menyentuh nol karena sampel kecil;
- hasil tidak bergantung pada satu liga, satu bulan, atau beberapa kemenangan langka;
- simulasi bankroll tidak menunjukkan ruin yang tidak masuk akal pada stake protokol.

Bila gate gagal, putusannya adalah **belum ada edge terbukti**. Putusan itu tidak boleh diganti dengan mencari tipster, menaikkan jumlah leg, menaikkan stake, atau login ke akun untuk “melihat kondisi”.

## Urutan kerja berikutnya

1. Bangun dataset historis dan laporan baseline margin/devig.
2. Jalankan model Elo dan Poisson/Dixon–Coles secara walk-forward.
3. Bandingkan dengan baseline pasar.
4. Buka jurnal paper-trading hanya untuk kandidat yang lolos gate.
5. Uji parlay 2 leg sebagai simulasi turunan dari single yang lolos.
6. Hermes mengulang hasil Muse secara independen; selisih diaudit bersama.

Hasil akhir pematangan bukan daftar bet, melainkan jawaban terukur: apakah analisis Muse benar-benar lebih baik daripada pasar, atau pasar masih lebih pintar.
