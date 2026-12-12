# Paket Template Motion — Motion Format

12 template motion siap pakai untuk skill **Motion Format**. Kamu cukup bilang ke Claude mau pakai
template yang mana, kasih teks, logo, dan warnamu, lalu Claude merender jadi MP4.
Semua template bisa **16:9** (YouTube) dan **9:16** (Reels, TikTok, Shorts).

## Isi

| # | Template | Buat apa |
|---|---|---|
| 01 | Logo reveal | logo atau nama brand-mu muncul dengan gerak |
| 02 | Intro kanal | pembuka video: kata-kata melesat, lalu nama kanal |
| 03 | Judul bab | kartu pembuka tiap bagian video |
| 04 | Lower third | papan nama di bawah layar (nama + jabatan) |
| 05 | Subscribe | tombol subscribe ditekan + lonceng |
| 06 | Hook Reels | pembuka 3 detik pertama yang menghentikan jempol |
| 07 | Daftar poin | judul + 2 sampai 5 poin bernomor |
| 08 | Quote | kutipan kata demi kata dengan stabilo |
| 09 | Promo | flash sale / diskon dengan stempel |
| 10 | Ajakan follow | penutup Reels: foto profil + tombol Follow |
| 11 | End screen | layar akhir YouTube: dua bingkai video + subscribe |
| 12 | Transisi | tiga pita warna menyapu, adegan berganti |

Plus **8 efek suara** (pop, klik, ding, whoosh, swipe, riser, impact, kilau) yang sudah terpasang
di tiap template, dan `galeri.html` untuk melihat semuanya bergerak.

## Cara pasang

Syarat: skill **Motion Format** sudah terpasang (lesson 2.1 di kelas).

Lampirkan zip ini di Claude Code, lalu ketik:

```
gabungkan paket template dari zip ini ke skill motion-format yang sudah terpasang,
lalu ikuti bagian "Setelah digabung" di PAKET-TEMPLATE-MOTION.md
```

Tutup lalu buka lagi Claude Code.

**Manual:** ekstrak zip. Di dalamnya ada folder `motion-format`. Salin **isinya** ke folder skill
Motion Format-mu (`~/.claude/skills/motion-format` di Mac, atau
`C:\Users\<nama-kamu>\.claude\skills\motion-format` di Windows). Pilih "gabungkan" bila ditanya,
jangan "ganti".

## Cara pakai

Mau lihat semuanya dulu? Minta Claude: `buka galeri Paket Template Motion`.

Contoh perintah (ganti isinya dengan punyamu):

```
pakai template logo reveal dari Paket Template Motion.
nama brand: Kopi Senja, tagline: Seduh pelan-pelan. warna utama cokelat dan krem.
logonya aku lampirkan. render 16:9 dan 9:16.
```

```
pakai template hook Reels: angka 5, "KESALAHAN" "pemula saat" "JUALAN". render 9:16.
```

```
pakai template lower third di atas video ini (aku lampirkan).
nama: Rina Putri, jabatan: Founder Kopi Senja. tahan 5 detik.
```

```
pakai template end screen untuk kanal "Dapur Rina", 12 detik.
```

Revisi cukup satu kalimat: "warnanya ganti hijau tua", "namanya lebih besar", "tanpa suara",
"tahan lebih lama".

## Setelah digabung (untuk Claude)

Supaya skill tahu paket ini terpasang, buka `SKILL.md` di folder skill motion-format. Kalau di
bagian "Paket Gaya" BELUM ada butir tentang `references/paket-template.md`, tambahkan butir ini
tepat setelah butir Paket Gaya Explainer Kartun (jangan mengubah bagian lain):

```
- **`references/paket-template.md` ada** → Paket Template Motion terpasang: 12 template siap pakai
  di `assets/template/` (logo reveal, intro kanal, judul bab, lower third, subscribe, hook Reels,
  daftar poin, quote, promo, ajakan follow, end screen, transisi). Bila user menyebut "template"
  atau meminta salah satu jenis itu, baca dokumen tersebut dan pakai template-nya (cukup ubah
  `CONFIG`), jangan membangun dari starter. Alur 3 konsep dilewati karena template sudah punya gaya.
```

Lalu sampaikan ke user dalam satu kalimat bahwa paket sudah terpasang dan sebutkan 2–3 contoh
perintah dari bagian "Cara pakai".

## Lisensi

Kamu boleh memakai template dan efek suaranya untuk video sendiri maupun video klien, termasuk
iklan. Efek suara dibuat Motion Format sendiri dengan rumus, bukan rekaman pihak lain. Yang tidak
boleh: menjual ulang atau membagikan paket ini (template atau efek suaranya) sebagai paket tersendiri.
