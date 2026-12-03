# Sesi Pemaparan: Bank Tanya Jawab (Q&A)

Daftar pertanyaan potensial dari kelompok lain beserta jawaban singkat dan detail pendukung dari artikel.

---

**1. Kenapa keamanan tradisional seperti *firewall* saja dianggap tidak cukup lagi?**
* **Jawaban Singkat:** Karena pendekatan tradisional fokus pada keamanan perimeter (*firewall* dan pengawasan dasar) yang sifatnya statis dan reaktif—baru bertindak setelah insiden terjadi. Di era Industri 4.0, serangan seperti *man-in-the-middle*, DoS, dan DDoS pada perangkat IoT jauh lebih dinamis, sehingga butuh pemantauan *real-time* dan pembaruan otomatis yang dimiliki *cloud*.

**2. Apa bedanya peran *Blockchain* dan *AI* saat digabungkan di sistem *cloud*?**
* **Jawaban Singkat:** **Blockchain** menjaga integritas dan akses lewat pencatatan permanen terdesentralisasi dan *smart contract* agar data tidak bisa dimanipulasi diam-diam. Sementara **AI** memantau lalu lintas data secara *real-time*, mengenali pola anomali, memprediksi risiko, dan memicu respons mitigasi otomatis sebelum serangan membesar.

**3. Apa maksud *Edge/Fog Computing* dan kenapa penting untuk IoT?**
* **Jawaban Singkat:** *Edge* atau *fog computing* memproses data di *node* yang lebih dekat dengan perangkat sumber (*end-user*), bukan langsung mengirim seluruh data mentah ke pusat *cloud* yang jauh. Hasilnya, latensi (waktu tunda) berkurang drastis dan risiko data disadap saat proses transmisi ikut turun.

**4. Bagaimana *cloud* menjaga privasi data pelanggan pada sistem *Big Data*?**
* **Jawaban Singkat:** Melalui enkripsi berlapis, kontrol akses *granular* (pembatasan akses sangat terperinci), segmentasi atau pemisahan penyimpanan data sensitif, serta autentikasi multifaktor untuk menekan risiko *phishing* dan pencurian data.

**5. Apakah ada contoh nyata penerapan standar keamanan seperti ISO 27001 di jurnal ini?**
* **Jawaban Singkat:** Ada. Jurnal ini mengutip studi di **KOMINFO Kabupaten Malang** yang menerapkan **ISO 27001:2013**. Standar tersebut membantu membangun sistem manajemen keamanan informasi yang terstruktur melalui penilaian risiko aset, kebijakan, prosedur operasional ketat, dan kontrol akses.

**6. Kenapa UMKM atau perusahaan kecil sering kesulitan menerapkan standar keamanan *cloud*?**
* **Jawaban Singkat:** Karena keterbatasan sumber daya teknis dan biaya, kompleksitas teknologi *cloud*, kurangnya keahlian IT/OT dan kesadaran pekerja, serta beban daya komputasi dan pengelolaan kunci untuk algoritma enkripsi berat seperti **AES256** dan **MD5**.

**7. Apa yang dimaksud model *Zero Trust* dan apa tantangannya?**
* **Jawaban Singkat:** *Zero Trust* adalah strategi pengelolaan akses tanpa mengandalkan batas perimeter tradisional, melainkan pendekatan holistik berbasis data yang terperinci. Tantangannya terletak pada pengelolaan identitas dan otentikasi di lingkungan *cloud* yang sangat terdistribusi dan dinamis.

**8. Bagaimana cara peneliti menyaring 298 artikel menjadi 30 artikel?**
* **Jawaban Singkat:** Menggunakan pedoman **PRISMA** dan alat bantu *Harzing's Publish or Perish* + *Mendeley* untuk artikel tahun 2020–2024. Dari 298 artikel awal (Google Scholar 100, Crossref 100, Scopus 98), duplikat dan artikel di luar cakupan disaring lewat evaluasi judul/abstrak (160 disaring, 107 gugur) serta pemeriksaan teks lengkap (40 dinilai, 10 tidak relevan RQ) hingga tersisa 30 artikel.

**9. Teknologi spesifik apa yang disebut di jurnal untuk mendeteksi serangan DDoS dan intrusi jaringan?**
* **Jawaban Singkat:** Jurnal mencatat penggunaan alat **SNORT** berbasis *cloud* yang lebih efisien mendeteksi dan mencegah serangan DDoS dibanding metode tradisional, serta model deteksi intrusi *hybrid* **HIDM** (*CNN-LSTM* dengan *transfer learning*) untuk menangani volume data besar di jaringan Industri 4.0.

**10. Apa kesimpulan paling penting yang harus diingat dari penelitian ini?**
* **Jawaban Singkat:** Keamanan *cloud* di era Industri 4.0 tidak cukup mengandalkan satu alat saja. Perusahaan perlu mengintegrasikan teknologi (**Blockchain, AI, Edge Computing**), menerapkan standar (**ISO 27001, Zero Trust**), sekaligus melatih penggunanya dan menyiapkan sumber daya yang memadai.
