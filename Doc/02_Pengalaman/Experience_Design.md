# Experience Design: Republik 1708

**Negara yang Hidup dalam Perspektif Presiden**

| Atribut | Nilai |
| :--- | :--- |
| Status | Draft 0.4 (Tersinkron Penuh — Pra-Implementasi) |
| Jenis | Experience Design & Interface Specification |
| Target Platform | Android (Pasar Indonesia; mesin inti lintas-platform untuk pengujian *headless*) |
| Kalender | Kalender Masehi riil mulai Pemilu 2024 (**14 Feb 2024 – 20 Okt 2034**) dengan laporan **Q1–Q4** (`ADR-008`) |
| Keterkaitan | `01_Fondasi/Filosofi_Design.md`, `01_Fondasi/World_Design.md`, `03_Sistem/Design_System.md`, `03_Sistem/Design_System_Presiden.md`, `03_Sistem/Design_System_Waktu.md`, `03_Sistem/Design_System_Birokrasi.md`, `03_Sistem/Design_System_Karakter.md`, `03_Sistem/Design_System_Kelindan.md`, `03_Sistem/Design_System_Sosial.md`, `03_Sistem/Design_System_Ekonomi.md`, `03_Sistem/Design_System_Politik.md`, `03_Sistem/Design_System_Kebudayaan.md`, `03_Sistem/Design_System_Ekologi_Agraria.md`, `03_Sistem/Design_System_Hukum_Keamanan.md`, `03_Sistem/Design_System_Media_Informasi.md`, `03_Sistem/Design_System_Geopolitik_Diplomasi.md`, `03_Sistem/Design_System_Pendidikan_Kesehatan.md`, `04_Arsitektur_Dan_Keputusan/Decision_Log.md` |
| Tujuan | Menetapkan pengalaman pemain, prinsip interaksi, representasi dunia, dan bahasa antarmuka sebelum spesifikasi teknis dan implementasi |

Kata **harus** menandai aturan wajib. Kata **dapat** menandai pilihan. Status usulan `[U-1]`–`[U-11]` dan keputusan arsitektur dilacak terpusat di [Decision_Log.md](../04_Arsitektur_Dan_Keputusan/Decision_Log.md).

---

## 1. Premis Pengalaman

Republik 1708 adalah simulasi kehidupan sebuah negara yang dilihat melalui perspektif seorang Presiden.

Negara tidak berhenti bergerak ketika Presiden tidak mengambil keputusan. Masyarakat tetap bekerja, pasar tetap bertransaksi, birokrasi menjalankan kepentingannya, partai bernegosiasi, media membangun persepsi, dan konflik terus berkembang.

Presiden hanya mempunyai akses terbatas terhadap sebagian informasi, sumber daya, dan instrumen kekuasaan. Pengalaman utama pemain adalah memahami keadaan, menentukan tindakan, menghadapi keterbatasan informasi, dan menanggung konsekuensi.

> Simulator negara melalui perspektif Presiden. Simulator pemerintahan adalah mekanisme interaksi yang memungkinkan pemain memengaruhi negara tersebut.

---

## 2. Pilar Pengalaman

### 2.1. Dunia Tidak Berpusat pada Pemain

- Aktor mengambil keputusan tanpa menunggu instruksi Presiden.
- Institusi mempertahankan kepentingan dan rutinitasnya.
- Kebijakan yang sudah berjalan tetap dieksekusi birokrasi.
- Konflik dapat berkembang tanpa diketahui Presiden.
- Masyarakat dapat mengubah perilaku tanpa melapor kepada pemerintah pusat.

### 2.2. Pengetahuan Terbatas

Pemain tidak mempunyai akses langsung ke Ground Truth. Informasi yang diterima selalu melalui pengamatan, interpretasi, penyaringan, pelaporan, dan distribusi.

Satu konflik pertambangan dapat hadir sebagai laporan kementerian tentang kelanjutan investasi, laporan kepala daerah tentang stabilitas, berita lokal tentang demonstrasi, laporan organisasi sipil tentang penggusuran, memo intelijen tentang konflik kepentingan, dan percakapan informal dengan menteri.

Tidak semua sumber harus salah. Pemain membangun pemahaman melalui triangulasi.

### 2.3. Informasi sebagai Pengalaman Bermain

Kliping, memo, audit, transkrip, surat, notulensi, survei, laporan intelijen, dan dokumen kebijakan adalah materi utama interaksi. Membaca dapat membuka pemahaman baru tanpa langsung memberikan solusi.

### 2.4. Kekuasaan Memiliki Biaya

Pemain dibatasi waktu dan perhatian, kewenangan konstitusional, kapasitas birokrasi, dukungan politik, ketersediaan informasi, risiko konflik kelembagaan, serta konsekuensi sosial dan ekonomi. Tidak bertindak juga merupakan tindakan.

### 2.5. Konsekuensi Tertunda tetapi Dapat Ditelusuri

Konsekuensi dapat muncul beberapa hari, bulan, atau tahun kemudian, termasuk lewat jalur yang tidak direncanakan. Pemain tidak harus langsung mengetahui hubungannya, tetapi hubungan itu harus dapat ditemukan (lihat 2.7).

### 2.6. Tidak Ada Rel Cerita Moral

Pemain dapat melakukan reformasi, berkompromi, memperkuat kekuasaan eksekutif, mengabaikan persoalan, melakukan kooptasi, mengejar kepentingan jangka pendek, atau membangun institusi. Dunia merespons berdasarkan mekanisme simulasi, bukan penilaian moral.

### 2.7. Keadilan Epistemik

Ketidakpastian harus membuat pemain berpikir, bukan menebak.

1. Setiap krisis besar yang tumbuh bertahap harus mengirim minimal dua sinyal yang dapat diakses pemain sebelum meledak `[U-1]`. Bencana mendadak dikecualikan.
2. Setiap fakta yang menentukan keputusan besar harus mempunyai minimal satu jalur verifikasi, meskipun mahal atau lambat.
3. Setiap konsekuensi besar harus meninggalkan minimal satu jejak di Arsip yang menghubungkannya dengan peristiwa atau keputusan sebelumnya.
4. Ketidaksempurnaan informasi harus mempunyai sebab di dalam simulasi.

Sinyal boleh samar, terlambat, tersaring, atau diabaikan pemain. Sinyal tidak boleh tidak ada.

---

## 3. Perspektif dan Batas Pengetahuan

### 3.1. Tiga Lapisan

| Lapisan | Isi | Akses pemain |
| :--- | :--- | :--- |
| **Ground Truth** | Stok beras aktual, keuangan perusahaan, hubungan antarelite, keamanan daerah, kerusakan lingkungan, kondisi rumah tangga | Tidak pernah |
| **Informasi Beredar** | Yang diketahui aktor dan organisasi: laporan daerah, berita, percakapan politik, laporan sipil, informasi pasar, intelijen | Hanya bila sampai atau dicari |
| **Pengetahuan Presiden** | Yang benar-benar telah sampai kepada Presiden | Penuh, tetapi belum tentu benar |

### 3.2. Jejak Asal Informasi

Setiap artefak membawa dua kelompok atribut yang harus dipisahkan.

| Terlihat pemain | Tersembunyi di mesin |
| :--- | :--- |
| Sumber dan jabatan | Waktu kejadian sebenarnya |
| Tanggal dokumen dan tanggal diterima | Waktu pengumpulan sebenarnya |
| Penerima dan tingkat klasifikasi | Kepentingan sumber |
| Waktu kejadian menurut sumber | Akurasi dan kelengkapan |
| Dasar informasi menurut sumber | Niat manipulasi |
| Nada keyakinan dalam kalimat sumber | Skor ketidakpastian |
| Rujukan eksplisit ke nomor dokumen lain | Keterkaitan kausal antarperistiwa |

Atribut tersembunyi tidak boleh bocor melalui warna, ikon, urutan, atau label antarmuka.

### 3.3. Tanpa Indikator Kebenaran

Antarmuka tidak boleh memberi label benar, palsu, jujur, atau berbohong. Pemain menilai lewat konteks, rekam jejak, konsistensi, kepentingan, dan bukti. Sebagian laporan harus dapat dipercaya dan berguna.

### 3.4. Triangulasi oleh Pemain

- Pemain dapat menyandingkan dua atau tiga dokumen (pada layar potret Android, penyandingan dirancang melalui *Compare Tray*: tab geser cepat atau tampilan atas-bawah, tanpa memaksa 3 kolom sempit).
- Pemain dapat menyematkan dokumen ke berkas perkara buatannya sendiri dan menulis catatan.
- Sistem hanya menautkan rujukan eksplisit, seperti nomor surat atau lampiran.
- Sistem tidak boleh menandai kontradiksi atau menyimpulkan hubungan sebab-akibat secara otomatis.

---

## 4. Paradigma Zero-HUD

### 4.1. Prinsip

Informasi dunia tidak disederhanakan menjadi indikator statistik yang selalu terlihat. Antarmuka tidak boleh menampilkan bar kepuasan, bar moralitas, persentase stabilitas, angka kepercayaan aktor, peta mahatahu, atau indikator kebenaran.

### 4.2. Angka Tetap Diperbolehkan

Angka hadir di dalam artefak (APBN, survei, inflasi, produksi, audit, kependudukan, intelijen, kinerja kementerian) dengan sumber dan tanggalnya.

### 4.3. Waktu Ditampilkan sebagai Agenda

Unit Perhatian (AU) adalah satuan mesin dan tidak ditampilkan `[U-2]`.

- Satu blok tampil sebagai empat slot agenda. Satu slot setara 25 AU.
- Setiap tindakan menampilkan perkiraan durasinya dalam slot sebelum dijalankan.
- Tindakan yang melewati batas blok tampil memanjang ke blok berikutnya.

Waktu adalah satu-satunya sumber daya yang boleh diketahui pasti, karena Presiden dapat melihat agendanya sendiri.

### 4.4. Aliran Meja Tanpa Skor

Suhu keadaan dirasakan lewat volume surat, permintaan audiensi, nada berita, dan isi percakapan. Tidak ada meter suhu sosial.

---

## 5. Permukaan Interaksi

Antarmuka berupa satu lingkungan kerja dua dimensi dengan permukaan yang dapat dibuka langsung, bukan ruangan yang harus dijelajahi `[U-3]`.

### 5.1. Meja Kerja

Menerima memo, surat, disposisi, dokumen kebijakan, laporan harian, undangan, permintaan persetujuan, dan agenda. Dokumen mewakili kepentingan yang sedang bergerak, bukan daftar tugas.

### 5.2. Sekretariat

Meminta laporan tambahan, menjadwalkan pertemuan, mengirim disposisi, mengatur prioritas, memanggil pejabat, menunda atau meneruskan berkas. Sekretariat tidak netral: orang di dalamnya memengaruhi aliran informasi.

### 5.3. Ruang Rapat

Sidang kabinet, rapat terbatas, pertemuan kepala lembaga, negosiasi politik, audiensi sipil, pertemuan investor atau oligarki. Setiap pertemuan dapat memunculkan perbedaan kepentingan, kontradiksi, negosiasi, dan respons di luar harapan.

Percakapan disajikan sebagai dialog bergiliran dengan pilihan tindakan terstruktur, tanpa input teks bebas pada prototipe `[U-4]`. Setiap rapat menghasilkan notulensi yang masuk Arsip. Notulensi ditulis oleh seseorang dan dapat menghilangkan sesuatu.

### 5.4. Arsip Negara

Mencari, membandingkan, melihat riwayat kebijakan dan keputusan, menghubungkan dokumen dengan aktor, mengakses rekam jejak. Arsip hanya berisi yang telah sampai kepada Presiden atau yang diminta dan diperolehnya.

### 5.5. Media dan Ruang Publik

Koran, televisi, portal berita, pers independen/lokal, survei, pernyataan organisasi, editorial, respons atas pidato, serta **5 platform media sosial** (**X, TikTok, Instagram, Threads, YouTube**) sesuai `Design_System_Media_Informasi.md`.

- **Pers sebagai aktor:** Outlet media memiliki kepemilikan dan model bisnis; dapat **"dibeli"** (akuisisi konglomerat/belanja iklan negara), dibatasi aksesnya (*gatekeeping*), ditekan dengan teror/UU ITE, hingga **dibredel** (memicu *Streisand Effect* dan efek bumerang epistemik).
- **Lima karakter platform medsos:** **X** (utas investigasi, *leaking wars*, *buzzer*), **TikTok** (video pendek viral, *tebar pesona* politisi, meme), **Instagram** (*carousel* infografis *Kabinet Bayangan*), **Threads** (keluhan biaya hidup kelas menengah), dan **YouTube** (dokumenter/podcast investigasi berumur panjang).
- **Amplifikasi lintas-platform:** Isu kecil dapat merambat dari warga lokal/medsos ke pers independen, lalu memaksa media arus utama ikut memberitakan hingga memicu *Auto-Interrupt*.

### 5.6. Komunikasi

| Saluran | Kecepatan | Tercatat | Risiko bocor |
| :--- | :--- | :--- | :--- |
| Surat resmi | Lambat | Selalu | Salinan beredar di birokrasi |
| Pesan tertulis | Cepat | Ya | Tangkapan layar |
| Telepon | Cepat | Tidak selalu | Kesaksian pihak kedua |
| Percakapan langsung | Butuh jadwal | Tidak, kecuali ada notulis | Ingatan peserta |

---

## 6. Artefak sebagai Representasi Dunia

| Artefak | Fungsi |
| :--- | :--- |
| Kliping koran & portal berita | Peristiwa dan *framing* pers (terpengaruh kepemilikan & tekanan iklan) |
| Kartu media sosial (X, TikTok, IG, Threads, YouTube) | Persepsi tersegmentasi, satire, bocoran, infografis, & dokumenter panjang |
| Memo kementerian | Posisi dan laporan birokrasi |
| Laporan ekonomi kuartalan (`Q1–Q4`) | Rilis berkala Menteri/BPS sesuai kalender riil (memiliki *reporting lag* & bias) |
| Audit | Bukti administratif dan keuangan |
| Laporan intelijen | Informasi lapangan dan analisis |
| Notulensi rapat & agenda KTT/tamu negara | Posisi, konflik, MoU bilateral, dan komitmen aktor |
| Surat warga | Pengalaman masyarakat & *Warga Tetap* (`U-9`) |
| Hasil survei | Perkiraan opini publik (independen vs. pesanan) |
| Pidato | Komunikasi domestik & internasional (G20, ASEAN, COP, PBB) |
| Dokumen anggaran (APBN/RAPBN) | Alokasi dan pelaksanaan sumber daya |
| Percakapan informal | Relasi dan informasi nonformal |
| Arsip kebijakan | Jejak keputusan dan implementasi |
| Laporan daerah | Kondisi lokal (*penguasa kecil*) |

### 6.1. Konteks

Setiap artefak harus terasa dibuat oleh seseorang dengan tujuan tertentu. Kementerian menulis dengan hati-hati, aktivis menekankan dampak kemanusiaan, intelijen menyajikan indikasi belum terverifikasi, berita lokal membawa detail yang tidak dimiliki media nasional.

### 6.2. Ketidaklengkapan

Dokumen dapat terlambat, tidak lengkap, salah konteks, berkepentingan, menghilangkan informasi, atau memakai data benar yang tidak representatif. Sebabnya harus ada di dalam simulasi.

### 6.3. Riwayat

Dokumen lama tetap relevan: asal kebijakan, janji menteri yang berubah, konflik yang pernah dilaporkan, peringatan audit yang diabaikan, dan pernyataan Presiden yang bertentangan dengan rekam jejaknya.

### 6.4. Kepadatan Baca

Setiap dokumen mempunyai tiga lapisan `[U-5]`.

| Lapisan | Batas panjang | Fungsi |
| :--- | :--- | :--- |
| Kepala | Sumber, perihal, tanggal | Memilah |
| Ringkasan | Maksimal 60 kata | Memahami posisi sumber |
| Isi penuh | Maksimal 300 kata, lampiran terpisah | Menemukan detail dan celah |

Ringkasan dapat menghilangkan hal penting yang ada di isi penuh atau lampiran. Di situlah membaca dalam menjadi bernilai.

Membuka isi penuh atau lampiran untuk pertama kali memakan slot. Membaca ulang dokumen yang sudah dibuka gratis.

---

## 7. Aktivitas Pemain

| Aktivitas | Isi | Menghasilkan |
| :--- | :--- | :--- |
| Membaca | Dokumen, berita, memo, komunikasi | Pengetahuan |
| Membandingkan | Menyandingkan sumber | Pertanyaan baru, tanpa biaya untuk dokumen yang sudah dibuka |
| Menyelidiki | Audit, verifikasi lapangan, pendalaman intelijen | Artefak baru setelah jeda |
| Memanggil | Menteri, kepala lembaga, penasihat, pihak luar | Pertemuan dan notulensi |
| Berdialog | Negosiasi, klarifikasi, tekanan, kompromi | Komitmen, perubahan relasi |
| Memutuskan | Menyetujui, menolak, menunda, mengubah, mendelegasikan | Disposisi |
| Mengawasi | Memeriksa implementasi | Selisih antara instruksi dan laporan |
| Mengomunikasikan | Pidato dan pernyataan | Janji dan klaim yang tercatat |
| Mengabaikan | Membiarkan persoalan | Ruang bagi aktor lain |
| Beraktivitas privat | Menghabiskan waktu di luar urusan negara | Waktu terpakai, catatan istana yang dapat bocor |

### 7.1. Umpan Balik Keputusan

Setiap disposisi harus menghasilkan rantai artefak:

1. Tanda terima atau catatan penerusan.
2. Laporan pelaksanaan, penundaan, keberatan, atau tidak ada kabar sama sekali.
3. Dampak yang muncul di sumber lain: berita, surat warga, data, atau percakapan.

Laporan pelaksanaan mengikuti bias pelaksananya. Ketiadaan laporan harus dapat diperiksa lewat daftar disposisi terbuka milik Presiden.

---

## 8. Pengalaman Waktu

Kalender permainan mengikuti **kalender Masehi riil mulai Pemilu 2024 (14 Februari 2024 – 20 Oktober 2034)** dengan laporan ekonomi kuartalan (**Q1–Q4** sesuai `ADR-008` dan `Design_System_Waktu.md`). Pemain dapat melihat hari, bulan, tahun, dan kuartal secara pasti—termasuk jadwal **KTT/forum internasional (G20, ASEAN, COP, PBB)** serta **kunjungan kenegaraan** yang menimbulkan kekosongan perhatian di dalam negeri (*away-from-desk vacuum*).

### 8.1. Arus Kalender

Dunia bergerak otomatis. Pemain dapat mengamati agenda, membaca berita dan ringkasan, menunggu laporan, menjeda, mempercepat, atau melompat ke agenda berikutnya.

Di mode ini pemain dapat memberi **disposisi singkat** pada berkas masuk tanpa membuka Hari Aktif `[U-6]`: teruskan ke menteri, tunda, atau jadwalkan. Disposisi singkat hanya berdasar ringkasan. Membuka isi penuh, menyelidiki, dan memutuskan sendiri membutuhkan Hari Aktif.

### 8.2. Hari Aktif

Empat blok: Pagi, Siang, Sore, Malam. Masing-masing empat slot. Ritme berubah dari mengamati menjadi terlibat langsung.

Pemain dapat membuka Hari Aktif kapan saja.

### 8.3. Auto-Interrupt

Pemicu harus berdasar simulasi: krisis nasional, agenda kenegaraan penting, kebijakan memasuki tahap kritis, bocoran besar, atau konflik politik yang membutuhkan keputusan Presiden.

Tidak semua berita menghasilkan interupsi.

### 8.4. Berkas Menua

Sebelum berkas masuk fase merah, Sekretariat mengirim pengingat `[U-7]`. Pengingat muncul di Arus Kalender tanpa menghentikan waktu. Pengingat dapat terlambat atau diberi prioritas rendah sesuai perilaku Sekretariat, tetapi tetap tercatat di daftar berkas tertunda.

### 8.5. Lembur

Memakai blok Malam mengurangi slot Pagi pada hari kalender berikutnya `[U-8]`. Jika hari berikutnya berjalan di Arus Kalender, disposisi rutin hari itu ditangani Sekretariat menurut kepentingannya sendiri, dan hasilnya tercatat di Arsip.

### 8.6. Pengabaian Aktif

Pemain dapat mengakhiri Hari Aktif tanpa menghabiskan slot, menunda, atau mengabaikan dokumen. Dunia tidak membeku: masalah dapat berkembang, mereda, berpindah jalur, atau ditangani aktor lain.

---

## 9. Kehidupan Masyarakat

| Kebijakan | Representasi |
| :--- | :--- |
| Energi | Harga bahan bakar, berita transportasi, pengeluaran rumah tangga, keluhan usaha kecil, gangguan distribusi, percakapan warga |
| Pertambangan | Laporan konsesi, peta wilayah, konflik tanah, kesaksian, kerusakan lingkungan, respons perusahaan, hubungan pusat-daerah |
| Pendidikan | Anggaran, biaya sekolah, laporan guru, fasilitas, akses antardaerah, perubahan perilaku keluarga |

Kehidupan normal juga harus hadir: warga bekerja, berdagang, belajar, berkeluarga, beradaptasi, berpindah, dan bertahan.

### 9.1. Warga Tetap

Simulasi memelihara sejumlah kecil rumah tangga dari wilayah dan kelas berbeda yang muncul berulang sepanjang permainan `[U-9]`, misalnya petani padi, keluarga nelayan, pekerja pabrik dengan anak kuliah, dan warga adat di dekat konsesi.

- Keadaan mereka diturunkan dari Ground Truth wilayahnya.
- Mereka muncul lewat surat, kutipan berita, atau unggahan, bukan lewat panel profil.
- Mereka dapat pindah, berhenti menulis, atau hilang.

Perubahan pada orang yang sama lebih terasa daripada seribu warga anonim dan menekan kebutuhan konten generik.

---

## 10. Bahasa Visual

### 10.1. Prinsip

Institusional tetapi tidak kaku, realistis tanpa harus fotorealistis, informatif tanpa menyerupai dashboard korporasi, berkarakter historis-administratif, mengutamakan keterbacaan, dan membedakan sumber secara jelas.

### 10.2. Identitas Artefak

| Jenis | Karakter visual |
| :--- | :--- |
| Memo Presiden | Formal, ringkas, administratif |
| Dokumen rahasia | Berlapis, dengan penanda akses |
| Laporan kuartalan (`Q1–Q4`) & APBN | Resmi, tabel ringkas dengan tanggal rilis & catatan sumber |
| Koran & portal berita | Editorial, hierarki berita, *headline*, nama penerbit jelas |
| **X** *(Twitter)* | Utas pendek berantai, penanda tagar, tangkapan layar bocoran |
| **TikTok** | Kartu klip video pendek vertikal dengan kutipan utama & nada populer |
| **Instagram** | Kartu visual / *carousel* infografis ringkas |
| **Threads** | Percakapan ringan-kritis berbentuk balasan pendek |
| **YouTube** | Kartu dokumenter / *podcast* dengan durasi & ringkasan poin bahasan |
| Audit | Tabel, bukti, catatan pemeriksaan |
| Surat warga | Personal, tidak seragam |
| Notulensi | Urutan pembahasan dan keputusan |
| Laporan intelijen | Ringkas, indikasi, ketidakpastian |

### 10.3. Ruang

Tidak memerlukan 3D. Ilustrasi, fotografi, komposisi dokumen, atau grafis dapat digunakan.

### 10.4. Aksesibilitas

- Ukuran teks dapat diubah.
- Perbedaan sumber tidak hanya bergantung pada warna.
- Tulisan tangan atau tekstur dokumen mempunyai mode teks polos.
- Seluruh aktivitas dapat dilakukan tanpa mengejar waktu nyata saat Hari Aktif.

---

## 11. Kontrak Antarmuka dan Mesin Simulasi

1. Antarmuka tidak boleh menjadi sumber kebenaran dunia.
2. Representasi informasi harus berasal dari keadaan dan peristiwa simulasi.
3. Pemain hanya mengakses informasi sesuai batas pengetahuannya.
4. Setiap tindakan harus tercatat dan mempunyai biaya atau dampak. Dampaknya bersyarat dan tidak dijamin.
5. Setiap artefak harus terhubung dengan peristiwa, aktor, atau institusi.
6. Riwayat keputusan harus dapat ditelusuri.
7. Dunia tetap berkembang di luar aktivitas pemain.
8. Penyajian informasi tidak boleh mengubah Ground Truth secara diam-diam.
9. Informasi, interpretasi, dan fakta harus dapat dibedakan di dalam mesin.
10. Teks artefak tidak boleh menambahkan fakta yang tidak ada dalam data simulasi, baik teks itu dibuat dari templat maupun model bahasa `[U-10]`.
11. Artefak yang sudah diterima tidak boleh berubah isinya. Koreksi hadir sebagai artefak baru.
12. Pengalaman visual tidak boleh mensyaratkan simulasi 3D.

---

## 12. Non-Goals

- Simulasi 3D kehidupan masyarakat.
- Pemain sebagai pengendali mahatahu.
- Seluruh statistik negara tersaji langsung.
- Semua persoalan diubah menjadi misi atau quest.
- Aktor yang hanya bereaksi terhadap pemain.
- Cerita linear dengan akhir yang sudah ditentukan.
- Teks panjang tanpa fungsi.
- Ketidakpastian acak tanpa dasar kausal.
- Indikator moral sebagai pengganti kompleksitas dunia.

---

## 13. Kriteria Keberhasilan Prototipe

Ambang angka berikut adalah usulan awal untuk uji main `[U-11]`.

| Kode | Kriteria | Cara menguji | Lulus bila |
| :--- | :--- | :--- | :--- |
| A | Dunia mandiri | Jalankan 90 hari tanpa input | Ada perubahan yang dapat dibaca dari minimal tiga sumber |
| B | Pengetahuan terbatas | Audit semua layar | Tidak ada atribut tersembunyi yang tampil |
| C | Informasi beragam | Ambil satu peristiwa | Minimal tiga sumber dengan sudut pandang berbeda |
| D | Aktivitas bermakna | Catat hasil tiap aktivitas | Tiap aktivitas menghasilkan sesuatu yang tidak bisa diperoleh dari aktivitas lain |
| E | Biaya perhatian | Uji main satu Hari Aktif | Pemain tidak sempat membuka semua berkas |
| F | Konsekuensi berkelanjutan | Bandingkan dua keputusan dari keadaan awal yang sama | Perbedaan terlihat setelah 30 hari atau lebih |
| G | Kehidupan masyarakat | Wawancara penguji | Penguji dapat menceritakan nasib minimal satu warga |
| H | Konsistensi sejarah | Telusuri Arsip | Tidak ada kontradiksi tanpa sebab simulasi |
| I | Keterbacaan | Penguji baru tanpa penjelasan | Disposisi pertama dibuat dalam lima menit |
| J | Keadilan epistemik | Tanyakan sebab krisis setelah sesi | Mayoritas penguji dapat menunjuk minimal satu jejak |
| K | Tidak membosankan | Tawarkan sesi lanjutan | Mayoritas penguji ingin melanjutkan |

Hari pertama permainan berfungsi sebagai pengenalan di dalam dunia: serah terima berkas dan pengarahan Sekretariat, tanpa layar tutorial terpisah.

---

## 14. Keputusan Usulan dan Pertanyaan Terbuka

### 14.1. Usulan Menunggu Persetujuan

| Kode | Usulan | Risiko bila ditolak |
| :--- | :--- | :--- |
| U-1 | Minimal dua sinyal sebelum krisis bertahap | Krisis terasa acak |
| U-2 | AU disembunyikan, tampil sebagai slot agenda | Antarmuka menjadi permainan menghitung poin |
| U-3 | Satu lingkungan kerja 2D tanpa penjelajahan ruang | Biaya aset dan navigasi naik |
| U-4 | Dialog terstruktur tanpa teks bebas | Kontrak mesin menjadi jauh lebih sulit |
| U-5 | Dokumen tiga lapis dengan batas panjang | Beban baca tidak terkendali |
| U-6 | Disposisi singkat di Arus Kalender | Berkas menumpuk di antara Hari Aktif |
| U-7 | Pengingat sebelum fase merah | Eskalasi terasa sebagai jebakan |
| U-8 | Lembur memengaruhi hari kalender berikutnya | Penalti tertunda berminggu-minggu dan tidak terasa |
| U-9 | Warga tetap | Masyarakat terasa anonim |
| U-10 | Teks artefak tidak boleh mengarang fakta | Dunia menjadi tidak konsisten |
| U-11 | Ambang uji prototipe | Keberhasilan tidak dapat diukur |

### 14.2. Masih Terbuka

1. ~~Platform sasaran utama~~ → **Android** (diputuskan; inti mesin tetap lintas-platform untuk pengujian *headless*).
2. Teks artefak dibuat dari templat, model bahasa, atau gabungan *(rekomendasi konsep: templat deterministik berbasis slot saat runtime)*.
3. Seberapa besar variasi visual antarinstitusi pada prototipe.
4. Cara mencegah repetisi konten sepanjang sepuluh tahun.
5. Ritme Arus Kalender dan Hari Aktif untuk sesi main yang realistis, termasuk target durasi satu periode.

### 14.3. Sinkronisasi Dokumen Lain (Telah Diterapkan)

| Dokumen | Status Sinkronisasi |
| :--- | :--- |
| `03_Sistem/Design_System_Waktu.md` | **Selesai** — `U-2`, `U-6`, `U-7`, `U-8`, `C-2`, `C-4`; "indikator suhu sosial" dihapus. |
| `README.md`, `03_Sistem/Design_System.md`, `03_Sistem/Design_System_Presiden.md` | **Selesai** — `U-8` pada aturan lembur; `C-1` (kalender riil 2024–2034, ~3.900 hari / tepatnya 3.901 hari); `C-5` (*seeded deterministic*); rename `.md`. |
| `03_Sistem/Design_System_Birokrasi.md` | **Selesai** — `U-10`; pemisahan atribut laporan `public` vs `hidden`; `C-6` pipa kanonik. |
| `03_Sistem/Design_System_Kelindan.md` | **Selesai** — `C-5` (*seeded deterministic*); `C-6` pemetaan pipa kanonik. |

---

## 15. Arahan Technical Architecture Review

Agent Architect Tech meninjau dokumen ini, bukan menerimanya otomatis.

Fokus review:

- Kelayakan implementasi pengalaman.
- Pemisahan simulasi, representasi informasi, dan antarmuka.
- Model data artefak dan keterkaitannya dengan peristiwa.
- Mekanisme pembatasan pengetahuan pemain.
- Siklus waktu dan pembaruan dunia.
- Penyimpanan riwayat dan save game.
- Determinisme: keadaan awal, keputusan, dan seed yang sama menghasilkan hasil yang sama untuk pengujian.
- Skalabilitas aktor, dokumen, dan peristiwa.
- Performa dan kompleksitas implementasi.
- Risiko simulasi yang tidak konsisten.

Perubahan yang mengorbankan prinsip inti pengalaman harus dijelaskan konsekuensinya dan dikembalikan untuk keputusan desain.

Prioritas keputusan:

1. Konsistensi dunia simulasi.
2. Integritas perspektif Presiden.
3. Keterbacaan dan kegunaan antarmuka.
4. Kelayakan implementasi.
5. Efisiensi teknis.

---

## Penutup

Pemain tidak seharusnya merasa mengoperasikan negara lewat dashboard. Pemain seharusnya merasa menjalani masa pemerintahan di tengah negara yang memiliki sejarah, kepentingan, konflik, kehidupan sosial, dan masa depan sendiri.

Kadang Presiden mengetahui sesuatu lebih lambat daripada masyarakat yang mengalaminya. Kadang keputusan sederhana di meja kerja mengubah kehidupan ribuan orang. Kadang tidak memutuskan adalah keputusan yang paling menentukan.

Ketika sepuluh tahun berakhir, pemain tidak memperoleh skor. Ia berhadapan dengan sejarah yang terbentuk selama masa kekuasaannya.

**Republik 1708 adalah simulasi tentang negara yang terus hidup, bahkan ketika Presiden tidak tahu apa yang sedang terjadi.**
