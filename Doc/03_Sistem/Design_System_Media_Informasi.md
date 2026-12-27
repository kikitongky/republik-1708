# DESIGN SYSTEM PERS, MEDIA, & MEDIA SOSIAL: REPUBLIK 1708

**Jenis Dokumen:** Spesifikasi Ekosistem Pers, 5 Platform Media Sosial, Survei, & Perang Narasi (Berbasis Realitas Indonesia)  
**Peran Dokumen:** Menjelaskan dinamika pers (bisa dibeli, ditekan, diteror, hingga dibredel), karakter **5 platform media sosial utama (Instagram, YouTube, X, Threads, TikTok)**, rantai amplifikasi lintas-platform, serta bagaimana semuanya hadir secara diegetik di layar Presiden tanpa bar opini (*Zero-HUD*).  
**Status:** Draft 0.2 (Diperluas & Tersinkron — *Stack-Agnostic*)  
**Integrasi:** `Experience_Design.md`, `Design_System_Presiden.md`, `Design_System_Karakter.md`, `Design_System_Birokrasi.md`, `Design_System_Politik.md`, `Design_System_Kebudayaan.md`.

---

## 1. Prinsip Dasar: Ruang Informasi adalah Medan Pertarungan

Media bukan cermin netral dari *Ground Truth*. Setiap **redaksi pers**, **platform media sosial**, dan **lembaga survei** adalah **aktor dengan kepemilikan, model bisnis, akses, audiens, dan bias kepentingan sendiri**.

---

## 2. Dinamika Pers: Independen, "Dibeli", Ditekan, hingga Dibredel

Pers di **Republik 1708** dibagi ke dalam empat lapis:

| Jenis Pers | Jangkauan & Daya Tahan | Sumber Pemasukan | Kerentanan Khas |
| :--- | :--- | :--- | :--- |
| **Media Arus Utama Konglomerat** (TV/koran/portal besar) | Sangat luas; kuat membentuk opini *masyarakat awam* | Iklan korporasi, **belanja iklan negara**, subsidi pemilik | Melindungi bisnis & posisi politik pemilik (*koalisi vs oposisi*) |
| **Pers Independen & Investigasi** | Sedang; sangat dipercaya *terpelajar* & pengamat asing | Langganan pembaca, hibah, donasi publik | Kekurangan dana, **teror/*doxing***, somasi & **UU ITE** |
| **Media Lokal Daerah** | Terbatas di wilayah; paling kaya detail lapangan | Iklan pemda, pengusaha lokal, proyek publik | Tekanan langsung **penguasa kecil lokal** & keterlambatan naik ke nasional |
| **Media Digital Pop / Agregator** | Cepat viral di generasi muda | *Clicks*, sponsor, *native ads* | Memotong konteks demi trafik; mudah terombang-ambing isu viral |

### Spektrum Intervensi & Kooptasi terhadap Pers
Pemain (maupun oligarki/menteri) dapat memengaruhi pers melalui lima tangga dengan risiko berbeda:

1. **Komunikasi Resmi & *Off-the-Record Briefing*:** Memberi akses informasi terbatas kepada wartawan tertentu untuk mengarahkan *framing* berita secara halus.
2. **"Membeli" Pers (Kooptasi Ekonomi):**
   * **Belanja Iklan Negara & *Sponsorship* Kementerian:** Mengalihkan dana iklan ke media penurut dan mencabutnya dari media kritis.
   * **Akuisisi oleh Konglomerat Kroni:** Oligarki sekutu Presiden membeli saham media vokal sehingga garis redaksinya berubah perlahan dari dalam.
   * **Amplop / Proyek Publikasi Terselubung:** Menurunkan intensitas liputan investigasi lokal tanpa terlihat menyensor.
   * *Efek samping:* Kepercayaan publik terhadap media arus utama merosot dan pembaca pindah ke kanal independen/medsos.
3. ***Gatekeeping* Akses Istana & Tekanan Regulasi:** Mencabut kartu liputan wartawan kritis, memutus akses narasumber kementerian, atau memperumit izin siaran/frekuensi.
4. **Intimidasi, *Doxing*, & *Lawfare*:** Teror ke redaksi, peretasan akun, atau gugatan pencemaran nama baik (**UU ITE**) agar media melakukan *self-censorship*.
5. **Pembredelan & Pemblokiran Total:** Menutup media atau memblokir situs/platform secara paksa.
   * *Efek samping keras:* Menimbulkan ***Streisand Effect***, melipatgandakan perhatian media asing, dan memaksa jurnalis beralih ke jaringan bawah tanah/platform luar negeri.

> **Efek Bumerang Epistemik:** Semakin keras pers dibungkam atau "dibeli", **semakin miskin pula sumber informasi jujur yang dapat dibaca Presiden sendiri**.

---

## 3. Ekosistem 5 Platform Media Sosial Indonesia

Setiap platform memiliki **demografi, format konten, kecepatan penyebaran, umur isu, dan kerentanan manipulasi** yang berbeda. Pemain tidak membaca satu feed generik, melainkan lima karakter ruang digital yang saling beririsan:

| Platform | Audiens Utama | Format Artefak Diegetik | Kecepatan & Umur Isu | Kerentanan Manipulasi | Peran Politik Khas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **X *(Twitter)*** | Elite politik, jurnalis, aktivis, *terpelajar*, *Kabinet Bayangan* | Utas (*thread*) investigasi, *trending topic*, *quote tweet*, tangkapan layar bocoran | **Sangat cepat** (jam); cepat meledak & cepat bergeser (1–5 hari) | **Sangat tinggi** (*buzzer* terorganisir, akun bot, tagar tandingan) | Medan utama **perang bocoran (*leaking wars*)**, kritik kebijakan instan, dan pemantik media arus utama |
| **TikTok** | *Masyarakat awam*, Gen-Z, pekerja muda, daerah | Klip video pendek (ringkasan narasi + keterangan viral) | **Cepat** (1–2 hari); bertahan 1–2 minggu lewat tren/audio | **Tinggi** (potongan video tanpa konteks, populisme emosional, *tebar pesona*) | Panggung pencitraan politisi/DPR (*tebar pesona*), meme satir, dan reaksi emosional dapur warga |
| **Instagram** | Kelas menengah urban, mahasiswa, komunitas kreatif | *Carousel* infografis edukasi/kritik, poster *Kabinet Bayangan*, komentar warga | **Sedang** (2–5 hari); tersimpan rapi sebagai arsip visual | **Sedang** (akun gosip/opini berbayar, pencitraan visual pejabat) | Jembatan paling efektif mengubah riset rumit (APBN, tambang, HAM) menjadi infografis mudah dibagikan |
| **Threads** | Kelas menengah urban, pekerja formal, *sandwich generation* | Utas curhat pendek, opini santai-kritis, diskusi keseharian | **Sedang** (1–4 hari); percakapan organik lebih hangat | **Rendah–Sedang** (lebih sulit diserbu bot massal dibanding X, tetapi sempit jangkauannya) | Barometer dini **keluhan biaya hidup harian** (harga beras, pembalut, PPN, UKT, PHK) sebelum menjadi demo |
| **YouTube** | Lintas kelas (pekerja, akademisi, publik umum) | Dokumenter investigasi, *podcast* politik panjang, *talkshow* mantan pejabat | **Lambat** (mingguan); **umur panjang** (berbulan-bulan, sulit dilupakan) | **Rendah–Sedang** (sulit dibantah hanya dengan *buzzer* pendek; rawan tuntutan UU ITE) | Pembentuk **ingatan kolektif** jangka panjang & pemukul telak kredibilitas ketika skandal dibedah mendalam |

---

## 4. Irisan & Rantai Amplifikasi Lintas-Platform (Pers ↔ Medsos)

Peristiwa jarang hidup di satu tempat saja. Mesin mensimulasikan **jalur lompatan informasi (*cross-platform amplification*)** dalam dua arah:

### A. Jalur Bawah → Atas (*Bottom-Up Escalation*)
1. Warga lokal / *Warga Tetap* mengunggah kejadian → beredar di **Threads** atau **TikTok** lokal.
2. Komunitas/aktivis memverifikasi & menyusun utas bukti di **X** serta *carousel* infografis di **Instagram**.
3. **Pers Independen** turun lapangan dan merilis laporan mendalam + dokumenter **YouTube**.
4. **Media Arus Utama Konglomerat** (meski dekat istana) terpaksa ikut memberitakan karena tekanan atensi publik sudah tak terbendung → memicu ***Auto-Interrupt*** di meja Presiden.

### B. Jalur Atas → Bawah (*Top-Down Framing*)
1. Pidato Presiden, rilis **BPS (Q1–Q4)**, atau konferensi pers menteri tayang di **Media Arus Utama**.
2. Narasi dipotong menjadi klip pendek **TikTok** dan poster pencapaian di **Instagram** oleh tim komunikasi istana / ***buzzer***.
3. **Kabinet Bayangan**, akademisi, dan oposisi membedah klaim tersebut di **X** dan **YouTube**—membandingkannya dengan realitas pasar & arsip janji lama.

---

## 5. Lembaga Survei & *Leaking Wars*

* **Lembaga Survei (≥3 lembaga):** Hadir sebagai rilis berkala (bulanan/kuartalan). Survei pesanan istana/oligarki cenderung memoles citra; survei independen lebih mendekati *Ground Truth* namun tetap memiliki *margin of error* dan jeda waktu.
* **Perang Bocoran Dokumen (*Leaking Wars*):** Data korupsi rekan koalisi, tangkapan layar pesan (*screenshot*), atau log **aktivitas privat Presiden yang absurd di tengah bencana** dapat bocor ke X, pers independen, atau KPK.

---

## 6. Integrasi ke Pengalaman Pemain (*Zero-HUD*)

* **Permukaan Interaksi:** Semua dinamika pers dan 5 platform tampil di permukaan **Media & Ruang Publik** (`Experience_Design.md` §5.5) sebagai artefak ringkas (kliping berita, kartu utas X, ringkasan klip TikTok, infografis Instagram, cuplikan Threads, sinopsis dokumenter YouTube, dan rilis survei).
* **Tanpa Label Kebenaran & Tanpa Meter:** Antarmuka **tidak boleh** menampilkan label `"HOAKS"`, `"BENAR"`, atau bar `"Kebebasan Pers: 62%"` / `"Opini Publik: 54%"`. Pemain membaca perubahan iklim ruang publik dari: siapa yang berani memberitakan, media mana yang tiba-tiba melunak setelah dibeli, tagar apa yang mendominasi lintas platform, dan apakah kritik pindah dari media arus utama ke dokumenter YouTube/meme satir.

---

## 7. Variabel *Ground Truth* Konseptual (Untuk Dirinci di `05_Spesifikasi/`)

* `press_freedom_index` & `media_capture_level` (per outlet: kepemilikan, independensi, ketergantungan iklan negara)
* `banned_outlets_or_platforms` (memicu *Streisand Effect* & pengawasan internasional)
* `platform_sentiment_by_channel` (`x`, `tiktok`, `instagram`, `threads`, `youtube`)
* `buzzer_saturation` & `public_trust_in_gov_comms`
* `cross_platform_heat` (menentukan kapan isu naik menjadi berita nasional / *Auto-Interrupt*)
* `information_leak_pressure`
