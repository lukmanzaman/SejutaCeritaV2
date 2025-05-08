# Algoritma As Empat Warna

## Pengantar ke Kekompleksan Kartuonis

Profesor Alistair Quibble bukanlah orang yang mudah puas dengan kesederhanaan. Baginya, permainan kartu seperti Cangkulan atau bahkan Solitaire adalah puncak gunung es dari potensi komputasional yang tersembunyi di balik 52 (atau kadang-kadang 54, tergantung pada tingkat keberanian filosofis Anda mengenai peran Joker) lembar karton berlaminasi. Dunia, menurut Profesor Quibble, tidak membutuhkan lebih banyak permainan kartu; dunia membutuhkan cara yang lebih rumit secara tidak perlu untuk mendeskripsikan, menganalisis, dan, jika mungkin, mengendalikan permainan kartu yang sudah ada. Inilah sebabnya, setelah tujuh belas tahun penelitian intensif yang didanai oleh hibah misterius dari "Yayasan Pengembangan Logika Rekreasi" (yang oleh sebagian orang dicurigai hanyalah rekening bank pribadi paman Profesor Quibble yang kaya raya dan eksentrik), lahirlah KARTUscript.

KARTUscript bukanlah bahasa pemrograman biasa. Lupakan C++, Python, atau bahkan COBOL yang terhormat. KARTUscript dirancang dengan satu tujuan mulia: memodelkan setiap aspek permainan kartu dengan tingkat kepedulian semantik yang berbatasan dengan obsesif. Sintaksnya adalah perpaduan aneh antara notasi teori himpunan, jargon kasino, dan keputusasaan murni. Misalnya, untuk membagikan lima kartu kepada Pemain 1, Anda tidak hanya menulis sesuatu yang membosankan seperti deal(player1, 5). Oh, tidak. Dalam KARTUscript, perintah yang benar adalah:
    
    
          INITIATE_DISTRIBUTION {
      TARGET_RECIPIENT := PlayerEntity("Pemain1");
      CARD_QUANTITY := 5;
      DISTRIBUTION_STYLE := FLAIR.SUBTLE_YET_AUTHORITATIVE;
      ENSURE_RANDOMNESS_LEVEL := PROBABILITY.ACCEPTABLE_FOR_CASUAL_PLAY;
      CALLBACK_ON_ERROR := FUNCTION { LogError("Pembagian gagal. Salahkan gravitasi?"); };
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Kartuscript

IGNORE_WHEN_COPYING_END

Fungsi CALLBACK_ON_ERROR sangat penting, karena menurut dokumentasi setebal 1.200 halaman KARTUscript (dijilid dalam kulit imitasi berwarna merah marun), "kemungkinan kegagalan dalam operasi kardinalitas fundamental tidak pernah nol, terutama jika medan magnet lokal sedang tidak bersahabat atau ada kucing di dekat dek."

Asisten setia Profesor Quibble, dan bisa dibilang satu-satunya entitas di planet ini yang benar-benar memahami (atau setidaknya mentolerir) KARTUscript, adalah Chip. Chip bukanlah manusia. Chip, secara harfiah, adalah keping poker tua berbahan dasar tanah liat dengan sedikit lecet di tepinya dan noda yang mencurigakan mirip saus barbekyu. Melalui serangkaian kecelakaan laboratorium yang melibatkan generator medan statis, setumpuk kartu tarot bekas, dan sekaleng minuman energi rasa blueberry, Chip memperoleh kesadaran terbatas dan kemampuan berkomunikasi—meskipun kosakata utamanya terdiri dari istilah taruhan. "Naikkan taruhanmu pada loop rekursif itu, Bos!" atau "Aku all-in pada kompilasi yang berhasil kali ini!" adalah kontribusi verbal khasnya.

Profesor Quibble sendiri adalah sosok yang… mencolok. Tinggi kurus dengan rambut putih acak-acakan yang seolah menentang hukum fisika, ia selalu mengenakan jas lab berwarna krem ​​pucat (bahkan saat tidur, menurut rumor) dan sebuah fez—bukan sembarang fez, tapi fez yang dengan susah payah dibuat dari kartu remi bekas yang dijahit menjadi satu. Di mejanya yang berantakan, di antara tumpukan kertas, diagram alir yang membingungkan, dan remah-remah biskuit jahe, terdapat satu benda yang ia anggap sebagai jimat keberuntungannya: sebuah kartu Joker antik. Kartu itu sedikit melengkung karena usia, warnanya agak pudar, dan di sudutnya terdapat noda tinta aneh yang samar-samar berbentuk seperti teko teh. Profesor Quibble sering kali menatap noda itu saat merenungkan masalah sintaksis yang sangat pelik, seolah-olah teko mini itu menyimpan jawaban atas paradoks logika kardinalitas.

Kini, momen besar telah tiba. Profesor Quibble akan memperkenalkan KARTUscript kepada dunia (atau setidaknya kepada siapa pun yang cukup penasaran atau tersesat untuk menghadiri) dalam sebuah acara peluncuran akbar di "Institut Studi Probabilitas Terapan dan Permainan Meja" (ISPTdPM), sebuah lembaga akademis bergengsi yang gedungnya secara mencurigakan terlihat seperti kasino yang gagal direnovasi.

## Debut yang Agak Terkocok

Aula seminar ISPTdPM dipenuhi dengan campuran audiens yang membingungkan. Ada beberapa akademisi berwajah serius yang terlihat seperti sedang menganalisis probabilitas keruntuhan langit-langit akustik. Ada sekelompok investor teknologi yang jelas-jelas salah alamat, mata mereka berkaca-kaca karena kebingungan atau jet lag. Dan yang paling menarik, ada kontingen kecil penjudi paruh baya dengan tatapan mata tajam dan jaket kulit usang, yang sepertinya berharap acara ini akan mengungkapkan trik curang baru yang revolusioner. Di sudut belakang, seorang wanita dengan rambut merah menyala dan ekspresi skeptis abadi tampak mencoret-coret sesuatu di buku catatannya dengan agresif. Ini adalah Brenda "The Blender" Higgins, mantan pemain poker profesional yang karirnya berakhir prematur setelah insiden yang melibatkan tuduhan "penataan ulang dek yang terlalu antusias secara fisik" selama turnamen besar.

Profesor Quibble naik ke podium dengan langkah yang sedikit goyah, fez kartu reminya miring dengan sudut yang mengkhawatirkan. Chip, bertengger di bahunya, mengeluarkan bunyi klik pelan. "Taruhan dibuka, Bos. Jangan fold sekarang," bisik keping poker itu.

Presentasi Profesor Quibble dimulai. Dan segera menjadi jelas bahwa ini tidak akan berjalan mulus. Ia meluncur ke penjelasan teknis yang sangat mendalam tentang perbedaan antara CARDINALITY_ESTIMATE dan ABSOLUTE_COUNT dalam konteks setumpuk kartu Piatnik standar versus setumpuk kartu Tarot Marseille. Ia menampilkan slide demi slide berisi diagram sintaksis KARTUscript yang menyerupai sirkuit elektronik yang digambar oleh laba-laba mabuk.

"Dan perhatikan," kata Profesor Quibble dengan antusias, menunjuk ke baris kode yang rumit, "bagaimana KARTUscript secara elegan menangani ambiguitas semantik dari kartu 'Jack'. Kita tidak hanya menyebutnya 'Jack'. Kita menggunakan konstruksi ENTITY_CARD { Rank := JACK; Suit := VariableSuit(ContextDependent); PotentialAlias := ['Knave', 'Valet', 'That_Annoying_One']; }!"

Keheningan canggung menyelimuti ruangan, hanya dipecah oleh dengungan proyektor tua dan suara seseorang di barisan depan yang tertidur mendengkur pelan. Narator, harus diakui, merasa lebih tertarik pada pola noda air di langit-langit yang anehnya menyerupai peta Tasmania, atau kualitas canapé udang yang disajikan di lobi—agak kenyal, jika Anda bertanya.

"Omong kosong!" sebuah suara lantang memecah kesunyian. Itu Brenda Higgins. "Semua teori mewah ini tidak ada artinya jika algoritma pengocok Anda payah! Bisakah KARTUscript Anda melakukan shuffle Faro yang sempurna? Atau bahkan shuffle Riffle standar tanpa bias yang dapat diprediksi setelah 7 kali pengocokan?"

Profesor Quibble tampak tersinggung. "Nona Higgins, KARTUscript memiliki fungsi PERMUTE_DECK yang sangat canggih, dengan opsi untuk ShuffleStyle=RIFFLE, ShuffleStyle=HINDU, ShuffleStyle=OVERHAND, dan bahkan ShuffleStyle=HYPER_CHAOTIC untuk keperluan teoretis! Tentu saja adil!"

"Buktikan," tantang Brenda, melipat tangannya.

Merasa tertantang, Profesor Quibble memutuskan untuk melakukan demo langsung. "Baiklah! Kita akan memprogram permainan 'Snap' sederhana! Permainan anak-anak! Ini akan menunjukkan kekuatan dan kesederhanaan KARTUscript!"

Ia mulai mengetik dengan panik di laptopnya, memproyeksikan kode ke layar. Jari-jarinya menari di atas keyboard, sesekali berhenti untuk berkonsultasi dengan Chip. "Chip, bagaimana sintaks untuk mendeteksi kecocokan peringkat visual?"

"Pasang taruhan pada VISUAL_RANK_EQUIVALENCE, Bos! Jangan lupa parameter toleransi bayangan!" jawab Chip.

Setelah beberapa menit mengetik yang menegangkan, Profesor Quibble menekan tombol 'Run'. Proyektor berkedip. Kode KARTUscript mulai dieksekusi. Di layar, dua tumpukan kartu virtual muncul. Lalu... sesuatu yang tidak terduga terjadi. Alih-alih kartu dibagikan secara virtual, kartu remi fisik mulai menyembur keluar dari lensa proyektor. Puluhan, kemudian ratusan kartu—As Sekop, Ratu Hati, Tujuh Keriting—melayang turun ke arah penonton yang terkejut.

"Astaga!" seru Profesor Quibble. "Itu seharusnya tidak terjadi! Parameter OUTPUT_TARGET pasti disetel ke REALITY.PHYSICAL secara tidak sengaja!"

Kepantikan ringan meletus. Para akademisi mencoba menangkap kartu dengan jaring kupu-kupu teoretis mereka. Para investor teknologi memeriksa apakah ini adalah fitur augmented reality baru. Para penjudi secara naluriah mencoba mengumpulkan kartu-kartu bagus. Brenda Higgins hanya menggelengkan kepalanya. "Sudah kubilang," gumamnya. "Algoritma pengocoknya pasti bermasalah."

Di tengah kekacauan, narator memperhatikan bahwa salah satu kartu Tiga Berlian yang melayang mendarat dengan anggun di atas canapé udang terakhir yang tersisa. Kombinasi warna yang menarik, pikir narator. Merah dan pink pucat.

## Bisikan di Lorong Kasino

Peluncuran KARTUscript secara resmi dicap sebagai "bencana yang menarik secara fenomenologis" oleh dewan ISPTdPM. Profesor Quibble sangat terpukul. Ia duduk di kantornya yang berantakan, menatap kosong pada tumpukan kartu yang berhasil dikumpulkan dari aula seminar. Fez-nya tergeletak miring di atas monitor.

"Ini semua salahku, Chip," keluhnya. "Bahasa yang begitu elegan, begitu murni... disalahpahami, diejek..."

"Jangan check, Bos," kata Chip menghibur. "Anggap saja ini bad beat. Kocok ulang dan bagikan lagi besok. Mungkin coba fungsi DEBUG_REALITY_LEAKAGE()?"

Namun, berita tentang kemampuan aneh KARTUscript menyebar seperti api di antara kalangan tertentu. Bukan di dunia teknologi arus utama, tetapi di sudut-sudut internet yang lebih gelap dan lorong-lorong kasino yang remang-remang. Rumor beredar tentang bahasa pemrograman yang dapat memanipulasi probabilitas kartu, yang dapat mewujudkan kartu dari udara tipis (atau setidaknya dari proyektor).

Di sebuah perpustakaan umum yang tenang di pinggiran kota, sesosok bayangan membungkuk di atas terminal komputer. Jari-jarinya yang kurus dengan cepat mengunduh dokumentasi KARTUscript yang bocor. Sebelum pergi, sosok itu meninggalkan catatan samar di atas meja, ditulis di bagian belakang slip taruhan pacuan kuda: "Proyek Flush Kerajaan dimulai. Target: Sumber Kode. Operan: Sungai Kartu." Ini adalah tanda pertama dari Sindikat Sintaks, sebuah organisasi rahasia yang kabur (dan terus terang, tidak terlalu kompeten) yang melihat potensi jahat—atau setidaknya potensi keuntungan yang meragukan—dalam KARTUscript. Tujuan mereka? Menggunakan bahasa tersebut untuk hal-hal seperti memenangkan setiap permainan Solitaire online di dunia secara bersamaan, atau mungkin memanipulasi pasar global untuk kartu remi bergambar anak kucing. Pemimpin mereka, seorang wanita misterius yang hanya dikenal sebagai Madame Flush, memiliki ambisi besar dan pemahaman yang sangat terbatas tentang pemrograman.

Upaya awal Sindikat untuk mendapatkan kode sumber KARTUscript dari Profesor Quibble sangatlah kikuk. Mereka mencoba menyuap Chip dengan sekaleng semir logam dan voucher diskon untuk toko aksesori poker. Chip, tentu saja, menolak dengan tegas ("Taruhan rendah! Aku hanya menerima chip kasino denominasi tinggi atau algoritma sorting yang efisien!"). Mereka mencoba menyamar sebagai petugas kebersihan, tetapi malah membersihkan kantor yang salah dan secara tidak sengaja memoles patung perunggu pendiri ISPTdPM hingga berkilau membutakan. Fokus pada upaya-upaya menyedihkan ini membuat Sindikat tampak seperti ancaman utama, penjahat utama dalam drama KARTUscript ini. Namun, seperti sering terjadi dalam urusan yang melibatkan logika yang dipelintir dan probabilitas yang berubah-ubah, ancaman sebenarnya sering kali bersembunyi di tempat yang paling tidak terduga—atau dalam hal ini, di dalam kode itu sendiri.

## Logika Lepas Kendali

Brenda Higgins, meskipun awalnya skeptis, kini merasa terusik. Bencana di peluncuran itu... aneh. Bukan sekadar bug pemrograman biasa. Ada sesuatu yang lebih mendasar, lebih liar tentang KARTUscript. Didorong oleh rasa ingin tahu profesional (dan mungkin sedikit kebosanan), ia berhasil mendapatkan salinan KARTUscript (melalui saluran yang tidak akan ia diskusikan, tetapi mungkin melibatkan pertukaran algoritma pengocok rahasianya dengan seorang peretas yang menyukai pai apel).

Ia mulai bereksperimen, fokus pada fungsi PERMUTE_DECK yang kontroversial itu. "Mari kita lihat seberapa 'hyper chaotic' ini sebenarnya," gumamnya, mengetikkan baris kode berikut:
    
    
          FOR i FROM 1 TO 10000 {
      PERMUTE_DECK(TargetDeck := Deck("Standard52"), Style := HYPER_CHAOTIC, EnsureFairness := MAYBE);
      OUTPUT_STATE(Target := LogFile("ChaosLog.txt"));
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Kartuscript

IGNORE_WHEN_COPYING_END

Ia menjalankan program tersebut di laptop tuanya yang kuat. Awalnya, tidak ada yang terjadi. Log file mulai terisi dengan urutan kartu yang tampaknya acak. Lalu, teleponnya mulai berdering. Itu dari klub bridge lokal. Lalu dari toko sulap di ujung jalan. Lalu dari kasino kecil di pusat kota.

Sesuatu yang sangat aneh sedang terjadi. Di seluruh area dengan radius sekitar lima blok dari apartemen Brenda, setiap dek kartu remi—baik yang sedang digunakan, disimpan di laci, atau bahkan yang masih dalam kemasan—tiba-tiba mengatur ulang dirinya sendiri. Bukan secara acak, tetapi menjadi urutan palindromik yang sempurna. Di klub bridge, Tangan Utara dan Selatan tiba-tiba memegang kartu cermin yang identik. Di toko sulap, dek "Invisible Deck" secara ironis menjadi sangat terlihat dan tersusun rapi (As-2-3...Raja...3-2-As). Di kasino, meja Blackjack terhenti karena setiap kartu yang dibagikan menciptakan simetri yang membingungkan secara matematis.

Kekacauan palindromik melanda. Orang-orang bingung. Para pesulap merasa profesi mereka terancam. Para pemain kartu kompulsif mengalami krisis identitas.

Profesor Quibble, mendengar berita itu, merasa ngeri sekaligus sedikit bangga. "Barbar!" serunya tentang metode Brenda. "Dia menggunakan HYPER_CHAOTIC tanpa memahami implikasi kuantumnya! Itu bukan bug dalam bahasa saya! Itu adalah penyalahgunaan estetika algoritmik!" Ia bersikeras bahwa KARTUscript sempurna; hanya penggunanya yang kurang apresiasi terhadap keanggunan probabilistik.

Narator, sementara itu, mulai membuat katalog jenis-jenis palindrom yang diamati. Ada palindrom berdasarkan nilai (A23...K...32A), berdasarkan warna (Merah-Hitam-Merah...Hitam-Merah-Hitam...), bahkan beberapa kasus palindrom diagonal yang sangat langka pada kartu yang diletakkan dalam formasi tertentu. Fenomena sosiologisnya kurang menarik dibandingkan keindahan matematis murni dari kekacauan yang teratur ini.

## Teapot di Tumpukan Kartu

Sindikat Sintaks, salah mengira kekacauan palindromik sebagai demonstrasi kekuatan KARTUscript yang disengaja, memutuskan bahwa mereka harus mendapatkan kode sumbernya sekarang juga. Madame Flush memerintahkan operasi "pencurian data" di kantor pusat ISPTdPM, yang kebetulan juga merupakan tempat Profesor Quibble bekerja.

Operasi itu adalah rangkaian komedi kesalahan. Agen lapangan Sindikat, yang terdiri dari seorang akuntan yang tidak puas, seorang mantan pesulap panggung yang dipecat karena terlalu sering menghilangkan kelincinya sendiri, dan seorang mahasiswa filsafat yang tersesat, berhasil menyusup ke gedung ISPTdPM. Namun, mereka langsung tersesat di koridor yang membingungkan (yang memang dirancang menyerupai labirin kasino). Mereka mengira lemari sapu sebagai ruang server utama dan menghabiskan dua puluh menit mencoba meretas gagang pintu dengan sendok plastik. Akhirnya, mereka berhasil menemukan kantor Profesor Quibble, tetapi kemudian terjebak di pintu putar lobi saat mencoba melarikan diri dengan membawa pot tanaman hias yang mereka kira berisi data rahasia.

Sementara Sindikat sibuk dengan ketidakbecusan mereka, Profesor Quibble, Brenda Higgins (yang datang untuk mengeluh tetapi malah terseret ke dalam pemecahan masalah), dan Chip sedang berusaha keras melacak sumber anomali palindromik. Brenda yakin itu ada di fungsi PERMUTE_DECK. Quibble bersikeras itu adalah "interferensi medan informasi eksternal".

Mereka menelusuri jejak eksekusi KARTUscript. Fungsi PERMUTE_DECK memang memanggil banyak sub-rutin, tetapi yang paling mencurigakan adalah fungsi yang jarang digunakan dan didokumentasikan dengan buruk yang ditulis oleh Quibble bertahun-tahun lalu: ResolveAmbiguity_Joker(). Fungsi ini seharusnya menangani kasus-kasus tepi di mana kehadiran atau ketiadaan Joker memengaruhi logika permainan.

"Mengapa fungsi Joker dipanggil oleh pengocok standar?" tanya Brenda.

"Ah," kata Quibble, "itu untuk menangani kemungkinan teoretis bahwa sebuah dek mungkin secara diam-diam mengandung Joker, bahkan jika tidak seharusnya. Tindakan pencegahan logis!"

Mereka memeriksa kode ResolveAmbiguity_Joker(). Isinya penuh dengan konstanta aneh dan referensi ke "variabel lingkungan probabilistik". Dan ada satu komentar kode yang sangat ganjil: // TODO: Selidiki interaksi aneh dengan Objek Jimat Pribadi Tipe-J?.

"Objek Jimat Pribadi Tipe-J?" Brenda mengerutkan kening.

Mata Profesor Quibble melebar. Ia menoleh ke mejanya yang berantakan. Ke arah kartu Joker antik yang sedikit melengkung itu. Ke arah noda tinta berbentuk teko teh.

"Astaga," bisiknya. "Teko itu!"

Dengan tangan gemetar, ia mengambil kartu Joker itu. Di bawah mikroskop digital darurat (yang dibuat dari webcam lama dan lensa pembesar), noda tinta itu mengungkapkan sifat aslinya. Itu bukan tinta. Itu adalah rangkaian pola geometris mikroskopis yang kompleks dan tampak berdenyut samar.

"Ini bukan noda," kata Quibble. "Ini... ini matriks probabilitas sub-eterik! Saya ingat sekarang! Kartu ini milik Paman Cuthbert saya, yang mengklaim memenangkannya dalam permainan poker melawan seekor luwak penjelajah waktu! Saya pikir dia hanya eksentrik!"

Ternyata, kartu Joker antik itu adalah artefak probabilistik yang aneh. Matriks mikroskopis di atasnya berinteraksi dengan cara yang tidak terduga dengan kompilator KARTUscript—khususnya fungsi ResolveAmbiguity_Joker()—setiap kali operasi yang melibatkan ketidakpastian tinggi (seperti pengocokan HYPER_CHAOTIC) dilakukan di dekatnya. Entah bagaimana, melalui prinsip-prinsip fisika kuantum yang hanya dipahami oleh luwak penjelajah waktu, kartu itu "membocorkan" keteraturan matematis (dalam hal ini, palindrom) ke dalam proses acak.

## Penyelesaian Gaya Rumah Kartu

Tepat ketika pencerahan probabilistik ini terjadi, pintu kantor Profesor Quibble didobrak terbuka. Bukan dengan ledakan dramatis, tetapi lebih seperti bunyi gedebuk yang diikuti oleh serangkaian umpatan pelan. Sindikat Sintaks akhirnya berhasil masuk, dipimpin oleh Madame Flush yang tampak kesal dan sedikit kusut setelah insiden pintu putar.

"Profesor Quibble!" seru Madame Flush, mencoba terdengar mengancam sambil merapikan blazernya. "Serahkan kode sumber KARTUscript, atau hadapi... konsekuensi yang tidak menyenangkan!"

Di belakangnya, akuntan, pesulap, dan mahasiswa filsafat tampak lebih tertarik pada koleksi teko teh Profesor Quibble yang berjejer di rak.

Profesor Quibble, yang kini memahami akar masalahnya, tampak tenang. Brenda, di sisi lain, melihat peluang. "Kode sumber? Bahasa ini lebih merupakan kutukan daripada berkah," katanya sambil melirik kartu Joker di tangan Quibble. "Tapi mungkin kita bisa mendemonstrasikan fitur terbarunya."

Dengan anggukan dari Quibble, Brenda dengan cepat mengetik beberapa perintah KARTUscript di laptopnya, kali ini dengan sengaja menargetkan "medan probabilistik lokal" di sekitar Sindikat, menggunakan kartu Joker sebagai semacam antena fokus.
    
    
          APPLY_EFFECT {
      TargetGroup := EntityGroup("SindikatBodoh");
      EffectType := MILD_PHYSICAL_INCONVENIENCE;
      Parameter := ["Shoelace_SelfTying(Complexity=HIGH)", "Vehicle_DirectionLock(Direction=LEFT_ONLY)"];
      FocusObject := Item("PeculiarJokerCard");
      Duration := MINUTES(10);
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Kartuscript

IGNORE_WHEN_COPYING_END

Tidak ada kilatan cahaya atau ledakan. Hanya serangkaian bunyi "aduh" dan "ups" pelan. Tali sepatu semua anggota Sindikat tiba-tiba mengikat diri menjadi simpul pelaut yang rumit. Di luar jendela, mobil van pelarian mereka terlihat mulai berputar-putar tak terkendali di tempat parkir, hanya bisa berbelok ke kiri.

Madame Flush menatap tali sepatunya dengan tak percaya, lalu ke arah mobil van yang berputar. "Ini... ini tidak ada dalam brosur!" serunya.

Ancaman Sindikat Sintaks mengempis secepat ban mobil van mereka (yang juga secara misterius kempes di sisi kanan saja). Mereka bukanlah dalang jahat; mereka hanyalah sekelompok orang yang kurang beruntung dan terlalu ambisius yang tersandung ke dalam situasi yang jauh di luar pemahaman mereka. Bahaya sebenarnya adalah interaksi tak terduga antara teknologi yang terlalu canggih (KARTUscript) dan artefak yang benar-benar aneh (kartu Joker).

Dengan Sindikat yang sibuk mencoba melepaskan ikatan tali sepatu mereka, Profesor Quibble dengan tenang mengetik solusi permanen:
    
    
          REGISTER_IGNORE_RULE {
      TargetObject := Item("PeculiarJokerCard");
      Reason := "Potential source of unwanted palindromic determinism and/or temporal badger interference.";
      Scope := GLOBAL;
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Kartuscript

IGNORE_WHEN_COPYING_END

Ia kemudian dengan hati-hati memasukkan kartu Joker antik itu ke dalam sebuah kaleng biskuit tua berlapis timah yang kebetulan ada di mejanya (digunakan untuk menyimpan penghapus cadangan). "Itu seharusnya mengisolasinya dari kompilator," katanya puas.

Pihak keamanan ISPTdPM, yang akhirnya berhasil menemukan jalan keluar dari kebingungan akibat peta bangunan yang tidak jelas, tiba untuk menahan anggota Sindikat Sintaks, yang sebagian besar menyerah tanpa perlawanan, lebih karena frustrasi dengan tali sepatu mereka daripada ancaman hukum.

## Epilog: Taruhan Berikutnya

KARTUscript tidak pernah benar-benar merevolusi dunia pemrograman. Namun, ia menemukan ceruk pasarnya di antara para penggemar solitaire yang sangat obsesif, ahli teori permainan yang suka mensimulasikan skenario poker hipotetis yang melibatkan centaur dan griffin, serta beberapa seniman digital yang menggunakannya untuk menghasilkan seni generatif berbasis kartu yang membingungkan.

Profesor Quibble, merasa bahwa ia telah mengatakan semua yang perlu dikatakan tentang kartu, mengalihkan perhatiannya ke proyek baru: DICEscript, bahasa pemrograman yang dirancang khusus untuk memodelkan lemparan dadu dengan tingkat kerumitan yang sama menggelikannya. Chip hanya bisa mengerang dari tempatnya di meja. "Oh, tidak lagi," keluh keping poker itu. "Snake eyes di baris pertama kode, aku bisa merasakannya..."

Brenda Higgins, menemukan bakat tak terduganya dalam menangani anomali probabilistik, membuka sebuah firma konsultan kecil bernama "Resolusi Anomali Probabilistik Higgins & Rekan" (rekan satu-satunya adalah kucingnya, Schrödinger, yang memiliki kemampuan luar biasa untuk berada di dalam dan di luar sebuah kotak kardus secara bersamaan).

Dan kartu Joker antik itu? Ia tetap aman di dalam kaleng biskuit berlapis timah di kantor Profesor Quibble. Kadang-kadang, larut malam, ketika angin bertiup dengan cara tertentu, Profesor Quibble bersumpah bisa mendengar suara kertakan gigi yang sangat kecil dan samar-samar berbau ozon dari dalam kaleng. Tapi itu mungkin hanya imajinasinya. Atau mungkin tidak. Di dunia di mana bahasa pemrograman bisa membuat kartu terbang dan teko teh mikroskopis bisa membengkokkan probabilitas, siapa yang tahu pasti? Narator sendiri lebih memilih untuk tidak memikirkannya terlalu dalam, dan malah merenungkan pola menarik pada serat kayu meja Profesor Quibble, yang tampak seperti peta fjord Norwegia jika Anda menyipitkan mata dan sedikit memiringkan kepala.

---

**Illustration:** "Absurdist scene: At a podium in a slightly dilapidated lecture hall, a thin, wild-haired professor (Prof. Quibble) wearing a fez made of playing cards looks horrified as hundreds of physical playing cards magically shoot out of the projector beam towards a confused audience of academics and shady gambler types. A tough-looking woman with bright red hair (Brenda) heckles from the audience. On the professor's shoulder, a single sentient poker chip (Chip) facepalms (as much as a chip can). Style: Whimsical, slightly chaotic, detailed cartoonish."
