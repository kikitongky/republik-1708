# DESIGN SYSTEM PENDIDIKAN & KESEHATAN: REPUBLIK 1708

**Jenis Dokumen:** Spesifikasi Sistem Pembangunan SDM — Pendidikan & Kesehatan (Berbasis Realitas Indonesia)  
**Peran Dokumen:** Menjelaskan bagaimana pilihan anggaran jangka panjang antara **infrastruktur fisik** dan **pembangunan SDM** membentuk kualitas hidup kelas menengah/bawah, produktivitas ekonomi, dan keresahan generasi muda selama 2024–2034.  
**Status:** Draft 0.1 (Konseptual — *Stack-Agnostic*)  
**Integrasi:** `Design_System_Ekonomi.md`, `Design_System_Sosial.md`, `Design_System_Kebudayaan.md`, `Design_System_Birokrasi.md`.

---

## 1. Prinsip Dasar: Dampak SDM Lambat Terlihat, Lambat Diperbaiki

Pendidikan dan kesehatan adalah **stok jangka panjang (*slow stocks*)** dalam *Kelindan*. Memangkas anggaran keduanya demi proyek infrastruktur mercusuar atau menutup subsidi energi sering kali tampak "aman" pada laporan ekonomi kuartalan **Q1–Q4** tahun berjalan—tetapi dampaknya langsung memukul dapur keluarga (**UKT/SPP, obat, antrean rumah sakit**) dan menggerogoti masa depan produktivitas negara 5–10 tahun kemudian.

---

## 2. Sub-Sistem Pendidikan (Realitas Indonesia)

| Isu Struktural | Dinamika di Simulasi | Dampak ke Segmen Sosial |
| :--- | :--- | :--- |
| **Biaya Pendidikan (SPP / UKT)** | Pemangkasan subsidi perguruan tinggi/sekolah negeri memicu lonjakan UKT | Memukul keras *kelas menengah/sandwich generation* & memicu gelombang demo mahasiswa |
| **Kesejahteraan Guru & Honorer** | Gaji rendah, ketidakpastian pengangkatan, beban administratif tinggi | Menurunkan mutu pembelajaran & memicu protes serikat guru |
| **Kesenjangan Infrastruktur & Akses 3T** | Sekolah rusak, ketiadaan internet/listrik di wilayah luar Jawa & pedalaman | Memperlebar ketimpangan antarwilayah dan sentimen anti-Jakarta |
| **Ganti Kurikulum & Politik Pendidikan** | Pergantian menteri sering diikuti perubahan kurikulum tanpa kesiapan guru/daerah | Kebingungan pelaksana tingkat bawah (*street-level bureaucracy*) |
| **Riset, Kampus, & Kebebasan Akademik** | Anggaran riset rendah; tekanan politik terhadap dosen/peneliti kritis | Mendorong ***brain drain*** (dosen/peneliti/lulusan terbaik pindah ke luar negeri) |

---

## 3. Sub-Sistem Kesehatan (Realitas Indonesia)

| Isu Struktural | Dinamika di Simulasi | Dampak ke Segmen Sosial |
| :--- | :--- | :--- |
| **Jaminan Kesehatan Nasional (analog BPJS)** | Defisit iuran vs. kenaikan biaya klaim, risiko kenaikan iuran warga | Sangat sensitif bagi kelas pekerja, sektor informal, & kelas menengah |
| **Ketimpangan Dokter & Faskes** | Dokter spesialis & RS modern menumpuk di kota besar/Jawa | Kematian ibu/anak & keterlambatan layanan di wilayah timur/pulau terluar |
| **Harga Obat, Alkes, & Produk Higienitas** | Ketergantungan impor bahan baku obat & kapas/pulp (termasuk **pembalut**) | Pelemahan kurs langsung menaikkan beban kesehatan dasar rumah tangga |
| **Stunting, Gizi, & Kesehatan Lingkungan** | Dipicu kemiskinan, harga pangan mahal, & pencemaran air akibat tambang/limbah | Mengurangi modal manusia jangka panjang & menjadi sasaran kritik NGO |
| **Kesiapsiagaan Wabah / Krisis Kesehatan** | Kapasitas RS, cadangan obat, & koordinasi pusat-daerah | Menentukan besarnya korban & kolaps ekonomi bila terjadi wabah |

---

## 4. Keterkaitan dengan *Street-Level Bureaucracy*

Guru sekolah negeri, tenaga kesehatan puskesmas, dan petugas layanan sosial adalah **wajah negara yang paling sering ditemui warga**. Beban kerja berlebih, keterlambatan tunjangan, atau aturan pusat yang berubah-ubah menurunkan kualitas pelayanan secara nyata—meski laporan kementerian di atas kertas menunjukkan "serapan anggaran 95%".

---

## 5. Keterkaitan Epistemik & *Warga Tetap*

* Kementerian melaporkan angka partisipasi sekolah, rasio dokter, atau serapan anggaran (sering tampak optimis di atas kertas).
* **Realitas lapangan** masuk lewat surat **guru honorer** di wilayah 3T, keluhan **pekerja pabrik** soal kenaikan UKT anak, antrean puskesmas, laporan peneliti independen, dan berita lokal tentang sekolah ambruk.

---

## 6. Variabel *Ground Truth* Konseptual (Untuk Dirinci di `05_Spesifikasi/`)

* `education_quality_index` & `education_equity_gap` (Jawa vs luar Jawa/3T)
* `tuition_burden_index` (tekanan biaya SPP/UKT)
* `teacher_welfare_morale` & `academic_freedom_index`
* `bpjs_fiscal_balance` & `healthcare_access_gap`
* `essential_health_goods_cost` (obat dasar, alkes, pembalut)
* `stunting_and_nutrition_index` & `epidemic_readiness`
