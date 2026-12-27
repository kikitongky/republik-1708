# DESIGN SYSTEM: SIMULATOR PRESIDEN REPUBLIK 1708

**Jenis Dokumen:** Ringkasan Eksekutif Sistem Desain (*Executive Summary & Master Overview*)  
**Sifat Proyek:** Open-Source / Gotong Royong  
**Pendekatan Desain:** Epistemic Simulation, Narrative-Systemic, & Zero-HUD

> **Catatan Hirarki (`C-7`):** Dokumen ini berfungsi sebagai **ringkasan gambaran besar** untuk pembaca baru dan kontributor. Aturan rinci yang mengikat berada di [Experience_Design.md](../02_Pengalaman/Experience_Design.md), dokumen subsistem di folder `03_Sistem/`, serta [Decision_Log.md](../04_Arsitektur_Dan_Keputusan/Decision_Log.md).

---

## 1. Visi Inti & Filosofi Pengalaman Bermain

**Simulator Presiden: Republik 1708** dirancang untuk membangun satu kesadaran mendasar pada pemain: **tidak ada ruang hidup yang steril dari politik**. Keputusan yang diambil di ruang tertutup istana—mulai dari negosiasi izin tambang, pembiaran mafia impor energi, hingga pemilihan nada pidato—secara langsung menentukan harga beras di pasar, tarif cukai rokok, harga pembalut, biaya SPP pendidikan, hingga keselamatan nyawa warga yang bersuara maupun yang memilih diam.

### Empat Pilar Filosofi Desain
1. **Permainan Epistemik (*Truth vs. Testimony*):** Kebenaran objektif berada di dalam mesin simulasi, sedangkan pemain sebagai Presiden hanya menerima kesaksian. Setiap laporan yang masuk ke meja kerja adalah campuran antara fakta, bias kepentingan sumber, jeda waktu, dan hal-hal yang sengaja disembunyikan. Pemain belajar membandingkan sumber dan membaca motif, layaknya kepala negara sungguhan.
2. **Psikologi *Zero-HUD*:** Layar permainan tidak menampilkan bar stres, bar moralitas, maupun angka kepuasan publik yang selalu terpampang. Ketegangan dan kelelahan kognitif hadir secara alami di kepala pemain ketika dihadapkan pada tumpukan berkas krisis yang saling bertabrakan dalam jam kerja yang sempit. Denyut masyarakat hanya bisa dibaca melalui rilis lembaga survei, percakapan media sosial, dan laporan tandingan masyarakat sipil.
3. **Perhatian adalah Sumber Daya Langka:** Presiden memegang kekuasaan tertinggi, tetapi waktunya terbatas. Kedalaman penyelidikan selalu menuntut pengorbanan waktu dari urusan negara lainnya.
4. **Abai adalah Keputusan:** Dunia simulasi tidak berhenti berputar saat pemain diam. Berkas yang tidak disentuh akan menumpuk dan tereskalasi, menteri bergerak mengikuti wataknya sendiri bila tidak diarahkan, dan penguasa-penguasa kecil di daerah mengisi kekosongan kekuasaan.

---

## 2. Latar Dunia & Titik Awal Pemerintahan

Permainan berlatar di **Republik 1708**, sebuah negara kepulauan modern di masa kini yang mewarisi lapisan sejarah panjang dan dekat dengan realitas sosio-politik Indonesia:

* **Jejak Kolonial & Kemerdekaan (75 Tahun Lalu):** Bekas jajahan Belanda yang masih menyisakan watak ekstraktif dalam hukum agraria dan pengelolaan sumber daya alam, serta ketimpangan tajam antara pusat pemerintahan dan wilayah pinggiran.
* **Cengkeraman Rezim Otoriter:** Warisan tiga dekade kekuasaan militeristik yang menumpas kelompok kiri/komunis lewat pembantaian massal, mengkooptasi birokrasi, melahirkan konglomerasi kroni, dan meninggalkan kasus-kasus pelanggaran HAM berat yang terus ditagih penyelesaiannya.
* **Reformasi yang Dibajak Kartel:** Transisi demokrasi melahirkan kebebasan pers, lembaga antikorupsi (**KPK**), **Komnas HAM**, dan organisasi masyarakat sipil (**ICW**, **LBH**), tetapi mahalnya biaya politik membuat partai-partai terperangkap dalam transaksi oligarki.

### Hari-Hari Pertama di Istana
Pemain memulai permainan tepat setelah memenangkan pemilu—bukan sebagai figur tunggal yang bersih, melainkan naik melalui kompromi dengan **oligarki pemodal**, **partai koalisi**, dan **harapan masyarakat** akan perubahan. Sebelum siklus harian berjalan, pemain menentukan identitas awal pemerintahannya:
1. **Nama Kabinet:** Menjadi identitas resmi di seluruh dokumen negara, tajuk berita, dan arsip sejarah akhir permainan.
2. **Janji Kampanye Utama:** Pilihan janji politik yang langsung dicatat oleh publik dan **Kabinet Bayangan** sebagai tolok ukur kredibilitas selama menjabat.
3. **Program Prioritas Awal:** Arah kebijakan pertama pemerintahan yang seketika memicu reaksi menteri terkait, pelaku pasar, dan masyarakat sipil.

---

## 3. Arsitektur Waktu, Meja Kerja, & Pengabaian Aktif

Meja kerja Presiden adalah pusat kendali sekaligus ruang filter persepsi. Waktu berjalan dalam siklus blok harian (*Pagi, Siang, Sore, Malam*) yang memaksa pemain memilih prioritas:

* **Hierarki Filter Informasi:**
  * **Ringkasan Sekretaris Kabinet:** Cepat dan hemat waktu, tetapi sudah disaring untuk melindungi kepentingan lingkaran dalam (*Ring 1*).
  * **Laporan Menteri Teknis:** Cenderung memperindah kinerja kementerian sendiri dan menyalahkan faktor eksternal (cuaca, geopolitik) saat terjadi kegagalan.
  * **Laporan Intelijen:** Memberikan akses informasi lapangan yang lebih dalam, tetapi cenderung membesar-besarkan ancaman keamanan demi memperluas wewenang dan anggaran operasi.
  * **Dokumen Mentah & Audit Independen:** Mengungkap gambaran paling mendekati kenyataan, tetapi menguras porsi waktu harian dalam jumlah besar.
* **Pembusukan Berkas (*Dossier Decay*):** Laporan yang dibiarkan tidak dibuka tidak akan hilang, melainkan naik tingkat menjadi krisis terbuka yang jauh lebih sulit dan mahal untuk diredam.
* **Lembur Jam Malam (`U-8`):** Pemain dapat menggunakan waktu *Malam* untuk membedah berkas sendirian, dengan konsekuensi praktis berkurangnya jatah slot *Pagi* pada **hari kalender berikutnya** secara 1:1.
* **Pengabaian Aktif & Absurditas Satir:** Selain menunda berkas, Presiden memiliki pilihan tindakan privat yang remeh atau absurd di tengah krisis berat—misalnya saat masuk laporan banjir bandang yang menewaskan belasan orang, kebakaran hutan, atau konflik tambang granit, pemain dapat memilih opsi *"ke kamar mandi dan mencukur bulu"*, *"memberi makan ikan di kolam istana"*, atau *"tidur siang"*. Pilihan ini berfungsi untuk membuang blok waktu secara sengaja, menghadirkan komedi gelap atas matinya empati penguasa, serta tersimpan diam-diam di catatan istana yang sewaktu-waktu dapat bocor ke media sosial.

---

## 4. Spektrum Keputusan & Matriks Aksi Presiden

Dalam setiap berkas laporan maupun sesi negosiasi, pemain tidak dibatasi pada pilihan biner, melainkan spektrum intervensi:

| Kategori Tindakan | Pilihan Manuver Presiden | Konsekuensi Sistemik |
| :--- | :--- | :--- |
| **Urusan Birokrasi & Menteri** | • Perintahkan menteri mengurus langsung<br>• Minta laporan pendalaman tambahan<br>• Ambil alih langsung oleh Presiden | Eksekusi menteri mengikuti watak pribadinya (rentan *mark-up* atau salah sasaran); permintaan laporan tambahan memaksa transparansi tetapi memakan waktu. |
| **Pengerahan Intelijen** | • Minta pantauan lapangan tertutup<br>• Perintahkan operasi senyap/represif<br>• Beri kode abu-abu (*plausible deniability*) | Pantauan menembus filter kementerian; operasi senyap membungkam target secara efektif namun menanam bom waktu skandal HAM bila bocor. |
| **Konsultasi Pihak Luar** | • Panggil akademisi / pejabat teknis independen<br>• Undang aktivis / perwakilan pro-rakyat<br>• Konsultasi pemodal / konsultan politis | Pakar independen memberi proyeksi jangka panjang; aktivis membuka realitas dampak warga; konsultan politis memberi solusi instan demi stabilitas kekuasaan. |
| **Komunikasi Publik** | • Tampil di saluran kenegaraan (Pidato)<br>• Rilis pernyataan juru bicara istana<br>• Diam / tidak berkomentar | Membentuk ekspektasi pasar dan publik; diam di tengah krisis menciptakan kekosongan narasi yang diisi oleh spekulasi media dan oposisi. |
| **Pengabaian** | • Gantung keputusan / tunda berkas<br>• Lakukan aktivitas privat/absurd di istana | Membiarkan aktor lapangan dan penguasa kecil bertindak liar mengisi kekosongan arahan. |

---

## 5. Ekosistem Karakter & Dinamika Kekuasaan Internal

Setiap karakter di lingkaran kekuasaan memiliki **nyawa, watak, keinginan pribadi, dan jaringan afiliasi** yang membuat mereka bertindak otonom:

* **Menteri dengan Sikap & Kepribadian:** Menteri bukan sekadar pelaksana perintah. Ada menteri teknokrat yang kaku, ada broker yang mengincar rente kuota impor, dan ada loyalis partai yang lebih patuh pada ketua umumnya. Menteri dapat mendukung penuh program Presiden, membelokkannya di lapangan, atau membantahnya secara terbuka.
* **Oligarki Pemodal:** Mengikat Presiden melalui negosiasi konsesi tambang, proyek strategis, dan pendanaan politik. Jika kepentingannya diganggu tanpa perhitungan matang, mereka dapat menarik dukungan modal atau membiayai gerakan perlawanan di parlemen.
* **Penguasa Kecil di Daerah:** Bupati, gubernur, dan komandan aparat lokal yang menjadi kaki tangan pusat sekaligus mengejar kekuasaan dan setoran mereka sendiri. Laporan mereka cenderung "asal bapak senang", sementara di lapangan mereka sering bertindak represif demi mengamankan proyek lokal.
* **Gesekan & Sikut-Sikutan Internal:** Pejabat yang merasa terancam posisinya dapat membocorkan data korupsi rekannya ke pers atau lembaga antikorupsi, memaksa Presiden mengambil sikap di tengah krisis internal.

---

## 6. Jejaring Kausalitas Ekonomi, Geopolitik, & Ekologi

Seluruh variabel ekonomi dirancang saling terkait dalam efek domino dari tingkat global hingga kebutuhan harian rumah tangga:

```text
[GEOPOLITIK & RANTAI PASOK GLOBAL]
  • Diplomasi Non-Blok (Persaingan AI/Semikonduktor, Perang Rusia-Ukraina)
  • Gejolak Selat Hormuz & Jalur Perdagangan Dunia
  • Pelanggaran Kapal Asing di Wilayah Laut Nasional
          │
          ▼
[STRUKTUR RENTE & KEBIJAKAN MAKRO]
  • Gatekeeper Impor Migas (1 Anak Perusahaan BUMN Migas yang Memonopoli Jalur Impor)
  • Izin Ekstraksi Tambang (AMDAL, Pemodal, Pembebasan Lahan vs. Ekologi & Nyawa)
  • Alokasi Anggaran (Infrastruktur Fisik vs. Pembangunan SDM/Pendidikan)
          │
          ▼
[DAMPAK VISCERAL DI MEJA MAKAN & RUANG PRIVAT WARGA]
  • Harga Panen Petani & Harga Beras Nasional
  • Harga Pembalut & Barang Kebutuhan Domestik Harian
  • Tarif Cukai Rokok (dan Ledakan Peredaran Rokok Ilegal)
  • Biaya SPP / UKT Pendidikan & Kesejahteraan Nelayan Pesisir
```

### Pertukaran Kritis (*Trade-Offs*) Utama
* **Ekstraksi Tambang:** Membuka keran tambang (granit, mineral, energi) mendongkrak GDP negara dan mempererat hubungan bilateral dengan mitra dagang asing, tetapi memicu perampasan lahan, kerusakan ekologi parah, dan jatuhnya korban jiwa warga lokal.
* **Mafia Migas vs. Stabilitas Pasokan:** Membongkar *gatekeeper* impor migas di anak usaha BUMN menyehatkan fiskal jangka panjang dan menurunkan biaya logistik, tetapi berisiko memicu sabotase pasokan energi jangka pendek dan perlawanan keras dari kartel politik penyokongnya.
* **Infrastruktur vs. SDM:** Pembangunan fisik terlihat megah secara visual dan memuaskan kontraktor koalisi, sementara pengabaian anggaran SDM membuat biaya pendidikan melambung dan memicu kegelisahan kelas menengah.

---

## 7. Sosiologi Kelas, *Social Learning*, & Masyarakat Sipil

Masyarakat Republik 1708 terbagi dalam lapisan kelas yang masing-masing memiliki sensitivitas, cara memproses informasi, dan bentuk perlawanan berbeda:

| Segmen Kelas | Karakteristik & Sensitivitas Utama | Bentuk Reaksi & Pergerakan |
| :--- | :--- | :--- |
| **Ring 1 & Elite Oligarki** | Fokus pada kepastian konsesi bisnis, perlindungan hukum, dan akses kekuasaan. | Melobi parlemen, mengatur arus pendanaan politik, atau menyabotase kebijakan dari dalam. |
| **Kalangan Terpelajar** | Kritis, berbasis data, peka terhadap inkonsistensi janji pemerintah dan pelanggaran HAM. | Memproduksi kontra-narasi, membedah kebijakan di media sosial, dan menggerakkan aksi mahasiswa. |
| **Kelas Menengah** | Sensitif terhadap inflasi barang harian, biaya SPP, pajak, serta kebebasan berekspresi. | Menarik konsumsi, menyuarakan kritik digital, atau memilih **kabur ke luar negeri** (*brain drain*). |
| **Masyarakat Bawah** | Terdampak langsung oleh harga beras, pembalut, rokok, dan penggusuran lahan. | Memiliki ambang batas kesabaran ekonomi; bila melewati titik didih, meledak menjadi aksi massa besar. |
| **Masyarakat Awam & *Silent Majority*** | Mudah dipengaruhi narasi populer, bantuan langsung, dan arus media arus utama. | Cenderung diam pada kondisi normal, namun pergeseran sikap mereka menentukan hasil pemilu dan legitimasi rezim. |

### Penerapan Teori *Social Learning*
Masyarakat tidak bereaksi secara statis, melainkan **belajar dengan mengamati konsekuensi yang dialami orang lain**:
* Ketika aktivis lingkungan ditangkap atau dibungkam secara brutal, masyarakat mengalami **efek gentar (*chilling effect*)** dalam jangka pendek—protes terbuka mereda, tetapi kesadaran kelas dan kemarahan bawah tanah terus terakumulasi.
* Sebaliknya, ketika perlawanan warga berhasil membatalkan proyek bermasalah atau membongkar korupsi pejabat, keberanian publik menular ke wilayah-wilayah lain.

### Ekosistem Masyarakat Sipil & Skenario Meta
* **Kabinet Bayangan:** Kelompok aktivis dan warga kritis yang berpihak pada rakyat, memantau jalannya kekuasaan secara sistematis, dan mengelola **dasbor publik pelacak janji pemerintah**.
* **ICW, LBH, & Komnas HAM:** Bergerak secara otonom membongkar korupsi anggaran/impor, mendampingi korban kriminalisasi dan konflik agraria, serta menyelidiki pelanggaran HAM aparat.
* **Ormas:** Kekuatan massa yang dapat dirangkul dengan jatah proyek atau pengelolaan keamanan untuk meredam kritik, namun mudah berbalik arah bila kepentingannya terganggu.
* **Lembaga Survei:** Hadir dengan berbagai kepentingan—mulai dari survei pesanan istana/oligarki yang memoles citra hingga survei independen yang menjadi cermin jujur keresahan publik.
* **Skenario Meta — *The Open-Source Solo Dev*:** Di tengah masa pemerintahan, muncul seorang pengembang independen yang merilis game *open-source* simulator menjadi presiden yang membedah cara kerja kekuasaan dan meningkatkan kekritisan masyarakat. Presiden dihadapkan pada spektrum pilihan khas penguasa: memblokir game tersebut (memicu efek berbalik), mendukungnya di depan publik sambil menjegalnya di belakang layar, mengirim intel untuk mengawasi, hingga menjemput paksa sang pengembang menggunakan polisi bersenjata lengkap untuk diproses hukum.

---

## 8. Sistem Pidato Modular, Perang Narasi, & Kontrol Pers

* **Pidato sebagai Instrumen Kekuasaan:** Pidato Presiden dirakit secara modular dari lima komponen: **Topik**, **Nada**, **Klaim Data**, **Janji Kebijakan**, dan **Sasaran Audiens**. Klaim yang bertentangan dengan fakta lapangan menggerus kredibilitas istana; setiap janji otomatis dicatat oleh Kabinet Bayangan dan ditagih realisasinya. Gelombang reaksi pidato merambat sekaligus ke segmen publik, ruang redaksi pers, jaringan *buzzer*, dan pasar keuangan.
* **Pengendalian Pers & 5 Platform Media Sosial:** Menghadapi kritik tajam di **X, TikTok, Instagram, Threads, dan YouTube** (rincian di `Design_System_Media_Informasi.md`), pemain dapat memilih berbagai metode pengelolaan narasi dengan konsekuensi berantai:
  * Menerbitkan narasi tandingan resmi istana dan mengarahkan *framing* lintas-platform.
  * Mengerahkan jaringan *buzzer* untuk membanjiri linimasa (terutama X dan TikTok) serta mengalihkan isu.
  * **"Membeli" pers** lewat belanja iklan negara, akuisisi konglomerat kroni, atau *gatekeeping* akses liputan istana.
  * Melakukan intimidasi, tuntutan UU ITE, teror terhadap jurnalis, hingga pembredelan pers (berisiko *Streisand Effect* & efek bumerang epistemik).

---

## 9. Lembaga Negara, Hukum, & Spektrum Represi

* **Penguasaan Trias Politika:** Pengesahan undang-undang menuntut lobi, bagi-bagi proyek, atau tekanan politik terhadap **Legislatif (DPR)** serta pengondisian **Yudikatif** agar produk hukum selaras dengan agenda kekuasaan.
* **Independensi vs. Kooptasi Lembaga:** Lembaga seperti **KPK** dapat dibiarkan bekerja independen untuk membersihkan kabinet dan mafia impor, atau dilemahkan melalui revisi aturan dan seleksi pimpinan sehingga berubah menjadi alat politik untuk menyandera lawan.
* **Kriminalisasi Hukum (*Lawfare*):** Untuk membungkam aktivis lingkungan yang menolak tambang—meskipun terdapat undang-undang yang secara formal memberi ilusi bahwa pejuang lingkungan tidak dapat dipidana—aparat dapat menjerat mereka menggunakan celah pasal lain (pencemaran nama baik, penghasutan, atau UU ITE).
* **Operasi Senyap & Konflik Bersenjata Wilayah:**
  * Di ruang tertutup, Presiden dapat mengotorisasi pengerahan aparat secara halus maupun brutal—mulai dari pembunuhan aktivis oleh jaringan intelijen hingga penghilangan paksa (seperti membawa target ke pulau terpencil dan menenggelamkannya).
  * Di wilayah pedalaman yang menyimpan luka sejarah dan sumber daya alam (analog Aceh dan Papua), akumulasi ketidakadilan ekonomi dan rasisme memicu gerakan separatisme. Pengerahan operasi militer (TNI) dapat meredam gejolak sesaat, tetapi berisiko mengeskalasi konflik bersenjata dan menghancurkan posisi diplomasi *non-blok* negara.

---

## 10. Alur 2 Periode, Kejatuhan Prematur, & *Diegetic Legacy Ending*

### Dinamika 10 Tahun Kekuasaan
1. **Periode Pertama (Tahun 1 – 5):** Fase konsolidasi kekuasaan di bawah bayang-bayang utang budi kepada oligarki, partai, dan janji kampanye.
2. **Pemilu Periode Kedua (Akhir Tahun ke-5):** Evaluasi menyeluruh atas akumulasi sentimen kelas masyarakat, kekuatan logistik politik, dan beban utang kredibilitas menentukan apakah pemain terpilih kembali atau tersingkir di periode pertama.
3. **Periode Kedua (Tahun 6 – 10):** Fase penentuan warisan sejarah ketika beban elektoral tidak lagi mengikat keputusan Presiden.

### Kejatuhan di Tengah Jalan
Permainan dapat berakhir seketika sebelum masa jabatan selesai apabila keseimbangan kekuasaan runtuh melalui:
* **Revolusi Rakyat (*People Power*):** Bertemunya krisis harga kebutuhan pokok kelas bawah dengan kemarahan kelas terpelajar akibat represi brutal.
* **Pemakzulan (*Impeachment*):** Pecahnya koalisi parlemen dan perlawanan lembaga yudikatif akibat skandal konstitusional atau operasi gelap yang terbongkar.
* **Kudeta:** Hilangnya loyalitas faksi bersenjata dan pemodal secara bersamaan di tengah krisis legitimasi.
* **Kolaps Ekonomi:** Gagal bayar negara akibat defisit kronis, korupsi sistemik, dan terhentinya rantai pasok energi/pangan.

### Laporan *Ending*: Artefak Sejarah & Memori Publik
Permainan ditutup bukan dengan papan skor angka, melainkan melalui **tiga artefak sejarah** yang memperlihatkan bagaimana pemerintahan pemain dikenang:
1. **Kliping Berita & Arsip Media:** Rangkaian tajuk utama dari hari pelantikan hingga hari terakhir menjabat yang merekam perjalanan ekonomi, pertumbuhan GDP, pembangunan infrastruktur, pemerataan, kerusakan alam, serta skandal kekuasaan.
2. **Kapsul Waktu Media Sosial:** Unggahan paling ikonik yang bertahan di ingatan warganet—mulai dari laporan pelacakan janji **Kabinet Bayangan**, bocornya catatan aktivitas santai Presiden di tengah bencana, hingga perbincangan seputar game buatan sang **Solo Dev**.
3. **Ucapan & Testimoni Kolega maupun Lawan:** Pernyataan personal dari para menteri, kepala intelijen, oligarki, ketua partai, dan aktivis yang selamat mengenai nasib mereka dan warisan yang ditinggalkan oleh kepemimpinan pemain.
