# Membangun Portofolio yang Aman

> **Sumber belajar independen dan tidak resmi.** OSCP, OSCP+, PEN-200, OffSec,
> Kali, dan nama produk atau sertifikasi lainnya adalah merek dagang dari
> pemiliknya. Situs CSIX OSCP tidak berafiliasi dengan maupun disetujui oleh
> pemilik merek tersebut, tidak memuat materi kursus resmi, bancsoal, atau
> laboratorium yang direproduksi. Halaman resmi penyelenggara diperiksa pada
> **27 Nov 2026**; segala rincian program harus diverifikasi ulang di sumber
> resminya dan diperlakukan sebagai pengamatan bertanggal. Setiap latihan yang
> dibahas hanya boleh berasal dari sistem yang Anda miliki, range dengan aturan
> yang Anda patuhi, atau penugasan dengan **izin tertulis yang mencakup
> publikasi**. Pengujian hanya boleh dilakukan dengan otorisasi. Artikel ini
> membahas proses, penilaian, bukti, dan pertahanan — tanpa perintah teknis,
> muatan berbahaya, langkah eksploitasi, eskalasi akses, pengelakan, atau
> artefak yang dapat disalahgunakan. Tujuannya edukasi, **bukan nasihat hukum**,
> keuangan, pajak, atau regulasi.

## Tujuan belajar

Setelah menyelesaikan artikel ini Anda seharusnya mampu:

1. Menjelaskan empat fungsi portofolio dan menyebut satu artefak untuk masing-masing.
2. Mengklasifikasikan sebuah artefak ke dalam kategori **aman dibagikan**, **simpan privat**, atau **jangan pernah dipublikasikan** disertai alasannya.
3. Menerapkan pengungkapan minimum pada teks, gambar, dan metadata berkas.
4. Menulis catatan laboratorium yang memuat batas, pengamatan, simpulan, batasan, dan ide pertahanan tanpa menjadi resep teknis.
5. Menangani bukti sejak dibuat hingga keputusan retensi atau pemusnahan dicatat.
6. Menjaga kebersihan situs statis dan repositori, termasuk draf, keluaran build, dan riwayat versi.
7. Menghormati hak cipta, lisensi, dan merek dagang saat menyusun klaim tentang sertifikasi atau pelatihan.
8. Menilai portofolio dengan rubrik peninjau serta menyusun daftar periksa pra-publikasi.

Bila poin 2, 3, dan 8 belum bisa Anda lakukan, menambah artefak hanya menyebarkan risiko. Portofolio yang aman bukan yang paling tebal, melainkan yang paling sengaja.

---

## Untuk apa portofolio ini sebenarnya

Rekrutasi adalah keputusan untuk mempercayakan seseorang pada lingkup kerja dan laporan yang mendorong biaya perbaikan. Portofolio menjawabnya dengan **bukti yang bisa diperiksa**, bukan kata sifat—bukan rak lencana atau album tangkapan layar.

| Fungsi portofolio | Yang dicari pembaca | Pengganti yang lemah |
|---|---|---|
| Membuktikan pertimbangan | Batas yang disebut, titik berhenti yang dipatuhi, asumsi yang dengan sengaja ditolak | Daftar alat yang pernah dipakai |
| Membuktikan komunikasi | Satu pengamatan yang bisa dipahami insinyur sekaligus manajer | Keluaran mentah tanpa penjelasan |
| Membuktikan pembelajaran | Revisi bertanggal dan klaim yang dicabut setelah ditinjau | Dokumen rapi tanpa riwayat |
| Membuktikan kehati-hatian | Detail yang sengaja dihilangkan beserta alasannya | Kalimat "saya bisa melakukan lebih" tanpa bukti |

Tiga pembaca berbeda: **peninjau rekrutmen** mencari bukti dan pengendalian diri, **tim pertahanan** mencari pelajaran kontrol, dan **Anda sendiri** mencari catatan yang tetap bermakna. Satu artefak melayani ketiganya asal sumbernya dinyatakan sejak baris pertama: lab milik sendiri, acara latihan, atau cuplikan yang disetujui.

Portofolio minimum: satu tulisan laboratorium dengan batas tegas, satu peta metodologi atau desain kontrol, dan satu penilaian diri berisi koreksi peninjau. Tiga artefak yang dipahami mengalahkan dua belas yang tidak bisa dijelaskan. Lihat [Karier Setelah OSCP](oscp-careers.md) dan [Peta Metodologi: Dari Lingkup ke Laporan](../fundamentals/methodology-map.md).

**Kejujuran klaim.** Sebutkan tahun dan konteks pelatihan, lalu verifikasi status ke penerbit. Jangan menyajikan program lama seolah aktif dengan nomor versi tertentu. Beban bukti ada pada artefak. Batas otorisasi dibahas di [Lingkup, Otorisasi & Etika](../fundamentals/scope-and-ethics.md).

---

## Apa yang boleh, apa yang ditahan, apa yang tidak pernah

**Artefak** adalah catatan bertanggal yang bisa diperiksa orang lain. Yang membedakan ketiga kategori bukanlah "seberapa teknis" isinya, melainkan **hak Anda atas informasi di dalamnya** dan **siapa yang bisa dirugikan** jika informasi itu menyebar.

| Aman dibagikan | Simpan privat | Jangan pernah dipublikasikan |
|---|---|---|
| Catatan lab dari mesin milik sendiri bernama netral, lengkap dengan pertanyaan, batas, dan tanggal | Catatan mentah berisi jalur berkas asli, nama perangkat rumah, dan draf yang belum ditinjau | Nama pengguna, alamat email, nomor, atau data pribadi orang lain |
| Laporan tersanitasi dengan organisasi sintetis, bukti hasil rekaan, dan pengecualian dinyatakan | Laporan klien yang sedang menunggu persetujuan tertulis atas teks persisnya | Kunci, token, nilai sesi, kata sandi, atau cuplikan data nyata—meski sudah "dicoba" |
| Peta metodologi berupa fase, gerbang keluar, dan artefak yang dihasilkan | Log aktivitas dengan cap waktu asli dan alamat sumber yang dipakai tim | Alamat, domain, atau nama host milik pihak lain, termasuk yang terlihat di latar gambar |
| Desain kontrol berupa asumsi, cara kontrol gagal, dan kondisi verifikasi | Konfigurasi lingkungan kerja yang disalin untuk bahan banding pribadi | Diagram jaringan produksi atau daftar aset yang disusun dari data pihak ketiga |
| Penilaian diri bertanggal yang menyebut klaim yang dicabut setelah tinjauan | Catatan kompetisi sebelum masa larangan publikasi berakhir | Kwitansi aktif, reproduksi persis teka-teki, atau pengenal peserta lain |
| Gambar sintetis yang dibuat ulang dari nol dengan label seragam | Tangkapan asli yang disimpan sesuai kebijakan retensi | Tangkapan asli yang masih memuat tab, notifikasi, wallpaper, atau metadata pengenal |
| Daftar temuan konseptual dengan paparan, prasyarat, dan kontrol penyeimbang | Surat izin, kontrak, dan korespondensi yang mengatur cakupan | Materi kursus, templat vendor, slide resmi, atau dokumen berhak cipta yang bukan karya Anda |
| Refleksi umum tentang kebiasaan kerja dan perbaikan komunikasi | Nama peninjau beserta komentarnya sebelum ia menyetujui disebut | Klaim hasil, skor, atau status sertifikasi yang tidak bisa Anda buktikan |

**Simpan privat** bukan berarti "nanti boleh juga", melainkan "saat ini tidak ada hak untuk membagikannya". Simpan di lokasi yang disetujui, batasi akses, dan catat keputusan retensinya. **Jangan pernah dipublikasikan** berlaku juga untuk lisan dan alat pihak ketiga: sekali cuplikan ditempel ke layanan yang tidak disetujui, kendali atas salinannya hilang.

**Studi kasus sintetis dan fiktif-komposit** diperbolehkan selama diberi label. *Sintetis* berarti lingkungan dan identitas seluruhnya dibuat-buat; *fiktif-komposit* berarti beberapa keadaan digabung tanpa menyiratkan organisasi nyata. Mengganti nama saja tidak cukup: industri, kota, tanggal, dan satu detail langka masih bisa menunjuk ke sumbernya. Jika faktanya berasal dari pekerjaan nyata, tulis di ruang publik hanya bila pemilik menyetujui **teks dan gambar persis sama**, bukan sekadar idenya.

---

## Alur keputusan publikasi

Jalankan lima uji berurutan: **hak berbagi**, **mudarat**, **kemampuan `REDACT`**, **nilai bagi pembaca**, dan **tinjauan orang kedua**. Uji yang gagal tidak dilewati; `STOP` mencatat alasan, `REDACT` mengirim konten ke pemeriksaan ulang, dan `PUBLISH` hanya setelah putaran pengungkapan selesai.

```
              +---------------------------------------------------+
              | Kandidat artefak: VERSI tertentu, bukan "ide"      |
              +-----------------------+---------------------------+
                                      v
              +---------------------------------------------------+
              | 1. Hak berbagi jelas untuk versi ini?              |
              +----+--------------------------------------+-------+
                   | TIDAK                                | YA
                   v                                      v
        +-------------------------+        +--------------------------------+
        | STOP: simpan privat,    |        | 2. Ada pengenal, rahasia, atau |
        | catat alasan, tidak     |        |    data pihak ketiga di dalam? |
        | dipakai sebagai contoh  |        +----+-------------------+-------+
        +-------------------------+             | YA                | TIDAK
                                                v                   v
                                  +----------------------+  +----------------+
                                  | 3. Bisa REDACT tanpa |  | 4. Mengajarkan |
                                  |    hilang pelajaran? |  |    keputusan / |
                                  +--+---------------+---+  |    pertahanan? |
                                     | TIDAK        | YA    +--+---------+--+
                                     v              v          | TIDAK | YA
                           +------------------+  +-----------------+  v      v
                           | STOP: buang atau |  | REDACT: ganti,| [STOP] +------------+
                           | bangun ulang dari|  | regenerasi,   | buang  | 5. Tinjau |
                           | lab sintetis baru|  | hapus metadata| atau   | orang ke-2 |
                           +------------------+  | -> ulang uji 2| simpan +--+-----+--+
                                                 +---------------+ privat  |TIDAK|YA
                                                                           v     v
                                                                    [ STOP:  [ PUBLISH:
                                                                     minta    beri label
                                                                     tinjau    + batas +
                                                                     dulu ]    arsipkan ]
```

`STOP` adalah hasil profesional, bukan kegagalan. Hak yang tidak jelas — aturan kompetisi yang tidak dibaca, ketentuan range yang tidak diperiksa, materi tutor yang bukan milik Anda — dianggap **tidak ada izin**. `REDACT` mengganti identitas lalu memeriksa ulang berkas; bila pelajarannya ikut hilang, bangun latihan dari awal. `PUBLISH` mensyaratkan putaran pengungkapan oleh orang selain pembuat, karena mata segar menangkap detail yang sudah tidak terlihat.

---

## Pengungkapan minimum dan seni redaksi

**Pengungkapan minimum** berarti membagikan hanya rincian yang dibutuhkan pembaca untuk mengambil keputusan. Tentukan pelajarannya lebih dulu, lalu susun bukti yang tidak membawa apa pun selain itu. "Nanti saja diedit" hampir selalu gagal.

| Kelas data | Tindakan bawaan | Pengganti yang aman |
|---|---|---|
| Nama, nama panggilan, alamat email | Hapus | Label peran: operator, peninjau, pemilik |
| Nama host, alamat, domain, proyek internal | Ganti | Label netral buatan sendiri |
| Cap waktu pekerjaan nyata | Perumum | "Minggu kedua latihan" atau tanggal lab milik sendiri |
| Tangkapan antarmuka asli | Buat ulang | Halaman sintetis berlabel, tanpa tautan yang masih hidup |
| Kunci, token, nilai sesi, data pribadi | Tidak pernah ditempel | Kalimat bahwa tidak ada rahasia asli yang dipakai |
| Jalur berkas dan ID organisasi | Ganti | Kategori umum: berkas konfigurasi, aset A |
| Potongan log | Tulis ulang | Satu baris konseptual hasil rekaan |
| Logo dan templat laporan | Singkirkan | Judul polos hasil karya sendiri |
| Metadata, komentar tersemat, data tersembunyi | Buang, lalu verifikasi | Berkas baru diekspor ulang tanpa kolom tersembunyi |
| Riwayat versi | Anggap sudah terpublikasi | Repo bersih yang dimulai dari berkas tersanitasi |

Redaksi gagal secara dapat diprediksi: kotak hitam meninggalkan teks yang masih bisa dipilih, pemotongan menyisakan tab, notifikasi, pantulan, atau wallpaper khas. **Risiko kombinasi** muncul saat industri, kota, tanggal, dan peran yang tampak polos digabung menjadi satu pengenal. Utamakan **regenerasi daripada redaksi**: rancang halaman aman dengan tata letak sama, lalu ambil gambarnya.

Anggap berkas yang terbit bersifat tetap dan masuk cache dalam hitungan menit. Jika tanpa sengaja menjumpai kelemahan pada sistem nyata, berhenti dan laporkan privat melalui kanal resmi pemiliknya; jangan mempublikasikannya atau memberi isyarat halus. Kewajiban pengungkapan ditentukan pemilik sistem dan ketentuan lokal; artikel ini bukan nasihat hukum.

---

## Menulis catatan laboratorium tanpa menjadi resep

Gunakan enam ketukan: **pertanyaan**, **batas** (sistem milik sendiri, pengecualian, kondisi berhenti), **pengamatan** (fakta, tanggal, sumber), **simpulan** (klaim yang dipisahkan dari fakta), **batasan** (apa yang tidak dibuktikan), serta **perubahan pertahanan** (kontrol dan cara mengetahui ia bekerja).

```
Judul:           [netral, tanpa nama target atau klien]
Sumber:          [lab milik sendiri / range terotorisasi / cuplikan disetujui]
Pertanyaan:      [satu kalimat]
Batas:           [termasuk; dikecualikan; kondisi berhenti]
Pengamatan:      [fakta, tanggal, sumber umum]
Simpulan:        [klaim, dipisahkan dari fakta]
Batasan:         [apa yang TIDAK dibuktikan]
Ide pertahanan:  [kontrol yang bisa dipakai pembela]
Verifikasi:      [kondisi yang bisa diamati kemudian]
Umpan balik:     [peran peninjau, tanggal, perubahan yang dibuat]
```

Tulis pada tingkat **kondisi dan sinyal**, bukan langkah. Kalimat "sebuah fungsi internal tidak memiliki pemeriksaan akses dari segmen yang lebih luas" mengajari pembela sama banyaknya tanpa merugikan siapa pun. Tampilkan pula jalur yang gagal: hasil pemindaian yang dibuang, kontrol yang menghentikan Anda, dan asumsi yang ternyata salah.

Peringkatkan temuan sebagai **keputusan beralasan**, bukan label pinjaman: paparan, prasyarat, dampak proses, dan kontrol penyeimbang, dengan catatan bahwa dampak di laboratorium bersifat ilustratif. Sertakan **temuan positif** agar tulisan tidak menjadi katalog kegagalan. Untuk kompetisi, baca aturan lebih dulu, tunggu masa tunggu, dan simpan catatan privat jika ragu. Kwitansi bukan bukti pertimbangan.

Konsep domain — sistem operasi, direktori, aplikasi web, perangkat lunak biner — ditulis aman sebagai **hubungan sebab-akibat dan sinyal**, bukan urutan tindakan. Lihat [Domain Inti: Linux, AD, Web, Binary](../exam/core-domains.md) dan [Penulisan Laporan & Bukti](../exam/report-and-evidence.md).

---

## Penanganan bukti

Bukti adalah **rantaian kepercayaan**. Pembaca harus bisa menjawab: kapan dibuat, dari lingkungan mana, siapa memegangnya, apa yang diubah, dan kapan dimusnahkan. Tanpa itu, gambar rapi hanya klaim tanpa dasar.

```
Disimpan di:        [lokasi privat yang disetujui]
Yang bisa mengakses:[peran, bukan daftar nama]
Dibuat dari:        [lab milik sendiri / range / cuplikan yang disetujui]
Transformasi:       [dibuat ulang / dirumumkan / dihapus; tanggal]
Retensi:            [berapa lama, dan mengapa]
Artefak asli:       [lokasi; tidak ditautkan dari indeks publik]
Pemusnahan:         [penanggung jawab, tanggal atau peristiwa, cara sesuai kebijakan]
```

Simpan berkas mentah terpisah dari versi publik dan beri versi pada setiap turunan. Jangan memindahkan bukti ke layanan pihak ketiga yang belum disetujui. Bila berasal dari penugasan, ikuti rencana penanganan data dalam perjanjian; bila tidak ada perjanjian tertulis, tahan artefaknya.

---

## Etika penamaan dan pengungkapan

Nama adalah bagian dari bukti. **Penamaan aman** membantu pembaca menemukan pelajaran tanpa menghadirkan pihak yang tidak menyetujui publikasi.

| Unsur | Kebiasaan aman | Kebiasaan berisiko |
|---|---|---|
| Judul artefak | Netral, berorientasi pelajaran: "pemisahan peran pada lab sintetis" | Nama klien, inisiatif internal, atau nama perangkat khas |
| Nama perangkat | Label umum yang sama di semua tulisan | Nama panggilan yang kebetulan cocok dengan usaha nyata |
| Nama peninjau | "rekan peninjau, bulan ketiga", setelah ia menyetujui kata "rekan" | Nama lengkap, jabatan, atau kutipan tanpa izin tertulis |
| Nama penyelenggara | Disebut hanya bila aturan mengizinkan dan acara sudah selesai | Tagar atau tautan yang mengarah ke peserta lain |
| Tanggal | Bulan dan tahun, atau "minggu kedua latihan" | Cap waktu yang bisa dicocokkan dengan insiden nyata |
| Klaim sertifikasi | "mempelajari materi OSCP pada [tahun]; verifikasi status ke penerbit" | "OSCP aktif", "lulus dengan skor tertentu", atau rincian ujian yang tidak diverifikasi |
| Kredit materi | "kerangka karya sendiri, terinspirasi referensi publik" | Menyalin diagram, slide, atau templat lalu menghapus atribusi |

Sebelum menyebut nama, tanyakan: **apakah ada izin tertulis**, **nama persisnya**, dan **konteks kalimatnya**. Bila ragu, pakai label peran dan tanggal. Hindari kata "korban" atau "pihak yang gagal": pilihan kata itu sendiri mengandung tuduhan.

---

## Kebersihan situs statis dan repositori

Situs statis dan repositori adalah kanal publikasi, bukan lemari arsip. **Riwayat versi ikut terbit**, demikian pula draf dan hasil build. Mulai dari keadaan bersih dan periksa seluruh keluaran sebelum berbagi.

```
portofolio/
├── README.md                  # indeks: satu baris per artefak + tautan
├── catatan/
│   ├── penanganan-bukti.md    # lokasi, akses, retensi, pemusnahan
│   └── log-tinjauan.md        # peran peninjau, tanggal, koreksi
├── lab-01-web/
│   ├── laporan.md             # narasi enam ketukan yang tersanitasi
│   ├── batas.md               # sistem milik sendiri, pengecualian, berhenti
│   └── bukti/                 # hanya gambar sintetis hasil regenerasi
├── lab-02-jaringan/
│   └── laporan.md
└── desain-kontrol/
    └── pemisahan-peran.md     # diagram + kondisi verifikasi
```

| Unsur situs statis | Kebiasaan aman | Kebocoran umum |
|---|---|---|
| Folder draf | Draf disimpan di luar direktori yang dipublikasikan | Berkas draf ikut terbuild dan bisa diakses lewat tautan langsung |
| Direktori hasil build | Diperiksa sebagai bagian dari rilis | Salinan lama tetap ada karena direktori tidak dibersihkan |
| Halaman indeks | Satu baris ringkas per artefak, tanpa rangkuman data sensitif | Daftar lengkap aset atau daftar klien yang "sekadar contoh" |
| Peta situs dan indeks mesin pencari | Diperbarui setelah konten final | Halaman yang sudah ditarik masih terindeks dan terbaca |
| Pesan komit dan catatan perubahan | Menjelaskan perubahan penalaran | Menyebut nama klien, proyek, atau orang yang tidak boleh disebut |
| Cabang dan direktori | Label umum | Nama inisiatif internal yang dipakai sebagai nama folder |
| Pelacak isu | Pertanyaan peninjau sendiri | Tiket pekerjaan atau percakapan privat yang ditempelkan |
| Contoh konfigurasi | Placeholder dan nilai rekaan | Rahasia asli, alamat internal, atau ID organisasi |
| Log otomatis proses rilis | Dianggap publik dan dibatasi isiannya | Variabel lingkungan atau jejak berkas sensitif tercetak di log |
| Lampiran dan unduhan | Dibuat ulang dari versi tersanitasi | Berkas asli masih bisa diunduh dari tautan lama |

Pesan komit bagian dari jejak bukti; uraikan perubahan penalaran. Berkas yang dihapus di versi terbaru dapat tetap ada di revisi lama: **penghapusan belakangan bukan pembersihan**. Bila riwayat memuat material sensitif, bangun repositori baru dari berkas tersanitasi sejak revisi pertama.

---

## Hak cipta, lisensi, dan merek dagang

Secara bawaan, karya Anda berlaku segala hak yang dicadangkan. Jika ingin mengundang pemanfaatan ulang, nyatakan lisensi eksplisit dan **baca teksnya** sebelum memilih. Anda tidak bisa melisensikan templat klien, materi kursus, logo, atau komentar peninjau—hanya prosa, diagram, dan contoh sintetis karya sendiri.

Dua lapisan merek dagang perlu dibedakan. Nama sertifikasi dan produk disebut sebagai konteks, bukan klaim afiliasi. Materi resmi tidak diunggah: tidak ada bancsoal, ringkasan yang terlalu dekat dengan materi berhak cipta, maupun laboratorium yang direproduksi. Halaman resmi OSCP/OSCP+ diperiksa pada **27 Nov 2026**; periksa lagi ketentuan laboratorium dan aturan publikasi sebelum menulis klaim. Jangan menyatakan durasi ujian, jumlah soal, nilai lulus, harga, aturan ulang, masa berlaku, angka CPD/CPE, atau bobot domain sebagai fakta tanpa kutipan resmi bertanggal. Klaim pemasaran bukan jaminan hasil.

Bila kontrak mewajibkan persetujuan tulisan eksternal, mintalah persetujuan tertulis untuk **teks dan gambar persis sama**; "bicara umum" tidak mencakup publikasi artefak. Peraturan berbeda menurut yurisdiksi; verifikasi lokal. Ini edukasi, bukan nasihat hukum. Lihat [Biaya, Masa Berlaku & CPD](../exam/cost-validity.md) dan [OSCP vs CEH, CPENT & OSCP+](../fundamentals/oscp-vs-others.md).

---

## Cara peninjau membaca portofolio

Peninjau memindai indeks, membuka satu artefak, lalu mengujinya lewat percakapan. Letakkan bukti terkuat di tempat termudah ditemukan. **Pemindaian sembilan puluh detik** mencari judul, label sumber, tanggal, batas, dan tautan yang berfungsi. Pertanyaan lisan — "apa yang tidak Anda lakukan, dan mengapa?" — tidak bisa dipalsukan tata letak rapi.

| Dimensi | 0 — perlu perbaikan | 1 — cukup | 2 — kuat |
|---|---|---|---|
| Kejelasan batas | Tidak ada batas | Batas ada di lampiran | Lingkup, pengecualian, dan kondisi berhenti di halaman pertama |
| Kejujuran sumber | Sumber tidak dinyatakan | Sumber disebut umum | Label lab, tanggal, dan status persetujuan dinyatakan eksplisit |
| Kualitas bukti | Tangkapan tanpa klaim | Satu gambar terhubung ke klaim | Beberapa elemen tersanitasi saling mendukung klaim |
| Penalaran | Simpulan disajikan sebagai fakta | Fakta dan simpulan dipisah | Batasan, prasyarat, dan keyakinan disebut satu per satu |
| Nilai pertahanan | Tidak ada yang bisa diubah pembaca | Satu saran kontrol | Beberapa opsi dengan trade-off, pemilik, dan verifikasi |
| Komunikasi | Istilah teknis tanpa keputusan | Ringkasan untuk satu audiens | Dua ringkasan untuk pembaca teknis dan manajerial |
| Jejak belajar | Satu dokumen tanpa riwayat | Tanggal tanpa revisi | Koreksi bertanggal dan klaim yang dicabut terlihat jelas |
| Tanggapan terhadap tinjauan | Tidak ada tanggapan | Koreksi dicatat | Koreksi diterapkan dan jejaknya terlihat pada versi berikutnya |
| Keselamatan dan pengendalian diri | Detail sensitif "terlupa" | Material privat disebut tanpa alasan | Artefak ditahan beserta alasan dan keputusan tercatat |

Beri nilai 0–2 per dimensi; nilai 0 berarti perbaiki artefak yang ada. Peninjau menerima "bukti disimpan privat" lebih baik daripada laporan "tersanitasi" yang masih menyebut kota klien. Lihat [Lab, CTF & Cyber Range](../exam/labs-and-ranges.md) dan [Rencana Belajar Praktis](../exam/study-plan.md).

---

## Tiga studi kasus fiktif

Ketiga kisah berikut fiktif-komposit dan sengaja tanpa prosedur teknis.

### Kasus 1 — Dewi dan gambar yang terlalu ramai

**Konteks.** Dewi menulis dari laboratorium rumah miliknya. Tidak ada kunci atau data pelanggan, tetapi bilah judul memuat nama yang kebetulan sama dengan usaha lokal, tab memperlihatkan alamat pribadi, notifikasi menyebut jaringan, dan perpaduan cap waktu serta versi perangkat lunak terbilang khas.

**Keterbatasan.** Hak menguji tidak dipertanyakan; yang bukan haknya adalah menyebarkan isyarat pengenal secara permanen. Mengaburkan sebagian teks tidak menghilangkan metadata.

**Keputusan eksplisit.** `REDACT`, lalu `PUBLISH` setelah tinjauan. Dewi menarik draf sebelum terindeks, merancang ulang tampilan sintetis berlabel netral, dan mengambil gambar baru. Gambar lama ditahan secara privat. Halaman pertama menyatakan: "laboratorium rumah sintetis; tidak ada sistem eksternal yang terlibat." Putaran pengungkapan menemukan properti berkas yang terlewat, sehingga ia mengekspor ulang sebelum rilis.

**Apa yang diajarkan.** Kepemilikan laboratorium tidak membuat setiap detail otomatis boleh disebar. Isyarat polos dapat bergabung menjadi pengenal; regenerasi mengalahkan redaksi, dan mencatat artefak yang ditahan menunjukkan pertimbangan.

### Kasus 2 — Bagas dan laporan yang tidak boleh keluar

**Konteks.** Bagas membantu penilaian di konsultan fiktif. Drafnya memuat ID aset, alamat internal, peran staf, cuplikan log, dan logo klien. Surat penugasan mengizinkan pembicaraan umum tetapi diam soal publikasi; kebijakan klien mensyaratkan persetujuan tertulis untuk contoh eksternal.

**Keterbatasan.** Ia tidak bisa menerbitkan laporan itu; mengganti nama tidak membantu karena detail teknisnya terlalu khas. Templat dan logo bukan haknya untuk dilisensikan.

**Keputusan eksplisit.** `STOP` untuk laporan asli; `PUBLISH` untuk tiga artefak tanpa fakta klien. Bagas mengajukan tinjauan tertulis atas draf persisnya; klien menolak. Ia menerbitkan peta metodologi, desain kontrol pemisahan peran, dan refleksi berlabel tentang klaim dampak yang dicabut. Laporan asli tetap di penyimpanan yang disetujui.

**Apa yang diajarkan.** Izin mengerjakan bukan izin menunjukkan. Saat artefak nyata tidak bisa dibagikan, penalaran dan gagasan pertahanan tetap bisa dibagikan. Mengatakan "saya tidak bisa menunjukkan buktinya; ini pelajaran kontrolnya" adalah sikap profesional.

### Kasus 3 — Ayu, acara yang belum selesai, dan situs yang menyimpan draf

**Konteks.** Ayu mengikuti kompetisi fiktif yang melarang publikasi sebelum kegiatan berakhir. Catatannya memuat nama panggilan rekan tim dan tautan platform. Ia mengunggah direktori proyek, lalu menghapus berkas pada komit berikutnya; folder draf juga ikut terbuild.

**Keterbatasan.** Kwitansi tidak membuktikan pertimbangan batas. Ia belum boleh terbit, belum punya peninjau, dan penghapusan di revisi terbaru tidak menghapus revisi lama.

**Keputusan eksplisit.** `STOP` sampai aturan mengizinkan; `REDACT` untuk dua catatan; `PUBLISH` hanya dari repositori baru. Ayu menunggu pengumuman resmi, menulis ulang dua catatan menjadi pelajaran pertahanan, membuang kwitansi, nama panggilan, tautan, dan reproduksi langkah. Bagian batasan menyatakan bahwa teka-teki tidak membuktikan apa pun tentang produksi. Repositori bersih dibuat dari berkas tersanitasi sejak revisi pertama.

**Apa yang diajarkan.** Artefak bernilai adalah penalaran, bukan kwitansi. Patuhi aturan acara dan jangan menganggap riwayat versi atau direktori build sebagai tempat pembuangan aman.

---

## Kesalahan umum yang perlu dihafal

- **Kultus tangkapan layar.** Gambar dianggap bukti, padahal baru bermakna bila dihubungkan ke klaim yang jelas.
- **Pencucian lab.** Kata "lab" dihilangkan agar pekerjaan sintetis terdengar seperti proyek klien.
- **Kekeliruan izin.** Izin menguji disangka otomatis mencakup izin menunjukkan hasilnya.
- **Teater blur.** Teks yang terlihat ditutup, sementara metadata dan riwayat tetap terbuka.
- **Buta kombinasi.** Tempat, tanggal, dan peran lupa dihitung sebagai satu pengenal.
- **Penimbunan kwitansi.** Hasil kompetisi diumumkan tanpa simpulan atau pelajaran pertahanan.
- **Pembengkakan gelar.** Status sertifikasi disebut "aktif" karena terdengar lebih kuat, tanpa verifikasi penerbit.
- **Tulisan bersenjata.** Yang diajarkan adalah rute, bukan kontrol yang menghentikannya.
- **Amnesia riwayat.** Berkas dihapus, tetapi revisi lama dan hasil build tidak diperiksa.
- **Pelanggaran lisensi.** Materi kursus, templat, atau dokumen klien diterbitkan ulang.
- **Spiral kuantitas.** Artefak kesepuluh dibuat, padahal artefak kedua masih perlu diperbaiki.
- **Penghindaran tinjauan.** Terbit tanpa putaran kedua, lalu menyalahkan peninjau ketika ada yang bocor.

---

## Templat dan daftar periksa yang bisa dipakai ulang

Salin struktur berikut ke catatan Anda. Ini kerangka, bukan pekerjaan jadi; nilainya muncul saat diisi dengan jujur.

### Daftar periksa redaksi

- [ ] Sumber dimiliki, sintetis, atau tercakup izin publikasi tertulis.
- [ ] Izin mencakup versi ini persis, termasuk gambar dan kutipan.
- [ ] Tidak ada nama, nama panggilan, alamat email, atau pengenal pribadi tersisa.
- [ ] Tidak ada nama host, alamat, domain, atau nama proyek internal tersisa.
- [ ] Tidak ada kunci, token, nilai sesi, atau data pribadi di mana pun.
- [ ] Gambar dibuat ulang atau diperiksa untuk tab, notifikasi, pantulan, dan latar.
- [ ] Properti berkas, komentar tersemat, dan metadata dibuang serta diverifikasi.
- [ ] Berkas hasil ekspor dibuka kembali setelah pembersihan untuk memastikan hasilnya.
- [ ] Potongan log, bila ada, seluruhnya rekaan dan bersifat konseptual.
- [ ] Logo, templat, dan diagram pihak ketiga dihapus atau diganti.
- [ ] Riwayat versi, draf, dan direktori hasil build hanya memuat konten tersanitasi.
- [ ] Aturan kompetisi dibaca dan masa tunggu telah berakhir.
- [ ] Persetujuan peninjau diperoleh sebelum menyebut atau mengutipnya.
- [ ] Lisensi hanya mencakup material milik sendiri.
- [ ] Label sumber dan batasan terletak di halaman pertama.
- [ ] Orang kedua telah menyelesaikan putaran pengungkapan.
- [ ] Artefak asli privat disimpan di lokasi yang disetujui beserta keputusan retensi.
- [ ] Keputusan `STOP` dicatat beserta alasannya, bila berlaku.

### Templat indeks portofolio

| # | Artefak | Label sumber | Tanggal | Keterampilan | Pelajaran pembela | Tautan | Status tinjauan |
|---|---|---|---|---|---|---|---|
| 01 | | lab milik sendiri / range / cuplikan disetujui | | penalaran, bukti, komunikasi | | | diri / rekan |

```
 Judul:            [nama netral]
 Label sumber:     [lab sintetis / acara latihan / cuplikan disetujui]
 Tanggal:          [YYYY-MM]
 Klaim satu baris: [apa yang dibuktikan artefak ini]
 Batas:            [termasuk; dikecualikan; kondisi berhenti]
 Keterampilan:     [penanganan bukti, penalaran, komunikasi]
 Pelajaran pembela:[ide kontrol yang bisa diambil pembaca]
 Tautan:           [jalur relatif]
 Tinjauan:         [peran peninjau, tanggal, perubahan]
 Status:           [publik / privat — alasan bila privat]
```

### Catatan keputusan pra-publikasi

```
 Artefak:              [nama dan versi]
 Hak berbagi:          [milik sendiri / aturan range / rujukan izin tertulis]
 Cakupan publikasi:    [berkas dan cuplikan yang persis disetujui]
 Uji mudarat:          [siapa yang bisa dikenali atau terdampak]
 Tindakan REDACT:      [dibuat ulang / dihapus / dirumumkan / ditahan]
 Uji kombinasi:        [tempat + tanggal + detail langka sudah diperiksa]
 Peninjau:             [putaran teknis / putaran pengungkapan, tanggal]
 Keputusan:            [PUBLISH / REDACT / STOP] + alasan satu kalimat
 Tanggal tinjau ulang: [kapan dilihat lagi]
```

### Catatan penanganan bukti

```
 Disimpan di:        [lokasi privat yang disetujui]
 Yang bisa mengakses:[peran]
 Retensi:            [berapa lama, dan mengapa]
 Artefak asli:       [lokasi; tidak ditautkan dari indeks publik]
 Pemusnahan:         [penanggung jawab, tanggal atau peristiwa, cara sesuai kebijakan]
```

---

## Latihan per bagian

Jawab sebelum membuka kunci. Latihan ini melatih **keputusan**, bukan hafalan istilah.

### Set A — Klasifikasi

**Q1.** Laporan lab milik Anda memuat gambar dengan nama jaringan rumah. `STOP`, `REDACT`, atau `PUBLISH`?

**Q2.** Seorang klien berkata "silakan bicara saja tentang proyeknya", tetapi tidak menyetujui teks maupun gambar apa pun. Bolehkah Anda menerbitkan laporan yang sudah disanitasi?

**Q3.** Anda menyelesaikan tantangan kompetisi dan aturannya tidak mengatur soal tulisan. Apa langkah berikutnya?

<details>
<summary>Kunci — Set A</summary>

**A1.** `REDACT`: bangun ulang gambar di lingkungan sintetis baru, lalu ulangi putaran pengungkapan termasuk metadata. Jika pelajarannya ikut hilang, bangun ulang latihannya dari awal.

**A2.** Tidak. Persetujuan untuk berbicara bukan persetujuan untuk menerbitkan artefak tertentu. Mintalah persetujuan tertulis atas teks dan gambar yang persis sama, atau terbitkan materi metodologi dan desain kontrol tanpa fakta klien.

**A3.** Anggap ketiadaan aturan sebagai tidak ada izin. Tanyakan penyelenggara dan tunggu, atau simpan privat. Jangan menerbitkan kwitansi aktif maupun reproduksi langkah.

</details>

### Set B — Narasi dan pertahanan

**Q4.** Tulis ulang untuk pembela tanpa memberi resep: "Saya berhasil mencapai fungsi internal yang seharusnya tidak dapat dicapai."

**Q5.** Tulisan Anda menyebut temuan "kritis" hanya karena begitu label alatnya. Apa yang hilang?

**Q6.** Seorang rekan mengatakan klaim dampak Anda tidak didukung. Apa yang Anda ubah lebih dulu?

<details>
<summary>Kunci — Set B</summary>

**A4.** Nyatakan kondisi dan kontrol: sebuah fungsi internal tidak memiliki pemeriksaan akses dari segmen yang lebih luas. Batasi menurut peran dan kebijakan jaringan, lalu verifikasi penugasan peran serta jangkauan segmen. Pisahkan pengamatan, simpulan, dan batasan.

**A5.** Penalaran yang bisa diuji: paparan, prasyarat, dampak pada proses, kontrol penyeimbang, bukti untuk masing-masing, serta catatan bahwa lingkungannya adalah laboratorium. Label pinjaman bukan argumen yang bisa dibantah.

**A6.** Kembali ke premis, bukan kata sifatnya. Tulis apa yang diamati, apa yang disimpulkan, dan bukti tambahan apa yang dibutuhkan. Cabut atau batasi klaim, lalu catat koreksinya di log tinjauan.

</details>

### Set C — Repositori dan situs statis

**Q7.** Sebuah berkas sensitif terkomit di awal lalu dihapus kemudian. Apakah repositorinya aman untuk dipublikasikan?

**Q8.** Berkas mana yang boleh Anda beri lisensi atas nama sendiri?

**Q9.** Tempat kerja mewajibkan tinjauan tulisan eksternal yang berkaitan dengan pekerjaan. Anda ingin menerbitkan pelajaran dari masa kerja tersebut. Apa yang Anda lakukan?

<details>
<summary>Kunci — Set C</summary>

**A7.** Tidak. Revisi awal masih menyimpannya. Mulai repositori bersih dengan berkas tersanitasi sejak revisi pertama, periksa seluruh riwayat, dan pastikan draf serta hasil build tidak ikut terbit.

**A8.** Hanya apa yang memang milik Anda: prosa, diagram, dan contoh sintetis karya sendiri. Templat klien, materi kursus, logo, serta komentar peninjau bukan hak Anda untuk dilisensikan.

**A9.** Ajukan tinjauan tertulis dengan draf persisnya. Bila persetujuan ditolak, terbitkan hanya metodologi atau desain kontrol umum tanpa fakta tempat kerja maupun klien. Jangan memparafrasekan rahasia menjadi "fiksi".

</details>

### Set D — Peninjau dan akurasi

**Q10.** Peninjau tidak bisa membedakan artefak mana yang merupakan lab dari indeks. Apa yang Anda perbaiki pertama?

**Q11.** Anda menulis klaim sertifikasi dengan menyebut format dan angka yang tidak Anda verifikasi. Apa yang salah?

**Q12.** Seorang pewawancara meminta contoh nyata, sementara Anda hanya punya pekerjaan sintetis. Apa yang Anda katakan?

<details>
<summary>Kunci — Set D</summary>

**A10.** Tambahkan label sumber, tanggal, dan baris batas pada setiap entri indeks. Perbaiki halaman artefak paling kuat terlebih dahulu, bukan menambah proyek baru.

**A11.** Klaim itu bisa menyesatkan. Verifikasi ke halaman resmi penyelenggara, perlakukan hasilnya sebagai pengamatan bertanggal, lalu tulis kembali sebagai konteks belajar atau hilangkan angka tersebut. Jangan mengarang rincian.

**A12.** Katakan terus terang bahwa itu laboratorium sintetis, lalu jelaskan batas, pengamatan, simpulan, batasan, dan perubahan pertahanan. Kejujuran sumber justru meningkatkan nilai bukti.

</details>

### Set E — Situasi batas

**Q13.** Anda menemukan kelemahan pada sistem nyata saat mencoba konfigurasi laboratorium. Bagaimana Anda memperlakukannya dalam portofolio?

**Q14.** Sebuah gambar sudah diblur, tetapi properti berkas masih memuat nama pengguna. Apakah putaran pengungkapan selesai?

**Q15.** Rekan peninjau ingin disebut namanya sebagai apresiasi. Apa yang sebaiknya Anda tanyakan sebelum menulisnya?

**Q16.** Anda ingin memamerkan kolaborasi dengan tim lain, tetapi hanya memiliki izin menguji, bukan izin publikasi. Apa keputusannya?

<details>
<summary>Kunci — Set E</summary>

**A13.** `STOP`. Berhenti dan laporkan secara privat melalui kanal resmi pemilik sistem. Jangan mempublikasikan, memberi isyarat, atau menjadikannya bahan portofolio.

**A14.** Belum. Properti berkas dan data tersemat bagian dari pengungkapan. Buang metadata, ekspor ulang, buka kembali hasilnya, lalu minta putaran kedua.

**A15.** Apakah ia memberi izin tertulis untuk disebut, dengan nama persis dan konteks yang disetujui? Bila ragu, gunakan label peran dan tanggal saja.

**A16.** `STOP` untuk artefak bersama. Minta persetujuan publikasi dari pemiliknya untuk versi persisnya; bila tidak ada, terbitkan hanya pelajaran umum karya sendiri.

</details>

---

## Glosarium

| Istilah | Arti dalam bahasa sehari-hari |
|---|---|
| **Artefak** | Catatan bertanggal yang bisa diperiksa orang lain untuk menilai kerja Anda |
| **Batas** | Garis antara hal yang boleh Anda uji atau bagikan dan yang tidak |
| **Pengungkapan minimum** | Membagikan hanya rincian yang dibutuhkan pembaca untuk mengambil keputusan |
| **Risiko kombinasi** | Pengenalan kembali yang terjadi saat beberapa detail yang tampak polos digabungkan |
| **Regenerasi** | Membuat ulang bukti bersih alih-alih mengedit berkas asli |
| **Sanitasi** | Menghapus atau mengganti detail pengenal sebelum membagikan sesuatu |
| **`STOP`** | Keputusan sadar untuk tidak mempublikasikan, beserta alasan yang dicatat |
| **`REDACT`** | Mengganti, membuat ulang, dan memeriksa ulang sebelum layak dipertimbangkan |
| **`PUBLISH`** | Publikasi hanya setelah hak, mudarat, dan tinjauan orang kedua lolos |
| **Putaran pengungkapan** | Tinjauan yang hanya fokus pada apa yang dibocorkan artefak |
| **Pencucian lab** | Menyajikan pekerjaan sintetis seolah pekerjaan klien nyata |
| **Temuan positif** | Kontrol yang bekerja dan layak dicatat |
| **Izin publikasi** | Persetujuan eksplisit untuk membagikan material tertentu kepada audiens tertentu |
| **Keputusan retensi** | Pilihan tertulis tentang lama penyimpanan bukti dan kapan ia dimusnahkan |
| **Penalaran beralasan** | Penilaian yang menunjukkan paparan, prasyarat, dampak, dan kontrol penyeimbang |
| **Kebersihan situs statis** | Kebiasaan memastikan draf, hasil build, dan berkas lama tidak ikut terbit |

---

## Referensi dan verifikasi

- **Situs resmi penyelenggara OSCP dan OSCP+** — [offensive-security.com](https://www.offensive-security.com/). **Catatan:** sumber status program dan ketentuan laboratorium; halaman diperiksa 27 Nov 2026. **Verifikasi:** jangan menyalin rincian ujian, harga, atau masa berlaku tanpa kutipan bertanggal; baca ulang sebelum mengklaim.
- **NIST SP 800-115** — [csrc.nist.gov](https://csrc.nist.gov/). **Catatan:** kerangka proses asesmen, bukan pengganti perjanjian. **Verifikasi:** cek status terkini dan dokumen penggantinya.
- **NIST NICE SP 800-181** — [csrc.nist.gov](https://csrc.nist.gov/). **Catatan:** kosakata peran dan keterampilan untuk pembaca nonteknis. **Verifikasi:** periksa revisi terbaru sebelum mengutip kategori.
- **OWASP ASVS dan Testing Guide** — [owasp.org](https://owasp.org/). **Catatan:** bingkai ide pertahanan, bukan daftar langkah. **Verifikasi:** konfirmasi rilis terbaru.
- **MITRE ATT&CK** — [attack.mitre.org](https://attack.mitre.org/). **Catatan:** peta perilaku untuk berpikir defensif. **Verifikasi:** periksa pembaruan terkini.
- **PTES** — [ptes.com](https://www.ptes.com/). **Catatan:** struktur penugasan dan hasil yang bisa ditinjau. **Verifikasi:** praktik berubah; baca materi yang berlaku sekarang.
- **Dokumentasi git dan penerbitan situs statis** — [docs.github.com](https://docs.github.com/). **Catatan:** penghapusan di versi terbaru tidak menghapus revisi lama; cache dapat menyimpan salinan. **Verifikasi:** dokumentasi berubah; baca yang terkini.
- **Creative Commons** — [creativecommons.org](https://creativecommons.org/). **Catatan:** hanya untuk karya sendiri, bukan materi orang lain atau logo. **Verifikasi:** baca teks lisensi sebelum memilih.
- **Kebijakan tempat kerja, kontrak, surat penugasan, aturan kompetisi, ketentuan privasi lokal** — lebih utama dari metodologi publik. **Catatan:** berbeda menurut organisasi dan yurisdiksi. **Verifikasi:** periksa lokal; ini edukasi, bukan nasihat hukum.

Artikel ini hanya untuk pembelajaran. Ia tidak menggantikan materi resmi, perjanjian penugasan terotorisasi, atau pertimbangan profesional yang memenuhi syarat.

## Tautan pendamping

Halaman berikut memakai placeholder `https://siedysoes.github.io/...`; ganti pemilik repositori sebelum penempatan:

- [Membangun Portofolio yang Aman](https://siedysoes.github.io/csix-oscp/id/career/safe-portfolio.html)
- [Karier Setelah OSCP](https://siedysoes.github.io/csix-oscp/id/career/oscp-careers.html)
- [Sertifikasi & Skill Berikutnya](https://siedysoes.github.io/csix-oscp/id/career/next-steps.html)
- [Penulisan Laporan & Bukti](https://siedysoes.github.io/csix-oscp/id/exam/report-and-evidence.html)
- [Lab, CTF & Cyber Range](https://siedysoes.github.io/csix-oscp/id/exam/labs-and-ranges.html)

## Lihat juga

- [Apa Itu OSCP](../fundamentals/what-is-oscp.md)
- [OSCP vs CEH, CPENT & OSCP+](../fundamentals/oscp-vs-others.md)
- [Lingkup, Otorisasi & Etika](../fundamentals/scope-and-ethics.md)
- [Peta Metodologi: Dari Lingkup ke Laporan](../fundamentals/methodology-map.md)
- [Format Ujian & Domain OSCP](../exam/exam-format.md)
- [Lab, CTF & Cyber Range](../exam/labs-and-ranges.md)
- [Domain Inti: Linux, AD, Web, Binary](../exam/core-domains.md)
- [Penulisan Laporan & Bukti](../exam/report-and-evidence.md)
- [Rencana Belajar Praktis](../exam/study-plan.md)
- [Biaya, Masa Berlaku & CPD](../exam/cost-validity.md)
- [Karier Setelah OSCP](oscp-careers.md)
- [Sertifikasi & Skill Berikutnya](next-steps.md)
