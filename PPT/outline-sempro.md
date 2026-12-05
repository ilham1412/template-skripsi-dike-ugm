# Outline Presentasi — Seminar Proposal

**Judul:** Evaluasi Test Impact Analysis Berbasis Coverage dan Dependency untuk Seleksi Automated End-to-End Test Menggunakan Playwright dalam Continuous Integration
**Penyusun:** Muhammad Ilham Rajo Sikumbang · 23/515971/PA/22042
**Pembimbing:** Drs. Medi, M.Kom.
**Desain Canva:** https://www.canva.com/d/p-wuOyF5AVkVW1Z
**Template:** `template/Template UGM Biru.pptx` (layout asli, tidak diubah)
**Jumlah slide:** 21 · **Gambar:** 18 diagram

## Sumber konten

- `../template/proposal-v2/chapters/bab1-pendahuluan.tex`
- `../template/proposal-v2/chapters/bab2-penelitian-terkait.tex`
- `../template/proposal-v2/chapters/bab3-metodologi.tex`
- `../template/proposal-v2/main.pdf` (intisari)
- `contoh/PPT_Sempro.pdf` (acuan gaya penyajian sempro)

## Struktur slide

| # | Judul | Diagram (kanan) |
|---|-------|-----------------|
| 1 | Judul penelitian | — (foto template) |
| 2 | Agenda | — |
| 3 | Beban Pengujian E2E di Lingkungan CI | `fig-ci-pipeline` |
| 4 | Test Impact Analysis dan RTS | `fig-tia-flow` |
| 5 | Mengapa E2E Perlu Pendekatan Berbeda | `fig-e2e-gap` |
| 6 | **Masalah Penelitian** | `fig-masalah` |
| 7 | *Rumusan Masalah dan Tujuan* | `fig-section-01` |
| 8 | Pertanyaan Penelitian | `fig-rq` |
| 9 | Tujuan dan Batasan Penelitian | `fig-scope` |
| 10 | *Penelitian Terkait dan Kesenjangan* | `fig-section-02` |
| 11 | Penelitian Terdahulu yang Menjadi Acuan | `fig-timeline` |
| 12 | Kesenjangan dan Kontribusi | `fig-gap-matrix` |
| 13 | *Metode dan Rancangan Penelitian* | `fig-section-03` |
| 14 | Alur Penelitian | `fig-metodologi` |
| 15 | Tiga Strategi yang Dibandingkan | `fig-full-vs-selective` |
| 16 | Objek dan Lingkungan Penelitian | `fig-stack` |
| 17 | Artefak Pemetaan dan Aturan Seleksi | `fig-arsitektur` |
| 18 | Skenario Perubahan Terkontrol | `fig-skenario` |
| 19 | Metrik Evaluasi | `fig-metrik` |
| 20 | Kesimpulan dan Rencana Lanjutan | `fig-nextsteps` |
| 21 | Terima kasih | — (foto template) |

## Alur argumen bagian satu

1. **Slide 3** — masalah utama: seluruh suite E2E dijalankan setiap perubahan, feedback time CI membengkak.
2. **Slide 4** — peluang: TIA dan RTS dapat mempersempit eksekusi.
3. **Slide 5** (Tantangan Teknis) — E2E bersifat black-box: tidak ada tautan statis, peta manual rapuh.
4. **Slide 6** — **tiga lapis masalah**: masalah utama → tantangan teknis → research gap, ditutup
   dengan satu kotak "Masalah penelitian".
5. **Slide 8** — RQ1–RQ3 sebagai penjabaran operasional dari masalah tersebut.

Rumusan tiga lapis pada slide 6:

| Lapis | Inti |
|-------|------|
| Masalah utama | Feedback time CI melambat karena full suite E2E dijalankan setiap perubahan |
| Tantangan teknis | E2E black-box, tanpa tautan statis; pemetaan manual mahal dan rapuh |
| Research gap | TIA/RTS masih pada unit test, Java, atau build system; Playwright baru dinilai sebagai tool |


## Pola tata letak

- **Slide konten:** judul di atas, kartu kiri berisi 3–4 poin (26–28 px, spasi 2.0), diagram di kanan (area 988–1738 px).
- **Slide pembatas:** judul satu baris (44 px) + ilustrasi angka bagian di kanan.
- Diagram dibuat dengan rasio 1,2:1, latar transparan, lalu diskalakan agar isinya memenuhi area kanan.

## Aturan gaya diagram (dipakai sejak revisi terakhir)

Gambar harus terbaca dari jarak presentasi, jadi:

- **Maksimal 4–6 elemen** per gambar (kotak/baris), bukan 7–9.
- **Teks besar:** label utama `\large`–`\huge` (12–20 pt pada kanvas 12 cm), tanpa teks `\scriptsize`.
- **Satu ide per kotak**, maksimal 4 kata; tanpa keterangan kecil di dalam gambar.
- Detail angka dan istilah dipindah ke kartu teks di kiri slide.
- Tanpa caption di dalam gambar (caption dipindah ke teks slide).
- Preamble khusus: `assets/src/pre-big.tex`.

Konsekuensi penyederhanaan: metodologi 9 tahap → 6 langkah, arsitektur 7 node → 4 + fallback,
lini masa 5 → 4 tonggak + "penelitian ini", RQ tanpa teks pertanyaan panjang.

## Sumber gambar (`assets/`)

| Berkas | Isi |
|--------|-----|
| `fig-ci-pipeline.png` | Alur commit, build, full suite, feedback |
| `fig-tia-flow.png` | File berubah, dependency, reverse dep, peta, selected suite |
| `fig-e2e-gap.png` | Lapisan source code, antarmuka, spec tanpa tautan statis |
| `fig-masalah.png` | Tiga lapis masalah dan pernyataan masalah penelitian |
| `fig-rq.png` | Tiga pertanyaan penelitian + metriknya |
| `fig-scope.png` | Termasuk vs di luar cakupan |
| `fig-timeline.png` | Lini masa penelitian terdahulu + posisi penelitian |
| `fig-gap-matrix.png` | Matriks granularitas dan konteks pengujian |
| `fig-metodologi.png` | Sembilan tahap metodologi (snake grid) |
| `fig-full-vs-selective.png` | Skematik full suite vs selected suite |
| `fig-stack.png` | Lapisan aplikasi, pengujian, analisis, lingkungan |
| `fig-arsitektur.png` | Diagram keputusan seleksi + fallback |
| `fig-skenario.png` | Sebaran dependent transitif, ambang P25/P75 |
| `fig-metrik.png` | Pemetaan RQ ke metrik |
| `fig-nextsteps.png` | Empat langkah rencana lanjutan |
| `fig-section-01..03.png` | Ilustrasi pembatas bagian |

Sumber LaTeX tiap gambar ada di `assets/src/*.tex` (preamble bersama: `assets/src/pre.tex`).
Versi transparan ada di `assets/transparent/`.

### Cara membuat ulang gambar

```bash
cd assets/src
pdflatex -interaction=nonstopmode fig-<nama>.tex
pdftoppm -png -r 200 -singlefile fig-<nama>.pdf ../fig-<nama>
# lalu jadikan latar transparan (flood fill dari sudut) sebelum diunggah ke Canva
```

## Catatan pengerjaan

- Template asli (`DAHbELDoukg`) **tidak diubah**; pekerjaan pada salinan `DAHbEM9rNfc`.
- Layout template dipakai ulang (kartu 2 kolom, pembatas, penutup); tidak ada desain halaman baru.
- Kartu kanan dan balok footer pada layout 2 kolom dihapus agar diagram dapat tampil besar.
- Tidak ada angka hasil eksperimen yang dikarang; `fig-full-vs-selective` diberi label "skematik".

## Perlu perapian manual

- [ ] Cek spasi antar-baris pada slide 15, 18, 19 (4 poin) di browser.
- [ ] Slide 2 (Agenda) masih teks saja; bisa ditambah ikon bila diinginkan.
- [ ] Ganti foto latar pegunungan bila ingin latar netral khas fakultas.
- [ ] Tambahkan nomor halaman bila diinginkan.
