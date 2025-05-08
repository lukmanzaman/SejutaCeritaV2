# Kode Pagi Hari yang Menggugah Selera

Agus Firmansyah, atau yang lebih suka dipanggil Agus "Flexbox" oleh dirinya sendiri (dan tidak seorang pun yang lain), memandang warung sarapannya dengan tatapan seorang seniman yang baru saja menyelesaikan mahakarya surealis berbahan dasar telur dan kode. Warung itu, yang dengan optimisme berlebihan dinamainya "Sarapan Terstruktur", adalah wujud manifestasi dari dua hasrat terbesarnya: kuliner pagi hari dan Cascading Style Sheets. Bagi Agus, keduanya pada dasarnya sama: tentang penyajian elemen secara harmonis dalam sebuah wadah. Piring adalah `div`, sendok adalah `pointer`, dan pelanggan… yah, pelanggan adalah `user agent` yang seringkali rewel dan butuh banyak `polyfill`.

Pagi itu, seperti pagi-pagi sebelumnya sejak warung dibuka tiga minggu lalu, kekacauan halus mulai merayap seperti properti `position: sticky;` yang salah konfigurasi. Di luar, antrian pelanggan mulai terbentuk, tidak dalam garis lurus yang membosankan, melainkan dalam formasi `display: grid;` yang Agus coba terapkan dengan susah payah menggunakan kapur di trotoar. Setiap kotak ditandai dengan kelas CSS imajiner: `.pelanggan-lapar`, `.pelanggan-setengah-lapar`, dan `.pelanggan-cuma-mau-lihat`. Sayangnya, interpretasi pelanggan terhadap grid ini lebih mirip `display: chaos;`.

"Pak Agus! Ini saya masuk kolom `grid-template-columns: repeat(3, 1fr);` atau `auto-fit, minmax(100px, 1fr));`?" teriak seorang bapak berkumis tebal yang tampak bingung harus berdiri di kotak mana.

"Tenang, Pak Kumis!" balas Agus dari dalam, tangannya sibuk mengatur posisi telur mata sapi di atas piring nasi uduk. "Anggap saja Anda adalah elemen `span` dalam `div` utama. Nanti saya atur `justify-self: center;` biar pas di tengah grid!"

Pak Kumis hanya menggaruk kepalanya yang tidak gatal, lalu memutuskan untuk berdiri di antara dua kotak, menciptakan apa yang dalam dunia CSS dikenal sebagai 'gutter' yang tidak disengaja.

## Struktur Rasa yang Presisi

Di dalam warung, suasananya tak kalah terstruktur, setidaknya dalam teori. Meja-meja kecil diposisikan dengan `position: absolute;` relatif terhadap denah lantai yang digambar Agus di buku catatannya. Setiap piring disajikan dengan presisi geometris. Nasi goreng, misalnya, tidak pernah sekadar ditumpuk. Ia dibentuk menjadi piramida sempurna dengan `border-radius: 0;`, dikelilingi oleh acar yang diatur dengan `float: left;` dan kerupuk dengan `float: right;`, memastikan ada `clear: both;` di bagian bawah untuk telur ceplok.

Telur ceplok adalah obsesi tersendiri bagi Agus. Setiap pagi, ia menghabiskan sepuluh menit pertama hanya untuk memastikan kuning telurnya memiliki `border-radius: 50%;` yang absolut, menciptakan lingkaran sempurna. Putih telurnya harus memiliki `opacity: 0.8;` di bagian tepi, memberikan efek transisi yang halus.

"Agus," suara datar namun tajam memecah konsentrasi Agus pada sebutir telur. Itu Bu Wati "Margin" Sutinah, pelanggan tetap yang kehadirannya selalu membawa aura inspeksi mendadak dari World Wide Web Consortium cabang kuliner. "Lontong sayur saya. `padding-bottom` kuahnya terlalu besar hari ini. Lihat," ia menunjuk genangan kecil di bawah mangkuknya. "Ini menyebabkan `overflow`. Tidak elegan."

Agus menghela napas. Bu Wati adalah kritikus paling pedas sekaligus paling setia. Keluhannya selalu spesifik secara sintaksis. Kemarin, dia mengeluh tentang `line-height` mie ayamnya yang terlalu rapat, membuatnya sulit disumpit. Hari sebelumnya, tentang `z-index` kerupuk udang yang tertumpuk *di bawah* sambal, bukan di atasnya.

"Maaf, Bu Wati," kata Agus sambil mengelap meja dengan lap yang memiliki label `#lap-bersih { background-color: #FFFFFF; }`. "Mungkin ada sedikit isu `box-sizing: border-box;` pada mangkuk baru. Saya akan sesuaikan `padding`-nya di batch berikutnya."

"Pastikan itu," dengus Bu Wati, menyeruput kopinya. "Dan kopi ini… `margin-top` antara permukaan kopi dan bibir cangkir terlalu sempit. Saya hampir menumpahkannya saat mengangkat. Perhatikan `vertical-align`-nya, Agus."

Agus mencatat dalam hati: *Refaktor kode penyajian kopi. Tambahkan komentar: // Fix bug tumpah Bu Wati.*

Di sudut lain warung, seorang pemuda bernama Doni sedang menatap Bubur Sintaksis-nya dengan pandangan kosong. Bubur Sintaksis adalah menu andalan Agus, dinamai demikian karena, menurut Agus, "memiliki struktur data rasa yang kompleks dan memerlukan parsing yang cermat oleh lidah." Itu adalah bubur ayam biasa, tetapi disajikan dalam mangkuk transparan dengan lapisan-lapisan yang jelas terlihat: bubur putih (`background: #F0F0F0;`), ayam suwir (`layer: ayam; z-index: 10;`), cakwe (`layer: cakwe; z-index: 20; font-weight: bold;`), dan taburan daun bawang serta bawang goreng (`layer: topping; z-index: 30; text-decoration: underline wavy green;`).

"Pak Agus," panggil Doni pelan. "Saya kok merasa… lebih terang ya setelah makan setengah bubur ini?"

Agus tersenyum penuh arti. "Ah, itu efek `filter: brightness(1.1);` dari kombinasi jahe dan lada putih, Mas Doni. Itu fitur, bukan bug."

Doni mengerjap. "Terang? Seperti… warna di sekitar saya jadi lebih ngejreng?"

"Persis! Itu tandanya 'rendering' buburnya berhasil di 'browser' pencernaan Anda," jelas Agus bangga. Ia tidak memberitahu Doni bagian paling menarik dari Bubur Sintaksis: bahwa ia diam-diam menambahkan sejumput bubuk 'kode' eksperimental miliknya, campuran rempah langka yang konon dapat mempengaruhi persepsi sensorik sesuai dengan properti CSS tertentu yang diniatkannya saat memasak. Hari ini, ia mencoba properti `filter`. Kemarin, ia mencoba `opacity`, yang membuat seorang pelanggan merasa sedikit transparan selama satu jam.

## Persaingan Selector dan Server

Tiba-tiba, pintu warung terbuka dengan kasar. Berdiri di sana Pak Joko "Z-Index" Purnomo, pemilik warung sarapan "Nikmat Hakiki" di seberang jalan. Pak Joko adalah antitesis Agus. Warungnya berantakan, pelayanannya serampangan, tapi entah bagaimana selalu ramai. Pak Joko sendiri berperawakan tambun dengan senyum licin yang selalu tampak satu piksel terlalu lebar. Julukan "Z-Index" melekat padanya karena kemampuannya yang misterius untuk selalu 'muncul di atas' dalam persaingan lokal, entah itu soal popularitas atau mendapatkan pasokan telur ayam kampung terbaik.

"Wah, wah, Firmansyah," kata Pak Joko, suaranya melengking seperti modem dial-up yang gagal koneksi. "Masih sibuk bermain dengan 'padding' dan 'margin'-mu? Pelanggan di luar sana sudah kelaparan, menunggu 'render' sarapanmu yang butuh waktu seabad itu."

Agus menegakkan badan. "Setidaknya sarapan saya memiliki struktur, Joko. Tidak seperti gado-gado 'inline-block' milikmu yang elemennya tumpah kemana-mana."

"Struktur?" ejek Pak Joko. "Saya dengar kemarin ada pelangganmu yang merasa jadi 'fixed position' setelah makan nasi udukmu? Tidak bisa bergerak dari kursinya sampai jam makan siang?"

"Itu… itu kasus `sticky positioning` yang ekstrem," dalih Agus, pipinya sedikit memerah. "Sudah saya perbaiki `top: 0;`-nya."

"Dan jangan lupa soal 'validasi' rasa," lanjut Pak Joko, mendekat ke meja Bu Wati. "Pagi, Bu Wati. Bagaimana? Apakah lontong sayur 'well-formed' hari ini? Atau masih banyak 'syntax error' di kuahnya?"

Bu Wati hanya menatap Pak Joko dengan dingin. "Struktur adalah segalanya, Pak Joko. Bahkan dalam kekacauan yang tampak, harus ada aturan dasar yang dipatuhi. Sarapan Anda… terlalu banyak menggunakan `!important`."

Pak Joko tertawa terbahak-bahak. "Yang penting enak dan mengenyangkan, Bu! Pelanggan saya tidak peduli `font-family` sambalnya apa, yang penting pedas!"

Saat Pak Joko tertawa, Agus memperhatikan sesuatu yang aneh. Setiap kali Pak Joko berbicara tentang keunggulan warungnya, selembar brosur kecil tampak muncul entah dari mana di tangan pelanggan terdekat, seolah-olah brosur itu memiliki `z-index: 9999;` dan `position: absolute;` yang terikat pada gelombang suara Pak Joko. Licik sekali.

Persaingan antara Agus dan Joko bukan sekadar soal rasa atau harga, tapi filosofi. Agus percaya pada tatanan, efisiensi, dan keindahan struktur, bahkan jika itu berarti pelanggan harus menunggu sedikit lebih lama untuk telur dengan `border-radius` sempurna. Joko percaya pada kecepatan, kuantitas, dan promosi agresif, bahkan jika itu berarti nasi gorengnya kadang terlihat seperti hasil `git conflict` yang belum diselesaikan.

Di tengah perseteruan verbal itu, Agus tanpa sadar terus menata sepiring nasi uduk untuk pelanggan berikutnya. Ia menggumamkan mantranya, "Oke, nasi sudah `display: block;`, ayam suwir `position: relative; top: -5px; left: 10px;`… nah, sekarang bagian penting: `widows: 2; orphans: 3;`." Ia dengan hati-hati memastikan tidak ada butir nasi tunggal yang terisolasi di awal atau akhir 'blok' nasi, dan tidak ada kelompok dua butir nasi yang kesepian di ujungnya.

Bu Wati, yang telinganya setajam elang yang bisa mendengar `syntax error` dari jarak seratus meter, mengangkat alis. "Masih menggunakan properti tipografi obskur itu untuk nasi, Agus?"

"Tentu saja, Bu!" sahut Agus. "Ini untuk 'keterbacaan' visual dan 'aliran' tekstur yang optimal. Sangat krusial untuk pengalaman pengguna yang… kohesif."

Bu Wati tidak berkomentar lebih lanjut, hanya menyesap kopinya dengan tatapan penuh perhitungan. Ada sesuatu dalam gumaman Agus tentang `widows` dan `orphans` yang sepertinya menarik perhatiannya lebih dari sekadar keanehan biasa.

## The Great Render Error

Kekacauan yang sesungguhnya dimulai sekitar pukul delapan pagi, saat jam sibuk mencapai puncaknya. Agus, dalam upaya brilian (menurutnya) untuk mengoptimalkan porsi berdasarkan ukuran pelanggan, memutuskan untuk menerapkan `@media query` secara *live*.

"Perhatian, para elemen pelanggan!" seru Agus sambil berdiri di atas kursi, memegang sendok sayur seperti mikrofon. "Untuk efisiensi alokasi sumber daya (baca: porsi lontong), saya akan menerapkan aturan gaya responsif! Pelanggan dengan `max-height: 160cm` akan mendapatkan porsi kelas `.small`, antara 161cm hingga 175cm kelas `.medium`, dan di atas 175cm kelas `.large`!"

Ia kemudian mengangkat tangannya seolah sedang mengetik di keyboard tak terlihat. "Sekarang… `@media (max-height: 160cm) { .porsi { transform: scale(0.8); } }`… dan… `@media (min-height: 176cm) { .porsi { transform: scale(1.2); } }`… Terapkan!"

Untuk sesaat, tidak terjadi apa-apa. Kemudian, hal-hal aneh mulai terjadi, perlahan namun pasti.

Pak Kumis, yang tingginya sekitar 158cm, tiba-tiba merasa kursinya sedikit menyusut. Atau mungkin dia yang sedikit membesar? Sulit dikatakan. Piring nasi goreng di depannya tampak normal, tapi ia bersumpah sendok di tangannya terasa lebih kecil.

Di sisi lain, seorang mahasiswa jangkung bernama Budi (180cm) mendapati piring buburnya tampak mengembang secara subtil. Bukan hanya itu, ia merasa sedikit lebih ringan, seolah-olah gravitasi di bawah kursinya berkurang sedikit.

"Pak Agus," kata Budi ragu, "Bubur saya… kok kayak mau ngambang?"

"Itu efek `transform: scale()`!" jawab Agus gembira. "Artinya berhasil!"

Tapi kemudian, efeknya mulai lepas kendali. Seorang ibu pendek yang sedang menyuapi anaknya tiba-tiba mendapati dirinya dan anaknya sedikit terangkat dari kursi, melayang sekitar lima sentimeter di udara. "Tolong! Kami `float: left;`!" pekiknya panik.

Budi si mahasiswa jangkung kini benar-benar melayang, kepalanya hampir menyentuh langit-langit warung yang tidak terlalu tinggi. "Saya jadi `position: fixed; top: 0;`! Tolong turunkan saya!"

Kekacauan merajalela. Beberapa pelanggan mulai berkedip-kedip masuk dan keluar dari pandangan, seolah-olah properti `visibility: hidden;` mereka aktif secara acak. Yang lain mulai tumpang tindih secara fisik, lengan menembus bahu, menciptakan pemandangan mengerikan yang mengingatkan pada `z-index` yang bertabrakan hebat. Warung "Sarapan Terstruktur" kini menyerupai halaman web yang rusak parah setelah update browser yang serampangan.

"Ini `Render Error` skala besar!" teriak Agus panik, mencoba mengklik-klik sendok sayurnya seolah itu mouse. "Ctrl+Z! Ctrl+Z!"

Pak Joko, yang tadinya mengintip dari pintu, kini masuk dengan senyum penuh kemenangan. "Sudah kubilang, Firmansyah! Terlalu banyak bermain dengan kode berbahaya! Ayo, Bapak-bapak, Ibu-ibu! Mari ke warung saya! Sarapan 'fallback' yang aman dan terjamin! Tanpa `float` atau `transform` aneh!"

## Intervensi Konsorsium Kerapian

Di tengah kepanikan, Bu Wati bangkit dari kursinya. Anehnya, ia sama sekali tidak terpengaruh oleh kekacauan `rendering` di sekitarnya. Ia berjalan tenang melewati pelanggan yang melayang dan berkedip, menuju Agus yang hampir menangis.

"Cukup, Agus," katanya dengan nada datar tapi berwibawa. Ia mengeluarkan sesuatu dari tas tangannya: sebuah kartu identitas aneh dengan logo yang tampak seperti garpu dan sendok menyilang di atas kurung kurawal `{}`. "Wati Sutinah, Inspektur Lapangan Divisi Kerapian Kuliner, Konsorsium Keteraturan Semesta (KKS). Kode Pelanggaran: 7G-ALPHA. Penyalahgunaan properti CSS fundamental dalam medium organik non-digital."

Agus ternganga. "Konsorsium… apa?"

"Jangan banyak tanya," potong Bu Wati. "Keluhan saya tentang `padding`, `margin`, dan `line-height` itu bukan sekadar cerewet. Itu adalah tes toleransi sintaksis. Anda gagal total dengan `@media query` gila ini. Anda hampir menyebabkan 'Keruntuhan Layout Lokal Skala Kecil'!"

Pak Joko, yang mendengar ini, langsung pucat. "Konsorsium? Saya… saya hanya bercanda soal 'fallback' tadi…"

Bu Wati menoleh pada Pak Joko. "Dan Anda, Pak Joko. Penggunaan `z-index` non-standar untuk distribusi materi promosi ilegal Anda juga tercatat. Akan ada audit terpisah untuk warung Anda."

Pak Joko menelan ludah, senyum licinnya lenyap seketika.

"Agus," lanjut Bu Wati, kembali fokus pada pemilik warung yang malang itu. "Anda punya satu kesempatan untuk memperbaiki 'stylesheet' sarapan ini sebelum saya terpaksa melakukan 'hard reset' pada seluruh blok ini. Dan percayalah, Anda tidak ingin tahu seperti apa 'hard reset' KKS itu."

Agus panik. "Tapi bagaimana? Semuanya kacau! `Selector`-nya tidak merespon!"

Bu Wati menunjuk pada sepiring nasi uduk yang belum tersentuh di meja terdekat, yang secara ajaib tetap normal di tengah kekacauan. "Ingat gumaman Anda tadi? Tentang `widows` dan `orphans`?"

Agus mengerjap. "Ya? Itu kan untuk estetika nasi…"

"Bukan sekadar estetika, bodoh!" bentak Bu Wati, kehilangan sedikit ketenangannya. "Properti tipografi itu, ketika diterapkan pada medium granular seperti nasi, secara tidak sengaja menyentuh Aturan Keseimbangan Partikel Dasar! Ketidakseimbangan butir nasi 'yatim piatu' di tepi medan energi lokal dapat memicu ketidakstabilan jika melebihi ambang batas kritis! `@media query` Anda tadi memperburuk ketidakseimbangan itu!"

Sebuah bola lampu metaforis (dengan `color: #FFFF00; animation: blink 1s infinite;`) menyala di atas kepala Agus. "Jadi… jika saya menyeimbangkan kembali `widows` dan `orphans` di semua piring nasi uduk yang tersisa…"

"Tepat! Itu akan menciptakan 'anchor point' stabilitas sementara!" seru Bu Wati. "Cepat lakukan! Lalu gunakan properti `clear: both !important;` secara global untuk menetralkan efek `float` yang liar!"

## Menulis Ulang Kode Sarapan

Dengan tujuan baru, Agus bergegas. Ia berlari dari meja ke meja, mengabaikan pelanggan yang melayang atau transparan, fokus pada piring-piring nasi uduk. Dengan sendok sebagai alat `debug`, ia dengan cermat mengatur ulang butiran-butiran nasi di tepi setiap piring, memastikan tidak ada `widows` (butir tunggal di awal 'baris' nasi) dan tidak lebih dari dua `orphans` (butir di akhir 'baris'). Ia bergumam cepat, "Oke, `widows: 0; orphans: 2;`… piring ini stabil! Berikutnya!"

Ajaibnya, saat ia menstabilkan setiap piring nasi uduk, kekacauan di sekitarnya mulai mereda. Pelanggan yang melayang perlahan turun. Yang berkedip-kedip menjadi solid kembali. Yang tumpang tindih terpisah dengan sopan.

"Sekarang, Agus! `Clear`!" perintah Bu Wati.

Agus mengambil wajan besar, mengangkatnya tinggi-tinggi, dan berteriak dengan sekuat tenaga, "* { clear: both !important; }* !!!"

Sebuah gelombang energi tak terlihat menyapu seluruh warung. Efek `float` terakhir lenyap. Semua pelanggan mendarat dengan selamat di kursi mereka (atau di lantai jika kursinya ikut melayang). Keheningan yang canggung menyelimuti ruangan, hanya dipecahkan oleh suara keroncongan perut massal.

Bu Wati mengangguk puas. "Stabilisasi berhasil. Tingkat kekacauan kembali ke level normal sebuah warung sarapan." Ia menghampiri Agus dan menyerahkan secarik kertas perkamen aneh. "Ini Sertifikat Kesesuaian Gaya Minimal. Jangan main-main dengan properti fundamental lagi, mengerti?"

Agus mengangguk lemah, masih syok. "Mengerti, Bu Inspektur."

Bu Wati menatap Agus tajam. "Dan soal Bubur Sintaksis itu… `filter: brightness(1.1);`? Benar-benar tidak elegan. Lain kali coba `box-shadow` halus untuk efek kedalaman. Lebih subtil." Dengan kedipan mata yang hampir tak terlihat, Bu Wati berbalik dan berjalan keluar warung, menghilang begitu saja di tikungan jalan, seolah properti `display: none;` miliknya baru saja aktif.

Pak Joko, melihat kesempatan, mencoba memulihkan citranya. "Nah, kan! Apa saya bilang! Sarapan saya aman! Ayo, siapa mau lontong tanpa `float`?" Tapi sebagian besar pelanggan hanya menatapnya dengan lelah.

Agus memandang warungnya yang kini kembali 'normal', meskipun beberapa sudut ruangan masih tampak sedikit 'buram' (mungkin efek sisa `blur(0.5px)`). Ia menghela napas panjang. Mungkin menerapkan CSS secara literal pada makanan bukanlah ide terbaik. Tapi sistem antrian `grid` di luar… itu masih bisa diperbaiki.

Beberapa hari kemudian, papan nama "Sarapan Terstruktur" diturunkan. Gantinya, terpampang papan baru: "Warung Sarapan Agus: Mungkin Terstruktur". Antrian di luar kini lebih manusiawi, meskipun Agus masih kadang terlihat menggambar kotak-kotak samar dengan kapur saat tidak ada yang melihat. Bubur Sintaksis tetap ada di menu, tapi kini dengan catatan kaki kecil: *(Efek samping visual minor mungkin terjadi. Konsumsilah dengan risiko Anda sendiri. Tidak ada jaminan `cross-browser compatibility`)*. Dan anehnya, nasi uduknya menjadi terkenal karena teksturnya yang sangat seimbang dan 'mengalir', meskipun tidak ada yang tahu persis mengapa. Agus hanya tersenyum misterius sambil memastikan `widows` dan `orphans`-nya selalu dalam batas aman.

---
**Illustration:** "An absurdly chaotic breakfast diner scene. Customers are floating (`float: left;`), flickering (`visibility: hidden;`), overlapping (`z-index` issues). The owner, a frantic man in an apron labeled 'CSS Chef', is yelling CSS commands while holding a giant frying pan like a magic wand. Another stern woman in plain clothes holds up an ID card with a weird curly brace logo, looking like an inspector amidst the chaos. A rival diner owner looks on from the doorway with smug satisfaction, holding brochures that seem to magically appear (`z-index: 9999;`). Plates of food look geometrically perfect but strange (eggs with perfect `border-radius: 50%;`, layered porridge in transparent bowls labeled 'Syntax Porridge'). The style should be humorous, slightly surreal, reminiscent of Douglas Adams' visual descriptions but with Indonesian elements."