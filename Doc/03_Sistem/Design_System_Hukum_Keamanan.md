# DESIGN SYSTEM HUKUM & KEAMANAN: REPUBLIK 1708

**Jenis Dokumen:** Spesifikasi Sistem Penegakan Hukum, Aparat Keamanan, Intelijen, & HAM (Berbasis Realitas Indonesia)  
**Peran Dokumen:** Menjelaskan cara kerja kepolisian, militer, intelijen, pengadilan, lembaga HAM, *lawfare*, serta konflik wilayah di **Republik 1708** tanpa menyederhanakannya menjadi "tombol represi".  
**Status:** Draft 0.1 (Konseptual — *Stack-Agnostic*)  
**Integrasi:** `Design_System_Politik.md`, `Design_System_Birokrasi.md`, `Design_System_Ekologi_Agraria.md`, `Design_System_Kebudayaan.md`.

---

## 1. Prinsip Dasar: Monopoli Kekerasan Tidak Steril

Di **Republik 1708**, aparat keamanan dan penegak hukum mewarisi **budaya impunitas dan doktrin operasi senyap** dari tiga dekade otoritarianisme. Setiap penggunaan jalur hukum atau keamanan untuk kepentingan politik memiliki **biaya erosi institusional jangka panjang** (*Silent Systemic Drift*): rantai komando mengabur, aparat belajar melampaui batas hukum, dan kepercayaan publik runtuh.

---

## 2. Arsitektur Aparat & Penegak Hukum

| Institusi | Mandat Formal | Perilaku / Risiko Internal |
| :--- | :--- | :--- |
| **Kepolisian (analog Polri)** | Keamanan dalam negeri, penyidikan pidana, pengamanan demo & proyek | Rawan *lawfare*, kekerasan saat membubarkan aksi, pungli, dan persaingan pengaruh dengan TNI |
| **Militer (analog TNI)** | Pertahanan negara, kedaulatan perbatasan/ZEE, bantuan bencana | Risiko kembalinya dwifungsi/urusan sipil, eskalasi kekerasan di wilayah konflik, dan tekanan anggaran alutsista |
| **Badan Intelijen (analog BIN)** | Informasi strategis, kontra-intelijen, deteksi ancaman | ***Threat inflation*** (membesar-besarkan ancaman demi anggaran/wewenang), penyadapan ilegal, dan operasi senyap |
| **Kejaksaan & Pengadilan (MA/MK)** | Penuntutan, peradilan pidana/perdata, & sengketa konstitusi | Rawan tekanan politik, jual-beli perkara, dan kriminalisasi selektif |
| **Lembaga Pengawas (KPK & Komnas HAM)** | Antikorupsi & penyelidikan pelanggaran HAM | Otonomi aktualnya menentukan apakah negara mampu mengoreksi dirinya sendiri |

---

## 3. Spektrum Koersif: Dari Penegakan Sah hingga Operasi Gelap

1. **Penegakan Hukum & Mediasi Sah:** Penyidikan berbasis bukti, perlindungan saksi, dialog konflik wilayah. Lambat dan mahal secara politik, namun memperkuat legitimasi jangka panjang.
2. **Kriminalisasi Hukum (*Lawfare*):** Menggunakan pasal karet (pencemaran nama baik, **UU ITE**, penghasutan) untuk menjerat aktivis lingkungan, jurnalis, atau pengembang gim kritis—meski secara formal ada regulasi yang tampak melindungi pejuang lingkungan.
3. **Isyarat Abu-Abu (*Plausible Deniability*):** Presiden tidak mengeluarkan perintah ilegal tertulis, melainkan kalimat kabur (*"pastikan besok kondusif"*). Bawahan menafsirkannya sendiri; bila bocor menjadi kekerasan, Presiden tidak otomatis bebas dari tanggung jawab politik maupun kehilangan kepercayaan rantai komando.
4. **Operasi Senyap & Pelanggaran Berat:** Intimidasi, penyadapan liar, pembunuhan aktivis kritis, hingga penghilangan paksa. Menciptakan *chilling effect* sementara, tetapi menanam bom waktu skandal domestik dan **sorotan HAM internasional**.

---

## 4. Konflik Wilayah & Separatisme (Analog Papua & Aceh)

* **Akar Struktural:** Akumulasi ketimpangan pembangunan, eksploitasi SDA, luka operasi militer masa lalu, dan rasisme struktural.
* **Dilema Pendekatan:**
  * *Operasi Keamanan/Militer:* Menekan insiden bersenjata jangka pendek, namun berisiko memicu kontak senjata baru, pengungsian warga sipil, dan kritik tajam PBB/Komnas HAM.
  * *Dialog Politik & Pemerataan:* Membutuhkan waktu panjang, kesabaran birokrasi, dan rentan ditentang faksi keamanan garis keras di dalam negeri maupun kelompok bersenjata lokal.

---

## 5. Utang Sejarah HAM Masa Lalu

Kasus pelanggaran HAM berat masa lalu (pembantaian massal, penghilangan paksa, tragedi reformasi) tetap terbuka di memori kolektif korban, aktivis, dan dunia internasional. Menunda atau mengabaikannya terus menjadi amunisi kritik di **Dasbor Kabinet Bayangan** dan forum internasional; membukanya memicu perlawanan keras dari elite militer/politik warisan rezim lama.

---

## 6. Variabel *Ground Truth* Konseptual (Untuk Dirinci di `05_Spesifikasi/`)

* `rule_of_law_integrity` & `impunity_level`
* `police_loyalty` & `military_loyalty` (kritis untuk risiko kudeta/pembangkangan)
* `chain_of_command_clarity` (turun bila *plausible deniability* sering dipakai)
* `lawfare_intensity` & `covert_op_exposure_risk`
* `regional_insurgency_tension` per wilayah rawan konflik
* `unresolved_ham_pressure` (domestik & internasional)
