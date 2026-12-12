# Gaya: Boneka Kertas

> Animasi potongan kertas di atas kraft bertekstur: tokoh boneka bersendi paku kuningan yang bergerak patah-patah ala stop-motion, kata kunci ditempel sebagai huruf guntingan surat kaleng, catatan spidol, dan halaman yang disobek sebagai transisi. Akar dari seri asli kami "Dinosaurus belum punah" (kolase dino kertas, 9 transisi kriya); contoh bawaan: "Kenapa kucing suka masuk kotak?".

## Cocok untuk · tidak cocok untuk
**Cocok:** "kenapa …?" tentang hewan & kebiasaan sehari-hari (kucing, ayam, semut), fakta unik yang jahil, sains ringan dengan satu studi/angka, sejarah benda rumah, perbandingan "dengan vs tanpa", konten anak–dewasa yang hangat dan lucu.

**Tidak cocok:** berita duka, bencana, kekerasan (rasa kriya terasa meremehkan) · data padat banyak angka sekaligus (pakai gaya grafis data/peta) · mesin yang harus dibongkar bagian per bagian (pakai isometrik) · topik yang butuh wajah tokoh nyata.

## Ciri wajib
1. **Semua benda = potongan kertas** lewat `kertas(c,titik,warna,{tepi,tinggi})`: tepi sobek putih `#FFF8EA` 4–7 px yang tidak rata, isi warna datar, serat prosedural (`POLA`, alfa .5–.6), dan bayangan jatuh lembut ke **kanan-bawah** (offset = tinggi × (0,5 ; 1), blur = 1,6 × tinggi). Benda yang lebih "dekat" ke kamera = `tinggi` lebih besar (3 untuk detail, 6–9 untuk benda, 14–24 untuk benda di depan lensa). **Tanpa garis luar hitam, tanpa gradasi mengilap, tanpa 3D.**
2. **Latar kraft/karton bertekstur prosedural**: dinding `#C9A274` (+ cahaya lembut), lantai = lembar sobek mendatar (`lantai()`) dengan serat putih di tepi atasnya. Tekstur (serat, noda, bintik) dibuat sekali di kanvas 512 px dengan `rng()`; **dilarang foto/tekstur dari luar**. Serat bergeser 12×/dtk (`POLA.setTransform`) supaya kertas terasa "hidup" seperti stop-motion.
3. **Tokoh = boneka bersendi**: tiap bagian (badan, kepala, kaki atas/bawah, ekor 2 ruas, telinga) potongan sendiri, diputar di sendinya, dan **paku kuningan** (`paku(c,x,y,r)`, r 5–9) di setiap sendi. Bagian jauh lebih gelap (`jauh`). Kepala menghadap penonton walau badan tampak samping (lebih ekspresif). Mata besar berkilau, kedip, lirikan (`lx/ly`), pupil melebar saat kaget.
4. **Gerak tokoh 12 fps** (`q12(t)` untuk semua pose & properti) + tepi sobek "mendidih" 3 bingkai (`boil:1`) = rasa stop-motion. **Kamera, transisi, huruf guntingan, dan spidol tetap halus 30 fps** (kalau kamera ikut 12 fps, video terasa macet, bukan stop-motion).
5. **Huruf guntingan (surat kaleng)** `guntingan()`: tiap huruf di kertas sendiri (8 pasangan warna `RC`), font acak dari Titan One / Abril Fatface / Staatliches / Rammetto One, miring ±7°, naik-turun ±8 %, **ditampar masuk** (skala 1,9 → 1 dengan pantulan) **per kata tepat saat diucapkan** (`at` = daftar detik kata). Hanya untuk 1–3 kata kunci per adegan. Ukuran 92–150 px di 1080×1920; lebar otomatis dipaskan ≤ 860 px (`maks`).
6. **Spidol** (Permanent Marker): label 56–74 px ditulis kiri→kanan (`spidol()`), panah/lingkaran/coretan tergambar (`goresan()`, tebal 7–14 px), merah `#C8322A` atau tinta `#2B1D14`, beri `halo` krem bila di atas latar ramai. Tanpa bunyi spidol.
7. **Palet set A "Kardus siang"**: kraft `#C9A274` (terang `#DDBE8E`, gelap `#A88356`), kardus `#C08F57` / sisi `#9C6F3E` / dalam `#5A3A1E`, lantai `#8E6A43`, tinta `#2B1D14`, aksen lava `#E4572E`, kuning telur `#FFD23F`, hijau pakis `#3F7D4E`, krem tulang `#F3E7CF`, toska `#2F8F83`. Adegan "malam" `#2E3B5E` untuk kontras hangat-dingin.
8. **Subtitle = tulisan spidol** (`sub` bawaan mesin): Permanent Marker 68 px krem `#FFF6E3` berbayang, kata kunci kuning telur `#FFD23F`, `y:.80`, `maks:3`. Huruf guntingan di atas layar (y 290–520) dan subtitle di bawah, objek utama di tengah (y 600–1450).
9. **Satu lapisan hidup per adegan**: jam dinding berdetak, gorden berayun, lampu gantung berayun, bintang berkedip, kipas sinar berputar, konfeti, angin kertas. Plus satu benda depan (daun, debu kertas) di kedalaman 1,3 untuk paralaks.
10. **Transisi kriya, tidak boleh berulang dalam satu video**, sebaiknya lahir dari isi: halaman disobek ke atas (`sobekAtas`), zoom masuk ke lubang/mata yang gelap, benda kertas raksasa lewat lensa (`lewatLensa`), tutup kardus menutup layar (`tutupFlap`). Ide lain: kertas diremas lalu dibuka, amplop dibuka, gunting memotong layar, kartu dibalik, tetes tinta meluber.

## Yang boleh berubah per video
Ganti minimal 3 dari: palet, latar, tokoh, set font guntingan, lapisan hidup. Tiga set siap pakai:

| Set | Suasana | Palet inti | Font guntingan + spidol |
|---|---|---|---|
| A "Kardus siang" (contoh) | kamar kraft, kardus, sore hangat | kraft `#C9A274`, lava `#E4572E`, telur `#FFD23F`, hijau `#3F7D4E` | Titan One / Abril Fatface / Staatliches / Rammetto One + Permanent Marker |
| B "Buku tulis sekolah" | kertas bergaris, krayon, cerah | kertas `#F4EEDC` + garis biru `#8FB3D9`, merah `#E4403A`, biru `#2E5AA7`, kuning `#FFC94A` | Bungee / Bevan / Oswald / Lilita One + Caveat Brush |
| C "Koran senja" | kertas koran abu, judul tabloid | koran `#E8E2D3`, tinta `#1E1E1E`, merah koran `#C2272D`, kuning stabilo `#FFE24A` | Rubik Mono One / Playfair Display / Anton / Alfa Slab One + Rock Salt |

Tokoh baru = fungsi baru di bagian 5 (contoh: `kucing`, `kepalaKucing`, `kucingTidur`): susun dari `halus()` (kurva lewat titik kendali), `kapsul()` (tungkai), `elipsP()`, tiap bagian `kertas(..,{boil:1})` dan `paku()` di sendi. Warna tokoh di `BULU` (bulu, gelap, jauh, krem, hidung, telinga, iris).

## Kerangka adegan Shorts 30–60 dtk

| Detik | Adegan | Kamera | Isi |
|---|---|---|---|
| 0–3 | Hook aksi | sedikit lebar → dorong | tokoh melakukan hal yang dikenal semua orang (lompat ke kotak), judul guntingan ditampar per kata |
| 3–6 | Jawaban singkat | dorong ke tokoh | reaksi tokoh + 1 kata kunci guntingan + panah spidol |
| 6–12 | Bukti / studi | lebar → dorong ke A → geser ke B | perbandingan "dengan vs tanpa" berdampingan, kartu label dipaku, alat ukur kertas (meteran, kalender, termometer), sumber kecil di atas |
| 12–16 | Detail dekat | zoom masuk (transisi) → tarik balik | close-up benda/tokoh, satu kata kunci |
| 16–23 | Alasan kedua | pelan, sedikit miring | penampang benda (dibelah), panah proses, angka guntingan |
| 23–30 | Penutup | crane mundur | benda berubah (kardus → benteng), konfeti, kata kunci terbesar |

Video 45–60 dtk: ulangi blok "Bukti" + "Detail" untuk alasan ketiga, dan beri satu adegan tenang ±2 dtk tanpa teks baru di tengah. **Versi 16:9:** tokoh & benda di sepertiga kiri, guntingan di kanan atas, subtitle `y:.86`; kandang/perbandingan cukup berdampingan lebar.

## Gerak & transisi
- Tokoh tidak pernah diam: napas, kedip tiap ±3 dtk, lirik ke benda yang dibahas, ekor/telinga bergoyang; ganti pose tiap 1–2 dtk.
- Muncul kartu/label: `E.back` 0,3 dtk dari skala 0 + sedikit putaran, lalu paku. Huruf guntingan: jeda .045 dtk per huruf, keluar menyusut sambil berputar (`keluar`).
- Lompat: lintasan busur (`sin(k·π)`), badan miring mengikuti arah, kaki terentang; mendarat → benda memantul (`goyang` pegas) + debu kertas + getar layar 8–10 px 0,35 dtk.
- Kamera: tiap adegan `kamera([[detik,x,y,zoom,miring,easing],…])` + `goyang()`. Zoom diinterpolasi logaritmik. Dorongan pelan 1,0 → 1,3; zoom-masuk transisi sampai ×26 dengan `E.in`.
- Transisi: sobek 0,62 dtk (tepi menanjak dipercepat `k²`, serat krem di tepi, bayangan di halaman baru) · lensa 0,7 dtk (adegan ganti di tengah) · tutup kardus 0,75 dtk (menutup `E.io`, selotip, membuka).
- Hindari: crossfade polos, benda muncul tanpa animasi, tokoh meluncur tanpa langkah, dua transisi sama dalam satu video, kilatan putih.

## Suara
- **VO** narator hangat-jenaka, kalimat pendek, angka dieja ("tiga puluh derajat"). Lewat `el.py vo` (v4 Turbo, suara Jefri); bisa dipercepat 1,05–1,08× dengan `ffmpeg -af atempo=1.08` (lalu waktu kata dibagi 1,08). Pakai `--timestamps` supaya waktu kata tepat.
- **Musik:** instrumental ceria/jenaka (pizzicato, marimba), vol .18–.22, diredam otomatis saat VO. Pakai ulang `02-ceria-fakta-60s.mp3`.
- **SFX pelan & jarang (maks 3, vol .2), hanya di jeda VO:** kertas disobek (transisi sobek), kardus tertutup (transisi tutup), satu bunyi tokoh di akhir (meong/kokok). Tanpa bunyi spidol, tanpa bunyi tiap huruf ditampar.

## Cara membangun
Mulai: `MF_PORT=<port> python3 scripts/mf.py baru <proyek> --dasar boneka-kertas` → buka `<proyek>/index.html?debug=1`.

**Peta `scene.html`** (cari `== n.`):
1 PALET & WAKTU (`P`, `BULU`, `KATA_CONTOH`, `K()`, `WAKTU`) · 2 ALAT KERTAS (`SERAT/POLA`, `kertas`, `bidang`, `paku`, `selotip`, `halus`, `kapsul`, `elipsP`, `persegi`, `q12`) · 3 KAMERA (`kamera`, `pasang`, `layar`, `goyang`) · 4 HURUF & SPIDOL (`guntingan`, `spidol`, `goresan`, `lengkung`) · 5 BONEKA KUCING (`kepalaKucing`, `kucing`, `kucingTidur`) · 6 BENDA (`kardus`, kandang, `meteran`, `kalender`, `termometer`, `tikusMainan`, `tong`, `bendera`, `matahariKertas`) · 7 LATAR (`dinding`, `lantai`, `awan`, `bintang`, `VINYET`) · **8 ADEGAN** (`adeganA`..`adeganE`) · 9 TRANSISI (`sobekAtas`, `lewatLensa`, `tutupFlap`) · 10 SCENE (urutan adegan per frame, subtitle, audio).

**Urutan untuk topik baru:**
1. Tulis naskah, buat VO dengan `--timestamps`, isi `SCENE.audio.vo`, jalankan `mf.py kata` (atau tulis `kata.js` dari alignment).
2. Ganti `WAKTU` di bagian 1: tiap kejadian = `K('kata', n)` (n = kemunculan ke-n kata itu, mulai 0). Jadi saat VO diganti, adegan ikut bergeser sendiri.
3. Tulis ulang isi `adeganA..E` (latar, benda, tokoh, teks). Kerangkanya tetap: `kamera()` → `dinding()` → lapisan belakang `pasang(c,cam,.5)` → `lantai()` `pasang(c,cam,.85)` → benda & tokoh `pasang(c,cam,1)` → benda depan `pasang(c,cam,1.3)` → `layar(c)` → guntingan/spidol.
4. Atur urutan & transisi di `SCENE.frame` (bagian 10). Transisi baru = fungsi `(c,t,a,dur,lama,baru)` yang menggambar adegan lama/baru lalu efeknya di `layar(c)`.
5. Tokoh/benda baru ditambahkan di bagian 5/6; bagian 2–4, 7, 9 biasanya tidak disentuh.

**Memanggil kardus & kucing** (koordinat dunia 1080×1920 pada zoom 1):
```js
kardus(c,610,1430,{w:520,h:330,dx:130,dy:-84,tutup:[-.15,.5,-.5,.25],goyang:sq,tulisan:'↑ ATAS ↑',
  isi:cc=>{kepalaKucing(cc,-10,-200-naik,.95,{lx:lirik,pupil:.85});}});      // isi digambar di antara bukaan & muka depan
kardus(c,290,1172,{w:300,h:210,lubang:{x:0,y:-100,r:64},isiLubang:cc=>{…}});   // kotak sembunyi berlubang
kucing(c,190,1430,{s:1.05,turun:22,kd:[.1,.05],kb:[-.25,-.2],lutut:[-.4,-.3,.9,.8],ekor:[-.9,.6],kepala:{pupil:1}});
```
Opsi kepala: `buka` (kelopak), `pupil` (.15 celah – 1 bulat), `lx/ly`, `senang` (mata ^ ^), `telinga` (0 tegak – 1 rebah), `bulu` (berdiri), `mulut` ('w'|'o'), `mahkota`, `miring`.

## Gambar uji adegan 1
`MF_PORT=<port> python3 scripts/mf.py potret <proyek> --t 0.3,1.2,3.6` lalu buka `lembar.jpg` (dan `.potret/00.jpg` ukuran penuh). Wajib terlihat:
- **0,3 dtk:** tokoh sudah bergerak (goyang pantat/napas), kardus & latar lengkap; tepi sobek putih dan bayangan ke kanan-bawah ada di SEMUA benda; tidak ada bagian tokoh yang mengintip dari kardus sebelum waktunya.
- **1,2 dtk:** tokoh di udara, judul guntingan sedang ditampar per kata, huruf tidak keluar dari x 70–930.
- **3,6 dtk:** kepala muncul dari kardus, mata & paku sendi jelas di ukuran lembar kecil, subtitle spidol tidak menimpa benda utama.
- `error halaman: tidak ada`. Cek juga satu detik di tengah tiap transisi (mis. 5,9 · 11,6 · 16,0 · 23,5).

## Jebakan yang sudah terjadi → perbaikan
- **Transisi tutup kardus tidak tampak** (tutup kiri tergambar ke luar layar) → tutup kiri `scale(+k)` dari x 0, tutup kanan `scale(−k)` dari x W.
- **Benteng sudah jadi sejak awal adegan** karena `K('itu')` menangkap "kotak **itu** tempat…" di kalimat 2 → kata yang muncul lebih dari sekali pakai indeks: `K('itu',1)`, `K('kotak',4)`.
- **Kucing yang masuk kardus tertutup bukaan gelap** (digambar sebelum kardus) → kucing yang turun ke dalam digambar lewat `isi` kardus (di antara bukaan dan muka depan).
- **Telinga mengintip dari kardus sebelum waktunya** (goyang sinus kecil membuat `naik > 0`) → goyang hanya bila animasi sudah mulai, dan kepala awal cukup dalam (−200).
- **Judul guntingan 13 huruf lebih lebar dari layar** → `guntingan()` memaskan lebar ke `maks` (bawaan 860 px) dan pusat teks x 500 (tengah zona aman, bukan 540).
- **Label kandang bertabrakan dengan guntingan saat kamera mendorong** (label menempel di dunia, ikut naik) → label jadi kartu kertas dipaku di jeruji atas (y 668), guntingan di layar y 320–450.
- **Sumber studi tertimpa label meteran saat zoom** → sumber kecil (40 px) di ruang layar paling atas (y 214), bukan di dunia.
- **Cahaya hangat tembus ke bawah lantai kardus** → `clip()` ke bagian dalam kardus sebelum menggambar lapisan cahaya.
- **Termometer & tutup kardus terpotong tepi kanan** saat kamera zoom 1,12 → benda penting x ≤ 800 di dunia bila pusat kamera ±450.
- **Tutup kanan kardus jadi garis tipis** (arah tutup sejajar engsel) → vektor tutup dibuat tegak lurus kira-kira terhadap engsel.
- **Zoom ke lubang menampilkan wajah kucing, bukan gelap** → kucing menunduk masuk lebih dulu (mata menyala lalu terpejam), baru zoom ×26; layar digelapkan 0,18 dtk di sambungan.

## Revisi cepat
- Kalau **"kurang kertas"** → naikkan `tepi` (7–9) dan `tinggi` bayangan, serat `.7`, tambah selotip/paku di sudut kartu.
- Kalau **gerak terasa macet** → pastikan hanya tokoh/properti memakai `q12`; kamera dan huruf harus pakai `t`.
- Kalau **terlalu patah-patah / kurang lucu** → ganti 12 fps jadi 8 fps untuk tokoh (`Math.floor(t*8)/8`), tambah pantulan mendarat.
- Kalau **teks guntingan sulit dibaca** → kurangi huruf berlatar gelap (`RC`), besarkan ke ≥ 110 px, maksimal 2 kata.
- Kalau **terlalu ramai** → hapus lapisan hidup kedua (jam/gorden), kurangi konfeti, pakai 2 warna dinding.
- Kalau **latar terlalu gelap/kusam** → naikkan alfa cahaya di `dinding()` (.30 → .45), kurangi `VINYET` (.42 → .3), `grainOn(.06)`.
- Kalau **subtitle menimpa benda** → turunkan benda (lantai y ≥ 1350 tetap di atas 1480) atau pindah subtitle `y:.84`.
