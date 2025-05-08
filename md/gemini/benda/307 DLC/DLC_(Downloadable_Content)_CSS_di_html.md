# Kode Sumber Kehidupan Penuh Bug

## Tentang CSS yang Terlalu Bersemangat dan Secangkir Kopi Pahit

Ratna Wulandari bukanlah tipe orang yang percaya pada keajaiban, takdir, atau bahkan sarapan seimbang. Dia percaya pada tenggat waktu yang kejam, klien yang rewel, dan kekuatan mahadahsyat dari kombinasi `Ctrl+S` yang kompulsif. Sebagai seorang desainer web lepas yang hidupnya lebih banyak dihabiskan menatap layar daripada jendela, dunianya terdiri dari hexadecimal, tag div yang bersarang tak keruan, dan aliran kafein yang tak pernah putus.

Proyek terbarunya adalah mimpi buruk berlapis gula: sebuah situs web untuk perusahaan *lifestyle coaching* bernama "Hidup Harmonis Sempurna". Nama yang ironis, mengingat proses pembuatannya jauh dari harmonis atau sempurna. Kliennya, seorang pria bernama Pak Budiman yang antusiasmenya hanya bisa ditandingi oleh ketidakpahamannya tentang cara kerja internet, terus-menerus meminta perubahan "kecil" yang memerlukan perombakan total struktur CSS.

Malam itu, ditemani rembulan pucat yang menyelinap malu-malu di antara gedung-gedung dan secangkir kopi ketiga yang rasanya sudah seperti air aki, Ratna sedang berjibaku dengan `gaya-hidup-harmonis.css`. Pak Budiman baru saja mengirim email pukul 2 pagi (lengkap dengan 17 emoji jempol) meminta agar "semua elemen terasa lebih lega". Dengan desahan yang bisa mengeringkan samudra kecil, Ratna mengetik:

```css
body {
  padding: 30px;
  /* Semoga ini cukup lega buatmu, Pak Tua! */
}
```

Dia menekan `Ctrl+S`, mengunggah file itu ke server *staging*, lalu terhuyung ke tempat tidur, otaknya sudah terasa seperti bubur kode.

## Pagi yang Sedikit Miring dari Sumbu Normalnya

Ratna terbangun karena suara alarm ponselnya yang melengking, suara yang biasanya menandakan dimulainya siklus penderitaan harian. Namun, ada yang aneh. Sangat aneh. Saat dia mencoba meraih ponsel di nakas, tangannya membentur udara kosong. Ponselnya ada di sana, tetapi terasa... lebih jauh?

Dengan mata setengah terbuka, dia duduk. Dan segera menyadari masalahnya. Seluruh perabotan di kamarnya – tempat tidur, lemari, meja rias, bahkan tumpukan buku tentang "JavaScript untuk Pemula yang Menyesal" – tampak telah bergeser menjauh dari dinding sekitar 30 sentimeter. Ada ruang kosong aneh yang mengelilingi setiap benda, seolah-olah kamarnya tiba-tiba memutuskan untuk menerapkan *social distancing* pada isinya sendiri.

"Aneh," gumamnya, mengira itu efek samping kurang tidur atau kopinya semalam mungkin dicampur sesuatu yang tidak terduga, seperti deterjen. Dia mengabaikannya, bergegas ke kamar mandi. Saat menyikat gigi, dia melihat ke cermin dan hampir menyemburkan pasta giginya. Wajahnya tampak... normal. Tapi bingkai cermin itu? Bingkai cermin itu sekarang memiliki bantalan tak terlihat selebar 30 sentimeter di sekelilingnya, membuatnya tampak melayang canggung di dinding.

Sepanjang pagi, keanehan berlanjut. Cangkir kopinya terasa memiliki aura tak terlihat di sekelilingnya, membuatnya sulit digenggam. Saat mencoba mengetik di laptopnya, keyboardnya terasa sedikit tergeser dari posisi biasanya. "Pasti gempa mikro," putusnya, "Atau mungkin gravitasi sedang libur hari ini."

## Ketika Gaya Mengambil Alih Kendali

Hari itu berjalan seperti mimpi demam seorang programmer. Email dari Pak Budiman datang lagi, kali ini meminta *header* situs web dibuat "lebih menonjol, lebih berani!". Sambil menggerutu, Ratna membuka `gaya-hidup-harmonis.css` lagi.

```css
header {
  font-weight: bold;
  font-size: 2.5em; /* Biar puas! */
  color: #FF0000; /* Merah menyala biar makin JRENG! */
}
```

Dia menyimpan file itu. Seketika, suara klakson mobil di luar jendela apartemennya berubah menjadi raungan memekakkan telinga yang **TEBAL** dan *keras*. Tulisan merek di kemasan sereal sarapannya tiba-tiba membesar tiga kali lipat dan berubah warna menjadi merah menyala yang menyakitkan mata. Bahkan suara dengkuran kucing tetangga yang biasanya samar kini terdengar seperti mesin diesel yang sedang sekarat, dengan penekanan **BOLD** pada setiap dengkurannya.

"Oke, ini sudah tidak lucu," kata Ratna pada dirinya sendiri, mulai curiga bahwa kopi paginya mungkin benar-benar mengandung bahan bakar roket. Dia mencoba menenangkan diri dengan mengerjakan fitur lain: tombol "Unduh Konten Eksklusif Kami!". Pak Budiman menginginkan tombol ini sebagai *Downloadable Content* (DLC) premium, berisi afirmasi positif harian atau semacamnya. Ratna, yang afirmasi positif hariannya adalah "Semoga server tidak *down*", hanya bisa memutar bola matanya.

Dia membuat tombolnya, lalu iseng menambahkan sedikit efek visual di CSS:

```css
.tombol-dlc-premium:hover {
  opacity: 0.5;
  transform: scale(1.1);
}
```

Saat dia mengarahkan kursor mouse ke tombol itu di layar pratinjau, dia merasakan sensasi aneh. Tubuhnya tiba-tiba terasa sedikit transparan, dan dia merasa sedikit lebih besar, seolah-olah baru saja menghirup helium. Dia menjauhkan kursor, dan efeknya hilang. Dia mencobanya lagi. *Hover*. Transparan dan membesar. Lepas *hover*. Normal.

Sebuah bohlam imajiner (yang mungkin juga terpengaruh CSS dan sekarang berwarna `#FFFF00`) menyala di atas kepalanya. Dia melihat file `gaya-hidup-harmonis.css`. Dia melihat kekacauan di apartemennya. Dia melihat tombol DLC premium yang membuatnya tembus pandang sesaat.

"Tidak mungkin..." bisiknya. "Tidak mungkin CSS sialan ini..."

## Debugging Realitas dengan Kepanikan

Dengan tangan gemetar, dia membuka kembali file CSS itu. Dia menggulir ke atas, ke bagian `body`. Dihapusnya baris `padding: 30px;`. Dia menekan `Ctrl+S`.

*WUUSSHH!*

Semua perabotan di kamarnya serentak meluncur kembali ke posisi semula menempel dinding dengan bunyi gedebuk yang memuaskan sekaligus mengerikan. Bingkai cermin kembali normal. Cangkir kopinya terasa padat lagi.

Ratna menatap layar dengan ngeri. Entah bagaimana, file CSS untuk situs web kliennya telah terhubung... ke realitasnya. Setiap properti gaya yang dia tulis tidak hanya memengaruhi tampilan situs web, tetapi juga tampilan dan nuansa dunianya. Perubahan `padding` menggeser objek fisik. Perubahan `font-weight` dan `color` memengaruhi intensitas dan warna suara serta teks di dunia nyata. Efek `:hover` pada tombol DLC itu... yah, itu jelas memiliki efek samping yang tidak terdokumentasi.

"Jadi," pikirnya, panik mulai merayap seperti *bug* dalam kode yang buruk, "selama ini aku bukan hanya mendesain ulang situs web Pak Budiman, tapi juga... diriku sendiri? Dan apartemenku? Dan mungkin juga kucing tetangga?"

Dia teringat tentang permintaan DLC. Jika sebuah tombol bisa membuatnya tembus pandang, apa yang bisa dilakukan dengan menambahkan *class* baru ke elemen `<body>` di HTML imajiner hidupnya? Bisakah dia menambahkan `class="kesabaran-tingkat-dewa"`? Atau `class="kemampuan-memahami-pajak"`? Konsep "Downloadable Content" untuk kehidupan nyata tiba-tiba tampak sangat menggoda sekaligus sangat berbahaya.

Bagaimana jika dia salah ketik? Bagaimana jika dia tidak sengaja menulis `display: none;` pada dirinya sendiri? Atau lebih buruk lagi, `position: absolute; left: -9999px;`?

Dengan jantung berdebar kencang, Ratna melakukan satu-satunya hal yang bisa dipikirkan oleh seorang programmer yang terpojok: dia menyeleksi seluruh isi file `gaya-hidup-harmonis.css`, dari `body` hingga `.tombol-dlc-premium`, dan membungkus semuanya dalam komentar besar.

```css
/*
body {
  padding: 30px;
  ... SEMUA KODE LAINNYA ...
}

.tombol-dlc-premium:hover {
  opacity: 0.5;
  transform: scale(1.1);
}
*/
```

Dia menekan `Ctrl+S` dengan keras, seolah-olah itu bisa mengusir iblis digital yang merasuki hidupnya.

Seketika, dunia di sekitarnya kehilangan... gaya. Warna-warna menjadi pudar dan monoton, seperti situs web tahun 90-an sebelum ada CSS. Suara klakson mobil kembali normal, tetapi tanpa kedalaman atau nuansa. Kucing tetangga mendengkur tanpa penekanan. Apartemennya terasa fungsional, tetapi hambar. Semuanya kembali ke *default browser style*.

Ratna menatap dunianya yang kini *unstyled*. Rasanya... aman. Membosankan, memang. Tapi setidaknya cangkir kopinya tidak lagi mencoba melayang atau berubah warna jadi merah menyala. Mungkin, pikirnya, hidup tanpa gaya lebih baik daripada hidup dengan gaya yang penuh *bug*. Dia akan bilang pada Pak Budiman bahwa servernya bermasalah. Sangat, sangat bermasalah.

---
**Illustration:** "A frantic woman in a cluttered apartment surrounded by furniture weirdly floating exactly 30cm from the walls, staring in horror at her computer screen displaying CSS code, while outside the window, text on billboards is giant, bold, and bright red."