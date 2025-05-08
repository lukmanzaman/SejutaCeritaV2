# Jaring Itu Butuh Sedikit Padding

## Kedatangan Makhluk Aneh Berkaus Abu-abu

Desa kami, sebut saja Kampung Ujung Karang karena letaknya memang persis di ujung karang yang menjorok sedikit lancang ke arah laut, adalah tempat yang tenang. Sangat tenang, malah. Saking tenangnya, suara debur ombak kadang terasa seperti teriakan histeris di tengah keheningan perpustakaan. Kami, para nelayan, menjalani hidup dengan ritme yang sama: melaut saat fajar belum sepenuhnya yakin untuk muncul, kembali saat matahari mulai sombong di atas kepala, memperbaiki jaring, lalu mengulanginya lagi. Sampai suatu hari, ketenangan itu diganggu oleh kedatangan seorang pemuda kota yang tampak seperti baru saja dilempar dari pesawat tanpa parasut, langsung ke tumpukan jaring ikan milik Pak Somad.

Namanya, katanya, Budi. Tapi kami lebih sering memanggilnya "Si Kaus Abu-abu" karena, entah kebetulan atau memang pilihan fesyen yang menyedihkan, dia selalu memakai kaus oblong warna abu-abu kusam yang sama setiap hari. Dia tidak banyak bicara pada awalnya, lebih sering duduk di dermaga reyot sambil menatap laptopnya dengan intensitas yang biasanya kami gunakan untuk melacak pergerakan gerombolan ikan tongkol. Sesekali dia bergumam kata-kata aneh: "Flexbox sialan," atau "Kenapa grid-nya nggak mau ke tengah?!" atau yang paling sering, "Butuh lebih banyak `padding`!"

Saya, Ujang, yang sudah makan asam garam lautan (dan kadang-kadang pasir pantai kalau ombak sedang iseng), awalnya menganggapnya hanya turis nyasar yang kehabisan ongkos pulang. Tapi perilakunya semakin hari semakin ganjil. Dia mulai memperhatikan jaring-jaring kami. Bukan memperhatikan dalam artian ingin belajar cara membuatnya, tapi lebih seperti seorang ahli bedah yang sedang mengamati organ dalam pasien yang rumit. Matanya menyipit, jarinya mengetuk-ngetuk udara seolah sedang mengetik kode, dan gumamannya berubah menjadi lebih spesifik.

"Struktur DOM jaring ini... kurang semantik," gumamnya suatu sore saat mengamati saya memperbaiki jaring yang robek.

Saya hanya meliriknya. "DOM? Domba maksudmu? Ini jaring ikan, Nak. Buat nangkap ikan, bukan domba."

Dia menggeleng cepat, matanya berbinar aneh. "Bukan, Pak Ujang! Document Object Model! Lihat, simpul-simpul ini... ini kan seperti *nested divs*! Tapi *styling*-nya berantakan. Tidak ada *class* yang jelas, *ID*-nya ambigu. Bagaimana *browser*... eh, maksud saya, bagaimana ikan bisa 'merender' ini dengan benar?"

Saya memutuskan saat itu juga bahwa Si Kaus Abu-abu ini kemungkinan besar otaknya terbuat dari rumput laut kering yang sudah terlalu lama dijemur.

## Revolusi Struktur Jaring Berbasis CSS

Kegilaan itu mencapai puncaknya beberapa hari kemudian. Budi, dengan semangat seorang misionaris yang baru menemukan kitab suci, mendekati saya dengan membawa gulungan kertas penuh coretan panah, kotak, dan istilah yang terdengar seperti mantra dukun modern: `float: left;`, `clear: both;`, `position: absolute;`, dan favoritnya, `display: grid;`.

"Pak Ujang!" serunya, napasnya sedikit memburu. "Saya punya solusi untuk meningkatkan *user experience*... eh, maksud saya, pengalaman menangkap ikan!"

Dia membentangkan kertas itu di atas pasir. "Lihat," katanya menunjuk sebuah diagram kotak-kotak kusut. "Jaring Bapak itu seperti *layout* tabel kuno. Tidak *responsive*! Bagaimana kalau ikannya datang dari berbagai ukuran *viewport*... eh, maksud saya, berbagai ukuran? Kita perlu menerapkan CSS Grid! Bayangkan, setiap kotak jaring ini adalah *grid item*. Kita bisa atur `grid-template-columns` untuk menentukan lebar optimal penangkapan, lalu `gap` untuk jarak antar tali agar ikan kecil bisa lolos tapi yang besar tertangkap!"

Saya menatapnya, lalu menatap jaring saya yang sudah puluhan tahun melayani dengan baik, menangkap ikan mulai dari teri sampai kerapu sebesar anak kambing. "Nak Budi," kata saya pelan, "ini jaring. Dibuat dari benang nilon. Disimpul pakai tangan. Tidak ada kolom, tidak ada *gap*, yang ada hanya lubang."

"Justru itu masalahnya!" Budi berseru, hampir melompat-lompat. "Lubangnya tidak terstruktur! Tidak ada *semantic HTML*! Kita perlu *refactoring*! Kita mulai dengan mendefinisikan *parent container*..." Dia mengambil seutas tali nilon dan mulai mencoba membuat simpul baru yang aneh. "Ini *class* `.ikan-target`," gumamnya. "Kita kasih `border-radius: 50%;` biar lebih aerodinamis..."

Selama seminggu berikutnya, Budi mencoba "mengoptimasi" jaring saya. Dia membongkar simpul-simpul tradisional yang diwariskan turun-temurun, menggantinya dengan apa yang dia sebut "struktur Flexbox" untuk bagian pinggir ("biar *alignment*-nya bagus," katanya) dan "Grid Layout" untuk bagian tengah. Dia bahkan mencoba menambahkan "pseudo-elements" menggunakan potongan-potongan plastik bekas botol air mineral, yang katanya berfungsi sebagai `::before` dan `::after` untuk "menandai" area tangkapan prioritas.

Hasilnya? Bencana total. Jaring pertama yang "dioptimasi" Budi terlihat seperti karya seni instalasi modern yang gagal total. Simpulnya aneh, bentuknya tidak karuan. Saat saya coba tebarkan di laut, jaring itu langsung kusut seperti benang layangan putus dan tidak menangkap apa pun kecuali sehelai daun kering dan tatapan kasihan dari ikan-ikan yang lewat.

"Mungkin *cache*-nya belum ke-*clear*," gumam Budi sambil menggaruk kepalanya yang tidak gatal, menatap jaring kusut itu dengan bingung. "Atau ada konflik *specificity* di *selector*-nya."

Para nelayan lain mulai menjauhinya. Bisik-bisik menyebar bahwa Si Kaus Abu-abu itu mungkin kerasukan jin penunggu karang yang kebetulan pernah bekerja di perusahaan startup teknologi.

## Kepingan Logika yang Hilang dan Ikan Z-Index

Suatu pagi, saat sedang membereskan sisa-sisa "eksperimen" Budi (yang lebih mirip TKP ledakan pabrik benang), saya menemukan sesuatu yang aneh terselip di antara simpul jaring yang paling rumit. Sebuah benda kecil, pipih, berwarna hijau kusam dengan beberapa titik logam berkilauan. Bentuknya tidak seperti apa pun yang pernah saya lihat di laut atau di darat. Saya memasukkannya ke saku, berpikir mungkin itu kancing bajunya yang lepas.

Sore itu, Budi tampak lebih murung dari biasanya. Dia duduk di dermaga, laptopnya tertutup.

"Kenapa, Nak?" tanya saya, sedikit kasihan juga melihatnya.

Dia menghela napas panjang. "Algoritmanya salah, Pak. Atau mungkin... implementasi fisiknya yang tidak memungkinkan. CSS itu kan tentang visualisasi dan struktur data di layar, bukan tentang menahan tekanan air dan kelicinan sisik ikan."

Saya teringat benda kecil di saku saya. Saya mengeluarkannya. "Ini punyamu?"

Mata Budi melebar. Dia merebut benda itu dari tangan saya. "Sensor mikro-resistif! Ini dia! Jatuh rupanya!" Dia menatap benda itu, lalu menatap jaring saya, lalu kembali menatap benda itu. Sebuah pemahaman baru tampak menyinari wajahnya.

"Astaga," bisiknya. "Saya mencoba menerapkan logika *rendering engine* ke dunia fisik pakai benang! Saya lupa... ini bukan *software*, ini... *hardware*? Atau lebih tepatnya... *wetware*?"

Ternyata, Budi bukanlah sekadar programmer web biasa yang stres lalu kabur ke desa. Dia adalah (atau setidaknya, *dulu* adalah) bagian dari tim riset ambisius sebuah perusahaan teknologi kelautan yang mencoba menciptakan "Jaring Ikan Cerdas". Idenya adalah jaring yang dilengkapi sensor-sensor kecil (seperti yang saya temukan) yang bisa mendeteksi ukuran dan jenis ikan yang masuk, lalu secara otomatis menyesuaikan ukuran lubang jaring (menggunakan aktuator mikro, bukan simpul manual!) untuk menangkap target spesifik dan melepaskan yang lain. Logika penyortiran visual dan penyesuaian struktur jaring itu, ironisnya, memang terinspirasi dari cara kerja CSS Grid dan Flexbox dalam mengatur elemen di halaman web.

"Saya terlalu fokus pada *syntax* CSS-nya," kata Budi, menepuk dahinya. "Sampai lupa kalau `div` tidak bisa basah dan `class` tidak bisa berenang."

Namun, sebelum dia berkemas untuk kembali ke peradaban dan prototipe digitalnya, dia melakukan satu eksperimen terakhir. Dia mengambil sepotong kecil jaring, dan dengan hati-hati mengatur beberapa lapis benang secara vertikal, menggunakan simpul yang berbeda.

"Ini," katanya, "prinsip `z-index`. Lapisan ini di atas, lapisan itu di bawah. Mungkin... mungkin bisa menjebak ikan pipih yang suka berenang dekat permukaan tapi membiarkan ikan bulat di bawahnya lewat."

Kami mencobanya di pinggir pantai. Dan anehnya, itu berhasil. Seekor ikan sebelah kecil terperangkap di lapisan atas, sementara beberapa ikan kembung kecil lolos di bawahnya. Itu bukan revolusi, tapi itu... sesuatu.

Budi pergi keesokan harinya, meninggalkan Kampung Ujung Karang kembali pada ketenangannya, meskipun sedikit kurang tenang dari sebelumnya. Saya kembali menggunakan jaring lama saya, dengan simpul-simpul warisan leluhur. Tapi kadang-kadang, saat sedang memperbaikinya di bawah terik matahari, saya mendapati diri saya bergumam pelan, "Hmm... mungkin bagian sini butuh sedikit `margin-bottom`." Laut sepertinya tidak peduli.

---
**Illustration:** "A confused-looking traditional fisherman with a weathered face, scratching his head as he looks at his fishing net which is being 'coded' by an eccentric young man in a grey t-shirt using laptop-like hand gestures and pointing at specific knots, trying to explain CSS concepts like 'grid-template-columns' and 'padding' applied to the net structure. The background is a simple, rustic fishing village pier. The overall style should be absurdist and humorous, in the vein of Douglas Adams' book covers."