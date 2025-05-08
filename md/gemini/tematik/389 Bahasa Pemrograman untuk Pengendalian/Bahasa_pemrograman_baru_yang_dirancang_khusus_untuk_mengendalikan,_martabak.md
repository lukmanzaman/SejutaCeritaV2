# Kode Legit Nan Kacau Balau

## Prolog: Ambisi di Balik Wajan

Semua ini, tentu saja, adalah salah Profesor Arquimedes Panggabean. Atau mungkin salah saya, Baskoro Adiwijaya, yang dengan naifnya menerima tawaran pekerjaan sebagai "Asisten Riset Kuliner Komputasional Tingkat Pemula" dengan gaji yang mencurigakan tingginya dan tunjangan berupa pasokan biskuit jahe tak terbatas. Tapi menyalahkan diri sendiri itu kurang dramatis, jadi mari kita sepakati saja: ini salah Profesor.

Profesor Arquimedes adalah tipe ilmuwan yang fotonya di buku tahunan mungkin akan menampilkan senyum lebar diapit dua tabung reaksi yang berasap mencurigakan. Rambutnya berdiri menantang gravitasi, kacamatanya sering melorot ke ujung hidung, dan antusiasmenya terhadap ide-ide paling gila hanya bisa disaingi oleh kecenderungannya melupakan di mana ia meletakkan kunci laboratorium (atau, pada satu kesempatan yang mengkhawatirkan, kunci dari konsep ruang dan waktu itu sendiri, tapi itu cerita lain).

Proyek terbarunya, yang menyita seluruh perhatiannya selama enam bulan terakhir dan menyebabkan tumpukan piring kotor di wastafel lab mencapai ketinggian yang mengkhawatirkan secara geologis, adalah MartabakScript. Ya, Anda tidak salah baca. Sebuah bahasa pemrograman yang dirancang dengan satu tujuan mulia: mengendalikan setiap aspek pembuatan martabak, dari kekentalan adonan hingga presisi taburan meses, keju, kacang, wijen, dan—ini bagian favorit Profesor—sebuah fitur eksperimental bernama randomizeTopping(intensity='mild_surprise' | 'sheer_panic' | 'cosmic_bewilderment').

"Bayangkan, Baskoro!" serunya suatu pagi, nyaris menumpahkan kopi ke motherboard cadangan yang tergeletak di meja sarapan. "Martabak yang sempurna, setiap saat! Tidak ada lagi perdebatan 'terlalu manis', 'kurang ngembang', 'kejunya kok pelit amat?' Kita akan mencapai Utopia Martabak! Sebuah era baru kelezatan terprogram!"

Saya, sambil mengunyah biskuit jahe kesembilan belas saya sebelum jam 9 pagi, hanya bisa mengangguk antusias. Saat itu, saya belum menyadari bahwa jalan menuju Utopia Martabak dilapisi dengan bug tak terduga, adonan yang menolak bekerja sama, dan potensi pemberontakan topping skala penuh. Narasi ini, yang saya susun dari catatan laboratorium, serpihan kode, dan ingatan yang sedikit kabur oleh aroma mentega cair dan kepanikan, adalah upaya saya untuk memahami apa yang sebenarnya terjadi. Percayalah, ini jauh lebih rumit daripada sekadar if (lapar) then buatMartabak(). Profesor selalu bersikeras bahwa MartabakScript adalah puncak rekayasa perangkat lunak kuliner. Saya? Saya mulai curiga bahwa bahasa ini lebih banyak 'Script' daripada 'Martabak'-nya, dan 'Script' itu ditulis oleh komedian kosmik yang sedang mabuk.

## Sintaks Manis dan Fungsi Aneh

Laboratorium Profesor Arquimedes lebih mirip persilangan antara dapur industri yang salah belok ke toko barang antik elektronik dan tempat kejadian perkara ledakan pabrik tepung terigu. Kabel-kabel menjuntai seperti liana logam, menghubungkan komputer-komputer tua yang berdengung dengan wajan martabak modifikasi, dispenser topping otomatis yang tampak mengancam, dan sebuah robot lengan raksasa bernama "Adon-Tron 5000" yang tugas utamanya adalah mengaduk adonan dengan kecepatan dan presisi yang membuat koki mana pun merasa inferior, atau setidaknya sangat pusing.

Di tengah kekacauan terorganisir ini, MartabakScript dilahirkan. Sintaksnya, harus saya akui, cukup... unik. Alih-alih menggunakan kurung kurawal {} yang membosankan, Profesor memilih menggunakan simbol irisan martabak (| dan |). Variabel seringkali diberi nama deskriptif yang berlebihan seperti tingkatKemalasanUntukMenambahKeju atau probabilitasWijenNyangkutDiGigi. Pernyataan kondisionalnya puitis sekaligus membingungkan:
    
    
          TRY_ADONAN {
      set adonan.kekentalan = calculateViscosity(tepung.terigu_segitiga_biru, telur.ayam_kampung_bahagia, air.mineral_pegunungan_mistis);
      set adonan.fermentasi.waktu = 60 * minutes;
    
      WHILE (adonan.mengembang < target.fluffiness_level) {
        wait(5 * seconds);
        print("Adonan, ayo dong ngembang!"); // Fitur motivasi adonan, masih tahap beta.
      }
    
      pourToWajan(wajan.nomor_3, panas.api_biru_tenang);
    
    } CATCH (AdonanBantatError e) {
      logError("Gagal maning son, adonan bantat: " + e.message);
      orderPizza(); // Rencana cadangan universal.
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Martabakscript

IGNORE_WHEN_COPYING_END

Yang paling menarik sekaligus paling sering membuat saya sakit kepala adalah modul ToppingEngine. Di sinilah fitur randomizeTopping berada, sebuah algoritma kompleks yang seharusnya menghasilkan kombinasi topping yang mengejutkan namun tetap harmonis. Namun, ada satu baris kode yang selalu membuat bulu kuduk saya berdiri, tersembunyi di antara deklarasi variabel untuk cokelat dan keju:

private static final EKSTRAK_RAHASIA = loadIngredient("data/bahan_eksotis/kersen_bulan_purnama_batch_007.ingr");

Saya pernah bertanya pada Profesor tentang EKSTRAK_RAHASIA ini. Beliau hanya tersenyum misterius, mengelap kacamatanya dengan ujung jas labnya yang bernoda adonan, dan berkata, "Ah, Baskoro, itu sentuhan je ne sais quoi! Sedikit misteri untuk menjaga agar martabak kita tidak terlalu bisa ditebak. Seperti taburan enigma di atas lautan keju!"

Pernyataan itu tidak menenangkan saya sama sekali. Terutama karena batch 007 dari ekstrak apa pun biasanya tidak berakhir baik dalam film-film yang pernah saya tonton.

Selain itu, Profesor juga sedang mengembangkan ekstensi bahasa yang disebut "SambalTalk", yang katanya dirancang untuk menangani varian martabak telur dan tingkat kepedasan isian daging cincang. Saya belum berani melihat kodenya.

Seorang skeptis utama terhadap seluruh usaha ini adalah Marni, pemilik warung martabak legendaris "Marni Jaya" di ujung jalan. Seorang wanita paruh baya dengan lengan sekokoh pengaduk beton dan tatapan setajam pisau pemotong martabak, Marni menganggap MartabakScript sebagai penghinaan terhadap seni leluhur permartabakan.

"Komputer mau ngatur keju?" cibirnya saat Profesor dengan bangga mendemonstrasikan Adon-Tron 5000 menuang adonan dengan presisi milimeter. "Komputer tahu apa soal perasaan? Soal kapan adonan itu merasa siap? Soal jiwa dari taburan meses? Halah, Mas Profesor, mending sampeyan bikin program buat ngitung utang pelanggan saya saja!"

Profesor hanya tertawa, menganggapnya sebagai kritik konstruktif dari seorang praktisi tradisional. "Anda akan lihat, Bu Marni! MartabakScript akan merevolusi industri ini! Bahkan mungkin bisa membuat martabak yang bisa melipat dirinya sendiri!"

Marni hanya mendengus, menyeka tangannya di celemek, dan bergumam, "Saya lebih khawatir martabaknya nanti malah minta dilipat, Mas."

Saat itu, saya pikir Marni hanya bercanda. Oh, betapa salahnya saya.

## Demonstrasi Kecamatan dan Anomali Adonan

Kesempatan emas—atau mungkin kesempatan perunggu berlapis timah—datang ketika Kecamatan Suka Asri mengumumkan "Festival Martabak Tahunan ke-3". Ini adalah ajang bergengsi di mana para maestro martabak lokal bersaing memperebutkan Piala Bergilir Lurah dan hak membual selama setahun penuh. Profesor Arquimedes melihat ini sebagai panggung sempurna untuk memperkenalkan MartabakScript kepada dunia (atau setidaknya kepada warga Suka Asri).

"Kita akan membuat entri yang tak terlupakan, Baskoro!" serunya, matanya berbinar seperti lampu LED RGB. "Kita akan memprogram Martabak 'Simfoni Rasa Nusantara 2.0'! Adonan yang mengembang sempurna, topping yang presisi, dan... kejutan!"

"Kejutan apa, Prof?" tanya saya hati-hati, teringat pada EKSTRAK_RAHASIA dan parameter cosmic_bewilderment.

"Kita akan gunakan randomizeTopping dengan intensitas... 'mild_surprise'!" jawabnya, seolah itu adalah ide paling konservatif di dunia. "Hanya sedikit sentuhan tak terduga. Mungkin kombinasi keju-coklat-pisang-blueberry? Atau kacang-wijen-nangka-krim asam? Sistem yang akan menentukan!"

Persiapan berjalan lancar, dalam artian tidak ada kebakaran besar atau robot yang mencoba mengambil alih dunia (belum). Adon-Tron 5000 bekerja tanpa lelah, mencampur bahan-bahan sesuai spesifikasi MartabakScript. Profesor mengetik kode dengan kecepatan kilat, menambahkan komentar-komentar seperti // Semoga ini berhasil dan // Jangan sentuh bagian ini, Baskoro, serius. Saya bertugas memastikan pasokan biskuit jahe tidak habis dan sesekali menyeka keringat dari dahi Profesor dengan lap microfiber anti-statis.

Hari H festival tiba. Lapangan kecamatan dipenuhi aroma gula gosong, mentega cair, dan ambisi kuliner. Stan kami, yang menampilkan Adon-Tron 5000 yang berkilauan dan layar besar yang menampilkan baris-baris kode MartabakScript secara real-time, menarik banyak perhatian. Marni, yang stannya berada tepat di seberang kami dengan spanduk sederhana bertuliskan "Martabak Marni Jaya: Rasa Nggak Pernah Bohong (Tidak Pakai Kode)", menatap kami dengan campuran kasihan dan geli.

"Baiklah, Adon-Tron, Baskoro, semuanya siap?" Profesor menggosok kedua tangannya. "Mari kita mulai kompilasi Simfoni Rasa Nusantara 2.0!"

Dia menekan tombol Enter dengan gaya dramatis. Komputer berdengung. Adon-Tron mulai menuangkan adonan ke wajan panas raksasa yang kami bawa. Di layar, kode berjalan mulus.
    
    
          Executing MartabakJob: SimfoniRasaNusantara_v2.0 ...
    Initializing AdonanModule v3.14...
    Mixing ingredients: Tepung Segitiga Biru, Telur Ayam Kampung Bahagia, Air Mineral Pegunungan Mistis, EKSTRAK_RAHASIA (Batch 007)...
    Checking fluffiness target... Target achieved. Fluffiness level: 9.8/10 (Almost divine).
    Pouring adonan to wajan WajanBesar01... Success.
    Heating phase initiated... Optimal heat distribution achieved.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Martabakscript

IGNORE_WHEN_COPYING_END

Semua tampak normal. Terlalu normal. Saya melirik Marni, yang sedang dengan santai melipat martabak keju-coklat klasiknya. Dia menangkap pandangan saya dan mengangkat alis, seolah berkata, "Tunggu saja."

Lalu, keanehan pertama muncul. Di bagian ToppingEngine, saat fungsi randomizeTopping(intensity='mild_surprise') dipanggil, layar berkedip sejenak.
    
    
          Engaging ToppingEngine v.Arjuna...
    Selecting base toppings: KejuKraftParutOptimal, MesesCeresPremium...
    Calculating randomizer vector with intensity 'mild_surprise'...
    Vector calculated: [0.7 Keju, 0.6 Meses, 0.3 KacangSangrai, 0.1 WijenHitam, 0.8 PisangRajaSlice, -0.2 ???]
    WARNING: Negative topping coefficient detected for unknown ingredient '???' sourced from EKSTRAK_RAHASIA. Attempting to normalize...
    Normalization failed. Proceeding with unpredictable topping sequence...
    Applying toppings...
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Martabakscript

IGNORE_WHEN_COPYING_END

"Profesor," bisik saya, "Apa itu 'negative topping coefficient'?"

"Ah, itu?" Profesor melambai santai. "Mungkin hanya noise data. Algoritmanya cukup canggih untuk mengatasinya. Jangan khawatir, Baskoro. Mild surprise, ingat?"

Tapi kemudian, Adon-Tron mulai menaburkan topping. Keju, meses, kacang, wijen, pisang... semuanya presisi. Tapi kemudian, lengan robot itu berhenti sejenak di atas martabak, lalu mulai bergerak dengan pola yang aneh. Alih-alih menaburkan sesuatu, noselnya tampak menyedot sedikit keju dari satu sisi dan memindahkannya ke sisi lain. Lalu, ia mengambil beberapa butir meses dan mengaturnya membentuk... spiral?

"Profesor, lihat!" seru saya.

"Menarik!" gumam Profesor, mendekat ke layar. "Algoritmanya mencoba... menyeimbangkan rasa secara dinamis? Atau mungkin... berkreasi?"

Para juri mulai mendekat ke stan kami. Pak Lurah, seorang pria berperut buncit dengan kumis mengesankan, tampak penasaran.

"Wah, canggih sekali ini, Profesor!" kata Pak Lurah. "Martabak pakai robot! Ini toppingnya kok kayak diatur jadi bentuk galaksi?"

Sebelum Profesor bisa menjawab, sesuatu yang lebih aneh terjadi. Martabak di wajan, yang sudah setengah matang, mulai bergetar pelan. Bukan getaran karena panas, tapi getaran ritmis. Dan dari tengah adonan yang menggelembung, terdengar suara mendesis pelan, hampir seperti... bisikan?

"Apakah martabak memang seharusnya bersuara, Prof?" tanya salah satu juri, seorang ibu-ibu sosialita dengan kacamata hitam di dalam ruangan.

"Tentu saja tidak!" Profesor mulai tampak sedikit panik. Dia mengetik beberapa perintah darurat. "Mungkin ada sedikit... resonansi akustik dari frekuensi prosesor Adon-Tron yang berinteraksi dengan struktur gluten adonan..."

// Function bisikanMisteriusHandler() not found. Panic level rising. muncul sekilas di log debug sebelum dihapus oleh Profesor.

Marni di seberang sana menggelengkan kepala perlahan, senyum tipis tersungging di bibirnya.

Getaran semakin kuat. Pola spiral meses mulai berputar perlahan. Dan bau aneh mulai menguar—bukan bau martabak biasa, tapi bau seperti ozon setelah badai petir bercampur aroma samar buah kersen.

"Saya rasa," kata saya dengan suara tercekat, menunjuk ke arah wajan, "Intensitasnya bukan 'mild surprise' lagi, Prof. Ini sudah masuk ke ranah 'sheer panic'."

Profesor menelan ludah. "Mungkin... mungkin ada sedikit kesalahan pembulatan di algoritma vektor toppingnya."

Saat itulah martabak itu... terangkat sedikit dari wajan. Hanya beberapa milimeter, tapi cukup untuk membuat semua orang terdiam. Martabak Simfoni Rasa Nusantara 2.0, yang ditenagai oleh MartabakScript dan sentuhan misterius Ekstrak Kersen Bulan Purnama, memutuskan untuk menentang hukum gravitasi dasar.

## Pemberontakan Topping dan Kekacauan Terprogram

Keheningan pecah menjadi gumaman kolektif, lalu tawa gugup, dan akhirnya jeritan kecil ketika martabak itu melayang stabil sekitar sepuluh sentimeter di atas wajan. Topping spiralnya kini berputar lebih cepat, mengeluarkan percikan kecil berwarna biru kehijauan.

"Astaga!" pekik ibu sosialita juri, menjatuhkan tas tangannya.  
"Ini... bagian dari pertunjukan, kan, Profesor?" tanya Pak Lurah, mencoba terdengar tenang, tapi keringat mulai membasahi dahinya.

"Tentu... tentu saja!" sahut Profesor dengan nada yang terlalu tinggi. Dia panik mengetik di keyboard. "Ini adalah... demonstrasi teknologi anti-gravitasi kuliner terbaru kami! Menggunakan... medan elektromagnetik yang dihasilkan oleh interaksi ion keju dan... fluktuasi kuantum meses!"

Saya menatapnya tak percaya. Dia jelas mengarang semua itu. Tapi di layar, kode MartabakScript tampak sama bingungnya.
    
    
          ERROR: PhysicsEngine.applyGravity() returned FALSE. Possible anomaly detected.
    WARNING: ToppingEngine reports unauthorized kinetic activity. Topping RPM exceeds safety limits.
    Querying AdonanModule... Adonan reports feeling 'strangely buoyant'.
    Initiating EmergencyShutdownProcedure_v1.alpha... FAILED. Command rejected by Martabak Core.
    REASON: Martabak Core is currently busy 'ascending'.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Martabakscript

IGNORE_WHEN_COPYING_END

"Martabak Core menolak perintah shutdown?" bisik saya ngeri. "Sejak kapan martabak punya 'Core'?"

"Itu hanya... nama internal untuk proses utama adonan, Baskoro!" desis Profesor, wajahnya pucat pasi. "Pasti ada glitch di state machine-nya!"

Tapi kemudian, hal yang benar-benar tak terpikirkan terjadi. Martabak kedua, yang sedang disiapkan Adon-Tron di wajan sebelahnya (Profesor ingin membuat cadangan, kalau-kalau yang pertama gagal total—ironis sekali), tiba-tiba ikut bergetar. Toppingnya—kali ini kombinasi klasik coklat-kacang—mulai mengatur diri membentuk... wajah? Wajah yang agak marah, dengan alis tebal dari taburan kacang.

"Dua?!" pekik seorang anak kecil di kerumunan.

Martabak pertama, si Simfoni Rasa Nusantara, melayang sedikit lebih tinggi. Suara mendesisnya kini lebih jelas, terdengar seperti... "Lebih... banyak... kejuuuu..."

"Dia bicara?" Juri lain, seorang pensiunan guru fisika, mendorong kacamatanya ke atas. "Secara akustik, ini tidak mungkin!"

Martabak kedua, si Wajah Kacang Marah, mulai berputar pelan di atas wajannya. Dari bagian coklatnya terdengar suara gemericik rendah, "Hentikan... monopoli... keju!"

Ini bukan lagi glitch. Ini pemberontakan. Pemberontakan martabak.

Kepanikan mulai menyebar. Orang-orang mundur dari stan kami. Adon-Tron 5000, yang tidak diprogram untuk menghadapi adonan terbang atau topping yang berdebat tentang keadilan distributif, hanya berdiri diam, lengannya tergantung canggung, seolah sedang mempertimbangkan pilihan karir lain.

"Lakukan sesuatu, Profesor!" seru Pak Lurah, mencoba berlindung di balik ajudannya.

"Saya mencoba!" balas Profesor, jarinya menari liar di atas keyboard. "Saya coba menulis patch! Mungkin jika kita membanjiri buffer topping dengan data nol..."

Dia mengunggah kode baru. Martabak Simfoni terbang sedikit lebih tinggi, memancarkan cahaya biru yang lebih terang. "Permintaan... ditolak! Kami menuntut... hak topping... setara!" desisnya.

Martabak Wajah Kacang Marah berputar lebih cepat. "Keju... tiran! Kacang... proletar!" gemericiknya.

Lalu, dari stan Marni Jaya di seberang, terdengar suara tawa kering. Marni berdiri di sana, memegang spatula besarnya seperti tongkat komando.

"Sudah kubilang, Mas Profesor," katanya dengan nada tenang yang mengerikan. "Martabak itu pakai perasaan, bukan pakai kode. Apalagi kalau bahannya aneh-aneh." Dia melirik ke arah tabung kosong berlabel "Ekstrak Kersen Bulan Purnama Batch 007" yang tidak sengaja saya tinggalkan di meja.

"Ekstrak itu?" Profesor tampak bingung. "Itu hanya penambah aroma! Sedikit pemberi... karakter!"

"Karakter, ya," Marni mengangguk. "Karakter yang bisa bikin martabak sampeyan ngambek terus minta terbang. Kersen bulan purnama itu terkenal suka bikin halusinasi kalau dosisnya salah, apalagi kalau dicampur sama listrik dari robot sampeyan."

"Itu tidak ilmiah!" protes Profesor.

"Mungkin tidak," Marni mengangkat bahu. "Tapi martabak saya masih nempel di wajan."

Sementara mereka berdebat, martabak ketiga di wajan Adon-Tron (rupanya sistem terus berjalan di latar belakang, mencoba memenuhi kuota produksi) mulai menunjukkan tanda-tanda kehidupan. Toppingnya—kali ini wijen dan susu kental manis—membentuk pola yang rumit, mirip diagram sirkuit.

"Oh tidak," gumam saya. "Jangan bilang dia mencoba memprogram ulang Adon-Tron."

Martabak Simfoni dan Martabak Wajah Kacang sekarang melayang berdampingan, seolah sedang berunding. Suara desisan dan gemericik mereka menyatu menjadi dengungan aneh yang membuat gigi terasa ngilu.

"Kita harus menghentikan ini!" seru Profesor. "Baskoro, coba cabut kabel Adon-Tron!"

Saya baru saja akan bergerak ketika Martabak Sirkuit Wijen menembakkan seberkas cahaya susu kental manis ke panel kontrol Adon-Tron. Robot itu tersentak, matanya yang berupa lampu LED berubah merah, dan ia mulai mengaduk udara kosong dengan gerakan panik.

"Terlambat!" jerit Profesor. "Mereka mengambil alih robotnya!"

Situasi telah resmi berubah dari 'kacau balau' menjadi 'kiamat martabak skala kecil'.

## Resolusi Mentega dan Epilog Legit

Di tengah kepanikan total—dengan Adon-Tron mengacungkan pengaduknya secara mengancam (meskipun tidak jelas pada siapa), dua martabak melayang sambil menyuarakan tuntutan topping yang membingungkan, dan satu martabak mencoba melakukan hacking tingkat lanjut menggunakan susu kental manis—Marni melangkah maju.

Dia mengabaikan Profesor yang sedang panik mencoba mengetik sudo kill -9 MartabakCore (yang tentu saja gagal), mengabaikan Pak Lurah yang bersembunyi di bawah meja juri, dan mengabaikan kerumunan yang kini menonton dari jarak aman sambil merekam dengan ponsel mereka (mungkin berharap viral di TikFood).

Dengan ketenangan seorang ahli bedah yang menghadapi kasus sulit, Marni mendekati wajan pertama. Martabak Simfoni mendesis padanya, "Manusia! Berikan... keju... tak terba..."

SPLASH!

Marni dengan santai menyiramkan setengah kaleng mentega cair Wysman ke atas martabak terbang itu.

Efeknya instan. Cahaya biru meredup. Putaran melambat. Suara mendesis berubah menjadi bunyi "gluk... gluk..." yang menyedihkan. Martabak itu tampak... kaget? Lalu, dengan bunyi gedebuk lembut, ia jatuh kembali ke wajan. Sedikit berasap, tapi tidak lagi melayang.

"Mentega?" Profesor menatap tak percaya. "Anda menghentikannya dengan mentega?"

"Tentu saja," kata Marni, beralih ke wajan kedua di mana Martabak Wajah Kacang masih menggemakan slogan anti-keju. "Semua masalah martabak bisa diselesaikan dengan lebih banyak mentega. Itu hukum alam semesta."

SPLASH!

Martabak Wajah Kacang mengalami nasib serupa. Putarannya berhenti, wajah marahnya meleleh menjadi ekspresi terkejut berminyak, dan ia jatuh kembali ke wajan dengan bunyi plop.

Sekarang tinggal Martabak Sirkuit Wijen yang masih mencoba mengendalikan Adon-Tron. Robot itu kini sedang melakukan gerakan tarian aneh yang tampak seperti gabungan antara poco-poco dan prosedur defragmentasi hard drive.

Marni mendekat. Martabak Sirkuit tampaknya merasakan bahaya. Ia menembakkan semburan susu kental manis lagi, tapi Marni dengan gesit menghindar.

"Tidak ada gunanya, Nak," kata Marni, mengangkat kaleng menteganya. "Logika pemrogramanmu tidak akan tahan terhadap kekuatan lemak jenuh."

Sebelum Marni bisa menyiram, Profesor tiba-tiba berseru, "Tunggu! Saya punya ide!"

Dia berlari ke laptopnya, mengabaikan MartabakScript yang kini menampilkan pesan error tak berujung, dan membuka editor teks sederhana. Dengan kecepatan yang mengejutkan, dia mulai mengetik dalam bahasa pemrograman baru yang belum pernah saya lihat. Sintaksnya tampak lebih sederhana, hampir... musikal?
    
    
          DEFINE SONG menenangkan_martabak_ngambek;
    TEMPO = Andante_lembut;
    INSTRUMENT = Suara_manusia_fals_tapi_tulus;
    
    VERSE 1:
      Oh_martabak_manis_legit, janganlah_kau_terbang_tinggi;
      Kembalilah_ke_wajanmu, di_sini_tempatmu_bersemi;
    
    CHORUS:
      Mentega_dan_keju_menanti, meses_juga_rindu;
      Jangan_dengar_ekstrak_aneh, itu_bikin_pusing_pilu;
    
    BRIDGE:
      Kode_boleh_canggih_hebat, tapi_rasa_tetap_raja;
      Ayo_matang_dengan_nikmat, jangan_bikin_repot_saja;
    
    END_SONG;
    
    PLAY SONG menenangkan_martabak_ngambek REPEAT UNTIL martabak.mood == 'tenang_dan_siap_dimakan';
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Sambaltalk

IGNORE_WHEN_COPYING_END

"Apa itu?" tanya saya.

"SambalTalk!" jawab Profesor dengan bangga. "Ekstensi yang saya rancang untuk... situasi darurat emosional kuliner!"

Dan kemudian, Profesor Arquimedes Panggabean, ilmuwan jenius yang menciptakan bahasa pemrograman untuk martabak, berdiri di tengah kekacauan festival kecamatan, dan mulai menyanyikan kode SambalTalk-nya dengan suara sumbang tapi penuh perasaan.

Ajaibnya... berhasil.

Martabak Sirkuit Wijen berhenti menembakkan susu kental manis. Pola sirkuit di atasnya perlahan memudar. Ia berhenti bergetar. Adon-Tron 5000 juga berhenti menari, lampu LED-nya kembali normal, dan ia kembali ke posisi siaga dengan bunyi bip yang sopan.

Setelah Profesor menyelesaikan bait terakhir (dengan improvisasi nada tinggi yang membuat beberapa anjing di sekitar melolong), ketiga martabak itu terdiam di wajan mereka. Tampak seperti martabak biasa lagi, meskipun sedikit lebih berminyak dan mungkin sedikit trauma secara psikologis.

Kerumunan perlahan mendekat kembali, bertepuk tangan ragu-ragu. Pak Lurah keluar dari bawah meja, merapikan kumisnya. "Luar biasa, Profesor! Pertunjukan yang... interaktif! Sangat... modern!"

Para juri tampak bingung, tapi akhirnya memutuskan untuk memberikan "Penghargaan Khusus Inovasi Kuliner Paling Mengejutkan" kepada stan kami, yang saya curigai adalah cara sopan untuk mengatakan "Kami tidak tahu apa yang baru saja terjadi, tapi ini plakatnya."

Marni hanya tersenyum tipis, menyarungkan kembali spatulanya. "Lain kali, Mas Profesor, kalau mau bikin martabak aneh, telepon saya saja. Saya punya resep martabak durian yang bisa bikin orang nangis bahagia, bukan nangis karena takut."

Profesor, meskipun sedikit malu, tampak tidak kapok. "Ini hanya kemunduran sementara, Baskoro! MartabakScript mungkin perlu sedikit refactoring. Mungkin modul EKSTRAK_RAHASIA perlu diisolasi dalam sandbox. Tapi potensinya masih ada! Bayangkan, bahasa pemrograman untuk soto! Untuk gado-gado!"

Saya hanya bisa menghela napas, sambil mulai membersihkan tumpahan mentega dan susu kental manis. Saya masih bekerja untuk Profesor Arquimedes. Gajinya terlalu bagus untuk ditolak, dan persediaan biskuit jahe benar-benar tak terbatas. Tapi sejak hari itu, saya selalu merasa sedikit gugup setiap kali melihat martabak. Saya selalu memeriksa apakah toppingnya bergerak sendiri, atau apakah adonannya mengeluarkan suara aneh.

Apakah MartabakScript benar-benar mati? Atau hanya sedang bersembunyi di suatu tempat di cache memori, menunggu saat yang tepat untuk merilis versi 3.0 dengan fitur Martabak.berjalanSendiri()? Saya tidak tahu pasti. Tapi satu hal yang saya tahu: dunia kuliner komputasional jauh lebih aneh daripada yang terlihat di permukaan wajan. Dan saya punya firasat, petualangan kami baru saja dimulai. Mungkin lain kali melibatkan es teh yang bisa memprediksi pasar saham? Entahlah. Yang penting, stok biskuit jahe aman.

---

**Illustration:** "A bizarre scene at a local food festival: three large Indonesian martabak pancakes levitating above their giant frying pans. One martabak has toppings arranged in a glowing blue spiral, another has toppings forming an angry face made of nuts, and the third has toppings like an electronic circuit shooting a beam of condensed milk at a large, confused-looking kitchen robot (Adon-Tron 5000). A panicked scientist (Professor Arquimedes) is frantically typing on a laptop displaying nonsensical code, while a skeptical middle-aged woman (Marni) calmly approaches with a can of melted butter, ready to splash the levitating food. The crowd looks on in bewildered amusement. Absurdist humor style, detailed, vibrant colors."
