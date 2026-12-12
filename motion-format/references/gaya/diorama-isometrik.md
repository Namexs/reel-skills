# Gaya: Diorama Isometrik 3D

> Dunia miniatur dari petak-petak tanah yang melayang dan bersambung, dilihat dari pojok atas seperti maket mainan: kamera ortografik menyusuri jalur dari satu petak ke petak berikutnya mengikuti satu butir bercahaya, jalur yang sudah dilewati terisi aliran bercahaya, dan efek tilt-shift membuat semuanya terasa kecil dan manis.

Contoh siap pakai: `assets/gaya/diorama-isometrik/scene.html` (30,6 dtk, "Perjalanan air hujan sampai ke keran rumahmu": gunung → waduk → instalasi pengolahan → menara air → kampung). Video contoh bersuara: `_contoh/diorama-isometrik/`.

**Beda dengan Isometrik Dibongkar:** Dibongkar = SATU benda didekati lalu dibelah (anatomi mesin, studio gelap, bidang potong). Diorama = PERJALANAN sebuah proses yang berpindah tempat di dunia terang yang bersambung (tanpa studio, tanpa bidang potong; yang "terbuka" hanya sisi tanah tiap petak). Kalau topiknya "apa isi benda X", pakai Dibongkar. Kalau topiknya "dari mana ke mana", pakai Diorama.

## Cocok untuk · tidak cocok untuk
**Cocok:** rantai proses yang berpindah tempat: air (hujan → keran), listrik (pembangkit → gardu → rumah), sampah (rumah → TPS → daur ulang), makanan (sawah → penggilingan → pasar → piring), paket/kiriman, kopi (kebun → sangrai → kafe), sinyal internet (menara → kabel laut → HP), siklus alam (penguapan → awan → hujan), "perjalanan uang", rute mudik.
**Tidak cocok:** isi satu benda (pakai Isometrik Dibongkar), cerita bertokoh/emosi (tanpa wajah), sejarah dramatis (Sejarah 3D), data abstrak tanpa tempat, topik malam/gelap mencekam (gaya ini cerah dan manis).

## Ciri wajib
1. **Dunia = petak-petak melayang yang bersambung.**
   - 4–6 petak, three.js r128, tiap petak `petak({x,z,lx,lz,y,tebal})`: kotak tanah 10–12 × 10–12 satuan, tebal 3–3,6, lapisan rumput 0,26 yang sedikit lebih lebar (bibir rumput), 7 batu gantung + kerucut batu di bawahnya (rasa pulau melayang).
   - Sisi petak memperlihatkan **penampang tanah berlapis** (tekstur canvas): tanah atas berakar `#7A5235` → lempung berkerikil `#A8724A` → kerikil/batu `#9E9488` → batuan dasar `#6F6A66`, batas bergelombang, gelap di bawah.
   - Petak tersusun zigzag menjauh dari kamera: geser bergantian (+15, +5) dan (+5, +15) di x,z, celah 3–4,5 satuan. Petak "hulu" paling tinggi (y 4) dan menurun ke "hilir" (y −1).
   - Celah antar petak disambung oleh benda cerita: air terjun, pipa kaca, kabel, jembatan, ban berjalan. Dunia TIDAK boleh terasa seperti petak-petak terpisah.
2. **Kamera ortografik isometrik yang menyusuri.**
   - `OrthographicCamera`, azimut 45°, elevasi 33°, garis tegak tetap tegak. Kamera selalu di pojok +x,+z: sisi +x dan +z tiap petak yang terlihat.
   - Kunci kamera `KAM=[[detik,[target],tinggiBingkai],…]` diinterpolasi kurva Hermite (lewat semua kunci tanpa berhenti) dan tinggi bingkai secara log. Bingkai dekat 8–11, sedang 14–17, seluruh dunia 60–66.
   - Pola wajib: **dekat di ujung cerita (hook) → mundur memperlihatkan seluruh dunia → masuk ke petak pertama → menyusuri petak demi petak → kembali ke ujung → mundur ke seluruh dunia (penutup)**.
3. **Satu butir bercahaya + aliran bercahaya + titik-titik.**
   - `JALUR=[[x,y,z,detik],…]` = titik yang dilewati butir pada detik itu (diturunkan dari waktu kata VO). Kurva `CatmullRomCurve3` centripetal.
   - Butir utama: inti putih 13 px + halo 170 px (sprite, `depthTest:false` supaya tetap tampak saat masuk tanah/pipa/bak) + 8 jejak.
   - Bagian jalur yang SUDAH dilewati: 300 butir kecil warna aliran `#7FF3FF` mengalir dengan kecepatan tetap. Bagian yang BELUM: titik-titik putih (selalu tampak, seperti garis rute di peta). Saat "ikuti perjalanannya", titik-titik tergambar mundur dari ujung ke awal (pratinjau rute).
   - Ukuran butir/titik dihitung dalam **piksel** (`uk = tinggiBingkai / H`), jadi sama besar di bingkai dekat maupun jauh.
   - Pipa yang dilalui = kaca biru muda (opacity .55, emissive .18) dengan klem terang tiap 1,5 satuan, supaya aliran di dalamnya terlihat.
4. **Dunia hidup.** Minimal 6 gerak kecil selain butir: awan melayang (sebagian di BAWAH petak), hujan, air sungai/terjun bertekstur mengalir, riak danau, mobil di jalan cincin, perahu, bebek, burung mengepak, pohon bergoyang (`nz`), mesin kecil yang bergerak (jembatan pengeruk, kipas, ban berjalan), cipratan.
5. **Bahan & cahaya miniatur.**
   - Matahari hangat `#FFE6C4` (intensitas 1,35) dari kiri-depan → sisi +z terang, sisi +x teduh (dua sisi petak beda nada, ciri maket). Hemisfer `#CDEBFF`/`#F3D9B5` .78. Bayangan PCF lembut 2048, kamera bayangan mengikuti bingkai.
   - ACES, exposure 1,0. Bahan matte (roughness .85), pohon low-poly `flatShading`, air mengilap (roughness .12, emissive .18, transparan).
   - Semua tekstur dilukis canvas: rumput berbintik + bunga kecil, sisi tanah, riak air, arus, beton bergaris, pasir, kerikil, jalan bermarka, genteng. Tanpa gambar luar.
   - Langit gradasi CSS `#9FD8F2 → #D6F0F2 → #FFE7C9` + bola sinar hangat kiri atas + vinyet hangat; renderer `alpha:true` di atasnya.
6. **Tilt-shift (efek miniatur).** Dua lapis `backdrop-filter: blur()` bertingkat (2,5 px + 6 px) di 600 px atas dan 560 px bawah, dengan `mask-image` gradien. Pita tengah (±600–1360 px) tajam, maka subjek selalu ditaruh di tengah layar. Teks ada DI ATAS lapisan blur (tetap tajam).
7. **Tipografi (1080×1920).** Google Fonts **Fredoka** 600/700, semua bergaris tinta `#1F3B5C` (`paint-order: stroke`).
   - Judul 112 px dua baris, kata kunci warna aliran/aksen, bayangan tinta 10 px ke bawah.
   - Label: nama 54 px HURUF BESAR putih + baris kecil 36 px warna aksen `#FFD166`.
   - Subtitle 66 px putih, garis tinta 11 px, kata kunci `#FFD166`, `y:.735`, maks 4 kata.
   - Tidak ada teks di bawah 36 px.
8. **Label titik-garis.** Cincin bercahaya berdenyut (warna aliran) + inti putih bergaris tinta di titik 3D, **garis titik-titik putih** (dash `0.1 19`, ujung bulat, bayangan tinta) yang tumbuh dari titik ke siku lalu mendatar, teks menyusul. Ikut objek tiap frame (`keLayar`). Maks 2 sekaligus; y dibatasi ≥ 430 px (di bawah peta rute) dan ≤ AMAN.bawah − 90.
9. **Peta rute di atas.** 5 lingkaran ikon putih (r 44, garis tinta 6 px) di y 232, x 150…930, disambung garis titik-titik; garis isi warna aliran tumbuh mengikuti butir; langkah aktif = isi aksen + cincin berdenyut, langkah lewat = isi aliran. Ikon = path SVG garis sederhana (awan, gunung+ombak, corong, menara, rumah). Tanpa teks (nama sudah ada di label 3D). Hilang saat judul penutup.
10. **Tanpa manusia, wajah, merek, logo.** Angka/fakta di layar harus benar; kalau ragu pakai label kata saja.

## Yang boleh berubah per video (supaya tidak kembar)
Di `scene.html`, ganti `const PAL=GAYA_DIO.pagi` ke salah satu set:

| Set | Langit | Rumput | Air / aliran | Aksen | Rasa |
|---|---|---|---|---|---|
| **pagi** (bawaan) | `#9FD8F2 #D6F0F2 #FFE7C9` | `#8CD27A` | `#4FC0EE` / `#7FF3FF` | `#FFD166` | pastel segar |
| **senja** | `#F7B58A #FBD7B0 #FFEBD0` | `#9CC86E` | `#53A9D9` / `#9BF6FF` | `#FFE08A` | hangat keemasan, matahari `#FFC98F` |
| **tropis** | `#6CCFE0 #BDEFE8 #F4F8D8` | `#5CCB6B` | `#2FC6E0` / `#B5FFF6` | `#FFC23D` | jenuh, pantai |
| **(racik)** salju/gurun | ganti rumput → `#F2F6FA` / `#EBCB8B`, tanah lebih pucat | | | | musim/negeri lain |

Font boleh diganti satu keluarga bulat lain: **Baloo 2** 700 atau **Nunito** 800 (ganti link + `--fj` + `SCENE.sub.font` + atribut `font-family` di `TUNJUK`/rute). Boleh digeser: elevasi 30–35°, azimut 45° atau −45° (cermin; maka sisi −x yang terlihat), jumlah petak 4–6, susunan zigzag ↔ tangga lurus, bentuk petak (persegi ↔ persegi panjang). **Jangan ubah:** kamera ortografik, petak melayang bersisi tanah berlapis, satu butir pemandu + aliran/titik-titik, tilt-shift.

## Kerangka adegan Shorts 30–60 dtk
Contoh 30 dtk (VO ±390 karakter). Tiap baris = satu kalimat VO; detik diambil dari `kata.js`.

| Detik | Adegan | Kamera (bingkai) | Isi |
|---|---|---|---|
| 0–3 | Hook di UJUNG cerita | dekat 8 → 11, mundur pelan | hasil akhir yang dikenal penonton (keran, colokan, piring); judul 2 baris; label ujung |
| 3–5 | Seluruh dunia | melesat ke 60–66 | semua petak terlihat; titik-titik rute tergambar dari ujung mundur ke awal; butir muncul di awal (pop + SFX tetes) |
| 5–10 | Petak 1–2 | 25 → 14 | asal proses; peta rute muncul; label per tahap tepat saat kata diucap |
| 10–20 | Petak 3 (tahap terpadat) | 11–14 | 2–3 sub-tahap dengan gerak khas masing-masing (mengendap, menyaring, meneteskan) |
| 20–25 | Petak 4 | 15–17 | naik/turun (menara, kabel), jalur lewat sisi tanah petak |
| 25–28 | Petak 5 = ujung | 10 → 8 | butir sampai; cipratan/kilau; label "sampai!" |
| 28–30,6 | Penutup | mundur ke 66 | seluruh dunia dengan jalur bercahaya penuh + judul penutup |

Untuk 45–60 dtk: tambah petak (maks 6) atau beri petak padat dua kunci kamera. Ada jeda tenang ±2 dtk (kamera melambat di satu petak tanpa label baru).

**Versi 16:9:** susun petak zigzag mendatar (geser x besar, z kecil), bingkai keseluruhan h ≈ 34–40, tilt-shift 280 px atas/bawah, peta rute kiri atas lebih kecil (r 34), subtitle `y:.84`.

## Gerak & transisi
- Semua gerak fungsi `t` (tanpa jam, acak berbenih `rng`/`hash`).
- Kamera tidak pernah berhenti: Hermite melewati kunci dengan kecepatan; hanya kunci pertama dan terakhir yang diam. Goyang halus `nz` ±1,2% bingkai.
- Perpindahan petak = kamera MENYUSURI mengikuti butir (target kamera ±0,5–1 dtk di depan butir). Tidak ada potong keras, tidak ada fade.
- Pembuka/penutup = tarik mundur besar (bingkai × 6–8) dalam ±1,2–2 dtk; zoom log membuat terasa rata.
- Butir di jalur: kecepatan ditentukan waktu antar titik `JALUR`; tahan lebih lama (titik rapat waktu) di tahap yang dijelaskan VO.
- Label muncul 0,5 dtk (garis titik-titik tumbuh, teks menyusul 0,25 dtk), hilang 0,35 dtk.

## Suara
- **VO:** v4 Turbo, suara Jefri, nada santai-penasaran mengajak ("Yuk, ikuti…"). Kalimat pendek, satu kalimat per petak, nama tahap = teks label. 30 dtk ≈ 55–60 kata ≈ 390 karakter. Bila klip > 28 dtk, percepat `atempo` 1,05–1,08 (masih wajar).
- **Waktu kata:** pakai `el.py vo --timestamps` lalu buat `kata.js` dari cap waktu (skala 1/atempo + detik mulai). `mf.py kata` hanya perkiraan (di contoh meleset rata-rata 0,24 dtk, maks 1 dtk).
- **Musik:** ceria ringan (mis. `02-ceria-fakta-60s.mp3`), vol .2, diredam otomatis saat VO.
- **SFX (maks 3, vol .15–.25, di jeda VO):** whoosh lembut saat tarik mundur pertama, "plink" tetes saat butir muncul, bunyi hasil akhir di ujung (air ke ember, klik saklar, denting). Jangan beri SFX tiap label.

## Cara membangun
1. `python3 scripts/mf.py baru <proyek> --dasar diorama-isometrik` → contoh air hujan sudah jalan. `mf.py potret <proyek>` untuk melihat.
2. Peta `scene.html` (cari `== n.`): **0 PALET** · **9 WAKTU** · **1 ALAT 3D** (`C`, `bhn`, `pasang`, `kotak`, `tabung`, `kurva`, `pipa`, `pita`, `instans`, `teksturK`, `TX`, `M`, `airM`) · **2 PETAK** `petak()` · **3 ISI PETAK** (gunung, waduk, IPA, menara, kampung; `rumah()`, `pagar()`, `pohon()`, `hiasPohon()`) · **4 HIDUP** (pengeruk, bebek, lampu, semak, pohon instans, awan, hujan, burung, mobil) · **5 JALUR** (`JALUR`, `RUAS_PIPA`, aliran, titik-titik, butir) · **6 KAMERA** (`KAM`, `hermite`, matahari ikut bingkai, `keLayar`) · **7 TUNJUK** (label titik-garis) · **8 RUTE** (`RUTE_LANGKAH`, `IKON`) · **10 SCENE** (+ `gambarEfek`).
3. Topik baru, urutannya:
   - tulis 4–6 tahap (satu per petak) dan VO-nya dulu; buat suara; ambil detik tiap kata;
   - ganti isi bagian 3: satu blok per petak (bangunan dari `kotak/tabung/rumah`, air dari `pita/airM`, pohon dari `pohon()`); petak lain tetap pakai `petak()`;
   - tulis `JALUR` (titik lewat isi petak, keluar dari SISI tanah petak, menyeberang celah, masuk petak berikut) dengan detik dari kata VO; `RUAS_PIPA` = potongan jalur yang diberi pipa kaca;
   - `KAM` mengikuti butir; `TUNJUK` (titik 3D + detik kata); `RUTE_LANGKAH` + `IKON` + `WAKTU.langkah`;
   - efek khas tiap tahap di `gambarEfek()` (partikel InstancedMesh, posisi analitis dari `t`).
4. Satuan & arah: 1 ≈ 1 m maket, y atas, kamera di pojok +x,+z. Benda dengan x+z LEBIH BESAR berada di DEPAN (lebih dekat kamera, lebih bawah di layar) dan bisa menutupi yang di belakangnya.
5. Framing 9:16: lebar bingkai = 0,5625 × tinggi. Pusat aksi di pita tajam tengah (y 600–1360); subtitle ±1410 px. Rumus cepat letak layar (piksel dari atas) untuk titik p dengan target T: `960 + ((p.x−T.x + p.z−T.z)/1,414 × 0,545 − (p.y−T.y) × 0,839) × 1920/h`.

Potongan inti:
```js
// petak melayang: sisi pakai tekstur lapisan (ulang sesuai lebar), atas rumput, bawah gelap + batu gantung
const P2=petak({x:14,z:5,lx:11,lz:11,y:2.0,tebal:3.4});           // P2.x0..x1, P2.z0..z1, P2.y

// jalur butir: [x,y,z,detik lewat]. Ujung tiap ruas HARUS di dalam rentang x0..x1 / z0..z1 petak tujuan
const JALUR=[[-.6,10.9,-.3,4.85],[.5,6.6,.6,6.0], /* … */ [42.75,-.86,42.88,26.95]];
const KJL=new THREE.CatmullRomCurve3(JALUR.map(p=>new THREE.Vector3(p[0],p[1],p[2])),false,'centripetal');
// parameter butir dari waktu: segmen i -> (i + pecahan)/(n-1) lalu KJL.getPoint(u)

// ukuran tetap di layar: uk = satuan dunia per piksel
const uk=h/H; butir.scale.setScalar(uk*65); halo.scale.setScalar(uk*170);   // inti r .2 -> 13 px, halo 170 px

// tilt-shift CSS (di atas kanvas, di bawah teks)
#tsA{top:0;height:600px;backdrop-filter:blur(2.5px);mask-image:linear-gradient(#000 30%,transparent)}
#tsB{top:0;height:372px;backdrop-filter:blur(6px);mask-image:linear-gradient(#000 35%,transparent)}
```

## Gambar uji adegan 1
**Detik potret yang disarankan: `mf.py potret <proyek> --t 0.3,1.6,4.4,6.0`** (hook dekat, hook + judul, seluruh dunia, petak pertama). Periksa:
- **0,3 dtk:** benda ujung (keran/colokan/piring) terlihat di pita tengah, sudah ada gerak (air mengucur, mobil, pohon), bagian atas & bawah layar ter-blur halus, rumah/benda lain tidak menutupi benda ujung.
- **1,6 dtk:** judul 2 baris di atas terbaca, label ujung tidak menabrak judul, subtitle bergaris tinta.
- **4,4 dtk:** SEMUA petak masuk layar (dari awan teratas sampai petak terbawah), sisi tanah berlapis terlihat di tiap petak (≥4 lapisan, batu gantung di bawah), titik-titik rute putih terlihat di seluruh jalur, celah antar petak tersambung benda (air terjun/pipa).
- **6,0 dtk:** butir bercahaya + jejak terlihat, aliran bercahaya mulai mengisi, peta rute di atas dengan langkah 1 menyala, label tahap tidak menutupi butir.
- `error halaman: tidak ada`. Halaman butuh ±25 dtk untuk dimuat pertama kali (membangun dunia); render ±0,5–0,7 dtk/frame.

## Jebakan yang sudah pernah terjadi → perbaikannya
- **Butir & aliran tak kelihatan di bingkai jauh** (ukuran dalam satuan dunia: di bingkai 52 jadi 1–2 px) → ukuran dari piksel (`uk=h/H`), lihat potongan di atas.
- **Rumah di depan menutupi keran di hook** → benda dengan x+z lebih besar ada di depan; kosongkan area di depan benda ujung (taman, pohon kecil), pagar jangan di antara benda ujung dan kamera.
- **Air terjun jatuh ke celah kosong** (ujung air terjun di luar petak tujuan) → titik akhir ruas yang menyeberang harus di dalam `x0..x1`/`z0..z1` petak berikut; cek busa/cipratan juga di situ.
- **Judul menutupi petak teratas di gambar seluruh dunia** → judul pembuka ditaruh di hook (dekat), gambar seluruh dunia dibiarkan bersih; judul penutup boleh dipakai bila bingkai penutup cukup besar (h 66, target ±(11,1,5.5) pada contoh) sehingga awan teratas di bawah 470 px.
- **Pipa kaca terlalu bening, klem tampak seperti cincin hitam melayang** → pipa opacity .55 + emissive .18, klem warna terang `#9DB3C6`, jumlah klem = panjang ÷ 1,5.
- **Pipa jadi "pegas"/melingkar di ruas pendek** → titik pipa terlalu rapat dengan belokan tajam + klem tetap 5 buah; jarangkan titik, tegangan kurva .15, klem sesuai panjang.
- **Butir tertutup saat lewat di dalam pasir/tanah** → halo `depthTest:false`; partikel efek yang harus terlihat lewat kaca ditaruh di antara isi dan kaca (z isi 20,50 → partikel 20,53 → kaca 20,58).
- **Label terpotong di tepi kiri** (lebar huruf Fredoka diremehkan .58 em) → perkiraan .68 em + 60 px jarak siku.
- **Label tertutup peta rute** → batas atas label y ≥ AMAN.atas + 250.
- **Label menabrak judul di hook** → label ujung diarahkan ke bawah-kanan (`dx 170, dy 230`) selama judul tampil.
- **Nama langkah di peta rute dobel dengan label 3D** ("HUJAN" dua kali) → peta rute cukup ikon.
- **Fungsi `hindari` pohon salah** sehingga 0 pohon tumbuh (tanpa error) → hitung pohon di potret; untuk petak padat pakai daftar posisi manual.
- **`mf.py kata` meleset sampai 1 dtk** pada klip yang punya jeda panjang ("rumahmu…") → pakai cap waktu ElevenLabs.
- **Render gagal "No space left on device"** walau file proyek kecil (proses lain memenuhi disk) → cek `df -h` sebelum render; MP4 30 dtk butuh ±50 MB + ruang profil Chrome.

## Revisi cepat
- **Kalau terasa kosong/mainan polos** → tambah 10 detail hidup per petak: semak, lampu jalan, bebek/perahu, mobil, burung, pagar, batu sungai, bunga, cerobong; satu mesin kecil bergerak per petak industri.
- **Kalau rasa miniaturnya kurang** → tilt-shift lebih kuat (blur 4 + 9 px, pita tengah lebih sempit), elevasi 35°, warna lebih pastel, bayangan lebih lembut (`radius` 6).
- **Kalau alurnya membingungkan** → perlambat butir di tahap penting (titik `JALUR` lebih rapat waktunya), perbesar halo, tambah label baris kecil "dari … ke …", peta rute boleh diberi nama langkah (opacity teks node).
- **Kalau petak tampak terpisah-pisah** → kecilkan celah (3 satuan), tambah penyambung di setiap celah (pipa, jembatan, kabel, air terjun), awan di bawah celah.
- **Kalau mau topik lain** → ganti isi bagian 3, `JALUR`, `KAM`, `TUNJUK`, `RUTE_LANGKAH`/`IKON`; palet `senja`/`tropis` supaya tidak kembar dengan contoh.
- **Kalau terlalu lambat dirender** → `SUN.shadow.mapSize` 1024, kurangi pohon (`hiasPohon` n) dan partikel (`NA` 200), matikan bayangan awan.
- **Kalau ingin 16:9** → lihat "Versi 16:9" di kerangka adegan.
