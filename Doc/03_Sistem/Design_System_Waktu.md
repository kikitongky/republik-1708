# DESIGN SYSTEM WAKTU, RITME PEMERINTAHAN, & KOMPRESI SKALA 10 TAHUN: REPUBLIK 1708

**Proyek:** Simulator Presiden Republik 1708  
**Jenis Dokumen:** Spesifikasi Arsitektur Temporal, Kompresi Waktu 10 Tahun, & Ekonomi Perhatian (*Temporal Engine, Time-Scale Compression & Attention Economy Design System*)  
**Peran Dokumen:** Panduan konseptual dan teknis bagi pengembang mesin simulasi, perancang antarmuka, dan penulis skenario *open-source* mengenai cara waktu bergerak di dalam permainan—bagaimana masa jabatan 10 tahun disimulasikan tanpa memaksa pemain memainkan ribuan hari kosong secara manual, sekaligus mempertahankan ketegangan manajemen waktu harian di meja Presiden.  
**Sifat Proyek:** Open-Source / Gotong Royong  
**Status:** Spesifikasi Konseptual & Teknis Terkonsolidasi  
**Integrasi:** *Design System Kelindan*, *Design System Simulator Presiden*, dan *Design System Birokrasi, Institusi, Aktor, & Mesin Epistemik*.

---

## 1. Masalah Dasar: Paradoks ~3.900 Hari vs. Ekonomi Perhatian

Perjalanan dari **Pemilu 2024 (14 Februari 2024)** hingga akhir masa jabatan 2 periode **(20 Oktober 2034)** mencakup **10 tahun masa jabatan aktif** (ditambah masa transisi 2024). Jika dimainkan hari demi hari secara manual dengan 4 blok waktu per hari, pemain harus melewati lebih dari **15.000 giliran keputusan**. Skala seperti itu akan membuat permainan melelahkan, penuh klik administratif kosong, dan kehilangan ketegangan dramatisnya.

Sebaliknya, jika waktu langsung melompat per bulan atau per tahun seperti gim strategi makro biasa, permainan akan kehilangan identitas utamanya: **dilema ekonomi perhatian di meja Presiden**, di mana membaca satu berkas audit secara mendalam berarti membiarkan krisis lain membusuk pada sore harinya.

### Solusi Arsitektural: *Dynamic Temporal Zoom* (Zoom Waktu Adaptif)
**Republik 1708** memecahkan paradoks tersebut dengan memisahkan **detak hitung mesin (*Simulation Tick*)** dari **pengalaman interaksi pemain (*Player Interaction Mode*)**:

1. **Di balik layar**, mesin simulasi tetap berdetak setiap **1 hari kalender riil** agar rambatan kausalitas *Kelindan*, jeda pengiriman laporan daerah, dan pembusukan berkas bekerja secara organik.
2. **Di layar pemain**, tanggal, hari, bulan, dan tahun tampil mengikuti **kalender Masehi (Gregorian) riil** mulai dari **14 Februari 2024** (*Pemilu 2024*), lengkap dengan siklus **Kuartal Q1–Q4** agar selaras dengan realitas pemerintahan dan pelaporan ekonomi Indonesia. Waktu mengalir otomatis melewati hari-hari rutin, lalu **mengerem (*zoom in*) menjadi Mode Hari Aktif 4 Blok** hanya ketika terjadi krisis, sidang strategis, negosiasi besar, atau intervensi Presiden.

---

## 2. Hierarki Satuan Waktu Simulasi (Kalender Riil 2024–2034)

Kalender **Republik 1708** menggunakan **kalender Gregorian riil (365 hari; 366 hari pada tahun kabisat 2024, 2028, 2032)** agar selaras dengan siklus Pemilu, APBN, dan rilis laporan kuartalan Indonesia:

| Satuan Waktu | Durasi / Rentang | Fungsi dalam Mesin Simulasi |
| :--- | :--- | :--- |
| **1. *Tick* Harian (*Simulation Day*)** | **1 Hari Kalender Riil** | Detak dasar mesin kausalitas. Menghitung pergeseran stok *Kelindan*, usia berkas (*dossier age*), jeda perjalanan informasi, dan progres eksekusi kebijakan. |
| **2. Blok Perhatian (*Attention Block*)** | **4 Blok / Hari Aktif** | Unit waktu mikro (*Pagi, Siang, Sore, Malam*) yang hanya aktif saat pemain masuk ke **Meja Hari Aktif**. |
| **3. Siklus Bulanan (*Calendar Month*)** | **28–31 Hari Riil** | Siklus rutin pemerintahan: pencairan anggaran operasional, rilis inflasi/survei bulanan, dan pembaruan sentimen media sosial. |
| **4. Siklus Kuartalan (*Quarter* Q1–Q4)** | **Q1 (Jan–Mar), Q2 (Apr–Jun), Q3 (Jul–Sep), Q4 (Okt–Des)** | Siklus resmi **Laporan Ekonomi & Fiskal Menteri/BPS**, evaluasi serapan anggaran kementerian, masa sidang DPR, dan peninjauan target pembangunan. |
| **5. Tahun Anggaran (*Fiscal Year*)** | **1 Jan – 31 Des** (365/366 Hari) | Siklus penuh APBN (Nota Keuangan disampaikan setiap **Agustus** menjelang HUT RI 17 Agustus), evaluasi tahunan koalisi, dan *Silent Systemic Drift*. |
| **6. Masa Transisi Pemilu 2024** | **14 Feb 2024 – 19 Okt 2024** | Fase pasca-pemilu: pengumuman kabinet, janji kampanye, lobi koalisi, & serah terima kekuasaan. |
| **7. Periode 1 & Periode 2** | **20 Okt 2024 – 20 Okt 2029** & **20 Okt 2029 – 20 Okt 2034** | Dua periode konstitusional (5 tahun + 5 tahun) dengan gerbang **Pemilu Periode Kedua (Februari 2029)** menuju *Diegetic Legacy Ending* (kecuali *Early Termination*). |

---

## 3. Arsitektur Waktu Dua Mode (*Dual-Mode Temporal Engine*)

Selama permainan berlangsung, antarmuka waktu bergerak di antara dua mode operasi: **Mode Arus Kalender** dan **Mode Meja Hari Aktif**.

    [MODE A: ARUS KALENDER PEMERINTAHAN (Strategic Flow)]
     Waktu berjalan otomatis (1 Hari = 1-2 detik | Pause / 1x / 2x / Lompat ke Agenda)
     - Mesin Kelindan & Birokrasi berdetak tiap hari di latar belakang
     - Potongan berita, memo ringan, & permintaan audiensi mengalir di meja (tanpa meter suhu sosial)
            │
            ├──> Pemicu Rem Otomatis (Krisis / Deadline Berkas / Jadwal Rapat)
            ├──> Atau Pemain menekan tombol [INTERVENSI / MASUK MEJA KERJA]
            ▼
    [MODE B: MEJA HARI AKTIF (Tactical 4-Block Mode)]
     Waktu kalender berhenti (Paused) -> Pemain membelanjakan slot agenda harian:
     [PAGI: 4 Slot] -> [SIANG: 4 Slot] -> [SORE: 4 Slot] -> [MALAM: 4 Slot Opsional]
     (Catatan mesin internal: 1 Slot Agenda = 25 AU; satuan AU tidak ditampilkan ke pemain)
            │
            ├──> Setelah blok hari selesai (atau pemain klik [AKHIRI HARI AKTIF])
            ▼
    Kembali ke [MODE A: ARUS KALENDER PEMERINTAHAN]

### 3.1. Mode A: Arus Kalender Pemerintahan (*Strategic Flow*)
Digunakan untuk melewati hari-hari administratif biasa tanpa membebani pemain dengan klik berulang:
* **Kecepatan Putar:** Pemain dapat menjeda (*Pause*), menjalankan kecepatan normal (`1x` = ~1,5 detik per hari simulasi), kecepatan cepat (`2x` = ~0,6 detik per hari), atau menekan **Lompat ke Agenda/Peristiwa Berikutnya** (*Skip to Next Event*).
* **Aktivitas Latar Belakang:** Pada setiap detak hari (`Day + 1`), kementerian menjalankan kebijakan yang sudah disetujui, *Penguasa Kecil* di daerah mengelola wilayahnya, pasar merespons harga energi/pangan, dan *Kabinet Bayangan* memantau janji kampanye.
* **Umpan Diegetik Berjalan:** Saat kalender mengalir, kliping berita, ringkasan mingguan Sekretaris Kabinet, dan perkembangan proyek muncul secara non-intrusif di sudut meja kerja agar pemain tetap merasakan denyut negara tanpa meter skor atau suhu sosial.
* **Disposisi Singkat (`U-6`):** Di mode ini pemain dapat memberi disposisi singkat pada berkas masuk hanya berdasarkan ringkasan (*teruskan ke menteri*, *tunda*, atau *jadwalkan*) tanpa membuka Hari Aktif. Membuka isi penuh, menyelidiki, dan memutuskan sendiri tetap membutuhkan Hari Aktif.

### 3.2. Mode B: Meja Hari Aktif (*Tactical 4-Block Mode*)
Digunakan saat Presiden harus mengambil keputusan strategis atau menangani krisis secara langsung:
* **Waktu Berhenti Saat Berpikir:** Di dalam Hari Aktif, pemain bebas membaca berkas yang sudah dibuka, membandingkan laporan antarlembaga, dan menyusun draf pidato tanpa dikejar jam *real-time*. Waktu hanya maju ketika pemain mengeksekusi tindakan yang memakan **Unit Perhatian (*Attention Units*)**.
* **Keluar dari Hari Aktif:** Jika krisis utama hari itu telah ditangani dan sisa berkas hanya bersifat rutin, pemain tidak wajib menghabiskan seluruh blok hingga malam—pemain dapat menekan **Serahkan ke Sekretaris Kabinet / Akhiri Hari Aktif** untuk kembali ke **Arus Kalender**.

### 3.3. Aturan Rem Otomatis (*Auto-Interrupt Rules*)
Untuk memastikan pemain tidak pernah melewatkan momen krusial saat **Arus Kalender** berjalan cepat, sistem otomatis menghentikan waktu (*auto-pause*) dan membuka **Meja Hari Aktif** apabila terjadi salah satu kondisi berikut:
1. **Ledakan Krisis Baru (*Crisis Eruption*):** Bencana ekologis, kerusuhan massa, kelangkaan pangan/BBM akut, serangan siber, atau ketegangan geopolitik yang memengaruhi dalam negeri.
2. **Tenggat Pembusukan Berkas (*Dossier Critical Threshold*):** Berkas yang sebelumnya ditunda mencapai batas kritis dan membutuhkan keputusan segera sebelum meledak di luar kendali.
3. **Jadwal Kenegaraan Tetap (*Scheduled Institutional Event*):** Sidang Kabinet Paripurna, pembahasan RUU kritis bersama DPR, negosiasi dengan pimpinan koalisi/oligarki, rilis audit besar, atau jadwal Pidato Kenegaraan.
4. **Anomali Epistemik / Bocoran Besar:** Terjadinya kebocoran dokumen internal (*leaking war*), laporan pelanggaran berat aparat, atau lonjakan tagar perlawanan di media sosial.

---

## 4. Ekonomi Perhatian & Matematika Blok Harian

Di dalam **Meja Hari Aktif**, setiap hari dibagi menjadi **4 Blok Waktu** yang diukur di dalam mesin menggunakan **Unit Perhatian (*Attention Units* / AU)**. Sesuai keputusan **`U-2`**, satuan AU **disembunyikan** dari antarmuka pemain dan ditampilkan sebagai **4 Slot Agenda** per blok (`1 Slot = 25 AU`).

### 4.1. Kapasitas Empat Blok Waktu

| Blok Waktu | Kapasitas Dasar | Karakteristik & Aturan Mekanik |
| :--- | :--- | :--- |
| **Pagi** | **4 Slot** *(100 AU internal; dapat berkurang akibat lembur)* | Penyaringan memo awal dari Sekretaris Kabinet, pembacaan ringkasan berita, dan penetapan arah harian. |
| **Siang** | **4 Slot** *(100 AU internal)* | Waktu utama rapat terbatas antarkementerian, pemanggilan pakar/aktivis, dan negosiasi dengan DPR/oligarki. |
| **Sore** | **4 Slot** *(100 AU internal)* | Eksekusi arahan teknis, pengarahan aparat/intelijen, dan penyampaian pidato atau pernyataan pers. |
| **Malam (Lembur)** | **4 Slot Opsional** *(100 AU internal)* | Waktu tambahan bagi Presiden untuk membedah audit mentah atau menulis pidato sendirian. **Memakai slot Malam akan memotong kapasitas Blok Pagi hari kalender berikutnya sebesar 1:1** (`U-8`, misal: lembur 2 slot malam ini membuat Blok Pagi besok hanya memiliki 2 slot). Tidak ada penalti pengurangan ketajaman pembacaan memo tersembunyi (`C-4`). Jika hari kalender berikutnya berjalan di *Arus Kalender*, disposisi rutin hari itu ditangani Sekretariat sesuai kepentingannya sendiri dan tercatat di Arsip. |

### 4.2. Klasifikasi Biaya Tindakan (*Action Cost Tiers*)
Pemain dapat menggabungkan beberapa tindakan ringan dalam satu blok, atau menghabiskan satu hingga dua blok penuh untuk manuver berat:

| Tingkat Tindakan | Biaya Waktu | Contoh Aktivitas di Meja Presiden |
| :--- | :--- | :--- |
| **1. Administratif** | **1 Slot** *(25 AU internal / ¼ Blok)* | Membaca ringkasan memo Seskab, menandatangani disposisi rutin, menyetujui jadwal seremonial, atau melakukan aktivitas santai satir (*memberi makan ikan di kolam istana*). |
| **2. Eksekutif** | **2 Slot** *(50 AU internal / ½ Blok)* | Memanggil 1 menteri teknis, meminta laporan pendalaman tertulis, menginstruksikan pantauan intelijen, atau menggelar konferensi pers singkat. |
| **3. Strategis** | **4 Slot** *(100 AU internal / 1 Blok Penuh)* | Uji silang lintas lembaga dalam satu meja, negosiasi alot dengan ketua partai/taipan oligarki, merakit pidato kenegaraan lengkap, atau membedah dokumen audit mentah. |
| **4. Penanganan Krisis / Lapangan** | **6 – 8 Slot** *(150 – 200 AU internal / 1½ – 2 Blok)* | Memimpin komando penanganan bencana nasional secara langsung, negosiasi konflik wilayah berdarah, atau melakukan verifikasi lapangan mendadak tanpa protokol seremonial. |

> **Catatan Desain:** Ketika sisa slot di blok berjalan tidak mencukupi untuk tindakan berikutnya (misalnya tersisa 1 slot di blok *Pagi*, lalu pemain memilih tindakan *Eksekutif* 2 slot), waktu otomatis bergeser melintasi batas blok ke *Siang* dan memotong sisa biaya dari blok *Siang*.

---

## 5. Jeda Waktu (*Time Lag*), Pembusukan Berkas, & Pipa Eksekusi

Karena mesin berdetak per **1 hari kalender**, seluruh hubungan antara keputusan Presiden, birokrasi, dan realitas lapangan tunduk pada tiga aturan temporal:

### 5.1. Keterlambatan Epistemik (*Epistemic Arrival Lag*)
Peristiwa di dunia nyata tidak seketika muncul di meja Presiden pada hari yang sama. Waktu tibanya informasi (`arrival_day`) dihitung berdasarkan jarak geografis, infrastruktur komunikasi, dan hambatan birokrasi:
* **Peristiwa Ibu Kota & Pasar Keuangan:** Tiba dalam **0 – 1 hari**.
* **Laporan Kementerian & Audit Administratif:** Tiba dalam **3 – 14 hari** (dapat melambat hingga 30 hari jika ditahan oleh *Ring 1* atau menteri yang menyembunyikan masalah).
* **Peristiwa Daerah Ekstraksi, Pesisir ZEE, & Pedalaman:** Tiba dalam **2 – 10 hari** melalui jaringan media/aktivis, atau **14 – 45 hari** dalam laporan resmi *Penguasa Kecil* yang cenderung memoles keadaan (*kultur ABS*).

### 5.2. Pembusukan Berkas (*Dossier Decay & Time-to-Live*)
Setiap berkas laporan yang masuk memiliki masa berlaku (*Time-to-Live* / TTL dalam satuan hari simulasi):
* **Fase Hijau (Hari ke-1 s.d. ke-7):** Masalah masih terlokalisasi; biaya waktu dan politik untuk menyelesaikannya relatif rendah.
* **Fase Kuning (Hari ke-8 s.d. ke-21):** Masalah mulai merambat ke sektor lain; muncul tekanan media sosial, dan aktor lokal mulai mengambil inisiatif sendiri. Sebelum berkas masuk fase merah, **Sekretariat mengirim pengingat (`U-7`)** di *Arus Kalender* tanpa menghentikan waktu (pengingat dapat terlambat sesuai perilaku Sekretariat, tetapi tetap tercatat di daftar berkas tertunda).
* **Fase Merah / Eskalasi (Lewat Tenggat TTL):** Berkas berubah menjadi krisis terbuka (demonstrasi meluas, pemogokan distribusi, atau korban jiwa jatuh) dan memicu **Auto-Interrupt** yang memaksa Presiden masuk ke **Meja Hari Aktif** dengan pilihan yang jauh lebih mahal.

### 5.3. Jeda Pipa Implementasi Kebijakan (*Policy Lead Time*)
Kebijakan yang diteken Presiden tidak pernah mengubah variabel *Ground Truth* pada keesokan paginya. Setiap kebijakan memiliki durasi pematangan yang dipengaruhi oleh **kapasitas organisasi** dan **sikap menteri pelaksana**:

| Jenis Intervensi | Rentang Waktu Normal | Jika Terkena *Slow-Walking* | Jika Menggunakan *Emergency Override* |
| :--- | :--- | :--- | :--- |
| **Instruksi Operasional / Aparat** | 1 – 7 Hari | 14 – 30 Hari | 1 Hari *(risiko pelanggaran HAM tinggi)* |
| **Regulasi Eksekutif (Perpres / Keppres)** | 15 – 45 Hari | 60 – 150 Hari | 3 – 7 Hari *(rawan gugatan hukum)* |
| **Realokasi Anggaran & Subsidi** | 30 – 90 Hari | 120 – 240 Hari | 7 – 15 Hari *(kebocoran rente melonjak)* |
| **Pembentukan Undang-Undang (DPR)** | 90 – 270 Hari | 360+ Hari / Mandek | Tidak tersedia *(terkunci konstitusi)* |
| **Reformasi Kultur & Kapasitas Institusi** | 360 – 1.080 Hari | Gagal / Mandek | Tidak bisa dipaksakan secara instan |

---

## 6. Peta Ritme 2024–2034 & Jangkar Kalender Institusional

Agar perjalanan dua periode memiliki struktur dramatik yang terasa seperti memimpin negara Indonesia sungguhan, kalender mengikuti tanggal riil dan dibagi ke dalam fase besar serta jangkar peristiwa rutin:

### 6.1. Jangkar Rutin Sepanjang Tahun (Kalender Riil Indonesia)
* **Awal Setiap Bulan (Tanggal 1–5):** Rilis **Data Inflasi Bulanan**, pembaruan **Dasbor Pelacak Janji Kabinet Bayangan**, dan rilis salah satu **Lembaga Survei** (masing-masing dengan metodologi dan afiliasinya sendiri).
* **Akhir Kuartal / Laporan Q1–Q4 (Menteri & BPS):**
  * **Q1 (Jan–Mar)** — dirilis awal Mei (evaluasi kuartal awal & realisasi belanja modal).
  * **Q2 (Apr–Jun)** — dirilis awal Agustus (evaluasi semester I & koreksi APBN berjalan).
  * **Q3 (Jul–Sep)** — dirilis awal November (evaluasi ketahanan pangan/energi & daya beli jelang akhir tahun).
  * **Q4 (Okt–Des) & Tahunan** — dirilis awal Februari tahun berikutnya (rapor kinerja penuh tahunan kementerian, pertumbuhan ekonomi, & defisit fiskal).
* **16 Agustus (Tahunan, menjelang HUT RI 17 Agustus):** **Pidato Kenegaraan & Nota Keuangan RAPBN**—momen strategis tahunan di mana Presiden menetapkan prioritas anggaran tahun berikutnya di hadapan parlemen dan publik.

### 6.2. Lima Fase Dramatik (2024–2034)

| Fase Pemerintahan | Rentang Kalender Riil | Fokus Utama & Dinamika Waktu |
| :--- | :--- | :--- |
| **Fase 0: Transisi Pemilu 2024** | **14 Feb 2024 – 19 Okt 2024** | Pasca-pemungutan suara Pemilu 2024: konsolidasi koalisi, lobi kursi menteri, penyusunan janji & program prioritas awal, serta serah terima dari pemerintahan sebelumnya. |
| **Fase I: Bulan Madu & Konsolidasi** | **20 Okt 2024 – 20 Okt 2026** *(Tahun 1–2)* | Utang budi kepada oligarki dan koalisi mulai ditagih; APBN tahun pertama sebagian terkunci warisan lama; krisis awal menguji ketajaman membaca bias laporan. |
| **Fase II: Ujian Struktural & Friksi** | **21 Okt 2026 – 20 Okt 2028** *(Tahun 3–4)* | Dampak jangka menengah kebijakan mulai terasa; konflik agraria, kartel migas/tambang, dan tekanan *Credibility Debt* memuncak; perang bocoran antarmenteri meningkat. |
| **Fase III: Tahun Politik & Gerbang Pemilu 2029** | **21 Okt 2028 – 20 Okt 2029** *(Tahun 5)* | Frekuensi *Auto-Interrupt* meningkat; koalisi dan media menagih janji kampanye; memuncak pada **Pemilu Periode Kedua (Februari 2029)** dan pelantikan ulang (atau berakhir di periode pertama). |
| **Fase IV: Warisan, Suksesi, & Bebek Lumpuh** | **20 Okt 2029 – 20 Okt 2034** *(Tahun 6–10)* | Fokus bergeser ke warisan sejarah (*legacy*). Pada 2032–2034, frekuensi *slow-walking* meningkat karena birokrasi dan partai mulai menghitung calon penerus pasca-2034. |

---

## 7. Kontrol *Pacing* & Anti-Repetisi (*Event Director Budget*)

Untuk menjamin permainan tidak terasa terlalu lambat ataupun terlalu terburu-buru, **Pengarah Peristiwa (*Event Director*)** mengatur kepadatan **Hari Aktif** menggunakan anggaran waktu per tahun:

* **Kuota Hari Aktif Tahunan:** Sistem menargetkan **10 hingga 14 Hari Aktif per Tahun Kalender** (sekitar **50 – 70 Hari Aktif** untuk satu periode 5 tahun, dan **100 – 140 Hari Aktif** untuk dua periode penuh).
* **Masa Jeda Tenang (*Cooldown Window*):** Setelah pemain menyelesaikan sebuah **Hari Aktif** yang melelahkan, sistem memberikan jarak minimal **7 hingga 15 hari kalender** sebelum memicu *Auto-Interrupt* non-darurat berikutnya, memberi ruang bagi kebijakan yang baru diputuskan untuk mulai bergerak di dalam mesin *Kelindan*.
* **Kepadatan Krisis Dinamis:** Jika negara berada dalam stabilitas tinggi dan tata kelola bersih, hari-hari mengalir lebih tenang dengan fokus pada agenda pembangunan dan diplomasi. Sebaliknya, jika negara dilanda defisit kronis, represi aparat, dan *Credibility Debt* tinggi, krisis beruntun akan mempersempit masa jeda sehingga Presiden merasa benar-benar terkepung oleh keadaan.

---

## 8. Kontrak Teknis & Struktur Data Waktu (`/engine/clock`)

Untuk memudahkan implementasi pada kode mesin simulasi (netral *tech stack*), berikut kontrak struktur data konseptual yang mengatur status waktu:

    TimeState:
      calendar_date: "2025-05-05"      # Format ISO YYYY-MM-DD (kalender Masehi riil, mulai 2024-02-14)
      day_of_week: "SENIN"             # Dihitung otomatis dari kalender Gregorian
      quarter: "Q2"                    # "Q1" (Jan-Mar) | "Q2" (Apr-Jun) | "Q3" (Jul-Sep) | "Q4" (Okt-Des)
      phase: "TERM_1"                  # "TRANSITION_2024" | "TERM_1" | "TERM_2"
      days_since_start: 446            # Integer hari sejak 2024-02-14
      days_in_office: 197              # Integer hari sejak pelantikan 2024-10-20 (negatif saat transisi)
      mode: "ACTIVE_DAY"               # "STRATEGIC_FLOW" | "ACTIVE_DAY"
      flow_speed: 0                    # 0 (Paused), 1 (1x), 2 (2x)
      active_day_state:
        current_block: "SIANG"         # "PAGI" | "SIANG" | "SORE" | "MALAM"
        remaining_au:                  # Disembunyikan dari UI; ditampilkan sebagai 4 Slot Agenda/blok (U-2)
          PAGI: 0
          SIANG: 50
          SORE: 100
          MALAM: 100
        next_day_morning_penalty_au: 0 # Potongan AU untuk Blok Pagi hari kalender berikutnya (U-8)
        overtime_streak: 0             # Jumlah hari aktif berturut-turut menggunakan Blok Malam

    ScheduledPipelineItem:
      id: "rpt_ekonomi_2025_q1"
      type: "QUARTERLY_REPORT"         # "EPISTEMIC_ARRIVAL" | "DOSSIER_DECAY" | "POLICY_EXECUTION" | "QUARTERLY_REPORT" | "INSTITUTIONAL_ANCHOR"
      start_date: "2025-04-01"
      target_date: "2025-05-05"        # Rilis laporan Q1 2025
      assigned_institution: "kementerian_keuangan"
      interrupt_on_complete: true      # Apakah memicu Auto-Interrupt saat target_date tercapai

### Ringkasan Alur *Loop* Utama Mesin Waktu
1. Jika `mode == "STRATEGIC_FLOW"` dan `flow_speed > 0`, mesin memajukan `days_since_start += 1` setiap interval detik (beserta pembaruan `calendar_date`, `quarter`, dan `days_in_office`).
2. Pada setiap `days_since_start += 1`, mesin menjalankan:
   * Pembaruan variabel kausalitas harian (**Design System Kelindan**).
   * Pemrosesan progres antrean di `ScheduledPipelineItem` (**Design System Birokrasi & Epistemik**).
   * Pengecekan kondisi **Aturan Rem Otomatis (*Auto-Interrupt*)**.
3. Jika kondisi *Auto-Interrupt* terpenuhi (atau pemain menekan tombol intervensi), mesin mengubah `mode = "ACTIVE_DAY"`, mereset `remaining_au` (dengan memperhitungkan `next_day_morning_penalty`), dan menyerahkan kendali penuh kepada pemain di meja kerja Presiden.
