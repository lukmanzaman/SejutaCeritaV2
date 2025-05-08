# Atur Ulang Penanggalan Gaya Bebas

### Departemen yang Warnanya Agak Pudar

Departemen Penataan Ulang Waktu (DPUW) bukanlah tempat yang ingin Anda kunjungi, kecuali jika Anda benar-benar, *benar-benar* tidak punya pilihan lain, atau mungkin tersesat saat mencari toilet umum terdekat. Gedungnya berwarna krem yang membosankan, jenis krem yang sepertinya menyerah pada kehidupan sekitar tahun 1983 dan memutuskan untuk tetap seperti itu selamanya. Di dalamnya, suasananya kurang lebih sama, hanya saja ditambah aroma samar kubis rebus dan keputusasaan birokratis.

Barnaby Puttergill, seorang Penata Gaya Temporal Junior Kelas Tiga, sedang menatap monitornya dengan intensitas seseorang yang mencoba memahami mengapa alam semesta begitu kejam padanya. Di layar terpampang file bernama `universal_time.css`. Isinya adalah serangkaian aturan gaya yang, secara teori, seharusnya membuat aliran waktu di kota terasa lebih… *estetis*.

Ini adalah gagasan brilian dari Kepala DPUW, Agnes Periwinkle, seorang wanita yang gaya rambutnya sekaku keyakinannya pada kekuatan transformatif Cascading Style Sheets. Beberapa tahun lalu, setelah mengikuti seminar akhir pekan tentang "Modernisasi Layanan Publik Melalui Antarmuka Pengguna yang Intuitif", Agnes pulang dengan sebuah wahyu: jika CSS bisa membuat situs web yang jelek jadi indah, mengapa tidak bisa melakukan hal yang sama untuk, katakanlah, hari Selasa?

Maka dimulailah Proyek ChronoStyle. Idenya sederhana, sekaligus benar-benar gila. Mereka akan menerapkan aturan CSS pada struktur fundamental waktu itu sendiri. Februari, misalnya, diberi `background-color: pink;` (meskipun dalam praktiknya lebih sering muncul sebagai warna salmon pucat yang meragukan). Akhir pekan mendapat `padding-bottom: 10%;` untuk memberikan "ruang bernapas ekstra". Hari Senin, tentu saja, diberi `font-weight: bold;` dan `text-transform: uppercase;` agar terasa lebih tegas dan… Senin.

Awalnya, semua berjalan relatif lancar, dalam artian kekacauan yang terjadi masih bisa dikategorikan sebagai "keunikan lokal". Orang-orang mulai terbiasa dengan hari Rabu yang kadang-kadang memiliki `float: left;`, menyebabkan mereka sedikit miring saat berjalan, atau bulan Juli yang sesekali mengalami `opacity: 0.8;`, membuatnya terasa agak transparan dan kurang substansial.

### Ketika Titik Koma Menjadi Masalah Kosmik

Namun, belakangan ini, segalanya mulai lepas kendali. Laporan-laporan aneh membanjiri meja Barnaby (yang secara teknis bukan mejanya, tapi tumpukan formulir B-7 Gamma yang belum diproses). Ada keluhan tentang hari Selasa yang tiba-tiba menggunakan `font-family: "Comic Sans MS";`, membuat semua interaksi sosial terasa sangat tidak pantas. Lebih parah lagi, minggu lalu, seluruh blok perkantoran dilaporkan terjebak dalam `animation: spin 1.5s linear infinite;` selama hampir tiga jam setelah seseorang mencoba menerapkan `border-radius: 50%;` pada jam makan siang.

"Puttergill!" Suara Agnes Periwinkle memecah keheningan kantor yang biasanya hanya diisi oleh dengungan lampu neon dan desahan pasrah. Agnes berdiri di ambang pintu kubikel Barnaby, memegang cetakan file `universal_time.css` seolah itu adalah bukti kejahatan keji.

"Ya, Nyonya Periwinkle?" Barnaby mencoba terdengar tenang, padahal jantungnya sedang melakukan `animation: pulse 2s infinite;`.

"File ini," kata Agnes, menusuk kertas itu dengan jari telunjuknya yang kurus. "Ada kesalahan di sini. Titik koma. Baris 472. Setelah properti `z-index` untuk Hari Kamis. Anda menghilangkannya, bukan?"

Barnaby menelan ludah. "Saya… saya tidak yakin, Nyonya. Saya akan memeriksanya lagi."

"Periksa? Puttergill, ini bukan soal memeriksa resep kue! Ini adalah struktur fundamental realitas temporal kita! Sebuah titik koma yang hilang bisa menyebabkan efek riak yang tak terbayangkan! Mungkin itulah sebabnya Divisi Pensiun kemarin melaporkan bahwa waktu sarapan mereka tiba-tiba memiliki `display: none;`! Orang-orang tua itu kelaparan, Puttergill! Gara-gara kecerobohan Anda!"

Barnaby merasa pusing. Dia cukup yakin masalah `display: none;` itu lebih berkaitan dengan pembaruan sistem keamanan kafetaria, tapi berdebat dengan Agnes Periwinkle tentang logika adalah seperti mencoba menjelaskan relativitas umum kepada seekor hamster. Sia-sia dan kemungkinan besar berakhir dengan gigitan.

"Saya akan segera memperbaikinya, Nyonya," kata Barnaby, berusaha memasang ekspresi penyesalan yang meyakinkan.

Agnes mendengus. "Sebaiknya begitu. Dan setelah itu, saya ingin laporan lengkap tentang dampak anomali titik koma ini pada kuartal fiskal saat ini. Gunakan format tabel HTML standar, tiga kolom, tanpa `border-collapse`." Dia berbalik dan pergi, meninggalkan Barnaby dalam awan parfum lavender dan ancaman birokrasi terselubung.

### Menyelami Kode Waktu (dan Debu di Basement)

Dengan perasaan tertekan, Barnaby kembali menatap kode di layarnya. Baris 472: `thursday { z-index: 10; }`. Memang tidak ada titik koma. Tapi apakah itu benar-benar penyebab kekacauan? Rasanya terlalu… sederhana.

Dia memutuskan untuk melakukan sesuatu yang jarang dilakukan pegawai DPUW: turun ke basement. Di sanalah letak jantung Proyek ChronoStyle, unit pemrosesan pusat yang dijuluki Mesin Quantum Kalender, atau MQK. Mesin itu adalah sebuah kotak logam raksasa berwarna abu-abu, berdengung dengan energi yang tidak menyenangkan, dan ditutupi lapisan debu setebal buku telepon kota kecil.

Barnaby menemukan terminal akses darurat di belakang salah satu panel servis yang longgar. Setelah mengetikkan kata sandi default (`password123`, tentu saja), dia berhasil masuk ke sistem inti MQK. Dia mulai menelusuri log dan file konfigurasi, mencari petunjuk.

Dan kemudian dia menemukannya. Bukan di dalam kode `universal_time.css`, tapi dalam file komentar internal yang tampaknya ditulis oleh teknisi sebelumnya, seorang pria bernama Horace yang pensiun dini setelah insiden misterius yang melibatkan hari Selasa dan properti `transform: skewX(-30deg);`.

Komentar itu berbunyi:
```
/* PERINGATAN KERAS BAGI SIAPAPUN YANG MEMBACA INI: */
/* MQK ini agak terlalu... literal. Dia tidak HANYA MENGATUR TAMPILAN waktu. */
/* Dia menganggap properti CSS sebagai instruksi FISIKA. */
/* Contoh: 'margin-bottom: 10px;' benar-benar menciptakan celah spasial 10 piksel di bawah elemen waktu tersebut. */
/* 'Padding' menyebabkan distorsi ruang-waktu lokal. Gunakan SANGAT hati-hati, */
/* terutama di dekat akhir pekan atau hari libur nasional. */
/* Dan demi Tuhan, JANGAN PERNAH mencoba menggunakan 'position: absolute;' pada hari Senin. */
/* Horace pergi sekarang. Semoga berhasil. Anda akan membutuhkannya. */
/* P.S. Titik koma itu penting, tapi bukan SEPERTI ITU pentingnya. Fokus pada semantik, bukan sintaks. */
```

Barnaby membeku. Jadi, selama ini… bukan *kode* CSS-nya yang salah. Itu adalah *interpretasi* mesinnya. MQK tidak hanya membuat waktu *terlihat* seperti diatur oleh CSS; dia benar-benar *mengubah fisika waktu* agar sesuai dengan aturan gaya tersebut. Properti `font-weight: bold;` pada hari Senin secara harfiah membuatnya terasa lebih berat karena MQK memanipulasi gravitasi lokal. `float: left;` benar-benar menggeser sebagian hari ke sisi kiri dimensi spasial terdekat.

Ini bukan masalah titik koma. Ini masalah semantik kosmologis yang disebabkan oleh birokrat yang terlalu bersemangat dengan seminar akhir pekan.

### Memperbaiki Waktu dengan Perintah Penting

Pikiran Barnaby berpacu. Jika MQK begitu literal, mungkin dia bisa menggunakan sifat itu untuk memperbaikinya? Dia perlu menimpa semua aturan aneh itu dengan sesuatu yang mendasar, sesuatu yang memaksa waktu kembali ke perilaku normalnya.

Tangannya gemetar saat dia mengetikkan satu baris kode baru ke dalam file konfigurasi inti MQK, tepat di bawah komentar peringatan Horace:

```css
* {
  all: initial !important;
  display: block !important;
  position: relative !important;
  float: none !important;
  animation: none !important;
  transition: none !important;
  transform: none !important;
  font-family: "Times New Roman", serif !important; /* Untuk jaga-jaga */
  color: black !important;
  background-color: white !important; /* Kembali ke dasar */
}
```

Dia menambahkan direktif `!important` pada setiap properti, berharap itu cukup untuk menimpa perintah Agnes yang lebih spesifik namun kacau. Dengan napas tertahan, dia menekan 'Enter'.

Gedung DPUW bergetar hebat. Lampu-lampu berkedip liar. Dari luar terdengar serangkaian bunyi *plop* yang aneh, seolah-olah potongan-potongan waktu yang salah tempat akhirnya kembali ke posisi semula. Dengungan MQK berubah dari nada mengancam menjadi dengkuran yang lebih tenang dan stabil.

Ketika getaran berhenti, Barnaby melihat ke luar jendela basement. Dunia tampak… normal. Tidak ada lagi trotoar yang miring, tidak ada lagi orang yang berputar tanpa henti, tidak ada lagi nuansa warna salmon pucat di langit Februari. Hanya kota biasa yang membosankan.

Barnaby tersenyum lega. Dia berhasil. Dia telah menyelamatkan waktu dari CSS.

Tentu saja, keesokan harinya, dia dipanggil lagi oleh Agnes Periwinkle. Bukan untuk dipuji, tetapi untuk dimarahi karena telah "mengatur ulang semua pengaturan default tanpa formulir persetujuan B-12 Omega". Dia juga diminta membuat laporan baru, kali ini menjelaskan "penyimpangan tak terduga dari palet warna korporat yang telah disetujui", dalam format presentasi slide dengan transisi *wipe* antar halaman. Barnaby hanya bisa menghela napas. Setidaknya, hari Selasa tidak lagi terasa seperti ditulis dalam Comic Sans. Itu sudah cukup untuk saat ini.

---
**Illustration:** "A frantic, nerdy-looking office worker (Barnaby) typing furiously on a retro computer terminal connected to a massive, humming, grey metal box (MQK) covered in blinking lights and dust in a dim basement. Outside a small basement window, the cityscape looks warped and strangely colored, with some buildings tilted and pedestrians frozen mid-spin. The computer screen shows CSS code with lots of '!important' flags."