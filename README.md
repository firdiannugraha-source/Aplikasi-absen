# Absen PKL · Astrido Rejeki Daihatsu (Capacitor Android App)

**v2.0.0**: tampilan baru, scan wajah otomatis (1:N), registrasi wajah, konfirmasi nama, skor absensi, verifikasi lokasi bengkel.
Untuk update berikutnya cukup ganti isi `www/index.html`, commit, lalu tunggu GitHub Actions membuat APK baru.

Paket proyek ini siap untuk dijadikan file `.apk` menggunakan **Capacitor** (baik lewat PC maupun otomatis via **GitHub Actions**).

## Cara 1: Build Otomatis via GitHub Actions (Tanpa Install Android Studio)
1. Buat repository baru di GitHub (bisa Private atau Public).
2. Upload seluruh isi folder proyek ini ke repository tersebut (pastikan folder `.github/workflows/build-apk.yml` ikut ter-upload).
3. Buka tab **Actions** di GitHub repository kamu.
4. Pilih workflow **Build Android APK**, lalu tunggu proses build selesai (~3-5 menit).
5. Unduh file **`Absen-PKL-v2-Debug-APK`** di bagian **Artifacts** paling bawah halaman workflow.

## Cara 2: Build Manual di PC / Laptop
1. Pastikan **Node.js** dan **Android Studio** sudah terinstal.
2. Buka terminal di folder proyek ini, jalankan:
   ```bash
   npm install
   npx cap add android
   ```
3. Buka `android/app/src/main/AndroidManifest.xml`, tambahkan izin berikut sebelum tag `<application>`:
   ```xml
   <uses-permission android:name="android.permission.CAMERA" />
   <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
   <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
   ```
4. Jalankan sinkronisasi dan build:
   ```bash
   npx cap sync android
   cd android
   ./gradlew assembleDebug
   ```
5. File `.apk` dapat diambil di `android/app/build/outputs/apk/debug/app-debug.apk`.
