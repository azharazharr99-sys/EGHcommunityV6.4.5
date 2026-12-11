# Edu Geo History Community (EGH) V6.45

Versi ini mempertahankan desain dan fitur visual Edu Geo History Community V5, dengan alur pendaftaran yang dialihkan langsung ke WhatsApp.

## Perubahan dari versi Supabase
- Supabase SDK, `config.js`, dan `database.sql` dihapus.
- Tidak ada login, password, atau akun anggota di website.
- Form pendaftaran meminta nama, kota/daerah, dan minat (opsional), lalu membuka WhatsApp dengan pesan yang sudah disusun.
- Nomor tujuan WhatsApp: `+62 856-0059-9514`.
- Tidak ada database anggota bersama. Data baru diterima pengelola melalui percakapan WhatsApp.

## Fitur V5 yang dipertahankan
- Workspace/dashboard, navigasi sidebar, halaman anggota, pengumuman, dan profil owner.
- Observatorium tata surya dengan kontrol jeda, zoom, dan kecepatan orbit.
- Embed playlist Spotify resmi.
- Mode terang/gelap, suara antarmuka, animasi, dan tampilan responsif.

## Deploy ke GitHub + Vercel
1. Ekstrak ZIP.
2. Upload seluruh isi folder ini ke root repository GitHub (jangan upload folder pembungkusnya).
3. Pastikan `index.html`, `style.css`, `script.js`, dan `egh-logo.png` berada langsung di root.
4. Commit changes. Vercel akan menjalankan deployment statis otomatis.

Catatan: pengaturan tema, suara, playlist Spotify, dan beberapa preferensi disimpan di browser perangkat masing-masing. Tanpa backend, perubahan tersebut tidak tersinkron antarperangkat. Pengumuman yang tampil merupakan konten contoh statis.

---
## V6.45 (upgrade, tanpa menghapus fitur V5)
File baru: `v545.css`, `v545.js` (dimuat setelah file V5; `style.css`/`script.js` tidak diubah). `index.html` hanya ditambah tag link/script, loader, canvas, scroll bar, dan tombol back-to-top.
Baru: latar angkasa (bintang, nebula, galaksi spiral, lubang hitam, meteor, parallax) dengan pengaturan Reduce motion & mode hemat; wizard pendaftaran 3 langkah + kartu anggota pratinjau (flip, holografik) -> WhatsApp; EGH Pengadilan (BAB I-VII draf, laporan -> WhatsApp); Quiz Center (14 soal, riwayat lokal); Sertifikat draf (cetak ke PDF).
Butuh backend/konten pengurus: nomor anggota & verifikasi/QR, daftar perkara & arsip putusan, leaderboard, pengumuman real-time, galeri/artikel/video, statistik anggota.
Deploy Vercel: upload isi folder ke root repo GitHub, import di Vercel, Framework Preset "Other", tanpa build command.


---
## V6.45 — Pembaruan identitas resmi EGH
- Nama: Edu Geo History Community · Singkatan: EGH · Branding: 『EGH』 · Kategori: History, Geography & Education Community.
- Owner: @geomap.indo (dashboard, profil owner, About, footer, admin, majelis hakim, e-sertifikat + tanda tangan digital).
- Akun resmi komunitas: @edugeohistory1 (halaman Kontak & Akun Resmi, footer, tombol akun resmi). Seluruh penyebutan akun lama sudah dihapus dan diganti sesuai ketentuan.
- WhatsApp resmi: 085600599514 (wa.me/6285600599514) untuk semua tombol pendaftaran & kontak.
- Logo: `egh-logo.png` (512px), `egh-emblem.png` (192px), `egh-favicon.png` (64px), `egh-logo-full.jpg` (og:image). File `eoa-*.svg` dihapus.
- Link media sosial memakai TikTok (sama seperti tombol owner sebelumnya); ubah URL di `index.html` dan `v545.js` bila akun ada di platform lain.

---
## V6.45 — Tema sejarah + liquid glass
- Latar bertema sejarah: foto logo EGH diburamkan bernuansa sepia, garis peta kuno, kompas samar, vignette, dan grain kertas. Animasi bintang/galaksi dimatikan (lebih ringan).
- Palet emas–perunggu–hijau patina, judul memakai font serif (Playfair Display).
- Efek liquid glass: blur + saturasi, highlight spekular tepi atas, dan kilau yang mengikuti pointer pada panel, sidebar, topbar, kartu, tombol, dan modal.
- Halaman "Observatorium" diganti **Linimasa & Atlas** (linimasa interaktif + fakta geografi). Simulasi tata surya disembunyikan, bukan dihapus.
- Quiz Center kini berisi 14 soal Sejarah Indonesia, Sejarah Dunia, dan Geografi; divisi komunitas bertema sejarah/geografi/edukasi.
