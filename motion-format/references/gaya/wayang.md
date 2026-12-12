# Gaya: Wayang Kulit

> Pertunjukan wayang kulit di layar kelir: kain krem bertekstur diterangi blencong yang berkedip, boneka kulit pipih bersungging emas-merah-nila dengan tatahan yang benar-benar tembus cahaya, digerakkan tangkai dengan sendi bahu-siku, dan gunungan yang menyapu layar sebagai pembuka, tirai antar-babak, dan penutup.

## Cocok untuk · tidak cocok untuk
**Cocok:** cerita rakyat lalu sainsnya ("kata dongeng … faktanya …"), asal-usul nama/tradisi, fenomena alam yang punya mitos (gerhana, pelangi, gempa, petir), nilai/budaya Jawa-Bali, pelajaran IPA/IPS SD–SMA yang butuh rasa lokal, konten Ramadan/17-an/hari wayang, perbandingan dua sisi (mitos vs fakta = sisi bayangan vs sisi warna).

**Tidak cocok:** data padat banyak angka/grafik (pakai gaya grafis data) · mesin yang dibongkar bagian per bagian (pakai isometrik) · topik keagamaan yang melarang penggambaran sosok · berita duka/bencana terkini (gunungan & tokoh raksasa terasa teatrikal) · peta & jalur (pakai peta-relief).

## Ciri wajib
1. **Kelir & panggung (dunia, kedalaman 1).** Kain kelir y 170–1300 (pada 1080×1920), krem bertingkat `#F9EBC8 → #EFDAAC → #DCBF8A → #B8945C`, tekstur tenun `TEKS_KAIN` ditempel **overlay** (bukan multiply). Pita atas **plangitan** `#2A0D09` y 110–170 dengan motif **parang** emas `#C8922A`; pita bawah gelap dengan motif **kawung**. **Gedebog** (batang pisang) y 1300–1395 tempat tangkai menancap, lantai dalang gelap di bawahnya.
2. **Blencong = sumber cahaya tunggal.** Lampu minyak berbentuk burung tergantung di tengah atas (lapisan d 1.3), nyala berkedip lewat `lampu(t)` (gabungan 4 sinus, 0,7–0,95). Semua bayangan jatuh **menjauhi blencong** (`LAMPU={x:540,y:40}`). Pendar hangat `soft-light` di kain, debu emas melayang (d 1.15).
3. **Boneka = potongan kulit pipih.** Tiap bagian digambar sekali ke kanvas cache (`cetak`) lalu ditempel per frame (`tempel`). **Sunggingan** = gradasi bertingkat 4 nada bertepi keras (`sungLin`/`sungRad`), garis **tinta** `#1B0F09` 4–5 px, prada emas `#FFF1BE/#F2C95A/#C8922A/#7A5216`, merah `#F7906A/#D8472D/#A3271C/#5E120C`, nila `#7FA3D6/#3C64A8/#22407A/#101F42`.
4. **Tatahan = lubang sungguhan** (`tatah()` → `destination-out`): deret titik (`deret`), biji (`'biji'`), cincin (`cincinLubang`), celah gigi, cincin mata. Ukuran lubang ≥ 4,5 px pada skala boneka ±0,75, kalau lebih kecil tidak terbaca di HP. Di sisi bayangan lubang inilah yang menyala.
5. **Dua sisi kelir** lewat `tampil(c,{…,sisi})`:
   - `'warna'` (depan kelir): bayangan siluet `#3A2414` jatuh ke kain, digeser menjauhi lampu, kabur 3 + 16×`jarak` px, lalu boneka berwarna.
   - `'bayang'` (sisi penonton bayangan): siluet `#120804` tajam bila menempel kelir, makin besar & kabur bila `jarak` naik (dramatis saat tokoh menerjang ke lampu), pendar emas `#FFB347` di tepi (`lighter`, blur 10 px). Kelir jadi radial `#FFE7A8 → #F6B357 → #C7671F → #6A2A0C → #1E0B04`.
6. **Tangkai & sendi.** Tiap boneka punya gapit (tangkai utama menembus badan) + cempurit di tiap tangan (`tangkai()`, cokelat tanduk `#3E2614` dengan kilap). Lengan 2 ruas (bahu, siku) dengan bulatan emas di sendi; sudut 0 = menggantung, negatif = maju/naik. Boneka **tidak pernah diam**: goyang dalang `dalang(t,benih)` (ayun ±5 px, miring ±0,025 rad).
7. **Gunungan (kayon)** sisi depan: tepi emas → pita api merah → dasar nila bertatah rapat, pohon hayat bercabang spiral berdaun, wajah banaspati di tengah batang, gapura bertingkat dengan dua penjaga, dua burung di puncak. Sisi belakang: lidah api emas di dasar merah. Dipakai 3 cara: **pembuka** (bergetar di frame 0, menyapu keluar 1 dtk), **tirai antar-babak** (skala 1,9, menyapu layar 1,2–1,3 dtk, babak baru terbuka tepat di belakang pusatnya), **penutup** (berputar masuk lalu ditancap di gedebog, getar kecil lalu diam).
8. **Ornamen topik** (benda/konsep) digambar sebagai **ornamen tatah bertangkai**, bukan ikon datar: lingkaran bersungging + tepi kelopak/lidah api + motif (kawung, mega mendung, lotus) + deret lubang. Bentuk tepi harus membedakan benda (contoh: Matahari = lidah api runcing, Bulan = kelopak bulat; jangan sama-sama bergerigi).
9. **Tipografi (1080×1920).** Judul **Rozha One** 150 px merah `#8E1F17` dengan bayangan emas 3 px; kicker **Plus Jakarta Sans 800** 52 px huruf kapital spasi .16em `#3A1A0C`. Cap babak (DONGENG/FAKTA) Rozha One 96 px + baris kecil Plus Jakarta 800 44 px. Label `label()` mesin, Plus Jakarta 800 50 px, teks krem `#FFF6E2`, garis emas `#C8922A`.
10. **Subtitle** bawaan `polos`, Plus Jakarta Sans 800 60 px, krem `#FFF3DA`, kata kunci emas `#F5B942`, **y .80** (1536 px) — selalu di area gelap di bawah gedebog/kelir. Kamera dijaga supaya tepi atas gedebog di layar ≤ ±1400 px.

## Yang boleh berubah per video
Ganti minimal 3 dari: sisi kelir per babak, palet, font, tokoh, ornamen latar. Sisi kelir per babak diatur di `VARIAN.sisi` (bagian 1); coba cepat tanpa mengedit: `index.html?sisi=bayang,warna,bayang` atau `mf.py potret <proyek> --q "sisi=bayang,bayang,bayang"`. Di sisi bayangan warna benda hilang (semua siluet), jadi perubahan warna (mis. Bulan memerah) harus dibawa oleh warna kelir (`kelirBayang(…,terang,merah)`), dan judul merah di kelir jingga perlu diganti emas `#F7CF6E`. Set siap pakai:

| Set | Rasa | Palet inti | Font judul + teks | Catatan |
|---|---|---|---|---|
| A "Kelir berwarna" (contoh, babak 0 & 2) | hangat, jelas, edukatif | kelir `#F9EBC8`, emas `#F2C95A`, merah `#A3271C`, nila `#22407A` | Rozha One + Plus Jakarta Sans 800 | sisi `'warna'`, bayangan jatuh lembut |
| B "Bayangan murni" (contoh, babak 1) | misteri, dongeng, horor ringan | kelir `#FFE7A8 → #C7671F → #1E0B04`, siluet `#120804`, tepi emas `#FFB347` | Rozha One emas `#F7CF6E` + Plus Jakarta krem | sisi `'bayang'`, kepala penonton di depan, lubang tatah menyala |
| C "Wayang beber" | naratif, kuno, seperti gulungan | kertas daluang `#E6CF9C`, soga `#6B3A1E`, nila `#22304A`, emas `#C9962B` | Kurale + Plus Jakarta Sans 700 | ganti `kelirWarna` dengan gulungan kertas (lihat bawah) |
| D "Malam biru" | tenang, sains langit | kelir pucat `#E8E6F0 → #9AA3C4`, blencong putih kebiruan, aksen `#8FD3FF` | Cormorant SC 700 + Lexend 700 | cocok untuk astronomi; sunggingan tetap emas-merah |

**Wayang beber (set C):** latar = kertas daluang memanjang dengan dua gulungan kayu (silinder `sungLin` cokelat) di atas & bawah layar, pinggir motif tumpal; adegan dilukis datar di kertas (ornamen tanpa tangkai, `bayangan:false`, tanpa blencong); kamera menggeser sepanjang gulungan seperti dibuka; transisi = kertas menggulung (tinggi panel dikalikan `1-k` dari satu sisi) menggantikan sapuan gunungan; gunungan tetap boleh untuk pembuka/penutup.

## Kerangka adegan Shorts 30–60 dtk

| Detik | Adegan | Sisi kelir | Kamera | Isi |
|---|---|---|---|---|
| 0–1 | Gunungan bergetar lalu menyapu keluar | warna | tetap, dolly pelan | frame 0 sudah emas & bergerak |
| 0,5–3,5 | Hook: benda topik besar di tengah kelir berubah (menggelap/memerah/patah) | warna | dorong pelan | judul 3 baris + pertanyaan VO |
| 3,4–4,6 | Tirai gunungan | → bayang | — | SFX kibasan pelan |
| 4–10 | Mitos/dongeng: tokoh siluet masuk berjalan, beraksi | bayang | ikut tokoh, menerjang = blur & membesar | cap "DONGENG · cerita rakyat, bukan sains", label nama tokoh |
| 10–11,5 | Tirai gunungan balik | → warna | — | — |
| 11–18 | Fakta 1: ornamen-ornamen ditancap satu per satu, label | warna | lebar lalu dorong | cap "FAKTA", garis titik emas menghubungkan |
| 18–27 | Fakta 2: proses (sinar, bayangan, aliran) digambar sebagai benang emas & partikel | warna | dekat ke benda yang berubah | label penunjuk, momen penting ±2,5 dtk |
| 27–30 | Gunungan ditancap + kalimat pamungkas | warna | tarik mundur | teks tutup di area gelap bawah, gong pelan |

Versi 45–60 dtk: tambah satu babak fakta lagi dan satu "jeda tenang" ±2 dtk (kamera melambat, debu emas, tanpa teks). **Versi 16:9:** kelir melebar (KL.x0/x1 tetap lebar), tokoh di kiri, ornamen di kanan, subtitle y .88; gunungan tirai skala 1,1.

## Gerak & transisi
- **Tokoh berjalan ala wayang:** seluruh boneka meloncat kecil `|sin(t·7)|×26 px` + miring ±0,05 rad + lengan berayun berlawanan. Masuk dari tepi layar (tidak muncul tiba-tiba).
- **Gerak lengan** lewat sudut bahu/siku dengan `E.io` 0,6–0,8 dtk; aksi kuat (menerjang, menunjuk) `E.back`. Rahang raksasa membuka-menutup `sin` saat mengancam.
- **Jarak ke lampu** adalah alat dramatis: di sisi bayangan, naikkan `jarak` 0 → 0,4 saat tokoh menerjang (bayangan membesar & kabur), turunkan lagi sesudahnya.
- **Kamera:** `KAM[babak]` kunci [detik, x, y, zoom], antar-kunci `E.io` + goyang `nz` 6–7 px + rotasi ±0,006 rad. Dorong ke benda yang sedang berubah (zoom 1,3–1,45), tarik ke 1,0 di penutup.
- **Transisi utama = sapuan gunungan** (`sapuan()` + tirai `clip`), 1,2–1,3 dtk, sudut putar dibatasi ±0,4π supaya gunungan selalu menghadap saat di tengah layar, 2 bayangan jejak (alpha .12–.24) untuk kesan cepat.
- Muncul benda: ditancap dari bawah (naik dari gedebog dengan `E.back`) atau masuk dari samping (`E.out`), tidak pernah fade di tempat.
- Hindari: fade silang, benda berputar terus tanpa tangkai, kilatan putih.

## Suara
- **VO:** narator hangat ala dalang muda (bukan suara tokoh), kalimat pendek; boleh tanda dongeng di awal ("Dalam dongeng Jawa, …") dan penegasan ("Tapi itu cuma dongeng."). ±13 huruf/dtk; contoh 351 huruf = 25,5 dtk setelah `atempo=1.05`. Satu klip per babak memudahkan menggeser waktu.
- **Musik:** misterius/lembut instrumental, vol .18–.22, fade-in ±1,2 dtk (proses file dengan ffmpeg sebelum dipakai), diredam otomatis saat VO.
- **SFX pelan & jarang (vol .15–.25), maks 3, di jeda VO:** kibasan kulit saat gunungan menyapu, **ketukan cempala** (kayu pada kotak) saat aksi puncak tokoh, gong lembut saat gunungan ditancap. Jangan gamelan ramai di bawah VO.

## Cara membangun
Mulai: `MF_PORT=<port> python3 scripts/mf.py baru <proyek> --dasar wayang` → buka `<proyek>/index.html?debug=1`.

**Peta `scene.html`** (cari `== n.`):
1 PALET (+ `VARIAN.sisi`) · 2 ALAT (`sungLin`, `sungRad`, `halus`, `bez`, `tatah`, `deret`, `cincinLubang`, `lingkar`, `cetak`, `tempel`, `lampu`) · 3 KELIR & PANGGUNG (`kelirWarna`, `kelirBayang`, `gedebog`, `blencong`, `debu`, `depanWarna`, `penonton`, `vinyet`) · 4 WAYANG (`tampil`, `tangkai`) · 5 GUNUNGAN (`GUN_DEPAN`, `GUN_BELAKANG`, `gunungan`) · **6 TOKOH** (Batara Kala: `KALA_BADAN`, `KALA_RAHANG`, lengan, `kala(ctx,st)`) · **7 ORNAMEN TOPIK** (`MATAHARI`, `BUMI`, `BULAN`, `bulanGerhana`, `sinar`) · 8 KAMERA (`KAM`, `kamera`, `pasang`, `keLayar`) · **9 BABAK** (`babak0/1/2`, `simpingan`, `ornamen`, `dalang`) · 10 SCENE (`WAKTU`, label, `sapuan`, `SCENE`).

**Topik baru, urutannya:**
1. Tulis naskah per babak (mitos → fakta), tentukan sisi kelir tiap babak.
2. Bagian 7: gambar ornamen topik baru dengan `cetak(w,h,ox,oy,fn)` — isi dengan `sungRad/sungLin`, garis tinta, lalu `tatah(c,()=>{…})` untuk lubang. Pakai `lingkar()` (jalur saja) untuk clip/stroke, bukan `bulat()` (yang langsung mengisi).
3. Bagian 6: tokoh baru. Salin pola Kala: badan (dengan kepala) satu potongan, potongan bergerak terpisah (rahang, lengan atas, lengan bawah+tangan), titik sendi di `KALA`. Ksatria = badan ramping, kepala menunduk, hidung lancip, kulit emas/hitam; raksasa = badan besar, mata bulat, taring.
4. Bagian 9: isi tiap babak (urutan: kelir → ornamen/tokoh → gedebog → debu → blencong → latar depan → vinyet). Benda bertangkai lewat `ornamen(c,img,x,y,s,t,benih,sisi)`; tokoh bergerak lewat `tampil(c,{gambar:cx=>kala(cx,st),ox,oy,x,y,s,a,sisi,jarak})`.
5. Bagian 10: `WAKTU` dari `kata.js` (detik kata kunci), `LAB_W`, `KAM`, teks DOM (`#judul`, cap, `#tutup`), `sub.kunci`.
6. Suara → `mf.py kata` → geser `WAKTU`, potret, perbaiki.

**Peta koordinat dunia:** kelir 170–1300, gedebog 1300–1395, puncak tokoh berdiri ±400 (skala .72), ornamen besar di 450–1100. Teks layar: judul/cap 205–560, subtitle 1536, teks tutup 1468–1620.

## Gambar uji adegan 1
`MF_PORT=<port> python3 scripts/mf.py potret <proyek> --t 0,1.6,2.8,3.95` lalu baca `lembar.jpg`:
- **0 dtk:** gunungan memenuhi tengah layar, emas & tatahan terlihat, sudah miring/bergerak; kelir & blencong tampak di belakang.
- **1,6 dtk:** benda topik besar di tengah kelir dengan bayangan jatuh lembut ke kain; judul terbaca (Rozha merah di krem), tidak menutupi benda; subtitle di area gelap bawah, bukan di gedebog.
- **2,8 dtk:** perubahan hook sudah jelas (warna/bentuk), pendar menyebar ke kain, masih ≥ 0,4 dtk sebelum tirai gunungan.
- **3,95 dtk:** gunungan tirai menutup sebagian besar layar, sisi babak berikutnya terlihat di belakangnya (tidak ada frame kosong/putih).
- Lubang tatahan terbaca di ukuran lembar (bila tidak, perbesar lubang), `error halaman: tidak ada`.

Sebelum render penuh, potret juga: detik tokoh menerjang (blur sisi bayangan), detik label bergantian, dan detik gunungan penutup ditancap.

**Contoh bawaan (`--dasar wayang`):** "Kenapa ada gerhana bulan?", 30 dtk, 3 babak: (0) Bulan ornamen menggelap lalu memerah + judul; (1) sisi bayangan, Batara Kala berjalan masuk, menelan Bulan (kelir meredup merah, ketukan cempala), lalu Bulan lolos lagi — cap DONGENG; (2) depan kelir: Matahari api, Bumi naik dari gedebog, Bulan masuk, garis segaris, kerucut bayangan Bumi, sinar emas menyerempet atmosfer, dibelokkan & memerah menuju Bulan, titik biru terhambur; gunungan ditancap + "Bukan ditelan raksasa, tapi bayangan Bumi." Fakta: NASA Science — Bumi di antara Matahari dan Bulan; Bulan merah karena cahaya dibelokkan atmosfer Bumi dan biru dihamburkan.

## Jebakan yang sudah terjadi → perbaikan
- **`bulat()` dipakai untuk clip di dalam `tatah`** → ikut mengisi dengan destination-out, Bulan berlubang besar di tengah; di Bumi, `bulat()` untuk garis tepi menimpa pulau-pulau → pakai `lingkar()` (jalur saja) untuk clip/stroke.
- **Tekstur kain abu-abu ditempel `multiply`** → seluruh kelir jadi kusam abu-abu → `overlay` (abu-abu 50 % netral).
- **Bulan bertepi gerigi** terbaca seperti Matahari/roda gigi → tepi kelopak bulat; Matahari saja yang lidah api runcing.
- **Gunungan tirai tidak terlihat:** sudut putar penuh 2π membuat gunungan tegak-tipis tepat di tengah layar, dan `E.io` membuatnya melintas tengah dalam 0,2 dtk → putar dibatasi ±0,4π, kurva setengah linear, durasi 1,2–1,3 dtk.
- **Semua siluet sisi bayangan buram** (blur dasar 1 + 14×jarak) → blur hanya bila `jarak > .1`; boneka menempel kelir harus tajam.
- **Mulut & wajah raksasa hilang di siluet** → gigi diberi celah tembus, mata = cincin lubang (pupil tetap gelap), rahang membuka sampai .6 rad, hidung dibuat menonjol.
- **Mahkota tokoh menabrak cap DONGENG** → skala tokoh .72 dan tokoh mundur sesudah aksi puncak.
- **Subtitle jatuh di atas gedebog terang** → `sub.y=.80` dan kunci kamera dijaga (tepi gedebog ≤ ±1400 px layar).
- **Cap FAKTA menimpa Matahari & pita plangitan** → cap rata kanan (`padding-right:150px`), `top:262px`.
- **Label tetap tampil setelah lompat waktu** (potret/render tidak urut) → di awal `frame(t)` semua label disembunyikan (`atur(t,1e9)`), babak yang tampil menyalakan labelnya.
- **Label pindah sisi dan menutupi tokoh** (teks terlalu panjang untuk sisi kanan) → `dx` lebih kecil supaya muat di kanan zona aman.
- **Kerucut bayangan seperti kotak abu-abu** → ujung meruncing (`ujung .42`), gradasi memudar ke 0, penumbra tipis terpisah, tepi titik emas.
- **Bayangan gunungan meleset jauh** (dihitung dari koordinat lokal 0,0) → `tampil` menerima `lx/ly` (posisi dunia untuk arah bayangan).
- **Simpingan (deret wayang tepi) mencuri perhatian & menumpuk saat zoom** → digelapkan `brightness(.58)`, hanya di babak hook.
- **Kepala penonton terbaca seperti gelembung bercincin** → tepi cahaya hanya busur atas.
- **Label 4 sekaligus berdesakan di sekitar Bumi** → label lama hilang dulu (15,45) sebelum label baru (15,75).
- **Hook terlalu singkat:** Bulan baru memerah 0,4 dtk sebelum gunungan menutup → perubahan hook selesai ≥ 0,4 dtk sebelum tirai (merah 2,15–2,9, tirai 3,35).
- **Kelir krem luas terasa mati** di babak sains yang lebar → bayang asap blencong (gumpalan cokelat sangat tipis, `multiply`) naik pelan di kain.

## Revisi cepat
- Kalau **"kurang wayang"** → perbanyak & perbesar tatahan, tambah deret simpingan, perlihatkan tangkai lebih tebal, pakai sisi bayangan lebih lama, gunungan lebih sering (tiap ganti babak).
- Kalau **terlalu gelap/kusam** → naikkan `P.kelir[0]`, kurangi vinyet (.4), pendar blencong `.55 → .7`.
- Kalau **tokoh kaku** → tambah loncat jalan, ayun lengan, rahang/kepala bergerak tiap 1 dtk, `dalang()` lebih besar.
- Kalau **siluet tidak terbaca** → profil wajah lebih tegas (hidung/mahkota menonjol), lubang mata & gigi lebih besar, kurangi `jarak`.
- Kalau **terlalu ramai** → hapus simpingan & debu, kurangi label jadi 2, pakai satu ornamen per babak.
- Kalau **teks tertutup** → judul/cap pindah sisi (rata kanan), subtitle tetap y .80, cek tepi gedebog di layar.
- Kalau **mau lebih sinematik** → zoom kamera lebih dalam saat momen penting (1,5), jarak bayangan 0,5 saat aksi puncak, tambah jeda tenang 2 dtk sebelum penutup.
