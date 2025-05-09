# Tembok Yang Menolak Di-Render

## Bab Satu: Di Mana Konsep Div Bertemu Batu Bata

Barnaby "Flexbox" Fiddlesticks menatap tembok belakang Kantor Pos Lama Kelurahan Mekar Jaya dengan intensitas yang biasanya hanya diperuntukkan bagi kode CSS yang menolak bekerja sama di Internet Explorer 6. Tembok itu, sejujurnya, adalah sebuah mahakarya arsitektur dalam kategori "dibangun karena ada sisa semen". Warnanya adalah campuran antara lumut putus asa dan debu yang menyerah pada takdir. Tugas Barnaby, sebagai Kepala Sub-Bagian Estetika Visual Terapan di Departemen Tata Warna dan Penyelarasan Visual Perkotaan (DTWPV) yang baru dibentuk (dan kemungkinan besar akan dibubarkan bulan depan), adalah membuatnya… *selaras*.

"Lihat, Pak Guntur," kata Barnaby, mengacungkan spidol biru langit dengan gagang ergonomis yang mencurigakan. "Ini bukan sekadar mewarnai. Ini adalah implementasi *struktur*. Tembok ini adalah `<body>` kita. Setiap bata adalah potensi `<span>` atau `<div>`, tergantung pada fungsi semantiknya."

Pak Guntur, seorang pria yang telah mengabdi pada cat tembok dan kuas rol selama tiga dekade lebih lama dari usia Barnaby, mengunyah permen karet rasa mint dengan ritme glasial. "Jadi… saya warnai biru di sini?" tanyanya, menunjuk area yang secara teknis adalah bagian dari apa yang Barnaby sebut sebagai `<footer>` imajiner tembok itu.

"Bukan!" sergah Barnaby, hampir menjatuhkan spidol hijaunya (#2ECC71, untuk elemen `aside`, tentu saja). "Itu melanggar *box model*! Anda tidak bisa seenaknya memberi warna latar pada `<footer>` tanpa mendefinisikan `padding` dan `margin`-nya dulu! Bagaimana dengan *whitespace*? Bagaimana dengan *negative space*? Pikirkan *user experience* pejalan kaki yang lewat!"

Pak Guntur menghela napas. "Pengalaman saya, pejalan kaki lebih peduli kalau temboknya tidak roboh menimpa mereka, Mas Barnaby. Soal warna… asal tidak luntur kena hujan saja sudah bagus."

Narator cerita ini, yang kebetulan sedang bersandar di gerobak siomay tak jauh dari sana sambil mencoba memahami mengapa ada orang yang begitu bersemangat tentang tembok kusam, harus mengakui bahwa Pak Guntur ada benarnya. Namun, narator juga diam-diam terhibur oleh semangat Barnaby. Ada sesuatu yang heroik sekaligus menyedihkan melihat seseorang mencoba menerapkan `border-radius: 10px;` pada sudut pot bunga menggunakan spidol permanen.

Barnaby mengeluarkan gulungan kertas besar yang terlihat seperti cetak biru arsitek, tetapi penuh dengan anotasi seperti `class="bata-utama"`, `id="retakan-strategis"`, dan `z-index: -1;` (untuk lumut yang membandel). "Kita akan menggunakan sistem grid," gumamnya lebih pada dirinya sendiri. "Mungkin *Flexbox* untuk bagian atas, lebih responsif terhadap angin. Bagian bawah… mungkin *Grid Layout* klasik. Ya, ya, ini akan revolusioner."

Agnes Pica, Kepala DTWPV yang agung dan selalu membawa aura formulir rangkap tiga yang belum diisi, tiba-tiba muncul entah dari mana, seperti pop-up iklan yang tidak bisa ditutup. "Fiddlesticks! Bagaimana progres Proyek Percontohan Penataan Ulang Estetika Visual Tembok Belakang Kantor Pos Lama Menggunakan Teknologi Spidol Warna Berbasis Atribut, nomor referensi: DTWPV/PROJ/001-Rev.B?" tanyanya dengan suara yang bisa membekukan kopi panas dalam radius lima meter.

"Sedang dalam tahap *wireframing* struktur DOM fisik, Bu Pica," jawab Barnaby, berusaha terdengar profesional sambil menyembunyikan spidol merah muda terang (#FF00FF) di belakang punggungnya. Spidol itu punya reputasi buruk di kantor. Gosipnya, tintanya tidak stabil dan cenderung mengabaikan *hex code* yang tertera. Barnaby menyimpannya hanya untuk keadaan darurat absolut, seperti ketika perlu menandai sesuatu sebagai `!important`.

"Bagus. Pastikan semua *stakeholder* (dalam hal ini, Pak Guntur dan tembok itu sendiri) selaras dengan *brand guideline* kelurahan. Saya tunggu laporannya di meja saya sebelum jam makan siang. Rangkap tiga, font Arial 11pt, margin standar," kata Bu Pica, lalu menghilang secepat kemunculannya, meninggalkan jejak samar aroma kertas karbon.

Pak Guntur menatap Barnaby. Barnaby menatap tembok. Tembok itu menatap balik dengan tatapan kosong dan berbata-bata. Ini akan menjadi hari yang panjang.

## Bab Dua: Ketika Warna Menolak Patuh dan !important Menjadi Masalah

Beberapa jam kemudian, situasi mulai terlihat… aneh. Bukan aneh seperti melihat kucing mencoba membayar pajak, tapi lebih ke aneh subtil yang membuat bulu kuduk berdiri tanpa alasan jelas.

Pak Guntur, dengan kepatuhan seorang martir, sedang mencoba mewarnai sebuah area yang didefinisikan Barnaby sebagai `div class="panel-selamat-datang"`. Dia menggunakan spidol kuning cerah (#F1C40F). Namun, warna yang keluar dari ujung spidol itu lebih mirip kuning telur busuk yang malu-malu kucing.

"Mas Barnaby," panggil Pak Guntur pelan. "Ini spidolnya kayaknya lagi nggak enak badan."

Barnaby, yang sedang sibuk mengukur `line-height` antar lumut dengan penggaris laser mini, bergegas mendekat. Dia merebut spidol kuning itu dan memeriksanya. "Tidak mungkin! Ini *verified hex code*! Stabil! Mungkin… mungkin temboknya?" Dia menempelkan stetoskop mainan ke permukaan bata. "Struktur DOM-nya tampak normal… tidak ada *malformed tags*…"

Lebih buruk lagi, di bagian lain tembok, spidol biru langit (#3498DB) yang digunakan untuk `header` mulai 'berdarah' ke bawah, mengabaikan `border-bottom: 2px solid #000;` yang telah digariskan Barnaby dengan susah payah menggunakan spidol hitam legam. Warna biru itu merembes turun seperti air mata kesedihan seorang desainer grafis yang dipaksa menggunakan Comic Sans.

"Ini *bleeding*! Ini pelanggaran batas *container*!" pekik Barnaby. "Siapa yang mengatur `overflow: visible;` pada elemen ini? Pak Guntur, apakah Anda diam-diam menambahkan *inline style*?"

Pak Guntur hanya mengangkat bahu. "Saya cuma ngewarnain, Mas. Kalau tintanya mau jalan-jalan sendiri, itu urusan dia sama tembok."

Puncak kekacauan terjadi ketika Barnaby, dalam upaya putus asa untuk membuat sebuah aksen visual yang 'menonjol', memutuskan untuk menggunakan spidol merah muda terkutuk itu, #FF00FF. Dia perlu menandai sebuah retakan kecil sebagai fitur desain yang disengaja (`id="retakan-artistik"`). Dia menggoreskan spidol itu dengan hati-hati.

Alih-alih merah muda terang yang memekakkan mata, yang keluar adalah warna… krem. Krem pucat yang membosankan. Warna yang biasanya ditemukan pada formulir pajak atau dinding ruang tunggu dokter gigi.

"TIDAK!" raung Barnaby, jatuh berlutut di depan tembok. "Ini… ini `!important` terburuk yang pernah terjadi! Bagaimana bisa #FF00FF me-render sebagai… sebagai… *beige*?! Ini pengkhianatan terhadap standar web! Ini anarki visual!"

Narator, yang kini sudah pindah ke warung kopi sebelah, menyesap kopinya sambil berpikir bahwa mungkin spidol itu hanya kehabisan tinta pink dan sisa-sisa pigmen lain tercampur. Tapi penjelasan itu terlalu sederhana, terlalu… non-absurd. Jelas ada kekuatan gelap CSS yang sedang bermain di sini. Mungkin cache temboknya perlu dibersihkan? Atau mungkin ada *stylesheet* eksternal tak terlihat yang meng-override semua aturan lokal?

Di tengah kepanikannya, Barnaby melihat sesuatu yang terlewatkan. Di badan spidol #FF00FF itu, tercetak tulisan kecil di bawah kode warnanya: "Edisi Lama. Deprecated - Use with Caution." Tulisan yang sama yang, narator harus akui dengan sedikit rasa bersalah, sempat dilihatnya sekilas ketika Barnaby pertama kali mengeluarkan koleksi spidolnya pagi itu, tapi dianggap tidak lebih penting dari tanggal kedaluwarsa pada sebungkus biskuit.

"Deprecated…" bisik Barnaby. "Tentu saja! Ini pasti konflik versi! Tembok ini mungkin hanya mendukung *Legacy Color Schemas*!"

Pak Guntur, yang sejak tadi sibuk membersihkan ujung spidolnya yang lain dengan lap, mendongak. "Oh, yang pink itu ya? Tadi pagi saya lihat warnanya agak pudar, jadi saya kocok-kocok sedikit biar tintanya turun. Keras banget ngocoknya," katanya datar.

Barnaby menatap Pak Guntur dengan horor. "Anda… Anda mengocok spidol *deprecated*? Itu bisa merusak integritas *hex code*-nya! Itu sama saja dengan melakukan `git push --force` pada *master branch*!"

Pak Guntur hanya mengangkat bahu lagi, sebuah gerakan yang mulai dikuasainya dengan sempurna. "Saya kira biar warnanya keluar, Mas."

## Bab Tiga: Solusi Plastik dan Laporan Rangkap Tiga

Kenyataan menghantam Barnaby seperti tag `<div>` yang tidak ditutup: masalahnya bukanlah pada tembok, bukan pada CSS imajinernya, tapi pada intervensi analog Pak Guntur terhadap sebuah artefak digital-wannabe yang rapuh. Spidol #FF00FF yang 'dikocok' itu kini menjadi variabel tak terduga dalam persamaan estetika visualnya.

Sementara Barnaby meratapi nasib dunia desain yang kini tercemar oleh tangan-tangan analog yang serampangan, Bu Pica kembali muncul, kali ini membawa formulir baru yang lebih tebal: Formulir PWTT-7B: Laporan Insiden Pewarnaan Tak Terduga.

"Fiddlesticks! Saya dengar ada anomali kromatik?" tanya Bu Pica, alisnya terangkat sepersekian milimeter, sebuah ekspresi yang dalam bahasa birokrasi setara dengan kepanikan massal. "Apakah ini akan mempengaruhi target KPI kuartal ini?"

Barnaby menarik napas dalam-dalam. Dia adalah seorang profesional. Dia adalah Kepala Sub-Bagian. Dia harus menemukan solusi, seaneh apa pun itu. Pikirannya berputar, mencari analogi CSS untuk situasi kacau ini. Bagaimana cara mengisolasi elemen yang rusak tanpa harus menulis ulang seluruh *stylesheet*?

Dan kemudian, ilham datang. Seperti petir di siang bolong, atau lebih tepatnya, seperti properti CSS yang jarang digunakan tapi sangat berguna dalam keadaan darurat.

"Bu Pica," kata Barnaby, berdiri tegak dengan keyakinan baru. "Masalahnya terkendali. Kami hanya perlu menerapkan… *containment strategy*."

"Strategi penahanan?" Bu Pica tampak tertarik. "Apakah itu memerlukan formulir tambahan?"

"Mungkin Formulir CP-01: Aplikasi Strategi Penahanan Visual," improvisasi Barnaby. "Intinya, kita akan membungkus seluruh area yang terpengaruh—seluruh tembok, untuk amannya—dengan sebuah *parent container* transparan. Lalu kita terapkan `overflow: hidden;`."

Pak Guntur dan Bu Pica menatapnya bingung. "Maksudnya?" tanya Pak Guntur.

"Maksud saya," jelas Barnaby, matanya berbinar gila, "kita bungkus tembok ini pakai plastik bening raksasa! Dengan begitu, warna yang berdarah atau warna yang salah render akan tetap *terlihat* benar dari luar, tapi secara teknis 'terpotong' dan tidak menyebar ke mana-mana!"

Ada keheningan sejenak, hanya dipecah oleh suara dengungan samar dari tiang listrik di dekatnya dan desahan pasrah dari narator.

Bu Pica mengetuk-ngetukkan jarinya di Formulir PWTT-7B. "Membungkus tembok dengan plastik… Apakah itu sesuai dengan anggaran?"

"Jauh lebih murah daripada mencoba men-debug spidol *deprecated* atau mengecat ulang seluruh tembok, Bu!" argumen Barnaby. "Ini solusi cepat, efisien, dan yang terpenting, masalahnya jadi *terisolasi*!"

Kata 'terisolasi' tampaknya bergema baik di telinga birokratis Bu Pica. "Baiklah, Fiddlesticks. Laksanakan. Tapi saya mau laporan lengkap tentang 'Strategi Penahanan Overflow' ini di meja saya besok pagi. Rangkap tiga, tentu saja. Lampirkan sampel plastik yang digunakan."

Maka, sore itu dihabiskan dengan pemandangan yang lebih absurd dari biasanya: Barnaby Fiddlesticks, dengan bantuan Pak Guntur yang tampak pasrah, membentangkan lembaran plastik bening raksasa menutupi seluruh permukaan Tembok Belakang Kantor Pos Lama. Dari kejauhan, tembok itu kini tampak berkilauan aneh di bawah sinar matahari sore, warna-warni anehnya terperangkap di balik lapisan transparan seperti spesimen dalam toples laboratorium gila.

Barnaby berdiri mundur, mengagumi karyanya. "Sempurna," gumamnya. "`overflow: hidden;` berhasil diterapkan. Estetika visual telah diselamatkan."

Pak Guntur hanya menggelengkan kepala, mengeluarkan spidol biru standar dari sakunya, dan berjalan menuju pagar kayu di sebelahnya yang juga membutuhkan sedikit pewarnaan. Kali ini, dia memastikan spidol itu bukan edisi *deprecated* dan menahan diri untuk tidak mengocoknya terlalu keras. Beberapa hal, bahkan di dunia yang penuh dengan CSS imajiner dan spidol pemberontak, sebaiknya dibiarkan sederhana.

Narator pun beranjak pergi, berpikir bahwa mungkin ada baiknya menulis cerita tentang ini. Siapa tahu, mungkin bisa dijadikan laporan insiden rangkap tiga.

---
**Illustration:** "A slightly surreal, cartoonish scene. Barnaby 'Flexbox' Fiddlesticks, a man in overly neat clothes, triumphantly gestures at an old, dull brick wall now entirely wrapped in shimmering transparent plastic sheeting. Beneath the plastic, chaotic splotches of wrongly colored marker ink (bleeding blue, sickly yellow, dull beige instead of bright pink) are visible but contained. Pak Guntur, an older, weary-looking workman, shrugs beside him, holding a normal marker. In the background, the stern Agnes Pica inspects the plastic wrap suspiciously while holding a thick stack of official forms. The overall mood is bureaucratic absurdity meets failed artistic endeavor."