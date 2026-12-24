# DESIGN SYSTEM EKOLOGI & AGRARIA: REPUBLIK 1708

**Jenis Dokumen:** Spesifikasi Sistem Ekologi, Sumber Daya Alam, & Konflik Agraria (Berbasis Realitas Indonesia)  
**Peran Dokumen:** Menjelaskan bagaimana ekstraksi SDA, tata ruang, perubahan iklim, perampasan tanah, dan bencana ekologis saling berkelindan dengan GDP, kehidupan warga, dan legitimasi politik di **Republik 1708**.  
**Status:** Draft 0.1 (Konseptual — *Stack-Agnostic*)  
**Integrasi:** `Design_System_Ekonomi.md`, `Design_System_Sosial.md`, `Design_System_Kebudayaan.md`, `Design_System_Hukum_Keamanan.md`, `Design_System_Kelindan.md`.

---

## 1. Prinsip Dasar: Bencana Jarang Murni "Takdir Alam"

Di dalam **Republik 1708**, banjir bandang, longsor tambang, krisis air bersih, kabut asap karhutla, dan gagal panen hampir selalu merupakan **akumulasi keputusan tata ruang, pelonggaran izin, dan pembiaran pengawasan** selama bertahun-tahun. Alam memiliki **daya dukung (*carrying capacity*)** yang rusak secara perlahan (*Silent Systemic Drift*) dan pada ambang tertentu meledak menjadi krisis kemanusiaan yang tidak bisa langsung dikembalikan (*irreversible*).

---

## 2. Pilar Ekstraksi & Ekonomi Ruang Indonesia

| Sektor | Manfaat Jangka Pendek (Dilihat Elit) | Biaya Ekologis & Sosial (Ditanggung Warga) |
| :--- | :--- | :--- |
| **Tambang Nikel, Batu Bara, & Granit** | Lonjakan ekspor, hilirisasi, royalti/PNBP, hubungan bilateral | Deforestasi, pencemaran sungai & pesisir, longsor, korban jiwa pekerja/warga |
| **Perkebunan Sawit & *Food Estate*** | Devisa ekspor, klaim ketahanan pangan/biodiesel | Pembukaan lahan gambut, kabut asap **karhutla** lintas batas, alih fungsi hutan adat |
| **Proyek Infrastruktur & Kawasan Industri** | Pertumbuhan konstruksi, kepuasan kontraktor koalisi | Penggusuran lahan warga, abrasi/rob pesisir, ketimpangan distribusi air & energi |
| **Perikanan & Wilayah Pesisir/ZEE** | Pendapatan nelayan lokal & ketahanan protein | Kerusakan terumbu karang, limbah smelter pesisir, pencurian ikan kapal asing |

---

## 3. Anatomi Konflik Agraria & Mekanisme *AMDAL*

1. **Warisan Hukum Kolonial:** Negara masih mudah mengklaim tanah adat/ulayat sebagai "lahan negara" atau "hutan produksi" untuk diserahkan ke konsesi modal (*domein verklaring* terselubung).
2. **Dokumen *AMDAL* sebagai Arena Pertarungan:**
   * Dalam jalur ideal, AMDAL ketat melindungi ruang hidup, memperlambat proyek, dan menaikkan biaya investasi.
   * Dalam praktik rente, AMDAL dipercepat menjadi formalitas administratif melalui lobi pemodal dan **penguasa kecil daerah**.
3. **Pola Eskalasi Konflik Lahan:**
   * Negosiasi pembebasan lahan timpang → penolakan warga adat/petani → masuknya preman bayaran atau aparat keamanan → **kriminalisasi aktivis lingkungan (*lawfare*)** → bentrokan/bencana ekologis → investigasi **LBH, Komnas HAM, & media independen**.
4. **Sinyal Dini (*U-1*):** Sebelum longsor, banjir bandang, atau kerusuhan tambang meledak, mesin harus memunculkan minimal dua sinyal (mis. laporan pencemaran sungai warga lokal, temuan citra satelit/LSM tentang laju deforestasi, atau surat penolakan masyarakat adat).

---

## 4. Siklus Musiman & Bencana (Selaras Kalender Riil)

* **Musim Kemarau (umumnya Q2–Q3):** Risiko puncak **kebakaran hutan dan lahan (karhutla)**, kabut asap (yang juga memicu keluhan diplomatik negara tetangga), kekeringan lumbung pangan, dan kenaikan harga beras.
* **Musim Hujan (umumnya Q4–Q1):** Risiko **banjir bandang, tanah longsor** di wilayah deforestasi/tambang, gangguan logistik pangan antarwilayah, dan gagal panen.
* **Bencana Mendadak (Gempa, Tsunami, Gunung Meletus):** Dikecualikan dari syarat sinyal dini (`U-1`), berfungsi sebagai ujian nyata koordinasi birokrasi (BNPB/Pemda/TNI) dan empati Presiden (log aktivitas privat/absurd di tengah bencana sangat berbahaya bila bocor).

---

## 5. Keterkaitan dengan Diplomasi & Komitmen Iklim

Kebijakan ekologis domestik langsung berbenturan dengan panggung global (**KTT Iklim/COP, G20, perdagangan hijau Uni Eropa/mitra dagang**). Janji penurunan emisi atau transisi energi di pidato internasional yang bertentangan dengan izin tambang/PLTU baru di dalam negeri akan menambah ***Credibility Debt*** dan memicu tekanan NGO internasional.

---

## 6. Variabel *Ground Truth* Konseptual (Untuk Dirinci di `05_Spesifikasi/`)

* `ecological_damage_by_region` (kerusakan hutan, air, tanah, pesisir — lambat pulih / sebagian *irreversible*)
* `deforestation_rate`, `fire_hotspot_index`, `water_pollution_index`
* `agrarian_conflict_intensity` per zona
* `amdal_enforcement_integrity`
* `disaster_readiness_capacity` (kapasitas tanggap darurat nasional & daerah)
* `carbon_emission_trend` (untuk perbandingan janji iklim global vs realitas)
