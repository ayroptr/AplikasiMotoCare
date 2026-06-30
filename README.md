# MotoCare

Aplikasi ini dibuat dan dikembangkan oleh **Aryo Maulana Putra**.

Aplikasi Android Java untuk pencatatan perawatan motor. Fitur utama:

- akun pengguna melalui pendaftaran Gmail, nama, alamat, dan password;
- dukungan lebih dari satu kendaraan dengan satu kendaraan aktif;
- edit dan pemilih hapus data pada servis, oli, BBM, pajak, dan pemeriksaan ban;
- akun dan seluruh data kendaraan disimpan offline di penyimpanan internal HP;
- pemeriksaan visual ban memakai kamera atau file foto dan model TensorFlow Lite offline
  yang menolak foto non-ban;
- hasil `Layak`, `Perlu Dicek`, atau `Tidak Layak` beserta keyakinan model;
- tanggal transaksi otomatis dan jam dashboard real-time.

Fitur sensor guncangan sudah dihapus.

## Penyimpanan lokal

Aplikasi tidak memakai MySQL, API PHP, maupun koneksi internet. Akun, kendaraan,
dan seluruh riwayat disimpan dalam penyimpanan privat aplikasi di HP. Foto ban
dari kamera atau pemilih file disalin ke folder privat aplikasi dan hasil pemeriksaan
disimpan bersama riwayat kendaraan aktif.

## Model ban

Model dilatih dari 2.225 gambar ban pada gabungan dua ZIP dataset yang diberikan
(1.062 `good`, 1.163 `defective`) serta 2.225 foto objek umum sebagai kelas
`non_tire`. Folder `good` dan `GoodTireTread` digabung sebagai kelas `good`,
sedangkan `defective` dan `BadTireTread` digabung sebagai kelas `defective`.
Ringkasan evaluasi tersimpan di
`ml/training_report.json`, sedangkan cara training ulang ada di `ml/README.md`.

Foto diproses dan disimpan di perangkat tanpa diunggah. Hasil pemindaian hanya skrining
visual. Kamera tidak dapat
mengukur tekanan, kedalaman alur, usia/karet ban, atau kerusakan tersembunyi;
jika ragu, lakukan pemeriksaan langsung di bengkel.

## Build

```powershell
.\gradlew.bat assembleDebug
```

APK debug berada di `app/build/outputs/apk/debug/app-debug.apk`.
