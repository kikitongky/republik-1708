# Daftar Spesifikasi Kanonik (`05_Spesifikasi/`)

Folder ini menampung dokumen spesifikasi formal (*stack-agnostic*) yang menjembatani **rancangan konsep** menuju **implementasi**. Seluruh dokumen di bawah saat ini berstatus `MISSING`.

| Prioritas | Calon File | Isi Wajib |
| :--- | :--- | :--- |
| **P0** | `Spec_Kanonik_Kausalitas.md` | Kamus variabel *Ground Truth* (`id`, tipe, rentang nilai, nilai awal Tahun 1), stok/aliran, persamaan *tick* harian, dan ambang krisis / *early termination*. |
| **P0** | `Spec_Data_Schema.md` | Skema formal (netral bahasa, mis. YAML/JSON Schema) untuk `Event`, `Artifact` (`public` vs `hidden`), `Actor`, `Organization`, `Institution`, `PolicyPipeline`, `Household` (*Warga Tetap*), dan `SaveGame`. |
| **P0** | `Spec_Vertical_Slice.md` | Batasan **Prototipe 0.1** (90–180 hari, 1 rantai domino utama, aktor minimal, 15–20 templat) mengacu kriteria uji A–K di `Experience_Design.md` §13. |
| **P1** | `Spec_Android_UX.md` | Alur & *wireframe* teks layar potret Android (6–6.7 inci): Meja Kerja, Sekretariat, Ruang Rapat, Arsip + *Compare Tray* (`ADR-007`), Media, mode teks polos, dan aksesibilitas. |
| **P1** | `Spec_Epistemic_Template.md` | Spesifikasi templat artefak berbasis *slot* (`U-10`), aturan suara sumber (*source voice*), dan mekanisme anti-repetisi 10 tahun (`Q-4`). |
| **P1** | `Spec_Simulation_Loop.md` | Urutan pasti fase *tick* harian agar deterministik & bebas *order-dependent bug*, termasuk *Event Director* dan *cooldown window*. |
| **P2** | `Spec_Content_Catalog_Y1.md` | Katalog konten konkret Tahun 1 (profil wilayah, partai/kursi DPR awal, *Warga Tetap*, lembaga survei beserta biasnya, opsi pidato modular, aktivitas privat satir). |
| **P2** | `Spec_Test_Invariants.md` | Kontrak uji otomatis *headless*: determinisme *seed*, *soak test* 90/360/3600 hari tanpa input, uji anti-bocor field `hidden`, dan verifikasi `U-1` (≥2 sinyal sebelum krisis). |
