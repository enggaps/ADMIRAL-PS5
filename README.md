# ADMIRAL untuk PlayStation 5

ADMIRAL adalah revisi penamaan dan silkscreen untuk PCB mod konversi Realtek ke Panasonic pada PlayStation 5. Mod ini menyediakan opsi bagi teknisi yang memperbaiki konsol dengan kerusakan pada rangkaian terkait atau kesulitan mendapatkan komponen pengganti.

![Pratinjau Gerber sisi atas PCB ADMIRAL](gambar/pcb-admiral-sisi-atas.png)

Pratinjau dibuat dari kontur PCB, bukaan solder mask atas, lubang bor, dan silkscreen atas pada paket Gerber.

## Berkas proyek

- [ADMIRAL-GERBER.zip](ADMIRAL-GERBER.zip) — paket untuk fabrikasi PCB.
- [Folder ADMIRAL](ADMIRAL/) — berkas Gerber terpisah yang mencakup dua lapisan tembaga, solder mask dan pasta solder atas serta bawah, silkscreen atas, kontur PCB, data bor, dan Gerber Job.
- [KOMPONEN.txt](KOMPONEN.txt) — daftar komponen dan keterangan penggunaan ulang kapasitor.
- [Panduan pemasangan ADMIRAL](PANDUAN-PEMASANGAN.md) — pemilihan NOR, pemasangan adaptor, dan pengujian.
- [Unduh NOR EDM-040 / J100](https://raw.githubusercontent.com/enggaps/ADMIRAL-PS5/refs/heads/main/EDM-040-J100-PANASONIC.BIN) dan [Unduh NOR EDM-051 / J104](https://raw.githubusercontent.com/enggaps/ADMIRAL-PS5/refs/heads/main/EDM-051-J104-PANASONIC.BIN).

Untuk memeriksa PCB di KiCad, buka **Gerber Viewer → File → Open Gerber Plot File(s)…**, lalu pilih semua berkas `.gbr` di folder `ADMIRAL`. Sertakan `ADMIRAL-PTH-drl.gbr` untuk menampilkan lubang bor.

## Fabrikasi dan pemasangan

Gunakan paket Gerber terbaru dari repositori ini untuk fabrikasi. Pada revisi ADMIRAL, jalur tembaga, kontur, lubang bor, solder mask, dan pasta solder sama dengan desain sumber. Perubahan pada gambar PCB terbatas pada tulisan dan logo di silkscreen atas.

Mod ini ditujukan bagi teknisi yang berpengalaman dalam diagnosis elektronik dan penyolderan mikro. Sebelum pemasangan, periksa versi papan, tegangan suplai, susunan pin, orientasi komponen, kontinuitas jalur, kemungkinan hubung singkat, titik sambungan, dan hasil penyolderan. Kesalahan sambungan dapat merusak konsol atau komponen secara permanen.

## Pengembangan dan kontribusi

Pengembangan desain sumber mencakup analisis sinyal, pemetaan koneksi dan pin, tata letak komponen, peninjauan jalur, pengujian, dan persiapan Gerber. Riwayat desain sumber tersedia melalui hubungan fork dan riwayat commit di GitHub.

Laporan perbaikan, hasil uji, kompatibilitas papan, dan temuan saat pemasangan dapat membantu revisi berikutnya. Dokumentasikan versi papan dan hasil pengukuran bila tersedia.
