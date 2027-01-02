# DESIGN SYSTEM: SIMULATOR PRESIDEN REPUBLIK 1708

**Jenis Dokumen:** Ringkasan Eksekutif Sistem Desain (*Executive Summary & Navigation Hub*)  
**Sifat Proyek:** Open-Source / Gotong Royong  
**Pendekatan Desain:** Epistemic Simulation, Narrative-Systemic, & Zero-HUD  
**Kalender Permainan:** Kalender Masehi riil **14 Feb 2024 – 20 Okt 2034** (**~3.900 hari / 3.901 hari**), siklus laporan **Q1–Q4**.

> **Catatan Hirarki (`C-7`):** Dokumen ini sengaja dibuat **ringkas** sebagai pintu masuk bagi pembaca baru dan kontributor. Aturan rinci yang mengikat berada di [Decision_Log.md](../04_Arsitektur_Dan_Keputusan/Decision_Log.md), [Experience_Design.md](../02_Pengalaman/Experience_Design.md), dan dokumen subsistem di folder `03_Sistem/`.

---

## 1. Visi Inti & 4 Pilar Desain

**Republik 1708** membangun kesadaran bahwa **tidak ada ruang hidup yang steril dari politik**: keputusan di meja Presiden merambat menjadi harga beras, cukai rokok, harga pembalut, biaya UKT/SPP, dan keselamatan warga.

1. **Permainan Epistemik (*Truth vs. Testimony*):** Mesin menyimpan kebenaran objektif (*Ground Truth*), sedangkan Presiden hanya menerima laporan berbias, terlambat, dan terfilter.
2. **Psikologi *Zero-HUD*:** Tanpa bar stres, moralitas, atau kepuasan publik langsung. Denyut rakyat terbaca lewat lembaga survei, media sosial, dan laporan masyarakat sipil.
3. **Perhatian adalah Sumber Daya Langka:** Setiap hari aktif dibagi menjadi 4 blok waktu (*Pagi, Siang, Sore, Malam* — 4 slot agenda/blok; lembur malam memotong slot Pagi **hari kalender berikutnya** secara 1:1, `U-8`).
4. **Abai adalah Keputusan:** Dunia terus berjalan saat pemain diam. Berkas membusuk menjadi krisis; aktor daerah & menteri mengisi kekosongan kekuasaan.

---

## 2. Latar Dunia & Konvensi Dasar

* **79 Tahun Merdeka (1945–2024):** Mewarisi hukum agraria/ekstraktif kolonial, trauma otoritarianisme tiga dekade, dan demokrasi reformasi yang dibajak kartel politik.
* **Konvensi Penamaan:** **Lembaga memakai nama asli** (KPK, Komnas HAM, BPS, BI, DPR, TNI, Polri, BIN, dll.); **orang hidup memakai nama fiktif** (sejalan dengan [Design_System_Karakter.md](./Design_System_Karakter.md)).
* **Peristiwa Global Berbasis *Seed*:** Perang, harga minyak, dan gejolak rantai pasok mengikuti kecenderungan dunia nyata, tetapi waktu dan intensitasnya bervariasi menurut `seed` permainan (`C-5` / `ADR-003`).
* **Fase Awal (14 Feb – 19 Okt 2024):** Masa transisi pasca-Pemilu 2024 menuju pelantikan **20 Okt 2024**; pemain menetapkan nama kabinet, janji kampanye utama, dan program prioritas awal.

---

## 3. Peta Dokumen Sistem (Sumber Rinci)

| Aspek | Dokumen Utama | Cakupan Singkat |
| :--- | :--- | :--- |
| **Fondasi & Dunia** | [Premis_Utama.md](../01_Fondasi/Premis_Utama.md), [Filosofi_Design.md](../01_Fondasi/Filosofi_Design.md), [Identitas_Konstitusi_Bangsa.md](../01_Fondasi/Identitas_Konstitusi_Bangsa.md), [World_Design.md](../01_Fondasi/World_Design.md), [Data_Awal_2024.md](../01_Fondasi/Data_Awal_2024.md) | Premis protagonis & taruhan politik, etika desain, Pancasila/UUD 1945, 4 era sejarah, angka awal 2024. |
| **Pondasi Riset** | [Research_Foundation_Social_Simulation.md](../01_Fondasi/Research_Foundation_Social_Simulation.md) | Rujukan metodologi simulasi sosial & agen otonom bagi kontributor/agent. |
| **Pengalaman Pemain** | [Experience_Design.md](../02_Pengalaman/Experience_Design.md) | *Zero-HUD*, 3 lapis dokumen (`U-5`), *Warga Tetap* (`U-9`), kriteria uji A–K. |
| **Kepresidenan** | [Design_System_Presiden.md](./Design_System_Presiden.md), [Lingkar Istana](./Design_System_Lingkar_Istana.md), [Pidato & Komunikasi](./Design_System_Pidato_Komunikasi.md) | Aksi Presiden, Paspampres/Seskab/Setneg/KSP/Jubir, panggung & nuansa pidato, *Credibility Debt*, *ending*. |
| **Waktu & Kalender** | [Design_System_Waktu.md](./Design_System_Waktu.md) | Kalender riil 2024–2034, `Q1–Q4`, *Dual-Mode Time*, `days_since_start`, *lag*. |
| **Birokrasi & Epistemik** | [Design_System_Birokrasi.md](./Design_System_Birokrasi.md), [Pengetahuan & Pemantauan](./Design_System_Pengetahuan_Berbasis_Pemantauan.md) | Pipa kanonik 5 tahap (`C-6`), *attribute masking* ala *FM* (L0–L4), papan data daerah, *slow-walking*. |
| **Kausalitas** | [Design_System_Kelindan.md](./Design_System_Kelindan.md) | Jaringan stok-aliran, 5 rantai domino, *feedback loops*, determinisme *seed*. |
| **Karakter & Aktor** | [Design_System_Karakter.md](./Design_System_Karakter.md) & [Karakter/](./Karakter/) | Hub & 7 folder profil karakter spesifik per bidang (eksekutif s.d. *Warga Tetap*). |
| **Domain Indonesia** | `Sosial`, `Ekonomi`, `Politik`, `Kebudayaan`, `Ekologi_Agraria`, `Hukum_Keamanan`, `HAM_Trauma_Kolektif`, `Imigrasi`, `Media_Informasi`, `Geopolitik_Diplomasi`, `Pendidikan_Kesehatan`, `Daerah` | Spesifikasi tematik di folder `03_Sistem/` (lihat indeks [Doc/README.md](../README.md)). |

---

## 4. Alur 2 Periode & Akhir Permainan

* **Transisi (14 Feb – 19 Okt 2024) → Periode 1 (20 Okt 2024 – 20 Okt 2029) → Pemilu Feb 2029 → Periode 2 (20 Okt 2029 – 20 Okt 2034).**
* **Kejatuhan Prematur:** *People Power*, *Impeachment*, Kudeta, atau Kolaps Ekonomi.
* ***Diegetic Legacy Ending*:** Ditutup tanpa papan skor angka—melainkan kliping berita, kapsul waktu media sosial, dan testimoni kolega/lawan.
