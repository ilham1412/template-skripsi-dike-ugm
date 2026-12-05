# PPT Canva — Workspace Otomatisasi Presentasi

Workspace untuk membuat presentasi Canva **berbasis template kampus** menggunakan MCP server Canva
yang terhubung ke OpenCode.

---

## 1. Struktur Workspace

```
PPT/
├── opencode.json     # Konfigurasi MCP server Canva (remote)
├── AGENTS.md         # SOP wajib agent: cek template → isi konten → output link
├── README.md         # Panduan ini
├── template/         # Template kampus (file PPTX/PDF atau URL/ID desain Canva)
├── materi/           # Bahan materi (.md, .txt, .pdf, catatan, jurnal)
├── assets/           # Gambar, grafik, diagram, logo tambahan
└── outline-*.md      # (dibuat otomatis) ringkasan struktur slide sebelum eksekusi
```

Folder `template/`, `materi/`, dan `assets/` berisi `.gitkeep` hanya agar foldernya tersimpan di Git.
Aman dihapus setelah ada file sungguhan di dalamnya.

---

## 2. Persiapan Awal (sekali saja)

1. **Buka OpenCode di folder ini** (`PPT/`). Konfigurasi `opencode.json` otomatis terbaca.
2. **Login ke Canva:**
   - Jalankan `/mcps` di OpenCode, pilih `canva`, lalu **Sign in** lewat browser.
   - Verifikasi lewat terminal: `opencode mcp list` → status harus `connected`.
3. Jika status masih `needs authentication`, agent tidak akan bisa membuat desain.

> Kredensial OAuth disimpan di luar `opencode.json`. Jangan menaruh API key atau token di file ini.

---

## 3. Cara Pakai

1. **Taruh template kampus** di `template/` (lihat bagian 4).
2. **Taruh materi** di `materi/` — boleh satu atau beberapa file.
3. **Taruh gambar** di `assets/` (opsional, hanya yang ingin dipakai).
4. Minta ke agent, contoh:

   ```
   Buatkan presentasi 12 slide dari materi/ untuk sidang progress skripsi.
   Gunakan template kampus di folder template/ dan masukkan grafik dari assets/.
   ```

5. Agent akan:
   - mengecek `template/` lebih dulu dan memakai template tersebut,
   - membaca semua `materi/` dan menyusun `outline-*.md`,
   - menampilkan ringkasan struktur slide sebelum perubahan besar,
   - membangun slide di Canva, memasukkan aset,
   - mengakhiri dengan **link Canva** yang bisa langsung dibuka.

6. Setelah dapat link: buka di browser untuk perapian tata letak (spasi, alignment, crop gambar).

---

## 4. Isi `template/` — pilih salah satu

**Opsi A — File desain lokal**
- `template/template-kampus.pptx` (paling ideal: punya layout & placeholder teks)
- `template/template-kampus.pdf` (hanya acuan visual; impor ke Canva hasilnya kurang bisa diedit)
- Boleh juga file gambar mockup `.png`/`.jpg` sebagai acuan gaya.

**Opsi B — Link / ID desain Canva**
- Buat file teks, mis. `template/link-canva.md`:

  ```markdown
  # Template Kampus
  URL: https://www.canva.com/design/XXXXXXXX/view
  Catatan: gunakan halaman 1–3 sebagai acuan; warna utama biru UGM.
  ```

- Pastikan desain tersebut **bisa diakses akun Canva** yang login (bukan private milik orang lain).

**Yang perlu diperhatikan**
- Sertakan identitas kampus di template: logo, kop, footer, nomor halaman.
- Kalau ada lebih dari satu template, sebutkan mana yang dipakai di permintaan.
- Jangan menaruh file template berisi data sensitif.

---

## 5. Aturan Konten yang Diterapkan Agent

- Bahasa Indonesia akademis, ringkas.
- Maksimal 3–5 poin per slide, ~12 kata per poin, tanpa paragraf panjang.
- Struktur baku: Judul → Latar Belakang → Pembahasan → Kesimpulan → Penutup.
- Angka/sitasi hanya dari `materi/`; yang belum ada ditandai `[PERLU DATA]`.
- Template kampus dipakai apa adanya; tema acak dilarang saat template tersedia.

Detail lengkap ada di `AGENTS.md`.

---

## 6. Troubleshooting

| Gejala | Solusi |
|--------|--------|
| Tool `canva` tidak muncul | Cek `opencode mcp list`; jalankan `/reload`; pastikan `opencode.json` valid |
| Status `needs authentication` | `/mcps` → `canva` → Sign in |
| Agent bilang template kosong padahal sudah diisi | Pastikan file ada di `PPT/template/`, bukan `../template/` (folder LaTeX skripsi) |
| Ingin logout / ganti akun Canva | `opencode mcp logout canva` lalu sign in ulang |
| Slide terlihat berantakan | Rapikan manual di Canva; minta agent revisi teks/struktur saja |

---

## 7. Catatan

- Folder `../template/` di root repo adalah template **LaTeX skripsi**, bukan template presentasi.
  Jangan tertukar.
- Repositori ini juga punya `../AGENTS.md` untuk penulisan skripsi; `PPT/AGENTS.md` yang berlaku di sini.
