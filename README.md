# JECS 2027 — Landing Page (redesign dari template Woopicx)

Landing page satu file untuk **Jogja Entrepreneur Creator Summit 2027**, dibangun ulang 1:1 mengikuti desain template yang di-upload ("Needle & Bone" by Woopicx): headline condensed raksasa yang **di-tinta live oleh jarum**, blok warna saturasi tinggi, objek 3D, marquee miring, grid portfolio dengan filter, countdown, dan form — diisi penuh dengan copy dari `draft copy LP JECS.docx`.

Palet warna **diekstrak langsung dari poster resmi yang di-upload**: cream peach `#FBF5EA` (background poster event), vermilion `#EF4F31` (headline poster / tinta jarum), magenta `#CC3A50` (slash "SUMMIT 2027"), gold `#FBE572` (pill "SPEAKER" & strip "COMPETITION"), plum-ink `#231F26` (display type poster lomba), soft peach `#F3C8C2`.

**Update v3 — perbaikan menyeluruh tumpukan teks + tone:**
- **Audit tumpang-tindih geometris** (script `scripts/overlap_audit.py`, 6 viewport 1440–375px) membandingkan kotak semua node teks + verifikasi piksel (diff render dengan elemen disembunyikan) untuk setiap kandidat. Hasil akhir: **0 overlap**.
- **Perbaikan nyata yang ditemukan & dibereskan:**
  1. Hero — paragraf lede menabrak headline "GROWTH" di 1024–1300px (dan tersembunyi juga di 1440): lede kini di baris grid tersendiri (row 3) di bawah judul.
  2. Tickets — badge "Rp150k" absolut menimpa judul mega: badge kini dalam flex flow `.tickets-head` sejajar judul (wrap di layar sempit; stack kolom di mobile dengan jarak aman).
  3. Stiker hero — teks "Rp150k/Festival" keluar lingkaran (22px melewati viewport di 375px!): ukuran/padding disesuaikan agar selalu muat (desktop 38px, mobile 33px).
  4. Book — paragraf "Seat is limited…" melewati batas section 5px & pill role "Professional" tidak wrap di 375px: `max-width:min(36ch,100%)` + `flex-wrap` pada `.ticks`.
  5. Big-numeral dekoratif pada kartu legend terbukti TIDAK menabrak teks (0 piksel); numeral dihaluskan (opacity .5→.38, stroke 8px→4px).
- **False positive yang dibuktikan bukan bug:** paragraf FAQ di dalam `<details>` tertutup (box terukur tapi tidak pernah digambar), overlap box akibat line-height .8 pada "Rp150k×small" (1px fringe antialias), ink tepi tile = figcaption.
- **Tone dilembutkan** (tidak over-contrast): halo bullet 82%→68%, stroke step-3 8px→5px, shadow big-num putih 25%→ink 18%, teks di ink bg 86%→90%.
- **Aset**: `drop.png` glossy 3D diganti badge flat CSS "10jt" (vermilion+gold+ink) agar konsisten gaya poster; `jecs-poster-b.jpg` & `moon.png` lama dihapus.

- **Event:** Minggu, 31 Januari 2027 · 09.00–17.00 WIB · Yogyakarta
- **Registrasi:** <https://artatix.co.id/event/jecs2027> (terpasang di 8 titik + panel QR)
- **Instagram:** <https://instagram.com/jecs.id>

## Hero (seperti template)

Kata **GROWTH** muncul sebagai stencil outline putus-putus; jarum menelusuri dan mengisinya dengan tinta fire red, sementara kartu "Growth is live" menghitung jumlah tetesan tinta. Tombol **"Coba hapus tulisannya"** membersihkan tinta — lalu Anda bisa menulis lagi dengan kursor, dan jika berhenti, jarum menyelesaikannya ("Sudah kubilang: beyond survival, into growth"). Poster JECS di arch mengikuti gerakan kursor.

## Struktur & anchor

| Anchor | Section | Isi (dari draft LP) |
|---|---|---|
| `#top` | Header + hero | Headline inked, poster 3D-tilt, sticker Rp150k, marquee |
| `#insights` | 7 Big Insights | Grid 7 tile warna + filter (Semua/Empire/Market/Resilience/Scale/Leadership/Creator/Legacy) |
| `#legends` | The Legends Are Coming | 9 kartu speaker: **foto potret** + topic + poin pembelajaran + tombol |
| `#tickets` | Choose Your Experience | 3 langkah raksasa: Festival Rp150.000, VIP Rp300.000, amankan kursi + badge miring |
| `#count` | Don't Just Survive | Countdown live ke 31 Jan 2027 09.00 WIB + daftar harga |
| `#challenge` | Video Challenge | Total hadiah Rp10.000.000 + 4 langkah mekanisme |
| `#learn` | What You Will Learn | Timeline 7 insight + bonus koneksi |
| `#posters` | Official Posters | 2 poster resmi (event, kompetisi) + kartu QR Artatix + tombol unduh |
| `#audience` | Who Should Attend | 6 profil peserta |
| `#faq` | FAQ | 6 pertanyaan (native `<details>`) |
| `#book` | Registrasi | Form demo + **QR code Artatix** (terverifikasi → artatix.co.id/event/jecs2027) |
| footer | JECS'27 | Wordmark, tanggal, presented-by, registrasi, follow |

## Menjalankan

Tidak ada build step, tidak ada dependency, tidak ada request eksternal (font & gambar self-hosted).

```bash
cd jecs-2027-lp
python3 -m http.server 8080
# buka http://localhost:8080
```

Atau buka `index.html` langsung — semuanya bekerja dari filesystem lokal.

## Kustomisasi cepat

- **Warna & font** — ubah token `:root` di awal `<style>`. Font (Sofia Sans Extra Condensed + Schibsted Grotesk) ada di `assets/fonts/*.woff2`.
- **Countdown** — target di `main.js` dalam `<script>`: `var TARGET = new Date('2027-01-31T09:00:00+07:00')`.
- **Headline inked** — ganti kata di `data-ink="GROWTH"` (samakan dengan teks span).
- **Poster** — ganti JPG di `assets/img/jecs-poster-a.jpg` (event) & `jecs-poster-c.jpg` (kompetisi, nama tetap).
- **Form** — demo saja (tidak ada backend); tombol submit diarahkan ke Artatix.
- **Ganti kata marquee** — edit dua baris `<span>` di `.marquee-track`.

## Catatan

- Form adalah demo — pendaftaran resmi 100% via Artatix (link + QR).
- Desain diadaptasi dari template landing page oleh [Woopicx](https://woopicx.com); 3D icons (petir, tinta, jarum) berasal dari aset template tersebut.
