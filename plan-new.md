TUJUAN
Revisi proposal tugas akhir (LaTeX, berkas utama main.tex beserta berkas
bab-nya) sesuai desain penelitian baru di bawah. Ini PROPOSAL: yang sudah
diuji ditulis sebagai bukti kelayakan, sisanya sebagai rencana. Jangan
menulis hasil eksperimen yang belum ada.

ATURAN UMUM
1. Pertahankan struktur, gaya bahasa formal, istilah asing dicetak miring,
   format sitasi dan template UGM yang sudah ada.
2. Jangan menghapus atau mengarang referensi. Gunakan hanya referensi yang
   sudah ada di berkas .bib. Jika butuh referensi baru (misalnya dokumentasi
   V8 coverage, Playwright coverage API, Monocart), tambahkan sebagai entri
   BARU dengan field yang bisa diverifikasi dan tandai "% VERIFIKASI" di
   komentar. Jangan menebak tahun, penulis, atau URL.
3. Gunakan HANYA angka pada bagian "FAKTA TERVERIFIKASI". Angka lain yang
   belum ada ditulis sebagai target/rencana atau diberi komentar "% TODO".
4. Tandai setiap tempat yang butuh keputusan saya dengan "% TODO:".
5. Jangan ubah isi gambar yang ada. Jika bagan alir (Gambar 3.1, 3.2, 3.5)
   perlu diganti, buat daftar apa yang perlu digambar ulang dan beri
   placeholder, jangan membuat gambar baru yang tidak diminta.
6. Setelah selesai, compile dan laporkan error/warning. Laporkan daftar
   bagian yang diubah, ditambah, dan yang diberi TODO.

FAKTA TERVERIFIKASI
- Objek: Invoify; 95 test, 15 spec; Playwright 1.62.1; dependency-cruiser
  18.5.0; monocart-coverage-reports 3.2.1; 1 worker; satu proyek desktop
  1440x900.
- Revisi baseline: tag baseline-v1 (hash 9f2ae54). Peta coverage versi 1:
  tag coverage-v1 (hash: % TODO isi setelah push).
- Full suite di production build: 86,13 detik, 95 test lulus. Angka ±27 menit
  adalah dev mode. Lingkungan pengukuran utama: production build
  (next build lalu next start), source map browser aktif hanya saat perekaman.
- Biaya membangun peta (15 spec): perekaman ±145-155 detik + pemrosesan
  ±32-34 detik, total sekitar 3 menit.
- Ambang tercover: file dengan minimal satu fungsi non-top-level tereksekusi
  (dibekukan). Sensitivitas pada spec 06-pratinjau: >=1 -> 87 file,
  >=2 -> 56, >=3 -> 33.
- Peta: 100 file aplikasi unik; 69 file muncul di semua 15 spec; 72 file
  muncul di >=12 spec.
- Kestabilan: dua kali perekaman pada build yang sama, Jaccard rata-rata
  0,999061 (hanya spec 13-beranda-seo berbeda, 0,985915). Ini hanya menguji
  determinisme, bukan kebenaran peta.
- Contoh seleksi: FinalPdf.tsx -> M 5 spec/31 test, CD 4 spec/22 test (CD
  memilih 08-invoice-tersimpan yang tidak dipilih M). BaseNavbar.tsx -> M
  2 spec/16 test, CD 15 spec/95 test. app/api/invoice/generate/route.ts ->
  M 3 spec/16 test, CD 0 spec (label outside-coverage-scope). CD untuk
  FinalPdf dieksekusi: 22 test lulus 40,7 detik.
- Keterbatasan navigasi: coverage tidak bertahan melewati navigasi dokumen
  penuh (page.goto, reload, pergantian locale), tetapi bertahan pada
  navigasi client-side (wizard). 12 dari 95 test (12,6%) pada 7 dari 15 spec
  memicu navigasi dokumen penuh di tengah test.
- Skrip: mini-tia.ps1 (lama, hanya manual, dipertahankan sebagai prototipe
  awal/jalur mundur), mini-tia-select.ps1 (baru, -Strategy M|CD, logika
  sama untuk keduanya: reverse dependency per file, gabung semua pola M,
  label e2e-infrastructure dan outside-coverage-scope, waktu analisis dicatat).

DESAIN BARU
Judul ID: Evaluasi Test Impact Analysis Berbasis Coverage dan Dependency
untuk Seleksi Automated End-to-End Test Menggunakan Playwright dalam
Continuous Integration
Judul EN: Evaluation of Coverage- and Dependency-Based Test Impact Analysis
for Automated End-to-End Test Selection Using Playwright in Continuous
Integration
(Ganti di sampul, halaman judul, pengesahan, intisari, abstract. Perbaiki
ejaan nama menjadi MUHAMMAD di semua tempat.)

Tiga strategi, semuanya memakai satu skrip seleksi:
- F: full regression testing (baseline).
- M: TIA dengan pemetaan manual (tia-mapping.json).
- CD: TIA dengan peta coverage otomatis + reverse dependency untuk file yang
  tidak ada di peta.
Strategi coverage-saja (C) tidak dijalankan terpisah; diturunkan offline dari
data run CD (spec dengan sumber "peta langsung"). Tidak ada strategi N.

Cakupan: kode sisi klien (JS/TSX yang dieksekusi browser). Kode server,
file non-JS (JSON locale, CSS, aset), dan infrastruktur e2e di luar cakupan
coverage, dilaporkan terpisah dan BUKAN dinilai sebagai kegagalan metode.

PERUBAHAN PER BAGIAN

Intisari dan Abstract
- Tulis ulang: masalah, tiga strategi, peta otomatis dari coverage vs manual,
  skenario terkontrol, metrik (test reduction, execution-time reduction
  termasuk biaya analisis, retensi deteksi kegagalan, rasio fallback, biaya
  membangun peta), studi pendahuluan kelayakan. Jangan sebut hasil akhir.
- Perbarui kata kunci: tambah code coverage.

BAB I
1.1 Latar belakang: pertahankan paragraf CI, regression testing, RTS, TIA,
E2E, Playwright. Ganti paragraf kesenjangan: studi terdahulu banyak memakai
build-system dependency, instrumentasi pada Java, atau execution trace;
evaluasi terkontrol pada E2E Playwright untuk aplikasi Next.js/React yang
membandingkan pemetaan otomatis berbasis coverage, dependency, dan pemetaan
manual masih terbatas pada studi yang ditinjau. JANGAN mengklaim "static
dependency belum pernah dievaluasi". Tambahkan paragraf motivasi: pemetaan
manual rentan kesalahan dan beban pemeliharaan (White et al., 2020, jika
sudah ada di .bib).
1.2 Rumusan masalah (netral, tanpa kata "bias"):
 RQ1 Sejauh mana seleksi berbasis CD dan M mengurangi jumlah test dibanding F?
 RQ2 Sejauh mana keduanya mengurangi waktu eksekusi, termasuk biaya analisis
      dan biaya membangun peta?
 RQ3 Sejauh mana selected suite mempertahankan test yang mendeteksi kegagalan
      pada seeded faults?
 RQ4 Bagaimana selisih dan konsekuensi pemetaan otomatis (CD) dibanding
      pemetaan manual (M), dan seberapa besar kontribusi peta coverage
      dibanding reverse dependency pada hasil seleksi?
1.3 Batasan masalah, ubah/tambah:
 - Satu aplikasi (Invoify), Playwright, Chromium, satu viewport.
 - Pengukuran utama di production build lokal terkontrol; CI untuk validasi
   kelayakan.
 - Peta coverage level file, klien saja; ambang dibekukan sebelum skenario.
 - Skenario ditetapkan sebelum eksperimen; pilihan file acak berstrata dengan
   seed dicatat.
 - Precision tidak diukur penuh karena tidak ada ground truth; pada skenario
   fault hanya dilaporkan proxy (spec gagal / spec terpilih) sebagai batas
   bawah.
 - Tidak membahas algoritma TIA baru, coverage level fungsi/baris, coverage
   server, test prioritization, atau machine learning.
 - Hapus batasan lama yang menyebut pemetaan hanya manual dan divalidasi
   tanpa data skenario sebagai satu-satunya mekanisme; pemetaan manual kini
   strategi pembanding.
1.4 Tujuan, 1.5 Manfaat: sesuaikan dengan RQ baru; manfaat praktis termasuk
gambaran biaya membangun peta dan keterbatasan coverage-based TIA pada E2E.
1.6 Sistematika: sesuaikan.

BAB II
- 2.6 diganti: "Pemetaan Test ke Source Code": manual vs otomatis,
  traceability (White et al., 2020), coverage-based RTS (Gligoric et al.,
  2015), trace pada E2E (Elsner et al., 2022a). Posisikan penelitian ini
  sebagai evaluasi terkontrol, bukan metode baru.
- Subbab baru singkat: code coverage V8 pada browser dan source map
  (% VERIFIKASI untuk sitasi dokumentasi resmi).
- 2.9: tambahkan bahwa pada pendekatan berbasis eksekusi, safety terhadap
  file yang terekam hampir terjamin secara desain (hanya untuk file yang
  terekam; tidak untuk server, non-JS, efek tak langsung), sehingga retensi
  dibaca bersama test reduction. Ringkas tentang over-approximation.
- 2.11 Kesenjangan dan kontribusi (ganti): kontribusi = (1) evaluasi empiris
  terkontrol TIA berbasis coverage+dependency pada E2E Playwright dengan
  desain pra-registrasi; (2) perbandingan pemetaan otomatis vs manual pada
  satu skrip seleksi yang sama; (3) pengukuran biaya dan keterbatasan peta.
- Perbarui Tabel 2.1 jika perlu. Perbaiki format sitasi "Elsner Daniel
  Bertagnolli Alexander Pretschner et al." menjadi bentuk konsisten
  (Elsner et al., 2022a/2022b sesuai .bib).

BAB III
3.1 Deskripsi umum + alur baru: baseline hijau -> bangun peta coverage ->
bekukan (peta, ambang, aturan, skenario) -> eksekusi F, M, CD per skenario
-> hitung metrik -> analisis -> validasi CI. Tandai Gambar 3.1 perlu diganti.
3.2 Objek dan lingkungan: tambahkan production build sebagai lingkungan
pengukuran, Monocart, runner Ubuntu untuk CI; tag baseline-v1 dan coverage-v1.
3.3 Variabel: independen = strategi (F, M, CD); dependen = jumlah test,
waktu (analisis + eksekusi), retensi deteksi kegagalan, rasio fallback,
biaya peta; terkontrol = perangkat, versi, browser, mode build, retries 0.
3.4 Baseline: 95 test/15 spec; 86,13 detik di production build (catat
27 menit adalah dev mode); retries 0 untuk pengukuran.
3.5 Pembentukan peta coverage (menggantikan isi 3.5 lama): prosedur
perekaman per spec (fixture opt-in COVERAGE=1, resetOnNavigation false,
satu berkas per test), pemrosesan via source map, penyaringan path aplikasi,
ambang, penyimpanan coverage-map.json, perekaman dua kali (kestabilan, hanya
determinisme), biaya ±3 menit. Tabel ringkas studi pendahuluan (file per
spec, 69/100 file di semua spec, Jaccard).
3.6 Dependency graph dan reverse dependency (dari 3.5.2-3.5.3 lama), per
file berubah, transitif.
3.7 Strategi pemetaan manual (M): pindahkan isi 3.6 lama secara ringkas
(prosedur, 12 pola, validasi) sebagai strategi pembanding. Perbaiki judul
3.6.1 yang salah, hapus langkah duplikat di prosedur konstruksi, rapikan
penomoran.
3.8 Aturan seleksi dan fallback (satu skrip untuk M dan CD): spec berubah
selalu dipilih; file ada di peta -> spec terkait; tidak ada -> reverse
dependency per file; M menggabungkan semua pola cocok; label
e2e-infrastructure dan outside-coverage-scope; fallback full suite untuk
graph gagal, file tidak ada di graph, spec hilang, seleksi kosong.
mini-tia.ps1 disebut sebagai prototipe awal, bukan alat perbandingan.
3.9 Skenario perubahan terkontrol: target sekitar 24 skenario (% TODO
jumlah final), kategori: dampak sempit, dampak luas, fault-inducing; semua
pada kode klien; skenario server/non-JS dilaporkan terpisah. Pilihan file
acak berstrata, seed dicatat, ditetapkan sebelum eksperimen. Fault-inducing:
operator mutasi tetap; PILOT dulu (jalankan F sekali per fault, simpan hanya
yang membuat minimal satu test gagal; fault dengan 0 detector dilaporkan
terpisah). Tambah commit nyata dari riwayat repo jika layak.
3.10 Protokol dan metrik: protokol langkah-langkah (revisi sama, lingkungan
sama, F lalu M lalu CD, reset ke baseline). Metrik:
 - Test reduction = (N_full - N_sel)/N_full.
 - Execution-time reduction = (T_full - T_sel_total)/T_full, dengan
   T_sel_total = waktu analisis + waktu eksekusi.
 - Retensi deteksi kegagalan = |Fail_full intersect Sel| / |Fail_full|
   (skenario fault saja), plus false omission.
 - Rasio fallback.
 - Biaya membangun peta dan penghematan rata-rata per perubahan
   (dilaporkan sederhana, tanpa model rumit).
 - Proxy precision pada skenario fault (label batas bawah).
 - Jaccard hanya deskriptif kemiripan peta, BUKAN ukuran kebenaran/bias.
 Pengulangan: 3 kali untuk waktu pada run terpilih; F sekali per skenario
 fault. Laporkan rata-rata, median, simpangan baku. Aktifkan reporter JSON
 Playwright agar strategi turunan (C-saja) dihitung offline.
3.11 Validasi pada CI: peta dibangun sekali di lokal, di-commit, CI hanya
menjalankan seleksi + Playwright pada sampel kecil skenario (F, M, CD);
runner Ubuntu; waktu CI hanya bukti kelayakan, bukan dasar kesimpulan.
Catat pekerjaan yang diperlukan: tambah build/start (atau webServer),
timeout, samakan versi Node (lokal 24 vs CI 20), retry 0 saat validasi,
pwsh di Ubuntu, path berformat "/". Tanpa klaim kuota yang tidak pasti.
3.12 Analisis data dan ancaman validitas: deskriptif per kategori dan
strategi. Ancaman: pemetaan manual disusun peneliti; peta lebar
(over-approximation, 69/100 file di semua spec); peta bisa under-approximate
karena navigasi dokumen penuh (12/95 test, 7/15 spec; rencana: fixture
disesuaikan agar coverage dikumpulkan sebelum navigasi, peta dibangun ulang
sebagai versi baru dan dibekukan SEBELUM skenario evaluasi); safety tinggi
by design; peta bisa usang (staleness tidak diukur, saran penelitian
lanjutan); satu aplikasi, satu viewport, skenario sintetis; server di luar
cakupan.
Klausa kontingensi (wajib): jika coverage tidak dapat dipetakan atau tidak
layak, penelitian memakai pemetaan manual tervalidasi dan membandingkannya
dengan alternatif otomatis sederhana.

BAB IV Jadwal
Samakan teks dan tabel (rentang bulan konsisten). Tahap: studi pendahuluan
(selesai), perbaikan fixture navigasi + rebuild peta v2, pilot fault
injection, pra-registrasi/pembekuan, eksekusi skenario, validasi CI,
analisis, penulisan. % TODO tanggal sesuai kalender saya.

PERBAIKAN UMUM
- Ejaan nama MUHAMMAD konsisten.
- Konsistensi angka (95 test, 15 spec, 100 file, dst.) di seluruh dokumen.
- Pastikan setiap RQ punya metrik di Bab III dan sebaliknya.
- Hapus kalimat defensif berlebihan; gunakan nada netral.
- Daftar Pustaka: pastikan semua sitasi ada di .bib; laporkan sitasi yang
  hilang tanpa mengarang.

LAPORAN AKHIR
Daftar berkas yang diubah, ringkasan per bab, semua penanda TODO dan
VERIFIKASI, hasil compile, dan daftar gambar yang perlu dibuat ulang.



balasan claude:

TUJUAN
Revisi proposal tugas akhir (LaTeX: main.tex, bab1-pendahuluan.tex,
bab2-penelitian-terkait.tex, bab3-metodologi.tex, bab4-jadwal-penelitian.tex,
references.bib) sesuai desain di bawah. Ini PROPOSAL, bukan laporan hasil.
Eksperimen utama belum dimulai. Jangan menulis hasil eksperimen.

ATURAN UMUM
1. Pertahankan struktur, template UGM, gaya formal, istilah asing miring,
   format sitasi yang ada.
2. Jangan mengarang referensi. Pakai hanya entri .bib yang ada. Entri baru
   (V8 coverage, Playwright coverage API, Monocart) ditambahkan dengan field
   yang bisa diverifikasi dan diberi komentar "% VERIFIKASI". Jangan menebak
   tahun, penulis, atau URL.
3. Tandai keputusan saya dengan "% TODO:".
4. Gambar 3.1, 3.2, 3.5 cukup placeholder + daftar apa yang perlu digambar
   ulang. Jangan membuat gambar baru.
5. Setelah selesai: compile, laporkan error/warning, daftar bagian yang
   diubah, semua TODO dan VERIFIKASI, dan daftar gambar yang perlu dibuat.

KEBIJAKAN ANGKA (PENTING)
Kelas A, wajib ditulis (mendefinisikan N_full dan lingkungan):
  95 test, 15 spec, 1 worker, satu proyek desktop 1440x900, Chromium,
  versi Playwright 1.62.1, dependency-cruiser 18.5.0, monocart-coverage-reports
  3.2.1, retries 0 saat pengukuran, production build sebagai lingkungan
  pengukuran.
Kelas B, studi pendahuluan: boleh muncul SATU KALI saja, dalam satu paragraf
  atau satu tabel kecil di Bab III (3.5), berlabel "studi pendahuluan",
  dibulatkan, dan dinyatakan bukan hasil penelitian serta tidak dipakai
  menjawab RQ. Isi yang boleh:
  - full suite pada production build sekitar 1,5 menit (alasan memilih
    production build; angka final diukur ulang pada eksperimen)
  - peta coverage mencakup sekitar 100 file aplikasi
  - sekitar 70% file muncul di seluruh spec (risiko over-approximation)
  - sekitar 12% test memicu navigasi dokumen penuh (keterbatasan fixture)
  - biaya membangun peta dalam orde beberapa menit
Kelas C, JANGAN masuk proposal: Jaccard (nilai apa pun), hash tag
  (baseline-v1, coverage-v1, 9f2ae54), 209 modul/655 sisi/151 modul, angka
  per file/per spec, contoh seleksi per file (FinalPdf, BaseNavbar, dsb.),
  jumlah test per contoh, durasi per contoh, 87/56/33 sensitivitas ambang,
  setiap angka per skenario.
Jangan mengulang angka Kelas B di bab/bagian lain. Di tempat lain cukup
menyebut "studi pendahuluan (Bagian 3.5)". Catatan reproduksibilitas
(tag/hash) tidak ditulis di badan teks; cukup satu kalimat bahwa revisi
kode dan artefak dicatat pada repositori.
Tabel 12 pola pemetaan manual diganti satu paragraf + satu contoh
(TemplateGallery.tsx -> spec 02 dan 06). Pertahankan hanya: 12 pola, 72 modul,
15 spec target.

DESAIN
Judul ID: Evaluasi Test Impact Analysis Berbasis Coverage dan Dependency
untuk Seleksi Automated End-to-End Test Menggunakan Playwright dalam
Continuous Integration
Judul EN: Evaluation of Coverage- and Dependency-Based Test Impact Analysis
for Automated End-to-End Test Selection Using Playwright in Continuous
Integration
Ganti di sampul, halaman judul, pengesahan, intisari, abstract. Ejaan nama
MUHAMMAD konsisten.

Tiga strategi, satu skrip seleksi (logika sama, hanya sumber peta berbeda):
- F: full regression testing (baseline).
- M: TIA dengan pemetaan manual (tia-mapping.json).
- H: TIA hybrid coverage-dependency: peta coverage otomatis + reverse
  dependency untuk file yang tidak ada di peta. Definisikan "H (hybrid)"
  pada pemakaian pertama; tulis sekali bahwa pada skrip
  mini-tia-select.ps1 strategi ini dilambangkan CD. Jangan pakai istilah "CD"
  di naskah (bentrok dengan Continuous Delivery). Jangan ubah skrip.
- Coverage-saja (C) TIDAK dijalankan; hanya dekomposisi offline dari data
  run H, bukan strategi keempat. Tidak ada strategi N.
- mini-tia.ps1 disebut sebagai prototipe awal, bukan alat perbandingan.

Cakupan: kode sisi klien (JS/TSX di browser). Kode server, file non-JS, dan
infrastruktur e2e di luar cakupan coverage, dilaporkan terpisah, bukan
dinilai sebagai kegagalan metode.

Urutan pembekuan (tulis sebagai rencana):
1. Peta M sudah disusun sebelum peta coverage ada; jangan disusun ulang dan
   jangan dikaitkan dengan data coverage. Bekukan isinya sebelum eksperimen.
2. Perbaikan fixture agar coverage dikumpulkan sebelum navigasi dokumen
   penuh, lalu peta coverage dibangun ulang sebagai versi baru dan dibekukan.
3. Tetapkan skenario dan ambang kategori dari graf dependency baseline
   (bukan dari hasil seleksi).
4. Baru jalankan F, M, H. Gunakan istilah "protokol dibekukan sebelum
   eksperimen", bukan "pre-registration".
Perbaikan fixture dan peta versi baru adalah RENCANA, bukan hasil.

RUMUSAN MASALAH (netral, tanpa kata "bias")
RQ1 Sejauh mana seleksi H dan M mengurangi jumlah test dibanding F?
RQ2 Sejauh mana H dan M mengurangi waktu eksekusi total, termasuk waktu
    analisis dan biaya membangun peta, dibanding F?
RQ3 Sejauh mana selected suite H dan M mempertahankan test yang mendeteksi
    kegagalan pada skenario fault-inducing dibanding F?
RQ4 (a) Bagaimana selisih hasil seleksi dan konsekuensinya antara H dan M?
    (b) Seberapa besar kontribusi peta coverage dibanding reverse dependency
    terhadap hasil seleksi H?
Metrik: RQ1 test reduction; RQ2 execution-time reduction (analisis +
eksekusi), biaya peta; RQ3 retensi deteksi kegagalan, false omission;
RQ4a selisih spec terpilih, rasio fallback; RQ4b dekomposisi peta langsung
vs reverse dependency. Pastikan tiap RQ punya metrik dan sebaliknya.

PERUBAHAN PER BAGIAN
main.tex: judul, intisari, abstract (masalah, tiga strategi, peta otomatis vs
manual, skenario terkontrol, metrik, studi pendahuluan kelayakan secara
kualitatif tanpa angka), kata kunci tambah "code coverage".

Bab I
- 1.1: pertahankan paragraf CI/RTS/TIA/E2E/Playwright. Ganti paragraf
  kesenjangan menjadi netral: evaluasi terkontrol pada E2E Playwright untuk
  aplikasi Next.js/React yang membandingkan pemetaan otomatis berbasis
  coverage, dependency, dan pemetaan manual masih terbatas pada studi yang
  ditinjau. JANGAN klaim "static dependency belum pernah dievaluasi". Hapus
  semua klaim "static file-level only". Tambah motivasi pemetaan manual
  rentan kesalahan dan beban pemeliharaan (White et al., 2020, jika di .bib).
- 1.2 RQ di atas. 1.3 Batasan: satu aplikasi, Playwright, Chromium, satu
  viewport; pengukuran utama di production build lokal, CI untuk validasi
  kelayakan; peta level file klien saja, ambang dibekukan; skenario
  ditetapkan sebelum eksperimen, acak berstrata dengan seed dicatat;
  precision penuh tidak diukur (tidak ada ground truth relevansi), pada
  skenario fault hanya proxy (spec gagal / spec terpilih) sebagai batas
  bawah; tidak membahas algoritma TIA baru, coverage fungsi/baris, coverage
  server, prioritization, machine learning. Hapus batasan lama yang menjadikan
  pemetaan manual satu-satunya mekanisme.
- 1.4 Tujuan, 1.5 Manfaat, 1.6 Sistematika: sesuaikan.

Bab II
- 2.6: tambah paragraf coverage-based mapping (Gligoric 2015, Elsner 2022a,
  White 2020); hapus klaim "static only". Posisikan sebagai evaluasi
  terkontrol, bukan metode baru.
- Subbab singkat: V8 coverage di browser dan source map (% VERIFIKASI).
- 2.9: perbaiki pernyataan precision (tidak ada ground truth penuh; hanya
  proxy). Tambah: pada pendekatan berbasis eksekusi, safety terhadap file
  yang terekam hampir terjamin secara desain (tidak untuk server, non-JS,
  efek tak langsung), sehingga retensi dibaca bersama test reduction.
- 2.11: kontribusi = (1) evaluasi terkontrol TIA hybrid pada E2E Playwright
  dengan protokol dibekukan; (2) perbandingan peta otomatis vs manual pada
  satu skrip yang sama; (3) pengukuran biaya dan keterbatasan peta.
- Tabel 2.1: tambah baris coverage jika perlu. Perbaiki format sitasi
  "Elsner Daniel Bertagnolli Alexander Pretschner et al." menjadi
  "Elsner et al." sesuai .bib.

Bab III
3.1 alur: baseline hijau -> peta M (dibekukan) -> peta coverage (dibangun,
dibekukan) -> skenario ditetapkan -> F, M, H per skenario -> metrik ->
analisis -> validasi CI.
3.2 Objek dan lingkungan (Kelas A, Monocart, runner Ubuntu untuk CI;
satu kalimat reproduksibilitas tanpa hash).
3.3 Variabel. 3.4 Baseline (95 test/15 spec; retries 0; production build).
3.5 Pembentukan peta coverage + paragraf/tabel "Studi Pendahuluan" (Kelas B,
sekali saja, dibulatkan, berlabel).
3.6 Dependency graph dan reverse dependency, per file berubah, transitif.
3.7 Strategi M (ringkas; 12 pola, 72 modul, 15 spec; satu contoh;
perbaiki judul 3.6.1 yang salah, hapus langkah duplikat, rapikan nomor).
3.8 Aturan seleksi satu skrip: spec berubah selalu dipilih; file di peta ->
spec terkait; tidak ada -> reverse dependency per file; M menggabungkan semua
pola cocok; label e2e-infrastructure dan outside-coverage-scope; fallback
full suite untuk graph gagal, file tidak ada di graph, spec hilang, seleksi
kosong.
3.9 Skenario: target sekitar 24 (% TODO jumlah final); kategori dampak sempit,
dampak luas, fault-inducing; kategori ditentukan dari graf baseline, bukan
hasil seleksi; klien saja, server/non-JS dilaporkan terpisah; acak berstrata
dengan seed. Fault: operator mutasi tetap, PILOT dulu (F sekali per fault,
simpan yang membuat minimal satu test gagal; fault 0-detector dilaporkan
terpisah; retensi bersifat kondisional).
3.10 Protokol dan metrik: formula test reduction, execution-time reduction
(T_sel_total = analisis + eksekusi), retensi deteksi kegagalan dan false
omission, rasio fallback, biaya peta (diukur sekali, diperhitungkan dalam
analisis), proxy precision (label batas bawah). Repetisi SIMETRIS: F dan
selected sama-sama 3 kali pada skenario waktu, median, warm-up, urutan F/M/H
dirotasi. Reporter JSON Playwright aktif. Jaccard hanya deskriptif
kemiripan peta, bukan ukuran kebenaran (tanpa nilai). Biaya peta manual:
nyatakan sebagai limitasi atau catat jumlah pola.
3.11 Validasi CI: peta dibangun lokal, di-commit; CI menjalankan seleksi +
Playwright pada sampel kecil skenario; waktu CI hanya bukti kelayakan.
Pekerjaan yang diperlukan: build/start atau webServer, timeout, samakan versi
Node, retry 0, pwsh di Ubuntu, path "/". Tanpa klaim kuota yang tidak pasti.
3.12 Analisis dan ancaman validitas: deskriptif per kategori dan strategi.
Ancaman: pemetaan manual disusun peneliti (mitigasi: M dibekukan sebelum
peta coverage ada); peta lebar; peta under-approximate karena navigasi
dokumen penuh (rencana fixture + peta versi baru dibekukan sebelum skenario);
safety tinggi by design; peta bisa usang (tidak diukur, saran penelitian
lanjutan); satu aplikasi, satu viewport, skenario sintetis; server di luar
cakupan; waktu lokal vs CI.
Klausa kontingensi (wajib): jika coverage tidak layak, penelitian memakai
pemetaan manual tervalidasi dan membandingkannya dengan alternatif otomatis
sederhana.

Bab IV: tahapan baru (perbaikan fixture, peta versi baru, pilot fault,
pembekuan, eksekusi, validasi CI, analisis, penulisan). Samakan teks dan
tabel Gantt. Tanggal diberi % TODO (saya putuskan setelah bertemu dosen).

PERBAIKAN UMUM
Konsistensi angka Kelas A di seluruh dokumen; setiap sitasi ada di .bib
(laporkan yang hilang, jangan mengarang); nada netral, kurangi kalimat
defensif.

LAPORAN AKHIR
Berkas yang diubah, ringkasan per bab, semua TODO/VERIFIKASI, hasil compile,
gambar yang perlu dibuat, dan konfirmasi bahwa tidak ada angka Kelas C dan
tidak ada angka Kelas B yang muncul lebih dari satu kali.
