# DESIGN SYSTEM BIROKRASI, INSTITUSI, AKTOR, & MESIN EPISTEMIK: REPUBLIK 1708

**Proyek:** Simulator Presiden Republik 1708  
**Jenis Dokumen:** Spesifikasi Arsitektur Birokrasi, Institusi, Agensi Otonom, Jaringan Implementasi Kebijakan, & Mesin Epistemik (*Bureaucracy, Institutional Agency, Policy Execution Network & Epistemic Engine Design System*)  
**Peran Dokumen:** Panduan konseptual dan struktural bagi pengembang mesin simulasi, penulis skenario, serta kontributor *open-source* mengenai cara kerja institusi pemerintahan, hubungan antara kekuasaan formal dan aktual, perilaku aktor birokrasi, implementasi kebijakan, serta transformasi realitas menjadi informasi yang diterima Presiden.  
**Sifat Proyek:** Open-Source / Gotong Royong  
**Status:** Spesifikasi Konseptual Terkonsolidasi  
**Integrasi:** *Design System Kelindan*, *Design System Simulator Presiden*, *World Design*, dan *Filosofi Design Republik 1708*.

---

## 1. Prinsip Dasar: Negara Bukan Mesin yang Patuh

Dalam banyak permainan strategi, ketika pemain mengeluarkan perintah atau memilih kebijakan, negara langsung berubah mengikuti kehendak pemain.

**Republik 1708** menolak asumsi tersebut.

Negara bukan mesin administratif yang menunggu instruksi Presiden. Ia merupakan kumpulan institusi, organisasi, individu, jaringan kepentingan, dan rutinitas sosial yang telah berjalan jauh sebelum Presiden terpilih.

Presiden memang memegang kewenangan eksekutif tertinggi, tetapi tidak memiliki kendali mutlak atas seluruh proses pemerintahan.

Setiap keputusan harus melewati struktur kewenangan, kapasitas organisasi, kepentingan aktor, prosedur administratif, keterbatasan sumber daya, serta kondisi sosial dan geografis di lapangan.

Birokrasi dalam **Republik 1708** bukan sekadar perangkat pelaksana kebijakan. Ia adalah bagian dari dinamika politik dan reproduksi kekuasaan itu sendiri.

### 1.1. Tiga Hukum Dasar Birokrasi

#### A. Jarak antara Kertas dan Lapangan (*Policy on Paper vs. Policy in Action*)

Keputusan di Istana tidak pernah identik dengan hasil di lapangan.

Setiap kebijakan mengalami proses interpretasi, negosiasi, penyesuaian, keterlambatan, penyimpangan, dan adaptasi ketika melewati berbagai lapisan pemerintahan.

Kegagalan implementasi tidak selalu disebabkan oleh korupsi atau sabotase. Keterbatasan kapasitas, konflik kewenangan, data yang tidak akurat, dan ketidaksesuaian kebijakan dengan kondisi lokal dapat menghasilkan kegagalan yang sama besarnya.

#### B. Warisan Sejarah dalam Kultur Institusi (*Institutional Path Dependence*)

Watak birokrasi **Republik 1708** dibentuk oleh sejarah panjang institusinya.

Terdapat tiga lapisan warisan historis yang memengaruhi kultur pemerintahan:

1. **Warisan kolonial:** prosedur administratif yang hierarkis, ekstraktif, sentralistis, dan berorientasi pada pengendalian penduduk serta sumber daya.
2. **Warisan rezim otoriter:** kultur kepatuhan hierarkis, sentralisasi kekuasaan, ketakutan terhadap atasan, dan kecenderungan menyampaikan kabar baik kepada pimpinan.
3. **Warisan demokrasi transaksional:** patronase politik, distribusi jabatan, kompromi koalisi, pembiayaan politik, serta hubungan timbal balik antara kekuasaan dan modal.

Warisan tersebut tidak selalu hadir dalam bentuk yang sama pada setiap institusi. Sebagian organisasi berhasil melakukan reformasi, sementara organisasi lain mempertahankan kebiasaan lama.

#### C. Tidak Hitam-Putih (*Institutional Moral Ambiguity*)

Birokrasi tidak diisi seratus persen oleh koruptor dan tidak pula oleh individu-individu idealis.

Di dalam institusi yang sama dapat ditemukan:

* Teknokrat yang menjaga disiplin fiskal.
* Birokrat karier yang menghindari risiko.
* Pejabat oportunis yang mencari rente.
* Loyalis politik yang mengamankan kepentingan partai.
* Aparatur yang mengutamakan pelayanan publik.
* Pejabat yang ingin melakukan reformasi tetapi tidak memiliki kapasitas atau dukungan.
* Individu yang berintegritas dalam satu bidang tetapi oportunis dalam bidang lain.

Mesin simulasi tidak boleh mengasumsikan bahwa karakter moral menentukan seluruh perilaku aktor.

Konteks, insentif, kapasitas, tekanan, dan hubungan kekuasaan harus turut menentukan keputusan.

---

## 2. Arsitektur Kekuasaan dan Institusi Negara

Sebelum mensimulasikan perilaku birokrasi, mesin harus mengetahui struktur negara tempat birokrasi tersebut bekerja.

Institusi bukan sekadar nama lembaga atau jabatan. Setiap institusi mempunyai dasar kewenangan, sumber daya, batas intervensi, tanggung jawab, serta hubungan dengan institusi lain.

### 2.1. Prinsip Struktur Institusional

Struktur negara **Republik 1708** menggunakan tiga prinsip:

1. **Pemisahan fungsi kekuasaan:** tidak seluruh institusi berada dalam rantai komando eksekutif.
2. **Distribusi kewenangan:** suatu kebijakan dapat memerlukan persetujuan, koordinasi, atau pengawasan dari beberapa institusi.
3. **Otonomi institusional:** setiap lembaga memiliki ruang tindakan yang ditentukan oleh dasar hukum, sumber daya, dan konfigurasi kekuasaan aktual.

### 2.2. Domain Institusi Negara

Arsitektur institusi setidaknya mencakup domain berikut:

| Domain | Cakupan |
| :--- | :--- |
| **Eksekutif** | Presiden, Wakil Presiden, kementerian, lembaga pemerintah, dan perangkat administratif |
| **Legislatif** | Parlemen, fraksi, komisi, pimpinan parlemen, serta perangkat pendukung |
| **Yudikatif** | Pengadilan, hakim, dan lembaga peradilan |
| **Lembaga independen** | Komisi, badan pengawas, regulator, dan institusi konstitusional yang memiliki independensi |
| **Pemerintah daerah** | Pemerintah provinsi, kabupaten, kota, dan perangkat daerah |
| **Aparat keamanan** | Institusi pertahanan, kepolisian, intelijen, serta struktur keamanan terkait |
| **BUMN dan badan publik** | Perusahaan negara, badan layanan publik, dan organisasi dengan kepemilikan atau mandat negara |
| **Organisasi masyarakat** | Partai politik, organisasi profesi, serikat pekerja, organisasi masyarakat sipil, dan kelompok kepentingan |

Pembagian tersebut merupakan domain arsitektural, bukan klaim bahwa semua lembaga memiliki kedudukan hukum atau tingkat independensi yang sama.

Konfigurasi konstitusional **Republik 1708** harus menentukan hubungan formal di antara seluruh domain tersebut.

### 2.3. Tiga Lapisan Kekuasaan Institusional

Setiap institusi memiliki tiga dimensi kekuasaan yang harus dihitung secara terpisah.

#### A. Kewenangan Formal (*Formal Authority*)

Kewenangan yang diberikan oleh konstitusi, undang-undang, regulasi, atau mandat kelembagaan.

Contoh:

* Presiden memiliki kewenangan mengangkat dan memberhentikan menteri sesuai ketentuan sistem pemerintahan.
* Parlemen memiliki fungsi legislasi, anggaran, dan pengawasan.
* Pengadilan memiliki kewenangan memeriksa dan memutus perkara.
* Lembaga independen memiliki mandat dan batas intervensi yang ditentukan oleh dasar pembentukannya.

#### B. Pengaruh Politik (*Political Influence*)

Kemampuan institusi atau aktor memengaruhi keputusan pihak lain melalui koalisi, legitimasi, sumber daya, hubungan patronase, dan tekanan politik.

Contoh:

* Partai koalisi dapat menghambat agenda legislasi Presiden.
* Pengusaha besar dapat memengaruhi kebijakan melalui ketergantungan investasi dan jaringan politik.
* Organisasi masyarakat dapat mengubah kalkulasi politik melalui mobilisasi publik.

#### C. Otonomi Aktual (*Actual Autonomy*)

Kemampuan institusi bertindak berdasarkan kepentingan, kapasitas, dan mekanisme internalnya tanpa sepenuhnya mengikuti kehendak aktor lain.

Contoh:

* Birokrasi karier dapat mempertahankan prosedur meskipun pimpinan politik berganti.
* Perusahaan negara dapat mempunyai kepentingan organisasi yang berbeda dari preferensi kementerian pembinanya.
* Lembaga independen dapat mempertahankan keputusan yang tidak disukai pemerintah.

Ketiga dimensi tersebut harus menjadi parameter universal untuk memodelkan hubungan kekuasaan.

> Kewenangan formal tidak otomatis menghasilkan kendali aktual.

---

## 3. Dua Entitas Berbeda: Aktor dan Organisasi

Salah satu prinsip penting dalam arsitektur **Republik 1708** adalah memisahkan individu dari organisasi tempatnya bekerja.

Keduanya memiliki perilaku dan kepentingan yang berbeda.

### 3.1. *Autonomous Agents*: Individu sebagai Agen Otonom

Setiap tokoh penting dalam pemerintahan, partai politik, lembaga negara, perusahaan, maupun masyarakat sipil dimodelkan sebagai agen otonom.

Aktor bukan menu dialog statis. Ia mempunyai tujuan, persepsi, sumber daya, hubungan, kemampuan, dan batas toleransi.

#### Tujuh Atribut Dasar Aktor

| Atribut | Fungsi dalam Mesin Simulasi | Contoh |
| :--- | :--- | :--- |
| **1. Kepentingan (*Interests*)** | Tujuan jangka pendek dan panjang yang dikejar aktor | Mengamankan posisi, menjaga disiplin fiskal, memperluas pengaruh politik |
| **2. Sumber Daya (*Resources*)** | Instrumen yang dimiliki untuk memengaruhi sistem | Anggaran, kewenangan tanda tangan, akses media, jaringan politik |
| **3. Relasi (*Relationships*)** | Hubungan sekutu, lawan, patronase, utang budi, dan ketergantungan | Menteri yang memiliki hubungan politik dengan pengusaha tambang |
| **4. Persepsi (*Perception*)** | Pemahaman subjektif aktor terhadap keadaan | Menteri percaya stok pangan aman karena hanya menerima laporan pusat |
| **5. Batas Toleransi (*Red Lines*)** | Kondisi yang memicu perlawanan, pengunduran diri, atau perubahan sikap | Pencopotan kroni, audit terhadap jaringan bisnis, pemangkasan anggaran |
| **6. Kapasitas Tindakan (*Capabilities*)** | Kemampuan teknis dan politik untuk melakukan tindakan | Memperlambat izin, mengamankan dukungan parlemen, menggerakkan jaringan |
| **7. Strategi Adaptasi (*Adaptation*)** | Kemampuan mengubah strategi ketika kondisi berubah | Memindahkan sumber rente ke kontrak logistik setelah jalur impor diaudit |

Atribut tersebut tidak semuanya bersifat permanen.

Kepentingan, persepsi, hubungan, loyalitas, dan strategi dapat berubah sepanjang permainan.

### 3.2. Parameter Perilaku Aktor

Untuk kepentingan mesin, tujuh atribut di atas dapat diturunkan menjadi parameter yang lebih terukur.

| Parameter | Fungsi |
| :--- | :--- |
| **Integritas administratif** | Kecenderungan menjaga kejujuran dan kepatuhan substantif |
| **Orientasi karier** | Prioritas terhadap jabatan, reputasi, dan kelangsungan karier |
| **Loyalitas politik** | Kecenderungan mendukung individu, partai, atau koalisi tertentu |
| **Toleransi risiko** | Kesediaan mengambil keputusan dengan konsekuensi tidak pasti |
| **Oportunisme** | Kecenderungan memanfaatkan situasi demi keuntungan pribadi atau kelompok |
| **Orientasi pelayanan publik** | Prioritas terhadap kepentingan masyarakat |
| **Kepatuhan prosedural** | Kecenderungan mengikuti prosedur formal |
| **Adaptabilitas** | Kemampuan mengubah strategi dan perilaku |
| **Ambisi kekuasaan** | Dorongan memperoleh atau mempertahankan pengaruh |
| **Kepercayaan institusional** | Tingkat kepercayaan terhadap aturan dan organisasi |

Parameter dapat menggunakan skala numerik, tetapi tidak boleh ditafsirkan sebagai ukuran moralitas absolut.

Seorang pejabat dengan integritas tinggi dapat menjadi sangat kaku. Seorang pejabat oportunis dapat memiliki kompetensi administratif yang tinggi.

Mesin harus mampu menghasilkan kombinasi karakter yang tidak sederhana.

### 3.3. Arketipe Naratif

Arketipe digunakan untuk membantu penulis skenario membangun karakter yang mudah dipahami. Arketipe bukan kelas perilaku eksklusif dalam mesin.

Contoh spektrum karakter:

* **Teknokrat:** mengutamakan data, keahlian, efisiensi, dan disiplin prosedural.
* **Broker Transaksional:** mengandalkan jaringan patronase, negosiasi, dan distribusi kepentingan.
* **Birokrat Survivor:** mengutamakan keamanan karier, stabilitas posisi, dan penghindaran risiko.
* **Sekuritis-Otoriter:** mengutamakan ketertiban melalui instrumen keamanan dan kontrol.
* **Reformis Institusional:** berusaha mengubah organisasi dan memperkuat tata kelola.
* **Politisi Administratif:** menggunakan jabatan pemerintahan untuk mempertahankan dukungan politik.
* **Pragmatis Lokal:** mengutamakan keseimbangan kepentingan dan kondisi wilayah.

Satu aktor dapat memperlihatkan beberapa kecenderungan sekaligus.

Arketipe tidak boleh membatasi kemungkinan tindakan yang tersedia bagi agen.

---

## 4. *Organizational Agency*: Organisasi sebagai Entitas yang Memiliki Perilaku

Individu bukan satu-satunya sumber dinamika birokrasi.

Organisasi memiliki rutinitas, kultur, kepentingan mempertahankan keberlangsungan, memori institusional, serta keterbatasan kapasitas yang tidak dapat dijelaskan hanya melalui karakter pimpinannya.

Seorang menteri reformis tidak otomatis mampu mengubah kementeriannya.

Ia mungkin menghadapi:

* Struktur organisasi yang terfragmentasi.
* Sistem informasi yang tidak kompatibel.
* Ketergantungan pada vendor lama.
* Kekurangan tenaga ahli.
* Anggaran yang telah terikat.
* Konflik antardirektorat.
* Prosedur administratif yang sulit diubah.
* Kultur kerja yang telah terbentuk selama puluhan tahun.

Pergantian menteri tidak otomatis menghapus seluruh persoalan tersebut.

### 4.1. Atribut Organisasi

| Parameter | Fungsi |
| :--- | :--- |
| **Kapasitas administratif** | Kemampuan menjalankan mandat organisasi |
| **Kompetensi teknis** | Ketersediaan keahlian dan tenaga profesional |
| **Integritas institusional** | Tingkat normalisasi penyimpangan dalam organisasi |
| **Fragmentasi internal** | Tingkat konflik antarsatuan organisasi |
| **Kultur organisasi** | Norma, rutinitas, dan kebiasaan kerja |
| **Ketergantungan eksternal** | Ketergantungan terhadap vendor, partai, atau aktor lain |
| **Institutional memory** | Pengetahuan dan pengalaman yang diwariskan |
| **Adaptabilitas** | Kemampuan mengubah struktur dan prosedur |
| **Disiplin koordinasi** | Kemampuan bekerja sama dengan institusi lain |
| **Ketahanan organisasi** | Kemampuan bertahan menghadapi pergantian pimpinan dan krisis |

### 4.2. Kepentingan Organisasi

Organisasi tidak selalu memiliki tujuan yang identik dengan pimpinan atau anggotanya.

Organisasi dapat mengembangkan kepentingan untuk:

* Mempertahankan anggaran.
* Mempertahankan kewenangan.
* Memperluas ruang lingkup mandat.
* Menjaga struktur jabatan.
* Mempertahankan prosedur yang sudah dikenal.
* Melindungi reputasi organisasi.
* Menghindari pengawasan eksternal.
* Mempertahankan jaringan ketergantungan.

Dengan demikian, sebuah kementerian dapat menghambat reformasi bukan karena semua pejabatnya korup, melainkan karena perubahan tersebut mengancam struktur organisasi yang telah mapan.

### 4.3. Hubungan Aktor dan Organisasi

Aktor memengaruhi organisasi, tetapi organisasi juga membatasi perilaku aktor.

Hubungan ini bersifat timbal balik.

Contoh:

1. Presiden mengangkat menteri reformis.
2. Menteri mencoba mengubah sistem pengadaan.
3. Direktorat terkait menghadapi ancaman kehilangan kewenangan.
4. Pejabat karier memperlambat perubahan melalui prosedur.
5. Menteri melakukan mutasi.
6. Mutasi memicu konflik internal.
7. Kapasitas administratif menurun sementara.
8. Reformasi akhirnya menghasilkan kemajuan atau justru kegagalan.

Mesin harus dapat mensimulasikan proses tersebut tanpa membutuhkan skenario yang menentukan seluruh hasil akhirnya.

---

## 5. Jaringan Transmisi dan Implementasi Kebijakan (*Policy Execution Network*)

Pelaksanaan kebijakan tidak berlangsung melalui satu pipa komando yang linear.

Pemerintahan modern bekerja melalui jaringan kewenangan, sumber daya, koordinasi, ketergantungan, dan pengawasan.

Satu kebijakan dapat melibatkan banyak institusi secara bersamaan.

### 5.1. Model Jaringan Implementasi

Ketika Presiden mengeluarkan kebijakan, instruksi tersebut dapat melibatkan beberapa jalur:

#### A. Jalur Regulasi

Melibatkan kementerian teknis, lembaga hukum, regulator, dan institusi yang memiliki kewenangan menyusun atau mengesahkan peraturan.

#### B. Jalur Anggaran

Melibatkan kementerian keuangan, lembaga perbendaharaan, unit perencanaan, serta mekanisme pengadaan.

#### C. Jalur Pelaksanaan

Melibatkan kementerian pelaksana, pemerintah daerah, BUMN, kontraktor, dan aparatur lapangan.

#### D. Jalur Pengawasan

Melibatkan auditor, pengawas internal, lembaga independen, penegak hukum, parlemen, media, dan masyarakat sipil.

Keempat jalur dapat bekerja secara paralel, saling menunggu, atau berkonflik.

Tidak semua kebijakan membutuhkan seluruh jalur. Komposisinya ditentukan oleh karakter kebijakan dan struktur kewenangan.

### 5.2. Tahapan Implementasi

Secara konseptual, implementasi kebijakan memiliki tahapan berikut:

```text
[KEPUTUSAN PRESIDEN]
        |
        v
[INTERPRETASI & PENYARINGAN RING 1]
        |
        v
[IDENTIFIKASI KEWENANGAN]
        |
        v
[KOORDINASI ANTARINSTITUSI]
        |
        +---------------------------+
        |                           |
        v                           v
[JALUR REGULASI]             [JALUR ANGGARAN]
        |                           |
        +-------------+-------------+
                      |
                      v
             [JALUR PELAKSANAAN]
                      |
                      v
             [IMPLEMENTASI DAERAH]
                      |
                      v
             [PELAKSANAAN LAPANGAN]
                      |
                      v
             [HASIL DAN DAMPAK]
                      |
                      v
             [PENGAWASAN & EVALUASI]
                      |
                      v
             [PERUBAHAN GROUND TRUTH]
```

Diagram tersebut menggambarkan tahapan konseptual, bukan urutan wajib yang selalu sama.

Dalam simulasi, beberapa proses dapat berjalan bersamaan. Sebagian dapat terhenti, berulang, atau kembali ke tahap sebelumnya.

### 5.3. Lima Bentuk Respons Birokrasi

| Bentuk Respons | Mekanisme | Dampak Simulasi |
| :--- | :--- | :--- |
| **1. Eksekusi Penuh (*Full Compliance*)** | Instruksi dijalankan sesuai mandat dan kapasitas yang tersedia | Kebijakan bergerak sesuai target, dengan risiko penyimpangan yang relatif rendah |
| **2. Parkir Administratif (*Slow-Walking*)** | Pelaksanaan diperlambat melalui rapat, kajian, revisi, atau koordinasi berulang | Momentum politik hilang, biaya meningkat, dan masalah dapat memburuk |
| **3. Kepatuhan Semu (*Malicious Compliance*)** | Instruksi dijalankan secara literal tetapi substansinya dikosongkan | Presiden menerima laporan keberhasilan sementara kondisi lapangan tidak berubah |
| **4. Pembelokan Rente (*Rent Capture*)** | Sumber daya kebijakan dialihkan untuk keuntungan aktor atau jaringan tertentu | Anggaran terserap, tetapi manfaat publik menurun |
| **5. Koreksi Konstruktif (*Constructive Pushback*)** | Aktor memperingatkan risiko dan mengajukan alternatif pelaksanaan | Kebijakan dapat diperbaiki atau mengalami konflik dengan pimpinan |

Respons tidak harus berasal dari satu aktor.

Satu kebijakan dapat mengalami eksekusi penuh di satu wilayah, parkir administratif di wilayah lain, dan pembelokan rente pada jalur pengadaan.

---

## 6. Diskresi dan Birokrasi Tingkat Bawah (*Street-Level Bureaucracy*)

Negara tidak hanya dijalankan oleh Presiden, menteri, dan direktur jenderal.

Negara juga dijalankan oleh individu yang berhadapan langsung dengan masyarakat.

Contohnya:

* Guru sekolah negeri.
* Dokter dan tenaga kesehatan.
* Petugas imigrasi.
* Polisi lalu lintas.
* Petugas pajak.
* Petugas pelayanan perizinan.
* Penyuluh pertanian.
* Petugas bantuan sosial.
* Aparatur administrasi kecamatan dan desa.

Mereka mempunyai peran penting karena menjadi titik pertemuan antara kebijakan negara dan kehidupan sehari-hari masyarakat.

### 6.1. Diskresi Pelaksana

Petugas lapangan sering menghadapi kondisi yang tidak sepenuhnya tercakup dalam prosedur resmi.

Mereka dapat:

* Menjalankan aturan secara kaku.
* Menggunakan diskresi untuk menyesuaikan aturan dengan keadaan.
* Menunda pelayanan karena keterbatasan kapasitas.
* Mengutamakan kelompok tertentu.
* Memanfaatkan kewenangan untuk kepentingan pribadi.
* Menyelesaikan masalah melalui mekanisme informal.

Diskresi tidak selalu berarti penyimpangan. Dalam kondisi tertentu, diskresi justru memungkinkan kebijakan bekerja.

### 6.2. Parameter Pelaksanaan Tingkat Bawah

| Parameter | Penjelasan |
| :--- | :--- |
| **Beban kerja** | Jumlah pekerjaan dibanding kapasitas petugas |
| **Ketersediaan sumber daya** | Anggaran, peralatan, fasilitas, dan tenaga |
| **Kejelasan prosedur** | Tingkat kejelasan aturan yang harus dijalankan |
| **Diskresi** | Ruang keputusan yang dimiliki pelaksana |
| **Tekanan lokal** | Pengaruh pejabat, kelompok, atau masyarakat setempat |
| **Kompetensi** | Kemampuan teknis pelaksana |
| **Integritas** | Kecenderungan menjalankan tugas secara jujur |
| **Akses masyarakat** | Kemampuan warga memperoleh pelayanan |

Simulasi tidak harus membuat setiap petugas menjadi agen individual.

Untuk efisiensi, sebagian dapat direpresentasikan sebagai kelompok pelaksana atau agregat administratif berdasarkan wilayah dan sektor.

---

## 7. Ekosistem Kekuasaan Lokal (*Local Power Ecosystem*)

**Republik 1708** bukan hanya ibu kota.

Kekuasaan di daerah terbentuk melalui interaksi pejabat terpilih, birokrasi karier, pengusaha, partai politik, aparat, organisasi masyarakat, dan jaringan informal.

Karena itu, penguasa lokal tidak boleh selalu dimodelkan sebagai satu individu yang mengendalikan seluruh wilayah.

### 7.1. Komponen Kekuasaan Lokal

| Aktor | Sumber Pengaruh |
| :--- | :--- |
| **Kepala daerah** | Mandat politik, anggaran daerah, dan kewenangan pemerintahan |
| **Sekretaris daerah** | Koordinasi birokrasi dan administrasi pemerintahan |
| **Kepala dinas** | Kewenangan teknis dan pelaksanaan program |
| **DPRD** | Legislasi, anggaran, pengawasan, dan jaringan politik |
| **Pengusaha lokal** | Modal, lapangan kerja, jaringan bisnis, dan penguasaan sumber daya |
| **Aparat keamanan wilayah** | Kapasitas keamanan dan pengaruh teritorial sesuai kewenangannya |
| **Tokoh adat dan masyarakat** | Legitimasi sosial dan pengaruh komunitas |
| **Organisasi masyarakat** | Mobilisasi massa, jaringan sosial, dan tekanan publik |
| **Broker informal** | Hubungan patronase dan transaksi kepentingan |

### 7.2. Kultur ABS dan Distorsi Laporan Daerah

Penguasa lokal dapat memiliki insentif untuk melaporkan bahwa wilayahnya aman, kondusif, dan berhasil menjalankan program pusat.

Insentif tersebut dapat muncul karena:

* Ketergantungan terhadap transfer anggaran.
* Kepentingan mempertahankan jabatan.
* Tekanan dari pemerintah pusat.
* Kompetisi antardaerah.
* Perlindungan jaringan bisnis.
* Kepentingan pemilu lokal.

Akibatnya, konflik agraria, kelangkaan pangan, kerusakan lingkungan, atau ketimpangan pelayanan dapat tidak terlihat dalam laporan resmi.

Namun, tidak seluruh pemerintah daerah harus memiliki kecenderungan tersebut.

Sebagian kepala daerah dapat melaporkan kondisi buruk secara terbuka karena membutuhkan intervensi pusat, memiliki integritas, atau sedang berkonflik dengan kelompok lokal yang berkepentingan.

### 7.3. Kekosongan Kekuasaan

Ketika pemerintah pusat menunda keputusan atau mengabaikan persoalan tertentu, aktor lokal tidak otomatis berhenti bertindak.

Kekosongan kewenangan atau perhatian dapat diisi oleh:

* Pejabat lokal.
* Jaringan bisnis.
* Organisasi masyarakat.
* Aparat.
* Kelompok politik.
* Aktor informal.

Dalam kondisi tertentu, pembiaran pusat dapat memperkuat kekuasaan lokal yang sebelumnya terbatas.

> Abai adalah keputusan yang memiliki konsekuensi.

---

## 8. Ring 1 Istana dan Ekonomi Perhatian (*Information Gatekeeping*)

Di sekitar Presiden terdapat lingkaran dalam yang mengendalikan akses, jadwal, komunikasi, dan distribusi informasi.

Ring 1 dapat mencakup Sekretaris Kabinet, Sekretaris Negara, penasihat, staf khusus, juru bicara, dan pimpinan lembaga intelijen sesuai struktur pemerintahan **Republik 1708**.

Mereka tidak selalu memiliki kewenangan formal yang besar, tetapi dapat mempunyai pengaruh aktual yang sangat besar.

### 8.1. Kurasi Informasi

Ring 1 mengatur:

* Dokumen yang masuk ke meja Presiden.
* Urutan prioritas berkas.
* Ringkasan laporan.
* Informasi yang perlu ditindaklanjuti.
* Informasi yang dianggap tidak mendesak.
* Jadwal pertemuan dengan pejabat dan pihak eksternal.

Kepentingan personal atau politik Ring 1 dapat memengaruhi informasi yang diterima Presiden.

Contohnya, laporan mengenai konflik lahan yang melibatkan perusahaan terafiliasi dengan partai koalisi dapat ditempatkan di bawah laporan pembangunan infrastruktur.

### 8.2. Monopoli Akses Audiensi

Ring 1 dapat memengaruhi siapa yang mudah menemui Presiden dan siapa yang kesulitan mendapatkan akses.

Akibatnya:

* Menteri reformis dapat kehilangan kesempatan menyampaikan peringatan.
* Akademisi independen tidak mendapat audiensi.
* Aktivis masyarakat sipil kesulitan menyampaikan informasi lapangan.
* Pengusaha yang memiliki hubungan dekat dengan Istana mendapat akses lebih besar.

### 8.3. *Plausible Deniability*

Dalam urusan sensitif, Presiden dapat menggunakan bahasa yang ambigu.

Contoh:

> *"Saya tidak mau tahu teknisnya. Pastikan besok situasi kondusif."*

Pernyataan tersebut tidak selalu merupakan perintah eksplisit untuk melakukan tindakan ilegal.

Namun, bawahan dapat menerjemahkannya berdasarkan kepentingan, persepsi, dan ekspektasi terhadap Presiden.

Jika terjadi pelanggaran, Presiden dapat mengaku tidak pernah memerintahkan tindakan tersebut.

Mekanisme ini harus menghasilkan konsekuensi terhadap:

* Kepercayaan internal.
* Rantai komando.
* Akuntabilitas.
* Legitimasi politik.
* Risiko hukum.
* Perilaku aparat.

Mesin tidak boleh mengasumsikan bahwa seluruh tindakan bawahan otomatis menjadi tanggung jawab personal Presiden, ataupun sebaliknya menganggap Presiden bebas dari konsekuensi hanya karena tidak mengeluarkan perintah tertulis.

---

## 9. Mesin Epistemik: Dari Realitas Menuju Pengetahuan Presiden

Mesin epistemik merupakan lapisan yang mengubah kondisi internal dunia (*Ground Truth*) menjadi informasi yang dapat diterima dan dipahami Presiden.

Prinsip dasarnya:

> Tidak ada sumber yang mahatahu dan tidak ada sumber yang selalu berbohong.

Setiap sumber memiliki cakupan pengamatan, keterbatasan, kepentingan, akses, serta tingkat keandalan yang berbeda.

### 9.1. Lima Lapisan Transformasi Informasi

#### Layer A — *Ground Truth*

Kondisi objektif dunia yang diketahui mesin simulasi.

Contoh:

* Margin rente impor energi mencapai 18%.
* Distribusi pangan terganggu di sejumlah wilayah.
* Konflik agraria telah berlangsung selama beberapa bulan.
* Sejumlah warga menjadi korban bencana akibat kerusakan lingkungan.

*Ground Truth* tidak otomatis diketahui Presiden maupun seluruh aktor.

#### Layer B — *Observation Layer*

Aktor dan institusi mengamati sebagian realitas sesuai posisi, akses, kemampuan, dan wilayah kerjanya.

Contoh:

* Gubernur mengetahui situasi di wilayahnya.
* Menteri mengetahui laporan sektor terkait.
* Auditor mengetahui transaksi yang masuk dalam ruang lingkup pemeriksaannya.
* Aktivis mengetahui kesaksian warga.
* Intelijen memiliki akses terhadap informasi tertentu yang tidak dimiliki kementerian.

Tidak ada satu sumber yang otomatis mengamati keseluruhan kondisi.

#### Layer C — *Interpretation and Filtering Layer*

Informasi yang diamati mengalami proses interpretasi dan penyaringan.

Penyebabnya dapat berupa:

1. Kebohongan disengaja.
2. Bias kepentingan.
3. Keterbatasan observasi.
4. Keterlambatan informasi.
5. Kesalahan interpretasi.
6. Kegagalan sistem pencatatan.
7. Tekanan organisasi.
8. Ketakutan terhadap konsekuensi politik.

#### Layer D — *Witness and Reporting Layer*

Hasil interpretasi menjadi laporan, dokumen, memo, atau komunikasi.

Contohnya:

* Memo Menteri.
* Ringkasan Sekretaris Kabinet.
* Laporan intelijen.
* Hasil audit.
* Laporan pemerintah daerah.
* Berita media.
* Pernyataan organisasi masyarakat sipil.
* Kesaksian warga.

#### Layer E — *Presidential Knowledge Layer*

Presiden menerima sebagian informasi berdasarkan akses, jadwal, prioritas, hubungan politik, dan kapasitas perhatiannya. Rincian mekanik *attribute masking* ala *Football Manager* (level `L0–L4`, bahasa rentang seperti *"diduga dekat"* → *"terbukti dekat"*, **Papan Data Daerah**, 7 kanal pemantauan, dan peluruhan data usang) dijabarkan di [Design_System_Pengetahuan_Berbasis_Pemantauan.md](./Design_System_Pengetahuan_Berbasis_Pemantauan.md).

Informasi yang tersedia di layar pemain bukan representasi lengkap dari dunia.

Ia merupakan hasil perjalanan panjang dari realitas hingga menjadi pengetahuan yang dapat digunakan untuk mengambil keputusan.

### 9.2. Enam Sumber Distorsi Informasi

| Sumber Distorsi | Penjelasan | Contoh |
| :--- | :--- | :--- |
| **Kebohongan disengaja** | Aktor secara sadar menyampaikan informasi palsu | Menteri menyembunyikan penyimpangan pengadaan |
| **Bias kepentingan** | Aktor memilih informasi yang menguntungkan posisinya | Menteri menonjolkan serapan anggaran |
| **Keterbatasan observasi** | Sumber hanya mengetahui sebagian realitas | Gubernur tidak mengetahui masalah di kabupaten lain |
| **Keterlambatan** | Informasi sudah tidak sesuai kondisi terbaru | Data stok pangan dua bulan sebelumnya |
| **Kesalahan interpretasi** | Data benar tetapi kesimpulannya keliru | Kenaikan stok nasional dianggap menjamin distribusi merata |
| **Kegagalan sistem informasi** | Data tidak tercatat, terduplikasi, atau tidak terintegrasi | Sistem bantuan sosial menggunakan basis data berbeda |

Penting untuk membedakan kebohongan dari ketidaktahuan.

Tidak semua laporan yang salah merupakan hasil manipulasi.

### 9.3. Matriks Karakteristik Sumber

| Sumber | Bias atau Keterbatasan Potensial | Kondisi yang Meningkatkan Keandalan |
| :--- | :--- | :--- |
| **Sekretaris Kabinet** | Melindungi stabilitas Istana dan kepentingan Ring 1 | Audit acak dan perlindungan terhadap pembawa kabar buruk |
| **Menteri Teknis** | Cenderung membela kinerja kementerian | Transparansi data dan mekanisme evaluasi independen |
| **Badan Intelijen** | Potensi pembesaran ancaman dan bias keamanan | Pemeriksaan data mentah dan pengawasan yang memadai |
| **BPK** | Fokus pada pemeriksaan pengelolaan dan tanggung jawab keuangan negara | Akses dokumen, independensi, dan ruang lingkup pemeriksaan yang memadai |
| **BPKP dan Inspektorat** | Fokus pengawasan internal sesuai mandat masing-masing | Independensi profesional dan akses informasi |
| **KPK dan penegak hukum** | Memiliki akses investigatif sesuai kewenangan, tetapi tidak mengetahui seluruh realitas negara | Independensi, bukti yang memadai, dan perlindungan proses hukum |
| **Masyarakat sipil** | Akses sektoral dan geografis yang tidak selalu merata | Jaringan pelapor, kebebasan pers, dan akses data |
| **Media** | Ketergantungan sumber, kepentingan pemilik, dan tekanan politik | Independensi redaksi dan verifikasi |
| **Verifikasi lapangan** | Akurat untuk lokasi tertentu, tetapi cakupannya terbatas | Akses langsung dan tidak adanya pengaturan seremonial |

Sumber tidak boleh diberi nilai keandalan permanen.

Keandalan harus bergantung pada konteks, akses, sejarah laporan, dan karakteristik informasi yang sedang diperiksa.

### 9.4. Triangulasi Informasi

Presiden dapat membandingkan beberapa sumber untuk memperoleh pemahaman yang lebih mendekati *Ground Truth*.

Contoh:

| Sumber | Informasi |
| :--- | :--- |
| **Menteri Perdagangan** | Stok nasional beras mencukupi |
| **Gubernur** | Beberapa kabupaten mengalami kelangkaan |
| **Organisasi masyarakat sipil** | Distribusi terganggu akibat penimbunan |
| **Media lokal** | Harga beras meningkat tajam |
| **Verifikasi lapangan** | Gudang memiliki stok, tetapi distribusi ke pasar tidak berjalan |

Seluruh laporan tersebut dapat benar dalam cakupan pengamatannya masing-masing.

Masalahnya adalah bagaimana informasi parsial menghasilkan pemahaman yang keliru ketika disimpulkan secara terburu-buru.

Triangulasi bukan mekanisme untuk menemukan satu sumber yang selalu benar. Ia merupakan proses mengurangi ketidakpastian melalui perbandingan bukti.

### 9.5. Atribut Data Laporan (Pemisahan `public` vs `hidden`)

Sesuai kontrak keadilan epistemik di `Experience_Design.md` §3.2 dan `U-10`, setiap artefak/laporan wajib memisahkan atribut yang **boleh terlihat pemain** dan atribut yang **hanya ada di dalam mesin**:

| Kelompok | Field | Fungsi |
| :--- | :--- | :--- |
| **`public`** *(terlihat pemain)* | `source_actor`, `source_institution` | Pengirim dan jabatan/institusi asal |
| **`public`** *(terlihat pemain)* | `document_time`, `arrival_time` | Tanggal dokumen dan tanggal diterima Presiden |
| **`public`** *(terlihat pemain)* | `observation_scope`, `claimed_event_time` | Cakupan wilayah/sektor dan waktu kejadian menurut sumber |
| **`public`** *(terlihat pemain)* | `confidence_tone`, `evidence_refs` | Nada keyakinan dalam kalimat & rujukan eksplisit dokumen lain |
| **`hidden`** *(mesin saja)* | `true_event_time`, `true_observation_time` | Waktu kejadian dan pengumpulan data yang sebenarnya |
| **`hidden`** *(mesin saja)* | `accuracy`, `completeness` | Ketepatan dan kelengkapan dibanding *Ground Truth* |
| **`hidden`** *(mesin saja)* | `bias_direction`, `manipulation_intent` | Arah bias kepentingan dan ada/tidaknya niat manipulasi |
| **`hidden`** *(mesin saja)* | `uncertainty_score`, `causal_links` | Skor ketidakpastian dan keterkaitan kausal antarperistiwa |

* Atribut `hidden` **dilarang keras bocor** ke UI melalui warna, ikon, urutan, atau label.
* **`U-10`:** Teks artefak (baik dari templat maupun sumber lain) tidak boleh mengarang fakta yang tidak ada dalam data simulasi.
* Nilai tersebut dapat berubah sesuai kondisi simulasi pada *artefak baru*; artefak yang sudah diterima Presiden bersifat tetap (*immutable*).

---

## 10. Dinamika Internal Kabinet dan Konflik Kekuasaan

Kabinet merupakan koalisi sementara dari berbagai kepentingan.

Menteri dapat bekerja sama dalam satu kebijakan dan saling berkompetisi dalam kebijakan lain.

### 10.1. Konflik Antarkementerian

Konflik dapat terjadi karena:

* Tumpang tindih kewenangan.
* Perebutan anggaran.
* Perbedaan prioritas.
* Konflik kepentingan politik.
* Perbedaan interpretasi data.
* Kompetisi pengaruh terhadap Presiden.
* Ketergantungan pada jaringan bisnis berbeda.

Konflik tidak selalu bersifat personal.

Dua menteri dapat saling berkonflik karena mandat institusi mereka menghasilkan kepentingan yang berbeda.

### 10.2. Perang Bocoran Informasi (*Leaking Wars*)

Ketika dua aktor berebut proyek, anggaran, atau pengaruh, salah satu pihak dapat membocorkan dokumen rahasia atau informasi yang merugikan lawannya.

Tujuan kebocoran dapat berupa:

* Menjatuhkan reputasi lawan.
* Memaksa Presiden melakukan *reshuffle*.
* Mengalihkan perhatian publik.
* Melindungi kepentingan sendiri.
* Menghambat kebijakan tertentu.
* Membuka penyimpangan yang sebelumnya tersembunyi.

Kebocoran tidak selalu berasal dari pihak yang memiliki integritas tinggi. Bahkan aktor oportunis dapat membocorkan kejahatan pihak lain demi keuntungan politiknya sendiri.

### 10.3. Dilema *Reshuffle* Kabinet

Pencopotan menteri bukan keputusan tanpa biaya.

Konsekuensinya dapat berupa:

* Penarikan dukungan partai koalisi.
* Penjegalan legislasi.
* Gangguan koordinasi kementerian.
* Kebocoran informasi internal.
* Perubahan jaringan patronase.
* Konflik dengan kelompok bisnis.
* Hilangnya kompetensi administratif yang dimiliki pejabat lama.

Namun mempertahankan menteri yang bermasalah juga memiliki konsekuensi.

Presiden harus mempertimbangkan stabilitas politik, kapasitas organisasi, legitimasi publik, dan risiko jangka panjang.

### 10.4. Politik Karier dan Suksesi

Birokrat karier tidak selalu memiliki loyalitas personal terhadap Presiden.

Mereka mempunyai kepentingan mempertahankan karier, reputasi profesional, posisi, dan masa depan setelah pergantian pemerintahan.

Mekanisme yang memengaruhi perilaku mereka:

* Mutasi dan promosi.
* Pengisian jabatan strategis.
* Perlindungan pejabat.
* Kompetisi antarkelompok internal.
* Regenerasi kepemimpinan.
* Pergeseran koalisi politik.
* Peralihan loyalitas ketika pemerintahan berganti.

#### Sindrom Bebek Lumpuh

Pada periode kedua, terutama menjelang akhir masa jabatan, aktor politik mulai memperhitungkan pemerintahan berikutnya.

Menteri, pimpinan aparat, pejabat karier, dan penguasa daerah dapat mulai mengukur peluang politik masa depan.

Akibatnya, mereka mungkin:

* Menghindari keputusan berisiko.
* Memperlambat kebijakan kontroversial.
* Membangun hubungan dengan calon penerus.
* Menjaga jarak dari keputusan Presiden.
* Mengalihkan dukungan politik.
* Mengamankan kepentingan pribadi dan organisasi.

Mekanisme ini tidak harus terjadi secara seragam. Sebagian aktor tetap loyal, sebagian bersikap pragmatis, dan sebagian mulai mempersiapkan suksesi.

---

## 11. Erosi dan Reformasi Birokrasi (*Silent Systemic Drift*)

Keputusan Presiden dalam mengelola birokrasi secara perlahan mengubah kapasitas negara.

Dampaknya dapat baru terasa bertahun-tahun kemudian.

### 11.1. Kelumpuhan karena Ketakutan (*Fear-Induced Paralysis*)

Jika Presiden terlalu sering menggunakan aparat, intelijen, atau penegak hukum untuk memaksakan kepatuhan politik, birokrat akan mengembangkan perilaku defensif.

Dampak:

* Pejabat enggan mengambil keputusan.
* Inovasi administratif menurun.
* Semua keputusan memerlukan persetujuan berlapis.
* Informasi buruk disembunyikan.
* Kesalahan kecil dianggap ancaman karier.
* Negara tampak patuh tetapi kehilangan kemampuan eksekusi.

### 11.2. Normalisasi Rente (*Institutionalized Corruption*)

Pembiaran berulang terhadap penyimpangan dapat mengubah perilaku menyimpang menjadi norma organisasi.

Contoh:

* *Mark-up* pengadaan.
* Suap perizinan.
* Pembagian proyek.
* Manipulasi laporan.
* Konflik kepentingan.
* Penggunaan vendor kroni.

Setelah berlangsung lama, penyimpangan tidak lagi bergantung pada satu individu.

Ia menjadi bagian dari rutinitas organisasi dan jaringan kepentingan.

### 11.3. Profesionalisasi Bertahap (*Weberian Drift*)

Sebaliknya, reformasi yang konsisten dapat meningkatkan kapasitas negara.

Mekanismenya meliputi:

* Perlindungan terhadap pembawa kabar buruk.
* Rekrutmen berbasis kompetensi.
* Promosi berdasarkan kinerja.
* Transparansi pengadaan.
* Pengawasan independen.
* Penguatan kapasitas administratif.
* Pengurangan konflik kepentingan.
* Peningkatan kualitas data dan sistem informasi.

Hasilnya tidak selalu langsung terlihat.

Reformasi dapat menimbulkan resistensi jangka pendek sebelum menghasilkan peningkatan kapasitas dalam jangka panjang.

### 11.4. *Institutional Memory*

Organisasi mewarisi pengalaman dari keputusan dan peristiwa sebelumnya.

Contoh:

* Kementerian yang pernah mengalami skandal pengadaan menjadi lebih berhati-hati.
* Birokrasi yang sering mengalami pergantian pimpinan kehilangan kesinambungan program.
* Daerah yang pernah mengalami konflik agraria mengembangkan mekanisme penyelesaian informal.
* Lembaga yang pernah diintervensi politik menjadi lebih defensif.

Memori institusional harus memengaruhi respons organisasi terhadap kebijakan baru.

---

## 12. Struktur Data Deklaratif untuk Kontributor *Open-Source*

Arsitektur data harus memungkinkan kontributor menambahkan institusi, aktor, organisasi, hubungan, dan laporan tanpa harus mengubah kode mesin inti.

Struktur data konseptual:

```text
data/
├── institutions/
│   ├── executive/
│   ├── legislative/
│   ├── judiciary/
│   ├── independent_agencies/
│   ├── security/
│   ├── local_government/
│   └── state_owned_enterprises/
│
├── actors/
│   ├── president/
│   ├── cabinet/
│   ├── civil_servants/
│   ├── political_elites/
│   ├── local_elites/
│   ├── business_elites/
│   └── civil_society/
│
├── organizations/
│   ├── organizational_culture/
│   ├── administrative_capacity/
│   ├── institutional_memory/
│   └── internal_factions/
│
├── relationships/
│   ├── authority/
│   ├── political_alliance/
│   ├── patronage/
│   ├── dependency/
│   └── institutional_conflict/
│
├── policies/
│   ├── mandates/
│   ├── implementation/
│   └── regulations/
│
├── epistemic/
│   ├── information_sources/
│   ├── report_templates/
│   ├── distortion_models/
│   └── verification_rules/
│
└── scenarios/
    ├── initial_conditions/
    ├── institutional_history/
    └── actor_profiles/
```

Struktur tersebut merupakan usulan pemisahan domain. Penamaan direktori dan format implementasi final dapat mengikuti arsitektur repositori.

### 12.1. Prinsip Pemisahan Data Statis dan Dinamis

* **Data statis** menjelaskan karakteristik awal suatu entitas.
* **Data dinamis** menjelaskan perubahan entitas selama permainan.

Contoh:

* Integritas awal seorang menteri merupakan bagian dari profil awal.
* Perubahan integritas akibat tekanan politik merupakan kondisi dinamis.
* Hubungan awal dengan pengusaha merupakan data awal.
* Perubahan hubungan akibat konflik kepentingan merupakan kondisi dinamis.
* Kapasitas awal kementerian merupakan kondisi awal.
* Penurunan kapasitas akibat pergantian pegawai atau krisis merupakan perubahan dinamis.

Profil tidak boleh menjadi tempat menyimpan seluruh kondisi permainan.

Mesin harus dapat memperbarui kondisi aktor dan organisasi tanpa mengubah definisi awalnya.

### 12.2. Contoh Skema Aktor

Contoh konseptual:

```yaml
id: actor_minister_energy_001

identity:
  name: "Nama Tokoh"
  position: "Menteri Energi"
  institution: "Ministry of Energy"
  background: "Teknokrat sektor energi"

archetypes:
  - technocrat
  - career_oriented

interests:
  primary:
    - maintain_ministerial_position
    - energy_security
  secondary:
    - improve_administrative_efficiency

behavior:
  administrative_integrity: 82
  career_orientation: 70
  political_loyalty: 55
  risk_tolerance: 40
  opportunism: 25
  public_service_orientation: 85
  procedural_compliance: 90
  adaptability: 65

capabilities:
  formal_authority:
    - propose_sector_regulation
    - manage_ministerial_budget
  execution_capacity: 75
  information_access: 80

red_lines:
  - unlawful_presidential_instruction
  - direct_interference_in_technical_audit

relationships:
  political_allies: []
  institutional_rivals: []
  dependencies: []

epistemic:
  observation_scope:
    - energy_sector
  reporting_bias: 0.15

succession:
  ambition_after_presidency: low
  career_security_priority: high
```

Angka dan nilai di atas hanya ilustrasi. Skema final harus menetapkan tipe data, rentang nilai, aturan validasi, serta mekanisme pembaruan.

---

## 13. Prinsip Interaksi dengan *Design System Kelindan*

Sistem birokrasi bukan subsistem yang hanya bekerja ketika Presiden memberikan instruksi.

Kementerian tetap menjalankan rutinitasnya. Parlemen tetap bersidang. Pengadilan tetap menangani perkara. Pemerintah daerah tetap membuat keputusan. Perusahaan tetap melakukan aktivitas ekonomi. Masyarakat tetap bereaksi.

Dunia terus bergerak sekalipun Presiden tidak mengambil tindakan.

### 13.1. Hubungan dengan Kelindan

Birokrasi berinteraksi dengan domain Kelindan melalui:

* Kekuasaan dan institusi.
* Ekonomi politik.
* Kehidupan masyarakat.
* Hukum dan aparat.
* Sosiologi dan respons publik.
* Ekologi dan sumber daya.
* Budaya dan informasi.

Contoh:

Presiden memutuskan membongkar kartel impor energi.

Konsekuensi dapat meliputi:

1. Perubahan jaringan patronase.
2. Konflik antara kementerian teknis dan kelompok bisnis.
3. Penurunan pasokan sementara.
4. Kenaikan harga energi.
5. Protes masyarakat.
6. Tekanan terhadap anggaran negara.
7. Perang bocoran informasi.
8. Pergeseran dukungan politik.
9. Perubahan perilaku birokrasi.
10. Adaptasi aktor rente ke sektor lain.

Tidak seluruh konsekuensi harus terjadi. Hasil bergantung pada kondisi awal, jaringan aktor, kapasitas institusi, waktu, dan respons sistem.

### 13.2. Hubungan dengan Mesin Epistemik

Perubahan *Ground Truth* tidak otomatis terlihat oleh Presiden.

Mesin epistemik menentukan:

* Siapa yang mengamati perubahan.
* Kapan informasi diperoleh.
* Bagaimana informasi ditafsirkan.
* Apakah laporan dimanipulasi.
* Kapan informasi sampai kepada Istana.
* Apakah Presiden memiliki kesempatan memverifikasinya.

Dengan demikian, pemain tidak hanya mengelola negara. Ia juga harus memahami negara yang sedang dikelolanya.

---

## 14. Prinsip Desain dan Batasan Implementasi

Untuk menjaga konsistensi simulasi, pengembangan sistem birokrasi harus mengikuti prinsip berikut.

1. **Tidak Semua Konflik Berasal dari Korupsi:** Perbedaan kepentingan, keterbatasan kapasitas, konflik kewenangan, dan kesalahan interpretasi dapat menghasilkan kegagalan tanpa aktor yang secara sengaja melakukan sabotase.
2. **Tidak Semua Institusi Berada dalam Rantai Komando Presiden:** Kewenangan formal, independensi, dan otonomi aktual harus direpresentasikan secara eksplisit.
3. **Tidak Semua Aktor Mengetahui *Ground Truth*:** Setiap agen mempunyai informasi parsial dan persepsi subjektif.
4. **Organisasi Tidak Sama dengan Pemimpinnya:** Pergantian pimpinan tidak otomatis mengubah kultur, kapasitas, dan memori institusi.
5. **Implementasi Tidak Selalu Linear:** Kebijakan dapat berjalan melalui beberapa jalur secara paralel, mengalami hambatan, dan kembali ke tahap sebelumnya.
6. **Reformasi Memiliki Biaya dan Jeda Waktu:** Perubahan birokrasi tidak menghasilkan peningkatan kapasitas secara instan.
7. **Dunia Tetap Bergerak Tanpa Intervensi Presiden:** Rutinitas institusional, aktivitas aktor, dan dinamika sosial tetap berlangsung.
8. **Informasi Tidak Sama dengan Realitas:** Dokumen di meja Presiden adalah representasi parsial dari keadaan dunia.
9. **Tidak Semua Perilaku Harus Ditentukan oleh Penulis Skenario:** Mesin harus mampu menghasilkan interaksi dan konsekuensi yang tidak ditulis secara eksplisit sebelumnya.
10. **Kompleksitas Harus Memiliki Konsekuensi Simulatif:** Parameter hanya perlu dibuat apabila dapat memengaruhi keputusan, interaksi, perubahan kondisi, atau informasi yang tersedia bagi pemain.

---

## 15. Tahapan Pengembangan Sistem

Dokumen ini merupakan fondasi konseptual. Implementasi teknis perlu dilakukan secara bertahap.

### Tahap 1 — *Institutional Mapping*

Menyusun anatomi negara **Republik 1708**:

* Struktur eksekutif.
* Struktur legislatif.
* Struktur yudikatif.
* Lembaga independen.
* Pemerintah daerah.
* Aparat keamanan.
* BUMN dan badan publik.
* Organisasi masyarakat.

**Hasil:** peta institusi, kewenangan, dan hubungan antarlembaga.

### Tahap 2 — *Agent and Organization Model*

Menyusun model aktor dan organisasi secara terpisah.

**Hasil:**

* Skema atribut agen.
* Skema organisasi.
* Hubungan aktor dan organisasi.
* Model perubahan perilaku.
* Model memori institusional.

### Tahap 3 — *Policy Execution Network*

Menyusun mekanisme transmisi dan implementasi kebijakan.

**Hasil:**

* Model kewenangan.
* Model koordinasi.
* Model anggaran.
* Model pelaksanaan.
* Model pengawasan.
* Model hambatan dan diskresi.

### Tahap 4 — *Epistemic Engine*

Menyusun mekanisme perubahan *Ground Truth* menjadi informasi yang diterima Presiden.

**Hasil:**

* Model observasi.
* Model sumber informasi.
* Model distorsi.
* Model keterlambatan.
* Model verifikasi.
* Model triangulasi.

### Tahap 5 — *Institutional Drift*

Menyusun mekanisme perubahan kapasitas negara sepanjang waktu.

**Hasil:**

* Model reformasi birokrasi.
* Model normalisasi rente.
* Model ketakutan administratif.
* Model regenerasi dan suksesi.
* Model pewarisan institusional.

### Tahap 6 — *Scenario Validation*

Menguji seluruh sistem melalui kebijakan yang berbeda.

Contoh skenario pengujian:

1. Reformasi pengadaan energi.
2. Digitalisasi distribusi bantuan sosial.
3. Pembangunan kawasan industri.
4. Penanganan bencana ekologis.
5. Reformasi kepolisian.
6. Konflik antara pemerintah pusat dan daerah.
7. Krisis pangan nasional.

Tujuannya bukan memastikan skenario selalu menghasilkan akhir tertentu, melainkan menguji apakah mekanisme menghasilkan konsekuensi yang masuk akal dan konsisten.

---

## 16. Referensi Konseptual

Referensi berikut dapat digunakan kontributor sebagai landasan pengembangan sistem.

| Referensi | Relevansi |
| :--- | :--- |
| **Michael Lipsky — *Street-Level Bureaucracy*** | Diskresi dan perilaku aparatur pelaksana di lapangan |
| **James Q. Wilson — *Bureaucracy*** | Perilaku organisasi pemerintah dan dinamika institusional |
| **B. Guy Peters — *The Politics of Bureaucracy*** | Birokrasi sebagai institusi politik |
| **James C. Scott — *Seeing Like a State*** | Penyederhanaan realitas oleh negara dan kegagalan perencanaan |
| **Max Weber — *Economy and Society*** | Otoritas, birokrasi rasional-legal, dan struktur administrasi |
| **Douglass North — *Institutions, Institutional Change and Economic Performance*** | Institusi, perubahan kelembagaan, dan ketergantungan historis |
| **Graham Allison — *Essence of Decision*** | Pengambilan keputusan melalui model aktor rasional, proses organisasi, dan politik birokrasi |

Referensi tersebut bukan aturan mekanika yang harus diadopsi secara utuh. Kontributor dapat mengadaptasi, mengkritik, atau mengembangkan model berdasarkan kebutuhan simulasi.

---

## 17. Prinsip Akhir: Presiden Tidak Mengendalikan Seluruh Negara

**Republik 1708** tidak ingin menjadikan birokrasi sebagai kumpulan tombol yang dapat ditekan pemain untuk mengubah kondisi negara.

Presiden memiliki kekuasaan, tetapi kekuasaan tersebut selalu bekerja melalui institusi, manusia, organisasi, dan jaringan kepentingan.

* Seorang Presiden dapat memiliki visi pembangunan yang baik tetapi tidak mampu melaksanakannya.
* Ia dapat memiliki kabinet yang loyal tetapi mewarisi organisasi yang telah kehilangan kapasitas.
* Ia dapat mengeluarkan kebijakan yang tepat tetapi menerima informasi yang keliru.
* Ia dapat memenangkan konflik politik tetapi merusak institusi yang seharusnya menjaga negara.
* Sebaliknya, ia dapat mengabaikan suatu persoalan dan mendapati bahwa aktor lain telah mengambil keputusan yang mengubah masa depan negara.

Karena itu, prinsip utama sistem ini adalah:

> **Presiden tidak memerintah sebuah mesin. Ia memimpin sebuah negara yang telah memiliki kehidupan, kepentingan, sejarah, dan kehendaknya sendiri.**

Dan seperti dalam kenyataan, tidak seluruh kehendak negara dapat diketahui, diarahkan, atau dikendalikan oleh orang yang sedang duduk di kursi Presiden.
