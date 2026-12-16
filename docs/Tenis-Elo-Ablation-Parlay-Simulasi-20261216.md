# Tenis Level Atas — Ablasi Elo (Simulasi)

Tanggal: 16 Desember 2026. Mode: riset/simulasi paper-trading saja.
Data: Valuebetennis CC BY 4.0, cache lokal 484.292 pertandingan.
Script: `~/workspace/parlay-simulation/tennis_elo_ablation.py`
Hasil mentah: `~/workspace/parlay-simulation/results/tennis_elo_ablation_summary.json`
dan `tennis_elo_shrinkage.json`.

## Cara uji (anti-leakage)

- Grid 36 konfigurasi: K ∈ {16, 24, 32, 48}, margin-of-victory dari selisih
  game α ∈ {0; 0,5; 1,0}, bobot Elo surface ∈ {0; 0,25; 0,5}.
- Prediksi dicatat sebelum update rating (walk-forward), minimal 10
  pertandingan sebelumnya untuk kedua pemain.
- Konfigurasi dipilih **hanya** dari periode seleksi 2023–2024 kategori
  level atas (Grand Chelem, Masters, Main tour; N=14.094).
- Evaluasi final di 2025+ yang tidak disentuh saat seleksi
  (level atas N=14.428; semua kategori N=87.200).
- Perbaikan dari baseline lama: rating surface pemain yang baru pertama
  kali tampil di surface itu diinisialisasi dari rating overall-nya,
  bukan 1500 datar.

## Hasil TERUKUR

Konfigurasi terbaik dari seleksi: **parameter hasil ablasi (detail tidak dipublikasikan)** (log loss seleksi 0,63258).

| Uji 2025+ level atas | Log loss | Brier | Akurasi |
|---|---:|---:|---:|
| Elo baseline (K24, tanpa MOV, tanpa surface) | 0,63023 | 0,22063 | 63,55% |
| Elo terbaik hasil ablasi | 0,62337 | 0,21738 | 64,73% |
| Elo terbaik + shrinkage (dipilih di seleksi) | 0,62143 | — | — |
| Pasar opening (devig power) | 0,59738 | 0,20634 | 67,17% |
| Pasar closing (devig power) | 0,59333 | 0,20464 | 67,48% |

Semua kategori 2025+ (N=87.200): Elo terbaik log loss 0,60827 vs
baseline 0,62062 vs closing 0,57861. Perbaikan ablasi konsisten,
tetapi jarak ke pasar tetap besar.

Kalibrasi Elo terbaik di level atas masih overconfident di ekor:
bin prediksi 0,1–0,2 rata-rata 15,6% tetapi aktual 22,3%;
bin 0,7–0,8 rata-rata 74,7% tetapi aktual 70,9%. Shrinkage α=0,9
yang dipilih di periode seleksi memperbaiki log loss test
0,62337 → 0,62143, jadi arahnya benar, tetapi belum menutup jarak.

## Uji blend — putusan

Bobot model optimal saat diblend dengan pasar, dipilih di periode
seleksi, adalah **0,0** — baik terhadap closing maupun opening,
termasuk setelah shrinkage. Artinya model Elo ini, walau sudah
lebih baik dari baseline, belum membawa informasi tambahan di atas
harga pasar, bahkan harga opening sekalipun.

## Kesimpulan jujur

1. Ablasi bekerja: K besar + margin-of-victory + surface ringan +
   shrinkage menurunkan log loss level atas dari 0,63023 ke 0,62143
   secara out-of-sample. Ini konfigurasi Elo tenis yang dipakai
   mulai sekarang, menggantikan baseline lama.
2. **Belum ada edge.** Pasar closing (0,59333) dan opening (0,59738)
   masih jauh lebih pintar. Blend optimal nol = model belum layak
   jadi dasar kandidat paper-trading.
3. Celah berikutnya bukan tuning Elo lagi, melainkan fitur proses
   yang belum ada di dataset ini: statistik serve/return point-level
   dari sumber sah, ranking resmi point-in-time, dan riwayat
   cedera/istirahat bertimestamp. Dataset Valuebetennis hanya punya
   skor set, jadi serve/return tidak bisa dibangun dari sini.
4. Untuk Hermes: konfigurasi terbaik hasil ablasi ini yang direproduksi/dikoreksi, bukan Elo K24 lama.
