# Teng-GO — Aplikasi Absensi, Cuti & Lembur

Halaman karyawan Teng-GO (v1.8.0) yang di-host di GitHub Pages. Data tetap tersimpan di Google Sheets milik perusahaan melalui Apps Script.

## Isi repo
- `index.html` — aplikasi (isi `API_URL` dengan URL `/exec` Apps Script)
- `icon-maskable-512.png` — ikon Android (adaptive)
- `favicon.png` — ikon tab browser (juga dipakai saat aplikasi dibuka dari script.google.com)
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — supaya bisa dipasang di layar HP ("Add to Home Screen")

## Setup singkat
1. Apps Script: Deploy → Web app, **Execute as: Me**, **Who has access: Anyone**. Salin URL `/exec`.
2. Cek: buka `URL_EXEC?api=ping` di browser. Harus muncul `{"ok":true,...}`.
3. Buka `index.html`, cari `PASTE_URL_EXEC_DI_SINI`, ganti dengan URL `/exec`. Simpan sebagai UTF-8.
4. Upload semua file ke repo **public** → Settings → Pages → Branch `main` / `(root)` → Save.
5. Isi alamat `https://<akun>.github.io/<repo>/` di Teng-GO → Admin → Pengaturan → URL aplikasi karyawan.

Update Code.gs: Manage deployments → Edit → **New version** (URL `/exec` tetap sama, GitHub tidak perlu diubah).
