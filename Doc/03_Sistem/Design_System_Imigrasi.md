# DESIGN SYSTEM IMIGRASI, DIASPORA, & WISATAWAN ASING: REPUBLIK 1708

**Jenis Dokumen:** Spesifikasi Sistem Imigrasi, Migrasi Tenaga Kerja (*Brain Drain* & PMI), dan Penertiban Warga Negara Asing (Berbasis Realitas Indonesia)  
**Peran Dokumen:** Menjelaskan bagaimana **kondisi dalam negeri mendorong warga keluar negeri** (baik pekerja terdidik maupun pekerja migran informal), serta bagaimana **arus masuk turis/ekspat ilegal dan TKA** menciptakan gesekan ekonomi, sosial, dan kedaulatan lokal (seperti fenomena Bali).  
**Status:** Draft 0.1 (Konseptual — *Stack-Agnostic*)  
**Integrasi:** [Design_System_Sosial.md](./Design_System_Sosial.md), [Design_System_Ekonomi.md](./Design_System_Ekonomi.md), [Design_System_Daerah.md](./Design_System_Daerah.md), [Design_System_Hukum_Keamanan.md](./Design_System_Hukum_Keamanan.md), [Design_System_Geopolitik_Diplomasi.md](./Design_System_Geopolitik_Diplomasi.md), [Design_System_Kelindan.md](./Design_System_Kelindan.md), [Design_System_Media_Informasi.md](./Design_System_Media_Informasi.md).

> **Konvensi Penamaan (`ADR-009`):** Lembaga resmi memakai **nama asli** (**Ditjen Imigrasi**, **BP2MI**, **Kemenlu**, **Kemnaker**, **Kemenparekraf**, **Polri**, **BIN**, **Pemda/Satpol PP**), sedangkan **tokoh/orang hidup memakai nama fiktif**.

---

## 1. Prinsip Dasar: Imigrasi sebagai Termometer Kesejahteraan & Kedaulatan

Di **Republik 1708**, kebijakan imigrasi bukan sekadar urusan paspor dan pos perbatasan. Ia bekerja sebagai **katup tekanan dua arah** yang terus berdetak setiap hari dalam simulasi:

1. **Arus Keluar (*Push Factor* Domestik):** Semakin kalut kondisi negara—inflasi pangan/UKT, upah stagnan, represi aparat, dan *Credibility Debt* tinggi—semakin besar dorongan warga untuk **pergi bekerja atau menetap di luar negeri** (*#KaburAjaDulu* / *brain drain* dan lonjakan PMI).
2. **Arus Masuk (*Pull & Enclave Factor*):** Biaya hidup murah dan kemudahan visa menarik gelombang **turis asing**, *digital nomad*, dan investor mikro—sebagian di antaranya **menyalahgunakan izin tinggal untuk bekerja atau membuka usaha ilegal** (vila, rental kendaraan, kafe, kelas kebugaran, fotografer) yang memukul pelaku usaha lokal, khususnya di wilayah pariwisata seperti **Bali**.
3. **Paradoks Devisa vs. Kerentanan:** Baik **remitansi PMI** maupun **belanja wisatawan asing** menyuntikkan devisa penting bagi rupiah dan APBN—sehingga setiap pengetatan selalu memiliki *trade-off* ekonomi dan diplomatik.

---

## 2. Arus Keluar: *Brain Drain* & Pekerja Migran Indonesia (PMI)

| Segmen | Pemicu Utama | Dampak Sistemik & Sosial | Risiko Krisis Khas |
| :--- | :--- | :--- | :--- |
| **Kelas Terpelajar & Menengah (*Brain Drain*)** | Represi kebebasan, gaji profesional tak sebanding biaya hidup, UKT/pajak tinggi, ketidakpastian hukum | Kehilangan dokter, insinyur, peneliti, dan pengembang perangkat lunak; memicu perbincangan viral di **X/Threads/IG** | Defisit SDM kritis di RS/kampus/industri teknologi; turunnya daya inovasi jangka panjang |
| **Pekerja Migran (PMI / TKI)** | Sempitnya lapangan kerja daerah, harga kebutuhan pokok melonjak, lilitan utang/gagal panen | Menyumbang **remitansi devisa** besar bagi daerah asal & menopang konsumsi keluarga desa | Eksploitasi agen ilegal, penahanan gaji, perdagangan orang (*TPPO*), *scam online* lintas negara, & krisis diplomatik penyelamatan WNI |

> **Pipa Epistemik:** Pemerintah tidak melihat skor "keinginan migrasi" di UI (*Zero-HUD*). Sinyal muncul melalui antrean paspor di daerah, laporan **BP2MI** dan **Kemenlu**, rilis devisa remitansi, dan unggahan diaspora di media sosial.

---

## 3. Arus Masuk: Turis Asing Bekerja Ilegal, Usaha Tanpa Izin, & TKA

1. **Fenomena Turis Bekerja / Usaha Ilegal (Kasus Bali & Destinasi Wisata):**
   - WNA masuk memakai *Visa on Arrival* (VoA) atau visa kunjungan wisata, lalu diam-diam bekerja jarak jauh/lokal, menjadi pemandu/instruktur/fotografer liar, atau membuka usaha terselubung menggunakan nama lokal (*nominee*) untuk menghindari pajak dan izin.
   - **Dampak Lokal:** Naiknya harga sewa tanah/properti (*gentrification*), tersingkirnya UMKM lokal, pelanggaran adat/lalu lintas, dan kecemburuan sosial yang cepat viral di **TikTok/Instagram**.
2. **Skema *Golden Visa* / Kemudahan Izin Tinggal:**
   - Menarik arus modal masuk dan reputasi ramah investasi, tetapi bila pengawasan lemah menjadi celah pencucian uang atau penguasaan lahan strategis.
3. **Tenaga Kerja Asing (TKA) di Proyek Ekstraksi/Industri:**
   - Terkait erat dengan investasi bilateral di tambang/hilirisasi (`Design_System_Ekologi_Agraria.md`). Memicu ketegangan upah, kecemburuan buruh lokal, dan isu kedaulatan di media sosial.

---

## 4. Arsitektur Lembaga Terkait (`ADR-009`)

| Lembaga | Mandat | Tegangan / Bias Khas |
| :--- | :--- | :--- |
| **Ditjen Imigrasi** | Visa, izin tinggal, *overstay*, deportasi, penertiban WNA | Tarik-menarik antara target PNBP/kemudahan wisata vs kapasitas pengawasan lapangan; rawan pungli izin |
| **BP2MI** | Penempatan & perlindungan PMI | Keterbatasan anggaran untuk memberantas sindikat penyalur ilegal & calo keberangkatan |
| **Kemenlu** | Perlindungan WNI di luar negeri & negosiasi perjanjian tenaga kerja | Menjadi sasaran kritik publik saat WNI mengalami kekerasan/eksekusi/TPPO di negara mitra |
| **Kemnaker** | Perizinan TKA & perlindungan pekerja domestik | Rawan benturan dengan investor bilateral yang menuntut kuota TKA tinggi |
| **Polri, BIN, & Pemda/Satpol PP** | Penegakan hukum pidana (TPPO, *nominee* ilegal), kontra-intelijen, ketertiban daerah | Koordinasi sering lambat & saling lempar kewenangan; aparat lokal bisa melindungi bisnis abu-abu |

---

## 5. Mekanik Presiden & Pilihan Kebijakan

| Kebijakan / Arahan Presiden | Biaya Waktu | Efek Positif | Risiko & Efek Samping |
| :--- | :--- | :--- | :--- |
| **Razia & Deportasi Terpadu WNA Ilegal** | 2 Slot (*Eksekutif*) | Menenangkan warga lokal/Bali, menaikkan wibawa hukum & pajak lokal | Berisiko menurunkan kunjungan wisata jangka pendek & memicu keluhan diplomatik negara asal |
| **Peluncuran / Perluasan Visa Khusus (*Digital Nomad* / *Golden Visa*)** | 2–4 Slot | Menambah devisa PNBP & arus investasi jangka pendek | Memperparah *gentrification* & kritik publik bila tidak dibarengi pajak dan pengawasan ketat |
| **Pemberantasan Sindikat TPPO & Calo PMI** | 4 Slot (*Strategis*) | Melindungi warga, memperbaiki citra di luar negeri | Menghadapi perlawanan oknum aparat/agen yang terlibat rente keberangkatan |
| **Diplomasi Kuota & Perlindungan PMI** | 4 Slot (*Strategis*) | Memperbaiki gaji & perlindungan hukum diaspora di negara tujuan | Menuntut kompromi dagang/investasi dengan negara mitra |
| **Pembiaran / Melonggarkan Pengawasan** | 0 Slot | Tidak mengganggu target angka kunjungan wisata sesaat | Gesekan lokal meledak menjadi aksi massa/xenofobia atau skandal viral internasional |

---

## 6. Integrasi dengan *Kelindan*

* **Rantai I (Ekonomi → Dapur Warga):** Kenaikan harga beras, BBM, dan UKT menekan daya beli → mempercepat lonjakan arus keluar PMI & *brain drain*; remitansi menjadi penyangga ekonomi desa sekaligus menandakan kegagalan penyerapan kerja domestik.
* **Rantai II (Investasi & Tambang):** Proyek ekstraksi bilateral membawa gelombang TKA → bila ketimpangan upah dengan buruh lokal tajam, memicu mogok kerja & sentimen anti-asing yang dieksploitasi elite politik.
* **Rantai III (Kabut Epistemik):** Laporan resmi kunjungan wisata bisa terlihat "rekor tinggi", sementara di baliknya PNBP bocor akibat usaha WNA ilegal dan keresahan warga Bali tidak tertangkap sampai meledak viral.
* **Rantai IV (Perang Persepsi & Medsos):** Tren keluar negeri warga terdidik dan video turis berulah cepat membesar di **TikTok, IG, dan X**, memperbesar *Credibility Debt* Presiden bila pidato resmi membantah kondisi lapangan.
* **Rantai V (Geopolitik & Keamanan):** Penanganan keras kasus WNA atau kegagalan melindungi WNI dari TPPO langsung memengaruhi hubungan bilateral dan reputasi diplomasi RI.

### Dua Lingkaran Umpan Balik Migrasi
1. ***Brain Drain Spiral*:** Krisis ekonomi/represi → tenaga terampil pergi → produktivitas & kualitas layanan publik (kesehatan, riset, teknologi) turun → krisis makin dalam → makin banyak warga ingin pergi.
2. ***Overtourism & Enclave Backlash*:** Visa longgar + pengawasan lemah → usaha ilegal WNA & harga tanah melonjak → pelaku lokal tersingkir → kemarahan sosial & tekanan politik meningkat → jika dibalas razia serampangan tanpa reformasi izin, devisa wisata ikut tergerus.

---

## 7. Variabel *Ground Truth* Konseptual (`hidden`, Untuk Dirinci di `05_Spesifikasi/`)

* `outward_migration_pressure` (terpisah untuk `skilled_brain_drain` vs `pmi_labor_flow`)
* `remittance_inflow_usd` & `human_trafficking_risk`
* `illegal_wna_business_index` & `overstay_rate` (khususnya di zona wisata seperti Bali)
* `local_tourism_displacement_tension` (gesekan warga lokal vs ekspat/WNA)
* `foreign_worker_quota_tension` (TKA proyek ekstraksi/industri vs buruh lokal)
* `immigration_enforcement_capacity` & `immigration_rent_leakage`
