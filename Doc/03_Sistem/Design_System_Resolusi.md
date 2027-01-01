# DESIGN SYSTEM RESOLUSI: RINCIAN BERTINGKAT

| Atribut | Nilai |
| :--- | :--- |
| Status | Draft 0.1 (Konseptual, Stack-Agnostic) |
| Induk | `Prinsip_Mesin_Simulasi.md`, Bagian 6 |
| Integrasi | `Design_System_Daerah.md`, `Design_System_Waktu.md`, `Design_Kelindan.md` |

Angka bertanda `[U]` adalah usulan awal yang harus dikalibrasi.

---

## 1. Liga dan Negara

| Unsur liga | Padanan negara | Perbedaan yang menentukan |
| :--- | :--- | :--- |
| Liga | Provinsi, sektor | Provinsi saling bocor lewat harga, orang, uang, dan berita |
| Klub | Kabupaten, kementerian, perusahaan, partai | Tujuannya tidak seragam |
| Pemain | Aktor dan rumah tangga | Jumlahnya ratusan juta |
| Jadwal | Siklus anggaran, musim tanam, pemilu | Irama bertumpuk dan dapat berubah |
| Klasemen | Tidak ada | Tiap pihak punya ukuran sendiri |
| Aturan tetap | Hukum | Dapat diubah oleh peserta |

Akibatnya, wilayah yang tidak diperhatikan tidak boleh sekadar dihitung hasilnya. Ia harus tetap mengirim dan menerima pengaruh.

---

## 2. Empat Sumbu Rincian

Rincian bukan satu tombol. Setiap unit mempunyai tingkat pada empat sumbu yang berdiri sendiri.

| Sumbu | Rendah | Tinggi |
| :--- | :--- | :--- |
| Entitas | Agregat | Individu bernama |
| Perilaku | Aturan kelompok | Keputusan berdasarkan ingatan dan relasi |
| Waktu | Bulanan | Harian |
| Narasi | Angka dalam laporan | Surat, kesaksian, liputan |

Contoh: pasar beras nasional dapat berperilaku harian dengan entitas agregat.

---

## 3. Tingkat Resolusi

| Tingkat | Nama | Representasi | Contoh |
| :--- | :--- | :--- | :--- |
| R0 | Latar | Persediaan dan arus | Neraca pangan kabupaten tanpa sorotan |
| R1 | Kelompok | Arketipe dengan jumlah dan sebaran | Petani gurem pesisir utara Jawa |
| R2 | Organisasi | Aktor kunci dan kepentingan | Dinas, koperasi, pedagang besar |
| R3 | Individu | Nama, watak, ingatan, relasi | Bupati, menteri, warga tetap |

Batas aktif `[U]`: R3 maksimal 500 aktor, R2 maksimal 2.000 organisasi. Batas ini juga dibatasi kemampuan pengujian, bukan hanya komputasi.

---

## 4. Promosi dan Penurunan

### 4.1. Pemicu Promosi

| Pemicu | Berasal dari |
| :--- | :--- |
| Ambang krisis terlampaui | Dunia |
| Terhubung langsung dengan aktor R3 | Dunia |
| Pemilihan, perkara hukum, proyek strategis | Dunia |
| Keterpusatan tinggi dalam jaringan pengaruh | Dunia |
| Dipantau, dikunjungi, atau dipanggil | Pemain |

### 4.2. Aturan

- Ambang turun lebih rendah daripada ambang naik, agar unit tidak bolak-balik.
- Unit tetap di tingkatnya minimal 30 hari `[U]`.
- Penurunan menyimpan ingatan penting, janji, perkara terbuka, dan hal yang pernah diketahui pemain.
- Bila kapasitas penuh, unit dengan pengaruh kausal terkecil diturunkan lebih dulu.

### 4.3. Pengamatan Tidak Boleh Mengubah Nasib

Melihat suatu daerah menambah rincian, bukan mengubah peluang kejadian. Tanpa tindakan pemain, sebaran hasil daerah yang diamati dan tidak diamati harus setara. Pemantauan yang diketahui target adalah tindakan, dan akibatnya dimodelkan secara eksplisit.

---

## 5. Agregasi dan Disagregasi

### 5.1. Besaran yang Dijaga

Penduduk, uang, stok barang, lahan, jabatan, kursi, utang, dan korban tidak boleh bertambah atau hilang karena pergantian tingkat.

### 5.2. Simpan Sebaran, Bukan Rata-Rata

Kelompok menyimpan sebaran pendapatan, utang, tabungan, dan sikap, beserta hubungan antarvariabelnya. Dua daerah dengan rata-rata sama dapat memiliki jumlah keluarga rentan yang sangat berbeda.

### 5.3. Membuat Individu dari Kelompok

1. Individu dibangkitkan dari sebaran kelompok.
2. Pembangkitan memakai *seed* turunan dari dunia, unit, dan urutan, sehingga dapat diulang.
3. Riwayatnya harus cocok dengan peristiwa yang sudah terjadi di daerah itu.
4. Setelah diketahui pemain, identitas dan riwayatnya dikunci.
5. Anggota yang dikeluarkan dari kelompok dikurangi dari sebaran agar tidak terhitung dua kali.

### 5.4. Mengembalikan ke Kelompok

Perubahan yang terjadi pada tingkat rinci harus tercermin di agregat. Kebijakan lokal, jaringan, dan reputasi tidak boleh hilang hanya karena tidak lagi disorot.

---

## 6. Keterhubungan Antarwilayah

| Jaringan | Menyalurkan |
| :--- | :--- |
| Dagang dan logistik | Harga, kelangkaan |
| Fiskal | Transfer, talangan |
| Migrasi dan remitansi | Tenaga, uang, kabar |
| Partai dan patron | Dukungan, tekanan |
| Media | Perhatian, rumor |
| Ekologi | Banjir, asap |

Jaringan aktif pada semua tingkat resolusi.

---

## 7. Banyak Irama

| Proses | Langkah hitung |
| :--- | :--- |
| Harga, rumor, media | Harian |
| Birokrasi, politik | Mingguan |
| Ekonomi rumah tangga, fiskal daerah | Bulanan |
| Pendidikan, demografi, ekologi | Tahunan |

Peristiwa besar memaksa proses lambat terkait dihitung segera. Urutan hitung harus tetap dan tercatat.

---

## 8. Uji Konsistensi

| Uji | Cara | Lulus bila `[U]` |
| :--- | :--- | :--- |
| Konservasi | Promosi dan turunkan berulang | Selisih nol pada besaran yang dijaga |
| Kesetaraan | Jalankan wilayah yang sama pada R1 dan R3, banyak *seed* | Median hasil utama berbeda di bawah 5 persen dan sebaran serupa |
| Pengamat | Bandingkan dengan dan tanpa pengamatan | Tidak ada pergeseran sistematis |
| Ekor | Periksa krisis langka | Tidak hilang atau berlipat pada tingkat rendah |
| Ketahanan | Simulasi sepuluh tahun | Jumlah aktor aktif tetap dalam batas |

Bila R1 tidak dapat menyerupai R3, variabel pembedanya dibawa ke R1 atau unit tersebut tidak boleh diturunkan.

---

## 9. Dokumentasi Model

Setiap subsistem dijelaskan memakai tujuh unsur protokol ODD: tujuan dan pola; entitas, variabel, dan skala; urutan proses; konsep desain; inisialisasi; data masukan; submodel.

Setiap subsistem juga menetapkan minimal tiga pola nyata yang harus muncul bersamaan. Contoh untuk beras: harga naik menjelang panen berikutnya, daerah terpencil lebih parah, dan operasi pasar meredakan harga hanya sementara.

---

## 10. Peran Model Bahasa

Belum diputuskan. Bila dipakai:

- Model bahasa tidak menghitung stok, uang, atau hasil.
- Perilaku adaptif ditanyakan per arketipe, bukan per warga.
- Keluaran dibatasi pada pilihan yang sah dan disimpan agar simulasi dapat diputar ulang.
- Hasilnya diuji terhadap bias budaya dan kecenderungan menyeragamkan kelompok.
- Mesin tetap berjalan tanpa model bahasa.

---

## 11. Rujukan

### 11.1. Resolusi, Validasi, dan Skala

Keberadaan rujukan ini sudah diperiksa. Agent harus membaca sumbernya sebelum mengutip metode atau rumus.

| Rujukan | Dipakai untuk |
| :--- | :--- |
| Davis & Bigelow (1998), *Experiments in Multiresolution Modeling*, RAND MR-1004 | Konsistensi antarresolusi |
| Bigelow & Davis (2003), *Implications for Model Validation of MRMPM*, RAND MR-1750 | Validasi model bertingkat |
| Brom dkk. (2007), *Simulation Level of Detail for Virtual Humans* | Rincian bertahap di sekitar perhatian |
| Navarro, Flacher & Corruble (2011), *Dynamic Level of Detail for Large Scale Agent-Based Urban Simulations*, AAMAS | Perubahan rincian saat berjalan |
| Grimm dkk. (2005), *Pattern-Oriented Modeling*, Science 310 | Kalibrasi dengan banyak pola |
| Grimm dkk. (2020), *The ODD Protocol: A Second Update*, JASSS 23(2) | Dokumentasi model |
| Chopra dkk. (2024/2025), *On the Limits of Agency in Agent-based Models*, AAMAS | Arketipe model bahasa |

### 11.2. Perilaku Negara dan Masyarakat

Rujukan klasik, belum diperiksa ulang untuk dokumen ini.

| Rujukan | Dipakai untuk |
| :--- | :--- |
| Lipsky (1980), *Street-Level Bureaucracy* | Kebijakan berubah di tangan pelaksana |
| Tsebelis (2002), *Veto Players* | Sulitnya mengubah aturan |
| Putnam (1988), *two-level games* | Tawar-menawar luar dan dalam negeri |
| Kuran (1991), *preference falsification* | Ledakan protes yang tampak mendadak |
| Lucas (1976), kritik kebijakan | Aktor mengubah perilaku saat aturan berubah |
| Campbell (1976), hukum indikator | Angka yang dijadikan target akan diakali |
| Scott (1998), *Seeing Like a State* | Negara melihat warga secara tersederhana |
| Winters (2011), *Oligarchy* | Pertahanan kekayaan oleh elite |
| Hadiz (2010), *Localising Power in Post-Authoritarian Indonesia* | Elite lokal setelah desentralisasi |
| Aspinall & Berenschot (2019), *Democracy for Sale* | Klientelisme pemilu Indonesia |

---

## 12. Keputusan Terbuka

1. Unit R1: disusun menurut mata pencaharian, wilayah, atau keduanya.
2. Batas jumlah aktor R3 yang masih dapat dirawat.
3. Toleransi kesetaraan per indikator.
4. Sumber data untuk sebaran rumah tangga.
