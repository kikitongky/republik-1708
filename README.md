# Simulator Presiden: Republik 1708

> *"Semua urusan dapur—harga beras, tarif cukai rokok, harga pembalut, biaya SPP pendidikan, hingga nyawa orang yang bersuara maupun yang memilih diam—semuanya adalah produk politik."*

**Simulator Presiden: Republik 1708** adalah proyek permainan simulasi politik, ekonomi, dan psikologi kekuasaan berbasis teks serta antarmuka diegetik (*Zero-HUD*). Proyek ini dibangun secara *open-source* dengan semangat **gotong royong** agar siapa pun—penulis, peneliti kebijakan, ekonom, aktivis, maupun pemrogram—dapat ikut merancang dan memperkaya skenario di dalamnya.

Pemain langsung duduk di kursi Presiden terpilih di masa kini. Tidak ada tutorial panjang yang menggurui, tidak ada indikator moralitas hitam-putih, dan tidak ada angka statistik negara yang selalu terpampang di layar. Pemain hanya dihadapkan pada tumpukan laporan, keterbatasan waktu, intrik lingkaran dalam istana, dan efek domino dari setiap keputusan maupun pembiaran.

Bukan simulasi negara berdasarkan banyaknya entitas, melainkan simulasi negara berdasarkan karakter, kepentingan, hubungan, dan perilaku para aktornya—serta konsekuensi sosial yang muncul dari interaksi mereka.

Game Simulasi ini lebih berfokus pada gejala-gejala sosial dan kausalitasnya. 

---

## 1. Konteks Dunia: Republik 1708

Permainan berlatar di sebuah negara kepulauan modern bernama **Republik 1708**. Pemain tidak memulai pemerintahan dari ruang hampa, melainkan mewarisi struktur kekuasaan yang dibentuk oleh sejarah panjang yang dekat dengan realitas empiris Indonesia:

* **Warisan Kolonial (79 Tahun Merdeka, 1945–2024):** Bekas jajahan Belanda yang struktur hukum agraria dan ekstraksi sumber daya alamnya masih menyisakan watak kolonial, menciptakan ketimpangan tajam antara pusat kekuasaan dan wilayah pinggiran.
* **Trauma Otoritarianisme:** Tiga dekade cengkeraman rezim militeristik di masa lalu (pembantaian kelompok komunis, kooptasi birokrasi, lahirnya konglomerasi kroni, dan kasus pelanggaran HAM berat yang tidak pernah tuntas).
* **Reformasi yang Dibajak:** Gelombang demokratisasi melahirkan kebebasan pers, lembaga antikorupsi (**KPK**), **Komnas HAM**, dan masyarakat sipil kritis (**ICW**, **LBH**), namun biaya politik yang mahal membuat demokrasi dikendalikan oleh kartel partai dan oligarki.
* **Premis Utama ([Premis_Utama.md](./Doc/01_Fondasi/Premis_Utama.md)):** Anda berperan sebagai Presiden terpilih **Pemilu 2024** (nama fiktif, `ADR-009`) — **anak ekonom berpengaruh**, **menantu presiden kedua Orde Baru**, lulusan Akmil 1974 yang bertugas di **Timor Timur**, **Danjen Kopassus & Pangkostrad 1998**, **diberhentikan DKP** lalu **mengasingkan diri ke Yordania**, pengusaha & pendiri partai, **gagal sebagai cawapres (2009) dan capres (2014, 2019)**, **mantan Menteri Pertahanan (2019–2024)**, dan dibayangi **dugaan pelanggaran HAM berat 1998**. Seluruh rekam jejak ini dapat dipakai **media sosial, pers, oposisi, & aktivis sebagai serangan atau motif curiga**. Di antara utang koalisi dan **Pemilu 2029**, pilihan Anda menentukan apakah Anda bertahan, dimakzulkan, menang 2 periode, menghadapi revolusi atau ancaman pembunuhan—serta apakah **dipatuhi, ditakuti, dihormati, dijauhi, dimusuhi, atau kombinasi dari semuanya**.
* **Hari Pertama Menjabat:** Di awal permainan, pemain memberi nama kabinetnya sendiri, memilih **janji kampanye utama**, dan menetapkan **program prioritas awal**—yang sejak detik pertama langsung ditagih oleh para penyokong maupun pengkritiknya.

---

## 2. Filosofi Inti: Permainan Epistemik (*Zero-HUD Psychology*)

Berbeda dengan game strategi konvensional yang memberi pemain pandangan mahatahu (*omniscient*), **Republik 1708** adalah **permainan epistemik**:

1. **Kebenaran Ada di Mesin, Pemain Hanya Menerima Kesaksian:**
   Angka objektif (*Ground Truth*—seperti tingkat inflasi riil, margin keuntungan mafia impor, atau kemarahan warga di daerah) disembunyikan di dalam mesin simulasi. Pemain hanya menerima laporan yang **berderau (*noisy*)**: gabungan antara fakta, bias kepentingan sumber, jeda waktu (*lag*), dan hal-hal yang sengaja disembunyikan.
   * **Menteri** cenderung memperindah capaian bidangnya dan menyalahkan faktor eksternal saat gagal.
   * **Intelijen** cenderung membesar-besarkan ancaman keamanan (*threat inflation*) agar anggaran operasi rahasia dan wewenang penindakan diperluas.
   * **Sekretaris Kabinet / Ring 1** menyaring memo yang masuk untuk melindungi kepentingan bisnis lingkaran dalam istana.
   * Pemain harus belajar melakukan triangulasi antar-sumber seperti presiden sungguhan.
2. **Tanpa Bar Stres & Tanpa Bar Elektabilitas (*Zero-HUD*):**
   Tidak ada bar stres, bar fokus, atau angka kepuasan publik yang menempel di antarmuka. Tekanan psikologis dialami langsung di kepala pemain saat menghadapi puluhan berkas yang saling bertabrakan dalam jam kerja yang sempit. Untuk mengukur suhu publik, Presiden harus mengandalkan **rilis lembaga survei**, **percakapan media sosial**, dan **laporan tandingan masyarakat sipil**.
3. **Perhatian adalah Sumber Daya Langka:**
   Kekuasaan Presiden tertinggi, tetapi jam dalam sehari terbatas. Waktu dibagi ke dalam blok harian (*Pagi, Siang, Sore, Malam*). Membaca dokumen audit mentah memakan waktu besar, sedangkan mengandalkan ringkasan sekretaris hemat waktu tetapi sudah terfilter. Memaksakan lembur di blok *Malam* secara organik memangkas jatah slot *Pagi* pada **hari kalender berikutnya**.
4. **Abai adalah Keputusan (*Active & Passive Negligence*):**
   Dunia terus berjalan saat pemain diam. Berkas yang tidak dibuka akan menumpuk dan bereskalasi menjadi krisis besar; menteri bertindak sesuai wataknya bila tidak diberi arahan; dan **penguasa kecil** di daerah (bupati/komandan lokal) mengisi kekosongan kekuasaan. Pemain juga dapat memilih **pengabaian aktif** yang bersifat remeh maupun satir untuk membakar waktu—seperti *masuk kamar mandi dan mencukur bulu*, *memberi makan ikan di kolam istana*, atau *tidur siang* di tengah laporan banjir bandang atau konflik tambang. Log aktivitas santai istana ini tercatat diam-diam dan dapat bocor menjadi skandal empati publik.

---

## 3. Matriks Aksi & Interaksi Meja Kerja

Saat membaca laporan atau menghadapi negosiasi, Presiden tidak terpaku pada dua pilihan kaku. Pemain dapat membelanjakan waktu untuk menggali informasi, menguji loyalitas bawahan, atau bermanuver:

* **Delegasi ke Menteri:** Memerintahkan menteri mengurus langsung (eksekusi sesuai watak menteri, rawan *mark-up* atau salah sasaran) atau menuntut **laporan tambahan** untuk menguji konsistensi datanya.
* **Pengerahan Intelijen:** Meminta **pantauan lapangan tertutup** untuk menembus filter birokrasi kementerian, atau memerintahkan **operasi rahasia/represif** (mulai dari intimidasi hingga penghilangan target).
* **Memanggil Ahli & Pihak Luar:** Mengundang akademisi independen, pejabat teknis, konsultan politis, pemodal pro-kepentingan, atau aktivis pro-rakyat untuk membedah suatu kebijakan.
* **Uji Silang Internal:** Mempertemukan menteri, kepala intelijen, dan penegak hukum dalam satu meja untuk membaca siapa yang berbohong.
* **Sikap Pasif / Absurd:** Menunda berkas (*dossier decay*) atau memilih aktivitas privat yang membuang blok waktu.

---

## 4. Rantai Kausalitas Ekonomi, Geopolitik, & Ekologi

Seluruh variabel ekonomi dan geopolitik saling terhubung dalam satu jaringan sebab-akibat yang bermuara pada kehidupan sehari-hari warga:

* **Geopolitik *Non-Blok* & Tekanan Global:** Posisi *non-blok* Republik 1708 terus diuji oleh persaingan teknologi **AI/semikonduktor**, **perang Rusia-Ukraina** (memengaruhi rantai pasok pupuk dan pangan), konflik di **Selat Hormuz** (memicu gejolak harga minyak dunia), serta kapal-kapal asing yang mencuri hasil laut dan mengganggu nelayan di perairan nasional.
* **Mafia Migas & *Gatekeeping* Impor:** Di sektor energi, terdapat satu **anak perusahaan BUMN migas** yang bertindak sebagai *gatekeeper* (mafia) impor minyak dan gas. Praktik rente dan *mark-up* di rantai impor ini membebani anggaran subsidi negara dan mengerek biaya logistik nasional.
* **Efek Domino ke Meja Makan Warga:** Kebijakan makro, defisit fiskal, dan nilai tukar langsung memukul harga barang domestik dan kebutuhan dasar:
  * **Harga Beras & Harga Panen:** Dipengaruhi kuota impor pangan, kelangkaan pupuk, dan permainan kartel distribusi.
  * **Harga Pembalut & Barang Domestik:** Terdampak pelemahan kurs dan biaya impor bahan baku industri harian.
  * **Cukai Rokok:** Kenaikan cukai untuk menutup defisit anggaran berisiko menyuburkan peredaran rokok ilegal dan memukul daya beli kelas pekerja.
  * **SPP Pendidikan / UKT:** Pemangkasan subsidi pendidikan demi proyek mercusuar atau tambal sulam subsidi energi langsung menaikkan biaya kuliah dan sekolah.
* **Ekstraksi Tambang vs. Ekologi & Nyawa:** Pembukaan dan perluasan tambang (seperti granit, nikel, dan batu bara) mendongkrak GDP dan mempererat hubungan bilateral dengan negara mitra, tetapi merusak lingkungan dan mengorbankan nyawa warga. Prosesnya melibatkan dinamika izin **AMDAL**, lobi pemodal, konflik **pembebasan lahan**, serta perlawanan warga lokal.
* **Program Pembangunan:** Pilihan alokasi antara pembangunan **infrastruktur fisik** dan **pembangunan SDM** (pendidikan/kesehatan) memicu dukungan sekaligus pembangkangan halus dari menteri-menteri yang memiliki kepentingan berbeda.

---

## 5. Karakter yang Hidup & Dinamika Birokrasi

Setiap tokoh kunci di dalam simulasi memiliki **nyawa, watak, dan keinginan pribadi** (*core desire*, temperamen, jaringan afiliasi, dan ambang batas pengkhianatan):

* **Kabinet & Pembantu Presiden:** Menteri dapat mendukung penuh program Presiden, membelokkannya demi setoran partai/oligarki, atau membantah kebijakan secara terbuka maupun diam-diam.
* **Penguasa Kecil di Daerah:** Kepala daerah dan aparat teritorial yang mengejar setoran proyek lokal serta melaporkan kondisi wilayah secara "asal bapak senang" hingga konflik meledak.
* **Intrik Antar-Pejabat:** Pejabat yang merasa terancam dapat membocorkan data korupsi rekannya ke media atau lembaga antikorupsi, memaksa Presiden memilih antara melindungi loyalis, melakukan *reshuffle*, atau membiarkan hukum berjalan.

---

## 6. Sosiologi Kelas, *Social Learning*, & Masyarakat Sipil

Masyarakat Republik 1708 tidak homogen, melainkan terbagi dalam lapisan kelas dengan karakter dan reaksi berbeda: **Ring 1**, **Elite/Oligarki**, **Kelas Menengah**, **Kalangan Terpelajar**, **Masyarakat Bawah**, **Masyarakat Awam** yang mudah digiring narasi populer, serta ***Silent Majority***.

* **Teori *Social Learning*:** Masyarakat belajar dan mengubah perilaku dengan mengamati konsekuensi yang diterima orang lain. Penangkapan atau pembungkaman aktivis menciptakan efek gentar (*chilling effect*) sementara, tetapi menumpuk kesadaran kelas dan kemarahan laten. Warga yang putus asa dan muak dengan kondisi negara dapat memilih **kabur ke luar negeri** (*brain drain*), membelot, atau turun ke jalan dalam gelombang demonstrasi besar.
* **Ekosistem Pengawas & Kekuatan Sipil Otonom:**
  * **Kabinet Bayangan:** Gerakan aktivis dan warga kritis yang berpihak pada rakyat, mengawasi kekuasaan berbasis data, dan mengelola **dasbor publik pelacak janji pemerintah**.
  * **ICW:** Membongkar kebocoran anggaran, *mark-up* impor migas, dan konsesi tambang bermasalah.
  * **LBH:** Mendampingi warga korban penggusuran lahan dan aktivis yang dikriminalisasi.
  * **Komnas HAM:** Menyelidiki kekerasan aparat dan penghilangan paksa, yang rilis laporannya memengaruhi reputasi internasional negara.
  * **Ormas:** Kekuatan massa yang dapat dirangkul dengan jatah proyek untuk meredam kritik jalanan, atau berbalik menjadi ancaman jika kepentingannya terganggu.
  * **Lembaga Survei:** Hadir dengan beragam afiliasi—dari survei pesanan istana/oligarki yang memoles citra hingga survei independen yang mengungkap keresahan dapur warga.
  * **Skenario Meta (*The Open-Source Solo Dev*):** Di tengah pemerintahan, muncul seorang pengembang tunggal (*solo dev*) yang merilis game *open-source* simulator presiden yang meningkatkan kesadaran kritis masyarakat. Presiden dapat memilih untuk memblokir game tersebut (memicu *Streisand Effect*), memujinya di depan kamera sambil menjegal di belakang layar, mengirim intel, hingga mengerahkan polisi bersenjata lengkap untuk menjemput paksa sang pengembang.

---

## 7. Pidato Modular, Kontrol Pers, & Kekuasaan Koersif

* **Pidato sebagai Aksi Besar:** Pidato Presiden dirakit secara modular dari **topik**, **nada**, **klaim data**, **janji kebijakan**, dan **sasaran audiens**. Klaim yang menyimpang dari kenyataan mesin menggerus kredibilitas, sementara setiap janji otomatis dicatat dan ditagih oleh Kabinet Bayangan. Dampaknya merambat ke sentimen tiap segmen kelas, pers, *buzzer*, hingga pasar keuangan.
* **Pengendalian Pers & Narasi:** Presiden memiliki berbagai metode untuk mengelola ruang informasi—mulai dari menerbitkan narasi resmi istana, mengerahkan jaringan *buzzer* untuk mengalihkan isu, melakukan *gatekeeping* akses media, menekan redaksi lewat anggaran iklan negara, hingga melakukan teror dan pembredelan pers.
* **Trias Politika & Lembaga Negara:** Pembuatan undang-undang menuntut lobi dan kompromi dengan **Legislatif (DPR)** serta pengondisian **Yudikatif**. Lembaga independen seperti **KPK** dapat dibiarkan mandiri untuk membersihkan negara, atau dilemahkan dan dijadikan alat politik untuk menyandera lawan.
* **Spektrum Pengerahan Aparat & Intelijen:**
  * **Kriminalisasi Hukum (*Lawfare*):** Menggunakan celah pasal karet (seperti pencemaran nama baik atau UU ITE) untuk menjerat aktivis lingkungan yang menolak tambang, meskipun secara formal terdapat undang-undang yang memberi ilusi perlindungan bagi pejuang lingkungan.
  * **Operasi Senyap & Represi:** Pengerahan aparat secara halus maupun brutal—termasuk operasi intelijen pembunuhan aktivis (seperti kasus Munir) atau penghilangan paksa (dibawa ke pulau terpencil seperti Kepulauan Seribu dan ditenggelamkan).
  * **Konflik Wilayah & Separatisme:** Pengerahan militer (TNI) untuk menghadapi gerakan separatis di wilayah pedalaman (analog Aceh dan Papua), di mana akumulasi ketidakadilan ekonomi dan rasisme justru memicu eskalasi konflik bersenjata.

---

## 8. Siklus 2 Periode & *Diegetic Legacy Ending*

* **Rentang Pemerintahan:** Permainan berjalan maksimal **2 Periode (10 Tahun)** dengan gerbang pemilihan umum di akhir Tahun ke-5 untuk menentukan apakah pemain kembali terpilih atau terhenti di periode pertama.
* **Kejatuhan di Tengah Jalan:** Pemerintahan dapat tumbang sewaktu-waktu sebelum masa jabatan usai melalui **kudeta**, **pemakzulan (*impeachment*)**, **gerakan revolusi masyarakat**, atau kolapsnya ekonomi negara.
* **Artefak *Legacy* di Akhir Permainan:** Pemain tidak disuguhi layar skor angka, melainkan menyaksikan warisan sejarah pemerintahannya melalui **kliping berita media**, **kapsul waktu media sosial**, serta **ucapan dan testimoni para kolega, lawan politik, oligarki, dan warga**—yang merekam kondisi sosial-politik, ekonomi/GDP, infrastruktur yang terbangun, pemerataan, kerusakan ekologi, dan korban jiwa selama masa kekuasaannya.

---

## 9. Peta Dokumentasi & Status Kematangan

Proyek ini masih berada di tahap **pra-implementasi** (mematangkan rancangan konsep sebelum menentukan *tech stack* atau mulai *coding*). Target platform utama adalah **Android** dengan pasar **Indonesia**, menggunakan **kalender Masehi riil mulai Pemilu 2024 (14 Feb 2024 – 20 Okt 2034)** dan laporan ekonomi **Q1–Q4**.

Untuk melacak seluruh dokumen fondasi, 9 domain realitas Indonesia, ekosistem karakter lengkap, dinamika pers & 5 media sosial, serta spesifikasi yang masih kurang:

* **[Doc/README.md](./Doc/README.md)** — Indeks utama, pohon dokumentasi, & status kematangan semua dokumen.
* **[Doc/04_Arsitektur_Dan_Keputusan/Decision_Log.md](./Doc/04_Arsitektur_Dan_Keputusan/Decision_Log.md)** — Resolusi konflik (`C-1`–`C-7`), usulan desain (`U-1`–`U-11`), & `ADR-001`–`ADR-008`.
* **[Doc/04_Arsitektur_Dan_Keputusan/Tech_Architecture_Review.md](./Doc/04_Arsitektur_Dan_Keputusan/Tech_Architecture_Review.md)** — Tinjauan arsitektur konsep (*stack-agnostic*).
* **[Doc/05_Spesifikasi/README.md](./Doc/05_Spesifikasi/README.md)** — Daftar dokumen spesifikasi P0–P2 yang masih perlu dibuat.

---

## 10. Prinsip Pengembangan *Open-Source* & Lisensi

Proyek ini dirancang agar terpisah antara **logika mesin simulasi** dan **data skenario/konten** sehingga kontributor dapat menambahkan kasus baru, tokoh baru, draf kebijakan, maupun cabang peristiwa tanpa harus merombak mesin utama.

* **Lisensi Kode Sumber Mesin:** [GNU General Public License v3.0 (GPL-3.0)](https://www.gnu.org/licenses/gpl-3.0.html)
* **Lisensi Dokumen Desain, Narasi, & Data Skenario:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)

Setiap modifikasi maupun karya turunan wajib tetap terbuka dan dibagikan kembali di bawah lisensi yang sama sesuai prinsip gotong royong.
