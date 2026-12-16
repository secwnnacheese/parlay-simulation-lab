# Riset Semua Olahraga — Scope Diperluas

Tanggal: 16 Desember 2026  
Mode: riset dan simulasi/paper-trading semua olahraga. Bukan rekomendasi bet nyata, bukan copy tipster, bukan akses akun taruhan.

Atribusi data tenis: Valuebetennis, Tennis results and odds since 2021, https://www.valuebetennis.com/en/donnees.htm (CC BY 4.0).

## Prinsip lintas olahraga

Scope tidak dibatasi sepak bola. Tetapi "chance menang gede" tidak sama dengan profit di olahraga mana pun:

- Tenis: favorit menang 68,9% pada data terukur Muse, ROI flat favorit tetap -3,62%.
- UFC: literatur/audit publik menemukan favorit menang sekitar 67%, return rata-rata tetap negatif.
- Sepak bola: pilihan teratas pasar hanya menang sekitar 54,6% karena ada hasil seri, ROI tetap negatif.

Yang menentukan tetap sama: probabilitas asli vs probabilitas yang terkandung di odds, sesudah margin.

## Margin pasar per olahraga

Pengukuran sekunder besar atas pasar head-to-head dua hasil, Juli–September 2026, melaporkan margin rata-rata:

| Olahraga | Margin |
|---|---:|
| Baseball MLB | 4,34% |
| Basket NBA | 4,62% |
| College football | 4,64% |
| American football NFL | 4,69% |
| Hoki es NHL | 4,72% |
| Basket WNBA | 5,42% |
| Tenis ATP | 5,55% |
| Tenis WTA | 5,61% |

Sumber sekunder: https://betbetter.world/studies/state-of-the-vig-2026 — angka ini temuan pihak lain, bukan pengukuran Muse, dan hanya satu kuartal.

Pengukuran Muse sendiri pada closing odds Pinnacle tenis menunjukkan margin sangat tergantung level turnamen: Main tour 3,22%, Masters 3,11%, Grand Slam 3,35%, Challenger 5,33%, ITF 6,15%. Level tertinggi jauh lebih murah daripada level bawah. Pola yang sama terlihat di sepak bola: Asian handicap liga top 4,24%.

Esports menurut beberapa audit sekunder bermargin lebih tinggi, sekitar 5,8–8,2% di sportsbook umum. Itu membuatnya prioritas rendah kecuali ada data dan model yang sangat kuat.

## Tenis: hasil terukur Muse

Data Valuebetennis CC BY 4.0: 484.292 pertandingan singel ATP/WTA/ITF/Challenger sejak 2021; 190.580 di antaranya punya closing odds lengkap.

| Kategori | n | Favorit menang | Overround closing | ROI favorit | ROI underdog |
|---|---:|---:|---:|---:|---:|
| Grand Slam | 8.597 | 70,27% | 3,35% | -2,23% | -8,89% |
| Main tour | 16.774 | 67,40% | 3,22% | -2,77% | -6,95% |
| Masters | 9.120 | 66,40% | 3,11% | -4,15% | -2,40% |
| Challenger | 82.925 | 67,58% | 5,33% | -3,72% | -9,81% |
| ITF | 72.664 | 70,84% | 6,15% | -3,78% | -13,05% |
| Semua | 190.580 | 68,87% | 5,26% | -3,62% | -10,40% |

Favourite-longshot bias di tenis sangat jelas: underdog jauh lebih mahal daripada favorit.

Elo walk-forward Muse, subset sama 151.160 pertandingan sejak 2023:

| Model | Log loss | Brier | Akurasi |
|---|---:|---:|---:|
| Elo | 0,63533 | 0,22262 | 63,59% |
| Elo blend permukaan | 0,63985 | 0,22458 | 63,27% |
| Opening market | 0,59282 | 0,20405 | 67,96% |
| **Closing market** | **0,58971** | **0,20278** | **68,25%** |
| Blend 75% pasar + 25% Elo permukaan | 0,59298 | 0,20392 | 68,12% |

Elo sederhana dan blend permukaan versi ini kalah jauh dari pasar di semua kategori. Pasar tenis level atas sangat efisien. Model tenis berikutnya harus memakai serve/return rating dan struktur poin-game-set, bukan Elo polos.

## Efisiensi pasar lintas olahraga

- Studi 140 ribu lebih pertandingan Amerika Utara menemukan inefisiensi statistik di football profesional/kampus, basket kampus, dan MLB, tetapi tidak signifikan di NBA/NHL; inefisiensinya kecil dan sulit dieksploitasi profitabel.
- Riset margin Hegarty & Whelan menunjukkan kerugian rata-rata lebih besar daripada hitungan overround konvensional karena margin lebih tinggi di longshot, dengan bukti sepak bola dan tenis.
- Audit UFC besar menemukan probabilitas ternormalisasi pasar terkalibrasi baik; return rata-rata tetap negatif sekitar -5,82% pada satu sampel akademik.
- Klaim mispricing tenis dari "buzz" Wikipedia sebagian besar runtuh sesudah koreksi data dan tidak bertahan sesudah 2020.

Kesimpulan literatur: inefisiensi kecil mungkin ada di beberapa pasar, tetapi margin memakannya. Tidak ada olahraga yang terbukti jadi jalan pintas.

## Data sah per olahraga

| Olahraga | Jalur data yang masuk akal | Catatan |
|---|---|---|
| Sepak bola | football-data.co.uk penggunaan pribadi | Sudah dipakai, jangan redistribusi |
| Tenis | Valuebetennis CC BY 4.0; Sackmann CC BY-NC-SA | Sudah dipakai; tennis-data.co.uk terms-nya membatasi bot/AI |
| Basket/NFL/MLB/NHL | Sample CC BY Odds-API.io; nflverse; Retrosheet; Sports Reference | Odds historis lengkap umumnya berbayar |
| MMA/UFC | Dataset hasil terbuka; odds historis terbatas | Perlu audit lisensi sebelum unduh massal |
| Esports | Dataset terbuka terbatas | Margin tinggi, roster/patch berubah cepat |

Tidak ada pembelian data/API tanpa persetujuan pemilik proyek.

## Prioritas riset berikutnya

1. **Tenis Main tour/Masters/Grand Slam** — margin terukur terendah, data CC BY besar, model serve/return belum dicoba.
2. **Sepak bola Asian handicap liga top** — margin 4,24%, pipeline sudah matang.
3. **MLB/NBA/NFL/NHL** — margin sekunder rendah, tetapi odds historis sah yang lengkap adalah hambatan utama; mulai dari sample CC BY.
4. **MMA/UFC** — favorit terkalibrasi, sampel lebih kecil, model matchup belum diuji.
5. **Esports dan level bawah semua olahraga** — margin tinggi, prioritas terakhir.

Setiap olahraga masuk loop yang sama: baseline pasar, model walk-forward, ablation, audit kalibrasi/CI, paper ledger, gate promosi. Yang tidak mengalahkan closing market dibuang, sepopuler apa pun olahraganya.
