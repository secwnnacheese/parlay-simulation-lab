# Ringkasan Putaran 3–7 — 16 Desember 2026

Status akhir: **belum ada edge yang terbukti di olahraga mana pun, dan belum ada kandidat paper-trading yang lolos gate.**

## Yang sudah diuji dan ditutup

- Model probabilistik sepak bola dan tenis, termasuk Elo yang sudah diablasi, fitur proses, dan Dixon–Coles, semuanya kalah dari closing market secara out-of-sample. Bobot blend optimal model terhadap pasar menyusut ke nol.
- Asian handicap adalah pasar sepak bola termurah yang terukur, tetapi jalur best-price line shopping, termasuk skenario komisi exchange, tidak lolos interval kepercayaan, koreksi multiple-testing, dan validasi out-of-sample musim terakhir.
- Filter sharp-vs-soft pada Asian handicap, 1X2, dan over/under 2,5, dengan threshold yang di-preregistrasi dan dua rezim harga (closing dan pre-closing), semuanya mati. Jalur menambang data historis closing lima liga top resmi ditutup.
- Satu MCP data olahraga diuji di sandbox dengan gate tertulis. Datanya tidak mengubah probabilitas baseline, jadi tool itu dihapus dan diarsipkan. Tidak ada tool yang dipertahankan sebagai pajangan.

## Sistem yang sekarang berjalan

- Snapshot odds forward bertimestamp dari sumber free tier berlisensi, disimpan append-only dengan hash-chain, untuk lima liga top Eropa dan kompetisi UEFA serta cup domestik pada hari pertandingannya.
- Aturan kandidat di-preregistrasi sebelum data resmi pertama: harga soft book yang ber-EV di atas threshold terkunci terhadap probabilitas devig pasar sharp, dicatat sebelum kickoff, lalu CLV diukur terhadap closing snapshot menjelang kickoff.
- Tidak ada kuota kandidat harian. Nol kandidat adalah hasil yang sah.
- Gate naik kelas: CLV positif dengan interval kepercayaan pada sampel yang cukup besar, stabil antar-kompetisi dan antar-bulan, dan ROI paper positif. Sebelum gate itu lolos, output sistem adalah kandidat paper terukur, bukan rekomendasi memasang bet.

## Catatan publikasi

Dokumen ini versi ringkas. Script, parameter model detail, catatan internal, dan data mentah tidak dipublikasikan.
