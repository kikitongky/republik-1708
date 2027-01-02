# DESIGN SYSTEM HUKUM, APARAT, & INTELIJEN: REPUBLIK 1708

**Jenis Dokumen:** Spesifikasi Sistem Penegakan Hukum, Aparat Keamanan, Intelijen, & HAM (Berbasis Realitas Indonesia)  
**Peran Dokumen:** Menjelaskan secara spesifik struktur kepolisian, militer, intelijen, penegak hukum, dan pengawas; bagaimana Presiden menjadikannya **alat negara** maupun risikonya saat aparat bertindak sebagai **aktor otonom**; serta bagaimana seluruh dinamika tersebut terintegrasi dengan jaringan kausal **Kelindan**.  
**Status:** Draft 0.2 (Konseptual — *Stack-Agnostic*)  
**Integrasi:** [Design_System_Presiden.md](./Design_System_Presiden.md), [Design_System_Waktu.md](./Design_System_Waktu.md), [Design_System_Birokrasi.md](./Design_System_Birokrasi.md), [Design_System_Kelindan.md](./Design_System_Kelindan.md), [Design_System_Media_Informasi.md](./Design_System_Media_Informasi.md), [Design_System_Ekologi_Agraria.md](./Design_System_Ekologi_Agraria.md), [Design_System_Politik.md](./Design_System_Politik.md).

> **Konvensi Penamaan (`ADR-009`):** Lembaga resmi memakai **nama asli** (Polri, TNI, BIN, BSSN, Bakamla, Kejaksaan Agung, MA, MK, PPATK, KPK, Komnas HAM), sedangkan **tokoh/orang hidup di dalamnya memakai nama fiktif**.

---

## 1. Prinsip Dasar: Monopoli Kekerasan Tidak Steril

Di **Republik 1708**, aparat keamanan, intelijen, dan penegak hukum bukan "tombol represi" yang patuh 100% tanpa biaya. Mereka adalah **aktor otonom dengan kepentingan kelembagaan dan faksi internal sendiri** (prinsip *principal–agent problem* dalam `Research_Foundation_Social_Simulation.md`, `ADR-011`):

1. **Warisan Impunitas & Operasi Senyap:** Tiga dekade otoritarianisme menanamkan doktrin operasi tertutup, budaya melindungi korps (*esprit de corps*), dan keengganan tunduk penuh pada pengawasan sipil.
2. **Alat Negara Bermata Dua:** Semakin sering Presiden memakai aparat dan intelijen untuk kepentingan politik pribadi/koalisi, semakin kuat daya tawar mereka di hadapan Presiden—hingga batas ketika Presiden justru tersandera oleh alatnya sendiri.
3. **Erosi Institusional (*Silent Systemic Drift*):** Setiap jalan pintas hukum (*lawfare*, isyarat abu-abu, operasi gelap) meninggalkan residu di dalam mesin: rantai komando mengabur, laporan makin terdistorsi, dan batas antara penegakan hukum dengan kekerasan politik menipis.

---

## 2. Arsitektur Lembaga Aparat, Intelijen, & Penegak Hukum

| Institusi | Mandat Formal | Fungsi Strategis bagi Presiden | Risiko Internal & Bias Khas |
| :--- | :--- | :--- | :--- |
| **Polri** | Keamanan dalam negeri, penyidikan pidana, pengamanan demo & proyek | Penanganan unjuk rasa, penindakan kriminal/mafia, instrumen *lawfare* (mis. UU ITE) | Kekerasan pembubaran aksi, pungli, *mark-up* perkara, rivalitas dengan TNI, serta perlindungan korps atas pelanggaran internal |
| **TNI** *(AD/AL/AU)* | Pertahanan negara, kedaulatan perbatasan, bantuan bencana | Operasi keamanan di wilayah konflik/separatisme, stabilisasi krisis besar, penangkal kudeta | Dorongan masuk ke jabatan/urusan sipil (dwifungsi), eskalasi kekerasan di pedalaman, tekanan anggaran alutsista, faksi internal |
| **BIN** | Intelijen strategis, kontra-intelijen, deteksi dini ancaman | Menembus filter kementerian, memantau lawan politik/oligarki/aktivis, operasi senyap | ***Threat inflation*** (membesar-besarkan ancaman demi anggaran & wewenang), penyadapan ilegal, *gatekeeping* laporan langsung ke Presiden |
| **BSSN** | Keamanan siber nasional & perlindungan infrastruktur digital | Pemantauan serangan siber, pelacakan kebocoran dokumen, dukungan pengawasan ruang digital | Penyalahgunaan wewenang pemantauan warga, kegagalan menahan *leak* dari dalam birokrasi sendiri |
| **Bakamla** | Patroli keamanan & penegakan hukum di laut/ZEE | Menangani kapal ikan asing ilegal & penyelundupan energi/tambang laut | Keterbatasan armada, tumpang tindih kewenangan laut dengan TNI AL & Polri Airud |
| **Kejaksaan Agung, MA, & MK** | Penuntutan, peradilan pidana/perdata, & sengketa konstitusi | Eksekusi hukum korupsi besar, perlindungan hukum kebijakan Presiden, legitimasi sengketa pemilu | Jual-beli perkara, sandera kasus politik, tekanan eksekutif/oligarki, serta putusan yang menghambat reformasi |
| **PPATK** | Intelijen keuangan & pelacakan transaksi mencurigakan | Mengungkap aliran rente migas/tambang, suap elite, & pendanaan politik gelap | Laporan sensitif dapat ditahan, dibocorkan secara selektif, atau dipakai menyandera lawan politik |
| **KPK & Komnas HAM** | Pemberantasan korupsi & penyelidikan pelanggaran HAM | Mekanisme koreksi diri negara; memberi sinyal kredibel bagi publik & mitra internasional | Rentan dilemahkan lewat revisi aturan, seleksi pimpinan, pembatasan anggaran, atau kriminalisasi penyidik |

---

## 3. Dinamika Internal, Faksi, & Rivalitas Antar-Lembaga

Aparat di dalam simulasi tidak bergerak sebagai satu blok tunggal:

1. **Rivalitas Polri vs. TNI:** Berebut porsi anggaran, kewenangan pengamanan proyek strategis/daerah, dan pengaruh di jabatan sipil. Ketika Presiden terlalu memihak salah satu pihak, pihak lain memperlambat eksekusi kebijakan (*slow-walking*) atau membocorkan kelemahan lawannya ke pers.
2. **Perang Bisik Intelijen (BIN vs. Intelijen Kepolisian/Militer):** Laporan keamanan tentang ancaman demo, separatisme, atau konspirasi elite sering **saling bertabrakan**. Pemain harus melakukan triangulasi (*uji silang internal*) karena masing-masing sumber membawa agenda kelembagaan sendiri.
3. **Kesenjangan Loyalitas vs. Kompetensi:** Pimpinan aparat yang loyal secara politik belum tentu kompeten atau bersih (rawan memicu blunder kekerasan yang bocor ke media). Sebaliknya, pimpinan profesional cenderung menolak perintah abu-abu atau *lawfare*.
4. **Inisiatif Sepihak di Lapangan (*Street-Level Discretion*):** Di daerah ekstraksi dan wilayah konflik, komandan lokal (*penguasa kecil*) dapat bertransaksi dengan pengusaha tambang atau menggunakan kekerasan tanpa menunggu izin Istana—terutama saat Presiden sibuk atau menunda berkas.

---

## 4. Mekanik Presiden: Aparat & Intelijen sebagai Alat Negara

Integrasi langsung dengan **Meja Hari Aktif (4 Slot Agenda/Blok, `U-2`)**, pipa kebijakan (`Design_System_Waktu.md`), dan sistem epistemik (`C-6`):

### 4.1. Spektrum Arahan Presiden

| Jenis Arahan | Lembaga Utama | Biaya Waktu | Jeda Eksekusi | Efek Strategis | Risiko & Efek Samping Sistemik |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Pantauan Lapangan Tertutup** | BIN / PPATK / Intelijen Gabungan | 2 Slot (*Eksekutif*) | 2–7 hari | Menembus filter kementerian/Ring 1; mengungkap data akar rumput atau aliran dana gelap | Tetap mengandung bias *threat inflation* & *blind spot* (`ArtifactPublic` ≠ `GroundTruth`) |
| **2. Penegakan Hukum & Audit Sah** | Polri + Kejagung + KPK / PPATK | 4 Slot (*Strategis*) | 15–90 hari | Membersihkan *gatekeeper* migas, mafia pangan, atau konsesi ilegal secara sah | Lambat, memicu perlawanan balik kartel/parlemen, & rawan *slow-walking* jika aparat tersandera |
| **3. Pengamanan Massa & Objek Vital** | Polri *(opsi dukungan TNI)* | 2 Slot (*Eksekutif*) | 1–3 hari | Menjaga proyek strategis, gedung vital, atau meredam demo agar tidak melumpuhkan ibu kota | Salah takar eskalasi memicu bentrokan, korban jiwa, dan viral lintas-platform (X/TikTok/IG) |
| **4. Kriminalisasi Selektif (*Lawfare*)** | Polri + Kejagung + pasal karet/UU ITE | 2 Slot (*Eksekutif*) | 7–30 hari | Menekan aktivis lingkungan, jurnalis, atau *solo dev* gim kritis lewat prosedur hukum formal | *Chilling effect* sementara, gugatan balik LBH, *Streisand Effect*, & erosi legitimasi hukum |
| **5. Isyarat Abu-Abu (*Plausible Deniability*)** | BIN / Pimpinan Polri / TNI | 1–2 Slot | 1–14 hari | Memberi perintah kabur tanpa jejak tertulis (*"pastikan besok kondusif"*) | Bawahan menafsirkan sendiri (rawan melampaui batas); menggerus `chain_of_command_clarity` |
| **6. Operasi Senyap / Koersif Berat** | BIN / Unit Tertutup | 4 Slot (*Strategis*) | 1–7 hari | Intimidasi, penyadapan liar, pembunuhan target, atau penghilangan paksa | Bom waktu kebocoran, skandal HAM domestik/internasional, & utang politik berat ke pelaksana |

### 4.2. Tiga Tuas Kendali Politik Presiden atas Aparat

Selain arahan kasus per kasus, Presiden memengaruhi perilaku lembaga lewat tiga tuas struktural:
1. **Rotasi & Seleksi Pimpinan:** Mengganti Kapolri, Panglima TNI, atau Kepala BIN menentukan arah loyalitas dan standar profesionalisme—tetapi berisiko memicu friksi faksi internal dan penentangan DPR (untuk jabatan yang butuh persetujuan parlemen).
2. **Anggaran, Alutsista, & Proyek:** Menaikkan anggaran/akses proyek meningkatkan kepuasan kelembagaan (`loyalty`) sekaligus menggerus ruang fiskal APBN (pendidikan, kesehatan, subsidi).
3. **Payung Impunitas vs. Akuntabilitas:** Melindungi aparat yang melanggar hukum menjaga loyalitas jangka pendek, namun menaikkan `impunity_level` dan memperbesar peluang pelanggaran berulang. Sebaliknya, menyeret pelaku ke pengadilan memperkuat supremasi hukum tetapi memicu kegelisahan dan perlawanan senyap di dalam korps.

### 4.3. Aturan Epistemik & *Zero-HUD*

* Semua laporan BIN, Polri, TNI, PPATK, KPK, dan Komnas HAM melewati **pipa kanonik 5 tahap (`C-6`)**.
* Antarmuka pemain **tidak pernah** menampilkan skor `loyalty`, `threat_inflation`, atau `covert_op_exposure_risk`. Pemain hanya melihat gejala: nada laporan yang terlalu panik, kontradiksi antar-surat lembaga, kebocoran ke media, atau desakan anggaran berulang.
* Setiap operasi gelap tercatat secara permanen di *event log* internal (`hidden`) dan dapat muncul kembali bertahun-tahun kemudian sebagai bocoran pers, penyelidikan Komnas HAM, atau arsip *Diegetic Legacy Ending*.

---

## 5. Integrasi Penuh dengan *Kelindan*

Aparat dan intelijen bukan subsistem terpisah—mereka terikat langsung pada jaringan kausal **Kelindan** ([Design_System_Kelindan.md](./Design_System_Kelindan.md)).

### 5.1. Koneksi ke Lima Rantai Domino Utama

| Rantai *Kelindan* | Peran Aparat & Intelijen dalam Rantai | Jalur Efek Domino |
| :--- | :--- | :--- |
| **Rantai I** *(Geopolitik & Rente Migas → Dapur Warga)* | **PPATK**, **Kejagung**, & **KPK** dapat membongkar *mark-up* impor migas; **Polri/TNI** menjaga distribusi BBM & pangan saat kelangkaan; **Bakamla** menekan penyelundupan/pencurian ZEE. | Membongkar kartel memicu sabotase pasokan jangka pendek & lobi pengamanan dari faksi berkepentingan; salah kelola distribusi memicu kerusuhan pasar & kenaikan biaya logistik. |
| **Rantai II** *(Konsesi Tambang, Bilateral, & Harga Nyawa)* | **Polri/TNI** lokal sering mengamankan lahan konsesi atas nama proyek strategis; **Polri/Kejagung** bisa menjerat aktivis lingkungan via *lawfare* walau ada perlindungan formal. | Kriminalisasi warga adat/aktivis → pendampingan **LBH** & investigasi **Komnas HAM** → tekanan media/NGO internasional → risiko boikot/hambatan perdagangan bilateral. |
| **Rantai III** *(Kabut Epistemik & Kekosongan Kekuasaan)* | **BIN** & intelijen lain berfungsi sebagai mata Presiden sekaligus penyaring bias; kekosongan arahan di meja Presiden diisi inisiatif sepihak komandan lapangan. | *Threat inflation* BIN → Presiden salah prioritas slot agenda → krisis nyata (ekonomi/bencana) membusuk (*dossier decay*) → kebocoran aktivitas santai Presiden memperparah krisis. |
| **Rantai IV** *(Pidato Modular, *Credibility Debt*, & Perang Persepsi)* | Penyadapan, intimidasi jurnalis, atau penjemputan paksa *solo dev* memengaruhi ruang pers & 5 medsos (X, TikTok, IG, Threads, YT). | Represi informasi → *chilling effect* sementara → **efek bumerang/Streisand** → *Credibility Debt* melonjak → publik makin tak percaya klaim resmi & beralih ke **Kabinet Bayangan**. |
| **Rantai V** *(Kooptasi Lembaga, Konflik Wilayah, & Geopolitik)* | **TNI/Polri** menjadi ujung tombak operasi di wilayah konflik/separatisme; **KPK/MA/MK/Kejagung** menjadi medan tarik-menarik independensi vs kooptasi. | Operasi militer represif → pengungsian & laporan HAM global → rusaknya posisi diplomasi *non-blok*; melemahnya loyalitas TNI/Polri saat krisis legitimasi membuka jalur **kudeta** atau **impeachment**. |

### 5.2. Lingkaran Umpan Balik Keamanan (*Security Feedback Loops*)

Terhubung langsung dengan tiga lingkaran utama di `Design_System_Kelindan.md`:

1. **Jerat Ketergantungan Koersif (*Coercive Dependency Loop* — memperkuat *Authoritarian Spiral*):**
   - Presiden memakai aparat/intelijen untuk mengamankan politik → aparat memperoleh daya tawar & impunitas → aparat menuntut anggaran/kursi/perlindungan lebih besar → Presiden makin bergantung pada mereka untuk menghadapi kemarahan publik → jika suatu saat Presiden menolak tuntutan, loyalitas runtuh (risiko pembangkangan atau kudeta).
2. **Kebutaan Epistemik (*Threat Inflation Loop* — memperburuk *Authoritarian Spiral*):**
   - Presiden terlalu mengandalkan BIN → BIN melebih-lebihkan ancaman demi anggaran → Presiden mengambil langkah koersif berlebih → warga & birokrat takut melapor jujur (*ABS*) → kualitas informasi yang sampai ke Istana anjlok → krisis meledak tanpa peringatan memadai.
3. **Bumerang Impunitas & Sosial (*Social Learning Backlash* — memicu *Accumulation of Vulnerability*):**
   - Represi/*lawfare* memicu *chilling effect* jangka pendek (demo mereda) → di balik layar, kemarahan laten dan solidaritas masyarakat sipil (**Kabinet Bayangan**, **LBH**, **ICW**) menguat melalui *social learning* → ketika bertemu guncangan biaya hidup (beras, BBM, UKT), ledakan sosial menjadi jauh lebih besar (*People Power*).

> **Catatan Kontra-Skenario (*Reformist Tightrope*):** Memperkuat independensi KPK, Komnas HAM, dan supremasi hukum memperkecil risiko bumerang di jangka panjang, namun dalam jangka pendek memicu resistensi keras dari faksi aparat, oligarki, dan koalisi yang kehilangan perlindungan impunitas.

### 5.3. Jeda Dampak Kausal (*Causal Delay*)

| Skala Waktu | Contoh Dampak Aparat & Intelijen dalam Mesin |
| :--- | :--- |
| **Cepat (0–7 hari)** | Pembubaran aksi, lonjakan sentimen medsos akibat video kekerasan, *chilling effect* sementara, gangguan distribusi |
| **Menengah (15–120 hari)** | Proses hukum/*lawfare*, rotasi pimpinan & penyesuaian faksi internal, kebocoran investigasi pers/Komnas HAM, reaksi diplomatik awal |
| **Panjang (6–24 bulan)** | Pergeseran budaya impunitas, perubahan loyalitas struktural Polri/TNI, eskalasi atau meredanya konflik wilayah |
| **Sangat Panjang (2–10 tahun)** | Normalisasi dwifungsi militer, trauma kolektif & utang HAM generasi berikutnya, serta warisan di *Diegetic Legacy Ending* |

---

## 6. Konflik Wilayah & Separatisme (Analog Papua & Aceh)

* **Akar Struktural:** Akumulasi ketimpangan pembangunan, eksploitasi SDA, luka operasi militer masa lalu, dan rasisme struktural.
* **Dilema Pendekatan:**
  * *Operasi Keamanan/Militer (TNI/Polri):* Menekan insiden bersenjata jangka pendek, namun berisiko memicu kontak senjata baru, pengungsian warga sipil, trauma kolektif, dan kritik tajam PBB/Komnas HAM.
  * *Dialog Politik & Pemerataan:* Membutuhkan waktu panjang, kesabaran birokrasi, dan rentan ditentang faksi keamanan garis keras di dalam negeri maupun kelompok bersenjata lokal.

---

## 7. Utang Sejarah HAM Masa Lalu

Kasus pelanggaran HAM berat masa lalu (1965, Petrus, Tanjung Priok, Talangsari, DOM Aceh, penculikan aktivis 1997–1998, Trisakti/Semanggi/Mei 98, Sampit/Poso/Ambon, Wamena/Wasior/Paniai, Munir) tetap terbuka di memori kolektif korban, aktivis, dan dunia internasional. Menunda atau mengabaikannya terus menjadi amunisi kritik di **Dasbor Kabinet Bayangan** dan forum internasional; membukanya memicu perlawanan keras dari elite militer/politik warisan rezim lama.

> Rincian mekanik trauma antar-generasi, eksploitasi *"hantu masa lalu"*, dan integrasi *Kelindan*-nya berada di [Design_System_HAM_Trauma_Kolektif.md](./Design_System_HAM_Trauma_Kolektif.md).

---

## 8. Variabel *Ground Truth* Konseptual (`hidden`, Untuk Dirinci di `05_Spesifikasi/`)

Seluruh variabel di bawah bersifat **tertutup dari UI pemain** (`ADR-002` / `ADR-004`):

* **Integritas & Impunitas:** `rule_of_law_integrity`, `impunity_level`, `chain_of_command_clarity`
* **Loyalitas & Rivalitas Aparat:** `police_loyalty`, `military_loyalty`, `intelligence_loyalty`, `polri_tni_rivalry`, `apparatus_leverage_on_president`
* **Intelijen & Operasi:** `intel_threat_inflation_bias`, `intel_collection_coverage`, `lawfare_intensity`, `covert_op_exposure_risk`, `coercive_debt` (akumulasi jejak operasi gelap yang dapat bocor)
* **Pengawasan & Konflik:** `kpk_autonomy`, `komnasham_autonomy`, `regional_insurgency_tension` (per wilayah), `unresolved_ham_pressure` (domestik & internasional)
