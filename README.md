<p align="center">
  <img src="docs/icon.svg" alt="" width="88">
</p>

<h1 align="center">Aktuarium</h1>

<p align="center">
  <b>Meja belajar untuk ujian profesi aktuaris.</b><br>
  Materi, kuis, simulasi ujian, dan Mentor AI dalam satu aplikasi Windows.
</p>

<p align="center">
  <a href="https://nunfatahillahyunus.github.io/Aktuarium/pratinjau.html"><b>Coba pratinjau</b></a> ·
  <a href="https://nunfatahillahyunus.github.io/Aktuarium/">Halaman web</a> ·
  <a href="#fitur">Fitur</a> ·
  <a href="#mata-ujian">Mata ujian</a> ·
  <a href="docs/laporan-aktuarium.pdf">Laporan (PDF)</a> ·
  <a href="CHANGELOG.md">Catatan versi</a>
</p>

<p align="center">
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/lisensi-AGPL--3.0-2761b4?style=flat-square" alt="Lisensi AGPL-3.0"></a>
  <img src="https://img.shields.io/badge/platform-Windows-162746?style=flat-square" alt="Platform Windows">
  <img src="https://img.shields.io/badge/bahasa-Indonesia-162746?style=flat-square" alt="Berbahasa Indonesia">
  <img src="https://img.shields.io/badge/status-belum%20dirilis-8a6d1f?style=flat-square" alt="Status: belum dirilis">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/gambar/beranda-gelap.webp">
  <img src="docs/gambar/beranda-terang.webp" alt="Beranda Aktuarium dengan tumpukan lembar ujian CF1 sampai TA3" width="100%">
</picture>

Aktuarium membantu Anda menyiapkan ujian Persatuan Aktuaris Indonesia (PAI): pelajari konsepnya, latih soalnya, ukur dengan simulasi, lalu lihat topik yang masih lemah. Riwayat belajar Anda tersimpan di laptop sendiri.

> [!NOTE]
> Aktuarium belum dirilis, jadi belum ada berkas untuk diunduh. Sementara itu, [pratinjaunya](https://nunfatahillahyunus.github.io/Aktuarium/pratinjau.html) bisa dicoba di browser. Isinya hanya CF1, dengan soal dummy.

## Fitur

- **Materi.** 188 pelajaran yang mengikuti silabus, dengan gambaran interaktif, contoh hitungan, dan cek pemahaman.
- **Kuis.** Pilih topik dan jumlah soal. Setiap jawaban langsung dinilai.
- **Simulasi ujian.** Waktunya 180 menit, seperti ujian aslinya. Nilai keluar setelah dikumpulkan.
- **Ulang berjarak.** Soal yang salah kembali setelah 1, 3, lalu 7 hari.
- **Laporan hasil.** Ketepatan per topik, tempo per soal, dan riwayat skor.
- **Mentor AI.** Mengukur pemahaman Anda dulu, baru mengajar, lalu mengingat kesalahan yang berulang.
- **Graf pengetahuan.** Menunjukkan topik mana yang menjadi prasyarat topik lain.
- **Mode gelap** dan akses dari HP lewat Wi-Fi yang sama.

## Tampilan

<table>
  <tr>
    <td width="50%" valign="top"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/gambar/mata-ujian-gelap.webp">
  <img src="docs/gambar/mata-ujian-terang.webp" alt="Halaman CF1 dengan rak buku berisi tujuh modul" width="100%">
</picture><br><b>Mata ujian.</b> Setiap modul adalah buku di rak. Klik untuk melihat pelajarannya.</td>
    <td width="50%" valign="top"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/gambar/mentor-gelap.webp">
  <img src="docs/gambar/mentor-terang.webp" alt="Sesi Mentor AI pada langkah 2 dari 3 rencana belajar topik obligasi" width="100%">
</picture><br><b>Mentor AI.</b> Peta topik di kiri, percakapan dan langkah belajar di tengah, catatan mentor di kanan.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/gambar/ujian-gelap.webp">
  <img src="docs/gambar/ujian-terang.webp" alt="Simulasi ujian dengan lembar jawaban dan sisa waktu" width="100%">
</picture><br><b>Simulasi ujian.</b> Soal di kiri, lembar jawaban dan sisa waktu di kanan.</td>
    <td width="50%" valign="top"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/gambar/graf-gelap.webp">
  <img src="docs/gambar/graf-terang.webp" alt="Graf pengetahuan tujuh mata ujian dengan daftar topik yang siap dipelajari" width="100%">
</picture><br><b>Graf pengetahuan.</b> Tujuh mata ujian, 38 topik, kaitan di antaranya, dan topik yang siap dipelajari.</td>
  </tr>
</table>

<sub>Gambar diambil dari pratinjau. Soal, nilai, dan percakapannya contoh.</sub>

## Mata ujian

| Kode | Mata ujian | Pelajaran |
|:--|:--|--:|
| **CF1** | Matematika Keuangan | 38 |
| **CF2** | Probabilitas dan Statistika | 34 |
| **CF3** | Ekonomi dan Pasar Keuangan | belum ada |
| **CF4** | Akuntansi dan Keuangan Korporasi | 31 |
| **TA1** | Metode Statistika | 20 |
| **TA2** | Teori Risiko | 26 |
| **TA3** | Matematika Aktuaria | 39 |

CF3 sudah bisa dipakai untuk kuis dan simulasi ujian. Materinya belum ditulis.

## Mentor AI

AI bersifat pilihan. Materi, kuis, dan simulasi berjalan tanpa AI. Kalau ingin memakainya, pilih salah satu sumber ini:

| Sumber | Yang dibutuhkan |
|:--|:--|
| Claude, ChatGPT, atau Gemini | Akun Anda, lewat program CLI resminya |
| API | Kunci API dari Claude atau layanan yang kompatibel dengan OpenAI |
| Model lokal | LM Studio. Pertanyaan diproses di laptop |

## Laporan aplikasi

Laporan 23 halaman ini memuat gambaran aplikasi, panduan pemakaian, dan hasil uji empat model AI sebagai tutor. Isinya sesuai keadaan aplikasi per 27 Desember 2026; hasil uji AI diambil pada 24 dan 28 Desember 2026.

<table>
  <tr>
    <td width="25%"><a href="docs/laporan-aktuarium.pdf"><img src="docs/gambar/laporan-01.webp" alt="Sampul laporan Aplikasi Aktuarium" width="100%"></a></td>
    <td width="25%"><a href="docs/laporan-aktuarium.pdf"><img src="docs/gambar/laporan-04.webp" alt="Halaman 4: platform persiapan untuk tujuh mata ujian" width="100%"></a></td>
    <td width="25%"><a href="docs/laporan-aktuarium.pdf"><img src="docs/gambar/laporan-08.webp" alt="Halaman 8: graf pengetahuan dan prasyarat antarmata ujian" width="100%"></a></td>
    <td width="25%"><a href="docs/laporan-aktuarium.pdf"><img src="docs/gambar/laporan-18.webp" alt="Halaman 18: perbandingan hasil uji model AI" width="100%"></a></td>
  </tr>
</table>

**[Buka laporan (PDF, 5,1 MB)](docs/laporan-aktuarium.pdf)**

## Peringatan Windows

Aktuarium belum bertanda tangan digital, jadi Windows bisa menampilkan **Windows protected your PC** saat pertama kali dibuka. Bila berkasnya berasal dari repo ini atau langsung dari pengembang, klik **More info**, lalu **Run anyway**. Antivirus dan SmartScreen tidak perlu dimatikan.

## Data dan privasi

- Riwayat jawaban, progres, dan obrolan disimpan di folder `data/` di laptop Anda. Tidak ada akun Aktuarium.
- Saat Anda memakai AI dari Claude, OpenAI, Gemini, atau API, pertanyaan beserta soal atau materi yang dibahas dikirim ke layanan itu.
- Aplikasi memeriksa notifikasi dan versi baru dari repo ini tanpa mengirim data belajar Anda. Pembaruan baru dipasang setelah Anda mengeklik **Perbarui sekarang**.

## Lisensi

Hak cipta (C) 2026 Nun Fatahillah Yunus. Kode Aktuarium berlisensi [GNU AGPL-3.0](LICENSE.txt), tanpa jaminan apa pun. Anda boleh memakai, mengubah, dan membagikannya, asalkan kode sumber versi Anda dibagikan dengan lisensi yang sama.

Pustaka, font, dan bagian yang tidak tercakup lisensi itu, termasuk soal ujian PAI serta logo layanan AI, tercantum di [LISENSI-PIHAK-KETIGA.txt](LISENSI-PIHAK-KETIGA.txt).

Aktuarium bukan produk resmi Persatuan Aktuaris Indonesia.
