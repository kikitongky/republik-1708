# Indeks & Pelacak Kematangan Dokumentasi: Republik 1708

**Tujuan:** Satu pintu navigasi dan pelacak status agar tim (maupun AI *coding agent*) tahu dokumen mana yang menjadi **Sumber Kebenaran Utama (*Single Source of Truth*)**, mana yang sudah solid, dan rancangan/spesifikasi mana yang masih harus dibuat sebelum mulai menulis kode.

**Target Platform & Pasar:** **Android**, **Pasar Indonesia** (berbasis realitas sosial, ekonomi, politik, & kebudayaan RI)  
**Kalender Permainan:** **Kalender Masehi Riil (Gregorian)** mulai **Pemilu 2024 (14 Feb 2024)** → Pelantikan **20 Okt 2024** → Pemilu **Feb 2029** → Akhir Periode 2 **20 Okt 2034**, dengan laporan ekonomi/menteri **Q1–Q4**.  
**Tahap Proyek:** Pra-Implementasi — **Mematangkan Rancangan Konsep** (*stack* sengaja belum diputuskan; `ADR-001: DEFERRED`).

---

## 1. Struktur Pohon Dokumentasi

```text
Doc/
├── README.md                              # Indeks & pelacak kematangan (file ini)
├── 01_Fondasi/
│   ├── Filosofi_Design.md                 # Kompas etis, epistemologis, & sosiologis
│   └── World_Design.md                    # Lore bible, 4 era sejarah, & zona konflik
├── 02_Pengalaman/
│   └── Experience_Design.md               # Pengalaman pemain, Zero-HUD, & kontrak UI-Mesin
├── 03_Sistem/
│   ├── Design_System.md                   # Ringkasan eksekutif (Executive Summary)
│   ├── Design_System_Presiden.md          # Mekanika kepresidenan, pidato, Credibility Debt
│   ├── Design_System_Waktu.md             # Kalender riil 2024–2034, Q1–Q4, slot agenda, lag
│   ├── Design_System_Birokrasi.md         # Aktor, organisasi, pipa kebijakan, & epistemik
│   ├── Design_System_Kelindan.md          # Jaringan kausalitas, 5 rantai domino, feedback loops
│   ├── Design_System_Sosial.md            # [NEW] Stratifikasi kelas RI, bansos, BPJS, Warga Tetap
│   ├── Design_System_Ekonomi.md           # [NEW] APBN, Q1–Q4, migas, pangan, cukai, tambang
│   ├── Design_System_Politik.md           # [NEW] Multipartai, DPR, Pilkada, Pemilu 2024/2029
│   └── Design_System_Kebudayaan.md        # [NEW] ABS, patronase, adat, agama, seni, satire
├── 04_Arsitektur_Dan_Keputusan/
│   ├── Decision_Log.md                    # Resolusi konflik (C-1..C-7), U-1..U-11, & ADR
│   └── Tech_Architecture_Review.md        # Tinjauan arsitektur konsep (stack-agnostic)
└── 05_Spesifikasi/
    └── README.md                          # Daftar spesifikasi teknis P0–P2 yang masih MISSING
```

---

## 2. Status Dokumen Saat Ini

| Dokumen | Status | Catatan Terkini |
| :--- | :--- | :--- |
| [README.md](../README.md) | `PARTIAL` | Tersinkron (`U-8`, Android, peta dokumentasi). |
| [01_Fondasi/Filosofi_Design.md](./01_Fondasi/Filosofi_Design.md) | `SOLID` | Jangkar etis & filosofis utama. |
| [01_Fondasi/World_Design.md](./01_Fondasi/World_Design.md) | `PARTIAL` | Perlu rincian daftar wilayah konkret, partai/kursi DPR awal 2024, dan kondisi awal riil. |
| [02_Pengalaman/Experience_Design.md](./02_Pengalaman/Experience_Design.md) | `SOLID` | Draft 0.3 tersinkron; Android ditetapkan; triangulasi *mobile* diperjelas; `U-1`–`U-11` diterima. |
| [03_Sistem/Design_System.md](./03_Sistem/Design_System.md) | `SUMMARY` | Ringkasan eksekutif untuk pembaca baru (`C-7`). |
| [03_Sistem/Design_System_Presiden.md](./03_Sistem/Design_System_Presiden.md) | `SOLID` | Kalender riil **2024–2034**, `U-8`, dan *seeded determinism* (`C-5`). |
| [03_Sistem/Design_System_Waktu.md](./03_Sistem/Design_System_Waktu.md) | `SOLID` | Kalender Masehi riil mulai **14 Feb 2024**, siklus **Q1–Q4**, 4 slot agenda (`U-2`), `U-6`/`U-7`/`U-8`. |
| [03_Sistem/Design_System_Birokrasi.md](./03_Sistem/Design_System_Birokrasi.md) | `PARTIAL` | Atribut laporan sudah dipisah `public` vs `hidden` (`U-10`); butuh skema numerik di `05_Spesifikasi/`. |
| [03_Sistem/Design_System_Kelindan.md](./03_Sistem/Design_System_Kelindan.md) | `PARTIAL` | Tersinkron `C-5` & pipa kanonik `C-6`; butuh kamus variabel numerik & ambang di `05_Spesifikasi/`. |
| [03_Sistem/Design_System_Sosial.md](./03_Sistem/Design_System_Sosial.md) | `DRAFT` | Draft 0.1 berbasis realitas RI; perlu diperdalam & ditautkan angka awalnya. |
| [03_Sistem/Design_System_Ekonomi.md](./03_Sistem/Design_System_Ekonomi.md) | `DRAFT` | Draft 0.1 berbasis APBN RI & **Q1–Q4**; perlu ditautkan angka awal 2024 & rumus di `05_Spesifikasi/`. |
| [03_Sistem/Design_System_Politik.md](./03_Sistem/Design_System_Politik.md) | `DRAFT` | Draft 0.1 berbasis multipartai RI & siklus 2024/2029/2034; perlu komposisi kursi DPR awal. |
| [03_Sistem/Design_System_Kebudayaan.md](./03_Sistem/Design_System_Kebudayaan.md) | `DRAFT` | Draft 0.1 (ABS, patronase, adat, agama, seni, satire); perlu pemetaan ke *event* & *source voice*. |
| [04_Arsitektur_Dan_Keputusan/Decision_Log.md](./04_Arsitektur_Dan_Keputusan/Decision_Log.md) | `ACTIVE` | Semua konflik `C-1`–`C-7` `RESOLVED`; kalender riil 2024 & `Q1–Q4` dicatat; `ADR-001` `DEFERRED`. |
| [04_Arsitektur_Dan_Keputusan/Tech_Architecture_Review.md](./04_Arsitektur_Dan_Keputusan/Tech_Architecture_Review.md) | `SOLID` | *Stack-agnostic* — pegangan konsep arsitektur. |
| [05_Spesifikasi/README.md](./05_Spesifikasi/README.md) | `MISSING` | Berisi daftar 8 spesifikasi teknis P0–P2 sebelum *coding*. |

---

## 3. Domain Sistem Indonesia Lainnya yang Disarankan (`MISSING`)

Untuk melengkapi realitas Indonesia agar semakin solid sebelum masuk `05_Spesifikasi/`:

| Prioritas | Calon Dokumen di `03_Sistem/` | Cakupan Utama (Realitas Indonesia) |
| :--- | :--- | :--- |
| **P1** | `Design_System_Ekologi_Agraria.md` | Deforestasi, tambang nikel/batu bara/granit, sawit, AMDAL formalitas, banjir/longsor/karhutla, tanah ulayat, krisis air & iklim. |
| **P1** | `Design_System_Hukum_Keamanan.md` | Kepolisian, TNI & operasi teritorial/separatisme (analog Papua/Aceh), intelijen, UU ITE & *lawfare*, HAM masa lalu, *plausible deniability*. |
| **P1** | `Design_System_Media_Informasi.md` | Konglomerasi media arus utama, pers independen, ekosistem medsos/*buzzer*, literasi digital, lembaga survei, & mekanisme kebocoran dokumen. |
| **P2** | `Design_System_Geopolitik_Diplomasi.md` | Politik bebas-aktif (*non-blok*), hilirisasi & ketergantungan modal asing, konflik Selat Hormuz/Rusia–Ukraina/AI, pencurian ikan di ZEE, sorotan HAM global. |
| **P2** | `Design_System_Pendidikan_Kesehatan.md` | Kurikulum, guru honorer, UKT/SPP & beasiswa, kualitas kampus/riset, BPJS Kesehatan, stunting, & ketimpangan dokter/faskes luar Jawa. |

---

## 4. Hierarki Sumber Kebenaran (*Source of Truth*)

1. **[04_Arsitektur_Dan_Keputusan/Decision_Log.md](./04_Arsitektur_Dan_Keputusan/Decision_Log.md)** (keputusan `ACCEPTED` / `RESOLVED`)
2. **`05_Spesifikasi/Spec_*.md`** (spesifikasi kanonik, setelah ditulis)
3. **[02_Pengalaman/Experience_Design.md](./02_Pengalaman/Experience_Design.md)** (kontrak pengalaman pemain & Zero-HUD)
4. **Dokumen di `03_Sistem/`** (mekanika subsistem & domain RI)
5. **Dokumen di `01_Fondasi/`** (jangkar filosofis & dunia)
6. **[03_Sistem/Design_System.md](./03_Sistem/Design_System.md)** & **[README.md](../README.md)** (ringkasan konseptual)
