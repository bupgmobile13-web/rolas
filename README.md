# DBX PoC v0.13

Proyek Android untuk pengujian AudioPolicy, capture playback melalui Remote Submix, Master Rec, dan Master Monitor. Versi ini menambahkan izin runtime RECORD_AUDIO dan penanganan tulis AudioTrack yang tidak membuang blok parsial.

## Catatan status routing

Versi ini belum membuktikan atau mengimplementasikan pengalihan playback eksklusif seperti soundcard virtual internal. `ROUTE_FLAG_LOOP_BACK` adalah jalur capture Remote Submix; pada firmware tertentu audio sumber asli masih dapat terdengar. Pemeriksaan UID root dan konfigurasi audio hanya diagnostik/prasyarat, bukan bukti bahwa jalur sumber sudah dialihkan.

Shizuku harus dijalankan dalam mode Magisk Root. Aplikasi menolak memulai mix jika proses service bukan UID 0.

## Persiapan repository GitHub dari ZIP melalui HP

1. Buat repository GitHub kosong dengan branch `main`.
2. Buat folder `.github/workflows`.
3. Upload file `extract-zip.yml` ke `.github/workflows/extract-zip.yml`, lalu commit.
4. Upload file `build.yml` ke `.github/workflows/build.yml`, lalu commit.
5. Upload satu file `DBX-PoC-v0.12-GitHub.zip` ke root repository, lalu commit.
6. Buka tab **Actions** → **Extract DBX project ZIP** → **Run workflow**.
7. Tunggu workflow ekstraksi selesai hijau. Source Android akan berada langsung di root repository. Workflow sengaja tidak menimpa folder `.github`, agar tidak membutuhkan izin khusus untuk mengubah workflow melalui `GITHUB_TOKEN`.
8. Buka **Actions** → **DBX Android Debug Build** → **Run workflow**.
9. Jika build hijau, buka hasil run → **Artifacts** → **DBX-PoC-debug** untuk mengambil APK. Jika gagal, unduh **DBX-build-diagnostics**; di dalamnya ada log Gradle/SDK dan laporan build.

Jangan menjalankan build sebelum ekstraksi selesai. Ekstraksi dan build adalah dua workflow terpisah.

## Konfigurasi build

- JDK 17
- Gradle 8.2.1 (disediakan workflow diagnostik)
- Android SDK Platform 34
- Android Build Tools 34.0.0
- Task: `:app:assembleDebug`

## Perubahan v0.13

- Menambahkan deklarasi dan permintaan izin runtime `RECORD_AUDIO`; tanpa ini `AudioRecord` mic tidak dapat dibuka.
- Memperbesar blok pemrosesan dari 10 ms menjadi 20 ms untuk mengurangi risiko underrun akibat jitter thread.
- Mengganti penulisan monitor non-blocking yang dapat membuang sisa blok dengan penulisan blocking sampai seluruh blok terkirim.
- Menonaktifkan permintaan performance mode low-latency pada track monitor agar tidak memaksa jalur berbuffer sangat kecil pada perangkat yang belum tentu stabil.

Catatan: perubahan ini menargetkan gejala mic tidak masuk dan audio monitor patah-patah. Ini belum mengimplementasikan pengalihan playback eksklusif; `LOOP_BACK` masih capture Remote Submix.
