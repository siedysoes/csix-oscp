# Lingkup, Otorisasi & Etika

> **Sumber belajar independen dan tidak resmi.** OSCP, OSCP+, PEN-200, OffSec, Kali, dan nama kredensial maupun produk lainnya adalah merek dagang milik pemiliknya. Situs CSIX OSCP tidak berafiliasi dengan OffSec, tidak memuat materi kursus resmi, bocoran soal, maupun reproduksi lab. Halaman kursus OffSec ditinjau **27 Nov 2026** dan menampilkan OSCP serta OSCP+; format, masa berlaku, dan kebijakan dapat berubah, jadi verifikasi di [halaman resmi](https://www.offsec.com/courses/pen-200/) sebelum mengambil keputusan. Artikel ini tidak menyatakan durasi ujian, jumlah soal, nilai lulus, harga, aturan ulang, angka CPE, atau bobot domain sebagai fakta permanen.

> **Batas aman.** Setiap aktivitas yang dibahas di sini mengandaikan laboratorium milik sendiri, *range* yang memang disediakan untuk latihan, atau sistem yang tercakup dalam **izin tertulis eksplisit**. Fokusnya adalah proses, pertimbangan, bukti, privasi, dan pertahanan — bukan perintah, *payload*, langkah eksploitasi, resep eskalasi hak, teknik penghindaran deteksi, prosedur pivoting, atau weaponisasi. Kredensial tidak pernah menciptakan kewenangan atas sistem orang lain. Ini edukasi, **bukan nasihat hukum**, keuangan, pajak, atau regulasi.

---

## Tujuan pembelajaran

Setelah mempelajari artikel ini, pembaca seharusnya mampu:

1. Membedakan **otorisasi** dari percakapan, jabatan, kepemilikan akun, dan sertifikasi, serta menunjukkan siapa yang sah memberi izin atas sebuah aset.
2. Menyusun pernyataan lingkup yang memuat inklusi tepat, eksklusi eksplisit, jendela waktu, batas kedalaman, dan kontak bernama.
3. Mengklasifikasikan sebuah aset ke dalam kategori **di dalam**, **di luar**, atau **abu-abu**, lalu menentukan tindakan yang benar untuk masing-masing.
4. Menjelaskan isi *Rules of Engagement* (RoE) dan merumuskan syarat berhenti yang dapat diamati, bukan sekadar "gunakan penilaian".
5. Mengenali kepemilikan pihak ketiga pada hosting bersama, cloud tenant, penyedia terkelola, dan domain lanjutan, lalu menjeda kerja bila kepemilikan belum terbukti.
6. Menerapkan minimisasi data, penyuntingan identitas, retensi, dan rantai penjagaan bukti tanpa melanggar kesepakapan.
7. Mengungkap benturan kepentingan, bekerja dalam batas kompetensi, dan mengambil langkah yang benar ketika izin terasa meragukan.
8. Mencatat keputusan, perubahan lingkup, dan peristiwa henti sehingga orang lain dapat mengauditnya kemudian.

Bila poin 1, 3, dan 8 belum bisa dilakukan, pengetahuan teknis Anda mungkin sudah luas, tetapi Anda belum siap menjalankan engagement yang bertanggung jawab. Yang mengubah keahlian menjadi layanan profesional adalah **artefak keputusan** yang ditulis sebelum pekerjaan dimulai.

---

## Mengapa otorisasi adalah fondasi, bukan formalitas

Penetration test yang baik bukan perburuan tangkapan layar. Ia adalah **latihan berbatas waktu, berizin, dan menghasilkan bukti**. Nilainya terletak pada keputusan yang memungkinkan: perbaikan mana yang didahulukan, kontrol mana yang bekerja, dan bagaimana organisasi merespons di bawah tekanan yang realistis. Tanpa izin yang jelas, satu temuan sekali pun membawa cacat yang tidak bisa diperbaiki oleh laporan seindah apa pun.

Anggapan bahwa dokumen hanya "birokrasi yang memperlambat kerja" perlu dibalik. Dokumen itulah yang memaksa organisasi menyebut asetnya dengan presisi, menunjuk manusia yang berwenang, dan mengakui bahwa sebagian infrastruktur tidak sepenuhnya berada di bawah kendalinya. Organisasi yang tidak mampu mendaftar asetnya dengan rapi biasanya juga tidak mampu melindunginya dengan rapi.

Setiap artefak perencanaan sebaiknya menjawab pertanyaan yang bisa diaudit. Jika sebuah dokumen tidak mampu menjawab salah satu baris berikut, dokumen itu belum selesai.

| Artefak otorisasi | Pertanyaan yang harus dijawab | Tanda bahwa jawabannya lengkap |
|---|---|---|
| Permintaan awal tertulis | Apa kebutuhan bisnisnya, dan siapa yang meminta? | Ada referensi tiket atau surel berisi tanggal dan nama pengirim |
| Pernyataan lingkup | Aset mana yang boleh disentuh, dan mana yang tidak? | Inklusi dan eksklusi disebut dengan identitas yang dapat dibedakan |
| Bukti kewenangan penandatangan | Mengapa orang itu berhak mengizinkan pengujian atas aset tersebut? | Peran, dasar kepemilikan, dan salinan tanda tangan tersimpan |
| RoE | Bagaimana, kapan, dan dengan batas apa pekerjaan dijalankan? | Jendela, kategori teknik, kontak, dan aturan data tertulis |
| Daftar kontak | Siapa yang dihubungi bila terjadi hal di luar dugaan? | Kontak utama, teknis, darurat, dan wakilnya disebut nama |
| Matriks pihak ketiga | Siapa pemilik tiap lapisan yang disentuh pengujian? | Kontrak, catatan layanan, atau konfirmasi tertulis tersedia |
| Rencana penanganan data | Data apa yang boleh dikumpulkan, disimpan di mana, dan kapan dihapus? | Kelas data, lokasi, akses, retensi, dan tanggal penghapusan jelas |
| Catatan perubahan | Siapa yang menyetujui perubahan lingkup atau jadwal? | Permintaan, keputusan, dan dokumen yang diperbarui tertaut |
| Catatan penutupan | Apa yang selesai, apa yang belum, dan bagaimana bukti ditangani? | Retes, status item, dan konfirmasi tertulis kedua belah pihak |

Kata paling berbahaya di fase ini adalah **"sekalian"**. "Sekalian cek situsnya", "sekalian lihat subdomainnya", atau "sekalian tanya stafnya" terdengar kooperatif, tetapi setiap kalimat itu melompati satu atau lebih baris dalam tabel. Kreativitas seharusnya hidup pada analisis dan komunikasi, bukan pada perluasan pagar tanpa catatan.

---

## Rantai kewenangan: siapa yang boleh mengizinkan

**Otorisasi** adalah izin tertulis, spesifik, dan berbatas waktu untuk melakukan aktivitas tertentu atas aset tertentu, yang diberikan oleh orang yang memang berwenang memberikannya. **RoE** mengatur pelaksanaannya. **Kendali perubahan** adalah prosedur tertulis untuk mengubah keduanya. Ketiganya tidak boleh saling menggantikan.

Yang **bukan** otorisasi: anggukan dalam rapat, pesan suara yang antusias, jabatan yang terdengar senior, tiket dukungan internal, akun administrator yang diberikan kepada Anda, sertifikasi penetration testing, kontrak vendor yang tidak menyebut pengujian, aturan program *bug bounty* yang berbeda konteksnya, serta desakan karena proyek hampir terlewat. Nama domain dan logo pada halaman web juga bukan bukti kepemilikan.

Sebelum menerima izin, ajukan tiga pertanyaan kewenangan: **apakah orang itu memiliki tanggung jawab atas asetnya, apakah ia berhak memutuskan pengujian pada jendela itu, dan apakah ia yang akan menanggung akibat bila layanan terganggu?** Jawaban "ya" pada pertanyaan pertama saja tidak cukup. Izin sebaiknya melekat pada peran dan aset, bukan pada satu nama orang; bila penandatangan berpindah, penggantinya perlu mengonfirmasi ulang. Persetujuan untuk laboratorium tidak otomatis berlaku untuk produksi, dan persetujuan untuk satu engagement tidak otomatis berlaku untuk engagement berikutnya.

| Pihak | Yang dapat diizinkan | Yang tidak dapat disetujui sendiri | Bukti yang perlu disimpan |
|---|---|---|---|
| Pemilik sistem atau pemilik proses bisnis | Pengujian atas sistem dan data yang menjadi tanggung jawabnya | Tenant mitra, alamat bersama, sistem di luar mandatnya | Pernyataan lingkup bertanda tangan dan identitas aset |
| Pimpinan keamanan | Kebijakan, jendela uji, dan tim penguji yang disetujui | Hak atas data pihak lain hanya dengan keputusannya sendiri | Referensi kebijakan dan penetapan bernama |
| Legal atau pengadaan | Klausul kontrak, NDA, dan pembagian tanggung jawab | Batas teknik serta kepemilikan target | Perjanjian tertulis dan *change order* |
| Penyedia cloud atau SaaS | Aktivitas pada platform sesuai syarat yang dipublikasikan | Data tenant pelanggan di luar syarat tersebut | Syarat platform dan konfirmasi tertulis |
| Induk usaha | Sistem anak usaha yang memang berada di bawah kendalinya | Pihak ketiga independen atau layanan yang dioperasikan pihak luar | Catatan delegasi atau bukti penguasaan |
| Individu atas laboratorium sendiri | Perangkat dan akun pribadinya sendiri | Sistem produksi tempat kerja atau perangkat orang lain | Lingkup laboratorium yang ditulis sendiri |

Dua jebakan muncul berulang. **Akses teknis bukan kewenangan**: administrator dapat memberi akun tanpa memberi izin, sementara penandatangan mungkin tidak menguasai platform tempat sistem berjalan. **Subdelegasi harus terlihat**: pesan yang diteruskan bukan persetujuan asli. Minta aslinya atau pengulangan yang jelas, lalu catat nama wakil dan tanggalnya.

Ketika izin meragukan, jawaban yang benar bukan "mungkin", melainkan **"belum"**. Ucapkan kalimat yang tidak meninggalkan keraguan: *"Saya siap melanjutkan setelah ada izin tertulis dari pihak yang berwenang atas sistem ini."* Tawarkan alternatif aman — laboratorium, lingkungan panggung, atau lingkup yang dipersempit — dan simpan permintaan serta balasan Anda. Menjeda bukan menolak kerja; menjeda adalah cara menjaga kepercayaan yang jauh lebih lama daripada satu temuan dramatis.

---

## Lingkup: menggambar pagar sebelum melangkah

**Lingkup** adalah daftar tepat aset, lingkungan, dan batas yang boleh dinilai. Lingkup memiliki dua dimensi yang sering tertukar: **di mana** penguji boleh berada dan **seberapa jauh** ia boleh pergi. Sebuah host boleh masuk untuk pengamatan, tetapi dikecualikan dari perubahan keadaan, pengumpulan catatan, atau interaksi dengan orang. Karena itu, kalimat "semua yang terhubung" tidak pernah merupakan pernyataan lingkup yang berguna.

**Eksklusi eksplisit** adalah penyebutan aset, pihak, atau aktivitas yang dilarang disentuh, lengkap dengan identitasnya. Menulis "pihak ketiga saja" tidak cukup; sebutkan portal mitra, alamat bersama, layanan kritikal, atau penyimpanan data tertentu yang dimaksud. **Area abu-abu** bukan izin diam-diam, melainkan kondisi yang belum bisa diputuskan karena kepemilikan, identitas, atau cakupan belum terbukti. Perlakuannya selalu sama: jangan disentuh secara aktif, catat, lalu eskalasi.

| Konteks aset | Di dalam lingkup | Di luar lingkup | Abu-abu dan tindakan yang benar |
|---|---|---|---|
| Aplikasi publik milik klien | Aplikasi yang diidentifikasi tepat dan di-host sendiri | Domain lain yang kebetulan mirip | Subdomain lama: verifikasi pemilik dan lingkungan sebelum memutuskan |
| Portal mitra pada nama domain yang sama | Halaman statis milik klien yang disebut eksplisit | Portal mitra yang dioperasikan pihak lain | Jika identitas pemilik belum jelas, anggap di luar sampai ada konfirmasi |
| Layanan cloud | Tenant klien dengan ID yang disebut | Bidang kontrol dan infrastruktur penyedia | Alamat bersama: minta *origin* khusus atau panggung sebelum aktivitas |
| Lingkungan panggung | Salinan yang dinyatakan bebas data produksi | Data pelanggan sungguhan di dalam salinan | Jika kualitas data belum dibuktikan, perlakukan sebagai sensitif |
| Direktori identitas | Pengamatan konfigurasi yang disetujui | Perubahan keadaan pada layanan identitas bersama | Hubungan ke hutan lain: eskalasi ke pemilik domain tersebut |
| Karyawan dan pengguna | Tidak ada interaksi kecuali diatur tertulis | Rekayasa sosial tanpa persetujuan | Simulasi apa pun memerlukan batas persetujuan dan pelaporan agregat |
| Temuan tidak sengaja | Pengamatan minimum untuk menjelaskan jeda | Penyalinan data atau penyelidikan lanjutan | Catat kelas dan lokasi secukupnya, lalu minta petunjuk kontak privasi |

Perencanaan juga menyelaraskan tiga pembaca: insinyur yang bekerja, manajer yang menandatangani, dan tim operasional yang menerima telepon dini hari. Bila kalimatnya hanya jelas bagi pembuatnya, kalimat itu belum selesai. Perubahan di tengah jalan wajar; yang bermasalah adalah perubahan tak tercatat, sehingga tidak ada yang bisa menjawab siapa yang menyetujuinya.

---

## RoE dan syarat berhenti yang dapat diamati

Jika lingkup menjawab *apa*, **RoE** menjawab *bagaimana*. Dokumen ini memuat jendela, batas kategori teknik, identitas sumber lalu lintas penguji, aturan komunikasi, kontak darurat, penanganan bukti, pelaporan, syarat berhenti, dan siapa yang dapat menyetujui pengecualian. Tulis sebelum aktivitas pertama, lalu gunakan dokumen yang sama untuk perubahan — bukan catatan obrolan yang hilang saat ponsel dibersihkan.

Syarat berhenti yang baik bersifat **dapat diamati**. "Jika sistem terasa bermasalah" tidak dapat diamati; "jika ambang yang ditetapkan klien terlampaui menurut panel mereka" dapat diamati, karena yang menentukan ambang adalah klien, bukan penguji. Setiap kontak juga perlu wakil: orang pertama bisa berada di pesawat atau rapat panjang. Tanpa wakil, jeda berubah menjadi penantian yang menciptakan risiko baru.

| Pemicu henti | Tindakan segera | Yang diberi tahu | Yang dapat mencabut jeda | Catatan yang disimpan |
|---|---|---|---|---|
| Layanan menjadi lambat atau tidak tersedia | Hentikan aktivitas seketika | Kontak darurat bernama | Pemilik layanan, tertulis | Waktu, aktivitas, gejala, waktu kontak |
| Aset tak dikenal muncul | Jangan memeriksanya lebih lanjut | Kontak utama dan wakil eskalasi | Pemilik aset tersebut, tertulis | Identitas, cara terlihat, keputusan |
| Data pribadi tak terduga muncul | Hentikan pengumpulan, amankan yang sudah ada | Kontak privasi atau hukum | Pemilik privasi, tertulis | Kelas data, volume, lokasi, rencana penyuntingan |
| Komplain dari penyedia masuk | Jeda semua aktivitas terkait | Pimpinan engagement dan kontak hukum | Pemilik pihak ketiga **dan** klien | Isi pesan, waktu, cakupan jeda |
| Jendela berakhir | Berhenti dan serah tugas | Kontak utama | Jendela baru tertulis | Waktu akhir, hipotesis yang belum selesai |
| Batas teknik hampir dilampaui | Jangan melampaui | Pimpinan engagement | Penyetuju RoE, tertulis | Permintaan pengecualian dan keputusannya |
| Kredensial sungguhan ditemukan | Jangan pakai, jangan salin | Kontak keamanan klien | Pemilik kredensial, tertulis | Lokasi penemuan, kelas rahasia, tindakan klien |

Jeda bukan kegagalan laporan. Item yang belum selesai ditulis sebagai **belum terverifikasi**, disertai bukti seadanya dan kriteria retes, bukan dihapus dan bukan ditebak. Temuan yang diperoleh dengan melanggar RoE justru lebih bermasalah: ia membawa cacat kewenangan dan privasi yang tidak bisa diperbaiki oleh kalimat laporan yang lebih meyakinkan.

Latihan meja singkat sebelum jendela pertama sering mengungkap lebih banyak cacat komunikasi daripada puluhan halaman prosedur. Sebutkan satu pemicu, mainkan siapa menelepon siapa, dan pastikan wakil kontak benar-benar menjawab. Lima belas menit latihan adalah investasi kecil dibandingkan biaya menghentikan produksi atau menjelaskan insiden.

---

## Diagram keputusan: GO, NO-GO, dan ESCALATE

Bacalah diagram ini sebagai **peta keputusan**, bukan prosedur teknis. Setiap jawaban YA harus menghasilkan artefak; setiap jawaban TIDAK mengarah pada jeda, pertanyaan, atau perubahan tertulis. Cabang **STOP** bukan kegagalan proyek — cabang itulah yang mencegah penyimpangan menjadi insiden.

```
                       +----------------------------------+
                       | Permintaan pengujian masuk       |
                       +----------------+-----------------+
                                        |
                                        v
                       +----------------------------------+
                       | Izin tertulis sudah ada?         |
                       +----+-----------------------+-----+
                            | TIDAK                 | YA
                            v                       v
                  [ STOP: NO-GO            +----------------------------------+
                    tidak ada pekerjaan    | Penandatangan berwenang atas     |
                    aktif; minta lingkup   | aset yang dimaksud?              |
                    tertulis ]             +----+-----------------------+-----+
                                                | TIDAK                 | YA
                                                v                       v
                                        [ ESCALATE:             +----------------------------------+
                                          rantai kewenangan     | Aset + eksklusi ditulis tepat?   |
                                          belum jelas ]         +----+-----------------------+-----+
                                                                     | TIDAK                 | YA
                                                                     v                       v
                                                              [ STOP: NO-GO          +----------------------------------+
                                                                sebutkan aset       | Kepemilikan pihak ketiga       |
                                                                yang pasti ]        | terbukti?                       |
                                                                                    +----+-----------------------+-----+
                                                                                         | TIDAK                 | YA
                                                                                         v                       v
                                                                                 [ ESCALATE:             +----------------------------------+
                                                                                   minta konfirmasi      | Jendela + kontak bernama        |
                                                                                   pemilik; buang        | disepakati?                     |
                                                                                   target bila perlu ]   +----+-----------------------+-----+
                                                                                                              | TIDAK                 | YA
                                                                                                              v                       v
                                                                                                       [ STOP: NO-GO          +----------------------------------+
                                                                                                         jadwal belum        | RoE lengkap: teknik, data,      |
                                                                                                         disepakati ]        | syarat henti tertulis?           |
                                                                                                                            +----+-----------------------+-----+
                                                                                                                                 | TIDAK                 | YA
                                                                                                                                 v                       v
                                                                                                                          [ STOP: NO-GO          [ GO: mulai hanya
                                                                                                                            RoE dulu ]             pengamatan disepakati ]
                                                                                                                                                        |
                                                                                                                                                        v
                             +--------------------------------------------------------------------------------------+
                             | SAAT KERJA: aset asing / pemicu henti / jendela usai / permintaan baru masuk?       |
                             +----+--------------------+--------------------+--------------------+-----------------+
                                  | aset asing         | pemicu henti       | jendela usai       | permintaan baru
                                  v                    v                    v                    v
                           [ ESCALATE:        [ STOP: jeda +        [ STOP: tutup +     [ STOP: perubahan
                             jangan ikuti       lapor + tunggu       serah tugas ]       tertulis; ulang
                             petunjuk ]        izin lanjut ]         catatan belum        semua gerbang ]
                                  |                    |                    |                terverifikasi
                                  +---------+----------+---------+----------+
                                            v
                             +---------------------------------------------+
                             | Catat keputusan; arsipkan atau hancurkan    |
                             | bukti sesuai RoE; minta penutupan tertulis |
                             +---------------------------------------------+
```

Perhatikan bentuknya: ada enam titik STOP sebelum pekerjaan dan empat cabang STOP atau ESCALATE saat pekerjaan berjalan. Permintaan baru diperlakukan seperti permintaan awal — perubahan tertulis, lalu periksa ulang kepemilikan, jendela, kontak, dan aturan data. Membuang target yang kepemilikannya tidak bisa dibuktikan adalah **penyaringan yang bekerja**, bukan pengeculan pekerjaan.

---

## Pihak ketiga dan infrastruktur bersama

Kepemilikan harus **dibuktikan, bukan ditebak**. Nama host, alamat, sertifikat, atau tagihan tidak menjelaskan siapa yang mengoperasikan layanan di baliknya. CDN, penyedia terkelola, platform bersama, merek anak usaha, dan aplikasi SaaS masing-masing dapat menghadirkan pemilik yang tidak pernah menandatangani RoE Anda.

| Pola | Risiko bagi engagement | Sikap yang benar |
|---|---|---|
| Alamat bersama atau CDN | Aktivitas menyentuh tenant lain yang tidak setuju | Jeda; minta target khusus, panggung, atau persetujuan platform |
| Penyedia terkelola | Klien memiliki data, penyedia memiliki platform | Dapatkan sikap tertulis sebelum menyentuh bidang pengelolaan bersama |
| SaaS | Klien adalah tenant, bukan operator infrastruktur | Batasi pengujian pada konfigurasi tenant yang disetujui |
| Anak usaha atau waralaba | Merek menyembunyikan badan hukum lain | Pastikan entitas pemilik sistem dan penandatangannya |
| Program *bug bounty* publik | Aturannya berbeda dari engagement swasta | Jangan meminjam aturan program lain tanpa konfirmasi tertulis |
| Data pihak lain di sistem milik klien | Sistem masuk lingkup, tetapi catatan di dalamnya tidak | Tentukan kelas data dan larangan pengumpulan di RoE |

Buktikan kepemilikan dengan meminta kontrak atau catatan layanan, mengetahui siapa yang membayar dan mengubah konfigurasi, serta memastikan penandatangan RoE dapat mengarahkan perubahan itu. Bila jawabannya tidak mengarah ke pihak yang sama, anggap kepemilikan belum terbukti.

Status yang jujur dalam situasi ini adalah: **"terhalang oleh kepemilikan pihak ketiga — menunggu keputusan klien."** Tawarkan tiga opsi konkret: target khusus, lingkungan alternatif, atau penghapusan item dengan batasan dinyatakan di laporan. Jangan pernah mengisi celah itu dengan "cuma satu pengecekan cepat".

---

## Data, privasi, dan rantai penjagaan bukti

**Bukti bukan piala.** Kumpulkan jumlah paling kecil yang cukup menjawab pertanyaan yang disepakati, simpan di lokasi yang ditentukan, dan hapus pada tanggal yang ditentukan. **Minimisasi data** berarti mengambil hanya apa yang diperlukan. **Penyuntingan** atau *redaction* berarti membuang nama, identitas, dan catatan bebas sebelum bahan dibagikan. **Rantai penjagaan** adalah catatan siapa menangani bukti, kapan, dari mana, dan untuk hipotesis apa — sehingga peninjau dapat merekonstruksi peristiwa kemudian.

| Jenis bukti atau data | Minimum yang dibutuhkan | Penyimpanan dan akses | Retensi dan perlakuan laporan |
|---|---|---|---|
| Log pengamatan bertanda waktu | Waktu, identitas sumber, aset, aktivitas yang disepakati | Penyimpanan tersetujui; penguji dan pimpinan saja | Hingga laporan diterima, lalu sesuai RoE; lampirkan indeks yang disunting |
| Tangkapan antarmuka | Tampilan yang membuktikan pengamatan | Penyimpanan yang sama, bukan perangkat pribadi | Potong identitas; hapus sesuai tanggal retensi |
| Kutipan konfigurasi | Pengaturan spesifik, bukan ekspor penuh | Akses perlu-diketahui | Kutip baris relevan saja |
| Ekstrak log dari klien | Jendela waktu dan kolom untuk korelasi | Repositori yang disetujui klien | Sebut referensinya, bukan salinan mentah |
| Data pengguna yang tak sengaja muncul | Sebaiknya nol; bila penting, kelas minimum yang disetujui | Akses sangat terbatas dengan catatan | Retensi sependek mungkin; laporkan proses, bukan identitas |
| Kredensial atau rahasia | Idealnya tidak pernah; gunakan akun uji dari klien | Brankas yang dikendalikan klien bila terpaksa | Cabut dan hapus saat penutupan; jangan masukkan laporan |
| Draf berbantuan AI | Fakta yang sudah dibersihkan dari data pribadi | Perkakas enterprise yang disetujui, bukan akun pribadi | Tandai sebagai bantuan; verifikasi tiap klaim terhadap bukti utama |

Klasifikasi sebaiknya dilakukan sebelum pekerjaan dimulai, bukan setelah bukti tersimpan. Tanyakan lebih awal apakah lingkungan boleh memuat data produksi, apakah nama pelanggan boleh muncul, dan apakah catatan percakapan dengan staf diizinkan. Jawaban "tidak" bukan hambatan — itu menghemat waktu karena penguji tahu apa yang boleh diambil. Ketika data sensitif muncul di luar dugaan, perlakukan itu sebagai peristiwa henti, bukan kesempatan melengkapi bukti.

Retensi adalah keputusan, bukan kebiasaan. "Simpan selamanya untuk bahan belajar" bertentangan dengan minimisasi dan kebanyakan perjanjian. Sepakati tanggal penghapusan, catat siapa yang melakukannya, lalu simpan catatan pembelajaran yang sudah anonim sebagai gantinya. Bila bukti dan privasi bertabrakan, **bukti yang disunting lebih baik daripada bukti lengkap yang melanggar kesepakapan**. Bantuan AI juga tidak menghapus tanggung jawab: menempelkan bahan mentah klien ke layanan yang tidak disetujui dapat menjadi pelanggaran penanganan data.

---

## Etika, benturan kepentingan, dan batas hukum

Tema kode etik dalam pengujian keamanan umumnya mencakup kerahasiaan, kompetensi, kejujuran, pengujian berizin, penghargaan terhadap properti klien, pengungkapan benturan kepentingan, dan representasi kredensial yang akurat. Itu adalah **parafrasa tema**, bukan kutipan dari kode mana pun; bacalah teks yang berlaku serta kebijakan tempat Anda bekerja, yang dapat lebih ketat.

Terjemahan sehari-harinya sederhana. Apa yang Anda lihat tetap berada di kanal yang disepakati. Katakan terus terang bila sebuah domain di luar pengalaman Anda dan minta peninjau atau lingkup yang lebih sempit. Jangan merekayasa bukti, menaikkan inferensi menjadi fakta, atau menyembunyikan keterbatasan demi laporan yang terlihat kuat. Temuan menyangkut sistem dan kontrol, bukan menyalahkan individu; laporan yang mengundang perbaikan lebih berguna daripada laporan yang mempermalukan tim pertahanan.

**Benturan kepentingan** adalah hubungan — kepemilikan, hubungan keluarga, jabatan paralel, atau kepentingan finansial — yang dapat memengaruhi penilaian. Ungkapkan sebelum engagement dan setiap kali keadaan berubah. Contohnya: Anda diminta menilai penyedia yang sedang Anda rekomendasikan kepada klien lain, atau mantan rekan kerja Anda memiliki andalannya. Mengungkap bukan mengakui kesalahan; menyembunyikannya yang berisiko. Bila benturan itu tidak dapat dikelola, serahkan pekerjaan, bukan melanjutkannya.

Hukum berbeda antarwilayah, sering kali juga di dalam satu wilayah. Aturan mengenai akses komputer, intersepsi, privasi dan data pribadi, sektor tertentu, ketenagakerjaan, infrastruktur kritikal, pemberitahuan insiden, dan transfer data lintas batas dapat muncul sekaligus. Identifikasi **yurisdiksi** penguji, klien, sistem, penyedia, dan subjek data; tulis dalam lingkup; lalu minta tim hukum dan privasi klien meninjau. Izin tertulis itu perlu, tetapi tidak selalu cukup, dan tidak membatalkan undang-undang atau syarat platform. Bila ragu, persempit atau jeda. Hanya penasihat hukum lokal berkualifikasi yang dapat menyatakan apa yang sah di wilayah Anda — artikel ini tidak memberi nasihat hukum.

---

## Tiga studi kasus fiktif

Ketiga kisah berikut sengaja dibuat-buat, tidak memuat teknik apa pun, dan memakai kerangka keputusan yang sama di bawah tekanan berbeda.

### Kasus 1 — Izin hanya lewat lisan

**Konteks.** Seorang manajer regional di perusahaan pelatihan fiktif berkata, "Situs kami, coba lihat malam ini." Kontrak masih dirancang, tidak ada tanda tangan, dan target mencakup antarmuka administrasi yang dipakai staf. Manajer itu menjanjikan laporan dalam enam hari.

**Kendala.** Ia dapat menjelaskan kebutuhan bisnis, tetapi tidak dapat menunjukkan bahwa ia menguasai layanan hosting. Pimpinan keamanan sedang cuti. Lingkungan produksi tidak boleh berubah dan kontak darurat belum ditunjuk.

**Keputusan.** Penguji tidak melakukan aktivitas apa pun. Ia mengirim draf lingkup satu halaman, daftar pengecualian, jendela usulan, larangan perubahan keadaan, dan permintaan tanda tangan dari pemilik layanan. Status proyek ditulis *terhalang — menunggu kewenangan tertulis*. Ia menawarkan salinan laboratorium yang bisa dimulai segera dan menyimpan permintaan serta balasannya dalam satu berkas.

**Pelajaran.** Antusiasme bukan kewenangan, dan kecepatan bukan pengganti tanda tangan. Langkah profesional bukan memutus hubungan, melainkan mencantumkan secara presisi apa yang masih kurang sambil menawarkan jalan aman. Menulis draf lebih dulu mengubah penghalang menjadi langkah berikutnya yang konkret.

### Kasus 2 — Sistem yang ternyata di luar lingkup

**Konteks.** Sebuah engagement mencakup aplikasi internal dan satu host pendukung. Saat mencocokkan daftar aset, penguji melihat antarmuka pengelolaan yang melayani unit usaha lain. Nama hostnya mirip, tetapi tidak ada dalam pernyataan lingkup.

**Kendala.** Sponsor menyarankan, "Itu masih satu epistem, sekalian saja." Tim unit lain tidak pernah diminta menyetujui pengujian. Informasi yang terlihat cukup untuk mengenali antarmuka, tetapi bukan untuk menilai keamanannya.

**Keputusan.** Penguji menghentikan pemeriksaan terhadap antarmuka itu, menandainya sebagai **di luar lingkup**, dan menulis identitas secukupnya untuk menjelaskan penghentian. Ia tidak menyalin data lanjutan. Kontak utama menerima pertanyaan tertulis: apakah unit pemiliknya bersedia memberi izin terpisah, atau apakah item dihapus dengan batasan tercatat di laporan.

**Pelajaran.** Kemiripan nama bukan identitas, dan "sekalian" bukan kendali perubahan. Eksklusi yang awalnya kabur menjadi jelas hanya ketika ditulis dengan identitas. Item yang dihapus bukan kegagalan; ketiadaan catatan tentang penghapusan itulah yang gagal.

### Kasus 3 — Target di hosting pihak ketiga

**Konteks.** Klien fiktif meminta penilaian portal pelanggan. Nama publiknya mengarah ke alamat bersama pada platform cloud. Klien menguasai tenant aplikasinya, tetapi bukan tepi bersama di depannya.

**Kendala.** Syarat platform berlaku. Lalu lintas dan data organisasi lain lewat lapisan yang sama. RoE menyebut pengamatan hanya-baca atas tenant klien, tetapi tidak menyebut infrastruktur bersama. Saat pengamatan muncul fragmen yang jelas milik tenant lain.

**Keputusan.** Penguji menjeda aktivitas pada lapisan bersama dan mencatat kejadian sebagai *kontak pihak ketiga — tidak diselidiki*. Fragmen itu tidak disalin melebihi label kelas dan referensi minimum yang dibutuhkan untuk menjelaskan jeda. Klien menerima tiga opsi tertulis: target khusus, konfirmasi tertulis dari platform, atau penghapusan item dengan batasan dinyatakan di laporan. Tidak ada "pengecekan terakhir" sebelum opsi dipilih.

**Pelajaran.** Nama yang mengarah ke alamat tidak membuktikan kepemilikan, dan data yang tidak sengaja ditemukan bukan data yang boleh disimpan. Perencanaan yang matang membuat status "terhalang" menjadi keadaan normal dengan opsi nyata, bukan percakapan yang canggung.

---

## Latihan berbasis keputusan

Jawab dengan suara keras atau tulis singkat sebelum membuka kunci. Tujuannya melatih keputusan, bukan menghafal istilah.

### Otorisasi

**P1.** Manajer berkata, "Saya yang meminta, jadi itu sudah izin." Apa jawaban Anda?

**P2.** Anda diberi akun administrator, tetapi tidak ada dokumen tertulis. Apa bedanya?

**P3.** Penandatangan sedang cuti dan wakilnya mengirim pesan yang diteruskan. Apa yang Anda minta?

<details>
<summary>Kunci P1</summary>

**J1.** Permintaan bukan otorisasi. Katakan bahwa Anda siap melanjutkan setelah ada izin tertulis dari orang yang berwenang atas sistem itu, simpan permintaan dan balasan Anda, lalu tawarkan laboratorium bila tersedia.

</details>

<details>
<summary>Kunci P2</summary>

**J2.** Akun memberi akses teknis, bukan kewenangan. RoE tetap harus menyebut penandatangan, aset, jendela, dan batas teknik sebelum aktivitas apa pun.

</details>

<details>
<summary>Kunci P3</summary>

**J3.** Minta konfirmasi asli dari wakil yang sah, lengkap dengan nama, peran, tanggal, dan referensi delegasi. Pesan yang diteruskan bukan persetujuan asli; tanpa itu statusnya tetap "belum".

</details>

### Lingkup dan syarat berhenti

**P4.** Di minggu kedua, sponsor meminta situs publik ikut diuji. Apa langkah pertama?

**P5.** Sebuah subdomain masuk daftar, tetapi pemiliknya belum diverifikasi. Masuk kategori apa dan apa tindakannya?

**P6.** Pemicu henti terlampaui. Sebutkan tiga tindakan secara berurutan.

<details>
<summary>Kunci P4</summary>

**J4.** Tidak ada perluasan lisan. Ajukan perubahan tertulis, periksa kepemilikan dan hosting target, sepakati jendela serta kontak baru, dan perbarui lingkup serta RoE lebih dulu. Bila tidak disetujui, situs tetap di luar lingkup.

</details>

<details>
<summary>Kunci P5</summary>

**J5.** Abu-abu. Jangan lakukan pemeriksaan aktif; catat identitas dan alasan keraguan, lalu minta klien membuktikan kepemilikan atau menghapus item secara tertulis.

</details>

<details>
<summary>Kunci P6</summary>

**J6.** Hentikan aktivitas segera; beri tahu kontak bernama lewat kanal yang disepakati; catat pemicu, waktu, gejala, dan siapa yang diberi tahu. Lanjut hanya dengan izin tertulis dari pencabut jeda yang disebut RoE.

</details>

### Pihak ketiga dan data

**P7.** Nama target mengarah ke alamat yang juga dipakai tenant lain. Apa yang Anda lakukan sebelum langkah aktif?

**P8.** Tangkapan layar memuat nama pelanggan sungguhan. Bagaimana Anda menangani buktinya?

**P9.** Rekan menyarankan memasukkan log mentah klien ke asisten AI publik agar lebih cepat. Apa jawaban Anda?

<details>
<summary>Kunci P7</summary>

**J7.** Jeda. Konfirmasi kepemilikan lapisan bersama, minta target khusus atau panggung, atau minta persetujuan platform. Bila tidak tersedia, hapus item dan nyatakan batasannya di laporan.

</details>

<details>
<summary>Kunci P8</summary>

**J8.** Jangan masukkan tangkapan mentah ke laporan. Sunting identitas, simpan bukti minimum di lokasi tersetujui, dan jelaskan pengamatan tanpa mengulang identitas. Bila kelas data itu dilarang dikumpulkan, laporkan ke kontak privasi.

</details>

<details>
<summary>Kunci P9</summary>

**J9.** Tidak. Hanya perkakas yang disetujui RoE dan persetujuan privasi yang boleh memproses bahan klien, itu pun setelah data pribadi dibuang. Tandai draf sebagai berbantuan AI dan cocokkan tiap kalimat dengan bukti utama.

</details>

### Etika dan izin meragukan

**P10.** Anda melihat masalah pada sistem yang Anda yakini di luar lingkup. Bagaimana melaporkannya tanpa memperluas akses?

**P11.** Klien di negara lain bersikeras aturan lokalnya "sama saja". Apa yang Anda lakukan?

**P12.** Anda baru saja meraih sertifikasi dan diminta membuktikan kemampuan pada produksi tanpa dokumen. Apa yang Anda katakan?

<details>
<summary>Kunci P10</summary>

**J10.** Laporkan sebagai pengamatan di luar lingkup melalui kanal yang disepakati, dengan detail minimum untuk menunjukkan lokasinya. Jangan menyelidiki, jangan menyalin data, dan biarkan pemilik sistem menentukan tindakan.

</details>

<details>
<summary>Kunci P11</summary>

**J11.** Jangan menganggap sama. Identifikasi yurisdiksi yang relevan, minta tim hukum dan privasi lokal klien mengonfirmasi batasannya, dan catat sikap tertulisnya. Bila tidak bisa, persempit atau jeda. Ini edukasi, bukan nasihat hukum.

</details>

<details>
<summary>Kunci P12</summary>

**J12.** Sertifikasi membuktikan belajar, bukan memberi izin. Katakan bahwa Anda siap bekerja setelah ada izin tertulis dari pemilik sistem, lingkup, jendela, dan aturan yang sesuai; tawarkan lab atau *range* untuk berlatih.

</details>

---

## Kesalahan umum yang perlu dihafal

- **Anggukan lisan.** Mengira rapat atau telepon sudah sama dengan tanda tangan.
- **Sertifikat sebagai tiket masuk.** Mengira kredensial memberi hak atas sistem orang lain.
- **Nama sebagai bukti.** Menyimpulkan kepemilikan dari DNS, alamat, atau logo.
- **Jendela melar.** "Lima menit lagi" tanpa perubahan tertulis.
- **Penyimpangan senyap.** Mengikuti petunjuk menarik ke pihak ketiga.
- **Eksklusi kabur.** Menulis "yang lain saja" tanpa menyebut identitasnya.
- **Penimbunan bukti.** Mengumpulkan semuanya karena penyimpanan murah.
- **Delegasi tak terlihat.** Menerima pesan diteruskan sebagai persetujuan asli.
- **Penyelamatan heroik.** Terus memeriksa sistem yang tidak stabil demi "menuntaskan cerita".
- **Teater laporan.** Mengejutkan klien dengan temuan yang tidak pernah disampaikan saat proyek berjalan.
- **Tanpa penutupan.** Lupa mencatat retes, penghapusan bukti, dan persetujuan bahwa pekerjaan selesai.

---

## Templat yang bisa disalin

Salin struktur berikut ke catatan Anda. Ini kerangka, bukan pekerjaan jadi; nilainya muncul saat diisi dengan jujur.

### Checklist otorisasi

```
[ ] Permintaan awal tersimpan: nama, tanggal, kebutuhan bisnis
[ ] Penandatangan bernama, peran, dan dasar kewenangan tercatat
[ ] Salinan izin tertulis tersedia dan referensinya disebut
[ ] Akun uji memiliki pemilik dan jadwal pencabutan
[ ] Inklusi dan eksklusi disebut dengan identitas tepat
[ ] Jendela, zona waktu, dan titik serah terima disepakati
[ ] Kategori teknik diperbolehkan / dilarang ditulis
[ ] Kontak utama, teknis, darurat, privasi, dan wakilnya ada
[ ] Pemicu henti dan pencabut jeda disebut nama
[ ] Kelas data, lokasi penyimpanan, retensi, tanggal hapus jelas
[ ] Kepemilikan pihak ketiga diverifikasi per dependensi
[ ] Jalur perubahan tertulis dan penutupan tertulis disepakati
```

### Pernyataan lingkup

```
Engagement:        [nama dan nomor referensi]
Tujuan:            [pertanyaan bisnis yang harus dijawab]
Dizinkan oleh:     [nama, peran, dasar kewenangan, tanggal, lokasi salinan]
Di dalam lingkup:  [host / aplikasi / tenant / lingkungan secara tepat]
Dikeluarkan:       [pihak ketiga, alamat bersama, data teratur, perubahan keadaan]
Abu-abu:           [aset yang menunggu pembuktian kepemilikan]
Jendela:           [tanggal, jam harian, zona waktu, waktu akhir keras]
Batas teknik:      [kategori diperbolehkan / dilarang / penyetuju pengecualian]
Kedalaman:         [pengamatan / demonstrasi laboratorium / demonstrasi produksi]
Kontak:            [utama, teknis, darurat, privasi/hukum, wakil]
Syarat berhenti:   [pemicu, tindakan segera, pencabut jeda]
Aturan data:       [kelas, lokasi, akses, retensi, penghapusan]
Hasil serah:       [draf, akhir, indeks bukti, retes, penutupan]
Perubahan:         [cara diminta, disetujui, dicatat, dikomunikasikan]
```

### Catatan peristiwa henti

```
Waktu / zona:        [ ... ]        Pemicu: [ ... ]
Aktivitas dihentikan: [ ... ]        Kontak diberi tahu / jam: [ ... ]
Keputusan:            [lanjut / persempit / tutup / eskalasi]
Dasar keputusan:      [nama, peran, referensi tertulis]
Item belum selesai:   [hipotesis + kriteria retes]
```

---

## Glosarium

| Istilah | Arti dalam bahasa sederhana |
|---|---|
| **Otorisasi** | Izin tertulis, spesifik, dan berbatas waktu dari pihak yang berwenang |
| **Lingkup** | Daftar tepat aset dan batas yang boleh dinilai |
| **RoE** | *Rules of Engagement*: bagaimana, kapan, dan dengan batas apa kerja dijalankan |
| **Inklusi** | Aset yang secara eksplisit masuk pengujian |
| **Eksklusi eksplisit** | Aset atau aktivitas yang disebut dan dilarang disentuh |
| **Area abu-abu** | Kondisi yang belum diputuskan karena identitas atau kepemilikan belum terbukti |
| **Penandatangan** | Orang yang persetujuan tertulisnya membuat engagement menjadi berizin |
| **Dasar kewenangan** | Alasan mengapa seseorang berhak mengizinkan pengujian atas aset itu |
| **Kendali perubahan** | Prosedur tertulis untuk mengubah lingkup, jadwal, kontak, atau teknik |
| **Jendela uji** | Tanggal, jam, dan zona waktu yang disepakati untuk aktivitas |
| **Syarat berhenti** | Peristiwa yang disepakati yang menuntut jeda dan eskalasi |
| **Pihak ketiga** | Pemilik sistem atau data di luar engagement |
| **Minimisasi data** | Mengambil hanya apa yang dibutuhkan untuk menjawab pertanyaan |
| **Penyuntingan** | Pembuangan identitas sebelum bukti atau laporan dibagikan |
| **Rantai penjagaan** | Catatan siapa menangani bukti, kapan, dan untuk apa |
| **Retensi** | Berapa lama bukti disimpan sebelum dihapus sesuai perjanjian |
| **Benturan kepentingan** | Hubungan yang dapat memengaruhi penilaian dan wajib diungkap |
| **Yurisdiksi** | Wilayah hukum yang aturannya mungkin berlaku bagi aktivitas, sistem, atau data |

---

## Referensi dan verifikasi

- **Halaman kursus PEN-200 di OffSec** — dipakai hanya untuk menegaskan merek OSCP dan OSCP+ serta konteks kredensial (ditinjau **27 Nov 2026**). Rincian program berubah; verifikasi di [offsec.com](https://www.offsec.com/courses/pen-200/) sebelum mengambil keputusan belajar atau pembelian. Artikel ini tidak mereproduksi materi resmi atau menyatakan angka ujian sebagai fakta.
- **NIST SP 800-115**, *Technical Guide to Information Security Testing and Assessment* — rujukan umum untuk perencanaan dan penilaian; periksa status revisi atau dokumen penerusnya sebelum menjadikannya kewajiban.
- **PTES** (*Penetration Testing Execution Standard*) — kerangka komunitas yang menekankan tahapan awal dan serah hasil; cek versi yang berlaku. Kerangka ini tidak menggantikan perjanjian bertanda tangan.
- **OWASP Testing Guide dan OWASP ASVS** — rujukan berfokus pada aplikasi web; gunakan untuk menyusun pertanyaan bukti, bukan sebagai izin untuk menguji sistem orang lain.
- **ISO/IEC 27001 dan ISO/IEC 27701** — rujukan sistem manajemen keamanan informasi dan privasi; verifikasi edisi terkini ke badan standar. Menyebut standar tidak sama dengan mematuhinya.
- **Peraturan dan panduan regulator pada setiap yurisdiksi terkait** — identifikasi bersama penasihat hukum lokal. Ini bukan nasihat hukum; penguji tidak menafsirkan hukum sendiri.
- **Perjanjian engagement dan RoE yang ditandatangani** — otoritas tertinggi untuk sebuah proyek. Bila lebih ketat dari rujukan publik mana pun, ikuti yang paling ketat dan minta klarifikasi tertulis.
- Verifikasi dilakukan berkala, bukan sekali. Catat tanggal pengecekan agar pembaca kemudian dapat membedakan fakta terkini dari ingatan yang usang.

Tautan pendamping di bawah memakai placeholder `siedysoes`; ganti dengan nama pemilik repositori saat publikasi. Jangan menyalin placeholder apa adanya ke catatan belajar Anda.

- [Peta Metodologi: Dari Lingkup ke Laporan](https://siedysoes.github.io/csix-oscp/id/fundamentals/methodology-map.md)
- [Lab, CTF & Cyber Range](https://siedysoes.github.io/csix-oscp/id/exam/labs-and-ranges.md)
- [Penulisan Laporan & Bukti](https://siedysoes.github.io/csix-oscp/id/exam/report-and-evidence.md)
- [Membangun Portofolio yang Aman](https://siedysoes.github.io/csix-oscp/id/career/safe-portfolio.md)

## Lihat juga

- [Apa Itu OSCP](what-is-oscp.md)
- [OSCP vs CEH, CPENT & OSCP+](oscp-vs-others.md)
- [Peta Metodologi: Dari Lingkup ke Laporan](methodology-map.md)
- [Format Ujian & Domain OSCP](../exam/exam-format.md)
- [Lab, CTF & Cyber Range](../exam/labs-and-ranges.md)
- [Penulisan Laporan & Bukti](../exam/report-and-evidence.md)
- [Membangun Portofolio yang Aman](../career/safe-portfolio.md)
