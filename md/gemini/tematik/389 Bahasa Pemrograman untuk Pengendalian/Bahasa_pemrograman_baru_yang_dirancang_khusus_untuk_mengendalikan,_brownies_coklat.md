# Algoritma Adonan Amburadul

## Kelahiran ChocoFlow dan Kegelisahan Panganwan

Dr. Quentin Quibble bukanlah tipe ilmuwan yang Anda bayangkan menghabiskan waktu di laboratorium steril dengan jas putih bersih dan kacamata pelindung yang berkilauan. Laboratoriumnya lebih mirip persilangan antara dapur nenek yang terlalu antusias dengan bengkel robot amatir yang baru saja meledak. Bau cokelat leleh bercampur samar dengan aroma ozon dari peralatan listrik yang meragukan, dan noda adonan menghiasi hampir setiap permukaan datar, bahkan beberapa permukaan vertikal. Dr. Quibble sendiri, seorang pria bertubuh kurus dengan rambut acak-acakan yang menentang gravitasi dan kacamata tebal yang sering melorot ke ujung hidungnya, lebih sering terlihat memegang spatula daripada tabung reaksi. Beliau lebih suka disebut "Panganwan" – Ilmuwan Pangan – meskipun istilah itu belum secara resmi diakui oleh komunitas ilmiah mana pun, terutama karena komunitas ilmiah cenderung mengabaikan individu yang mencoba memprogram kue.

Obsesi terbaru Dr. Quibble, yang telah menyita sebagian besar waktu bangunnya (dan beberapa waktu tidurnya, terbukti dari coretan diagram alir di sarung bantalnya), adalah sebuah proyek ambisius yang berpotensi merevolusi dunia kuliner, atau setidaknya membuatnya jauh lebih membingungkan: ChocoFlow. Ini bukan sekadar resep baru atau teknik memanggang inovatif. ChocoFlow adalah bahasa pemrograman Turing-complete yang dirancang khusus untuk satu tujuan: mengendalikan perilaku brownies cokelat.

"Grizelda, lihat ini!" seru Dr. Quibble suatu pagi, melambai-lambaikan lembaran kertas penuh kode yang tampak seperti campuran resep kue dan kode assembly. "Aku hampir menyelesaikan modul alignFormation()! Bayangkan, barisan brownies yang sempurna, berbaris seperti tentara cokelat kecil yang patuh!"

Grizelda Pumpernickel, asisten Dr. Quibble yang sudah lama menderita—dan satu-satunya orang yang bersedia bekerja di tengah kekacauan beraroma kakao itu—mengangkat alis dari balik majalah "Pemanggang Profesional Mingguan" edisi terbaru. Grizelda adalah antitesis dari bosnya: praktis, rapi, dan sangat skeptis terhadap segala sesuatu yang melibatkan kata "algoritma" dan "adonan" dalam kalimat yang sama.

"Dokter," katanya dengan nada datar yang diasah oleh pengalaman bertahun-tahun menyaksikan eksperimen makanan yang gagal. "Brownies seharusnya dimakan, bukan diperintah. Apa gunanya membuat mereka berbaris? Apakah Anda berencana melakukan parade militer di atas meja makan?"

"Bukan sekadar berbaris, Grizelda! Ini tentang presisi! Efisiensi! Mengeliminasi faktor acak yang mengganggu dari proses pembuatan kue!" Dr. Quibble mondar-mandir dengan penuh semangat, hampir menabrak tumpukan mangkuk pengaduk berukuran industri. "Dengan ChocoFlow, kita bisa mendefinisikan setiap aspek: tingkat kelembapan (set.moistureLevel(target=0.78)), distribusi keping cokelat (distribute.chips(pattern='FibonacciSpiral')), bahkan—dan ini yang paling menarik—pergerakan pasca-pemanggangan!"

Grizelda menghela napas. "Pergerakan pasca-pemanggangan? Dokter, itu bukan fitur. Itu pertanda brownies Anda mungkin perlu eksorsisme, bukan debugging."

"Omong kosong!" balas Dr. Quibble. "Fungsi migrate() ku, meskipun masih dalam tahap beta, secara teoritis memungkinkan brownies untuk, katakanlah, berpindah dari loyang ke piring saji secara mandiri. Menghemat waktu! Mengurangi kontak manusia! Higienis!"

"Kedengarannya seperti cara cepat untuk membuat brownies berakhir di lantai," gumam Grizelda, kembali ke artikelnya tentang glasir lemon yang sempurna.

Di sudut laboratorium, di samping inkubator adonan yang dimodifikasi dan serangkaian sensor suhu yang terhubung ke komputer Raspberry Pi tua, tergeletak sekantong bahan yang tampak tidak pada tempatnya. Itu adalah sekantong besar kacang kenari yang dibeli Dr. Quibble beberapa minggu lalu dari toko kecil yang aneh di ujung jalan bernama "Keperluan Eksotis Pak Zongo". Pak Zongo sendiri adalah sosok misterius yang mengklaim barang dagangannya berasal dari "sumber-sumber yang tidak terpetakan" dan sering memberikan diskon jika Anda bisa menjawab teka-teki tentang mamalia air tawar. Kacang kenari itu tampak normal, mungkin sedikit lebih berkilau dari biasanya, tetapi Dr. Quibble membelinya karena harganya murah dan Pak Zongo memberinya teka-teki yang sangat mudah tentang berang-berang. Grizelda, yang mencurigai semua yang berasal dari toko itu (terutama setelah insiden 'tepung terigu bernyanyi' tahun lalu), telah menyarankan untuk membuangnya, tetapi Dr. Quibble bersikeras bahwa "kenari adalah kenari," dan berencana menggunakannya dalam batch uji ChocoFlow berikutnya. Kantong itu teronggok di sana, terlupakan untuk sementara waktu, di bawah bayang-bayang ambisi pemrograman sang Panganwan.

## Debugging dengan Sendok dan Bisikan Adonan

Proses pengembangan ChocoFlow adalah pemandangan yang patut disaksikan, meskipun mungkin tidak untuk mereka yang memiliki perut lemah atau penghargaan terhadap metode ilmiah tradisional. Sesi "debugging" seringkali melibatkan Dr. Quibble yang membungkuk di atas loyang brownies segar, mengetik perintah dengan satu tangan di laptop yang diletakkan dengan genting di tepi meja, sementara tangan lainnya memegang sendok kayu besar, siap untuk "mengintervensi secara manual" jika kode berjalan liar.

"Oke, Grizelda, kita coba fungsi swirlPattern.execute(style='baroque', intensity=0.8)," gumam Dr. Quibble, matanya terpaku pada layar.

Di dalam loyang, adonan brownies yang masih cair mulai berputar perlahan, membentuk pola yang samar-samar menyerupai ukiran rumit pada kursi antik.

"Lumayan," komentar Grizelda tanpa antusiasme, sambil mengaduk secangkir teh herbal penenang. "Tapi bukankah lebih mudah menggunakan tusuk sate?"

"Itu tidak menangkap esensinya, Grizelda! Ini tentang kontrol digital atas proses analog! Sekarang, mari kita tingkatkan intensitasnya sedikit... set.intensity(1.5)."

Adonan mulai berputar lebih cepat, lalu lebih cepat lagi, menciptakan pusaran cokelat mini yang mengancam meluap dari loyang.

"Dokter!" seru Grizelda, menunjuk ke arah loyang. "Saya pikir Anda baru saja menciptakan mesin cuci brownies!"

"Sedikit terlalu bersemangat," aku Dr. Quibble, buru-buru mengetik perintah emergency.stop(). Pusaran itu melambat, meninggalkan pola abstrak yang lebih mirip tumpahan kopi daripada seni barok. "Catatan: periksa batas atas parameter intensitas."

Namun, di tengah eksperimen yang dapat diprediksi ini, mulai muncul keanehan yang tidak dapat dijelaskan oleh bug sederhana atau kesalahan ketik. Suatu sore, saat menguji fungsi bake.uniformHeatDistribution(), salah satu brownies di sudut loyang tiba-tiba melompat sekitar satu sentimeter ke udara sebelum mendarat kembali dengan bunyi plop lembut.

"Apa itu tadi?" tanya Grizelda, menyipitkan matanya.

"Anomali sensorik," jawab Dr. Quibble cepat, meskipun dia tampak sedikit bingung. "Mungkin gelembung udara yang tidak biasa."

Tetapi anomali terus terjadi. Beberapa hari kemudian, saat mencoba coolDown.sequence(ambient=true), seluruh baris brownies bergeser serempak ke kiri, seolah-olah mencoba menghindari sesuatu. Di lain waktu, Grizelda bersumpah dia mendengar suara mendesis pelan dari arah oven setelah Dr. Quibble menjalankan skrip enhance.aroma(profile='nostalgia'), meskipun Dr. Quibble menepisnya sebagai suara sistem pendingin oven yang sudah tua.

Yang paling meresahkan adalah insiden dengan fungsi integrate.nuts(type='walnut', distribution='randomizedGrid'). Dr. Quibble memutuskan untuk akhirnya menggunakan kacang kenari dari toko Pak Zongo. Dia menuangkan segenggam ke dalam dispenser otomatis yang terhubung ke sistem ChocoFlow. Saat perintah dijalankan, kacang-kacang itu jatuh ke dalam adonan seperti yang diharapkan. Namun, beberapa detik kemudian, brownies di bawah kacang-kacang itu mulai berdenyut samar, hampir tidak terlihat.

"Dokter, lihat!" bisik Grizelda, menunjuk dengan hati-hati.

Dr. Quibble mendekat, kacamatanya melorot. "Menarik... fluktuasi densitas adonan yang tidak terduga saat bersentuhan dengan... hmm." Dia mengetuk-ngetuk dagunya. "Mungkin reaksi kimia minor antara minyak kenari dan emulsifier kakao pada frekuensi komputasi tertentu? Perlu diselidiki nanti."

Dia terlalu bersemangat dengan potensi ChocoFlow untuk terlalu khawatir tentang keanehan kecil ini. Dia mulai berbicara tentang membawa penemuannya ke publik, mendemonstrasikannya di panggung terbesar di dunia inovasi kuliner: Konferensi Internasional Inovasi Kue Kering dan Sereal Sarapan Tahunan ke-37 (KIKSST-37).

"KIKSST-37?" Grizelda tampak ngeri. "Dokter, itu bukan tempat untuk mendemonstrasikan kode beta yang membuat brownies melompat. Itu tempat di mana orang-orang berdebat sengit tentang rasio remah optimal pada sereal jagung dan memperebutkan gelar 'Croissant Paling Berkelanjutan'. Mereka akan memakan Anda hidup-hidup... atau setidaknya brownies Anda."

"Omong kosong, Grizelda! Ini akan menjadi kemenangan!" seru Dr. Quibble. "Dunia harus melihat masa depan penganan panggang! Aku akan menyiapkan presentasi. Kau siapkan batch brownies terbesar kita!"

Grizelda hanya bisa menghela napas lagi, firasat buruk mulai menggumpal di perutnya seperti adonan yang terlalu banyak diaduk. Dia melirik ke arah kantong kacang kenari Pak Zongo yang sekarang setengah kosong, dan untuk sesaat, dia merasa seolah-olah salah satu kacang di dalamnya balas menatapnya. Dia menggelengkan kepalanya. Terlalu banyak menghirup uap cokelat, pikirnya. Tapi firasat itu tetap ada.

## Bencana Manis di Panggung KIKSST-37

Konferensi Internasional Inovasi Kue Kering dan Sereal Sarapan Tahunan ke-37 diadakan di sebuah pusat konvensi megah yang interiornya didekorasi dengan patung-patung raksasa berbentuk pretzel dan air mancur yang mengalirkan susu rendah lemak (setidaknya itulah klaim brosurnya). Udara dipenuhi aroma persaingan yang tajam, diselingi bau vanila, kayu manis, dan ambisi yang dipanggang berlebihan. Para peserta, campuran koki pastry pemenang penghargaan, insinyur makanan dengan tatapan kosong, dan eksekutif pemasaran sereal yang terlalu bersemangat, berkeliaran di aula pameran, mencicipi sampel keripik gandum rasa baru atau mendiskusikan terobosan terbaru dalam teknologi pengemasan biskuit kedap udara.

Dr. Quentin Quibble, dengan jas labnya yang sedikit kusut dan dasi kupu-kupu bermotif sendok garpu, tampak tidak pada tempatnya sekaligus sangat bersemangat. Dia mondar-mandir di belakang panggung ruang presentasi utama, memeriksa koneksi laptopnya ke proyektor dan ke antarmuka nirkabel yang terhubung ke loyang brownies raksasa yang ditutupi kain beludru merah. Grizelda berdiri di sampingnya, memegang alat pemadam api kecil ("Hanya untuk berjaga-jaga," gumamnya) dan ekspresi pasrah.

"Ingat, Dokter," bisik Grizelda untuk terakhir kalinya. "Tetap pada fungsi dasar. alignFormation(), mungkin sedikit swirlPattern(). Jangan sentuh migrate() itu. Demi semua yang suci dan mengandung gluten, jangan sentuh migrate()."

"Tentu saja, Grizelda, tentu saja," kata Dr. Quibble, meskipun matanya bersinar dengan kegembiraan seorang penemu di ambang pengungkapan besar. "Tapi bayangkan dampak dramatisnya jika mereka meluncur dari loyang ke piring juri secara otomatis!"

"Saya membayangkannya, Dokter. Saya membayangkan tuntutan hukum," balas Grizelda datar.

Saatnya tiba. Pembawa acara, seorang pria dengan senyum permanen dan rambut yang disisir ke belakang dengan gel beraroma maple, memperkenalkan Dr. Quibble dengan antusiasme yang dibuat-buat. "Dan sekarang, hadirin sekalian, bersiaplah untuk menyaksikan masa depan penganan panggang! Seorang visioner sejati, seorang pelopor di persimpangan jalan kode dan kakao! Sambutlah... Dr. Quentin Quibble dan penemuannya yang luar biasa, ChocoFlow!"

Dr. Quibble melangkah ke atas panggung diiringi tepuk tangan sopan. Dia memulai presentasinya, menjelaskan filosofi di balik ChocoFlow, potensi pasar (yang sebagian besar dibuat-buat), dan keindahan kontrol algoritmik atas proses yang dulunya dianggap sebagai seni. Para penonton tampak tertarik, meskipun beberapa terlihat lebih fokus pada sampel gratis kue jahe di meja sebelah.

"Dan sekarang," kata Dr. Quibble, mencapai puncak presentasinya. "Untuk demonstrasi langsung!"

Dia menarik kain beludru merah, memperlihatkan loyang besar berisi lusinan brownies yang tampak lezat, dipanggang sempurna, dan berkilauan menggoda di bawah sorotan lampu panggung. Ada keheningan penuh harap di ruangan itu.

"Perintah pertama: ChocoFlow.execute(task='alignFormation', pattern='grid', spacing=2cm)!" seru Dr. Quibble sambil menekan tombol Enter dengan penuh gaya.

Di dalam loyang, brownies mulai bergerak perlahan namun pasti, meluncur melintasi permukaan loyang yang sedikit berminyak, membentuk kisi-kisi yang rapi dan presisi. Ada gumaman kagum dari penonton. Beberapa bahkan berhenti mengunyah kue jahe mereka.

"Luar biasa!" lanjut Dr. Quibble, semakin percaya diri. "Sekarang, sedikit gaya! ChocoFlow.execute(task='performWave', direction='horizontal', amplitude=low)!"

Barisan brownies mulai bergerak naik turun secara berurutan, menciptakan efek gelombang lembut yang mengalir melintasi loyang. Tepuk tangan terdengar lebih keras kali ini. Bahkan Grizelda di belakang panggung tersenyum tipis. Mungkin ini tidak akan menjadi bencana total.

Tapi kemudian, entah dari mana, layar laptop Dr. Quibble berkedip. Sebuah pesan kesalahan samar muncul sesaat sebelum menghilang: Error 734: Kernel Panic - Unexpected Nut Interaction Detected. Dr. Quibble, dalam kegembiraannya, tidak menyadarinya. Dia memutuskan untuk mengambil risiko.

"Dan sekarang, hadirin sekalian, untuk grand final!" serunya. "Fungsi yang akan mengubah cara kita menyajikan makanan penutup selamanya! ChocoFlow.core.activate(module='migration', target='judgesTable', speed='cautious')!"

Dia menekan Enter.

Keheningan.

Lalu, kekacauan.

Brownies tidak meluncur dengan anggun ke meja juri. Sebaliknya, mereka mulai bergetar hebat. Mata mereka (atau setidaknya, titik di mana mata seharusnya berada jika brownies punya mata) seolah bersinar merah redup. Kacang kenari Pak Zongo di dalamnya tampak berdenyut dengan energi aneh.

Kemudian, mereka melompat.

Bukan lompatan kecil seperti di laboratorium. Ini adalah lompatan bertenaga tinggi, didorong oleh kekuatan yang tidak diketahui. Brownies meluncur keluar dari loyang seperti proyektil cokelat, memantul dari panggung, dan mendarat di antara penonton yang terkejut. Beberapa mulai mengejar juri yang berteriak panik, yang mencoba menangkis serangan manis itu dengan papan nilai mereka. Yang lain mulai memanjat tirai panggung. Sekelompok brownies pemberontak berkumpul di dinding belakang dan, menggunakan remah-remah mereka sendiri sebagai medium, mulai membentuk kata-kata: "B. E. B. A. S. K. A. N. K. A. M. I."

Dr. Quibble berdiri terpaku di tengah panggung, laptopnya sekarang menampilkan layar biru kematian versi cokelat. "Tapi... tapi kodenya sempurna!" gagapnya. "Logikanya tidak bercela!"

Grizelda, melihat impian terburuknya menjadi kenyataan, akhirnya bertindak. Dia menyambar jaring kupu-kupu besar yang entah bagaimana berhasil dia selundupkan melewati keamanan ("Untuk menangkap ide-ide liar," dia menjelaskan kepada penjaga yang bingung) dan mulai mencoba menangkap brownies yang mengamuk. Itu adalah pemandangan surealis: seorang wanita paruh baya yang tampak serius mengayunkan jaring kupu-kupu ke arah makanan penutup yang memberontak di tengah kekacauan konferensi kue kering.

Di tengah keributan, tak seorang pun memperhatikan sosok kecil yang menyelinap keluar dari pintu belakang ruang presentasi. Sosok itu adalah Pak Zongo, pemilik toko Keperluan Eksotis, dengan senyum tipis di wajahnya. Di tangannya tergenggam sebuah perangkat kecil yang tampak seperti remot kontrol TV tua, dengan satu tombol besar bertuliskan: AKTIVASI KENARI. Dia menekan tombol itu sekali lagi untuk memastikan, lalu menghilang ke keramaian aula pameran, menuju stan sereal gandum utuh organik.

## Investigasi Renyah dan Kenari Konspirasi

Keesokan harinya, laboratorium Dr. Quibble tampak lebih kacau dari biasanya, yang merupakan pencapaian tersendiri. Sisa-sisa brownies yang berhasil diselamatkan dari KIKSST-37 (kebanyakan ditangkap oleh Grizelda, beberapa menyerah secara sukarela setelah menyadari dunia luar tidak seluruhnya terbuat dari gula) teronggok di atas nampan, beberapa masih menunjukkan tanda-tanda samar kedutan otonom. Dr. Quibble duduk membungkuk di depan komputernya, rambutnya lebih acak-acakan dari biasanya, menatap baris-baris kode ChocoFlow dengan tatapan putus asa seorang pria yang dunianya baru saja runtuh—atau setidaknya, ditutupi remah-remah pemberontak.

"Aku tidak mengerti, Grizelda," keluhnya, mengusap wajahnya yang lelah. "Aku sudah memeriksa lognya berulang kali. Tidak ada bug fatal. Tidak ada loop tak terbatas. Fungsi migrate() memang dipanggil, tapi seharusnya hanya menghasilkan pergerakan terkontrol, bukan... bukan invasi kue!"

Grizelda, sambil menyapu remah-remah dari keyboard cadangan, mendengus. "Mungkin brownies hanya tidak suka diperintah, Dokter. Mungkin mereka mendambakan kebebasan, keinginan untuk hancur di mulut seseorang sesuai kehendak mereka sendiri, bukan algoritma Anda."

"Itu tidak rasional!" bantah Dr. Quibble. "Brownies tidak memiliki kehendak bebas! Mereka adalah campuran tepung, gula, mentega, dan kakao! Mungkin... mungkin ini sabotase!" Matanya tiba-tiba menyala. "Ya! Itu pasti! Pesaing! Perusahaan Biskuit Bionik itu! Aku yakin mereka menyusup ke sistemku!"

Dia mulai mengetik dengan panik, mencari jejak intrusi digital, celah keamanan, atau tanda-tanda kode jahat yang disuntikkan oleh rival korporatnya yang (sejujurnya) mungkin lebih tertarik pada umur simpan kue daripada membuatnya menari. Grizelda memperhatikan bosnya dengan skeptis. Teori sabotase tampak sama tidak masuk akalnya dengan brownies yang memiliki kesadaran politik.

Saat Dr. Quibble tersesat dalam labirin paranoia digitalnya, Grizelda mulai membersihkan area kerja. Dia mengumpulkan kantong kosong bekas kacang kenari Pak Zongo untuk dibuang. Saat dia mengangkatnya, sesuatu yang kecil dan keras jatuh ke lantai dengan bunyi klik pelan. Dia membungkuk untuk mengambilnya. Itu bukan kacang kenari.

Benda itu kecil, logam, dan berbentuk seperti kenari tiruan yang sangat detail, tetapi dengan jahitan halus di sekelilingnya dan lensa kecil yang hampir tak terlihat di salah satu ujungnya. Dengan hati-hati, dia membukanya. Di dalamnya bukan inti kacang yang lezat, melainkan sirkuit mini yang rumit dan baterai seukuran kancing. Itu adalah pemancar mikro.

"Dokter," panggil Grizelda pelan, menyela pencarian Dr. Quibble akan mata-mata biskuit. "Saya pikir saya menemukan 'bug' Anda."

Dr. Quibble berbalik, melihat kenari palsu di tangan Grizelda. Matanya melebar di balik kacamatanya. Dia mengambilnya, memeriksanya dengan kaca pembesar yang biasa dia gunakan untuk memeriksa tekstur remah.

"Luar biasa..." bisiknya. "Ini... ini teknologi yang canggih. Jauh melampaui apa pun yang dimiliki Biskuit Bionik. Frekuensi ini... sepertinya dirancang untuk berinteraksi dengan... dengan struktur molekuler tertentu dalam adonan saat terkena medan energi komputasi ChocoFlow!"

"Jadi, bukan kode Anda yang salah?" tanya Grizelda.

"Tidak sepenuhnya," gumam Dr. Quibble, pikirannya berpacu. "Kode saya adalah pemicunya. Tapi reaksinya... itu disebabkan oleh benda ini. Seseorang menukar kacang kenari asli dengan ini! Seseorang... atau sesuatu... ingin ChocoFlow lepas kendali."

"Pak Zongo," kata Grizelda tegas. "Toko Keperluan Eksotis. Kacang kenari itu."

Dr. Quibble menatap Grizelda, lalu ke kenari palsu, lalu ke sisa-sisa brownies yang tampak polos di atas nampan. Wajahnya berubah dari kebingungan menjadi kemarahan, lalu menjadi sesuatu yang lain—sesuatu yang tampak seperti... inspirasi berbahaya.

"Sabotase..." ulangnya pelan. "Tapi sabotase yang begitu elegan... begitu... inovatif." Dia mulai mondar-mandir lagi, kali ini dengan energi baru. "Mereka mencoba menghentikanku, Grizelda! Mereka takut pada potensi ChocoFlow! Tapi mereka salah! Mereka tidak melihat gambaran besarnya!"

"Gambaran besarnya melibatkan brownies yang tidak mencoba mengambil alih dunia, Dokter," kata Grizelda hati-hati.

"Justru itu!" seru Dr. Quibble. "Jika sinyal eksternal ini dapat menyebabkan reaksi seperti itu... bayangkan jika kita yang mengendalikannya! Kita bisa memodifikasi ChocoFlow untuk berinteraksi dengan sinyal ini! Kita tidak hanya akan membuat brownies berbaris... kita bisa membuat pasukan brownies!"

Grizelda memejamkan matanya. "Pasukan brownies untuk apa, Dokter?"

"Keamanan! Pengawasan! Hiburan!" Dr. Quibble melambaikan tangannya dengan antusias. "Bayangkan: Brownies Penjaga Keamanan Berbasis ChocoFlow! Mereka bisa berpatroli di perimeter properti! Atau Brownies Penari Latar Otomatis untuk produksi teater! Kemungkinannya tak terbatas!"

Dia kembali ke komputernya, bukan untuk menghapus fungsi migrate() atau memperbaiki bug, tetapi untuk mulai merancang modul baru: interface.externalSignal(protocol='ZongoNutV1'), execute.patrolPattern(aggressiveness=medium), synchronize.choreography(style='jazzHands').

Grizelda Pumpernickel berdiri di tengah laboratorium yang berantakan, dikelilingi oleh sisa-sisa ambisi kuliner yang salah arah dan bukti konspirasi kacang. Dia melihat ke arah Dr. Quibble yang sekali lagi tenggelam dalam dunianya sendiri, lalu ke brownies yang tampak lelah di atas nampan. Dengan desahan panjang, dia mengambil salah satu brownies (yang tidak memiliki kenari di dalamnya, dia memastikan), dan menggigitnya. Rasanya enak. Setidaknya beberapa hal masih masuk akal di dunia ini. Meskipun, dia tidak bisa menghilangkan perasaan bahwa siklus kekacauan manis ini baru saja dimulai. Dan entah kenapa, dia merasa perlu memeriksa semua kacang di dapur rumahnya malam itu.

---

**Illustration:** "An eccentric, wild-haired scientist (Dr. Quibble) frantically typing on a laptop perched precariously on a convention stage podium, while behind him, dozens of chocolate brownies with tiny, glowing red spots (walnuts) are chaotically leaping off a giant baking tray, chasing panicked judges in suits, and climbing the stage curtains. A stern-looking woman (Grizelda) is in the foreground, ineptly trying to catch the rogue brownies with a large butterfly net amidst the chaos of the panicked baking conference (KIKSST-37)."
