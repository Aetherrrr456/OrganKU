# OrganKu

Aplikasi pembelajaran IPAS kelas V SD tentang sistem pernapasan, pencernaan, dan peredaran darah.

## Jalankan sebagai web/PWA
Buka GitHub Pages melalui HTTPS: https://aetherrrr456.github.io/OrganKU/

Pada Android, buka tautan menggunakan Chrome lalu pilih **Instal aplikasi** (atau menu ⋮ → Instal aplikasi / Tambahkan ke layar utama).

## Membuat APK Android
Repositori ini memakai Capacitor. Setiap push pada berkas aplikasi akan menjalankan workflow **Build OrganKu Android APK**.

Untuk membuat APK secara manual:
```bash
npm install
npm run build
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
APK debug akan berada di `android/app/build/outputs/apk/debug/app-debug.apk`.

Untuk mengambil APK dari GitHub: buka tab **Actions**, pilih workflow **Build OrganKu Android APK**, buka proses terbaru yang berhasil, lalu unduh artifact **OrganKu-Android-APK** dan ekstrak berkas APK.

## Catatan
- Simulasi organ 3D menggunakan Three.js dari CDN, sehingga membutuhkan koneksi internet saat membuka simulasi.
- Service worker menyimpan kerangka aplikasi untuk membantu pemuatan ulang, tetapi tidak menyimpan pustaka Three.js; simulasi 3D tidak dijamin berjalan tanpa internet.
- APK yang dihasilkan workflow adalah **debug APK** untuk instalasi/pengujian. Distribusi publik melalui Play Store memerlukan proses signing/release tersendiri.
