# Technical Architecture Review: Republik 1708 (Android-First)

**Status:** Usulan Arsitektur v1.0 (Menunggu Keputusan di [Decision_Log.md](./Decision_Log.md))  
**Menjawab:** `Experience_Design.md` Bagian 15 (*Arahan Technical Architecture Review*)  
**Target Platform:** **Android** (dengan mesin inti murni lintas-platform yang dapat diuji *headless*)

---

## 1. Ringkasan Eksekutif

Secara konseptual, **Republik 1708** sangat solid dan berbeda dari game strategi biasa. Namun dari sudut pandang *Technical Architect*, **rancangan saat ini belum siap diserahkan langsung ke *coding agent*** karena masih berupa prosa konseptual tanpa:
1. Skema data formal (`JSON Schema` / *interfaces*) yang memisahkan field `public` vs `hidden`.
2. Kamus variabel numerik, formula *tick* harian, dan ambang *tipping point*.
3. Penyelesaian konflik antar dokumen (jumlah hari/tahun, *Zero-HUD* vs *"indikator suhu sosial"*, AU vs slot agenda, determinisme vs *"non-deterministik"*).
4. Desain interaksi layar **potret ponsel Android** untuk membaca dan membandingkan banyak dokumen.

Kabar baiknya: **tidak ada prinsip inti pengalaman yang tidak layak diimplementasikan di Android.** Semua bisa dibangun dengan sangat ringan dan stabil tanpa 3D, selama kita memilih arsitektur berlapis yang tepat sejak awal.

---

## 2. Evaluasi Kelayakan per Pilar Desain

| Pilar | Kelayakan Teknis | Risiko Utama | Mitigasi Arsitektural |
| :--- | :--- | :--- | :--- |
| **Epistemic Fog** (*Truth vs Testimony*) | Tinggi | Field tersembunyi (`accuracy`, `manipulation_intent`, `bias`) bocor ke UI | Pisahkan tipe data menjadi `ArtifactPublic` dan `ArtifactInternal` pada batas API mesin; UI secara fisik hanya menerima `ArtifactPublic`. |
| **Zero-HUD & 2D Diegetic UI** | Tinggi | Teks padat di layar kecil membuat pemain lelah & bingung | Gunakan desain *mobile-first* dengan pola 3 lapis dokumen (`U-5`), mode teks polos, dan kontrol ukuran font. |
| **Dual-Mode Time** (*Arus Kalender* ↔ *Hari Aktif*) | Tinggi | *Battery drain* / *race condition* jika *timer* jalan saat aplikasi di-*background* | Gunakan *discrete event simulation* berbasis detak integer `days_since_start`; pause & autosave otomatis saat Android lifecycle `onPause`. |
| **Jaringan Kausal *Kelindan*** | Sedang–Tinggi | Ledakan kompleksitas atau efek domino tak terkendali (`NaN`, *oscillation*) | Mulai dari graf *stock-and-flow* sederhana yang tervalidasi (clamp rentang nilai + uji *soak* ~3.900 hari). |
| **Aktor & Organisasi Otonom** | Sedang | AI aktor terlalu rumit / mahal untuk dipelihara kontributor *open-source* | Gunakan *Utility Scoring* deterministik (bukan *Behavior Tree* raksasa atau LLM *runtime*). Mudah dibaca, dituning, dan didebug di data YAML/JSON. |
| **Konten 10 Tahun Tanpa Repetisi** | **Risiko Tertinggi** | 100–140 Hari Aktif butuh ratusan varian dokumen & konsekuensi | Jangan mengandalkan *hand-written* murni atau LLM *runtime*. Gunakan **Templat Berbasis Slot** (*parameterized templates*) + *Event Director* dengan *cooldown* & *memory tags*. |
| **Teks Artefak Bebas Halusinasi (`U-10`)** | Tinggi (jika templat) / Rendah (jika LLM *runtime*) | Jika memakai LLM *runtime* di ponsel: biaya API, butuh internet, lambat, rawan mengarang fakta | Gunakan **templat deterministik** untuk seluruh *runtime* game. LLM hanya dipakai *offline* oleh kontributor saat menulis draf templat di PR. |

---

## 3. Catatan Arsitektur *Tech Stack* Android (**Ditunda / Belum Diputuskan**)

> **Status (`ADR-001: DEFERRED`):** Sesuai arahan proyek, **belum ada penentuan *tech stack*** pada tahap ini. Fokus saat ini adalah mematangkan rancangan konsep dan spesifikasi kanonik yang *stack-agnostic*. Tabel di bawah disimpan sebagai referensi perbandingan saat proyek siap masuk ke tahap implementasi.

| Opsi Stack | Kelebihan untuk Republik 1708 | Kekurangan |
| :--- | :--- | :--- |
| **Opsi A: TypeScript (Core Engine) + Web UI + Capacitor → Android** | • Tipografi dokumen, tabel audit, koran, & aksesibilitas font kuat.<br>• Mudah diuji *headless* & ramah kontributor *open-source*.<br>• Bisa dipratinjau di browser saat pengembangan. | • Bukan *native UI*; butuh disiplin desain agar terasa taktil/administratif.<br>• Perlu optimasi daftar panjang untuk Arsip besar. |
| **Opsi B: Godot 4 (GDScript / C#)** | • Ekspor Android stabil & 100% *open-source* (MIT).<br>• Nyaman untuk animasi kertas/stempel/audio kaya. | • Tata letak dokumen panjang, *search archive*, & *font scaling* lebih rumit. |
| **Opsi C: Flutter (Dart)** | • Performa Android sangat halus & *text rendering* sangat baik.<br>• *Core engine* murni Dart mudah diuji *headless*. | • Ekosistem kontributor non-mobile & validasi skema data relatif lebih sempit. |

**Prinsip Arsitektur yang Tidak Bergantung Stack (*Stack-Agnostic*):** Apa pun *stack* yang dipilih nanti, **pisahkan inti simulasi murni** (*headless*, tanpa dependensi UI, deterministik berbasis *seed*) dari **data deklaratif (`JSON/YAML`)** dan **lapisan antarmuka Android**.

---

## 4. Arsitektur Modul yang Disarankan (Pemisahan Tegas)

```text
republik-1708/
├── Doc/                    # Spesifikasi desain, arsitektur, & keputusan
├── data/                   # Konten deklaratif CC BY-SA 4.0 (JSON/YAML + schema)
│   ├── schemas/            # JSON Schema / Zod validator
│   ├── institutions/
│   ├── actors/
│   ├── organizations/
│   ├── households/         # Warga Tetap (U-9)
│   ├── policies/
│   ├── templates/          # Templat artefak berbasis slot (U-10)
│   └── scenarios/
├── packages/
│   ├── engine/             # Pure deterministic simulation core (GPL-3.0)
│   │   ├── clock/          # Dual-mode time, AU internal, pipeline queue
│   │   ├── rng/            # Seeded PRNG (mulberry32 / splitmix)
│   │   ├── kelindan/       # Ground Truth stocks, flows, causal delays
│   │   ├── actors/         # Utility scoring aktor & organisasi otonom
│   │   ├── policy/         # Execution network (regulasi/anggaran/eksekusi/pengawasan)
│   │   ├── epistemic/      # Observer -> Filter -> Witness -> ArtifactPublic
│   │   ├── director/       # Event Director budget & cooldown window
│   │   └── save/           # Snapshot + Event Log serialization & migration
│   └── cli-sim/            # Runner headless untuk soak test 90/360/3900 hari & inspector
└── apps/
    └── android-ui/         # Antarmuka Zero-HUD mobile-first (Capacitor + Web)
        ├── desk/           # Meja Kerja & Sekretariat
        ├── meeting/        # Ruang Rapat (dialog terstruktur, U-4)
        ├── archive/        # Arsip Negara, pencarian, pin perkara
        ├── media/          # Koran, media sosial, survei, pelacak janji
        └── speech/         # Perakitan pidato modular
```

**Aturan Ketergantungan (Dependency Rule):**
- `packages/engine` **TIDAK BOLEH** mengimpor kode UI, browser API, `Date.now()`, atau `Math.random()`.
- `apps/android-ui` **TIDAK BOLEH** mengimpor *Ground Truth* atau `ArtifactInternal`. Semua komunikasi melalui fungsi *read-only* seperti `getPresidentialView(state)` dan *command* `dispatchAction(state, command)`.
- Aturan ini secara teknis mengunci kontrak `Experience_Design.md` §3.2 dan §11.

---

## 5. Penyelarasan Masalah Arsitektural Kritis

### 5.1. Determinisme vs. "Non-Deterministik"
- **Masalah:** `Design_Kelindan.md` dan `Design_System_Presiden` menulis sistem *"tidak deterministik"*, sedangkan `Experience_Design.md` §15 mewajibkan **determinisme** (`keadaan awal + keputusan + seed = hasil sama`).
- **Solusi Teknis:** Gunakan **Seeded PRNG** (*pseudorandom* dengan `seed` tersimpan di `SaveGame`). Bagi **pemain**, dunia terasa probabilistik/tidak pasti (*conditional stochasticity*). Bagi **penguji & agent**, menjalankan ulang `seed` yang sama akan selalu menghasilkan hasil identik—krusial untuk debugging, replay, dan uji otomatis.

### 5.2. Menyatukan Model Lapisan Epistemik
Saat ini ada 3 versi berbeda (3 lapis di `Experience_Design.md`, 5 lapis di `Design_System_Birokrasi.md`, 5 lapis berbeda di `Design_Kelindan.md`). Gunakan **satu pipa kanonik**:

| Tahap Mesin (`engine/epistemic`) | Pemetaan ke `Experience_Design.md` | Pemetaan ke `Birokrasi` |
| :--- | :--- | :--- |
| 1. `GroundTruthState` | Ground Truth | Layer A — Ground Truth |
| 2. `Observation` (cakupan sumber) | Informasi Beredar | Layer B — Observation |
| 3. `FilteredClaim` (bias, lag, niat) | Informasi Beredar | Layer C — Interpretation & Filtering |
| 4. `ArtifactInternal` + `ArtifactPublic` | Informasi Beredar | Layer D — Witness & Reporting |
| 5. `PresidentialInbox / Archive` | Pengetahuan Presiden | Layer E — Presidential Knowledge |

Catatan: Perbedaan *Informasi Lapangan / Institusional / Politik* dari `Design_Kelindan.md` sebaiknya menjadi **atribut `channel_type`** pada `Observation`, bukan lapisan terpisah.

### 5.3. Model Data Artefak (Anti-Bocor & *Immutable*)
Sesuai `Experience_Design.md` §3.2 dan §11.11:
- **Artefak bersifat *append-only* (*immutable*)** setelah masuk ke `PresidentialArchive`. Jika ada koreksi/klarifikasi, mesin membuat artefak baru dengan `references: [artifact_id_lama]`.
- Pisahkan menjadi dua objek:
  - `ArtifactPublic`: `id`, `sourceActorId`, `sourceInstitutionId`, `docDate`, `receivedDay`, `recipient`, `classification`, `claimedEventDay`, `basisText`, `confidenceTone`, `references[]`, `layerHeader`, `layerSummary` (≤60 kata), `layerFullText` (≤300 kata), `attachments[]`.
  - `ArtifactInternal` *(tidak pernah dikirim ke UI)*: `artifactId`, `trueEventId`, `trueEventDay`, `trueObservationDay`, `sourceInterestVector`, `accuracyScore`, `completenessScore`, `manipulationIntent`, `uncertaintyScore`, `causalLinks[]`.

### 5.4. Strategi Penyimpanan & Save Game di Android
- **Format:** `SaveGame = { schemaVersion, seed, initialSnapshot, commandLog[], latestStateSnapshot }`.
- **Alasan:**
  1. Menyimpan `commandLog` membuat kita bisa **memutar ulang (*replay*) bug** yang dilaporkan pemain.
  2. Menyimpan `latestStateSnapshot` membuat *load game* di ponsel instan (tanpa *replay* ~3.900 hari dari nol).
  3. **Autosave** wajib dipicu setiap selesai tindakan di Hari Aktif, setiap 10 hari di Arus Kalender, dan saat Android `lifecycle: pause`.
- **Penyimpanan lokal:** SQLite (lewat `@capacitor-community/sqlite`) atau IndexedDB/Filesystem terstruktur untuk menyimpan `Archive` yang tumbuh besar tanpa memuat semua teks panjang sekaligus ke RAM.

### 5.5. Risiko Performa & Skalabilitas 10 Tahun
Selama ~3.900 hari, proyeksi jumlah entitas agar tetap ringan di ponsel kelas menengah:
- **Aktor penting (agen individu):** 25–45 aktor (bukan ratusan).
- **Organisasi/Institusi:** 15–25 entitas.
- **Warga Tetap (`U-9`):** 8–12 rumah tangga.
- **Artefak dalam Arsip:** ~800–2.000 dokumen selama 10 tahun (~2–5 MB teks JSON terkompresi — sangat ringan untuk Android).
- **Anggaran performa per *tick* harian:** `< 2 ms` di ponsel kelas menengah agar mode `2x` Arus Kalender mulus tanpa *jank*.

### 5.6. Ergonomi Android untuk Pengalaman Membaca & Triangulasi
Tantangan terbesar adaptasi Android adalah `Experience_Design.md` §3.4: *"Pemain dapat menyandingkan dua atau tiga dokumen"*. Di layar potret 6 inci, tampilan *side-by-side* 3 kolom tidak terbaca.

**Solusi UX Android yang disarankan (untuk dirinci di `Spec_Android_UX.md`):**
- **Mode Banding (*Compare Tray*):** Pemain mengetuk tombol "Sematkan ke Baki Banding" (maks. 3 dokumen), lalu membuka layar banding berupa:
  - *Split atas-bawah* (2 dokumen ringkasan), atau
  - *Tab geser cepat* (*swipe* kiri-kanan) dengan penanda halaman & catatan pribadi tersemat di *bottom sheet*.
- **Navigasi Bawah (*Bottom Bar*, 5 tab):** `Meja` · `Sekretariat` · `Rapat` · `Arsip` · `Publik` (mudah dijangkau ibu jari).
- **Indikator Waktu:** Bilah atas ringkas menampilkan tanggal kalender & **4 slot agenda** per blok aktif (`U-2`), tanpa bar stres/elektabilitas.
- **Tiga Lapis Dokumen (`U-5`):** Ketuk kartu untuk melihat *Ringkasan* (≤60 kata); ketuk tombol *"Buka Isi Penuh (1 Slot)"* untuk membaca teks lengkap (≤300 kata) & lampiran.

---

## 6. Strategi *Vertical Slice* (Prototipe 0.1)

Sebelum membangun 10 tahun dan 5 rantai domino sekaligus, bangun **Vertical Slice** untuk membuktikan kriteria uji A–K di `Experience_Design.md` §13:
- **Durasi:** 90 hari simulasi (dengan kemampuan *soak test* otomatis 360 hari).
- **1 Rantai Domino Utama:** Rente Impor Migas → Harga BBM/Beras → Beban Rumah Tangga.
- **Aktor:** 6–8 aktor inti (Sekretaris Kabinet, Menteri Energi/ESDM, Menteri Keuangan, Kepala Intelijen, Dirut Anak Usaha BUMN Migas, Koordinator Aktivis/ICW, 1 Oligarki).
- **Warga Tetap:** 3 rumah tangga (Petani, Pekerja Pabrik dengan anak kuliah, Keluarga Nelayan).
- **Permukaan UI:** Meja Kerja, Sekretariat sederhana, 1 pola Ruang Rapat terstruktur, Arsip + Compare Tray, 1 halaman Media/Survei.
- **Templat Artefak:** 15–20 templat berbasis slot yang menghasilkan minimal 3 sudut pandang per peristiwa.

---

## 7. Prioritas Langkah Berikutnya

1. Putuskan item di [Decision_Log.md](./Decision_Log.md) (khususnya `U-1`–`U-11`, konflik `C-1`–`C-7`, dan `ADR-001` pemilihan *stack* Android).
2. Buat 3 dokumen P0: `Spec_Kanonik_Kausalitas.md`, `Spec_Data_Schema.md`, dan `Spec_Vertical_Slice.md`.
3. Buat `Spec_Android_UX.md` (wireframe teks alur layar potret).
4. Setelah 4 poin di atas `SOLID`, proyek siap masuk tahap pembuatan *scaffolding* dan *headless engine* oleh *coding agent*.
