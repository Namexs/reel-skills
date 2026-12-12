# Gaya: Clay 3D Lembut

> Dunia meja animasi plastisin. Semua benda membulat dan empuk, permukaannya sedikit bergelombang dengan sidik jari samar, warnanya pastel cerah, cahayanya cahaya studio lembut dengan bayangan kontak. Benda-benda punya mata bulat, dan setiap kali mendarat mereka gepeng lalu memantul (squash-and-stretch). Permukaannya "bergetar" 12 kali per detik seperti stop-motion. Akar gaya ini: seri Shorts kami "Kenapa laut asin?" (gaya S2, gelas bermuka dan butir garam yang memantul), di sini dibangun ulang sebagai 3D sungguhan.

## Cocok untuk · tidak cocok untuk
**Cocok:** sains dapur dan sehari-hari ("kenapa roti mengembang", "kenapa es mengapung", "kenapa popcorn meletus"), proses mikro yang dibuat lucu (sel, ragi, molekul, bakteri baik), edukasi anak sampai dewasa, tips ringan, dan cerita "perjalanan" satu benda kecil. Gaya ini paling kuat kalau topiknya punya **dua skala**: benda yang dikenal (adonan, gelas, tanaman) dan dunia kecil di dalamnya.

**Tidak cocok:** berita duka, bencana, kriminal, atau politik (dunia mainan terasa meremehkan) · data dengan banyak angka dan grafik · sejarah serius dan tokoh nyata · topik kesehatan yang menjijikkan bila dibuat imut.

## Ciri wajib
1. **Bahan clay** lewat `clay(hex, opsi)`, berupa MeshStandardMaterial yang ditambal shader. Isinya:
   - **gelombang permukaan** (`amp` 0,04–0,15 satuan, `freq` 0,4–0,9);
   - **sidik jari samar + bintik halus** (`fp` 0,4–1, `fpS` 1–2,5 per satuan benda);
   - **rim hangat** `#FFC7A6` (`rimK` 0,3–0,7), yang memberi kesan cahaya menembus clay (subsurface);
   - **gradasi atas** (`atas`, `atasK`, `atasY`) untuk sisi atas yang lebih terang atau lebih gelap (kerak roti, puncak tanaman);
   - roughness 0,75–0,8, metalness 0;
   - tanpa garis tepi dan tanpa tekstur foto.
2. **Getar stop-motion 12 fps.** Seluruh permukaan clay bergeser halus 12× per detik (`uBoil`, `BOIL` .28). Gerak benda dan kamera tetap halus 30 fps. Jangan membuat semuanya 12 fps, karena hasilnya terasa patah.
3. **Bentuk membulat.** Pakai `bulat()` (bola elips), `kotakBulat()` (kotak dengan sudut bulat dan normal analitis), dan `putar()` (bentuk bubut: mangkuk, toples, rolling pin). Benda gabungan = beberapa lempengan bulat yang saling menembus, seperti dipencet jadi satu. Jangan pakai `CylinderGeometry`/`BoxGeometry` mentah untuk benda clay: tepinya tajam dan gelombangnya retak di sambungan.
4. **Palet pastel cerah** (set A, contoh). Hex yang ditulis 1–2 tingkat lebih jenuh dari warna yang ingin terlihat, karena cahaya dan ACES memucatkan pastel.

   | Bagian | Hex |
   |---|---|
   | dinding | `#FFA58C → #FFC9B4` |
   | meja | lila `#CBB7F2` |
   | benda biru | `#8DB6F2` |
   | krem adonan | `#F7DCB0` |
   | koral | `#FF8A78` |
   | mint | `#7CCFC0` |
   | kuning | `#FFCF5C` |
   | biru muda | `#9FD9F6` |
   | gandum | `#EFC07A` |
   | tinta (mata, teks) | `#3A2B45` |
   | aksen teks | koral `#F2604F` |
   | pipi | `#FF9FB0` |

   Hindari hitam murni dan putih murni yang luas.
5. **Cahaya studio lembut.**
   - Lampu kunci hangat `#FFF1E4` 2,7 dari kiri-atas-depan, bayangan PCFSoft 2048.
   - Lampu tepi merah muda `#FFD3EA` 1,0 dari belakang-kanan.
   - Hemisfer `#EAF0FF`/`#FFD2BE` 0,78.
   - ACES, exposure 1,0.
   - **Bayangan kontak** (`bayangan(r)`, bidang dengan gradasi radial) di bawah setiap benda yang berdiri atau melompat. Bayangan ini mengecil dan memudar saat benda naik.
6. **Wajah sederhana** (`wajah({r, jarak, mulut, lengkung})`):
   - dua mata bulat tinta mengilap, masing-masing dengan satu titik kilau putih;
   - senyum berupa torus setengah;
   - mulut menganga berbentuk "D" (setengah bola + lidah merah muda);
   - pipi merah muda;
   - kedip ±3,3 dtk, lirikan `lirik`.

   Tokoh utama, benda penting, dan "rumah"-nya (oven, mangkuk, gelas) boleh bermuka. Benda latar tidak.
7. **Squash-and-stretch = tanda tangan gerak.**
   - Setiap benda yang mendarat memakai `jatuh(t,t0,t1,h)`: memanjang ±26 % saat jatuh, gepeng ±38 % saat mendarat, lalu memantul meredam lewat `pantul()`.
   - Benda yang muncul memakai `muncul()` (lontaran `E.back` + goyang).
   - Benda yang "bekerja" (makan, bersendawa, mengunyah) ikut gepeng-mengembang kecil.
8. **Kamera meja miniatur.**
   - Lensa panjang: fov 30 di dunia besar, 40 di dunia mikro.
   - Gerak dolly/crane pelan dengan easing, ditambah goyang tangan `nz()` ±0,18.
   - Dua jenis perpindahan:
     - **menyelam/keluar** lewat lapisan `#krim` berwarna benda yang diselami;
     - **whip pan** 0,5 dtk dengan blur CSS ≤ 7 px.
   - Ingat: layar 9:16 sempit. Lebar terlihat = `2·d·tan(fov/2)·0,5625`. Benda 15 cm butuh jarak ±70 di fov 30.
9. **Tipografi (1080×1920).** Hanya Google Fonts bulat dan ramah.
   - **Judul:** Baloo 2 800. Baris 1 104 px warna tinta, kata kunci 150 px warna koral. Pinggir krem `#FFF6EA` 4–5 px dari text-shadow 8 arah, ditambah "ekstrusi" bayangan 9–12 px ke bawah, jadi huruf terlihat seperti potongan clay.
   - **Label stiker** `tag()`: pil krem dengan bayangan dalam (inset), ekor segitiga menunjuk benda, Patrick Hand 66 px warna tinta, kata kunci koral. Label menempel ke titik 3D dan muncul dengan pantulan. (Ini satu-satunya "kotak" yang diizinkan gaya ini, karena bentuknya stiker clay, bukan plakat.)
   - **Rangkuman akhir:** kepingan clay berwarna (Baloo 2 800 54 px) yang dihubungkan panah tulisan tangan.
10. **Subtitle** = subtitle bawaan mesin. Baloo 2 800 70 px, warna tinta `#3A2B45`, bayangan hitam diganti pinggir krem (CSS `#mfSub{text-shadow:…!important}`), kata kunci koral. Posisi y .795. Saat dunia mikro yang ramai di bawah (tokoh di lantai), subtitle **meluncur naik** ke celah kosong (.655) lewat `sub.y` fungsi waktu.

## Yang boleh berubah per video
Ganti minimal 3 dari: palet, font, latar (dapur/taman/kamar/laut), tanda tangan gerak kedua.

| Set | Suasana | Palet inti | Font judul + label |
|---|---|---|---|
| A "Dapur Pastel" (contoh) | dinding peach, meja lila, siang lembut | `#FFA58C` `#CBB7F2` `#F7DCB0` `#FF8A78` `#7CCFC0`, aksen `#F2604F` | Baloo 2 800 + Patrick Hand |
| B "Langit Pagi" (seri laut-asin) | langit biru muda, blob pastel melayang | `#BFE3F2` `#3B8FD9` `#C9A27E` `#FFFFFF` `#FF8A7A`, tinta `#1E3A5F` | Fredoka 700 + Gaegu 700 |
| C "Kebun Mint" | rumput mint, pot terakota, matahari sore | `#BFE8C8` `#FFE08A` `#F29E6B` `#8BC6E8` `#FFFFFF`, tinta `#2E3B2F`, aksen `#E8574A` | Sniglet 800 + Short Stack |
| D "Kamar Malam" | lampu tidur kuning, dinding ungu tua pastel | `#5B5296` `#8E86D6` `#FFD27A` `#FF9FB0` `#BFEFFF`, tinta `#231C3D`, aksen `#FFD27A` | Grandstander 800 + Itim |

Set D: kunci jadi lampu titik kuning hangat (`PointLight` 3–4) dan hemisfer turun ke .4. Teks tinta diganti krem `#FFF6EA` dengan pinggir ungu tua.

## Kerangka adegan Shorts 30–60 dtk
| Detik | Adegan | Kamera | Isi |
|---|---|---|---|
| 0–2,5 | Hook mendarat | dolly pelan turun ke benda | frame 0 benda utama sudah **melayang memanjang**, lalu mendarat di 0,3 (gepeng + kepulan), judul 2 baris |
| 2,5–3,3 | Menyelam | dorong cepat ke permukaan benda | layar tertutup krem (`#krim`) = pintu ke dunia mikro |
| 3,3–7 | Siapa pelakunya | mundur pelan dari dekat | tokoh mikro jatuh satu-satu (stagger 0,22), label stiker nama |
| 7–11 | Aksi 1 | geser/crane | bahan jatuh → dimakan/dipakai → hasil keluar (gelembung, kilau) |
| 11–17 | Aksi 2 (inti) | crane naik + tarik lebar | struktur tumbuh (benang, dinding, rantai), lalu **membesar**: momen "wow" ±2,5 dtk |
| 17–17,5 | Keluar + whip | mundur keluar krem → whip pan | dunia besar sudah berubah (adonan besar) |
| 17,5–23 | Proses akhir | dolly pelan ke dalam | perubahan warna/ukuran (oven, matahari, kulkas), label |
| 23–26 | Hasil | ikuti benda melompat | benda meloncat ke tempat baru, terbelah/terbuka memperlihatkan bagian dalam |
| 26–28 | Penutup | orbit pelan | judul akhir + rangkuman kepingan clay (A → B → C → D) |

Untuk 45–60 dtk: tambah satu adegan mikro "kalau tidak ada X" (gelembung lolos, adonan kempis), lalu satu tips dapur sebelum penutup.

## Gerak & transisi
- **Waktu jatuh** 0,4–0,6 dtk dari ketinggian 4–9 satuan. **Pantulan:** `pantul(t, tDarat, 16–18, 5–6)`. Benda besar memakai kaku 13 dan redam 4 (lebih lembek).
- **Ganti ekspresi:** mulut membuka 0,25–0,35 dtk sebelum makan, kunyah 3× (sinus 0,9 dtk). Wajah menengadah (`rotation.x` −0,3) saat melihat sesuatu naik.
- **Benda melompat antar tempat:** lengkung `sin(k·π)·h` + `E.io`, memanjang di udara, berputar sedikit (≤ 0,25 rad), gepeng saat mendarat, bayangan kontak muncul di separuh akhir lompatan.
- **Benang/struktur tumbuh:** pakai `tabung()` dengan `tampil` 0→1 (drawRange) selama 1 dtk, stagger 0,07–0,18. Saat meregang: jari-jari tabung mengecil (0,11 → 0,075) dan gelombangnya hilang (kencang).
- **Transisi:**
  - **menyelam** = dorong kamera `E.in` + `#krim` naik 0,4 dtk, potong adegan saat krim penuh, krim turun 0,5 dtk sambil kamera mundur;
  - **whip** = kamera berpindah 0,5 dtk `E.io` + blur CSS sinus (puncak 7 px) + SFX whoosh pelan.
- **Hindari:** fade silang abu-abu, benda muncul tanpa pantulan, kamera diam, partikel yang bergerak 12 fps (patah).

## Suara
- **VO:** ElevenLabs v4 Turbo (default alat kita), satu klip ±25 dtk / ≤ 430 karakter. Gaya bicara hangat dan sedikit jenaka, bahasa lisan ("kayak balon"). Angka dieja.
- **Waktu kata:** buat VO dengan `el.py vo … --timestamps` lalu tulis `kata.js` dari `.json`-nya (lihat Jebakan). `mf.py kata` saja bisa meleset sampai 2 dtk.
- **Musik:** pakai ulang `02-ceria-fakta-60s.mp3`, vol .18–.22. mf.py memotong, memudarkan, dan mengecilkan musik saat VO.
- **SFX:** maksimal 3, vol .15–.25, di jeda VO:
  - "boing" clay pelan saat hook mendarat;
  - "bloop" gelembung lembut;
  - whoosh tipis saat whip.

  Prompt bahasa Inggris pendek: `"soft squishy clay boing, cute cartoon dough bounce, gentle"`, durasi 1 dtk.

## Cara membangun
Mulai: `MF_PORT=<port> python3 scripts/mf.py baru <proyek> --dasar clay-3d` → buka `<proyek>/index.html?debug=1`.

**Peta `scene.html`** (cari `[n]`):

| Bagian | Isi | Untuk topik baru |
|---|---|---|
| [0] NASKAH & WAKTU | `KATA_CONTOH`, `kt(kata, ke)`, `WAKTU` | **GANTI**. Semua detik turun dari kata. Kata berulang pakai `kt('gas', 2)`. |
| [1] PALET & AUDIO | `PAL` (semua hex), `AUDIO` | **GANTI** warna bila memakai varian |
| [2] RENDERER | — | jarang diubah |
| [3] BAHAN CLAY | `clay`, `bulat`, `kotakBulat`, `putar`, `jasad` | **TETAP** (inti gaya) |
| [4] GERAK CLAY | `pantul`, `jatuh`, `muncul`, `kedip`, `bayangan`, `wajah` | **TETAP** |
| [5] DUNIA MAKRO | dinding sapuan, meja, mangkuk + adonan, oven bermuka, loyang, roti yang bisa dibelah (`rotiGeo` + `penampangGeo` + `TEX_REMAH` + `clippingPlanes`), talenan, properti, manik-manik depan, debu tepung, uap | **GANTI** benda topik |
| [6] DUNIA MIKRO | kabut + bola latar, lantai bergelombang, gumpalan/butir pati, `buatRagi`, gula, gelembung `GLB`, jaring `tabung()` (`LILIT`, `SAMBUNG`) | **GANTI** isi |
| [7] TEKS | `tag(id, teks, warna)` + `aturTag(id, t, muncul, hilang, titikLayar)`, `keLayar(obj, x, y, z)` | **GANTI** teks |
| [8] KAMERA | `kamera(t)`: 5 shot berurutan, tiap shot `lp3` + `lerp` dengan easing | atur ulang shot |
| [9] SCENE | `frame(t)`: makro atau mikro (dua `THREE.Scene`: `S1` dan `S2`), lapisan krim, label, rangkuman | sesuaikan urutan |

**Topik baru, urutannya:**
1. Tulis naskah (≤ 430 karakter) dan tentukan dua skala: benda besar dan dunia kecil.
2. Ganti `PAL` (pilih set).
3. Ganti benda makro di [5] dengan bentuk dasar yang ada. Benda bermuka: tambah `wajah()` lalu panggil `.atur(kedip, buka, lirik)` di `frame`.
4. Ganti isi mikro di [6]. Tokoh mikro cukup bola elips + `wajah`. Struktur penghubung pakai `tabung()`.
5. Isi `WAKTU` dari kata, lalu atur shot di [8]. Hitung lebar terlihat dulu.
6. Ganti teks `tag`, judul, rangkuman.
7. `mf.py potret` → perbaiki → VO → `kata.js` → potret lagi → render.

**Pola benda jatuh dan mendarat:**
```js
const j = jatuh(t, WAKTU.x - .45, WAKTU.x, 7);          // muncul dari atas, mendarat tepat di WAKTU.x
obj.visible = j.on; obj.position.y = lantai + j.y;
obj.scale.set(j.sx, j.sy, j.sx);                         // pivot benda di kaki (geometri digeser .translate(0, r, 0))
bay.scale.setScalar(clamp(1 - j.y / 9) * j.sx);          // bayangan kontak mengecil saat benda tinggi
```
**Benda yang bisa dibelah:** satu geometri dipakai dua mesh, masing-masing dengan `clippingPlanes:[Plane(±x)]` (set `REN.localClippingEnabled`). Bidang potong diperbarui tiap frame dengan `plane.applyMatrix4(belahan.matrixWorld)` setelah `RT.updateMatrixWorld(true)`. Penampang = `ShapeGeometry` dari garis luar yang sama ×0,93 dengan tekstur kanvas (remah + rongga). Sisa 7 % menjadi cincin kerak.

## Gambar uji adegan 1
`MF_PORT=<port> python3 scripts/mf.py potret <proyek> --t 0,0.4,2.0,3.0` lalu buka `lembar.jpg`.
- **0 dtk:** benda utama sudah terlihat utuh, melayang memanjang dengan wajah menghadap kamera. Dinding latar jelas berwarna (bukan hampir putih). Ada lapisan depan (manik-manik, rolling pin) dan lapisan belakang (properti).
- **0,4 dtk:** benda gepeng di wadah + kepulan tepung. Bayangan kontak gelap keunguan, bukan abu-abu terang.
- **2,0 dtk:** judul 2 baris utuh di zona atas, tidak menutupi wajah. Subtitle tidak menutupi benda utama. Sidik jari terlihat samar saat potret dibuka penuh (`.potret/02.jpg`), tidak berpola cap berulang.
- **3,0 dtk:** layar hampir penuh krem (menyelam). Tidak ada kilatan putih.
- Juga cek `error halaman: tidak ada`.

Sebelum render: potret detik peralihan (krim penuh, puncak whip, detik pendaratan, detik terbelah), lalu `mf.py render <proyek>`. Contoh 28 dtk (840 frame) dirender ±0,5 dtk/frame (±7 menit).

**Contoh bawaan (`--dasar clay-3d`):** "Kenapa roti bisa mengembang?", 28 dtk.
- Adonan bermuka meloncat ke mangkuk.
- Menyelam ke dunia mikro: tiga ragi jatuh (satu bertunas), memakan kubus gula, lalu bersendawa gelembung CO₂.
- Benang gluten melilit gelembung lalu menggembung.
- Keluar lagi: adonan sudah besar. Whip ke oven bermuka: roti naik, uap memuai, kerak kecokelatan.
- Roti meloncat ke talenan dan terbelah memperlihatkan rongga.
- Rangkuman: ragi → gas → gluten → oven.

## Jebakan yang sudah pernah terjadi → perbaikannya
- **Semua shot terlalu dekat** (mangkuk terpotong, oven memenuhi layar, roti terbelah keluar bingkai) → di 9:16 hitung lebar terlihat `2·d·tan(fov/2)·0,5625` sebelum menaruh kamera. Penutup dengan dua belahan roti butuh jarak ±60–70.
- **Dinding pastel jadi hampir putih** (`#FFD6C4` tampak krem pucat) → pakai hex lebih jenuh (`#FFA58C`). Naikkan lampu kunci, turunkan hemisfer.
- **Latar mikro lebih oranye daripada kabut** (`scene.background` tidak melewati tone mapping) → ganti dengan bola latar `MeshBasicMaterial` BackSide yang ikut kabut.
- **Bayangan kontak tampak abu-abu terang, bukan bayangan** (tekstur kanvas dibaca Linear) → `tex.encoding = THREE.sRGBEncoding`.
- **Mulut menganga terbaca sebagai hidung** (bola merah di antara mata) → tambatkan mulut di garis senyum (`y = −0,95·r`), bentuk setengah bola "D" + lidah.
- **Penampang roti terbelah membelakangi kamera** → belahan kanan (`s=+1`, simpan x>0) diputar `rotation.y = +s·sudut`, belahan kiri `−`. Geser keluar ±2,2 supaya tidak bertabrakan.
- **Roti menembus dinding loyang saat mengembang** → naik terutama di sumbu y. Skala x/z hanya 25 % dari kenaikan, `hz` lebih kecil dari dalam loyang.
- **Kerak roti punya garis batas keras** → `atasY` rentang lebar `[0,6, 5,6]`, warna dasar ikut menggelap.
- **Sidik jari terlihat seperti cap berulang** → kurangi kepadatan (`step(.72, …)`) dan tinggi lekuk (0,007).
- **Butir pati raksasa menutupi tokoh** (melayang tepat di depan kamera) → lapisan depan hanya di sisi (|x| > 6,5), ukuran ≤ 0,75.
- **Subtitle menutupi wajah ragi di lantai** → `sub.y` fungsi waktu: meluncur dari .795 ke .655 saat dunia mikro.
- **Frame 0 adonan gepeng tanpa wajah** (pantulan dimulai tepat di 0) → frame 0 = melayang memanjang, mendarat di 0,32.
- **Label menimpa mata oven** → titik label di atas roti di dalam oven, bukan di atap oven.
- **Manik-manik gula berdiri tegak seperti tiang** → jangan diputar di sumbu x. Batang panjang di sumbu z sudah rebah.
- **Halaman mati total, potret error `Cannot read properties of undefined (reading 'DURATION')`** = ada SyntaxError di scene (pernah: `const sx` dideklarasi dua kali di `frame`). Cari nama ganda.
- **`mf.py kata` meleset sampai 1,9 dtk** di VO tanpa jeda jelas → buat VO dengan `--timestamps`, lalu tulis `kata.js` dari `alignment` (huruf → kata, +`at` VO).

## Revisi cepat
- Kalau **"kurang clay / terlalu mulus"** → naikkan `amp` (0,1–0,15) dan `fp` (1–1,3), `BOIL` .35, `rimK` .6.
- Kalau **"terlalu bergetar/kotor"** → `BOIL` .15, `fp` .5, gelombang `amp` .05.
- Kalau **warna kusam/pucat** → hex lebih jenuh, exposure .95, hemisfer .6, lampu tepi 1,2.
- Kalau **terlalu imut untuk penonton dewasa** → hilangkan pipi & senyum, cukup mata bulat; palet set C; font Sniglet.
- Kalau **tokoh terasa diam** → tambah napas (skala ±2 %), kedip, lirik; tiap 1–1,5 dtk ada benda yang mendarat/memantul.
- Kalau **subtitle menutupi benda** → atur `sub.y` sebagai fungsi `t` per adegan, atau geser `tatap` kamera supaya benda naik.
- Kalau **render lambat** (> 1 dtk/frame) → bayangan 1024, kurangi segmen `bulat` (64→40), kurangi `PATI`/manik-manik.
