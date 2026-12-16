# Parlay Simulation Lab

Riset dan simulasi/paper-trading probabilitas olahraga lintas cabang: sepak bola, tenis, dan berikutnya basket, American football, baseball, hoki es, MMA, esports.

Ini bukan sistem rekomendasi bet, bukan copy tipster, dan tidak terhubung ke akun taruhan mana pun. Tujuannya mengukur apakah model bisa mengalahkan closing market secara out-of-sample. Sampai 16 Desember 2026 jawabannya: **belum ada edge yang terbukti di olahraga mana pun**. Semua model yang diuji kalah dari closing market.

## Struktur

- `docs/` — laporan riset ringkas: protokol pematangan, baseline pasar, pipeline, audit Asian handicap, riset semua olahraga.
- `analysis/results/` — ringkasan output JSON terukur.
- `replication/results/` — ringkasan hasil reproduksi independen putaran 1-2, termasuk koreksi atas klaim analisis awal.

Repo publik ini versi ringkas. Script, parameter model detail, catatan internal, dan roadmap tool tidak dipublikasikan.

## Cara kerja

Loop pematangan: riset sumber primer, hipotesis terukur, script deterministik, walk-forward tanpa leakage, ablation, audit kalibrasi/interval kepercayaan/multiple-testing, retro, putusan simpan atau buang.

Gate promosi: model hanya disebut punya indikasi edge bila mengalahkan closing market out-of-sample (log loss, Brier, RPS), terkalibrasi, stabil antar-liga dan musim, dan CLV paper-trading positif meyakinkan di sampel besar.

## Data

Raw data tidak disertakan di repo.

- Sepak bola: football-data.co.uk, penggunaan pribadi, tidak didistribusikan ulang.
- Tenis: Valuebetennis, Tennis results and odds since 2021, https://www.valuebetennis.com/en/donnees.htm (CC BY 4.0, atribusi wajib).

## Temuan utama sejauh ini

- Margin per leg parlay terakumulasi; parlay panjang menghancurkan bankroll kecil.
- Closing market adalah estimator probabilitas terbaik yang terukur di sepak bola dan tenis.
- Elo, Dixon-Coles, dan fitur proses belum menambah informasi di atas pasar; bobot blend optimal menyusut ke nol.
- Asian handicap liga top adalah pasar sepak bola termurah yang terukur, tetap negatif secara historis.
- Favorit tenis menang 68,87% tetapi ROI flat tetap negatif; underdog jauh lebih mahal.
- Putaran 3–6 menutup jalur data historis closing: line shopping Asian handicap dan filter sharp-vs-soft pada Asian handicap, 1X2, dan over/under 2,5 semuanya tidak lolos gate out-of-sample.
- Putaran 7 berjalan live: snapshot odds forward bertimestamp dan paper ledger append-only untuk mengukur CLV kandidat yang di-preregistrasi. Ringkasannya di `docs/Ringkasan-Putaran-3-7-20261216.md`.
