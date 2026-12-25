# DESIGN SYSTEM DAERAH: REPUBLIK 1708

| Atribut | Nilai |
| :--- | :--- |
| Status | Draft 0.1 (Konseptual, Stack-Agnostic) |
| Jenis | Spesifikasi Sistem Pemerintahan Daerah, Konflik Wilayah, Bantuan, dan Bencana |
| Latar | Indonesia alternatif, titik cabang 14 Februari 2024 |
| Integrasi | `Design_System_Birokrasi.md`, `Design_System_Politik.md`, `Design_System_Ekonomi.md`, `Design_System_Hukum_Keamanan.md`, `Design_System_Ekologi_Agraria.md`, `Design_System_Sosial.md`, `Design_System_Waktu.md`, `Design_Kelindan.md`, `Experience_Design.md` |

---

## 1. Prinsip

1. Daerah adalah pemerintahan dengan kepentingan sendiri, bukan cabang Istana.
2. Presiden memengaruhi daerah lewat kewenangan, anggaran, penegakan hukum, dan politik. Perintah langsung hanya berlaku pada urusan pusat.
3. Warga tidak selalu tahu siapa yang berwenang. Kesalahan daerah dapat dibebankan kepada Presiden.
4. Tidak ada provinsi yang berwatak tunggal. Perilaku berasal dari aktor, kepentingan, kapasitas, dan sejarah.
5. Nama lembaga memakai nama asli. Seluruh orang hidup bernama fiktif.
6. Peristiwa sebelum titik cabang terkunci, ketetapan yang sudah disahkan terjadwal, dan peristiwa nyata sesudahnya hanya kemungkinan bersyarat.

---

## 2. Resolusi Simulasi

| Tingkat | Cakupan | Isi |
| :--- | :--- | :--- |
| **Provinsi** | 38, selalu aktif | Gubernur, DPRD, APBD, indikator wilayah, peristiwa |
| **Kabupaten/Kota Agregat** | 514 wilayah (416 kabupaten, 98 kota) | Tipe perilaku, kapasitas, indikator ringkas |
| **Kabupaten/Kota Sorotan** | Dipromosikan saat relevan | Kepala daerah bernama, anggaran, proyek, relasi |

Kabupaten dan kota administrasi di DKI Jakarta dipimpin pejabat yang diangkat, bukan dipilih.

Promosi terjadi karena krisis, proyek strategis, kunjungan Presiden, perkara hukum, atau sorotan media. Data aktor yang dipromosikan harus konsisten dengan data agregatnya. Aktor yang pernah dipromosikan tidak dihapus dari memori dunia.

---

## 3. Daftar Provinsi

| ID | Provinsi | Ibu kota | Status atau ciri struktural |
| :--- | :--- | :--- | :--- |
| ACE | Aceh | Banda Aceh | Otonomi khusus, pascakonflik, rawan gempa dan banjir |
| SUMUT | Sumatera Utara | Medan | Perkebunan, gerbang perdagangan |
| SUMBAR | Sumatera Barat | Padang | Rawan gempa dan tsunami |
| RIAU | Riau | Pekanbaru | Migas, sawit, kebakaran lahan |
| JAMBI | Jambi | Jambi | Batu bara, sawit |
| SUMSEL | Sumatera Selatan | Palembang | Energi, lahan gambut |
| BENGKULU | Bengkulu | Bengkulu | Pesisir barat, rawan gempa |
| LAMPUNG | Lampung | Bandar Lampung | Pangan, jalur logistik Sumatera-Jawa |
| BABEL | Kepulauan Bangka Belitung | Pangkalpinang | Timah |
| KEPRI | Kepulauan Riau | Tanjungpinang | Perbatasan laut, industri |
| DKI | DKI Jakarta | Jakarta | Kekhususan ibu kota, banjir |
| JABAR | Jawa Barat | Bandung | Penduduk terbesar, industri |
| JATENG | Jawa Tengah | Semarang | Lumbung pangan, industri padat karya |
| DIY | DI Yogyakarta | Yogyakarta | Keistimewaan, gubernur tidak dipilih lewat Pilkada |
| JATIM | Jawa Timur | Surabaya | Basis suara besar, industri, pangan |
| BANTEN | Banten | Serang | Industri, penyangga Jakarta |
| BALI | Bali | Denpasar | Pariwisata |
| NTB | Nusa Tenggara Barat | Mataram | Pariwisata, tambang |
| NTT | Nusa Tenggara Timur | Kupang | Kepulauan, kekeringan, perbatasan |
| KALBAR | Kalimantan Barat | Pontianak | Perbatasan darat, sawit |
| KALTENG | Kalimantan Tengah | Palangka Raya | Gambut, lahan pangan |
| KALSEL | Kalimantan Selatan | Banjarbaru | Batu bara, banjir |
| KALTIM | Kalimantan Timur | Samarinda | Tambang, lokasi IKN |
| KALTARA | Kalimantan Utara | Tanjung Selor | Perbatasan, proyek energi dan industri |
| SULUT | Sulawesi Utara | Manado | Gerbang Pasifik, gunung api |
| SULTENG | Sulawesi Tengah | Palu | Nikel, rawan gempa |
| SULSEL | Sulawesi Selatan | Makassar | Pusat logistik timur |
| SULTRA | Sulawesi Tenggara | Kendari | Nikel |
| GORONTALO | Gorontalo | Gorontalo | Pertanian, fiskal terbatas |
| SULBAR | Sulawesi Barat | Mamuju | Fiskal terbatas, rawan gempa |
| MALUKU | Maluku | Ambon | Kepulauan, biaya logistik tinggi |
| MALUT | Maluku Utara | Sofifi | Nikel, kepulauan |
| PAPUA | Papua | Jayapura | Otonomi khusus, perbatasan |
| PABAR | Papua Barat | Manokwari | Otonomi khusus, gas |
| PABD | Papua Barat Daya | Sorong | Otonomi khusus, pintu logistik |
| PASEL | Papua Selatan | Merauke | Otonomi khusus, proyek lahan pangan |
| PATENG | Papua Tengah | Nabire | Otonomi khusus, tambang, konflik bersenjata |
| PAPEG | Papua Pegunungan | Wamena | Otonomi khusus, akses terberat, konflik bersenjata |

---

## 4. Kepala Daerah

### 4.1. Garis Waktu

| Waktu | Keadaan |
| :--- | :--- |
| Awal permainan | Banyak daerah dipimpin Penjabat (Pj) yang diangkat pusat |
| November 2024 | Pilkada serentak (terjadwal) |
| 2025 | Pergantian ke kepala daerah definitif |
| Sesudahnya | Jadwal Pilkada berikutnya bergantung pada peristiwa hukum dan politik dalam permainan |

Pj cenderung patuh tetapi lemah mandat lokal. Kepala daerah terpilih mempunyai basis sendiri. Pergantian ini mengubah cara daerah merespons Presiden.

### 4.2. Model Aktor

Memakai parameter aktor di `Design_System_Birokrasi.md`, ditambah:

| Variabel | Makna |
| :--- | :--- |
| `party_alignment` | Posisi terhadap koalisi Presiden |
| `local_mandate` | Kekuatan dukungan elektoral |
| `patron_network` | Penyokong dana dan politik |
| `dynasty_ties` | Ikatan keluarga kekuasaan |
| `administrative_capacity` | Kemampuan birokrasi melaksanakan |
| `national_ambition` | Keinginan naik ke panggung nasional |
| `legal_exposure` | Kerentanan terhadap perkara |

### 4.3. Respons terhadap Kebijakan Pusat

Melaksanakan, melaksanakan setengah hati, menunda dengan alasan teknis, membajak untuk kepentingan sendiri, menolak terbuka, atau meminta imbalan.

---

## 5. Kewenangan dan Tuas

| Urusan | Pemegang utama | Tuas Presiden |
| :--- | :--- | :--- |
| Jalan nasional | Pusat | Perintah langsung, anggaran kementerian |
| Jalan provinsi dan kabupaten/kota | Daerah | DAK, instruksi presiden, pengambilalihan pendanaan |
| Transportasi umum perkotaan | Daerah | Subsidi, proyek strategis, pendampingan |
| Pendidikan, kesehatan, layanan dasar | Terbagi | Standar nasional, transfer, program pusat |
| Penegakan hukum | Polri, Kejaksaan, pengadilan (pusat) | Penunjukan dan arahan sesuai kewenangan |
| Ketertiban daerah | Satpol PP | Pembinaan Kemendagri |
| Perda bermasalah | Daerah dan DPRD | Evaluasi, tekanan fiskal, jalur uji materi |

Pusat tidak dapat membatalkan Perda secara sepihak.

---

## 6. Fiskal Daerah

| Sumber | Sifat |
| :--- | :--- |
| Pendapatan Asli Daerah | Sangat timpang antardaerah |
| Dana Alokasi Umum | Penopang belanja rutin |
| Dana Alokasi Khusus | Tuas program prioritas |
| Dana Bagi Hasil | Sumber sengketa di daerah penghasil |
| Dana Desa | Menjangkau desa, rawan penyimpangan lokal |
| Dana Otonomi Khusus | Aceh dan wilayah Papua |

**Kondisi awal Otsus Aceh:** berakhir pada 2027. Perpanjangan adalah peristiwa bersyarat yang harus diperjuangkan, dengan besaran dan syarat hasil negosiasi.

**Kondisi awal Otsus Papua:** 2,25 persen dari plafon DAU nasional menurut UU 2/2021, sampai 2041.

---

## 7. Ketimpangan Akses

Setiap wilayah mempunyai vektor akses, bukan satu skor.

| Dimensi | Contoh akibat |
| :--- | :--- |
| `road_and_port_access` | Harga barang, evakuasi, distribusi bantuan |
| `electricity_access` | Sekolah, usaha, layanan kesehatan |
| `internet_access` | Kecepatan berita, administrasi bantuan |
| `health_access` | Kematian ibu dan bayi, penanganan wabah |
| `education_access` | Putus sekolah, migrasi |
| `clean_water_access` | Penyakit, beban rumah tangga |
| `logistics_cost` | Inflasi daerah |

Ketimpangan memengaruhi keterlambatan informasi. Wilayah berakses rendah mengirim kabar lebih lambat dan lebih sedikit, sehingga tampak lebih tenang daripada keadaan sebenarnya.

---

## 8. Penyaluran Bantuan Pusat

### 8.1. Rantai

Keputusan, penganggaran, basis data penerima, penyalur, daerah, desa, rumah tangga.

### 8.2. Titik Gagal

| Titik | Kegagalan |
| :--- | :--- |
| Data penerima | Salah sasaran, warga miskin tidak terdata, data ganda |
| Pencairan | Terlambat karena regulasi atau kas |
| Distribusi fisik | Akses putus, biaya logistik, barang rusak |
| Perantara | Potongan, penahanan, pengalihan ke pendukung |
| Pengemasan politik | Klaim oleh kepala daerah, partai, atau calon |
| Pelaporan | Realisasi 100 persen di kertas tanpa bukti di lapangan |

Setiap penyaluran mencatat jumlah dialokasikan, dicairkan, dilaporkan diterima, dan benar-benar diterima. Angka terakhir adalah Ground Truth.

### 8.3. Pilihan Desain Program

Tunai lebih cepat dan sulit dipotong tetapi bergantung pada akses keuangan. Barang menjangkau wilayah tanpa pasar tetapi rawan bocor. Percepatan menaikkan cakupan dan menurunkan ketepatan sasaran.

---

## 9. Bencana Alam

### 9.1. Sumber

Gempa, tsunami, dan erupsi dapat terjadi mendadak. Banjir, longsor, kekeringan, dan kebakaran lahan dipengaruhi musim serta keputusan tata ruang, sehingga memberi sinyal dini.

### 9.2. Tahapan

| Tahap | Pelaku utama | Keputusan Presiden yang mungkin |
| :--- | :--- | :--- |
| Mitigasi | Daerah, kementerian teknis | Anggaran, tata ruang, sistem peringatan |
| Peringatan dini | BMKG, PVMBG, BPBD | Dukungan evakuasi |
| Tanggap darurat | BPBD, BNPB, TNI, Polri, Basarnas | Pengerahan, Dana Siap Pakai, status nasional, bantuan asing |
| Transisi | Daerah dan BNPB | Hunian sementara, pemulihan layanan |
| Rehabilitasi dan rekonstruksi | Daerah, kementerian, BNPB | Anggaran multi-tahun, relokasi |

### 9.3. Friksi Birokrasi

- Status darurat daerah belum ditetapkan sehingga dana tertahan.
- Data korban dan kerusakan berbeda antarinstansi.
- Pengadaan darurat membuka peluang penyimpangan.
- Bantuan menumpuk di posko utama dan tidak sampai ke wilayah terisolasi.
- Perhatian publik reda sebelum rekonstruksi selesai.

### 9.4. Status Nasional

Penetapan status bencana nasional memperbesar sumber daya dan tanggung jawab pusat. Penetapan atau penolakan mempunyai biaya politik, fiskal, dan diplomatik.

---

## 10. Aceh

### 10.1. Kondisi Awal

Aceh berada dalam keadaan damai sejak MoU Helsinki 2005. Mantan gerakan bersenjata telah masuk politik elektoral. Separatisme bersenjata bukan kondisi awal.

### 10.2. Sumber Ketegangan

Keberlanjutan Otsus, butir perdamaian yang dianggap belum tuntas, simbol daerah, pembagian hasil sumber daya, kemiskinan, korupsi elite lokal, dan penanganan bencana.

### 10.3. Variabel

`peace_dividend`, `mou_fulfillment`, `elite_cohesion_local`, `center_trust`, `independence_sentiment`, `armed_splinter_risk`.

### 10.4. Eskalasi

Kekecewaan, mobilisasi politik, krisis pusat-daerah, lalu kemunculan kelompok sempalan. Setiap tahap harus dapat dicegah atau diredakan. Lompatan dari damai ke perang terbuka tidak diperbolehkan.

---

## 11. Papua

### 11.1. Kondisi Awal

Enam provinsi dengan otonomi khusus. Konflik bersenjata berlangsung di sebagian wilayah, berdampingan dengan gerakan politik damai, tuntutan hak adat, dan warga yang mengutamakan layanan sehari-hari. Intensitas berbeda antarkabupaten.

### 11.2. Aktor

Pemerintah provinsi dan kabupaten, Majelis Rakyat Papua, lembaga adat, gereja, organisasi mahasiswa dan sipil, kelompok bersenjata, TNI, Polri, perusahaan ekstraktif, pendatang, pengungsi, dan komunitas internasional.

### 11.3. Variabel

`security_incident_level`, `displacement_count`, `civilian_harm`, `adat_land_conflict`, `otsus_delivery`, `center_trust`, `political_aspiration`, `international_attention`, `access_for_press`.

### 11.4. Pilihan Kebijakan

Operasi keamanan, penegakan hukum, dialog, jeda kemanusiaan, evaluasi Otsus, pengakuan tanah adat, moratorium proyek, layanan dasar, pembukaan akses pers, dan pengungkapan kasus kekerasan. Tidak ada satu pilihan yang menyelesaikan konflik sendirian.

### 11.5. Bahasa Sumber

Setiap sumber memakai istilahnya sendiri untuk kelompok, peristiwa, dan korban. Perbedaan istilah adalah bagian dari informasi. Antarmuka tidak memilihkan istilah yang benar.

### 11.6. Batas Representasi

- Warga sipil hadir sebagai manusia dengan nama dan kehidupan, bukan angka atau latar.
- Masyarakat Papua tidak digambarkan sebagai satu suara.
- Kekerasan disampaikan lewat laporan dan kesaksian tanpa rincian grafis.
- Permainan tidak menyajikan rincian taktis operasi atau serangan.

---

## 12. Rembetan ke Pusat

| Jalur | Contoh |
| :--- | :--- |
| Ekonomi | Jalan rusak, ongkos logistik naik, harga pangan naik |
| Fiskal | Proyek daerah mangkrak lalu meminta talangan |
| Hukum | Operasi tangkap tangan menyeret partai koalisi |
| Politik | Gubernur berprestasi menjadi penantang 2029 |
| Keamanan | Insiden lokal memicu pengerahan dan sorotan |
| Informasi | Video warga viral sebelum laporan resmi tiba |
| Internasional | Konflik atau bencana memengaruhi diplomasi dan investasi |

Rembetan terjadi bila ambang dan konteksnya terpenuhi. Tidak semua masalah daerah menjadi urusan Presiden.

---

## 13. Representasi bagi Pemain

Tidak ada peta berwarna berisi skor provinsi. Daerah hadir lewat surat kepala daerah, laporan Kemendagri, laporan BNPB, memo intelijen, berita lokal, surat warga, audit, dan permintaan audiensi.

Peta boleh muncul sebagai lampiran dokumen, dengan sumber dan tanggal.

Sekretariat mengelompokkan berkas daerah agar 38 provinsi tidak membanjiri meja. Pengelompokan mengikuti bias Sekretariat. Kepadatan berkas daerah harus tetap dalam batas perhatian yang ditetapkan `Design_System_Waktu.md`.

---

## 14. Cakupan Prototipe

| Unsur | Isi |
| :--- | :--- |
| Provinsi | Satu, dengan satu gubernur |
| Kabupaten sorotan | Dua |
| Perkara | Satu ruas jalan dengan kewenangan diperebutkan |
| Bantuan | Satu program dengan empat angka penyaluran |
| Ditunda | Bencana, Aceh, Papua, transportasi umum, 37 provinsi lain |

Aceh dan Papua dibangun setelah mekanisme aktor daerah terbukti bekerja.

---

## 15. Data yang Harus Diverifikasi untuk Baseline

Disusun di `Spec_Baseline_2024.md`, setiap angka dengan sumber dan tanggal:

- Penduduk, kemiskinan, dan IPM per provinsi.
- APBD dan ketergantungan transfer.
- Indikator akses pada Bagian 7.
- Daftar daerah yang dipimpin Pj pada awal permainan.
- Panjang dan kondisi jalan menurut kewenangan.
- Profil risiko bencana per wilayah.
- Komposisi DPRD hasil Pemilu 2024.
