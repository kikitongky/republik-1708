# Log Keputusan & Pelacak Konflik: Republik 1708

**Tujuan:** Mencatat secara eksplisit konflik antar dokumen, usulan desain (`U-1`–`U-11`), pertanyaan terbuka, serta keputusan arsitektur (`ADR`). Semua *coding agent* wajib merujuk ke file ini sebagai **otoritas tertinggi** ketika menemukan perbedaan antar dokumen.

**Legenda Status:** `PROPOSED` (menunggu persetujuan) · `ACCEPTED` (baku & mengikat) · `DEFERRED` (sengaja ditunda) · `CONFLICT` (wajib diselesaikan) · `RESOLVED` (sudah disinkronkan) · `REJECTED` (ditolak)

---

## 1. Konflik Lintas Dokumen yang Ditemukan (`C-1` s.d. `C-7`)

| ID | Konflik | Lokasi Dokumen | Status | Resolusi yang Sudah Diterapkan |
| :--- | :--- | :--- | :--- | :--- |
| **C-1** | **Jumlah hari & format kalender simulasi:** `360 hari` vs `~3.650 hari` | `03_Sistem/Design_System_Waktu.md` vs `03_Sistem/Design_System_Presiden.md` | `RESOLVED` | **Diputuskan (revisi):** Gunakan **kalender Masehi riil (Gregorian 365/366 hari)** mulai **Pemilu 2024 (14 Feb 2024)** → Pelantikan **20 Okt 2024** → Pemilu **Feb 2029** → Akhir Periode 2 **20 Okt 2034**, dengan laporan ekonomi/menteri **Q1–Q4**. |
| **C-2** | **"Indikator suhu sosial" vs Zero-HUD** | `03_Sistem/Design_System_Waktu.md` vs `02_Pengalaman/Experience_Design.md` | `RESOLVED` | Frasa "indikator suhu sosial" dihapus; diganti umpan artefak (kliping, surat, audiensi). |
| **C-3** | **Visibilitas Unit Perhatian (AU)** | `03_Sistem/Design_System_Waktu.md` vs `02_Pengalaman/Experience_Design.md` (`U-2`) | `RESOLVED` | AU disembunyikan di mesin (`100 AU/blok`); UI menampilkan **4 slot agenda/blok** (`1 slot = 25 AU`). |
| **C-4** | **Waktu penalti lembur Blok Malam** | `03_Sistem/Design_System_Waktu.md` vs `02_Pengalaman/Experience_Design.md` (`U-8`) | `RESOLVED` | Memotong Pagi **hari kalender berikutnya** secara 1:1; penalti ketajaman baca tersembunyi dihapus. |
| **C-5** | **Determinisme vs "Tidak Deterministik"** | `02_Pengalaman/Experience_Design.md` (§15) vs `Design_System_Kelindan.md` & `Design_System_Presiden.md` | `RESOLVED` | Dirumuskan sebagai **probabilistik-kontekstual bagi pemain, deterministik berbasis *seed* di mesin**. |
| **C-6** | **Jumlah lapisan epistemik tidak seragam** | `Experience_Design.md` (3), `Design_System_Birokrasi.md` (5), `Design_System_Kelindan.md` (5 berbeda) | `RESOLVED` | Disatukan ke **satu pipa kanonik 5 tahap** (`GroundTruth` → `Observation` → `FilteredClaim` → `Artifact` → `PresidentialKnowledge`). |
| **C-7** | **Ekstensi nama file & tumpang tindih dokumen** | `Doc/03_Sistem/` | `RESOLVED` | `Design_System_Presiden` direname menjadi `.md`, `Design_Kelindan.md` → `Design_System_Kelindan.md`, `Doc/` ditata berpohon, dan `Design_System.md` ditandai sebagai ringkasan eksekutif. |

---

## 2. Usulan Desain dari `Experience_Design.md` (`U-1` s.d. `U-11`)

| Kode | Ringkasan Usulan | Status | Catatan |
| :--- | :--- | :--- | :--- |
| **U-1** | Minimal 2 sinyal sebelum krisis bertahap | `ACCEPTED` | Menjadi syarat uji otomatis *invariant*. |
| **U-2** | AU disembunyikan, tampil sebagai 4 slot agenda/blok | `ACCEPTED` | Tersinkron di `Design_System_Waktu.md`. |
| **U-3** | Satu lingkungan kerja 2D tanpa penjelajahan ruang | `ACCEPTED` | Ringan dan sesuai untuk Android. |
| **U-4** | Dialog terstruktur tanpa input teks bebas | `ACCEPTED` | Menjaga konsistensi mesin & bebas ketergantungan LLM *runtime*. |
| **U-5** | Dokumen 3 lapis (Kepala, Ringkasan ≤60 kata, Isi ≤300 kata) | `ACCEPTED` | Kritis untuk ergonomi baca di layar potret ponsel. |
| **U-6** | Disposisi singkat di Arus Kalender | `ACCEPTED` | Tersinkron di `Design_System_Waktu.md`. |
| **U-7** | Pengingat Sekretariat sebelum berkas masuk fase merah | `ACCEPTED` | Tersinkron di `Design_System_Waktu.md`. |
| **U-8** | Lembur memengaruhi hari kalender berikutnya | `ACCEPTED` | Tersinkron di `README.md`, `Design_System.md`, `Design_System_Presiden.md`, dan `Design_System_Waktu.md`. |
| **U-9** | *Warga Tetap* (8–12 rumah tangga persisten) | `ACCEPTED` | Menjaga dampak emosional tetap hidup dengan konten efisien. |
| **U-10** | Teks artefak tidak boleh mengarang fakta di luar data mesin | `ACCEPTED` | Tersinkron di `Design_System_Birokrasi.md`. |
| **U-11** | Ambang uji prototipe (Kriteria A–K) | `ACCEPTED` | Menjadi *Definition of Done* Prototipe 0.1. |

---

## 3. Pertanyaan Terbuka (`Q-1` s.d. `Q-5` dari `Experience_Design.md` §14.2)

| Kode | Pertanyaan | Status | Jawaban / Arah Saat Ini |
| :--- | :--- | :--- | :--- |
| **Q-1** | Platform sasaran utama | `RESOLVED` | **Android** (inti mesin tetap lintas-platform untuk pengujian *headless*). |
| **Q-2** | Teks artefak: templat, LLM, atau gabungan | `PROPOSED` | Rekomendasi konsep: **templat deterministik berbasis slot saat *runtime***; LLM opsional hanya *offline* untuk membantu kontributor menulis draf. |
| **Q-3** | Besar variasi visual antarinstitusi di prototipe | `PROPOSED` | Perlu dimatangkan di `Spec_Android_UX.md` (rekomendasi: tipografi + kop/ikon + tata letak). |
| **Q-4** | Cara mencegah repetisi konten sepanjang 10 tahun | `PROPOSED` | Perlu dimatangkan di `Spec_Epistemic_Template.md` (slot + *cooldown* + *memory tags* + *Warga Tetap*). |
| **Q-5** | Target durasi sesi main 1 periode (5 tahun) | `PROPOSED` | Perlu diputuskan pemilik proyek (mis. 50–70 Hari Aktif × 5–8 menit ≈ 4–9 jam/periode). |

---

## 4. Architecture Decision Records (`ADR-001` s.d. `ADR-007`)

| ID | Keputusan Arsitektur | Status | Ringkasan |
| :--- | :--- | :--- | :--- |
| **ADR-001** | Tech Stack Android & Engine | `DEFERRED` | **Sengaja ditunda.** Fokus saat ini mematangkan rancangan konsep yang *stack-agnostic*. Referensi opsi tersimpan di [Tech_Architecture_Review.md](./Tech_Architecture_Review.md) §3. |
| **ADR-002** | Pemisahan `engine` vs `ui` vs `data` | `ACCEPTED` | Konsep *stack-agnostic*: UI dilarang mengakses *Ground Truth* atau atribut `hidden`. |
| **ADR-003** | Seeded PRNG & Determinisme | `ACCEPTED` | Keacakan wajib berbasis *seed* agar setiap skenario dapat direproduksi untuk pengujian. |
| **ADR-004** | Artefak *Immutable* & Terpisah Publik/Internal | `ACCEPTED` | Dokumen yang diterima tidak boleh berubah isinya; koreksi hadir sebagai dokumen baru yang merujuk ID dokumen lama. |
| **ADR-005** | Format SaveGame Hibrida | `PROPOSED` | Simpan `schemaVersion + seed + initialSnapshot + commandLog[] + latestStateSnapshot` secara *offline*. |
| **ADR-006** | Model AI Aktor Otonom | `PROPOSED` | Gunakan *Utility Scoring* berbasis atribut numerik deklaratif (`YAML/JSON`), bukan *behavior tree* raksasa atau LLM *runtime*. |
| **ADR-007** | Strategi Triangulasi Mobile | `ACCEPTED` | Pada layar potret Android, gunakan *Compare Tray* (maks. 3 dokumen: *split* atas-bawah atau *swipe tabs*). |
| **ADR-008** | Kalender Riil Mulai Pemilu 2024 & Siklus Q1–Q4 | `ACCEPTED` | Gunakan tanggal Gregorian riil (`YYYY-MM-DD`) mulai **14 Feb 2024** → Pelantikan **20 Okt 2024** → Pemilu **Feb 2029** → **20 Okt 2034** (**~3.900 hari / 3.901 hari**); laporan ekonomi/menteri mengikuti **Q1–Q4**. |
| **ADR-009** | Konvensi Penamaan Lembaga vs Tokoh | `ACCEPTED` | **Lembaga/institusi memakai nama asli** (KPK, Komnas HAM, BPS, BI, DPR, TNI, Polri, BIN, dll.); **orang hidup memakai nama fiktif** (sejalan dengan `Design_System_Karakter.md`). |
| **ADR-010** | Variasi Peristiwa Global Berbasis *Seed* | `ACCEPTED` | Peristiwa global (perang, harga minyak, guncangan rantai pasok) mengikuti **kecenderungan nyata**, tetapi waktu, intensitas, dan durasinya bervariasi menurut `seed` permainan (`ADR-003`). |
| **ADR-011** | Rujukan Pondasi Riset Simulasi Sosial | `ACCEPTED` | Pengembangan dokumen di `03_Sistem/` dan `05_Spesifikasi/` wajib mempertimbangkan rujukan metodologi di `01_Fondasi/Research_Foundation_Social_Simulation.md`. |
| **ADR-012** | Aturan Titik Cabang Global (**14 Feb 2024**) | `ACCEPTED` | Berlaku di seluruh sistem (bukan hanya `Design_System_Daerah.md`): **peristiwa sebelum 14 Feb 2024 terkunci**, ketetapan yang sudah disahkan sebelum titik cabang **terjadwal**, dan peristiwa nyata sesudah 14 Feb 2024 **hanya kemungkinan bersyarat / kalibrasi** (dilarang bocor sebagai fakta awal yang bisa dibaca pemain). |
