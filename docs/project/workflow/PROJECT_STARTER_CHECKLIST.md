# Project Starter Checklist — WK

Fungsi:
Dokumen ini digunakan saat WK dipakai sebagai template untuk project nyata atau project turunan.

Isi checklist minimal:

* Mode penggunaan
  * [ ] Greenfield / project dari nol

* Project identity
  * [ ] Nama project sudah ditentukan
  * [ ] Nama repository sudah sesuai
  * [ ] Deskripsi project sudah jelas
  * [ ] Tujuan project sudah jelas
  * [ ] Target user sudah jelas

* Template adaptation
  * [ ] README.md sudah disesuaikan dengan project nyata
  * [ ] FEATURES.md sudah disesuaikan menjadi fitur website/aplikasi nyata
  * [ ] Nama WK tidak tertinggal sebagai nama project nyata kecuali sebagai referensi template
  * [ ] F00 tetap dipahami sebagai workflow foundation, bukan fitur aplikasi

* Project type
  * [ ] Static / Landing Page
  * [ ] Frontend-only Dynamic Website
  * [ ] Fullstack Single Role
  * [ ] Fullstack Multi Role
  * [ ] Fullstack Multi Role + Admin CMS

* Role mode
  * [ ] Single role
  * [ ] Multi role
  * [ ] Role belum diperlukan

* Area usage
  * [ ] client/ akan digunakan
  * [ ] server/ akan digunakan
  * [ ] database akan digunakan
  * [ ] deployment akan disiapkan
  * [ ] docs-only untuk tahap awal

* Workflow scenario
  * [ ] Docs-first
  * [ ] Client-first
  * [ ] Backend-first
  * [ ] Database-first
  * [ ] Fast prototype
  * [ ] Safe production
  * [ ] Documentation debt / docs-later
  * [ ] Review-light
  * [ ] Review-heavy
  * [ ] Template-to-project adaptation
  * [ ] Specialist analysis room

* First feature batch
  * [ ] F01 sudah didefinisikan
  * [ ] F01 feature file siap dibuat
  * [ ] CURRENT_STATUS.md siap disesuaikan
  * [ ] FEATURE_HISTORY.md siap disesuaikan

* Safety check
  * [ ] Tidak ada credential/API key/password/.env yang masuk repo
  * [ ] Tidak ada kode dibuat tanpa batch gate
  * [ ] Tidak ada dependency diinstall tanpa konfirmasi user
  * [ ] Tidak ada delete/rename tanpa instruksi eksplisit

* Build-First Documentation Checkpoints
  * [ ] Frontend/backend/database docs HANYA diisi setelah benar-benar dibangun.
  * [ ] Setiap batch pembangunan (F01+) didokumentasikan di `docs/history/features/FXX.md`.
  * [ ] `FEATURE_HISTORY.md` terupdate dengan daftar batch pembangunan terbaru.
  * [ ] `CURRENT_STATUS.md` mencerminkan fase build terakhir dan target build berikutnya.
