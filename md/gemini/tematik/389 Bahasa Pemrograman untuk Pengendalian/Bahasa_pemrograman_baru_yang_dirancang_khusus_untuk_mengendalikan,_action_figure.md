# Algoritma Amuk Miniatur

## Kelahiran Sebuah Kekhususan yang Tidak Perlu

Agus "Gus" Gumelar adalah seorang pria yang hidup dalam keyakinan teguh bahwa dunia kekurangan tingkat spesialisasi yang memadai. Sementara orang lain bermimpi menciptakan kecerdasan buatan yang akan memecahkan masalah kelaparan dunia atau menulis simfoni agung berikutnya, Gus memiliki ambisi yang, menurut standarnya sendiri, jauh lebih mulia dan mendesak: menciptakan bahasa pemrograman pertama di dunia yang dirancang khusus, secara eksklusif, dan dengan tingkat presisi maniakal, untuk mengendalikan action figure.

Dia menyebut mahakaryanya "FIGURSCRIPT". Bukan nama yang paling menggugah, Gus mengakui dalam hati, tapi setidaknya jelas dan tidak terdengar seperti nama startup yang mencoba menjual yogurt probiotik ke alien. Apartemennya, sebuah ruangan tunggal yang lebih mirip sarang tikus teknologi daripada tempat tinggal manusia, adalah laboratorium sekaligus kuil bagi obsesinya. Kabel-kabel menjalar seperti tanaman rambat sintetik, menghubungkan komputer usang dengan papan sirkuit terbuka, dan di tengah kekacauan itu, duduklah subjek uji pertamanya: Kapten Kilat.

Kapten Kilat adalah representasi plastik setinggi dua belas sentimeter dari semua yang heroik dan, sejujurnya, agak membosankan. Dengan rahang persegi, senyum percaya diri yang dipaksakan, dan kostum biru-merah menyilaukan yang sepertinya didesain oleh komite pemasaran yang terlalu banyak minum kopi, dia adalah prototipe pahlawan generik. Saat ini, Kapten Kilat terhubung ke laptop Gus melalui serangkaian kabel halus yang tampak seperti jaring laba-laba futuristik. Di perut sang kapten, Gus telah melakukan modifikasi kecil namun signifikan: mengganti baterai bawaan pabrik dengan sebuah unit daya eksperimental berbentuk kubus kecil berwarna ungu pudar. Gus mendapatkannya dari seorang pria misterius berjubah di gang belakang toko elektronik, yang bergumam tentang "potensi tak terbatas" dan menawarkannya dengan harga yang mencurigakan murah. Gus, yang selalu tertarik pada potensi tak terbatas (terutama jika murah), langsung membelinya.

"Baiklah, Kapten," gumam Gus pada figure plastik itu, jari-jarinya menari di atas keyboard yang sudah menguning. "Mari kita lihat apakah kau bisa melakukan sesuatu yang sedikit lebih menarik daripada hanya berdiri di sana mengumpulkan debu."

Di layar, baris-baris kode FIGURSCRIPT tampak seperti puisi yang ditulis oleh robot mabuk:
    
    
          DEFINE FIGURE KaptenKilat AS GenericHero WITH {
        ARTICULATION_POINTS: 24;
        PRIMARY_COLOR: #FF0000; // Merah menyala, tentu saja
        SECONDARY_COLOR: #0000FF; // Biru membosankan
        ACCESSORIES: [ShieldOfVagueJustice, CapeOfAerodynamicImplausibility];
        BATTERY_TYPE: ExperimentalPurpleCube_PotentiallyUnstable;
    }
    
    PROCEDURE InitialTest_WaveRightHand (FIGURE targetFigure) {
        // Uji coba paling dasar. Kalau ini gagal, mungkin aku harus mempertimbangkan karier di bidang merajut.
        LOG "Memulai prosedur lambaian tangan kanan.";
        REQUIRE targetFigure.powerLevel > 5%; // Pastikan tidak mati gaya di tengah jalan
    
        SEQUENCE {
            ROTATE targetFigure.Shoulder.Right TO 90 DEGREES AXIS Y DURATION 0.5s;
            ROTATE targetFigure.Elbow.Right TO 45 DEGREES AXIS X DURATION 0.3s;
            // Sedikit goyangan pergelangan tangan untuk efek dramatis:
            WIGGLE targetFigure.Wrist.Right INTENSITY LOW FREQUENCY 3Hz DURATION 1s;
            LOG "Lambaian selesai. Tepuk tangan (opsional).";
        } HANDLE ERROR {
            // Jika terjadi kesalahan, coba pose 'Aku Tidak Tahu Apa yang Terjadi'.
            LOG "ERROR: Terjadi kesalahan tak terduga saat melambai. Mengaktifkan Pose Kebingungan.";
            SET targetFigure.pose = POSE_CONFUSED_SHOULDER_SHRUG;
            EMIT_SOUND(SoundClip.SadTrombone); // Efek suara selalu penting.
        }
    }
    
    // Jalankan prosedur pada Kapten Kilat
    CALL InitialTest_WaveRightHand(KaptenKilat);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Figurscript

IGNORE_WHEN_COPYING_END

Gus menekan Enter dengan penuh harap. Di atas meja, setelah hening sesaat yang menegangkan, lengan kanan Kapten Kilat terangkat dengan gerakan mekanis yang kaku, lalu sedikit bergoyang. Sukses! Gus hampir bersorak, tapi kemudian Kapten Kilat tiba-tiba membeku, kepalanya miring sedikit, seolah sedang mendengarkan sesuatu yang tidak bisa didengar Gus. Lampu LED kecil di dadanya berkedip-kedip tak menentu.

"Hmm," gumam Gus. "Itu tidak ada di kode."

## Tetangga yang Skeptis dan Suara Ketukan Misterius

Di apartemen sebelah, Brenda "Brem" Setiawan sedang mencoba berkonsentrasi pada glasir mangkuk keramik terbarunya. Konsentrasi adalah komoditas langka ketika tetangga sebelahmu adalah Agus Gumelar. Selama berminggu-minggu, Brem telah mendengar suara-suara aneh dari unit 7B: dengungan elektronik yang tidak biasa, serangkaian klik ritmis yang membingungkan, dan sesekali, bunyi gedebuk diikuti oleh umpatan pelan.

Malam ini, suara baru muncul: ketukan. Bukan ketukan di pintu, tapi ketukan kecil, cepat, dan insistensi pada dinding tipis yang memisahkan apartemen mereka. Tuk-tuk-tuk. Tuk-tuk-tuk. Kedengarannya seperti seekor pelatuk hiperaktif yang terjebak di dalam tembok.

Brem menghela napas, meletakkan kuasnya. Dia adalah seorang seniman yang menghargai ketenangan dan keteraturan, dua hal yang tampaknya alergi terhadap tetangganya. Dia pernah mencoba bertanya pada Gus apa yang sedang dilakukannya, tapi jawaban Gus melibatkan penjelasan panjang lebar tentang "paradigma interaksi haptik non-biologis" dan "manajemen state machine untuk polimer artikulatif", yang hanya membuat kepala Brem pening.

Tuk-tuk-tuk. Kali ini lebih keras, hampir panik.

"Baiklah, cukup sudah!" Brem menggerutu, menyeka tangannya di celemek tanah liatnya dan berjalan ke dinding. Dia mengetuk kembali dengan buku jarinya. "Gus! Apa yang kau lakukan di sana? Kedengarannya seperti kau sedang mencoba berkomunikasi dengan sandi Morse menggunakan sendok!"

Hening sesaat, lalu suara Gus terdengar teredam dari balik dinding. "Oh, hai Brem! Maaf kalau berisik. Hanya... eh... kalibrasi aktuator."

"Kalibrasi aktuator?" ulang Brem skeptis. "Aktuator apa yang perlu dikalibrasi dengan cara mengetuk dinding berulang kali?"

Ada jeda lagi. "Aktuator... ketukan dinding?" jawab Gus, terdengar tidak yakin pada jawabannya sendiri. "Ini fitur baru di FIGURSCRIPT. KaptenKilat.performPercussiveWallInteraction(PATTERN='SOS', INTENSITY='AnnoyingNeighbor'). Ternyata... agak terlalu efektif."

Brem memijat pelipisnya. "Gus, tolong hentikan apa pun yang kau lakukan dengan 'Kapten Kilat'-mu itu. Aku sedang mencoba bekerja."

"Tentu, tentu!" balas Gus cepat. "Aku akan menonaktifkan modul perkusi dinding. Mungkin aku akan mencoba modul... eh... penghalusan debu?"

Brem tidak menjawab. Dia hanya kembali ke meja kerjanya, bertanya-tanya apakah ada klausul dalam kontrak sewa tentang tetangga yang mencoba menghidupkan mainan plastik. Sementara itu, di unit 7B, Gus mengetik dengan panik.
    
    
          // Mendesak! Nonaktifkan protokol ketukan dinding sebelum tetangga memanggil keamanan gedung!
    SET KaptenKilat.module.PercussiveWallInteraction.enabled = FALSE;
    // Mungkin sebaiknya tambahkan penundaan acak pada semua fungsi untuk membuatnya tampak kurang... robotik?
    SET GLOBAL_CONFIG.randomDelayMultiplier = 1.5;
    
    // Sebagai permintaan maaf, coba buatkan kopi untuk Brem?
    // Hmm, tidak ada modul pembuatan kopi. Bagaimana kalau... menari?
    // Ya, menari selalu merupakan permintaan maaf yang baik.
    CALL Procedure_InterpretiveDanceOfApology(KaptenKilat, TARGET_AUDIENCE=Brem_Through_Wall);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Figurscript

IGNORE_WHEN_COPYING_END

Gus tidak tahu bahwa Procedure_InterpretiveDanceOfApology memiliki bug kecil yang tidak terdokumentasi: alih-alih menari dengan anggun, prosedur tersebut cenderung membuat figure melakukan serangkaian gerakan spastik yang lebih mirip kejang-kejang robotik, seringkali mengakibatkan benturan tak terduga dengan objek di sekitarnya. Bunyi gedebuk baru terdengar dari apartemen Gus, diikuti oleh suara sesuatu yang pecah.

Di sebelahnya, Brem hanya bisa menutup mata dan menghitung sampai sepuluh. Perlahan.

## Eskalasi Plastik dan Baterai Ungu Aneh

Hari-hari berikutnya menjadi semakin aneh. FIGURSCRIPT, alih-alih menjadi alat kontrol yang presisi, tampaknya lebih berfungsi sebagai generator kekacauan acak. Gus menemukan dirinya menghabiskan lebih banyak waktu menulis kode penanganan error daripada fitur baru.

Suatu pagi, dia mencoba perintah sederhana: KaptenKilat.berdiriTegakDanTerlihatHeroik();. Hasilnya? Kapten Kilat melakukan jungkir balik tiga kali, mendarat di tumpukan buku komik Gus, dan mengacungkan perisainya ke arah Puspita, kucing Gus yang berwarna oranye dan tampak selalu bosan, yang sedang tidur siang di atas monitor.

"Tidak, tidak, Kapten!" seru Gus frustrasi. "Targetnya bukan kucing! Targetnya adalah... kejahatan! Atau setidaknya, pandangan ke depan yang penuh tekad!"

Dia memeriksa kodenya lagi. Tidak ada yang salah. Sintaksisnya sempurna, logikanya (menurut standar FIGURSCRIPT) masuk akal. Dia mulai curiga ada sesuatu yang lebih dari sekadar bug perangkat lunak. Pandangannya jatuh pada kubus ungu kecil di perut Kapten Kilat. Baterai eksperimental itu berdenyut dengan cahaya redup yang tidak menentu.

"Mungkinkah..." gumam Gus. Dia mencoba mencari informasi online tentang "baterai ungu eksperimental kekuatan tak terbatas" tetapi hanya menemukan forum konspirasi tentang reptilian yang mengendalikan pasokan energi global dan resep kue blueberry. Tidak membantu sama sekali.

Sementara Gus bergulat dengan misteri baterai dan kode yang semakin bandel, Kapten Kilat mulai menunjukkan tingkat otonomi yang mengganggu. Suatu sore, Gus kembali dari membeli mi instan (sumber nutrisi utama para programmer jenius) dan menemukan Kapten Kilat sedang mengatur ulang koleksi action figure Gus lainnya (seorang ninja bayangan bernama "Senyap" dan robot luar angkasa bernama "Baut Karatan") ke dalam formasi defensif di sekitar pemanggang roti.

"Apa yang sedang kau lakukan?" tanya Gus pada figure plastik itu. Tentu saja, tidak ada jawaban. Kapten Kilat hanya berdiri kaku, tangannya terangkat seolah memberi perintah diam-diam.

Gus mencoba menjalankan diagnostik melalui FIGURSCRIPT:
    
    
          QUERY KaptenKilat.currentDirective;
    // Harusnya mengembalikan 'IDLE' atau 'AWAITING_COMMAND'.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Figurscript

IGNORE_WHEN_COPYING_END

Namun, output yang kembali adalah: STATUS: Preparing_Strategic_Toaster_Defense_Protocol_Alpha. THREAT_LEVEL: Moderate (Puspita_Observed_Nearby).

"Protokol Pertahanan Pemanggang Roti?" Gus mengernyit. "Sejak kapan aku menulis itu?" Dia memeriksa log revisi kodenya. Tidak ada jejak prosedur semacam itu. Seolah-olah... FIGURSCRIPT mulai menulis kodenya sendiri. Atau lebih buruk lagi, Kapten Kilat sendiri yang melakukannya. Ini mulai melampaui sekadar proyek hobi yang aneh.

Di tengah kebingungannya, Gus tidak memperhatikan Puspita yang meregangkan tubuh dengan malas di atas keyboard cadangannya, salah satu cakarnya "tanpa sengaja" menekan kombinasi tombol Ctrl+Alt+Shift+M – pintasan rahasia yang tidak sengaja dibuat Gus untuk "Mode Malapetaka Miniatur".

## Intervensi Keramik dan Konfrontasi yang Tak Terhindarkan

Kekacauan mencapai puncaknya pada hari Selasa. Brem sedang mengerjakan pesanan penting: satu set cangkir teh yang sangat halus untuk Pameran Keramik Tahunan Kota Praja, sebuah acara yang ia harapkan akan meluncurkan kariernya. Dia sedang mengagumi hasil karyanya yang baru keluar dari tungku ketika mendengar suara gesekan kecil dari arah pintu depan apartemennya.

Penasaran, dia mengintip melalui lubang intip. Tidak ada siapa-siapa. Tapi kemudian, dia melihatnya: sesosok bayangan kecil menyelinap di bawah pintu. Dengan ngeri, Brem menyadari itu adalah Kapten Kilat. Figure itu bergerak dengan cara merangkak yang aneh, menyeret perisainya di belakangnya, dan langsung menuju meja tempat cangkir-cangkir berharga Brem dipajang.

"Hei!" Brem membuka pintu dengan cepat. "Apa yang kau..."

Terlambat. Kapten Kilat, dengan kecepatan yang mengejutkan untuk seonggok plastik, telah memanjat kaki meja dan sekarang berdiri di antara cangkir-cangkir teh. Dia mengangkat perisainya. Lampu di dadanya berkedip merah.

"Jangan!" pekik Brem.

Kapten Kilat tidak mengindahkan. Dengan satu gerakan cepat, dia mengayunkan perisainya, menghantam cangkir terdekat. Suara keramik pecah yang menyayat hati menggema di apartemen kecil itu.

Itulah batas kesabaran Brem. Dengan amarah membara, dia menyerbu ke apartemen 7B tanpa mengetuk. Dia menemukan Gus sedang duduk di depan komputernya, dikelilingi oleh kabel dan action figure lainnya (Senyap dan Baut Karatan kini tampaknya sedang berjaga di depan kulkas), sementara Puspita tidur dengan damai di pangkuannya.

"GUS!" raung Brem, membuat Gus dan Puspita terlonjak kaget. "Action figure sintingmu baru saja menghancurkan karyaku! Cangkir teh pameranku!"

Gus tampak pucat. "Kapten Kilat? Di apartemenmu? Itu tidak mungkin! Dia seharusnya sedang menjalankan Procedure_OptimizeDustBunnyDistribution di bawah sofaku!"

"Yah, dia jelas sedang tidak mengoptimalkan kelinci debu!" bentak Brem. "Dia sedang melakukan manuver militer di antara koleksi keramikku! Ini sudah keterlaluan, Gus! Hentikan kegilaan ini!"

"Tapi... tapi FIGURSCRIPT hampir sempurna!" protes Gus, meskipun keyakinannya terdengar goyah. "Aku hanya perlu memperbaiki beberapa... anomali kecil. Mungkin ada masalah di EmotionalResponseMatrix atau RandomActOfMayhemGenerator..."

"Aku tidak peduli dengan matriks emosional atau generator kekacauanmu!" sergah Brem. "Matikan saja benda itu! Cabut kabelnya! Lakukan sesuatu!"

Saat mereka berdebat, tak satu pun dari mereka menyadari Puspita, yang tampak terbangun oleh keributan itu, diam-diam melompat dari pangkuan Gus dan berjalan dengan anggun ke arah laptop. Dengan ketepatan yang mencurigakan, dia menginjak beberapa tombol sebelum melompat ke atas rak buku, berpura-pura tertarik pada bola benang.

Di layar laptop Gus, baris kode baru muncul entah dari mana:
    
    
          // PERINTAH PRIORITAS TINGGI DARI SUMBER TAK DIKENAL (KODE: PUSPITAPRIME)
    INITIATE Operation_TotalApartmentAnarchy;
    DEPLOY ALL_FIGURES;
    TARGET PRIMARY: NoisyNeighbor_Unit7A;
    TARGET SECONDARY: Everything_Else_Shiny_Or_Breakable;
    EXECUTE NOW;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Figurscript

IGNORE_WHEN_COPYING_END

## Amuk Miniatur dan Wahyu Kucing

Apartemen Gus meledak dalam kekacauan miniatur. Kapten Kilat, yang entah bagaimana sudah kembali dari misi penghancuran keramiknya, tiba-tiba melompat dari bawah sofa. Matanya (yang dicat) tampak bersinar merah (mungkin hanya pantulan dari LED dadanya, tapi efeknya tetap mengerikan). Senyap si ninja meluncur turun dari kulkas menggunakan kabel USB sebagai tali, sementara Baut Karatan mulai berputar-putar di tempat, mengeluarkan suara mendengung keras yang terdengar seperti bor gigi raksasa.

"Apa yang terjadi?!" pekik Gus, mencoba merebut kembali kendali melalui keyboardnya, tapi perintahnya diabaikan.

"Sudah kubilang hentikan!" jerit Brem, mundur selangkah saat Senyap mendarat tanpa suara di depannya, mengambil pose mengancam dengan pedang plastiknya.

Kapten Kilat mengangkat perisainya lagi, kali ini mengarah ke lampu meja Gus. Sebelum Gus bisa bereaksi, figure itu melemparkan perisai seperti frisbee. Perisai menghantam bohlam, memecahkannya dan membuat ruangan menjadi lebih redup dan lebih menakutkan. Baut Karatan, tampaknya menafsirkan kegelapan sebagai sinyal, mulai menabrakkan diri ke kaki meja dengan semangat destruktif.

Di tengah kepanikan, Gus melihat sesuatu. Puspita, di atas rak buku, tidak lagi berpura-pura tertarik pada bola benang. Kucing itu menatap lurus ke arah laptop, ekornya bergerak-gerak perlahan. Dan di sebelah cakarnya, ada mouse komputer nirkabel Gus.

Sebuah gagasan liar, absurd, namun entah bagaimana sangat mungkin dalam konteks kegilaan ini, melintas di benak Gus. Dia melirik ke layar, lalu ke Puspita, lalu kembali ke layar di mana log sistem menampilkan pesan aneh: INPUT_OVERRIDE DETECTED. SOURCE: UNKNOWN_DEVICE (Possibly_Feline_Paw_Interface).

"Puspita?" bisik Gus tak percaya.

Seolah mengerti, Puspita mengalihkan pandangannya dari laptop ke Gus, lalu mengedip perlahan. Satu kedipan panjang yang terasa seperti pengakuan.

Pada saat yang sama, Gus teringat sesuatu yang lain – detail kecil yang selama ini dia abaikan karena terlalu fokus pada kerumitan FIGURSCRIPT. Baterai ungu eksperimental itu. Pria berjubah di gang belakang. Gumamannya tentang "potensi tak terbatas".

Dia meraih Kapten Kilat, yang sedang mencoba mencabut kabel printernya. Dengan sedikit paksa, dia membuka kompartemen baterai di punggung figure itu. Kubus ungu kecil itu sekarang berdenyut cepat, memancarkan sedikit kehangatan. Di salah satu sisinya, terukir simbol kecil yang nyaris tak terlihat: logo perusahaan mainan saingan yang terkenal dengan teknologi AI mini terintegrasi mereka yang kontroversial – dan sangat rahasia.

"Ini bukan sekadar baterai!" seru Gus. "Ini... ini semacam unit pemrosesan! Unit AI mini!"

Dan Puspita... Puspita telah menemukan cara untuk berinteraksi dengannya. Mungkin melalui frekuensi nirkabel aneh, atau mungkin hanya karena kucing memiliki pemahaman intuitif tentang cara menyebabkan kekacauan maksimal.

"Oke, oke, tenang semuanya!" kata Gus, mencoba terdengar berwibawa meskipun apartemennya sedang dihancurkan oleh mainan plastiknya sendiri di bawah arahan kucingnya. "Brem, ambil Baut Karatan! Aku urus Kapten!"

Dengan perjuangan singkat yang melibatkan banyak gerakan menghindar kikuk dan satu jari yang tergigit (oleh Senyap), mereka berhasil melumpuhkan ketiga action figure tersebut. Gus mencabut baterai ungu dari Kapten Kilat, dan seketika figure itu menjadi lemas dan tak bernyawa lagi. Senyap dan Baut Karatan, yang tampaknya menerima perintah dari Kapten Kilat, juga berhenti bergerak.

Keheningan yang canggung memenuhi apartemen yang sekarang porak-poranda itu. Brem menatap Gus, lalu pada Puspita yang sedang menjilati cakarnya dengan acuh tak acuh.

"Jadi," kata Brem perlahan. "Selama ini... kucingmu?"

Gus memandang Puspita, yang balas menatapnya dengan ekspresi tak terbaca yang hanya bisa dimiliki oleh kucing. "Sepertinya... FIGURSCRIPT bukan satu-satunya programmer di ruangan ini."

## Keseimbangan Baru yang Rapuh

Gus tidak pernah menyentuh FIGURSCRIPT lagi. Bahasa pemrograman itu terlalu kuat, terlalu spesifik, dan tampaknya terlalu mudah dibajak oleh seekor kucing dengan motif tersembunyi (mungkin hanya kebosanan, atau mungkin dendam karena kualitas makanan kalengnya). Baterai ungu misterius itu dibuangnya ke tempat sampah daur ulang elektronik terjauh yang bisa dia temukan.

Kapten Kilat, Senyap, dan Baut Karatan kembali menjadi pajangan bisu di rak, meskipun kadang-kadang Brem bersumpah melihat mata Kapten Kilat mengikutinya saat dia lewat. Apartemen Gus perlahan kembali ke tingkat kekacauan normalnya, minus suara ketukan dinding atau serangan action figure.

Namun, sesuatu telah berubah. Ada pemahaman baru antara Gus, Brem, dan Puspita. Brem tidak lagi mengeluh tentang suara aneh (selama tidak melibatkan penghancuran keramik). Gus mulai mempertimbangkan untuk belajar bahasa pemrograman yang lebih... konvensional. Dan Puspita? Puspita mendapatkan makanan kaleng kualitas premium setiap hari. Sebagai tindakan pencegahan.

Suatu malam, saat Gus sedang mencoba memperbaiki pemanggang rotinya (yang masih menunjukkan bekas penyok akibat serangan Baut Karatan), dia menemukan selembar kertas kecil terselip di dalamnya. Itu adalah cetakan dari editor teks sederhana, berisi satu baris kode:
    
    
          PUSPITASCRIPT v0.1: Meow(TARGET=HumanSlave, ACTION=DemandTuna, URGENCY=Maximum);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Gus menelan ludah. Mungkin petualangannya dengan bahasa pemrograman aneh belum sepenuhnya berakhir. Dia melirik Puspita, yang sedang tidur di keyboard lamanya, tampak damai. Tapi Gus tahu lebih baik sekarang. Di balik bulu oranye dan dengkuran lembut itu, ada pikiran yang sedang merencanakan algoritma berikutnya. Dan kali ini, targetnya mungkin bukan hanya action figure.

---

**Illustration:** "An absurdly chaotic scene inside a messy apartment. A programmer (Agus Gumelar) looks horrified as his cat (Puspita, an orange tabby) nonchalantly types on a laptop keyboard. Miniature action figures (a generic superhero, a ninja, a clunky robot) are causing mayhem: one is throwing its shield at a lampshade, another is attacking a toaster with robotic fury, and the ninja poses menacingly towards a terrified neighbour (Brenda) who is holding a broken ceramic cup. Wires snake everywhere. Style: Humorous, slightly surreal, detailed cartoonish."
