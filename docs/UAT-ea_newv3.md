# e-Aduan v3: Dokumen Ujian Penerimaan Pengguna (UAT)

> Salinan cetak rasmi (PDF A4 boleh isi) disimpan dalam folder yang sama: `uatv2eaduan.pdf` (dwibahasa BM/EN) dan `uatv2eaduan-bm.pdf` (BM sahaja). Fail ini ialah rujukan senarai kes ujian untuk rekod dan kawalan versi.

**Versi**: 2.0 (Muktamad)  
**Disediakan oleh**: Mohamad Zurairi bin Abu Hassan  
**Bahagian**: Bahagian Sistem Aplikasi (BSA), Jabatan Digital  
**Klasifikasi**: Dalaman UiTM  
**Tarikh**: 12 November 2026  
**Jumlah kes ujian**: 64 kes merentasi 10 modul (18 P1, 32 P2, 14 P3)  
**Keperluan fungsian**: 12 (FR-01 hingga FR-12)

## Sejarah Semakan

| Versi | Tarikh | Perubahan | Oleh |
|---|---|---|---|
| 1.0 | 12/10/2026 | Draf awal: 60 kes ujian merentasi 10 modul, format HTML interaktif. | M. Zurairi |
| 2.0 | 13/10/2026 | Semakan semula untuk semakan CTO: format PDF A4 boleh isi; keutamaan P1 hingga P3 dan prasyarat bagi setiap kes; matriks kebolehkesanan FR-01 hingga FR-12; kriteria keluar boleh diukur; kriteria penangguhan; klasifikasi keterukan dengan sasaran pembaikan; daftar risiko; 4 kes ujian baharu (M4-07, M4-08, M5-07, M6-07), menjadikan jumlah 64 kes; slot pengesahan CTO ditambah. | M. Zurairi |
| 2.0 (Muktamad) | 12/11/2026 | Status dimuktamadkan (bukan lagi Draf untuk Semakan). Tarikh pelaksanaan UAT dialih kepada 16 hingga 25 November 2026 (Seksyen 8.0). | M. Zurairi |

**Senarai edaran:** CTO / Pengurusan Teknikal (semakan liputan ujian dan risiko, perakuan go-live); Pemilik Sistem (BOM) (pengesahan aliran kerja dan kelulusan akhir); Penguji Perniagaan Staf, Pelajar dan Luar (pelaksanaan kes ujian); Pasukan Pembangun / IT Support (sokongan sesi, pembaikan kecacatan, ujian semula).

**Dokumen rujukan:** `CHECKLIST.md` (senarai semak keselamatan dan kesediaan keluaran); `SECURITY-HEADERS.md` (audit header keselamatan HTTP, di luar skop UAT).

---

## 1.0 Tujuan, Skop dan Pendekatan

**Tujuan:** Mengesahkan bahawa e-Aduan v3 memenuhi keperluan perniagaan sebenar, iaitu Staf, Pelajar dan Pengguna Luar boleh melaporkan kerosakan fasiliti, menyemak status dan memberi maklum balas tanpa halangan, sebelum sistem diluluskan untuk kegunaan penuh.

**Dalam skop:**

- Log masuk dan pendaftaran (Google untuk Staf/Pelajar, OTP untuk Pengguna Luar)
- Borang aduan: maklumat pelapor, lokasi, jenis kerosakan, gambar dan validasi
- Pengesahan, penghantaran aduan dan notifikasi e-mel kepada BOM
- Semakan senarai, butiran aduan dan maklum balas
- PWA (muat turun aplikasi) dan keserasian peranti
- Kawalan akses dan tamat sesi dari perspektif pengguna

**Luar skop:**

- Pemprosesan arahan kerja dalam Archibus/BOM selepas e-mel diterima
- Ujian penembusan dan audit header keselamatan terperinci (rujuk `CHECKLIST.md` dan `SECURITY-HEADERS.md`)
- Ujian prestasi dan beban (load testing)
- Fungsi pentadbir dan laporan dalaman BOM

**Pendekatan:**

1. UAT dijalankan secara manual oleh wakil pengguna sebenar (Staf, Pelajar, Pengguna Luar) dengan sokongan pegawai IT, berdasarkan 64 kes ujian dalam Seksyen 10.0.
2. Ujian dibuat pada persekitaran staging dengan data ujian. Data produksi tidak digunakan.
3. Setiap kes direkod sebagai Lulus, Gagal, Disekat atau T/B. Setiap kes Gagal wajib mempunyai rujukan kecacatan dalam Seksyen 11.0.
4. Bukti tangkapan skrin disimpan bagi setiap kes P1 dan setiap kes Gagal, dinamakan mengikut ID kes (cth. M6-02_Lulus.png).
5. Kecacatan yang telah dibaiki diuji semula menggunakan kes yang sama sebelum ditutup, dan kes P1 yang berkaitan diuji regresi.

## 2.0 Definisi dan Singkatan

| Istilah | Maksud |
|---|---|
| UAT | User Acceptance Testing: ujian penerimaan oleh wakil pengguna sebenar. |
| SIT | System Integration Testing: ujian integrasi oleh pasukan pembangun sebelum UAT. |
| BOM | Unit pengurusan fasiliti yang menerima notifikasi dan menguruskan kerja pembaikan. |
| OTP | One-Time Password: kod 6 digit, sah 10 minit, untuk mengesahkan e-mel Pengguna Luar. |
| PPF | Kategori khas staf (dp_id tertentu) yang aduannya direkod sebagai "Inisiatif PPF". |
| No. Aduan | Nombor rujukan unik aduan (wr_id) selepas disimpan ke jadual wr. |
| e-Ruang | Sistem rekod ruang/bilik UiTM; sumber data bagi pilihan "Bilik Sendiri". |
| PWA | Progressive Web App: aplikasi web yang boleh dipasang pada peranti. |
| WAF | Web Application Firewall UiTM yang menapis akses dari luar rangkaian. |
| Pengguna Luar | Kontraktor atau orang awam yang bukan staf atau pelajar UiTM. |
| FR-xx | Keperluan Fungsian yang diuji (senarai penuh dalam Seksyen 9.0). |
| P1 / P2 / P3 | Tahap keutamaan kes ujian (takrifan dalam Seksyen 6.0). |

## 3.0 Persekitaran dan Data Ujian

| Item | Butiran |
|---|---|
| URL UAT (staging) | Dimaklumkan secara bertulis oleh pasukan IT sebelum sesi bermula. |
| Build / commit diuji | Diisi oleh pembangun sebelum sesi pertama. |
| Pangkalan data | Pangkalan data staging sahaja; tiada data produksi. |
| Pelayar desktop | Google Chrome dan Microsoft Edge, versi terkini. |
| Pelayar mudah alih | Chrome (Android) dan Safari (iOS); wajib untuk Modul 5 dan 9. |
| Peranti minimum | 1 desktop/komputer riba, 1 telefon Android, 1 iPhone. |

> **Perhatian:** WAF UiTM menyekat sebahagian akses dari luar rangkaian. Sahkan akses ke URL UAT bagi setiap penguji (terutama Pengguna Luar) sekurang-kurangnya sehari sebelum sesi.

**Akaun dan data ujian:**

| # | Akaun / Data | Untuk Kes |
|---|---|---|
| 1 | Akaun Google staf UiTM dengan 1 bilik berdaftar di e-Ruang | M1-01, M2-01, M3-01 |
| 2 | Akaun Google staf UiTM dengan lebih 1 bilik berdaftar | M3-02 |
| 3 | Akaun staf PPF (dp_id A0140 atau N00020) | M6-04 |
| 4 | Akaun Google pelajar UiTM | M1-02, M2-02, M3-03 |
| 5 | E-mel yang belum berdaftar sebagai Pengguna Luar | M1-04, M1-07, M1-08 |
| 6 | E-mel yang berdaftar dengan 1 akaun Pengguna Luar | M1-06, M2-03 |
| 7 | E-mel data lama yang dikaitkan dengan lebih 1 No. K/P | M1-09 |
| 8 | No. K/P yang sudah berdaftar di bawah e-mel lain | M1-11 |
| 9 | Akses peti e-mel BOM/fasiliti | M4-07, M4-08, M6-03, M6-07 |
| 10 | Akaun dengan lebih 10 aduan dan aduan berstatus Permohonan, Dalam Tindakan dan Siap | M7-02, M7-03, M8-01 hingga M8-04 |
| 11 | Aduan sedia ada dengan type_req kosong atau null | M7-07 |
| 12 | Fail ujian: JPG/PNG bawah 5MB, gambar melebihi 5MB, fail bukan gambar | M5-01 hingga M5-07 |
| 13 | Bangunan, blok, ruang dan kategori infra luar bangunan bagi setiap kampus diuji | M3-04, M3-05 |

**Peraturan data:** setiap aduan ujian dimulakan dengan perkataan "UAT" dalam ruangan Keterangan Kerosakan supaya BOM boleh mengenal pasti dan mengabaikannya, dan pembangun boleh membersihkannya selepas UAT.

## 4.0 Peranan dan Tanggungjawab

| Peranan | Tanggungjawab |
|---|---|
| Penyelaras UAT | M. Zurairi: menyelaras jadual, mengumpul keputusan, mengurus log kecacatan, melapor dan menutup isu. |
| Penguji Perniagaan: Staf | Staf UiTM yang dilantik; menguji alur pelapor Staf. |
| Penguji Perniagaan: Pelajar | Pelajar UiTM yang dilantik; menguji alur pelapor Pelajar. |
| Penguji Perniagaan: Luar | Individu luar/kontraktor yang dilantik; menguji pendaftaran dan aduan Pengguna Luar. |
| Pembangun / IT Support (peranan "IT") | Hadir semasa sesi; melaksanakan kes berperanan IT (semakan pangkalan data/konfigurasi); membaiki kecacatan. |
| CTO / Pengurusan Teknikal | Menyemak kecukupan liputan ujian dan risiko teknikal; memperakukan keputusan go-live. |
| Pemilik Sistem / BOM | Mengesahkan notifikasi dan aliran kerja; memberi kelulusan akhir. |

## 5.0 Kriteria Kemasukan, Keluar dan Penangguhan

**Kriteria kemasukan:**

1. Build calon keluaran telah dideploy ke staging dan nombor build/commit direkod dalam Seksyen 3.0.
2. Tiada kecacatan Kritikal atau Major yang masih terbuka daripada ujian pembangun/SIT.
3. Semua akaun dan data ujian dalam Seksyen 3.0 telah disediakan.
4. Semua penguji telah menerima taklimat dan dokumen ini, dan akses ke URL UAT telah disahkan.

**Kriteria keluar (kesediaan go-live):**

1. 100% daripada 64 kes ujian dilaksanakan; setiap kes bertanda Lulus, Gagal, Disekat atau T/B (T/B wajib berjustifikasi).
2. 100% kes P1 (18 kes) Lulus.
3. Sekurang-kurangnya 90% kes P2 (32 kes) Lulus; setiap kes P2 yang Gagal mempunyai jalan penyelesaian sementara yang dipersetujui Pemilik Sistem.
4. Sifar kecacatan Kritikal dan sifar kecacatan Major yang masih terbuka.
5. Setiap kecacatan Minor/Kosmetik yang terbuka didokumenkan dengan pemilik dan tarikh sasaran pembaikan.
6. Seksyen 12.0 (Ringkasan) dan 13.0 (Pengesahan) lengkap ditandatangani.

**Kriteria penangguhan dan penyambungan:**

1. UAT ditangguhkan jika persekitaran UAT tidak tersedia melebihi 4 jam bekerja.
2. UAT ditangguhkan jika log masuk gagal bagi mana-mana jenis pengguna, atau satu kecacatan Kritikal menyekat lebih 20% kes.
3. UAT disambung selepas build pembaikan dideploy dan ujian asap (M1-01, M1-04, M4-06, M6-02) Lulus.

## 6.0 Klasifikasi Keutamaan, Status dan Keterukan

**Keutamaan kes ujian:**

| Tahap | Maksud | Ambang Keluar | Kes |
|---|---|---|---|
| P1 (Kritikal) | Fungsi teras; kegagalan menghalang pengguna membuat atau menyemak aduan, atau mendedahkan data. | 100% Lulus | 18 |
| P2 (Tinggi) | Fungsi penting atau validasi; ada jalan penyelesaian sementara. | 90% atau lebih Lulus | 32 |
| P3 (Sederhana) | Kosmetik, label atau kemudahan; tidak menjejaskan aliran utama. | Boleh ditangguh dengan pelan | 14 |

**Status pelaksanaan:**

| Status | Maksud |
|---|---|
| Lulus | Keputusan sebenar sepadan sepenuhnya dengan keputusan dijangka. |
| Gagal | Keputusan sebenar tidak sepadan. Rujukan kecacatan (D-xx) wajib diisi. |
| Disekat | Kes tidak dapat dilaksanakan kerana kebergantungan, data atau persekitaran. |
| T/B | Tidak berkenaan bagi kitaran ini. Justifikasi wajib dicatat. |

**Keterukan kecacatan dan sasaran pembaikan:**

| Keterukan | Maksud | Sasaran Pembaikan |
|---|---|---|
| Kritikal | Sistem tidak boleh digunakan, data rosak atau terdedah; tiada jalan penyelesaian sementara. | 1 hari bekerja; ujian semula wajib |
| Major | Fungsi utama gagal tetapi ada jalan penyelesaian sementara. | 3 hari bekerja |
| Minor | Isu kecil yang tidak menghalang kerja. | Sebelum go-live atau keluaran berikutnya |
| Kosmetik | Isu visual, ejaan atau label sahaja. | Keluaran berikutnya |

Sasaran pembaikan ialah cadangan dan disahkan oleh Pemilik Sistem semasa taklimat UAT.

## 7.0 Risiko dan Mitigasi

| ID | Risiko | Impak | Mitigasi |
|---|---|---|---|
| R1 | WAF UiTM menyekat akses dari luar rangkaian; penguji Pengguna Luar tidak dapat menguji. | Tinggi | Uji dari rangkaian UiTM atau VPN; sahkan akses setiap penguji sehari sebelum sesi. |
| R2 | E-mel OTP atau notifikasi lewat atau masuk ke folder Spam; M1-04 dan M6-03 Disekat. | Tinggi | Uji dengan e-mel uitm.edu.my dan Gmail; semak folder Spam; rekod masa penerimaan. |
| R3 | Data e-Ruang staf ujian tidak lengkap; M3-01 dan M3-02 tidak dapat diuji. | Sederhana | Kenal pasti akaun staf dengan 1 bilik dan lebih 1 bilik sebelum sesi (Seksyen 3.0). |
| R4 | Aduan ujian mencemari data atau laporan sebenar dan menghantar e-mel kepada BOM. | Sederhana | Guna staging sahaja; awalan "UAT" pada setiap aduan; pembersihan data selepas UAT direkod oleh pembangun. |
| R5 | Data lama (e-mel dengan lebih 1 No. K/P) tiada di staging; M1-09 Disekat. | Rendah | Sediakan rekod data lama ujian di staging sebelum sesi. |
| R6 | iOS Safari tidak memaparkan gesaan pemasangan PWA automatik. | Rendah | Laksanakan M9-02 pada Android; rekod pemasangan iOS melalui "Add to Home Screen" sebagai pemerhatian. |

## 8.0 Jadual UAT

| Aktiviti | Tarikh Cadangan | Tarikh Sebenar | Selesai |
|---|---|---|---|
| Persediaan akaun, data ujian dan akses | Sebelum 16 Nov 2026 |  | ☐ |
| Taklimat dan edaran dokumen UAT | 16 Nov 2026 |  | ☐ |
| Sesi UAT: Modul 1 hingga 5 | 17–18 Nov 2026 |  | ☐ |
| Sesi UAT: Modul 6 hingga 10 | 19–20 Nov 2026 |  | ☐ |
| Pembaikan, ujian semula dan penutupan kecacatan | 23–24 Nov 2026 |  | ☐ |
| Pengesahan dan tandatangan akhir | 25 Nov 2026 |  | ☐ |

Tarikh cadangan disahkan oleh Penyelaras UAT sebelum edaran rasmi.

## 9.0 Matriks Kebolehkesanan dan Liputan

| FR | Keperluan | Kes Ujian | P1 | P2 | P3 |
|---|---|---|---|---|---|
| FR-01 | Pengesahan Staf & Pelajar melalui akaun Google UiTM | M1-01, M1-02, M1-03 | 2 | 0 | 1 |
| FR-02 | Pengesahan Pengguna Luar melalui OTP e-mel | M1-04, M1-05, M1-06, M1-09, M1-10 | 2 | 3 | 0 |
| FR-03 | Pendaftaran Pengguna Luar baharu | M1-07, M1-08, M1-11 | 2 | 1 | 0 |
| FR-04 | Maklumat pelapor diisi secara automatik | M2-01, M2-02, M2-03 | 0 | 3 | 0 |
| FR-05 | Pemilihan & validasi lokasi kerosakan (dalam/luar bangunan, peta) | M3-01, M3-02, M3-03, M3-04, M3-05, M3-06, M3-07, M3-08, M4-03, M4-04, M4-05 | 2 | 8 | 1 |
| FR-06 | Pengelasan jenis kerosakan & validasi borang | M4-01, M4-02, M4-06, M4-07, M4-08 | 2 | 2 | 1 |
| FR-07 | Muat naik gambar kerosakan | M5-01, M5-02, M5-03, M5-04, M5-05, M5-06, M5-07 | 0 | 5 | 2 |
| FR-08 | Pengesahan, penghantaran aduan & notifikasi BOM | M6-01, M6-02, M6-03, M6-04, M6-05, M6-06, M6-07 | 3 | 3 | 1 |
| FR-09 | Semakan senarai & butiran aduan | M7-01, M7-02, M7-03, M7-04, M7-05, M7-07, M7-08 | 1 | 2 | 4 |
| FR-10 | Maklum balas selepas kerja siap | M8-01, M8-02, M8-03, M8-04 | 0 | 3 | 1 |
| FR-11 | PWA & keserasian peranti | M9-01, M9-02, M9-03, M9-04, M9-05 | 1 | 1 | 3 |
| FR-12 | Kawalan akses & pengurusan sesi | M7-06, M10-01, M10-02, M10-03 | 3 | 1 | 0 |
| | **Jumlah** | **64 kes** | **18** | **32** | **14** |

## 10.0 Kes Ujian

**Cara mengisi:** tanda satu petak keputusan bagi setiap kes. Jika Gagal, isi rujukan kecacatan (cth. D-01) dan rekod butirannya dalam Seksyen 11.0. Salinan boleh isi (PDF) disediakan untuk pengisian digital atau cetakan.

### Modul 1: Log Masuk & Pendaftaran Pengguna

11 kes (P1: 6, P2: 4, P3: 1)

| ID | Senario | Kep. | Peranan | FR | Prasyarat | Langkah Ujian | Keputusan Dijangka | Keputusan |
|---|---|---|---|---|---|---|---|---|
| M1-01 | Log masuk Staf UiTM melalui Google | P1 | Staf | FR-01 | Akaun Google staf UiTM yang sah; pelayar belum log masuk ke e-Aduan. | Buka URL UAT. Di bawah label "Staf & Pelajar", klik butang Google dan log masuk dengan akaun Google staf. | Log masuk berjaya; pengguna dibawa terus ke borang aduan dengan sesi staf aktif. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M1-02 | Log masuk Pelajar UiTM melalui Google | P1 | Pelajar | FR-01 | Akaun Google pelajar UiTM yang sah. | Di bawah label "Staf & Pelajar", klik butang Google dan log masuk dengan akaun Google pelajar. | Log masuk berjaya; sistem mengenal pasti pengguna sebagai pelajar dan membuka borang aduan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M1-03 | Label log masuk memaparkan "Staf & Pelajar" | P3 | Semua | FR-01 | Skrin log masuk dibuka. | Semak teks label di atas butang log masuk Google. | Label memaparkan "Staf & Pelajar" dengan tepat (bukan "Staf & Student"). | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M1-04 | Mohon kod OTP sebagai Pengguna Luar | P1 | Pengguna Luar | FR-02 | Alamat e-mel sah yang boleh diakses oleh penguji. | Klik "Pengguna Luar", masukkan alamat e-mel, kemudian klik hantar. | Makluman "kod 6-digit telah dihantar" dipaparkan; e-mel OTP diterima dalam masa 5 minit dan sah selama 10 minit. Jika e-mel masuk ke folder Spam, catat dalam ruangan Keputusan Sebenar. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M1-05 | Mohon OTP dengan format e-mel tidak sah | P2 | Pengguna Luar | FR-02 | Skrin Pengguna Luar dibuka. | Masukkan teks yang bukan format e-mel (cth. "abc123"), kemudian klik hantar. | Ralat "Sila masukkan alamat e-mel yang sah." dipaparkan; tiada e-mel OTP dihantar. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M1-06 | Sahkan OTP: e-mel berdaftar dengan 1 akaun | P1 | Pengguna Luar | FR-02 | E-mel yang berdaftar dengan tepat 1 akaun Pengguna Luar; kod OTP baharu telah diterima. | Masukkan kod 6-digit yang diterima, kemudian klik sahkan. | Pengesahan berjaya; pengguna log masuk terus ke borang aduan tanpa skrin tambahan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M1-07 | Sahkan OTP: e-mel belum berdaftar | P1 | Pengguna Luar | FR-03 | E-mel yang tiada sebarang rekod Pengguna Luar; kod OTP baharu telah diterima. | Masukkan kod 6-digit yang sah, kemudian klik sahkan. | Skrin "Pendaftaran Pengguna Baru" dipaparkan dengan ruangan Nama Penuh, No. Kad Pengenalan/Pasport dan No. Telefon. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M1-08 | Lengkapkan pendaftaran Pengguna Luar baharu | P1 | Pengguna Luar | FR-03 | Skrin "Pendaftaran Pengguna Baru" dipaparkan (selepas M1-07). | Isi Nama Penuh (maks. 100 aksara), No. K/P/Pasport (6 hingga 20 aksara alfanumerik, sempang dibenarkan) dan No. Telefon (pilihan), kemudian klik "Daftar & Teruskan". | Rekod pengguna baharu disimpan dan dikaitkan dengan e-mel yang disahkan; pengguna log masuk terus ke borang aduan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M1-09 | Sahkan OTP: e-mel dikaitkan dengan lebih 1 akaun | P2 | Pengguna Luar | FR-02 | E-mel data lama yang dikaitkan dengan lebih daripada satu No. K/P; kod OTP baharu telah diterima. | Masukkan kod 6-digit yang sah. Pada skrin "Pilih Akaun", pilih satu akaun. | Senarai nama dan No. K/P bertopeng (cth. ********6093) dipaparkan; akaun yang dipilih berjaya log masuk. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M1-10 | Kod OTP salah atau tamat tempoh | P2 | Pengguna Luar | FR-02 | Kod OTP telah dimohon. | (a) Masukkan kod yang salah. (b) Ulang dengan kod yang sah selepas lebih 10 minit. | Kedua-dua percubaan ditolak dengan mesej ralat; pilihan "Hantar Semula" tersedia untuk memohon kod baharu. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M1-11 | Daftar dengan No. K/P yang sudah wujud pada e-mel lain | P2 | Pengguna Luar | FR-03 | No. K/P ujian yang sudah berdaftar di bawah e-mel lain. | Pada skrin pendaftaran baharu, masukkan No. K/P tersebut, kemudian klik "Daftar & Teruskan". | Ralat "No. K/P ini telah berdaftar dengan e-mel lain. Sila log masuk menggunakan e-mel berdaftar, atau hubungi pentadbir e-Aduan." dipaparkan; pendaftaran disekat. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |

### Modul 2: Borang Aduan: Maklumat Pelapor

3 kes (P1: 0, P2: 3, P3: 0)

| ID | Senario | Kep. | Peranan | FR | Prasyarat | Langkah Ujian | Keputusan Dijangka | Keputusan |
|---|---|---|---|---|---|---|---|---|
| M2-01 | Maklumat pelapor Staf diisi automatik | P2 | Staf | FR-04 | Log masuk sebagai Staf (M1-01). | Semak seksyen "1.0 Maklumat Pelapor" pada borang aduan. | Nama, jawatan, jabatan, no. bilik/pejabat, no. telefon dan e-mel staf dipaparkan dengan tepat sebagai ruangan baca sahaja. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M2-02 | Maklumat pelapor Pelajar diisi automatik | P2 | Pelajar | FR-04 | Log masuk sebagai Pelajar (M1-02). | Semak seksyen "1.0 Maklumat Pelapor" pada borang aduan. | Nama, No. Matrik, fakulti dan kampus pelajar dipaparkan dengan tepat. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M2-03 | Maklumat pelapor Pengguna Luar diisi automatik | P2 | Pengguna Luar | FR-04 | Log masuk sebagai Pengguna Luar (M1-06 atau M1-08). | Semak seksyen "1.0 Maklumat Pelapor" pada borang aduan. | Nama, No. K/P dan no. telefon yang didaftarkan dipaparkan dengan tepat. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |

### Modul 3: Borang Aduan: Lokasi Kerosakan

8 kes (P1: 2, P2: 5, P3: 1)

| ID | Senario | Kep. | Peranan | FR | Prasyarat | Langkah Ujian | Keputusan Dijangka | Keputusan |
|---|---|---|---|---|---|---|---|---|
| M3-01 | Pilih "Bilik Sendiri": staf dengan 1 bilik berdaftar | P2 | Staf | FR-05 | Staf dengan tepat 1 bilik berdaftar di e-Ruang. | Pada seksyen "2.0 Lokasi dan Jenis Kerosakan", pilih "Bilik Sendiri". | Lokasi penuh (negeri, kampus, bangunan, blok, aras, ruang) terisi automatik tanpa pilihan tambahan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M3-02 | Pilih "Bilik Sendiri": staf dengan lebih 1 bilik berdaftar | P2 | Staf | FR-05 | Staf dengan lebih daripada 1 bilik berdaftar di e-Ruang. | Pilih "Bilik Sendiri", klik "Pilih Bilik Sendiri", kemudian pilih satu bilik daripada popup. | Popup menyenaraikan semua bilik berdaftar; lokasi pada borang dikemas kini mengikut bilik yang dipilih. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M3-03 | "Bilik Sendiri" tiada untuk Pelajar dan Pengguna Luar | P2 | Pelajar / Luar | FR-05 | Log masuk sebagai Pelajar atau Pengguna Luar. | Semak pilihan dalam seksyen "2.0 Lokasi dan Jenis Kerosakan". | Hanya "Lokasi Lain" tersedia; "Bilik Sendiri" tidak dipaparkan langsung. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M3-04 | Lokasi Lain, Dalam Bangunan: dropdown berjenjang | P1 | Semua | FR-05 | Borang aduan dibuka; data bangunan, blok dan ruang wujud bagi kampus ujian. | Pilih "Lokasi Lain" > "Dalam Bangunan", kemudian pilih mengikut turutan: Negeri > Kampus > Bangunan > Blok > Aras > Ruang. | Setiap dropdown hanya aktif dan terisi selepas dropdown sebelumnya dipilih; tiada ralat atau senarai kosong tanpa sebab. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M3-05 | Lokasi Lain, Luar Bangunan: kategori infra berjenjang | P1 | Semua | FR-05 | Kategori infra luar bangunan wujud bagi kampus ujian. | Pilih "Lokasi Lain" > "Luar Bangunan", kemudian pilih mengikut turutan: Negeri > Kampus > Bangunan > Blok > Kategori Infra > Sub Kategori Infra. | Dropdown kategori dan sub-kategori infra terisi dan berjenjang dengan betul, sama seperti alur dalam bangunan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M3-06 | Peta Leaflet dipaparkan penuh dan boleh ditanda | P2 | Semua | FR-05 | "Luar Bangunan" telah dipilih (M3-05). | Semak peta pada borang, kemudian klik satu titik pada peta. | Jubin peta dan penanda dipaparkan penuh tanpa bertabur atau pecah; koordinat terisi automatik mengikut titik yang diklik. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M3-07 | Seret penanda pada peta | P3 | Semua | FR-05 | Penanda telah ditetapkan pada peta (M3-06). | Seret penanda ke titik lain pada peta. | Koordinat dikemas kini automatik mengikut kedudukan baharu penanda. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M3-08 | Ruangan "Keterangan Lokasi" adalah wajib | P2 | Semua | FR-05 | Lokasi telah dipilih; ruangan "Keterangan Lokasi" dibiarkan kosong. | Klik butang untuk ke langkah seterusnya. | Borang tidak diteruskan; mesej ralat dipaparkan pada ruangan "Keterangan Lokasi". | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |

### Modul 4: Borang Aduan: Jenis Kerosakan & Validasi

8 kes (P1: 2, P2: 5, P3: 1)

| ID | Senario | Kep. | Peranan | FR | Prasyarat | Langkah Ujian | Keputusan Dijangka | Keputusan |
|---|---|---|---|---|---|---|---|---|
| M4-01 | Dropdown Seksyen > Elemen > Masalah berjenjang | P1 | Semua | FR-06 | Lokasi kerosakan telah dipilih. | Pilih Seksyen dan semak dropdown Elemen; pilih Elemen dan semak dropdown Masalah. | Elemen dan Masalah hanya terisi selepas pilihan sebelumnya dibuat, dengan senarai yang relevan mengikut kampus/infra yang dipilih. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M4-02 | Ruangan "Keterangan Kerosakan" adalah wajib | P2 | Semua | FR-06 | Semua ruangan lain lengkap; "Keterangan Kerosakan" dibiarkan kosong. | Klik butang hantar atau seterusnya. | Borang tidak diteruskan; mesej ralat dipaparkan pada ruangan tersebut. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M4-03 | Validasi: Lokasi Kerosakan belum dipilih | P2 | Semua | FR-05 | Borang aduan dibuka tanpa sebarang pilihan lokasi. | Tanpa memilih "Bilik Sendiri" atau "Lokasi Lain", klik hantar. | Ralat "Sila pilih Lokasi Kerosakan (Bilik Sendiri / Lokasi Lain)" dipaparkan; borang tidak dihantar. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M4-04 | Validasi: jenis infrastruktur belum dipilih | P2 | Semua | FR-05 | "Lokasi Lain" dipilih. | Tanpa memilih "Dalam Bangunan" atau "Luar Bangunan", klik hantar. | Ralat "Sila pilih jenis infrastruktur (Dalam Bangunan / Luar Bangunan)" dipaparkan; borang tidak dihantar. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M4-05 | Validasi: Luar Bangunan tanpa penanda peta | P2 | Semua | FR-05 | "Luar Bangunan" dipilih dan semua dropdown lengkap; peta belum ditanda. | Klik hantar tanpa menanda sebarang titik pada peta. | Borang disekat sehingga lokasi ditanda pada peta. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M4-06 | Borang lengkap diteruskan ke skrin pengesahan | P1 | Semua | FR-06 | Semua ruangan wajib (lokasi, jenis kerosakan, keterangan) diisi dengan data yang sah. | Klik butang seterusnya. | Pengguna dibawa ke skrin "Pengesahan Maklumat" (Langkah 2) tanpa ralat validasi. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M4-07 | Input berbentuk kod dipaparkan sebagai teks biasa **(baharu)** | P2 | Semua | FR-06 | Borang aduan dibuka. | Dalam "Keterangan Kerosakan", taip: `UAT <script>alert(1)</script> paip bocor`. Hantar aduan, kemudian buka butiran aduan tersebut. | Tiada popup atau skrip dijalankan; teks dipaparkan sama seperti ditaip pada skrin pengesahan, butiran aduan dan e-mel BOM. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M4-08 | Aksara khas disimpan dan dipaparkan dengan betul **(baharu)** | P3 | Semua | FR-06 | Borang aduan dibuka. | Dalam "Keterangan Kerosakan", taip: UAT Bilik 2.1 – siling "bocor" & retak 50% (café, naïve). Hantar, kemudian buka butiran aduan. | Semua aksara dipaparkan sama seperti asal, tanpa "?" atau aksara rosak, pada butiran aduan dan e-mel BOM. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |

### Modul 5: Muat Naik Gambar Kerosakan

7 kes (P1: 0, P2: 5, P3: 2)

| ID | Senario | Kep. | Peranan | FR | Prasyarat | Langkah Ujian | Keputusan Dijangka | Keputusan |
|---|---|---|---|---|---|---|---|---|
| M5-01 | Muat naik gambar melalui Kamera | P2 | Semua | FR-07 | Peranti mudah alih berkamera; kebenaran kamera diberikan kepada pelayar. | Pada seksyen "3.0 Gambar Kerosakan", klik "Kamera" pada slot 1 dan ambil gambar. | Gambar dipaparkan sebagai pratonton dalam slot 1. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M5-02 | Muat naik gambar melalui Galeri | P2 | Semua | FR-07 | Sekurang-kurangnya satu gambar JPG/PNG bersaiz bawah 5MB dalam galeri peranti. | Klik "Galeri" pada slot 2 dan pilih satu gambar. | Gambar dipaparkan sebagai pratonton dalam slot 2. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M5-03 | Had maksimum 3 gambar dikuatkuasakan | P3 | Semua | FR-07 | Tiga gambar ujian tersedia. | Muat naik satu gambar pada slot 1, 2 dan 3. | Tiada slot ke-4 disediakan; sistem menerima maksimum 3 gambar bagi setiap aduan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M5-04 | Had saiz fail 5MB setiap gambar dikuatkuasakan | P2 | Semua | FR-07 | Satu fail gambar bersaiz lebih 5MB disediakan. | Cuba muat naik fail gambar tersebut. | Muat naik ditolak dengan mesej ralat yang jelas; gambar tidak disimpan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M5-05 | Buang gambar yang telah dimuat naik | P3 | Semua | FR-07 | Sekurang-kurangnya satu slot mengandungi gambar. | Klik ikon pangkah (X) pada slot tersebut. | Slot kembali kosong dan boleh digunakan semula untuk gambar baharu. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M5-06 | Gambar kekal selepas aduan dihantar | P2 | Semua | FR-07 | Satu hingga tiga gambar ujian tersedia. | Muat naik 1 hingga 3 gambar, lengkapkan borang, kemudian hantar aduan. | Gambar yang sama dipaparkan pada skrin pengesahan (Langkah 2) dan pada butiran aduan selepas disimpan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M5-07 | Fail bukan gambar ditolak **(baharu)** | P2 | Semua | FR-07 | Fail bukan gambar disediakan (cth. .pdf, .docx, atau fail .exe yang dinamakan semula kepada .jpg). | Melalui "Galeri" atau pemilih fail, cuba muat naik fail tersebut. | Muat naik ditolak dengan mesej ralat; fail tidak disimpan ke pelayan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |

### Modul 6: Pengesahan & Penghantaran Aduan

7 kes (P1: 3, P2: 3, P3: 1)

| ID | Senario | Kep. | Peranan | FR | Prasyarat | Langkah Ujian | Keputusan Dijangka | Keputusan |
|---|---|---|---|---|---|---|---|---|
| M6-01 | Skrin pengesahan memaparkan maklumat dengan tepat | P1 | Semua | FR-08 | Borang lengkap telah diteruskan ke Langkah 2 (M4-06). | Semak skrin "Pengesahan Maklumat" sepenuhnya. | Maklumat Pelapor, Lokasi Kerosakan dan Jenis Kerosakan sama tepat seperti yang diisi; tiada percanggahan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M6-02 | Hantar aduan dan jana No. Aduan | P1 | Semua | FR-08 | Skrin "Pengesahan Maklumat" dipaparkan. | Klik butang "Hantar". | Aduan disimpan; skrin kejayaan memaparkan No. Aduan yang dijana. Catat No. Aduan ini untuk M6-03 dan Modul 7. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M6-03 | E-mel notifikasi BOM diterima dengan lengkap | P1 | IT / BOM | FR-08 | No. Aduan daripada M6-02; akses ke peti e-mel BOM/fasiliti. | Semak peti e-mel BOM/fasiliti yang berkaitan. | E-mel diterima dalam masa 5 minit dan mengandungi No. Aduan, lokasi, jenis kerosakan dan maklumat pelapor yang tepat. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M6-04 | Staf PPF dikategorikan sebagai "Inisiatif PPF" | P2 | IT | FR-08 | Akaun staf dengan dp_id PPF (cth. A0140 atau N00020). | Log masuk sebagai staf PPF, hantar satu aduan, kemudian semak rekod aduan. | Aduan direkod dengan kategori pelapor "Inisiatif PPF", bukan "Staf UiTM". | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M6-05 | Kategori pelapor direkod mengikut jenis pengguna | P2 | IT | FR-08 | Akaun Staf biasa, Pelajar dan Pengguna Luar. | Hantar satu aduan bagi setiap jenis pengguna, kemudian semak kategori pelapor setiap rekod. | Setiap aduan direkod dengan kategori yang sepadan: Staf UiTM, Pelajar atau Pengguna Luar. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M6-06 | Butang "Aduan Baru" dan "Semak Aduan" berfungsi | P3 | Semua | FR-08 | Skrin kejayaan dipaparkan selepas M6-02. | Klik "Aduan Baru". Ulang penghantaran, kemudian klik "Semak Aduan". | "Aduan Baru" membuka borang aduan kosong; "Semak Aduan" membuka senarai aduan pengguna. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M6-07 | Klik "Hantar" berulang tidak menghasilkan aduan berganda **(baharu)** | P2 | Semua | FR-08 | Skrin "Pengesahan Maklumat" dipaparkan. | Klik butang "Hantar" 2 hingga 3 kali dengan pantas, kemudian buka "Semak Aduan". | Hanya satu aduan dan satu No. Aduan dijana; tiada rekod atau e-mel BOM berganda. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |

### Modul 7: Semakan Senarai & Butiran Aduan

8 kes (P1: 2, P2: 2, P3: 4)

| ID | Senario | Kep. | Peranan | FR | Prasyarat | Langkah Ujian | Keputusan Dijangka | Keputusan |
|---|---|---|---|---|---|---|---|---|
| M7-01 | Senarai hanya memaparkan aduan milik sendiri | P1 | Semua | FR-09 | Sekurang-kurangnya 2 pengguna ujian telah menghantar aduan. | Log masuk dan buka halaman "Semak Aduan". | Hanya aduan milik pengguna semasa dipaparkan; tiada aduan pengguna lain kelihatan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M7-02 | Penomboran muka surat senarai aduan | P3 | IT | FR-09 | Akaun ujian dengan lebih 10 aduan. | Buka "Semak Aduan", pergi ke muka surat 2, kemudian kembali ke muka surat 1. | 10 rekod dipaparkan setiap muka surat; navigasi antara muka surat berfungsi dengan betul. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M7-03 | Status aduan memaparkan label dan warna yang betul | P2 | IT | FR-09 | Aduan ujian dengan status berbeza: Permohonan, Dalam Tindakan, Siap. | Semak lencana status bagi setiap aduan dalam senarai. | Label dan warna lencana sepadan dengan status sebenar setiap aduan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M7-04 | Lajur "Medium" memaparkan label yang betul | P3 | Semua | FR-09 | Aduan yang dihantar secara dalam talian (M6-02). | Semak lajur "Medium" bagi aduan tersebut. | Label medium betul (cth. "Online") mengikut cara aduan dihantar. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M7-05 | Klik No. Aduan membuka butiran yang tepat | P2 | Semua | FR-09 | No. Aduan daripada M6-02 kelihatan dalam senarai. | Klik No. Aduan tersebut. | Skrin butiran memaparkan maklumat penuh dan tepat bagi aduan yang diklik. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M7-06 | Aduan pengguna lain tidak boleh diakses melalui URL | P1 | IT | FR-12 | No. Aduan milik pengguna lain diketahui. | Pada halaman butiran aduan, tukar nombor rujukan dalam URL kepada No. Aduan pengguna lain. | Akses disekat atau "Aduan Tidak Dijumpai" dipaparkan; tiada data pengguna lain terdedah. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M7-07 | Kategori pengadu yang kosong memaparkan "-" | P3 | IT | FR-09 | Aduan sedia ada dengan medan type_req kosong atau null. | Buka butiran aduan tersebut. | Ruangan Kategori Pengadu memaparkan "-", bukan nilai lalai "Staf UiTM". | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M7-08 | Lokasi luar bangunan memaparkan kategori infra | P3 | Semua | FR-09 | Aduan dengan lokasi Luar Bangunan (cth. daripada M3-05). | Buka butiran aduan tersebut. | Kategori dan sub-kategori infra dipaparkan sebagai lokasi, bukan nama blok, aras atau ruang. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |

### Modul 8: Maklum Balas Selepas Kerja Siap

4 kes (P1: 0, P2: 3, P3: 1)

| ID | Senario | Kep. | Peranan | FR | Prasyarat | Langkah Ujian | Keputusan Dijangka | Keputusan |
|---|---|---|---|---|---|---|---|---|
| M8-01 | Butang "Maklumbalas" hanya muncul apabila layak | P2 | Semua | FR-10 | Satu aduan berstatus SIAP tanpa maklum balas, dan aduan lain berstatus bukan SIAP. | Semak senarai aduan. | Butang "Maklumbalas" hanya dipaparkan pada aduan SIAP yang belum dinilai. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M8-02 | Hantar maklum balas "Memuaskan" | P2 | Semua | FR-10 | Aduan SIAP yang layak (M8-01). | Klik "Maklumbalas", pilih "Memuaskan", kemudian klik hantar. | Maklum balas disimpan; senarai terus memaparkan ikon dan teks "Memuaskan" (bukan butang lagi). | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M8-03 | Hantar maklum balas "Tidak Memuaskan" | P2 | Semua | FR-10 | Satu lagi aduan SIAP yang belum dinilai. | Klik "Maklumbalas", pilih "Tidak Memuaskan", kemudian klik hantar. | Maklum balas disimpan; senarai terus memaparkan ikon dan teks "Tidak Memuaskan". | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M8-04 | Validasi menghalang penghantaran tanpa pilihan | P3 | Semua | FR-10 | Aduan SIAP yang layak. | Buka popup "Maklumbalas", kemudian klik hantar tanpa membuat pilihan. | Penghantaran disekat sehingga satu pilihan ditanda. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |

### Modul 9: PWA & Keserasian Peranti

5 kes (P1: 1, P2: 1, P3: 3)

| ID | Senario | Kep. | Peranan | FR | Prasyarat | Langkah Ujian | Keputusan Dijangka | Keputusan |
|---|---|---|---|---|---|---|---|---|
| M9-01 | Label "Muat Turun e-Aduan" dipaparkan dengan betul | P3 | Semua | FR-11 | Skrin log masuk dibuka. | Semak seksyen muat turun aplikasi di bawah pilihan log masuk. | Pembahagi seksyen memaparkan "Muat Turun Aplikasi" dan butang memaparkan "Muat Turun e-Aduan" (bukan "Pasang"). | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M9-02 | Pemasangan PWA berfungsi | P2 | IT | FR-11 | Chrome pada Android (atau pelayar lain yang menyokong pemasangan PWA). | Klik "Muat Turun e-Aduan" dan sahkan pemasangan. | Gesaan pemasangan dipaparkan; aplikasi berjaya dipasang selepas disahkan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M9-03 | Ikon dan nama aplikasi betul selepas dipasang | P3 | IT | FR-11 | PWA telah dipasang (M9-02). | Buka aplikasi daripada ikon pada skrin utama peranti. | Ikon dan nama "e-Aduan" betul; aplikasi dibuka tanpa ralat. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M9-04 | Sistem responsif pada skrin telefon pintar | P1 | Semua | FR-11 | Telefon pintar Android (Chrome) dan iPhone (Safari), lebar skrin bawah 768px. | Lengkapkan satu aduan penuh daripada log masuk hingga hantar pada setiap peranti. | Semua borang, dropdown dan peta boleh digunakan sepenuhnya; tiada elemen terpotong, bertindih atau skrol mendatar. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M9-05 | Sistem responsif pada tablet dan desktop | P3 | IT | FR-11 | Tablet dan komputer desktop/riba. | Buka setiap halaman utama sistem pada kedua-dua peranti. | Susun atur kemas, konsisten dan mudah dibaca pada semua lebar skrin. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |

### Modul 10: Kawalan Akses & Sesi

3 kes (P1: 2, P2: 1, P3: 0)

| ID | Senario | Kep. | Peranan | FR | Prasyarat | Langkah Ujian | Keputusan Dijangka | Keputusan |
|---|---|---|---|---|---|---|---|---|
| M10-01 | Sesi tamat tempoh selepas 2 jam tidak aktif | P2 | IT | FR-12 | Pengguna telah log masuk dan dibiarkan tidak aktif lebih 2 jam. | Cuba hantar borang aduan. | Pengguna dilog keluar dan dibawa ke skrin log masuk dengan makluman sesi tamat tempoh, bukan ralat tanpa penjelasan. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M10-02 | Akses terus tanpa log masuk disekat | P1 | IT | FR-12 | Pelayar tanpa sesi aktif (mod inkognito). | Taip URL halaman dalaman (cth. borang aduan) terus pada pelayar. | Akses disekat; pengguna diarahkan semula ke skrin log masuk. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |
| M10-03 | Log keluar menamatkan sesi sepenuhnya | P1 | Semua | FR-12 | Pengguna telah log masuk. | Log keluar, kemudian tekan butang "Back" pelayar atau buka semula halaman dalaman. | Halaman dalaman tidak boleh diakses tanpa log masuk semula; sesi lama tidak lagi sah. | ☐ Lulus ☐ Gagal ☐ Disekat ☐ T/B |

## 11.0 Log Kecacatan

| Rujukan | Kes | Keterangan Isu | Keterukan | Status | Pemilik | Tarikh |
|---|---|---|---|---|---|---|
| D-01 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-02 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-03 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-04 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-05 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-06 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-07 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-08 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-09 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-10 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-11 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |
| D-12 |  |  | ☐ Kritikal ☐ Major ☐ Minor ☐ Kosmetik | ☐ Baru ☐ Tindakan ☐ Selesai ☐ Ditolak |  |  |

Keterukan ditakrif dalam Seksyen 6.0. "Tindakan" = Dalam Tindakan; "Baru" = New; "Selesai" = Resolved; "Ditolak" = Rejected.

## 12.0 Ringkasan Keputusan UAT

| Modul | Kes | Lulus | Gagal | Disekat | T/B |
|---|---|---|---|---|---|
| 1. Log Masuk & Pendaftaran Pengguna | 11 |  |  |  |  |
| 2. Borang Aduan: Maklumat Pelapor | 3 |  |  |  |  |
| 3. Borang Aduan: Lokasi Kerosakan | 8 |  |  |  |  |
| 4. Borang Aduan: Jenis Kerosakan & Validasi | 8 |  |  |  |  |
| 5. Muat Naik Gambar Kerosakan | 7 |  |  |  |  |
| 6. Pengesahan & Penghantaran Aduan | 7 |  |  |  |  |
| 7. Semakan Senarai & Butiran Aduan | 8 |  |  |  |  |
| 8. Maklum Balas Selepas Kerja Siap | 4 |  |  |  |  |
| 9. PWA & Keserasian Peranti | 5 |  |  |  |  |
| 10. Kawalan Akses & Sesi | 3 |  |  |  |  |
| **Jumlah** | **64** |  |  |  |  |
| **Kes P1 sahaja** | **18** |  |  |  |  |
| **Kes P2 sahaja** | **32** |  |  |  |  |

**Semakan kriteria keluar:**

| Kriteria | Dipenuhi? |
|---|---|
| 100% kes dilaksanakan | ☐ Ya ☐ Tidak |
| 100% kes P1 Lulus (18 kes) | ☐ Ya ☐ Tidak |
| 90% atau lebih kes P2 Lulus (32 kes) | ☐ Ya ☐ Tidak |
| Sifar kecacatan Kritikal/Major terbuka | ☐ Ya ☐ Tidak |
| Kecacatan Minor/Kosmetik terbuka berpemilik dan bertarikh | ☐ Ya ☐ Tidak |

**Isu Kritikal / Major:**

**Cadangan / catatan:**

**Keputusan akhir (tandakan satu):**

☐ Lulus Sepenuhnya     ☐ Lulus Bersyarat     ☐ Gagal, Ulang Uji

"Lulus Bersyarat" hanya sah jika syarat, pemilik dan tarikh pembaikan dicatat dalam ruangan Cadangan di atas.

## 13.0 Pengesahan dan Kelulusan

Dengan menandatangani, pihak berikut mengesahkan bahawa UAT telah dilaksanakan seperti dalam dokumen ini dan keputusan dalam Seksyen 12.0 adalah tepat.

| Peranan | Nama | Jawatan | Tarikh | Tandatangan |
|---|---|---|---|---|
| Disediakan oleh (Penyelaras UAT) | Mohamad Zurairi bin Abu Hassan |  |  |  |
| Disahkan oleh (Pegawai IT / Pembangun) |  |  |  |  |
| Disahkan oleh (Wakil Pengguna: Staf) |  |  |  |  |
| Disahkan oleh (Wakil Pengguna: Pelajar) |  |  |  |  |
| Disahkan oleh (Wakil Pengguna: Luar) |  |  |  |  |
| Disemak oleh (CTO / Pengurusan Teknikal) |  |  |  |  |
| Diluluskan oleh (Pemilik Sistem / BOM) |  |  |  |  |
