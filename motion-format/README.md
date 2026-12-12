# Skill Motion Format v3.0.0

Skill untuk membuat video motion graphic lewat chat dengan alur kerja Motion Format:
brief → gaya → gambar uji adegan 1 → naskah → suara ElevenLabs → semua adegan → revisi → MP4.
Bisa dipakai di Claude, ChatGPT/Codex, dan Gemini/Antigravity — di laptop maupun HP.

## Yang baru di v3

- **13 gaya** (dulu 7). Baru: Diorama Isometrik 3D, Dunia Blok 3D Sinematik, Dunia Blok Pixel 8-bit,
  Clay 3D Lembut, Wayang Kulit, Boneka Kertas, Kolase Kertas Malam, dan Jurnalisme Visual.
  Tiap gaya punya resep +
  contoh adegan yang langsung jalan. Video contoh tiap gaya ada di **Library Gaya** kelas
  (daftar link-nya juga di `references/contoh-video.md`).
- **Suara tanpa plugin:** `mf.py suara` membuat VO & efek suara lewat API key ElevenLabs yang kamu berikan
  sendiri (untuk AI yang belum punya plugin ElevenLabs). Key tidak pernah ditulis ke file.
- Aturan lebih jujur: gambar uji harus potret asli dari adegan (tidak boleh gambar pengganti), ElevenLabs
  hanya untuk suara, dan petunjuk Windows.

## Gaya bawaan

Isometrik Dibongkar · Diorama Isometrik 3D · Sejarah 3D Sinematik · Dunia Blok 3D Sinematik ·
Dunia Blok Pixel 8-bit · Clay 3D Lembut · Tubuh Manusia Anime · Kartun Cel Cerah · Dunia 2D Bertekstur ·
Wayang Kulit · Boneka Kertas · Kolase Kertas Malam · Peta Relief Sinematik ·
Jurnalisme Visual.

## Pasang

1. Unduh `motion-format-v3.0.0.zip` dari halaman Download kelas.
2. Ikuti tutorial pemasangan untuk AI-mu di kelas. Contoh di Claude Code, kirim zip-nya dengan pesan: *"pasang skill motion-format dari zip ini ke folder
   skill-ku. Kalau sudah ada versi lama, ganti dengan yang ini."*
   Manual: ekstrak, lalu salin folder `motion-format` ke `~/.claude/skills/` (timpa yang lama).
3. Mulai chat baru, lalu tanya: *"skill motion-format versi berapa yang aktif?"* → harus **3.0.0**.

Butuh: Google Chrome, Python 3, dan ffmpeg (Mac: `brew install ffmpeg`, Windows:
`winget install Gyan.FFmpeg`). Untuk suara: plugin/konektor ElevenLabs di aplikasi AI-mu, atau API key
ElevenLabs milikmu sendiri (lihat tutorial kelas).

> Punya skill lain untuk motion graphic yang terpasang bersamaan? Sebaiknya pakai salah satu saja,
> supaya Claude tidak bingung memilih.

## Cara pakai

Cukup ngobrol:
- *"bikin video 9:16 gaya isometrik dibongkar: gimana kulkas bikin dingin, 40 detik, pakai suara"*
- *"bikin video gaya kolase kertas malam: kenapa bintang berkelip, 30 detik"*
- *"bikin video sejarah 3D tentang Mercusuar Alexandria"*
- *"bikin video gaya wayang kulit: kenapa ada gerhana bulan, 45 detik"*
- *"kalau kamu jadi petani padi, gaya dunia blok 3D, 60 detik"*
- *"pakai gaya ini"* + kirim gambar contoh

Revisi cukup satu kalimat: *"adegan 2 kelamaan"*, *"kurang detail"*, *"ganti suaranya lebih
semangat"*, *"balikin yang tadi"*.

## Isi

```
motion-format/
  SKILL.md                 alur kerja (dibaca AI-mu)
  references/              aturan video, mesin, suara, revisi, racik gaya, resep tiap gaya
  assets/mesin/            mesin adegan + contoh dasar 2D & 3D
  assets/gaya/<gaya>/      contoh adegan tiap gaya
  scripts/mf.py            alat kerja proyek
```

## Lisensi

Lisensi Pembeli Motion Format — lihat `LICENSE`. Video yang kamu buat sepenuhnya milikmu.
