# Gaya: Dunia Blok 3D Sinematik

> Dunia 3D berisi avatar balok plastik yang terasa seperti game avatar blok (badan balok, kepala silinder berwajah tekstur, stud halus di permukaan), tetapi difilmkan seperti film: lensa panjang, depth of field, bloom, ACES, grade warna, kabut, matahari rendah, air yang memantulkan langit. Di atasnya lapisan game buatan sendiri: bubble chat putih, daftar misi yang tercentang, jam/hari, koin, bintang, dan subtitle dengan kata kunci kuning. Contoh: "Kalau kamu jadi petani padi" (29 dtk, POV "kamu").

## Cocok untuk · tidak cocok untuk
- **Cocok:** "Kalau kamu jadi …" (profesi, sehari dalam hidup: petani, nelayan, ojol, penjaga mercusuar, astronot), proses bertahap yang bisa dijadikan **misi** (tanam → tunggu → panen, adonan → oven → jual), fakta ringan untuk anak SD–SMA dan gamer, cerita yang butuh tokoh berekspresi tanpa wajah manusia nyata, dunia yang punya waktu (subuh → senja, hari 1 → hari 120).
- **Tidak cocok:** berita duka/bencana nyata (koin & "MISI SELESAI!" terasa meremehkan), tokoh nyata yang harus mirip, data rumit penuh angka (HUD kecil), konsep abstrak tanpa tempat (pilih isometrik/jurnalisme visual). Jangan pernah meniru nama, logo, UI, atau aset resmi game mana pun; semua bentuk & ikon dibuat sendiri.

## Ciri wajib
1. **Satu scene three.js r128, satu kanvas WebGL + satu kanvas HUD 2D.** `WebGLRenderer({antialias:false, preserveDrawingBuffer:true})`, `setPixelRatio(1)`, renderer linear, `NoToneMapping`; semua tone map di shader akhir. Semua dari `t` (`TNOW`), acak lewat `hsh()`/`rng`, tanpa `Date`/`Math.random`/rAF.
2. **Pasca-proses film** (bagian 2): `WebGLMultisampleRenderTarget` **HalfFloat** 4 sampel → pass kedalaman ½ resolusi (`MeshDepthMaterial` RGBA) → **DOF 24 tap** spiral (`TAP`) → bloom 2 tingkat (¼ dan ⅛ res) → aberasi tipis → **ACES** → gamma → lift/gain → saturasi → vinyet .35–.42 → grain → `POST.fade` (dip gelap). Bukaan `aper` .3 (wide) sampai 1,4 (close-up).
3. **Lensa panjang.** FOV vertikal 26–34 (bukan 45–55). Di 9:16, FOV 30 hanya ±17° mendatar, jadi kamera harus **±2× lebih jauh** daripada versi 16:9: medium-wide 18–33 satuan dari tokoh setinggi **5,3 satuan**. Goyang tangan halus `nz()` (`h` .5–1), roll ±.004.
4. **Avatar balok plastik** (bagian 4, `avatar(o)`): badan balok bersudut membulat (`rbox`), **pinggang** terpisah supaya bisa membungkuk (`bungkuk`), lengan/kaki balok berengsel di bahu/siku/pinggul, kepala silinder dengan **wajah tekstur kanvas 512²** (12 ekspresi: senyum, lebar, datar, capek, kaget, nguap, …), rambut balok, caping kerucut, handuk. Bahan `MeshStandardMaterial` roughness .45–.6 + **stud** kecil di bidang atas (pematang, tanah, balok). Satu tokoh "Kamu" + 1–2 teman berwarna beda.
5. **Cahaya per jam (`LK`).** Tiap preset berisi langit 3 warna (`top/mid/bot` + `grad`), arah & warna matahari, hemisfer, kabut (`fog`, `fogN`, `fogF`), dan grade (`exp, bloom, thr, sat, lift, gain, vig`). Matahari rendah 4–25° untuk hook & penutup; bayangan PCFSoft 2048 yang kotaknya mengikuti tokoh (`bayangan(x,y,z,ukuran)`, 16–40), `shadowMap.autoUpdate=false` + `needsUpdate` per frame.
6. **Air cermin** (bila ada air): kamera cermin di `AIR_Y`, `REN.clippingPlanes`, render ke RT HalfFloat ½ res, shader air dengan riak, **riak cincin** (`cin[8]`) di titik tancap/langkah, fresnel `mix(base, refl*.78, clamp(fr,0,.9))`, kilau matahari `pow(..,600)*2.5`, kabut manual. Objek tipis yang banyak (padi) tidak perlu ikut dipantulkan.
7. **Benda berulang = `InstancedMesh`** dengan geometri gabungan (`gabungGeo`) dan goyang angin lewat `onBeforeCompile` (`uT`, `uAmp`); warna per instance. Ubah keadaan (tumbuh/bulir/kuning/panen) lewat satu fungsi yang **meng-cache kunci** (`padiAtur(st)`), jangan menulis ulang 12 ribu matriks tiap frame bila keadaan sama.
8. **HUD game buatan sendiri** (bagian 7, kanvas 2D, font **Fredoka** 500/600/700):
   - **bubble chat** putih `rgba(255,255,255,.96)`, sudut bulat penuh, ekor ke kepala, 600 44–48 px, teks `#1c1a22`, muncul dengan `E.back`; y dijepit `AMAN.atas+240 … AMAN.bawah`;
   - **daftar misi** kiri atas (`daftarMisi`): pil gelap `rgba(16,18,30,.42)` 500×56, kotak centang 36 px hijau `#58d26a` saat selesai, teks 600 42 px, bilah progres kuning;
   - **jam/hari** kanan atas (`jamHUD`) 700 58 px + sub 600 36 px `#ffe9a8`, ikon matahari/bulan; **koin** 56 px; **kartu misi** notifikasi putih turun dari atas (ikon kotak berwarna 120 px, judul 700 36 px); **teks melayang** "+10"; **5 bintang** + "MISI SELESAI!" 92 px di akhir.
9. **Subtitle** (`SCENE.sub`, core): `gaya:'polos'`, `700 64px Fredoka`, putih bertepi gelap, **kata kunci kuning `#FFE35A`**, maks 4 kata; `y` boleh fungsi per shot (contoh: .765H di hook, .8H di crane, .7H sisanya) supaya tidak menutupi kepala tokoh.
10. **Label penunjuk** pakai `MFlabel` core (bukan `label` sendiri), warna aksen, 58 px, menempel ke titik 3D lewat `layar(p)` (proyeksi), satu label per momen.

## Yang boleh berubah per video
Ganti minimal 3 dari: set palet, jam/cuaca, tokoh, dunia, font HUD. Catat set di `naskah.md`.

| Set | Suasana | Palet inti | Font HUD + subtitle | Tokoh |
|---|---|---|---|---|
| A "Sawah Emas" (contoh) | subuh → pagi → siang → emas → senja | lumpur `#5a4632`, pematang `#7f9a4c`, bibit `#9be05e`, emas `#e2b23e`, kayu `#8a5a36`, aksen `#FFE35A` | Fredoka 700/600 | baju `#3f6f9e`, caping `#d9b36a` |
| B "Kota Senja" | senja → malam, lampu jalan hangat, aspal basah memantul | aspal `#2c2f3a`, garis `#f2f2e8`, lampu `#ffc56b`, neon `#5fd6ff`, beton `#a7a196`, aksen `#FFD23A` | Baloo 2 800/600 | jaket hijau `#3aa35a`, helm putih |
| C "Pantai Siang" | siang terik → emas, laut cermin, langit biru jenuh | pasir `#e8d29a`, laut `#1f86a8 → #7fd6e0`, karang `#ff7a6b`, kayu `#9a6a40`, aksen `#FFE35A` | Nunito 900/700 | kaos jingga `#ff8c3a`, topi anyaman |
| D "Malam Pasar" | malam biru + lampion, kabut tipis | langit `#0b1430 → #2a3a78`, lampion `#ff6a3a`, kain `#c4564c`, kayu `#6a4a30`, aksen `#FFD447` | Lilita One (judul) + Nunito 700 | celemek `#f4ebd0`, baju marun |

Aturan set baru: satu aksen kuning/emas untuk kata kunci & HUD (kontras di atas langit apa pun), bubble selalu putih, tinta `#17141a`–`#1c1a22`, langit 3 warna yang bergeser antar-jam.

## Kerangka adegan Shorts 20–30 dtk
| Detik | Shot | Kamera | Isi |
|---|---|---|---|
| 0–4,5 | **A Hook** | medium, lensa panjang, matahari di belakang tokoh (backlight) | tokoh berjalan + properti bercahaya (pelita), jam HUD "04.30", bubble lucu, langit gradien + kabut |
| 4,5–7 | **B Reveal** | crane naik dari kaki ke atas dunia | dunia utuh (grid sawah, kota), daftar misi masuk, misi 1 tercentang |
| 7–13 | **C Kerja** (1–2 shot) | close-medium → medium samping | aksi inti diulang (tanam, antar), riak/partikel tiap aksi, label angka 1 kali, progres misi terisi |
| 13–15 | **D Jeda** | statis + goyang tangan | tokoh duduk, bubble "…", wajah capek — ruang napas |
| 15–20 | **E Time-lapse** | orbit lambat | dunia berubah (padi tumbuh → kuning, matahari bergerak), jam "HARI 1 → 120" |
| 20–24 | **F Puncak** | medium rendah, cahaya emas | kartu misi "WAKTUNYA …!", aksi besar + partikel bercahaya, koin |
| 24–akhir | **G Hasil** | insert dekat → crane mundur jauh | hasil (piring nasi), teman melambai, "MISI SELESAI!" + 5 bintang 2 dtk sebelum akhir |

`dur` = akhir kata terakhir + ±2 dtk. **16:9:** FOV naik ke 34–40 dan jarak kamera kembali ±½; daftar misi tetap kiri atas, subtitle .84H.

## Gerak & transisi
- Satu shot = satu gerak kamera (`kamera(pos, sasaran, {fov, aper, focus, h, roll})`, posisi di-`lerp` dengan `k01(t,a,b,E.s)`), ≥2 dtk. Tidak ada whip/kilat; antar-shot **potong** pada awal kalimat VO (`WAKTU` dari `kt()`), kadang dip gelap 0,25 dtk (`POST.fade`).
- Dunia selalu hidup: padi bergoyang (`uT`), awan & kuntul bergerak, riak air, asap, partikel. Tokoh tidak pernah beku: napas, kedip, kepala menoleh `nz()`.
- Pose = fungsi `G.*(t, …)` (diri, jalan, tanam, duduk, sabit, gebot, makan, lambai, pelita) yang dijumlah lewat `gabungPose`; ekspresi berganti tiap 1–2 dtk mengikuti isi kalimat.
- HUD masuk dengan `E.back`/`E.out` 0,3–0,4 dtk; centang misi tepat pada kata kerjanya; "+10" naik 60 px/dtk lalu hilang.

## Suara
- **VO** v4 Turbo, suara Jefri, nada santai-ramah POV "kamu". ±350 huruf = ±27 dtk tanpa dirapatkan. Angka ditulis kata ("dua sampai tiga minggu"), layar memakai digit.
- **Musik:** pakai ulang `02-ceria-fakta-60s.mp3` vol .18–.25 (ducking otomatis).
- **SFX maks 3, pelan (vol .15–.25), di jeda VO:** notifikasi misi lembut di awal, satu bunyi aksi (celup air/tancap), jingle "misi selesai" di bintang. Cek kerasnya: hasil SFX lembut sering hampir senyap (lihat Jebakan).

## Cara membangun
Mulai: `MF_PORT=<port> python3 scripts/mf.py baru <proyek> --dasar blok-3d` → `<proyek>/index.html?debug=1`. Peta `scene.html` (cari `== n.`):

| Bagian | Isi | Untuk topik baru |
|---|---|---|
| 0. NASKAH & WAKTU | `KATA_CONTOH`, `kt(kata, ke-n, cadangan)`, `WAKTU` batas shot | **ganti**; semua batas dari kata |
| 1. PALET & SUASANA | `PAL`, `FONTK`, `LK` (subuh/fajar/pagi/siang/emas/senja), `campurLK` | ganti palet; atur preset jam |
| 2. RENDERER + PASCA | langit shader (`gr`), lampu, `kamera()`, `bayangan()`, RT HalfFloat, pantulan, DOF (`TAP`), bloom, `FINAL` | jarang diubah |
| 3. BAHAN BALOK | `M()`, `rbox/bx/cyl/bola`, `tekstur()`, `blokStud`, `lantai`, `gabungGeo` | tetap |
| 4. AVATAR | `avatar(o)`, `wajahTex` + ekspresi, `pose/terapkan/pegang`, `G.*` | tambah pose bila perlu |
| 5. DUNIA | sawah + pematang + air, padi Instanced, rumah, gubuk, pohon, kelapa, gunung balok, desa, awan, kuntul | **ganti seluruhnya** |
| 6. PROPERTI TOPIK | pelita, ikat bibit, arit, ikat padi, piring nasi | **ganti** |
| 7. HUD GAME | `bubble`, `teks3D`, `kartuMisi`, `daftarMisi`, `jamHUD`, `koinHUD`, `limaBintang` | ganti teks saja |
| 8. SHOT | `shot(a,b,fn)` per shot: suasana + dunia + tokoh + kamera + HUD | **tulis ulang** |
| 9. SCENE | `gambar(t)`, `SCENE {dur, kata, sub, audio, muat, frame}` | atur `sub.y`, `kunci`, audio |

Urutan kerja:
1. Naskah + fakta + sumber di `naskah.md`; tulis ±350 huruf untuk 25–28 dtk. Pecah jadi 6–8 shot, satu kalimat per shot.
2. Bangun dunia (5) & properti (6) dengan **satu kamera sementara** di jarak medium-wide; potret di 3 jam berbeda (`LK`) untuk cek langit, kabut, dan matahari tidak tertutup gunung/pohon.
3. Tulis shot (8) satu per satu, potret tiap shot di awal-tengah-akhir (`--t a+.1,tengah,b-.1`). Cek: tokoh tidak tertutup subtitle/HUD, kamera tidak di dalam benda (padi, pematang, atap).
4. Buat VO → `mf.py kata` → **periksa `kata.js`** (kata menumpuk?) → `WAKTU` otomatis bergeser lewat `kt()`.
5. SFX (≤3) → potret ulang → putaran "detail lagi" pada potret terlemah → render.

Nama global core yang **tidak boleh** dideklarasi ulang: `W H RASIO TEGAK q $ $$ lerp clamp sstep seg E nz rng hash mk svgEl kanvas split W8 wIn wOut grainOn AMAN label MFlabel SUB`. Di gaya ini: kanvas tekstur = `tekstur()`, label = `MFlabel`. `E` tidak punya `sine`; pakai `E.io`/`E.s`.

**Potongan A — kamera per shot (crane B):**
```js
shot(T.sawah, T.tanam, (t, lt, d) => { suasana(campurLK(LK.subuh, LK.fajar, k01(t, T.sawah, T.tanam)));
  const A = AV[0], z = -34 + t * 2.1;                       /* tokoh berjalan di pematang */
  terapkan(A, gabungPose(G.jalan(t, .62, .45), G.pelita(t)), [-8, 1.05, z], 0);
  const k = k01(t, T.sawah - .3, T.tanam + .3, E.s);         /* mulai sebelum potong supaya tidak diam */
  kamera([lerp(-7, 9, k), lerp(2.4, 25, k), lerp(z + 31, z + 82, k)], [lerp(-8.3, -7, k), lerp(5, 3, k), lerp(z - 6, -62, k)],
         { fov: lerp(26, 32, k), aper: lerp(.9, .3, k) });  /* dekat = DOF tebal, wide = tipis */ });
```
**Potongan B — properti di tangan tetap tegak** (pelita, piring): lengan diputar pose, jadi kompensasi di frame: `PROP.piring.rotation.set(-(A.P.shL.rotation.x + A.P.elL.rotation.x), 0, 0)`.

**Potongan C — keadaan Instanced ber-cache:** `padiAtur({kunci:'tumbuh'+hari, tumbuh, bulir, kuning, tanam: p=>…, panen: p=>…})` hanya menulis matriks bila `kunci` berubah; goyang angin tetap jalan lewat uniform.

**Kecepatan render:** `SCENE.frame` ±25–30 ms (DOF 24 tap, pantulan ½ res, bayangan 2048, ±12 ribu instance). Waktu per frame render (±1–1,4 dtk) didominasi tangkapan layar `mf.py`, bukan scene. Lonjakan sekali ±1,2 dtk saat shader pertama kali dikompilasi (material baru di tengah video) — buat semua material di awal. Kalau tetap berat: `TAP` 24 → 16, pantulan ¼ res, bayangan 1024.

## Gambar uji adegan 1 (sebelum suara)
`MF_PORT=<port> python3 scripts/mf.py potret <proyek> --t 0.3,2.5,8.5` lalu buka `lembar.jpg`. Wajib terlihat:
1. **0,3 dtk (hook):** tokoh utuh kepala–kaki di sepertiga bawah-tengah, wajah ekspresi terbaca, langit gradien (atas gelap, cakrawala hangat), matahari/cahaya di belakang tokoh dan tidak tertutup gunung/pohon, kabut memisahkan latar, DOF membuat latar lembut. Jam HUD di dalam `AMAN`.
2. **2,5 dtk:** bubble putih di atas kepala tidak terpotong, subtitle kata kunci kuning tidak menutup wajah, ada gerak (tokoh berjalan, air beriak).
3. **8,5 dtk (shot kerja):** aksi inti jelas dari jarak medium (tokoh membungkuk, bibit di tangan), riak di air, label angka menunjuk benda nyata, pantulan langit di air.

Selain itu: `error halaman: tidak ada`; scene < 50 ms/frame di profiler. Kirim 3 potret ke user sebelum membuat suara.

## Jebakan yang sudah pernah terjadi → perbaikannya
- **Tokoh terlalu besar/terpotong di 9:16** (kamera ala 16:9 dari mesin lama) → FOV 30 di layar tegak hanya ±17° mendatar; jarak kamera ×2 (medium-wide 18–33 satuan untuk tokoh 5,3).
- **Pematang dekat menutupi tokoh** pada kamera rendah → naikkan kamera 2–4 satuan atau geser sasaran; cek tabrakan dengan potret tiap shot.
- **Padi lebih tinggi dari lantai gubuk**, tokoh duduk tenggelam → lantai gubuk 3,9, padi matang maks 3,1, tokoh duduk di y 2,62 relatif.
- **Kamera panen berada di dalam padi** (layar penuh batang) → susun ulang tata letak: area sudah dipanen di depan kamera, sabit maju ke arah kamera, gebotan di petak kosong.
- **Piring terlihat bawahnya, pelita tampak kotak gelap** setelah lengan diputar → kompensasi `rotation.x = -(bahu.x + siku.x)` (Potongan B).
- **Tali caping melintang di wajah** → hapus tali; detail kecil di depan wajah selalu mengganggu ekspresi.
- **Langit hook merah muda rata** (FOV sempit hanya melihat pita cakrawala) → uniform `gr` (tinggi gradien) .2 di subuh supaya bagian atas cepat gelap, `fogF` jauh (1100), matahari `[.06,.07,-1]` di celah gunung; pindahkan gunung & pohon dari garis pandang.
- **Pita tanah kosong di belakang sawah** pada crane tinggi → isi tepi dunia dengan desa (semak rendah, rumah, pohon) tapi tetap rendah di garis pandang hook.
- **Bubble keluar layar / menabrak HUD** → jepit `y` ke `AMAN.atas+240`, geser `dx/dy` per bubble.
- **`mf.py kata` menumpuk 3 kata di satu titik** setelah jeda pendek ("Sekitar empat bulan,") → koreksi manual `kata.js` di rentang itu (sebar merata sesuai suku kata) atau pakai `el.py vo --timestamps`.
- **SFX hasil ElevenLabs hampir senyap** (puncak −33 dB) → `ffmpeg -i in.mp3 -af volume=26dB out.mp3` sampai puncak ±−8 dB, baru atur `vol` .15–.25.
- **`padiAtur` error `toFixed` of undefined** saat keadaan parsial → `Object.assign({tumbuh:0, bulir:0, kuning:0}, st)`.
- **`forEach(a => a.visible = a._v, x = 1)`** (koma di badan panah) diam-diam salah → selalu pakai badan blok `{ … }`.
- **Deklarasi ulang nama core** (`kanvas`, `label`, `E.sine`) membuat halaman kosong → lihat daftar nama di "Cara membangun".
- **Render terasa lambat (±1,4 dtk/frame)** padahal scene ±30 ms → tangkapan layar + GPU dipakai bersama render lain; jangan menurunkan kualitas scene sebelum mengukur `SCENE.frame` sendiri.

## Revisi cepat
- **"Kurang terasa game"** → tambah koin/"+10" pada tiap aksi, kartu misi di awal setiap babak, bubble lebih sering & lebih lucu, centang misi dengan SFX lembut.
- **"Terlalu game, kurang film"** → kurangi HUD jadi jam + misi saja, DOF lebih tebal (`aper` 1,2–1,6), matahari lebih rendah, kabut lebih pekat, grain .06.
- **Tokoh kecil di HP** → kamera maju 20 %, FOV turun 2–4; jangan membesarkan avatar (skala dunia ikut rusak).
- **Gelap/kusam** → `exp` +.08, `lift` dinaikkan sedikit di kanal biru, `sat` 1,1; cek matahari tidak tertutup.
- **Terlalu ramai** → matikan kuntul/awan, kurangi partikel, satu label per shot, bubble maks 4 per video.
- **Topik lain** → ganti bagian 5–6 & 8; pertahankan 2–4 & 7. Dunia kota: aspal basah tetap pakai air cermin (refleksi lampu) dengan `AIR_Y` di permukaan jalan dan riak dimatikan.
