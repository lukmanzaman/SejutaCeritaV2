# Prasasti Digital di Tepi Efrat

Kota Zigguratum bermandi cahaya pagi yang sama seperti seribu pagi sebelumnya, kecuali bagi Enki-Tag, Sang Penata Gaya Agung. Pelipisnya berdenyut seirama dengan pahat para pekerja yang berusaha keras menerapkan `border-radius: 5px;` pada batu bata terbaru untuk Kuil Agung. Masalahnya bukan pada radius lengkungannya—itu sudah presisi—tetapi pada `div.bata-suci` yang entah kenapa menolak untuk menerapkan `margin-bottom: 1em;` yang telah ia tetapkan dalam Skrip Kuno Kaskade (SKK) utama. Udara dipenuhi aroma debu tanah liat dan keputusasaan spesifik.

Enki-Tag menatap loh tanah liat di tangannya, yang berfungsi sebagai *inspector tool* versinya. Di situ terukir rapi hierarki elemen kota: `body.zigguratum > main.pusat-kota > section#kuil-agung > ul.dinding-timur > li.bata-suci[data-urutan='ganjil']`. Ia yakin selektornya sudah benar. Spesifisitasnya seharusnya cukup tinggi untuk mengalahkan gaya default `{margin: 0;}` yang diwariskan dari `reset.skk` peninggalan era Akkadia. Namun, bata-bata itu tetap menempel rapat seperti kerang pada karang, mengabaikan perintah `margin-bottom` dengan keangkuhan arsitektural.

## ## Debugging Dengan Pahat dan Doa

"Mungkin ada properti lain yang menimpanya?" gumam Enki-Tag, mengusap janggutnya yang dipilin rapi (sebuah gaya yang ia tetapkan sendiri dengan `#pribadi > .janggut { text-decoration: underline wavy #333; }`). "Atau jangan-jangan... konflik *box-model* lagi?"

Seorang mandor berteriak dari atas perancah bambu, "Penata Gaya Agung! Baris ketujuh kolom ketiga! Bata nomor 1138 menolak `padding-left`! Dia malah mendorong bata sebelahnya keluar dari *grid*!"

Enki-Tag mendesah. Ini akan menjadi hari yang panjang. Debugging visual di dunia nyata, tanpa kemampuan *reload* atau *undo* instan, adalah siksaan tersendiri. Setiap perubahan membutuhkan tenaga kerja, waktu, dan potensi retaknya batu bata yang mahal. Ia mengeluarkan gulungan papirus cadangan, mencari bagian komentar dalam SKK-nya.

`/* TODO: Periksa lagi kalkulasi warisan untuk elemen bata bertatahkan lapis lazuli. Mungkin ada aturan dari Ishtar-Inline? Sialan. */`

Ah, Ishtar-Inline. Dewi pelindung gaya impulsif dan deklarasi `!important` yang sembrono. Kemungkinan besar sang dewi, dalam keisengannya, telah turun dan menambahkan gaya *inline* langsung pada batu bata itu sendiri, mungkin dengan cat emas mencolok atau ukiran tak terduga yang memiliki properti `display: block !important;` tersembunyi di dalamnya. Gaya *inline* selalu menjadi momok, sulit dilacak dan lebih sulit lagi ditimpa tanpa menaikkan spesifisitas secara drastis atau... menggunakan kekuatan terlarang.

Tiba-tiba, tanah sedikit bergetar. Bukan gempa, tetapi langkah kaki berat yang familiar. Gilgamesh-Grid, Raja Zigguratum yang Agung sekaligus Klien Paling Menyebalkan Abad Ini, sedang mendekat, diikuti oleh Marduk-Margin, sang birokrat penanggung jawab tata ruang kota.

"Enki-Tag!" suara Raja menggema, memantul dari dinding setengah jadi. "Aku punya ide cemerlang untuk *header* kuil ini! Aku ingin *hero image* besar! Patung Lamassu raksasa, tapi dengan efek *parallax scrolling* saat orang berjalan mendekat!"

Enki-Tag memejamkan mata sejenak, mencoba memproses permintaan itu dalam konteks arsitektur batu dan tanah liat. *Parallax scrolling*? Dengan patung seberat beberapa ton? "Yang Mulia," ia memulai dengan hati-hati, "Konsep *scrolling* agak... cair untuk material padat. Mungkin kita bisa mencapai efek serupa dengan penempatan relief berlapis dan pencahayaan strategis yang berubah tergantung sudut pandang pengamat? Kita bisa atur `position: relative;` untuk lapisan dasar dan `position: absolute;` untuk relief depan, lalu mainkan `z-index`..."

"Tidak, tidak!" potong Raja Gilgamesh-Grid, melambaikan tangannya dengan tidak sabar. "Aku lihat di tablet pedagang dari Dilmun, mereka punya gulungan papirus yang bisa begitu! Gambar latar belakangnya bergerak lebih lambat dari teks di depannya! Keren! Kita harus punya itu. Untuk kuil! Biar lebih *engaging*!"

Marduk-Margin berdehem. "Yang Mulia, sekadar mengingatkan, anggaran untuk proyek `section#kuil-agung` sudah hampir mencapai batas `max-width`. Penambahan fitur kompleks seperti... *parallax*... mungkin membutuhkan alokasi `padding` fiskal tambahan dari kas kota, yang saat ini sedang difokuskan untuk memperbaiki `overflow: hidden;` pada sistem irigasi kita."

Raja menggerutu. "Selalu soal anggaran dan irigasi. Enki-Tag, kau kan jenius. Cari cara! Mungkin pakai sihir? Atau... apa itu istilahmu... SKK?"

"Skrip Kuno Kaskade, Yang Mulia," koreksi Enki-Tag. "Dan ya, SKK mengatur tampilan visual, tapi ia bekerja berdasarkan struktur elemen yang ada. Ia tidak bisa secara ajaib membuat batu melayang atau bergerak independen tanpa mekanisme fisik yang kompleks. Itu lebih ke ranah... mungkin Teknik Mesin Ilahi?"

"Pokoknya buat terlihat keren!" Raja menyimpulkan, lalu perhatiannya beralih ke bata-bata yang menempel rapat tadi. "Kenapa bata-bata ini terlihat begitu... rapat? Tidak ada *whitespace*! Tidak modern! Marduk-Margin, bukankah kau yang mengurus `margin`?"

Marduk-Margin tampak pucat. "Ampun, Yang Mulia. Saya sudah menetapkan `margin: auto;` untuk elemen blok di tengah alun-alun, sesuai spesifikasi. Untuk bata individual ini, saya menyerahkannya pada Penata Gaya Agung, karena ini menyangkut mikro-tipografi..."

"Ini bukan mikro-tipografi, ini `margin-bottom` dasar!" Enki-Tag hampir berteriak, frustrasinya memuncak. "Dan sepertinya ada gaya lain yang menimpanya! Mungkin dari `user-agent-stylesheet` bawaan Dewa Anu sendiri!"

## ## Spesifisitas, Warisan, dan Campur Tangan Ilahi

Hari berganti sore. Masalah `margin-bottom` belum terpecahkan. Enki-Tag telah mencoba segalanya: menaikkan spesifisitas selektornya (`body.zigguratum main#pusat-kota section#kuil-agung.lokasi-utama ul.dinding-timur > li.bata-suci.warna-tanah.tekstur-kasar[data-urutan='ganjil']:nth-child(odd)`), menambahkan `!important` pada level `class` (tindakan yang ia sesali seketika karena menyebabkan bata di sebelahnya jadi memiliki `margin-top` yang berlebihan), bahkan mencoba mereset semua gaya dengan `all: unset;` pada level `ul.dinding-timur` yang hampir menyebabkan seluruh dinding runtuh secara visual (untungnya, para pekerja sigap menahan strukturnya).

Ia duduk termenung di depan sebuah loh besar yang berfungsi sebagai *debug console*, menampilkan riwayat penerapan gaya pada `li.bata-suci` nomor 1138. Di situ terlihat jelas:
1.  `reset.skk`: `margin: 0;` (Spesifisitas: 0,0,1)
2.  `typography.skk`: `line-height: 1.6;` (Spesifisitas: 0,1,0 - untuk elemen `li`)
3.  `layout-kuil.skk`: `display: block;` (Spesifisitas: 0,1,1 - untuk `.bata-suci`)
4.  `gaya-utama.skk`: `margin-bottom: 1em;` (Selektor Enki-Tag, Spesifisitas tinggi: 1,3,4)
5.  **Gaya Inline Misterius:** `margin-bottom: 0 !important;` (Sumber: Tidak Diketahui/Ilahi?)

"Ah, ini dia!" seru Enki-Tag. Ada gaya *inline* dengan `!important` yang menimpa `margin-bottom`-nya. Siapa pelakunya? Tentu saja, Ishtar-Inline. Pasti sang dewi iseng menyentuh bata itu saat terbang melintas pagi tadi.

Masalahnya, bagaimana cara menimpa gaya *inline* yang sudah menggunakan `!important`? Menurut kitab suci per-SKK-an, hanya ada satu cara: menggunakan `!important` lain pada selektor dengan spesifisitas yang sama atau lebih tinggi di *stylesheet* eksternal, atau... menggunakan *inline style* lagi dengan `!important`. Tapi menambahkan gaya *inline* lagi hanya akan memperburuk kekacauan dan menyulitkan pemeliharaan di masa depan.

Enki-Tag memandang ke langit, seolah mencari jawaban dari para dewa (selain Ishtar-Inline, tentunya). Di singgasananya yang terbuat dari loh-loh tanah liat bekas revisi desain, ia menyimpan sebuah artefak langka: sebuah stilus perunggu kecil dengan ukiran simbol petir rangkap tiga. Ini adalah Stilus `!!IMPORTANT` Tertinggi, sebuah alat legendaris yang konon bisa menuliskan aturan SKK yang bahkan para dewa pun harus patuhi. Menggunakannya sama saja dengan menantang tatanan kosmik... atau setidaknya menyebabkan *browser compatibility issues* yang parah antar peramal cuaca.

Ia belum pernah menggunakannya. Resikonya terlalu besar. Legenda mengatakan penggunaan terakhir Stilus `!!IMPORTANT` Tertinggi menyebabkan Sungai Efrat tiba-tiba menerapkan `float: right;`, membanjiri separuh kota Babilon di hilir.

Sementara itu, di sudut lain kota, Marduk-Margin sedang pusing tujuh keliling mengatur tata letak pasar. Para pedagang terus memindahkan lapak mereka seenaknya, mengacaukan sistem `display: grid;` yang telah ia rancang dengan susah payah.
"Tidak, tidak! Lapak kurma ini seharusnya ada di `grid-column: 3 / span 2;` dan `grid-row: 2;`! Kenapa sekarang jadi `position: absolute; top: 5px; left: 10px;` relatif terhadap gerobak domba itu?!" keluhnya sambil mengukur jarak antar lapak dengan tali tambang berskala `rem`.
Seorang pedagang rempah-rempah menyahut, "Maaf, Tuan Margin. Tapi Dewi Ishtar-Inline tadi lewat, katanya lapak saya kurang *pop*. Jadi beliau menyarankan saya pakai `box-shadow: 5px 10px 15px #888888;` dan sedikit `transform: rotate(3deg);`. Keren kan?"
Marduk-Margin hanya bisa menepuk jidatnya. `transform` akan mengacaukan *flow* dokumen... eh, maksudnya *flow* pasar!

## ## Strategi Spesifisitas Melawan Kekacauan Ilahi

Kembali ke Kuil Agung, Enki-Tag memutuskan untuk tidak menggunakan Stilus `!!IMPORTANT` Tertinggi. Ia adalah seorang profesional. Ada cara yang lebih elegan, meskipun lebih rumit. Ia harus mengalahkan gaya *inline* `!important` dengan meningkatkan spesifisitas selektornya di *stylesheet* eksternal, *dan* menambahkan `!important` di sana.

Ia mengambil loh tanah liat baru yang masih basah, siap menulis aturan baru. Ia perlu selektor yang sangat, sangat spesifik, yang menargetkan bata itu dengan presisi absolut.

Bagaimana jika...?

Ia mulai menulis dengan hati-hati:
`html body#zigguratum-prime.layout-terstruktur main.pusat-kota > section#kuil-agung[data-status='konstruksi'] > ul.dinding-timur.sisi-ritual > li.bata-suci.warna-tanah.tekstur-kasar[data-urutan='1138'][data-diberkati-enki='true']:nth-child(odd):hover {`
` margin-bottom: 1em !important; /* Mengalahkan Ishtar-Inline, semoga Anu mengampuni */`
`}`

Spesifisitasnya kini melampaui imajinasi: satu ID (`#zigguratum-prime`), beberapa atribut (`[data-status]`, `[data-urutan]`, `[data-diberkati-enki]`), banyak kelas, beberapa elemen, satu pseudo-kelas (`:nth-child`), dan bahkan satu pseudo-kelas interaksi (`:hover`, meskipun ini agak berlebihan, tapi ia ingin memastikan). Ia menambahkan atribut `data-diberkati-enki='true'` secara manual ke bata spesifik itu menggunakan pahat kecil. Dan tentu saja, `!important`.

Ia menyerahkan loh berisi aturan baru itu kepada kurir untuk segera diumumkan dan diterapkan oleh para pekerja (yang bertindak sebagai *rendering engine*). Ia menunggu dengan cemas. Beberapa saat kemudian, terdengar sorakan dari arah dinding timur. Mandor berteriak, "Berhasil, Penata Gaya Agung! Batanya sekarang punya `margin-bottom`! Sedikit bergoyang saat disentuh (`:hover`?), tapi jaraknya pas!"

Enki-Tag tersenyum tipis. Kemenangan kecil dalam perang abadi melawan kekacauan gaya. Tentu saja, sekarang ia harus ingat untuk menghapus pseudo-kelas `:hover` itu nanti, atau bata itu akan terus 'bergoyang' setiap kali ada burung merpati hinggap di dekatnya. Dan ia juga menciptakan preseden berbahaya dengan atribut `data-diberkati-enki`. Apa yang terjadi jika Raja meminta semua batu bata di istananya diberi atribut `data-disukai-gilgamesh`? Spesifisitas akan menjadi mimpi buruk.

## ## Festival Hampir Sempurna dan Refleksi Cascading

Persiapan Festival Tahun Baru semakin intensif. Raja Gilgamesh-Grid terus datang dengan ide-ide baru. "Bagaimana kalau kita buat tulisan 'Selamat Tahun Baru' di gerbang utama pakai `font-family: 'Cuneiform Impact', sans-serif;` dan `text-shadow: 2px 2px 4px #000000;`?"

Enki-Tag dengan sabar menjelaskan bahwa *font* 'Cuneiform Impact' belum ditemukan dan `text-shadow` pada ukiran batu memerlukan keterampilan pemahat bayangan yang sangat langka. Ia menawarkan alternatif menggunakan mozaik berwarna cerah dengan `letter-spacing: 0.1em;` untuk keterbacaan maksimal.

Ishtar-Inline juga tidak tinggal diam. Pada malam sebelum festival, ia 'memperbaiki' altar utama dengan menambahkan `background-image: url('nebula-ungu-berkilauan.gif');` (entah bagaimana ia mendapatkan format .gif di era Mesopotamia) dan `animation: pulse 1s infinite;`. Untungnya, Enki-Tag sudah mengantisipasi hal ini. Ia telah menyiapkan aturan dengan spesifisitas tinggi yang menargetkan altar:
`#kuil-agung > .ruang-utama > #altar-pengorbanan[data-fungsi='sakral'] {`
` background-image: none !important;`
` background-color: var(--warna-batu-suci-murni); /* Menggunakan variabel SKK kustom */`
` border: 1px solid var(--warna-emas-tenang);`
`}`
Aturan ini berhasil menimpa efek `pulse` dan latar belakang nebula yang mencolok itu, mengembalikan tampilan altar yang khusyuk dan sesuai tema (`var(--warna-batu-suci-murni)` tentu saja `#F5F5DC`, warna *beige* klasik).

Festival pun tiba. Kota Zigguratum tampak megah, meskipun tidak sempurna. Ada beberapa elemen yang sedikit keluar dari *grid* di pasar karena intervensi `transform` dari Ishtar-Inline. Salah satu spanduk di jalan utama memiliki `line-height` yang agak terlalu besar, membuat baris teksnya terlihat renggang. Dan bata nomor 1138 masih sedikit bergoyang jika ada angin kencang (`:hover` yang belum dihapus). Tapi secara keseluruhan, SKK yang dirancang Enki-Tag berhasil menciptakan harmoni visual yang mengesankan. Raja Gilgamesh-Grid tampak puas, meskipun ia masih bergumam tentang efek *parallax* yang tidak terwujud.

Malam itu, di bawah langit berbintang yang tampak seperti `background: url('starry-night.png') no-repeat center center fixed; -webkit-background-size: cover;`, Enki-Tag duduk di puncak ziggurat, memandang kotanya. Ia memegang loh tanah liat baru, mulai menulis dasar-dasar dari apa yang kelak dikenal sebagai "Praktik Terbaik Penataan Gaya Mesopotamia V.1.0". Ia menulis tentang pentingnya struktur HTML (Hierarki Tanah Liat Mesopotamian) yang semantik, bahaya gaya *inline*, strategi manajemen spesifisitas, dan mimpi tentang masa depan di mana mungkin ada *framework* atau *preprocessor* untuk mempermudah pekerjaannya.

Ia tahu perjuangan ini takkan pernah berakhir. Selalu akan ada klien dengan permintaan aneh, dewa-dewi iseng yang menambahkan `!important` seenaknya, dan *bug* warisan dari era sebelumnya. Tapi setidaknya, untuk malam ini, `margin` sudah benar, `padding` terkendali, dan *cascade* mengalir dengan relatif damai di Kota Zigguratum. Ia menutup matanya, membayangkan sebuah dunia di mana CSS... eh, SKK... selalu bekerja persis seperti yang diharapkan. Sebuah utopia yang absurd, tentu saja.

---
**Illustration:** "An ancient Mesopotamian scribe (Enki-Tag) looking stressed, sitting before a large clay tablet displaying cuneiform code resembling CSS selectors (`#ziggurat > .brick[type='mud']`). He's pointing a stylus angrily at a specific line highlighted in red. Around him, stone workers are literally trying to apply a `border-radius` to a giant stone brick with hammers and chisels, while a ghostly, shimmering figure (Ishtar-Inline) mischievously paints a garish purple nebula pattern directly onto a temple wall behind them using glowing finger paint, overriding the scribe's carefully planned beige color scheme."