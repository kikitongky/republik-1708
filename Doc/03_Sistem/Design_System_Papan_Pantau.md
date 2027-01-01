# DESIGN SYSTEM PAPAN PANTAU: REPUBLIK 1708

| Atribut | Nilai |
| :--- | :--- |
| Status | Draft 0.1 (Konseptual, Stack-Agnostic) |
| Induk | `prinsip_mesin_simulasi.md` Bagian 5, `Experience_Design.md` |
| Integrasi | `Design_System_Resolusi.md`, `Design_System_Daerah.md`, `Design_System_Hukum_Keamanan.md`, `Design_System_Media_Informasi.md`, `Design_System_Karakter.md`, `Design_System_Lingkar_Istana.md` |

Angka bertanda `[U]` adalah usulan awal yang harus dikalibrasi.

---

## 1. Definisi

Papan Pantau adalah berkas kerja Presiden tentang suatu daerah, sektor, atau perkara. Isinya hanya hal yang telah sampai kepada Presiden.

Papan bukan peta mahatahu. Dua Presiden dengan cara memantau berbeda akan melihat dua papan berbeda tentang daerah yang sama.

### 1.1. Batas Zero-HUD

- Tidak ada skor, persentase, bintang, atau bilah kemajuan.
- Tingkat pengetahuan tampil sebagai bahasa dan bukti, bukan kode K.
- Setiap isi kartu dapat dibuka sampai ke artefak sumbernya.
- Bagian yang belum diketahui dibiarkan kosong. Jumlah yang belum diketahui tidak ditampilkan.

---

## 2. Isi Papan

### 2.1. Jenis Kartu

| Kartu | Contoh |
| :--- | :--- |
| Perusahaan | Perkebunan, tambang, kontraktor, distributor |
| Penguasa lokal | Kepala daerah, pimpinan DPRD, kepala dinas, aparat wilayah |
| Pengusaha | Pemilik, operator lapangan, perantara |
| Tokoh masyarakat | Pemuka agama, tetua adat, guru, kepala desa |
| Aktivis dan pers lokal | Organisasi, mahasiswa, wartawan |
| Warga biasa | Petani, buruh, pedagang, pengemudi, ibu rumah tangga |
| Organisasi | Ormas, koperasi, serikat, partai tingkat lokal |

### 2.2. Warga Biasa

Orang yang bukan siapa-siapa tidak mempunyai berkas sampai ada yang membawanya ke permukaan: surat, video viral, korban, saksi, atau kunjungan. Ia dapat menjadi tokoh, kembali ke kehidupan biasa, pindah, atau hilang.

### 2.3. Isi Kartu per Topik

Setiap topik mempunyai tingkat pengetahuan sendiri.

| Topik | Contoh isi | Cepat basi |
| :--- | :--- | :--- |
| Identitas | Nama, jabatan, asal | Lambat |
| Kekayaan dan usaha | Aset, konsesi, utang | Sedang |
| Relasi | Keluarga, penyokong, pesaing | Sedang |
| Watak | Cara bertindak saat tertekan | Lambat |
| Kepentingan | Yang dikejar dan ditakuti | Sedang |
| Perkara | Kasus, aduan, audit | Sedang |
| Kegiatan terkini | Pertemuan, pergerakan dana, mobilisasi | Cepat |
| Sikap terhadap Presiden | Dukungan, kekecewaan, ancaman | Cepat |

---

## 3. Keadaan Kartu

| Keadaan | Arti | Tampilan |
| :--- | :--- | :--- |
| Belum ada | Di luar radar | Tidak muncul |
| Bayangan | Disebut, belum dikenal | Sebutan samar seperti "orang Haji dari pelabuhan" |
| Terbuka sebagian | Sejumlah topik terisi | Catatan dengan sumber |
| Dipantau | Ada penugasan aktif | Pembaruan berkala |
| Mandek | Penugasan berhenti atau buntu | Catatan terakhir tetap, bertanggal |
| Usang | Lewat masa segar | Tampilan kertas lama, tanggal menonjol |
| Dipersoalkan | Sumber bertentangan | Dua klaim berdampingan |

Informasi tidak hilang karena usang. Dunia berubah diam-diam di baliknya.

---

## 4. Sumber Informasi

| Sumber | Kuat pada | Bias dan kelemahan | Kecepatan | Batas tingkat bila sendirian |
| :--- | :--- | :--- | :--- | :--- |
| Intelijen | Relasi tersembunyi, kegiatan | Membesarkan ancaman, menyaring, rivalitas lembaga | Sedang | K3 |
| Pers | Peristiwa, dokumen bocor | Kepemilikan, tekanan, akses | Sedang | K3, K4 bila memuat dokumen teruji |
| Media sosial | Suasana, kejadian awal | Rekayasa akun, potongan konteks | Sangat cepat | K2 |
| Birokrasi | Data resmi, izin, anggaran | Laporan asal aman | Lambat | K3 |
| PPATK, BPK, KPK, pengadilan | Uang dan perkara | Terikat kewenangan dan prosedur | Lambat | K4 |
| Surat dan audiensi warga | Pengalaman langsung | Sepihak, tidak lengkap | Tidak teratur | K2 |
| Masyarakat sipil | Korban, lapangan | Fokus advokasi | Sedang | K3 |
| Lingkar Istana dan partai | Bisik politik | Kepentingan pribadi | Cepat | K2 |
| Presiden sendiri | Kunjungan, percakapan | Panggung yang disiapkan tuan rumah | Saat hadir | K2 |

### 4.1. Aturan Penguatan

- Tingkat naik bila sumber **independen** saling menguatkan.
- Setiap klaim menyimpan asal-usulnya. Sepuluh akun atau tiga media yang mengutip satu memo dihitung satu sumber.
- K4 membutuhkan bukti yang dapat diuji, bukan banyaknya pengulangan.
- Kesimpulan tingkat tinggi dapat runtuh bila bukti dasarnya terbukti palsu.

---

## 5. Penugasan Pemantauan

### 5.1. Isi Penugasan

Objek, topik, pertanyaan, cara, lamanya, dan pelaksana.

| Cara | Hasil | Risiko |
| :--- | :--- | :--- |
| Telusur terbuka | Dokumen publik, liputan | Rendah, dangkal |
| Verifikasi lapangan | Kesaksian, kondisi nyata | Diketahui penguasa lokal |
| Jaringan informan | Relasi dan kegiatan | Informan berbohong atau terbongkar |
| Pemantauan tertutup | Hal yang disembunyikan | Hukum, kebocoran, skandal |

### 5.2. Agen

| Atribut agen | Akibat |
| :--- | :--- |
| `akses_lokal` | Topik apa yang dapat ditembus |
| `ketelitian` | Peluang klaim keliru |
| `kehati_hatian` | Peluang terbongkar |
| `loyalitas` | Siapa lagi yang menerima laporannya |
| `keterikatan_lokal` | Apa yang sengaja dilunakkan |
| `kejenuhan` | Mutu laporan pada tugas panjang |

Atribut agen hanya diketahui lewat rekam jejak.

### 5.3. Kapasitas dan Irama

- Agen tertutup aktif maksimal 12 `[U]`.
- Penugasan tetap memperbarui kartu tanpa memakan slot harian.
- Memberi tugas, mengganti sasaran, atau membaca mendalam memakan slot.
- Tanpa penugasan, kartu hanya berubah bila pers, media sosial, surat, atau peristiwa membawanya.
- Pantauan sesekali memberi potret satu waktu, bukan pola. K3 membutuhkan pemantauan berulang atau arsip.

### 5.4. Kebuntuan

Agen dapat melapor bahwa tidak ada temuan. Sebabnya bisa karena memang tidak ada, sasaran berhati-hati, akses kurang, atau agen sudah dibeli. Papan tidak memberi tahu yang mana.

---

## 6. Hubungan Antarkartu

- Garis hubungan hanya muncul bila ada sumber yang menyatakannya, dan selalu membawa nama sumber.
- Pemain dapat menarik benang dugaan sendiri. Benang pemain dibedakan dari klaim sumber.
- Sistem tidak menyimpulkan hubungan dan tidak membenarkan dugaan pemain.
- Dugaan pemain dapat dijadikan pertanyaan penugasan.

---

## 7. Pengecohan dan Balasan

Sasaran adalah aktor, bukan berkas pasif.

- Menyembunyikan aset lewat keluarga atau perantara.
- Membangun citra bersih lewat pers dan media sosial.
- Menanam klaim palsu tentang pesaing.
- Mendekati agen.
- Membalas bila tahu dipantau: tekanan partai, kebocoran, gugatan, pemindahan dukungan.

---

## 8. Hukum dan Akibat

| Sasaran atau cara | Akibat yang mungkin |
| :--- | :--- |
| Perkara dengan dasar sah | Dapat diteruskan ke penegak hukum |
| Aktivis, wartawan, oposisi | Skandal pengawasan, sorotan HAM, ketakutan publik |
| Bahan dari cara tidak sah | Tidak dapat dipakai di pengadilan, rawan bocor |
| Bahan pribadi dipakai menekan | Utang koersif kepada aparat |
| Pergantian pemerintahan | Arsip pantauan dapat dibuka |

Temuan intelijen tidak otomatis menjadi bukti hukum. Permainan tidak menyajikan rincian teknik penyadapan atau penyusupan.

---

## 9. Contoh Alur

Seluruh nama fiktif.

| Hari | Kejadian | Perubahan papan |
| :--- | :--- | :--- |
| 1 | Surat warga menyebut "perusahaan sawit Pak Darman" mengambil lahan | Dua kartu bayangan |
| 4 | Video bentrokan beredar | Kegiatan terkini terisi, "disebut-sebut" |
| 9 | Dinas melaporkan izin lengkap | Kartu dipersoalkan |
| 12 | Presiden menugaskan verifikasi lapangan | Kartu dipantau |
| 30 | Agen menemukan patok di luar konsesi | Dugaan menguat |
| 45 | Koran menulis komisaris perusahaan adalah ipar bupati | Garis relasi, bersumber koran |
| 60 | Agen ditarik | Kartu mandek |
| 200 | Presiden membuka papan lagi | Semua catatan usang, bupati sudah berganti kubu tanpa tercatat |

---

## 10. Catatan Data

| Entitas | Isi minimal |
| :--- | :--- |
| Fakta | Keadaan sebenarnya, tidak pernah dibaca antarmuka |
| Klaim | Objek, topik, pernyataan, sumber, asal-usul, tanggal diterima, tanggal menurut sumber |
| Kartu | Kumpulan klaim yang sudah diterima Presiden |
| Penugasan | Objek, topik, cara, agen, masa berlaku |

Antarmuka hanya membaca Klaim, Kartu, dan Penugasan.

Promosi aktor ke tingkat individu mengikuti `Design_System_Resolusi.md`. Munculnya kartu tidak boleh mengubah nasib orangnya.

---

## 11. Uji Penerimaan

| Uji | Lulus bila |
| :--- | :--- |
| Kebocoran fakta | Tidak ada isi papan tanpa klaim pendukung |
| Gema sumber | Pengulangan satu asal tidak menaikkan tingkat |
| Kemandirian dunia | Sasaran tetap berubah saat kartu mandek |
| Pengamat | Membuka papan tidak mengubah hasil simulasi |
| Bisa salah | Ada skenario yang menghasilkan papan meyakinkan tetapi keliru |
| Atribut agen | Setiap atribut lolos uji gangguan |
| Keterbacaan | Penguji dapat menyebut apa yang ia tahu, dari siapa, dan kapan |

---

## 12. Keputusan Terbuka

1. Bentuk visual: dinding berbenang, laci berkas, atau keduanya.
2. Jumlah kartu aktif per papan sebelum tidak terbaca.
3. Masa segar tiap topik.
4. Siapa yang menyusun papan: Sekretariat, lembaga intelijen, atau pemain sendiri.
