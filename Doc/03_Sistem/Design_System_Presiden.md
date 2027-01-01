# DESIGN SYSTEM: SIMULATOR PRESIDEN REPUBLIK 1708

**Proyek:** Simulator Presiden Republik 1708  
**Jenis Dokumen:** Spesifikasi Mekanika Kepresidenan & Arsitektur Pengalaman Pemain (*Presidency Mechanics & Institutional Design System*)  
**Peran Dokumen:** Panduan konseptual dan arsitektural bagi pengembang mesin simulasi, perancang antarmuka, penulis skenario, dan kontributor *open-source*. Dokumen ini menjelaskan bagaimana pemain mengalami dan menjalankan kekuasaan dari kursi Presiden, serta terhubung langsung dengan **Design System Kelindan** yang mengatur jaringan sebab-akibat negara di balik layar.  
**Sifat Proyek:** Open-Source / Gotong Royong  
**Status:** Spesifikasi Konseptual Terkonsolidasi (Siap Diterjemahkan ke Skema Teknis)

---

## 0. Fondasi Utama: Simulasi Negara Melalui Perspektif Presiden

**Republik 1708** bukan sekadar simulator pengambilan keputusan Presiden, melainkan **simulator negara yang dialami melalui perspektif dan keterbatasan seorang Presiden**.

Jika yang disimulasikan hanya keputusan Presiden, dunia akan menunggu pemain: menteri baru bergerak ketika diperintah, oligarki baru bertransaksi ketika diajak bernegosiasi, dan masyarakat baru bereaksi ketika kebijakan terbit. Sebaliknya, ketika yang disimulasikan adalah negara:
* Oligarki tetap bertransaksi ketika Presiden tidur.
* Menteri dan birokrasi tetap melindungi kepentingannya ketika Presiden sibuk.
* Pemerintah daerah dan aparat mengambil keputusan sepihak ketika pusat tidak hadir.
* Masyarakat membangun solidaritas dan beradaptasi tanpa menunggu instruksi.
* Krisis global mengubah keadaan domestik tanpa persetujuan siapa pun.
* Kebijakan Presiden menghasilkan konsekuensi yang bahkan tidak dipahami oleh Presiden sendiri.

Seluruh rancangan dalam dokumen ini tunduk pada **tiga hukum permanen**:
1. **Negara tidak berhenti bergerak ketika Presiden tidak bertindak.**
2. **Presiden tidak pernah memiliki informasi sempurna tentang negara yang dipimpinnya.**
3. **Kekuasaan Presiden tidak identik dengan kemampuan Presiden mengendalikan seluruh konsekuensi tindakannya.**

---

## 1. Posisi Pemain & Paradigma *Zero-HUD*

Pemain langsung menduduki kursi Presiden terpilih di masa kini—mewarisi struktur pasca-kolonial (79 tahun merdeka sejak 1945), trauma otoritarianisme panjang, dan demokrasi transaksional yang dikuasai kartel politik. Permainan ini menolak pendekatan *god-view* yang menyederhanakan negara menjadi kumpulan angka yang bisa dioptimalkan.

### 1.1. Pemisahan State Internal & Representasi Diegetik
Prinsip *Zero-HUD* bukan berarti mesin simulasi tidak memiliki statistik. Mesin tetap menghitung variabel tersembunyi secara presisi, tetapi memisahkan secara mutlak dua lapisan berikut:

| Lapisan | Sifat & Fungsi | Visibilitas |
| :--- | :--- | :--- |
| **State Internal (*Ground Truth*)** | Variabel numerik, stok (*stocks*), ambang batas, dan parameter aktor yang digunakan mesin untuk menghitung kondisi riil negara. | **Tertutup bagi pemain.** Dapat diakses pengembang melalui *debugging & inspection tools* untuk pengujian keseimbangan simulasi. |
| **Representasi Diegetik (*Witness Layer*)** | Memo laporan, transkrip rapat, draf RUU, rilis lembaga survei, percakapan media sosial, berita pers, dan gelombang aksi warga. | **Terbuka bagi pemain.** Satu-satunya jendela pemain untuk menafsirkan keadaan negara. |

### 1.2. Aturan Fundamental Informasi
> *"Tidak ada satu pun instrumen informasi yang memberikan gambaran utuh mengenai keadaan negara. Setiap sumber memiliki cakupan, kepentingan, keterbatasan, dan kemungkinan kesalahan."*

* **Tanpa Bar Psikologis & Moralitas:** Layar permainan tidak menampilkan bar stres, bar fokus, maupun indikator moral hitam-putih. Tekanan kognitif dialami langsung di kepala pemain ketika harus menyaring laporan yang saling bertabrakan di tengah keterbatasan waktu.
* **Tanpa Bar Kepuasan Publik Langsung:** Tidak ada persentase elektabilitas atau stabilitas nasional yang selalu terpampang. Suhu publik hanya terbaca melalui rilis **lembaga survei** (yang memiliki beragam metodologi dan afiliasi kepentingan), dinamika **media sosial**, laporan tandingan **Kabinet Bayangan**, serta perubahan perilaku warga di lapangan.

### 1.3. Fase Inisiasi (Hari-Hari Pertama di Istana)
Pemain naik ke tampuk kekuasaan sebagai hasil kompromi tiga penyokong utama yang sejak hari pertama langsung menagih imbalan: **oligarki pemodal**, **partai koalisi**, dan **masyarakat pemilih**. Sebelum siklus harian berjalan, pemain menetapkan tiga konfigurasi awal:
1. **Penamaan Kabinet:** Identitas resmi pemerintahan yang melekat pada seluruh kop dokumen negara, tajuk berita, dan arsip sejarah akhir permainan.
2. **Pemilihan Janji Kampanye Utama:** Komitmen politik prioritas (misalnya keterjangkauan pangan dan energi, penuntasan pelanggaran HAM masa lalu, pemberantasan rente migas, atau pemerataan pembangunan) yang otomatis dicatat ke dalam **Dasbor Pelacak Janji Publik** milik **Kabinet Bayangan**.
3. **Penentuan Program Awal Pemerintahan:** Fokus alokasi kebijakan tahun pertama yang seketika memicu respons menteri teknis, pelaku pasar, parlemen, dan masyarakat sipil.

---

## 2. Ekonomi Perhatian & Manajemen Waktu (*Attention Economy*)

Kekuasaan eksekutif Presiden adalah yang tertinggi di negara, tetapi kapasitas perhatian dan waktunya terbatas. Mengurus satu persoalan secara mendalam selalu berarti membiarkan persoalan lain berkembang tanpa pengawasan langsung.

### 2.1. Siklus Empat Blok Harian & Tiga Tingkat Biaya Tindakan
Setiap hari pemerintahan dibagi ke dalam **4 Blok Waktu** (**Pagi**, **Siang**, **Sore**, dan **Malam**). Agar permainan tidak terasa kaku seperti giliran papan catur, tindakan tidak selalu memakan satu blok penuh, melainkan terbagi ke dalam **tiga tingkat kapasitas waktu**:

| Tingkat Tindakan | Contoh Aktivitas di Meja Kerja | Biaya Kapasitas Waktu |
| :--- | :--- | :--- |
| **Tindakan Administratif** | Membaca ringkasan sekretaris, menandatangani surat rutin, menyetujui agenda seremonial | **Rendah** (Parsial blok; beberapa tindakan dapat dilakukan dalam satu blok) |
| **Tindakan Eksekutif** | Memanggil menteri, memimpin rapat terbatas, meminta laporan pendalaman, menyampaikan pernyataan pers | **Sedang** (Mengonsumsi sebagian besar hingga satu blok waktu) |
| **Tindakan Strategis** | Negosiasi koalisi atau oligarki, membedah audit khusus, merakit pidato kenegaraan, menangani krisis wilayah | **Tinggi** (Memakan satu hingga beberapa blok waktu) |

* **Konsekuensi Lembur Jam Malam (`U-8`):** Pemain dapat menggunakan **Blok Malam** untuk membaca dokumen mentah atau menyusun draf pidato sendirian. Penggunaan blok malam secara organik memangkas kapasitas slot agenda pada **Blok Pagi hari kalender berikutnya** sebesar 1:1 tanpa memerlukan bar kelelahan buatan. Jika hari kalender berikutnya berjalan dalam *Arus Kalender*, disposisi rutin hari itu ditangani oleh Sekretariat sesuai kepentingannya sendiri dan tercatat di Arsip.

### 2.2. Skala Waktu 2024–2034: Hari Aktif vs. Hari Simulasi Otomatis
Perjalanan sejak **Pemilu 2024 (14 Februari 2024)** hingga akhir batas dua periode (**20 Oktober 2034**) mengikuti **kalender Masehi riil** (365/366 hari per tahun, dengan siklus laporan ekonomi **Q1–Q4** sesuai `Design_System_Waktu.md`). Untuk mencegah repetisi tanpa menghilangkan kedalaman simulasi harian:
* **Hari Simulasi Otomatis (Hari Reguler):** Pemerintahan berjalan secara otomatis berdasarkan kebijakan dan arahan yang sedang berlaku. Pemain menerima ringkasan perkembangan berkala dan dapat sewaktu-waktu menghentikan percepatan waktu apabila melihat sinyal anomali yang perlu diintervensi.
* **Hari Aktif (Hari Krisis & Keputusan Strategis):** Ketika krisis meledak, jadwal negosiasi besar tiba, pembahasan RUU memasuki tahap kritis, atau Presiden memilih melakukan intervensi langsung, simulasi beralih ke mode rincian **4 Blok Harian** secara penuh.

### 2.3. Triangulasi Epistemik (Bukan Tangga Kebenaran Sederhana)
Laporan mentah tidak otomatis berarti kebenaran utuh. Dokumen kontrak bisa asli tetapi konteks lapangannya hilang; audit keuangan bisa akurat secara administratif tetapi gagal menangkap intimidasi warga; verifikasi lapangan bisa konkret tetapi hanya mewakili satu lokasi. Oleh karena itu, setiap sumber dirancang memiliki kelebihan dan keterbatasan spesifik yang menuntut **triangulasi**:

| Sumber Informasi | Kelebihan Utama | Keterbatasan & Potensi Bias |
| :--- | :--- | :--- |
| **Sekretaris Kabinet** | Cepat, ringkas, merangkum isu lintas sektor | Bias lingkaran dalam (*Ring 1*); cenderung menyaring masalah yang merugikan kroni |
| **Menteri Teknis** | Detail sektoral, data administratif kementerian | Bias institusional; cenderung memperindah capaian dan menyalahkan faktor eksternal |
| **Badan Intelijen** | Mampu membaca jaringan aktor dan ancaman tersembunyi | Bias kepentingan keamanan (*threat inflation*) demi memperluas wewenang dan anggaran |
| **Audit Khusus** | Bukti administratif dan aliran keuangan yang terukur | Tidak menangkap dinamika sosial, tekanan psikologis, maupun dampak ekologis warga |
| **Sumber Independen** *(ICW, LBH, Akademisi)* | Perspektif alternatif di luar narasi resmi negara | Cakupan data terbatas dan memiliki kerangka kepentingan advokasi masing-masing |
| **Verifikasi Lapangan** | Gambaran konkret mengenai realitas di lokasi kejadian | Sangat mahal biaya waktu dan belum tentu mewakili kondisi nasional |

### 2.4. Pembusukan Berkas & Pengabaian Aktif (*Active Negligence*)
* **Dinamika Berkas Tertunda:** Berkas yang tidak dibuka tidak membeku. Seiring waktu berjalan, masalah yang didiamkan dapat mengalami pembusukan (*dossier decay*) dan bereskalasi menjadi krisis terbuka, ditangani secara sepihak oleh aktor daerah, atau dalam kondisi tertentu mereda secara mandiri.
* **Pengabaian Aktif & Kontras Ruang Privat:** Selain menunda berkas, Presiden memiliki opsi aktivitas privat yang remeh maupun satir untuk membakar kapasitas waktu—misalnya saat masuk laporan banjir bandang yang menewaskan warga, kebakaran hutan, atau konflik tambang granit, pemain dapat memilih opsi *"ke kamar mandi dan mencukur bulu"*, *"memberi makan ikan di kolam istana"*, atau *"tidur siang"*.
  * Pilihan ini menjadi cermin satir atas jarak antara kenyamanan istana dan penderitaan rakyat.
  * Kekosongan arahan memberi ruang bagi menteri dan **penguasa kecil** di daerah untuk bertindak mengikuti watak masing-masing.
  * Log aktivitas privat istana tersimpan secara diam-diam; apabila bocor ke media sosial atau **Kabinet Bayangan**, hal tersebut memicu krisis empati publik yang tajam.

---

## 3. Meja Kerja & Matriks Aksi Eksekutif

Setiap instruksi Presiden harus melewati filter kewenangan formal, kapasitas birokrasi, dan kepentingan pelaksana. Presiden tidak cukup hanya memilih "setuju" atau "tolak", melainkan menentukan **metode intervensi** beserta risiko implementasinya:

| Kategori Aksi | Opsi Manuver Presiden | Risiko Implementasi & Dinamika Birokrasi |
| :--- | :--- | :--- |
| **1. Tata Kelola Kabinet** | • Perintahkan menteri mengeksekusi langsung<br>• Minta laporan pendalaman tambahan<br>• Ambil alih koordinasi oleh Presiden<br>• Evaluasi / *reshuffle* menteri | Menteri memiliki sikap dan jaringan politik sendiri; instruksi dapat dilaksanakan setengah hati, dibelokkan untuk proyek kroni, atau dibantah secara terbuka. *Reshuffle* menteri berlatar partai/oligarki berisiko memecah koalisi. |
| **2. Pengerahan Intelijen** | • Minta pantauan lapangan tertutup<br>• Beri isyarat abu-abu (*plausible deniability*)<br>• Otorisasi operasi senyap / tertutup | Pantauan memperkaya data akar rumput; isyarat abu-abu memberi ruang bagi kepala intelijen bertindak melampaui batas hukum tanpa perintah tertulis; operasi tertutup berisiko bocor dan merusak rantai komando. |
| **3. Konsultasi Eksternal** | • Panggil akademisi / pejabat teknis independen<br>• Undang aktivis / perwakilan warga terdampak<br>• Konsultasi pemodal / konsultan politis | Akademisi memberi proyeksi jangka panjang yang sering tidak populer; aktivis mengungkap dampak meja makan (harga beras, pembalut, SPP, lahan); konsultan politis menawarkan solusi instan yang menguntungkan elit. |
| **4. Uji Silang Internal** | • Pertemukan dua atau lebih lembaga dalam satu meja | Menghadapkan menteri teknis, kepala intelijen, dan penegak hukum untuk menguji kontradiksi data serta mendeteksi siapa yang menutupi fakta. |
| **5. Manuver Politik & Hukum** | • Kompromi kebijakan & pembagian proyek<br>• Tekanan politik / dorongan audit penegak hukum<br>• Gantung keputusan (*strategic delay*) | Kompromi menjaga stabilitas koalisi namun memperbesar beban rente; tekanan audit dapat memaksa lawan melunak atau justru memicu perlawanan balik dari institusi hukum. |

---

## 4. Sistem Pidato Modular & Ruang Publik

> Rincian panggung/venue, nuansa diksi, *framing* pers, salah tafsir publik, debat pakar, dan respon pasca-pidato berada di [Design_System_Pidato_Komunikasi.md](./Design_System_Pidato_Komunikasi.md).

Komunikasi Presiden bukan sekadar teks naratif, melainkan intervensi langsung terhadap ekspektasi publik, redaksi media, jaringan digital, dan pasar.

### 4.1. Perakitan Pidato Kenegaraan
Pemain merakit pidato dari lima komponen modular:
1. **Topik Utama:** Isu yang diangkat (pangan, energi, tambang, pendidikan, keamanan wilayah, atau pembangunan).
2. **Nada Retorika:** Pendekatan komunikasi (empatik, teknokratis, nasionalis-defensif, populis, atau menyalahkan pihak luar).
3. **Klaim Data:** Pernyataan keadaan faktual (jujur sesuai data, selektif, atau memoles realitas).
4. **Janji Kebijakan:** Komitmen tindakan konkret yang akan dikejar pemerintah.
5. **Sasaran Audiens:** Kelompok masyarakat atau pelaku pasar yang menjadi target utama pesan.

### 4.2. Taksonomi *Credibility Debt* (Utang Kredibilitas)
Kredibilitas merupakan akumulasi penilaian publik terhadap keselarasan antara ucapan, tindakan, dan realitas. Utang kredibilitas tidak hanya lahir dari kebohongan faktual, melainkan terbagi menjadi **enam jenis kegagalan komunikasi**:

| Bentuk Kegagalan | Contoh dalam Permainan | Dampak Spesifik |
| :--- | :--- | :--- |
| **1. Kebohongan Faktual** | Menyatakan harga beras dan kebutuhan pokok turun padahal di pasar terus naik | Menghancurkan kepercayaan kelompok kritis dan media investigasi |
| **2. Janji Tidak Terpenuhi** | Berjanji menuntaskan pelanggaran HAM atau memberantas mafia migas tanpa kemajuan nyata | Dicatat dan ditagih terus-menerus di **Dasbor Pelacak Janji Kabinet Bayangan** |
| **3. Ketidakmampuan** | Menyampaikan target tulus namun pemerintah gagal mengeksekusinya di lapangan | Menggerus citra kompetensi di mata pelaku pasar dan kelas menengah |
| **4. Inkonsistensi** | Sikap dan pernyataan Presiden berubah-ubah mengikuti tekanan oligarki atau partai | Menimbulkan sinisme politik dan melemahkan wibawa kepemimpinan |
| **5. Penghindaran** | Membicarakan proyek infrastruktur megah saat publik menuntut penjelasan atas tragedi kemanusiaan | Memicu kemarahan korban, aktivis, dan kalangan terpelajar |
| **6. Ketidakpekaan** | Pernyataan yang secara statistik benar namun abai terhadap penderitaan warga di lapangan | Memperlebar jarak emosional antara Istana dan masyarakat luas |

* **Dampak Tersegmentasi & Pemulihan:** Setiap segmen masyarakat merespons *Credibility Debt* secara berbeda. Pendukung loyal mungkin tetap bertahan meski ada bukti kebohongan, investor lebih memedulikan kepastian regulasi dibanding retorika moral, sedangkan warga terdampak langsung menilai dari isi piring mereka. Transparansi, pengakuan kesalahan, dan tindakan korektif dapat memulihkan sebagian kepercayaan secara bertahap.

### 4.3. Dinamika Media Sosial, Perilaku Informasi, & Kontrol Pers
Perilaku masyarakat dalam menyerap informasi tidak ditentukan secara kaku oleh kelas sosial semata, melainkan oleh kombinasi **akses internet dan literasi digital**, **pengalaman langsung terhadap kebijakan**, **identitas kelompok**, **jaringan tokoh lokal**, **intensitas paparan propaganda**, dan **tingkat kepercayaan terhadap media**.

* **Spektrum Pengelolaan Narasi & 5 Platform Media Sosial:** Menghadapi tekanan opini di **X, TikTok, Instagram, Threads, dan YouTube** (lihat rincian karakter platform & rantai amplifikasi lintas-platform di `Design_System_Media_Informasi.md`), Presiden dapat mengerahkan narasi resmi istana, menggerakkan jaringan **buzzer** untuk mengaburkan isu, **"membeli" pers** lewat belanja iklan negara/akuisisi konglomerat, melakukan *gatekeeping* akses liputan istana, menekan redaksi dengan tuntutan UU ITE/teror, hingga melakukan pembredelan pers. Setiap upaya kontrol informasi memiliki efek bumerang epistemik: semakin keras pers dibungkam atau dibeli, semakin miskin informasi jujur yang dapat dibaca oleh Presiden sendiri.
* **Skenario Meta — *The Open-Source Solo Dev*:** Di tengah pemerintahan, seorang pengembang gim tunggal merilis gim *open-source* simulator presiden yang membedah cara kerja mafia migas, oligarki, dan kekuasaan sehingga meningkatkan kesadaran kritis warga. Respons Presiden (memblokir gim, memuji di depan publik sambil menjegal di belakang layar, mengirim intel, hingga menjemput paksa pengembang dengan polisi bersenjata) tidak memicu satu hasil pasti—dampaknya bergantung pada kapasitas aparat, jaringan komunitas digital yang sudah terbentuk, perhatian media, serta tingkat kepercayaan publik saat peristiwa terjadi.

---

## 5. Institusi Negara, Otonomi Kelembagaan, & Instrumen Koersif

Dalam negara demokrasi konstitusional, Presiden adalah aktor paling berpengaruh, tetapi bukan pemilik tunggal seluruh institusi negara.

### 5.1. Tiga Lapisan Kekuasaan Institusi
Setiap institusi negara (**DPR**, **Yudikatif**, **KPK**, **Komnas HAM**, **Birokrasi Kementerian**, **Kepolisian**, **Militer**, dan **Intelijen**) dimodelkan melalui **tiga lapisan** yang menentukan apakah instruksi Presiden berjalan mulus, melambat, atau dibelokkan:

1. **Kewenangan Formal:** Batas tindakan yang secara konstitusional dan hukum diperbolehkan bagi Presiden maupun institusi tersebut.
2. **Pengaruh Politik:** Seberapa besar daya tawar informal Presiden terhadap institusi tersebut (melalui dukungan koalisi parlemen, seleksi pimpinan, anggaran, maupun tekanan politik).
3. **Otonomi Aktual:** Kapasitas internal institusi untuk menolak, memperlambat melalui prosedur teknis, menafsirkan ulang perintah, atau membocorkan penyimpangan ke publik.

Dengan struktur ini, keinginan Presiden untuk melemahkan **KPK** atau mengondisikan **Yudikatif** tidak terjadi lewat satu tombol perintah, melainkan melalui proses politik yang panjang, mahal, dan penuh risiko perlawanan balik.

### 5.2. Masyarakat Sipil & Kekuatan Jalanan
* **Kabinet Bayangan, ICW, LBH, & Komnas HAM:** Bergerak secara otonom mengaudit anggaran, membongkar rente impor migas dan konsesi tambang, mendampingi korban penggusuran, serta menyelidiki dugaan pelanggaran HAM. Presiden dapat merangkul temuan mereka untuk mereformasi negara, mengabaikannya, atau mengkooptasi tokoh-tokohnya.
* **Ormas (Organisasi Kemasyarakatan):** Kelompok massa yang dapat dirangkul melalui pembagian proyek atau pengelolaan keamanan lokal untuk menghadapi aksi demonstrasi, tetapi berisiko menciptakan konflik horizontal dan berbalik menekan pemerintah apabila pasokan rente terhenti.

### 5.3. Spektrum Koersif & Erosi Kelembagaan
Kekuasaan koersif negara mencakup penegakan hukum yang sah, wilayah abu-abu hukum, hingga pelanggaran berat:
* **Kriminalisasi Hukum (*Lawfare*):** Menggunakan pasal-pasal multitafsir (pencemaran nama baik, penghasutan, atau UU ITE) untuk menjerat aktivis lingkungan yang menolak proyek tambang, meskipun secara formal undang-undang lingkungan hidup memberikan ilusi jaminan perlindungan hukum bagi pejuang lingkungan.
* **Operasi Intelijen & Pelanggaran Berat:** Penggunaan aparat untuk penyadapan ilegal, intimidasi, pembunuhan aktivis kritis, atau penghilangan paksa. Dalam simulasi ini, penggunaan cara-cara gelap tidak hanya memicu risiko skandal bila terbongkar, tetapi secara perlahan **merusak struktur negara dari dalam**:
  * Aparat belajar bahwa pelanggaran hukum ditoleransi demi stabilitas.
  * Rantai komando menjadi kabur dan sulit diawasi oleh Presiden sendiri.
  * Pejabat lapangan mulai menyembunyikan tindakan brutal mereka dari Istana.
  * Kepercayaan warga terhadap proses hukum runtuh, sementara korban dan keluarga membangun jaringan advokasi jangka panjang yang sewaktu-waktu dapat membuka bukti saat terjadi pergeseran politik atau tekanan internasional.
* **Konflik Wilayah & Pengerahan Militer:** Di wilayah pedalaman yang menyimpan ketimpangan pembangunan kronis dan rasisme struktural (analog Aceh dan Papua), ketidakpuasan dapat berkembang menjadi gerakan separatisme bersenjata. Pengerahan pasukan militer (TNI) dapat menekan gejolak sesaat, tetapi berisiko memperpanjang lingkaran kekerasan dan melemahkan posisi diplomasi *non-blok* negara.

---

## 6. Siklus Dua Periode, Politik Suksesi, & *Diegetic Legacy Ending*

### 6.1. Dinamika 10 Tahun Pemerintahan
* **Periode Pertama (Tahun 1 – Tahun 5):** Fase konsolidasi kekuasaan di tengah tarik-menarik utang budi kepada oligarki, tuntutan partai koalisi, dan ekspektasi pemilih.
* **Gerbang Pemilu Periode Kedua (Akhir Tahun ke-5):** Mesin mengevaluasi akumulasi sentimen riil tiap segmen masyarakat, kapasitas logistik politik, serta beban *Credibility Debt*. Jika kalah, pemerintahan berakhir di Tahun ke-5; jika menang, pemain memasuki **Periode Kedua (Tahun 6 – Tahun 10)**.
* **Periode Kedua — Suksesi & Politik Pascakepemimpinan:** Berkurangnya beban elektoral tidak berarti hilangnya tekanan politik. Pada periode kedua, fokus konflik bergeser menuju **pertanyaan tentang warisan dan siapa yang akan berkuasa setelah Presiden lengser**:
  * Partai koalisi dan oligarki mulai menghitung ulang kesetiaan dan mendekati calon penerus potensial.
  * Menteri-menteri ambisius membangun basis kekuatan politik sendiri di luar kendali Presiden.
  * Aparat dan birokrasi mulai bersikap hati-hati atau mengamankan posisi menjelang pergantian rezim.
  * Sekutu lama yang merasa terancam dapat membocorkan dokumen rahasia atau mengorbankan rekan koalisi demi menyelamatkan reputasi pascakepemimpinan.

### 6.2. Kejatuhan Prematur (*Early Termination*)
Pemerintahan dapat runtuh sebelum masa jabatan usai apabila interaksi variabel sosial, ekonomi, dan politik menembus titik balik kritis:
* **Gerakan Revolusi Masyarakat (*People Power*):** Pertemuan antara krisis biaya hidup sehari-hari (harga beras, pembalut, rokok, SPP) dengan kemarahan luas akibat represi aparat yang melumpuhkan pusat pemerintahan.
* **Pemakzulan Konstitusional (*Impeachment*):** Pecahnya koalisi parlemen yang bersatu dengan lembaga yudikatif akibat pelanggaran konstitusi atau skandal operasi gelap yang terbukti.
* **Kudeta:** Hilangnya loyalitas faksi bersenjata dan pemodal secara bersamaan di tengah krisis legitimasi nasional.
* **Kolaps Fiskal & Ekonomi:** Gagal bayar utang negara akibat defisit kronis, kebocoran rente, dan terhentinya pasokan impor energi maupun pangan.
* **Percobaan / Ancaman Pembunuhan (*Asasinasi*):** Puncak risiko keamanan fisik (`physical_threat_risk`, [Design_System_Lingkar_Istana.md](./Design_System_Lingkar_Istana.md)) ketika Presiden membuat terlalu banyak musuh mematikan sementara pengamanan **Paspampres** melemah atau disusupi.

> Lihat gambaran lengkap taruhan hidup perpolitikan & spektrum relasi (*dipatuhi, ditakuti, dihormati, dijauhi, dimusuhi, hingga kombinasinya*) di [Premis_Utama.md](../01_Fondasi/Premis_Utama.md).

### 6.3. Rapor Sejarah: *Diegetic Legacy Ending*
Permainan ditutup bukan dengan papan skor numerik, melainkan melalui **tiga artefak sejarah diegetik** yang merekam bagaimana era kepemimpinan pemain diingat oleh publik dan pelaku sejarah:
1. **Kliping Berita & Arsip Media:** Rangkaian tajuk utama dari hari pelantikan hingga hari terakhir menjabat—merekam perjalanan ekonomi/GDP, pembangunan infrastruktur, pemerataan kesejahteraan, kondisi ekologi, serta krisis politik.
2. **Kapsul Waktu Media Sosial:** Unggahan paling ikonik yang bertahan dalam memori kolektif warganet—mulai dari tagar perlawanan, catatan akhir **Dasbor Pelacak Janji Kabinet Bayangan**, bocornya aktivitas santai Presiden di tengah bencana, hingga perbincangan mengenai gim buatan sang **Solo Dev**.
3. **Ucapan & Testimoni Kolega maupun Lawan:** Pernyataan personal dari para menteri, kepala intelijen, oligarki, ketua partai, aktivis yang selamat, serta warga biasa mengenai nasib mereka dan warisan pemerintahan pemain.

---

## 7. Arsitektur *Open-Source* (*Modular & Data-Driven*)

Agar proyek ini dapat dikembangkan secara gotong royong oleh kontributor lintas keahlian tanpa kerumitan teknis yang saling tumpang tindih, sistem dipisahkan ke dalam lima modul independen:

1. **Mesin Kausalitas (*Causal Solver*):** Menghitung perubahan variabel internal negara (*Ground Truth*), stok akumulasi, keterlambatan dampak, dan ambang batas krisis (mengacu pada **Design System Kelindan**).
2. **Sistem Agen Otonom (*Autonomous Agents*):** Menggerakkan perilaku menteri, partai, oligarki, aparat, lembaga negara, dan masyarakat sipil di luar instruksi Presiden.
3. **Lapisan Informasi & Epistemik (*Epistemic Layer*):** Menerjemahkan *Ground Truth* menjadi laporan yang memiliki cakupan, keterlambatan, dan bias sesuai karakter sumbernya.
4. **Antarmuka Diegetik (*Zero-HUD Presentation*):** Menampilkan meja kerja, berkas, konsol pidato, media sosial, dan artefak *ending* kepada pemain (disertai mode *inspector* terpisah khusus bagi pengembang).
5. **Paket Konten Deklaratif (`/data`):** Berkas terpisah (`JSON`/`YAML`) berisi profil karakter, skenario krisis, draf kebijakan, modul pidato, dan templat arsip sejarah yang bebas ditambah atau dimodifikasi oleh komunitas.

---

## 8. Sistem Aktor Otonom

Aktor di dalam **Republik 1708** bukan sekadar penyampai dialog atau pelaksana perintah Presiden. Setiap aktor penting (menteri, ketua partai, taipan oligarki, kepala intelijen, kepala daerah, hingga koordinator masyarakat sipil) memiliki tujuh atribut dasar yang memungkinkan mereka bertindak mandiri:

| Atribut Aktor | Fungsi dalam Simulasi |
| :--- | :--- |
| **1. Kepentingan (*Interests*)** | Tujuan jangka pendek maupun panjang yang dikejar aktor (akumulasi modal, karier politik, ideologi, atau integritas institusi) |
| **2. Sumber Daya (*Resources*)** | Instrumen yang dimiliki aktor untuk memengaruhi dunia (anggaran, massa, jaringan media, modal finansial, atau kekuatan koersif) |
| **3. Relasi (*Relationships*)** | Peta sekutu, lawan, utang budi, dan ketergantungan dengan aktor maupun faksi lain |
| **4. Persepsi (*Perception*)** | Pemahaman subjektif aktor terhadap situasi negara—aktor lain juga dapat salah membaca keadaan |
| **5. Batas Toleransi (*Red Lines*)** | Garis batas kebijakan atau ancaman yang bila dilanggar memicu perlawanan terbuka, pembocoran data, atau pengkhianatan |
| **6. Kapasitas Tindakan (*Capabilities*)** | Langkah konkret yang secara riil mampu dieksekusi oleh aktor tersebut |
| **7. Strategi Adaptasi (*Adaptation*)** | Kemampuan aktor mengubah taktik ketika jalur lama ditutup (misalnya mafia migas mencari celah tender baru setelah satu pos dibubarkan) |

---

## 9. Sistem Wilayah, Variasi Dampak, & Konsekuensi Tak Terlihat

### 9.1. Heterogenitas Wilayah Republik 1708
Satu kebijakan nasional tidak pernah menghasilkan dampak yang seragam di seluruh pelosok negara. Simulasi membedakan karakteristik wilayah agar dampak kebijakan terasa nyata secara geografis:
* **Kota Besar & Pusat Administrasi:** Sensitif terhadap tarif transportasi publik, biaya pendidikan (SPP/UKT), pajak konsumsi, dan ruang kebebasan digital.
* **Wilayah Industri & Koridor Logistik:** Sangat rentan terhadap kenaikan harga energi (BBM), upah buruh, dan gangguan rantai pasok impor.
* **Daerah Ekstraksi & Pertambangan:** Mengalami ketegangan langsung antara penciptaan lapangan kerja jangka pendek melawan perampasan lahan, pencemaran air, dan bencana ekologis.
* **Pulau-Pulau Kecil & Pesisir Terluar:** Sangat bergantung pada kelancaran distribusi bahan bakar dan kebutuhan pokok antarpulau serta keamanan laut (ZEE) dari kapal penangkap ikan asing.
* **Wilayah Pedalaman Rawan Konflik:** Menyimpan ketimpangan infrastruktur historis dan sensitivitas tinggi terhadap pendekatan keamanan maupun diskriminasi struktural.

### 9.2. Konsekuensi Tak Terlihat (*Silent Systemic Drift*)
Tidak semua dampak kebijakan langsung muncul sebagai berita utama atau demonstrasi. Sebagian perubahan bekerja secara perlahan mengubah watak negara dan masyarakat:
* Kepercayaan warga terhadap pengadilan dan proses hukum terus menurun tanpa letupan protes besar.
* Pejabat daerah menjadi takut mengambil keputusan inovasi karena khawatir dikriminalisasi.
* Masyarakat mulai menganggap pungutan liar dan suap kecil sebagai biaya hidup yang normal.
* Investor jangka panjang menahan modal karena ketidakpastian hukum, menyisakan hanya pemodal spekulatif.
* Aktivis muda kehilangan kepercayaan pada jalur advokasi formal dan beralih ke gerakan bawah tanah.
* Birokrasi belajar bahwa menyampaikan kabar buruk kepada atasan hanya merugikan karier, sehingga laporan ke Istana semakin steril dari kenyataan.

---

## 10. Prinsip Kausalitas & Jembatan dengan *Design System Kelindan*

Untuk memastikan pengalaman di kursi Presiden selaras dengan mesin simulasi negara di balik layar, seluruh interaksi di dalam game mengikuti alur **probabilistik-kontekstual** (terasa tidak pasti bagi pemain, namun tetap deterministik berbasis *seed* di dalam mesin untuk pengujian — lihat `Decision_Log.md` `C-5`):

```text
Keputusan / Pemicu
       │
       ▼
Kondisi Dunia, Kewenangan Formal, & Ambang Batas
       │
       ▼
Respons & Adaptasi Aktor Otonom
       │
       ▼
Konsekuensi Potensial (Cepat / Tertunda / Kumulatif)
       │
       ▼
Umpan Balik ke Variabel Negara & Persepsi Publik
