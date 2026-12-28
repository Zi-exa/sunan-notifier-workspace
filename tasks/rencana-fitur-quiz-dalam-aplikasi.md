# Rencana Fitur: Kerjakan Quiz dan Kumpulkan Tugas Langsung di Aplikasi SUNAN Notifier

Tanggal: 28 Desember 2026
Status: rencana, belum dikerjakan

## Tujuan

Mahasiswa bisa mengerjakan quiz SUNAN UMK langsung di dalam aplikasi
SUNAN Notifier, tanpa membuka web SUNAN di browser. Mahasiswa tetap
menjawab sendiri, aplikasi hanya menjadi tampilan pengerjaan quiz,
sama seperti aplikasi Moodle resmi.

Keputusan tambahan zaa 28 Desember 2026: untuk tugas biasa yang bukan
quiz, tombol "Buka Tugas di SUNAN" juga diganti menjadi pengumpulan
tugas langsung di dalam aplikasi. Jadi satu halaman detail tugas
melayani dua aksi, mengerjakan kuis untuk aktivitas quiz dan
mengumpulkan tugas untuk aktivitas assignment.

Di luar ruang lingkup, secara tegas:

- Menjawab quiz secara otomatis, termasuk dengan AI.
- Mengakali batas waktu, password attempt, atau aturan quiz lain.
- Menyimpan atau membagikan soal dan jawaban quiz ke pengguna lain.

## Bukti kelayakan

Sudah terverifikasi 28 Desember 2026 dengan token service
`moodle_mobile_app` yang sama dengan yang dipakai aplikasi sekarang.
API SUNAN menyediakan 18 fungsi `mod_quiz`, termasuk semua yang
dibutuhkan fitur ini:

| Kebutuhan | Fungsi API |
| --- | --- |
| Daftar quiz per mata kuliah | `mod_quiz_get_quizzes_by_courses` |
| Info akses dan aturan quiz | `mod_quiz_get_quiz_access_information` |
| Attempt yang sudah pernah dikerjakan | `mod_quiz_get_user_attempts` |
| Mulai attempt baru | `mod_quiz_start_attempt` |
| Ambil soal per halaman | `mod_quiz_get_attempt_data` |
| Simpan jawaban (autosave) | `mod_quiz_save_attempt` |
| Submit attempt | `mod_quiz_process_attempt` |
| Ringkasan sebelum submit | `mod_quiz_get_attempt_summary` |
| Review hasil dan nilai | `mod_quiz_get_attempt_review`, `mod_quiz_get_user_best_grade` |

Token Moodle pengguna sudah tersimpan di SecureStore HP sejak login
(sesuai PRD), jadi aplikasi bisa memanggil API SUNAN langsung dari HP.
Tidak perlu jalur baru lewat Supabase, dan jawaban quiz tidak melewati
server SUNAN Notifier.

Belum terverifikasi:

- Bentuk data soal nyata dari quiz SUNAN, karena belum pernah memulai
  attempt sungguhan. Ini hanya boleh diuji di quiz latihan.
- Tipe soal apa saja yang benar benar dipakai dosen UMK.
- Perilaku quiz berpassword, quiz dengan navigasi berurutan, dan quiz
  yang mewajibkan browser khusus.

## Ruang lingkup versi pertama

Masuk:

- Daftar quiz aktif dan akan datang dari semua mata kuliah, dengan
  waktu buka, waktu tutup, batas waktu pengerjaan, dan jumlah attempt
  yang sudah dipakai.
- Layar persiapan sebelum mulai: aturan quiz, sisa attempt, dan
  peringatan bahwa menekan mulai berarti attempt tercatat di SUNAN.
- Pengerjaan soal pilihan ganda (satu dan banyak jawaban) dan benar
  salah, satu soal per layar, dengan navigasi nomor soal.
- Timer mundur sesuai batas quiz, autosave jawaban ke SUNAN setiap
  jawaban berubah.
- Layar ringkasan sebelum submit: soal yang belum dijawab ditandai.
- Submit, lalu tampilkan nilai dan review bila dosen mengizinkannya.
- Melanjutkan attempt yang belum selesai, misalnya aplikasi tertutup
  di tengah pengerjaan.

Tidak masuk versi pertama:

- Tipe soal selain pilihan ganda dan benar salah. Bila quiz berisi
  tipe soal lain, aplikasi menampilkan pemberitahuan dan tombol
  membuka quiz di web SUNAN, sebelum attempt dimulai.
- Upload file sebagai jawaban.
- Mode offline penuh. Koneksi putus sesaat ditangani dengan antrean
  autosave dan peringatan, bukan pengerjaan offline.

## Alur layar

1. Quiz tetap satu kelompok dengan tugas di tab Tugas, seperti
   sekarang. Tidak ada tab baru dan tidak ada daftar quiz terpisah.
   Keputusan zaa 28 Desember 2026.
2. Detail quiz memakai halaman detail tugas yang sudah ada. Tombol
   "Buka Kuis di SUNAN" diganti menjadi tombol mengerjakan kuis di
   dalam aplikasi, dengan label mengikuti keadaan: Kerjakan Kuis,
   Lanjutkan Kuis, atau Lihat Hasil. Di build rilis selama masa
   pretest, tombol lama tetap tampil karena fitur belum dirilis.
   Tombol membuka web SUNAN hanya muncul sebagai jalan keluar bila
   tipe soal quiz belum didukung aplikasi.
3. Konfirmasi mulai: ringkasan aturan, tombol Mulai Attempt.
4. Pengerjaan: timer di atas, soal, pilihan jawaban, tombol
   Sebelumnya dan Berikutnya, peta nomor soal dengan tanda terjawab.
5. Ringkasan: daftar nomor soal dan statusnya, tombol Submit.
6. Hasil: nilai, status lulus bila ada, tombol review bila diizinkan.

## Pengumpulan tugas biasa di dalam aplikasi

Bukti kelayakan, terverifikasi 28 Desember 2026 dari daftar fungsi API
SUNAN: tersedia `mod_assign_get_submission_status`,
`mod_assign_save_submission`, `mod_assign_submit_for_grading`, dan
`mod_assign_get_grades`. Aplikasi sekarang juga sudah membaca status
pengumpulan untuk menampilkan status tugas.

Alur yang direncanakan:

1. Halaman detail tugas menampilkan status pengumpulan, deadline,
   sisa waktu, dan file yang sudah terkumpul bila ada.
2. Tombol utama menjadi Kumpulkan Tugas, atau Ubah Pengumpulan bila
   sudah ada draft dan dosen masih mengizinkan perubahan.
3. Mahasiswa memilih file dari HP, dan mengisi teks online bila tipe
   pengumpulan itu diaktifkan dosen untuk tugas tersebut.
4. Aplikasi mengunggah file ke area draft SUNAN, lalu menyimpan
   pengumpulan sebagai draft.
5. Mahasiswa menekan Kirim untuk Dinilai, aplikasi meminta konfirmasi
   yang jelas karena sesudah terkirim pengumpulan bisa terkunci,
   tergantung pengaturan dosen.
6. Sesudah terkirim, aplikasi menampilkan bukti status terkumpul,
   waktu pengiriman, dan nilai serta umpan balik bila sudah tersedia.

Hal yang harus ditangani:

- Unggah file memakai endpoint unggah Moodle yang terpisah dari Web
  Services biasa, dengan parameter token yang berbeda namanya dari
  fungsi API biasa. Jalur ini sudah teruji berhasil 28 Desember 2026
  lewat konektor unggah Muse, file uji kecil masuk ke area draft
  SUNAN atas nama zaa tanpa mengumpulkan tugas apa pun. Yang belum
  teruji adalah rangkaian penuhnya di dalam aplikasi, jadi pengujian
  pertama tetap wajib di tugas latihan, bukan tugas asli.
- Batas ukuran file, jumlah file, dan tipe file mengikuti pengaturan
  tiap tugas dari dosen. Aplikasi membaca aturan itu dan menolak file
  yang tidak sesuai sebelum unggah dimulai, dengan pesan yang jelas.
- Sebagian tugas memakai pernyataan kejujuran yang wajib dicentang
  sebelum kirim. Aplikasi harus menampilkannya apa adanya.
- Tugas kelompok, pengumpulan yang sudah terkunci, dan tugas yang
  sudah lewat deadline mengikuti status dari SUNAN, aplikasi tidak
  membuka jalan pintas apa pun.
- Memilih file dari HP membutuhkan library pemilih dokumen yang
  belum ada di aplikasi sekarang. Itu perubahan native, artinya
  build pretest perlu APK preview baru sekali, sesudah itu update
  JavaScript berikutnya tetap bisa lewat EAS Update channel preview.

Perkiraan kasar tambahan waktu untuk pengumpulan tugas: 3 sampai 5
hari, termasuk pengujian unggah di tugas latihan. Tahap ini bisa
dikerjakan sesudah atau sebelum pengerjaan quiz, karena jalurnya
terpisah.

## Hal teknis yang harus ditangani

- HTML soal: teks soal dan pilihan dari Moodle berbentuk HTML.
  Perlu render aman termasuk gambar soal. Gambar di dalam soal
  diambil dari `pluginfile.php` dan membutuhkan token, jadi URL
  gambar harus disesuaikan sebelum ditampilkan.
- Rumus matematika: Moodle bisa memakai MathJax atau TeX. Versi
  pertama menampilkan apa adanya bila belum bisa dirender rapi.
- Timer adalah milik server. Aplikasi menampilkan hitung mundur dari
  waktu mulai attempt di server, dan saat waktu habis aplikasi
  memicu submit otomatis seperti perilaku web SUNAN.
- Autosave memakai `mod_quiz_save_attempt` dengan data jawaban per
  slot soal. Jawaban terakhir yang tersimpan di server adalah yang
  dinilai, jadi kegagalan autosave harus terlihat jelas oleh
  mahasiswa, bukan diam diam.
- Navigasi berurutan: sebagian quiz melarang kembali ke soal
  sebelumnya. Aplikasi harus menghormati aturan itu dari data attempt.
- Password attempt: bila quiz memakai password, aplikasi meminta
  password itu sebelum mulai, sama seperti di web.
- Token kedaluwarsa di tengah attempt: aplikasi meminta login ulang
  tanpa menghilangkan attempt yang sedang berjalan di server.

## Risiko dan mitigasi

| Risiko | Mitigasi |
| --- | --- |
| Attempt terbuang karena bug aplikasi | Uji hanya di quiz latihan, layar konfirmasi sebelum mulai, autosave terlihat statusnya |
| Jawaban tidak tersimpan karena koneksi | Antrean autosave, indikator tersimpan atau gagal, submit diblokir bila masih ada jawaban belum tersimpan |
| Tipe soal tidak didukung muncul di tengah quiz | Cek tipe soal quiz sebelum attempt dimulai lewat `mod_quiz_get_quiz_required_qtypes`, arahkan ke web bila ada yang belum didukung |
| Dosen atau kampus keberatan | Fitur hanya menampilkan quiz milik akun mahasiswa itu sendiri, tidak mengubah aturan quiz apa pun |
| Soal bocor lewat aplikasi | Aplikasi tidak menyimpan soal sesudah attempt selesai dan tidak menyediakan tombol bagikan soal |

## Pengujian

Pengujian attempt sungguhan hanya di quiz latihan yang tidak dinilai.
Pilihan sumber quiz latihan, urut dari yang paling aman:

1. Minta dosen atau admin SUNAN membuatkan quiz dummy untuk pengujian.
2. Quiz latihan yang memang disediakan mata kuliah untuk latihan.
3. Course atau quiz yang dibuat khusus bila akun punya hak membuat.

Skenario uji minimum:

- Mulai attempt, jawab sebagian, tutup aplikasi, buka lagi, attempt
  bisa dilanjutkan dengan jawaban utuh.
- Matikan koneksi saat menjawab, nyalakan lagi, autosave terkirim.
- Biarkan timer habis, attempt tersubmit otomatis.
- Submit manual, nilai di aplikasi sama dengan nilai di web SUNAN.
- Quiz berpassword dan quiz navigasi berurutan berperilaku sama
  seperti di web.

## Tahapan dan perkiraan waktu

Perkiraan kasar, bukan janji:

1. Daftar quiz dan detail quiz, hanya baca, tanpa memulai attempt.
   Sekitar 1 sampai 2 hari. Tahap ini aman diuji di akun asli.
2. Pengerjaan pilihan ganda dan benar salah, timer, autosave,
   ringkasan, submit. Sekitar 3 sampai 5 hari, termasuk pengujian di
   quiz latihan.
3. Hasil, review, lanjutkan attempt, penanganan error dan koneksi.
   Sekitar 2 sampai 3 hari.

## Build pretest dibedakan dari build rilis

Keputusan zaa 28 Desember 2026: selama masa pretest, fitur quiz hanya
ada di build pengujian, bukan di build rilis yang dipakai pengguna
umum. Fondasinya sudah ada di project:

| | Build pretest | Build rilis |
| --- | --- | --- |
| Package Android | `id.umk.sunannotifier.preview` | `id.umk.sunannotifier` |
| Cara build lokal | `npm run prebuild:android:preview` | `npm run prebuild:android:production` |
| Channel update | `preview` | `production` |
| Pengguna | zaa dan tester yang dipilih | semua pengguna |

Karena package-nya berbeda, build pretest dan build rilis bisa
terpasang berdampingan di HP yang sama tanpa saling menimpa, dan data
loginnya terpisah.

Aturan selama pretest:

- Fitur quiz hanya diaktifkan di build preview, memakai penanda
  varian build, bukan sekadar disembunyikan di tampilan.
- APK pretest tidak diupload ke repo rilis publik dan tidak masuk
  manifest update yang dibaca aplikasi rilis.
- Patch lewat EAS Update untuk pretest hanya diterbitkan ke branch
  `preview`, tidak pernah ke `production`.
- Fitur baru dipindah ke build rilis hanya sesudah lulus skenario uji
  di quiz latihan dan zaa memutuskan rilis. Perpindahan itu berupa
  rilis versi baru seperti biasa, bukan menyalakan penanda dari jauh.

Update otomatis build pretest, terverifikasi dari kode mobile:

- Perubahan JavaScript dan tampilan: otomatis terdeteksi lewat EAS
  Update channel `preview`. Aplikasi mengecek saat dibuka, mengunduh
  di latar belakang, lalu menawarkan tombol Update sekarang untuk
  memuat ulang. Syaratnya patch diterbitkan ke branch `preview` dan
  runtime version tidak berubah.
- Perubahan native, misalnya library baru atau izin Android baru:
  tidak bisa lewat EAS Update, harus build APK preview baru dan
  dipasang manual, atau lewat manifest update khusus preview.
- Jebakan yang harus dihindari: manifest update APK yang sekarang
  menunjuk ke rilis production. Build preview tidak boleh membaca
  manifest itu, karena prompt update akan menawarkan APK production
  yang package-nya berbeda. Build preview harus memakai manifest
  khusus preview, atau pemeriksaan manifest dimatikan di varian
  preview dan hanya mengandalkan EAS Update.
- Catatan script: `npm run build:local:apk` saat ini menjalankan
  prebuild production, bukan preview. Build APK pretest lokal harus
  memakai `npm run prebuild:android:preview` lalu Gradle release
  secara manual, atau script khusus preview ditambahkan.

## Keputusan yang perlu diambil zaa

1. Sumber quiz latihan untuk pengujian tahap 2.
2. Siapa saja tester build pretest selain zaa. Fitur ini tidak masuk
   build rilis selama masa pretest, sesuai keputusan di atas.
3. Selesai diputuskan: quiz menyatu dengan daftar tugas, tombol
   "Buka Kuis di SUNAN" di detail tugas diganti tombol mengerjakan
   kuis di dalam aplikasi.
