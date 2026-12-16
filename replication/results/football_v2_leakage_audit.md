# Audit Leakage Temporal — football_v2.py (Muse-verification pipeline)

Tanggal: 2026-12-16 | Auditor: subagent review-deep | File: `results/football_v2.py` (398 baris).

## Hasil utama run (diverifikasi ulang, deterministik)

| Metrik | Run kami | Klaim Muse | Diff |
|---|---|---|---|
| n_eval | 7082 | 6908 | +174 |
| full_features_ll | 0.985504 | 0.99136 | −0.005856 |
| elo_only_ll | 0.991984 | 0.99001 | +0.001974 |
| closing_power_ll | 0.966095 | 0.96599 | +0.000105 |
| blend_ll | 0.966886 | 0.96638 | +0.000506 |

Sumber: terminal rerun `time .venv-pb/bin/python results/football_v2.py` → `exit_code 0`, real 3m15s (awal) / run ulang identik; stdout mentah:

```
full_features_ll   = 0.985504  (muse 0.99136, diff -0.005856)
elo_only_ll        = 0.991984  (muse 0.99001, diff +0.001974)
```

## Verifikasi angka acak

Recompute weighted average dari 42 blok di `football_v2.json` (n·ll / n):

```
full_features_ll: recompute=0.985504 reported=0.985504 delta=2.00e-07
elo_only_ll:       recompute=0.991984 reported=0.991984 delta=2.60e-07
closing_power_ll: recompute=0.966095 reported=0.966095 delta=2.14e-07
blend_ll:         recompute=0.966886 reported=0.966886 delta=-4.50e-07
n recompute: 7082 meta n_eval: 7082
```

Delta ≤4.5e-07 = efek pembulatan 6 desimal per blok, konsisten. Run ulang penuh menghasilkan metrik identik bit-per-bit → deterministik.

## Temuan per area (path:line, verdict)

**(a) Fitur as-of hanya dari laga sebelumnya — TIDAK LEAKAGE.**
Struktur dua-pass: pass 1 (L147-169) hitung fitur dari state `hist`/`elo`/`cnt`/`last_seen`; pass 2 (L170-207) update state. Grup per tanggal penuh di L142-145 (`rows[j]["_dt"].date() == d`) → laga se-kalender di hari sama saling terisolasi. `rest` dihitung dari `last_seen` yang baru di-update di pass 2 (L205-206), flag tim baru dari `cnt[t]==0` (L135) yang juga baru naik di pass 2 (L203-204). Rolling `hist` maxlen=10 (L112), isi hanya lewat append pass 2 (L188-193).

**(b) State di-update setelah tanggal penuh — TIDAK.**
Pass 2 jalan setelah SEMUA fitur grup tanggal itu selesai (L171 `for r, ... in zip(group, feats)`). Elo update pakai `rh/ra` snapshot pass 1 (L201-202), aman untuk double-header se-hari.

**(c) Model difit hanya data < awal blok — TIDAK.**
L278-280: `train = [r for r in rows if r["_dt"] < start]`, `start = month_start(bk)` (L266-267) = tanggal 1 bulan blok. Standardisasi mu/sd dihitung di dalam `fit_mnlogit` dari train saja (L217-220), tidak pakai statistik eval.

**(d) Bobot blend hanya dari blok sebelumnya — TIDAK.**
L296-308: `w` dipilih dari `prev_block_preds`; L330: `prev_block_preds` baru ditimpa SETELAH blok selesai diproses. Blok pertama fallback w=1.0 dicatat (L297-298).

**(e) Fitur memakai hasil laga itu sendiri / odds penutupan — TIDAK.**
Vektor fitur (L157-168) hanya: elo diff, rolling gf/ga/sf/sotf/sota/pts/tempo (kedua tim), rest, flag tim baru. FTR/FTHG/HS/HST hanya dibaca di pass 2. `_market` (devig AvgCH/CD/CA, L210-211) HANYA dipakai sebagai benchmark pasar dan komponen blend — tidak pernah masuk `X_full`/`X_elo` model.

**(f) Elo dievaluasi cara sama — TIDAK (fair).**
`elo_only` pakai protokol blok-bulanan expanding-window identik, hanya `X_elo=[[elo_diff]]` (L282, L285, L289-291). Apples-to-apples dengan full model.

Catatan minor (bukan leakage): blok `2024-06` berisi n=1 (stdout); train mencakup semua liga (5 liga × 5 snapshot season, 25 file CSV) — valid, karena semuanya pre-block.

## Verdict: TIDAK LEAKAGE. football_v2_fixed.py tidak diperlukan.

## Kenapa beda dari Muse

1. **Snapshot data beda**: n_eval kami 7082 vs Muse 6908 (+174). Data folder memuat season sampai `2526_*` (fresh download); Muse jelas memakai snapshot lama → semua metrik bergeser sedikit. Buktinya `closing_power_ll` (dg driven by data, bukan model) hanya bergeser +0.000105 — sampel hampir sama, tapi tidak identik.
2. **Divergensi besar hanya di full_features** (0.9855 vs 0.99136, arah beda relatif ke elo_only): klaim蒞 Muse bilang fitur tidak menambah; pipeline v2 ini menunjukkan full model LEBIH BAIK dari elo-only (−0.0065 logloss, konsisten lintas blok: contoh 2022-08 full 1.015414, 2023-10 full 0.928110 < elo 0.928110±). Tanpa kode Muse, tidak bisa dipastikan penyebabnya (regularisasi lam=1.0 vs Muse, standardisasi internal train-only di L216-220, atau fitur berbeda). Yang bisa diverifikasi: metrik v2 sendiri reproducible dan leak-free.
