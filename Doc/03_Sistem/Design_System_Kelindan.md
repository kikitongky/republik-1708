# DESIGN SYSTEM KELINDAN: JARINGAN SEBAB-AKIBAT & EFEK DOMINO

**Proyek:** Simulator Presiden Republik 1708  
**Jenis Dokumen:** Arsitektur Kausalitas Sistemik (*Systemic Interconnectivity & Domino Architecture*)  
**Peran Dokumen:** Panduan bagi Perancang Sistem, Penulis Skenario, dan Kontributor Open-Source untuk merancang hubungan antarvariabel, interaksi aktor, umpan balik, dan konsekuensi kebijakan tanpa mengandalkan rangkaian sebab-akibat linear yang telah ditentukan.  
**Sifat Proyek:** Open-Source / Gotong Royong  
**Status:** Dokumen konseptual untuk pengembangan arsitektur simulasi.

---

## 1. Prinsip Dasar Kelindan: Tidak Ada Variabel yang Berdiri Sendiri

Di dalam **Republik 1708**, dunia tidak bekerja seperti daftar menu yang terpisah-pisah. Tidak ada kebijakan ekonomi yang murni ekonomi, tidak ada operasi keamanan yang murni keamanan, dan tidak ada pidato yang berhenti sebagai kata-kata.

Keputusan di ruang Istana dapat merambat melalui birokrasi, pasar, rantai pasok, dan institusi negara, kemudian memengaruhi kehidupan privat masyarakat. Respons masyarakat dan tindakan aktor lain selanjutnya dapat menghasilkan tekanan baru yang kembali memengaruhi pemerintahan.

Seluruh simulasi dibangun di atas prinsip **jaringan kausal dinamis (*Dynamic Causal Network*)**.

Jaringan ini terdiri atas variabel, aktor, institusi, tindakan, kondisi, dan peristiwa yang saling memengaruhi. Hubungan di antara mereka tidak selalu menghasilkan konsekuensi yang sama. Dampaknya bergantung pada keadaan dunia, kapasitas aktor, waktu, serta interaksi dengan faktor-faktor lain.

### 1.1. Siklus dasar kelindan

```text
              KONDISI DUNIA
      Sejarah, ekonomi, masyarakat,
       institusi, dan geopolitik
                   |
                   v
           AKTOR & INSTITUSI
      Presiden, menteri, partai,
      oligarki, aparat, masyarakat
                   |
                   v
          TINDAKAN & INTERAKSI
      Kebijakan, negosiasi, investasi,
      sabotase, protes, pengabaian
                   |
                   v
          PERUBAHAN KONDISI
      Fiskal, harga, legitimasi,
      kapasitas institusi, ekologi
                   |
                   v
          PERISTIWA & DAMPAK
      Krisis, konflik, kesempatan,
      perubahan perilaku masyarakat
                   |
                   v
          RESPONS AKTOR LAIN
      Adaptasi, perlawanan, kompromi,
      eksploitasi, atau pembiaran
                   |
                   +-----------> Siklus berikutnya
```

Siklus tersebut tidak hanya berlangsung melalui keputusan Presiden. Aktor nonpresiden juga dapat memulai tindakan dan menghasilkan peristiwa tanpa menunggu arahan Istana.

### 1.2. Lima prinsip dasar

1. **Interdependensi:** Perubahan pada satu variabel dapat memengaruhi variabel lain di berbagai domain.
2. **Ketidakpastian:** Hubungan kausal tidak selalu menghasilkan dampak yang sama. Hasil bergantung pada kondisi dan interaksi yang sedang berlangsung.
3. **Keterlambatan:** Konsekuensi dapat muncul segera, bertahap, atau bertahun-tahun setelah suatu keputusan.
4. **Agensi otonom:** Aktor memiliki kepentingan, sumber daya, pengetahuan, dan kemampuan bertindak sendiri.
5. **Umpan balik:** Dampak suatu tindakan dapat mengubah kondisi yang kemudian memengaruhi tindakan berikutnya.

---

## 2. Arsitektur Jaringan Kausal

Kelindan tidak dibangun sebagai lima sistem yang berdiri sendiri. Lima rantai domino utama merupakan contoh jalur interaksi dari satu jaringan simulasi yang sama.

### 2.1. Domain utama simulasi

| Domain | Ruang lingkup |
| :--- | :--- |
| **1. Kekuasaan, Waktu, & Epistemik** | Keputusan Presiden, kapasitas perhatian, bias informasi, delegasi, dan pengabaian |
| **2. Geopolitik & Ekonomi Politik** | Perdagangan internasional, energi, investasi, tambang, rente, APBN, dan utang |
| **3. Kehidupan Masyarakat** | Harga kebutuhan pokok, pekerjaan, pendidikan, kesehatan, daya beli, dan lingkungan |
| **4. Hukum, Aparat, & Institusi** | Legislatif, yudikatif, penegakan hukum, intelijen, kepolisian, dan militer (rincian mekanik & umpan balik di [Design_System_Hukum_Keamanan.md](./Design_System_Hukum_Keamanan.md)) |
| **5. Sosiologi & Respons Publik** | Kelas sosial, opini publik, gerakan warga, media, organisasi masyarakat, dan *social learning* |
| **6. Ekologi & Sumber Daya** | Hutan, air, tanah, pesisir, iklim, keanekaragaman hayati, dan daya dukung lingkungan |
| **7. Budaya & Informasi** | Pendidikan, seni, bahasa, media, budaya populer, propaganda, dan produksi pengetahuan |

Satu peristiwa dapat melibatkan beberapa domain sekaligus. Sebagai contoh, pembukaan konsesi tambang dapat memengaruhi investasi, pendapatan daerah, lingkungan, keamanan, hubungan bilateral, dan legitimasi pemerintah.

### 2.2. Elemen dalam hubungan kausal

Untuk menghindari hubungan yang terlalu sederhana, setiap elemen perlu dibedakan:

* **Variabel:** Kondisi yang dapat berubah, seperti harga pangan, tingkat pengangguran, atau kepercayaan publik.
* **Stok (*stock*):** Akumulasi kondisi yang terbentuk dari waktu ke waktu, seperti utang negara, kerusakan ekologis, dan kapasitas birokrasi.
* **Aktor:** Individu atau kelompok yang mempunyai kepentingan dan kemampuan bertindak.
* **Institusi:** Aturan, organisasi, dan struktur yang membatasi atau memungkinkan tindakan.
* **Tindakan:** Aktivitas yang dilakukan aktor.
* **Peristiwa:** Kejadian yang muncul dari tindakan, interaksi, atau perubahan kondisi.
* **Informasi:** Representasi realitas yang diterima oleh aktor, yang dapat lengkap, terlambat, bias, atau keliru.

Pemisahan ini penting. Misalnya, korupsi bukan sekadar variabel yang nilainya naik atau turun. Korupsi melibatkan aktor, kesempatan, aturan, jaringan kepentingan, dan kemampuan pengawasan.

---

## 3. Lima Rantai Domino Utama (*The Five Core Causal Chains*)

Lima rantai berikut merupakan contoh jalur kausal utama dalam dunia **Republik 1708**. Setiap rantai digunakan untuk membantu perancang memahami kemungkinan interaksi antardomain.

> **Catatan:** Rantai ini bukan urutan peristiwa yang wajib terjadi. Setiap tahapan dapat menghasilkan beberapa kemungkinan, mengalami keterlambatan, terhenti, atau berubah akibat intervensi aktor lain.

### Rantai I: Dari Geopolitik & Rente Migas ke Dapur dan Ruang Privat Warga

Rantai ini menerjemahkan gagasan bahwa urusan domestik paling intim dapat menjadi hilir dari politik global dan perburuan rente.

#### 1. Pemicu global
* Ketegangan di Selat Hormuz dapat mengganggu pasokan minyak dan meningkatkan biaya pengiriman.
* Perang Rusia–Ukraina dapat memengaruhi harga pupuk, gandum, dan komoditas lain.
* Persaingan teknologi AI dan semikonduktor dapat memengaruhi arus investasi, perdagangan, serta permintaan mineral kritis.
* Perubahan suku bunga global dan arus modal dapat menekan nilai tukar negara berkembang.

Dampaknya bergantung pada cadangan energi, kontrak perdagangan, diversifikasi pemasok, nilai tukar, dan kebijakan mitigasi pemerintah.

#### 2. Simpul rente domestik
Republik 1708 merupakan negara pengimpor bersih minyak. Pengadaan migas melibatkan perusahaan negara, pemasok internasional, perantara, pelabuhan transit, dan jaringan distribusi domestik.

Dalam kondisi tertentu, konsentrasi pengadaan dapat membuka peluang bagi praktik:
* *Mark-up* harga.
* Komisi perantara.
* Pengaturan tender.
* Konflik kepentingan.
* Pendanaan politik tersembunyi.

Keberadaan perusahaan negara atau konsentrasi pengadaan tidak otomatis berarti korupsi. Penyimpangan muncul melalui tindakan aktor dan lemahnya pengawasan.

#### 3. Tekanan fiskal negara
Kenaikan harga energi dan biaya pengadaan dapat meningkatkan beban subsidi serta belanja negara.

Pada saat yang sama, pemerintah menghadapi kebutuhan pembiayaan:
* Infrastruktur.
* Pendidikan dan kesehatan.
* Pertahanan dan keamanan.
* Bantuan sosial.
* Pembayaran utang.
* Belanja kementerian dan pemerintah daerah.

Presiden harus menentukan prioritas fiskal di tengah keterbatasan anggaran dan tekanan politik.

#### 4. Dampak terhadap ruang privat masyarakat
Beberapa jalur dampak yang mungkin muncul:

| Aspek | Jalur dampak potensial |
| :--- | :--- |
| **Harga beras** | Biaya BBM dan logistik meningkat, sementara harga pupuk dan hasil panen memengaruhi biaya produksi |
| **Harga pembalut** | Nilai tukar, harga bahan baku, energi, dan distribusi memengaruhi harga produk |
| **Cukai rokok** | Perubahan tarif dapat memengaruhi penerimaan negara, harga jual, pekerjaan, konsumsi, dan pasar ilegal |
| **Biaya pendidikan** | Pemotongan subsidi atau perubahan anggaran pendidikan dapat meningkatkan beban perguruan tinggi dan rumah tangga |
| **Transportasi** | Harga energi dan biaya distribusi memengaruhi tarif angkutan dan ongkos perjalanan |
| **Kesehatan** | Inflasi kebutuhan pokok dapat mengurangi kemampuan rumah tangga membiayai layanan kesehatan |

#### 5. Umpan balik sosial dan politik
Perubahan biaya hidup dapat memengaruhi:
* Pola konsumsi rumah tangga.
* Tingkat tabungan dan utang keluarga.
* Produktivitas pekerja.
* Kepercayaan terhadap pemerintah.
* Dukungan terhadap kebijakan ekonomi.
* Tekanan politik dari kelompok masyarakat.

Dampaknya tidak selalu berupa demonstrasi. Masyarakat dapat mengurangi konsumsi, mencari pekerjaan tambahan, mengubah pilihan politik, bermigrasi, atau menyesuaikan pola hidup.

---

### Rantai II: Konsesi Tambang, Hubungan Bilateral, dan Harga Nyawa

Rantai ini mengatur pertukaran antara pertumbuhan ekonomi, kepentingan investasi, distribusi keuntungan, dan kerusakan ruang hidup masyarakat.

#### 1. Negosiasi ekonomi dan geopolitik
Oligarki pemodal dan negara mitra bilateral dapat menawarkan investasi untuk ekstraksi sumber daya alam, termasuk mineral kritis yang dibutuhkan industri baterai, energi, dan teknologi.

Jika proyek berjalan, kemungkinan dampaknya meliputi:
* Peningkatan investasi.
* Pertumbuhan ekspor.
* Peningkatan pendapatan daerah.
* Penyerapan tenaga kerja.
* Transfer teknologi.
* Penguatan hubungan bilateral.

Besarnya manfaat bergantung pada struktur kepemilikan, ketentuan investasi, kapasitas tenaga kerja lokal, kebijakan hilirisasi, dan pembagian keuntungan.

#### 2. Perubahan tata kelola dan penggunaan ruang
Untuk mempercepat proyek, pemerintah dapat:
* Mempercepat perizinan.
* Mengubah ketentuan lingkungan.
* Memberikan konsesi lahan.
* Mengubah tata ruang.
* Menggunakan aparat untuk mengamankan proyek.
* Mengurangi ruang konsultasi masyarakat.

Keputusan tersebut dapat mempercepat investasi, tetapi juga meningkatkan risiko konflik agraria dan kerusakan lingkungan.

#### 3. Perlawanan dan konflik hukum
Warga lokal, masyarakat adat, petani, dan aktivis lingkungan dapat menolak proyek karena:
* Hilangnya akses terhadap tanah.
* Pencemaran sumber air.
* Kerusakan hutan.
* Perubahan mata pencaharian.
* Risiko bencana ekologis.
* Tidak adanya pembagian manfaat yang adil.

Konflik dapat berkembang melalui jalur hukum, negosiasi, demonstrasi, pemogokan, atau bentrokan.

Kriminalisasi melalui aturan yang multitafsir, pencemaran nama baik, atau penyalahgunaan kewenangan merupakan salah satu kemungkinan penyimpangan aparat dan institusi hukum.

#### 4. Dampak kemanusiaan dan *social learning*
Jika proyek tambang memicu bencana ekologis atau konflik yang menimbulkan korban, berbagai aktor dapat merespons:
* Organisasi bantuan hukum mendampingi korban.
* Kelompok masyarakat sipil mengumpulkan bukti.
* Peneliti melakukan investigasi.
* Media independen membangun laporan.
* Organisasi internasional menyoroti persoalan HAM.
* Kelompok warga lain mempelajari pengalaman tersebut.

Respons masyarakat dapat berbeda. Sebagian warga mungkin menganggap proyek sebagai sumber pekerjaan, sementara kelompok lain melihatnya sebagai ancaman terhadap ruang hidup.

#### 5. Konsekuensi jangka panjang
Dampak yang mungkin muncul meliputi:
* Kerusakan ekologis kumulatif.
* Konflik pertanahan berkepanjangan.
* Ketergantungan daerah terhadap satu sektor ekonomi.
* Perubahan struktur sosial lokal.
* Perpindahan penduduk.
* Peningkatan atau penurunan kepercayaan terhadap pemerintah.
* Perubahan hubungan bilateral.

---

### Rantai III: Kabut Epistemik, Kelangkaan Waktu, dan Kekosongan Kekuasaan

Rantai ini menghubungkan cara Presiden bekerja dengan perilaku birokrasi, institusi, dan aktor di lapangan.

#### 1. Kelangkaan perhatian
Presiden memiliki empat blok waktu per hari. Pada saat yang sama, laporan dan permintaan keputusan datang dari berbagai sumber.

Setiap sumber mempunyai akses, kepentingan, keterbatasan, dan kemungkinan bias.

Contoh:
* Menteri teknis dapat menyembunyikan kebocoran anggaran atau menyalahkan faktor eksternal.
* Kepala intelijen dapat membesar-besarkan ancaman demi memperluas kewenangan dan anggaran.
* Sekretariat kabinet dapat menyaring informasi demi menjaga hubungan dengan kelompok kepentingan.
* Kepala daerah dapat menutupi masalah lokal untuk mempertahankan jabatan.
* Organisasi masyarakat sipil dapat memiliki bukti kuat, tetapi juga keterbatasan informasi.

Tidak semua laporan menyesatkan. Ada pejabat yang jujur, laporan yang akurat, dan sumber independen yang juga dapat keliru.

#### 2. Pengabaian dan kekosongan arahan
Presiden dapat:
* Membaca laporan secara mendalam.
* Meminta klarifikasi.
* Mendelegasikan keputusan.
* Menunda berkas.
* Mengabaikan persoalan.
* Memprioritaskan aktivitas pribadi.

Ketika Presiden tidak memberikan arahan, proses pemerintahan tidak otomatis berhenti.

Menteri, pejabat daerah, birokrat, aparat, dan aktor lain tetap mengambil keputusan berdasarkan kewenangan, kepentingan, serta informasi yang mereka miliki.

Kekosongan arahan dapat diisi oleh:
* Inisiatif positif pejabat.
* Keputusan administratif rutin.
* Negosiasi antarkementerian.
* Kepentingan bisnis.
* Tindakan sepihak penguasa daerah.
* Penyalahgunaan kewenangan.

#### 3. Konsekuensi balik
Tindakan aktor di lapangan dapat tetap dipersepsikan sebagai tanggung jawab pemerintahan dan Presiden.

Jika terjadi pelanggaran atau bencana, konsekuensi dapat muncul dalam bentuk:
* Laporan investigasi.
* Tekanan politik.
* Gugatan hukum.
* Kritik media.
* Demonstrasi.
* Penurunan kepercayaan publik.

Jika aktivitas pribadi Presiden di tengah krisis bocor ke publik, dampaknya bergantung pada konteks, skala tragedi, respons Presiden, dan persepsi masyarakat.

---

### Rantai IV: Pidato Modular, Utang Kredibilitas, dan Perang Persepsi

Rantai ini menghubungkan komunikasi Presiden dengan informasi publik, kepercayaan, dan perilaku masyarakat.

#### 1. Perakitan pidato
Presiden menyusun pidato berdasarkan:
* Topik.
* Nada.
* Klaim data.
* Janji kebijakan.
* Sasaran komunikasi.
* Konteks politik.

Pidato dapat menjadi sarana komunikasi kebijakan, pembentukan legitimasi, persuasi, atau pengalihan perhatian.

#### 2. Pemeriksaan klaim dan janji
Klaim data dalam pidato dapat dibandingkan dengan kondisi dunia yang sebenarnya.

Jika Presiden menyatakan harga pangan stabil sementara harga di berbagai daerah meningkat, muncul kesenjangan antara pernyataan dan realitas.

Sistem dapat mencatat:
* Akurasi klaim.
* Konsistensi pernyataan.
* Janji kebijakan.
* Realisasi program.
* Kontradiksi antara pidato dan tindakan.

Janji yang belum dipenuhi tidak otomatis merupakan kebohongan. Ada kemungkinan keterlambatan, perubahan kondisi, sabotase, atau kegagalan pelaksanaan.

#### 3. Utang kredibilitas (*Credibility Debt*)
Kredibilitas merupakan akumulasi penilaian publik terhadap konsistensi antara ucapan, tindakan, dan realitas.

Utang kredibilitas dapat meningkat ketika:
* Presiden membuat klaim yang bertentangan dengan fakta.
* Janji berulang kali tidak direalisasikan.
* Pemerintah menyembunyikan kegagalan.
* Data resmi terbukti dimanipulasi.
* Pernyataan pemerintah saling bertentangan.

Sebaliknya, transparansi, pengakuan kesalahan, dan tindakan korektif dapat memulihkan sebagian kepercayaan.

#### 4. Perang narasi
Aktor yang berbeda dapat membentuk narasi berdasarkan kepentingan dan sumber informasinya:
* Media arus utama.
* Media alternatif.
* Jurnalis investigasi.
* Jaringan *buzzer*.
* Organisasi masyarakat sipil.
* *Influencer* dan tokoh publik.
* Komunitas digital.
* Lembaga survei.

Kontrol informasi dapat memberikan keuntungan politik jangka pendek, tetapi juga mengurangi kualitas informasi yang diterima pemerintah.

#### 5. Konsekuensi sosial
Respons masyarakat tidak seragam.

Sebagian dapat mempercayai narasi pemerintah, sebagian meragukannya, dan sebagian lainnya mencari informasi alternatif.

Perubahan persepsi dapat memengaruhi:
* Dukungan politik.
* Partisipasi pemilu.
* Aktivitas demonstrasi.
* Kepercayaan terhadap media.
* Perilaku konsumsi informasi.
* Keinginan bermigrasi.
* Solidaritas antarkelompok.

---

### Rantai V: Kooptasi Lembaga, Konflik Wilayah, dan Posisi Geopolitik

Rantai ini memperlihatkan bagaimana perubahan keseimbangan kekuasaan domestik dapat memengaruhi konstitusi, keamanan, dan hubungan internasional.

#### 1. Transaksi antarlembaga
Presiden membutuhkan dukungan legislatif untuk menjalankan kebijakan.

Hubungan dengan parlemen dapat berlangsung melalui:
* Negosiasi program.
* Pembagian tanggung jawab pemerintahan.
* Kompromi kebijakan.
* Transaksi jabatan.
* Distribusi proyek.
* Tekanan politik.

Presiden juga dapat berupaya memengaruhi lembaga yudikatif melalui proses politik, perubahan aturan, atau tekanan terhadap pejabat.

Namun, keberhasilan upaya tersebut bergantung pada independensi institusi, kekuatan oposisi, dan respons aktor di dalam lembaga.

#### 2. Pelemahan lembaga pengawas
Lembaga antikorupsi dan pengawas HAM dapat menghadapi:
* Perubahan kewenangan.
* Intervensi politik.
* Tekanan anggaran.
* Pergantian pimpinan.
* Kriminalisasi penyidik atau pelapor.
* Penghambatan akses informasi.

Pelemahan pengawasan dapat membuka ruang penyalahgunaan kekuasaan. Sebaliknya, independensi lembaga dapat memperbesar kemampuan negara mengoreksi penyimpangan.

#### 3. Konflik wilayah
Ketimpangan pembangunan, eksploitasi sumber daya, diskriminasi, dan sejarah kekerasan dapat membentuk ketidakpercayaan terhadap pemerintah pusat.

Respons pemerintah dapat berupa:
* Pembangunan dan pemerataan layanan.
* Dialog politik.
* Otonomi daerah.
* Reformasi keamanan.
* Penegakan hukum.
* Operasi keamanan.

Pilihan pendekatan akan memengaruhi hubungan pusat-daerah, keamanan warga, legitimasi pemerintah, dan kemungkinan eskalasi konflik.

Penggunaan kekerasan, operasi ilegal, atau penghilangan paksa dapat menimbulkan konsekuensi hukum, sosial, dan diplomatik.

#### 4. Dampak diplomatik dan konstitusional
Temuan pelanggaran HAM atau penyalahgunaan kekuasaan dapat memengaruhi:
* Hubungan bilateral.
* Kerja sama perdagangan.
* Investasi asing.
* Akses teknologi.
* Rantai pasok internasional.
* Posisi diplomatik negara.

Negara mitra juga memiliki kepentingan sendiri. Isu HAM dapat menjadi dasar tekanan diplomatik, tetapi tidak otomatis menghasilkan sanksi atau hilangnya kedaulatan politik.

Di dalam negeri, krisis konstitusional dapat berkembang melalui pemakzulan, pembangkangan institusi, keretakan koalisi, atau konflik antara lembaga negara.

Kudeta dan keruntuhan pemerintahan merupakan kemungkinan ekstrem, bukan konsekuensi otomatis dari satu tindakan Presiden.

---

## 4. Matriks Kelindan Lintas-Domain

Matriks berikut merupakan acuan cepat bagi perancang untuk mengidentifikasi kemungkinan dampak lintas-domain.

| Tindakan Presiden | Dampak Langsung | Efek Domino Potensial |
| :--- | :--- | :--- |
| **Membongkar kartel pengadaan migas** | Mengubah struktur pengadaan dan distribusi energi | Resistensi aktor lama, potensi sabotase, efisiensi fiskal jangka panjang, perubahan harga energi |
| **Menaikkan cukai rokok** | Mengubah harga jual dan penerimaan cukai | Perubahan konsumsi, pasar ilegal, pekerjaan industri, penerimaan negara |
| **Mengizinkan konsesi tambang** | Meningkatkan peluang investasi dan produksi | Pertumbuhan ekonomi, konflik agraria, kerusakan ekologis, pendapatan daerah |
| **Memperketat AMDAL** | Meningkatkan persyaratan lingkungan | Proyek tertunda, biaya investasi meningkat, perlindungan ruang hidup, perubahan hubungan dengan investor |
| **Mengkriminalisasi aktivis** | Menekan aktivitas tertentu dalam jangka pendek | Efek gentar, gugatan hukum, solidaritas sosial, tekanan media dan diplomatik |
| **Mengotorisasi operasi intelijen ilegal** | Meningkatkan kapasitas represif secara tersembunyi | Pelanggaran HAM, kebocoran informasi, krisis legitimasi, konflik antarlembaga |
| **Menangkap pengembang gim kritis** | Membatasi aktivitas pengembang dan akses lokal | Perhatian publik meningkat, efek Streisand, tekanan komunitas digital, perdebatan kebebasan berekspresi |
| **Mengabaikan laporan konflik** | Tidak ada arahan langsung dari Presiden | Keputusan sepihak aktor lokal, eskalasi konflik, keterlambatan penanganan, konsekuensi politik |
| **Memperkuat independensi lembaga antikorupsi** | Meningkatkan kapasitas pengawasan | Resistensi elite, pembongkaran rente, perubahan perilaku birokrasi |
| **Meningkatkan anggaran pendidikan** | Menambah kapasitas pembiayaan pendidikan | Peningkatan akses, kebutuhan tenaga pendidik, tekanan fiskal, dampak jangka panjang pada produktivitas |

Matriks ini tidak menetapkan hasil akhir. Ia mengidentifikasi kemungkinan jalur yang perlu dipertimbangkan dalam simulasi.

---

## 5. Lingkaran Umpan Balik (*Systemic Feedback Loops*)

Dalam rentang dua periode pemerintahan atau sepuluh tahun, interaksi berulang dapat menghasilkan pola umpan balik yang memperkuat atau melemahkan kondisi tertentu.

Lingkaran berikut merupakan contoh dinamika, bukan jalur akhir yang wajib terjadi.

### A. Lingkaran Penguatan Otoritarianisme (*Authoritarian Spiral*)

1. Presiden memperluas penggunaan kekuasaan eksekutif, mengandalkan jaringan rente, atau membatasi pengawasan.
2. Kelompok yang dirugikan merespons melalui kritik, investigasi, protes, dan perlawanan politik.
3. Pemerintah menggunakan kontrol informasi, tekanan hukum, atau aparat keamanan untuk meredam perlawanan.
4. Informasi yang sampai ke Presiden semakin disaring karena bawahan menghindari penyampaian kabar buruk.
5. Kualitas keputusan pemerintah menurun akibat kesenjangan antara realitas dan informasi yang diterima.
6. Kesalahan kebijakan dan penyalahgunaan kekuasaan dapat memperbesar krisis yang sebelumnya berusaha disembunyikan.

**Kemungkinan hasil:**
* Pemerintahan bertahan dengan kontrol politik yang semakin kuat.
* Negara mengalami krisis ekonomi atau legitimasi.
* Oposisi semakin terorganisasi.
* Institusi negara terpecah.
* Terjadi transisi kekuasaan atau krisis konstitusional.

Otoritarianisme tidak selalu berakhir dalam keruntuhan cepat. Sistem represif dapat bertahan lama apabila memiliki sumber daya, loyalitas elite, dukungan sosial, dan kapasitas pengendalian yang cukup.

### B. Titian Reformasi (*The Reformist Tightrope*)

1. Presiden memperkuat transparansi, membongkar rente, dan memperbaiki tata kelola.
2. Kelompok yang kehilangan keuntungan dapat melakukan resistensi melalui parlemen, birokrasi, media, atau jaringan bisnis.
3. Pemerintah menghadapi tekanan untuk mempertahankan koalisi sekaligus melaksanakan reformasi.
4. Kebijakan reformasi dapat menimbulkan biaya transisi, ketidakpastian investasi, dan gangguan pelayanan apabila kapasitas administrasi belum siap.
5. Keberhasilan atau kegagalan pemerintah memengaruhi kepercayaan masyarakat dan kekuatan politik reformis.
6. Hasilnya menentukan apakah reformasi dapat bertahan, dikompromikan, atau dibatalkan.

**Kemungkinan hasil:**
* Institusi menjadi lebih independen.
* Reformasi tersendat akibat kompromi politik.
* Pemerintahan kehilangan dukungan parlemen.
* Kebijakan yang baik gagal akibat kapasitas pelaksanaan yang rendah.
* Reformasi menghasilkan kemajuan bertahap dan memperkuat demokrasi.

Reformasi bukan jalur kemenangan otomatis. Ia membutuhkan kapasitas, waktu, dukungan, dan kemampuan menghadapi konsekuensi yang tidak selalu menguntungkan dalam jangka pendek.

### C. Lingkaran Akumulasi Kerentanan (*Accumulation of Vulnerability*)

1. Pemerintah terus menunda perbaikan struktural demi menjaga stabilitas jangka pendek.
2. Utang, ketergantungan impor, kerusakan ekologis, dan kelemahan birokrasi bertambah.
3. Selama belum ada pemicu besar, kehidupan negara tampak relatif normal.
4. Guncangan eksternal atau domestik mengaktifkan kerentanan yang telah menumpuk.
5. Pemerintah harus menghadapi krisis dengan kapasitas yang sudah melemah.
6. Penanganan krisis dapat memperbesar kerentanan lain.

Lingkaran ini penting karena tidak semua krisis lahir dari satu keputusan buruk. Sebagian krisis merupakan akumulasi keputusan kecil yang selama bertahun-tahun tampak tidak berbahaya.

---

## 6. Dimensi Kausalitas Tambahan

Agar simulasi tidak menjadi rangkaian domino yang terlalu sederhana, setiap hubungan kausal perlu mempertimbangkan dimensi berikut.

### 6.1. Keterlambatan dampak (*Causal Delay*)

Dampak kebijakan tidak selalu muncul pada periode yang sama.

| Jenis perubahan | Contoh |
| :--- | :--- |
| **Cepat** | Perubahan harga energi, gangguan distribusi, respons media |
| **Menengah** | Perubahan investasi, lapangan kerja, kepercayaan publik |
| **Panjang** | Kualitas pendidikan, kerusakan ekologi, kapasitas birokrasi |
| **Sangat panjang** | Perubahan struktur demografi, budaya politik, dan warisan institusional |

Keterlambatan dapat menyebabkan Presiden tidak langsung melihat konsekuensi kebijakannya.

### 6.2. Akumulasi dan ketahanan sistem (*Stocks & Resilience*)

Beberapa kondisi merupakan akumulasi dari perubahan sebelumnya.

Contohnya:
* Utang pemerintah.
* Cadangan energi.
* Kapasitas produksi pangan.
* Kerusakan lingkungan.
* Kualitas sumber daya manusia.
* Kepercayaan terhadap lembaga peradilan.
* Kompetensi birokrasi.
* Modal sosial masyarakat.

Kondisi tersebut tidak selalu berubah drastis dalam satu hari. Namun, perubahan kecil yang berulang dapat menghasilkan perbedaan besar dalam jangka panjang.

### 6.3. Adaptasi aktor (*Actor Adaptation*)

Aktor tidak selalu mengulangi respons yang sama.
* Oligarki dapat mencari jalur rente baru setelah satu jalur ditutup.
* Partai dapat mengubah strategi koalisi setelah kehilangan dukungan.
* Aktivis dapat memindahkan aktivitas ke jaringan digital.
* Aparat dapat mengubah pendekatan setelah menghadapi tekanan publik.
* Masyarakat dapat mengubah pola konsumsi dan pekerjaan.
* Perusahaan dapat memindahkan investasi ke negara lain.

Adaptasi membuat dunia tidak mudah diprediksi melalui pola peristiwa yang berulang.

### 6.4. Konsekuensi yang tidak direncanakan (*Unintended Consequences*)

Kebijakan dapat menghasilkan manfaat dan kerugian sekaligus.

Contoh industrialisasi mineral:
* Menciptakan lapangan kerja.
* Meningkatkan ekspor.
* Mendorong transfer teknologi.
* Meningkatkan pendapatan daerah.
* Memperbesar ketergantungan pada investor tertentu.
* Meningkatkan tekanan terhadap lingkungan.
* Memicu perubahan struktur sosial lokal.

Tidak ada kebijakan yang harus memiliki satu label moral atau satu hasil tunggal.

### 6.5. Ambang dan titik balik (*Thresholds & Tipping Points*)

Beberapa perubahan baru menghasilkan peristiwa besar setelah melewati ambang tertentu.

Contoh:
* Ketidakpuasan publik yang terakumulasi dapat berubah menjadi demonstrasi besar.
* Kekeringan berkepanjangan dapat menurunkan produksi pangan secara drastis.
* Hilangnya kepercayaan terhadap lembaga dapat memicu ketidakpatuhan.
* Keretakan koalisi dapat berkembang menjadi krisis pemerintahan.
* Kerusakan ekosistem dapat melewati titik pemulihan yang sulit atau sangat mahal.

Ambang tidak selalu diketahui oleh Presiden maupun aktor lain.

---

## 7. Kebenaran Dunia dan Kabut Epistemik

Salah satu identitas utama **Republik 1708** adalah pemisahan antara kondisi dunia yang sebenarnya dan informasi yang diketahui Presiden.

> **Sinkronisasi Kanonik (`C-6`):** Di dalam mesin simulasi, seluruh aliran epistemik menggunakan **satu pipa 5 tahap**: `Ground Truth` → `Observation` → `FilteredClaim` → `Artifact (Internal/Public)` → `PresidentialKnowledge`. Perbedaan antara *Informasi Lapangan*, *Informasi Institusional*, dan *Informasi Politik* di bawah ini direpresentasikan sebagai kategori saluran (`channel_type`) pada tahap `Observation` / `Artifact`, bukan lapisan mesin terpisah.

Simulasi membedakan lima kategori berikut:

### 7.1. Ground Truth
Kondisi objektif yang sedang berlangsung di dunia simulasi.

Contoh:
* Sungai benar-benar tercemar.
* Anggaran proyek mengalami kebocoran.
* Harga beras di wilayah tertentu meningkat.
* Sejumlah aparat melakukan penyalahgunaan kewenangan.

*Ground Truth* tidak berubah hanya karena Presiden tidak mengetahuinya.

### 7.2. Informasi Lapangan
Informasi yang dimiliki warga, peneliti, tenaga kesehatan, perusahaan, dan pejabat daerah.

Informasi dapat berbeda kualitasnya berdasarkan akses, pengalaman, bukti, dan keterbatasan pengamatan.

### 7.3. Informasi Institusional
Informasi yang diterima kementerian, lembaga negara, aparat, dan pemerintah daerah.

Informasi ini dapat mengalami penyaringan, keterlambatan, manipulasi, atau kesalahan administratif.

### 7.4. Informasi Politik
Informasi yang disusun atau disampaikan aktor berdasarkan kepentingan.

Contohnya:
* Oligarki menyampaikan risiko investasi secara selektif.
* Menteri menekankan keberhasilan program.
* Oposisi menyoroti kegagalan pemerintah.
* Intelijen menilai ancaman berdasarkan mandat dan kepentingannya.
* Aktivis mengungkap masalah berdasarkan investigasi.

### 7.5. Pengetahuan Presiden
Pengetahuan Presiden merupakan hasil dari informasi yang diterima, sumber yang dipercaya, waktu yang digunakan, dan proses verifikasi.

Presiden dapat:
* Mengetahui fakta yang benar.
* Menerima informasi yang keliru.
* Memiliki informasi parsial.
* Mengetahui adanya masalah tetapi tidak mengetahui skalanya.
* Mengetahui fakta tetapi memilih tidak bertindak.

> **Prinsip penting:** Tidak semua informasi yang diterima Presiden harus salah atau bias. Jika semua sumber selalu menyesatkan, pemain akan kehilangan alasan untuk membangun kepercayaan terhadap institusi.

---

## 8. Social Learning dan Memori Kolektif

Masyarakat **Republik 1708** tidak bereaksi secara terisolasi. Warga mempelajari pengalaman politik, ekonomi, dan sosial yang dialami oleh diri sendiri maupun kelompok lain.

### 8.1. Mekanisme pembelajaran sosial

**Pengalaman represi:**
1. Aktivis lingkungan mengalami kriminalisasi.
2. Komunitas lain mengetahui peristiwa tersebut.
3. Sebagian warga mengurangi aktivitas demonstrasi karena takut.
4. Organisasi masyarakat mengubah strategi advokasi.
5. Jaringan solidaritas dapat berkembang secara lebih tertutup.

**Pengalaman keberhasilan kolektif:**
1. Warga berhasil menggagalkan penggusuran.
2. Peristiwa tersebut tersebar melalui media dan jaringan komunitas.
3. Daerah lain mempelajari strategi advokasi yang digunakan.
4. Kepercayaan terhadap solidaritas kolektif meningkat.
5. Mobilisasi masyarakat dapat menjadi lebih mudah.

### 8.2. Memori kolektif

Setiap peristiwa penting dapat meninggalkan jejak dalam ingatan masyarakat.

Memori tidak harus sama pada setiap kelompok. Satu peristiwa dapat dikenang secara berbeda oleh:
* Korban dan keluarga korban.
* Aparat dan keluarga aparat.
* Pendukung pemerintah.
* Oposisi.
* Kelompok masyarakat lokal.
* Generasi muda yang tidak mengalami langsung peristiwa tersebut.

Memori kolektif dapat memengaruhi kepercayaan, identitas politik, dan respons masyarakat terhadap peristiwa baru.

---

## 9. Standar Kontribusi Skenario (*Open-Source Interconnection Rules*)

Setiap skenario atau peristiwa baru yang ditambahkan oleh kontributor perlu mengikuti standar berikut.

### Aturan 1 — Jembatan Makro–Mikro
Peristiwa geopolitik, ekonomi, hukum, atau proyek besar harus memiliki jalur dampak yang masuk akal menuju kehidupan masyarakat.

Tidak semua peristiwa harus langsung mengubah harga beras atau biaya pendidikan. Dampaknya dapat melalui pekerjaan, pendapatan, akses layanan, keamanan, lingkungan, atau pola konsumsi.

### Aturan 2 — Bias Multi-Sumber
Tidak boleh menganggap satu laporan sebagai representasi otomatis dari seluruh realitas.

Sumber informasi harus memiliki:
* Akses informasi.
* Kepentingan.
* Tingkat kredibilitas.
* Keterbatasan.
* Kemungkinan kesalahan.

Setiap sumber tidak harus selalu bertentangan dengan sumber lain.

### Aturan 3 — Jejak *Social Learning*
Tindakan koersif, pengabaian, keberhasilan kolektif, dan kegagalan pemerintah dapat meninggalkan perubahan memori pada segmen masyarakat.

Perubahan tersebut dapat memengaruhi respons masyarakat pada peristiwa berikutnya.

### Aturan 4 — Temporal Consequence
Setiap hubungan kausal perlu mempertimbangkan waktu kemunculan dampak.

Kontributor harus membedakan konsekuensi langsung, menengah, dan jangka panjang apabila relevan.

### Aturan 5 — Conditional Causality
Tidak boleh menganggap setiap tindakan menghasilkan konsekuensi yang pasti.

Kontributor perlu mencatat kondisi yang memperkuat, memperlemah, atau menghalangi dampak.

### Aturan 6 — Autonomous Agency
Aktor yang terlibat dalam skenario harus memiliki kepentingan dan kemungkinan tindakan sendiri.

Aktor tidak boleh hanya menjadi alat untuk menjalankan keputusan Presiden.

### Aturan 7 — Unintended Consequence
Skenario harus memungkinkan munculnya dampak samping yang tidak direncanakan.

Dampak tersebut dapat menguntungkan atau merugikan, bergantung pada kondisi dunia.

### Aturan 8 — Reversibility dan Irreversibility
Kontributor perlu mempertimbangkan apakah dampak dapat dipulihkan.

Contohnya:
* Kebijakan anggaran dapat direvisi.
* Kepercayaan publik dapat dipulihkan, tetapi membutuhkan waktu.
* Kerusakan ekologi tertentu dapat bersifat sangat sulit dipulihkan.
* Korban jiwa tidak dapat dikembalikan.
* Perubahan institusional dapat meninggalkan konsekuensi lintas generasi.

---

## 10. Format Dokumentasi Hubungan Kausal

Setiap hubungan kausal yang dirancang untuk simulasi dapat didokumentasikan menggunakan elemen berikut.

| Elemen | Pertanyaan panduan |
| :--- | :--- |
| **Trigger** | Apa yang memulai perubahan? |
| **Preconditions** | Kondisi apa yang diperlukan agar perubahan dapat terjadi? |
| **Source** | Aktor, institusi, atau variabel mana yang terlibat? |
| **Action** | Tindakan apa yang dilakukan? |
| **Effect** | Kondisi apa yang berubah? |
| **Magnitude** | Seberapa besar potensi perubahan? |
| **Delay** | Kapan dampak mulai muncul? |
| **Uncertainty** | Seberapa tidak pasti hasilnya? |
| **Interaction** | Faktor lain apa yang dapat memengaruhi hasil? |
| **Feedback** | Bagaimana dampak tersebut memengaruhi kondisi berikutnya? |
| **Observability** | Bagaimana Presiden atau aktor lain dapat mengetahuinya? |
| **Reversibility** | Apakah dampaknya dapat dipulihkan? |
| **Social Memory** | Kelompok masyarakat mana yang mengingat peristiwa tersebut? |

Format ini merupakan standar dokumentasi konseptual. Nilai numerik, formula, dan implementasi teknis ditentukan pada tahap perancangan sistem.

---

## 11. Otonomi Dunia: Republik 1708 Tetap Berjalan Tanpa Presiden

Presiden merupakan aktor dengan kekuasaan besar, tetapi bukan satu-satunya penggerak dunia.

Ketika Presiden tidak melakukan apa-apa, dunia tetap mengalami perubahan.

Contoh aktivitas otonom:
* Menteri melakukan koordinasi dan negosiasi.
* Partai membangun atau mengubah koalisi.
* Perusahaan membuka atau menunda investasi.
* Pemerintah daerah mengeluarkan kebijakan.
* Aparat melakukan operasi sesuai kewenangan dan kepentingannya.
* Organisasi masyarakat melakukan advokasi.
* Media menerbitkan investigasi.
* Masyarakat mengubah pola konsumsi dan pekerjaan.
* Negara lain mengubah kebijakan perdagangan.
* Kondisi cuaca dan lingkungan memengaruhi produksi serta distribusi.

Pengabaian Presiden tidak berarti waktu dunia berhenti. Namun, dunia juga tidak boleh selalu bergerak menuju krisis hanya untuk menghukum pemain yang tidak bertindak.

Peristiwa dapat berkembang menjadi krisis, mereda secara mandiri, atau menghasilkan kesempatan baru.

### Prinsip akhir

Presiden bukan sumber seluruh peristiwa. Presiden adalah salah satu aktor paling berkuasa dalam sistem yang jauh lebih besar daripada dirinya.

Pemain dapat memengaruhi arah **Republik 1708**, tetapi tidak pernah memiliki kendali mutlak atas seluruh proses yang berlangsung di dalamnya.

---

## 12. Tujuan Akhir Arsitektur Kelindan

Arsitektur Kelindan dirancang untuk menghasilkan dunia simulasi yang:

1. **Saling terhubung:** Keputusan pada satu domain dapat menghasilkan konsekuensi pada domain lain.
2. **Dinamis:** Kondisi dunia terus berubah melalui interaksi aktor dan lingkungan.
3. **Probabilistik-kontekstual (*seeded deterministic*):** Bagi pemain, tindakan yang sama tidak selalu menghasilkan hasil yang sama karena konteks dunia berubah; bagi penguji mesin, keadaan awal, keputusan, dan *seed* yang sama menghasilkan hasil identik (`C-5`).
4. **Memiliki memori:** Peristiwa masa lalu dapat memengaruhi perilaku masa depan.
5. **Memiliki otonomi:** Dunia tetap bergerak tanpa intervensi langsung Presiden.
6. **Memiliki ketidakpastian epistemik:** Presiden tidak mengetahui seluruh kondisi dunia secara sempurna.
7. **Memiliki konsekuensi jangka panjang:** Kebijakan dapat meninggalkan warisan yang melampaui masa jabatan.
8. **Terbuka terhadap pengembangan:** Kontributor dapat menambahkan aktor, peristiwa, dan hubungan kausal tanpa harus membangun ulang seluruh sistem.

**Republik 1708** bukan kumpulan pilihan yang masing-masing memiliki konsekuensi tetap. **Republik 1708** adalah dunia yang terus berubah akibat interaksi kekuasaan, kepentingan, institusi, masyarakat, dan sejarah.
