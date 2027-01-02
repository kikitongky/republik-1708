Research Foundation: Social Simulation & Autonomous Agents

Landasan Penelitian untuk Pengembangan Republik 1708

Status: Research & Architecture Guidance — Draft 0.1
Jenis dokumen: Riset teknis dan metodologis
Proyek: Republik 1708
Tujuan: Menjadi landasan penelitian bagi Technical Architect dan development agents dalam merancang simulation engine, autonomous agents, institutional behavior, dan emergent social systems.

---

1. Tujuan Dokumen

Republik 1708 bukan sekadar game strategi politik dengan sejumlah NPC yang menjalankan dialog dan mengikuti perintah pemain.

Proyek ini bertujuan membangun simulasi sebuah negara yang terus bergerak, memiliki aktor dengan kepentingan masing-masing, institusi dengan aturan dan keterbatasan, serta masyarakat yang mengalami konsekuensi dari perubahan politik, ekonomi, dan sosial.

Pemain mengalami dunia tersebut melalui perspektif Presiden. Ia tidak mengetahui seluruh keadaan dunia, tidak mengendalikan semua aktor, dan tidak selalu mampu memahami konsekuensi dari keputusan yang diambil.

Untuk mencapai pengalaman tersebut, proyek membutuhkan landasan dari beberapa disiplin:

1. Agent-Based Modeling (ABM).
2. System Dynamics (SD).
3. Discrete-Event Simulation (DES).
4. Institutional Modeling.
5. Epistemic and Information Modeling.
6. Generative Agents dan LLM-assisted behavior.
7. Simulation Verification, Validation, and Testing.

Dokumen ini tidak menetapkan teknologi final. Ia mengidentifikasi pendekatan yang sudah diteliti, menjelaskan relevansinya, dan memberikan arahan agar Architect Tech dapat menentukan arsitektur yang tepat.

Prinsip utama:

Republik 1708 sebaiknya diperlakukan sebagai model sosial-komputasional yang memiliki antarmuka permainan, bukan sebagai aplikasi game yang kebetulan memiliki simulasi di dalamnya.

2. Paradigma Simulasi yang Direkomendasikan

2.1 Hybrid Social Simulation

Tidak semua fenomena negara harus direpresentasikan sebagai NPC.

Sistem ekonomi, institusi, organisasi, individu, dan proses administratif memiliki karakter yang berbeda. Memaksakan seluruhnya menjadi agen individual justru dapat membuat simulasi lebih kompleks tanpa meningkatkan realisme.

Pendekatan yang direkomendasikan untuk diteliti adalah hybrid simulation: menggabungkan beberapa paradigma simulasi sesuai karakter fenomenanya.

Paradigma| Fungsi| Contoh dalam Republik 1708
Agent-Based Modeling| Mensimulasikan aktor otonom dan interaksi| Menteri, partai, oligarki, aktivis, rumah tangga
System Dynamics| Mensimulasikan stok, aliran, dan hubungan kausal| Utang, inflasi, kapasitas produksi, legitimasi
Discrete-Event Simulation| Mensimulasikan proses dan peristiwa| Tender, rapat kabinet, audit, pengesahan anggaran
Network Modeling| Mensimulasikan hubungan dan pengaruh| Koalisi, patronase, jaringan bisnis, hubungan politik
Epistemic Modeling| Mensimulasikan pengetahuan dan informasi terbatas| Laporan kementerian, intelijen, media, pengetahuan Presiden

Kelima pendekatan tersebut tidak harus menjadi lima mesin terpisah. Architect Tech perlu menentukan batas modul, hubungan data, dan mekanisme koordinasinya.

Rekomendasi penelitian utama

Nguyen, Howick, dan Megiddo (2024), A Framework for Conceptualising Hybrid System Dynamics and Agent-Based Simulation Models.

Penelitian ini menawarkan kerangka konseptual untuk menggabungkan System Dynamics dan Agent-Based Modeling.

DOI: https://doi.org/10.1016/j.ejor.2024.01.027

Penerapan untuk Republik 1708:

- Tentukan fenomena yang lebih tepat dimodelkan sebagai stok dan aliran.
- Tentukan fenomena yang membutuhkan agen dengan keputusan individual.
- Tentukan hubungan timbal balik antara kondisi makro dan keputusan agen.
- Dokumentasikan alasan pemilihan metode untuk setiap subsistem.

Jangan menggunakan ABM hanya karena proyek ini memiliki NPC. Jangan menggunakan System Dynamics hanya karena proyek ini memiliki angka ekonomi.

Pemilihan metode harus mengikuti sifat fenomena yang ingin disimulasikan.

3. Agent-Based Modeling (ABM)

3.1 Konsep Dasar

Agent-Based Modeling merupakan pendekatan untuk memodelkan sistem kompleks melalui sejumlah agen yang memiliki keadaan, aturan perilaku, dan kemampuan berinteraksi.

Perilaku kolektif tidak selalu ditentukan secara langsung oleh pembuat simulasi. Pola sosial dapat muncul dari interaksi agen-agen yang mengikuti aturan lokal.

Dalam Republik 1708, agen dapat memiliki:

- Identitas dan karakteristik.
- Kepentingan dan tujuan.
- Sumber daya dan kekuasaan.
- Keterbatasan kemampuan.
- Pengetahuan dan informasi yang tersedia.
- Hubungan dengan agen lain.
- Preferensi dan prioritas.
- Riwayat tindakan.
- Strategi untuk mencapai tujuan.
- Respons terhadap perubahan lingkungan.

Agen tidak harus selalu bertindak demi kepentingan negara atau Presiden.

Mereka dapat mengejar kepentingan pribadi, organisasi, kelompok, institusi, atau ideologi.

3.2 Heterogenitas Agen

Agen tidak boleh menjadi salinan satu sama lain dengan nama berbeda.

Seorang Menteri Keuangan dan Menteri ESDM dapat memiliki:

- Tujuan berbeda.
- Akses informasi berbeda.
- Kewenangan berbeda.
- Kemampuan berbeda.
- Hubungan politik berbeda.
- Risiko jabatan berbeda.
- Persepsi berbeda terhadap situasi yang sama.

Perbedaan tersebut harus memengaruhi pilihan tindakan.

Contoh:

Menteri Keuangan dapat menolak peningkatan subsidi karena tekanan fiskal, sementara Menteri ESDM mendukungnya untuk menghindari gejolak pasokan energi.

Keduanya tidak harus memiliki niat buruk. Konflik dapat muncul dari perbedaan mandat, prioritas, dan informasi.

3.3 Utility-Based Decision Making

Salah satu pendekatan yang perlu dievaluasi adalah utility scoring.

Agen mengevaluasi sejumlah tindakan berdasarkan manfaat, biaya, risiko, dan kondisi yang dihadapi.

Secara konseptual:

"Utility(agent, action, state)"

Nilai tersebut dapat dipengaruhi oleh:

- Pencapaian tujuan.
- Kepentingan pribadi.
- Kepentingan organisasi.
- Hubungan politik.
- Biaya tindakan.
- Risiko hukum.
- Risiko kehilangan jabatan.
- Respons aktor lain.
- Ketidakpastian informasi.

Agen kemudian memilih tindakan berdasarkan aturan keputusan yang ditentukan.

Namun utility scoring tidak boleh menjadi formula universal yang sama untuk semua aktor. Setiap kelas agen harus memiliki model keputusan yang sesuai dengan karakter dan kewenangannya.

Architect Tech perlu membandingkan:

- Utility scoring.
- Rule-based decision systems.
- Finite-state machines.
- Behavior trees.
- Goal-oriented action planning.

Tidak semua agen membutuhkan sistem keputusan yang kompleks.

3.4 Emergent Behavior

Salah satu tujuan ABM adalah menghasilkan fenomena kolektif dari interaksi agen.

Contoh fenomena yang ingin diuji:

- Terbentuknya koalisi politik.
- Konflik antar-kementerian.
- Konsentrasi kekuasaan ekonomi.
- Penyebaran rumor.
- Ketidakpercayaan masyarakat.
- Korupsi sistemik.
- Perubahan perilaku rumah tangga.
- Ketidakstabilan pemerintahan.

Fenomena tersebut tidak harus dipicu oleh event khusus yang ditulis secara manual.

Sebagian dapat muncul dari hubungan antaragen, insentif, dan perubahan keadaan dunia.

Tetapi emergent behavior tidak otomatis berarti realistis. Hasil simulasi harus diuji terhadap teori, data, dan pengetahuan mengenai fenomena yang dimodelkan.

3.5 Referensi Penelitian

Macy, M. W., & Willer, R. (2002). From Factors to Actors: Computational Sociology and Agent-Based Modeling.

Annual Review of Sociology.

https://doi.org/10.1146/annurev.soc.28.110601.141117

Penelitian ini merupakan bacaan fondasional tentang perubahan pendekatan dari penjelasan sosial berbasis faktor agregat menuju model yang menempatkan aktor dan interaksi sebagai dasar fenomena sosial.

Steinbacher et al. (2021). Advances in the Agent-Based Modeling of Economic and Social Behavior.

SN Business & Economics.

Menjadi referensi tambahan untuk perkembangan ABM dalam perilaku ekonomi dan sosial, heterogenitas agen, serta pendekatan kalibrasi.

4. Institutional Modeling

4.1 Mengapa NPC Saja Tidak Cukup

Negara bukan sekadar kumpulan individu yang memiliki kepribadian.

Aktor pemerintahan beroperasi di dalam struktur institusi.

Seorang menteri memiliki kewenangan tertentu, tetapi juga dibatasi oleh:

- Hukum.
- Prosedur.
- Anggaran.
- Struktur organisasi.
- Hubungan politik.
- Kapasitas birokrasi.
- Pengawasan.
- Ketergantungan pada institusi lain.

Karena itu, tindakan agen harus dipengaruhi oleh aturan institusi yang menaunginya.

Contohnya:

Menteri dapat memiliki keinginan untuk menjalankan proyek tertentu. Namun proyek tersebut memerlukan anggaran, persetujuan, proses administrasi, pelaksana, dan pengawasan.

Keinginan menteri tidak otomatis menjadi hasil kebijakan.

Simulasi harus membedakan antara:

1. Keinginan aktor.
2. Kewenangan aktor.
3. Keputusan formal.
4. Sumber daya yang tersedia.
5. Pelaksanaan.
6. Hasil kebijakan.
7. Pengawasan dan konsekuensi.

4.2 MAIA Framework

Ghorbani, A., Bots, P., Dignum, V., & Dijkema, G. (2013). MAIA: A Framework for Developing Agent-Based Social Simulations.

Journal of Artificial Societies and Social Simulation, 16(2), 9.

https://doi.org/10.18564/jasss.2166

MAIA merupakan kerangka konseptual untuk mengembangkan simulasi sosial berbasis agen yang berlandaskan Institutional Analysis and Development (IAD).

MAIA menyediakan konsep untuk mendeskripsikan:

- Aktor.
- Tindakan.
- Aturan.
- Kondisi tindakan.
- Hasil interaksi.
- Struktur sosial.
- Motivasi dan hubungan antaraktor.

Kerangka ini sangat relevan untuk merancang perilaku kementerian, lembaga negara, partai, perusahaan, dan organisasi masyarakat.

Arahan untuk Architect Tech:

Pelajari MAIA sebagai referensi konseptual sebelum menentukan skema institusi dan perilaku organisasi.

Tidak ada keharusan menggunakan implementasi MAIA secara langsung. Yang perlu diambil adalah cara berpikir dan metode pemodelannya.

5. System Dynamics

5.1 Mengapa Beberapa Fenomena Harus Dimodelkan sebagai Stok dan Aliran

Tidak semua perubahan negara terjadi melalui keputusan satu individu.

Banyak fenomena berkembang melalui akumulasi dan aliran selama waktu tertentu.

Contoh:

- Utang negara.
- Cadangan devisa.
- Kapasitas produksi.
- Persediaan energi.
- Ketersediaan pangan.
- Kualitas lingkungan.
- Kapasitas birokrasi.
- Kepercayaan publik.
- Kesenjangan ekonomi.

System Dynamics menggunakan konsep stok, aliran, hubungan umpan balik, dan keterlambatan.

Contoh sederhana:

"Utang Negara(t+1) = Utang Negara(t) + Defisit - Pembayaran Utang"

Persamaan tersebut masih sederhana, tetapi menggambarkan bahwa kondisi fiskal merupakan akumulasi proses, bukan sekadar hasil satu event.

Perubahan variabel juga dapat memengaruhi variabel lain melalui hubungan kausal.

Contoh rantai:

Kenaikan biaya energi → biaya produksi meningkat → harga barang berubah → daya beli rumah tangga menurun → tekanan sosial meningkat.

Setiap hubungan perlu memiliki dasar, parameter, dan kemungkinan jeda waktu.

5.2 Feedback Loops

Architect Tech perlu memperhatikan dua jenis umpan balik:

Reinforcing feedback

Perubahan yang memperkuat perubahan berikutnya.

Contoh: penurunan kepercayaan investor dapat memicu penurunan investasi, memperlemah pertumbuhan, dan semakin menurunkan kepercayaan investor.

Balancing feedback

Perubahan yang menghasilkan mekanisme penyeimbang.

Contoh: kenaikan harga barang dapat mengurangi permintaan sehingga tekanan harga berangsur melemah.

Sistem perlu memungkinkan hubungan umpan balik yang kompleks tanpa menghasilkan osilasi numerik atau perubahan yang tidak masuk akal.

5.3 Arahan Implementasi

Untuk setiap subsistem, dokumentasikan:

- Variabel keadaan.
- Satuan pengukuran.
- Nilai awal.
- Batas minimum dan maksimum jika memang relevan.
- Aliran masuk dan keluar.
- Hubungan kausal.
- Faktor pengaruh.
- Keterlambatan.
- Frekuensi pembaruan.
- Sumber parameter.
- Ketidakpastian parameter.

Jangan membuat angka hanya agar simulasi terlihat hidup.

Jika data historis tidak tersedia, gunakan asumsi yang dinyatakan secara eksplisit dan lakukan analisis sensitivitas.

6. Generative Agents dan LLM

6.1 Generative Agents

Park, J. S., et al. (2023). Generative Agents: Interactive Simulacra of Human Behavior.

ACM UIST 2023.

https://arxiv.org/abs/2304.03442

Penelitian ini memperkenalkan agen generatif yang menggunakan LLM untuk menghasilkan perilaku manusia yang lebih meyakinkan.

Arsitektur penelitian meliputi:

1. Memory Stream — menyimpan pengalaman agen.
2. Reflection — menyusun pemahaman tingkat tinggi dari ingatan.
3. Planning — menyusun rencana berdasarkan pengalaman dan tujuan.
4. Retrieval — mengambil ingatan yang relevan ketika diperlukan.

Penelitian tersebut menunjukkan bahwa agen dapat membentuk interaksi sosial dan perilaku kolektif dalam simulasi kecil.

6.2 Batas Penerapan di Republik 1708

Generative Agents merupakan referensi penting untuk perilaku individual, tetapi tidak otomatis cocok menjadi mesin utama simulasi negara.

Masalah yang perlu dipertimbangkan:

- Biaya inferensi LLM.
- Kebutuhan koneksi internet.
- Latensi.
- Ketidakstabilan keluaran.
- Sulitnya reproduksi hasil.
- Risiko kontradiksi.
- Kesulitan validasi.
- Potensi halusinasi fakta dan angka.

Republik 1708 membutuhkan konsistensi kausal dan determinisme yang dapat diuji.

Karena itu, rekomendasi awal adalah pendekatan hybrid:

Simulation Engine menentukan realitas dan keputusan formal. LLM hanya membantu bagian tertentu yang membutuhkan generasi bahasa atau penalaran naratif.

6.3 Pembagian Tanggung Jawab

Fungsi| Pemilik utama
Perubahan Ground Truth| Simulation Engine
Perhitungan ekonomi| Simulation Engine
Kewenangan institusi| Institutional Model
Keputusan agen rutin| Rule/Utility Model
Riwayat pengalaman| Agent Memory
Penyusunan informasi yang diketahui agen| Epistemic Model
Generasi narasi dokumen| Template / optional LLM
Keputusan Presiden| Pemain

LLM tidak boleh memiliki otoritas untuk mengubah Ground Truth tanpa tindakan dan aturan eksplisit yang diproses oleh engine.

Jika LLM menghasilkan dokumen, keluaran tersebut harus divalidasi terhadap fakta dan data yang diizinkan.

6.4 Batas Penggunaan LLM

LLM sebaiknya tidak digunakan sebagai:

- Sumber angka ekonomi.
- Penentu hasil simulasi secara bebas.
- Pengganti seluruh sistem institusi.
- Pengganti model kausal.
- Pengganti validasi.
- Generator event yang dapat mengubah dunia tanpa kontrol engine.

LLM dapat digunakan untuk:

- Membantu menghasilkan variasi bahasa.
- Menyusun draf memo dan berita.
- Membantu percakapan karakter.
- Menghasilkan variasi ekspresi berdasarkan keadaan agen.
- Membantu pengembang menulis templat konten.
- Membantu analisis dan debugging selama pengembangan.

Jika LLM digunakan saat runtime, harus ada batasan, validasi, fallback, dan mekanisme reproduksi hasil.

7. Epistemic and Information Modeling

Bagian ini merupakan salah satu identitas terpenting Republik 1708.

Pemain tidak melihat Ground Truth secara langsung.

Ia menerima informasi melalui sumber yang memiliki keterbatasan pengetahuan, kepentingan, bias, kemampuan, dan akses berbeda.

7.1 Lapisan Realitas dan Pengetahuan

Engine perlu membedakan beberapa hal:

1. Ground Truth — kondisi yang benar-benar terjadi dalam simulasi.
2. Observation — hal yang berhasil diamati oleh suatu aktor.
3. Belief — hal yang dipercaya oleh aktor berdasarkan informasi yang dimiliki.
4. Claim — pernyataan yang disampaikan oleh aktor atau institusi.
5. Artifact — bentuk informasi yang dipublikasikan atau dikirimkan.
6. Presidential Knowledge — informasi yang benar-benar tersedia dan diketahui Presiden.

Lapisan tersebut bukan sekadar kategori UI. Masing-masing memiliki aturan pembentukan dan hubungan yang harus didefinisikan.

Contoh:

Ground Truth: terdapat manipulasi dalam proses impor energi.

Namun:

- Kementerian mungkin hanya mengetahui sebagian data.
- Intelijen memiliki indikasi tetapi belum memiliki bukti lengkap.
- Perusahaan terkait memiliki informasi yang berbeda.
- Media memperoleh informasi dari sumber anonim.
- Aktivis memiliki dokumen yang belum diverifikasi.
- Presiden menerima beberapa laporan yang saling bertentangan.

Pemain harus menyusun pemahaman sendiri.

7.2 Provenance dan Informasi

Setiap informasi penting sebaiknya memiliki asal-usul yang dapat ditelusuri oleh engine.

Pertimbangkan atribut seperti:

- Sumber.
- Waktu kejadian.
- Waktu pengamatan.
- Waktu pelaporan.
- Cakupan pengamatan.
- Tingkat keyakinan internal.
- Hubungan dengan informasi lain.
- Kepentingan sumber.
- Status verifikasi.

Atribut internal tersebut tidak boleh otomatis ditampilkan kepada pemain.

UI hanya menerima informasi yang memang boleh diketahui Presiden.

7.3 Information Propagation

Informasi dapat bergerak melalui:

- Jalur birokrasi.
- Hubungan personal.
- Media.
- Partai.
- Jaringan bisnis.
- Intelijen.
- Komunikasi publik.
- Rumor dan percakapan informal.

Informasi dapat terlambat, berubah, terdistorsi, disembunyikan, atau tidak pernah sampai kepada Presiden.

Ini perlu menjadi mekanisme simulasi tersendiri, bukan hanya variasi tulisan dokumen.

8. Institutional Memory dan Agent Memory

Agen dan institusi perlu memiliki riwayat yang memengaruhi perilaku berikutnya.

Namun tidak semua riwayat harus disimpan dalam bentuk narasi panjang.

Pisahkan:

Operational Memory

Data yang dibutuhkan untuk simulasi:

- Keputusan sebelumnya.
- Sumber daya.
- Hubungan.
- Komitmen.
- Konflik.
- Kewajiban.
- Status proses.
- Informasi yang diketahui.

Narrative Memory

Catatan atau ringkasan pengalaman yang berguna untuk membentuk perilaku dan narasi.

Institutional Memory

Riwayat organisasi:

- Kebijakan sebelumnya.
- Konflik internal.
- Pergantian kepemimpinan.
- Kegagalan program.
- Komitmen politik.
- Pola hubungan dengan lembaga lain.

Pemisahan ini diperlukan agar sistem tidak bergantung pada LLM untuk mengingat fakta penting.

9. Simulation Scheduling dan Determinisme

9.1 Deterministic Core

Simulation Engine harus dapat menjalankan simulasi dengan input dan seed yang sama serta menghasilkan hasil yang dapat direproduksi.

Contoh:

- Seed awal sama.
- Kondisi awal sama.
- Data konten sama.
- Urutan proses sama.
- Tindakan pemain sama.

Hasil simulasi seharusnya dapat direproduksi, dengan memperhatikan batas determinisme implementasi dan platform.

Gunakan seeded pseudorandom number generator untuk variasi yang memang diperlukan.

9.2 Stochastic Behavior

Dunia sosial mengandung ketidakpastian.

Namun ketidakpastian tidak harus berarti hasil yang tidak dapat diuji.

Pisahkan:

- Ketidakpastian di dalam model.
- Variasi yang berasal dari random seed.
- Informasi yang tidak diketahui pemain.
- Ketidakpastian akibat keterbatasan pengamatan.
- Ketidakpastian parameter model.

Jangan menyamakan seluruhnya.

9.3 Scheduling

Architect Tech perlu menentukan urutan proses simulasi.

Contoh urutan konseptual:

1. Memperbarui kondisi dunia.
2. Memproses proses yang jatuh tempo.
3. Memperbarui informasi yang dapat diamati agen.
4. Mengevaluasi keputusan agen.
5. Memproses interaksi dan tindakan.
6. Memperbarui stok dan aliran.
7. Memproses penyebaran informasi.
8. Membentuk artefak informasi.
9. Memperbarui pengetahuan Presiden.
10. Menyimpan state dan event log.

Urutan tersebut hanya contoh. Architect Tech harus menetapkan scheduling final dan mengidentifikasi potensi circular dependency.

10. Standar Dokumentasi Model: ODD Protocol

Salah satu rekomendasi terpenting dari penelitian ini adalah mengadopsi ODD Protocol sebagai standar dokumentasi model simulasi.

ODD merupakan singkatan dari:

- Overview.
- Design concepts.
- Details.

ODD memiliki tujuh elemen dokumentasi:

1. Purpose.
2. State variables and scales.
3. Process overview and scheduling.
4. Design concepts.
5. Initialization.
6. Input.
7. Submodels.

Referensi utama:

Grimm et al. (2006). A Standard Protocol for Describing Individual-Based and Agent-Based Models.

https://doi.org/10.1016/j.ecolmodel.2006.04.023

Grimm et al. (2020). The ODD Protocol for Describing Agent-Based and Other Simulation Models: A Second Update to Improve Clarity, Replication, and Structural Realism.

https://doi.org/10.18564/jasss.4259

ODD bukan kewajiban untuk setiap file spesifikasi. Namun setiap subsistem simulasi utama sebaiknya memiliki dokumentasi yang dapat dipetakan ke elemen ODD.

Tujuannya:

- Model dapat dipahami oleh pengembang lain.
- Asumsi dapat diperiksa.
- Perubahan model dapat ditinjau.
- Simulasi dapat direproduksi.
- Hubungan antara desain dan implementasi dapat ditelusuri.

11. Validasi dan Pengujian Simulasi

Sistem yang tidak mengalami error belum tentu menghasilkan simulasi yang benar.

Republik 1708 harus membedakan:

11.1 Software Verification

Apakah implementasi sesuai dengan spesifikasi?

Contoh:

- Formula dihitung dengan benar.
- Urutan tick konsisten.
- State tersimpan dan dipulihkan.
- Seed menghasilkan keluaran yang dapat direproduksi.
- Tidak terjadi NaN atau overflow.
- Tidak ada informasi tersembunyi yang bocor ke UI.

11.2 Model Validation

Apakah model merepresentasikan fenomena yang ingin disimulasikan secara masuk akal?

Contoh:

- Apakah perubahan biaya energi dapat memengaruhi biaya produksi?
- Apakah penurunan pendapatan rumah tangga dapat memengaruhi konsumsi?
- Apakah kebijakan yang membutuhkan anggaran benar-benar dibatasi oleh ketersediaan anggaran?
- Apakah kewenangan lembaga memengaruhi kemampuan bertindak?
- Apakah informasi yang diterima Presiden sesuai dengan jalur observasi dan pelaporan?

11.3 Sensitivity Analysis

Uji apakah hasil simulasi berubah secara masuk akal ketika parameter diubah.

Contoh:

- Seberapa besar pengaruh perubahan harga energi?
- Apa yang terjadi jika kapasitas birokrasi diturunkan?
- Apa yang terjadi jika tingkat kepercayaan publik lebih rendah?
- Bagaimana jika informasi terlambat diterima?
- Bagaimana jika aktor memiliki preferensi berbeda?

Jika perubahan parameter kecil menyebabkan dunia runtuh secara tidak masuk akal, model perlu diperiksa.

11.4 Soak Test

Jalankan simulasi dalam durasi panjang tanpa intervensi pemain.

Minimal uji:

- 90 hari.
- 360 hari.
- ~3.900 hari (3.901 hari pada kalender riil 2024–2034).

Periksa:

- Stabilitas numerik.
- Akumulasi state.
- Pertumbuhan event log.
- Memori.
- Performa.
- Repetisi konten.
- Perilaku agen.
- Hubungan kausal.
- Konsistensi save dan load.

Durasi tersebut adalah target pengujian teknis, bukan bukti bahwa model sosial telah tervalidasi.

11.5 Multiple Seeds

Jalankan beberapa seed untuk memeriksa apakah hasil tidak terlalu bergantung pada satu kondisi acak.

Bandingkan distribusi hasil, pola umum, dan kemungkinan ekstrem.

Jangan menuntut seluruh seed menghasilkan cerita yang sama. Yang perlu diperiksa adalah apakah mekanisme model tetap masuk akal pada variasi kondisi awal.

12. Framework dan Perangkat Penelitian

Berikut perangkat yang layak dievaluasi sebagai laboratorium penelitian atau alternatif implementasi.

Mesa

Python Agent-Based Modeling Framework.

https://mesa.readthedocs.io/

Kegunaan:

- Membuat agen dan lingkungan.
- Menjalankan simulasi berbasis langkah.
- Menguji perilaku agen.
- Memvisualisasikan hasil.
- Membuat eksperimen dan analisis.

Potensi penggunaan: prototipe ABM dan pengujian model sosial.

GAMA Platform

https://gama-platform.org/

Kegunaan:

- Agent-based modeling.
- Simulasi spasial.
- Model sosial dan lingkungan.
- Integrasi data geografis.
- Visualisasi simulasi.

Potensi penggunaan: penelitian sistem sosial, wilayah, dan lingkungan.

MASON

https://cs.gmu.edu/~eclab/projects/mason/

Kegunaan:

- Toolkit multi-agent simulation.
- Simulasi diskrit.
- Pemisahan engine dan visualisasi.
- Simulasi skala besar.

Potensi penggunaan: referensi desain simulation core yang terpisah dari UI.

NetLogo

https://ccl.northwestern.edu/netlogo/

Kegunaan:

- Eksperimen ABM.
- Prototipe aturan agen.
- Memahami emergent behavior.
- Menguji hipotesis sosial.

Potensi penggunaan: eksperimen awal sebelum implementasi engine final.

Catatan: Tidak ada kewajiban memakai framework di atas dalam produk akhir. Architect Tech harus membandingkan manfaatnya dengan biaya integrasi, kemampuan ekspor, performa, dan kebutuhan Android.

13. Arsitektur Konseptual Republik 1708

Berdasarkan penelitian yang dibahas, berikut pembagian konseptual yang perlu dievaluasi.

Layer 1 — World State

Menyimpan kondisi dunia yang menjadi Ground Truth.

Contoh:

- Ekonomi.
- Fiskal.
- Energi.
- Pangan.
- Lingkungan.
- Infrastruktur.
- Kapasitas institusi.
- Kondisi masyarakat.

Metode utama: System Dynamics dan model domain khusus.

Layer 2 — Actors and Organizations

Menyimpan agen individual dan organisasi.

Contoh:

- Presiden.
- Menteri.
- Partai.
- Oligarki.
- Aparat.
- Aktivis.
- Perusahaan.
- Rumah tangga.

Metode utama: Agent-Based Modeling dan organizational modeling.

Layer 3 — Institutions and Processes

Mengatur kewenangan, prosedur, aturan, proses, dan batas tindakan.

Contoh:

- Penganggaran.
- Regulasi.
- Tender.
- Pengawasan.
- Pelaksanaan kebijakan.
- Proses birokrasi.

Metode utama: Institutional Modeling dan Discrete-Event Simulation.

Layer 4 — Epistemic and Information

Mengatur bagaimana informasi diamati, dipercaya, disebarkan, dan dilaporkan.

Contoh:

- Observasi.
- Belief.
- Claim.
- Bias.
- Keterlambatan.
- Verifikasi.
- Jalur pelaporan.

Metode utama: Information Modeling dan epistemic state management.

Layer 5 — Artifact Generation

Menghasilkan representasi informasi yang diterima pemain.

Contoh:

- Koran.
- Memo.
- Laporan.
- Notulen.
- Survei.
- Surat warga.
- Transkrip.
- Dokumen kebijakan.

Metode utama: template-based generation dan optional LLM-assisted generation.

Layer 6 — Player Interface

Menyajikan dunia melalui pengalaman Presiden.

Contoh:

- Meja kerja.
- Sekretariat.
- Ruang rapat.
- Arsip.
- Media.
- Komunikasi.

Lapisan ini tidak boleh memiliki akses langsung ke Ground Truth yang seharusnya tersembunyi.

Pembagian ini merupakan model konseptual. Architect Tech boleh mengubah batas modul, tetapi harus mempertahankan pemisahan tanggung jawab dan batas pengetahuan yang menjadi prinsip desain.

14. Vertical Slice Penelitian

Sebelum mengembangkan seluruh sistem negara, bangun satu prototipe penelitian yang dapat menguji apakah paradigma hybrid ini benar-benar bekerja.

Skenario: Krisis Impor Migas

Durasi: 90 hari simulasi.

Aktor awal:

- Presiden.
- Menteri ESDM.
- Menteri Keuangan.
- Menteri terkait.
- Perusahaan energi.
- Aktor bisnis.
- Aktivis atau masyarakat sipil.
- Tiga rumah tangga dengan karakteristik ekonomi berbeda.

Subsistem:

- Pasokan energi.
- Harga energi.
- Fiskal dan subsidi.
- Distribusi.
- Kondisi rumah tangga.
- Informasi dan media.
- Proses kebijakan.

Pengalaman pemain:

- Menerima laporan yang tidak selalu konsisten.
- Membandingkan sumber.
- Meminta klarifikasi.
- Memanggil pejabat.
- Mengambil keputusan.
- Melihat proses kebijakan.
- Mengamati konsekuensi langsung dan tertunda.

Kriteria keberhasilan

Vertical Slice dinyatakan berhasil apabila:

1. Dunia dapat berjalan tanpa keputusan Presiden.
2. Agen memiliki kepentingan yang berbeda.
3. Institusi membatasi tindakan agen.
4. Keputusan dapat menghasilkan konsekuensi kausal.
5. Perubahan makro memengaruhi kondisi agen.
6. Informasi yang diterima Presiden tidak identik dengan Ground Truth.
7. Sumber informasi memiliki keterbatasan dan kepentingan.
8. Artefak berasal dari keadaan simulasi yang nyata.
9. Simulasi dapat direproduksi menggunakan seed yang sama.
10. Simulasi dapat berjalan dalam durasi panjang tanpa kerusakan state.

Vertical Slice bukan miniatur seluruh game. Tujuannya membuktikan bahwa fondasi model dapat bekerja sebelum kompleksitas ditambah.

15. Instruksi untuk Technical Architect

Dokumen ini harus dibaca bersama seluruh dokumen kanonik Republik 1708.

Technical Architect diminta melakukan pekerjaan berikut.

15.1 Literature Review

Evaluasi referensi penelitian berdasarkan relevansi terhadap:

- Autonomous agents.
- Institutional modeling.
- Hybrid simulation.
- System dynamics.
- Information propagation.
- Memory and planning.
- Simulation validation.

Jangan menganggap seluruh penelitian cocok diterapkan secara langsung.

Jelaskan bagian yang relevan, keterbatasan, dan kemungkinan adaptasinya.

15.2 Architecture Evaluation

Bandingkan pendekatan implementasi:

- Custom TypeScript simulation engine.
- Python-based simulation engine.
- Framework ABM yang sudah tersedia.
- Hybrid implementation.
- Alternatif lainnya jika memiliki alasan kuat.

Evaluasi berdasarkan:

- Determinisme.
- Reproducibility.
- Performa.
- Kemampuan pengujian headless.
- Kebutuhan Android.
- Portabilitas.
- Kemudahan kontribusi.
- Kompleksitas integrasi.
- Pemeliharaan jangka panjang.

Jangan memilih teknologi hanya berdasarkan popularitas.

15.3 Model Decomposition

Petakan sistem Republik 1708 ke paradigma simulasi yang sesuai.

Untuk setiap subsistem, jelaskan:

- Apa yang disimulasikan?
- Apa unit terkecil yang relevan?
- Apakah membutuhkan agen individual?
- Apakah lebih tepat menggunakan stok dan aliran?
- Apakah membutuhkan event queue?
- Apakah memiliki hubungan dengan subsistem lain?
- Bagaimana data dan state disimpan?

15.4 Formal Specification

Identifikasi spesifikasi yang masih kurang.

Minimal:

- Agent Model Specification.
- Institutional Model Specification.
- Causal Model Specification.
- Simulation Scheduling Specification.
- Information and Epistemic Model Specification.
- Data Schema Specification.
- Validation and Experiment Specification.
- Vertical Slice Specification.

Gunakan ODD Protocol sebagai referensi dokumentasi model simulasi.

15.5 Research Prototype

Rancang prototipe headless yang dapat membuktikan pendekatan hybrid.

Utamakan simulasi krisis impor migas selama 90 hari.

Belum perlu membuat UI Android lengkap.

15.6 Decision Record

Setiap keputusan arsitektur harus menjelaskan:

- Masalah yang hendak diselesaikan.
- Alternatif yang dipertimbangkan.
- Bukti atau penelitian pendukung.
- Alasan pemilihan.
- Risiko.
- Konsekuensi jangka panjang.
- Hal yang masih belum diketahui.

Jangan mengubah prinsip desain inti secara diam-diam. Perubahan material harus dikembalikan sebagai usulan keputusan desain.

16. Prinsip yang Tidak Boleh Hilang

Dalam pengembangan teknis, pertahankan prinsip berikut:

1. Dunia tidak berpusat pada pemain.
2. Aktor memiliki kepentingan dan keterbatasan sendiri.
3. Institusi memiliki aturan dan kapasitas.
4. Kondisi makro memengaruhi aktor, dan aktor memengaruhi kondisi makro.
5. Informasi yang diketahui pemain tidak sama dengan Ground Truth.
6. Dokumen merupakan hasil proses informasi dalam dunia simulasi.
7. Konsekuensi dapat tertunda dan tidak selalu mudah diprediksi.
8. LLM bukan sumber kebenaran simulasi.
9. Simulasi harus dapat diuji dan direproduksi.
10. Kompleksitas model harus sebanding dengan fenomena yang ingin dihasilkan.

Prinsip pemodelan: Jangan membuat agen individual jika fenomena yang hendak ditampilkan dapat dihasilkan secara lebih tepat oleh model rumah tangga, organisasi, pasar, institusi, atau variabel agregat.

Prinsip teknis: Jangan mengorbankan konsistensi simulasi demi variasi narasi.

Prinsip pengalaman: Pemain harus memahami dunia melalui informasi yang tersedia baginya, bukan melalui akses istimewa ke seluruh keadaan mesin.

17. Daftar Referensi Utama

Penelitian| Relevansi
Macy & Willer (2002), From Factors to Actors| Fondasi computational sociology dan ABM
Ghorbani et al. (2013), MAIA| Pemodelan institusi dan interaksi sosial
Nguyen et al. (2024), Hybrid System Dynamics and Agent-Based Simulation| Penggabungan SD dan ABM
Park et al. (2023), Generative Agents| Memory, reflection, dan planning agen
Grimm et al. (2006), ODD Protocol| Standar dokumentasi ABM
Grimm et al. (2020), ODD Second Update| Replikasi, kejelasan, dan validitas struktural

Tautan:

1. Macy & Willer (2002): https://doi.org/10.1146/annurev.soc.28.110601.141117
2. MAIA (2013): https://doi.org/10.18564/jasss.2166
3. Hybrid Simulation (2024): https://doi.org/10.1016/j.ejor.2024.01.027
4. Generative Agents (2023): https://arxiv.org/abs/2304.03442
5. ODD Protocol (2006): https://doi.org/10.1016/j.ecolmodel.2006.04.023
6. ODD Protocol Update (2020): https://doi.org/10.18564/jasss.4259

---

Penutup

Republik 1708 tidak harus mensimulasikan setiap manusia secara individual untuk menghasilkan dunia yang terasa hidup.

Yang harus dibangun adalah hubungan antara individu, organisasi, institusi, ekonomi, lingkungan, informasi, dan waktu.

Perilaku negara harus muncul dari interaksi sistem-sistem tersebut, bukan hanya dari rangkaian event yang ditulis sebelumnya.

Penelitian yang ada memberikan landasan untuk membangun sistem semacam itu. Tugas pengembangan Republik 1708 adalah memilih, menggabungkan, menyederhanakan, dan menguji pendekatan tersebut sesuai dengan kebutuhan permainan.

Tujuan akhirnya bukan membuat NPC yang pandai berbicara tentang negara, melainkan membangun dunia yang memiliki mekanisme sehingga negara dapat terus bergerak, bahkan ketika Presiden tidak mengetahui apa yang sedang terjadi.