# Kode Keramik Kacau Balau

## Tentang Perlunya Kamar Mandi yang Tidak Membangkang

Budi Santoso menatap ubin kamar mandinya dengan tatapan yang biasanya disediakan orang untuk formulir pajak atau kerabat jauh yang datang tanpa diundang. Ubin itu, berwarna krem pucat yang dulunya mungkin dianggap *chic* di era ketika musik disko masih dianggap sebagai puncak peradaban, kini retak di beberapa tempat, bernoda misterius di sudut lain, dan secara umum memancarkan aura keputusasaan yang suram. Salah satu ubin dekat pancuran bahkan tampak sedikit terangkat, seolah sedang mempertimbangkan untuk kabur dari kesengsaraan eksistensialnya.

"Ini tidak bisa dibiarkan," gumam Budi pada dirinya sendiri, atau mungkin pada ubin yang memberontak itu. "Aku butuh perubahan. Sesuatu yang modern. Sesuatu yang... tidak membuatku merasa seperti tinggal di museum kegagalan desain interior."

Pencariannya akan solusi membawanya ke sebuah iklan daring yang berkilauan dengan janji-janji futuristik: "Rekso Renovasi Revolusioner - Mengintegrasikan Ruang Hidup Anda dengan Paradigma Desain Termutakhir!" Ada gambar hologram kamar mandi yang tampak seperti diambil dari film fiksi ilmiah anggaran rendah. Terdengar cukup mencurigakan, yang menurut pengalaman Budi, seringkali berarti harganya terjangkau atau benar-benar revolusioner. Ia memutuskan untuk menelepon.

Pria di ujung telepon, yang memperkenalkan diri sebagai Pak Rekso, berbicara dengan antusiasme seorang penemu yang baru saja berhasil menyeduh kopi menggunakan reaktor fusi dingin. "Ah, Pak Budi! Jadi Anda ingin melakukan *refactoring* pada *environment* kamar mandi Anda? Tentu saja! Kami spesialis dalam implementasi *user interface* spasial yang *responsive* dan *intuitive*!"

Budi hanya mengerti sekitar tiga kata dari kalimat itu. "Maksud saya... ganti ubin?"

"Tepat! *Render* ulang elemen *floor*-nya! Kami menggunakan teknologi *proprietary* kami, ubin keramik *smart-linked* yang dapat di-*-style* menggunakan *Cascading Style Sheets*! Bayangkan, Pak, *layout* lantai yang dinamis!"

"CSS?" Budi mengerutkan kening. Bukankah itu sesuatu yang dilakukan keponakannya yang berkacamata tebal di depan komputer sepanjang hari? "Maksud Anda... seperti di internet?"

"Persis! Tapi untuk lantai Anda! Setiap ubin adalah sebuah *element*, Pak. Anda bisa atur *padding*, *margin*, *background-color*, bahkan *animations*! Mau lantai Anda berkedip saat ada notifikasi email? Bisa! Mau motif bunga berganti jadi motif geometris setiap hari Selasa? Tinggal tulis *rule*-nya!" Pak Rekso terdengar begitu yakin, begitu berapi-api, sehingga Budi, yang otaknya sudah sedikit lelah karena memikirkan ubin krem yang menyedihkan itu, hanya bisa bergumam, "Baiklah... coba saja."

## Debugging Lantai Secara Literal

Proses renovasi adalah sebuah tontonan tersendiri. Para pekerja Pak Rekso, yang bergerak dengan efisiensi mekanis yang agak meresahkan, memasang ubin-ubin baru yang tampak normal, meskipun sedikit lebih mengkilap dari biasanya. Pak Rekso sendiri mengawasi sambil memegang tablet, sesekali mengetik perintah dengan kecepatan jari yang mengkhawatirkan.

"Oke, kita *deploy initial state*!" serunya. Ubin-ubin itu sekejap berubah warna menjadi biru laut yang menenangkan. "Lihat? *Default stylesheet* berhasil di-*apply*!"

Budi terkesan, meskipun sedikit bingung. Beberapa hari pertama berjalan lancar. Ia bahkan mulai bermain-main dengan aplikasi tablet yang diberikan Pak Rekso, mengubah warna lantai dari biru ke hijau hutan, lalu ke merah menyala saat ia sedang merasa berani. Ia mencoba menambahkan `border-radius: 10px;` pada ubin di sekitar bak mandi, yang secara ajaib membuat sudut-sudutnya sedikit membulat. Aneh, tapi keren.

Masalah dimulai pada hari Kamis. Saat Budi sedang menyikat gigi, ubin tepat di bawah kakinya tiba-tiba menjadi transparan. Bukan pecah, bukan hilang, tapi benar-benar tembus pandang, memperlihatkan pipa-pipa dan debu di bawahnya. Ia hampir saja terkilir karena kaget. Di aplikasi tablet, ia menemukan sebuah *rule* aneh yang tidak pernah ia tulis: `tile#area-sikat-gigi { opacity: 0; visibility: hidden; }`.

"Pak Rekso!" Budi menelepon dengan panik. "Lantai saya menghilang!"

"Ah, mungkin ada *conflict* CSS, Pak," jawab Pak Rekso dengan tenang. "Coba tambahkan `!important` pada *rule visibility* Anda."

Budi mencoba, dan ubin itu kembali normal. Tapi ini hanyalah awal dari kekacauan. Keesokan harinya, ubin di area pancuran memutuskan untuk menampilkan warna pelangi yang berkedip cepat (`animation: disco-fever 0.2s infinite;`), sementara ubin di dekat toilet tiba-tiba menjorok keluar beberapa sentimeter (`transform: translateX(5cm);`), membuat pintu kamar mandi tidak bisa ditutup.

Puncaknya adalah ketika seluruh lantai mulai beriak seperti air saat Budi menyalakan keran wastafel. Aplikasi tabletnya kini penuh dengan *error messages* dan *warnings* tentang "unexpected cascade behavior" dan "deprecated structural integrity properties".

## Misteri Warisan Kode Kuno (dan Sedikit Berkarat)

Pak Rekso datang dengan membawa peralatan yang tampak seperti kombinasi antara alat tukang ledeng dan perangkat keras jaringan komputer. Ia merangkak di lantai, menempelkan sensor-sensor aneh pada ubin, sambil bergumam tentang "*DOM inspection*" dan "*debugging physical layer*".

"Aha!" serunya setelah hampir satu jam, bangkit dengan wajah penuh debu dan kemenangan. "Saya menemukannya! Ini bukan *bug* di *stylesheet* kita, Pak Budi. Ini... ini *legacy interference*!"

Budi menatapnya kosong. "Maksudnya?"

"Rumah Anda," jelas Pak Rekso dengan nada dramatis, "dibangun di atas sisa-sisa laboratorium Dr. Ardianto Wibisono dari tahun 70-an! Seorang ilmuwan eksentrik yang mencoba menciptakan 'Materi Cerdas Universal' yang bisa diprogram!"

"Jadi... ubin saya ini teknologi tahun 70-an?"

"Bukan, bukan ubinnya! Ubinnya keramik biasa, kualitas standar SNI," kata Pak Rekso, sedikit merusak efek dramatisnya. "Tapi sistem kontrol asli Dr. Wibisono masih aktif di bawah tanah! Entah bagaimana, saat Anda memasang Wi-Fi baru, sistem kuno itu terhubung dan mulai salah menginterpretasikan *semua* lalu lintas data internet yang lewat—termasuk kode CSS dari situs web acak yang Anda kunjungi—sebagai perintah untuk memanipulasi medan energi frekuensi rendah di sekitarnya! Dan kebetulan," ia menambahkan sambil menunjuk ubin, "komposisi mineral dalam glasir ubin ini sangat rentan terhadap frekuensi tersebut! Saya tidak menciptakan teknologi ini, saya hanya tanpa sengaja menemukannya!"

Budi terdiam. Jadi, setiap kali ia membuka situs berita atau media sosial, CSS halaman itu secara tidak sengaja ikut mengatur ulang lantai kamar mandinya? Itu menjelaskan mengapa lantainya tiba-tiba mencoba menampilkan iklan pop-up kemarin sore.

"Jadi, bagaimana solusinya?" tanya Budi, berharap jawabannya tidak melibatkan pembongkaran rumah atau ritual pengusiran hantu ilmuwan gila.

"Sederhana!" kata Pak Rekso riang. "Kita tidak bisa mematikan sistem Dr. Wibisono tanpa risiko struktural. Jadi, kita perlu membuat *Faraday cage* di sekitar kamar mandi Anda untuk memblokir sinyal data eksternal yang tidak diinginkan!"

## Solusi Berkilauan (Secara Harfiah)

Dan itulah mengapa Budi Santoso kini memiliki kamar mandi yang seluruhnya dilapisi aluminium foil. Dari lantai, dinding, hingga langit-langit, semuanya berkilauan seperti bagian dalam bungkus cokelat raksasa. Memang berhasil. Ubinnya kini tetap berwarna biru laut yang tenang, tidak ada lagi transparansi mendadak atau pergeseran posisi yang membahayakan. Tapi setiap kali masuk, Budi merasa seperti sedang bersiap untuk dipanggang dalam oven.

Pak Rekso, tentu saja, menganggap ini sukses besar. "Studi kasus brilian dalam Isolasi Lingkungan Runtime Fisik!" katanya, sambil mengambil foto untuk portofolionya. "Kami akan menawarkannya sebagai paket 'Renovasi Aman Sinyal'!"

Budi hanya bisa menghela napas, meraih sikat giginya, dan mencoba untuk tidak memikirkan betapa anehnya hidup ini, terutama ketika melibatkan CSS, ubin lantai, dan ilmuwan gila yang sudah lama tiada. Setidaknya, kamar mandinya kini stabil. Meskipun sedikit... berkilau.

---
**Illustration:** "A middle-aged man in pajamas standing bewildered inside a bathroom completely covered floor-to-ceiling in shiny aluminum foil. The floor tiles underneath are visible in a small patch, looking ordinary blue. Next to him, a contractor in a slightly-too-shiny suit beams proudly while holding a tablet displaying complex code snippets. The overall mood is hilariously absurd and slightly claustrophobic."