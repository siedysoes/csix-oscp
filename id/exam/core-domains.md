# Domain Inti: Linux, AD, Web, Binary

> **Sumber belajar independen dan tidak resmi.** OSCP, OSCP+, OffSec, Kali, dan nama kredensial atau produk lainnya adalah merek dagang pemiliknya. CSIX OSCP tidak berafiliasi dengan dan tidak didukung oleh OffSec, serta tidak memuat materi kursus resmi, bocoran soal, maupun reproduksi lab. Halaman resmi OffSec diperiksa pada **27 Nov 2026** dan menampilkan OSCP serta OSCP+; halaman itu juga menyebut area teknis seperti Linux, Active Directory, aplikasi web, dan dasar biner. Kami memakai penyebutan tersebut sebagai **peta konseptual**, bukan janji bobot, urutan, durasi, format, atau hasil penilaian. Verifikasi rincian apa pun di halaman resmi.
>
> **Hanya pengujian dengan otorisasi.** Setiap contoh di sini mengandaikan lab milik sendiri atau sistem dengan izin tertulis eksplisit. Artikel ini membahas ide, bukti, penalaran, dokumentasi, dan pertahanan — **tanpa perintah, payload, langkah eksploitasi, resep eskalasi hak, teknik evasion, prosedur pivoting, maupun weaponisasi**. Bila silabus resmi menyebut sebuah teknik, yang dibahas di sini adalah *gagasan dan pelajaran pertahanannya*, bukan cara melakukannya.
>
> **Bukan nasihat.** Ini edukasi, bukan nasihat hukum, keuangan, pajak, atau regulasi. Statistik vendor dan kisah peserta adalah klaim pemasaran, bukan jaminan.

---

## Tujuan pembelajaran

Setelah mempelajari artikel ini, pembaca seharusnya mampu:

1. Menjelaskan batas kepercayaan, batas hak, prasyarat, dan jejaring dampak di keempat area inti dengan bahasa yang sama.
2. Memperlakukan Linux sebagai pertanyaan tentang identitas proses dan konfigurasi, bukan sekadar pertanyaan status patch.
3. Membaca Active Directory sebagai rantai *identitas → grup → hak terdelegasi → sumber daya*, tanpa mempercayai nama tampilan.
4. Menjelaskan aplikasi web sebagai rangkaian keputusan server atas data yang tidak tepercaya, serta membedakan autentikasi dari otorisasi.
5. Membedakan analisis biner konseptual dari pengembangan eksploitasi, dan memberi label keyakinan pada hasil dekompilasi maupun crash.
6. Mengubah pengamatan menjadi klaim yang dapat diaudit melalui worksheet bukti-ke-klaim, lalu merumuskan pertahanan dan kondisi STOP/ESCALATE.
7. Memakai diagram bercabang, tiga studi kasus fiktif, dan templat untuk melatih keputusan secara terdokumentasi di lab berizin.

Jika poin 2, 3, dan 6 belum bisa Anda lakukan, pembaca boleh saja mengetahui banyak istilah teknis, tetapi belum mampu memutuskan *apa yang benar-benar terbukti* dan *kapan harus berhenti*. Kedua keputusan itu lebih menentukan mutu kerja daripada hafalan nama alat.

## Apa yang benar-benar Anda pelajari untuk OSCP

Calon peserta biasanya ingin jawaban konkret, bukan nama kursus. Jawaban yang
berguna adalah **pertanyaan yang mampu Anda jawab dan artefak yang mampu Anda
tunjukkan**. Tabel berikut menyebut area belajar dalam bahasa teknis yang jujur:
apa yang dipahami, bukti apa yang menunjukkan pemahaman itu, serta apa yang
diambil pembaca pertahanan. Ini bukan daftar prosedur.

| Area belajar | Yang dikenali | Bukti pemahaman | Catatan pertahanan |
|---|---|---|---|
| Pengumpulan informasi dan lingkup | Daftar aset, batas, aturan engagement, serta kondisi berhenti membatasi setiap keputusan | Catatan lingkup bertanggal, inventaris aset bersumber, daftar sistem yang dikecualikan | Kejelasan kepemilikan mencegah pengujian tidak sengaja |
| Sistem Linux | Identitas proses, kepemilikan, izin, konfigurasi layanan, dan kebijakan saling berpengaruh | Peta identitas layanan, snapshot izin, klaim berlabel pengamatan/inferensi | Layanan hak sempit, delegasi ditinjau, baseline konfigurasi |
| Windows dan Active Directory | Identitas, grup bersarang, hak terdelegasi, arah trust, dan usia kredensial menentukan akses efektif | Peta grup dan delegasi bertanggal, rantai identitas ke sumber daya | Lebih sedikit akun istimewa, administrasi bertingkat, kredensial layanan berumur pendek |
| Aplikasi web | Data tidak tepercaya masuk ke keputusan server; autentikasi, otorisasi, dan sesi adalah tiga hal berbeda | Skema alur data, inventaris kontrol, observasi salinan uji bertanda waktu | Validasi di server, encoding kontekstual, otorisasi per peran |
| Dasar biner dan memori | Metadata build, mitigasi, dan artefak tepat menentukan keyakinan atas temuan | Hash artefak, versi alat, catatan build, log inferensi | Toolchain mutakhir, SBOM, pelacakan advisori, telemetri crash |
| Cloud dan batas bersama | Tanggung jawab bersama dan identitas mengubah makna sebuah temuan | Matriks tanggung jawab dan catatan pembongkaran lab cloud | Kepemilikan eksplisit, peran sempit, aksi administratif tercatat |
| Konsep perpindahan jaringan | Jangkauan jaringan mengubah dampak, dan batas resmi tidak boleh dilintasi diam-diam | Diagram segmen yang disetujui plus log keputusan | Segmentasi, egress dipantau, titik lompat terdokumentasi |
| Bukti dan pelaporan | Aktivitas diubah menjadi klaim yang bisa ditinjau: lingkup, waktu, sumber, keterbatasan | Templat temuan, log bukti, checklist QA | Laporan menjadi masukan perbaikan, bukan cerita |

Jika pembaca bisa mengisi kolom tengah tanpa daftar perintah, ia telah menangkap
bagian OSCP yang paling bisa dipindahkan ke mana saja. Mekaniknya ada di
pelatihan resmi dan lab milik sendiri; penilaiannya ada di sini.

---

## Peta konseptual empat area inti

Keempat area ini sering diajarkan terpisah, padahal pertanyaan dasarnya sama: **siapa yang membuat keputusan, dengan hak apa, berdasarkan bukti apa, dan apa yang membatasi dampaknya?** Tabel berikut adalah alat bantu berpikir, bukan daftar isi resmi maupun rincian penilaian.

| Area | Ide inti | Mengapa penting dalam penilaian praktis | Bukti yang mendukung kesimpulan | Catatan pertahanan |
|---|---|---|---|---|
| **Linux** | Wewenang adalah gabungan identitas proses, kepemilikan, izin, dan konfigurasi; versi hanya satu bagian | Menentukan apa yang benar-benar dapat dilakukan sebuah layanan pada host yang disepakati | Definisi layanan, kepemilikan dan izin berkas, kebijakan delegasi, log audit bertanda waktu | Jalankan layanan dengan identitas sempit, tinjau delegasi, pusatkan log |
| **Active Directory** | Direktori adalah graf kepercayaan dan hak yang didelegasikan, bukan buku alamat | Hak efektif sering tersembunyi pada grup bersarang, peran istimewa, dan trust antarbatas | Ekspor grup bertanggal, definisi peran, catatan siklus hidup akun, peristiwa autentikasi | Kurangi akun istimewa, pisahkan tingkatan administrasi, tinjau keanggotaan berkala |
| **Aplikasi web** | Setiap permintaan membawa data tidak tepercaya yang memicu keputusan di server | Menentukan apakah kelemahan nyata, prasyaratnya apa, dan proses bisnis mana yang terdampak | Observasi permintaan/respons bertanda waktu, konfigurasi peran, bukti sesi, referensi kode | Validasi di server, otorisasi per peran, encoding kontekstual, telemetri per rilis |
| **Dasar biner** | Perilaku artefak hasil kompilasi tidak selalu sama dengan maksud kode sumber | Membedakan hipotesis cacat dari dampak yang terbukti sekaligus menjaga auditabilitas | Hash artefak, metadata build, versi alat analisis, catatan lab, label inferensi | Toolchain mutakhir dan mitigasi aktif, daftar komponen, advisori upstream, telemetri crash |

Bukti yang kuat hampir selalu berupa **konfigurasi ditambah waktu**: apa yang berlaku, kapan berlaku, dan siapa yang menyatakan demikian. Tangkapan layar tanpa cap waktu, ekspor grup tanpa tanggal, atau hash artefak tanpa berkas yang sesuai hanya sedikit membantu. Peta ini juga mengingatkan bahwa pertahanan bukan lampiran di akhir laporan; ia adalah alasan mengapa sebuah pengamatan penting.

---

## Empat gagasan yang dipakai di semua area

**Batas kepercayaan** adalah titik di mana satu sistem menerima pernyataan identitas atau wewenang dari sistem lain. Workstation yang mempercayai direktori adalah satu batas; direktori yang mempercayai direktori lain adalah batas kedua; aplikasi yang mempercayai peran dari penyedia identitas adalah batas ketiga. Batas bukan sekadar garis jaringan, melainkan garis **asal-usul keputusan**. Melintasinya mengubah apa yang boleh Anda asumsikan.

**Batas hak** adalah batas apa yang boleh dilakukan akun, proses, atau layanan. Hak dikatakan *terkonsentrasi* bila satu identitas memegang banyak peran istimewa, dan *tersebar* bila banyak identitas masing-masing dapat melakukan tindakan sensitif. Konsentrasi memperbesar dampak satu kesalahan; penyebaran menyulitkan penarikan hak ketika orang berpindah tugas. Keduanya tidak bisa dipahami tanpa peta tertulis.

**Prasyarat dan jejaring dampak** menjawab pertanyaan yang sering terlewat: apa yang harus sudah benar agar sebuah kelemahan relevan, dan seberapa jauh dampaknya menjalar bila disalahgunakan? Akun istimewa yang dipakai bersama, jaringan datar, dan kredensial layanan berumur panjang memperbesar jejaring dampak. Segmentasi, pemisahan peran, dan hak yang sempit mengecilkannya. Bagi tim pertahanan, uraian jejaring dampak sering lebih berguna daripada label teknis penguji.

**Keyakinan bukti** adalah label yang menjelaskan seberapa kuat sebuah klaim didukung. Pakai tiga tingkat: *teramati* (dicatat dari sumber di dalam lingkup yang disepakati), *diturunkan* (disimpulkan dari pengamatan ditambah asumsi yang didokumentasikan), dan *belum diverifikasi* (petunjuk yang menunggu konfirmasi). Jangan pernah menaikkan inferensi menjadi pengamatan hanya karena kesimpulannya terasa jelas. Kebiasaan ini disebut jujur terhadap batas pengetahuan, dan ia membedakan catatan profesional dari cerita.

---

## Linux: identitas proses dan konfigurasi sebagai batas

**Ide inti.** Sistem Linux menyatakan wewenang melalui pengguna, grup, kepemilikan berkas, izin, identitas proses, dan kerangka kebijakan yang memberikan pengecualian sempit atas aturan umum. *Identitas proses* adalah konteks akun tempat sebuah program berjalan; layanan yang berjalan dengan identitas luas mewarisi jangkauan luas pula. *Jalur eksekusi istimewa* adalah rute yang memang dirancang agar pengguna dapat melakukan tindakan privileged dalam kondisi tertentu — ia adalah fitur administrasi yang sah, bukan otomatis cacat. Pertanyaan penguji adalah apakah kondisinya cukup terkendali untuk lingkungan ini.

Container menambah lapisan. *Namespace* memberi proses pandangan terbatas atas sumber daya sistem; *cgroup* membatasi pemakaian sumber daya. Keduanya batas nyata, tetapi tidak otomatis setara dengan batas mesin virtual penuh. Karena itu, konfigurasi sama pentingnya dengan versi kernel: sistem mutakhir dengan layanan salah konfigurasi dapat lebih lemah daripada sistem lama yang pengaturannya ketat.

**Mengapa penting dalam penilaian praktis.** Dua host dengan paket identik dapat menghasilkan kesimpulan berbeda karena identitas layanan, kepemilikan berkas, dan kebijakan terpusatnya berbeda. Penilaian yang baik tidak bertanya "apa yang bisa saya coba?", melainkan "identitas apa yang dipakai proses ini, hak apa yang diwariskannya, dan apakah perubahan keadaan diizinkan?" Pertanyaan itu menjaga kerja tetap di dalam lingkup dan menghasilkan temuan yang bisa diperbaiki.

**Bukti yang mendukung kesimpulan.** Catatan kepemilikan dan izin, definisi layanan beserta identitas yang dipakainya, daftar komponen terpasang dengan versinya, kebijakan delegasi administratif, peristiwa autentikasi dan audit bertanda waktu, serta riwayat konfigurasi dari sistem manajemen. Di mana kontrol ditegaskan secara terpusat, simpan snapshot kebijakan yang berlaku saat pengamatan.

**Catatan pertahanan.** Pasang hanya komponen yang dibutuhkan, jalankan layanan di bawah identitas yang sempit, buat kebijakan delegasi eksplisit dan ditinjau, lindungi berkas konfigurasi, dan lakukan patching dalam siklus terdokumentasi. Pantau perubahan konfigurasi istimewa, akun baru, penyalaan layanan yang tidak diharapkan, dan kegagalan autentikasi berulang. Peringatkan penyimpangan dari baseline yang disetujui, bukan sekadar volume log mentah.

---

## Active Directory: graf kepercayaan, bukan buku alamat

**Ide inti.** Direktori adalah **graf otorisasi**. Sebuah *domain* adalah batas administratif dengan basis akun sendiri; *forest* adalah sekumpulan domain yang berbagi kerangka direktori; *trust* memungkinkan satu batas menerima identitas dari batas lain. *Delegasi* memberikan wewenang untuk tugas tertentu dan menjadi bermasalah ketika cakupannya lebih luas dari tugasnya. *Group nesting* menyembunyikan hak efektif di beberapa tingkat keanggotaan. *Akun layanan* adalah identitas berumur panjang yang dipakai aplikasi, sementara sinkronisasi identitas dapat memperpanjang keputusan lokal ke layanan cloud.

Tugas penalaraninya adalah mengikuti rantai identitas → grup → hak terdelegasi → sumber daya tanpa mengasumsikan nama berarti seperti yang tersirat. Grup bernama "Read-only" bisa memberikan hak tulis melalui keanggotaan bersarang. Sebuah trust dapat bersifat satu arah dalam konfigurasi tetapi efektif dua arah dalam praktiknya bila kredensial dipakai ulang di kedua sisi. Karena itu, deskripsikan trust menurut **arah dan tujuan**, bukan dugaan.

**Mengapa penting dalam penilaian praktis.** Konsentrasi hak dan lemahnya pengelolaan siklus hidup adalah temuan arsitektural yang dapat ditindaklanjuti tanpa melintasi batas apa pun. Nilainya tinggi karena satu keputusan administrasi yang salah dapat mengalir ke banyak sistem. Sebaliknya, menyebut jalur antarhutan sebagai "terbukti" hanya karena ada catatan trust adalah pencucian inferensi: mengulang asumsi hingga ia terbaca seperti fakta.

**Bukti yang mendukung kesimpulan.** Ekspor grup dan keanggotaan bertanggal, definisi peran istimewa, dokumentasi delegasi, catatan siklus hidup akun, serta peristiwa autentikasi dengan cap waktu tersinkronisasi. Tandai mana catatan yang berasal dari klien dan mana yang diamati langsung. Sertakan pula siapa pemilik setiap peran istimewa — bukan hanya siapa yang saat ini menjadi anggotanya.

**Catatan pertahanan.** Kurangi akun istimewa, pisahkan tingkatan administrasi, wajibkan autentikasi multifaktor untuk masuk istimewa interaktif, berikan layanan kredensial yang sempit dan berumur pendek, serta tinjau keanggotaan grup berkala. Pantau perubahan grup istimewa, delegasi baru, pola masuk yang tidak biasa, dan masuk dari endpoint yang tidak diharapkan. Teruskan log ke penyimpanan yang tidak dapat diubah administrator agar catatan tetap ada saat insiden.

---

## Aplikasi web: keputusan di balik data yang masuk

**Ide inti.** Aplikasi web adalah mesin yang menerima data tidak tepercaya lalu mengambil keputusan atas nama pengguna. Setiap titik masuk adalah kesempatan untuk salah mempercayai: header, parameter, isi formulir, cookie, peran yang dikirim klien, maupun kontrak antarlayanan. Dua gagasan yang sering tertukar adalah **autentikasi** ("siapa Anda?") dan **otorisasi** ("bolehkah Anda melakukan ini?"). Otorisasi harus dijawab ulang di sisi server untuk setiap tindakan sensitif, bukan diwariskan dari tampilan antarmuka.

Konteks menentukan makna. Karakter yang berbahaya di satu tempat bisa jinak di tempat lain; sebaliknya, data yang tampak jinak dapat mengubah keputusan bisnis bila dipakai sebagai kunci hak. Karena itu, pertahanan yang baik bersifat **kontekstual**: validasi di server, encoding sesuai keluaran, parametrisasi pada lapisan data, dan pemeriksaan hak pada setiap perubahan keadaan. Validasi di browser hanya kenyamanan pengguna, bukan batas keamanan.

**Mengapa penting dalam penilaian praktis.** Penilaian web bukan soal menghafal daftar cacat, melainkan menetapkan apakah pengamatan memiliki prasyarat, apakah benar-benar mencapai data atau fungsi sensitif, dan kontrol apa yang sudah membatasi dampaknya. Sebuah kondisi yang hanya terlihat di pengembangan belum tentu berlaku di produksi; sebaliknya, kontrol yang berhasil menghentikan Anda adalah temuan positif yang layak dicatat.

**Bukti yang mendukung kesimpulan.** Observasi permintaan dan respons bertanda waktu dari sumber yang disepakati, konfigurasi peran dan aturan akses, bukti siklus sesi, referensi ke baris kode atau konfigurasi, serta log aplikasi yang berkorelasi dengan waktu pengamatan. Jangan menyertakan data pengguna sungguhan bila tidak diperlukan; catat lokasi dan jenisnya saja sesuai rencana penanganan data.

**Catatan pertahanan.** Terapkan validasi dan otorisasi di server, rotasi konteks sesi saat hak berubah, pembatasan hak pada akun basis data, encoding sesuai konteks keluaran, pencatatan peristiwa sensitif, dan inventaris dependensi. Uji ulang perbaikan dengan kriteria yang dapat diamati, misalnya "keputusan hak ditolak untuk peran tanpa izin", bukan sekadar "tombol tidak muncul".

---

## Dasar biner: maksud kode versus perilaku artefak

**Ide inti.** *Biner* adalah perangkat lunak hasil kompilasi: maksud kode sumber diterjemahkan menjadi instruksi mesin ditambah metadata. **Analisis statis** memeriksa artefak tanpa menjalankannya; **analisis dinamis** mengamatinya di lingkungan terkendali. **Disassembly** mengubah instruksi menjadi bentuk yang dapat dibaca manusia; **dekompilasi** berusaha merekonstruksi logika tingkat tinggi dan bersifat perkiraan oleh alamnya. Simbol, informasi debug, dan optimasi compiler mengubah seberapa mudah hasilnya dibaca.

Cacat *memory safety* adalah keadaan ketika perangkat lunak membaca atau menulis di luar batas yang dimaksud, atau memakai memori setelah masa pakainya habis. Perhatian penguji adalah **kelas** cacat dan apakah pengaturan build pertahanan mengurangi konsekuensi praktisnya. Mitigasi seperti pengacakan ruang alamat, wilayah data yang tidak dapat dieksekusi, pemeriksaan integritas stack, dan proteksi alur kontrol membuat beberapa hasil lebih sulit; semuanya bukan perisai ajaib. *Fuzzing* mencari crash tak terduga dengan memberi ragam masukan di laboratorium — sebuah crash adalah petunjuk untuk triase, bukan senjata.

Di sinilah batas "tanpa weaponisasi" paling jelas. Mempelajari kelas cacat, mitigasi, dan perbaikan vendor sah; mengubahnya menjadi eksploit yang berfungsi adalah kegiatan lain yang hanya layak dalam pelatihan berizin dan tidak dijelaskan di sini.

**Mengapa penting dalam penilaian praktis.** Artefak yang sama dapat berbeda perilaku karena opsi build, platform, dan versi pustaka. Tanpa hash, metadata, dan versi alat, catatan tidak dapat diulang oleh insinyur lain. Label inferensi mencegah tebakan dekompilator berubah menjadi klaim faktual di laporan.

**Bukti yang mendukung kesimpulan.** Hash kriptografi artefak yang tepat dikaji, versi dan metadata build, konfirmasi lisensi serta kepemilikan, lingkungan dan versi alat, pemisahan tegas antara pengamatan dan tebakan, serta catatan crash yang menyebut *apa yang gagal*, bukan *bagaimana menyalahgunakannya*. Salinan panggung didokumentasikan sebagai salinan, lengkap dengan asal dan aturan penangannya.

**Catatan pertahanan.** Bangun dengan toolchain mutakhir dan mitigasi aktif, lakukan tinjauan kode serta pengujian untuk kelas memory safety, kelola daftar komponen perangkat lunak, ikuti advisori upstream, dan patch berdasarkan risiko. Pantau laju crash dan perilaku proses tidak biasa, lalu korelasikan telemetri dengan versi rilis agar perbaikan dapat diverifikasi.

---

## Tabel salah paham umum

| Salah paham | Mengapa terasa masuk akal | Koreksi yang benar | Bukti yang mengujinya |
|---|---|---|---|
| "Nama grup sama dengan haknya." | Nama memberi kesan tujuan, misalnya "Read-only" | Hak efektif berasal dari rantai keanggotaan dan delegasi, bukan label | Ekspor grup bersarang bertanggal dan definisi peran |
| "Trust satu arah berarti aman." | Arah konfigurasi terlihat jelas di diagram | Arah logis tidak menjamin arah praktis bila kredensial dipakai ulang | Dokumentasi trust, siklus hidup kredensial, log autentikasi |
| "Host yang sudah di-patch pasti aman." | Patch memang menutup banyak celah | Konfigurasi dan hak layanan tetap menentukan batas nyata | Snapshot konfigurasi, identitas proses, izin berkas |
| "Container adalah batas mesin penuh." | Isolasi terlihat meyakinkan di antarmuka | Namespace dan cgroup adalah batas, bukan jaminan setara VM | Konfigurasi runtime, privilegi proses, kebijakan host |
| "Validasi di browser cukup." | Pengguna melihat pesan kesalahan langsung | Klien bukan pemilik keputusan; server harus memeriksa ulang | Observasi sisi server dan aturan otorisasi |
| "Halaman login berarti semua area terlindungi." | Ada satu gerbang yang terlihat | Autentikasi tidak sama dengan otorisasi per fungsi | Matriks peran versus tindakan sensitif |
| "Dekompilator menghasilkan kode sumber." | Hasilnya tampak seperti kode tingkat tinggi | Dekompilasi adalah rekonstruksi perkiraan yang dipengaruhi optimasi | Metadata build, simbol, perbandingan dengan dokumentasi vendor |
| "Crash laboratorium membuktikan dampak produksi." | Crash mudah dilihat dan diulang | Crash adalah hipotesis cacat; dampak masih perlu pembuktian terpisah | Versi artefak, lingkungan, catatan triase berlabel |
| "Mitigasi compiler membuat cacat mustahil." | Daftar proteksi terdengar komprehensif | Mitigasi menaikkan biaya, bukan menghapus kelas cacat | Opsi build, arsitektur, catatan triase |
| "Tidak ada respons berarti perangkat aman." | Diam terasa seperti tidak ada masalah | Diam juga bisa berarti perangkat rapuh, menyaring, atau gangguan | Sumber resmi, pemantauan pasif, registri aset |
| "STOP berarti gagal menyelesaikan tugas." | Penguji terbiasa mengejar hasil teknis | STOP yang terdokumentasi adalah keputusan yang melindungi lingkup | Catatan alasan, kontak, dan keputusan tertulis |

---

## Diagram penalaran bercabang: STOP dan ESCALATE

Diagram ini adalah **proses pengambilan keputusan**, bukan prosedur teknis. Setiap cabang STOP berarti: jeda, catat alasan dan kontak yang ditanya, lalu tunggu keputusan tertulis. Cabang ESCALATE berarti: pertanyaan harus dijawab pemilik atau pihak berwenang sebelum penalaran dilanjutkan.

```
             +----------------------------------------+
             | Pertanyaan teknis dalam lingkup tertulis|
             +------------------+---------------------+
                                v
                 +-----------------------------+
                 | Aset tepat + izin tertulis? |
                 +------+----------------+----+
                        TIDAK            YA
                          v               v
                [ STOP: tanpa izin  +---------------------------+
                  tidak ada uji     | Area: Linux | AD | Web |  |
                  aktif apa pun ]   | atau biner — pilih satu   |
                                    +------------+--------------+
                                                 v
                              +--------------------------------+
                              | Klaim ini butuh bukti apa?     |
                              | (konfigurasi + waktu + sumber) |
                              +------+------------------+-----+
                                     TIDAK             YA
                                       v                v
                          [ STOP: tandakan       +--------------------------+
                            "belum terverifikasi"| Prasyarat dan dampak      |
                            + minta data ]       | sudah dinyatakan?         |
                                                 +----+---------------+----+
                                                      TIDAK           YA
                                                        v             v
                                            [ ESCALATE:       +---------------------------+
                                              tanya pemilik  | Batas lingkup / lisensi / |
                                              atau vendor ]  | stabilitas terlanggar?    |
                                                             +----+---------------+----+
                                                                  YA             TIDAK
                                                                   v              v
                                              [ STOP + ESCALATE: +----------------------+
                                                hentikan, lapor  | Catat, tinjau,       |
                                                kontak bernama ] | laporkan, retes      |
                                                                 +----------+-----------+
                                                                            v
                                                                     [ SELESAI ]
```

Perlu dicatat: STOP adalah **hasil yang berhasil** bila ia mencegah tindakan di luar izin, mengubah produksi tanpa persetujuan, atau menyentuh artefak tanpa hak. Tulis tanggal, alasan, kontak, dan apa yang menunggu keputusan dengan teliti yang sama seperti menulis temuan teknis.

---

## Tiga studi kasus fiktif

### Studi kasus 1 — Layanan dengan identitas lebih luas dari fungsinya

**Konteks.** Tim internal fiktif meminta tinjauan konfigurasi dua host laboratorium sebelum standarisasi. Lingkup hanya membaca artefak konfigurasi dan catatan audit; tidak ada perubahan keadaan dan tidak ada pengujian pada host produksi.

**Kendala.** Jendela dua hari kerja, satu kontak bernama, dan larangan menyalin bahan kredensial ke catatan. Definisi layanan menunjukkan sebuah proses berjalan dengan identitas yang jauh lebih luas daripada fungsi yang dideskripsikan.

**Keputusan.** Penguji menulis temuan "hak layanan berlebih" dengan bukti definisi layanan, identitas proses, izin berkas, dan cap waktu audit. Klaim dibatasi pada host yang tercantum: tidak ada pernyataan bahwa host lain terdampak. Ketika diminta "membuktikan dampaknya di produksi", penguji memilih **STOP** karena jendela tidak mencakup perubahan keadaan, lalu mengajukan opsi: tinjauan tertulis, salinan produksi, atau persetujuan baru. Rekomendasi berfokus pada identitas yang dipersempit, delegasi yang ditinjau, dan peringatan atas akun layanan baru.

**Pelajaran.** Konfigurasi bertanggal mengalahkan label patch. Menolak klaim yang melampaui bukti membuat temuan tetap dapat diperbaiki tanpa membuka sistem lain.

### Studi kasus 2 — Grup "Read-only" di direktori yang tersinkronisasi

**Konteks.** Organisasi pelatihan fiktif meninjau hak sebelum migrasi identitas. Satu domain direktori dan padanan cloudnya masuk lingkup; hutan mitra dikecualikan tertulis.

**Kendala.** Hanya ekspor yang disediakan klien dan wawancara pemilik bernama yang boleh dipakai. Tidak ada pengujian interaktif, dan data karyawan sungguhan tidak boleh disalin ke catatan pribadi.

**Keputusan.** Ekspor bertanggal menunjukkan dua akun memperoleh hak luas melalui grup bersarang di balik nama "Read-only". Keduanya diberi label *teramati, menunggu konfirmasi pemilik*. Efek pada sisi cloud diberi label *diturunkan* karena sinkronisasi terdokumentasi tetapi tidak ada aktivitas yang diamati. Saat ditanya apakah pihak luar dapat menjangkau hutan mitra, jawabannya: "Belum terbukti — trust tercatat, tetapi aktivitas lintas hutan berada di luar lingkup." Laporan mengusulkan tinjauan keanggotaan, pemampilan hak layanan, dan pemantauan perubahan grup istimewa.

**Pelajaran.** Pekerjaan identitas menghasilkan temuan arsitektural. Menolak mengubah catatan trust menjadi jalur "terbukti" adalah inti dari keyakinan bukti.

### Studi kasus 3 — Formulir yang tampak benar dan pustaka yang belum dikenal

**Konteks.** Sebuah koperasi fiktif memiliki aplikasi internal dengan formulir perubahan peran. Tim ingin tahu apakah pembatasan di antarmuka benar-benar dijalankan server, sekaligus meminta pendapat tentang pustaka biner yang disertakan.

**Kendala.** Hanya salinan panggung yang boleh digunakan; produksi tidak boleh diubah. Ketentuan lisensi melarang redistribusi pustaka, dan lingkup melarang pengembangan eksploitasi.

**Keputusan.** Observasi pada salinan panggung menunjukkan tampilan menyembunyikan sebuah fungsi, tetapi keputusan hak di server tidak konsisten; temuan web diberi label *teramati pada salinan panggung*. Untuk pustaka biner, penguji mencatat hash, versi, dan versi alat, lalu memisahkan pengamatan statis dari tebakan dekompilator. Sebuah crash yang dapat diulang dilaporkan sebagai *hipotesis cacat dengan dampak belum diketahui*, bukan serangan yang berfungsi. Permintaan untuk menguji langsung produksi menghasilkan **STOP + ESCALATE** kepada pemilik aplikasi.

**Pelajaran.** Dua area dapat mendukung satu pertanyaan, tetapi masing-masing memerlukan label bukti sendiri. Temuan web dan hipotesis biner tidak boleh dibungkus menjadi satu kesimpulan yang lebih kuat daripada buktinya.

---

## Kartu catatan konsep dan worksheet bukti-ke-klaim

Salin struktur berikut ke catatan Anda. Nilainya muncul saat diisi dengan jujur, termasuk pada kolom yang kosong.

### Kartu catatan konsep

```
Area / konsep:        [Linux | AD | web | biner]
Pertanyaan satu kalimat: [apa yang sedang saya uji?]
Ide inti:             [batas apa yang terlibat?]
Prasyarat:            [apa yang harus sudah benar]
Bukti terkuat:        [sumber + tanggal + cap waktu]
Bukti terlemah:       [mis. nama, dugaan, tampilan]
Yang TIDAK saya klaim: [satu keterbatasan jujur]
Kontrol pertahanan:   [penguatan + pemantauan]
Pemilik perbaikan:    [nama atau peran]
Tanggal tinjauan:     [ ]
```

### Worksheet bukti-ke-klaim

| ID | Pengamatan (netral) | Sumber + waktu | Keyakinan | Klaim yang diizinkan | Klaim yang dilarang | Kontrol penyeimbang | Tindakan pertahanan |
|---|---|---|---|---|---|---|---|
| B-01 | | | teramati / diturunkan / belum diverifikasi | | | | |

Isi kolom **klaim yang dilarang** lebih dulu bila perlu. Misalnya, "konfigurasi trust tercatat" mengizinkan klaim "ada batas kepercayaan yang perlu ditinjau", tetapi melarang klaim "akses lintas hutan telah terbukti". Kebiasaan ini mencegah *inference laundering*.

### Daftar periksa penutup

```
[ ] Setiap klaim memiliki sumber, tanggal, dan label keyakinan
[ ] Prasyarat dan batas lingkup ditulis sebelum dampak
[ ] Cabang STOP/ESCALATE memiliki alasan dan kontak bernama
[ ] Data sensitif disunting; hanya lokasi dan jenis yang dicatat
[ ] Hash artefak cocok dengan berkas yang dikaji
[ ] Rekomendasi memiliki pemilik, kriteria retes, dan tanggal tinjauan
[ ] Kontrol yang berhasil tetap dilaporkan sebagai temuan positif
```

---

## Latihan: latih keputusan, bukan hafalan

Jawab dengan suara keras sebelum membuka kunci. Latihan ini berupa skenario keputusan, bukan kuis istilah.

### Linux (L1–L3)

**L1.** Sebuah layanan laboratorium berjalan dengan identitas yang lebih luas daripada fungsinya. Rumuskan temuan tanpa narasi penyerang.

<details><summary>Kunci J1</summary>

**J1.** Tulis "hak layanan berlebih": sebut identitas layanan, fungsi yang dimaksud, wewenang yang teramati, proses terdampak, dan perbaikan berupa identitas yang dipersempit, delegasi yang ditinjau, serta pemantauan akun layanan baru. Jangan klaim akses ke host lain tanpa bukti.

</details>

**L2.** Rekan Anda berkata, "Kernel sudah terbaru, jadi host ini aman." Jawaban apa yang lebih tepat?

<details><summary>Kunci J2</summary>

**J2.** Patch mengurangi sebagian risiko tetapi tidak menjawab konfigurasi, kepemilikan berkas, atau hak proses. Mintalah definisi layanan, izin, dan kebijakan delegasi bertanggal sebelum menyimpulkan. Status patch bukan pengganti bukti konfigurasi.

</details>

**L3.** Anda diminta mencoba perubahan keadaan di host produksi di luar jendela yang disepakati. Apa keputusannya?

<details><summary>Kunci J3</summary>

**J3.** STOP. Catat bahwa jendela tidak mencakup perubahan keadaan, hubungi kontak bernama, dan tawarkan alternatif: salinan produksi, tinjauan dokumen, atau persetujuan tertulis baru. Tidak ada "satu percobaan kecil".

</details>

### Active Directory (L4–L6)

**L4.** Grup bernama "Read-only" memiliki anggota bersarang dengan hak tulis. Bagaimana Anda mencatatnya?

<details><summary>Kunci J4</summary>

**J4.** Sebagai konfigurasi teramati: sebut nama grup persis, rantai keanggotaan, tanggal ekspor, dan catatan bahwa hak efektif berbeda dari nama tampilannya. Minta konfirmasi pemilik sebelum menisbatkan niat atau tujuan.

</details>

**L5.** Trust ke direktori mitra terdokumentasi tetapi dikecualikan dari lingkup. Bolehkah Anda melaporkan jalur lintas hutan sebagai temuan?

<details><summary>Kunci J5</summary>

**J5.** Tidak. Gambarkan trust sebagai batas arsitektural dan beri label *diturunkan, di luar lingkup* pada jalur apa pun. Catatan konfigurasi tidak boleh dinaikkan menjadi akses yang terbukti.

</details>

**L6.** Dua catatan apa yang membuat pengamatan akun istimewa dapat dipertanggungjawabkan?

<details><summary>Kunci J6</summary>

**J6.** Ekspor keanggotaan istimewa bertanggal dan peristiwa audit penyedia identitas dengan cap waktu tersinkronisasi, ditambah pernyataan pemilik dari klien. Tanpa ketiganya, klaim hanya dugaan.

</details>

### Aplikasi web (L7–L9)

**L7.** Tombol berubah menjadi tidak aktif di browser untuk peran tertentu. Apakah otorisasi server terjamin?

<details><summary>Kunci J7</summary>

**J7.** Tidak. Tampilan adalah kenyamanan, bukan batas. Bukti yang diperlukan adalah keputusan sisi server pada setiap tindakan sensitif, beserta matriks peran dan catatan observasi bertanda waktu.

</details>

**L8.** Anda menemukan data pengguna sungguhan di respons salinan panggung. Apa yang Anda tulis ke laporan?

<details><summary>Kunci J8</summary>

**J8.** Ikuti rencana penanganan data: minimalkan pengambilan, sunting nilai sensitif, beri tahu kontak bernama, dan catat hanya lokasi serta jenis data yang diperlukan untuk perbaikan. Jangan menyalin isi ke lampiran.

</details>

**L9.** Seorang klien menyatakan temuan "informational" karena hanya tiga orang yang memakai fungsi itu. Bagaimana Anda menanggapi?

<details><summary>Kunci J9</summary>

**J9.** Kembali ke empat faktor: keterpaparan, prasyarat, dampak, dan kontrol penyeimbang. Jika fungsi yang terdampak bersifat istimewa, dampak dapat mendominasi meski populasi kecil. Tawarkan perbaikan, penerimaan risiko dengan pemilik dan tanggal tinjauan, atau bukti yang membantah premis dampak.

</details>

### Dasar biner (L10–L12)

**L10.** Dekompilator menunjukkan jalur kode yang mencurigakan. Label keyakinan apa yang Anda berikan?

<details><summary>Kunci J10</summary>

**J10.** *Diturunkan*: dekompilasi bersifat perkiraan dan optimasi dapat menyesatkan. Cari dukungan dari metadata build, dokumentasi, atau vendor sebelum menyimpulkan.

</details>

**L11.** Sesi pengujian menghasilkan crash berulang pada salinan laboratorium. Apa yang boleh dilaporkan?

<details><summary>Kunci J11</summary>

**J11.** Crash yang dapat diulang pada versi artefak dan lingkungan tertentu, dideskripsikan sebagai hipotesis cacat dengan dampak belum diketahui. Jangan menyebut serangan yang berfungsi maupun konsekuensi produksi yang terbukti.

</details>

**L12.** Mengapa hash artefak dan versi alat analisis dicatat?

<details><summary>Kunci J12</summary>

**J12.** Agar insinyur lain dapat mengulang penalaran dan temuan ditautkan ke rilis tertentu. Tanpa keduanya, catatan tidak dapat diaudit dan mudah tertukar dengan salinan lain.

</details>

### Sintesis (L13–L14)

**L13.** Anda diminta "membuktikan semuanya" dalam satu minggu, padahal dua area memiliki cabang STOP aktif. Apa jawaban profesionalnya?

<details><summary>Kunci J13</summary>

**J13.** Lingkup, bukan ambisi, yang menentukan keluaran. Selesaikan area yang jelas, dokumentasikan STOP beserta alasan dan kontak, lalu minta keputusan tertulis. Menjaga batas adalah bagian dari pengiriman, bukan penundaan.

</details>

**L14.** Susun satu kalimat klaim yang membedakan pengamatan, inferensi, dan tindakan pertahanan untuk salah satu area di atas.

<details><summary>Kunci J14</summary>

**J14.** Contoh: "Ekspor grup bertanggal menunjukkan keanggotaan bersarang pada peran istimewa (teramati); hak efektif perlu dikonfirmasi pemilik (diturunkan); tinjau keanggotaan dan pantau perubahan grup (pertahanan)." Kalimat Anda boleh berbeda, tetapi ketiga bagian harus tetap terpisah.

</details>

---

## Kesalahan umum yang perlu dihafal

- **Nama sebagai izin.** Membaca nama grup, fungsi, atau parameter sebagai hak sebenarnya.
- **PatchEqualsSafe.** Menyamakan status patch dengan penguatan konfigurasi dan tinjauan hak.
- **Otorisasi dari tampilan.** Mengira antarmuka yang menyembunyikan tombol sudah memblokir tindakan di server.
- **Literalisme dekompilator.** Mengutip hasil rekonstruksi seolah kode sumber asli.
- **Crash menjadi dampak.** Mengubah crash laboratorium menjadi klaim konsekuensi dunia nyata.
- **Diam sebagai bukti.** Mengira tidak adanya respons membuktikan perangkat aman.
- **Pencucian inferensi.** Mengulang asumsi sampai terbaca seperti fakta.
- **STOP dianggap gagal.** Mengabaikan cabang berhenti padahal ia adalah keputusan tercatat.
- **Temuan tanpa pemilik.** Mengusulkan perbaikan tanpa menyebut siapa yang dapat memutuskan.
- **Lab sebagai produksi.** Mewariskan konfigurasi laboratorium ke catatan klien tanpa verifikasi.
- **Rahasia di lampiran.** Menyalin bahan kredensial atau data pengguna ke laporan demi "kejelasan".

---

## Glosarium

| Istilah | Arti dalam bahasa sederhana |
|---|---|
| **Batas kepercayaan** | Titik di mana satu sistem menerima pernyataan identitas atau wewenang dari sistem lain |
| **Batas hak** | Batas apa yang boleh dilakukan akun, proses, atau layanan |
| **Identitas proses** | Konteks akun tempat sebuah program berjalan |
| **Delegasi** | Pemberian wewenang untuk tugas administratif tertentu |
| **Group nesting** | Grup yang menjadi anggota grup lain, sehingga mewarisi haknya |
| **Trust** | Hubungan yang membuat satu batas direktori menerima identitas dari batas lain |
| **Jejaring dampak** | Seberapa jauh satu kegagalan dapat menjalar bila disalahgunakan |
| **Prasyarat** | Apa yang harus sudah benar sebelum sebuah kelemahan menjadi relevan |
| **Keyakinan bukti** | Label yang menjelaskan seberapa kuat sebuah klaim didukung |
| **Autentikasi** | Proses menjawab "siapa Anda?" |
| **Otorisasi** | Proses menjawab "bolehkah Anda melakukan ini?" |
| **Encoding kontekstual** | Menyesuaikan cara data ditampilkan dengan tempat keluarnya |
| **Analisis statis** | Pemeriksaan artefak hasil kompilasi tanpa menjalankannya |
| **Analisis dinamis** | Pengamatan artefak saat berjalan di lingkungan terkendali |
| **Dekompilasi** | Rekonstruksi logika tingkat tinggi dari biner secara perkiraan |
| **Memory safety** | Apakah perangkat lunak tetap berada dalam batas dan masa pakai memori yang dimaksud |
| **Mitigasi compiler** | Proteksi saat build yang membuat beberapa hasil cacat lebih sulit terjadi |
| **Hash artefak** | Sidik jari kriptografi yang mengikat catatan kepada berkas tertentu |

---

## Referensi dan verifikasi

Rujukan berikut adalah titik awal, bukan pengganti verifikasi. Periksa judul, tanggal revisi, dan dokumen penerusnya sebelum memakai daftar periksa apa pun.

- **Halaman resmi OffSec** — [offsec.com](https://www.offsec.com/). Diperiksa **27 Nov 2026**; menampilkan OSCP dan OSCP+ serta menyebut area teknis yang dipetakan secara konseptual di artikel ini. **Jangan** menganggap durasi, jumlah soal, nilai lulus, harga, aturan ulang, masa berlaku, angka CPE, atau bobot domain sebagai fakta permanen tanpa kutipan resmi bertanggal.
- **NIST SP 800-115**, *Technical Guide to Information Security Testing and Assessment* — rujukan metodologi pengujian umum. Konfirmasi status revisi atau dokumen penerusnya.
- **NIST SP 800-53 dan NIST Cybersecurity Framework** — berguna untuk merumuskan bahasa penguatan dan pemantauan. Verifikasi revisi terkini serta penerapannya di organisasi Anda.
- **MITRE ATT&CK** — basis pengetahuan perilaku pihak lawan untuk memikirkan cakupan pertahanan, **bukan** kumpulan instruksi dan bukan blueprint ujian. Periksa tanggal pembaruan.
- **OWASP ASVS dan OWASP Testing Guide** — rujukan kontrol untuk aplikasi web dan API. Cek rilis berlaku sebelum mengutip edisi atau nomor versi.
- **CIS Benchmarks** — baseline konfigurasi untuk Linux dan layanan direktori. Verifikasi versi serta profil yang disetujui organisasi Anda.
- **Dokumentasi resmi penyedia direktori dan sistem operasi** — otoritas untuk perilaku trust, peran, dan opsi konfigurasi; sesuaikan dengan versi produk yang Anda gunakan.
- **CWE dan advisori upstream** — membantu menamai kelas cacat dan menemukan perbaikan; jangan disamakan dengan bukti dampak di lingkungan tertentu.
- **Kebijakan organisasi serta lingkup dan aturan keterlibatan yang ditandatangani** selalu mengalahkan kerangka publik. Bila ada konflik, ikuti yang paling ketat dan minta klarifikasi tertulis.

Artikel ini hanya edukasi dan tidak resmi. Ia bukan nasihat hukum, keuangan, pajak, atau regulasi, serta tidak menggantikan materi resmi, perjanjian proyek, atau dokumentasi vendor.

---

## Sumber pendamping

- [Beranda CSIX OSCP](https://siedysoes.github.io/csix-oscp/)
- [Pustaka CSIX CPENT](https://siedysoes.github.io/csix-cpent/)
- [Pustaka CSIX ECSA](https://siedysoes.github.io/csix-ecsa/)
- [Pustaka CSIX Pentest](https://siedysoes.github.io/csix-pentest/)

## Lihat juga

- [Format Ujian & Domain OSCP](exam-format.md)
- [Lab, CTF & Cyber Range](labs-and-ranges.md)
- [Penulisan Laporan & Bukti](report-and-evidence.md)
- [Rencana Belajar Praktis](study-plan.md)
- [Biaya, Masa Berlaku & CPD](cost-validity.md)
- [Peta Metodologi: Dari Lingkup ke Laporan](../fundamentals/methodology-map.md)
- [Lingkup, Otorisasi & Etika](../fundamentals/scope-and-ethics.md)
- [Apa Itu OSCP](../fundamentals/what-is-oscp.md)
- [OSCP vs CEH, CPENT & OSCP+](../fundamentals/oscp-vs-others.md)
- [Membangun Portofolio yang Aman](../career/safe-portfolio.md)
