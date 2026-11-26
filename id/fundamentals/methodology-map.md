# Peta Metodologi: Dari Lingkup ke Laporan

> **Sumber belajar independen dan tidak resmi.** OSCP, OSCP+, PEN-200, OffSec, Kali, dan nama kredensial atau produk lainnya adalah merek dagang milik pemiliknya. Situs ini tidak berafiliasi dengan OffSec, tidak memuat materi kursus resmi, bocoran soal, maupun reproduksi laboratorium. Halaman PEN-200 OffSec ditinjau **27 Nov 2026** dan menampilkan **OSCP** serta **OSCP+**; rincian seperti format ujian, masa berlaku, dan perpanjangan dapat berubah, jadi verifikasi sendiri di [halaman resmi](https://www.offsec.com/courses/pen-200/). Artikel ini edukatif dan **bukan nasihat hukum**, keuangan, pajak, maupun regulasi.

> **Batas artikel ini.** Setiap aktivitas yang dibayangkan di sini mengandaikan laboratorium milik sendiri atau sistem dengan **izin tertulis eksplisit**. Fokusnya adalah **untuk apa sebuah fase ada**, keputusan apa yang diambil, dan bukti apa yang sah — bukan cara melakukan serangan. Tidak ada perintah, payload, langkah eksploitasi, resep eskalasi hak, teknik penghindaran deteksi, prosedur pivoting, atau weaponisasi. Jika sebuah fase perlu diterjemahkan menjadi tindakan teknis, lakukan itu hanya di lingkungan yang disetujui dan sesuai kebijakan pemilik sistem.

---

## Tujuan pembelajaran

Setelah menyelesaikan artikel ini, pembaca seharusnya mampu:

1. Menjelaskan metodologi sebagai **rangkaian gerbang keputusan**, bukan sekadar urutan nama fase.
2. Menyebutkan dua belas fase dari otorisasi hingga uji ulang, beserta tujuan dan artefak utamanya.
3. Membedakan penghentian kerja (**STOP**), penjedaan untuk klarifikasi (**HOLD**), dan pelanjutan kerja (**LANJUT**), serta mengetahui siapa yang mengonfirmasi tiap status.
4. Menjelaskan peran pengumpulan informasi pasif dan aktif secara konseptual, tanpa mengubah pengamatan menjadi klaim yang berlebihan.
5. Memperlakukan enumerasi sebagai disiplin bernalar: menyaring, memberi label keyakinan, dan mencatat hal yang justru *ditolak*.
6. Mengubah pengamatan menjadi hipotesis yang dapat digugurkan, lalu menjadi temuan dengan penalaran dampak yang dapat dibantah secara sehat.
7. Menyusun log fase yang memungkinkan orang lain meninjau keputusan tanpa hadir saat pengujian berlangsung.
8. Menjelaskan mengapa dialog perbaikan dan uji ulang mengubah laporan menjadi perubahan nyata.

---

## Membaca peta ini

Tiga gagasan mendasari seluruh peta. **Pertama**, sebuah fase bukan daftar kegiatan; ia adalah **pertanyaan yang harus dijawab sebelum fase berikutnya bermakna**. **Kedua**, setiap fase menghasilkan **artefak** — catatan yang bisa dibaca orang lain. Tanpa artefak, fase itu secara praktis tidak pernah terjadi. **Ketiga**, frasa "menaikkan pekerjaan" dalam artikel ini berarti **eskalasi kepada orang yang berwenang**, bukan menaikkan intensitas teknis. Ketika batas kabur, jawabannya adalah bertanya, bukan mencoba lebih keras.

Empat label status dipakai konsisten:

| Status | Arti | Contoh pemicu | Siapa yang mengonfirmasi |
|---|---|---|---|
| **LANJUT** | Gerbang terpenuhi; fase berikutnya boleh dimulai | Lingkup tertulis tersedia, artefak lengkap | Penguji, dengan catatan tertulis |
| **HOLD** | Kerja dijeda sampai ada klarifikasi | Aset asing, jendela bentrok, data sensitif muncul | Kontak klien atau pemilik aset |
| **STOP** | Tidak ada aktivitas lanjutan sampai izin atau kondisi diperbaiki | Otorisasi tidak jelas, kondisi henti tercapai | Penandatangan yang berwenang |
| **PUBLISH** | Hasil boleh disampaikan ke pihak yang dituju | Tinjauan fakta selesai, ketidaksepakatan tercatat | Klien dan penguji bersama |

Label **keyakinan** juga penting. Pisahkan secara tegas antara **fakta** (sesuatu teramati pada waktu dan sumber tertentu), **inferensi** (kesimpulan yang masuk akal), dan **asumsi** (hal yang belum diverifikasi). Sebuah inferensi tidak berubah menjadi fakta hanya karena ia terdengar elegan.

---

## Peta dua belas fase sekilas

Tabel berikut adalah ringkasan. Fase 1–2 bersifat administratif, Fase 3–5 observasional dan analitis, Fase 6–8 menentukan apa yang layak diklaim, dan Fase 9–12 mengubah klaim menjadi perubahan organisasi. Melewati bagian awal atau bagian akhir inilah yang paling sering membuat sebuah engagement gagal memberi manfaat.

| # | Fase | Tujuan | Artefak utama | Kondisi berhenti / eskalasi |
|---|---|---|---|---|
| 1 | Otorisasi & lingkup | Mengubah permintaan kabur menjadi kesepakatan tertulis | Pernyataan lingkup, aturan keterlibatan, matriks kontak | Izin tidak tertulis → **STOP**; pihak ketiga → **HOLD** |
| 2 | Perencanaan | Menerjemahkan batas menjadi rencana yang bisa dijalankan dan dihentikan | Jadwal jendela, pemicu eskalasi, rencana data | Jendela/kontak belum pasti → **HOLD** |
| 3 | Informasi pasif | Memetakan apa yang sudah terlihat tanpa menyentuh sistem | Register sumber berlabel keyakinan | Sumber di luar kesepakatan → **HOLD** |
| 4 | Informasi aktif | Mengubah petunjuk menjadi pengamatan yang tercatat | Log aktivitas berwaktu dan bersumber | Intensitas di luar perjanjian → **STOP** |
| 5 | Enumerasi bernalar | Membangun inventaris dan menyaring yang relevan | Tabel aset, register diterima/ditolak | Aset asing → **HOLD**, bukan diselidiki |
| 6 | Hipotesis | Merumuskan klaim kontekstual yang bisa digugurkan | Tabel hipotesis dengan prasyarat dan kontrol | Hanya bersumber label alat → **HOLD** |
| 7 | Validasi terkontrol | Menjawab hipotesis dengan tindakan minimum yang memadai | Paket bukti per hipotesis | Kondisi henti tercapai → **STOP** |
| 8 | Penalaran dampak | Menjelaskan pentingnya temuan tanpa melebarkan akses | Peta dampak berlabel status | Rantai teoretis → **HOLD** ditandai asumsi |
| 9 | Dokumentasi | Menjaga rantai penjagaan bukti sejak awal | Log fase, kartu bukti, register versi | Bukti tanpa sumber/waktu → **HOLD** |
| 10 | Pelaporan | Mengubah bukti menjadi keputusan yang bisa dibaca | Ringkasan, kartu temuan, peringkat beralasan | Tinjauan fakta belum selesai → **HOLD** |
| 11 | Dialog perbaikan | Menyepakati opsi perbaikan, pemilik, dan kriteria uji ulang | Matriks opsi + trade-off + target | Pemilik tidak ada → **HOLD** |
| 12 | Uji ulang & penutupan | Memastikan perbaikan bekerja dan siklus berikutnya lebih tajam | Hasil retes, risiko diperbarui, pembelajaran | Kriteria diubah diam-diam → **STOP** |

Perhatikan bahwa **dokumentasi bukan fase terakhir yang dikerjakan belakangan**. Ia berjalan berdampingan dengan semua fase lain; Fase 9 dalam tabel menandai titik di mana catatan yang tersebar dirapikan menjadi satu rantai penjagaan yang koheren.

---

## Diagram alur: loop umpan balik dan cabang STOP / HOLD / PUBLISH

Panah di bawah menggambarkan **alur keputusan**, bukan prosedur teknis. Setiap cabang kembali ke fase sebelumnya sampai gerbangnya benar-benar terpenuhi.

```
                    [Permintaan / gagasan pengujian]
                                  |
                                  v
                 +--------------------------------+
                 | F1 Otorisasi & lingkup jelas?  |
                 +---+----------------------+-----+
                     | TIDAK                | YA
                     v                      v
             [STOP: tidak ada        +-------------------------------+
              pekerjaan teknis;      | F2 Rencana & jendela setuju?  |
              minta tertulis]        +---+----------------------+----+
                                         | TIDAK                | YA
                                         v                      v
                                  [HOLD: klarifikasi      +------------------------------+
                                   kontak/jendela]        | F3 Informasi pasif tercatat  |
                                                          +---+---------------------+---+
                                                              | meragukan           | YA
                                                              v                     v
                                                       [HOLD: tanya           +------------------------------+
                                                        kepemilikan]          | F4 Informasi aktif sesuai RoE|
                                                                              +---+---------------------+---+
                                                                                  | batas terlampaui   | YA
                                                                                  v                    v
                                                                           [STOP: jeda +        +------------------------------+
                                                                            kontak bernama]     | F5 Enumerasi → inventaris    |
                                                                                               +---+---------------------+---+
                                                                                                   | asing              | YA
                                                                                                   v                    v
                                                                                            [HOLD: eskalasi    +------------------------------+
                                                                                             aset]             | F6 Hipotesis berperingkat    |
                                                                                                              +---+---------------------+---+
                                                                                                                  | lemah               | YA
                                                                                                                  v                    v
                                                                                              +----------[CATAT: gugurkan]  +------------------------------+
                                                                                              |                             | F7 Validasi: bukti minimum    |
                                                                                              |                             +---+---------------------+---+
                                                                                              |                                 | kondisi henti      | YA
                                                                                              |                                 v                    v
                                                                                              |                          [STOP: henti +       +------------------------------+
                                                                                              |                           lapor kontak]     | F8 Penalaran dampak          |
                                                                                              |                                             +---+---------------------+---+
                                                                                              |                                                 | spekulatif          | YA
                                                                                              |                                                 v                    v
                                                                                              |                                          [HOLD: beri label   +------------------------------+
                                                                                              |                                           "asumsi"]        | F9 Dokumentasi / rantai bukti|
                                                                                              |                                                            +--------------+---------------+
                                                                                              |                                                                           v
                                                                                              |                                                            +------------------------------+
                                                                                              |                                                            | F10 Pelaporan → review fakta |
                                                                                              |                                                            +---+----------------------+---+
                                                                                              |                                                                | fakta dibantah       | disetujui
                                                                                              +---------------------------------------------------------------+                      |
                                                                                                 (kembali ke F6/F7: perbaiki bukti)                            v
                                                                                                                                                +------------------------------+
                                                                                                                                                | F11 Dialog perbaikan         |
                                                                                                                                                +---+----------------------+---+
                                                                                                                                                    | tanpa pemilik        | sepakat
                                                                                                                                                    v                      v
                                                                                                                                             [HOLD: tunjuk      +------------------------------+
                                                                                                                                              pemilik]          | F12 Retes & penutupan        |
                                                                                                                                                                +---+----------------------+---+
                                                                                                                                                                    | gagal            | lolos
                                                                                                                                                                    v                  v
                                                                                                                                                        [HOLD: tetap terbuka]  [PUBLISH: laporan akhir]
                                                                                                                                                                                        |
                                                                                                                                                                                        v
                                                                                                                                                        [Siklus berikutnya → kembali ke F1]
```

Cabang **CATAT: gugurkan** bukan kegagalan. Ia justru menunjukkan penyaringan bekerja: item yang tidak relevan dikeluarkan dengan alasan, sehingga perhatian pembaca laporan tidak tercurah pada noise.

---

## Fase 1 — Otorisasi dan lingkup

**Tujuan.** Mengubah kalimat kabur seperti "tolong uji keamanan kami" menjadi kesepakatan yang melindungi penguji maupun organisasi. Lingkup menjawab *apa dan siapa*, sedangkan aturan keterlibatan menjawab *bagaimana, kapan, dan sampai batas mana*. Keduanya tidak boleh dipertukarkan.

**Artefak.** Pernyataan lingkup berisi inklusi dan eksklusi yang tidak ambigu; aturan keterlibatan berisi jendela, zona waktu, teknik yang disetujui, kondisi henti, dan penanganan data; matriks kontak berisi nama utama, darurat, dan pemberi keputusan; serta lampiran perubahan tertulis.

**Berhenti atau eskalasi.** Tanpa otorisasi tertulis dari orang yang memang berwenang: **STOP**, tidak ada pekerjaan teknis sama sekali. Domain yang ternyata memuat portal pihak ketiga: **HOLD** dan tanyakan. Permintaan perluasan lewat obrolan: **HOLD** sampai lampiran perubahan ditandatangani.

Kesalahan paling sering adalah mengira sebuah domain otomatis mencakup seluruh subdomainnya, atau menganggung staging pasti aman karena "cuma staging". Tulis identitas aset dengan presisi, termasuk tenant cloud dan layanan bersama. Pesan pertahanannya sederhana: organisasi yang tidak bisa menyebut asetnya dengan presisi biasanya juga tidak bisa melindunginya dengan presisi.

---

## Fase 2 — Perencanaan

**Tujuan.** Menerjemahkan batas yang sudah disepakati menjadi rencana kerja yang realistis, termasuk cara menghentikannya. Rencana yang hanya berisi target tanpa jadwal, kontak, dan kriteria berhenti bukanlah rencana; ia adalah harapan.

**Artefak.** Jadwal jendela dengan zona waktu, daftar *check-in* berkala, pemicu eskalasi yang didefinisikan lebih awal, rencana penanganan data (lokasi, kerahasiaan, retensi, penghancuran), serta kriteria keluar untuk tiap fase.

**Berhenti atau eskalasi.** Jendela bertabrakan dengan operasi bisnis penting, kontak darurat tidak dapat dihubungi, atau kriteria uji ulang tidak pernah dirumuskan: **HOLD** sampai rencana diperbaiki.

Perencanaan juga menetapkan "satu sumber kebenaran" untuk versi draf dan keputusan. Tanpa itu, dua orang bisa mengerjakan hipotesis yang berbeda dengan nama proyek yang sama. Rencana yang baik sengaja membosankan: siapa melakukan apa, kapan, dan jika apa terjadi, siapa yang dipanggil.

---

## Fase 3 — Pengumpulan informasi pasif

**Tujuan.** Memahami apa yang dapat dipelajari dari sumber yang sudah tersedia tanpa menyentuh sistem target. Fase ini menjawab: apa yang sudah diketahui orang luar, dan apakah keterbukaan itu memang disengaja?

**Artefak.** Register sumber berisi butir pengamatan, alamat sumber, tanggal dilihat, tingkat keyakinan, relevansi, dan tindak lanjut; ditambah catatan terpisah untuk inferensi awal.

**Berhenti atau eskalasi.** Sumber berada di luar daftar yang disepakati, atau pengamatan mengarah ke pihak ketiga: **HOLD**. Data pribadi staf yang tidak diperlukan: jangan dimasukkan ke laporan.

Dokumentasi lama yang menyebut perangkat lunak tertentu adalah petunjuk, bukan bukti bahwa perangkat itu masih dipakai. Mencatatnya sebagai keyakinan rendah jujur dan berguna; mengubahnya menjadi kesimpulan tanpa verifikasi tidak. Fase ini melatih kerendahan intelektual sekaligus memberi klien gambaran tentang jejak publik mereka.

---

## Fase 4 — Pengumpulan informasi aktif

**Tujuan.** Mengubah petunjuk menjadi pengamatan yang dapat ditelusuri, melalui interaksi yang **masuk dalam batas yang disepakati**. Secara konseptual, ini adalah langkah dari "kata orang" menjadi "kami amati sendiri pada waktu tertentu".

**Artefak.** Log aktivitas berisi cap waktu, sumber pengamat, cakupan yang disepakati, dan hasil pengamatan; catatan ketidaksesuaian antara informasi pasif dan kenyataan lapangan.

**Berhenti atau eskalasi.** Intensitas, frekuensi, atau cakupan di luar aturan keterlibatan: **STOP**. Sistem berperilaku tidak stabil atau muncul aset yang tidak dikenal: **HOLD** dan hubungi kontak bernama.

Kecepatan dan waktu adalah bagian dari kesepakapan, bukan detail sepele. Pengaturan bawaan apa pun tidak otomatis aman di lingkungan produksi. Prinsip yang dipakai adalah **tindakan minimum yang memadai**: sebelum melakukan sesuatu, tanyakan apa tindakan paling kecil yang masih bisa menjawab pertanyaan.

---

## Fase 5 — Enumerasi sebagai disiplin bernalar

**Tujuan.** Membangun inventaris yang dapat dipertanggungjawabkan dan menyaring mana yang relevan. Enumerasi bukan perlombaan mengumpulkan sebanyak-banyaknya, melainkan latihan mengajukan pertanyaan yang tajam dan menolak jawaban yang tidak cocok.

**Artefak.** Tabel aset dan layanan, daftar ketidaksesuaian terhadap inventaris klien, register "diterima / ditolak / belum dijelaskan", serta catatan **temuan positif** berupa kontrol yang berhasil mencegah akses.

**Berhenti atau eskalasi.** Aset yang terlihat tetapi tidak ada di registri klien: **HOLD** untuk konfirmasi kepemilikan; jangan menyelidikinya sendiri. Inventaris yang terus tumbuh tanpa pembersihan: **HOLD** dan rapikan dulu.

Dua pembeda yang sering tertukar adalah **terlihat** dan **milik klien**, serta **tidak ada temuan** dan **kontrol bekerja**. Antarmuka administrasi yang tidak dapat dijangkau dari luar bukan kekosongan informasi — itu bukti segmentasi berfungsi dan layak ditulis di laporan.

---

## Fase 6 — Pembentukan hipotesis

**Tujuan.** Mengubah sekumpulan pengamatan menjadi sedikit klaim kontekstual yang bisa diuji **dan bisa digugurkan**. Hipotesis yang baik menyebut bukti pendukung, bukti yang bertentangan, prasyarat, proses bisnis yang tersentuh, serta kontrol penyeimbang yang sudah ada.

**Artefak.** Tabel hipotesis berisi kandidat kelemahan, bukti dua arah, prasyarat, kontrol penyeimbang, dampak bisnis yang mungkin, prioritas sementara beserta alasannya, dan keputusan: uji atau gugurkan.

**Berhenti atau eskalasi.** Kandidat hanya bersumber dari label alat atau kecocokan versi: **HOLD**, lengkapi konteks dulu. Daftar membengkak sampai tidak bisa dibaca: **HOLD** dan lakukan prioritas ulang.

Menuliskan alasan mengapa sebuah item *digugurkan* sama pentingnya dengan alasan mengapa item lain diuji. Tanpa itu, auditor tidak dapat membedakan penyaringan yang disengaja dari kelalaian. Kalimat profesional di sini bukan "ada kelemahan di sini", melainkan "ada kandidat kelemahan di sini, tetapi jangkauannya terbatas, prasyaratnya tinggi, dan kontrol X sudah mengurangi dampaknya".

---

## Fase 7 — Validasi terkontrol

**Tujuan.** Menjawab hipotesis terpilih dengan bukti **paling kecil yang cukup**, di lingkungan dan jendela yang disepakati. Validasi menanyakan: apakah klaim ini benar-benar berdampak, dan apa bukti minimum yang membuktikannya tanpa mengumpulkan data yang tidak perlu?

**Artefak.** Satu paket bukti per hipotesis berisi pertanyaan yang dijawab, observasi apa adanya, cap waktu dan zona waktu, sumber yang disepakati, batas yang dipatuhi, serta status **teramati / diasumsikan / ditolak**.

**Berhenti atau eskalasi.** Kondisi henti tercapai: **STOP** segera, beri tahu kontak, catat kejadian, dan jangan lanjut sebelum ada izin tertulis baru. Bukti memerlukan data sensitif: **HOLD** dan minta keputusan penyauntingan.

Jika bukti hanya mendukung teori, tulis sebagai asumsi — jangan dipaksa menjadi temuan. Mengumpulkan "satu bukti lagi" setelah kondisi henti tercapai adalah pelanggaran disiplin, bukan ketelitian.

---

## Fase 8 — Penalaran dampak

**Tujuan.** Menjelaskan mengapa sebuah temuan penting dengan memetakan **jejaring dampak** secara konseptual: batas kepercayaan yang dilintasi, sistem yang secara logis tersentuh, dan kontrol yang menghentikan langkah berikutnya. Fase ini **tidak** memerlukan perluasan akses.

**Artefak.** Peta jalur berlabel, penilaian empat faktor — keterpaparan, prasyarat, dampak proses bisnis, dan kontrol penyeimbang — serta narasi satu paragraf yang dapat dibaca orang yang tidak hadir saat pengujian.

**Berhenti atau eskalasi.** Rantai hanya mungkin secara teoretis: **HOLD**, beri label "asumsi, tidak ditunjukkan". Keinginan untuk berpindah ke sistem lain demi "melengkapi cerita": **STOP**.

Kontrol yang berhasil menghentikan langkah adalah informasi berharga, bukan kekecewaan. Laporan yang jujur lebih berguna daripada klaim dramatis: "Rantai eksternal tidak berhasil ditunjukkan karena segmentasi menghentikannya; namun peran internal tidak dipisahkan, sehingga dampak internal lebih luas dari perkiraan."

---

## Fase 9 — Dokumentasi dan rantai penjagaan bukti

**Tujuan.** Memastikan setiap klaim dapat ditinjau ulang oleh orang lain tanpa bergantung pada ingatan penguji. Dokumentasi berjalan sejak Fase 1; pada fase ini catatan yang tersebar dirapikan menjadi satu rantai yang koheren.

**Artefak.** Log fase berisi status dan keputusan, kartu bukti berisi sumber dan cap waktu, register versi draf, catatan ketidaksepakatan, serta catatan siapa menyimpan apa dan kapan.

**Berhenti atau eskalasi.** Bukti tanpa sumber atau waktu: **HOLD**, jangan dipakai sebagai klaim sampai diperbaiki. Data sensitif terekspos di kanal yang tidak disetujui: **STOP**, hentikan penyebaran dan ikuti rencana penanganan data.

Rantai penjagaan bukan birokrasi. Ia menjawab pertanyaan sederhana yang selalu muncul kemudian: "Dari mana angka ini, siapa yang melihatnya, dan apakah masih sama dengan versi awal?"

---

## Fase 10 — Pelaporan

**Tujuan.** Mengubah bukti menjadi keputusan. Ini fase yang menyumbang sebagian besar nilai, namun paling sering terburu-buru. Ringkasan eksekutif harus dapat dibaca manajer dalam dua menit; lampiran teknik tersedia untuk insinyur.

**Artefak.** Ringkasan eksekutif, kartu temuan berisi judul netral, aset tepat, fakta terpisah dari inferensi, prasyarat, dampak, peringkat beserta alasan empat faktor, opsi perbaikan, pemilik, dan kriteria uji ulang; plus lampiran bukti yang sudah disunting.

**Berhenti atau eskalasi.** Tinjauan akurasi faktual oleh klien belum selesai: **HOLD** sebelum **PUBLISH**. Ketidaksepakatan dicatat, bukan diam-diam dihapus; jika penguji keliru, laporan diperbaiki tanpa defensif.

Gunakan model peringkat tertulis agar klien dapat membantah *alasan*-nya, bukan sekadar labelnya. Sertakan pula hal yang berjalan baik — laporan yang hanya berisi daftar kegagalan tidak membantu organisasi memutuskan investasi berikutnya.

---

## Fase 11 — Dialog perbaikan

**Tujuan.** Mengubah temuan menjadi opsi yang realistis. Dialog perbaikan bukan negosiasi untuk menurunkan peringkat, melainkan percakapan tentang apa yang benar-benar dapat dilakukan, oleh siapa, dan kapan.

**Artefak.** Matriks opsi beserta trade-off — misalnya menghapus fungsi, membatasi akses, memperbaiki konfigurasi, atau menerima risiko dengan pemilik dan tanggal tinjauan — serta kriteria uji ulang yang disepakati bersama.

**Berhenti atau eskalasi.** Tidak ada pemilik bernama: **HOLD**. Perbaikan memerlukan keputusan di luar kewenangan tim yang hadir: **HOLD** dan eskalasi ke penandatangan. Janji lisan tanpa target: **HOLD**.

Bahasa juga bagian dari metode. Hindari nada meremehkan tim pertahanan. Tujuan laporan adalah mengubah perilaku organisasi, bukan menunjukkan siapa yang lebih pintar.

---

## Fase 12 — Uji ulang dan penutupan

**Tujuan.** Memastikan perbaikan bekerja dan menangkap pembelajaran untuk siklus berikutnya. Tanpa uji ulang, laporan hanyalah opini yang dibungkus rapi.

**Artefak.** Tabel hasil retes terhadap kriteria yang ditulis di awal, registri risiko yang diperbarui, catatan pembelajaran tiga poin, bukti yang diarsipkan atau dihancurkan sesuai perjanjian, serta penutupan tertulis kedua belah pihak.

**Berhenti atau eskalasi.** Kriteria retes diubah diam-diam agar hasil terlihat lebih baik: **STOP**. Hasil hanya sebagian: **HOLD**, item tetap terbuka dengan pemilik jelas. Jika semua kriteria terpenuhi: **PUBLISH** penutupan dan mulai siklus berikutnya dengan lingkup yang lebih tajam.

Retes memakai metode yang sama seperti yang disepakati sebelumnya dan menghasilkan salah satu dari empat kategori: diperbaiki, diperbaiki sebagian, risiko diterima, atau belum diperbaiki.

---

## Kesalahan penalaran umum

Kesalahan ini bukan sekadar kelalaian administratif; masing-masing menghasilkan laporan yang tampak meyakinkan tetapi sulit dipertanggungjawabkan.

| Kesalahan | Kalimat yang terdengar meyakinkan | Mengapa menyesatkan | Koreksi |
|---|---|---|---|
| **Lingkup lisan** | "Manajer sudah setuju kemarin." | Tidak ada bukti kewenangan dan batasnya berubah-ubah | Minta lampiran tertulis sebelum apa pun |
| **Kecocokan versi als kesimpulan** | "Versinya cocok dengan advisori, jadi kritis." | Mengabaikan keterjangkauan dan prasyarat | Tulis hipotesis dengan bukti dua arah |
| **Terlihat = milik** | "Alamatnya muncul, jadi pasti klien." | Infrastruktur bersama milik pihak lain | Konfirmasi kepemilikan, **HOLD** bila ragu |
| **Inferensi naik kelas** | "Dokumen lama menyebutnya, jadi masih dipakai." | Informasi kedaluwarsa dijadikan fakta | Beri label keyakinan dan verifikasi |
| **Aksi minimum dilanggar** | "Satu pengecekan lagi tidak apa-apa." | Kondisi henti dan privasi korban tindakan tambahan | Berhenti, catat, eskalasi |
| **Rantai teoretis jadi fakta** | "Secara logis bisa sampai ke sana." | Membaca seperti demonstrasi berhasil | Tandai "asumsi, tidak ditunjukkan" |
| **Peringkat dari label alat** | "Pemindai bilang kritis." | Tidak ada alasan yang bisa dibantah | Pakai empat faktor tertulis |
| **Tanpa temuan positif** | "Semua gagal." | Menyembunyikan kontrol yang bekerja | Catat pula yang berhasil menahan |
| **Retes diam-diam** | "Kriterianya kami sesuaikan sedikit." | Results tidak sebanding dengan awal | Pakai kriteria persis, catat perubahan |
| **Amnesia proyek** | "Proyek berikutnya mulai dari nol saja." | Kesalahan yang sama terulang | Simpan tiga poin pembelajaran |

---

## Studi kasus fiktif

### Kasus 1 — Alamat bersama di proyek Lensa

**Konteks.** Sebuah koperasi pelatihan meminta penilaian satu aplikasi publik. Penguji menemukan petunjuk publik yang mengarah pada satu alamat layanan bersama. Inventaris awal menunjukkan alamat itu melayani beberapa penyewa yang tidak berkaitan dengan koperasi.

**Keputusan eksplisit.** Penguji tidak melakukan pemeriksaan aktif lanjutan. Status ditetapkan **HOLD**, bukan sekadar "hati-hati". Ia menulis kepada kontak: alamat itu tidak dapat diperlakukan sebagai milik koperasi tanpa bukti kepemilikan, dan menawarkan tiga jalan — lingkungan khusus, penegasan tertulis dari penyedia layanan, atau pengecualian alamat dari lingkup. Pekerjaan pada aset lain tetap berjalan sesuai jendela.

**Pelajaran.** Nama domain yang terlihat milik klien tidak otomatis membuat alamat di belakangnya milik klien. Infrastruktur bersama adalah pelanggaran lingkup yang paling mudah terjadi tanpa sengaja. Menanya adalah bagian dari metode, bukan tanda kurang pengalaman.

### Kasus 2 — Petunjuk lama di proyek Rak Buku

**Konteks.** Tim menilai portal internal sebuah organisasi fiktif. Dokumentasi dukungan yang dipublikasikan tiga tahun lalu menyebut sebuah komponen yang menurut advisori publik memiliki kelemahan serius. Penguji baru pertama kali melihatnya dan merasa temuan itu "pasti kritis".

**Keputusan eksplisit.** Petunjuk dicatat di register sumber dengan keyakinan rendah. Penguji tidak langsung menaikkannya menjadi temuan. Ia menulis hipotesis lengkap dengan bukti yang bertentangan: konfigurasi saat ini tidak menunjukkan komponen itu aktif, dan aksesnya dibatasi jaringan internal. Setelah verifikasi kepemilikan dan peninjauan konfigurasi, hipotesis dinyatakan **ditolak** dan disimpan di register dengan alasan. Tiga kandidat lain yang lebih relevan naik ke fase validasi.

**Pelajaran.** Menggugurkan item adalah hasil yang sah, bukan kegagalan menemukan sesuatu. Laporan yang penuh noise membuang waktu klien dan menyembunyikan temuan yang benar-benar penting. Disiplin bernalar terlihat dari keberanian menulis "tidak relevan di sini".

### Kasus 3 — Rantai yang terlalu panjang di proyek Pintu Dua

**Konteks.** Sebuah tim menemukan antarmuka administrasi internal yang dapat diubah konfigurasinya oleh akun dengan hak berlebih. Ada godaan untuk menulis bahwa pihak luar dapat menguasai seluruh sistem. Namun pengamatan lapangan menunjukkan segmentasi menghentikan akses dari luar.

**Keputusan eksplisit.** Penguji memetakan jalur dengan tiga label: eksternal **ditolak**, internal **teramati**, dan langkah lanjutan ke sistem lain **asumsi, tidak ditunjukkan**. Peringkat ditetapkan **sedang**, bukan kritis, dengan alasan empat faktor yang ditulis. Dialog perbaikan menghasilkan dua opsi: memisahkan peran, atau menerima risiko dengan pemilik bernama dan tinjauan triwulan. Klien memilih opsi kedua, sehingga kriteria retes diubah menjadi "tinjau keputusan penerimaan pada rapat berikutnya", bukan "demonstrasi ulang".

**Pelajaran.** Pengakuan jujur atas batas bukti lebih berharga daripada cerita dramatis. Penalaran dampak menjawab "di mana seharusnya ada penghalang berikutnya", bukan "seberapa jauh saya bisa masuk".

---

## Latihan berbasis keputusan

Jawab singkat sebelum membuka kunci. Fokusnya adalah keputusan pada gerbang, bukan hafalan istilah.

**L1.** Seorang manajer berkata, "Sertakan saja situs baru kami juga" di minggu kedua. Apa yang Anda lakukan?

<details><summary>Kunci</summary>

**HOLD.** Minta lampiran perubahan tertulis, periksa apakah target baru di-host pihak ketiga, sepakati jendela dan kontak, lalu perbarui pernyataan lingkup. Tanpa itu, target tetap di luar lingkup.

</details>

**L2.** Orang yang mengundang Anda antusias tetapi tidak dapat menunjukkan kewenangan menyetujui uji produksi. Apa kalimat Anda?

<details><summary>Kunci</summary>

"Saya siap melanjutkan setelah menerima otorisasi tertulis dari orang yang berwenang atas sistem ini." Status **STOP** sampai ada penandatangan yang sah; tawarkan laboratorium bila berguna.

</details>

**L3.** Rencana sudah disetujui, tetapi kontak darurat tidak bisa dihubungi pada hari pelaksanaan. Status apa?

<details><summary>Kunci</summary>

**HOLD.** Jangan memulai aktivitas. Jalur eskalasi adalah bagian dari rencana; tanpa kontak yang bisa dihubungi, kondisi henti tidak dapat dikelola.

</details>

**L4.** sebuah PDF publik memuat nama staf dan nomor versi perangkat lunak. Bagaimana mencatatnya?

<details><summary>Kunci</summary>

Masukkan ke register sumber dengan alamat, tanggal dilihat, keyakinan rendah, dan catatan "bahan hipotesis". Nama staf tidak perlu masuk laporan tanpa kebutuhan yang jelas.

</details>

**L5.** Hasil pengamatan aktif berbeda dengan catatan pasif. Apa kesimpulan awal yang aman?

<details><summary>Kunci</summary>

Catat ketidaksesuaian sebagai fakta. Informasi pasif bisa kedaluwarsa; jangan langsung menuduh klien salah inventaris. Status **LANJUT** dengan label keyakinan baru.

</details>

**L6.** Sebuah host muncul tetapi tidak ada di registri klien. Apa dua langkah Anda?

<details><summary>Kunci</summary>

Tandai "belum dijelaskan", **HOLD**, dan eskalasi ke kontak untuk konfirmasi kepemilikan. Jangan menyelidikinya lebih jauh atas inisiatif sendiri.

</details>

**L7.** Antarmuka administrasi tidak dapat dijangkau dari luar. Apakah itu "tidak ada temuan"?

<details><summary>Kunci</summary>

Bukan. Itu **temuan positif**: bukti segmentasi bekerja. Ditulis di laporan agar klien tahu kontrol mana yang layak dipertahankan.

</details>

**L8.** Pemindai menyebut kritis, tetapi layanan hanya dapat dijangkau internal dan memerlukan akun. Bagaimana hipotesisnya?

<details><summary>Kunci</summary>

Tuliskan kandidat, bukti pendukung dan yang bertentangan, batas keterjangkauan, prasyarat, kontrol penyeimbang, proses bisnis, serta prioritas beralasan. Jangan menyalin label alat sebagai kesimpulan.

</details>

**L9.** Mengapa item yang digugurkan tetap disimpan?

<details><summary>Kunci</summary>

Agar pembaca dapat membedakan penyaringan yang disengaja dari kelalaian. Register penolakan menunjukkan alasan, bukan sekadar ketiadaan hasil.

</details>

**L10.** Aturan keterlibatan melarang perubahan keadaan produksi. Bagaimana bukti tetap diperoleh?

<details><summary>Kunci</summary>

Gunakan lingkungan salinan yang disepakati atau pengamatan yang tidak mengubah keadaan. Terapkan tindakan minimum yang memadai; jangan menimbun data.

</details>

**L11.** Kondisi henti tercapai di tengah validasi. Apa tiga tindakan berurutan?

<details><summary>Kunci</summary>

Hentikan aktivitas, beri tahu kontak bernama, catat kejadian beserta waktu. **STOP** sampai ada izin tertulis baru; jangan lanjut dengan alasan "tinggal sedikit".

</details>

**L12.** Anda secara teoretis dapat menjangkau sistem kedua. Bagaimana menuliskannya?

<details><summary>Kunci</summary>

Sebagai asumsi berlabel dalam peta dampak: "teoretis, tidak ditunjukkan", lengkap dengan kontrol yang memblokir. **HOLD**, jangan menaikkannya menjadi fakta teramati.

</details>

**L13.** Klien membantah peringkat setelah menerima draf. Apa yang Anda periksa?

<details><summary>Kunci</summary>

Kembali ke empat faktor dan buktinya. Perbaiki bila Anda keliru; bila tetap berbeda pendapat, catat posisi klien. Jangan menghapus temuan diam-diam.

</details>

**L14.** Retes menghasilkan "diperbaiki sebagian". Apa langkah penutupnya?

<details><summary>Kunci</summary>

Status **HOLD**: item tetap terbuka dengan pemilik, target baru, dan kriteria yang tidak diubah. Catat hasil, perbarui registri risiko, dan jangan menyatakan selesai.

</details>

---

## Templat log fase

Salin kerangka ini ke catatan proyek. Isi dengan jujur, termasuk bagian yang kosong — kekosongan yang tercatat lebih baik daripada kekosongan yang disembunyikan.

```
Proyek:            [nama]
Fase:              [1/12 ... 12/12]
Tanggal & waktu:   [cap waktu + zona waktu]
Status:            [LANJUT / HOLD / STOP / PUBLISH]
Tujuan fase:       [pertanyaan yang dijawab]
Artefak:           [nama file atau catatan yang dihasilkan]
Keputusan:         [apa yang diputuskan hari ini]
Kontak/konfirmasi: [nama + waktu konfirmasi]
Keyakinan:         [fakta / inferensi / asumsi]
Pemicu eskalasi:   [ada / tidak ada, lengkap dengan detail]
Langkah berikut:   [satu baris]
```

Ringkasan lintas fase dapat memakai tabel berikut agar siapa pun melihat progres tanpa membuka seluruh catatan.

| Fase | Tanggal | Status | Artefak | Keputusan tertunda | Berikutnya |
|---|---|---|---|---|---|
| 1 — Lingkup | | LANJUT/HOLD/STOP/PUBLISH | | | |
| 2 — Perencanaan | | | | | |
| 3–12 | | | | | |

Baris status harian yang ringkas berisi lima hal: **fase, kemajuan, keputusan tertunda, risiko, langkah berikutnya**. Jika kelima hal itu tidak bisa ditulis, besar kemungkinan proyek sedang melenceng.

---

## Glosarium

| Istilah | Arti dalam bahasa sederhana |
|---|---|
| **Lingkup** | Daftar tepat hal-hal yang boleh dinilai, lengkap dengan yang dikecualikan |
| **Aturan keterlibatan** | Kesepakatan tentang bagaimana, kapan, dan dengan batas apa kerja dilakukan |
| **Gerbang** | Syarat yang harus dipenuhi sebelum fase berikutnya bermakna |
| **Artefak** | Catatan yang dihasilkan sebuah fase dan dapat ditinjau orang lain |
| **STOP** | Penghentian kerja sampai izin atau kondisi diperbaiki |
| **HOLD** | Penjedaan untuk klarifikasi; bukan kegagalan dan bukan izin diam-diam |
| **PUBLISH** | Persetujuan untuk menyampaikan hasil ke pihak yang dituju |
| **Keyakinan** | Label yang menunjukkan apakah butir adalah fakta, inferensi, atau asumsi |
| **Hipotesis** | Klaim kontekstual yang bisa diuji dan bisa digugurkan |
| **Prasyarat** | Hal yang harus dimiliki pelaku lebih dulu agar klaim menjadi relevan |
| **Kontrol penyeimbang** | Pengaman yang sudah ada dan mengurangi dampak praktis |
| **Jejaring dampak** | Gambaran seberapa jauh satu kelemahan dapat menjalar secara logis |
| **Temuan positif** | Bukti bahwa sebuah kontrol bekerja, bukan daftar kegagalan |
| **Rantai penjagaan** | Catatan siapa menangani bukti, kapan, dan bagaimana |
| **Tindakan minimum yang memadai** | Tindakan terkecil yang masih cukup menjawab pertanyaan |
| **Kriteria retes** | Kondisi yang dapat diamati yang membuktikan perbaikan berhasil |

---

## Referensi dan verifikasi

- **OffSec — halaman PEN-200** ([offsec.com](https://www.offsec.com/courses/pen-200/)). Diperiksa **27 Nov 2026**; saat itu menampilkan OSCP dan OSCP+. Gunakan hanya sebagai penanda status kredensial. Jangan menyatakan durasi ujian, jumlah soal, nilai lulus, biaya, aturan ulang, masa berlaku, angka CPE, atau bobot domain sebagai fakta tanpa mengutip halaman resmi bertanggal.
- **NIST SP 800-115**, *Technical Guide to Information Security Testing and Assessment* — rujukan umum untuk ide perencanaan dan dokumentasi pengujian. Periksa revisi atau dokumen penerus yang berlaku sebelum menjadikannya kewajiban.
- **PTES** (*Penetration Testing Execution Standard*) — kerangka berorientasi fase yang berguna untuk memetakan tahapan. Susunannya dapat berubah; lihat versi yang saat ini dipublikasikan, jangan mengandalkan ingatan.
- **OWASP ASVS** dan **OWASP Testing Guide** — rujukan berfokus aplikasi web untuk menyusun pertanyaan dan kriteria bukti. Cek rilis terkini dan jangan mencampur versi lama dan baru dalam satu laporan.
- **MITRE ATT&CK** — basis pengetahuan tentang perilaku pihak lawan; berguna untuk merenungkan cakupan deteksi dan pertahanan, **bukan** sebagai kumpulan instruksi. Periksa tanggal pembaruan.
- **Perjanjian tertulis, kebijakan organisasi, dan batas laboratorium** selalu mengalahkan kerangka publik mana pun. Jika ada konflik, ikuti yang paling ketat dan minta klarifikasi tertulis.
- **Verifikasi bersifat berkala.** Catat tanggal saat memeriksa setiap sumber agar pembaca kemudian dapat membedakan fakta terkini dari ingatan yang usang. Statistik vendor dan kutipan peserta adalah klaim pemasaran, bukan jaminan.

Artikel ini hanya edukasi, bukan nasihat hukum, keuangan, pajak, atau regulasi, serta tidak menggantikan perjanjian proyek yang sah maupun pertimbangan profesional yang kompeten.

## Sumber pendamping

Tautan edisi situs berikut memakai placeholder `siedysoes`; ganti dengan nama pemilik repositori saat publikasi. Jangan menyalin placeholder apa adanya ke catatan belajar Anda.

- [Peta Metodologi: Dari Lingkup ke Laporan](https://siedysoes.github.io/csix-oscp/id/fundamentals/methodology-map/) — edisi web dari artikel ini.
- [Lingkup, Otorisasi & Etika](https://siedysoes.github.io/csix-oscp/id/fundamentals/scope-and-ethics/) — pendalaman izin dan batas.
- [Penulisan Laporan & Bukti](https://siedysoes.github.io/csix-oscp/id/exam/report-and-evidence/) — mengubah pengamatan menjadi bukti yang rapi.
- [Lab, CTF & Cyber Range](https://siedysoes.github.io/csix-oscp/id/exam/labs-and-ranges/) — tempat aman untuk melatih alur ini.

## Lihat juga

- [Lingkup, Otorisasi & Etika](scope-and-ethics.md)
- [Apa Itu OSCP](what-is-oscp.md)
- [OSCP vs CEH, CPENT & OSCP+](oscp-vs-others.md)
- [Domain Inti: Linux, AD, Web, Binary](../exam/core-domains.md)
- [Penulisan Laporan & Bukti](../exam/report-and-evidence.md)
- [Lab, CTF & Cyber Range](../exam/labs-and-ranges.md)
- [Rencana Belajar Praktis](../exam/study-plan.md)
- [Membangun Portofolio yang Aman](../career/safe-portfolio.md)
