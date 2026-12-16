# Simulasi Parlay — Muse vs Hermes

Tanggal: 16 Desember 2026  
Mode: **paper-trading / simulasi edukasi saja**. Bukan rekomendasi bet, bukan copy tipster, bukan eksekusi di 1xBet.

## Pertanyaan

Dari beberapa pola parlay, mana yang paling oke bila bankroll awal Rp80.000 dan target aktivitasnya sampai 300 tiket (setara 10 tiket/hari selama 30 hari)?

## Asumsi Muse

- Setiap leg odds desimal 1,90.
- Skenario tanpa edge: probabilitas asli tiap leg 50%. Ini setara margin bandar 5% per leg.
- Skenario hipotetis ada edge: probabilitas asli tiap leg 55% pada odds 1,90. Ini **belum terbukti** dimiliki siapa pun dalam kasus ini; hanya untuk menguji apakah parlay panjang tetap masuk akal bila edge benar-benar ada.
- Monte Carlo 20.000 jalur per strategi, seed tetap.
- Berhenti bila bankroll tidak cukup untuk stake berikutnya.
- Metrik utama: median bankroll akhir, peluang ruin, peluang profit, dan EV per tiket. Mean tidak dijadikan patokan karena ditarik kemenangan langka yang sangat besar.

## Hasil tanpa edge — stake Rp8.000/tiket

| Strategi | Peluang menang tiket | Odds gabungan | EV/tiket | Median akhir | Ruin | Peluang profit |
|---|---:|---:|---:|---:|---:|---:|
| Single | 50,0% | 1,90 | -Rp400 | Rp4.800 | 82,5% | 13,5% |
| Parlay 2 leg | 25,0% | 3,61 | -Rp780 | Rp4.720 | 93,3% | 5,5% |
| Parlay 3 leg | 12,5% | 6,86 | -Rp1.141 | Rp3.696 | 95,8% | 4,0% |
| Parlay 5 leg | 3,125% | 24,76 | -Rp1.810 | Rp0 | 97,2% | 2,5% |
| Parlay 10 leg | 0,098% | 613,11 | -Rp3.210 | Rp0 | 99,0% | 1,0% |
| Favorit 3 leg @1,30, p=75% | 42,2% | 2,20 | -Rp585 | Rp4.872 | 90,7% | 7,0% |
| Favorit 5 leg @1,30, p=75% | 23,7% | 3,71 | -Rp951 | Rp4.517 | 95,4% | 4,0% |

Catatan: stake Rp8.000 adalah 10% bankroll. Itu terlalu besar untuk 300 tiket, sehingga ruin tinggi bahkan pada single.

## Pengaruh ukuran stake — tanpa edge, 300 tiket

| Strategi | Stake | Median akhir | Ruin | Peluang profit | EV/tiket |
|---|---:|---:|---:|---:|---:|
| Single | Rp800 | Rp68.000 | 0,0% | 18,9% | -Rp40 |
| Single | Rp2.000 | Rp50.000 | 10,5% | 19,6% | -Rp100 |
| Single | Rp8.000 | Rp4.800 | 82,6% | 13,3% | -Rp400 |
| Parlay 2 leg | Rp800 | Rp56.600 | 0,6% | 13,2% | -Rp78 |
| Parlay 2 leg | Rp2.000 | Rp7.060 | 48,8% | 12,9% | -Rp195 |
| Parlay 2 leg | Rp8.000 | Rp4.720 | 93,2% | 5,7% | -Rp780 |
| Parlay 3 leg | Rp800 | Rp43.026 | 10,4% | 14,9% | -Rp114 |
| Parlay 3 leg | Rp2.000 | Rp1.436 | 70,2% | 13,6% | -Rp285 |
| Parlay 3 leg | Rp8.000 | Rp3.800 | 95,8% | 3,9% | -Rp1.141 |
| Parlay 5 leg | Rp800 | Rp18.279 | 49,3% | 15,0% | -Rp181 |
| Parlay 5 leg | Rp2.000 | Rp1.044 | 85,3% | 9,4% | -Rp452 |
| Parlay 5 leg | Rp8.000 | Rp0 | 97,2% | 2,4% | -Rp1.810 |

Stake kecil tidak mengubah EV menjadi positif. Stake kecil hanya memperlambat kehancuran dan menurunkan varians.

## Hasil hipotetis bila edge 55% benar-benar ada

| Strategi | Stake | Median akhir | Ruin | Peluang profit | EV/tiket |
|---|---:|---:|---:|---:|---:|
| Single | Rp800 | Rp90.800 | 0,0% | 80,4% | +Rp36 |
| Single | Rp2.000 | Rp107.000 | 0,1% | 80,8% | +Rp90 |
| Single | Rp8.000 | Rp172.800 | 31,5% | 65,4% | +Rp360 |
| Parlay 2 leg | Rp800 | Rp102.808 | 0,0% | 81,8% | +Rp74 |
| Parlay 2 leg | Rp2.000 | Rp137.020 | 3,0% | 81,8% | +Rp184 |
| Parlay 2 leg | Rp8.000 | Rp134.800 | 47,4% | 51,5% | +Rp736 |
| Parlay 3 leg | Rp800 | Rp114.360 | 0,1% | 83,9% | +Rp113 |
| Parlay 3 leg | Rp2.000 | Rp165.900 | 10,6% | 81,0% | +Rp282 |
| Parlay 3 leg | Rp8.000 | Rp6.872 | 60,7% | 39,0% | +Rp1.129 |
| Parlay 5 leg | Rp8.000 | Rp0 | 80,0% | 19,6% | +Rp1.969 |

Pelajaran pentingnya: EV positif saja tidak cukup. Parlay 3–5 leg dengan stake 10% bankroll tetap sering ruin karena variansnya brutal.

## Putusan Muse

Urutan paling oke secara matematis:

1. **Tidak bet / paper-trading** — satu-satunya yang EV-nya tidak negatif tanpa edge terbukti.
2. **Single** — kerugian harapan paling kecil.
3. **Parlay maksimal 2 leg** — hanya layak dibahas bila tiap leg terbukti +EV, tidak berkorelasi, dan stake kecil.
4. **Favorit 3 leg** — terasa aman karena sering menang, tetapi tetap EV negatif.
5. **Parlay 3 leg biasa** — margin dan varians mulai berat.
6. **Parlay 5–10 leg** — paling buruk untuk bankroll kecil; payout besar menutupi peluang menang yang sangat kecil.

Jadi jawaban jujurnya: **tidak ada pola parlay yang paling oke untuk dijadikan mesin profit tanpa edge yang terbukti**. Yang paling tidak buruk adalah single, lalu 2 leg. Rencana 10 tiket/hari @Rp8.000 dari bankroll Rp80.000 adalah kombinasi terburuk dari sisi turnover dan ukuran stake.

## Tugas verifikasi independen untuk Hermes

Hermes harus mengulang dari nol, bukan menyalin angka Muse:

1. Hitung EV analitik tiap strategi.
2. Jalankan Monte Carlo dengan seed berbeda dan minimal 50.000 jalur.
3. Uji sensitivitas margin 3%, 5%, dan 8%.
4. Uji stake 1%, 2,5%, dan 10% bankroll.
5. Laporkan median, ruin, peluang profit, drawdown maksimum, dan rata-rata tiket sebelum ruin.
6. Nyatakan eksplisit apakah hasil Hermes menguatkan atau membantah putusan Muse.
7. Dilarang memberi pilihan bet nyata, copy tipster, atau instruksi deposit/eksekusi di 1xBet.
