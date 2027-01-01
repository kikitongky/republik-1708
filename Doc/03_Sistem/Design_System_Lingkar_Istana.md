# DESIGN SYSTEM LINGKAR ISTANA & PERPANJANGAN TANGAN PRESIDEN: REPUBLIK 1708

**Jenis Dokumen:** Spesifikasi Sistem Organisasi Internal Istana (*Paspampres, Kemensetneg, Seskab, KSP, Jubir, Protokoler, & Staf Khusus*)  
**Peran Dokumen:** Menjelaskan bagaimana **mesin perpanjangan tangan Presiden** bekerja sehari-hari—melindungi tubuh, menyaring informasi, mengatur waktu, mengeksekusi arahan senyap, dan berbicara atas nama istana—beserta **biaya isolasi (*bubble effect*)**, kebocoran, dan risiko pengkhianatan internal.  
**Status:** Draft 0.1 (Konseptual — *Stack-Agnostic*)  
**Integrasi:** [Design_System_Presiden.md](./Design_System_Presiden.md), [Design_System_Waktu.md](./Design_System_Waktu.md), [Design_System_Birokrasi.md](./Design_System_Birokrasi.md), [Design_System_Hukum_Keamanan.md](./Design_System_Hukum_Keamanan.md), [Design_System_Pidato_Komunikasi.md](./Design_System_Pidato_Komunikasi.md), [Design_System_Kelindan.md](./Design_System_Kelindan.md), [Karakter/01_Eksekutif_Istana/README.md](./Karakter/01_Eksekutif_Istana/README.md).

> **Konvensi Penamaan (`ADR-009`):** Lembaga resmi memakai **nama asli** (**Paspampres**, **Kemensetneg**, **Seskab**, **KSP**, **Biro Protokol**, **Juru Bicara Istana**, **Staf Khusus**); seluruh **tokoh/orang hidup memakai nama fiktif**.

---

## 1. Prinsip Dasar: Perpanjangan Tangan Sekaligus Filter Kekuasaan

Presiden tidak pernah langsung menyentuh negara dengan tangan kosong. Di antara meja Presiden dan 270+ juta warga, berdiri **Lingkar Istana (*The Palace Machine*)**:

1. **Melindungi = Mengisolasi (*The Bubble Effect*):** Semakin ketat pengamanan dan penyaringan memo, semakin aman tubuh dan jadwal Presiden—tetapi semakin jauh pula Presiden dari realitas akar rumput.
2. **Akses adalah Kekuasaan (*Gatekeeping*):** Siapa yang berhak mengatur jadwal audiensi, menahan berkas, atau merangkum rapat memiliki kekuasaan nyata untuk menggeser arah kebijakan tanpa perlu duduk di kursi Presiden.
3. **Residu Privat:** Semua tindakan santai atau absurd Presiden (*tidur siang*, *memberi makan ikan*, *masuk kamar mandi* saat krisis) disaksikan dan tercatat diam-diam di lingkungan istana—menciptakan risiko **kebocoran orang dalam** yang meruntuhkan empati publik.

---

## 2. Arsitektur Perangkat Lingkar Istana (`ADR-009`)

| Unit / Lembaga | Mandat Formal | Mekanik dalam Simulasi | Risiko & Konsekuensi Buruk |
| :--- | :--- | :--- | :--- |
| **Paspampres** | Pengamanan fisik VVIP Presiden, Wapres, keluarga, & tamu negara | Menentukan tingkat sterilisasi saat **blusukan/kunjungan lapangan**, jarak warga ke Presiden, & keamanan konvoi | Terlalu ketat → warga/aktivis dibentengi, foto/video aparat kasar viral (*anti-empati*); terlalu longgar → risiko insiden keamanan/ancaman fisik nyata; gesekan dengan Polri/TNI wilayah |
| **Kemensetneg *(Mensesneg)*** | Administrasi kenegaraan, draf **Keppres/Perpres/UU**, pengelolaan aset istana | Mengontrol kecepatan & redaksi akhir dokumen hukum yang diteken Presiden serta logistik kunjungan | Menyelipkan pasal/celah menguntungkan kroni, menunda pengiriman surat penting ke DPR/kementerian, atau membocorkan draf sebelum diumumkan |
| **Sekretariat Kabinet *(Seskab)*** | Dukungan manajemen kabinet, kurasi memo, notulensi rapat terbatas | **Filter harian utama:** menyusun ringkasan cepat (1 Slot), mengirim pengingat berkas (`U-7`), & menjalankan disposisi rutin saat Presiden di *Arus Kalender* (`U-6`) | Memperhalus kabar buruk (*ewuh pakewuh* / ABS), menahan laporan audit sensitif demi melindungi menteri tertentu |
| **KSP *(Kantor Staf Presiden)*** | Pemantauan program prioritas, komunikasi politik, jembatan ormas/relawan | Memantau realisasi janji kampanye versi internal, menyeleksi tamu aktivis/pakar, & merancang kampanye capaian | Memoles dasbor capaian agar terlihat hijau padahal lapangan merah; menutup akses pengkritik jujur dari meja Presiden |
| **Juru Bicara Istana *(Jubir)*** | Penyampai sikap resmi Presiden ke pers & medsos | Menjadi tameng harian, melakukan klarifikasi pasca-pidato, & menguji reaksi publik sebelum Presiden turun langsung | Ucapan blunder/arogan langsung menambah *Credibility Debt*; sering jadi "korban" bila dipaksa membela kontradiksi istana tanpa informasi utuh |
| **Biro Protokol & Biro Pers Istana** | Tata acara, *seating*, pencitraan visual, & akreditasi wartawan istana | Mengatur siapa yang boleh bertanya di konferensi pers, sudut kamera, & urutan sambutan tamu negara | *Gatekeeping* wartawan kritis → mendorong pers independen makin agresif menyelidiki bocoran di luar istana |
| **Staf Khusus / Penasihat / Utusan Khusus** | Analisis cepat & lobi informal lintas kubu (oligarki, tokoh agama, asing) | Membuka jalur komunikasi cepat tanpa prosedur birokrasi kaku (1–2 Slot) | Konflik kepentingan bisnis pribadi, transaksi tanpa notulensi resmi, & kecemburuan/perlawanan kementerian teknis |
| **Tim Dokter Kepresidenan** | Kesehatan fisik Presiden & kerahasiaan rekam medis | Memantau dampak akumulasi lembur jam malam (`overtime_streak`, `U-8`) secara **diegetik** (peringatan istirahat, bukan bar HP) | Bocornya isu kesehatan Presiden → spekulasi politik, gejolak pasar/kurs, & manuver diam-diam **Wapres/koalisi** |

---

## 3. Mekanik Presiden: Menggunakan & Mengendalikan Lingkar Istana

| Arahan / Konfigurasi | Biaya Waktu | Efek Positif | Risiko & Efek Samping |
| :--- | :--- | :--- | :--- |
| **Sterilisasi Pengamanan Tinggi** *(Paspampres)* | 0–1 Slot *(Pengaturan kunjungan)* | Risiko ancaman fisik turun drastis; jadwal lapangan tepat waktu | Jarak psikologis melebar; video Paspampres mendorong warga/jurnalis viral di **TikTok/X/IG** |
| **Blusukan / Kunjungan Tanpa Protokol Kaku** | 4–6 Slot *(Lapangan)* | Memotong filter birokrasi & ABS; memberi sinyal empati kuat & data mentah lapangan | Risiko keamanan naik; bila tampak terlalu "direkayasa kamera", jadi sasaran satire publik |
| **Mendelegasikan Disposisi ke Seskab / Mensesneg** *(Arus Kalender, `U-6`)* | 0 Slot | Menghemat waktu di hari rutin; birokrasi tetap berjalan | Eksekusi mengikuti kepentingan Seskab/Mensesneg & tercatat di Arsip — rawan *silent drift* |
| **Tugaskan KSP / Utusan Khusus Lobi Tertutup** | 2 Slot (*Eksekutif*) | Memecah kebuntuan dengan DPR/oligarki/ormas di luar kamera | Tanpa akuntabilitas formal; memicu kecurigaan menteri teknis & risiko skandal transaksi |
| **Seleksi & Rotasi Orang Dalam (*Ring 1*)** | 2–4 Slot | Menurunkan risiko sabotase atau kebocoran dari staf tak loyal | Staf yang dicopot membawa **rahasia istana** & bisa berbalik menjadi *whistleblower*/narasumber pers |
| **Batasi Akses Pers Istana** *(Biro Pers)* | 1 Slot | Mengurangi pertanyaan tajam saat konferensi pers resmi | Pers menggeser liputan ke sumber luar/investigasi; memperkuat tuduhan anti-kritik |

---

## 4. Integrasi dengan *Kelindan*

* **Rantai I (Ekonomi → Dapur):** Jika staf khusus/Mensesneg memiliki afiliasi bisnis atau terhubung dengan kartel impor, draf **Perpres/Keppres** dan jadwal audiensi bisa diam-diam menguntungkan *gatekeeper* migas atau kuota pangan.
* **Rantai II (Tambang & Daerah):** Saat kunjungan lapangan ke zona tambang/bencana, **Paspampres & Protokol** bisa membatasi kontak Presiden dengan warga korban sehingga Presiden hanya mendengar laporan manis dari *penguasa kecil*.
* **Rantai III (Kabut Epistemik — Poros Utama):** **Seskab, KSP, & Mensesneg** adalah titik paling menentukan dalam pipa epistemik 5 tahap (`C-6`). Semakin Presiden bergantung pada ringkasan mereka, semakin tebal kabut yang memisahkan Istana dari *Ground Truth*.
* **Rantai IV (Pidato & Perang Persepsi):** **Jubir & Biro Pers** mengelola efek lanjutan pidato Presiden ([Design_System_Pidato_Komunikasi.md](./Design_System_Pidato_Komunikasi.md)); kebocoran log aktivitas privat/santun di istana memicu satire dan *Credibility Debt* akut.
* **Rantai V (Stabilitas Kekuasaan & Suksesi):** Kebocoran kondisi fisik Presiden atau konflik terbuka antara **Ring 1 vs. Wapres/TNI/Polri** mengaktifkan manuver koalisi, parlemen, dan pasar keuangan.

### Dua Lingkaran Umpan Balik Lingkar Istana
1. ***Palace Bubble Spiral*:** Krisis & kritik meningkat → Presiden memperketat Paspampres, membatasi pers, & hanya membaca ringkasan Seskab/KSP → informasi makin terpoles (*ABS*) → keputusan makin meleset dari kenyataan lapangan → krisis makin besar.
2. ***Insider Leak Backlash*:** Presiden sering memaksa Jubir/staf membela kebohongan atau menyingkirkan orang dalam tanpa amanah → loyalitas *Ring 1* retak → catatan internal, draf Perpres, atau log aktivitas santai bocor ke jurnalis investigasi / **ICW** → skandal meledak dari dalam istana sendiri.

---

## 5. Variabel *Ground Truth* Konseptual (`hidden`, Untuk Dirinci di `05_Spesifikasi/`)

* `palace_bubble_thickness` (seberapa tebal isolasi informasi & fisik Presiden dari realitas rakyat)
* `paspampres_posture` (ketat/steril vs. terbuka/adaptif) & `physical_threat_risk`
* `ring1_loyalty` & `ring1_leak_risk` (terpisah untuk Seskab, Mensesneg, KSP, Jubir, Stafsus)
* `spokesperson_credibility` (kepercayaan pers & publik terhadap klarifikasi Jubir)
* `secretariat_agenda_drift` (seberapa sering disposisi otomatis bergeser dari niat Presiden)
* `presidential_health_strain` (akumulasi fisik tersembunyi dari `overtime_streak`, hanya terlihat lewat peringatan diegetik Tim Dokter)
