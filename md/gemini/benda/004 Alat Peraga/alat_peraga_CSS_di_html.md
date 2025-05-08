# Catatan Gaya Cascading Pak Bronto yang Melayang

Di sudut Kota Kembang yang udaranya seringkali lebih sejuk dari logika penghuninya, berdirilah Sekolah Menengah Kejuruan Kesenian Kode & Kayu Ganjil. Sekolah ini terkenal bukan hanya karena nama panjangnya yang bikin lidah keseleo, tetapi juga karena salah satu pengajarnya, Pak Bronto, guru Estetika Kode Terapan, yang metode mengajarnya bisa membuat programmer paling berpengalaman sekalipun mempertanyakan realitas—atau setidaknya, tagihan listrik sekolah. Pagi itu, kelas Pak Bronto sedang dalam kondisi yang oleh pengamat luar mungkin disebut 'kekacauan terkendali', tapi bagi Pak Bronto, itu adalah 'simulasi *rendering engine* secara *real-time*'.

## ## Insiden Pembuka Div yang Tak Terduga

"Susi! Tolong properti `<div>` utama itu kamu beri `padding` dua puluh sentimeter!" seru Pak Bronto, suaranya nyaris tenggelam oleh derit properti `<header>` raksasa dari kardus yang sedang berusaha diatur posisinya oleh Agus "Flexbox" Firmansyah di sudut lain ruangan.

Susi Susanti, murid yang tampangnya selalu seperti baru saja dibangunkan dari mimpi tentang algoritma pengurutan yang salah, tergagap. "Pakai... pakai apa, Pak?" tanyanya, memandang kotak kardus besar bertuliskan `<div>` di tengah ruangan. Di tangannya tergenggam kuas dan sekaleng cat biru muda berlabel `background-color: #ADD8E6;`.

Pak Bronto menepuk dahinya dengan gaya dramatis yang mungkin akan diberi properti `animation: facepalm 0.5s ease-in-out;` jika saja memungkinkan. "Pakai *padding*, Susi! Bukan *painting*! Ambil busa *padding* di lemari properti visual!"

Susi, masih sedikit bingung antara *padding* (bantalan) dan *painting* (pengecatan), bergegas menuju lemari di belakang kelas. Lemari itu penuh dengan barang-barang aneh: gulungan busa berbagai ketebalan, botol-botol kecil berisi cairan berwarna cerah dengan label seperti `border-color`, plat-plat akrilik transparan untuk simulasi `z-index`, dan yang paling mencurigakan, sebuah kaleng semprot berlabel "Cat Margin Instan™ - Awas Jarak!".

Sementara Susi mencari busa yang tepat, Agus di sudut ruangan sedang bergumam pada dirinya sendiri. "Oke, `<header>` ini `display: flex`. Lalu `nav` dan `logo` jadi *flex items*. Sekarang... `justify-content: space-between`!" Dengan semangat, Agus mendorong properti `<nav>` (sebuah rak buku kecil) dan properti `<logo>` (patung ayam kayu) ke ujung-ujung kardus `<header>`. Anehnya, kedua benda itu seolah terpental ke posisi yang diinginkannya, seolah ada medan gaya tak kasat mata yang mengaturnya. Itulah keajaiban—atau kutukan—kelas Pak Bronto: konsep CSS entah bagaimana bisa termanifestasi secara fisik, meskipun seringkali dengan cara yang merepotkan.

Susi kembali dengan gulungan busa tebal. "Ini, Pak?"

"Ya, bagus! Sekarang, tempelkan secara merata di bagian *dalam* properti `<div>` itu. Ingat, *padding* itu ruang di dalam batas elemen!" jelas Pak Bronto, sambil menunjuk ke bagian dalam kotak kardus raksasa.

Susi mulai menempelkan busa itu. Anehnya, begitu busa pertama menempel, kotak `<div>` itu tampak sedikit 'menggembung' dari dalam. Ketika Susi selesai, kotak itu terlihat lebih empuk, dan entah bagaimana, barang-barang lain di sekitarnya tampak terdorong sedikit menjauh, meskipun Susi hanya bekerja di bagian dalamnya.

"Lihat?" kata Pak Bronto dengan bangga. "Itu efek *padding*! Memberi ruang bernapas untuk konten di dalamnya." Ia lalu menoleh ke arah lain. "Agus! Bagaimana dengan `float: left` pada gambar profil itu?"

Agus sedang memegang sebuah bingkai foto besar bergambar capung. "Siap, Pak! Saya aplikasikan `float: left`!" Agus meletakkan bingkai itu di lantai, lalu memberinya dorongan lembut ke kiri. Ajaibnya, bingkai itu mulai melayang rendah sekitar 5 sentimeter dari lantai dan bergerak perlahan ke sisi kiri ruangan, menabrak beberapa properti `<p>` (tumpukan kertas koran bekas) yang langsung bergeser seolah memberi jalan.

"Nah, perhatikan bagaimana elemen *inline* lainnya—dalam hal ini, tumpukan koran itu—mengalir di sekeliling elemen yang di-*float*!" seru Pak Bronto, tampak puas. Beberapa murid mencatat dengan tampang serius, sementara Susi hanya bisa melongo melihat bingkai foto capung itu kini menempel di dinding kiri, sedikit miring.

## ## Misteri Selektor Keturunan dan Kue Lapis Legit

Pelajaran berlanjut dengan topik selektor CSS. Pak Bronto membawa sebuah troli berisi tumpukan kue lapis legit yang tinggi.

"Anak-anak," katanya dengan nada serius, "hari ini kita akan membahas *descendant selector*. Bayangkan struktur HTML ini," ia menunjuk ke diagram di papan tulis yang tampak seperti silsilah keluarga kerajaan yang rumit, tapi isinya `<body>`, `<div>`, `<article>`, `<p>`, `<span>`.

"Jika kita ingin menargetkan *semua* elemen `<span>` yang berada *di dalam* elemen `<article>`, kita menggunakan *descendant selector* seperti ini: `article span { ... }`. Ini seperti mengatakan, 'Hei kamu, semua potongan lapis legit (`<span>`) yang merupakan keturunan dari lapisan bolu coklat (`<article>`), tolong beri warna kuning!'"

Pak Bronto lalu mengambil sekaleng cat semprot berwarna kuning stabilo (berlabel `color: yellow;`). "Siapa mau coba?"

Seorang murid bernama Ujang, yang terkenal usil, mengangkat tangan. "Saya, Pak!"

"Baik, Ujang. Semprotkan cat ini ke arah kue lapis legit itu, tapi fokuskan pada lapisan-lapisan kecil paling dalam yang ada di dalam bagian coklat."

Ujang menyeringai, mengambil kaleng cat, dan menyemprotkannya secara serampangan ke arah tumpukan kue. Anehnya, hanya potongan-potongan kecil di lapisan dalam yang berwarna coklat yang berubah menjadi kuning cerah. Lapisan luar, lapisan di bagian putih, atau potongan yang terlepas, tetap tidak berubah warna.

"Lihat?" kata Pak Bronto. "Spesifisitas! Hanya keturunan langsung atau tidak langsung yang cocok dengan selektor yang terpengaruh."

Susi mengerutkan kening. "Tapi, Pak... kuenya jadi tidak bisa dimakan?"

Pak Bronto tertawa. "Oh, tentu saja tidak, Susi. Ini hanya properti visual. Rasanya tetap lapis legit. Hanya saja, sekarang secara estetika, ia mematuhi aturan CSS kita." Ia lalu memotong sepotong kecil bagian yang menguning dan memakannya. "Hmm... sedikit *crunchy* karena catnya, tapi valid."

Agus "Flexbox" Firmansyah tampak tidak tertarik dengan kue. Ia malah sedang mencoba menerapkan `display: grid` pada rak sepatu di dekat pintu, menggunakan kapur untuk menggambar garis-garis kolom dan baris imajiner, berharap sepatu-sepatu itu akan mengatur diri mereka sendiri. Sejauh ini, sepatu-sepatu itu tetap berantakan. Mungkin properti `grid` memerlukan medium yang lebih kooperatif daripada sepatu kulit bekas.

## ## Kekacauan Posisi Absolut dan Relatif

Masalah mulai muncul ketika Pak Bronto memutuskan untuk mendemonstrasikan `position: relative` dan `position: absolute`. Ia mengeluarkan dua properti `<div>` lagi, kali ini lebih kecil, terbuat dari akrilik transparan. Satu diberi label "Induk Relatif", yang lain "Anak Absolut".

"Ingat, anak-anak," jelas Pak Bronto, "elemen dengan `position: absolute` diposisikan relatif terhadap leluhur terdekatnya yang diposisikan (selain `static`). Jika tidak ada, ia akan relatif terhadap `<body>`, atau dalam kasus kita... mungkin langit-langit kelas?"

Ia meletakkan "Induk Relatif" di atas meja. Kemudian, ia menempelkan stiker bertuliskan `position: relative; top: 20px; left: 30px;` pada kotak induk itu. Kotak itu sedikit bergeser dari posisi aslinya, turun 20 sentimeter imajiner dan ke kiri 30 sentimeter imajiner, meskipun secara fisik masih di tempat yang sama. Ini adalah salah satu keanehan kelas Pak Bronto yang paling membingungkan: beberapa properti mengubah persepsi posisi, bukan posisi fisik sebenarnya.

Lalu, ia mengambil "Anak Absolut" dan menempelkan stiker `position: absolute; top: 50px; right: 10px;` padanya. Ia meletakkan kotak anak itu *di dalam* kotak induk. Seketika, kotak "Anak Absolut" itu melesat ke atas! Ia tidak berhenti di dalam kotak induk, tapi terus naik hingga menabrak langit-langit, lalu melayang di sudut kanan atas ruangan, sekitar 50 sentimeter dari langit-langit dan 10 sentimeter dari dinding kanan.

"Nah! Itu dia!" seru Pak Bronto. "Karena 'Induk Relatif' kita sebenarnya tidak benar-benar 'diposisikan' secara fisik dalam simulasi ini—hanya secara konseptual—maka 'Anak Absolut' mencari leluhur terdekat yang 'diposisikan', yaitu... dinding dan langit-langit kelas ini, yang kita anggap sebagai `<body>`!"

Beberapa murid bertepuk tangan, terkesan oleh properti yang melayang. Susi hanya menatap ngeri pada kotak akrilik yang kini menempel di langit-langit seperti cicak transparan raksasa. "Pak... bagaimana cara menurunkannya?"

Pak Bronto tampak berpikir sejenak. "Hmm... kita bisa coba ubah propertinya jadi `position: static`. Agus, tolong ambil tongkat pengubah properti!"

Agus membawa sebuah tongkat panjang dengan penjepit di ujungnya, mirip alat pemetik buah tapi lebih canggih (ada tombol-tombol kecil berlabel `static`, `relative`, `absolute`, `fixed`, `sticky`). Dengan susah payah, Agus mencoba mencapai kotak "Anak Absolut" itu. Saat ujung tongkat menyentuh stiker `absolute`, Agus menekan tombol `static`.

*Gedebuk!* Kotak akrilik itu jatuh bebas, menghantam meja di bawahnya dan memantul, mengenai tumpukan properti `<p>` (koran bekas) yang langsung terbang berhamburan ke seluruh kelas seperti konfeti yang tidak diinginkan.

"Ah," kata Pak Bronto dengan tenang, membetulkan letak kacamatanya. "Contoh yang sangat baik tentang bagaimana perubahan mendadak dari `absolute` ke `static` dapat mengganggu *document flow*. Catat itu, anak-anak."

## ## Bencana Cat Margin Instan™

Di tengah kekacauan kertas koran yang beterbangan dan Agus yang masih mencoba menenangkan kotak akrilik yang memantul, Susi, saat mencoba merapikan area kerjanya, secara tidak sengaja menyenggol kaleng semprot "Cat Margin Instan™ - Awas Jarak!" yang tadi diletakkannya di tepi meja.

Kaleng itu jatuh dan *Pssshhhhh!* Isinya menyemprot ke lantai, mengenai kaki meja, beberapa sepatu murid, dan yang paling parah, mengenai properti `<footer>` (sebuah papan kayu panjang bertuliskan hak cipta imajiner) yang sedang disiapkan Ujang.

Seketika, efek aneh terjadi. Kaki meja yang terkena semprotan tampak mendorong meja sedikit menjauh dari dinding, menciptakan celah kosong yang aneh. Sepatu murid yang terkena cat itu tiba-tiba sulit untuk didekatkan satu sama lain; ada semacam gaya tolak tak terlihat di antara mereka.

Dan properti `<footer>`? Papan kayu itu kini memiliki 'aura' tak terlihat di sekelilingnya. Ketika Ujang mencoba mendorongnya ke bawah halaman simulasi (area lantai yang ditandai kapur), papan itu menolak untuk menempel di 'batas bawah'. Ia terus menjaga jarak sekitar 15 sentimeter dari garis kapur itu, tidak peduli seberapa keras Ujang mendorongnya.

"Astaga!" seru Pak Bronto, matanya melebar. "Cat Margin Instan™! Saya kan sudah bilang jangan diletakkan sembarangan!"

"Maaf, Pak! Tidak sengaja!" Susi tampak pucat.

"Ini gawat!" Pak Bronto memeriksa area yang terkena semprotan. "Margin ini bersifat permanen sampai kita menemukan pelarutnya! Lihat? Semua elemen yang terkena sekarang memiliki `margin` tambahan yang tidak bisa di-*override*!"

Agus mencoba mendekati `<footer>` itu. "Mungkin kalau kita beri `margin: 0 !important`?"

Pak Bronto menggeleng. "Tidak bisa, Agus. Cat ini bekerja di level *user agent stylesheet* fisik, atau mungkin bahkan lebih dalam. Ini melampaui spesifisitas CSS biasa!"

Kekacauan semakin menjadi. Murid-murid yang sepatunya terkena cat margin tidak bisa berdiri berdekatan. Meja-meja mulai saling mendorong karena efek margin yang menular. Properti `<footer>` melayang-layang di bagian bawah 'halaman', menolak untuk diam.

Tiba-tiba, pintu kelas terbuka. Bu Endang, sang kepala sekolah, berdiri di ambang pintu dengan alis terangkat. Wajahnya menunjukkan ekspresi campuran antara kelelahan kronis dan rasa ingin tahu yang dipaksakan.

"Pak Bronto," katanya dengan nada datar yang khas, "Saya dengar ada sedikit... keributan? Dan kenapa papan pengumuman di lorong tiba-tiba menjaga jarak lima meter dari dinding setelah seseorang menyemprotkan sesuatu yang berbau seperti terpentin dan ambisi?"

Pak Bronto menelan ludah. "Ah, Ibu Kepala Sekolah. Sedang ada simulasi properti *box model* yang sangat... mendalam."

Bu Endang menghela napas panjang, tatapannya menyapu ruangan yang kini tampak seperti medan perang antara desainer web yang frustrasi dan hukum fisika yang sedang mogok kerja. Kotak akrilik masih menempel di langit-langit (Agus rupanya salah menekan tombol lagi, mungkin ke `position: fixed` kali ini), kertas koran beterbangan, kue lapis berwarna kuning stabilo tergeletak menyedihkan, dan beberapa murid berdiri canggung berjauhan karena medan gaya margin tak terlihat.

"Pak Bronto," kata Bu Endang pelan, "Minggu depan ada akreditasi. Bisakah setidaknya properti `<body>` kelas ini tidak memiliki `overflow: visible` sampai ke lorong?"

Pak Bronto tersenyum kaku. "Tentu saja, Bu. Kami hanya sedang... *debugging*."

## ## Resolusi Pseudo-Element

Untuk mengatasi masalah Cat Margin Instan™, Pak Bronto mendapatkan ide cemerlang (atau setidaknya, menurut standarnya).

"Anak-anak! Kita tidak bisa menghilangkan margin ini, tapi kita bisa menggunakannya! Kita akan membuat *pseudo-element*! Susi, ambil kapur `::before` dan `::after`!"

Susi, yang masih trauma dengan insiden kaleng semprot, dengan ragu mengambil dua batang kapur khusus dari lemari properti. Satu berwarna merah muda (`::before`), satu lagi biru langit (`::after`).

"Sekarang," instruksi Pak Bronto, "Gambarkan elemen `::before` di *sebelah kiri* setiap objek yang terkena margin, dan elemen `::after` di *sebelah kanan* nya. Beri mereka konten dekoratif, misalnya bunga atau bintang!"

Dengan hati-hati, Susi dan beberapa murid lain mulai menggambar bentuk-bentuk kecil dengan kapur khusus di dekat objek-objek bermargin aneh itu. Ajaibnya, begitu gambar kapur selesai, 'ruang kosong' yang diciptakan oleh Cat Margin Instan™ seolah terisi oleh gambar kapur tersebut. Ruang itu tidak hilang, tapi kini tampak disengaja, diisi oleh dekorasi *pseudo-element* fisik.

Kaki meja yang tadi aneh kini diapit oleh gambar bunga kapur merah muda dan bintang kapur biru langit. Sepatu-sepatu yang saling menolak kini memiliki hiasan serupa di antaranya. Dan `<footer>` yang melayang? Kini ia memiliki barisan bintang `::before` dan `::after` yang membuatnya tampak seperti bagian bawah spanduk kosmik.

"Lihat?" seru Pak Bronto, "Dengan *pseudo-elements*, kita bisa menambahkan konten atau dekorasi ke dalam *flow* tanpa menambah elemen HTML fisik! Kita telah mengubah bug menjadi fitur!"

Bu Endang, yang masih berdiri di pintu, hanya bisa memijat pelipisnya. "Pak Bronto," katanya, "selama bunga dan bintang kapur itu tidak ikut melayang dan menempel di laporan akreditasi saya, lakukan saja apa yang perlu dilakukan." Ia lalu menutup pintu perlahan, meninggalkan kelas Estetika Kode Terapan dalam kondisi absurditasnya yang semi-terkendali.

Agus "Flexbox" Firmansyah, mengabaikan resolusi *pseudo-element*, masih terpaku pada rak sepatu. "Mungkin jika saya tambahkan `gap: 1em;` secara fisik?" gumamnya, sambil mengeluarkan meteran dan mencoba mengukur jarak antar sepatu.

Susi menatap properti `<div>` utama yang kini empuk karena *padding* busa, lalu ke kotak akrilik yang menempel di langit-langit, lalu ke lantai yang dihiasi bunga dan bintang kapur. Ia menghela napas. Mungkin dunia web memang serumit dan sekacau ini. Atau mungkin, hanya di kelas Pak Bronto saja. Setidaknya, ia sekarang tahu bedanya *padding* dan *painting*. Itu sudah kemajuan.

Pelajaran hari itu berakhir dengan Pak Bronto menjelaskan konsep *specificity* menggunakan sistem kasta boneka jari yang rumit, sementara properti bingkai foto capung dengan `float: left` perlahan mulai meluncur turun dari dinding, siap memulai kekacauan baru di pertemuan berikutnya.

---
**Illustration:** "A chaotic classroom scene in an Indonesian vocational school. In the center, a large cardboard box labeled '<div>' is visibly puffy from foam padding ('padding') stuck inside. Teacher Pak Bronto, wearing glasses and looking enthusiastic, points towards a transparent acrylic box ('Anak Absolut') stuck to the ceiling ('position: absolute/fixed'). Student Susi Susanti looks confused, holding a paintbrush near a can labeled 'background-color'. Another student, Agus 'Flexbox' Firmansyah, intensely tries to arrange shoes on a rack according to imaginary grid lines drawn with chalk. On the floor, scattered newspaper props ('<p>') surround a wooden plank ('<footer>') which has chalk drawings of stars and flowers ('::before', '::after') filling the awkward empty space around it caused by spilled 'Instant Margin Paint'."