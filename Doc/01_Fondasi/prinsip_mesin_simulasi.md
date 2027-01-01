# PRINSIP MESIN SIMULASI: REPUBLIK 1708

| Atribut | Nilai |
| :--- | :--- |
| Status | Draft 0.1 (Living Document) |
| Jenis | Aturan mengikat untuk perancangan simulasi, stack-agnostic |
| Referensi belajar | Football Manager (pola sistem, bukan isi, aset, atau rumus) |
| Integrasi | `Design_Kelindan.md`, `Experience_Design.md`, `Design_System_*.md`, `Decision_Log.md` |

**harus** berarti wajib. **sebaiknya** berarti boleh disimpangi dengan alasan tercatat.

---

## 1. Hukum Dasar

| Kode | Hukum |
| :--- | :--- |
| H-1 | Setiap atribut harus punya akibat, tanpa terkecuali. |
| H-2 | Setiap akibat harus punya sebab yang dapat ditelusuri di dalam mesin. |
| H-3 | Tidak ada aktor yang mahatahu, termasuk aktor yang dikendalikan mesin. |
| H-4 | Yang diketahui pemain dibatasi oleh apa yang sudah ia pantau atau terima. |
| H-5 | Dunia berjalan dengan atau tanpa pemain. |
| H-6 | Tidak ada satu atribut atau satu strategi yang selalu menang. |
| H-7 | Realisme diuji, bukan diklaim. |

---

## 2. Kontrak Atribut

Atribut adalah nilai yang memengaruhi perilaku atau keadaan. Nama, foto, dan label identitas yang tidak memengaruhi apa pun dicatat sebagai **data identitas**, bukan atribut.

### 2.1. Kartu Atribut

Atribut tidak boleh masuk mesin sebelum semua kolom terisi.

| Kolom | Isi |
| :--- | :--- |
| `id` | Nama unik |
| `pemilik` | Aktor, rumah tangga, lembaga, wilayah, atau dunia |
| `rentang` | Batas dan arti ujung-ujungnya |
| `nilai_awal` | Angka atau distribusi, dengan sumber atau alasan |
| `pendorong` | Apa yang mengubahnya |
| `pemakai` | Keputusan atau proses yang membacanya (minimal satu) |
| `kecepatan` | Jam, hari, bulan, tahun, generasi |
| `jejak` | Bagaimana akibatnya dapat dirasakan pemain |
| `uji` | Skenario yang membuktikan pengaruhnya |

### 2.2. Uji Gangguan

Untuk setiap atribut:

1. Jalankan banyak simulasi dengan atribut bernilai rendah.
2. Ulangi dengan nilai tinggi, keadaan lain dan *seed* sama.
3. Bandingkan sebaran keputusan dan hasil.

Bila sebarannya tidak berbeda berarti, atribut tersebut **dihapus, digabung, atau diperbaiki**. Atribut yang hanya aktif dalam kondisi tertentu diuji dalam kondisi tersebut.

### 2.3. Contoh

| Kolom | Isi |
| :--- | :--- |
| `id` | `ketahanan_tekanan` |
| `pemilik` | Pejabat |
| `pendorong` | Pengalaman krisis, perkara hukum, dukungan Presiden |
| `pemakai` | Kualitas keputusan dan kejujuran laporan saat krisis |
| `jejak` | Laporan terlambat, keputusan berubah-ubah, menghindari rapat |
| `uji` | Bandingkan respons dua menteri pada banjir yang sama |

---

## 3. Anatomi Aktor

| Lapisan | Contoh | Terlihat |
| :--- | :--- | :--- |
| Rekam jejak | Jabatan, pendidikan, perkara | Publik, bisa tidak lengkap |
| Kecakapan | Administrasi, negosiasi, komunikasi, penguasaan teknis | Disimpulkan dari kinerja |
| Watak tersembunyi | Konsistensi, ketahanan tekanan, keberanian, oportunisme, loyalitas | Hanya lewat pola perilaku |
| Kepentingan | Ambisi, penyokong, aset, keluarga, ideologi | Lewat penyelidikan |
| Keadaan sesaat | Lelah, takut, tersinggung, sedang terjepit | Samar dan cepat basi |
| Relasi | Utang budi, dendam, persekutuan | Sebagian |
| Ingatan | Janji, penghinaan, bantuan, pengkhianatan | Lewat ucapan dan tindakan |

Aturan:

- **Kecakapan sekarang dan potensi dipisahkan.** Potensi tidak pernah ditampilkan dan dapat tidak tercapai.
- **Kecocokan jabatan dihitung terpisah.** Teknokrat cemerlang dapat gagal di kementerian yang sarat politik.
- **Atribut berubah** karena usia, pengalaman, keberhasilan, trauma, dan lingkungan kerja.
- **Keberhasilan dapat mengubah watak.** Popularitas menumbuhkan ambisi.

---

## 4. Pengambilan Keputusan Aktor

Siklus: **mengamati, menafsirkan, menimbang, memilih, bertindak, mengingat.**

- Aktor hanya memakai informasi yang sampai kepadanya.
- Penilaian dipengaruhi kepentingan, watak, relasi, dan ingatan.
- Aktor memilih berdasarkan peluang, bukan selalu pilihan terbaik.
- Aktor dapat salah, menunda, berbohong, atau mengubah pikiran.
- Lawan politik belajar dari pola Presiden. Taktik yang diulang makin mudah diantisipasi.

Frekuensi keputusan mengikuti peran. Pedagang dan warganet bereaksi harian, birokrasi mengikuti siklus dokumen, partai mengikuti momentum politik.

---

## 5. Pengetahuan Lewat Pemantauan

### 5.1. Tingkat Pengetahuan

Tingkat berlaku **per topik pada setiap objek**, bukan satu nilai per orang. Presiden bisa sangat mengenal kecakapan seorang menteri dan buta soal keuangannya.

| Tingkat | Nama | Bahasa yang muncul | Dasar |
| :--- | :--- | :--- | :--- |
| K0 | Tidak tahu | Tidak ada | Belum pernah masuk radar |
| K1 | Kabar | "Konon", "disebut-sebut" | Satu sumber |
| K2 | Dugaan | "Diduga", "cenderung" | Beberapa sumber atau satu pola |
| K3 | Pola | "Berulang kali", "konsisten" | Pemantauan dalam waktu |
| K4 | Terbukti | Dokumen, rekaman, pengakuan | Bukti yang dapat diuji |

Bahasa tidak boleh menjadi skor terselubung. Redaksi mengikuti gaya sumber, dan sumber dapat terlalu yakin.

### 5.2. Aturan

- **Naik** lewat penyelidikan, kerja bersama, krisis, dan waktu.
- **Turun** bila tidak diperbarui. Informasi lama ditandai tanggalnya, bukan dihapus.
- **Bisa salah.** K3 dapat dibangun di atas sandiwara atau sumber yang dikendalikan.
- **Berbiaya.** Memantau memakai anggaran, orang, dan perhatian.
- **Berisiko.** Target dapat mengetahui bahwa ia dipantau.
- **Terbatas.** Kapasitas pemantauan tidak cukup untuk semua orang.
- **Terikat hukum.** Pemantauan di luar kewenangan mempunyai konsekuensi bila terbongkar.

### 5.3. Sumber

Setiap sumber mempunyai akses, kompetensi, kepentingan, dan kecepatan masing-masing. Rekam jejak sumber di mata Presiden terbentuk dari pengalaman bermain, tanpa angka kredibilitas.

---

## 6. Rincian Bertingkat

| Tingkat | Perlakuan |
| :--- | :--- |
| Penuh | Aktor bernama, keputusan individual |
| Ringkas | Perilaku kelompok dengan tipe dan distribusi |
| Latar | Angka agregat |

- Promosi dan penurunan tingkat tidak boleh mengubah total penduduk, uang, atau kursi.
- Rincian yang dibuat saat promosi harus konsisten dengan riwayat agregatnya.
- Yang pernah diketahui pemain tidak boleh berubah diam-diam.
- Hasil wilayah ringkas dan wilayah penuh harus setara secara statistik pada keadaan yang sama.

---

## 7. Irama Waktu dan Meja Masuk

- Waktu berjalan sampai ada hal yang layak menghentikannya.
- Setiap berkas punya alasan datang: pengirim, kepentingan, dan waktu.
- Berkas diurutkan menurut perilaku Sekretariat, bukan tingkat kebenaran atau bahaya sebenarnya.
- Hal rutin dapat didelegasikan. Delegasi mengikuti bias penerimanya.
- Hari tanpa krisis tetap harus menghasilkan sesuatu yang layak dibaca.
- Pertanda muncul sebelum ledakan (lihat `Experience_Design.md`, keadilan epistemik).

---

## 8. Basis Data sebagai Jantung

- Data dan mesin terpisah sepenuhnya.
- Setiap data awal mempunyai `sumber`, `periode_data`, `tersedia_sejak`, dan `keyakinan`.
- Data yang tersedia setelah tanggal mulai hanya untuk kalibrasi.
- Perkiraan perancang ditandai sebagai perkiraan.
- Tokoh hidup bernama fiktif. Atribut watak boleh dan seharusnya menyalin orang nyata yang dapat dikenali. Hanya sebagai referensi gejala sosial yang memang timbul dalam realita sungguhan. 
- Kontribusi per wilayah diperiksa konsistensinya sebelum diterima.
- Simulasi terbaik adalah simulasi yang paling mendekati dunia nyata.

---

## 9. Tidak Ada Papan Skor Tunggal

- Keberhasilan dinilai berbeda oleh rakyat, koalisi, pasar, dunia, dan sejarah.
- Aturan dapat diubah pemain dan aktor lain lewat jalur hukum atau di luarnya. Perubahan aturan adalah bagian dari keadaan dunia.
- Hasil baik dapat lahir dari cara buruk, dan sebaliknya.
- Sebagian akibat baru muncul setelah masa jabatan berakhir.

---

## 10. Pengujian Realisme

| Uji | Cara | Gagal bila |
| :--- | :--- | :--- |
| Dunia tanpa pemain | Banyak simulasi tanpa keputusan | Negara selalu runtuh atau selalu sejahtera |
| Kewajaran | Periksa sebaran inflasi, pergantian menteri, konflik | Nilai ekstrem sering muncul tanpa sebab |
| Uji ulang sejarah | Mulai dari data masa lalu, bandingkan dengan yang terjadi | Kejadian nyata berada di luar rentang hasil |
| Strategi curang | Agent mencari cara menang termudah | Satu taktik selalu berhasil |
| Penelusuran sebab | Pilih krisis secara acak | Rantai sebabnya tidak dapat disusun |
| Penilai manusia | Orang yang paham bidangnya membaca hasil | Perilaku dianggap mustahil |

Uji ulang sejarah membandingkan pola dan rentang, bukan menuntut kejadian yang persis sama. Data yang dipakai untuk menyetel dan menguji harus berbeda periodenya.

---

## 11. Larangan

- Atribut hiasan.
- Acak tanpa sebab untuk memaksa drama.
- Mesin yang diam-diam membantu atau menghukum pemain.
- Aktor yang mengetahui keputusan yang belum diumumkan tanpa jalur bocor.
- Angka tersembunyi yang dibocorkan lewat warna, ikon, atau urutan.
- Menyalin rumus, data, atau aset permainan lain.

---

## 12. Protokol Penyempurnaan

1. Usulan perubahan menyebut hukum atau bagian yang terdampak.
2. Perubahan pada Bagian 1 harus disetujui pemilik proyek dan dicatat di `Decision_Log.md`.
3. Atribut baru datang bersama kartu atribut dan uji gangguan.
4. Agent tidak boleh menambah domain, atribut, atau angka tanpa menandainya sebagai usulan.
5. Bila dokumen bertentangan, agent berhenti dan melaporkan pertentangannya.

---

## 13. Pertanyaan Terbuka

1. Berapa banyak atribut yang sanggup dirawat dan diuji?
2. Seberapa cepat pengetahuan menjadi basi untuk tiap topik?
3. Periode sejarah mana yang dipakai untuk uji ulang?
4. Siapa penilai manusia untuk tiap bidang?
