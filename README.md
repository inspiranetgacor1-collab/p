# Foto Kita Blur - Web Gesture App

Versi web dari aplikasi hand gesture. Tidak perlu Python saat sudah deploy.

## Cara Jalan Lokal

Cara paling aman adalah buka lewat local server:

```powershell
cd "C:\Users\RAFLY\Downloads\FotoKitaBlur-web"
py -3.12 -m http.server 8080
```

Lalu buka:

```text
http://localhost:8080
```

Klik **Mulai Kamera** dan izinkan akses kamera.

## Cara Deploy

Upload semua isi folder ini ke static hosting:

- Netlify
- Vercel
- GitHub Pages
- Cloudflare Pages

Webcam hanya jalan di `https://` atau `localhost`. Kalau dibuka langsung dari file `index.html`, browser biasanya memblokir kamera.

## Gesture

- V sign: efek blur + teks "Foto kita blur" + musik.
- Jempol: efek edge hijau.
- Genggam: red mode + audio.

## Catatan

App memakai MediaPipe Hands JavaScript melalui CDN, jadi saat deploy browser harus punya akses internet untuk memuat model MediaPipe.
