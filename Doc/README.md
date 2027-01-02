# Indeks & Pelacak Kematangan Dokumentasi: Republik 1708

**Tujuan:** Satu pintu navigasi dan pelacak status agar tim (maupun AI *coding agent*) tahu dokumen mana yang menjadi **Sumber Kebenaran Utama (*Single Source of Truth*)**, mana yang sudah solid, dan rancangan/spesifikasi mana yang masih harus dibuat sebelum mulai menulis kode.

**Target Platform & Pasar:** **Android**, **Pasar Indonesia** (berbasis realitas sosial, ekonomi, politik, kebudayaan, ekologi, hukum, media, geopolitik, & SDM RI)  
**Kalender Permainan:** **Kalender Masehi Riil (Gregorian)** mulai **Pemilu 2024 (14 Feb 2024)** → Pelantikan **20 Okt 2024** → Pemilu **Feb 2029** → Akhir Periode 2 **20 Okt 2034**, dengan laporan ekonomi/menteri **Q1–Q4**.  
**Tahap Proyek:** Pra-Implementasi — **Mematangkan Rancangan Konsep** (*stack* sengaja belum diputuskan; `ADR-001: DEFERRED`).

---

## 1. Struktur Pohon Dokumentasi

```text
Doc/
├── README.md                                  # Indeks & pelacak kematangan (file ini)
├── 01_Fondasi/
│   ├── Premis_Utama.md                        # Premis cerita, profil protagonis, & taruhan politik 2024–2034
│   ├── Filosofi_Design.md                     # Kompas etis, epistemologis, & sosiologis
│   ├── Identitas_Konstitusi_Bangsa.md         # Pancasila, UUD 1945, hierarki hukum, karakter bangsa, manuver
│   ├── World_Design.md                        # Lore bible, 4 era sejarah (79 th merdeka), & zona konflik
│   ├── Data_Awal_2024.md                      # Angka awal bersumber (beras, kurs, APBN, kursi DPR 2024)
│   ├── prinsip_mesin_simulasi.md              # Prinsip dasar mesin simulasi
│   └── Research_Foundation_Social_Simulation.md  # Pondasi riset simulasi sosial & agen otonom
├── 02_Pengalaman/
│   └── Experience_Design.md                   # Pengalaman pemain, Zero-HUD, & kontrak UI-Mesin
├── 03_Sistem/
│   ├── Design_System.md                       # Ringkasan eksekutif (Executive Summary)
│   ├── Design_System_Presiden.md              # Mekanika kepresidenan, pidato, Credibility Debt
│   ├── Design_System_Lingkar_Istana.md        # Paspampres, Kemensetneg, Seskab, KSP, Jubir, Protokol, Dokter
│   ├── Design_System_Pidato_Komunikasi.md     # Panggung pidato, nuansa diksi, framing pers, efek berantai
│   ├── Design_System_Waktu.md                 # Kalender riil 2024–2034, Q1–Q4, slot agenda, lag
│   ├── Design_System_Birokrasi.md             # Aktor, organisasi, pipa kebijakan, & epistemik
│   ├── Design_System_Pengetahuan_Berbasis_Pemantauan.md # Attribute masking ala FM, bahasa rentang, L0–L4
│   ├── Design_System_Papan_Pantau.md          # Kartu papan pantau, keadaan kartu, & sumber informasi
│   ├── Design_System_Resolusi.md              # Resolusi simulasi & tingkat rincian data
│   ├── Design_System_Daerah.md                # Dinamika daerah, pemda, otonomi, & penguasa kecil
│   ├── Design_System_Imigrasi.md              # Brain drain, PMI, remitansi, WNA bekerja/usaha ilegal (Bali)
│   ├── Design_System_Karakter.md              # Hub & indeks desain karakter
│   ├── Karakter/                              # Profil spesifik karakter per bidang (01–07)
│   ├── Design_System_Kelindan.md              # Jaringan kausalitas, 5 rantai domino, feedback loops
│   ├── Design_System_Sosial.md                # Stratifikasi kelas RI, bansos, BPJS, Warga Tetap
│   ├── Design_System_Ekonomi.md               # APBN, Q1–Q4, migas, pangan, cukai, tambang
│   ├── Design_System_Politik.md               # Multipartai, DPR, Pilkada, Pemilu 2024/2029
│   ├── Design_System_Kebudayaan.md            # ABS, patronase, adat, agama, seni, satire
│   ├── Design_System_Ekologi_Agraria.md       # Tambang, sawit, AMDAL, karhutla, banjir, tanah ulayat
│   ├── Design_System_Hukum_Keamanan.md        # Polri, TNI, BIN, BSSN, Bakamla, PPATK, lawfare, Kelindan
│   ├── Design_System_HAM_Trauma_Kolektif.md   # Sejarah HAM (65, 98, Talangsari, Wamena, Sampit), trauma kolektif
│   ├── Design_System_Media_Informasi.md       # Pers, konglomerasi media, buzzer, survei, bocoran
│   ├── Design_System_Geopolitik_Diplomasi.md  # G20, ASEAN, COP, PBB, kunjungan & tamu negara
│   └── Design_System_Pendidikan_Kesehatan.md  # UKT/SPP, guru honorer, 3T, BPJS, stunting, obat
├── 04_Arsitektur_Dan_Keputusan/
│   ├── Decision_Log.md                        # Resolusi konflik (C-1..C-7), U-1..U-11, & ADR
│   └── Tech_Architecture_Review.md            # Tinjauan arsitektur konsep (stack-agnostic)
└── 05_Spesifikasi/
    └── README.md                              # Daftar spesifikasi teknis P0–P2 yang masih MISSING
```

---

## 2. Status Dokumen Saat Ini

| Dokumen | Status | Catatan Terkini |
| :--- | :--- | :--- |
| [README.md](../README.md) | `PARTIAL` | Tersinkron (`U-8`, Android, premis utama, peta dokumentasi). |
| [01_Fondasi/Premis_Utama.md](./01_Fondasi/Premis_Utama.md) | `SOLID` | **Kanonik** — profil protagonis (fiktif, `ADR-009`), bayangan 1998, & taruhan politik 2024–2034. |
| [01_Fondasi/Data_Awal_2024.md](./01_Fondasi/Data_Awal_2024.md) | `DRAFT` | Draft 0.2 — dua tanggal (`periode_data` & `tersedia_sejak`), memisahkan data awal ≤14 Feb 2024 dari `HANYA KALIBRASI` (`ADR-012`). |
| [01_Fondasi/Filosofi_Design.md](./01_Fondasi/Filosofi_Design.md) | `SOLID` | Jangkar etis & filosofis utama. |
| [01_Fondasi/Identitas_Konstitusi_Bangsa.md](./01_Fondasi/Identitas_Konstitusi_Bangsa.md) | `DRAFT` | Draft 0.1 — Pancasila, UUD 1945, hierarki hukum, Bhinneka Tunggal Ika, norma hidup, & matriks manuver Presiden. |
| [01_Fondasi/Research_Foundation_Social_Simulation.md](./01_Fondasi/Research_Foundation_Social_Simulation.md) | `REFERENCE` | Pondasi riset simulasi sosial & agen otonom (`ADR-011`) — acuan wajib pengembangan `03_Sistem/`. |
| [01_Fondasi/World_Design.md](./01_Fondasi/World_Design.md) | `PARTIAL` | Tersinkron (79 th merdeka, kalender 2024–2034, `ADR-009`/`ADR-010`). Rujukan data awal di [Data_Awal_2024.md](./01_Fondasi/Data_Awal_2024.md). |
| [02_Pengalaman/Experience_Design.md](./02_Pengalaman/Experience_Design.md) | `SOLID` | Draft 0.4 tersinkron penuh (kalender 2024–2034, Q1–Q4, pers & 5 medsos, karakter, KTT/tamu negara). |
| [03_Sistem/Design_System.md](./03_Sistem/Design_System.md) | `SUMMARY` | Ringkasan eksekutif ringkas & hub navigasi (`C-7`). |
| [03_Sistem/Design_System_Presiden.md](./03_Sistem/Design_System_Presiden.md) | `SOLID` | Kalender riil **2024–2034**, 79 th merdeka, `U-8`, pers & 5 medsos, dan *seeded determinism* (`C-5`). |
| [03_Sistem/Design_System_Lingkar_Istana.md](./03_Sistem/Design_System_Lingkar_Istana.md) | `DRAFT` | Draft 0.1 — Paspampres, Kemensetneg, Seskab, KSP, Jubir, Biro Protokol/Pers, Stafsus, Tim Dokter, *bubble effect*, & *insider leak*. |
| [03_Sistem/Design_System_Pidato_Komunikasi.md](./03_Sistem/Design_System_Pidato_Komunikasi.md) | `DRAFT` | Draft 0.1 — 7 komponen pidato modular, 7 panggung (*venue*), nuansa diksi, 7 gelombang pembacaan, & respon pasca-pidato. |
| [03_Sistem/Design_System_Waktu.md](./03_Sistem/Design_System_Waktu.md) | `SOLID` | Kalender Masehi riil **14 Feb 2024 – 20 Okt 2034** (**~3.900 / 3.901 hari**), `days_since_start`, `Q1–Q4`, `U-2`/`U-6`/`U-7`/`U-8`. |
| [03_Sistem/Design_System_Birokrasi.md](./03_Sistem/Design_System_Birokrasi.md) | `PARTIAL` | Atribut laporan dipisah `public` vs `hidden` (`U-10`); butuh skema numerik di `05_Spesifikasi/`. |
| [03_Sistem/Design_System_Pengetahuan_Berbasis_Pemantauan.md](./03_Sistem/Design_System_Pengetahuan_Berbasis_Pemantauan.md) | `DRAFT` | Draft 0.1 — *attribute masking* ala *FM* (L0–L4), kamus bahasa rentang, **Papan Data Daerah**, 7 kanal pemantauan, & peluruhan data usang (*mandeg*). |
| [03_Sistem/Design_System_Daerah.md](./03_Sistem/Design_System_Daerah.md) | `DRAFT` | Dinamika daerah, pemda, otonomi daerah, & *penguasa kecil*. |
| [03_Sistem/Design_System_Imigrasi.md](./03_Sistem/Design_System_Imigrasi.md) | `DRAFT` | Draft 0.1 — *brain drain*/PMI saat negara kalut, WNA bekerja/usaha ilegal (Bali), Ditjen Imigrasi/BP2MI, & integrasi *Kelindan*. |
| [03_Sistem/Design_System_Karakter.md](./03_Sistem/Design_System_Karakter.md) | `SOLID` | Draft 0.2 — hub & indeks yang dipecah ke 7 folder bidang di `03_Sistem/Karakter/`. |
| [03_Sistem/Design_System_Kelindan.md](./03_Sistem/Design_System_Kelindan.md) | `PARTIAL` | Tersinkron `C-5` & pipa kanonik `C-6`; butuh kamus variabel numerik & ambang di `05_Spesifikasi/`. |
| [03_Sistem/Design_System_Sosial.md](./03_Sistem/Design_System_Sosial.md) | `DRAFT` | Draft 0.1 berbasis realitas RI (kelas, bansos, *social learning*, *Warga Tetap*). |
| [03_Sistem/Design_System_Ekonomi.md](./03_Sistem/Design_System_Ekonomi.md) | `DRAFT` | Draft 0.1 berbasis APBN RI & **Q1–Q4** (migas, pangan, cukai, tambang). |
| [03_Sistem/Design_System_Politik.md](./03_Sistem/Design_System_Politik.md) | `DRAFT` | Draft 0.1 berbasis multipartai RI & siklus 2024/2029/2034. |
| [03_Sistem/Design_System_Kebudayaan.md](./03_Sistem/Design_System_Kebudayaan.md) | `DRAFT` | Draft 0.1 (ABS, patronase, adat, agama, seni, satire). |
| [03_Sistem/Design_System_Ekologi_Agraria.md](./03_Sistem/Design_System_Ekologi_Agraria.md) | `DRAFT` | Draft 0.1 (tambang, sawit, AMDAL, karhutla/banjir musiman, konflik agraria). |
| [03_Sistem/Design_System_Hukum_Keamanan.md](./03_Sistem/Design_System_Hukum_Keamanan.md) | `SOLID` | Draft 0.2 — arsitektur Polri/TNI/BIN/BSSN/Bakamla/PPATK/KPK/Komnas HAM, mekanik alat negara Presiden, & integrasi penuh *Kelindan*. |
| [03_Sistem/Design_System_HAM_Trauma_Kolektif.md](./03_Sistem/Design_System_HAM_Trauma_Kolektif.md) | `DRAFT` | Draft 0.1 — pengakuan Jan 2023 (12 kasus HAM berat) & **Inpres 2/2023**, belahan generasi, mekanik *"hantu masa lalu"*, & *Kelindan*. |
| [03_Sistem/Design_System_Media_Informasi.md](./03_Sistem/Design_System_Media_Informasi.md) | `SOLID` | Draft 0.2 — dinamika pers (dibeli/iklan/ditekan/dibredel), **5 medsos (Instagram, YouTube, X, Threads, TikTok)**, & amplifikasi lintas-platform. |
| [03_Sistem/Design_System_Geopolitik_Diplomasi.md](./03_Sistem/Design_System_Geopolitik_Diplomasi.md) | `DRAFT` | Draft 0.1 (G20, ASEAN, COP, PBB, kunjungan & tamu negara, *away-from-desk vacuum*). |
| [03_Sistem/Design_System_Pendidikan_Kesehatan.md](./03_Sistem/Design_System_Pendidikan_Kesehatan.md) | `DRAFT` | Draft 0.1 (UKT/SPP, guru honorer, 3T, BPJS, stunting, harga obat/pembalut). |
| [04_Arsitektur_Dan_Keputusan/Decision_Log.md](./04_Arsitektur_Dan_Keputusan/Decision_Log.md) | `ACTIVE` | Semua konflik `C-1`–`C-7` `RESOLVED`; `ADR-008`–`ADR-012` aktif; `ADR-001` `DEFERRED`. |
| [04_Arsitektur_Dan_Keputusan/Tech_Architecture_Review.md](./04_Arsitektur_Dan_Keputusan/Tech_Architecture_Review.md) | `SOLID` | *Stack-agnostic* — tersinkron `days_since_start` & ~3.900 hari. |
| [05_Spesifikasi/README.md](./05_Spesifikasi/README.md) | `MISSING` | **Langkah besar berikutnya:** 8 spesifikasi kanonik P0–P2 sebelum *coding*. |

---

## 3. Hierarki Sumber Kebenaran & Alur Baca Wajib (*Untuk Kontributor & AI Agent*)

Jika terjadi perbedaan antar dokumen, gunakan **urutan otoritas berikut** (nomor lebih kecil **mengalahkan** nomor lebih besar):

1. **[04_Arsitektur_Dan_Keputusan/Decision_Log.md](./04_Arsitektur_Dan_Keputusan/Decision_Log.md)** — Keputusan baku (`ACCEPTED` / `RESOLVED`), termasuk `ADR-009` (nama lembaga asli, **orang hidup fiktif**), `ADR-011` (`Research_Foundation_Social_Simulation.md`), & `ADR-012` (**titik cabang 14 Feb 2024**).
2. **`05_Spesifikasi/Spec_*.md`** — Spesifikasi formal & skema data kanonik *(jika sudah ditulis)*.
3. **Fondasi Utama (`01_Fondasi/`):**
   - **[Premis_Utama.md](./01_Fondasi/Premis_Utama.md)** — Siapa Presiden yang dimainkan & taruhan perpolitikan 2024–2034.
   - **[Filosofi_Design.md](./01_Fondasi/Filosofi_Design.md)** & **[Identitas_Konstitusi_Bangsa.md](./01_Fondasi/Identitas_Konstitusi_Bangsa.md)** — Etika desain, Pancasila, UUD 1945, & norma bangsa.
   - **[World_Design.md](./01_Fondasi/World_Design.md)**, **[Data_Awal_2024.md](./01_Fondasi/Data_Awal_2024.md)**, & **[Research_Foundation_Social_Simulation.md](./01_Fondasi/Research_Foundation_Social_Simulation.md)** — Dunia, angka awal bersumber, & metodologi riset.
4. **[02_Pengalaman/Experience_Design.md](./02_Pengalaman/Experience_Design.md)** — Kontrak pengalaman pemain, *Zero-HUD*, & kriteria uji A–K.
5. **Dokumen di `03_Sistem/` & `03_Sistem/Karakter/`** — Mekanika subsistem, jaringan kausal *Kelindan*, & profil karakter per bidang.
6. **[03_Sistem/Design_System.md](./03_Sistem/Design_System.md)** & **[README.md](../README.md)** — Ringkasan eksekutif (bukan sumber rinci).

> **Urutan Baca Cepat untuk AI Agent Baru:** `Decision_Log.md` → `Premis_Utama.md` → `Experience_Design.md` → dokumen `03_Sistem/` yang relevan dengan tugas → `Research_Foundation_Social_Simulation.md` (untuk perancangan mekanik/agen).
