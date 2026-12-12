# Gaya: Dunia Blok Pixel 8-bit

> Video penjelasan yang terasa seperti main game platformer jadul: tokoh avatar balok berlari, melompat, dan jatuh menembus dunia pixel art berpalet terbatas, dengan HUD skor/koin/nyawa, kotak dialog game sebagai subtitle, dan wipe pixel "LEVEL 1-2" di antara babak.

## Cocok untuk · tidak cocok untuk
**Cocok:** sains "gimana X bisa terjadi?" yang punya *perjalanan* (masuk ke dalam gunung, turun ke dasar laut, naik ke lapisan atmosfer, menyusuri pembuluh darah, mengikuti air dari awan ke keran), proses bertahap yang bisa dijadikan level (1-1, 1-2, BOS), sejarah teknologi game/komputer, tips belajar yang dibingkai sebagai "naik level", konten untuk anak SD–SMA dan gamer.

**Tidak cocok:** berita duka, bencana nyata yang baru terjadi dan menelan korban (skor & "LEVEL CLEAR" terasa meremehkan — pakai gaya lain atau hilangkan HUD), data rumit penuh angka (layar 270×480 terlalu kecil untuk tabel), wajah tokoh nyata, foto asli yang harus tajam (foto akan terlihat asing di dunia pixel).

## Ciri wajib
1. **Kanvas kecil diperbesar tajam.** Semua digambar ke SATU `<canvas>` 270×480 (= 1080×1920 ÷ 4, `SK=4`) dengan CSS `image-rendering:pixelated`. Satu piksel kecil = 4×4 piksel akhir. Semua koordinat dibulatkan (`R`), kamera bergerak per 1 piksel kecil, **tanpa rotasi/skala halus, tanpa blur, tanpa anti-alias**. Benda yang "berputar" digambar ulang per piksel (pemetaan balik), bukan `ctx.rotate`.
2. **Palet terbatas 18 warna** (set A): tinta `#0E0B16`, malam `#24193A`, batu `#3E2B45 #5E3F52 #865A5E #B58670`, krem `#F4EBD0`, langit `#2F4FA8 #4C8FE0 #94D2F5`, rumput `#23703F #63BE4B`, emas `#FFD447`, jingga `#FF8C21`, merah `#DD3127`, marun `#7C1636`, kulit `#F3B487`, toska `#1FB3A6`. Tidak ada warna di luar `P`. Gradasi & cahaya = **dither Bayer 4×4** (`dither()`, `cahaya()`), bukan gradien canvas.
3. **Outline tinta 1 px** di sekeliling sprite (tokoh, blok, koin) dan di siluet dunia (tepi tanah/kerucut/gua). Latar jauh (langit, gunung jauh) tanpa outline.
4. **Tokoh avatar balok "Piko"** (desain sendiri): kepala kotak 12×11 kulit `#F3B487` dengan sisi kanan bayangan, topi merah berpelindung, kaos toska bergaris emas, celana biru, sepatu gelap; lengan 3×9 & kaki 4×8 berupa balok yang diputar per piksel. Tinggi ±32 px kecil (±128 px akhir). Wajah: mata 1×2, mulut 3 px. **Animasi 2–4 frame pada 8–12 fps** (`langkah(t,10)`), bukan halus 30 fps — ini yang membuatnya terasa 8-bit.
5. **Paralaks berlapis** di level luar: langit (statis) · awan .08 · gunung jauh .15 · objek utama .35 · bukit .6 · tanah ubin 1 (+ debu lari). Di dunia bawah tanah: lapis statis dunia + **taji batu depan** di tepi layar pada paralaks 1,35.
6. **Tipografi (ukuran di kanvas kecil → akhir):** judul & kata besar **Press Start 2P** 16 px (64) / 24 px (96), selalu kelipatan 8; HUD Press Start 2P 8 px (32, hiasan); label penunjuk Press Start 2P 16 px (64) bertepi tinta + bayangan 2 px; kotak dialog **Pixelify Sans 500** 16 px (64). Teks dirender di kanvas lalu alpha-nya di-ambang (`tbm`) supaya tetap pixel tajam.
7. **Subtitle = kotak dialog game** (`SCENE.sub={gaya:'mati'}`): kotak isi malam, bingkai krem 1 px + tinta, x `ZA.kiri..ZA.kanan` (18–232 kecil), dasar di `AMAN.bawah` (y 346–404 kecil), tab nama tokoh emas di kiri atas, kata **diketik per huruf** mengikuti waktu kata VO, kata kunci emas, panah ▼ berkedip saat kalimat selesai. Maks 2 baris; kalimat baru = kotak baru.
8. **HUD 8-bit di atas zona aman** (y `ZA.atas+2`): 3 hati, koin ×NN, nama level (`1-1`, `1-2`, `BOS`), skor 6 digit. Panel info berbingkai sama (`kotakUI`): termometer, bar tekanan 12 segmen, jendela item.
9. **Transisi khas:** wipe pixel diagonal blok 15×16 (`wipe(k)`) → kartu hitam "LEVEL 1-2 · nama" + ikon tokoh ×3 → wipe membuka. Pita level kecil meluncur per 4 px (`pita()`). Perpindahan di dalam level = kamera menggulir mengikuti tokoh (jatuh, memanjat), bukan potong.
10. **Efek game:** "!" emas di atas kepala saat kaget, "+100" saat mengambil koin, getar layar bulat per piksel (`getar`), kilat ledakan = dither jingga 40 % (bukan putih), partikel pixel (debu lari/mendarat, bara naik, serpihan balistik, bom lava), "LEVEL CLEAR!" + 3 bintang di penutup.

## Yang boleh berubah per video
Ganti minimal 3 dari: palet, nama/warna tokoh, jenis dunia, transisi. Tiga set siap pakai (ganti isi `P`, bagian 6–7):

| Set | Suasana | Palet inti | Font judul + dialog | Tokoh |
|---|---|---|---|---|
| A "Siang Petualang" (contoh) | lereng siang + perut bumi | langit `#2F4FA8 → #94D2F5`, batu plum `#3E2B45–#B58670`, magma `#7C1636/#DD3127/#FF8C21/#FFD447` | Press Start 2P + Pixelify Sans | Piko, topi merah, kaos toska |
| B "Malam Neon" | kota/luar angkasa malam | langit `#0B0A1F → #2A1F5C`, bintang `#F4EBD0`, neon `#29F0D0` + `#FF4FA3`, logam `#3B4466/#6A7BA8` | Silkscreen (judul) + Tiny5 16 px | Nara, rambut ungu `#8E5BFF`, jaket kuning |
| C "Bawah Laut" | terumbu & palung | air `#0E3A5A → #1F86A8 → #7FD6E0`, karang `#FF7A6B/#FFB86B`, pasir `#E8D29A` | Press Start 2P + Pixelify Sans | Bimo, helm selam `#FFD447`, baju oranye |

Aturan set baru: 16–20 warna total, 1 warna aksen hangat (emas/jingga) untuk kata kunci & HUD, tinta paling gelap untuk outline, langit/latar 3 nada yang di-dither satu sama lain.

## Kerangka adegan Shorts 30–60 dtk

| Detik | Adegan | Kamera | Isi |
|---|---|---|---|
| 0–4 | **LEVEL 1-1** hook | gulir kanan mengikuti tokoh berlari | dunia luar + objek topik terlihat besar & bergerak (asap, cahaya); judul 3 baris jatuh per baris; blok/koin; pertanda masalah (getar, "!") |
| 4–5 | Pintu masuk | kamera ikut jatuh | tanah retak / pintu / pipa sendiri → tokoh masuk; wipe pixel menutup |
| 5–5,5 | Kartu LEVEL 1-2 | — | layar hitam, nama level, ikon tokoh ×3, jingle |
| 5,5–15 | Penjelasan 1 | gulir vertikal/horizontal mengikuti tokoh | dunia "di dalam" objek, label penunjuk, panel HUD berisi angka kunci (suhu, kedalaman) |
| 15–25 | Penjelasan 2 | tokoh memanjat/berlari bersama prosesnya | proses berantai (naik, mengalir, menumpuk); pita "1-3"; bar HUD terisi |
| 25–30 | BOS / puncak | getar, kamera berhenti di bingkai terlebar | momen besar (meletus, menyala, terbelah) + kata besar ("DUARR!") |
| akhir 3–4 dtk | LEVEL CLEAR | tahan, partikel jalan terus | "LEVEL CLEAR!" + bintang, kotak dialog jadi **HASIL** ringkasan berpanah, tokoh bersorak |

Untuk 45–60 dtk: tambah satu level (1-3) dengan kartu/wipe kedua dan rentang tenang ±2 dtk (tokoh berdiri, partikel saja) di tengah.

**Versi 16:9:** `SK=4` memberi kanvas 480×270; dunia vertikal tidak muat — ubah jadi dunia horizontal (gulir kiri-kanan), kotak dialog selebar ±380 px kecil di bawah tengah, HUD tetap di atas. Semua angka posisi di contoh ditulis untuk 9:16.

## Gerak & transisi
- Tokoh tidak pernah diam: `diri` bernapas 2 frame, kedip tiap ±2,7 dtk, ganti pose/ekspresi tiap 1–2 dtk.
- Lompat = parabola `loncat(k,h)` 0,45–0,6 dtk, tinggi 20–34 px kecil; jatuh = `E.in`; mendarat = debu 6 piksel.
- Kamera: `kunciKam` dengan `'lin'` untuk gulir panjang yang harus sejalan dengan tokoh (pakai `io` dan kamera akan mendahului tokoh), `'out'` saat berhenti mengikuti jatuh. Selalu `R()`.
- Teks masuk dengan lompatan bulat (judul jatuh 30 px lalu `E.back`), pita meluncur per 4 px, panel muncul seketika (game UI), bukan blur/fade.
- Transisi antar-level: wipe pixel + kartu; di dalam level: gulir kamera; puncak: getar + kilat dither + kata besar. **Hindari** fade silang, zoom halus, rotasi kamera, kilat putih.

## Suara
- **VO** narator muda ceria (v4 Turbo, suara Jefri), satu klip ±420 karakter untuk ±28 dtk setelah dirapatkan. VO v4 Turbo cenderung lambat (contoh: 419 huruf = 32 dtk) → potong jeda > 0,3 dtk jadi 0,22 dtk lalu tempo ×1,1 (lihat "Cara membangun").
- **Musik:** pakai ulang `02-ceria-fakta-60s.mp3` vol .2 (ducking otomatis mesin). Musik chiptune asli boleh bila user punya.
- **SFX chiptune pelan, maks 3, di jeda VO** (vol .18–.22): jingle naik level saat kartu LEVEL, retak/getar sebelum puncak, ledakan 8-bit tepat setelah kata puncak. Prompt bahasa Inggris pendek: "retro 8-bit … chiptune …", durasi 1–1,8 dtk.

## Cara membangun
Mulai: `MF_PORT=<port> python3 scripts/mf.py baru <proyek> --dasar blok-pixel` → buka `<proyek>/index.html?debug=1`.

**Peta `scene.html`** (cari `== n.`):
1 PALET · 2 ALAT PIXEL (`kotak`, `dither`, `garis`, `bulat`, `lukis`, `pset`/`plFlush`, `garisTepi`) · 3 FONT PIXEL (`tulis`, `lebar`) · 4 AVATAR BLOK (`avatar`, `POSE_AV`, ekspresi) · 5 KAMERA (`kunciKam`, `getar`) · **6 LEVEL 1 PERMUKAAN** · **7 LEVEL 2 PENAMPANG** · 8 PARTIKEL · 9 HUD & UI (`gambarHUD`, `kotakUI`, `termometer`, `barTekanan`, `jendelaItem`, `labelPx`, `kartuLevel`, `wipe`, `pita`, `TAJI`) · 10 KOTAK DIALOG · 11 SCENE (`WAKTU`, `KATA_CONTOH`, `JALUR1/2`, `KAM2`, `frame`).

**Urutan topik baru:**
1. Tulis naskah, tentukan 2–3 level (luar → dalam → puncak). Isi `WAKTU` dengan perkiraan detik.
2. Ganti bagian 6 (dunia luar: objek utama di lapis .35) dan bagian 7 (dunia dalam: `wilayah(x,y)` menentukan jenis tiap piksel, `warnaDunia` mewarnainya; benda dinamis = fungsi `gambar…(c,cam,t)`). Dunia statis dibuat SEKALI lewat `lukis()`; hanya yang bergerak digambar per frame.
3. Atur `JALUR1/JALUR2` (segmen `[t0,t1,x0,y0,x1,y1,'lari'|'lompat'|'jatuh'|'diri',arah,tinggi]`) dan `KAM2`. Pijakan bata = `LEDGE`.
4. Ganti teks label, nama level di `HUD.level`, isi panel (`termometer`/`barTekanan`/`jendelaItem`), dan `rekap()`.
5. Gambar uji → naskah → suara → sesuaikan `WAKTU` ke `kata.js` → potret → render.

**Waktu kata yang akurat (disarankan):** buat VO dengan `el.py vo -f teks.txt out.mp3 --timestamps` → file `.json` berisi waktu per huruf. Bila VO dirapatkan (potong jeda + tempo), petakan waktu yang sama:
```bash
python3 - <<'PY'
import json,subprocess
SIL=[(2.26,2.71),(4.00,4.41)]        # jeda > 0,3 dtk dari: ffmpeg -i vo.mp3 -af silencedetect=n=-38dB:d=0.18 -f null -
KEEP,TEMPO,TOT,AT=0.22,1.1,32.16,0.35  # sisa jeda, tempo, durasi asli, 'at' di SCENE.audio.vo
segs,cur=[],0.0
for a,b in SIL: segs.append((cur,a+KEEP/2)); cur=b-KEEP/2
segs.append((cur,TOT))
fc=';'.join(f"[0:a]atrim={a:.3f}:{b:.3f},asetpts=PTS-STARTPTS[s{i}]" for i,(a,b) in enumerate(segs))
fc+=';'+''.join(f'[s{i}]' for i in range(len(segs)))+f'concat=n={len(segs)}:v=0:a=1,atempo={TEMPO}[o]'
subprocess.run(['ffmpeg','-y','-i','vo-asli.mp3','-filter_complex',fc,'-map','[o]','assets/audio/vo1.mp3'],check=True)
def peta(t):
    acc=0.0
    for a,b in segs:
        if t<a: return acc/TEMPO
        if t<=b: return (acc+t-a)/TEMPO
        acc+=b-a
    return acc/TEMPO
d=json.load(open('vo-asli.json'));kata=[];w='';
for c,a,b in zip(d['characters'],d['character_start_times_seconds'],d['character_end_times_seconds']):
    if c==' ':
        if w: kata.append({'w':w,'t0':round(peta(t0)+AT,3),'t1':round(peta(t1)+AT,3)}); w=''
        continue
    if not w: t0=a
    w+=c; t1=b
if w: kata.append({'w':w,'t0':round(peta(t0)+AT,3),'t1':round(peta(t1)+AT,3)})
open('kata.js','w').write('window.KATA='+json.dumps(kata,ensure_ascii=False)+';\n')
PY
```
`SCENE.kata` otomatis memakai `kata.js` bila ada, dan `KATA_CONTOH` bila belum.

## Gambar uji adegan 1
`MF_PORT=<port> python3 scripts/mf.py potret <proyek> --t 0.3,1.5,2.4,3.7` lalu buka `lembar.jpg` (dan `.potret/NN.jpg` untuk detail). Wajib terlihat:
- **0,3 dtk:** dunia sudah bergerak (tokoh berlari, asap/cahaya objek), HUD lengkap, tepi semua benda tajam kotak-kotak (zoom `.potret/00.jpg`: tidak ada piksel abu-abu setengah).
- **1,5 dtk:** judul 3 baris utuh di dalam x 18–232 kecil, tidak menutupi kepala tokoh; kotak dialog muncul dengan kata terketik; objek topik ≥ 1/2 lebar layar.
- **2,4 dtk:** ekspresi/pose kaget terbaca di ukuran lembar kecil ("!" di atas kepala).
- **3,7 dtk:** wipe pixel sedang menutup, kotak dialog tetap di atas wipe.
- `error halaman: tidak ada`.

## Jebakan yang sudah terjadi → perbaikan
- **Kotak dialog kosong terus** → `f.b` frasa dihitung dari `nx.a` frasa berikutnya yang belum diisi. Isi semua `a` dulu, baru `b` (dua putaran).
- **Kata yatim di kotak dialog** ("magma.", "derajat!" sendirian) → pemenggalan rakus per kata. Pecah per klausa (tanda baca), kemas klausa ke 2 baris, klausa yang terlalu panjang dibelah seimbang (`siapDialog`).
- **Huruf G kapital Pixelify Sans tebal terbaca "B"** ("MABMA") setelah diambang alpha → label kapital pakai Press Start 2P 16 px; Pixelify hanya untuk kalimat huruf kecil di dialog.
- **Batu dalam tanah terlihat seperti langit berbintang** (titik terang 1 px di latar gelap) → strata bergelombang 38 px dengan bayangan dither di bawah tiap lapis, batu tertanam elips berbayang, titik 1 px hanya tinta.
- **Kamera mendahului tokoh, tokoh tenggelam di balik kotak dialog** saat gulir panjang memakai `E.io` → kamera `'lin'` untuk gulir yang sejalan dengan tangga lompatan.
- **Label menabrak panel HUD** saat ikut benda bergerak → `Math.max(ZA.atas+64, y)`; panel yang muncul bergantian (jendela item selesai sebelum pita level masuk).
- **Render lambat (sampai 200 ms/frame hanya untuk menggambar)** karena ribuan `fillStyle`+`fillRect` per piksel untuk lautan magma/cahaya/asap → tulis ke lapis ImageData (`pset`) lalu `plFlush(ctx)` sekali; sekarang 4–20 ms/frame. Lapis statis dibuat dengan `lukis()` (ImageData), bukan `fillRect` per piksel.
- **Getar layar menggeser sebagian benda saja** → getar lewat `X.translate(gt.x,gt.y)` untuk seluruh dunia, `X.restore()` sebelum label/HUD.
- **Kilat ledakan membuat layar pucat kekuningan** → dither jingga ≤ 40 % selama 0,35 dtk.
- **`mf.py kata` meleset sampai 1,7 dtk** pada VO 28 dtk (rata-rata 0,3 dtk) → pakai `--timestamps` + pemetaan di atas; huruf diketik di kotak dialog sangat terlihat bila waktunya meleset.
- **VO v4 Turbo lebih panjang dari perkiraan** (419 huruf = 32 dtk, bukan 25) → rapatkan jeda & tempo ×1,1; atau tulis naskah ±360 huruf untuk 25 dtk.

## Revisi cepat
- Kalau **"kurang terasa game"** → tambah koin/blok yang diambil, "+100", nyawa berkurang saat bahaya, pita level, suara jingle; animasi tokoh turunkan ke 8 fps.
- Kalau **tokoh terlalu kecil di HP** → besarkan desain sprite (kepala 16×15, `spriteAv`), bukan `drawImage` diperbesar; naikkan jarak pijakan (`LEDGE`) sebanding.
- Kalau **terlalu ramai** → kurangi partikel (`BARA`, `BOM`), matikan `TAJI`, ganti dither latar jadi warna rata, HUD hanya level + skor.
- Kalau **teks sulit dibaca** → ganti font dialog ke Tiny5 16 px (lebih sempit, lebih tajam) atau tambah `bayang:1`; kata kunci tetap emas.
- Kalau **warna kusam** → kurangi dither gelap di strata, langit pakai set yang lebih jenuh, cahaya magma `kuat` .5 → .7.
- Kalau **tampak "blur"/tidak pixel** → cek ada `ctx.rotate/scale` non-bulat, koordinat tak dibulatkan, `imageSmoothingEnabled` belum `false`, atau ukuran font bukan kelipatan 8 untuk Press Start 2P.
- Kalau **topiknya serius** (bencana nyata) → hilangkan skor/"LEVEL CLEAR", ganti jadi "SELESAI", tokoh berekspresi tenang.
