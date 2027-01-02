# DESIGN SYSTEM KARAKTER & EKOSISTEM AKTOR: REPUBLIK 1708

**Jenis Dokumen:** Hub & Indeks Utama Karakter (*Character Design Hub — Split by Domain*)  
**Peran Dokumen:** Menjadi pintu masuk dan aturan umum seluruh ekosistem aktor **Republik 1708** sepanjang **2024–2034**. Rincian spesifik tiap karakter (wajah publik, motif tersembunyi, *red lines*, dan aksi otonom) kini dipecah ke folder terpisah per bidang di [Karakter/](./Karakter/).  
**Status:** Draft 0.2 (Terstruktur per Bidang — *Stack-Agnostic*)  
**Integrasi:** `Design_System_Birokrasi.md`, `Design_System_Politik.md`, `Design_System_Hukum_Keamanan.md`, `Design_System_Imigrasi.md`, `Design_System_Media_Informasi.md`, `Design_System_Sosial.md`.

> **Catatan Etis & Konvensi Penamaan (`ADR-009`):** **Lembaga/institusi resmi memakai nama asli** (KPK, Komnas HAM, BPS, BI, DPR, TNI, Polri, BIN, BP2MI, Ditjen Imigrasi, dll.), sedangkan **seluruh nama tokoh/orang hidup bersifat fiktif**, namun struktur jabatan, afiliasi, kontradiksi perilaku, dan insentifnya mencerminkan realitas politik Indonesia.

---

## 1. Prinsip Desain Karakter: Tiga Dimensi Kontradiksi

Karakter tidak boleh datar ("baik" vs "jahat"). Setiap aktor penting dirancang memiliki:
1. **Wajah Publik (`public_persona`) vs. Perilaku di Ruang Tertutup (`behavior_hidden`):** Misal legislator yang rajin *tebar pesona* di medsos, tetapi absen atau ABS saat rapat penentuan kebijakan.
2. **Afiliasi Silang (*Cross-Cutting Ties*):** Satu tokoh bisa sekaligus kader partai koalisi, mantan eksekutif tambang, dan memiliki kedekatan keluarga dengan hakim atau taipan media.
3. **Kompetensi ≠ Integritas:** Pejabat oportunis bisa sangat cepat mengeksekusi proyek, sedangkan pejabat jujur bisa kaku dan gagal melobi DPR.

---

## 2. Direktori Karakter per Bidang (`Karakter/`)

| Folder Bidang | Isi Utama | Tautan |
| :--- | :--- | :--- |
| **01. Eksekutif & Ring 1 Istana** | Wapres, Mensesneg/Seskab, KSP, Jubir, Utusan Khusus, & 17 kementerian strategis | [01_Eksekutif_Istana/README.md](./Karakter/01_Eksekutif_Istana/README.md) |
| **02. Legislatif & Yudikatif** | Ketum partai, Pimpinan DPR, Banggar/Komisi, 6 arketipe anggota DPR, DPD, MK, MA, KY | [02_Legislatif_Yudikatif/README.md](./Karakter/02_Legislatif_Yudikatif/README.md) |
| **03. Aparat, Intelijen, & Pengawas** | Polri, TNI (3 matra), BIN, BSSN, Bakamla, Kejagung, PPATK, KPK, Komnas HAM, BPK/BPKP, BPS, BI, Ombudsman, KPPU, KPU/Bawaslu, LPSK | [03_Aparat_Intelijen_Pengawas/README.md](./Karakter/03_Aparat_Intelijen_Pengawas/README.md) |
| **04. Oligarki, BUMN, & Ekonomi** | Dirut BUMN migas (*gatekeeper*), Bulog, konglomerat tambang/sawit, taipan media, pengusaha, investor/dubes asing, broker pangan | [04_Oligarki_BUMN_Ekonomi/README.md](./Karakter/04_Oligarki_BUMN_Ekonomi/README.md) |
| **05. Daerah & Tokoh Lokal** | 4 arketipe gubernur/bupati (*penguasa kecil*), Sekda/Kadis, komandan teritorial, tokoh adat, petugas imigrasi/Satpol PP wisata | [05_Daerah_Lokal/README.md](./Karakter/05_Daerah_Lokal/README.md) |
| **06. Masyarakat Sipil, Pers, & Meta** | Kabinet Bayangan, ICW, LBH, aktivis lingkungan/adat, serikat buruh, tokoh agama, ormas, lembaga survei, jurnalis, *buzzer*, akademisi, *Solo Dev* | [06_Masyarakat_Sipil_Media/README.md](./Karakter/06_Masyarakat_Sipil_Media/README.md) |
| **07. *Warga Tetap* (`U-9`)** | 10 rumah tangga persisten (termasuk keluarga PMI, pelaku usaha Bali, dan nakes muda *brain drain*) | [07_Warga_Tetap/README.md](./Karakter/07_Warga_Tetap/README.md) |

---

## 3. Siklus Hidup & Kontrak Data (2024–2034)

* **Dinamika Hidup:** Sepanjang dua periode, setiap tokoh kunci dapat **diangkat / *reshuffle* / dimutasi**, **terseret kasus hukum/KPK**, **berkhianat / membocorkan dokumen** saat *red line* dilanggar, **pindah haluan jelang 2029/2034**, atau **mundur/pensiun/menghilang/bermigrasi**.
* **Pemisahan Data (`data/actors/`, `ADR-002`):** Profil statis dipisah dari status dinamis; atribut **`public_persona`** terpisah tegas dari **`behavior_hidden`** (integritas, oportunisme, loyalitas, *red lines*, afiliasi silang) agar *Zero-HUD* tetap terjaga.
* **Rujukan Riset (`ADR-011`):** Model pengambilan keputusan otonom aktor (*utility scoring*, *bounded rationality*, *principal–agent*) merujuk ke [Research_Foundation_Social_Simulation.md](../01_Fondasi/Research_Foundation_Social_Simulation.md).
