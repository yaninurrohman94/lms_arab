# EduGuard LMS (GitHub Pages / Vercel + Supabase)

Aplikasi statis (tanpa build). Isi folder ini = isi repo.

## 1. Database (sekali saja)
1. Supabase > SQL Editor > tempel isi `supabase/schema.sql` > Run (aman diulang, data lama tetap).
2. Authentication > Providers > Email: matikan "Allow new users to sign up". Buat akun admin di Authentication > Users > Add user.

## 2. Konfigurasi
Edit `config.js`: isi `SUPABASE_URL` dan `SUPABASE_ANON_KEY` (Project Settings > API, kunci *anon public*). Kosong = mode DEMO.

## 3a. Deploy GitHub Pages
```
git init && git add . && git commit -m "EduGuard"
git branch -M main
git remote add origin https://github.com/USERNAME/eduguard.git
git push -u origin main
```
Repo > Settings > Pages > Source: `main` / root. URL: `https://USERNAME.github.io/eduguard/`

## 3b. Deploy Vercel
vercel.com > Add New Project > import repo > Framework: Other, tanpa build command > Deploy.

## Catatan
- Token ujian ON/OFF diatur server (Dashboard Admin / Pengaturan); tidak berganti otomatis, klik "Buat Token Baru".
- Live Gameshow: Admin buka room > peserta masukkan PIN. Layar sinkron otomatis (polling 3 detik), skor dihitung server.
- Gameshow Solo mengirim kunci jawaban ke browser peserta; pakai modul latihan terpisah dari ujian resmi.
