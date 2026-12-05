# Proposal v2 — Revisi Coverage dan Dependency

Folder ini adalah salinan kerja revisi proposal. Versi 1 tetap berada di
`template/proposal/` dan tidak diubah.

## Isi

- `main.tex` — judul, intisari, abstract, kata kunci.
- `chapters/` — Bab I–IV versi revisi.
- `references.bib` — referensi v2, termasuk entri baru V8, Playwright Coverage API,
  dan Monocart yang ditandai `% VERIFIKASI`, serta referensi 2021+ (Chen 2021,
  White & Krinke 2022, Wang 2023, Maurina 2025).
- `referensi.md` — daftar paper yang digunakan beserta tautan DOI/URL.
- `figures/` — logo UGM.
- `ugmskripsi.cls` — kelas lokal v2.

## Kompilasi

```bash
cd template/proposal-v2
pdflatex -interaction=nonstopmode main.tex
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

Hasil: `template/proposal-v2/main.pdf`.

## Catatan revisi

- Tiga strategi: Full (full regression testing), Manual (pemetaan manual), Coverage (peta coverage + reverse dependency).
- Tiga RQ: RQ1 pengurangan test/waktu, RQ2 retensi deteksi kegagalan, RQ3 perbedaan Coverage–Manual dan dekomposisi sumber pemetaan.
- Peta Manual dibekukan sebelum peta coverage dibangun; suite E2E ditulis peneliti dan dibekukan lebih dahulu.
- Tabel 3.3 membedakan aksi Manual dan Coverage; skrip `mini-tia-select.ps1` memakai klasifikasi path yang sama (client, server, non-JS, infra, build/config, docs, aset publik).
- Skrip menerima `-Strategy Manual` atau `-Strategy Coverage`; alias lama `M` dan `CD` tetap diterima untuk kompatibilitas.
- Proposal murni rencana; hasil pilot teknis tidak dimasukkan ke naskah. Pilot yang disebut hanya pilot fault injection sebagai tahapan perencanaan.
- Metrik inti: test reduction, execution-time reduction, retensi deteksi kegagalan, detection per fault. Metrik pendukung: rasio fallback, distribusi file spec, dekomposisi sumber pemetaan Coverage.
- Waktu pembangunan peta, proxy precision, dan false omission tidak dipakai sebagai metrik; biaya peta dinyatakan sebagai keterbatasan.
- Format: margin atas 4 cm, kiri 4 cm, kanan 3 cm, bawah 3 cm; isi 1,5 spasi; intisari dan abstract single-space; teks rata kiri-kanan.
- Paragraf: tab di awal paragraf (1,27 cm) dan jarak antarparagraf.
- Judul subbab ditulis tegak; istilah asing di badan teks menggunakan `\emph{}`.
- Gambar 3.1, 3.2, dan 3.5 menggunakan TikZ.
- Referensi 2021+ ditambahkan; daftar tautan ada di `referensi.md`.
