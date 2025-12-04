# Panduan Deployment ke Render.com

Berikut adalah langkah-langkah untuk men-deploy aplikasi Laravel Anda ke Render.com menggunakan Docker.

## Prasyarat

1.  Akun **GitHub** (atau GitLab/Bitbucket).
2.  Akun **Render.com**.
3.  Project ini sudah di-push ke repository GitHub Anda.

## Langkah 1: Persiapan Repository

Pastikan file-file berikut sudah ada di repository Anda (sudah saya buatkan):
-   `Dockerfile`: Konfigurasi untuk membangun environment aplikasi.
-   `render.yaml`: Konfigurasi otomatis untuk Render (opsional, tapi memudahkan).

Jika Anda belum melakukan push ke GitHub, lakukan perintah berikut di terminal:

```bash
git add .
git commit -m "Persiapan deployment ke Render"
git push origin main
```

## Langkah 2: Membuat Web Service di Render

### Opsi A: Menggunakan Blueprint (Disarankan)

1.  Login ke Dashboard Render.
2.  Klik tombol **New +** dan pilih **Blueprint**.
3.  Hubungkan akun GitHub Anda dan pilih repository project ini.
4.  Render akan mendeteksi file `render.yaml`.
5.  Klik **Apply**. Render akan otomatis membuat service dan mulai melakukan build.

### Opsi B: Setup Manual (Jika tanpa render.yaml)

1.  Login ke Dashboard Render.
2.  Klik tombol **New +** dan pilih **Web Service**.
3.  Hubungkan akun GitHub Anda dan pilih repository project ini.
4.  Beri nama service, misal `desa-sukma`.
5.  Pada bagian **Runtime**, pilih **Docker**.
6.  Klik **Create Web Service**.

## Langkah 3: Konfigurasi Environment Variables

Jika Anda menggunakan **Opsi A**, beberapa variabel sudah diset otomatis. Namun, Anda perlu mengecek dan menambahkan variabel penting lainnya di menu **Environment** pada dashboard service Anda:

| Key | Value | Keterangan |
| :--- | :--- | :--- |
| `APP_KEY` | (Generate otomatis) | Kunci enkripsi Laravel. Jika kosong, copy dari `.env` lokal Anda. |
| `APP_DEBUG` | `false` | Matikan debug mode di production. |
| `APP_ENV` | `production` | Set environment ke production. |
| `APP_URL` | `https://nama-service-anda.onrender.com` | URL aplikasi Anda setelah deploy. |

**Penting untuk Database:**
Aplikasi ini membutuhkan database. Render menyediakan layanan PostgreSQL (gratis selama trial/hobby), tetapi jika Anda ingin menggunakan MySQL (sesuai default Laravel), Anda bisa:
1.  Membuat database MySQL di penyedia lain (misal: Clever Cloud, Aiven, atau hosting cPanel biasa) dan masukkan kredensialnya ke Environment Variables Render (`DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`).
2.  Atau ubah konfigurasi Laravel untuk menggunakan SQLite (tidak disarankan untuk production karena data akan hilang setiap kali deploy ulang di Render versi gratis).

## Langkah 4: Menunggu Proses Build

Render akan menjalankan `Dockerfile` yang telah dibuat. Proses ini meliputi:
1.  Install PHP 8.2 & Ekstensi.
2.  Install Node.js & Build Assets (Vite).
3.  Setup Apache.

Jika build berhasil, status akan berubah menjadi **Live**, dan Anda bisa mengakses website melalui URL yang diberikan Render.

## Troubleshooting

-   **Error 500**: Cek tab **Logs** di dashboard Render. Biasanya karena `APP_KEY` belum diset atau masalah koneksi database.
-   **Database Error**: Pastikan kredensial database di Environment Variables sudah benar dan database server bisa diakses dari luar (publicly accessible).
