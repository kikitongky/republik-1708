# Simulator Presiden: Republik 1708

> *"Semua urusan dapur, harga beras, cukai rokok, harga pembalut, biaya SPP, hingga nyawa orang yang bersuara maupun yang diam—semuanya adalah produk politik."*

**Simulator Presiden: Republik 1708** adalah proyek *open-source* permainan simulasi politik, ekonomi, dan psikologi kekuasaan berbasis teks serta antarmuka diegetik (*Zero-HUD*). 

Dokumen `README.md` ini dirancang sebagai panduan orientasi bagi **agen kecerdasan buatan (*AI coding/design agents*)**, arsitek sistem, dan kontributor manusia untuk memahami visi, hukum dasar mesin simulasi, serta struktur repositori proyek ini.

---

## 1. Apa Itu Proyek Ini?

Berbeda dari game strategi atau politik konvensional yang memberikan pemain pandangan mahatahu (*omniscient*) melalui grafik dan bar statistik di layar, **Republik 1708** adalah **permainan epistemik**. 

Pemain berperan langsung sebagai Presiden terpilih di masa kini yang mewarisi negara kepulauan modern bernama **Republik 1708**—sebuah negara pasca-kolonial (75 tahun merdeka dari penjajahan Belanda) yang dibentuk oleh trauma otoritarianisme panjang, pembantaian massal masa lalu, transisi reformasi yang dibajak kartel politik, serta cengkeraman oligarki ekstraktif.

Di kursi kekuasaan, kebenaran objektif disembunyikan di dalam mesin (*Ground Truth*). Pemain tidak pernah melihat angka kepuasan publik, tingkat stres, maupun indeks inflasi riil secara langsung. Pemain hanya menerima **kesaksian yang berderau, bias, dan tertunda** dari para pembantunya.

---

## 2. Pilar Utama Sistem Simulasi

Agen teknis dan kontributor wajib menjaga lima pilar mekanika berikut dalam setiap pengembangan kode maupun penulisan skenario:

1. **Kabut Epistemik (*Zero-HUD Psychology*):**
   * Tidak ada bar stres, bar moralitas, atau persentase elektabilitas yang menempel di layar.
   * Pemain merasakan tekanan psikologis secara organik melalui tumpukan laporan yang saling bertabrakan dan keterbatasan waktu harian.
   * Untuk mengetahui kondisi publik, Presiden harus mengandalkan rilis **Lembaga Survei** (yang bisa bersifat independen maupun pesanan oligarki/istana), memantau percakapan **Media Sosial**, atau membaca laporan tandingan dari **Kabinet Bayangan**.

2. **Perhatian sebagai Mata Uang Absolut (*Attention Economy*):**
   * Waktu harian dibagi menjadi **4 Blok Waktu** (*Pagi, Siang, Sore, Malam*).
   * Setiap metode penanganan masalah memiliki biaya waktu dan tingkat kejernihan informasi yang berbeda: disposisi cepat ke menteri memakan waktu singkat tetapi buta terhadap manipulasi; memanggil pakar independen atau mengaudit dokumen mentah mengungkap fakta riil tetapi mengorbankan puluhan urusan negara lainnya.
   * Bekerja lembur pada blok *Malam* memangkas jatah waktu *Pagi* keesokan harinya secara alami.

3. **Abai adalah Keputusan (*Autonomous World & Active Negligence*):**
   * Dunia tidak membeku saat pemain tidak bertindak. Berkas yang didiamkan mengalami pembusukan (*dossier decay*) dan bereskalasi menjadi krisis nasional.
   * Ketika Presiden membiarkan kekosongan arahan, aktor lain (Menteri, Kepala Intelijen, Oligarki, Penguasa Kecil di daerah) bergerak menjalankan agendanya sendiri.
   * Tersedia opsi **pengabaian aktif** yang bersifat remeh maupun satir (misalnya: *pergi ke kamar mandi dan mencukur bulu*, *memberi makan ikan di kolam istana*, atau *tidur siang*) untuk membakar blok waktu—yang log aktivitasnya tetap tersimpan dan sewaktu-waktu dapat bocor ke publik.

4. **Efek Domino Makro ke Mikro (*Visceral Causality*):**
   * Dinamika geopolitik global (konflik Selat Hormuz, perang Rusia-Ukraina, rantai pasok AI, posisi *non-blok*, pelanggaran ZEE oleh kapal asing) dan transaksi elit (mafia *gatekeeper* impor migas di anak usaha BUMN, konsesi tambang tanpa AMDAL) terhubung secara matematis ke harga kebutuhan harian warga (beras, pembalut, cukai rokok, dan SPP pendidikan).

5. **Ekosistem Aktor & Masyarakat Sipil yang Hidup:**
   * Setiap karakter memiliki parameter psikologis tersembunyi (*Core Desire*, *Temperament*, *Ties*, *Breaking Point*).
   * Masyarakat terbagi ke dalam segmen kelas (*Ring 1, Elite/Oligarki, Kelas Menengah, Kalangan Terpelajar, Masyarakat Bawah, Silent Majority*) yang bereaksi menggunakan mekanisme **Social Learning**—warga belajar dan mengubah perilaku dengan mengamati cara negara memperlakukan pengkritik.
   * Terdapat aktor masyarakat sipil otonom seperti **Kabinet Bayangan** (yang melacak janji pidato Presiden secara *real-time*), **ICW**, **LBH**, **Komnas HAM**, **Ormas**, hingga skenario meta kemunculan **Solo Dev** pembuat game simulator politik *open-source*.

---

## 3. Siklus Permainan & *Diegetic Legacy Ending*

* **Rentang Kampanye:** Maksimal **2 Periode (10 Tahun)** dengan gerbang evaluasi Pemilu di akhir Tahun ke-5.
* **Kejatuhan Prematur:** Permainan dapat berakhir kapan saja di tengah jalan apabila keputusan pemain memicu **Revolusi Rakyat (*People Power*)**, **Pemakzulan (*Impeachment*)**, **Kudeta**, atau **Kolaps Fiskal**.
* **Artefak Sejarah (*Diegetic Ending*):** Permainan tidak ditutup dengan layar skor angka, melainkan kompilasi **kliping berita**, **kapsul waktu media sosial**, dan **testimoni personal** dari para menteri, oligarki, lawan politik, maupun aktivis mengenai warisan (*legacy*) pemerintahan pemain.

---

## 4. Prinsip Arsitektur untuk Agen & Kontributor

Proyek ini mengusung prinsip **Gotong Royong** dengan arsitektur *Data-Driven* yang ketat:

* **Pemisahan Mutlak (*Decoupled Architecture*):** Logika matematika, mesin kausalitas, dan *state machine* dikunci di dalam direktori `/engine`. Seluruh konten naratif, profil karakter, skenario krisis, draf RUU, dan modul pidato diletakkan di dalam `/data` menggunakan format deklaratif (`JSON` / `YAML`).
* **Zero Hardcoding:** Kontributor dari latar belakang non-pemrograman (penulis sastra, ekonom, aktivis, peneliti kebijakan) harus dapat menambahkan tokoh ahli baru, skandal komoditas, atau cabang peristiwa
