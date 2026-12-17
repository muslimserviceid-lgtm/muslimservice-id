# MuslimService.ID — paket website

Website statis + Cloudflare Pages Functions + Cloudflare D1. Tampilan publik dan panel admin sudah disiapkan. Setelah D1 dan environment variables disetel, perubahan panel admin tersimpan ke database online dan dibaca oleh semua pengunjung.

## Deploy gratis ke Cloudflare Pages

1. Buat akun Cloudflare di https://dash.cloudflare.com/ (gratis).
2. Buat database D1 bernama `muslimservice-db` di menu Workers & Pages > D1.
3. Buka database, pilih Console, jalankan seluruh isi `schema.sql`.
4. Salin Database ID ke `wrangler.toml`, menggantikan `ISI_DATABASE_ID_DARI_CLOUDFLARE`.
5. Upload folder proyek ini ke GitHub sebagai repository baru (atau gunakan metode upload proyek yang tersedia di dashboard Pages).
6. Di Cloudflare Pages, buat project dari repository GitHub:
   - Framework preset: None
   - Build command: kosongkan
   - Build output directory: `public`
   - Root directory: `/`
7. Di Settings > Functions > D1 database bindings, tambahkan binding:
   - Variable name: `DB`
   - D1 database: `muslimservice-db`
8. Di Settings > Variables and Secrets, tambahkan:
   - `ADMIN_PIN` = `250200`
   - `AUTH_SECRET` = string acak panjang minimal 32 karakter. Buat sendiri dan jangan bagikan.
   Setel untuk Production (dan Preview bila diperlukan), lalu redeploy.
9. Buka alamat `*.pages.dev` yang diberikan Cloudflare. Uji tombol “Kelola Website”, masukkan PIN, ubah konten, lalu simpan.

## Catatan keamanan dan sinkronisasi
- PIN tidak ditanam dalam HTML/JavaScript. Pemeriksaan PIN dilakukan di server melalui Pages Function.
- Sesi admin ditandatangani server dan berlaku maksimal 8 jam.
- Ganti `AUTH_SECRET` dengan nilai acak rahasia milik Anda; jangan gunakan contoh publik.
- Jangan mengunggah rahasia ke GitHub.
- Data situs disimpan di D1 dan dibaca oleh semua perangkat. Ini bukan sistem backup; ekspor/backup database secara berkala.
- Batasi ukuran konten situs 45 KB pada endpoint simpan.
- Gunakan nomor WhatsApp dengan format internasional, misalnya awalan 62 tanpa tanda +.
- Logo dapat diatur sebagai emoji atau URL gambar publik melalui panel admin.
- Domain muslimservice.id belum dibeli. Untuk sementara gunakan subdomain gratis `*.pages.dev`. Setelah domain didaftarkan, tambahkan sebagai Custom Domain di Cloudflare Pages dan ikuti instruksi DNS dari Cloudflare.

## Struktur
- `public/index.html`: tampilan publik + panel editor.
- `functions/api/login.js`: validasi PIN dan penerbitan sesi.
- `functions/api/site.js`: membaca/menyimpan konten.
- `schema.sql`: tabel database.
- `wrangler.toml`: konfigurasi Pages + binding D1.

Paket ini belum dipublikasikan ke akun Cloudflare Anda. Penerbitan memerlukan akses akun Cloudflare dan pengaturan database/domain oleh pemilik akun.
