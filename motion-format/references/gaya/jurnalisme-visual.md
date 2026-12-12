# Gaya: Jurnalisme Visual

> Explainer ala meja data redaksi: latar gelap pekat, peta dan penampang dari garis tipis, satu warna cyan untuk fakta dan satu merah-oranye untuk bahaya, angka raksasa yang menghitung, anotasi bergaris penunjuk, dan sumber data kecil di pojok. Contoh: "Kenapa Indonesia sering gempa?" (tiga lempeng, penampang subduksi, cincin api).

## Cocok untuk · tidak cocok untuk
- **Cocok:** "kenapa X terjadi" yang punya data dan tempat: gempa, tsunami, banjir rob, tanah turun, kebakaran hutan, polusi udara, harga pangan per daerah, sebaran penduduk, jalur kapal, perubahan iklim.
- **Cocok juga:** proses di bawah permukaan yang bisa diiris jadi **penampang**: lapisan tanah, air tanah, magma, terowongan MRT, sumur minyak, akar pohon, laut dalam.
- **Cocok:** angka yang ingin ditegaskan (laju, jumlah, persentase) dan dibandingkan (dulu ↔ sekarang).
- **Tidak cocok:** cerita tokoh, komedi, dialog, tips gaya hidup. Pakai `kartun-cel`.
- **Tidak cocok:** topik tanpa satu angka pun yang bisa dicek. Gaya ini hidup dari data; tanpa data jadi dingin dan kosong.
- **Peta relief yang indah dan berwarna alam** → pakai `peta-relief`. Gaya ini sengaja datar dan bergaris (seperti grafik berita), bukan pemandangan.

## Ciri wajib
1. **Satu dunia 3D dari garis, digambar di satu canvas 2D.** Tanpa three.js: `scene.html` punya proyeksi kamera sendiri (`keKam` → `proyek`) dan memotong poligon di bidang dekat. Peta, lempeng, penampang, dan titik data ada di ruang yang sama, jadi kamera bisa terbang dari atas peta ke samping penampang tanpa potongan.
2. **Latar gelap pekat, tidak hitam murni.** Gradasi radial `#13232A` (tengah) → `#0D1518` → `#05090B` (tepi) dengan bintik data samar. Daratan `#16262A`, garis pantai `#57797E` 1,8 px. Grid lintang-bujur tiap 2° (`rgba(63,208,201,.06)`), tiap 10° lebih tebal (.16), khatulistiwa .3 dengan label mono.
3. **Dua warna saja di atas netral:**
   - **cyan `#3FD0C9`** = fakta, data, benda yang dijelaskan (lempeng, panah, angka laju, kata kunci subtitle);
   - **merah-oranye `#FF5A3C`** = bahaya/peringatan (batas lempeng, gempa, tekanan, gunung api, kata "GEMPA?").
   - Teks `#F2F4F0`, teks redup `#7F9599`/`#AFC1C4`. Jangan menambah warna ketiga; variasi lewat transparansi.
4. **Tipografi (1080×1920):**
   - **Big Shoulders Display** 900 untuk judul (118–200 px, HURUF BESAR, rata kiri, `line-height .9`) dan angka raksasa (330 px); 800 untuk judul anotasi (50–64 px) dan subtitle (80 px).
   - **JetBrains Mono** 500 untuk kicker (30 px, HURUF BESAR, spasi .08em, didahului kotak 18 px berwarna), keterangan anotasi (28 px), HUD koordinat (22 px), penggaris (24–26 px), dan sumber (24 px).
   - Teks kecil mono (22–30 px) hanya untuk tag, sumber, dan ukuran. Pesan utama selalu di Big Shoulders ≥ 56 px.
5. **Blok kepala rata kiri** di `left:70px; top:206px; width:860px`: kicker mono → judul atau angka raksasa → keterangan mono. Satu blok per adegan, masuk/keluar dengan `wIn`/`wOut`. Scrim gradasi atas (`#scrimA`, 720 px) menjaga keterbacaan, tanpa kotak.
6. **Angka raksasa yang menghitung.** `hitung(t, a, b, n)` dengan `E.out` 1,5–2 dtk, angka tabular. Unit ditaruh di samping (70 px, 2 baris), keterangan konversi di bawah dalam mono ("≈ 6,7 cm · diukur dengan GPS").
7. **Anotasi bergaris penunjuk** (`anotasi()`): kotak 14 px berbingkai di objek → garis siku 3 px menggambar sendiri → judul Big Shoulders + keterangan mono. Anotasi menempel ke titik dunia lewat `layarDi()` sehingga ikut kamera, dan dijepit ke zona aman (`o.bawah`, bawaan 1290 px supaya tidak menabrak subtitle).
8. **Garis ukur tipis di mana-mana:** penggaris skala km di kiri bawah (dihitung dari proyeksi kamera, jadi benar-benar 500 km), penggaris kedalaman di penampang (100/200/300 KM), tik pada panah gerak, HUD koordinat di atas ("LAT 8.49°LS · LON 110.00°BT · KAMERA 546 KM").
9. **Sumber selalu ada** di pojok kiri bawah (`#sumber`, y 1572, mono 24 px, label tebal cyan). Berganti per adegan lewat daftar `SUMBER` dan berkedip redup saat berganti. Bila sesuatu ilustrasi/skematik, tulis begitu ("titik gempa = ilustrasi sebaran", "skala tegak dilebihkan ±3×").
10. **Tanda tangan gerak: bidang transparan NAIK.** Lempeng/area/batang data naik dari bawah (y −7 → 0, `E.out`, 1,3 dtk) dengan tepi cyan tebal dan **tirai garis tegak** dari tepinya, lalu isi berkilat sekali dan mengendap. Garis gunung api juga "naik" sebagai batang data tegak + segitiga.
11. **Penampang yang diiris.** Bidang IRIS (`CUT`) menyapu dari barat ke garis potong; semua yang di sisi kamera dibuang, dan muka irisan menampilkan lapisan (laut, kerak, lempeng menyusup, mantel) dengan garis alir yang bergerak. Kamera berbelok 80–90° supaya muka irisan menghadap lensa.
12. **Lapisan sinematik:** vinyet, scrim atas/bawah, butiran `grainOn(.14)`, debu data di depan lensa (paralaks ikut arah kamera), guncangan kamera singkat pada momen gempa/ledakan (meluruh 1,6 dtk). **Tidak ada kilatan putih**: momen besar = cahaya merah-oranye radial + gelombang lingkaran.

## Yang boleh berubah per video (supaya tidak kembar)
| Set | Rasa | Palet inti | Font | Catatan |
|---|---|---|---|---|
| **A · Malam Data** (bawaan contoh) | mendesak, faktual | dasar `#0A1114`, cyan `#3FD0C9`, merah-oranye `#FF5A3C`, teks `#F2F4F0` | Big Shoulders Display + JetBrains Mono | bencana, geologi, laut |
| **B · Kertas Koran** | tenang, analitis | latar krem `#ECE8DF` → `#DCD6CA`, daratan `#C9C2B4`, garis `#3A3A3A`, aksen biru tinta `#1F5FBF`, peringatan `#D7263D` | Archivo Narrow 700 + IBM Plex Mono | ekonomi, penduduk, harga. Grid `rgba(0,0,0,.08)`, butiran .08, tanpa debu |
| **C · Radar Hijau** | intelijen, pemantauan | `#06110C`, aksen `#5BE38A`, peringatan `#FFB000` | Oswald 600/700 + Space Mono | polusi, kebakaran hutan, lalu lintas. Tambah sapuan radar di HUD |
| **D · Satelit Ungu** | futuristik, iklim | `#0E0B1A`, aksen `#8C7CFF`, peringatan `#FF6B4A` | Barlow Condensed 800 + DM Mono | perubahan iklim, suhu, es kutub |
- Ganti juga **tanda tangan sekunder**: penampang diiris (bawaan) ↔ batang data naik dari peta (choropleth 3D) ↔ garis muka air naik menenggelamkan peta.
- Satu set per video. Seri (Part 1, 2, …) wajib set dan posisi blok yang sama.

## Kerangka adegan Shorts 30–60 dtk
| Detik | Adegan | Kamera | Isi |
|---|---|---|---|
| 0–2,5 | **Hook data hidup** | dorong pelan dari jauh (jarak 112 → 90), miring 50° | peta garis + cincin data berdenyut sudah bergerak di frame 0; judul pertanyaan, kata bahaya merah |
| 2,5–10 | **Siapa pelakunya** | geser + miring naik ke 58° | garis batas tergambar, bidang transparan naik satu per satu tepat saat namanya diucap, anotasi menunjuk |
| 10–19 | **Angka kunci** | dorong ke lokasi (jarak 80 → 40) | angka raksasa menghitung, panah berpenggaris, pola bergerak menunjukkan arah |
| 17–19 | Iris | bidang IRIS menyapu, kamera berbelok 80–90°, miring 12° | transisi menyambung (bukan potong) |
| 19–24 | **Di dalam / penampang** | samping, dorong pelan 50 → 44 | lapisan, pengukur tekanan, momen puncak (gelombang, guncangan) |
| 24–28 | **Dampak lebih luas** | naik kembali ke atas peta | titik/batang data naik berantai + angka kedua |
| 28–33 | **Penutup** | mundur sedikit, tetap bergerak | satu garis yang menyatukan semuanya (cincin, jalur) + judul penutup besar |
- Video 45–60 dtk: tambah satu adegan "dulu ↔ sekarang" (dua angka berdampingan, garis waktu mono) atau penampang kedua di lokasi lain.
- **Versi 16:9:** blok kepala pindah ke kiri (lebar 760 px) dan dunia ke kanan; `oy` kunci kamera .5; kecilkan judul ±20%.

## Gerak & transisi
- Kunci kamera: `[t, lon, lat, y, jarak, arah°, miring°, fov°, posisiY]` dihaluskan Catmull-Rom (`kurva`). Arah 0 = dari selatan menghadap utara; 90 = dari barat menghadap timur (melihat muka irisan). Miring 50–58° untuk peta, 10–13° untuk penampang. **Jangan lebih dari 60°**: peta jadi datar seperti tangkapan layar.
- Goyang halus `nz` ±0,5° arah dan ±0,35° miring. Guncangan gempa: `nz(t*9)` ±1,1° meluruh dalam 1,6 dtk.
- Bidang naik: 1,3 dtk `E.out`, mulai 0,45 dtk **sebelum** kata namanya diucap. Tirai garis memudar setelah bidang mengunci.
- Garis batas/rute digambar dengan `sebagian(pts, k)` 2–2,4 dtk `E.io`. Garis alir (lempeng bergerak, magma) memakai `lineDashOffset = -t*kecepatan`.
- Bidang IRIS: `CUT` dari bujur 88 → garis potong dalam 2 dtk `E.io`; kembali 2× lebih cepat dari datangnya, supaya ayunan kamera ke atas tidak menampilkan penampang miring yang aneh.
- Blok kepala: `wIn` blur 14, stagger .06; keluar `wOut` 0,3–0,6 dtk sebelum blok berikutnya.
- Angka: hitung saat angkanya **diucap** (bukan saat bloknya muncul), selesai ±0,3 dtk setelah kata satuan.

## Suara
- **VO (v4 Turbo, suara Jefri):** tempo sedang, nada "wartawan yang menjelaskan", kalimat pendek. Angka dieja ("enam puluh tujuh milimeter"). Satu klip cukup untuk ±30 dtk; buat dengan `--timestamps` supaya waktu kata tepat (lihat Jebakan).
- **Musik:** pakai ulang `01-misteri-sains-60s.mp3` (ambient tegang), vol 0,2; mesin menurunkannya otomatis saat VO.
- **SFX maksimal 3, pelan (vol .18–.24), di jeda VO:**
  - desir digital halus saat irisan selesai;
  - gemuruh rendah + dentum teredam di momen puncak (gempa lepas);
  - dentum sinematik lembut dengan kilau elektronik sebelum kalimat penutup.
- Jangan memberi bunyi pada tiap anotasi atau tiap angka. Sunyi + musik sudah cukup tegang.

## Cara membangun
1. Buat proyek. `mf.py baru` ikut menyalin `daratan-50m.js` (garis pantai Natural Earth, domain publik):
   ```bash
   MF_PORT=9444 python3 <folder-skill>/scripts/mf.py baru <proyek> --dasar jurnalisme-visual --rasio 9:16
   MF_PORT=9444 python3 <folder-skill>/scripts/mf.py potret <proyek> --t 0.6,7.5,15,20.5,29.5
   ```
   File hilang → layar menampilkan pesan merah dan `potret` mencetak error.
2. **Peta bagian scene.html** (cari `== n.` di komentar kepala):
   - **1 PALET**: semua warna di objek `P` (ganti di sini untuk set B/C/D, plus CSS di `@HEAD`).
   - **2 TOPIK**: `PUSAT` (titik nol dunia), `B_T/B_PU/B_PS` (garis batas), `LEMPENG` (poligon + jangkar label + pola isi `isi|garis|titik`), `PULAU`, `GUNUNG` (titik data), `CINCIN` (jalur penutup), `PEN` + `slabAtas()` (profil penampang), `SUMBER`.
   - **3 WAKTU**: semua detik, diturunkan dari waktu kata VO.
   - **4 KAMERA**: `KAM`.
   - **5–6** proyeksi dan data peta: jarang disentuh.
   - **7 LAPISAN**: satu fungsi per lapisan (`gambarGrid`, `gambarDarat`, `gambarLempeng`, `gambarBatas`, `gambarGempa`, `gambarPanah`, `gambarPenampang`, `gambarGunung`, `gambarCincin`, `gambarDebu`). Topik baru biasanya menulis ulang 2–3 fungsi ini (mis. `gambarPenampang` → penampang akuifer).
   - **8 ANOTASI & UKUR**, **9 TEKS & ANGKA**, **10 SCENE** (`kata` contoh, `sub`, `audio`, `build`, `frame`).
   - Teks blok kepala tetap di `@BODY` (`#bJudul`, `#bLempeng`, …).
3. **Topik baru, urutannya:**
   1. Tentukan `PUSAT` dan kunci kamera sementara `[[0, lon, lat, 0, 80, 0, 55, 30, .56], [9, …sama…]]`, potret, pastikan wilayah benar.
   2. Isi data topik (batas/area/titik/jalur) sebagai lon/lat. Cek titik ada di darat (lihat 4).
   3. Tulis/ubah fungsi lapisan untuk benda topik (penampang, batang data, garis air).
   4. Susun `KAM`, lalu blok kepala dan `WAKTU`.
   5. Setelah VO ada: geser `WAKTU` ke waktu kata, isi `SCENE.audio`, `mf.py kata`, lalu koreksi `kata.js` dengan cap waktu (Jebakan no. 1).
4. **Cek titik darat/laut** (data 1:50 jt): pulau kecil (Krakatau, Banda Api, Ruang) tidak ada di data, titiknya akan tampak di laut. Boleh dipertahankan bila memang pulau gunung api, tapi jangan diberi label nama pulau.
5. **Pola penting:**
   ```js
   // titik dunia dari lon/lat (y = tinggi). layarDi() -> [x,y] layar atau null bila di belakang kamera
   const s = layarDi(D(110.5, -13.6, .02));
   anotasi(s, {judul:'KE UTARA', ket:'±67 mm/tahun', dx:110, dy:-170, ukuran:58}, seg(t, 12.1, 12.9));
   // bidang naik: y = -7*(1-E.out(k)); garis menggambar sendiri: jalurGaris(C, sebagian(pts, k))
   // penampang: titik di muka irisan
   const Q = (lat, y) => [CUT, y, Z(lat)];
   ```
6. **SCENE.kata otomatis:** `kata: adaKataJs ? null : KATA_CONTOH` — contoh kata hanya dipakai bila `kata.js` belum ada, jadi setelah `mf.py kata` subtitle langsung ikut suara tanpa menghapus apa pun.
7. Ukuran: scene.html ±40 KB, `daratan-50m.js` 275 KB. Satu frame ±0,1–0,2 dtk saat render.

## Gambar uji adegan 1 (wajib dicek sebelum lanjut ke suara)
Jalankan `mf.py potret <proyek> --t 0.6,2.0,7.5,20.5`, buka `lembar.jpg`, lalu periksa:
1. **Detik 0,6 (hook):** wilayah terbaca dari bentuk pantainya; cincin data berdenyut sudah terlihat; kicker + judul mulai masuk; tidak ada area hitam kosong besar.
2. **Detik 2,0:** judul utuh di blok kiri, kata bahaya merah, tidak menyentuh tepi kanan 930 px; subtitle tidak menabrak judul.
3. **Detik 7,5 (bidang naik):** tepi cyan bidang terlihat di bawah posisi akhirnya + tirai garis; anotasi menunjuk benda yang benar dan teksnya di dalam layar.
4. **Detik 20,5 (penampang):** muka irisan menghadap kamera, permukaan di ±y 800–900, kepala blok + pengukur di atasnya tanpa tumpang; penggaris kedalaman terbaca; subtitle di bawah 1450.
- Selain itu: `error halaman: tidak ada`, sumber di pojok terbaca, HUD tidak berisi `NaN`.

## Jebakan yang sudah pernah terjadi → perbaikannya
- **Subtitle meleset ±0,9 dtk di tengah klip panjang** → `mf.py kata` memperkirakan dari jumlah suku kata dan jeda; untuk VO 30 dtk satu klip, kata di tengah tergeser. Buat VO dengan `el.py vo --timestamps`, lalu tulis `kata.js` dari file `.json` (kumpulkan huruf jadi kata, tambahkan `at`). Simpan `.json` di `assets/audio/`.
- **Bidang lempeng "naik" tapi tidak terlihat naik** → dari atas (miring 55°) naik 2,4 satuan hampir tak bergeser di layar. Naik dari −7, beri tepi cyan 4,5 px + tirai tegak sampai −7, dan kilat isi sekali.
- **Isi lempeng menampilkan tepi kotak dunia** → poligon dibuat jauh melebar (bujur 70–172, lintang ±36) dan diisi gradasi radial dari pusat kamera yang memudar ke tepi; tepi/tirai hanya di simpul batas, bukan di simpul kotak.
- **Penampang terlalu dekat, permukaan tertutup blok kepala** → jarak 44–50, target `y` −3, skala tegak ±3× (bukan 3,5): permukaan di y ±850, 300 KM di ±1500.
- **Penampang miring aneh saat kamera naik kembali ke peta** → muka irisan memudar 3× lebih cepat dari datangnya (`clamp(1-kK*3)`).
- **Anotasi keluar layar** saat jangkarnya di luar pandangan kamera → pilih jangkar yang terlihat pada detik munculnya; `anotasi()` menjepit siku ke `AMAN`.
- **Anotasi bertumpuk dengan subtitle yang mengucap kata yang sama** → geser anotasi ke atas (`dy` −200 s.d. −250) atau batasi `o.bawah`.
- **Angka di blok kepala tidak ikut animasi masuk** → `wIn` memecah teks jadi kata saat `build`; `textContent` di `frame` mengganti isinya. Tidak merusak, tapi angka "0" muncul tanpa blur. Mulai hitungan segera setelah blok masuk supaya tidak terlihat.
- **Font canvas belum siap → anotasi tampil memakai font sistem** → setiap bobot yang dipakai di canvas punya `<div class="muatFont">` di `@BODY`, supaya `document.fonts.ready` menunggunya.
- **Komentar `//` di tengah objek satu baris** menelan sisa baris (aturan mesin). Di scene ini semua komentar di baris sendiri.

## Revisi cepat
- **Kalau terasa seperti slide/infografis diam** → pastikan `KAM` punya kunci tiap 2,5–4 dtk dan jarak berubah ≥ 20%; tambahkan pola bergerak (garis alir, cincin berdenyut) di adegan itu.
- **Kalau terlalu gelap/suram** → naikkan pusat gradasi latar ke `#173038`, daratan ke `#1C3035`, dan garis pantai ke `#6F959A`. Jangan menaikkan butiran.
- **Kalau teks kecil sulit dibaca di HP** → kicker 34 px, keterangan anotasi 32 px; jangan memperbesar sumber (biarkan kecil).
- **Kalau terlalu ramai** → kurangi `GEMPA` (100 → 50), matikan `gambarPulau` setelah adegan 1, dan maksimal 2 anotasi bersamaan.
- **Kalau user minta "lebih dramatis"** → miring penutup 45°, guncangan ±1,6°, gelombang 6 cincin, dan musik 0,24. Tetap tanpa kilatan putih.
- **Kalau user minta warna lain** → pakai set B/C/D di tabel; ganti `P` dan CSS bersamaan (cari semua hex cyan/merah di `@HEAD`).
- **Kalau angkanya diragukan** → ganti dengan rentang dari sumber ("50–70 mm/tahun") dan tulis sumbernya di `SUMBER` dan `naskah.md`.
- **Kalau user minta "lebih detail"** → tambah lapisan data, bukan efek: label kota (titik + mono), garis kontur kedalaman laut tiap 1.000 m, tanda tanggal di HUD, satu anotasi "ilustrasi" untuk bagian skematik.
