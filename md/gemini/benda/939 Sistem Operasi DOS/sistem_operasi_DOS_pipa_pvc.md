# Ketukan Hidrolik Kode Kuno

## Prolog: Elegi untuk Floppy Disk

Parnomo Sidiq adalah seorang pria yang terjebak dalam kapsul waktu digital pribadinya. Baginya, puncak peradaban komputasi telah tercapai sekitar tahun 1994, tepatnya dengan dirilisnya MS-DOS 6.22 dan, sebagai pendamping opsional yang mewah, Windows 3.11 for Workgroups. Segala sesuatu setelah itu – antarmuka grafis yang memanjakan mata, *mouse* dengan lebih dari dua tombol, internet yang selalu menyala – dianggapnya sebagai kemunduran, sebuah penyimpangan evolusi yang menyedihkan menuju pemikiran malas dan ikon-ikon kekanak-kanakan.

Apartemennya adalah museum hidup era *beige box*. Monitor CRT berdengung lembut di sudut-sudut ruangan, memancarkan cahaya hijau fosfor dari *command prompt* yang berkedip sabar. Rak-rak buku bukan berisi sastra, melainkan tumpukan manual tebal berlabel "GW-BASIC Reference", "Inside the 8086", dan "Mastering WordPerfect 5.1". Udara berbau khas plastik tua yang sedikit hangat dan ozon tipis dari printer dot matrix yang sesekali terbangun dari tidurnya untuk mencetak daftar direktori atau hasil *batch file* panjang. Parnomo sendiri, seorang pria kurus dengan kacamata tebal yang selalu melorot ke ujung hidungnya, biasanya ditemukan membungkuk di depan keyboard mekanis IBM Model M yang klik-klaknya menggema seperti hujan batu kecil, jemarinya menari lincah mengetikkan perintah-perintah yang bagi dunia modern terdengar seperti mantra kuno.

Pagi itu, ritual sakralnya – mencoba memecahkan rekor pribadi di *Minesweeper* level *Expert* untuk ke-1024 kalinya (sebuah angka biner yang indah, pikirnya) – terganggu. Bukan oleh panggilan telepon (telepon rumahnya hanya berfungsi sebagai pemberat kertas antik), bukan pula oleh suara televisi (benda itu dianggapnya sebagai pemancar kebodohan massal). Gangguan itu datang dari sumber yang lebih primitif, lebih analog: suara tetesan air.

*Plink... plonk... plink...*

Ritme yang tidak teratur itu menyusup ke dalam konsentrasinya seperti *bug* dalam *subroutine* yang ditulis dengan buruk. Awalnya samar, lama-kelamaan suara itu menjadi simfoni kecil yang menjengkelkan, sebuah pengingat bahwa dunia fisik yang kacau dan tidak terstruktur masih ada di luar benteng logikanya yang berbasis DOS.

"C:\>CHKDSK /F /PIPE?", gumam Parnomo pada dirinya sendiri, sebuah kebiasaan yang terbentuk dari bertahun-tahun berbicara pada mesin yang hanya mengerti perintah teks. Tentu saja, perintah itu tidak melakukan apa-apa pada pipa sungguhan. Setidaknya, belum.

Dengan enggan, ia menyimpan permainannya (`SAVEGAME MINESWPR.SAV /OVERWRITE? (Y/N)`), keluar dari *Minesweeper*, dan kembali ke *command prompt* kosong yang menenangkan. Tapi suara *plink-plonk* itu tetap ada. Dengan desahan panjang yang menyiratkan penderitaan seorang filsuf yang dipaksa berurusan dengan masalah tukang ledeng, Parnomo bangkit dari kursi ergonomisnya yang berderit (juga dari era 90-an) untuk menyelidiki anomali hidrolik ini.

## Investigasi dan Wahyu di Bawah Wastafel

Menelusuri sumber suara dengan metode triangulasi akustik yang ia kembangkan sendiri (pada dasarnya berjalan mondar-mandir sambil menempelkan telinga ke dinding), Parnomo akhirnya menemukan biang keroknya di bawah wastafel dapur. Sebuah sambungan pipa tembaga tua terlihat muram, dihiasi tetesan air berkilauan yang jatuh dengan ketukan menyedihkan ke dalam ember plastik bekas wadah acar yang secara kebetulan (atau mungkin takdir?) diletakkan di sana entah kapan.

Setiap orang normal akan berpikir, "Ah, bocor. Perlu panggil tukang ledeng." Tapi Parnomo Sidiq bukanlah setiap orang normal. Di matanya, ini bukan sekadar pipa bocor. Ini adalah *sistem* yang gagal. Sebuah *proses* yang tidak efisien. Sebuah kesempatan emas untuk menerapkan prinsip-prinsip rekayasa perangkat lunak pada masalah dunia nyata yang menjengkelkan.

Panggilan tukang ledeng? Terlalu mudah. Terlalu… analog. Terlalu *plug-and-play*. Di mana seninya? Di mana tantangannya? Di mana kesempatan untuk menulis *script batch* yang elegan?

Saat ia berjongkok di bawah wastafel, cahaya dari senter LED kecil (satu-satunya konsesinya pada teknologi abad ke-21, dan itupun karena baterainya lebih awet dari bola lampu senter biasa) menari di permukaan pipa-pipa lembab, sebuah ide mulai terbentuk di benaknya. Ide yang begitu cemerlang, begitu logis (dalam kerangka pikirannya), begitu… DOS.

"Mengapa mengandalkan katup manual yang bodoh dan rentan kesalahan manusia," pikirnya, matanya berbinar di balik kacamata tebal, "ketika aliran air bisa dikelola dengan presisi digital? Mengapa memutar keran jika kau bisa mengetik perintah?"

Di saat itulah konsep Sistem Manajemen Fluida Berbasis Direktori (SMFBD) lahir. Sebuah sistem di mana setiap pipa adalah *drive*, setiap sambungan adalah *subdirectory*, dan aliran air dikontrol oleh *file batch* yang dijalankan oleh komputer antik terpercaya. Sebuah visi di mana perintah seperti `COPY C:\RESERVOIR\WATER.HOT D:\KITCHEN\SINK.TAP /V` akan menghasilkan air panas yang mengalir lancar, dan `DELTREE /Y C:\MAIN_PIPE\LEAK\*.*` akan secara ajaib menghentikan kebocoran.

Sebuah kilas balik singkat menyelinap ke dalam benaknya, membawanya kembali ke masa remajanya di tahun 80-an. Ia ingat pernah begadang semalaman, mencoba membuat robot kecil dari Lego Technic dan motorik bekas mainan, yang dikendalikan oleh program BASIC sederhana di Commodore 64. Robot itu seharusnya bisa mengambilkan kaleng soda dari kulkas mini di kamarnya. Hasil akhirnya adalah robot itu lebih sering menabrak dinding atau menjatuhkan kaleng soda dengan dentuman keras, tetapi Parnomo muda merasakan kepuasan luar biasa saat berhasil mengetik `RUN "GET_SODA.BAS"` dan melihat kreasinya bergerak (meskipun kacau). Mimpi untuk mengotomatisasi dunia fisik dengan logika digital tidak pernah benar-benar padam, hanya tertidur di bawah tumpukan disket dan manual DOS. Kebocoran pipa ini telah membangunkannya.

"Ini bukan hanya perbaikan," gumam Parnomo, berdiri dengan lutut berderak. "Ini adalah *upgrade*."

## Ekspedisi ke Negeri Pipa dan Kabel

Perjalanan Parnomo ke toko bangunan modern adalah sebuah studi kasus tentang benturan antar zaman. Ia berjalan menyusuri lorong-lorong yang dipenuhi produk-produk berkilauan dengan kemasan mencolok dan label harga digital, merasa seperti seorang antropolog yang tersesat di peradaban alien. Ia mencari pipa PVC, tetapi bukan sembarang pipa.

"Permisi," sapanya pada seorang pegawai muda berkaos oranye cerah yang sedang asyik menggulir layar ponsel pintarnya. "Saya mencari pipa PVC. Spesifikasinya, harus memiliki *throughput* yang konsisten dan latensi rendah untuk transmisi data biner berbasis tekanan air."

Pegawai itu, bernama Dodo (menurut *name tag*-nya), menatap Parnomo seolah ia baru saja meminta suku cadang untuk mesin waktu bertenaga uap. "Latensi… pipa, Pak?" Dodo mengerjap. "Maksud Bapak… biar airnya ngalir cepet?"

"Bukan hanya cepat," Parnomo menjelaskan dengan sabar, seolah sedang mengajari anak TK tentang arsitektur x86. "Tapi *predictable*. Saya perlu tahu *clock cycle* hidroliknya. Apakah ada *datasheet* untuk pipa-pipa ini? Mungkin informasi tentang *bandwidth* maksimum dalam satuan bit per detik per psi?"

Dodo hanya bisa menggeleng pelan. "Pak, ini cuma pipa plastik. Buat ngalirin air. Ada ukuran setengah inci, tiga perempat inci…"

Parnomo menghela napas. "Tidak ada standar industri untuk kompatibilitas DOS, begitu?"

Akhirnya, setelah percakapan yang membingungkan dan penuh kesalahpahaman (di mana Parnomo mencoba menjelaskan konsep *interrupt request* menggunakan analogi sambungan T pipa), ia berhasil mengumpulkan sejumlah pipa PVC standar berbagai ukuran, lem pipa berbau tajam, beberapa katup bola (yang rencananya akan dimodifikasi), dan tumpukan sambungan L, T, dan U.

Saat hendak membayar, matanya tertumbuk pada sebuah gulungan pipa PVC yang tergeletak di sudut rak diskon, nyaris terlupakan. Warnanya ungu neon menyala, sangat kontras dengan warna putih atau abu-abu pipa standar. Sebuah label tulisan tangan yang sedikit pudar bertuliskan: "Diskon Aneh - Stok Lama - Mungkin Sedikit Berdengung?".

"Yang ungu itu kenapa didiskon?" tanya Parnomo, rasa penasarannya terusik.

"Oh, itu?" Dodo mengangkat bahu. "Katanya sih dulu pesanan khusus buat proyek seni atau apa gitu. Ada yang bilang kalau dialiri air kencang suka bunyi aneh. Makanya nggak laku. Bapak mau?"

Pipa yang berdengung? Menarik. Mungkin memiliki sifat resonansi yang bisa dimanfaatkan. "Saya ambil," kata Parnomo mantap. Pipa ungu neon itu terasa aneh di tangannya, sedikit lebih ringan dan permukaannya sehalus kulit lumba-lumba sintetis. Ia membayangkannya sebagai pipa *debug* khusus dalam sistemnya. Pipa ini, entah bagaimana, terasa penting.

Kembali di apartemennya, proses instalasi SMFBD dimulai. Ini adalah pemandangan yang akan membuat tukang ledeng mana pun menangis atau tertawa histeris. Parnomo tidak menggunakan kunci pipa konvensional, melainkan tang kombinasi dan obeng presisi. Ia tidak menyambung pipa dengan lem saja, tetapi juga membungkus sambungannya dengan selotip tembaga "untuk *grounding* hidrolik".

Ia membongkar beberapa katup bola, mengeluarkan bagian dalamnya, dan dengan hati-hati menyolder kabel-kabel tipis ke mekanisme penggeraknya. Kabel-kabel ini kemudian dihubungkan ke serangkaian *relay* dan *servo* kecil yang diambil dari printer bekas dan *disk drive* rusak. Otak dari semua ini adalah sebuah komputer IBM PS/1 lawas dengan prosesor 486SX, yang dengan susah payah ia pasang di rak darurat di bawah wastafel, terlindung (sebisanya) dari kelembaban oleh kantong plastik besar dan doa. Kabel paralel tebal menjulur dari port LPT1 komputer ke papan sirkuit rakitan tangan yang mengendalikan *relay* dan *servo*.

"Sekarang," Parnomo menggosok kedua tangannya, menatap instalasi pipa PVC baru yang tampak seperti karya seni instalasi gila, lengkap dengan pipa ungu neon yang mencolok di beberapa bagian penting. "Saatnya untuk *coding*."

## Simfoni `PIPA.BAT` dan Tetangga yang Basah

Parnomo menghabiskan malam itu membungkuk di depan monitor CRT hijaunya, jemarinya menari di atas keyboard Model M, menciptakan mahakarya *batch file*-nya: `PIPA.BAT`. Ini bukan sekadar *script* sederhana. Ini adalah program kompleks dengan menu, *subroutine*, pemeriksaan *error* (yang lebih banyak menimbulkan *error* baru), dan bahkan beberapa *ASCII art* primitif untuk menggambarkan status pipa.

Perintah-perintahnya adalah perpaduan aneh antara terminologi DOS dan ledeng:
`@ECHO OFF`
`CLS`
`PROMPT $P$G`
`PATH C:\DOS;C:\PLUMBING;C:\UTILS`
`:MENU`
`ECHO.`
`ECHO Sistem Manajemen Fluida Berbasis Direktori (SMFBD) v0.1 Alpha`
`ECHO ==========================================================`
`ECHO 1. Buka Keran Dapur (Air Dingin)`
`ECHO 2. Buka Keran Dapur (Air Panas - EKSPERIMENTAL)`
`ECHO 3. Siram Toilet (Gunakan dengan Hati-hati)`
`ECHO 4. Cek Status Pipa (CHKPIPE)`
`ECHO 5. Format Wastafel (MODE=CLEAN)`
`ECHO 6. Keluar (EXIT /B)`
`SET /P PILIH="Masukkan Pilihan (1-6): "`
`IF "%PILIH%"=="1" GOTO DAPUR_DINGIN`
`IF "%PILIH%"=="2" GOTO DAPUR_PANAS`
`... (dan seterusnya)`

Pengujian awal adalah bencana yang spektakuler dan basah. Menjalankan `DAPUR_DINGIN` memang membuka keran, tetapi dengan semburan awal yang begitu kuat hingga gelas yang diletakkan di bawahnya terlempar ke seberang ruangan. Memilih `DAPUR_PANAS` (yang melibatkan pengalihan air melalui pemanas instan mini yang juga dikendalikan DOS) menghasilkan suara mendesis keras diikuti kepulan uap dan sekring listrik yang putus.

Perintah `CHKPIPE` menyebabkan serangkaian bunyi *klik* dan *klak* dari bawah wastafel, diikuti oleh suara *glug-glug* ritmis yang anehnya sinkron dengan lampu akses *floppy disk drive* komputer 486. Dan yang paling mengganggu, `FORMAT SINK: /MODE=CLEAN` (yang seharusnya menyalakan *disposal* sampah mini rakitan Parnomo) malah memicu mekanisme penyiraman toilet di kamar mandi, yang kemudian menyiram berulang kali tanpa henti sampai Parnomo panik menekan Ctrl+C dan mencabut kabel daya toilet-bot buatannya.

Hamster kesayangannya, seekor makhluk gempal berbulu coklat yang ironisnya ia beri nama `COMMAND.COM` (atau Comce, panggilannya), nyaris menjadi korban eksperimen ketika Parnomo mencoba menguji subsistem vakum eksperimental (`VACUUM /PORT=DRAIN /SPEED=MAX`) yang dirancang untuk membersihkan sisa makanan dari wastafel. Comce, yang kebetulan sedang menjelajah di dekat pipa pembuangan, hampir tersedot ke dalam pusaran sebelum Parnomo berhasil mengetik `BREAK ON` dan menghentikan prosesnya. Comce tampak terguncang, bulunya berdiri seperti baru saja melihat *syntax error* yang mengerikan.

Sementara Parnomo sibuk men-debug sistem revolusionernya, efek samping mulai dirasakan oleh tetangga sebelahnya, Bu Ratih. Bu Ratih adalah seorang pensiunan guru kimia yang pragmatis, rapi, dan tidak punya waktu untuk omong kosong teknologi, terutama teknologi tahun 90-an yang dijalankan oleh tetangganya yang eksentrik.

Awalnya hanya gangguan kecil. Air kerannya kadang terasa sedikit lebih hangat dari biasanya saat ia memilih dingin. Atau kadang alirannya tersendat sejenak sebelum kembali normal. Bu Ratih mengira itu hanya masalah tekanan air biasa di gedung apartemen tua mereka.

Namun, situasinya memburuk. Suatu pagi, saat mencoba mengisi teko untuk membuat teh, keran dapurnya hanya mengeluarkan suara *bip* pendek tiga kali, diikuti keheningan. Sore harinya, saat ia ingin air dingin untuk menyiram tanaman anggreknya, yang keluar malah air panas yang nyaris membuatnya melepuh. Puncaknya adalah ketika ia membuka keran wastafel kamar mandi, dan alih-alih air, sebuah printer dot matrix mini yang tersembunyi di balik lemari cermin (yang entah bagaimana dipasang Parnomo tanpa sepengetahuannya) mulai berderak hidup, mencetak secarik kertas kecil bertuliskan:

`Bad command or file name`
`Water request buffer overflow`
`Please contact system administrator (ext. 486)`

Bu Ratih menatap kertas itu, lalu ke keran yang diam membisu. Wajahnya mengeras. Ia tahu persis siapa "system administrator" itu.

"PARNOMOOOO!" teriaknya dari jendela dapurnya yang terbuka, suaranya cukup keras untuk membuat burung-burung di pohon terdekat beterbangan panik.

Parnomo, yang sedang mencoba mencari tahu mengapa perintah `COPY CON PIPE:` malah menghasilkan suara mirip modem *dial-up* dari pipa pembuangan, tersentak. "Ya, Bu Ratih? Ada *interrupt*?" balasnya dari jendela.

"Interrupt?! Pipa saya sekarang mencetak pesan error, Pak Parnomo! Saya mau air, bukan notifikasi sistem!"

"Ah, itu fitur diagnostik terintegrasi, Bu," Parnomo mencoba menjelaskan dengan tenang. "Sistem sedang mendeteksi anomali aliran. Mungkin ada fragmentasi data hidrolik di sektor pipa Ibu. Coba ketik `RETRY` di keyboard nirkabel dekat wastafel Ibu."

Bu Ratih terdiam sejenak. "Keyboard… nirkabel?" Ia melongok ke bawah wastafelnya. Benar saja, terselip di antara pembersih lantai dan sikat toilet, ada keyboard mini berwarna *beige* dengan antena kecil. "Sejak kapan benda ini ada di sini?!"

"Sejak *upgrade* sistem semalam, Bu. Untuk kemudahan akses perintah. Canggih, kan?" Parnomo tersenyum bangga.

"Canggih?!" Suara Bu Ratih naik satu oktaf. "Keran saya sekarang butuh *command prompt*! Apa selanjutnya? Saya harus menjalankan `SCANDISK` sebelum mandi?!"

"Itu ide bagus untuk versi 2.0, Bu! Terima kasih masukannya!" balas Parnomo, sama sekali tidak menangkap sarkasme Bu Ratih. Ia kembali ke komputernya, mencatat ide 'integrasi SCANDISK pra-mandi' di file `IDEAS.TXT`. Sementara itu, Bu Ratih hanya bisa menatap nanar pada keyboard di bawah wastafelnya, bertanya-tanya apakah pindah rumah adalah opsi yang lebih mudah daripada mencoba memahami logika tetangganya.

## Getaran Ungu dan Kedatangan Sang Teknolog

Sistem SMFBD Parnomo menjadi semakin tidak stabil, seperti program yang ditulis dalam *assembly* tanpa dokumentasi. Perintah-perintah yang tadinya bekerja (meskipun aneh) kini menghasilkan efek yang sama sekali berbeda. `CHKPIPE`, misalnya, sekarang tidak hanya menghasilkan bunyi *klik-klak*, tapi juga menyebabkan lampu bohlam di lorong berkedip-kedip mengikuti irama akses *hard disk*.

Puncaknya terjadi ketika Parnomo, dalam upaya untuk "mengoptimalkan struktur direktori hidrolik", memutuskan untuk menjalankan perintah `TREE C:\PLUMBING`. Perintah ini biasanya hanya menampilkan struktur folder di layar. Namun, entah bagaimana, interaksi antara *driver* kartu grafis Trident kuno, *batch file* `PIPA.BAT`, dan logika kontrol *relay*-nya menghasilkan efek yang sama sekali tidak terduga.

Saat pohon direktori pipa mulai tergambar di layar hijau fosfor, getaran aneh mulai terasa. Berawal dari komputer 486 di bawah wastafel, getaran itu merambat melalui kabel-kabel dan kemudian… ke pipa-pipa itu sendiri. Pipa PVC ungu neon yang dibeli Parnomo karena diskon aneh itu mulai berdengung keras, frekuensinya semakin tinggi seiring dengan semakin banyaknya cabang direktori yang ditampilkan di layar. Getarannya begitu kuat hingga gelas-gelas di rak dapur bergemeletuk, dan hamster Comce berlari panik di dalam kandangnya.

"Resonansi harmonik!" seru Parnomo, antara ngeri dan terpesona. "Pipa ungu ini bertindak sebagai… sebagai *sound card* hidrolik!"

Getaran itu menyebabkan kebocoran baru muncul di sambungan-sambungan yang sebelumnya rapat. Air mulai merembes dari bawah lantai, menetes dari langit-langit kamar mandi Bu Ratih, dan bahkan menyembur kecil dari stopkontak listrik (yang secara ceroboh dipasang Parnomo terlalu dekat dengan salah satu *manifold* pipa).

Parnomo panik. Ia mencoba menghentikan perintah `TREE` dengan Ctrl+C, tetapi sistemnya *hang*. Layar membeku, menampilkan sebagian pohon direktori pipa yang tampak mengancam. Getaran pipa ungu terus berlanjut, kini menghasilkan nada siulan melengking yang menyakitkan telinga. Ia mencoba `DEBUG PIPA.SYS`, berharap menemukan *bug* tersembunyi. Yang muncul malah pesan samar di baris paling bawah layar:

`Water pressure paradox detected. System halted.`
`Probable cause: Unexpected Eigenfrequency in PIPE_UV_NEON.DLL`
`Abort, Retry, Ignore, Clog? (A/R/I/C)_`

Sebelum Parnomo sempat memutuskan antara Abort atau Clog (keduanya terdengar sama buruknya), pintu apartemennya digedor keras.

"Pak Parnomo! Buka pintunya! Air masuk ke apartemen saya dari langit-langit!" Suara Bu Ratih terdengar panik bercampur marah.

Di saat yang sama, seorang pemuda dengan seragam biru muda bertuliskan "Joko Tekno - Solusi Pipa Cerdas & IoT" muncul di belakang Bu Ratih, membawa tas perkakas besar dan sebuah tablet.

"Permisi, Ibu Ratih yang panggil?" tanya pemuda itu, Joko "Tekno" Wibisono. Matanya yang cerah langsung menangkap pemandangan Parnomo yang panik di depan komputer berasap samar, dikelilingi genangan air dan pipa-pipa aneh. "Wah, ini kayaknya bukan kebocoran biasa ya?"

Bu Ratih, yang sudah di ambang batas kesabarannya, mendorong Joko masuk. "Cepat perbaiki ini, Mas! Sebelum kita semua hanyut!"

Joko Tekno adalah antitesis Parnomo. Ia muda, antusias dengan teknologi terbaru, dan percaya bahwa semua masalah bisa diselesaikan dengan aplikasi yang tepat atau sensor yang terhubung ke *cloud*. Melihat instalasi Parnomo, rahangnya ternganga.

"Pak… ini… ini apa?" tanyanya, menunjuk ke komputer 486 yang kini mengeluarkan bunyi *zzzt* pelan. "Kenapa ada kabel paralel nyambung ke *stopcock*?"

"Itu SMFBD!" sahut Parnomo defensif, sambil mencoba meniup asap dari *motherboard*. "Sistem Manajemen Fluida Berbasis Direktori. Jauh lebih superior daripada sistem *smart home* kalian yang boros *bandwidth* dan rentan di-*hack*!"

Joko mengeluarkan *drone* mini dari tasnya. "Biar saya cek sumber bocornya pakai ini-" *Drone* itu terbang sebentar, lalu berputar tak menentu dan jatuh ke genangan air dengan percikan kecil. "Aduh! Kayaknya ada interferensi elektromagnetik kuat di sini."

"Tentu saja ada!" Parnomo mendengus. "Itu medan energi murni dari prosesor 486 yang bekerja keras! Teknologi kalian terlalu rapuh!"

Sementara Parnomo dan Joko berdebat tentang keunggulan DOS versus IoT di tengah genangan air yang semakin tinggi, Bu Ratih memperhatikan sesuatu yang aneh. Di antara kekacauan kabel dan pipa di bawah wastafel, tergeletak sebuah disket 3.5 inci berwarna hitam legam. Tidak seperti disket-disket Parnomo yang biasanya dilabeli dengan rapi menggunakan spidol permanen, disket ini hanya memiliki label tulisan tangan kecil yang samar: "Proyek Hydra - Rev 7". Bu Ratih memungut disket itu diam-diam, menyimpannya di saku daster batiknya. Ia merasa pernah melihat simbol hydra itu di suatu tempat, di masa lalu yang sangat, sangat jauh.

## Kiamat Air Bah dan Dalang yang Tersembunyi?

Situasi mencapai titik kritis. Parnomo, dalam keputusasaan terakhirnya, memutuskan untuk mencoba perintah yang paling ditakuti dalam dunia DOS: `DEFRAG`. Tapi bukan sembarang *defrag*. Ia mengetik: `DEFRAG /PIPE=ALL /OPTIMIZE=MAXIMUM_FLOW`.

Komputer 486 itu mengeluarkan serangkaian *bip* protes yang melengking, layarnya berkedip menampilkan pesan "General Protection Fault at Address H2O:B0C0R". Lalu, dengan suara retakan yang mengerikan, pipa PVC ungu neon itu akhirnya menyerah pada getaran resonansi. Sambungan utamanya pecah.

Air menyembur keluar dengan kekuatan dahsyat, bukan lagi tetesan atau rembesan, tapi semburan deras seperti dari hidran kebakaran mini. Dalam hitungan detik, dapur Parnomo berubah menjadi kolam renang dangkal. Air mengalir deras ke bawah pintu, membanjiri koridor, dan tentu saja, semakin deras mengalir ke apartemen Bu Ratih di bawah.

Komputer 486 itu akhirnya mati total, korslet dengan kepulan asap terakhir yang berbau menyengat seperti ozon, karet terbakar, dan sedikit aroma acar dari ember plastik yang kini terapung terbalik. Sistem SMFBD telah menemui ajal hidroliknya.

Di tengah kepanikan, Joko Tekno akhirnya melakukan apa yang seharusnya dilakukan sejak awal. Mengabaikan protes Parnomo tentang "metode barbar", ia meraih kunci Inggris raksasa dari tasnya, mengarungi "kolam" dapur, dan dengan susah payah berhasil menutup katup air utama gedung. Semburan air berhenti, menyisakan keheningan yang basah dan suara tetesan air dari berbagai penjuru.

Parnomo Sidiq duduk termenung di kursi dapurnya yang basah kuyup, menatap nanar pada bangkai komputer 486 dan reruntuhan sistem pipa impiannya. Kegagalan total. Sebuah *crash* sistem dalam skala yang paling harfiah.

Bu Ratih muncul di ambang pintu dapurnya, basah kuyup tapi anehnya tampak tenang. Di tangannya ada dua cangkir kopi instan. "Kopi?" tawarnya. Air yang digunakannya mungkin berasal dari sisa air di pemanas sebelum bencana, atau mungkin dari sumber lain yang tidak diketahui. Kopinya berbau sedikit seperti ozon.

Joko Tekno, sambil mengeringkan tabletnya dengan handuk, mendekat. "Pak Parnomo, Bu Ratih," katanya dengan nada bersemangat. "Saya punya solusi! Kita bisa pasang sistem pipa pintar berbasis *cloud*! Bisa dikontrol pakai aplikasi di HP, ada notifikasi kebocoran *real-time*, analisis penggunaan air-"

Parnomo hanya bergidik mendengarnya. *Cloud*? Aplikasi? Itu terdengar lebih buruk daripada banjir.

Namun, saat Parnomo meratapi kegagalannya, sesuatu yang aneh terjadi. Hamster `COMMAND.COM`, yang kandangnya secara ajaib selamat dari banjir (berada di atas meja), terlihat sedang berdiri dengan kaki belakangnya di depan keyboard mini yang tergeletak di dekat kandang. Hidungnya berkedut-kedut, dan cakarnya yang mungil tampak menekan beberapa tombol secara acak. Di layar monitor CRT yang sudah mati, untuk sesaat terlihat kilatan cahaya hijau redup, menampilkan prompt `C:\>` sebelum benar-benar padam. Apakah mungkin… makhluk pengerat kecil ini ikut andil dalam kekacauan?

Sementara itu, Bu Ratih menyesap kopinya, tatapannya menerawang. Tangannya yang bebas merogoh saku daster, jari-jarinya menyentuh permukaan kasar disket "Proyek Hydra". Senyum tipis yang nyaris tak terlihat tersungging di bibirnya. Mungkin, pikirnya, sudah saatnya menghidupkan kembali beberapa koneksi lama dari era BBS dan modem *dial-up*. Dunia membutuhkan sedikit kekacauan terstruktur sesekali. Atau mungkin, ia hanya senang akhirnya punya alasan kuat untuk meminta ganti rugi perbaikan langit-langit dari Parnomo.

## Epilog: Rencana Cadangan dan Pipa Ungu

Beberapa minggu kemudian, apartemen Parnomo (dan Bu Ratih) sudah kering. Tukang ledeng konvensional (yang dipanggil Joko Tekno) telah memasang kembali sistem pipa standar yang membosankan namun fungsional. Komputer 486 itu tak bisa diselamatkan, menjadi monumen bisu bagi ambisi SMFBD yang gagal.

Parnomo kembali ke rutinitasnya, meskipun dengan semangat yang sedikit berkurang. Ia kini menggunakan laptop *refurbished* dengan Linux (sebuah kompromi yang menyakitkan) untuk sekadar menjelajah forum-forum *retrocomputing*.

Namun, kekalahan itu tidak memadamkan api di dalam dirinya. Di sudut mejanya, di samping tumpukan disket kosong, tergeletak sepotong pipa PVC ungu neon yang patah, diselamatkan dari reruntuhan. Ia sering memandangnya, bukan dengan penyesalan, tapi dengan tatapan penuh perhitungan baru. Resonansi itu… mungkin bisa dimanfaatkan untuk hal lain. Komunikasi data subsonik? Atau mungkin… sistem peringatan dini gempa berbasis pipa?

Ia mulai membuka editor teks di laptopnya, membuat file baru: `SMFBD_V2_OS2_WARP_PLAN.TXT`. Kegagalan hanyalah *bug* dalam program besar kehidupan, pikirnya. Dan setiap *bug* bisa diperbaiki dengan *patch* yang tepat. Atau setidaknya, bisa coba di-*debug*.

Di apartemen sebelah, Bu Ratih sedang duduk di depan komputernya sendiri (sebuah *tower* hitam modern yang tersembunyi rapi di dalam lemari). Di layar tampak jendela terminal hijau klasik, menampilkan koneksi ke sebuah BBS bawah tanah yang sangat rahasia. Ia baru saja selesai mengetik pesan:

`Status Report: Operasi 'DOS Floods' berhasil. Subjek menunjukkan resistensi terhadap teknologi modern, namun infrastruktur target (SMFBD v1) berhasil dinetralisir. Disket 'Hydra Rev 7' berhasil diamankan. Menunggu instruksi fase berikutnya. Salam hangat dari Agen Floppy.`

Ia menekan Enter, dan modem virtualnya mengeluarkan suara *kssh-bzzzt* yang memuaskan. Siapa bilang pensiunan guru kimia tidak bisa bersenang-senang sedikit?

---
**Illustration:** "An absurdly complex network of white and neon purple PVC pipes running under a kitchen sink, connected with wires to a smoking, water-damaged 1990s beige computer (IBM PS/1 style). Water is spraying everywhere. A middle-aged man with thick glasses (Parnomo) looks on in horror and fascination. A hamster named COMMAND.COM wearing a tiny propeller beanie is standing near a keyboard, looking mischievous. A pragmatic-looking older woman (Bu Ratih) stands at the doorway looking exasperated, holding a coffee cup that smells faintly of ozone. A young plumber (Joko Tekno) in a blue uniform holds a giant wrench and looks utterly confused. Dot matrix printouts with DOS error messages litter the wet floor. Style: Detailed cartoon, humorous, slightly chaotic, reminiscent of wacky invention schematics gone wrong."