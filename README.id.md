# csix-oscp

![banner csix-oscp](assets/banner.svg)

**Panduan belajar OSCP lengkap bilingual (EN/ID) — lingkup dan etika, metodologi, lab dan cyber range, domain inti, penulisan laporan, verifikasi ujian, dan karier. Hanya pengujian dengan otorisasi. Tanpa langkah eksploitasi.**

[![CI](https://github.com/siedysoes/csix-oscp/actions/workflows/ci.yml/badge.svg)](https://github.com/siedysoes/csix-oscp/actions/workflows/ci.yml)
[![Lisensi MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-22d3ee)](https://siedysoes.github.io/csix-oscp/)
[![OffSec](https://img.shields.io/badge/OffSec-OSCP%20%2F%20PEN--200-22d3ee)](https://www.offsec.com/courses/pen-200/)

`csix-oscp` adalah basis pengetahuan terstruktur tentang jalur **OffSec
Certified Professional (OSCP)** dan pelatihan PEN-200 yang menyertainya.
Halaman kursus OffSec diperiksa **27 Nov 2026** dan menampilkan **OSCP** serta
**OSCP+**. Rincian seperti format ujian, masa berlaku, dan perpanjangan dapat
berubah, jadi verifikasi di [halaman resmi](https://www.offsec.com/courses/pen-200/)
sebelum mengambil keputusan.

Situs ini menjelaskan apa makna kredensial tersebut, bagaimana perbandingannya
dengan CEH, CPENT, dan OSCP+, bagaimana sebuah penetration test ditentukan
lingkup dan otorisasinya, bagaimana alur kerja berjalan dari perencanaan hingga
pelaporan, bagaimana berlatih dengan aman di lab, bagaimana bernalar tentang
konsep Linux, Active Directory, web, dan biner, bagaimana menulis bukti yang
tahan pemeriksaan, serta jalur karier apa yang didukung.

Setiap artikel adalah **panduan belajar lengkap** (sekitar 4.200–5.500 kata)
dengan tujuan belajar, penjelasan mendalam, tabel, diagram keputusan ASCII,
studi kasus fiktif, latihan skenario beserta kunci jawaban, templat yang bisa
disalin, glosarium, dan catatan verifikasi bertanggal. Materi ini dibuat untuk
dipelajari, bukan dibaca sekilas.

> ⚠️ **Sumber belajar independen.** OSCP, OSCP+, PEN-200, OffSec, Kali, dan
> nama kredensial atau produk lainnya adalah merek dagang milik pemiliknya.
> Proyek ini **tidak resmi** serta **tidak berafiliasi atau didukung oleh
> OffSec**. Tidak ada materi kursus resmi, reproduksi lab, *exam dumps*, atau
> konten berhak cipta. Durasi ujian, jumlah soal, nilai lulus, harga, aturan
> ulang, masa berlaku, angka CPE, dan bobot domain sengaja tidak dinyatakan
> sebagai fakta permanen — verifikasi semuanya di
> [offsec.com](https://www.offsec.com/courses/pen-200/).
>
> 🛡️ **Hanya pengujian dengan otorisasi.** Panduan ini mengajarkan proses,
> pertimbangan, bukti, pelaporan, dan pertahanan. **Tidak ada perintah,
> payload, langkah eksploitasi, resep eskalasi hak, teknik evasion, prosedur
> pivoting, atau weaponisasi.** Topik teknis dijelaskan secara konseptual:
> apa idenya, bukti apa yang akan membuktikannya, bagaimana mendokumentasikannya,
> dan bagaimana bertahan terhadapnya. Berlatihlah hanya di lab milik sendiri
> atau sistem yang memiliki izin tertulis eksplisit.
>
> 📄 **Bukan nasihat.** Ini edukasi, bukan nasihat hukum, keuangan, pajak, atau
> regulasi. Statistik vendor dan kisah peserta adalah klaim pemasaran, bukan
> jaminan.

> 🌐 **Baca di web:** **https://siedysoes.github.io/csix-oscp/**

## Isi situs

### Fundamental (4 artikel)

| Artikel | Yang dipelajari |
|---------|-----------------|
| [Apa Itu OSCP](id/fundamentals/what-is-oscp.md) | Makna kredensial, merek terkini, dan siapa yang cocok |
| [OSCP vs CEH, CPENT & OSCP+](id/fundamentals/oscp-vs-others.md) | Fokus, audiens, dan prasyarat — verifikasi ke tiap penerbit |
| [Lingkup, Otorisasi & Etika](id/fundamentals/scope-and-ethics.md) | Aturan engagement, kondisi berhenti, privasi, dan izin tertulis |
| [Peta Metodologi: Dari Lingkup ke Laporan](id/fundamentals/methodology-map.md) | Alur kerja menyeluruh secara konseptual |

### Ujian & Latihan (6 artikel)

| Artikel | Yang dipelajari |
|---------|-----------------|
| [Format Ujian & Domain OSCP](id/exam/exam-format.md) | Cara memverifikasi format terkini secara resmi, plus pemetaan tujuan PEN-200 |
| [Lab, CTF & Cyber Range](id/exam/labs-and-ranges.md) | Desain lab aman, isolasi, snapshot, dan pembersihan |
| [Domain Inti: Linux, AD, Web, Binary](id/exam/core-domains.md) | Peta konsep dengan pertanyaan bukti dan catatan pertahanan |
| [Penulisan Laporan & Bukti](id/exam/report-and-evidence.md) | Mengubah pengamatan menjadi bukti dan laporan yang jelas |
| [Rencana Belajar Praktis](id/exam/study-plan.md) | Rutinitas berbasis catatan, latihan terarah, dan penulisan laporan |
| [Biaya, Masa Berlaku & CPD](id/exam/cost-validity.md) | Komponen biaya serta catatan masa berlaku dan pendidikan lanjutan |

### Jalur Karier (3 artikel)

| Artikel | Yang dipelajari |
|---------|-----------------|
| [Karier Setelah OSCP](id/career/oscp-careers.md) | Pentester, analis VAPT, konsultan, dan peran terkait |
| [Membangun Portofolio yang Aman](id/career/safe-portfolio.md) | Tulisan lab yang menunjukkan kemampuan tanpa merugikan siapa pun |
| [Sertifikasi & Skill Berikutnya](id/career/next-steps.md) | Langkah lanjutan plus skill blue-team untuk profil T-shaped |

Setiap artikel tersedia dalam **Bahasa Inggris** (`en/`) dan **Bahasa Indonesia** (`id/`).

## Baca di web

Situs ini adalah aplikasi satu halaman statis (tanpa server, tanpa pelacakan)
yang dilayani GitHub Pages — ia merender file Markdown dari repo ini langsung:

- 🌐 **https://siedysoes.github.io/csix-oscp/**
- Tombol bahasa **EN ↔ ID** di bilah atas
- Kotak pencarian menyaring topik saat diketik
- Tautan dalam artikel berpindah tanpa memuat ulang halaman

## Struktur repo

```
csix-oscp/
├── index.html        # kerangka aplikasi web
├── app.js            # router + pencarian + pergantian bahasa
├── style.css         # tema gelap, branding cyan
├── topics.json       # manifest topik (judul + path, EN/ID)
├── assets/           # banner dan renderer vendor
├── en/               # artikel Bahasa Inggris
│   ├── fundamentals/
│   ├── exam/
│   └── career/
├── id/               # artikel Bahasa Indonesia
│   ├── fundamentals/
│   ├── exam/
│   └── career/
├── scripts/          # validator manifest dan tautan
└── .github/workflows # CI: validasi tautan + manifest
```

## Berkontribusi

1. Fork, lalu tambah/edit Markdown di `en/` (dan terjemahkan di `id/`).
2. Daftarkan topik baru di `topics.json` (kedua bahasa).
3. Buka pull request — CI memeriksa semua tautan dan entri manifest.

Gaya artikel: Markdown murni, tanpa front matter, baris pertama `# Judul`,
satu bagian `## Lihat juga` dengan tautan relatif di akhir.
`WRITING-STANDARD.md` memuat kontrak kedalaman dan keselamatan lengkap.

## Repo CSIX terkait

- [CSIX CPENT](https://siedysoes.github.io/csix-cpent/) — jalur praktis EC-Council
- [CSIX ECSA](https://siedysoes.github.io/csix-ecsa/) — jalur analis VAPT legacy
- [CSIX Pentest](https://siedysoes.github.io/csix-pentest/) — fundamental yang lebih luas

## Bahasa

- English ([README.md](README.md))
- Bahasa Indonesia (file ini)

## Lisensi

MIT — lihat [LICENSE](LICENSE). Materi boleh dipelajari, dibagikan, dan
diadaptasi dengan atribusi. OSCP, OSCP+, PEN-200, dan OffSec adalah merek
dagang pemiliknya; proyek ini sumber belajar independen dan tidak resmi.
Berlatih hanya dengan otorisasi.
