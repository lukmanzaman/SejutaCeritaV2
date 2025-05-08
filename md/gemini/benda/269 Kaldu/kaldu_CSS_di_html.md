# Kode Rasa Semesta Maya

## Prolog Sebuah Kesalahan Sintaksis dan Semangkuk Soto

Budi Santoso adalah pria yang hidupnya diatur oleh titik koma dan kurung kurawal. Sebagai seorang pengembang web lepas yang bekerja dari kamar kos sempitnya di bilangan Jakarta yang lebih terkenal karena genangan airnya daripada koneksi internetnya, hari-harinya dihabiskan untuk menatap layar, memerangi bug yang muncul seperti jamur di musim hujan, dan sesekali merindukan masa ketika "cascading" hanya berarti air terjun kecil yang menenangkan, bukan sumber frustrasi utama dalam hidupnya.

Pagi itu, Budi sedang berhadapan dengan musuh bebuyutan: layout website klien yang menolak untuk patuh. Div melayang ke tempat yang seharusnya tidak ada div, tombol menghilang seperti ditelan bumi digital, dan skema warna tampak seperti hasil pertengkaran sengit antara pelangi dan seekor gurita mabuk. Kliennya, sebuah perusahaan yang menjual pupuk organik dengan slogan ambisius "Menumbuhkan Masa Depan, Satu Cacing Sekaligus," menginginkan tampilan yang "segar namun korporat, inovatif tapi familiar." Budi menerjemahkannya sebagai "tolong buat ini tidak terlihat seperti dibuat oleh keponakan saya yang berumur 12 tahun."

Dalam keputusasaan—dan melawan praktik terbaik yang diajarkan di setiap kursus pemrograman—Budi mulai menggunakan senjata terlarang: CSS *inline*. Ya, menjejalkan kode gaya langsung ke dalam tag HTML. Itu kotor, tidak efisien, dan membuat kode terlihat seperti spageti yang dimasak terlalu lama, tapi Budi butuh hasil cepat.

```html
<div style="position: absolute; top: 15px; left: -30px; background-color: #F0E68C; border: 1px dashed red !important; z-index: 9999;">
```

Dia mengetik dengan panik, menambahkan `!important` di sana-sini seperti garam pada masakan yang hambar, berharap salah satunya akan secara ajaib memperbaiki kekacauan itu. Di luar kamarnya, aroma kaldu ayam yang kaya mulai merayap masuk dari dapur Ibu Siti, pemilik kosnya. Ibu Siti terkenal seantero gang karena Soto Ayam Lamongan-nya yang legendaris, sebuah mahakarya kuliner yang kabarnya bisa menyembuhkan masuk angin, patah hati, dan bahkan sinyal Wi-Fi yang lemah (klaim terakhir belum terbukti secara ilmiah, tapi banyak penghuni kos yang bersumpah).

Tepat ketika Budi menekan `Ctrl+S` untuk menyimpan perubahan terakhirnya pada file `index.html` yang malang itu, sebuah seruan terdengar dari dapur.

"Astaga! Jahe dari mana ini?!"

Itu suara Ibu Siti, terdengar bingung. Budi, terlalu fokus pada div-nya yang masih membangkang, mengabaikannya. Mungkin Ibu Siti salah memasukkan bumbu. Hal seperti itu bisa terjadi pada siapa saja, bahkan pada maestro soto sekalipun.

## Insiden Kaldu Khaki dan Konsomme Kubisme

Beberapa hari kemudian, pola aneh mulai terbentuk. Setiap kali Budi bekerja lembur, berjibaku dengan CSS inline untuk klien yang berbeda (kali ini sebuah startup yang mencoba menjual "Air Mineral Artisan Rasa Kenangan Masa Kecil"), Ibu Siti akan mengomentari rasa aneh pada kaldunya. Suatu malam, kaldunya dilaporkan terasa "agak seperti debu kapur tulis," bertepatan dengan Budi yang sedang mati-matian mengatur `padding` dan `margin` menggunakan nilai desimal yang ganjil. Malam berikutnya, ketika Budi mencoba properti `filter: sepia(100%);` pada sebuah gambar, Ibu Siti bersumpah kaldunya memiliki "aftertaste foto lama."

Budi mulai curiga. Sebagai seorang yang logis (setidaknya dalam hal kode), dia menolak gagasan bahwa pekerjaannya bisa mempengaruhi sup di sebelah. Itu tidak masuk akal. Tidak ada API (Application Programming Interface) antara HTML dan kaldu ayam. Setidaknya, belum ada yang mendokumentasikannya di Stack Overflow.

Namun, kebetulan itu terlalu aneh untuk diabaikan. Dia memutuskan untuk melakukan eksperimen terkontrol. Menunggu sampai Ibu Siti mulai merebus tulang ayam untuk soto esok hari, Budi membuka editor teksnya dan mengetik baris kode paling ofensif yang bisa dia pikirkan, langsung di dalam tag `<body>`:

```html
<body style="background-image: url('tile_pattern.gif'); color: lime; font-family: 'Comic Sans MS', cursive, sans-serif;">
```

Dia menahan napas, menekan simpan, lalu bergegas ke dapur dengan alasan pura-pura mencari kecap.

"Bu, sotonya udah wangi aja," sapanya basa-basi.

Ibu Siti mengaduk panci besar dengan sendok kayu, dahinya berkerut. "Iya, Bud. Tapi aneh, kok kaldu ini jadi... kotak-kotak rasanya?"

"Kotak-kotak?" ulang Budi, jantungnya berdebar.

"Iya, kayak... kayak makan kuah tapi bentuknya kayak ubin kamar mandi. Terus ada sedikit rasa... ceria yang menyebalkan gitu." Ibu Siti mencicipi lagi. "Ah, sudahlah, mungkin perasaan Ibu saja."

Budi mundur perlahan ke kamarnya, pikirannya berpacu. `tile_pattern.gif`. `lime`. `Comic Sans MS`. Entah bagaimana, properti CSS yang dia tulis—langsung di HTML—memanifestasikan dirinya dalam sup Ibu Siti. Ini bukan sekadar mempengaruhi rasa; ini mengubah *persepsi* rasa, bahkan mungkin struktur molekulernya, menjadi sesuatu yang abstrak dan menggelikan. Semesta, tampaknya, memiliki bug rendering yang sangat spesifik terkait kaldu dan CSS inline.

Di seberang jalan, Chef Antoine Dubois, seorang pria Prancis dengan kumis melintang yang lebih mirip sikat botol dan aksen yang terdengar mencurigakan seperti orang Sunda yang terlalu lama menonton film Prancis, baru saja membuka bistro mewahnya, "Le Zeste Absurde." Spesialisasinya: consommé, kaldu jernih yang membutuhkan presisi tingkat dewa. Namun, bisnisnya terseok-lantak. Ulasan pelanggan sangat tidak konsisten. Satu hari, consommé-nya dipuji sebagai "cairan surga," hari berikutnya dikritik sebagai "air cucian piring dengan ambisi."

Chef Antoine tidak tahu bahwa nasib kaldunya terkait erat dengan tenggat waktu Budi dan kebiasaan buruknya menggunakan `!important`. Ketika Budi menggunakan `border-radius: 50%;` untuk membuat tombol klien terlihat bulat, consommé Chef Antoine tiba-tiba terasa "lembut dan memeluk." Ketika Budi, karena frustrasi, mengetik `color: #FF0000; /* MERAH MENYALA BIAR KELIATAN */`, pelanggan Chef Antoine mengeluh bahwa kaldunya terasa "agresif dan penuh amarah."

## Birokrasi Bumbu dan Konfrontasi Kuliner

Keanehan rasa di area tersebut tidak luput dari perhatian Agen Rahasia Kuliner (ARK), sebuah departemen pemerintah yang sangat rahasia (begitu rahasia sehingga anggarannya sering lupa dicairkan) yang bertugas menyelidiki anomali gastronomi. Dipimpin oleh Pak Joko, seorang pria paruh baya yang berkomunikasi hampir secara eksklusif melalui metafora makanan yang membingungkan ("Situasi ini seperti rendang yang kurang santan, anak muda. Kompleks tapi tidak memuaskan."), ARK mulai mengendus-endus.

Kecurigaan awal mereka jatuh pada Chef Antoine. Seorang koki Prancis yang membuka bistro di tengah gang sempit Jakarta? Itu sudah mencurigakan. Metafora Pak Joko saat itu adalah, "Dia seperti croissant di tengah pasar becek. Mencolok dan mungkin tidak pada tempatnya." Agen-agen ARK menyamar sebagai tukang ojek, pengantar galon, bahkan kucing liar (penyamaran terakhir kurang berhasil) untuk mengamati Le Zeste Absurde.

Sementara itu, Budi, yang sekarang sadar akan "kekuatan"-nya yang absurd, mencoba memanfaatkannya untuk keuntungan pribadi. Dia mencoba "memperbaiki" rasa mi instan dengan CSS. Hasilnya adalah semangkuk mi yang secara visual tidak berubah, tetapi ketika dimakan, memberikan sensasi samar-samar seperti sedang mengisi formulir pajak—rumit, sedikit membosankan, dan meninggalkan rasa bersalah yang tidak jelas. Eksperimen itu segera dihentikan.

Puncak kekacauan terjadi saat Festival Kuliner Tahunan Kelurahan Suka Maju Mundur. Chef Antoine, yakin bahwa Ibu Siti mencuri "esensi" kaldunya melalui semacam ilmu hitam kuliner (dia menuduhnya menggunakan `ajinomoto.js`), memutuskan untuk melakukan konfrontasi publik.

"Anda! Madame Soto!" teriaknya, menunjuk Ibu Siti dengan baguette basi. "Anda telah merusak *je ne sais quoi* dari consommé saya!"

Ibu Siti, yang sedang sibuk melayani antrean panjang, hanya menatapnya datar. "Mas, kalau mau pesan soto, antre ya."

Di sudut lain lapangan, Budi sedang panik di depan laptopnya. Website pupuk organik kliennya tiba-tiba menampilkan gambar cacing raksasa di halaman depan karena kesalahan `z-index` yang fatal. Klien mengancam akan menghentikan pembayaran jika tidak diperbaiki dalam lima menit. Dalam kepanikan, Budi melakukan dosa terbesar programmer: menyalin-tempel solusi dari forum online tanpa benar-benar memahaminya, langsung ke dalam tag `<body>` HTML. Kode itu penuh dengan warna-warna cerah heksadesimal acak dan properti `transform: rotate(360deg) scale(1.5);` yang tidak jelas tujuannya.

Dia menekan `Ctrl+S`.

Seketika, terjadi fenomena aneh. Semua cairan berbasis kaldu dalam radius 50 meter—soto Ibu Siti, consommé Chef Antoine yang belum terjual, kuah bakso Mang Udin, bahkan genangan air misterius di dekat tenda es teh yang mungkin mengandung sisa kaldu dari kemarin—membeku. Tapi tidak menjadi es. Mereka mengeras menjadi kubus-kubus gelatin berwarna-warni yang bergetar aneh, memancarkan cahaya lembut sesuai palet warna acak dari kode yang Budi salin. Lapangan festival mendadak sunyi, digantikan oleh pemandangan sureal kubus kaldu berwarna pelangi yang bergoyang-goyang lembut.

Pak Joko dari ARK, yang mengamati dari balik gerobak siomay, menjatuhkan makanannya. Matanya terpaku pada kubus kaldu berwarna ungu terang yang bergetar di bekas mangkuk Chef Antoine. "Teknologi alien," gumamnya. "Atau... puding yang sangat ambisius." Dia segera memerintahkan agennya untuk "mengamankan aset kuliner tak dikenal itu," yang mengakibatkan adegan komedi slapstick di mana beberapa agen terpeleset mencoba menangkap kubus kaldu yang licin.

## Epilog Gaya Eksternal dan Hidup yang Lebih Hambar

Budi menatap ngeri pada hasil karyanya. CSS inline tidak hanya *mempengaruhi* kaldu; kode itu, dalam kondisi tertentu yang sangat spesifik dan tidak masuk akal (mungkin melibatkan fase bulan, kecepatan Wi-Fi, dan tingkat keputusasaan programmer), *mendefinisikan ulang* realitas fundamental kaldu itu sendiri. Itu bukan bug; itu adalah fitur mengerikan dari alam semesta yang ditulis dengan buruk.

Chef Antoine, setelah kejutan awalnya, justru mendapatkan pencerahan. Dia melihat keindahan sureal dalam kubus kaldunya. "Magnifique!" serunya. "Ini bukan kuliner, ini seni!" Dia memutuskan untuk menutup Le Zeste Absurde dan beralih profesi menjadi seniman instalasi, dengan spesialisasi karya seni berbasis kaldu padat. Pameran pertamanya, "Ode untuk Semangkuk Consommé yang Terfragmentasi," mendapat ulasan beragam.

Budi, trauma oleh potensi destruktif dari kodenya, bersumpah untuk tidak akan pernah lagi menggunakan CSS inline. Dia memindahkan semua gayanya ke file `.css` eksternal yang disimpan di server terpisah, idealnya di benua lain. Hidupnya kembali normal, meskipun sedikit lebih hambar. Dia masih mengembangkan web, tetapi sekarang dengan ketakutan laten bahwa salah ketik pada properti `margin` bisa secara tidak sengaja mengubah sup tomat neneknya di kampung menjadi dodecahedron.

Ibu Siti kembali membuat soto ayamnya yang legendaris, meskipun kadang-kadang dia merasa ada yang kurang. "Rasanya enak sih, Bud," katanya suatu hari. "Tapi kok... biasa aja ya? Nggak ada greget kotak-kotaknya lagi."

ARK mengklasifikasikan Insiden Kubus Kaldu Pelangi sebagai "Fenomena Gastronomi Tak Terklasifikasi #734" dan mengalihkan sumber dayanya yang terbatas untuk menyelidiki laporan tentang tempe yang bisa memprediksi cuaca. Pak Joko, dalam laporan akhirnya, menulis: "Subjek menunjukkan anomali struktural berbasis protein, kemungkinan dipicu oleh fluktuasi kuantum lokal atau resep rahasia yang terlalu ambisius. Rekomendasi: hindari penggunaan `!important` di dekat dapur." Tidak ada yang mengerti apa maksudnya, tapi itu terdengar cukup penting untuk diarsipkan. Dan di suatu tempat di alam semesta maya, sebuah komentar tersembunyi dalam kode sumber alam semesta mungkin berbunyi: `<!-- TODO: Fix broth rendering bug when inline CSS is used excessively. Low priority. -->`

---
**Illustration:** "A frantic web developer typing furiously on a laptop in a cramped room, while outside his window, a pot of chicken soup on a stove is visibly transforming into wobbly, brightly colored, semi-transparent geometric cubes, much to the bewildered confusion of an old lady stirring it. The style should be cartoonish and absurd."