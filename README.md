# Admin & Kasir — Kedai 3 Bidadari Barokah (Firebase RTDB + Lokasi + Notifikasi)

## Setup Firebase Realtime Database (3 Menit)
1. Gunakan **URL database Firebase RTDB yang sama** dengan aplikasi pelanggan.
2. Tempel URL tersebut ke `databaseURL` di file `firebase-config.js`.
3. Upload seluruh isi ZIP ke repository `kedai-3-bidadari-admin`.
4. Buka **Settings → Pages → Source: GitHub Actions**.

## Login PIN Default
- PIN demo: `1234` (ubah variabel `ADMIN_PIN` di `index.html`).

## Fitur Baru
- **Firebase RTDB Real-time:** Pesanan & member dari HP pelanggan masuk otomatis setiap 6 detik.
- **Notifikasi & Suara Bel:** Klik tombol **Notif** di header untuk notifikasi browser + bunyi chime saat pesanan baru masuk.
- **Lokasi Kedai & Pelanggan:** Klik **Lokasi Kedai** di kedai untuk menyimpan titik GPS resmi ke aplikasi pelanggan. Pesanan yang menyertakan GPS otomatis memunculkan link **Lihat Lokasi GPS** ke Google Maps.
