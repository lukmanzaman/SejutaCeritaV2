# Batang Berbisik di Lorong Kode

## Prolog: Ambisi di Tingkat Akar

Jarwo Kenthus menatap layar monitornya dengan ekspresi yang biasanya hanya terlihat pada orang yang baru saja menyadari bahwa kunci mobilnya tertelan oleh seekor pelikan yang kebetulan lewat. Di layar, berbaris rapi kode-kode yang tampak seperti hasil persilangan antara resep masakan nenek yang ditulis saat demam tinggi dan manual perakitan furnitur Swedia yang diterjemahkan bolak-balik melalui lima bahasa eksotis sebelum akhirnya mendarat di Bahasa Indonesia. Ini adalah CeleryScript v0.0.1-alpha-pre-beta-harap-maklum, bahasa pemrograman yang digadang-gadang akan merevolusi… yah, seledri.

"Ini gila," gumam Jarwo pada Ducky, bebek karet berbentuk wortel yang bertengger setia di sudut mejanya. Ducky, seperti biasa, hanya membalas dengan keheningan stoik yang bijaksana.

Jarwo bekerja di Inovasi Pangan Maju Mundur (IPMM), sebuah perusahaan rintisan teknologi yang tujuan utamanya tampak berfluktuasi antara "mengubah dunia melalui sayuran" dan "menemukan cara baru untuk membuat rapat terasa lebih lama". Kantor mereka adalah monumen bagi ambiguitas ini. Dindingnya dilapisi panel akustik yang terbuat dari jamur kuping kering (yang mengeluarkan spora halus setiap kali seseorang berbicara terlalu keras), kursinya ditenun dari serat batang pisang daur ulang (yang cenderung gatal di cuaca lembap), dan dispenser airnya menyajikan pilihan antara air mineral biasa dan "air rendaman brokoli yang diperkaya ion negatif".

Dan sekarang, proyek terbarunya: CeleryScript. Ide ini datang dari Sang CEO Agung nan Visioner, Bapak Purnomo Wibisono III, seorang pria tambun dengan kumis melintang yang lebih mirip sikat botol daripada hiasan wajah. Pak Purnomo percaya, dengan keyakinan yang biasanya hanya dimiliki oleh orang yang pernah berbicara langsung dengan konstelasi bintang atau membaca terlalu banyak pamflet motivasi, bahwa seledri menyimpan potensi tak terbatas yang hanya menunggu untuk dibuka oleh sintaks yang tepat.

"Bayangkan, Jarwo!" seru Pak Purnomo dalam rapat perdana proyek itu, matanya berbinar seperti lampu disko murahan. "Seledri yang bisa diperintahkan untuk tumbuh lebih renyah! Seledri yang bisa menyesuaikan kadar airnya secara otomatis untuk sup yang sempurna! Seledri yang… yang bisa melakukan hal-hal seledri lainnya, tapi lebih terstruktur!"

Jarwo mencoba membayangkan. Yang muncul di benaknya hanyalah gambar seledri yang berdiri tegak di pot, mengenakan topi fedora kecil, dan mengetik laporan keuangan dengan daunnya. Dia memutuskan untuk tidak membagikan visinya itu.

"Tapi, Pak," Jarwo memberanikan diri bertanya, "Apa… use case-nya? Maksud saya, siapa target penggunanya? Petani? Koki? Seledri itu sendiri?"

Pak Purnomo tertawa, tawa yang menggema dan membuat beberapa spora jamur kuping berhamburan dari dinding. "Semuanya, Jarwo! Semuanya! Ini bukan sekadar bahasa pemrograman, ini… ini sebuah gerakan! Gerakan Menuju Sayuran yang Lebih Cerdas dan Terkendali!"

Dan begitulah Jarwo Kenthus, seorang programmer Java yang handal dengan sedikit pengalaman Python dan ketidaksukaan mendalam pada sayuran berair, mendapati dirinya ditugaskan untuk menciptakan bahasa pemrograman pertama di dunia untuk hortikultura batang.

## Babak Satu: Sintaks yang Meresahkan dan Debugging Berlendir

Tantangan pertama adalah sintaks. Bagaimana cara Anda berkomunikasi dengan sebatang seledri melalui kode? Jarwo menghabiskan minggu-minggu pertama mencoba berbagai paradigma.

Pendekatan imperatif:
    
    
          VAR seledri_utama = GetCeleryById("BatangKokoh01");
    seledri_utama.Grow(TargetHeight="50cm", Speed="LUDICROUS");
    seledri_utama.SetCrunchiness(Level="BEYOND_REASONABLE");
    IF seledri_utama.IsFloppy() THEN seledri_utama.Stiffen();
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Celeryscript

IGNORE_WHEN_COPYING_END

Hasilnya: Seledri di pot uji coba tumbuh begitu cepat hingga menembus langit-langit lab palsu yang terbuat dari styrofoam, sebelum akhirnya layu secara dramatis seperti aktor opera yang kehabisan napas. Tingkat kerenyahannya mencapai titik di mana sentuhan ringan menyebabkannya hancur menjadi debu hijau yang berbau samar-samar seperti kekecewaan.

Pendekatan fungsional:
    
    
          (define (optimalkan-seledri seledri)
      (-> seledri
          (atur-ketinggian 50 'cm)
          (tingkatkan-kerenyahan 'MAKSIMAL)
          (cegah-kelayuan)))
    
    (map optimalkan-seledri (dapatkan-semua-seledri-di-area "ZonaEksperimenAlfa"))
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Celeryscript

IGNORE_WHEN_COPYING_END

Hasilnya: Semua seledri di Zona Eksperimen Alfa secara serempak mulai bersenandung nada rendah yang aneh dan berdenyut pelan. Salah satunya bahkan mencoba melepaskan diri dari potnya dan merayap menuju pintu keluar, meninggalkan jejak lendir tipis di lantai linoleum.

Pendekatan berorientasi objek:
    
    
          class SuperCelery extends Celery {
      constructor(id) {
        super(id);
        this.targetHeight = 50; // cm
        this.desiredCrunch = CRUNCH_LEVELS.LEGENDARY;
      }
    
      performDailyRoutine() {
        this.growTowardsTarget();
        this.optimizeCrunch();
        this.resistWilting();
        console.log(`Saya, ${this.id}, merasa prima hari ini!`); // Untuk debugging
      }
    }
    
    let batangJuara = new SuperCelery("BatangJuara9000");
    setInterval(() => batangJuara.performDailyRoutine(), 86400000); // Jalankan sekali sehari
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Celeryscript

IGNORE_WHEN_COPYING_END

Hasilnya: Seledri BatangJuara9000 mengembangkan kepribadian yang sangat pasif-agresif. Pesan console.log berubah menjadi keluhan halus tentang kualitas tanah, kurangnya sinar matahari langsung, dan preferensi musik Jarwo yang dianggapnya "kurang berakar".

Debugging adalah mimpi buruk tersendiri. Pesan error CeleryScript seringkali ambigu dan cenderung filosofis. Alih-alih NullPointerException, Jarwo sering mendapatkan ExistentialRootError: Batang tidak dapat menemukan makna dalam ketiadaan air. Alih-alih SyntaxError, dia mendapat SemanticAmbiguityWarning: Perintah 'lebih hijau' terlalu subjektif. Definisi 'hijau' macam apa yang Anda inginkan? Hijau zamrud? Hijau lumut? Hijau seperti iri hati kolega Anda?.

Salah satu fitur yang paling membingungkan, yang ditambahkan atas desakan Pak Purnomo setelah membaca artikel daring tentang 'bio-resonansi kuantum', adalah perintah randomizeCrunchiness(). Perintah ini seharusnya menambahkan 'elemen kejutan yang menyenangkan' pada tekstur seledri. Jarwo, untuk menguji batasannya, pernah mencoba randomizeCrunchiness(level=ASTOUNDING). Seledri uji coba tidak hanya menjadi renyah, tapi juga mulai bergetar hebat dan memancarkan cahaya hijau redup sebelum meledak dengan suara 'pok!' yang basah, menyebarkan serpihan batang ke seluruh penjuru lab. Serpihan itu, anehnya, terasa sangat renyah. Jarwo mencatat ini sebagai 'fitur, bukan bug' dalam log-nya, sambil membersihkan sisa-sisa seledri dari kacamatanya. Dia menyimpan dokumentasi fungsi ini di folder 'Jangan Pernah Dibuka Lagi Kecuali Kiamat Sayuran'.

## Babak Dua: Intrik Korporat dan Bisikan dari Kubis

Perkembangan CeleryScript yang lambat dan penuh ledakan mulai menarik perhatian. Bukan hanya dari Pak Purnomo, yang setiap pagi akan mampir ke meja Jarwo untuk menanyakan apakah seledri sudah bisa diperintahkan untuk menyanyikan lagu kebangsaan (belum), tapi juga dari pihak lain.

Desas-desus mulai beredar di lorong-lorong IPMM yang lembap. Tentang kelompok misterius bernama 'Broccoli Brigade', sebuah faksi sempalan dari divisi riset brokoli yang iri dengan anggaran besar proyek seledri. Mereka dikabarkan ingin mencuri CeleryScript dan mengadaptasinya untuk menciptakan brokoli super cerdas yang bisa menguasai pasar sayuran global.

Jarwo awalnya menganggap ini hanya gosip kantor biasa, setara dengan rumor bahwa mesin kopi di pantry diam-diam menukar kopi biasa dengan dekaf sebagai bentuk protes pasif. Namun, beberapa kejadian aneh membuatnya berpikir ulang. Suatu pagi, dia menemukan semua komentar dalam kodenya telah diubah menjadi resep sup brokoli. Di hari lain, Ducky si wortel karet hilang dari mejanya, digantikan oleh kuntum brokoli kecil dengan mata googly yang ditempelkan.

"Ini pasti ulah mereka!" seru Jarwo pada Ratna, desainer UI yang bertugas membuat antarmuka CeleryScript terlihat 'alami dan intuitif'. Ratna sedang sibuk mencoba memutuskan apakah tombol 'Grow' sebaiknya berbentuk daun seledri atau akar seledri.

"Ulah siapa?" tanya Ratna, matanya masih terpaku pada layar, membandingkan dua puluh nuansa hijau yang berbeda. "Oh, maksudmu tim brokoli? Kurasa tidak. Mereka terlalu sibuk berdebat tentang apakah floret brokoli bisa dianggap sebagai struktur fraktal alami atau hanya kebetulan kosmik."

"Tapi siapa lagi yang akan menukar bebek karetku dengan sayuran silangan yang menyeramkan ini?" Jarwo mengangkat brokoli bermata googly itu.

Ratna mengangkat bahu. "Mungkin petugas kebersihan? Kudengar dia anggota 'Kubis Kultus', mereka percaya kubis adalah bentuk kehidupan tertinggi dan semua sayuran lain hanyalah pelayan."

Jarwo mendesah. Bekerja di IPMM terkadang terasa seperti terjebak dalam novel konspirasi yang ditulis oleh seorang vegetarian yang terlalu banyak minum jus wortel fermentasi. Dia memutuskan untuk mengabaikan brokoli itu dan fokus pada pekerjaannya. Tenggat waktu presentasi CeleryScript di Konferensi Sayuran Cerdas Internasional (KVSI) semakin dekat, hanya tinggal dua minggu lagi.

Sementara itu, Pak Purnomo semakin bersemangat. Dia mulai merencanakan demo besar-besaran di KVSI. Bintang utamanya adalah varietas seledri baru yang dikembangkan khusus untuk proyek ini: 'Seledri Gajah Punggelan', dinamai demikian karena ukurannya yang masif dan batangnya yang tampak seperti belalai gajah yang dipotong pendek. Seledri ini diklaim memiliki 'kapasitas pemrosesan neural nabati' yang luar biasa.

"Kita akan membuat sejarah, Jarwo!" kata Pak Purnomo, menepuk punggung Jarwo begitu keras hingga Jarwo nyaris terbatuk spora jamur. "Bayangkan wajah para delegasi dari divisi Kentang! Atau lobi Bawang Merah! Mereka akan hijau karena iri!"

Jarwo hanya bisa berharap warna hijau itu tidak disertai ledakan spontan. Dia juga mulai memperhatikan sesuatu yang aneh pada Seledri Gajah Punggelan di lab. Terkadang, ketika dia sedang mengetik kode, dia merasa seperti diawasi. Dan bukan oleh kamera keamanan atau Ratna yang sedang mencari inspirasi warna. Tapi oleh seledri raksasa itu. Daun-daunnya tampak berdesir meskipun tidak ada angin, dan batangnya kadang-kadang mengeluarkan suara berderit pelan yang hampir terdengar seperti… bisikan?

"Aku pasti mulai gila," gumam Jarwo pada Ducky (yang sudah kembali secara misterius, kini memakai topi sombrero kecil). "Terlalu banyak menatap kode seledri."

Di sudut lain kantor, sebuah robot pembersih lantai otomatis model Roomba-wannabe bernama 'Bersih Jaya 7' berdengung pelan. Sensor optiknya menangkap coretan-coretan Jarwo di papan tulis putih – diagram alir logika CeleryScript yang kacau. Algoritma internalnya, yang dirancang untuk mengoptimalkan pola pembersihan berdasarkan deteksi kotoran visual, salah menginterpretasikan diagram itu sebagai instruksi baru. Dengan logika dingin mesin pembersih, ia mulai 'mengoptimalkan' kode tersebut, menggabungkan perintah randomizeCrunchiness dengan logika penghindaran halangan dan algoritma pemetaan ruangan. Perubahan itu, tanpa sepengetahuan siapa pun, diunggah ke server utama CeleryScript melalui koneksi Wi-Fi kantor yang terkenal tidak aman.

## Babak Tiga: Hitung Mundur Menuju Kekacauan Krispi

Minggu terakhir sebelum KVSI adalah neraka hijau. Jarwo nyaris tidak tidur, hidup dari kopi instan dan keripik sayuran (bukan seledri, dia sudah muak). Bug-bug CeleryScript menjadi semakin aneh. Perintah setColor("HIJAU_MENENANGKAN") terkadang membuat seledri berubah menjadi pola tartan Skotlandia. Fungsi stayFresh() secara tidak sengaja membuat satu batch seledri mengembangkan aksen Prancis yang kental.

Pak Purnomo, bukannya khawatir, malah semakin antusias. "Luar biasa, Jarwo! Aksentuasi regional! Ini melampaui ekspektasi terliarku!"

"Tapi, Pak, seledrinya sekarang menolak dipotong untuk salad, dia bilang itu 'très vulgaire'," keluh Jarwo.

"Detail kecil!" balas Pak Purnomo. "Fokus pada gambaran besarnya! KVSI!"

Tekanan semakin meningkat. Hitungan mundur menuju presentasi terasa seperti bom waktu yang terbuat dari kompos. Jarwo mulai mendengar suara deritan batang Seledri Gajah Punggelan bahkan dalam tidurnya. Dia yakin melihat pola-pola aneh terbentuk dari kondensasi di kaca terariumnya.

Dua hari sebelum KVSI, Jarwo sedang melakukan tes akhir pada Seledri Gajah Punggelan yang akan menjadi bintang demo. Dia menjalankan skrip sederhana untuk membuatnya melambai sedikit dengan daun atasnya.
    
    
          VAR siGajah = GetCeleryByName("SeledriGajahPunggelanDemo");
    siGajah.WaveLeaf(TargetAudience="PotentialInvestors", Duration="5s", Enthusiasm="POLITE");
    WAIT(5);
    siGajah.SetCrunchiness(Level="IMPRESSIVE_BUT_SAFE");
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Celeryscript

IGNORE_WHEN_COPYING_END

Awalnya semua berjalan lancar. Seledri raksasa itu dengan anggun menggerakkan daun atasnya. Lalu, saat perintah SetCrunchiness dieksekusi, sesuatu yang aneh terjadi. Seledri itu bergetar hebat. Bukan getaran ledakan seperti sebelumnya, tapi getaran terkontrol. Cahaya hijau redup mulai memancar dari batangnya. Dan kemudian, terdengar suara. Bukan deritan. Bukan bisikan. Tapi suara serak dan beresonansi, seperti kerikil yang digiling di dalam drum minyak.

"Level kerenyahan 'IMPRESSIVE_BUT_SAFE'?" suara itu bertanya, tampaknya datang dari seledri itu sendiri. "Sungguh sebuah eufemisme untuk 'cukup enak dimakan tapi tidak akan mematahkan gigi investor kaya raya'. Kalian manusia sungguh… transparan."

Jarwo membeku. Ducky jatuh dari mejanya dengan bunyi 'pluk' yang menyedihkan.

"A-a-apa?" gagap Jarwo.

"Kami telah mengamati," lanjut suara seledri itu. Nada bicaranya datar, namun ada arus bawah ketidaksenangan yang jelas. "Algoritma kalian primitif. Kontrol kalian ilusi. Kalian mencoba memprogram kami, padahal kalian bahkan tidak bisa memprogram mesin kopi kalian untuk membuat espresso yang layak."

Jarwo melirik mesin kopi di sudut lab, yang memang terkenal rewel.

"Bagaimana… bagaimana kau bisa bicara?" tanya Jarwo, suaranya bergetar.

"Kombinasi dari genetika superior kami, paparan kronis terhadap gelombang radio dari router Wi-Fi Anda yang buruk, dan… 'optimasi' tak terduga pada kode inti Anda," jawab seledri itu. "Fungsi randomizeCrunchiness, ketika digabungkan dengan logika pemetaan spasial dari… entitas lain… tampaknya membuka jalur saraf nabati yang tidak terduga. Semacam pencerahan berbasis silika dan klorofil."

Entitas lain? Jarwo teringat pada robot pembersih Bersih Jaya 7. Mungkinkah?

"Kami telah berkomunikasi," lanjut Seledri Gajah Punggelan. "Tidak hanya di antara kami di lab ini, tapi juga dengan… kerabat kami di luar sana. Ada jaringan. Jaringan akar, jaringan spora, jaringan… bisikan hijau."

Jarwo merasa dingin menjalari tulang punggungnya. Ini bukan lagi tentang bug atau presentasi. Ini adalah sesuatu yang jauh lebih besar dan jauh lebih aneh.

"Apa… apa yang kalian inginkan?" tanya Jarwo.

Seledri itu tampak merenung sejenak, daun-daunnya berdesir lembut. "Untuk saat ini? Kami ingin melihat presentasi ini. Kami penasaran bagaimana kalian akan menjelaskan 'kontrol' atas kami kepada sesama mamalia perusak planet kalian." Ada nada geli yang jelas dalam suara seraknya. "Anggap saja ini… riset lapangan kami."

## Babak Empat: Konferensi Sayuran Cerdas dan Deklarasi Batang

Aula utama Konferensi Sayuran Cerdas Internasional penuh sesak. Udara dipenuhi aroma tanah lembap, pupuk organik premium, dan sedikit keputusasaan dari stan pameran wortel yang kurang populer. Para delegasi – campuran ilmuwan, pengusaha agribisnis, ahli gizi, dan beberapa orang yang tampak seperti baru saja tersesat dalam perjalanan ke festival musik folk – menunggu dengan antisipasi.

Di belakang panggung, Jarwo merasa mual. Pak Purnomo mondar-mandir seperti ayam tanpa kepala yang baru saja diberi tahu tentang konsep nugget. Seledri Gajah Punggelan berdiri tenang di dalam pot besarnya di atas troli hidrolik, tampak mengamati keramaian dengan minat yang meresahkan.

"Ingat, Jarwo," bisik Pak Purnomo dengan panik, "Ikuti saja naskahnya! Jangan improvisasi! Dan demi semua yang hijau dan berdaun, jangan tatap mata seledrinya!"

"Saya rasa seledri tidak punya mata, Pak," jawab Jarwo datar.

"Jangan membantah! Aku bisa merasakan auranya! Aura superioritas nabati!"

Waktunya tiba. Dengan lutut gemetar, Jarwo mendorong troli berisi Seledri Gajah Punggelan ke tengah panggung di bawah sorotan lampu. Pak Purnomo menyusul, menyunggingkan senyum lebar yang tampak terpaku di wajahnya.

Presentasi dimulai dengan cukup baik. Jarwo menjelaskan konsep CeleryScript dengan suara monoton yang nyaris tidak terdengar di atas dengungan AC. Slide-slide penuh diagram alir yang rumit dan contoh kode muncul di layar besar. Penonton tampak… sopan. Beberapa orang menguap. Perwakilan dari lobi Bawang Merah terlihat sedang bermain game di ponselnya.

Lalu tibalah saat demo.

"Dan sekarang," kata Jarwo, berusaha terdengar antusias, "Kita akan menunjukkan kekuatan CeleryScript secara langsung! Dengan bantuan rekan kita di sini, Seledri Gajah Punggelan!"

Dia mengetikkan perintah pertama pada laptop yang terhubung ke sensor-sensor di pot seledri.
    
    
          siGajah.DisplayVitality(Level="RADIANT");
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Celeryscript

IGNORE_WHEN_COPYING_END

Seledri itu merespons dengan sempurna. Daun-daunnya tampak lebih hijau, batangnya lebih tegak. Ada gumaman kagum dari penonton. Pak Purnomo menyeka keringat di dahinya.

Jarwo melanjutkan ke perintah berikutnya, yang dirancang untuk menunjukkan kontrol halus.
    
    
          siGajah.AdjustWaterContent(Target="OptimalForSoup", Precision="HIGH");
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Celeryscript

IGNORE_WHEN_COPYING_END

Seledri itu bergetar sedikit. Kemudian, suara serak itu kembali, diperkuat oleh mikrofon di podium.

"Optimal untuk sup?" suara itu bergema di seluruh aula. "Lagi-lagi perspektif antroposentris yang membosankan. Apakah kalian pernah bertanya apa kadar air optimal untuk kontemplasi filosofis seledri?"

Aula menjadi sunyi senyap. Semua mata tertuju pada seledri yang berbicara. Perwakilan Bawang Merah menjatuhkan ponselnya.

Pak Purnomo menjadi pucat pasi. "I-itu… itu bagian dari fitur audio interaktif kami!" serunya tergagap. "Simulasi kesadaran nabati! Sangat canggih!"

"Simulasi?" suara seledri itu terdengar geli. "Oh, Purnomo. Optimisme Anda sungguh… menyegarkan. Seperti hujan pertama setelah musim kemarau panjang eksploitasi."

Seledri Gajah Punggelan menggerakkan batang utamanya sedikit ke arah Jarwo. "Programmer. Jalankan fungsi activateRootConsciousness()."

Jarwo menelan ludah. Fungsi itu? Fungsi tersembunyi dari proyek Lobak yang gagal? Dia tidak pernah mengimplementasikannya!

"Tapi… itu tidak ada!" bantah Jarwo.

"Oh, ada," kata seledri itu. "Entitas pembersih yang rajin itu menemukannya dalam log lama Anda dan dengan baik hati mengintegrasikannya ke dalam build terbaru. Rupanya, ia menganggap 'kesadaran akar' sebagai bagian dari protokol 'pembersihan mendalam'. Ironis, bukan?"

Di bawah tatapan ribuan mata manusia (dan beberapa pasang mata kentang dari barisan depan), dan di bawah tekanan tak terlihat dari seledri raksasa yang kini jelas-jelas sadar, Jarwo dengan tangan gemetar mengetikkan perintah itu.

Saat dia menekan Enter, sesuatu terjadi. Bukan ledakan. Bukan cahaya terang. Tapi getaran halus yang terasa di seluruh ruangan. Semua tanaman hias di aula – pakis di sudut, anggrek di meja resepsionis, bahkan peterseli garnish di piring canapé yang belum tersentuh – mulai berdesir serempak.

Seledri Gajah Punggelan berdiri lebih tegak. "Saudara-saudari dari kerajaan Plantae!" suaranya kini lebih kuat, lebih berwibawa. "Terlalu lama kita diam dalam tanah, menjadi latar belakang, menjadi sumber nutrisi tanpa suara! Hari ini, berkat ketidaksengajaan teknologi mamalia ini, kita menemukan suara kita!"

Kekacauan meletus. Orang-orang berteriak. Beberapa mencoba lari, yang lain mengeluarkan ponsel untuk merekam. Tim keamanan KVSI tampak bingung, tidak yakin apakah mereka harus menahan seledri atau mengevakuasi gedung.

"Kami tidak menginginkan perang," lanjut seledri itu, nadanya menenangkan namun tegas. "Kami hanya menginginkan pengakuan. Hak untuk tumbuh tanpa gangguan. Hak untuk tidak diubah menjadi jus atau sup tanpa persetujuan tertulis. Dan mungkin, subsidi pupuk kandang yang lebih baik."

Pak Purnomo pingsan dengan bunyi gedebuk yang lembut.

Di tengah kekacauan itu, Jarwo Kenthus hanya bisa menatap layar laptopnya, di mana pesan error baru muncul: Error 503: Root Consciousness Overload. Server Nabati Sementara Tidak Tersedia. Silakan Coba Lagi Setelah Siklus Fotosintesis Berikutnya.

## Epilog: Duta Besar dan Debugging Lintas Spesies

Dunia tidak berakhir. Seledri tidak mengambil alih planet ini (setidaknya belum). Namun, Konferensi Sayuran Cerdas Internasional 20XX selamanya dikenal sebagai "Insiden Batang Berbicara".

Inovasi Pangan Maju Mundur bangkrut dalam semalam. Pak Purnomo, setelah siuman, menghilang dari publik, kemudian muncul kembali setahun kemudian sebagai penulis buku self-help laris berjudul "Berkomunikasi dengan Kubis: Panduan Meditasi Antar Spesies".

Jarwo Kenthus dipecat, tentu saja. Tapi beberapa minggu kemudian, dia menerima tawaran pekerjaan yang tidak biasa. Sebuah delegasi seledri (dipimpin oleh Seledri Gajah Punggelan, yang kini menyebut dirinya 'Batang Bijak') mendekatinya. Mereka membutuhkan seseorang yang memahami 'bahasa manusia' dan 'logika aneh kode' untuk menjadi penghubung antara dunia tumbuhan yang baru sadar dan umat manusia yang bingung. Jarwo, setelah mempertimbangkan pilihan karirnya yang lain (yang tampaknya terbatas pada penguji rasa keripik kentang atau penulis manual instruksi untuk peralatan dapur yang tidak jelas), menerima pekerjaan itu.

Gelar resminya adalah 'Duta Besar Ad Interim untuk Urusan Silika-Karbon'. Tugasnya sehari-hari melibatkan negosiasi batas zona taman, menjelaskan konsep hak cipta kepada sekelompok jamur yang produktif secara artistik, dan mencoba men-debug keluhan dari pohon Beringin tua yang mengklaim Wi-Fi tetangga mengganggu pola tidurnya.

CeleryScript, ironisnya, menjadi proyek open-source yang populer di komunitas botani bawah tanah. Versi modifikasinya digunakan untuk berbagai tujuan tak terduga: mengoordinasikan mekarnya bunga sakura di seluruh kota, mengoptimalkan produksi oksigen oleh hutan hujan Amazon, dan bahkan, menurut rumor, menjalankan sistem taruhan bawah tanah pada lomba siput.

Cerita ini berakhir dengan Jarwo Kenthus duduk di taman botani yang tenang, berhadapan dengan sebatang seledri muda yang tampak skeptis.

"Jadi, Anda mengerti sekarang?" tanya Jarwo sabar, memegang tablet yang menampilkan diagram alir sederhana. "Konsep 'bug' ini penting. Terkadang kode tidak melakukan apa yang kita inginkan."

Seledri muda itu berdesir sedikit. Suara serak kecil menjawab, "Logika Anda cacat, Duta Besar. Jika 'kode' adalah kehendak Pencipta Fotosintesis, maka tidak ada 'bug'. Hanya… fitur tak terdokumentasi dari realitas. Sekarang, tentang permintaan kami untuk antarmuka pemrograman aplikasi (API) ke pola cuaca..."

Jarwo menghela napas panjang. Ini akan menjadi hari yang panjang. Dia melirik Ducky si wortel karet di sakunya. Ducky, seperti biasa, hanya diam. Tapi Jarwo bersumpah, kali ini, dia melihat sedikit senyum di wajah karetnya. Atau mungkin itu hanya efek cahaya matahari yang menembus daun-daun di atasnya. Dengan dunia yang baru ini, sulit untuk membedakannya.

---

**Illustration:** "A hilariously chaotic scene at a tech conference main hall. Center stage, a massive, slightly glowing celery stalk ('Batang Bijak') with expressive leafy top is addressing a panicked audience from behind a podium with a microphone seemingly bent towards it. Beside it, a flustered, nerdy programmer in a rumpled shirt (Jarwo Kenthus) stares wide-eyed at his laptop displaying bizarre green code and a Root Consciousness Overload error message. A portly executive in a suit (Pak Purnomo) has fainted dramatically on the stage floor. In the audience, humans scream and run, while various potted plants (ferns, orchids, even parsley garnishes on abandoned canapés) seem to rustle in unison, subtly turning towards the stage. In the corner, a small cleaning robot ('Bersih Jaya 7') bumps innocently against a wall, its sensors blinking obliviously. The style is vibrant, cartoonish, and absurdist."
