# Rimuru Assistant — Situs Resmi

Situs statis satu file (`index.html`) + `stats.json`. Tanpa build step:
taruh dua file ini di hosting statis mana pun (Vercel, Netlify, GitHub
Pages, atau folder web serv00) dan situs langsung jalan.

## Isi

- Hero dengan contoh chat bot + tombol chat (wa.me nomor bot)
- Statistik asli bot (dibaca dari `stats.json` saat halaman dibuka;
  kalau file gagal dimuat, halaman memakai salinan data terakhir yang
  tertanam di `index.html`)
- Fitur terlaris (dari `feature_hits`) + kategori fitur
- Harga sewa grup & premium
- Kontak resmi: nomor bot, nomor owner, grup, saluran WhatsApp
- FAQ

## Yang perlu diisi

1. **Link grup resmi** — di `index.html`, cari `const GROUP_LINK = "";`
   dan isi dengan link undangan grup (https://chat.whatsapp.com/...).
   Selama kosong, tombol grup mengarah ke chat owner dengan teks
   permintaan link. Setelah diisi, tombol berubah jadi "Gabung grup".

## Menyegarkan statistik

`stats.json` adalah snapshot agregat dari `data/bot.db` produksi
(tabel `feature_hits`, `users`, `groups`) — hanya angka total, tanpa
data pribadi. Formatnya:

- `total_hits`, `users`, `groups`, `hits_today`, `success_pct`,
  `features`
- `top_features`: 6 fitur teratas (kategori tools/general/admin/owner
  dikecualikan, sama seperti `.stats` di bot)
- `daily`: hit per hari kalender WIB, 7 hari terakhir, hari ini terakhir
- `updated_at`: ISO 8601 dengan zona +07:00

Penyegaran berkala AKTIF (pilihan Dim 5 Des 2026, jalur sisi asisten):
cron `rimuru-web-stats-refresh` jalan tiap 30 menit menjalankan
`refresh-stats.py` — tarik agregat via SSH (read-only), tulis ulang
`stats.json`, dan perbarui blok FALLBACK di `index.html`. Sukses = diam;
laporan hanya bila gagal 2x beruntun pada jam 09:00–21:30 WIB.

Alternatif yang belum dipakai: exporter di dalam bot (rev66, ±5 menit,
perlu endpoint + token di situs).
