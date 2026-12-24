# Indeks & Pelacak Kematangan Dokumentasi: Republik 1708

**Tujuan:** Satu pintu navigasi dan pelacak status agar tim (maupun AI *coding agent*) tahu dokumen mana yang menjadi **Sumber Kebenaran Utama (*Single Source of Truth*)**, mana yang sudah solid, dan spesifikasi mana yang masih harus dibuat sebelum mulai menulis kode.

**Target Platform:** **Android** (mesin inti lintas-platform untuk pengujian *headless*)  
**Tahap Proyek:** Pra-Implementasi — **Mematangkan Rancangan Konsep** (*stack* sengaja belum diputuskan; lihat `ADR-001: DEFERRED`).

---

## 1. Struktur Pohon Dokumentasi

```text
Doc/
├── README.md                         # Indeks & pelacak kematangan dokumen (file ini)
├── 01_Fondasi/
│   ├── Filosofi_Design.md            # Kompas etis, epistemologis, & sosiologis
│   └── World_Design.md               # Lore bible, 4 era sejarah, & zona konflik
├── 02_Pengalaman/
│   └── Experience_Design.md          # Pengalaman pemain, Zero-HUD, & kontrak UI-Mesin
├── 03_Sistem/
│   ├── Design_System.md              # Ringkasan eksekutif (Executive Summary)
│   ├── Design_System_Presiden.md     # Mekanika kepresidenan, pidato, Credibility Debt
│   ├── Design_System_Waktu.md        # Mesin waktu dual-mode, slot agenda, lag, & pacing
│   ├── Design_System_Birokrasi.md    # Aktor, organisasi, pipa kebijakan, & epistemik
│   └── Design_System_Kelindan.md     # Jaringan kausalitas, 5 rantai domino, feedback loops
├── 04_Arsitektur_Dan_Keputusan/
│   ├── Decision_Log.md               # Resolusi konflik (C-1..C-7), U-1..U-11, & ADR
│   └── Tech_Architecture_Review.md   # Tinjauan arsitektur konsep (stack-agnostic)
└── 05_Spesifikasi/
    └── README.md                     # Daftar spesifikasi teknis P0–P2 yang masih MISSING
```

---

## 2. Legenda Status Kematangan

| Status | Arti |
| :--- | :--- |
| `SOLID` | Konseptual & kontrak jelas, tidak bertabrakan dengan dokumen lain |
| `PARTIAL` | Konsep kuat & tersinkron, namun masih butuh rincian numerik/spesifikasi turunan |
| `SUMMARY` | Ringkasan gambaran besar (bukan sumber aturan rinci) |
| `ACTIVE` | Dokumen hidup yang terus diperbarui |
| `MISSING` | Belum dibuat, wajib dilengkapi sebelum *coding* |

---

## 3. Status Seluruh Dokumen Saat Ini

| Dokumen | Status | Catatan Terkini |
| :--- | :--- | :--- |
| [README.md](../README.md) | `PARTIAL` | Tersinkron (`U-8`, Android, peta dokumentasi). |
| [01_Fondasi/Filosofi_Design.md](./01_Fondasi/Filosofi_Design.md) | `SOLID` | Jangkar etis & filosofis utama. |
| [01_Fondasi/World_Design.md](./01_Fondasi/World_Design.md) | `PARTIAL` | Perlu rincian daftar wilayah konkret, partai/kursi DPR awal, dan angka kondisi awal. |
| [02_Pengalaman/Experience_Design.md](./02_Pengalaman/Experience_Design.md) | `SOLID` | Draft 0.3 tersinkron; Android ditetapkan; triangulasi *mobile* diperjelas; `U-1`–`U-11` diterima. |
| [03_Sistem/Design_System.md](./03_Sistem/Design_System.md) | `SUMMARY` | Ringkasan eksekutif untuk pembaca baru (`C-7`). |
| [03_Sistem/Design_System_Presiden.md](./03_Sistem/Design_System_Presiden.md) | `SOLID` | Sudah `.md`, tersinkron **3.600 hari** (`C-1`), `U-8`, dan *seeded determinism* (`C-5`). |
| [03_Sistem/Design_System_Waktu.md](./03_Sistem/Design_System_Waktu.md) | `SOLID` | Tersinkron Zero-HUD (`C-2`), 4 slot agenda/`U-2` (`C-3`), `U-6`, `U-7`, dan `U-8` (`C-4`). |
| [03_Sistem/Design_System_Birokrasi.md](./03_Sistem/Design_System_Birokrasi.md) | `PARTIAL` | Atribut laporan sudah dipisah `public` vs `hidden` (`U-10`); masih butuh skema numerik formal di `05_Spesifikasi/`. |
| [03_Sistem/Design_System_Kelindan.md](./03_Sistem/Design_System_Kelindan.md) | `PARTIAL` | Tersinkron `C-5` & pipa kanonik `C-6`; masih butuh kamus variabel numerik & ambang *tipping point* di `05_Spesifikasi/`. |
| [04_Arsitektur_Dan_Keputusan/Decision_Log.md](./04_Arsitektur_Dan_Keputusan/Decision_Log.md) | `ACTIVE` | Semua konflik `C-1`–`C-7` berstatus `RESOLVED`; `ADR-001` (*stack*) berstatus `DEFERRED`. |
| [04_Arsitektur_Dan_Keputusan/Tech_Architecture_Review.md](./04_Arsitektur_Dan_Keputusan/Tech_Architecture_Review.md) | `SOLID` | *Stack-agnostic* — siap menjadi pegangan konsep arsitektur. |
| [05_Spesifikasi/README.md](./05_Spesifikasi/README.md) | `MISSING` | Berisi daftar 8 spesifikasi P0–P2 yang akan ditulis pada tahap pematangan berikutnya. |

---

## 4. Hierarki Sumber Kebenaran (*Source of Truth*)

1. **[04_Arsitektur_Dan_Keputusan/Decision_Log.md](./04_Arsitektur_Dan_Keputusan/Decision_Log.md)** (keputusan `ACCEPTED` / `RESOLVED`)
2. **`05_Spesifikasi/Spec_*.md`** (spesifikasi kanonik, setelah ditulis)
3. **[02_Pengalaman/Experience_Design.md](./02_Pengalaman/Experience_Design.md)** (kontrak pengalaman pemain & Zero-HUD)
4. **Dokumen di `03_Sistem/`** (mekanika subsistem)
5. **Dokumen di `01_Fondasi/`** (jangkar filosofis & dunia)
6. **[03_Sistem/Design_System.md](./03_Sistem/Design_System.md)** & **[README.md](../README.md)** (ringkasan konseptual)
