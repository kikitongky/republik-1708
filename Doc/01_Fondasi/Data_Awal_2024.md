# DATA AWAL BERSUMBER: AWAL 2024 (REPUBLIK 1708)

**Tujuan:** Acuan angka awal (*baseline*) yang **memiliki sumber resmi dan tanggal** untuk permainan yang dimulai pada **14 Februari 2024** (*Pemilu 2024*). Setiap angka yang belum terverifikasi tanggal hariannya ditandai eksplisit agar tidak dikarang.  
**Status:** Draft 0.1 (Siap dipakai untuk `05_Spesifikasi/Spec_Kanonik_Kausalitas.md` & `Spec_Content_Catalog_Y1.md`)  
**Konvensi:** Lembaga resmi memakai nama asli (`ADR-009`).

---

## 1. Harga Beras & Inflasi Pangan (Awal 2024)

| Indikator | Angka | Tanggal / Periode Data | Sumber Resmi / Rujukan |
| :--- | :--- | :--- | :--- |
| **Rata-rata harga beras nasional** | **Rp15.175 / kg** *(naik 7,7% ytd)* | s.d. **21 Februari 2024** | [Media Keuangan — Kemenkeu](https://mediakeuangan.kemenkeu.go.id/article/show/badan-pangan-nasional-jaga-stok-pangan-stabilkan-harga) *(dikutip dari Menkeu dalam Konferensi Pers APBN KiTa; terbit 1 Mar 2024)* |
| **Inflasi beras (yoy)** | **15,65% (yoy)** *(kontributor dominan inflasi: 0,56% yoy)* | **Januari 2024** | [Media Keuangan — Kemenkeu](https://mediakeuangan.kemenkeu.go.id/article/show/badan-pangan-nasional-jaga-stok-pangan-stabilkan-harga) |
| **Inflasi umum / *headline* (yoy)** | **2,57% (yoy)** | **Januari 2024** | [Media Keuangan — Kemenkeu](https://mediakeuangan.kemenkeu.go.id/article/show/badan-pangan-nasional-jaga-stok-pangan-stabilkan-harga) |
| **Kenaikan harga beras eceran (mtm)** | **+5,2%** *(mencapai rekor tertinggi saat itu)* | **Februari 2024** | BPS *(Berita Resmi Statistik, dirujuk oleh [Liputan6](https://www.liputan6.com/bisnis/read/5539994/bps-sebut-harga-beras-melesat-hampir-20-ini-penyebabnya) & [CNN Indonesia](https://www.cnnindonesia.com/ekonomi/20240301113409-532-1069172/bps-catat-harga-beras-februari-2024-rekor-tertinggi-dalam-sejarah-ri), 1 Mar 2024)* |
| **Harga beras dunia (konteks impor)** | **US$630–670 / metrik ton** *(naik dari US$460)* | **Februari 2024** | [Media Keuangan — Kemenkeu / Bapanas](https://mediakeuangan.kemenkeu.go.id/article/show/badan-pangan-nasional-jaga-stok-pangan-stabilkan-harga) *(1 Mar 2024)* |
| **Stok CPP beras (Bulog)** | **56% dari kebutuhan bulanan nasional** *(kebutuhan ±2,6 juta ton/bulan; target minimum >1,2 juta ton)* | **Februari 2024** | [Media Keuangan — Kemenkeu / Bapanas](https://mediakeuangan.kemenkeu.go.id/article/show/badan-pangan-nasional-jaga-stok-pangan-stabilkan-harga) *(1 Mar 2024)* |

---

## 2. Nilai Tukar (USD/IDR) & Suku Bunga Acuan (Awal 2024)

| Indikator | Angka | Tanggal / Periode Data | Sumber Resmi / Rujukan |
| :--- | :--- | :--- | :--- |
| **Asumsi nilai tukar APBN 2024** | **Rp15.000 / US$** | **TA 2024** *(disahkan Okt 2023)* | [Informasi APBN TA 2024 — Kemenkeu](https://media.kemenkeu.go.id/getmedia/a760f574-2f6a-4d7a-b811-5fe4e92ee38a/Informasi-APBN-Tahun-Anggaran-2024.pdf?ext=.pdf) *(16 Okt 2023)* |
| **Konteks pasar spot USD/IDR Q1 2024** | **Melemah mendekati Rp16.000 / US$** *(-0,9% mom, -2,9% yoy)* | **Maret 2024** | Riset Ciptadana Sekuritas Asia via [Bareksa](https://www.bareksa.com/berita/saham/2024-04-09/kinerja-ihsg-qi-2024-maret-lesu-tapi-diprediksi-membaik-di-april-ini-saham-pilihannya) *(8 Apr 2024)* |
| **Premi CDS Indonesia 5 tahun** | **67,06 bps** *(turun dari 68,32 bps pada 8 Mar 2024)* | **14 Maret 2024** | [Siaran Pers BI No. 26/50/DKom](https://www.bi.go.id/id/publikasi/ruang-media/news-release/Pages/sp_265024.aspx) *(15 Mar 2024)* |
| **Sasaran inflasi Bank Indonesia 2024** | **2,5% ± 1%** | **TA 2024** *(ditetapkan Sep 2023)* | [Siaran Pers BI No. 25/259/DKom](https://www.bi.go.id/id/publikasi/ruang-media/news-release/Pages/sp_2525923.aspx) *(21 Sep 2023)* |

> **Catatan Verifikasi:** Angka harian **JISDOR 13–15 Februari 2024** perlu ditarik langsung dari tabel historis [JISDOR Bank Indonesia](https://www.bi.go.id/id/statistik/informasi-kurs/jisdor) saat penyusunan file data numerik di `05_Spesifikasi/`.

---

## 3. Postur & Asumsi APBN 2024

Sumber utama: **[Informasi APBN Tahun Anggaran 2024 — Kemenkeu](https://media.kemenkeu.go.id/getmedia/a760f574-2f6a-4d7a-b811-5fe4e92ee38a/Informasi-APBN-Tahun-Anggaran-2024.pdf?ext=.pdf)** (16 Okt 2023) & **[Buku II Nota Keuangan APBN TA 2024 — Kemenkeu](https://media.kemenkeu.go.id/getmedia/833bd326-7056-486f-89b7-9b79855ff545/BUKU-II-NOTA-KEUANGAN-APBN-TA-2024_2.pdf?ext=.pdf)**.

| Komponen APBN 2024 | Nilai | Catatan |
| :--- | :--- | :--- |
| **Pendapatan Negara** | **Rp2.802,3 triliun** | Target total penerimaan (perpajakan + PNBP + hibah) |
| **Belanja Negara** | **Rp3.325,1 triliun** | K/L **Rp1.090,8 T** · Non-K/L **Rp1.376,7 T** · Transfer ke Daerah (TKD) **Rp857,6 T** |
| **Belanja Pemerintah Pusat** | **Rp2.467,5 triliun** | Termasuk fungsi pelayanan umum, ekonomi, perlindungan sosial, pendidikan, kesehatan, pertahanan |
| **Defisit Anggaran** | **Rp522,8 triliun** | **2,29% terhadap PDB** |
| **Target Pertumbuhan Ekonomi** | **5,2%** | Asumsi dasar ekonomi makro TA 2024 |
| **Target Inflasi** | **2,8%** | Asumsi dasar ekonomi makro TA 2024 |
| **Target Kemiskinan / Pengangguran** | **6,5%–7,5%** / **5,0%–5,7%** | Sasaran pembangunan 2024 (IPM: 73,99–74,02; kemiskinan ekstrem: 0%–1%) |
| **Realisasi Belanja Subsidi Energi (pembanding akhir tahun)** | **Rp157,16 triliun** | [APBN KiTa Desember 2024 — Kemenkeu](https://media.kemenkeu.go.id/getmedia/be27c9e1-082c-4000-b795-ffe76296c191/APBN-KiTa-Desember-2024.pdf?ext=.pdf) *(17 Des 2024)* |

---

## 4. Komposisi Kursi DPR RI (Transisi 2024)

> **Catatan Kronologi Penting untuk Simulasi:**
> - Pada **14 Feb – 30 Sep 2024**, parlemen yang masih aktif bersidang adalah **DPR RI periode 2019–2024 (575 kursi, 9 partai)**.
> - Mulai **1 Oktober 2024**, dilantik **DPR RI periode 2024–2029 (580 kursi, 8 partai)** hasil Pemilu Legislatif 2024 yang menjadi mitra pemerintahan **Periode 1 (20 Okt 2024 – 20 Okt 2029)**.

### Hasil Resmi Pemilu Legislatif 2024 — DPR RI 2024–2029 (Total: **580 kursi**)

Sumber: Rapat Pleno Penetapan Kursi **KPU RI** (**25 Agustus 2024**), dirujuk oleh [Rumah Pemilu](https://rumahpemilu.or.id/kpu-tetapkan-580-kursi-dpr-periode-2024-2029/), [Kumparan](https://kumparan.com/kumparannews/kpu-tetapkan-8-partai-lolos-dpr-pdip-terbanyak-dengan-110-kursi-23OZNHfptFR), dan [Liputan6](https://www.liputan6.com/pemilu/read/5683353/kpu-tetapkan-pdip-dapat-kursi-terbanyak-di-dpr-ri).

| Peringkat | Partai Politik | Jumlah Kursi | Persentase Kursi |
| :--- | :--- | :---: | :---: |
| 1 | **PDI-P** | **110** | 18,97% |
| 2 | **Golkar** | **102** | 17,59% |
| 3 | **Gerindra** | **86** | 14,83% |
| 4 | **NasDem** | **69** | 11,90% |
| 5 | **PKB** | **68** | 11,72% |
| 6 | **PKS** | **53** | 9,14% |
| 7 | **PAN** | **48** | 8,28% |
| 8 | **Demokrat** | **44** | 7,59% |
| **Total** | **8 partai lolos ambang batas 4%** | **580** | **100,0%** |

*(Pembanding masa transisi 14 Feb – 30 Sep 2024 — DPR RI 2019–2024, **575 kursi**: PDI-P 128, Golkar 85, Gerindra 78, NasDem 59, PKB 58, Demokrat 54, PKS 50, PAN 44, PPP 19; rujukan: [CNN Indonesia](https://www.cnnindonesia.com/nasional/20191001083709-32-435557/575-anggota-dpr-ri-periode-2019-2024-resmi-dilantik) & [Wikipedia ID](https://id.wikipedia.org/wiki/Dewan_Perwakilan_Rakyat_periode_2019%E2%80%932024).)*
