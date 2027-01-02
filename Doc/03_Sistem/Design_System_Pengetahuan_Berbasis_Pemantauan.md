# DESIGN SYSTEM PENGETAHUAN BERBASIS PEMANTAUAN: REPUBLIK 1708

**Jenis Dokumen:** Spesifikasi Mekanika *Attribute Masking*, Papan Data Daerah & Aktor, & Ekonomi Pemantauan (*Monitoring-Based Knowledge & Progressive Dossier System*)  
**Peran Dokumen:** Menjabarkan secara tuntas bagaimana **Presiden hanya mengetahui apa yang dipantau dan sampai ke mejanya**—mengadaptasi mekanik *scouting / attribute masking* ala **Football Manager** ke dalam simulasi politik **Zero-HUD** berbasis bahasa intelijen/berkas alami Indonesia.  
**Status:** Draft 0.1 (Konseptual — *Stack-Agnostic*)  
**Integrasi:** [prinsip_mesin_simulasi.md](../01_Fondasi/prinsip_mesin_simulasi.md), [Design_System_Papan_Pantau.md](./Design_System_Papan_Pantau.md), [Design_System_Resolusi.md](./Design_System_Resolusi.md), [Design_System_Birokrasi.md](./Design_System_Birokrasi.md) *(Layer E / pipa `C-6`)*, [Design_System_Hukum_Keamanan.md](./Design_System_Hukum_Keamanan.md), [Design_System_Media_Informasi.md](./Design_System_Media_Informasi.md), [Design_System_Lingkar_Istana.md](./Design_System_Lingkar_Istana.md), [Design_System_Daerah.md](./Design_System_Daerah.md), [Design_System_Karakter.md](./Design_System_Karakter.md), [Design_System_Kelindan.md](./Design_System_Kelindan.md), [Experience_Design.md](../02_Pengalaman/Experience_Design.md), [Research_Foundation_Social_Simulation.md](../01_Fondasi/Research_Foundation_Social_Simulation.md).

> **Prinsip Utama:** *Dunia penuh data, tetapi mata Presiden terbatas.* Setiap karakter, perusahaan, wilayah, atau isu yang belum dipantau tampil **samar atau berupa rentang kualitatif**. Pengetahuan terbuka **bertahap**, **bisa salah**, dan **membeku/usang (*mandeg*)** bila tidak ada kanal atau agen yang menjaganya.

---

## 1. Adaptasi *Football Manager* ke Dunia Politik *Zero-HUD*

Dalam *Football Manager*, pemain tidak langsung melihat angka atribut 1–20 pemain asing; atribut tampil samar (`10–15` atau kosong) lalu mengerucut seiring penugasan *scout*. **Republik 1708** menerapkan prinsip serupa dengan **tiga penyesuaian fundamental**:

1. **Bahasa Alami, Bukan Angka (`U-2` & *Zero-HUD*):** Rentang ketidaktahuan ditampilkan dalam **bahasa berkas/intelijen Indonesia** (bukan `65–82%`), misalnya *"belum terpetakan"*, *"diduga dekat"*, *"terindikasi terlibat"*, *"cukup kuat diduga"*, hingga *"terbukti dekat"*.
2. **Sumber Berbias, Bukan *Scout* Netral:** Di gim sepak bola, makin lama *scout* bekerja, hasil makin pasti benar. Di **Republik 1708**, **siapa yang memantau ikut mewarnai isi papan** — **BIN** bisa memperbesar ancaman (*threat inflation*), **Seskab/Pemda** memoles laporan (**ABS**), **Pers** mengikuti afiliasi pemilik, dan **Medsos** rawan *buzzer*!
3. **Semua Berlapis Kelas & Tidak Pernah Beku:** Yang dapat masuk ke **Papan Data** bukan hanya menteri dan taipan, melainkan seluruh spektrum sosial dari **kelas bawah (*"bukan siapa-siapa"*)** sampai **elite paling atas**. Begitu pemantauan berhenti, informasi perlahan menjadi **usang (*stale*)** karena dunia terus berubah di belakang layar.

---

## 2. Lima Tingkat Pengetahuan (*Knowledge Levels*)

Setiap entitas atau atribut pada Papan Data memiliki tingkat keterbukaan `knowledge_level` (`L0`–`L4` di mesin internal; di UI hanya terlihat dari **ketajaman bahasa & cap tanggal pembaruan terakhir**):

| Level Internal | Status di Papan Pemain | Contoh Bahasa Afiliasi / Relasi | Contoh Bahasa Kondisi / Risiko | Cara Mencapai |
| :--- | :--- | :--- | :--- | :--- |
| **`L0` — Tak Terpetakan** | Kolom kosong / tanda *"Belum ada data"* | *"Tidak diketahui"* | *"Belum terpantau"* | Kondisi awal entitas jauh/pinggiran/bawah yang belum pernah bersentuhan |
| **`L1` — Rumor / Samar** | Rentang sangat lebar *(ditandai *"Rumor"* / *"Kabar"*)* | *"Kabarnya pernah berhubungan"* / *"Isunya dekat"* | *"Rentan / mulai ramai diperbincangkan"* | Kliping **medsos**, obrolan informal, atau memo selintas |
| **`L2` — Dugaan / Awal** | Rentang sedang *(mis. *"Diduga..."*)* | *"Diduga dekat"* / *"Diduga terafiliasi"* | *"Indikasi penyimpangan"* / *"Cenderung tertekan"* | **Pers lokal/nasional**, laporan rutin kementerian/pemda, atau pantauan awal |
| **`L3` — Kuat / Terindikasi** | Rentang sempit *(butuh 2+ sumber atau investigasi)* | *"Cukup kuat diduga"* / *"Jaringan dekat terkonfirmasi"* | *"Berisiko tinggi memicu konflik"* / *"Pola rente berulang"* | **Pantauan BIN/PPATK**, investigasi **ICW/Komnas HAM/pers**, atau uji silang |
| **`L4` — Terbukti / Terbuka** | Pernyataan tegas + tautan berkas bukti | *"Terbukti dekat"* / *"Terbukti pemodal utama"* | *"Tercatat dalam audit/putusan hukum"* | **Audit BPK/KPK**, **PPATK + Kejagung**, putusan pengadilan, dokumen bocor, atau **blusukan langsung** |

> **Peringatan Penting (`U-10` & `C-6`):** *"Terbukti"* hanya muncul bila ada **artefak bukti (`ArtifactPublic`)** di Arsip Negara. Mesin **dilarang** menampilkan label `L4` tanpa dokumen rujukan yang bisa dibuka dan dibandingkan lewat *Compare Tray* (`ADR-007`).

---

## 3. Kamus Bahasa Rentang (Contoh Dimensi Utama)

| Dimensi / Variabel | `L1` (Samar) | `L2` (Dugaan) | `L3` (Kuat) | `L4` (Terbukti / Terverifikasi) |
| :--- | :--- | :--- | :--- | :--- |
| **Kedekatan / Afiliasi Politik** | *"Pernah disebut satu lingkaran"* | *"Diduga dekat"* | *"Kuat dugaan satu jaringan"* | *"Terbukti dekat / terafiliasi langsung"* |
| **Integritas / Korupsi** | *"Kabar miring di kalangan usaha"* | *"Diduga bermain proyek"* | *"Indikasi kuat *mark-up* / setoran"* | *"Terbukti aliran dana / temuan audit"* |
| **Loyalitas ke Presiden** | *"Sulit dibaca sikapnya"* | *"Cenderung aman / pragmatis"* | *"Diduga mulai berjarak"* | *"Terbukti loyal / terbukti membangkang"* |
| **Kompetensi Eksekusi** | *"Rekam jejak minim"* | *"Terlihat cukup rapi / lamban"* | *"Konsisten tepat / sering tersendat"* | *"Teruji dalam krisis nyata"* |
| **Afiliasi Oligarki / Asing** | *"Ada rumor modal luar"* | *"Diduga ditopang pemodal besar"* | *"Terindikasi dikendalikan konsorsium"* | *"Terbukti pemegang saham / pengendali"* |
| **Keberanian Membocorkan** | *"Tidak banyak bicara"* | *"Cenderung defensif / hati-hati"* | *"Berpotensi jadi sumber bocoran"* | *"Terbukti *whistleblower* / informan"* |
| **Stok / Harga / Ekonomi Daerah** | *"Kabar pasokan menipis"* | *"Diperkirakan naik tipis–sedang"* | *"Tren naik tajam di beberapa pasar"* | *"Tercatat resmi BPS / survei lapangan"* |
| **Sentimen Warga / Kelas** | *"Beberapa unggahan mengeluh"* | *"Resah ringan–menengah"* | *"Kemarahan meluas lintas kelompok"* | *"Aksi nyata / mogok / pengungsian tercatat"* |

---

## 4. Papan Data Daerah & Ekosistem Aktor (Ala *FM Scouting Screen*)

Saat Presiden membuka **Papan Data Wilayah** (4 zona utama + provinsi/kabupaten prioritas dari `Design_System_Daerah.md`), tampil **direktori berlapis** yang memetakan seluruh spektrum aktor—dari kelas bawah *"bukan siapa-siapa"* hingga elite puncak:

```text
[PAPAN DATA DAERAH: <Nama Wilayah>]   (Pembaruan terakhir: <Tanggal> | Status: Aktif / Mandeg / Usang)
├── 1. Penguasa Lokal       → Gubernur/Bupati/Wali Kota, Sekda, Kepala Dinas, Ketua DPRD Daerah
├── 2. Aparat & Intel Lokal → Kapolda/Kapolres, Pangdam/Dandim, Pos Daerah BIN, Kantor Imigrasi, Satpol PP
├── 3. Perusahaan & Modal   → Perusahaan tambang/sawit/migas, kontraktor besar, vila/usaha asing (nominee), UMKM
├── 4. Tokoh Pengusaha      → Taipan lokal, tengkulak beras/pupuk, broker kuota impor, penyalur TKI/PMI ilegal
├── 5. Tokoh Masyarakat     → Pemuka adat, pemuka agama, pimpinan ormas, kepala banjar/desa
├── 6. Aktivis & Pers Lokal → LBH daerah, aktivis lingkungan, jurnalis lokal, koordinator mahasiswa
└── 7. Rakyat & Kelas Bawah → Warga Tetap (U-9), buruh, petani, nelayan, guru honorer, "bukan siapa-siapa"
```

### Mengapa Karakter *"Bukan Siapa-Siapa"* Penting?
* Di awal permainan, hampir seluruh kolom warga kelas bawah tampil `L0` (*"belum terpetakan"*).
* Namun **bencana, kelangkaan beras, pencemaran sungai, TPPO, atau konflik WNA ilegal** selalu lahir pertama kali dari mereka!
* Saat seorang jurnalis lokal, aktivis, atau *blusukan* menyorot satu warga biasa (mis. petani korban penggusuran atau buruh migran yang hilang), ia naik ke **Papan Data** — menjadi **titik terang epistemik** yang menembus laporan manis bupati dan menteri!

---

## 5. Tujuh Kanal Pemantauan (Terintegrasi Lintas Sistem)

| Kanal Pemantauan | Biaya / Akses | Kecepatan Buka Level | Kelebihan Utama | Bias / Risiko Bawaan |
| :--- | :--- | :--- | :--- | :--- |
| **1. Intelijen *(BIN / Intel Polri & TNI)*** | Tugaskan agen / 2 Slot (*Eksekutif*) | **Cepat** (`L0 → L3`) | Menembus filter kementerian & mengungkap hubungan rahasia | ***Threat inflation***, rivalitas antar-intel, & risiko penyalahgunaan/bocor (`Design_System_Hukum_Keamanan.md`) |
| **2. Lembaga Keuangan & Audit *(PPATK / BPK / KPK)*** | Permintaan resmi / otomatis berkala | Sedang (`L2 → L4`) | Menghasilkan bukti kuat (*"terbukti"*) aliran dana & korupsi | Cakupan sempit; rawan ditahan bila lembaga dikooptasi |
| **3. Pers & Jurnalis Investigasi** | Pasif (kliping) / buka akses liputan | Sedang (`L1 → L3`) | Kuat membongkar skandal publik, tambang, & jaringan usaha | Dipengaruhi pemilik media, iklan, & *framing* (`Design_System_Media_Informasi.md`) |
| **4. Media Sosial *(X, TikTok, IG, Threads, YT)*** | Pasif (murah) / pantauan KSP & BSSN | **Sangat cepat** (`L0 → L2`) | Menangkap denyut akar rumput, viral lokal, & *#KaburAjaDulu* | Derau tinggi, salah tafsir, & distorsi **buzzer** |
| **5. Birokrasi, Kementerian, & Pemda** | Otomatis berkala (`Q1–Q4` / bulanan) | Lambat (`L0 → L2`) | Cakupan geografis luas & angka resmi administratif | Filter **ABS / *ewuh pakewuh*** & kepentingan korps (`Design_System_Birokrasi.md`) |
| **6. Masyarakat Sipil *(Kabinet Bayangan, ICW, LBH, Komnas HAM)*** | Pasif (rilis publik) / audiensi 2 Slot | Sedang (`L1 → L3/L4`) | Paling dekat dengan realitas korban, lahan, & *budget leak* | Tidak merata di semua daerah; bisa dipandang miring oleh elite aparat |
| **7. Blusukan & Audiensi Langsung Presiden** | **4–6 Slot** (*Lapangan*) | Instan pada 1 titik (`→ L3/L4`) | Memotong semua filter & ABS dalam satu pertemuan | Sangat mahal waktu; dibatasi **Paspampres/Protokol** (`Design_System_Lingkar_Istana.md`) |

---

## 6. Mekanik Peluruhan & Kebekuan Data (*Mandeg / Usang*)

Sama seperti *Football Manager* yang membuat laporan *scout* lama menjadi kadaluarsa, **setiap Papan Data yang tidak dijaga akan membeku**:

| Kondisi Pemantauan | Status Cap di Papan Pemain | Efek di Mesin Simulasi |
| :--- | :--- | :--- |
| **Ada Agen / Kanal Aktif Ditugaskan** | **`Terpantau Aktif`** *(pembaruan rutin)* | `knowledge_level` perlahan naik hingga batas kanal tersebut; perubahan aktor/perusahaan segera terdeteksi |
| **Tidak Ada Agen, Sesekali Masuk Laporan** | **`Pembaruan Tidak Teratur`** *(terakhir: X hari lalu)* | Pengetahuan **mandeg**; hanya melonjak saat ada peristiwa viral, skandal, atau laporan `Q1–Q4` mampir ke meja |
| **Dibiarkan Lama *(mis. >90–180 hari)*** | **`Data Usang`** *(label tanggal menua, warna pudar diegetik)* | **Tingkat keyakinan turun** (`L3 → L2`, `L2 → L1`); tokoh yang dulunya *"diduga loyal"* mungkin sudah diam-diam bersekutu dengan oposisi atau taipan baru tanpa Presiden sadari! |

---

## 7. Integrasi dengan *Kelindan* & Kontrak Teknis (`05_Spesifikasi/`)

* **Rantai III *(Kabut Epistemik — Poros Utama)*:** Sistem ini adalah wujud antarmuka langsung dari pipa epistemik 5 tahap (`C-6`): `GroundTruth` → `Observation` → `FilteredClaim` → `Artifact` → `PresidentialKnowledge` (**Papan Data**).
* **Ekonomi Perhatian (`U-2`):** Presiden **tidak mungkin** menugaskan agen & slot waktu untuk menjaga semua 38 provinsi dan ratusan aktor sekaligus. Memilih *daerah mana yang dipantau* otomatis berarti *membiarkan daerah lain gelap*.
* **Integrasi `Zero-HUD` & Anti-Bocor (`ADR-002`, `ADR-004`):**
  - UI **hanya** menerima `PresidentialKnowledgeView` (teks rentang, label bukti, tanggal pembaruan, ID artefak sumber).
  - UI **tidak pernah** menerima angka `true_value`, `knowledge_level` numerik mentah, maupun `confidence_decay_rate`.

### Skema Konseptual (`KnowledgeRecord`, Untuk Dirinci di `Spec_Data_Schema.md`)
```yaml
KnowledgeRecord:
  entity_id: "actor_bupati_sulteng_01"   # Aktor / Perusahaan / Wilayah / Isu
  entity_tier: "LOCAL_RULER"             # ELITE | NATIONAL | LOCAL_RULER | CORPORATE | ACTIVIST | CITIZEN
  field: "oligarch_affinity"             # Dimensi yang dipantau
  display_band_text: "Diduga dekat dengan konsorsium tambang"  # PUBLIC (Zero-HUD)
  status_label: "ACTIVE"                 # "ACTIVE" | "INTERMITTENT" | "STALE"
  last_updated_day: 142                  # PUBLIC: dipakai untuk menampilkan usia laporan
  source_artifact_ids: ["art_pers_088"]  # PUBLIC: tautan ke Arsip/Compare Tray (U-10)
  # --- HIDDEN (dilarang dikirim ke UI) ---
  knowledge_level_hidden: 2              # 0..4 (L0..L4)
  staleness_score_hidden: 0.18           # Naik setiap hari tanpa kanal aktif
  assigned_channels: ["pers_lokal"]      # Kanal yang sedang menjaga entitas ini
```
