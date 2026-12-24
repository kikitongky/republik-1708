# DESIGN SYSTEM MEDIA & INFORMASI: REPUBLIK 1708

**Jenis Dokumen:** Spesifikasi Ekosistem Media, Pers, Media Sosial, Survei, & Perang Narasi (Berbasis Realitas Indonesia)  
**Peran Dokumen:** Menjelaskan bagaimana informasi diproduksi, disaring, dipelintir, dibocorkan, dan dikonsumsi publik di **Republik 1708**—sehingga Presiden hidup dalam kabut epistemik yang masuk akal.  
**Status:** Draft 0.1 (Konseptual — *Stack-Agnostic*)  
**Integrasi:** `Experience_Design.md`, `Design_System_Birokrasi.md`, `Design_System_Politik.md`, `Design_System_Kebudayaan.md`.

---

## 1. Prinsip Dasar: Ruang Informasi adalah Medan Pertarungan

Media bukan cermin netral dari *Ground Truth*. Setiap outlet berita, akun media sosial, dan lembaga survei adalah **aktor dengan kepemilikan, model bisnis, akses, dan bias kepentingan sendiri**.

---

## 2. Anatomi Ekosistem Media Indonesia

| Kategori | Karakteristik & Sumber Daya | Bias & Keterbatasan Khas |
| :--- | :--- | :--- |
| **Media Arus Utama Konglomerat** | Jangkauan luas, dimiliki taipan/politisi koalisi maupun oposisi | Melindungi kepentingan bisnis/politik pemilik; sensitif terhadap pencabutan **belanja iklan negara** |
| **Pers Independen & Investigasi** | Liputan mendalam soal korupsi, tambang, HAM, & kebijakan publik | Sumber daya terbatas, rawan teror/*doxing*, tuntutan pencemaran nama baik (**UU ITE**) |
| **Media Lokal Daerah** | Dekat dengan detail kejadian di desa, pesisir, & tambang | Rawan tekanan **penguasa kecil lokal**; sering terlambat menembus perhatian nasional |
| **Media Sosial & Komunitas Digital** | Cepat, fragmentaris, wadah meme/satire & penggalangan solidaritas | Polarisasi ekstrem, disinformasi, mudah dibanjiri ***buzzer***, cepat pindah isu (*attention cycle*) |
| **Lembaga Survei (Beragam Afiliasi)** | Mengukur opini publik secara berkala (bulanan/kuartalan) | Survei pesanan istana/oligarki cenderung memoles citra; survei independen lebih akurat namun tetap memiliki *margin of error* dan jeda waktu |
| **Pengawas Sipil (*Kabinet Bayangan*)** | Dasbor pelacak janji, kompilasi data terbuka, utas viral berbasis riset | Fokus pada akuntabilitas; kadang kurang menyoroti keterbatasan kompromi fiskal pemerintah |

---

## 3. Instrumen Pengelolaan Narasi & Efek Sampingnya

1. **Komunikasi Resmi & Juru Bicara Istana:** Klarifikasi cepat dan resmi, tetapi tidak dipercaya bila kontradiktif dengan *Credibility Debt* yang menumpuk.
2. **Operasi *Buzzer* & Pengalihan Isu:** Membanjiri linimasa dengan topik tandingan atau narasi populis untuk meredam kritik. Efektif terhadap sebagian *masyarakat awam* jangka pendek, tetapi memicu sinisme *kelas menengah* dan *terpelajar*.
3. ***Gatekeeping* Akses & Tekanan Iklan Negara:** Membatasi liputan jurnalis kritis atau memangkas kontrak iklan pemerintah pada media yang vokal.
4. **Sensor, Pemblokiran, & Pembredelan:** Menutup akses aplikasi/gim (mis. skenario meta *Solo Dev*), memblokir situs berita, atau meneror redaksi. Rawan memicu ***Streisand Effect***—isu yang diblokir justru meledak menjadi sorotan nasional dan internasional.
5. **Efek Bumerang Epistemik:** Semakin keras pers dan ruang publik dibungkam, **semakin miskin pula sumber informasi jujur yang bisa dibaca Presiden sendiri**.

---

## 4. Perang Bocoran Dokumen (*Leaking Wars*)

Kebocoran informasi tidak hanya berasal dari *whistleblower* idealis:
* Menteri/elite yang merasa terancam membocorkan data korupsi rekannya ke pers atau KPK.
* Log **aktivitas privat Presiden yang absurd/tidak empatik** di tengah bencana dapat bocor melalui orang dalam istana ke media sosial.
* Transkrip rapat atau memo sensitif yang dikirim lewat pesan tertulis (*screenshot*) lebih berisiko bocor dibanding percakapan tatap muka tanpa notulis.

---

## 5. Keterkaitan dengan Artefak & *Zero-HUD*

* Semua konten media hadir sebagai **artefak diegetik** (kliping koran, potongan linimasa medsos, laporan survei dengan nama lembaga & tanggalnya).
* **Tidak ada label "HOAKS" atau "BENAR"** di antarmuka (`Experience_Design.md` §3.3). Pemain menilai sendiri kredibilitas melalui perbandingan sumber dan rekam jejaknya.

---

## 6. Variabel *Ground Truth* Konseptual (Untuk Dirinci di `05_Spesifikasi/`)

* `press_freedom_index` & `media_capture_level`
* `public_trust_in_mainstream_media` vs `public_trust_in_gov_comms`
* `buzzer_saturation` (intensitas propaganda digital)
* `digital_literacy_by_segment`
* `information_leak_pressure` (peluang bocoran internal)
* `viral_issue_queue` (daftar isu/tagar yang sedang mendominasi ruang publik)
