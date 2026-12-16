# Pipeline Baru Analisis Parlay — Ambil Positifnya, Buang Sisanya

Tanggal: 16 Desember 2026  
Mode: riset dan simulasi/paper-trading. Bukan rekomendasi bet nyata, bukan copy tipster, bukan login/eksekusi 1xBet. Hermes belum dilibatkan.

## Prinsipnya

Betul, tidak ada yang 100%. Yang dicari bukan kepastian, tapi **estimasi probabilitas paling akurat**, lalu membandingkannya dengan harga. Dua hal ini beda:

- Pilihan dengan probabilitas menang terbesar hampir selalu favorit berat.
- Favorit berat tetap bisa merugikan karena odds-nya sudah dipotong margin.

Bukti dari baseline Muse sendiri: pilihan berprobabilitas fair 80–100% memang menang sekitar 84,8%, tetapi ROI flat historisnya tetap **-1,76%**. Jadi "kemungkinan paling gede" saja tidak cukup; yang menentukan adalah apakah probabilitas asli lebih besar daripada probabilitas yang terkandung di odds.

## Positif yang diambil dari tiap kandidat

| Sumber | Yang diambil | Yang dibuang |
|---|---|---|
| penaltyblog | Dixon–Coles/Poisson, devig power/Shin, metrik | Scraper tanpa cek terms |
| footbet | Rolling process features, walk-forward, berani lapor hasil negatif | Klaim xG tanpa reproduksi |
| Repo ML developer | Split kronologis, ablation per fitur, kalibrasi | Odds jadi fitur, tuning di test set, dashboard |
| PitchQuant | Gate deterministik, angka hanya dari script | Bobot/klaim backtest domain lain |
| footBayes | Jalur Bayesian dinamis tahap lanjut | Stack berat sebelum terbukti perlu |
| soccerdata | Ide ingest terstandar | Scrape Understat/FBref yang melanggar robots/terms |

## Pipeline baru yang dibangun dan diuji

Script: `~/workspace/parlay-simulation/pipeline_v2.py`

1. Data 8.908 pertandingan lima liga top Eropa, 2021/22–2025/26.
2. Fitur as-of per tim, hanya dari pertandingan sebelumnya:
   - Elo dengan home advantage dan regresi antar-musim;
   - gol for/against rolling 10 laga;
   - shots dan shots-on-target for/against rolling (proxy proses/xG dari sumber yang sama dan sah);
   - poin per laga, tempo gol, selisih hari istirahat;
   - flag tim baru/promosi.
3. Multinomial logistic regression, expanding window: latih 2.000 laga pertama, prediksi blok 250 laga, refit, ulangi. Tidak ada data masa depan di training.
4. Ablation: Elo saja vs fitur proses penuh.
5. Blend dengan closing market: bobot model per blok dipilih **hanya dari blok sebelumnya**, bukan dari hasil blok yang sedang dinilai.
6. Benchmark selalu closing odds rata-rata pasar yang di-devig metode power.
7. Pasar turunan diukur sekalian: over/under 2,5 dan Asian handicap, termasuk settlement push/half-win/half-loss.

## Hasil terukur

Subset sama: **6.908 pertandingan**, 29 Agustus 2022–24 Mei 2026.

| Model | Log loss | Brier | RPS | Akurasi argmax |
|---|---:|---:|---:|---:|
| Elo saja | 0,99001 | 0,59042 | 0,20157 | 52,42% |
| Fitur proses penuh | 0,99136 | 0,59125 | 0,20191 | 52,58% |
| **Closing market (devig power)** | **0,96599** | **0,57445** | **0,19436** | **54,56%** |
| Blend pasar+Elo, bobot dari masa lalu | 0,96640 | 0,57472 | 0,19447 | 54,59% |
| Blend pasar+fitur penuh, bobot dari masa lalu | 0,96638 | 0,57473 | 0,19449 | 54,65% |

Temuan jujurnya:

- Fitur shots/SOT rolling **tidak membantu** di implementasi ini; log loss-nya lebih buruk dari Elo saja. Akurasi argmax naik sedikit, tapi kualitas probabilitasnya turun. Yang dipakai adalah kualitas probabilitas, bukan tebakan pemenang.
- Bobot blend yang dipilih dari masa lalu menyusut ke **nol** pada hampir semua blok sesudah blok-blok awal. Artinya sistem sendiri belajar bahwa model belum menambah informasi di atas pasar.
- Estimator probabilitas terbaik yang terbukti sejauh ini adalah **closing market yang di-devig**, bukan model buatan Muse.

## Pasar turunan

| Pasar | Overround closing | ROI flat historis |
|---|---:|---:|
| 1X2 | 4,73% | -6,43% bila semua pilihan dibet |
| Over/under 2,5 | 5,15% | Over -4,26%, Under -6,43% |
| Asian handicap | 4,24% | Home -5,48%, Away -1,51% |

Asian handicap memang pasar termurah dari tiga ini, sesuai riset margin. Tetapi murah bukan berarti +EV: semua sisi tetap negatif secara historis pada odds rata-rata. Selisih ROI home vs away di Asian handicap menarik untuk diteliti lebih lanjut, tetapi belum boleh disebut edge sebelum diuji per garis handicap, per liga, dan dengan interval kepercayaan.

## Putusan

Pipeline barunya sudah jadi dan teruji. Hasilnya bukan "mesin profit", melainkan alat ukur yang jujur:

1. Probabilitas paling akurat saat ini datang dari closing market.
2. Model gol (Dixon–Coles), Elo, dan fitur proses belum mengalahkan pasar.
3. Belum ada edge yang terbukti, jadi belum ada dasar probabilitas untuk parlay simulasi yang +EV.
4. Celah berikutnya yang paling masuk akal, berurutan:
   - squad value point-in-time yang sah, terutama untuk tim promosi;
   - xG asli dari sumber berlisensi jelas, bukan proxy shots;
   - ketersediaan/lineup pemain dengan timestamp ketat;
   - Bayesian/hierarchical Dixon–Coles;
   - audit Asian handicap per garis dan liga.

Setiap tahap harus mengalahkan closing market secara out-of-sample atau dibuang. Itu cara mendapatkan kemungkinan paling besar yang sebenarnya: bukan memilih yang paling sering menang, tapi tahu persis kapan harga pasar salah — dan berani bilang "belum ketemu" selama buktinya belum ada.
