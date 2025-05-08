# Kode Lengket Pemodelan Kenyataan

## Prolog Departemen Kerekayasaan Estetika Terapan

Di sudut kota yang terkenal karena jumlah trotoar retaknya melebihi jumlah warganya yang puas, berdirilah sebuah bangunan yang tampak seperti hasil perkawinan tidak bahagia antara bunker Perang Dingin dan toko pernak-pernik yang meledak. Ini adalah markas besar—atau lebih tepatnya, satu-satunya kantor—Departemen Kerekayasaan Estetika Terapan (DKET), sebuah lembaga semi-pemerintah yang tujuannya sama jelasnya dengan instruksi perakitan furnitur murah. Kepala departemen, satu-satunya pegawai tetap, dan petugas kebersihan paruh waktu adalah orang yang sama: Reginald Piffle.

Reginald bukanlah tipe birokrat biasa. Rambutnya berdiri menantang gravitasi, seolah-olah setiap helai memiliki pendapatnya sendiri tentang arah pertumbuhan. Kacamatanya sering bertengger di ujung hidung, memberinya tatapan permanen seorang pria yang baru saja menemukan bahwa kunci mobilnya ada di dalam lemari es. Ambisinya besar: membawa keindahan desain web—khususnya keajaiban CSS—ke dunia fisik yang membosankan.

"Bayangkan, Agnes!" serunya suatu Selasa pagi yang muram kepada pot kaktus di mejanya (Agnes adalah nama yang dia berikan pada kaktus itu setelah asisten sebelumnya mengundurkan diri dengan alasan 'stres eks… eh, tekanan lingkungan kerja'). "Dunia di mana kita bisa menerapkan `border-radius: 10px;` pada sudut meja yang tajam! Atau `text-align: justify;` pada tumpukan surat kabar kusut! Atau `background-image: url('pantai_tropis.jpg');` pada dinding kantor yang suram ini!"

Agnes si kaktus tidak menjawab, yang oleh Reginald ditafsirkan sebagai persetujuan penuh semangat.

Proyek terbaru Reginald, yang didanai oleh sisa anggaran tahunan yang secara ajaib belum dialokasikan untuk 'konsultan efisiensi' yang tidak pernah muncul, adalah penciptaan 'Lem Penata Gaya Kaskade' (LPSK). Sebuah substansi revolusioner, setidaknya di kepalanya, yang dirancang untuk menerapkan properti gaya CSS langsung ke objek dunia nyata. Teorinya sederhana: oleskan lem, ketikkan properti CSS yang diinginkan pada *remote control* mini yang terhubung ke tabung lem via Bluetooth—sebuah detail teknis yang ia banggakan meskipun belum pernah berhasil menyambungkannya—dan *voila!* Objek tersebut secara ajaib akan mengadopsi gaya tersebut.

Masalahnya, seperti kebanyakan teori Reginald, jauh lebih menarik di atas kertas daripada dalam praktik. Versi prototipe LPSK lebih mirip lem super industri yang sangat agresif daripada alat desain. Apa pun yang disentuhnya akan menempel secara permanen pada apa pun yang ada di dekatnya, terlepas dari perintah CSS apa pun yang (secara teoretis) dikirimkan. *Remote control* Bluetooth-nya lebih sering terhubung ke pemanggang roti tetangga daripada ke tabung lem.

## Eksperimen Posisi Absolut

Hari itu, Reginald memutuskan untuk mengatasi masalah terbesar di kantornya: lemari arsip logam berwarna krem ​​yang membosankan dan selalu sedikit miring ke kiri, tidak peduli seberapa sering dia mencoba mengganjalnya dengan lipatan kertas atau buku panduan CSS yang sudah usang.

"Agnes," katanya pada kaktus, "hari ini kita akan memberikan pelajaran tentang `position: absolute;` pada Tuan Lemari Arsip ini!"

Dia mengambil tabung LPSK prototipe ke-7 (prototipe 1-6 berakhir dengan berbagai tingkat bencana, termasuk insiden di mana sepatu kirinya secara permanen menempel pada langit-langit). Tabung itu berwarna hijau neon cerah dengan label tulisan tangan yang hampir tidak terbaca: "LPSK v.7 - Mungkin Tidak Akan Meledak". Ada peringatan kecil di bagian bawah, dicetak sangat kecil: *Jauhkan dari sinyal Wi-Fi tak terenkripsi dan perasaan putus asa.* Reginald, tentu saja, tidak pernah membacanya. Dia terlalu sibuk memikirkan keindahan `z-index: 999;`.

Dengan hati-hati—sebuah konsep yang relatif bagi Reginald—dia mengoleskan sedikit lem ke dasar lemari arsip. Dia kemudian mundur beberapa langkah, mengangkat *remote control* mini (yang saat ini menampilkan ikon koneksi Bluetooth berkedip-kedip dengan putus asa), dan mengetik dengan penuh keyakinan:

```css
.lemari-arsip {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%); /* Teknik sentering klasik! */
  border: 5px dotted hotpink; /* Sentuhan gaya! */
  box-shadow: 10px 10px 5px rgba(0,0,0,0.5); /* Sedikit drama! */
  background-color: #BADA55; /* Kenapa tidak? */
}
```

Dia menekan tombol 'Terapkan'.

Untuk sesaat, tidak terjadi apa-apa. Agnes si kaktus tampak sama tidak terkesannya seperti biasa. Lalu, terdengar suara 'KRREEEK' yang tidak menyenangkan, diikuti oleh suara 'THWUMP' yang memuaskan. Lemari arsip itu... bergerak. Bukan hanya bergerak, ia meluncur mulus ke tengah ruangan, berhenti tepat di pusat geometris lantai kantor, melayang sekitar setengah meter di atas ubin linoleum yang retak. Ia tidak lagi miring. Ia sempurna di tengah.

"BERHASIL!" Reginald berseru, melompat-lompat kecil. "Agnes, lihat! `position: absolute;` bekerja! Dan warnanya... oh, #BADA55 memang pilihan yang berani!"

Namun, ada beberapa detail kecil yang luput dari perhatian Reginald dalam euforianya. Pertama, lemari itu tidak hanya melayang; ia sedikit bergetar, seolah-olah sedang menahan keinginan untuk melesat ke arah lain. Kedua, tidak ada `border` berwarna pink atau `box-shadow` yang terlihat. Warnanya memang berubah menjadi hijau kekuningan yang agak sakit (#BADA55), tetapi efek lainnya gagal terwujud. Ketiga, dan yang paling mengkhawatirkan, *remote control*-nya kini menampilkan pesan: "Terhubung ke: Termostat Cerdas - Mode Pemanasan Maksimal". Udara di kantor mulai terasa seperti di dalam oven pizza.

## Debugging Dunia Nyata dan Efek Samping Tak Terduga

"Hmm, aneh," gumam Reginald, menyeka keringat di dahinya. "Mungkin ada konflik *specificity*? Atau mungkin properti `border` dan `box-shadow` tidak didukung oleh... eh... matriks realitas fisik?"

Dia mendekati lemari arsip yang melayang itu dengan hati-hati. Ia tampak kokoh, tetapi getarannya semakin kentara. Reginald memutuskan untuk mencoba 'memperbaiki' gayanya.

"Mungkin butuh `!important`," pikirnya, sebuah pemikiran yang seringkali menjadi awal dari malapetaka dalam dunia pengembangan web maupun dunia nyata Reginald.

Dia mengarahkan *remote* lagi dan mengetik:

```css
.lemari-arsip {
  border: 20px solid blue !important; /* Lebih tegas! */
  transform: translate(-50%, -50%) rotate(15deg) !important; /* Sedikit putaran! */
}
```

Dia menekan 'Terapkan'.

Kali ini, reaksinya instan dan jauh lebih dramatis. Lemari arsip itu tiba-tiba berputar 15 derajat, lalu mulai bergetar hebat. Bukan getaran halus, tapi getaran seperti mesin cuci yang diisi batu bata. Suara 'ZZZZZT' keras memenuhi udara, dan lampu kantor mulai berkedip-kedip liar. Alih-alih mendapatkan `border` biru, seluruh permukaan lemari mulai memancarkan cahaya biru redup yang berdenyut.

"Oh, ini tidak bagus," kata Reginald. Dia mencoba mengetik `position: static;` untuk mengembalikannya, tetapi *remote*-nya sekarang hanya menampilkan layar kosong dengan satu kata: "MAAF".

Lemari arsip itu mulai bergerak lagi, tidak meluncur anggun seperti sebelumnya, tetapi tersentak-sentak melintasi ruangan seolah-olah menari cha-cha yang sangat buruk. Ia menabrak meja Reginald, mengirimkan tumpukan kertas dan Agnes si kaktus terbang ke udara. Agnes mendarat dengan selamat di tumpukan formulir pajak yang belum diisi (ironisnya, formulir untuk Departemen Kerekayasaan Estetika Terapan).

Kemudian, sesuatu yang benar-benar aneh terjadi. Setiap kali lemari arsip itu bergetar dan memancarkan cahaya biru, objek lain di ruangan itu ikut bereaksi. Cangkir kopi Reginald tiba-tiba melompat dari meja dan menempel di dinding (`float: left;` yang tidak diminta?). Stapler miliknya mulai membuka dan menutup rahangnya dengan cepat (`animation: bite 0.5s infinite;`?). Dan yang paling membingungkan, poster motivasi di dinding ("Gantung di Sana!") mulai menggulung dirinya sendiri dari bawah ke atas (`overflow: scroll;`?).

"Ini bukan CSS!" seru Reginald. "Ini... ini kekacauan struktural HTML yang serampangan!"

Dia menyadari kesalahannya. LPSK, terutama ketika diperkuat dengan sinyal liar dari termostat tetangga dan mungkin Wi-Fi tak terenkripsi dari kafe di seberang jalan (sesuai peringatan yang tidak dia baca), tidak hanya menerapkan gaya. Entah bagaimana, ia mencoba *memaksakan* struktur Document Object Model (DOM) pada realitas fisik. Lemari arsip itu telah menjadi elemen induk (`<body>` atau mungkin `<div>` utama?), dan semua benda lain di dekatnya secara paksa menjadi elemen anak, mewarisi properti aneh dan tak terduga, terutama ketika perintah `!important` yang gegabah itu ikut bermain. Efek `position: absolute;` awal telah merusak hubungan spasial normal antar objek.

Dan lemnya? Oh, lem itu bekerja dengan sempurna. Setiap kali sebuah objek menempel pada objek lain dalam konfigurasi aneh ini, ia menempel *secara permanen*. Cangkir kopi itu kini menjadi bagian struktural dari dinding. Stapler itu selamanya terjebak dalam siklus menggigit udara.

Tiba-tiba, pintu kantor terbuka. Seorang wanita paruh baya dengan ekspresi masam dan celemek bermotif bunga aster masuk. Itu adalah Nyonya Higgins, pemilik gedung sekaligus korban dari termostat yang kini berjalan liar.

"PIFFLE!" bentaknya. "Kenapa apartemenku terasa seperti sauna Finlandia dan kenapa pemanggang rotiku terus mencoba mengunduh pembaruan firmware dari lemari arsipmu?!"

Sebelum Reginald bisa menjelaskan tentang keajaiban `position: absolute;` dan potensi bencana dari penggunaan `!important` yang tidak bijaksana, lemari arsip yang bergetar itu melakukan manuver terakhirnya. Dengan suara 'CLANG' yang memekakkan telinga, ia melesat ke arah pintu dan menempelkan dirinya dengan kuat ke kusen, secara efektif menyegel pintu kantor dengan lapisan logam berwarna #BADA55 yang berdenyut biru.

Reginald Piffle, Nyonya Higgins yang marah, dan Agnes si kaktus kini terjebak di dalam kantor yang semakin panas, dikelilingi oleh objek-objek yang berperilaku seperti elemen web yang ditulis dengan buruk dan direkatkan secara permanen oleh lem super berkemampuan CSS.

Narator cerita ini (yaitu saya, yang mungkin sedikit bias karena saya terjebak di sini bersama Reginald dan Nyonya Higgins—oh, jangan tanya bagaimana saya bisa ada di sini, itu cerita lain yang melibatkan portal antar dimensi dan mesin fotokopi yang rusak) harus mengakui, meskipun situasinya agak... lengket, ada semacam keindahan absurd dalam kekacauan ini. Setidaknya, lemari arsip itu tidak lagi miring. Itu adalah sebuah kemenangan kecil, bukan? Mungkin. Jika Anda mengabaikan fakta bahwa kita sekarang mungkin perlu mempelajari cara melakukan `display: none;` pada dinding untuk bisa keluar. Dan seseorang benar-benar harus mencabut kabel pemanggang roti Nyonya Higgins.

---
**Illustration:** "An office interior in chaos. A sickly green metal filing cabinet (`#BADA55` color) floats erratically mid-air, glowing faintly blue and vibrating intensely, permanently glued sideways blocking the only door. A man with wild hair (Reginald Piffle) looks panicked. A stern woman in a floral apron (Mrs. Higgins) looks furious. A coffee cup is stuck halfway up a wall. A stapler on a desk is snapping open and shut repeatedly. A potted cactus sits safely on a pile of papers. The style is quirky, absurd, slightly cartoonish, reminiscent of illustrations for humorous sci-fi novels."