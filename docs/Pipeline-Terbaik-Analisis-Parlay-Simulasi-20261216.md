# Pipeline Terbaik Analisis Parlay — Hasil Sapuan Developer dan Riset

Tanggal: 16 Desember 2026  
Mode: riset, backtest, dan paper-trading/simulasi. Bukan rekomendasi bet nyata, bukan copy tipster, bukan login atau eksekusi di 1xBet. Hermes belum dilibatkan.

## Putusan singkat

Tidak ada satu repo developer yang layak diambil utuh sebagai “mesin profit”. Pipeline terbaik adalah komposisi:

1. **penaltyblog** sebagai inti model probabilitas, devig, rating, dan metrik.
2. **Harness walk-forward buatan Muse** untuk mencegah leakage, membekukan prediksi, mengukur kalibrasi, dan membandingkan model dengan closing market.
3. **football-data.co.uk** untuk hasil dan odds historis penggunaan pribadi/nonkomersial.
4. **Squad value historis** sebagai sinyal kekuatan tim yang tidak berasal dari hasil pertandingan.
5. **xG/event data hanya dari sumber yang lisensinya jelas** dan hanya bila ablation membuktikan nilai tambahnya.
6. **The Odds API free tier** nanti untuk snapshot paper-trading terjadwal, bukan untuk copy bet atau eksekusi.
7. **footBayes** sebagai jalur riset lanjutan untuk model Bayesian dinamis, bukan fondasi pertama.

Alasan komposisi ini menang: library inti terawat dan teruji, sedangkan bagian yang paling sering membuat backtest palsu—timestamp, leakage, pemilihan fitur, kalibrasi, dan ledger—tetap berada di bawah kontrol Muse.

## Kandidat yang disapu

### 1. penaltyblog — dipilih sebagai inti

Kelebihan:

- Poisson, Dixon–Coles, bivariate Poisson, negative binomial, zero-inflated Poisson, Weibull copula.
- Bayesian dan hierarchical Bayesian goal model dengan MCMC dan diagnostik konvergensi.
- Elo, Pi, Massey, dan Colley ratings.
- Tujuh metode devig, termasuk power dan Shin.
- FootballProbabilityGrid yang konsisten untuk 1X2, over/under, BTTS, Asian handicap, dan exact score.
- RPS, Brier, dan ignorance/log-loss metrics.
- Implementasi Cython, dokumentasi, lisensi MIT, rilis 1.13.2 pada 23 November 2026.

Kekurangan:

- Bukan pipeline data lengkap.
- Backtest bawaannya tidak menggantikan harness walk-forward Muse.
- Scraper bawaannya tetap harus tunduk pada terms/robots sumber data.
- Bayesian model lebih lambat dan harus diuji konvergensinya.

Sumber: https://pypi.org/project/penaltyblog/  
Dokumentasi model: https://penaltyblog.readthedocs.io/en/latest/models/overview.html

### 2. footbet — referensi metodologi, bukan fondasi

Pipeline R ini menggabungkan football-data.co.uk, FBref/Understat xG, Elo, Poisson GLM, Dixon–Coles, walk-forward CV, devig, Kelly, accumulator, dan CLV.

Nilai terbesarnya adalah kejujuran hasil:

- Walk-forward Asian Handicap melawan Pinnacle selama enam musim dan empat model tidak menemukan edge profitabel.
- xG rolling memperbaiki kualitas prediksi dibanding Poisson berbasis gol saja dalam pengujian mereka.
- Dixon–Coles hanya sedikit mengalahkan GLM berbasis gol; fitur xG memberi gain lebih besar daripada koreksi skor rendah.

Klaim angka xG dari proyek ini tidak langsung diadopsi. Muse harus mengulang ablation pada dataset dan definisi timestamp sendiri.

Sumber: https://johngavin.github.io/footbet/

### 3. soccerdata — alat ingest selektif, bukan sumber kebenaran

soccerdata menyatukan Club Elo, ESPN, FBref, Football-Data.co.uk, Sofascore, SoFIFA, Understat, dan WhoScored ke DataFrame pandas.

Masalahnya bukan kualitas library, melainkan hak dan stabilitas sumber:

- FBref kehilangan data advanced/Opta termasuk xG pada Januari 2026.
- Understat tidak punya API/licence terbuka dan robots.txt-nya menutup automated agent.
- ClubElo API dilaporkan bermasalah/berpindah ke autentikasi pada 2026.
- Scraper akan rusak ketika situs berubah.

Keputusan: soccerdata hanya boleh dipakai untuk sumber yang terms-nya jelas dan aksesnya sah. Tidak ada scrape Understat/FBref yang melanggar robots/terms hanya karena library-nya tersedia.

Sumber: https://github.com/probberechts/soccerdata/blob/HEAD/docs/datasources/index.rst

### 4. kloppy dan socceraction — lapisan event, tahap lanjut

kloppy menstandardisasi event/tracking data dari banyak provider. socceraction mengubah event stream menjadi SPADL serta menghitung xT, VAEP, dan Atomic-VAEP.

Keduanya bagus untuk riset event-level, tetapi bukan jalan pintas menuju edge pertandingan:

- Data event gratis yang lengkap untuk lima liga top saat ini tidak tersedia secara terbuka.
- StatsBomb open data hanya kompetisi/musim terpilih dan wajib atribusi.
- socceraction menyatakan tidak dikembangkan aktif.
- Fitur event harus membuktikan nilai tambah di atas Elo, squad value, xG sederhana, dan pasar.

Keputusan: simpan sebagai tahap riset event, bukan fondasi pipeline pertama.

Sumber kloppy: https://github.com/PySport/kloppy  
Sumber socceraction: https://github.com/ML-KULeuven/socceraction

### 5. footBayes — riset Bayesian dinamis

footBayes menyediakan double Poisson, bivariate Poisson, Dixon–Coles, negative binomial, Skellam, dan model Bayesian dinamis dengan Stan. Riset weighted dynamic model menunjukkan perbaikan Brier/RPS dibanding beberapa model dinamis lain pada Bundesliga, Premier League, dan La Liga.

Kekurangan untuk tahap sekarang:

- Stack R + Stan lebih berat.
- MCMC walk-forward untuk banyak liga dan banyak cutoff mahal.
- Perbaikan melawan model lain belum berarti mengalahkan closing market.

Keputusan: kandidat tahap lanjut sesudah Dixon–Coles MLE dan Bayesian penaltyblog diukur.

Sumber: https://cran.r-project.org/web/packages/footBayes/refman/footBayes.html  
Riset dinamis: https://academic.oup.com/jrsssc/advance-article/doi/10.1093/jrsssc/qlag032/8704597

### 6. Repo pipeline ML developer — pola diambil, klaim tidak ditelan

Beberapa repo publik menggabungkan Elo, Dixon–Coles, XGBoost/LightGBM, fitur form, cedera, sentiment, odds API, dan dashboard. Pola yang berguna:

- fitur hanya dari pertandingan sebelum kickoff;
- split kronologis, bukan random;
- kalibrasi isotonic/Platt;
- ledger prediksi dibekukan sebelum pertandingan;
- ablation per kelompok fitur;
- benchmark selalu closing market;
- hasil negatif dipublikasikan, bukan disembunyikan.

Alasan tidak mengambil repo utuh:

- banyak yang memakai odds sebagai fitur lalu mengklaim mengalahkan pasar;
- sentiment/news dan cedera sering tidak punya timestamp historis yang dapat diaudit;
- hyperparameter dan threshold sering dipilih sesudah melihat test set;
- lisensi, tests, dan maintenance tidak konsisten;
- dashboard tidak menambah kualitas probabilitas.

Contoh pola audit yang baik: https://github.com/zakariae-boui/football-prediction-ml/blob/HEAD/README.md

### 7. PitchQuant — gate LLM diambil, domainnya tidak

PitchQuant memakai LLM sebagai runtime yang mengikuti checklist dan script deterministik, dengan klaim ratusan gate dan backtest besar. Ide yang layak diadopsi adalah pemisahan tegas:

- script menghitung angka;
- LLM tidak mengarang probabilitas;
- setiap klaim harus punya bukti yang dapat diperiksa mesin;
- hasil negatif EV parlay diakui.

Domain, bobot, dan klaim backtest-nya tidak diimpor tanpa reproduksi independen.

Sumber: https://github.com/meng-coolman/pitchquant/blob/HEAD/README.md

## Sumber data: yang dipakai dan yang ditolak

### Dipakai tahap pertama

- **football-data.co.uk:** hasil, statistik dasar, odds pre-closing/closing 1X2, over/under, dan Asian handicap. Hanya penggunaan pribadi/nonkomersial; raw data tidak didistribusikan ulang.
- **Transfermarkt historical squad values:** sinyal kekuatan skuad dan pemain baru sebelum terlihat dari hasil. Nilai harus as-of sebelum pertandingan dan dinormalisasi per liga/musim.
- **StatsBomb open data:** riset event/xG pada kompetisi terpilih, dengan atribusi dan user agreement.
- **The Odds API free tier:** snapshot masa depan untuk paper-trading bila kuota cukup; historical odds adalah fitur berbayar.

### Ditolak atau ditunda

- **Understat scrape otomatis:** robots.txt menutup automated agent dan tidak ada licence terbuka.
- **FBref advanced/xG:** data advanced sudah dihapus pada 2026 dan scraping sistematis dibatasi.
- **IMPECT open data untuk tujuan betting:** terms-nya secara eksplisit melarang penggunaan data/model turunan untuk sports betting, termasuk personal betting. Dataset ini dikeluarkan dari pipeline parlay.
- **ClubElo sebagai dependensi utama:** API dilaporkan tidak stabil/berautentikasi; Elo dihitung sendiri.
- **Twitter/X dan tipster:** survivorship bias dan tidak ada ledger lengkap.

Sumber perbandingan data gratis: https://www.football-charts.com/free-football-data  
Sumber IMPECT: https://github.com/ImpectAPI/open-data

## Arsitektur pipeline Muse

```text
Sumber sah + timestamp
        │
        ▼
Ingest + cache + hash file
        │
        ▼
Canonical match schema + team ID mapping
        │
        ├── Odds snapshots ──> devig power/Shin ──> market baseline
        ├── Results/goals ───> Elo/Pi + Poisson/Dixon-Coles
        ├── Squad value ─────> prior kekuatan tim
        ├── xG/event sah ────> fitur performa proses
        └── Lineup/availability as-of ──> penyesuaian terbatas
        │
        ▼
Walk-forward harness
  - train cutoff < prediction time
  - fitur shift/as-of
  - leakage tests
  - refit terjadwal
        │
        ▼
Kalibrasi + blend weight dari masa lalu saja
        │
        ▼
Frozen paper ledger
  - probabilitas model
  - probabilitas pasar
  - odds snapshot
  - closing odds
  - CLV
  - hasil
        │
        ▼
Audit: log loss, Brier, RPS, kalibrasi, CLV, ablation
```

## Tangga model yang harus dibuktikan berurutan

1. **Market baseline:** closing odds devig power/Shin.
2. **Elo/Pi:** rating transparan.
3. **Poisson:** attack/defence + home advantage.
4. **Dixon–Coles:** koreksi skor rendah + time decay.
5. **Bayesian/hierarchical Dixon–Coles:** ketidakpastian parameter dan shrinkage.
6. **Squad-value prior:** terutama awal musim dan tim promosi.
7. **xG process features:** rolling opponent-adjusted xG for/against dari sumber sah.
8. **Lineup availability:** nilai pemain yang benar-benar tersedia, bukan sekadar daftar cedera.
9. **Gradient boosting residual:** hanya sesudah fitur as-of stabil; regularisasi kuat dan kalibrasi terpisah.
10. **Blend dengan pasar:** bobot dipilih dari periode validasi sebelumnya. Bila bobot model optimal nol, putusannya model tidak menambah informasi.

Setiap tahap harus mengalahkan tahap sebelumnya secara out-of-sample atau dibuang. Kompleksitas tidak mendapat poin.

## Prioritas fitur berdasarkan bukti

1. **Kekuatan tim:** Elo/attack-defence dan squad value.
2. **Proses peluang:** xG for/against yang disesuaikan lawan dan game state.
3. **Ketersediaan pemain:** menit, nilai, dan peran pemain yang absen/bermain.
4. **Jadwal:** rest dan travel hanya efek kecil; jangan diberi bobot besar tanpa ablation.
5. **Form hasil terakhir:** sebagian besar sudah tercermin di rating dan xG.
6. **Head-to-head:** umumnya noise.
7. **Sentiment berita:** paling rawan leakage dan timestamp palsu; prioritas terakhir.

## Gate anti-backtest-palsu

- Semua fitur mempunyai `known_at` timestamp.
- Odds yang dipakai sebagai fitur harus tersedia sebelum titik keputusan; closing odds tidak boleh menjadi fitur untuk prediksi pre-closing.
- Rolling feature memakai `shift(1)` atau cutoff as-of yang setara.
- Hyperparameter dipilih di validation period, test period tidak disentuh berulang kali.
- Team mapping dan squad value tidak memakai informasi masa depan.
- Prediksi paper-trading dibekukan dan di-hash sebelum kickoff.
- Semua kandidat yang ditolak juga dicatat agar denominator tidak hilang.
- Hasil dilaporkan per liga, musim, dan bin probabilitas.
- ROI tidak dilaporkan tanpa CLV, kalibrasi, jumlah sampel, dan interval kepercayaan.
- Bila model kalah dari pasar, hasil negatif itu adalah hasil resmi.

## Status implementasi Muse

- Baseline pasar dan Elo selesai pada 8.908 pertandingan.
- penaltyblog 1.13.2 dipilih dan terpasang sebagai library inti di virtual environment lokal simulasi.
- Walk-forward Poisson vs Dixon–Coles vs closing market selesai: 6.967 pertandingan pada subset yang sama, 5 Agustus 2022–24 Mei 2026, refit per liga tiap 30 hari, training window tiga tahun, time decay ξ=0,0018.
- Hermes belum dilibatkan.
- Belum ada edge yang terbukti.

### Hasil walk-forward terukur

| Model | Log loss | Brier | RPS | Akurasi argmax |
|---|---:|---:|---:|---:|
| Poisson | 0,99492 | 0,59334 | 0,20304 | 52,29% |
| Dixon–Coles | 0,99476 | 0,59317 | 0,20300 | 52,26% |
| Closing Avg, devig Shin | 0,96532 | 0,57406 | 0,19398 | 54,57% |
| Closing Avg, devig power | 0,96521 | 0,57400 | 0,19394 | 54,57% |
| Blend diagnostik 75% pasar + 25% Dixon–Coles | 0,96885 | 0,57623 | 0,19505 | 54,01% |
| Blend diagnostik 50% pasar + 50% Dixon–Coles | 0,97480 | 0,58014 | 0,19690 | 53,32% |

Dixon–Coles hanya memperbaiki log loss Poisson sebesar sekitar 0,00016. Pasar closing masih unggul sekitar 0,0295 log loss dari Dixon–Coles, dan mencampur Dixon–Coles ke pasar memperburuk pasar. Artinya model gol historis saja tidak membawa informasi tambahan yang berguna di atas closing odds pada implementasi ini.

Sebanyak 131 prediksi memakai base rate karena salah satu tim tidak ada dalam training window liga, umumnya tim promosi. Itu bukan disembunyikan: kelemahan ini justru menunjukkan prior squad value atau data divisi bawah diperlukan sebelum model layak dibandingkan lebih jauh. Angka tersebut tidak menjelaskan seluruh selisih dari pasar.

Kesimpulan sapuan: yang terbaik bukan repo dengan dashboard paling ramai atau klaim ROI paling besar. Yang terbaik adalah library statistik terawat, data yang sah, harness anti-leakage, dan keberanian membuang model yang kalah dari pasar.
