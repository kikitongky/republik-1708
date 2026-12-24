# DESIGN SYSTEM EKONOMI: REPUBLIK 1708

**Jenis Dokumen:** Spesifikasi Sistem Ekonomi Politik & Fiskal (Berbasis Realitas Indonesia)  
**Peran Dokumen:** Menjadi dasar konseptual mekanika ekonomi makro, APBN, rantai pasok pangan/energi, rente impor, serta **pelaporan ekonomi Kuartalan (Q1–Q4)** sesuai kalender riil Indonesia mulai Pemilu 2024.  
**Status:** Draft 0.1 (Konseptual — *Stack-Agnostic*)  
**Integrasi:** `Design_System_Waktu.md`, `Design_System_Kelindan.md`, `Design_System_Sosial.md`, `Design_System_Politik.md`.

---

## 1. Prinsip Dasar: Ekonomi adalah Arena Politik

Di dalam **Republik 1708**, tidak ada inflasi atau defisit yang jatuh dari langit. Seluruh angka ekonomi—mulai dari kurs Rupiah hingga harga beras di warung dan harga pembalut di minimarket—adalah hasil kelindan antara **guncangan global**, **struktur monopoli/rente domestik**, **prioritas APBN**, dan **keputusan Presiden**.

---

## 2. Siklus Kalender Fiskal & Laporan Kuartalan (`Q1–Q4`)

Selaras dengan `Design_System_Waktu.md`, **Menteri Keuangan / Menteri Ekonomi / BPS** melaporkan keadaan ekonomi negara menggunakan siklus **Kuartalan (Q1–Q4)** riil:

| Laporan | Periode Data | Perkiraan Rilis | Isi Utama (Tunduk pada Filter & Bias Sumber) |
| :--- | :--- | :--- | :--- |
| **Laporan Q1** | Jan – Mar | Awal Mei | Pertumbuhan ekonomi Q1, realisasi belanja awal tahun, inflasi musiman (Ramadan/Lebaran jika jatuh di Q1–Q2) |
| **Laporan Q2** | Apr – Jun | Awal Agustus | Evaluasi Semester I, pergeseran defisit APBN, serapan subsidi energi, kurs & cadangan devisa |
| **Nota Keuangan RAPBN** | Proyeksi Tahun Depan | **16 Agustus** | Rencana belanja tahun berikutnya (infrastruktur vs SDM vs bansos vs bunga utang) & target pajak/cukai |
| **Laporan Q3** | Jul – Sep | Awal November | Ketahanan pangan/energi, dampak guncangan global, daya beli kelas menengah & pekerja |
| **Laporan Q4 & Tahunan** | Okt – Des | Awal Februari thn berikut | Rapor tahunan penuh (GDP, defisit fiskal terhadap PDB, rasio utang, kemiskinan, & capaian pajak) |

* **Keterbatasan Epistemik:** Angka kuartalan selalu memiliki **jeda waktu (*reporting lag*)** 1–2 bulan dari realitas di lapangan, dan menteri cenderung menyoroti indikator yang tampak baik (mis. pertumbuhan GDP agregat) sambil meredam ketimpangan atau beban utang terselubung.

---

## 3. Struktur APBN & Pertukaran Fiskal (*Trade-Offs*)

Pendapatan dan belanja negara mengikuti realitas fiskal Indonesia:
* **Pendapatan Negara:**
  * Pajak penghasilan, **PPN** (sangat sensitif terhadap kelas menengah & konsumsi domestik), pajak korporasi/tambang.
  * **Cukai** (terutama **cukai rokok/hasil tembakau**—menaikkannya menambah kas namun memicu ledakan rokok ilegal dan memukul buruh pabrik/petani tembakau).
  * PNBP (royalti batu bara, nikel, migas) & dividen BUMN.
* **Belanja Negara:**
  * **Pembayaran Bunga & Cicilan Utang** (mengunci ruang fiskal tahun pertama 2024–2025).
  * **Subsidi & Kompensasi Energi** (BBM bersubsidi, LPG 3 kg, listrik)—sangat rentan dibebani *mark-up* impor migas.
  * **Belanja Wajib Pendidikan & Kesehatan** (termasuk guru, sekolah, UKT/beasiswa, dan jaminan kesehatan).
  * **Bansos & Perlindungan Sosial**.
  * **Infrastruktur Fisik & Proyek Strategis Nasional** (terlihat megah & memuaskan kontraktor koalisi, tetapi menyedot anggaran jangka panjang).
  * **Transfer ke Daerah (TKD)** (dana desa, DAU, DAK—menjadi alat tawar pusat terhadap kepala daerah).

---

## 4. Simpul Rente & Sektor Strategis Realitas Indonesia

1. **Energi & *Gatekeeper* Impor Migas:** Satu anak perusahaan BUMN energi bertindak sebagai pintu impor minyak & gas. Praktik rente/mark-up membengkakkan subsidi negara dan mengerek ongkos logistik nasional. Membongkarnya menyehatkan fiskal jangka panjang, tetapi rawan sabotase pasokan dan perlawanan kartel politik.
2. **Pangan, Pupuk, & Kartel Distribusi:** Harga beras dan hasil panen petani dipengaruhi ketersediaan pupuk subsidi, anomali iklim, impor beras, serta permainan tengkulak/kartel distribusi.
3. **Tambang, Hilirisasi, & Komoditas Ekspor:** Nikel, batu bara, sawit, dan granit mendorong ekspor, pendapatan daerah, serta hubungan bilateral (terutama mitra investasi asing), namun menciptakan ketergantungan pada satu sektor, konflik lahan, dan kerusakan ekologi.
4. **Barang Kebutuhan Domestik:** Kenaikan kurs, energi, dan pajak langsung menaikkan **harga pembalut**, sabun, susu anak, dan biaya transportasi harian.
5. **Ekonomi Digital, Manufaktur, & PHK:** Otomasi, persaingan semikonduktor/AI, serta arus impor barang murah menekan UMKM lokal dan lapangan kerja formal.

---

## 5. Tekanan Eksternal & Moneter

* **Kurs Rupiah & Suku Bunga Global:** Kenaikan suku bunga negara maju memicu arus modal keluar (*capital outflow*), melemahkan nilai tukar, dan menaikkan harga bahan baku impor (obat, pangan, gandum, bahan pembalut).
* **Geopolitik Rantai Pasok:** Konflik di **Selat Hormuz** (lonjakan minyak dunia), perang **Rusia–Ukraina** (pupuk & gandum), serta perang dagang teknologi/AI.
* **Kemandirian Bank Sentral (analog BI):** Menjaga inflasi & kurs tidak selalu sejalan dengan keinginan Presiden mempercepat pertumbuhan lewat belanja utang.

---

## 6. Variabel *Ground Truth* Konseptual (Untuk Dirinci di `05_Spesifikasi/`)

* `gdp_growth_real`, `inflation_headline`, `inflation_food`, `usd_exchange_rate`
* `fiscal_deficit_pct_gdp`, `debt_service_ratio`, `tax_revenue`, `excise_revenue`, `illicit_cigarette_share`
* `energy_subsidy_burden`, `fuel_import_rent_margin`, `supply_chain_disruption`
* `rice_price`, `farmer_gate_price`, `domestic_goods_index` (termasuk pembalut), `education_cost_index` (SPP/UKT)
* `unemployment_formal`, `informal_sector_share`, `umkm_stress`
