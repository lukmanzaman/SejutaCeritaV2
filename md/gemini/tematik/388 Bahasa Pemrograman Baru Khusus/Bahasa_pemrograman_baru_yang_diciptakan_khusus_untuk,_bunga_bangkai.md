# Kode Beraroma Amis di Taman Belakang

Guntur Wijaksana bukanlah tipe orang yang Anda undang ke pesta makan malam formal, kecuali jika Anda secara spesifik menginginkan seseorang yang bisa menjelaskan perbedaan subtil antara tujuh belas jenis jamur lendir atau, mungkin, mendebatkan keuntungan menggunakan algoritma bubble sort untuk mengatur koleksi tutup botolnya. Rumahnya adalah perpaduan antara laboratorium gila yang kekurangan dana, perpustakaan buku bekas yang mengalami ledakan kecil, dan tempat sampah daur ulang yang terlalu antusias. Di tengah kekacauan terorganisir inilah Guntur mengejar passion-nya yang terbaru dan, bisa dibilang, paling aromatik: hortikultura ekstrem dengan sentuhan digital.

Proyek terkininya berpusat pada spesimen yang agak pemalu namun berpotensi spektakuler: Amorphophallus titanum, atau yang lebih dikenal sebagai bunga bangkai. Guntur menamainya Si Raflen, sebuah nama yang menurutnya memiliki nuansa klasik dan sedikit tragis, cocok untuk tanaman yang siklus hidupnya berpuncak pada pelepasan bau yang bisa membuat kambing pingsan dari jarak dua puluh langkah. Namun, Guntur tidak puas dengan sekadar menunggu alam bekerja. Dia ingin presisi. Dia ingin kontrol. Dia ingin, dalam istilah teknisnya, "mengoptimalkan pengalaman olfaktori melalui intervensi algoritmik."

Maka lahirlah PutresceScript. Bahasa pemrograman baru yang diciptakan Guntur dari nol, dirancang khusus untuk satu tujuan: berinteraksi dengan, dan idealnya mengendalikan, proses biokimia kompleks dari bunga bangkai. Sintaksnya adalah campuran aneh dari Python, Lisp, dan mungkin sedikit resep gulai kambasi yang salah ketik. Perintah seperti initiate_stench_protocol(level=SEVERE, pattern=WAVEFORM_SINUSOIDAL) atau IF fly_count < threshold THEN amplify_putridity(factor=1.15) adalah hal biasa dalam kode Guntur. Tujuannya? Membuat Si Raflen mekar dengan kemegahan busuk yang terkalibrasi sempurna, sebuah mahakarya bau yang akan tercatat dalam sejarah... setidaknya dalam catatan pribadi Guntur.

Di sudut taman belakangnya yang lebih mirip hutan mini terlantar, tersembunyi di balik tumpukan pot terakota pecah dan beberapa eksperimen hidroponik yang gagal (yang sekarang menumbuhkan lumut dengan pola yang mencurigakan), tergeletak sekarung pupuk kompos super eksperimental. Labelnya ditulis tangan dengan spidol permanen yang mulai luntur: "NutriBusuk Formula X - JANGAN DIHIRUP (Mungkin)". Guntur membuatnya sendiri dari campuran limbah dapur pilihan, serbuk gergaji pohon langka yang ia temukan di tempat penebangan ilegal (dia pikir itu kayu apung), dan sedikit bahan kimia pembersih industri yang salah ia pesan secara online saat mencoba membeli vitamin tanaman. Pupuk itu tergeletak di sana, memancarkan aura samar potensi yang belum terungkap, atau mungkin hanya bau asam yang samar. Guntur hampir melupakannya, terlalu sibuk menyempurnakan compiler PutresceScript-nya.

## Algoritma Aroma dan Keluhan Kanan Kiri

Suatu Selasa pagi yang cerah, saat burung-burung berkicau melodi harapan palsu dan tukang roti keliling membunyikan klaksonnya dengan optimisme yang tidak pada tempatnya, Guntur memutuskan inilah saatnya. Si Raflen, setelah minggu-minggu perawatan intensif (yang melibatkan pembacaan puisi surealis karya penyair lokal yang tidak dikenal dan penyiraman dengan air mineral bersoda rasa leci), menunjukkan tanda-tanda siap memasuki fase pra-mekar. Kuncupnya yang besar, menyerupai jantung alien berwarna ungu kusam, tampak berdenyut samar.

"Baiklah, Si Raflen," gumam Guntur, mengetik dengan kecepatan panik di laptop tuanya yang ditempeli stiker "Komputasi Adalah Sihir (Dengan Lebih Banyak Bug)". Laptop itu diletakkan di atas tumpukan batu bata yang diatur dengan hati-hati di samping pot raksasa Si Raflen. Kabel-kabel berwarna-warni menjulur dari port USB laptop, terhubung ke serangkaian sensor aneh yang tertancap di tanah pot dan menempel di kuncup bunga dengan selotip. Ada sensor kelembaban, sensor suhu, sensor pH tanah, dan yang paling penting, "NoseBot 3000"—sensor bau buatan sendiri yang melibatkan spons bekas cuci piring, beberapa kabel jumper, dan papan mikrokontroler Arduino yang diprogram untuk menerjemahkan molekul udara menjadi kode biner (dengan tingkat akurasi yang diakui Guntur sendiri 'agak meragukan').
    
    
          // Skrip Mekar Perdana v1.0 - Semoga Berhasil
    DECLARE VARIABLE target_aroma = "KLASIK_BANGKAI_MATANG";
    DECLARE VARIABLE tolerance = 0.05; // Toleransi deviasi bau
    
    FUNCTION check_environment() {
      IF soil_pH < 5.5 OR humidity > 80% THEN {
        emit_warning_beep(duration=0.5s, frequency=LOW);
        log("Kondisi lingkungan suboptimal. Menyesuaikan...");
        // Di sini seharusnya ada kode penyesuaian, tapi Guntur belum sempat menulisnya
      }
    }
    
    PROCEDURE initiate_bloom_sequence(aroma_profile) {
      log("Memulai urutan mekar dengan profil: " + aroma_profile);
      activate_thermo_regulator(target_temp=28.5C);
      gradual_release_hormone(type="FLORIGEN_X", rate=SLOW);
      monitor_scent_output(target=aroma_profile, error_margin=tolerance);
    }
    
    // --- Program Utama ---
    CALL check_environment();
    log("Siap memulai. Berdoa kepada Dewa Kompilasi.");
    CALL initiate_bloom_sequence(target_aroma);
    LOOP WHILE is_blooming() DO {
      WAIT(60s); // Periksa setiap menit
      IF detect_pest("LalatHijauBesar") > 10 THEN {
        emit_subtle_deterrent_pulse(type="ULTRASONIC_G", intensity=MEDIUM);
        log("Terlalu banyak lalat hijau. Mengaktifkan pengusir halus.");
      }
      // Loop pemantauan bau utama di sini
      current_scent = read_sensor("NoseBot3000");
      deviation = calculate_scent_deviation(current_scent, target_aroma);
      IF deviation > tolerance THEN {
         log("PERINGATAN: Deviasi bau terdeteksi! Mencoba koreksi otomatis...");
         adjust_nutrient_flow(correction_factor= -deviation * 0.8); // Algoritma koreksi 'coba-coba'
      }
    }
    log("Siklus mekar selesai atau dibatalkan.");
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Putrescescript

IGNORE_WHEN_COPYING_END

Guntur menekan tombol 'Run'. Laptop berdengung sedikit lebih keras. Lampu LED kecil di sensor NoseBot 3000 mulai berkedip hijau, lalu kuning, lalu kembali hijau dengan ragu-ragu. Ada getaran halus yang terasa dari pot Si Raflen.

"Berhasil!" seru Guntur, mengusap keringat di dahinya dengan punggung tangan yang terkena sedikit tanah pot. "Sekarang kita tunggu keajaiban—atau setidaknya, kebusukan—terjadi."

Keajaiban yang terjadi berikutnya bukanlah jenis yang diharapkan Guntur. Belum ada bau menyengat yang keluar dari Si Raflen. Namun, dari arah rumah sebelah, terdengar suara pintu dibanting dan langkah kaki marah mendekat.

"GUNTUUUUR!"

Bu Puspita Sari, tetangga sebelah Guntur yang namanya ironis mengingat kebenciannya pada segala jenis aroma non-sabun cuci, berdiri di depan pagar pembatas yang reyot. Wajahnya merah padam, kontras dengan daster bunga-bunga warna pastelnya. Bu Puspita adalah wanita yang percaya pada kerapian, ketertiban, dan bahwa eksperimen ilmiah sebaiknya dilakukan di laboratorium bawah tanah di negara lain, bukan di taman belakang rumah petak di pinggiran kota.

"Ya, Bu Puspita? Ada yang bisa saya bantu?" tanya Guntur dengan nada ceria yang dipaksakan, berusaha menyembunyikan laptopnya di balik punggung.

"Bantu? Bantu?! Bau apa lagi ini yang kau ciptakan, Guntur?! Taman belakangmu sudah seperti tempat pembuangan akhir ilegal! Kali ini baunya seperti... seperti kaus kaki bekas pemain sepak bola yang direndam cuka apel basi!" tuduh Bu Puspita, hidungnya berkerut jijik.

Guntur mengerjap. "Bau? Tapi Si Raflen belum mekar, Bu. Belum ada bau busuk sama sekali. Mungkin Ibu mencium... uh... pupuk kompos saya?"

"Pupuk kompos?!" Bu Puspita melotot. "Pupuk kompos tidak berbau seperti saluran pembuangan neraka yang tersumbat, Guntur! Aku tahu bau pupuk kompos! Suamiku dulu suka berkebun sebelum dia sadar kalau menonton sinetron lebih produktif! Ini bau eksperimen gilamu!"

Guntur mencoba menjelaskan tentang PutresceScript, tentang algoritma aroma, tentang sensor NoseBot 3000. Penjelasannya hanya membuat Bu Puspita semakin yakin bahwa Guntur telah kehilangan akal sehatnya dan kemungkinan besar sedang menciptakan senjata biologis beraroma busuk di halaman belakangnya.

"Pemrograman bunga?! Omong kosong apa itu?! Kau akan membuat kita semua keracunan dengan bau-bauan anehmu itu! Akan kulaporkan kau ke Pak RT! Atau mungkin langsung ke Dinas Kesehatan! Atau... Dinas Pertamanan dan Pemakaman!" ancam Bu Puspita, pilihan terakhirnya diucapkan dengan penekanan dramatis, seolah menyamakan hobi Guntur dengan praktik penguburan ilegal.

"Tapi, Bu..."

"Tidak ada tapi-tapian! Hentikan omong kosong ini atau aku akan mengambil tindakan!" Dengan geraman terakhir, Bu Puspita berbalik dan masuk kembali ke rumahnya yang steril, membanting pintu dengan kekuatan yang cukup untuk menggoyangkan beberapa pot terakota Guntur yang sudah retak.

Guntur menghela napas. Konflik dengan Bu Puspita adalah bug konstan dalam sistem kehidupannya. Dia kembali menatap Si Raflen. Kuncupnya kini tampak sedikit lebih besar, dan warnanya... apakah itu hanya perasaannya, atau ada semburat ungu neon tipis di tepian kelopaknya? Dan hidungnya menangkap aroma samar yang aneh, bukan bau kaus kaki cuka, tapi lebih seperti... durian yang mencoba menyamar menjadi kamper? Guntur menggelengkan kepala. Pasti hanya imajinasinya, atau mungkin efek samping dari kurang tidur dan terlalu banyak minum kopi instan.

## Debugging Dengan Air Cucian Beras

Beberapa jam kemudian, imajinasi Guntur tampaknya menjadi kenyataan yang sangat aromatik. Si Raflen memang mulai mengeluarkan bau, tapi itu adalah bau yang salah secara fundamental. Alih-alih aroma bangkai klasik yang kaya dan kompleks yang ia program, yang keluar adalah perpaduan membingungkan antara parfum melati murahan yang terlalu manis, sedikit bau amis ikan basi, dan sentuhan akhir—yang paling membingungkan—aroma permen karet rasa bubblegum. Lebih buruk lagi, warna kuncupnya kini jelas-jelas memancarkan cahaya ungu neon yang lembut namun nyata, seolah-olah Si Raflen memutuskan untuk merayakan Halloween lebih awal.

"Tidak, tidak, tidak!" gumam Guntur panik, menatap layar laptopnya. Log PutresceScript penuh dengan pesan kesalahan yang samar dan tidak membantu. ERROR: Scent Deviation Exceeds Threshold. Attempting Correction... Correction Failed. Aroma Profile Unstable. Code: MELATI_AMIS_BUBBLEGUM?.

"Melati Amis Bubblegum?!" seru Guntur pada Si Raflen. "Itu bahkan bukan kategori bau yang valid! Bagaimana bisa kau menghasilkan bau seperti itu?!" Si Raflen, tentu saja, tidak menjawab, hanya terus memancarkan cahaya ungu neon dan aroma anehnya yang semakin menusuk hidung.

Guntur memasuki mode debugging panik. Dia memeriksa ulang kodenya—tidak ada yang salah secara sintaksis. Dia memeriksa sensor NoseBot 3000—membersihkannya dengan kapas alkohol, meniup-niupnya, bahkan mencoba mengkalibrasinya ulang menggunakan sepotong keju tua sebagai referensi (yang hanya membuat log semakin kacau). Dia memeriksa kabel-kabelnya, memastikan tidak ada yang terlepas atau digigit oleh tikus eksperimental yang mungkin kabur dari proyek lamanya.

Dalam keputusasaannya, Guntur teringat sebuah tips yang ia baca di forum online obskur bernama "Tanaman Aneh & Solusi Lebih Aneh". Seorang pengguna dengan nama samaran 'AkarMistik69' mengklaim bahwa menyiram tanaman yang 'bertingkah aneh' dengan air bekas cucian beras dapat 'menyetel ulang energi bio-elektriknya'. Guntur, yang biasanya sangat skeptis terhadap hal-hal mistis kecuali jika melibatkan kode biner, kini merasa tidak punya pilihan lain.

Dia berlari ke dapur, mengambil segayung air keruh bekas mencuci beras untuk makan siangnya, dan kembali ke taman belakang. Dengan khidmat yang tidak pada tempatnya, dia mulai menyiramkan air cucian beras itu ke pangkal Si Raflen.

"Setel ulang energimu, wahai bunga!" perintah Guntur. "Kembalilah ke profil aroma KLASIK_BANGKAI_MATANG! Patuhi algoritmanya!"

Tentu saja, air cucian beras itu tidak banyak membantu. Bau Melati Amis Bubblegum tetap bertahan, mungkin sedikit lebih lembab sekarang. Cahaya ungu neonnya tampak sedikit berkedip, tapi Guntur tidak yakin apakah itu efek 'penyetelan ulang energi' atau hanya karena baterai laptopnya mulai lemah.

## Inspeksi Olfaktori Kelurahan

Upaya debugging Guntur yang semakin absurd (yang pada satu titik melibatkan upaya menempelkan kristal kuarsa ke sensor suhu) tiba-tiba terinterupsi oleh suara batuk yang dibuat-buat dari arah gerbang depan. Seorang pria berkemeja safari berwarna khaki kaku, lengkap dengan topi pith helmet yang tampak sedikit kebesaran dan sebuah papan klip yang dipegang erat di dada, berdiri di sana dengan ekspresi serius yang dipaksakan. Di belakangnya, Bu Puspita mengintip dengan senyum penuh kemenangan.

"Selamat siang," kata pria itu dengan nada datar yang menyiratkan bahwa 'selamat' adalah konsep relatif yang tidak berlaku di hadapan pelanggaran peraturan daerah. "Saya Teguh Kaku, dari Dinas Pertamanan dan... eh... Pemakaman, Divisi Pengawasan Olfaktori Lingkungan Pemukiman."

Guntur menelan ludah. Dinas Pertamanan dan Pemakaman? Divisi Pengawasan Olfaktori? Ini pasti ulah Bu Puspita.

"Ada yang bisa saya bantu, Pak Teguh?" tanya Guntur, berusaha terdengar normal sambil buru-buru menyembunyikan gayung bekas air cucian beras di belakang pot Si Raflen.

Pak Teguh Kaku mengeluarkan formulir berlapis-lapis dari papan klipnya. "Kami menerima laporan adanya 'gangguan aroma tingkat signifikan' yang berasal dari properti ini. Laporan menyebutkan bau yang deskripsinya... agak tidak konsisten. Mulai dari 'kaus kaki cuka' hingga 'parfum melati dicampur ikan busuk'." Pak Teguh melirik catatan kecil. "Ah ya, dan ada tambahan 'permen karet basi'."

Bu Puspita mengangguk penuh semangat dari belakang Pak Teguh. "Benar sekali, Pak! Baunya berubah-ubah! Seperti monster bau yang tidak bisa memutuskan ingin jadi apa!" kesaksiannya jelas dilebih-lebihkan, buah dari kejengkelan yang terakumulasi dan mungkin sedikit imajinasi liar.

Pak Teguh mengabaikan Bu Puspita dan mengalihkan perhatiannya pada Si Raflen yang kini bersinar ungu neon dengan bangga. "Dan... tanaman apa ini, jika boleh saya tahu? Warnanya tidak sesuai dengan standar palet warna flora lokal yang disetujui dalam Perda No. 7 Tahun 2011."

Guntur mencoba menjelaskan. Tentang Amorphophallus titanum, tentang PutresceScript, tentang bug aneh yang menyebabkan bau dan warna yang tidak diinginkan. Penjelasan Guntur, yang penuh dengan istilah teknis seperti 'algoritma feromon', 'interferensi sinyal bio-kimia', dan 'debug mode', hanya membuat Pak Teguh mengerutkan kening lebih dalam.

"Pemrograman... bunga?" ulang Pak Teguh, mencatat sesuatu di formulirnya dengan pensil mekanik yang ujungnya tampak setajam keraguannya. "Apakah itu... legal?"

"Tentu saja legal! Ini sains!" bantah Guntur. "Hanya saja ada sedikit... anomali tak terduga."

Pak Teguh menghela napas panjang, mengeluarkan alat aneh dari tas selempangnya. Alat itu tampak seperti persilangan antara pengering rambut model lama dan terompet mainan anak-anak, dengan sebuah corong besar di ujungnya. "Baiklah. Sesuai prosedur standar, saya harus melakukan pengukuran tingkat kebauan menggunakan Olfactometer Digital Portabel Model ODP-KLR-02B."

Pak Teguh menyalakan alat itu. Terdengar suara dengungan rendah dan serangkaian bunyi 'bip' yang tidak meyakinkan. Dia mengarahkan corong alat itu ke arah Si Raflen. Layar LCD kecil di alat itu mulai menampilkan angka-angka acak dan simbol-simbol aneh.

"Hmm," gumam Pak Teguh. "Pembacaannya tidak stabil. Terkadang menunjukkan 'Aroma Tak Dikenal Kategori 7', lalu melompat ke 'Potensi Iritasi Hidung Ringan', lalu... 'Kesalahan Sensor: Harap Kalibrasi dengan Aroma Standar (Melati atau Kopi)'." Dia memukul-mukul alat itu pelan. "Alat ini sering error kalau bertemu aroma yang tidak ada di database kelurahan."

Investigasi tampaknya menemui jalan buntu birokrasi. Fokus bergeser dari bug Guntur ke ketidakmampuan alat Pak Teguh dan kompleksitas formulir yang harus diisi. Guntur hampir merasa lega, teralihkan dari masalah utamanya, sampai Pak Teguh berkata, "Meskipun alat ini bermasalah, laporan dari saksi mata (dia melirik Bu Puspita) dan observasi visual terhadap tanaman non-standar ini cukup untuk mengeluarkan Peringatan Tertulis Pertama."

## Pupuk Pemberontak

Peringatan tertulis. Itu adalah kata-kata yang paling ditakuti Guntur setelah 'segmentation fault'. Dia harus menemukan penyebab bug ini, dan cepat. Sementara Pak Teguh sibuk mencoba membuat Olfactometer-nya bekerja dengan meniup-niup corongnya, Guntur kembali memutar otaknya. Kode sudah diperiksa. Sensor (meskipun meragukan) tampaknya berfungsi sesuai spesifikasinya yang meragukan. Air cucian beras jelas tidak berguna. Apa lagi yang berubah?

Pandangannya menyapu taman belakang yang berantakan itu, melewati tumpukan pot, selang air yang melingkar seperti ular malas, dan... berhenti di karung pupuk kompos NutriBusuk Formula X yang tergeletak di sudut, tidak jauh dari pot Si Raflen. Karung itu sedikit terbuka, dan Guntur menyadari ada uap tipis, nyaris tak terlihat, yang keluar dari isinya, berkilauan aneh di bawah sinar matahari sore.

Dan kemudian, seperti breakpoint yang tiba-tiba muncul di baris kode yang tepat, Guntur menyadarinya. Pupuk itu! Dia membuatnya dari campuran limbah dapur eksperimental (termasuk kulit pisang fermentasi dan ampas kopi yang diberi ragi roti), serbuk gergaji pohon aneh itu, dan bahan kimia pembersih industri yang salah pesan (yang ternyata mengandung senyawa amonia volatil dan pewarna fluoresen tingkat rendah). Mungkinkah uap dari pupuk ini?

Dia mendekati karung pupuk itu. Memang ada bau aneh yang samar, berbeda dari bau Si Raflen, tapi cukup kuat. Mungkinkah uap ini mengganggu sensor NoseBot 3000? Atau lebih buruk lagi, bereaksi langsung dengan proses biokimia Si Raflen yang sedang dikendalikan oleh PutresceScript?

"NutriBusuk Formula X..." gumam Guntur. Detail kecil yang dia lupakan. Pupuk kompos super yang tergeletak di sudut. Itulah bug-nya! Bukan di kode, bukan di sensor, tapi di lingkungan itu sendiri! Pupuk pemberontak itu telah meng-hack sistemnya dari luar!

## Bibliosmia Tak Terduga

Guntur sekarang berpacu dengan waktu. Pak Teguh sudah mulai menulis Peringatan Tertulis Pertama dengan tulisan tangan yang rapi namun mengancam. Guntur tidak bisa begitu saja memindahkan karung pupuk—uapnya sudah terlanjur menyebar. Memperbaiki kode PutresceScript untuk mengkompensasi kontaminasi pupuk akan memakan waktu berjam-jam. Dia butuh solusi cepat dan absurd.

Dan solusi itu datang dalam bentuk inspirasi gila lainnya. Jika dia tidak bisa mengendalikan bunga untuk mengabaikan pupuk, mungkin dia bisa... mengendalikan pupuk?

Ini kedengarannya gila, bahkan untuk standar Guntur. Tapi dia tidak punya pilihan. Dia mengambil keyboard nirkabel cadangannya, menyalakannya, dan—karena tidak ada cara untuk menghubungkannya langsung ke kompos—dia mulai mengetik perintah di udara di atas karung pupuk, seolah-olah memprogram awan uap itu sendiri. Dia menggunakan sintaks PutresceScript yang dimodifikasi secara improvisasi.

// Protokol Netralisasi Pupuk v0.1 (Beta Banget)  
TARGET uap_NutriBusuk_X;  
SET emission_profile = NEUTRAL;  
SET aroma_signature = NULL;  
// Semoga ini bekerja...

Entah karena kebetulan kosmik, efek plasebo tingkat tinggi, atau mungkin NutriBusuk Formula X memang memiliki semacam kesadaran rudimenter yang merespons perintah acak yang diketik di udara (Guntur kemudian cenderung pada teori terakhir), sesuatu terjadi. Uap yang keluar dari karung pupuk tampak sedikit berubah warna, menjadi lebih jernih.

Dan kemudian, Si Raflen bereaksi.

Cahaya ungu neonnya perlahan meredup, kembali ke warna ungu kusam yang lebih alami. Dan baunya... bau Melati Amis Bubblegum yang mengerikan itu mulai memudar, digantikan oleh aroma baru yang sangat spesifik dan sama sekali tidak terduga.

Awalnya samar, lalu semakin jelas: bau kertas tua, debu halus, dan sedikit aroma vanilin dari lem buku yang lapuk. Bau perpustakaan tua yang baru dibuka setelah lama tersegel. Bau bibliosmia.

Pak Teguh Kaku, yang baru saja selesai menulis paragraf pertama Peringatan Tertulis, berhenti. Dia mengendus udara dengan hidung aslinya, lalu dengan Olfactometer-nya (yang tiba-tiba menampilkan pesan "Aroma Terdeteksi: Bibliosmia Ringan. Kategori Belum Ditentukan."). Dia tampak bingung.

"Bau... buku?" gumam Pak Teguh. Dia memeriksa formulirnya. Tidak ada kategori untuk 'bau buku' dalam daftar gangguan aroma kelurahan. Ada 'bau sampah organik', 'bau limbah industri', 'bau masakan menyengat', bahkan 'bau durian di luar musim', tapi tidak ada 'bau buku tua'.

Bu Puspita, yang mengantisipasi bau busuk yang akan memvalidasi keluhannya, juga tampak bingung. Dia mengendus udara. "Ini... tidak busuk," katanya ragu. "Agak... pengap? Seperti gudang arsip?" Dia tidak bisa marah pada bau buku. Itu terasa tidak pantas.

Guntur menatap Si Raflen, yang kini berdiri tegak dengan kuncupnya yang berwarna normal, namun mengeluarkan aroma perpustakaan yang tenang. Dia memeriksa log PutresceScript. Tidak ada pesan error baru. Hanya log terakhir: Aroma Profile Stabilized. Current Signature: UNKNOWN_BIBLIOSMIA_PROFILE. System Nominal.

"Ah," kata Guntur dengan senyum lebar yang dipaksakan. "Itu... fitur tak terduga dari PutresceScript versi 1.1 beta! Mode Aroma Literasi. Untuk merangsang minat baca pada serangga penyerbuk, mungkin?"

Pak Teguh Kaku menatap Guntur, lalu ke Si Raflen, lalu ke formulirnya yang kini tampak tidak relevan. Dia terjebak dalam limbo birokrasi. Tidak ada peraturan untuk bau buku yang berasal dari bunga bangkai. Setelah beberapa saat terdiam canggung, dia akhirnya mengambil keputusan.

"Karena aroma saat ini tidak termasuk dalam kategori gangguan yang terdefinisi dalam Perda," katanya sambil melipat formulirnya dengan hati-hati, "dan Olfactometer saya tidak dapat mengklasifikasikannya secara definitif, saya akan mencatat ini sebagai 'Anomali Olfaktori Minor Tingkat Rendah' dan memberikan Peringatan Lisan untuk 'tidak mengulangi keanehan yang membingungkan petugas'." Dia menatap Guntur tajam. "Pastikan tanaman Anda... berbau normal lain kali."

Dengan itu, Pak Teguh Kaku memberi hormat singkat yang kaku dan pergi, meninggalkan Guntur dan Bu Puspita dalam keheningan yang hanya dipecahkan oleh dengungan samar laptop Guntur dan kepulan aroma buku tua dari Si Raflen.

Bu Puspita menatap Si Raflen sekali lagi, rasa ingin tahunya mengalahkan kejengkelannya. "Jadi... baunya seperti buku, ya?" tanyanya, nadanya sedikit melunak. "Buku apa kira-kira?" Dia pulang dengan perasaan campur aduk, mungkin bertanya-tanya apakah Guntur punya 'koleksi langka' di tamannya.

Guntur menghela napas lega. Krisis teratasi, meskipun dengan cara yang paling tidak terduga. Dia menepuk pot Si Raflen. "Kerja bagus, Nak. Meskipun kau sedikit... menyimpang dari spesifikasi." Dia melirik karung NutriBusuk Formula X dengan curiga. Mungkin pupuk itu memang lebih dari sekadar kompos biasa.

Saat senja mulai turun, Guntur kembali ke laptopnya, sudah merencanakan PutresceScript versi 2.0. Mungkin untuk mengendalikan pola warna pada anggrek? Atau menyinkronkan mekarnya bunga matahari dengan lagu pop favoritnya? Di belakangnya, Si Raflen berdiri tenang, memancarkan aroma lembut perpustakaan tua ke udara malam. Seekor lalat buah kecil mendarat di kelopaknya, tampak mencoba 'membaca' permukaannya sebelum terbang lagi, mungkin sedikit lebih terpelajar dari sebelumnya. Dan dari karung pupuk di sudut, Guntur bersumpah dia bisa merasakan getaran samar kepuasan.

---

**Illustration:** "An eccentric, slightly disheveled programmer in a messy backyard frantically aiming a wireless keyboard towards a large sack of steaming, oddly glowing compost labeled 'NutriBusuk Formula X'. Nearby, a giant Titan Arum flower (corpse flower) in a huge pot has stopped glowing neon purple and now emits a faint, dusty yellow aura, smelling faintly of old books. A stiff, bureaucratic man in a khaki uniform scratches his head, looking utterly baffled at his malfunctioning digital nose-measuring device which displays 'ERROR: BIBLIOSMIA?'. The nosy neighbor woman peeks over the fence, sniffing the air with a confused expression instead of anger."
