# Tata Letak Desa yang Tak Terduga Itu

Arsip Kelurahan Kertas Kusut menyimpan lebih dari sekadar catatan kelahiran dan kematian; ia menyimpan obsesi unik Pak Bronto pada kliping koran dan keyakinan anehnya bahwa tata letak dunia bisa diatur ulang menggunakan prinsip-prinsip misterius yang ia sebut "CSS Kehidupan". Ketika seorang mahasiswi magang bernama Mbak Tita, yang baru belajar dasar-dasar HTML, mencoba menerapkan pengetahuannya secara harfiah pada koleksi kliping Pak Bronto, kekacauan yang terstruktur namun membingungkan pun terjadi, mengubah desa kecil itu menjadi kanvas eksperimen desain yang paling absurd.

## Kekacauan Posisi Absolut di Pagi Hari

Mbak Tita berkeringat dingin, padahal pendingin ruangan di kantor arsip Kelurahan Kertas Kusut menderu seperti traktor tua yang masuk angin. Di hadapannya terbentang papan gabus raksasa, nyaris selebar dinding, yang dipenuhi kliping koran lusuh. Jarinya gemetar saat mencoba menancapkan paku payung terakhir yang mengikat seutas benang wol merah terang di sekitar kliping berita berjudul "Anggrek Bulan Kebanggaan Pak Lurah Menangkan Lomba Tingkat Kecamatan". Benang itu membentuk persegi panjang tak sempurna, dan di salah satu sudutnya, Tita baru saja menuliskan kode kecil dengan spidol permanen: `position: absolute; top: 50px; left: 100px;`.

"Sedikit lagi... sedikit lagi..." gumamnya, lebih mirip doa daripada pernyataan teknis.

Di ruangan sebelah, Kepala Kelurahan Gondo sedang menikmati teh paginya sambil mengagumi anggrek bulan kesayangannya yang baru menang lomba. Tiba-tiba, tanpa angin tanpa sebab, pot anggrek itu melayang dari meja. Tidak jatuh, melainkan melayang-layang tak menentu sekitar setengah meter di atas permukaan meja mahoni berukirnya, bergerak sedikit ke kiri, sedikit ke atas, seolah sedang mencari posisi idealnya dalam sebuah *layout* tak kasat mata.

"Astaga naga!" Pak Gondo tersedak tehnya. "Subekti! Kamu pakai ilmu hitam lagi untuk menyirami tanamanku?!" teriaknya pada staf kebersihan yang kebetulan lewat di koridor, yang hanya bisa melongo melihat pot anggrek berdansa di udara.

Kembali ke ruang arsip, Pak Bronto, sang maestro kliping, mengamati ulah Mbak Tita dengan tatapan campuran antara bangga dan waspada. Pak Bronto, seorang pensiunan arsiparis dengan kacamata setebal dasar botol kecap, adalah penggagas teori aneh ini. Baginya, setiap berita di koran, sekecil apa pun ("Ayam Tetangga Tersesat di Atas Pohon Jambu", "Warga Temukan Sandal Jepit Sebelah Kanan yang Identik Dua Kali"), adalah elemen `<div>` dalam struktur HTML raksasa yang merupakan realitas itu sendiri. Dan CSS? Oh, CSS adalah hukum alam tersembunyi yang mengatur *styling* dan *layout* dari elemen-elemen tersebut.

"Bagus, Tita," kata Pak Bronto, suaranya serak karena terlalu banyak menghirup debu kertas tua. "Properti `position: absolute` memang agak *tricky*. Ia mengeluarkan elemen dari alur dokumen normal. Lihat? Anggrek Pak Lurah sekarang punya konteks penumpukannya sendiri, relatif terhadap... yah, terhadap papan gabus ini, kurasa."

Mbak Tita menelan ludah. "Tapi, Pak... ini beneran? Maksud saya, anggreknya terbang?"

"Tentu saja beneran!" sahut Pak Bronto antusias. "Ini bukti bahwa teoriku benar! Sekarang, coba kita tambahkan `z-index: 999;` pada kliping rapat desa minggu lalu. Aku penasaran apakah Pak Lurah tiba-tiba akan merasa lebih penting dari biasanya."

## Sejarah Singkat CSS Kehidupan dan Gunting Keramat

Obsesi Pak Bronto tidak muncul begitu saja. Bertahun-tahun bekerja di arsip kelurahan, mengurus tumpukan kertas yang tampaknya tak berarti, membuatnya merenungkan keteraturan di balik kekacauan informasi. Ia mulai memperhatikan pola-pola aneh. Misalnya, setiap kali ada berita tentang perbaikan jalan di koran lokal, keesokan harinya jalan di depan rumahnya pasti berlubang. Jika ada berita tentang diskon besar-besaran di toko kelontong Mak Erot, tiba-tiba saja ia merasa sangat ingin membeli biskuit kaleng.

Pencerahan datang saat ia tak sengaja menumpahkan kopi ke setumpuk kliping. Noda kopi itu membentuk pola yang anehnya mirip dengan kode CSS yang pernah ia lihat sekilas di majalah komputer bekas milik keponakannya. `{ margin: 10px; padding: 5px; border: 1px dashed #C0FFEE; }`. Tentu saja, Pak Bronto tidak tahu apa arti kode itu sebenarnya, tapi imajinasinya langsung bekerja. `Margin`? Jarak antar kejadian? `Padding`? Ruang internal dalam sebuah peristiwa? `Border`? Batasan realitas itu sendiri?

Sejak saat itu, ia mulai mengumpulkan kliping dengan semangat baru. Bukan lagi sembarang kliping, tapi kliping yang ia anggap sebagai "elemen struktural" penting. Ia bahkan memiliki gunting khusus, yang menurut legenda urban kelurahan, pernah diberkati oleh seorang dukun spesialis kerajinan kertas agar potongannya selalu presisi dan "sesuai spesifikasi W3C" (entah apa maksudnya).

Kedatangan Mbak Tita, mahasiswi ilmu komputer yang tersesat di program magang kelurahan karena kesalahan administratif minor (melibatkan formulir yang salah difotokopi dan cap stempel yang terbalik), adalah berkah bagi Pak Bronto. Tita, meskipun bingung setengah mati dengan teori Pak Bronto, memiliki pengetahuan dasar HTML dan CSS yang sesungguhnya. Bagi Pak Bronto, Tita adalah *front-end developer* bagi *framework* realitasnya.

"Jadi, Pak," Tita pernah bertanya di awal masa magangnya, sambil memegang kliping berjudul "Lomba Makan Kerupuk 17 Agustus Diwarnai Insiden Kecil", "Kalau saya tambahkan `font-weight: bold;` di nama pemenangnya, apa yang terjadi?"

Pak Bronto mengelus janggutnya. "Secara teori, Tita, suara pemenang itu akan terdengar lebih tegas dan berat selama beberapa saat. Atau mungkin ia tiba-tiba merasa lebih percaya diri. CSS Kehidupan itu penuh nuansa."

Mereka mencobanya. Tita dengan hati-hati menulis `{ font-weight: bold; }` di bawah nama "Sugeng Waluyo" pada kliping itu. Keesokan harinya, tersiar kabar bahwa Sugeng Waluyo, yang biasanya pemalu, tiba-tiba memberikan pidato berapi-api di pertemuan RT tentang pentingnya menjaga kebersihan selokan, membuat semua orang terheran-heran. Eksperimen pertama mereka sukses secara absurd.

## Eskalasi Eksperimen: Dari Border Hijau hingga Motor Gaib

Keberhasilan awal memacu semangat Pak Bronto dan Mbak Tita. Mereka mulai mencoba properti CSS yang lebih kompleks pada papan gabus raksasa yang kini mereka sebut "Viewport Realitas Kelurahan Kertas Kusut".

"Bagaimana kalau kita coba `border: 5px solid green;` pada kliping tentang taman kelurahan?" usul Tita, sambil membuka contekan properti CSS di ponselnya.

Pak Bronto mengangguk setuju. "Ide bagus! Mungkin akan memperjelas batas-batas taman itu secara fisik."

Tita dengan cekatan menggambar garis hijau tebal di sekeliling kliping berita "Taman Kelurahan Butuh Peremajaan". Keesokan paginya, warga Kertas Kusut gempar. Semalam, pagar-pagar hijau setinggi pinggang orang dewasa, terbuat dari bahan aneh seperti plastik keras tapi berbau daun pandan, muncul begitu saja mengelilingi taman kelurahan. Tidak ada yang tahu siapa yang memasangnya atau dari mana asalnya. Pak Lurah Gondo sempat curiga ini ulah dinas pertamanan dari kabupaten tetangga yang iri dengan koleksi aglaonemanya, tapi tidak ada bukti.

Eksperimen berlanjut. Mereka mencoba `color: #FF0000;` pada kliping tentang lampu jalan yang mati. Hasilnya? Lampu jalan itu memang menyala kembali, tapi cahayanya berwarna merah menyala seperti lampu diskotek murahan, membuat suasana malam di sudut jalan itu jadi agak menyeramkan sekaligus meriah.

"Ini luar biasa!" seru Pak Bronto. "Kita bisa mendesain ulang seluruh kelurahan! Bayangkan, Tita, efisiensi yang bisa kita capai! Tidak ada lagi tata ruang yang semrawut!"

Namun, tidak semua eksperimen berjalan mulus. Suatu ketika, mereka mencoba menerapkan `display: none;` pada kliping tentang knalpot motor Pak Bejo yang suaranya memekakkan telinga.

"Secara teori," jelas Tita, "ini akan menyembunyikan elemen tersebut dari *layout*."

Mereka menempelkan secarik kertas bertuliskan `{ display: none; }` di atas kliping itu. Hasilnya mengejutkan. Keesokan harinya, motor Pak Bejo memang tidak terlihat. Sama sekali. Namun, suaranya yang bising masih terdengar jelas, melaju hilir mudik di jalanan desa, membuat warga merinding karena "motor hantu" yang tak kasat mata. Pak Bejo sendiri kebingungan setengah mati, karena ia bisa merasakan motornya, bisa mengendarainya, tapi tidak bisa melihatnya. Butuh waktu tiga hari dan ritual "mengembalikan elemen ke alur dokumen" (yang pada dasarnya hanya melepas kertas `{ display: none; }` dari kliping) untuk membuat motor Pak Bejo terlihat kembali.

Di tengah semua kegilaan itu, ada satu kliping yang selalu menarik perhatian Pak Bronto, meski tampak tidak signifikan. Judulnya: "Merpati Aneh Berwarna Ungu Terlihat di Atap Balai Desa". Kliping itu kecil, terselip di sudut papan *viewport*, tanpa *styling* CSS apa pun. Pak Bronto merasa kliping itu "penting secara semantik", meski ia tak tahu mengapa. Ada juga stapler di meja arsip, model lama yang besar dan berat, yang terkenal sering macet dan kadang menjepret dengan kekuatan tak terduga atau ke arah yang salah. Mbak Tita selalu menghindarinya, tapi Pak Bronto bersikeras bahwa stapler itu memiliki "karakter".

## Refactoring Massal dan Malfungsi Stapler Antik

Hari itu tiba. Pak Bronto merasa koleksi klipingnya sudah cukup representatif untuk melakukan "refactoring" besar-besaran terhadap tata letak Kelurahan Kertas Kusut. Ia telah menghabiskan seminggu penuh merencanakan *grid layout* yang menurutnya akan mengoptimalkan aliran energi positif (dan lalu lintas di jam sibuk) desa.

"Siap, Tita?" tanya Pak Bronto, memegang spidol besar seperti seorang konduktor orkestra siap memulai simfoni. "Kita akan terapkan `display: grid;` pada *container* utama, yaitu keseluruhan papan *viewport* ini. Lalu kita atur `grid-template-columns` dan `grid-template-rows` untuk menata ulang posisi pasar, kantor kelurahan, bahkan rumah-rumah warga!"

Mbak Tita tampak ragu. "Pak, ini... ini skala besar. Bagaimana kalau ada *bug*?"

"Tidak ada *bug* dalam CSS Kehidupan, Tita," jawab Pak Bronto dengan keyakinan teguh. "Hanya ada interpretasi yang belum sempurna. Sekarang, berikan aku kliping merpati ungu itu. Aku merasa elemen ini harus menjadi *grid item* yang krusial, mungkin sebagai *sentinel value* atau... atau semacamnya."

Tita menyerahkan kliping kecil itu. Pak Bronto hendak menempelkannya di posisi strategis dalam *grid* yang sudah ia rancang dengan benang warna-warni di papan *viewport*. Namun, lemnya habis.

"Ah, sial," gerutu Pak Bronto. "Pakai stapler saja, Tita. Yang antik itu."

Mbak Tita bergidik. "Tapi, Pak, stapler itu..."

"Sudah, cepat! Momennya tepat!" desak Pak Bronto.

Dengan enggan, Tita mengambil stapler tua yang berat itu. Ia mengarahkannya ke kliping merpati ungu yang sudah diletakkan Pak Bronto di papan. Ia menekan tuasnya.

*KLANG!*

Stapler itu macet sesaat, lalu menjepret dengan kekuatan dahsyat. Bukan hanya satu staples, tapi rentetan staples keluar tak beraturan, menancap tidak hanya pada kliping merpati ungu, tapi juga menyambar beberapa benang *grid* dan kliping lain di sekitarnya. Lebih parah lagi, ujung salah satu staples itu secara tak sengaja menggoreskan pola aneh di atas kliping merpati ungu, pola yang samar-samar mirip kode CSS yang tak pernah mereka gunakan:

`transform: rotate(180deg) scale(0.5); animation: spin 5s infinite linear;`

Hening sesaat. Pak Bronto dan Mbak Tita saling pandang.

"Sepertinya... tidak terjadi apa-apa," kata Tita lega.

Baru saja ia selesai bicara, papan *viewport* raksasa itu mulai bergetar hebat. Kliping-kliping di atasnya tampak berputar dan menyusut. Dan di luar jendela, kekacauan dimulai.

## Dunia Terbalik, Anggrek Berputar, dan Solusi Tak Terduga

Kelurahan Kertas Kusut tiba-tiba menjadi taman bermain surealis. Rumah Pak Lurah Gondo berputar 180 derajat, pondasinya tetap di tempat, tapi bangunannya kini menghadap ke belakang. Ukurannya pun tampak menyusut menjadi separuhnya. Di dalam, Pak Lurah Gondo yang panik mendapati dirinya tergantung terbalik dari langit-langit (yang kini menjadi lantai), sementara anggrek bulan kesayangannya yang tadi sudah kembali ke potnya, kini ikut berputar-putar pelan di udara dengan ukuran mini, seperti hiasan gantung disko yang tragis.

Pasar desa menjadi labirin yang membingungkan. Lapak-lapak pedagang tampak berputar acak setiap lima detik, beberapa menyusut, beberapa miring. Orang-orang berjalan maju, tapi sesekali secara tak sadar melangkah mundur beberapa langkah sebelum melanjutkan maju, seolah terjebak dalam *loop* animasi yang rusak. Ayam-ayam berlarian panik, kadang menyusut jadi seukuran anak ayam, lalu kembali normal. Merpati berwarna ungu yang aneh terlihat terbang mundur di atas kekacauan itu, tampak sama bingungnya dengan yang lain.

"Pak Bronto! Ini gara-gara stapler itu!" jerit Tita di tengah ruang arsip yang kini lantainya terasa sedikit miring. "Kode `transform` dan `animation` itu! Kita tidak sengaja menerapkannya ke elemen kunci!"

Pak Bronto, bukannya panik, malah tampak terpesona. "Luar biasa... `transform` mempengaruhi orientasi dan skala, `animation` memberikan pergerakan berulang... Ini... ini melampaui ekspektasiku! Tentu, ada sedikit efek samping yang tidak diinginkan, tapi potensinya!"

"Potensinya?!" pekik Tita. "Pak Lurah bisa jatuh dari langit-langit rumahnya yang terbalik! Kita harus memperbaikinya!"

Di tengah kepanikan, mata Tita tertuju pada spidol permanen besar yang tergeletak di lantai. Sebuah ide gila, lebih gila dari semua kegilaan yang sudah terjadi, melintas di benaknya. Ini bukan CSS murni, tapi mungkin ini satu-satunya cara. Menggunakan *selector* universal dan deklarasi `!important` untuk menimpa semua *style* yang kacau.

"Pak Bronto, minggir!" seru Tita. Ia meraih spidol itu dan, dengan gerakan cepat sebelum keraguan sempat muncul, menuliskan kode besar-besar langsung di tengah-tengah papan *viewport* raksasa, menimpa benang, kliping, dan goresan kode stapler yang aneh itu:

`<style> * { transform: none !important; animation: none !important; } </style>`

Untuk sesaat, tidak ada yang terjadi. Getaran berhenti. Lalu, dengan suara *WHOOSH* kolektif yang aneh, segala sesuatu di Kelurahan Kertas Kusut mulai kembali ke posisi semula. Rumah Pak Lurah berputar balik, kembali ke ukuran normalnya (meskipun cat dindingnya jadi agak belang). Pasar kembali statis, walau beberapa lapak tertukar tempat. Orang-orang berhenti berjalan mundur.

Pak Lurah Gondo mendarat dengan keras (tapi selamat) di lantai ruang tamunya yang kini kembali normal. Anggreknya berhenti berputar, meski beberapa kelopaknya kini sedikit penyok.

## Konsekuensi Kliping dan Rencana Masa Depan Origami

Keesokan harinya, suasana di Kelurahan Kertas Kusut berangsur normal, meskipun ada beberapa keanehan yang menetap. Rumah Pak Lurah kini memiliki pintu belakang di tempat pintu depan seharusnya berada. Beberapa warga melaporkan bahwa kadang-kadang objek di rumah mereka masih menyusut sepersekian detik sebelum kembali normal. Dan merpati ungu aneh itu? Sejak insiden itu, ia terlihat secara permanen terbang mundur, menjadi maskot tidak resmi kelurahan yang baru.

Pak Lurah Gondo, setelah pulih dari syok (dan memastikan anggreknya baik-baik saja), menyerbu ruang arsip. Ia tidak mengerti apa yang terjadi, tapi intuisinya menyalahkan kombinasi antara kliping koran, benang warna-warni, dan stapler tua.

"Bronto! Tita!" bentaknya, sambil menunjuk stapler antik yang tergeletak diam. "Benda ini," ia mengambil stapler itu dengan hati-hati seolah memegang granat aktif, "Saya sita! Dan metode 'CSS' kalian itu, saya nyatakan sebagai teknik perkebunan subversif dan dilarang penggunaannya di dekat koleksi tanaman saya!"

Pak Bronto, alih-alih takut, malah tersenyum puas. "Eksperimen ini adalah sebuah kesuksesan yang terkualifikasi, Pak Lurah. Kita hanya perlu menyempurnakan *selector* dan menghindari properti `transform` yang terlalu agresif."

Mbak Tita hanya bisa menghela napas panjang. Masa magangnya hampir berakhir, dan ia tidak yakin apakah harus mencantumkan "Mengatur Ulang Realitas Desa Menggunakan CSS Literal" di CV-nya.

Setelah Pak Lurah pergi (membawa serta stapler terkutuk itu), Pak Bronto menoleh ke Tita dengan mata berbinar. "Aku sudah memikirkan langkah selanjutnya, Tita. CSS memang kuat untuk *layout* dan *styling*, tapi untuk interaksi dinamis... kita butuh sesuatu yang lebih. Aku sedang mempelajari konsep 'JavaScript'... mungkin bisa kita representasikan dengan seni melipat kertas... origami?"

Tita memijat pelipisnya. Sepertinya petualangan absurdnya di Kelurahan Kertas Kusut belum akan berakhir. Setidaknya, kali ini mungkin hanya melibatkan kertas, bukan rumah yang berputar. Mungkin.

---
**Illustration:** "An old, cluttered Indonesian village archive room. In the center, a giant corkboard covered in overlapping newspaper clippings, tangled colorful yarn representing CSS grid lines, and thumbtacks. A young woman (Mbak Tita) frantically writes `<style> * { transform: none !important; } </style>` with a huge permanent marker directly onto the chaotic collage. An elderly man with thick glasses (Pak Bronto) watches with fascinated approval. Outside the window, houses are visible tilted at weird angles and slightly shrunk, and a single purple pigeon is flying backward."