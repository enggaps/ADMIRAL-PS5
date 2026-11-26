# Panduan pemasangan ADMIRAL untuk PlayStation 5

ADMIRAL adalah PCB adaptor yang dipasang pada footprint HDMI Realtek RTD2175P untuk menggunakan IC Panasonic MN864739. Pekerjaan ini melibatkan penyolderan mikro dan pemrograman SPI NOR. Gunakan video sebagai referensi visual untuk letak komponen, arah pemasangan, dan titik penyelarasan pada revisi motherboard yang sedang dikerjakan. [Referensi desain adaptor](https://oshpark.com/shared_projects/J2Rw6ZPe) · [Video demonstrasi pemasangan](https://www.youtube.com/watch?v=SaGJnl2Yz6s)

## 1. Identifikasi papan dan unduh NOR

Baca kode **EDM** yang tercetak pada motherboard, lalu cocokkan identitas papan dan varian dengan berkas NOR. Nomor model CFI pada casing saja belum cukup untuk memilih file. Jika kode atau varian berbeda dari yang tercantum di bawah, konfirmasi kompatibilitas sebelum menulis NOR.

- **EDM-040 / J100** — [Unduh EDM-040-J100-PANASONIC.BIN](https://raw.githubusercontent.com/enggaps/ADMIRAL-PS5/refs/heads/main/EDM-040-J100-PANASONIC.BIN)
  - SHA-256 `555478c490b44efa410af50994221de72cd4a52edfafddc86ac83d3cf34402a7`
- **EDM-051 / J104** — [Unduh EDM-051-J104-PANASONIC.BIN](https://raw.githubusercontent.com/enggaps/ADMIRAL-PS5/refs/heads/main/EDM-051-J104-PANASONIC.BIN)
  - SHA-256 `4436fc984ad81d4b99ec9aec34761da9f4b65ad6d6e67d02cd35fe334de50a04`

Kedua berkas berukuran **2.097.152 byte**. Berkas ini adalah image referensi untuk konversi Panasonic. Siapkan image kerja yang cocok dengan revisi motherboard dan mempertahankan identitas unit dari dump asli sebelum melakukan penulisan.

## 2. Siapkan alat dan komponen

- PCB adaptor dari [ADMIRAL-GERBER.zip](ADMIRAL-GERBER.zip), Panasonic **MN864739**, regulator **AP2112K-1.8V**, dan kapasitor yang dilepas untuk pemasangan mod. Foto dan catat posisi kapasitor sebelum dilepas. [Daftar komponen](KOMPONEN.txt)
- Mikroskop, stasiun udara panas, solder berujung halus, flux, wick, dan multimeter. Siapkan programmer SPI NOR serta adaptor yang mendukung tipe, kemasan, dan tegangan IC yang terpasang.
- Matikan konsol, cabut kabel AC dan kabel lain, lalu tunggu hingga konsol dingin sebelum membuka casing. Kerjakan motherboard dalam kondisi terputus dari catu daya. [Panduan PlayStation](https://www.playstation.com/en-gb/support/hardware/replace-ps5-console-cover/)

## 3. Cadangkan dan program SPI NOR

1. Catat marking lengkap IC NOR dan arah pin 1. Cocokkan pilihan IC dan tegangan pada programmer dengan identitas chip.
2. Baca NOR dua kali. Simpan kedua dump dengan nama berbeda dan bandingkan ukuran serta SHA-256. Lanjutkan setelah kedua bacaan identik. Simpan satu salinan dump asli di lokasi terpisah sebagai cadangan.
3. Buat salinan kerja dari varian Panasonic yang sudah dikonfirmasi. Ikuti metode yang sesuai dengan revisi papan untuk mempertahankan data identitas unit, termasuk nomor seri. Jika pemetaan data unit belum terverifikasi, tunda penulisan. [Video demonstrasi](https://www.youtube.com/watch?v=SaGJnl2Yz6s)
4. Program image kerja dengan programmer, jalankan **Verify**, lalu baca balik dan cocokkan hasilnya dengan image yang ditulis. Pasang kembali IC NOR mengikuti arah pin 1 yang dicatat.

## 4. Pasang adaptor dan IC Panasonic

1. Lepas IC HDMI Realtek dari motherboard dan siapkan area solder. Bersihkan sisa timah dan flux dari footprint, lalu periksa apakah ada pad terangkat, jembatan timah, atau pad yang hilang.
2. Coba posisi adaptor di atas footprint. Cocokkan sisi bawah adaptor dan penanda orientasi dengan footprint motherboard menggunakan mikroskop dan video rujukan. Periksa seluruh sisi sebelum reflow agar adaptor rata dan tidak bergeser.
3. Solder adaptor ke footprint. Pasang Panasonic MN864739 di sisi atas adaptor dan cocokkan tanda orientasi IC dengan footprint-nya. Pasang regulator AP2112K-1.8V dan kapasitor yang digunakan ulang sesuai posisi pada rujukan visual.
4. Setelah dingin, bersihkan area kerja dan periksa sambungan. Pratinjau di bawah memperlihatkan **sisi atas adaptor**. Gunakan video untuk mencari posisi pada motherboard dan titik penyelarasan yang sesuai. [Video pemasangan](https://www.youtube.com/watch?v=SaGJnl2Yz6s)

![Sisi atas PCB adaptor ADMIRAL](gambar/pcb-admiral-sisi-atas.png)

## 5. Periksa dan uji hasil

1. Dalam kondisi tanpa daya, periksa jembatan solder, kemungkinan hubung singkat ke ground, dan kontinuitas pada titik yang sudah diidentifikasi untuk revisi papan tersebut.
2. Pasang kembali pendingin, kipas, dan sambungan yang diperlukan sebelum menyalakan konsol. Saat uji daya, periksa keluaran regulator **1,8 V** pada titik ukur yang telah dikonfirmasi. Matikan konsol bila suplai abnormal atau komponen cepat panas.
3. Uji boot dengan kabel dan layar HDMI yang diketahui berfungsi. Periksa gambar, audio, serta kestabilan setelah restart. Jika konsol gagal boot, periksa dulu varian image dan hasil baca balik NOR. Jika konsol boot tanpa gambar, periksa suplai adaptor, orientasi IC, dan sambungan solder sebelum mengganti komponen lagi.
