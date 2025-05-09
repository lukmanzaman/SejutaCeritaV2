# Elegi Pantai Pikselasi Ungu

Pantai Pasir Retak memiliki reputasi yang agak… spesifik. Bukan karena pasirnya yang berwarna abu-abu pucat seperti debu bulan yang kelelahan, atau karena ombaknya yang berdebur dengan ritme yang mengingatkan orang pada suara mesin faksimili yang sekarat. Bukan pula karena warung kopi satu-satunya di sana, Warung Kopi Pak Tua Keriput (nama pemiliknya benar-benar Tua Keriput, sebuah kebetulan nama yang disayangkan), yang menyajikan kopi dengan tingkat kepahitan yang bisa membuat lubang hitam iri. Pantai Pasir Retak terkenal karena fenomena yang baru-baru ini muncul, fenomena yang membuat para ahli biologi kelautan menggaruk kepala, para nelayan lokal bergumam tentang kutukan, dan seorang programmer web yang kebetulan sedang berlibur merasa perlu mempertanyakan kembali seluruh karirnya. Fenomena itu melibatkan bintang laut. Dan, anehnya, lembar gaya bertingkat.

## Pemandangan yang Tidak Ada di Brosur Turis

Pak Guntur, seorang nelayan yang wajahnya telah dipahat oleh angin laut dan kekecewaan selama enam dekade, adalah orang pertama yang menyadari ada sesuatu yang sangat, sangat tidak beres. Pagi itu, seperti seribu pagi sebelumnya, ia berjalan menuju perahu jongkong kesayangannya, "Si Laju Bagai Siput Mabuk". Namun, langkahnya terhenti. Bukan karena tali tambatnya kusut, atau karena ada kepiting iseng yang mencuri umpannya. Bukan. Perahunya dikelilingi oleh formasi bintang laut yang presisi.

Bukan sembarang formasi. Bintang laut-bintang laut itu, yang biasanya hanya bergeletakan malas di pasir atau menempel acak di batu karang, kini membentuk sebuah garis putus-putus berwarna merah bata yang mengelilingi seluruh lambung perahu dengan jarak yang sama persis, sekitar lima piksel – eh, maksudnya, lima sentimeter. Garis itu sempurna. Setiap bintang laut berjarak identik dari bintang laut berikutnya. Itu tampak seperti properti `border: 5cm dotted #B7410E;` yang diterapkan pada sebuah elemen `div` raksasa yang tak terlihat, dengan perahu Pak Guntur sebagai kontennya.

"Roh laut mana lagi yang iseng ini?" gumam Pak Guntur, menghela napas panjang yang beraroma garam dan ketidakpercayaan. Ia mencoba mendorong perahunya. Perahu itu tidak bergerak. Seolah-olah ada gaya tak terlihat yang menahannya di dalam 'kotak' bintang laut itu. Ia mencoba melangkahi garis bintang laut itu. Anehnya, kakinya seperti menabrak dinding tak kasat mata tepat di garis itu. "Marginnya terlalu rapat," keluhnya, tanpa tahu mengapa kata 'margin' tiba-tiba muncul di benaknya.

Di ujung lain pantai, Dimas Pradipta, seorang pemuda berkaus dengan tulisan "I speak fluent Sarcasm and CSS", sedang mencoba menikmati liburannya. Kata 'mencoba' adalah kunci di sini. Sebagai seorang *freelance web developer*, liburan baginya seringkali berarti bekerja dari lokasi yang berbeda dengan pemandangan yang lebih bagus, sambil sesekali mengutuki klien yang meminta revisi 'sedikit saja' pada pukul dua pagi.

Saat itulah ia melihatnya. Seorang turis asal Eropa Utara, yang kulitnya sudah semerah lobster rebus karena terlalu lama berjemur, sedang melompat-lompat panik di tepi air. Bukan karena sengatan ubur-ubur atau karena kehilangan dompet. Bukan. Di punggungnya, menempel dengan kokoh, adalah sebuah bintang laut berwarna oranye terang. Yang aneh bukanlah bintang laut yang menempel – itu bisa saja terjadi. Yang aneh adalah *bagaimana* bintang laut itu menempel.

Bintang laut itu tidak benar-benar menyentuh kulit turis tersebut. Ia melayang sekitar satu sentimeter di atas punggungnya, mengikuti setiap gerakan turis itu dengan presisi mutlak. Seolah-olah bintang laut itu memiliki properti `position: absolute;` relatif terhadap punggung turis, dengan `top: 50%; left: 50%; transform: translate(-50%, -50%);` untuk memastikan posisinya selalu di tengah, dan yang paling membingungkan, `z-index: 9999;`. Nilai `z-index` yang keterlaluan itu membuat bintang laut tersebut tampak 'melayang' di atas segalanya, bahkan di atas handuk yang coba digunakan turis itu untuk mengusirnya.

"Wah, implementasi *layering*-nya bagus juga," gumam Dimas pada dirinya sendiri, sebelum menyadari betapa absurdnya pemikiran itu. Ia menggelengkan kepala, mencoba mengusir logika *front-end* dari otaknya. "Pasti hanya ilusi optik. Atau mungkin… *caching* di dunia nyata?"

## Pertemuan Dua Dunia yang Berbeda Kode

Pak Guntur, setelah gagal mendorong, menarik, atau membujuk perahunya untuk keluar dari penjara bintang lautnya, memutuskan untuk mencari bantuan atau setidaknya penonton untuk keluhannya. Ia berjalan menyusuri pantai, menggerutu tentang roh laut yang semakin melek teknologi, ketika ia melihat Dimas yang sedang berjongkok, mengamati turis panik dan bintang laut melayangnya dengan intensitas seorang *debugger* yang menemukan *bug* aneh di Internet Explorer 6.

"Anak muda," sapa Pak Guntur dengan nada lelah. "Kau lihat keanehan ini?"

Dimas mendongak, matanya berbinar dengan campuran kebingungan dan kegembiraan teknis. "Pak, ini bukan sekadar aneh. Ini… ini seperti alam semesta mencoba merender dirinya sendiri pakai HTML dan CSS, tapi *stylesheet*-nya kacau balau!"

Pak Guntur mengerutkan kening. "CSS? Itu merek obat nyamuk bakar, kan?"

"Bukan, Pak! CSS itu Cascading Style Sheets! Untuk mengatur tampilan halaman web!" seru Dimas, terlalu bersemangat. "Lihat bintang laut di punggung bule itu? Itu jelas `position: absolute;` dengan `z-index` tinggi! Dan perahu Bapak tadi?"

"Perahuku dikepung bintang laut merah putus-putus," jawab Pak Guntur datar. "Seperti pagar betis paling malas di dunia."

"Itu `border: dotted red;` Pak! Tebalnya mungkin sekitar `5px` kalau dikonversi! Dan Bapak tidak bisa melewatinya? Itu pasti karena properti `overflow: hidden;` pada elemen induknya, mungkin pantai ini sendiri!"

Pak Guntur memijat pelipisnya. "Aku tidak tahu apa itu elemen induk atau kelebihan tersembunyi. Yang kutahu, aku tidak bisa melaut hari ini. Roh laut pasti marah karena kemarin aku lupa menaruh sejumput tembakau di batu keramat."

"Roh laut? Pak, ini bukan mistis! Ini… ini masalah *layout*!" Dimas bersikeras. Ia mengeluarkan laptopnya dari tas ranselnya yang terlihat lebih siap mendaki gunung daripada ke pantai. "Coba kita inspeksi elemennya."

"Inspeksi apa?" tanya Pak Guntur curiga.

"Maksud saya, kita amati lebih dekat," ralat Dimas, menyadari ia mulai terdengar seperti sedang berbicara dengan *browser*.

Mereka berdua mendekati garis bintang laut di sekitar perahu Pak Guntur. Dimas berjongkok, mengeluarkan kaca pembesar kecil yang selalu dibawanya (untuk memeriksa kerapatan piksel layar klien, tentu saja). Ia mengamati salah satu bintang laut merah bata itu dengan saksama.

"Aha!" seru Dimas tiba-tiba, membuat Pak Guntur terlonjak. "Lihat ini, Pak!"

Dengan hati-hati, Dimas menunjuk sebuah ukiran samar di salah satu lengan bintang laut itu. Ukiran itu sangat kecil, hampir tak terlihat. Tapi dengan kaca pembesar, terlihat jelas rangkaian karakter: `{display: inline-block; margin: 0 2px; color: #B7410E; border-style: dotted;}`.

Pak Guntur menyipitkan mata. "Itu tulisan apa? Mantra baru?"

"Ini kode CSS, Pak! Kode!" jawab Dimas, matanya berkilat-kilat. "Entah bagaimana, bintang laut ini… terprogram?"

## Jejak Ungu di Hamparan Kode Alam

Hari-hari berikutnya di Pantai Pasir Retak menjadi semakin aneh. Kepiting mulai berjalan hanya dalam garis lurus horizontal atau vertikal, seolah-olah terperangkap dalam `display: grid;` tak terlihat. Rumput laut terdampar di pantai dalam tumpukan yang rapi, masing-masing tumpukan memiliki `padding` yang seragam di sekelilingnya. Seekor camar bahkan terlihat terbang mundur karena tampaknya terjebak dalam aturan `@keyframes fly-backward { from { transform: translateX(0); } to { transform: translateX(-1000px); } }`.

Pak Guntur dan Dimas menjadi duo detektif yang paling tidak mungkin. Pak Guntur, dengan pengetahuan lokalnya dan teori-teori mistisnya yang semakin kreatif (ia mulai curiga ini ada hubungannya dengan antena parabola tetangganya yang baru dipasang). Dimas, dengan laptopnya yang selalu menyala, mencoba mencari pola dalam 'kode alam' ini, membuat diagram alir, dan sesekali berteriak frustrasi, "Kenapa properti `float` ini tidak di-*clear* sih?!"

Mereka mulai memperhatikan satu detail kecil yang selalu muncul di dekat anomali paling parah: seekor bintang laut berwarna ungu neon yang mencolok. Warnanya begitu artifisial, begitu tidak alami, sehingga tampak seperti sebuah *hex code* (#9400D3, mungkin?) yang hidup. Pak Guntur menjulukinya "Si Ungu".

"Si Ungu ini selalu ada di TKP," kata Dimas suatu sore, sambil menunjuk bintang laut ungu itu yang sedang menempel dengan gaya `position: sticky;` di tiang Warung Kopi Pak Tua Keriput, tepat di bawah papan nama. "Setiap kali ada kejadian aneh – perahu Bapak, turis melayang, kepiting berbaris – Si Ungu ini pasti ada di dekatnya. Seperti… *debugger breakpoint*."

"Atau mungkin dia bosnya," timpal Pak Guntur. "Bos para roh laut digital."

Dimas sempat mempertimbangkan ide itu sejenak sebelum menggeleng. "Tidak mungkin, Pak. Dia pasti semacam… *marker*. Atau mungkin *selector* unik? ID? `#ungu-neon-bintang`?"

Mereka mencoba mendekati Si Ungu. Anehnya, bintang laut itu tampak 'merespon'. Ketika Dimas mencoba mengetikkan perintah `display: none;` di pasir di depannya menggunakan ranting, Si Ungu berkedip redup sejenak sebelum kembali ke warna neonnya yang menyilaukan.

"Dia… dia membaca kode saya?" bisik Dimas tak percaya.

"Atau dia mengejekmu," sahut Pak Guntur masam.

Fenomena ini mulai menarik perhatian media lokal, yang tentu saja salah mengartikannya sebagai 'invasi alien bintang laut' atau 'bukti bahwa Atlantis menggunakan CSS'. Turis mulai berdatangan bukan untuk berjemur, tapi untuk menyaksikan 'Pantai Berkode Aneh', membawa serta ponsel dan tongsis, mencoba mendapatkan *selfie* dengan kepiting yang berjalan lurus atau bintang laut yang menempel dengan `z-index` tinggi. Situasi menjadi semakin kacau.

## Intervensi Birokrasi Berwarna Beige

Tepat ketika Pak Guntur mulai serius mempertimbangkan untuk pindah ke gunung dan beternak kambing yang perilakunya lebih bisa diprediksi, sebuah helikopter berwarna beige kusam mendarat dengan kurang anggun di tengah pantai, meniupkan pasir ke kopi Pak Tua Keriput dan membuat para turis berhamburan.

Dari helikopter itu turun seorang wanita paruh baya dengan setelan rok berwarna senada dengan helikopter, rambut disanggul ketat, dan membawa sebuah map tebal yang tampak lebih berat dari dirinya. Ekspresinya datar, seolah menyaksikan bintang laut berperilaku seperti CSS adalah kejadian sehari-hari baginya, mungkin terjadwal antara rapat evaluasi kinerja dan makan siang nasi kotak.

"Selamat siang," katanya dengan suara monoton yang bisa menidurkan bayi hiu. "Saya Ratna Puspita Wirjodiningrat-Vandersluys III, Kepala Sub-Direktorat Penyelarasan Entitas Biologis dan Markup Semantik, dari Kementerian Urusan Tak Terjelaskan dan Formulir Tiga Rangkap."

Pak Guntur dan Dimas hanya bisa melongo.

"Kami menerima laporan adanya… *ketidaksesuaian rendering* minor di sektor pantai ini," lanjut Ibu Ratna, membuka mapnya. "Nomor Kasus 7B: Interferensi Asteroidea-CSS. Ah, ya. Sepertinya ada sedikit *leakage* dari Proyek Percontohan Estetika Zona Intertidal."

"Proyek percontohan?" tanya Dimas, alisnya terangkat. "Anda… Anda sengaja melakukan ini?"

Ibu Ratna menghela napas birokratis. "Bukan 'sengaja', Tuan… siapa nama Anda?"

"Dimas Pradipta."

"Tuan Pradipta. Bukan 'sengaja' dalam artian niat jahat. Ini adalah inisiatif antar-kementerian untuk meningkatkan daya tarik visual ekosistem pesisir menggunakan Teknologi Penyelarasan Berbasis Cascade yang dipatenkan. Tujuannya mulia: pantai yang lebih rapi, lebih terstruktur, lebih… *user-friendly*."

"User-friendly?" ulang Pak Guntur tak percaya. "Perahu saya terjebak dalam *border* putus-putus! Itu tidak ramah sama sekali!"

"Ah, itu efek samping yang tidak diantisipasi," kata Ibu Ratna sambil membolak-balik kertas di mapnya. "Parameter `containment` untuk elemen `.perahu-nelayan` sepertinya disetel terlalu agresif. Akan kami catat untuk iterasi berikutnya. Menurut memo ini, seharusnya hanya mempengaruhi penataan kerang dan posisi lamun."

"Dan bintang laut ungu itu?" tanya Dimas, menunjuk Si Ungu yang kini menempel di kaca jendela helikopter dengan gaya `transform: rotate(45deg);`.

"Oh, Spesimen UN-001?" Ibu Ratna melirik sekilas. "Itu *beacon* penanda kami. Untuk kalibrasi *grid system* pantai. Sepertinya baterai *lithium-kelp* eksperimentalnya sedikit bocor, menyebabkan *runtime error* sporadis pada unit Asteroidea di sekitarnya. Kesalahan klasik pada *deployment* awal."

Jadi, dalang di balik semua kekacauan ini adalah birokrasi yang mencoba 'merapikan' pantai dengan CSS, dan sebuah bintang laut ungu neon dengan baterai bocor. Pak Guntur merasa pusing. Dimas merasa ingin menulis artikel blog pedas tentang manajemen proyek yang buruk.

## Debugging Alam Semesta dengan Lipstik

"Jadi, bagaimana cara menghentikan ini?" tanya Pak Guntur lelah. "Apakah ada formulir yang harus saya isi?"

Mata Ibu Ratna berbinar sejenak, secercah kehidupan di lautan ke-beige-an. "Tentu saja ada formulir! Formulir B-47-C: Laporan Insiden dan Permohonan Pembatalan Eksperimen Estetika Lapangan. Saya selalu bawa cadangan."

Ia merogoh tas tangannya yang tampak normal namun jelas memiliki kapasitas penyimpanan yang melanggar hukum fisika, dan mengeluarkan selembar formulir tiga rangkap yang tampak rumit. "Silakan diisi bagian Pelapor, Kronologi Kejadian, dan Dampak Terhadap Aktivitas Ekonomi Lokal."

Sementara Pak Guntur mencoba memahami kolom-kolom formulir yang sepertinya dirancang untuk membingungkan filsuf, Dimas kembali mendekati Si Ungu di jendela helikopter. Ia merasa ada satu kesempatan terakhir. Ia mengambil ranting lagi dan mulai 'mengetik' di pasir basah di bawah jendela.

`#ungu-neon-bintang { animation: none !important; position: static !important; background-color: transparent !important; }`

Ia menulisnya dengan hati-hati, berharap 'parser' alam semesta ini cukup pintar mengenali sintaksnya, atau setidaknya niat baiknya. Si Ungu tidak merespon.

Di sisi lain, Ibu Ratna menghadapi krisisnya sendiri. "Oh, tidak," gumamnya. "Pena saya… sepertinya tintanya habis. Dan pena cadangan saya… juga. Ini tidak pernah terjadi sebelumnya!" Ia mulai panik dengan gaya birokratis yang terkendali, merogoh-rogoh tasnya lagi.

Pak Guntur mendengus. "Pakai saja ini." Ia menyodorkan sebatang arang kecil dari sisa api unggun semalam.

Ibu Ratna menatap arang itu dengan jijik. "Tidak sesuai standar alat tulis kantor!"

"Ya sudah, pakai ini!" Tiba-tiba, seorang turis wanita yang tadi histeris karena bintang laut `z-index` (yang kini sudah lepas, mungkin karena `session timeout`), menyodorkan lipstik berwarna merah menyala. "Darurat, kan?"

Ibu Ratna ragu sejenak, menimbang antara protokol dan kebutuhan mendesak. Akhirnya, ia mengambil lipstik itu. Dengan gerakan canggung, ia menandatangani formulir B-47-C di kolom 'Persetujuan Pembatalan Mendesak' dengan lipstik merah menyala. Tanda tangannya tampak sangat tidak pada tempatnya di antara kotak-kotak abu-abu formulir itu.

Saat ujung lipstik terangkat dari kertas, terjadi sesuatu yang aneh. Bintang laut ungu neon di jendela helikopter berkedip tiga kali – hijau, kuning, lalu kembali ungu sebentar sebelum warnanya memudar menjadi oranye kusam biasa. Dan serentak, di seluruh pantai, semua keanehan CSS itu lenyap.

Bintang laut di sekitar perahu Pak Guntur melepaskan formasi `border`-nya dan mulai merayap malas ke air. Kepiting kembali berjalan zig-zag seperti biasa. Camar yang terbang mundur tiba-tiba berbalik arah dengan normal, tampak sedikit bingung.

"Berhasil!" seru Dimas, menunjuk Si Ungu yang kini berwarna normal. "Kode *override* saya diterima! `!important` memang penyelamat!"

"Bukan," sahut Pak Guntur, menunjuk formulir yang ditandatangani dengan lipstik. "Roh laut digital itu hanya butuh persembahan yang cukup… mencolok."

Ibu Ratna, tanpa berkata apa-apa lagi, buru-buru melipat formulir itu, memasukkannya ke dalam map, dan bergegas kembali ke helikopter. Ia tampak ingin segera pergi sebelum ada yang menanyakan tentang anggaran proyek atau mengapa baterai *lithium-kelp* bisa bocor. Saat ia naik, map tebalnya sedikit terbuka, dan selembar kertas jatuh tanpa ia sadari.

Helikopter itu naik, kembali meniupkan pasir, dan menghilang di cakrawala beige. Pak Guntur dan Dimas saling pandang, lalu melihat ke arah kertas yang jatuh. Dimas memungutnya. Itu bukan memo rahasia atau diagram teknis. Itu adalah resep tulisan tangan untuk "Gulai Kepala Ikan Super Pedas (Versi Hemat Anggaran)".

Di bawah resep itu, ada catatan kecil: "NB: Jika tidak ada kunyit, coba ganti dengan `background-color: #FFD700;`. Efek visual mirip, rasa… belum diuji."

Pak Guntur menggelengkan kepala. Dimas hanya bisa tertawa. Pantai Pasir Retak mungkin sudah kembali normal, tapi sesuatu mengatakan padanya bahwa *bug* di perbatasan antara dunia nyata dan dunia digital ini mungkin belum sepenuhnya teratasi. Setidaknya, ia punya bahan cerita yang bagus untuk pertemuan *developer* berikutnya.

---
**Illustration:** "A surreal beach scene. In the center, an old wooden fishing boat is perfectly encircled by a dotted line made of bright red starfish spaced precisely apart, resembling a CSS border. A bewildered old fisherman with a weathered face stares at it helplessly. Nearby, a young man wearing a t-shirt that says 'CSS is Awesome' is excitedly pointing a small magnifying glass at one of the starfish, showing faint CSS code etched onto its arm: `{display: inline-block; color: #B7410E;}`. In the background, a tourist panics as an orange starfish hovers exactly 1cm above their sunburnt back with a visible `z-index: 9999;` effect. The overall style is absurd, colorful, and slightly chaotic, capturing the clash between nature and digital code."