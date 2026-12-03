# Sesi Pemaparan: Ringkasan Terstruktur Jurnal

**Sumber:** Alkadrie, S. A., & Fitroh. (2024). *Keamanan Cloud Computing di Era Industri 4.0: Systematic Literature Review*. KONSTELASI: Konvergensi Teknologi dan Sistem Informasi, Vol. 4 No. 2, Desember 2024, hlm. 1–15.

---

## 1. Latar Belakang & Rumusan Masalah
Adopsi *cloud computing* mempercepat transformasi digital, efisiensi penyimpanan, dan kolaborasi jarak jauh. Namun, berdasarkan survei *International Data Corporation* (IDC), kekhawatiran utama pengguna adalah perlindungan data sensitif dan risiko *outsourcing* informasi ke penyedia layanan *cloud*. Untuk itu, penelitian ini merumuskan empat *Research Question* (RQ):
* **RQ1:** Bagaimana penerapan strategi keamanan *cloud computing* meningkatkan keamanan informasi di era Industri 4.0?
* **RQ2:** Bagaimana efektivitas strategi keamanan *cloud computing* dibanding pendekatan keamanan tradisional?
* **RQ3:** Bagaimana *cloud computing* mendukung keamanan data pada industri pengguna IoT dan Big Data?
* **RQ4:** Apa tantangan penerapan standar keamanan pada sistem *cloud computing* bagi perusahaan teknologi?

## 2. Metodologi (PICOC, PRISMA, & VOSviewer)
* **Kerangka PICOC:** Populasi (pengguna *cloud* di industri teknologi), Intervensi (strategi keamanan *cloud*), Perbandingan (pendekatan tradisional/lainnya), Hasil (peningkatan keamanan & mitigasi risiko), Konteks (Industri 4.0 dengan IoT, Big Data, dan AI).
* **Alur PRISMA:**
  * Pencarian menggunakan *Harzing's Publish or Perish* (PoP) dan manajemen referensi *Mendeley* untuk publikasi **2020–2024**.
  * **Identifikasi:** 298 artikel (Google Scholar = 100, Crossref = 100, Scopus = 98).
  * **Screening:** 2 duplikat + 136 alasan lain dikeluarkan sebelum screening → 160 judul & abstrak disaring → 107 tidak relevan dikeluarkan → 53 dicari teks lengkap (13 tidak tersedia).
  * **Eligibility & Include:** 40 teks lengkap dinilai → 10 tidak relevan dengan RQ → **30 artikel terpilih**.
* **Analisis Bibliometrik (VOSviewer):** Menggunakan *minimum occurrence threshold = 5* dan *binary counting*, menghasilkan 3 klaster utama:
  1. **Klaster Merah:** *Industry, IoT, Technology* (integrasi IoT dalam proses industri berbasis cloud).
  2. **Klaster Hijau:** *Security, Blockchain, Privacy* (perlindungan data & peran blockchain).
  3. **Klaster Biru:** *Data, Risk, Big Data* (tantangan pengelolaan & risiko data di cloud).

## 3. Sintesis Temuan Utama (RQ1–RQ4)

### RQ1 — Strategi Keamanan Cloud
* **Blockchain:** Pencatatan permanen terdesentralisasi tanpa pihak ketiga, kontrol akses berbasis *smart contract*, dan verifikasi identitas kuat.
* **AI & Machine Learning:** Pemantauan *real-time* perangkat IoT, deteksi anomali, prediksi risiko, serta sistem deteksi intrusi berbasis *particle swarm optimization* dan jaringan saraf probabilistik.
* **Enkripsi:** Penggunaan *Elliptic Curve Encryption* untuk otentikasi pesan yang kuat pada jaringan kompleks.
* **Tata Kelola & Pengguna:** Penerapan **ISO 27001:2013** (studi kasus di **KOMINFO Kabupaten Malang**), *framework* **Goal Question Metric (GQM)** khusus UKM, serta kepatuhan dan sikap positif pengguna akhir.

### RQ2 — Efektivitas Cloud vs. Keamanan Tradisional
* **Tradisional:** Fokus pada keamanan perimeter (*firewall* & pengawasan dasar), statis, reaktif, bergantung pada pusat data terpusat dan pemeliharaan manual.
* **Cloud Modern:** Adaptif dan *real-time*; memakai arsitektur *fog-based* (mengurangi ketergantungan pusat & latensi); autentikasi multifaktor; pembaruan otomatis; pemulihan cepat; deteksi DDoS lebih efisien dengan **SNORT**; migrasi *multi-cloud* aman dengan AI + Blockchain; serta evaluasi risiko layanan cloud dengan metode **Fuzzy DEMATEL** dan **TOPSIS**.

### RQ3 — Dukungan Cloud untuk IoT, IIoT, dan Big Data
* **Sinergi Cloud + Edge + Blockchain + AI:** *Edge computing* memproses data dekat sumbernya sehingga menurunkan latensi dan risiko intersepsi transmisi; AI memprediksi serangan di *cloud manufacturing*; Blockchain menjaga integritas sinkronisasi data antarperangkat IIoT.
* **Keamanan Tingkat Lanjut IoT:** Skema kunci publik menggunakan persamaan *Diophantine* untuk mencegah serangan *timing* dan berbasis saluran.
* **Privasi Big Data:** Enkripsi data berlapis, kontrol akses *granular*, serta pemisahan/segmentasi penyimpanan data pribadi pelanggan.

### RQ4 — Tantangan Penerapan Standar Keamanan
* **Teknis Jaringan Industri:** Tantangan interoperabilitas, latensi, dan keandalan sensor pada AIoT dan IIoT; deteksi ancaman volume besar membutuhkan model *hybrid* seperti **HIDM** (CNN-LSTM + *transfer learning*).
* **SDM & Organisasi:** Kurangnya keahlian IT/OT dan kesadaran keamanan pekerja, serta sikap/penerimaan pengguna akhir yang belum merata.
* **UMKM & Beban Komputasi:** Keterbatasan biaya dan kompleksitas cloud di UMKM; penerapan enkripsi kuat seperti **AES256** dan **MD5** membebani daya komputasi dan manajemen kunci.
* **Transisi Zero Trust:** Perubahan paradigma dari perlindungan perimeter ke *Zero Trust* menuntut pengelolaan identitas dan otentikasi yang rumit di lingkungan cloud yang terdistribusi.
