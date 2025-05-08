# Kekacauan Piksel di Pinggir Kolam

## Gejala Aneh di Perairan Umum

Barnaby Button, Manajer Kolam Renang Umum Kota Praja Indah Permai Sejahtera (atau KPUKPIPS, sebuah akronim yang hanya bisa diucapkan setelah latihan yoga lidah intensif), sedang mengalami hari yang buruk. Sebenarnya, minggu yang buruk. Atau mungkin lebih tepatnya, era yang buruk sejak sistem manajemen kolam renang berbasis web yang baru dipasang tiga bulan lalu. Bukan karena sistemnya tidak berfungsi. Oh, sistemnya berfungsi *terlalu* baik, dengan cara yang paling membingungkan dan merusak properti.

Pagi itu, air di kolam Olimpiade berubah menjadi warna ungu lavender yang semarak. Kemarin, warnanya hijau limau menyilaukan. Minggu lalu, sempat ada pola kotak-kotak biru dan putih seperti taplak meja piknik selama dua jam penuh sebelum kembali normal (atau senormal mungkin). Ini bukan alga. Ini bukan bahan kimia. Barnaby yakin ini sesuatu yang lebih... digital.

"Pak Herman," kata Barnaby pada penjaga kolam veteran yang sedang sibuk memoles peluitnya dengan tatapan kosong. "Apakah Anda melihat... sesuatu yang aneh pagi ini?"

Pak Herman, yang telah bekerja di kolam ini sejak airnya masih dialirkan manual pakai ember, hanya mendengus. "Aneh? Setiap hari aneh sejak komputer itu datang, Pak Barnaby. Kemarin ubin di jalur tiga geser lima senti ke kiri. Hari ini ungu. Besok mungkin ada air mancur di tengah kolam dangkal. Zaman sekarang."

Barnaby menghela napas. Ubin yang bergeser. Jalur renang yang kadang tampak sedikit 'mengambang'. Dan sekarang, air berwarna ungu. Dia meraih teleponnya dengan jari gemetar. Hanya ada satu orang yang mungkin (atau mungkin tidak) mengerti ini.

## Kedatangan Sang Penyihir Kode

Agnes Periwinkle tiba dengan sepeda lipatnya, lengkap dengan helm yang dihiasi stiker 'I ❤️ Debugging' dan tas punggung yang menggembung mencurigakan, kemungkinan berisi cukup kabel untuk menghubungkan seluruh kota ke pemanggang roti. Agnes adalah Teknisi IT Utama Kota Praja, seorang wanita muda yang berkomunikasi lebih lancar dalam Python daripada bahasa manusia dan menganggap interaksi sosial sebagai *runtime error* yang mengganggu.

"Masalahnya apa, Barnaby?" tanyanya tanpa basa-basi, matanya sudah memindai permukaan kolam ungu dengan intensitas seorang ahli bedah yang melihat organ dalam yang salah tempat.

"Masalahnya?" Barnaby merentangkan tangannya dengan putus asa ke arah kolam. "Lihat saja! Ungu! Kemarin hijau! Ubinnya main petak umpet! Ini mimpi buruk!"

Agnes mengeluarkan laptopnya, duduk di kursi plastik tepi kolam, dan mulai mengetik dengan kecepatan yang membuat jari-jari Barnaby terasa lamban seperti siput mabuk. "Hmm," gumamnya. "Sepertinya ada *conflict* pada *stylesheet* global. Mungkin properti `background-color` untuk `.pool-water-status` menimpa *default value*."

"Maksudmu... kode komputer membuat air kolam jadi ungu?" tanya Barnaby, merasa kepalanya mulai berputar.

"Secara teknis, ya," jawab Agnes, matanya tak lepas dari layar. "Antarmuka web untuk sistem manajemen ini, yang Anda gunakan untuk melihat jadwal pembersihan dan suhu air, tampaknya... terintegrasi agak terlalu dalam dengan aktuator fisik kolam."

"Agak terlalu dalam?" ulang Barnaby. "Seberapa dalam?"

"Cukup dalam sehingga `border-radius: 50%;` mungkin akan membuat kolam jadi bulat sempurna jika saya tidak hati-hati," kata Agnes datar. "Dan saya baru saja menemukan komentar kode dari programmer magang sebelumnya: `//TODO: Pisahkan rendering visual dari kontrol fisik. Mungkin penting?` Rupanya dia tidak pernah sempat mengerjakannya."

## Operasi Penyelamatan Gaya Bertingkat

Barnaby menatap Agnes, lalu ke kolam ungu, lalu kembali ke Agnes. Otaknya mencoba memproses informasi ini, tetapi rasanya seperti mencoba menjalankan perangkat lunak desain grafis canggih di kalkulator saku. Jadi, setiap kali Agnes atau stafnya mengubah warna tombol atau tata letak di *website* manajemen kolam, itu secara harfiah mengubah kolam fisik?

"Jadi... ubin yang bergeser itu..."

"Kemungkinan besar karena seseorang mencoba mengatur `margin` atau `padding` pada elemen tabel jadwal renang di *dashboard*," jelas Agnes. "Dan jalur renang yang mengambang? Mungkin properti `z-index` yang salah diterapkan pada `div` penanda jalur."

Sementara Agnes terus bertarung dengan apa yang Barnaby sekarang sebut sebagai "Lembar Gaya Penuh Derita" (Cascading Strife Sheets), beberapa pengunjung mulai berdatangan. Seorang ibu muda menatap kolam ungu dengan curiga. "Apakah aman berenang di situ?" tanyanya pada Pak Herman.

Pak Herman, yang sedang menyapu daun tak kasatmata dari dek kolam, hanya mengangkat bahu. "Warnanya saja yang aneh, Bu. Kemarin hijau, tidak ada yang keracunan." Jawaban itu entah bagaimana tidak terlalu meyakinkan.

Barnaby mencoba mengalihkan perhatian. "Mungkin ada masalah dengan pompa filter!" serunya sedikit terlalu keras, berharap menciptakan umpan palsu yang meyakinkan. Dia bergegas ke ruang pompa, diikuti oleh beberapa pengunjung yang penasaran, meninggalkan Agnes sendirian dengan misinya untuk menyelamatkan kolam dari dirinya sendiri (atau lebih tepatnya, dari kode CSS-nya).

Di ruang pompa, Barnaby berpura-pura memeriksa alat pengukur dan memutar katup acak. Semua tampak normal. Tentu saja normal. Masalahnya bukan mekanis. Masalahnya ada pada baris kode yang mungkin sedang ditulis Agnes saat ini, yang bisa jadi sedang mengubah tekanan air atau menambahkan gelembung imajiner ke Jacuzzi.

Tiba-tiba, terdengar jeritan dari arah kolam.

## Efek 'Display: None' yang Meresahkan

Barnaby dan kerumunan kecilnya berlari kembali ke tepi kolam. Pemandangannya sungguh... kosong. Air kolam ungu itu lenyap. Benar-benar lenyap. Para perenang yang tadi sudah mulai masuk, kini tergantung beberapa meter di udara dengan ekspresi kaget yang membeku, sebelum gaya gravitasi menyadari apa yang terjadi dan menjatuhkan mereka dengan bunyi 'gedebuk' yang menyakitkan di dasar ubin kolam yang kering kerontang.

Di tengah kekacauan itu, Agnes menatap layar laptopnya dengan horor. "Oh tidak," bisiknya. "Saya... saya tidak sengaja menerapkan `display: none;` ke elemen `#main-pool-container` saat mencoba menyembunyikan *banner* promosi renang malam."

Pak Herman, untuk pertama kalinya, terlihat sedikit panik. Dia menjatuhkan sapunya.

"CEPAT LAKUKAN SESUATU, AGNES!" raung Barnaby, suaranya pecah karena panik murni.

Dengan jari-jari gemetar, Agnes mengetik dengan panik. `display: block !important;` Enter.

Dalam sekejap, air kembali. Bukan dengan lembut mengisi kolam, tapi meledak ke atas seperti geyser raksasa dari dasar, menyiram semua orang di tepi kolam – Barnaby, Agnes, Pak Herman, para pengunjung yang malang – dengan gelombang air ungu lavender yang deras. Ketika air akhirnya tenang, kolam kembali terisi, meskipun beberapa perenang tampak sedikit trauma dan banyak ubin sekarang miring pada sudut yang sangat tidak estetis.

## Kembali ke Dasar (Secara Harfiah)

Hari itu berakhir dengan rapat darurat Dewan Kota Praja. Sistem manajemen kolam renang super canggih itu dicabut instalasinya saat itu juga. Mereka memutuskan untuk kembali menggunakan papan tulis putih dan spidol untuk jadwal, serta termometer raksa kuno untuk suhu air.

Agnes dipindahkan ke departemen pengarsipan digital, di mana potensi kerusakannya dianggap minimal (meskipun ada rumor tentang laci arsip yang kadang-kadang mengubah urutan alfabetisnya sendiri).

Barnaby Button, meskipun basah kuyup dan stres, merasa sedikit lega. Kolam renangnya mungkin tidak lagi 'pintar', tapi setidaknya warnanya biru dan ubinnya tidak lagi mencoba bermain teka-teki geser setiap hari.

Pak Herman kembali ke rutinitasnya, memoles peluit dan menyapu daun, sesekali melirik ke arah kolam biru yang membosankan namun dapat diprediksi itu. Dia bahkan mungkin tersenyum sedikit, meskipun tidak ada yang bisa memastikannya. Airnya tetap biru keesokan harinya. Dan hari berikutnya. Sebuah kemenangan kecil untuk kewarasan di Kota Praja Indah Permai Sejahtera.

---
**Illustration:** "A swimming pool manager in a soaked suit looking horrified as a female IT technician frantically types on a laptop by the poolside. The Olympic-sized swimming pool beside them is completely empty, with swimmers comically suspended mid-air for a split second before falling to the tiled bottom. The water should look like it vanished instantly, leaving behind confused splashes frozen in time. The overall style should be absurdist cartoon, reminiscent of chaotic scientific mishaps."