# Riwayat Ganjil Sebuah Biskuit dan Deklarasi Gaya Mengambang

Pak Tejo, seorang mantan *web developer* yang kini beralih profesi menjadi penjaga warung kelontong sederhana di kota kecil Ronggeng Roti, mendapati hidupnya kini lebih banyak berkutat dengan tumpukan biskuit marie, wafer cokelat, dan keripik singkong daripada dengan tag `< div >` atau properti `float`. Namun, sisa-sisa kode dan logika pemrograman masih sering berkelebat di benaknya, terutama saat menata barang dagangan agar tampak rapi—sebuah kebiasaan yang sulit hilang. Ronggeng Roti sendiri adalah tempat yang aneh; udaranya kadang terasa berdengung samar, dan konon, tepung terigu lokalnya memiliki properti misterius yang membuat roti dan kue kadang berperilaku di luar nalar.

## Bab Satu: Insiden Properti `float` yang Tak Terduga

Suatu sore yang gerah, ketika lalat-lalat berdansa malas di udara dan aroma kopi tubruk dari warung sebelah menyelinap masuk, Pak Tejo sedang menata ulang kaleng-kaleng biskuit Khong Guan edisi lawas (yang isinya, tentu saja, rengginang). Ia bergumam kesal, lebih kepada dirinya sendiri, tentang betapa susahnya membuat tatanan kaleng itu presisi tanpa ada yang menjorok keluar jalur. "Harusnya ini `display: block;` saja, biar rapi ke bawah," keluhnya pelan. Lalu, saat meraih sebungkus biskuit kelapa favoritnya, tangannya terpeleset. Biskuit itu melayang jatuh.

Dalam sepersekian detik kepanikan melihat potensi remah-remah di lantai yang baru disapu, otaknya yang masih terkalibrasi kode berseru dalam hati, "Aduh! `float: left !important;` biar tidak ke tengah!"

Anehnya, biskuit kelapa itu, yang seharusnya jatuh lurus ke bawah mengikuti hukum gravitasi yang berlaku universal (atau setidaknya berlaku di sebagian besar wilayah Ronggeng Roti), tiba-tiba sedikit melayang ke kiri, seolah menanggapi perintah tak terlihat itu, sebelum akhirnya mendarat dengan bunyi 'tuk' pelan di dekat kaki kiri Pak Tejo.

Pak Tejo terdiam. Matanya memicing. Ia mengambil biskuit itu, memeriksanya dari segala sisi. Tak ada benang, tak ada angin aneh. Hanya biskuit kelapa biasa, mungkin sedikit lebih pipih di sisi kiri akibat pendaratan darurat yang terinspirasi CSS. "Mustahil," gumamnya. Ia meletakkan biskuit itu di meja, lalu mengambil biskuit lain, jenis wafer stik cokelat.

Ia memegangnya erat, lalu dengan suara berbisik ragu, mencoba, "`text-align: center;`"

Tidak terjadi apa-apa. Wafer itu tetap diam di tangannya. Tentu saja, pikirnya. Itu kan properti untuk teks. Ia merasa konyol.

"Mungkin... `margin-left: 20px;`?" bisiknya lagi, sedikit lebih keras.

Wafer stik itu bergeser sekitar dua sentimeter ke kiri di telapak tangannya. Sangat pelan, hampir tak kentara, tapi pasti bergerak. Pak Tejo merasakan bulu kuduknya berdiri. Ia menatap wafer itu, lalu ke sekeliling warungnya yang remang-remang. Dengungan samar khas Ronggeng Roti terasa sedikit lebih kuat hari ini. Tepung terigu lokal? Atau hanya imajinasinya yang terlalu lama terpapar layar monitor?

## Bab Dua: Eksperimen Awal dan Keajaiban `padding`

Hari-hari berikutnya, warung Pak Tejo menjadi laboratorium rahasia. Di sela-sela melayani pembeli atau menghitung kembalian, ia akan mengambil sebiji biskuit—kadang biskuit marie, kadang gabin isi tape—dan membisikkan perintah-perintah CSS padanya. Hasilnya bervariasi dan seringkali absurd.

Ketika ia mencoba "`color: blue;`" pada biskuit marie, biskuit itu tidak berubah biru total, melainkan memunculkan semburat kebiruan samar di permukaannya, seperti malu-malu. Mencoba "`font-weight: bold;`" tidak berpengaruh sama sekali, yang masuk akal karena biskuit tidak punya font. Namun, saat ia iseng mencoba "`padding: 5px;`" pada sebiji biskuit kancing kecil, biskuit itu tampak sedikit... mengembang. Tidak pecah, hanya saja dimensinya membesar beberapa milimeter ke segala arah, membuatnya terlihat lebih gempal dan empuk.

"Luar biasa," bisik Pak Tejo, matanya berbinar. "Ini bisa merevolusi industri biskuit!"

Mas Bejo, kurir langganan yang biasa mengantar pasokan minuman botol, suatu hari memergoki Pak Tejo sedang serius menatap deretan biskuit malkist abon di etalase sambil bergumam, "`display: flex; justify-content: space-between; align-items: center;`"

Sebelum Mas Bejo sempat bertanya Pak Tejo sedang melakukan apa, deretan biskuit malkist itu tiba-tiba bergeser sendiri. Yang tadinya agak berantakan, kini tersusun rapi dengan jarak yang sama persis di antara setiap biskuit, dan semuanya berada tepat di tengah-tengah rak kaca.

"Wah, Pak," kata Mas Bejo, matanya melebar. "Itu... biskuitnya bisa gerak sendiri?"

Pak Tejo terbatuk kecil, buru-buru merapikan kacamata. "Oh, ini? Tadi... tadi ada getaran kecil, Mas. Biasa, Ronggeng Roti kadang suka begitu." Ia mencoba terdengar sesantai mungkin.

Mas Bejo mengangguk-angguk, tapi tatapannya masih penuh kebingungan. "Getaran kok bisa bikin rapi gitu ya, Pak? Biasanya malah bikin berantakan."

Sejak saat itu, Pak Tejo menjadi lebih berhati-hati. Ia hanya melakukan eksperimennya saat warung sedang sepi atau di gudang belakang yang penuh tumpukan kardus mi instan. Ia mulai mencatat temuannya dalam buku catatan kecil bersampul batik, yang ia beri judul "Studi Kasus Interaksi Cascading Style Sheets dengan Produk Roti Kering di Lingkungan Ronggeng Roti".

Salah satu penemuan favoritnya adalah efek `border-radius: 50%;`. Ketika diaplikasikan pada biskuit berbentuk persegi, seperti biskuit regal, biskuit itu tidak langsung menjadi bulat sempurna, melainkan sudut-sudutnya melunak secara perlahan, menjadi agak membulat seperti kerikil sungai yang terkikis waktu. Teksturnya pun jadi sedikit lebih kenyal di bagian pinggir. "Menarik," catatnya. "Perubahan bentuk mempengaruhi struktur molekuler... atau setidaknya rasa renyahnya."

## Bab Tiga: Persaingan Warung dan Properti `transform` yang Berlebihan

Di seberang jalan dari warung Pak Tejo, berdiri Warung Sembako Mekar Jaya milik Bu Sulis. Bu Sulis adalah personifikasi kerapian dan keteraturan. Etalase warungnya selalu kinclong, barang dagangan tersusun dengan presisi geometris yang membuat penggaris pun merasa minder. Terutama tatanan biskuitnya. Piramida biskuit kaleng, barisan wafer yang lurus sempurna, tumpukan roti gabin yang membentuk pola spiral rumit. Bu Sulis adalah ratu tatanan manual.

Secara alami, ada sedikit persaingan—meski lebih banyak di benak Pak Tejo—antara kedua warung ini. Pak Tejo, yang dulunya terbiasa membuat *layout* web yang responsif dan dinamis, merasa tertantang oleh kerapian statis Bu Sulis. Kini, dengan kekuatan baru CSS Biskuit di tangannya, ia merasa memiliki keunggulan.

Ia mulai "mendesain" etalase biskuitnya. Deretan biskuit marie dibuat melengkung anggun (`border-top-left-radius: 20px; border-top-right-radius: 20px;`). Tumpukan wafer diberi efek bayangan halus (`box-shadow: 2px 2px 5px rgba(0,0,0,0.3);`). Ia bahkan mencoba animasi sederhana.

"`animation: pulse 2s infinite;`" bisiknya pada sebungkus Biskuit Selamat ukuran jumbo.

Biskuit dalam kemasan itu mulai berdenyut samar, kemasannya sedikit mengembang dan mengempis secara ritmis. Terlihat agak aneh, tapi jelas menarik perhatian. Beberapa anak kecil yang lewat sampai berhenti dan menunjuk-nunjuk.

Bu Sulis, dari seberang jalan, memperhatikan perubahan di warung Pak Tejo dengan kening berkerut. Tatanan biskuit Pak Tejo yang biasanya biasa saja kini terlihat... dinamis. Agak mencengangkan, tapi juga sedikit mengganggu keteraturan alam semesta versinya.

"Tejo itu pakai apa ya?" gumam Bu Sulis pada kucing belangnya yang sedang tidur di atas karung beras. "Kemarin biskuit marienya melengkung sendiri. Hari ini wafernya ada bayangannya. Jangan-jangan dia pakai... penglaris model baru?"

Pak Tejo, di sisi lain, semakin berani. Ia mencoba properti `transform`. "`transform: rotate(15deg) scale(1.1);`" bisiknya pada kaleng Khong Guan (yang isinya masih rengginang). Kaleng itu sedikit miring dan tampak membesar, memberikan ilusi optik yang ganjil.

Namun, eksperimen paling berisiko melibatkan Biskuit Tujuh Lapis Keberuntungan. Ini adalah biskuit lokal khas Ronggeng Roti, terkenal karena rasanya yang enak tapi strukturnya sangat rapuh dan mudah hancur. Konon, jika bisa memakannya tanpa membuatnya remuk sama sekali, keberuntungan akan datang. Pak Tejo punya sebungkus di etalasenya, lebih sebagai pajangan daripada untuk dijual.

Suatu hari, iseng karena bosan, ia menatap biskuit rapuh itu dan bergumam, "`biscuit-align: wobble;`" Sebuah properti fiktif yang ia ciptakan sendiri dalam benaknya, hanya untuk bersenang-senang. Anehnya, biskuit di dalam kemasan itu tampak sedikit bergetar, seolah tidak stabil. Pak Tejo tertawa kecil, menganggapnya kebetulan, lalu melupakannya. Sebuah kelalaian kecil dengan konsekuensi yang tak terduga.

## Bab Empat: Puncak Persaingan di Festival Jajanan Ronggeng Roti

Setiap tahun, Ronggeng Roti mengadakan Festival Jajanan Rakyat, sebuah acara meriah di alun-alun kota tempat para pedagang makanan memamerkan produk terbaik mereka. Salah satu acara puncaknya adalah Lomba Menata Jajanan Terindah. Bu Sulis adalah juara bertahan selama lima tahun berturut-turut, biasanya dengan kreasi menara biskuit atau mozaik kerupuk yang memukau.

Tahun ini, Bu Sulis, yang semakin curiga dengan metode Pak Tejo, secara terbuka menantangnya di depan Pak Lurah dan beberapa warga yang sedang berkerumun di warungnya. "Pak Tejo," katanya dengan nada manis namun tajam, "tahun ini ikut lomba menata jajanan ya? Saya lihat tatanan biskuit di warung Bapak sekarang kreatif sekali. Kita lihat siapa yang paling rapi dan indah di festival nanti."

Pak Tejo, didorong oleh egonya yang terusik dan keyakinan barunya pada kekuatan CSS Biskuit, menerima tantangan itu dengan anggukan mantap. "Tentu, Bu Sulis. Dengan senang hati."

Hari festival tiba. Alun-alun ramai oleh pengunjung dan aroma aneka makanan. Di area lomba, meja-meja panjang disiapkan. Bu Sulis datang dengan tim kecil asistennya, membawa kotak-kotak berisi biskuit pilihan dan peralatan tata-menata manualnya: penggaris, pinset, lem makanan.

Pak Tejo datang sendirian, hanya membawa tas berisi aneka biskuit favoritnya, termasuk sebungkus Biskuit Tujuh Lapis Keberuntungan yang bergetar samar, dan buku catatan kecil bersampul batiknya. Ia merasa percaya diri. Ia sudah menyiapkan serangkaian perintah CSS yang kompleks di kepalanya.

Lomba dimulai. Bu Sulis dan timnya langsung bekerja cepat, membangun kastil megah dari biskuit jahe dan wafer roll. Pak Tejo bekerja lebih lambat. Ia menata dasar biskuitnya, lalu mulai membisikkan perintah-perintahnya.

"`#lapisan-dasar { display: grid; grid-template-columns: repeat(5, 1fr); gap: 5px; }`" bisiknya. Biskuit-biskuit di lapisan dasar menyusun diri menjadi grid yang sempurna.

"` .biskuit-marie { border-radius: 10px; background-color: rgba(255, 235, 205, 0.8); }`" Biskuit marie di tatanannya sedikit melunak sudutnya dan warnanya menjadi lebih hangat.

Penonton mulai berbisik-bisik melihat tatanan Pak Tejo yang seolah hidup dan merespon keinginan pembuatnya. Bu Sulis melirik sekilas, mendengus pelan, lalu kembali fokus pada detail menara biskuitnya.

Merasa perlu sesuatu yang spektakuler untuk mengalahkan kastil Bu Sulis, Pak Tejo memutuskan untuk menggunakan Biskuit Tujuh Lapis Keberuntungan sebagai puncak mahakaryanya. Ia mengambil biskuit rapuh itu dengan hati-hati. Getarannya terasa lebih kuat sekarang.

"Baiklah, biskuit pamungkas," gumam Pak Tejo. Ia menarik napas, lalu membisikkan perintah yang paling ambisius: "`#puncak-kejayaan { position: absolute; top: -50px; left: calc(50% - 15px); z-index: 999; animation: hover-effect 3s infinite alternate; }`" Ia juga lupa bahwa properti fiktif `biscuit-align: wobble;` masih "aktif" pada biskuit itu dari eksperimen isengnya tempo hari.

Apa yang terjadi selanjutnya adalah kekacauan visual bergaya *render glitch*.

Biskuit Tujuh Lapis Keberuntungan itu melesat ke atas, melayang sekitar 50 piksel—atau setara ukuran jempol kaki—di atas tatanan biskuit lainnya, tepat di tengah (`left: calc(50% - 15px);` bekerja!). Properti `z-index: 999;` membuatnya tampak menonjol, seolah berada di lapisan paling depan realitas. Efek `hover-effect` (yang mungkin diterjemahkan oleh realitas Ronggeng Roti sebagai gerakan naik turun halus) mulai bekerja.

Namun, konflik terjadi. Properti `position: absolute;` bertabrakan dengan properti `biscuit-align: wobble;` yang persisten. Biskuit itu mulai bergetar hebat sambil melayang naik turun. Lalu, entah bagaimana, konflik ini memicu *cascade failure* pada seluruh sistem "CSS Biskuit" di area tersebut.

Tiba-tiba, semua biskuit di meja Pak Tejo—dan beberapa di meja Bu Sulis serta di tangan penonton terdekat—mulai berulah aneh. Tekstur biskuit marie berkedip-kedip antara normal dan gambar *placeholder* `alt="biskuit"`. Beberapa wafer secara acak mendapatkan `margin` super besar, mendorong biskuit lain hingga jatuh. Muncul teks-teks aneh seperti `undefined` atau `NaN` (Not a Biscuit?) di permukaan beberapa biskuit gabin. Kastil megah Bu Sulis mulai kehilangan beberapa "batu bata" biskuit jahe yang tiba-tiba memiliki `display: none;`.

Biskuit Tujuh Lapis Keberuntungan yang melayang itu sendiri kini berputar tak menentu, kadang transparan, kadang memunculkan pesan *error* samar: `Error 404: Crunchiness Not Found`.

## Bab Lima: Debugging Realitas dan Kembali ke Dasar

Kepanikan ringan melanda kerumunan. Orang-orang bingung melihat jajanan favorit mereka bertingkah seperti *bug* dalam *software*. Bu Sulis menatap ngeri pada kastil biskuitnya yang perlahan runtuh akibat properti CSS liar. Mas Bejo, yang kebetulan sedang mengantar es teh, hanya bisa melongo melihat sebiji malkist di tangannya berkedip-kedip.

Pak Tejo adalah satu-satunya yang mengerti—atau setidaknya menduga—apa yang sedang terjadi. Ini adalah *bug* CSS skala lokal, dipicu oleh ambisinya sendiri. Ia harus memperbaikinya.

"Tenang! Tenang semua!" serunya, meski suaranya sedikit bergetar. Ia membuka buku catatannya, mencari solusi darurat.

Ia mencoba menetralisir efek liar dengan perintah global. "`* { box-sizing: border-box !important; }`" teriaknya. Efeknya minimal. Beberapa biskuit berhenti mendorong yang lain, tapi kedipan dan teks aneh masih ada.

Ia mencoba lebih keras, mengingat perintah paling dasar untuk mereset segalanya. Mengambil napas dalam, ia berseru sekuat tenaga, mengarahkan suaranya ke langit-langit tenda festival: "`body, html, biscuit { all: unset !important; biscuit-style: none !important; display: block !important; }`"

Perlahan, kekacauan mereda. Biskuit Tujuh Lapis Keberuntungan jatuh kembali ke meja dengan bunyi 'krak' pelan, pecah menjadi tujuh keping (ironisnya). Kedipan berhenti. Teks `undefined` menghilang. Margin kembali normal. Biskuit yang `display: none;` muncul kembali.

Namun, tidak semuanya kembali seperti semula. Beberapa biskuit marie masih mempertahankan sudutnya yang sedikit membulat. Beberapa wafer masih memiliki bayangan tipis permanen. Dan Biskuit Tujuh Lapis Keberuntungan yang pecah itu, anehnya, kepingannya terasa sedikit... kenyal. Seolah `border-radius` dan `wobble` meninggalkan jejak permanen.

Lomba dibatalkan karena "insiden anomali cuaca lokal yang mempengaruhi produk roti kering," demikian pengumuman resmi dari panitia yang bingung. Bu Sulis, meskipun kastilnya rusak, secara teknis tidak punya pesaing lagi, namun ia tampak terlalu terguncang untuk merayakannya. Ia menatap Pak Tejo dengan campuran antara kesal dan takut.

## Bab Enam: Epilog di Warung yang Sedikit Lebih Aneh

Pak Tejo kembali ke warungnya, merasa lelah dan sedikit malu. Ia menyimpan buku catatan CSS Biskuit-nya di laci paling bawah, di bawah tumpukan nota lama. Mungkin CSS memang sebaiknya dibiarkan di dunia digital saja. Mengatur biskuit dengan tangan, meskipun melelahkan, jelas lebih aman.

Namun, dunia Ronggeng Roti telah sedikit berubah. Kadang-kadang, Pak Tejo menemukan sebungkus biskuit di raknya telah merapikan diri, bergeser ke tengah dengan sempurna (`margin: 0 auto;`?). Di lain waktu, ia bersumpah melihat sebiji wafer cokelat sedikit lebih cerah warnanya saat terkena sinar matahari pagi (`filter: brightness(110%);`?).

Mas Bejo, setelah insiden festival, sering mampir ke warung Pak Tejo bukan hanya untuk mengantar barang, tapi juga untuk bertanya dengan nada ingin tahu, "Pak, ajari saya 'HTML Biskuit' dong? Kayaknya keren."

Pak Tejo hanya tersenyum tipis. "Lebih baik belajar bikin kopi yang enak saja, Mas. Lebih pasti hasilnya."

Bu Sulis tidak pernah lagi menantang Pak Tejo. Warungnya tetap rapi jali, tapi kini ia sering terlihat mengamati biskuit-biskuitnya dengan tatapan curiga, seolah takut mereka akan tiba-tiba memutuskan untuk menerapkan `flexbox` pada diri sendiri.

Dan Pak Tejo? Ia kembali menata biskuitnya secara manual. Namun, sesekali, saat tidak ada yang melihat, ia akan mengambil sebiji biskuit kelapa, menatapnya lekat, dan berbisik sangat pelan, "`cursor: pointer;`" Hanya untuk memastikan ia masih bisa melakukannya. Biskuit itu tidak berubah menjadi kursor mouse, tentu saja. Tapi untuk sesaat, Pak Tejo merasa biskuit itu memberinya kedipan kecil yang penuh pengertian. Atau mungkin itu hanya efek lampu warung yang sedikit redup. Siapa tahu? Di Ronggeng Roti, batas antara kode, kue, dan kewarasan memang agak kabur.

---
**Illustration:** "Pak Tejo, a middle-aged Indonesian man wearing glasses and a simple shirt, stands bewildered inside his small, dimly lit warung (stall). Around him, various biscuits are behaving erratically due to a CSS cascade failure: some Marie biscuits flicker with placeholder text 'undefined', a square Regal biscuit is partially rounded ('border-radius'), a Khong Guan tin floats slightly tilted ('transform: rotate'), and high above, a fragile 'Biskuit Tujuh Lapis Keberuntungan' hovers unstably, glitching visually with a faint 'z-index: 999;' effect, pieces flaking off."