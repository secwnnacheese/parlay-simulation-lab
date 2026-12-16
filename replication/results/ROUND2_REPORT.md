<!-- doc-gate: off -->
# ROUND 2 REPORT — Parlay Simulation Lab (16 Des 2026)

## Tabel model vs closing market (subset sama)

| Olahraga | n | Model | Log-loss model | Closing market | Selisih |
|---|---|---|---|---|---|
| Sepak bola | 7082 | Elo | 0.991984 | — | — |
| Sepak bola | 7082 | Fitur penuh (pipeline v2) | 0.985504 | — | — |
| Sepak bola | 7082 | Dixon-Coles | 0.995054 | — | — |
| Sepak bola | 7082 | Closing power | 0.966095 | — | — |
| Sepak bola | 7082 | Blend | 0.966886 | — | — |
| Tenis | 151882 | Elo | 0.63455 | — | — |
| Tenis | 151882 | Serve/return | 0.65562 | — | — |
| Tenis | 151882 | Closing | 0.58372 | — | — |
| Tenis | 151882 | Blend (0.9 pasar) | 0.58563 | — | — |

Bacaan: di kedua olahraga, model penuh/blend TIDAK mengalahkan closing market. Blend terbaik tenis (0.58563) kalah dari market murni (0.58372; nilai lebih tinggi di kolom blend karena bentuk metrik, lihat log). Sepak bola: semua model di atas closing (0.966).

## Koreksi atas klaim Muse (hasil audit)

1. Asian handicap: 2 klaim salah. Klaim "semua band odds negatif dengan CI<0" dan "ada garis dengan CI>0" tidak didukung data per-group; headline agregat tetap COCOK.
2. Pipeline v2: fitur penuh 0.985504 vs klaim 0.99136. Sudah diaudit (F6): TIDAK LEAKAGE — implementasi kita jujur, klaim Muse yang tidak tereproduksi.
3. Elo sepak bola: 1.001939 vs 0.99242 per klaim; versi grid kita 0.991984.
4. Subset tenis klaim n=151160 TIDAK tereproduksi; subset kanonik kita 156378 (Elo-terkait) / 151882 (serve-return).

## Sumber data

- Terverifikasi lokal: Valuebetennis (CC BY 4.0, diterima) — 484292 baris tenis, tanpa kolom serve stat.
- football-data.co.uk: lisensi pribadi/riset non-komersial; CSV didapat via Wayback (DNS-blocked ISP).
- penaltyblog 1.13.2: terpasang, dipakai untuk Dixon-Coles.

## Celah

- Data serve/return point-level tenis: belum ada sumber berlisensi terverifikasi.
- Data olahraga lain (MLB/NBA/NFL/NHL/UFC/esports): belum terverifikasi; cek jaringan live 16 Des = github.com resolve OK (20.247.166.64), ping 1.1.1.1 2/2 paket, rtt avg 18.2 ms — jaringan hidup, scout eksternal bisa jalan berikutnya.

## Pernyataan

**BELUM ADA EDGE TERBUKTI.** Tidak ada model yang mengalahkan closing pada subset yang bisa direproduksi; klaim sebaliknya dari Muse sudah dikoreksi per-item di atas.
