# AGENTS.md — SOP Pembuatan Presentasi (PPT) Canva

> **Berlaku untuk:** seluruh tugas di direktori `PPT/` (pembuatan, revisi, dan ekspor presentasi).
> **Prioritas:** `AGENTS.md` ini mengalahkan `../AGENTS.md` (pedoman skripsi LaTeX) untuk tugas presentasi.
> Pedoman LaTeX hanya dipakai jika pengguna secara eksplisit meminta penulisan naskah skripsi, bukan slide.

---

## 0. Tujuan

Mengubah bahan materi (`materi/`) menjadi presentasi Canva yang **mengikuti template kampus** di `template/`,
bukan desain baru dengan tema acak. Semua output akhir harus berupa **link Canva yang benar-benar ada**.

---

## 1. Peta Direktori

| Path | Isi | Peran |
|------|-----|-------|
| `template/` | `.pptx`, `.pdf`, `.png`, atau file teks berisi URL/ID desain Canva | **Sumber desain dasar (wajib dicek pertama)** |
| `materi/` | `.md`, `.txt`, `.pdf`, catatan kuliah, jurnal, hasil riset | Sumber konten |
| `assets/` | Gambar, grafik, diagram, logo tambahan (`.png`, `.jpg`, `.svg`, `.pdf`) | Bahan visual slide |
| `opencode.json` | Konfigurasi MCP server Canva | Infrastruktur |

---

## 2. Alur Kerja Wajib (jalankan berurutan, jangan dilewati)

### Langkah 0 — Verifikasi koneksi Canva

Sebelum menyentuh desain apa pun, pastikan MCP `canva` tersedia dan terautentikasi.

- Jika tool MCP `canva` tidak muncul atau berstatus `needs authentication`:
  **berhenti**, lalu minta pengguna menjalankan `/mcps` → pilih `canva` → sign in.
- Jangan melanjutkan dengan asumsi desain berhasil dibuat.
- Jangan pernah mengarang URL Canva. Jika tool gagal, laporkan kegagalan apa adanya.

### Langkah 1 — Cek `template/` TERLEBIH DAHULU (tidak bisa ditawar)

Jalankan pemeriksaan isi folder (`glob`/listing) **sebelum** menyusun desain.

**Kasus A — ada file desain lokal (`.pptx`, `.pptx` hasil export, `.pdf`, gambar mockup):**
1. Impor/unggah file tersebut ke Canva sebagai **desain dasar**.
2. Jadikan hasil impor sebagai kanvas kerja: duplikasi halaman dari situ.
3. Jangan menata ulang dari halaman kosong.

**Kasus B — ada file teks/markdown berisi URL atau ID desain Canva** (mis. `template/link-canva.md`, `template/template.txt`):
1. Baca file, ambil URL/ID desain.
2. Gunakan desain tersebut sebagai acuan; **duplikasi desain** (buat salinan) sebelum mengedit,
   agar template asli tidak berubah.
3. Jika duplikasi tidak memungkinkan via tool, minta izin pengguna sebelum mengedit desain asli.

**Kasus C — `template/` kosong:**
1. **Berhenti dan tanyakan** ke pengguna: unggah template kampus, atau izinkan desain baru?
2. Jangan membuat tema/ warna/ font sendiri tanpa persetujuan eksplisit.
3. Jika pengguna menyetujui desain baru, gunakan gaya akademis netral (putih, satu warna aksen),
   dan sebutkan di ringkasan bahwa template kampus tidak dipakai.

**Kasus D — ada lebih dari satu template:**
1. Tampilkan daftar file, minta pengguna memilih satu.
2. Jangan menebak yang "paling baru" berdasarkan tanggal file.

Aturan tambahan:
- Pertahankan elemen identitas kampus pada template: logo, kop, footer, nomor halaman, warna institusi.
- Jangan mengubah font, palet warna, atau posisi logo template kecuali diminta.
- Jika layout template tidak punya varian yang cocok (mis. butuh tabel/2 kolom), **duplikasi layout terdekat**
  lalu sesuaikan seminimal mungkin, dan catat penyesuaian itu di ringkasan.

### Langkah 2 — Baca dan ringkas materi

1. Baca **semua** file di `materi/`. Untuk PDF, ekstrak teksnya; jika gagal, katakan demikian.
2. Buat outline: bagian → slide → 3–5 poin per slide.
3. Jangan mengarang data, angka, sitasi, atau nama. Jika materi kurang, tandai `[PERLU DATA]`
   dan tanyakan ke pengguna.
4. Simpan outline kerja sebagai `outline-<slug>.md` di root `PPT/` dan tunjukkan ke pengguna.

### Langkah 3 — Susun struktur slide (hierarki baku)

| Urutan | Slide | Isi |
|--------|-------|-----|
| 1 | **Judul** | Judul presentasi, subjudul, nama penyusun, institusi, tanggal |
| 2 | **Agenda / Outline** (opsional, disarankan) | Daftar bagian |
| 3 | **Latar Belakang / Pendahuluan** | Konteks, masalah, urgensi (1–2 slide) |
| 4 | **Pembahasan Utama** | Dipecah menjadi beberapa slide logis, satu ide per slide |
| 5 | **Kesimpulan** | 3–5 poin ringkas |
| 6 | **Penutup / Terima Kasih** | Ucapan terima kasih + kontak (jika ada) |

Aturan:
- Satu slide = satu pesan utama. Judul slide harus berupa klaim/inti, bukan label kosong ("Pendahuluan" saja).
- Urutan bagian di atas tidak boleh diubah tanpa persetujuan pengguna.

### Langkah 4 — Bangun di Canva

1. Buat salinan/duplikasi desain template → jadikan dokumen kerja.
2. Duplikasi halaman layout yang sesuai untuk setiap slide baru.
3. Isi teks: judul, subjudul, poin materi. Gunakan placeholder/elemen teks yang sudah ada di template
   agar gaya tetap konsisten.
4. Masukkan aset: pilih file relevan dari `assets/`, unggah ke Canva, tempatkan pada slide yang sesuai.
   - Jangan memasukkan aset yang tidak relevan hanya karena ada di folder.
   - Jaga rasio aspek; jangan meregangkan/merusak logo.
   - Beri keterangan sumber pada gambar data/grafik bila materi menyebutkannya.
5. Hapus halaman contoh/placeholder template yang tidak terpakai.

### Langkah 5 — Konfirmasi sebelum perubahan besar

Sebelum commit/penyimpanan permanen yang mengubah desain secara besar (menghapus halaman template,
mengganti tema, mengubah master layout, menimpa desain yang sudah ada):

1. Tampilkan **ringkasan struktur slide** (daftar nomor slide + judul + poin utama + aset yang dipakai).
2. Sebutkan apa yang akan diubah/dihapus dari template.
3. Tunggu persetujuan pengguna, baru eksekusi.

Perubahan kecil (menambah slide baru mengikuti layout yang ada, mengisi teks) tidak perlu konfirmasi.

### Langkah 6 — Output akhir

Selalu akhiri dengan:

1. **Link langsung desain Canva** (URL dari tool, bukan tebakan) agar pengguna bisa membuka di browser.
2. Ringkasan singkat: jumlah slide, template yang dipakai, aset yang dimasukkan.
3. Daftar hal yang perlu dirapikan manual (jika ada) dan penanda `[PERLU DATA]` yang belum terisi.

Jika link tidak berhasil diperoleh dari tool, tulis jelas: "Link tidak tersedia — tool gagal",
beserta pesan error-nya. **Dilarang** membuat URL contoh seperti `https://www.canva.com/d/xxxx`.

---

## 3. Aturan Penulisan Slide

**Bahasa**
- Bahasa Indonesia akademis, ringkas, mudah dibaca.
- Istilah teknis asing boleh dipakai, beri padanan Indonesia dalam tanda kurung pada kemunculan pertama.
- Tanpa bahasa gaul, tanpa singkatan tidak baku, tanpa emoji di dalam slide.

**Volume teks**
- Maksimal **3–5 poin per slide**.
- Maksimal **~12 kata per poin** (kalimat frasa, bukan paragraf).
- Dilarang "dinding teks": jika materi satu halaman penuh, pecah menjadi beberapa slide.
- Hindari sub-poin bertingkat lebih dari satu level.

**Kualitas**
- Setiap angka, persentase, nama, dan sitasi harus berasal dari `materi/`. Jika tidak ada, tandai `[PERLU DATA]`.
- Konsisten: kapitalisasi judul, tanda baca akhir poin (pilih satu gaya), penomoran.
- Sertakan sumber/catatan kaki pada slide data jika materi menyediakannya.

**Aksesibilitas**
- Kontras teks–latar memadai; ukuran font isi minimal mengikuti template (jangan diperkecil demi memuat teks).
- Jangan menaruh teks di atas gambar ramai tanpa lapisan/gradien.

---

## 4. Larangan Keras

- ❌ Membuat desain dari nol dengan tema acak saat template kampus tersedia di `template/`.
- ❌ Mengedit/menimpa file template asli di `template/`.
- ❌ Mengarang link Canva, ID desain, atau mengklaim sukses tanpa verifikasi tool.
- ❌ Memasukkan data sensitif/rahasia ke Canva tanpa persetujuan pengguna.
- ❌ Mengubah isi `materi/` atau `template/` tanpa diminta (hanya membaca).
- ❌ Menyalin seluruh isi PDF/jurnal ke slide.

---

## 5. Checklist Sebelum Menyatakan Selesai

- [ ] MCP `canva` terhubung dan tool berhasil dipanggil
- [ ] `template/` sudah diperiksa dan template kampus dipakai (atau pengguna menyetujui sebaliknya)
- [ ] Semua file `materi/` sudah dibaca
- [ ] Struktur: Judul → Latar Belakang → Pembahasan → Kesimpulan → Penutup
- [ ] Tiap slide maksimal 3–5 poin, tanpa paragraf panjang
- [ ] Aset dari `assets/` yang relevan sudah masuk
- [ ] Logo/identitas kampus utuh
- [ ] Ringkasan struktur ditampilkan sebelum perubahan besar
- [ ] Link Canva final diberikan dan dapat dibuka
