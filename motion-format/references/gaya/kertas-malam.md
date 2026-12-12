# Gaya: Kolase Kertas Malam

> Dunia malam dari guntingan kertas: langit navy bertekstur karton, bintang dan bulan kertas kuning hangat, bukit-rumah-pohon berlapis dengan tepi sobek dan bayangan jatuh, semua potongan bergetar pelan seperti stop-motion, label ditulis tangan. Akar dari seri asli kami: explainer "Kenapa Bulan ngikutin kita?" (jalan malam, mobil kertas, tiang yang lewat di depan lensa).

## Cocok untuk · tidak cocok untuk
**Cocok:** pertanyaan "kenapa …?" tentang langit, alam, dan hal sehari-hari yang terjadi malam hari (bintang berkelip, Bulan mengikuti kita, kunang-kunang menyala, kenapa langit gelap, kenapa jangkrik berbunyi malam), sains anak–remaja, dongeng sebelum tidur, edukasi keluarga, konten yang ingin terasa hangat, polos, dan penasaran.

**Tidak cocok:** berita, bencana, kriminal, politik (terasa terlalu manis) · data rumit penuh angka dan tabel · mesin yang harus dibongkar bagian per bagian (pakai isometrik) · topik siang hari yang terang dan ramai (pakai kartun cel) · peta dengan garis pantai nyata (pakai peta-relief; nuansa kertas malamnya boleh dipinjam).

## Ciri wajib
1. **Semua benda = potongan kertas.** Tiap benda dibuat sekali jadi sprite (`sprite()` + `potong()`): tepi digunting kasar (`sobek`, amp 2–9 px), **serat putih** `#EEE6D2` mengintip di tepi sobek bidang besar (bukit, awan, rumah, kartu), **bayangan jatuh** `rgba(4,7,24,.5)` geser (6, 9) blur 10 ke kanan-bawah, tekstur serat (bintik terang/gelap + serat pendek) ditempel `source-atop`, kilap tipis dari atas. Tanpa garis tinta.
2. **Boil 8 fps.** Setiap sprite bergetar ±1,3 px dan ±0,35° berganti tiap 1/8 detik (`boil(t,id)`), termasuk label tulisan tangan dan panah. Bidang besar (bukit) `kuat:.5–.6` supaya tidak goyang berlebihan. Gerak kamera dan sinar tetap halus 30 fps; hanya kertasnya yang patah-patah.
3. **Palet set A (contoh):** langit `#0A1030 → #141E42 → #25305E → #333B65` (gradien, makin tinggi makin gelap) · kuning `#FFD45C` (tua `#E8B23A`) untuk bintang, bulan, jendela, sinar · mint `#9BE3C4` untuk tulisan tangan & syal · kraft `#D4BFA0` (tua `#B49C78`) untuk rumah, kartu, baju · krem teks `#FFF3D6` · bukit 4 nada `#2E3762 / #252E58 / #1B2449 / #10173A` · pinus `#2B5C5E / #1E4447`. Kuning hanya untuk benda bercahaya + stabilo kata kunci.
4. **Lapisan paralaks (8+)** lewat `pasang(c,cam,d)`: langit .22 · bintang jauh .12 · bulan .18 · awan kertas tipis .32 · bukit jauh + rumah kecil .42 · bukit tengah + rumah + pinus .6 · bidang utama 1 (subjek, alat peraga, tokoh) · rumput depan 1.4. Lapis depan d > 1 bergerak lebih banyak saat kamera dorong.
5. **Kamera selalu bergerak** (`KAM` keyframe + `E.io` + goyang `nz` 6–7 px). Hook dimulai dengan crane turun dari langit (0–2,3 dtk) sehingga desa "naik" masuk frame.
6. **Tipografi (1080×1920):** judul **Fredoka 700 104 px** krem, 3 baris, kata kunci diberi **stabilo kuning** (`.hl i`, scaleX 0→1 dalam 0,45 dtk) dengan teks navy; bayangan teks `0 6px 0 rgba(5,8,25,.45)`. Label **Gochi Hand 58–80 px** mint `#9BE3C4` (hangat: `#F2DDBB`) "digoreskan" dari kiri (`tulisTangan`, 0,6 dtk) + **panah spidol** melengkung (`panah`, lebar 5–7). Tulisan di kartu: Gochi Hand 44–46 px navy.
7. **Subtitle polos** krem Fredoka 600 64 px, kata kunci kuning `#FFD45C`, maks 4 kata, `y:.715` (di atas tokoh, di bawah kartu). Tanpa pil/kotak.
8. **Tokoh = boneka kertas sederhana** (contoh: anak duduk membelakangi kamera, topi kuning, syal mint, lengan sprite terpisah yang berputar di bahu untuk menunjuk). Wajah tidak wajib; gestur cukup. Tokoh kecil di bidang utama, bukan pusat cerita.
9. **Penjelas visual dari kertas:** kertas kalkir transparan (alpha .35–.45) untuk udara/air/gas, pita kertas kuning untuk sinar, **kartu kraft bergrafik** yang ditempel dengan selotip (`kartu()`), stabilo, panah spidol. Tidak ada ikon datar atau diagram vektor bersih.
10. **Lapis akhir:** overlay serat layar penuh (`SERAT`, mode `overlay`, bergeser 8 fps) + `grainOn(.10)` + vinyet navy ≤ .55 di tepi. Cahaya hangat = halo radial kuning (jendela, bintang, bulan) di bawah sprite.

## Yang boleh berubah per video
Ganti minimal 3 dari: palet, font, latar/dunia, tanda tangan transisi. Set siap pakai:

| Set | Dunia | Palet inti | Font judul + tangan | Transisi khas |
|---|---|---|---|---|
| A "Desa malam" (contoh) | bukit, rumah berjendela kuning, pinus, anak di bukit | navy `#141E42`, kuning `#FFD45C`, mint `#9BE3C4`, kraft `#D4BFA0` | Fredoka 700 + Gochi Hand | pohon pinus kertas lewat lensa |
| B "Pantai malam" | laut berlapis ombak kertas, dermaga, mercusuar | langit `#0F2238 → #1F4A5E`, laut `#16384A`, koral `#FF8A65`, pasir `#E3CFAE` | Baloo 2 800 + Caveat 700 | ombak kertas naik menutup lensa |
| C "Kota larut" | atap-atap, tiang listrik, jendela apartemen | langit `#2A1B48 → #5A3A6E`, gedung `#3B2F5C`, jendela `#FFC75F`, aksen merah muda `#FF8FB1` | Sniglet 800 + Patrick Hand | tiang listrik lewat lensa (versi asli) |
| D "Hutan kunang-kunang" | pohon lebar, semak, sungai kecil | langit `#0E2A2A → #1F4D47`, daun `#2F6B57`, limau `#D7F36B`, kraft `#CDB592` | Grandstander 700 + Kalam | daun raksasa lewat lensa |

Ganti palet = ubah objek `K` (bagian 1). Font = ubah `<link>` + CSS `.teksK` + font di `tulisTangan`/`kartu`/`SCENE.sub`. Tokoh lain (kucing, kakek, dua anak) = sprite baru dengan `potong()` yang sama.

## Kerangka adegan Shorts 30–60 dtk

| Detik | Adegan | Kamera | Isi |
|---|---|---|---|
| 0–5 | Hook | crane turun dari langit, lalu dorong pelan | dunia lebar sudah bergerak: bintang berkelip, bintang jatuh, tokoh menunjuk; judul 3 baris + stabilo; label tangan menunjuk dua hal yang dibandingkan |
| 5–13 | Penyebab | dorong ke "ruang di antara" (udara, jalan, air) | proses digambar dengan kertas kalkir & pita kertas; label tangan penyebab |
| 13–20 | Kasus 1 | dorong dekat ke benda pertama | label "satu titik", **kartu kraft** ditempel (bukti: grafik/angka) |
| 20–26 | Kasus 2 | **transisi benda lewat lensa** → benda kedua | label pembeda, kartu kedua berlawanan hasilnya |
| 26–30 | Penutup | tarik balik ke pemandangan lebar | ringkasan 2 baris "A: … → … / B: … → …" + tag tangan; dunia tetap hidup |
| (30–60) | Versi panjang | ulangi pola dorong → kartu → lewat lensa | tambah "bukti angka" (kartu dengan penghitung), lalu "di dunia nyata" (tokoh mencoba), rentang tenang 2 dtk sebelum penutup |

**Versi 16:9:** dunia lebih lebar, tokoh di sepertiga kiri, kartu di kanan bawah (lebar ±760); judul satu baris di kiri atas (Fredoka 96 px). Atur ulang `KAM`, posisi `BINTANG/PLANET/ANAK`, dan `x0,y0` kartu.

## Gerak & transisi
- **Boil 8 fps** di semua kertas; jangan dihaluskan. Gerak besar (hanyut awan, putar lengan, kamera) tetap halus.
- Teks judul: `wIn` per kata `back.out(1.8)` 0,6 dtk; keluar `wOut` dengan blur. Stabilo menyapu 0,3 dtk setelah kata kunci terucap.
- **Tempel kertas:** kartu/label masuk dari skala 1,3 + miring −0,25 rad → `E.back` 0,45 dtk; lepas = jatuh 120 px + putar 0,2 rad 0,3 dtk.
- **Tulis tangan:** klip dari kiri 0,6 dtk, panah digores 0,6 dtk mulai 0,15–0,2 dtk setelah teks.
- **Transisi tanda tangan:** benda kertas raksasa (pohon, tiang, ombak) melintas di depan lensa 0,75 dtk dengan jejak kabur 3 salinan; kamera pindah adegan **di balik** benda itu (pastikan layar tertutup penuh ±0,25 dtk). Selebihnya transisi = gerak kamera menyambung (crane, dorong, tarik balik). Tanpa fade ke abu-abu.
- Hindari: kertas meluncur lurus tanpa easing, semua benda bergetar dengan fase sama (pakai `id` berbeda), kamera diam.

## Suara
- **VO:** narator hangat, penasaran, kalimat pendek seperti bercerita ke anak. ElevenLabs v4 Turbo (suara Jefri) lewat `el.py vo -f teks.txt out.mp3 --timestamps`. 30 dtk ≈ 420 karakter. Tempo ×1,05–1,1 (`ffmpeg -af atempo=1.08`) bila kepanjangan.
- **Musik:** misteri sains lembut atau lo-fi malam, vol .18–.22, diredam otomatis saat VO. Jangan generate musik baru untuk contoh; pakai yang sudah ada.
- **SFX pelan & jarang (maks 3), di jeda VO, vol .15–.25:** "kilau" kecil saat dorong ke benda bercahaya, "tap" kertas saat kartu ditempel, "wus" kertas saat benda lewat lensa. Tanpa SFX di bawah kata kunci.

## Cara membangun
Mulai: `MF_PORT=<port> python3 scripts/mf.py baru <proyek> --dasar kertas-malam` → buka `<proyek>/index.html?debug=1`.

**Peta `scene.html`** (cari `== n.`):
1 PALET (`K`) · 2 KERTAS (`TEKS`, `SERAT`, `sobek`, `bulatan`, `potong`, `sprite`, `boil`, `tempel`, `tulisTangan`, `panah`) · 3 KAMERA (`KAM`, `kamera`, `pasang`, `keLayar`) · 4 DUNIA MALAM (langit, bintang jauh, bulan, awan, bukit `SP_B`, rumah, pinus, anak) · **5 ALAT PERAGA TOPIK** (bintang, planet, kantong udara, `sinar`, `kartu`) · 6 TRANSISI (`pohonLewat`, `bintangJatuh`) · 7 LAPIS AKHIR · 8 SCENE (`WAKTU`, `kata`, `sub`, urutan gambar di `frame`).

**Topik baru (urutan):**
1. Tulis naskah, buat VO **dengan `--timestamps`**, lalu waktu kata (lihat di bawah). Isi `WAKTU` dari detik kata kunci.
2. Ganti bagian 5: benda topik sebagai sprite kertas (`sprite(w,h,ax,ay,x=>{potong(x,titik,warna,{seed,serat:true})})`), proses sebagai kertas kalkir / pita, bukti sebagai `kartu()`.
3. Atur `KAM` (satu keyframe per perpindahan; dua keyframe per adegan supaya kamera tetap merayap).
4. Ganti teks `#judul` dan `#penutup`, label `tulisTangan` di `frame`.
5. Bagian 2–4, 6–7 biasanya tetap. Dunia lain (pantai, kota) = ganti isi bagian 4 dengan potongan baru, pertahankan lapisan d.

**Membuat potongan kertas:**
```js
// sekali, di luar frame: kanvas kecil berisi potongan (titik lokal, (ax,ay) = jangkar)
const SP_GELAS=sprite(200,260,100,260,x=>{
  potong(x,[[-70,0],[70,0],[86,-240],[-86,-240]],K.kraft,{seed:300,serat:true});        // badan bertepi sobek + serat putih
  potong(x,bulatan(0,-240,86,18,301,.04,18),K.mint,{seed:301,sobek:2,alpha:.6});        // permukaan air kalkir
});
// tiap frame, di lapis yang tepat:
pasang(c,cam,1); tempel(c,SP_GELAS,120,900,{s:1,rot:.02,t,id:12});                    // id beda = fase boil beda
```
Opsi `potong`: `sobek` (amp, 0 = tepi rapi), `serat`, `bayang:false`, `alpha` (kalkir), `mulus` (tepi melengkung), `kilap` (0 = tanpa kilap), `blur/bx/by` (bayangan). Bidang besar (> 1500 px) pakai `res=.5` di `sprite(...)`.

**Waktu kata yang tepat (disarankan):** `mf.py kata` memperkirakan dari jeda suara dan bisa meleset > 1 dtk pada klip panjang tanpa jeda. Karena `el.py vo --timestamps` menyimpan waktu per huruf (`out.json`), ubah jadi `kata.js`:
```bash
python3 - <<'PY'
import json
TEMPO, MULAI = 1.08, 0.4            # tempo atempo yang dipakai, dan 'at' VO di SCENE.audio
d = json.load(open('assets/audio/vo1-waktu.json')); ws, cur = [], ''
for c, a, b in zip(d['characters'], d['character_start_times_seconds'], d['character_end_times_seconds']):
    if c.isspace():
        if cur: ws.append((cur, t0, t1)); cur = ''
        continue
    if not cur: t0 = a
    cur += c; t1 = b
if cur: ws.append((cur, t0, t1))
k = [{'w': w, 't0': round(MULAI + a / TEMPO, 3), 't1': round(MULAI + b / TEMPO, 3)} for w, a, b in ws]
open('kata.js', 'w').write('window.KATA=' + json.dumps(k, ensure_ascii=False) + ';\n')
PY
```
Hapus baris `kata:[…]` contoh di `SCENE` (kalau ada, ia mengalahkan `kata.js`).

**Sinar yang berbelok (contoh topik):** `sinar(c,t,awal,akhir,benih,amp,progres,alpha,lebar)` menggambar pita kuning yang patah di tiap posisi `UJ` (kantong udara). `tekuk()` memberi sudut belok dari `nz`, `sampai()` menghitung seberapa tepat ujung sinar masuk mata (Gauss σ 55). Bintang = 1 sinar, planet = rata-rata 8 sinar → grafik kartu otomatis berbeda (simpangan ±.22 vs ±.04). Pola ini bisa dipakai ulang untuk topik "gangguan kecil yang dirata-ratakan" (fatamorgana, dasar kolam tampak bergoyang, sinyal radio).

## Gambar uji adegan 1
`MF_PORT=<port> python3 scripts/mf.py potret <proyek> --t 0.3,2.2,4.5` lalu buka `lembar.jpg`. Wajib terlihat:
- **0,3 dtk:** dunia sudah bergerak (crane turun, bintang jatuh, kelip), bulan & bintang kuning hangat, desa mulai terlihat di bawah; tidak ada layar kosong.
- **2,2 dtk:** judul 3 baris utuh di zona aman (y 200–530, lebar ≤ 860), stabilo kuning di kata kunci, label tangan pertama mulai tergores; tepi sobek + serat putih terlihat di bukit dan rumah; bayangan jatuh ke kanan-bawah.
- **4,5 dtk:** kedua benda yang dibandingkan berlabel dan terbaca di lembar kecil; subtitle (y .715) tidak menimpa kepala tokoh; potret di dua detik berdekatan (mis. 4,5 dan 4,56) berbeda sedikit = boil hidup.
- `error halaman: tidak ada`.

Sebelum render penuh, potret juga detik transisi (contoh: 19,95 · 20,2 · 20,4 · 20,6) — pastikan layar tertutup penuh saat kamera berpindah.

**Contoh bawaan (`--dasar kertas-malam`):** "Kenapa bintang berkelip, tapi planet tidak?", 30,2 dtk. 0–5,3 crane turun ke desa kertas, judul + label "bintang/planet" → 5,3–13,3 dorong ke udara: kantong kalkir hangat (kraft) & dingin (mint) berpusar, sinar kuning turun ke mata anak lalu mulai berbelok → 13,3–20,1 dorong ke bintang, label "satu titik", kartu kraft dengan grafik "kedip-kedip!" → 20,05 pohon pinus kertas lewat lensa → planet, label "cakram kecil", titik cahaya di cakram, kartu "tenang" → 26,4 tarik balik, penutup "bintang: titik → berkelip / planet: cakram → tenang". Fakta: udara dengan suhu berbeda membelokkan cahaya yang terus berubah; bintang tampak sebagai titik sehingga satu belokan langsung terasa, planet tampak sebagai cakram kecil sehingga goyangan dari banyak titiknya saling meredam (sumber di `naskah.md` contoh).

## Jebakan yang sudah terjadi → perbaikannya
- **`mf.py kata` meleset sampai 1,3 dtk** (klip 28 dtk dengan sedikit jeda; beberapa kata panjangnya 0) → subtitle & label telat. Perbaikan: buat VO dengan `--timestamps` dan ubah jadi `kata.js` (skrip di atas). Semua `WAKTU` diturunkan dari situ.
- **Musik hilang begitu VO selesai** (2 dtk terakhir hening total): peredam musik ikut berhenti saat klip VO habis. Perbaikan: tambahkan hening di ujung VO sampai durasi video: `ffmpeg -i vo.mp3 -af "atempo=1.08,apad=pad_dur=2.2" vo1.mp3`. Cek dengan mengukur kenyaringan 2 dtk terakhir MP4.
- **Sinar tampak lurus saat close-up** (belokan hanya ±4 px karena amplitudo kecil) → amplitudo `tekuk` .12 dan σ `sampai` 55; uji angka dulu (simpangan kecerahan bintang ≈ .22, planet ≈ .04) sebelum memotret.
- **Transisi pohon tunggal hanya menutup layar 1 frame**, kamera terlihat berpindah → dua pohon (skala 1,55 & 1,9, berselisih 820 px), 0,75 dtk, keyframe kamera berpindah tepat di tengah lintasan.
- **Tekstur kertas melukis di luar potongan** (mode `multiply` di kanvas tetap menggambar di piksel kosong) → tekstur transparan + `source-atop`.
- **Bintang/planet bayangannya dobel** (digambar sebelum dan sesudah sinar) → halo di bawah, sprite sekali di atas sinar.
- **Label "cakram kecil" tertutup halo planet & ujung panah** → label di sisi kiri-bawah benda (berlawanan arah sinar), panah pendek 80 px.
- **Teks "kedip-kedip!" jatuh di tepi bawah kartu** → hitung isi kartu di dalam tinggi kartu (h 280; grafik y +84…+214; teks y +246).
- **Hook terasa pelan** (pemandangan lebar diam) → crane turun 0–2,3 dtk + bintang jatuh di 0,05 dtk + kelip bintang sejak frame 0.

## Revisi cepat
- Kalau **"kurang kertas"** → naikkan `sobek` (5–9) di bidang besar, `serat:true` di lebih banyak potongan, bayangan `by` 12, overlay `SERAT` alpha 1.
- Kalau **"terlalu goyang/pusing"** → `boil` kuat .5 untuk semua, kurangi goyang kamera `nz` jadi 3 px; jangan matikan boil sepenuhnya (itu ciri gaya).
- Kalau **"terlalu gelap"** → langit `K.langit` naik satu nada (`#18245A → #3A4680`), vinyet .4, halo kuning lebih lebar.
- Kalau **subtitle menutupi tokoh/kartu** → `sub.y` .68–.74, atau geser kartu (`y0`) ke atas; tokoh boleh turun 60 px.
- Kalau **perbandingan kurang jelas** → perbesar kartu (h 320) dan beri warna garis grafik berbeda (merah bata vs hijau tua), tambahkan label tangan di ujung grafik.
- Kalau **mau versi siang/senja** → bukan gaya ini lagi; pakai kartun-cel atau dunia-2d, atau set warna senja ungu (set C) dengan bintang lebih sedikit.
- Kalau **render lambat** → kurangi `BJAUH` (150 → 90), sprite bukit `res .4`, jejak kabur transisi 2 salinan.
