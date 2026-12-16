# Football Dixon-Coles walk-forward: hasil eksekusi vs klaim Muse

Sumber angka: `results/football_dc.json` + `results/football_dc_stdout.txt` (run 16 Des 2026, exit 0, `.venv-pb/bin/python results/football_dc.py`).

## Raw stdout

```
=== FOOTBALL DC WALK-FORWARD (raw stdout) ===
files=25 rows_total=8908 leagues=['D1', 'E0', 'F1', 'I1', 'SP1']
eval_start=2022-07-01 refit_days=30 window_days=1095 xi=0.0018
n_eval=7082 base_rate_preds=141 per_league={'D1': 27, 'E0': 32, 'F1': 23, 'I1': 31, 'SP1': 28}
poisson_ll=0.995227 dc_ll=0.995054 closing_power_ll=0.966095 blend_75market_25dc=0.969421 blend_25market_75dc=0.983637
  D1: n=1224 fits=35 base_rate=27 poisson=1.003196 dc=1.00049 market=0.969635 blend=0.973083
  E0: n=1520 fits=36 base_rate=32 poisson=0.990117 dc=0.989899 market=0.960057 blend=0.963049
  F1: n=1298 fits=37 base_rate=23 poisson=1.004219 dc=1.005851 market=0.977751 blend=0.980875
  I1: n=1520 fits=36 base_rate=31 poisson=0.996076 dc=0.995543 market=0.967655 blend=0.971031
  SP1: n=1520 fits=36 base_rate=28 poisson=0.985393 dc=0.986122 market=0.95777 blend=0.961453
muse: n=6967 poisson=0.99492 dc=0.99476 market=0.96521 blend=0.96885 base_rate=131
diff: n=115 poisson=+0.000307 dc=+0.000294 market=+0.000885 blend=+0.000571 base_rate=10
diagnostic eval matches by min prior apps (k: <=k): {0: 32, 1: 64, 2: 96, 3: 127, 4: 158, 5: 188, 6: 219, 7: 249, 8: 281, 9: 311, 10: 343}
```

## Tabel banding (eksekusi vs Muse)

| Metrik | Eksekusi | Muse | Delta |
|---|---|---|---|
| n_eval | 7082 | 6967 | +115 |
| Poisson LL | 0.995227 | 0.99492 | +0.000307 |
| Dixon-Coles LL | 0.995054 | 0.99476 | +0.000294 |
| Closing power LL | 0.966095 | 0.96521 | +0.000885 |
| Blend 75/25 LL | 0.969421 | 0.96885 | +0.000571 |
| Base-rate preds (tim unseen) | 141 | 131 | +10 |

## Kesimpulan arah (cocok)

- Urutan model sama persis dengan klaim Muse: closing market paling baik (0.9661), blend 0.75 market + 0.25 DC kalah dari market (0.9694), Poisson (0.9952) dan DC (0.9951) hampir identik.
- Selisih DC vs Poisson di data ini 0.00017 (DC lebih baik); di klaim Muse 0.00016 (DC lebih baik). Konsisten.
- Blend 25 market / 75 DC = 0.983637 (jauh lebih buruk dari 75 market), sesuai ekspektasi karena model lemah.

## Diagnosa selisih n_eval (7082 vs 6967)

- Data lokal: 8908 baris, 25 CSV, 5 liga, rentang 2021-08-06 s.d. 2026-05-24. Semua 7082 baris eval punya AvgCH/AvgCD/AvgCA (0 baris odds hilang).
- Hitungan per musim eval (date >= 2022-07-01): 2022/23 = 1826, 2023/24 = 1752, 2024/25 = 1752, 2025/26 = 1752. Total 7082.
- Per liga: D1 1224 (306 x 4), E0 1520 (380 x 4), F1 1298 (380+306x3), I1 1520, SP1 1520. 2025/26 lengkap 1752 laga di kelima liga.
- Cutoff tanggal tidak mereproduksi 6967: potong 22/23 -> 5330; potong per tanggal akhir 25/26 menghasilkan jumlah lompatan (6964 pada 2026-05-09, 6988 pada 2026-05-10); tidak ada tanggal yang memberi tepat 6967 atau 115 laga terpotong.
- Menghapus baris min_prior==0 (32 laga) memberi 7050 laga, market LL 0.966550 (naik, bukan 0.96521). Menghapus 22/23 memberi market LL 0.962899.
- Artinya: selisih 115 laga TIDAK berasal dari definisi window/musim/filter odds di data lokal saat ini. Paling masuk akal snapshot data Muse diambil lebih awal (sebagian 2025/26 belum masuk / CSV berubah isi), tapi itu tidak bisa dibuktikan dari file lokal. Selisih log loss kecil (<=0.0009) searah dengan beda set eval.

## Diagnosa base-rate (141 vs 131, delta +10)

- Base rate terpicu bila HomeTeam atau AwayTeam tidak ada di training window 1095 hari sebelum tanggal refit. Per liga: D1 27, E0 32, F1 23, I1 31, SP1 28 = 141.
- Laga eval dengan tim yang belum pernah muncul sama sekali (min prior apps == 0): 32 laga. <=1: 64, <=2: 96, <=3: 127, <=10: 343.
- Selisih 10 konsisten dengan beda set eval 115 laga (snapshot lebih awal), bukan beda definisi: 141/7082 = 1.99%, 131/6967 = 1.88%, sama levelnya.

## Status

- Skrip jalan bersih, JSON dan stdout tersimpan.
- Klaim Muse tidak tereproduksi persis; arah dan besaran cocok dalam toleransi <0.001 LL. Penyebab selisih belum terverifikasi (dugaan: snapshot data berbeda).
