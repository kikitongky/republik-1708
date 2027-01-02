# DATA AWAL BERSUMBER: AWAL 2024 (REPUBLIK 1708)

**Tujuan:** Acuan angka awal (*baseline*) yang **memiliki sumber resmi dan dua tanggal wajib**:
- **`periode_data`** — rentang waktu yang diukur oleh angka tersebut.
- **`tersedia_sejak`** — tanggal angka tersebut resmi terbit/diketahui publik.

> **Aturan Titik Cabang (`ADR-012` — 14 Februari 2024):**  
> - Hanya data dengan **`tersedia_sejak <= 2024-02-14`** yang boleh menjadi **fakta awal (*initial state* / bacaan pemain)** saat permainan dimulai.  
> - Data yang terbit **setelah 14 Februari 2024** dipisahkan tegas di **Bagian B** sebagai **`HANYA KALIBRASI`** untuk pengembang — **bukan bacaan pemain di awal permainan** dan **bukan hasil wajib** (mis. realisasi subsidi energi akhir 2024 ditentukan oleh keputusan pemain sendiri).

**Status:** Draft 0.2 (Tersinkron `ADR-012` — Anti-Bocor Masa Depan)  
**Konvensi:** Lembaga resmi memakai nama asli (`ADR-009`).

---

## Bagian A — State Awal Tersedia per 14 Februari 2024 (`tersedia_sejak <= 2024-02-14`)

Data di bawah **sah menjadi kondisi awal & bahan bacaan pemain** pada hari pertama permainan:

### A.1. Inflasi & Sasaran Moneter
| Indikator | Angka | `periode_data` | `tersedia_sejak` | Sumber Resmi |
| :--- | :--- | :--- | :--- | :--- |
| **Inflasi umum / *headline* (yoy)** | **2,57% (yoy)** | Januari 2024 | **2024-02-01** *(rilis BPS awal bulan)* | [Media Keuangan — Kemenkeu](https://mediakeuangan.kemenkeu.go.id/article/show/badan-pangan-nasional-jaga-stok-pangan-stabilkan-harga) |
| **Inflasi beras (yoy)** | **15,65% (yoy)** *(andil 0,56% yoy)* | Januari 2024 | **2024-02-01** | [Media Keuangan — Kemenkeu](https://mediakeuangan.kemenkeu.go.id/article/show/badan-pangan-nasional-jaga-stok-pangan-stabilkan-harga) |
| **Sasaran inflasi Bank Indonesia 2024** | **2,5% ± 1%** | TA 2024 | **2023-09-21** | [Siaran Pers BI No. 25/259/DKom](https://www.bi.go.id/id/publikasi/ruang-media/news-release/Pages/sp_2525923.aspx) |

### A.2. Postur & Asumsi APBN 2024 *(Disahkan Sebelum Titik Cabang)*
Sumber utama: **[Informasi APBN TA 2024 — Kemenkeu](https://media.kemenkeu.go.id/getmedia/a760f574-2f6a-4d7a-b811-5fe4e92ee38a/Informasi-APBN-Tahun-Anggaran-2024.pdf?ext=.pdf)** & **[Buku II Nota Keuangan APBN TA 2024](https://media.kemenkeu.go.id/getmedia/833bd326-7056-486f-89b7-9b79855ff545/BUKU-II-NOTA-KEUANGAN-APBN-TA-2024_2.pdf?ext=.pdf)**.

| Komponen APBN 2024 | Nilai | `periode_data` | `tersedia_sejak` |
| :--- | :--- | :--- | :--- |
| **Pendapatan Negara** | **Rp2.802,3 triliun** | TA 2024 | **2023-10-16** |
| **Belanja Negara** | **Rp3.325,1 triliun** *(K/L Rp1.090,8 T · Non-K/L Rp1.376,7 T · TKD Rp857,6 T)* | TA 2024 | **2023-10-16** |
| **Belanja Pemerintah Pusat** | **Rp2.467,5 triliun** | TA 2024 | **2023-10-16** |
| **Defisit Anggaran** | **Rp522,8 triliun** *(2,29% PDB)* | TA 2024 | **2023-10-16** |
| **Asumsi Nilai Tukar APBN 2024** | **Rp15.000 / US$** | TA 2024 | **2023-10-16** |
| **Asumsi Pertumbuhan Ekonomi / Inflasi** | **5,2%** / **2,8%** | TA 2024 | **2023-10-16** |
| **Target Kemiskinan / Pengangguran** | **6,5%–7,5%** / **5,0%–5,7%** | TA 2024 | **2023-10-16** |

### A.3. Komposisi DPR RI Aktif per 14 Februari 2024 (Periode 2019–2024, **575 kursi**)
| Partai | Kursi | `periode_data` | `tersedia_sejak` | Sumber |
| :--- | :---: | :--- | :--- | :--- |
| **PDI-P** 128 · **Golkar** 85 · **Gerindra** 78 · **NasDem** 59 · **PKB** 58 · **Demokrat** 54 · **PKS** 50 · **PAN** 44 · **PPP** 19 | **575** *(9 partai)* | 2019–2024 *(aktif s.d. 30 Sep 2024)* | **2019-10-01** | [CNN Indonesia](https://www.cnnindonesia.com/nasional/20191001083709-32-435557/575-anggota-dpr-ri-periode-2019-2024-resmi-dilantik) / [Wikipedia ID](https://id.wikipedia.org/wiki/Dewan_Perwakilan_Rakyat_periode_2019%E2%80%932024) |

> **Catatan Kekurangan Data Awal:** Angka harian **JISDOR 13 Feb 2024** dan **harga eceran beras nasional per 14 Feb 2024** masih perlu ditarik langsung dari arsip [JISDOR Bank Indonesia](https://www.bi.go.id/id/statistik/informasi-kurs/jisdor) & panel harga BPS/Bapanas saat penyusunan file data numerik di `05_Spesifikasi/`.

---

## Bagian B — Data Pembanding / `HANYA KALIBRASI` *(Terbit Setelah 14 Feb 2024)*

> **PERINGATAN (`ADR-012`):** Angka-angka berikut **dilarang tampil sebagai bacaan pemain di awal permainan** dan **tidak memaksa hasil simulasi**. Digunakan semata-mata untuk **kalibrasi rentang model**, *sanity check*, dan pembanding *baseline* historis di pengujian *headless*.

| Indikator | Angka Historis | `periode_data` | `tersedia_sejak` | Status di Mesin | Sumber |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Rata-rata harga beras nasional** | **Rp15.175 / kg** *(+7,7% ytd)* | s.d. 21 Feb 2024 | **2024-03-01** *(rilis Media Keuangan; konferensi APBN KiTa)* | `HANYA KALIBRASI` | [Media Keuangan — Kemenkeu](https://mediakeuangan.kemenkeu.go.id/article/show/badan-pangan-nasional-jaga-stok-pangan-stabilkan-harga) |
| **Kenaikan harga beras eceran (mtm)** | **+5,2%** | Februari 2024 | **2024-03-01** | `HANYA KALIBRASI` | BPS via [Liputan6](https://www.liputan6.com/bisnis/read/5539994/bps-sebut-harga-beras-melesat-hampir-20-ini-penyebabnya) / [CNN Indonesia](https://www.cnnindonesia.com/ekonomi/20240301113409-532-1069172/bps-catat-harga-beras-februari-2024-rekor-tertinggi-dalam-sejarah-ri) |
| **Harga beras dunia & stok CPP Bulog** | **US$630–670/ton**; stok **56%** kebutuhan bulanan (±2,6 jt ton) | Februari 2024 | **2024-03-01** | `HANYA KALIBRASI` | [Media Keuangan — Kemenkeu / Bapanas](https://mediakeuangan.kemenkeu.go.id/article/show/badan-pangan-nasional-jaga-stok-pangan-stabilkan-harga) |
| **Premi CDS Indonesia 5 tahun** | **67,06 bps** | 14 Maret 2024 | **2024-03-15** | `HANYA KALIBRASI` | [Siaran Pers BI No. 26/50/DKom](https://www.bi.go.id/id/publikasi/ruang-media/news-release/Pages/sp_265024.aspx) |
| **Posisi pasar spot USD/IDR Q1 2024** | Mendekati **Rp16.000 / US$** *(-0,9% mom)* | Maret 2024 | **2024-04-08** | `HANYA KALIBRASI` | Riset Ciptadana via [Bareksa](https://www.bareksa.com/berita/saham/2024-04-09/kinerja-ihsg-qi-2024-maret-lesu-tapi-diprediksi-membaik-di-april-ini-saham-pilihannya) |
| **Hasil resmi kursi DPR RI 2024–2029** *(580 kursi, 8 partai)* | **PDI-P** 110 · **Golkar** 102 · **Gerindra** 86 · **NasDem** 69 · **PKB** 68 · **PKS** 53 · **PAN** 48 · **Demokrat** 44 | Pemilu 2024 *(dilantik 1 Okt 2024)* | **2024-08-25** *(pleno KPU)* | `HANYA KALIBRASI` *(di dalam gim, hasil resmi menunggu rilis KPU sesuai `seed`/alur)* | [Rumah Pemilu](https://rumahpemilu.or.id/kpu-tetapkan-580-kursi-dpr-periode-2024-2029/) / [Kumparan](https://kumparan.com/kumparannews/kpu-tetapkan-8-partai-lolos-dpr-pdip-terbanyak-dengan-110-kursi-23OZNHfptFR) |
| **Realisasi belanja subsidi energi 2024** | **Rp157,16 triliun** | TA 2024 *(akhir tahun)* | **2024-12-17** | **`HANYA KALIBRASI` — di dalam gim angka ini adalah akibat keputusan pemain** | [APBN KiTa Des 2024 — Kemenkeu](https://media.kemenkeu.go.id/getmedia/be27c9e1-082c-4000-b795-ffe76296c191/APBN-KiTa-Desember-2024.pdf?ext=.pdf) |
