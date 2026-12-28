# Pretest Tugas di Android

Kuis dan tugas biasa tetap di tab **Tugas**. Buka kartu untuk memeriksa aturan terbaru dari SUNAN. Mahasiswa memilih sendiri setiap jawaban. Modul ini memakai token sesi di HP untuk mengakses Moodle langsung. Soal, jawaban, dan sandi kuis hanya berada dalam memori layar. Aplikasi tidak mengirimnya ke Supabase atau menyediakan aksi bagikan.

## Build dan pemeriksaan lokal

Gunakan Node 22 atau 24 dari folder `mobile`. Untuk prebuild dan APK, gunakan JDK serta Android SDK sesuai panduan [build lokal](local-android-build.md). Skrip APK membersihkan direktori Android yang dihasilkan Expo.

```sh
npm ci
npm run typecheck
npm run lint
npm run test:notification-policy
npm run test:preview
npm run check:preview-bundles
npm run build:local:apk:preview
```

Tes menggunakan React Test Renderer dan respons tiruan. Pemeriksaan bundel menjalankan Expo export Android secara lokal untuk kedua profil dan memastikan keenam jalur tulis hanya ada di bundel preview. Perintah terakhir menghasilkan APK lokal di `android/app/build/outputs/apk/release/app-release.apk` jika toolchain Android tersedia.

| Pemeriksaan | Preview | Production |
| --- | --- | --- |
| Package | `id.umk.sunannotifier.preview` | `id.umk.sunannotifier` |
| Kanal | `preview` | `production` |
| Runtime versi 1.1.1 | `1.1.1-preview-tasks-v1` | `1.1.1` |
| Detail | Aktivitas dalam aplikasi | Tautan SUNAN |
| Manifest APK | Dinonaktifkan | Tetap seperti semula |

Metro mengganti modul aktivitas dengan modul kosong di luar profil preview. Saat berjalan, akses juga memerlukan ID aplikasi, kanal dan runtime native preview yang cocok. Expo Go dan mode data tiruan tidak membuka akses tulis. Pada Android modul pemilih dokumen dikecualikan dari build production. Profil `preview` diperlukan selama prebuild **dan** bundling Gradle. Pembaruan OTA pada runtime lama tidak bisa menambahkan modul ini. Jangan unggah APK uji ke rilis publik, ubah manifest production atau menerbitkan patch lintas kanal.

## Verifikasi perangkat sebelum rilis

Gunakan akun pengujian yang diizinkan dan login langsung di perangkat. Simpan kredensial di luar repo, tangkapan layar, log dan percakapan. Gunakan hanya kuis tanpa nilai dan tugas latihan khusus. Belum ada persetujuan rilis ke pengguna umum.

- [ ] Pastikan kedua paket bisa dipasang berdampingan dan sesi login terpisah. Preview tidak menawarkan APK production.
- [ ] Buka kuis yang belum dibuka, habis kesempatan, atau memerlukan peramban khusus. Pastikan tidak ada tombol mulai aktif. Untuk tipe soal di luar pilihan ganda dan benar/salah, pastikan jalur web tersedia sebelum attempt.
- [ ] Coba kuis latihan dengan sandi, navigasi berurutan, beberapa halaman, satu dan banyak pilihan, rumus dan gambar. Periksa format HTML dan pemuatan gambar melalui pluginfile. TeX ditampilkan sebagai teks. Gambar terbatas pada PNG, JPEG, GIF dan WebP hingga 5 MiB dari origin SUNAN.
- [ ] Setelah konfirmasi mulai, jawab sebagian lalu tunggu indikator tersimpan. Tutup aplikasi, buka lagi, lanjutkan attempt yang sama. Putuskan koneksi sebentar dan pastikan jawaban terbaru tersimpan setelah pulih. Antrean hanya berada di memori. Jangan tutup layar bila masih gagal.
- [ ] Uji token kedaluwarsa dengan akun latihan. Login ulang dan lanjutkan dari jawaban yang dikonfirmasi server. Bandingkan batas waktu individual, perpindahan ke latar belakang, ringkasan, submit manual, waktu habis, masa tenggang, nilai dan pembatasan review terhadap Moodle. Jika aplikasi ditutup atau jaringan mati, status akhir ditentukan server.
- [ ] Coba tugas latihan teks dan dokumen. Uji batas jumlah, tipe, ukuran dan kata, pembatalan, draf, perubahan, pernyataan, konfirmasi, waktu pengiriman, nilai dan umpan balik. Pastikan file dapat dibaca di Moodle. Saat mengganti kumpulan berkas, pilih ulang semua berkas yang diinginkan.
- [ ] Cek tugas terkunci, perpanjangan, batas akhir dan pengumpulan langsung tanpa tahap draf. Tugas kelompok, timer khusus, konten yang tidak bisa diedit dengan aman dan tugas langsung dengan pernyataan wajib dibatasi untuk mencegah perubahan tanpa dukungan aturan yang memadai.
- [ ] Jika respons tulis hilang, periksa status sebelum mengulang tindakan. Jangan menyatakan terkirim tanpa status dari SUNAN.

## Acuan kontrak Moodle

Implementasi mengacu pada [layanan kuis](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/mod/quiz/classes/external.php), [layanan tugas](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/mod/assign/externallib.php) dan [endpoint unggah ke area draf](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/webservice/upload.php). Versi dan konfigurasi SUNAN harus diverifikasi lewat aktivitas latihan.
