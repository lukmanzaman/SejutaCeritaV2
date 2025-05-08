# Mesin Tua Bergaya Centang Biru

### Kedatangan yang Kurang Strategis

Barnaby Clutterbuck tiba di Little Puddleton-on-the-Wold dengan perasaan campur aduk antara mual akibat perjalanan darat yang berkelok-kelok dan kebingungan profesional yang mendalam. Ia adalah seorang *Front-End Developer*, spesialis dalam seni membuat tombol-tombol di layar tampak menarik dan memastikan teks tidak tumpang tindih dengan gambar kucing lucu. Pekerjaannya melibatkan CSS (Cascading Style Sheets), sebuah bahasa yang, sejauh yang ia tahu, hanya berguna untuk menentukan apakah sebuah kotak harus berwarna biru langit atau biru telur asin. Namun, panggilan darurat dari desa terpencil ini menyebutkan "masalah CSS kritis yang memengaruhi infrastruktur vital". Barnaby curiga ada kesalahpahaman besar, mungkin melibatkan printer kantor yang bandel.

Setibanya di balai desa – sebuah bangunan yang tampak seperti gudang kentang yang bercita-cita menjadi kastil – ia disambut oleh Grizelda "Griz" Throttle. Griz adalah antitesis Barnaby: tangannya berlumuran oli permanen, tatapannya setajam kunci pas 14mm, dan ia memandang laptop Barnaby dengan kecurigaan yang biasanya diperuntukkan bagi politisi yang menjanjikan internet gratis.

"Jadi, kau si ahli... 'cascading' itu?" tanya Griz, menyeka oli dari dahinya dengan punggung tangan, meninggalkan corengan baru. "Benda itu meraung seperti banshee mabuk dan mengeluarkan asap warna ungu tadi pagi. Aku sudah periksa injektor, filter solar, bahkan businya – meskipun aku tahu mesin diesel tak punya busi, tapi saking putus asanya!"

"Mesin?" Barnaby mengerjap. "Saya kira ini masalah website? Mungkin *alignment* logonya miring?"

Griz tertawa, suara serak seperti kerikil di dalam knalpot. "Website? Nak, ini menyangkut 'Si Tua Berdengkur', generator diesel raksasa yang menghidupi seluruh desa ini. Satu-satunya hal yang lebih tua darinya mungkin hanya resep acar bawang warisan nenek buyut Walikota."

### Panel Kendali yang Meresahkan

Walikota Pootle, seorang pria gempal dengan kumis yang tampak hidup sendiri, muncul tergopoh-gopoh. "Ah, Tuan Clutterbuck! Syukurlah Anda datang! Griz di sini hebat dengan mesin, tapi 'Si Tua Berdengkur' ini... sedikit... *modern*."

"Modern?" ulang Barnaby, membayangkan panel kontrol digital canggih.

"Yah, semacam itu," kata Walikota Pootle, menuntun mereka ke sebuah ruangan berbau solar dan keputusasaan. Di tengah ruangan, sebuah generator diesel seukuran badak Sumatera bergetar hebat. Tapi yang membuat Barnaby nyaris pingsan adalah panel kontrolnya: sebuah monitor CRT kuning kusam yang menampilkan halaman web sederhana bertuliskan `kontrol_generator.html`. Ada beberapa tombol virtual bertuliskan "Start", "Stop", dan sebuah *slider* aneh berlabel "Tingkat Kedengkuran (RPM)".

"Ini... ini..." gagap Barnaby. "Anda mengontrol generator diesel... dengan HTML dan CSS?"

"Brilian, bukan?" kata Walikota Pootle bangga. "Mendiang Horatio Pertwilliger yang membuatnya. Katanya, 'lebih intuitif daripada tuas-tuas membosankan'. Dia juga yang membuat website desa kami."

Barnaby mendekat, menatap ngeri pada kode sumber yang muncul saat ia mengklik kanan (untungnya fungsi itu masih ada). Itu adalah mimpi buruk: tag `<blink>` yang sudah punah, *inline styles* di mana-mana, dan file `style.css` yang isinya lebih mirip puisi surealis daripada kode. Ada baris seperti:

```css
#piston-utama {
  border: 1px solid /* Coba tebak warnanya apa? */;
  animation: getar-manja 3s infinite linear;
  margin-left: -2px; /* Karena terasa benar saja */
}

.katup-buang:hover {
  background-color: #BADA55; /* Warna favorit keponakan Horatio */
  transform: rotate(1deg); /* Untuk efek dramatis */
}

/* Kalau website dikunjungi lebih dari 10 orang, bikin mesinnya agak batuk: */
body.ramai .injector-primer::before {
  content: "Uhuk!";
  color: red !important; /* SANGAT PENTING, JANGAN DIHAPUS!!! */
}
```

"Ini... ini gila," bisik Barnaby. "CSS ini tidak seharusnya... melakukan *ini*."

"Aku bilang juga apa," gerutu Griz, memukul sisi generator dengan kunci pas. "Pasti masalah mekanis. Mungkin bearing-nya aus." Dengkur mesin sedikit berubah setelah pukulan itu, tapi tetap tidak stabil.

### Korelasi yang Menggelikan

Masalah memuncak ketika Walikota Pootle dengan antusias membuka laptopnya. "Lihat! Trafik website kita naik! Halaman 'Lomba Melucu Tahunan' sedang viral!"

Bersamaan dengan lonjakan pengunjung di grafik *analytics*, 'Si Tua Berdengkur' mulai bergetar hebat, mengeluarkan bunyi *klonthang-klonthang* yang mengerikan, dan asap ungunya kembali mengepul.

"Tunggu sebentar," kata Barnaby, matanya terpaku pada baris kode dengan komentar `/* Kalau website dikunjungi lebih dari 10 orang... */`. Ia memeriksa *network inspector* dan melihat *class* `ramai` memang ditambahkan ke `<body>` ketika jumlah pengunjung melewati ambang batas tertentu. *Pseudo-element* `::before` pada `.injector-primer` dengan properti `content: "Uhuk!";` dan `color: red !important;` tampak aktif.

"Tidak mungkin," gumam Barnaby. "Tidak mungkin properti `content` dan `color` pada CSS... diterjemahkan menjadi instruksi fisik untuk injektor bahan bakar?"

"Horatio memang sedikit eksentrik," kata Walikota Pootle. "Dia pernah mencoba membuat pemanggang roti yang dikontrol oleh *tweet*. Hasilnya roti gosong dan akun Twitternya di-suspend."

Barnaby menyadari kengerian situasinya. Horatio, dalam kejeniusan gilanya, pasti telah meretas *firmware* generator dan membuat antarmuka aneh yang menafsirkan perubahan *style* CSS tertentu – mungkin perubahan warna, posisi, atau bahkan properti `content` – sebagai perintah langsung ke komponen mekanis mesin. Semakin banyak orang melihat halaman Lomba Melucu, semakin "merah" dan "uhuk" injektor primernya menurut CSS, dan semakin kacau pula semprotan solarnya di dunia nyata. Ini bukan sekadar *bug* CSS, ini adalah *bug* CSS yang berpotensi meledakkan satu desa.

### Solusi Gaya Sentuhan Akhir

"Cepat! Kita harus menghentikan Lomba Melucu!" seru Walikota Pootle.

"Tidak perlu!" pekik Barnaby, tangannya gemetar di atas keyboard. "Saya hanya perlu... mengubah CSS-nya!"

Griz menatapnya seolah Barnaby baru saja menyarankan memperbaiki mesin dengan doa dan harapan.

Barnaby menavigasi kursornya ke baris kode yang bermasalah. Ia menghapus `color: red !important;`.

"Jangan dihapus!" teriak Walikota Pootle, teringat komentar Horatio.

"Saya tidak menghapusnya, saya mengubahnya!" balas Barnaby panik. Ia mengetik cepat: `color: green; /* Lebih menenangkan, kan? */`. Ia menekan Ctrl+S.

Monitor berkedip. Di dunia nyata, 'Si Tua Berdengkur' tersedak sejenak, lalu suara *klonthang-klonthang*-nya mereda. Getarannya menjadi lebih teratur. Asap ungu menghilang, digantikan kepulan hitam normal yang melegakan. Mesin itu kembali berdengkur stabil, meski sedikit lebih... hijau? Entahlah.

Griz menatap generator, lalu ke monitor, lalu ke Barnaby. "Jadi... kau memperbaiki mesin diesel... dengan mengubah warna tulisan 'Uhuk' di layar?"

"Secara teknis, ya," jawab Barnaby, merasa perlu mandi air panas selama seminggu.

Walikota Pootle bertepuk tangan. "Luar biasa! Teknologi memang hebat! Sekarang, Tuan Clutterbuck, bisakah Anda sekalian mengoptimalkan *meta description* generator ini agar lebih ramah SEO?"

Barnaby hanya bisa menatap kosong. Ia memutuskan, saat itu juga, bahwa karirnya selanjutnya mungkin akan melibatkan sesuatu yang jauh lebih tidak berbahaya. Seperti beternak lumut atau mengoleksi perangko langka yang tidak terhubung ke internet.

---
**Illustration:** "A frantic-looking web developer in a clean shirt typing furiously on a laptop connected by a mess of wires to a massive, greasy, vibrating old diesel generator the size of a small car. Beside him, a tough female mechanic in oily overalls holds a giant wrench, looking utterly bewildered at the laptop screen which displays brightly colored CSS code. In the background, a portly mayor with a ridiculously large mustache beams proudly. The generator is emitting a faint puff of green smoke."