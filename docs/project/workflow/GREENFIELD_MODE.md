# Greenfield Mode — WK

## Fungsi Dokumen
Dokumen ini digunakan saat WK diterapkan untuk membuat project yang benar-benar baru dari nol. Inti dari mode ini adalah **Build-First Documentation**.

## Build-First Documentation
WK-Web-Greenfield adalah template untuk membangun project web dari nol.
Di Greenfield, dokumentasi area mencatat apa yang baru dibangun. Frontend/backend/database docs tidak diisi sebagai audit aplikasi lama, tetapi sebagai catatan hasil pembangunan dari batch yang sedang berjalan.

**Pola:**
`buat` → `catat` → `update status`

## Alur Dokumentasi
F00 — Greenfield Project Zero Point
↓
F01 — Project Foundation
↓
docs/development mulai diisi
↓
F02 — Frontend dibuat
↓
docs/frontend diisi
↓
F03 — Backend dibuat
↓
docs/backend diisi
↓
F04 — Database dibuat
↓
docs/database diisi
↓
F05+ — Fitur aplikasi dibuat
↓
FEATURE_HISTORY.md dan CURRENT_STATUS.md terus diupdate

## Prinsip Build-First
- Greenfield dimulai dari keadaan kosong.
- Frontend/backend/database dicatat setelah dibuat.
- Area docs mencatat hasil pembangunan, bukan hasil audit aplikasi lama.
- Setiap batch pembangunan harus punya catatan di `docs/history/features/FXX`.
- `FEATURE_HISTORY.md` menjadi index batch/fitur.
- `CURRENT_STATUS.md` menjadi dashboard progress terakhir.
- `docs/development` mencatat cara install/run/script/env sejak project foundation mulai dibuat.
- `docs/frontend` mencatat struktur UI, halaman, routing, komponen, styling, dan relasi batch setelah frontend dibuat.
- `docs/backend` mencatat API, route, controller, service, middleware, auth, integration setelah backend dibuat.
- `docs/database` mencatat database tool, schema, model/table, migration, seed, relation setelah database dibuat.

## Simulasi Ringkas Greenfield

**Contoh F01:**
F01 — Project Foundation
- membuat struktur project
- setup framework
- setup README
- setup .env.example
- setup docs/history

*Dicatat ke:*
- `docs/history/features/F01_PROJECT_FOUNDATION.md`
- `FEATURE_HISTORY.md`
- `CURRENT_STATUS.md`
- `docs/development/DEVELOPMENT_GUIDE.md`

**Contoh F02:**
F02 — Frontend Foundation
- membuat layout
- membuat routing
- membuat homepage awal
- membuat component structure

*Dicatat ke:*
- `docs/history/features/F02_FRONTEND_FOUNDATION.md`
- `docs/frontend/FRONTEND_OVERVIEW.md`
- `FEATURE_HISTORY.md`
- `CURRENT_STATUS.md`

## Aturan Keselamatan
Meskipun project dibangun dari awal:
- Jangan memasukkan logika Existing Adoption sebagai alur utama.
- Jangan menyebut read-only scan sebagai proses utama Greenfield.
- Jangan membuat Greenfield seolah-olah sedang mengaudit project lama.
- Tetap patuhi aturan Batch Gate System (validasi rencana di Roomchat sebelum eksekusi).
- Jangan menyimpan rahasia/credentials ke repository.
- Selalu pisahkan implementasi menjadi batch-batch kecil (Small/Medium Batch) untuk mempermudah review.
