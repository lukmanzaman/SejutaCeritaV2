# Kode Kematian Dengung

## Sebuah Ide Cemerlang (Atau Mungkin Hanya Kurang Tidur)

Di sudut sebuah gedung perkantoran yang warnanya mengingatkan pada semangka yang terlalu matang, di dalam departemen Riset & Pengembangan (yang lebih mirip gudang sapu yang diperluas dengan ambisi berlebih) PT. Semprot Jaya Abadi, duduklah Baskoro Wijoyo Kusumo Putro Negoro – atau Bas, bagi mereka yang tidak punya waktu tiga menit untuk menyapanya. Bas adalah seorang programmer. Bukan sembarang programmer, melainkan jenis yang bisa membuat toaster Anda memesan roti gandum utuh secara otomatis dari toko langganan hanya dengan menganalisis remah-remah yang tertinggal, seandainya saja ada yang memintanya melakukan hal seeksentrik itu. Sayangnya, PT. Semprot Jaya Abadi bergerak di bidang yang sedikit kurang glamor: pembasmian nyamuk massal.

Hari itu dimulai seperti biasa, dengan suara dengungan samar dari unit AC yang sepertinya lebih tertarik mendinginkan plafon daripada ruangan, dan aroma samar sitronela yang meresap ke dalam serat karpet, furnitur, bahkan mungkin jiwa para karyawannya. Namun, ketenangan relatif itu pecah ketika Ibu Puspita Lestari Ningrum – Bu Puspa – manajer departemen yang antusiasmenya hanya bisa disaingi oleh ketidakpahamannya akan teknologi – menerobos masuk dengan energi seorang bintang pop yang baru saja menelan baterai AA.

"Bas! Bas! Eureka! Saya dapat ilham!" serunya, melambai-lambaikan tablet yang layarnya menampilkan grafik penjualan yang menurun tajam, seperti lereng gunung yang baru saja mengalami longsor finansial. "Kompetitor kita, si 'Obat Nyamuk Zen' sialan itu, mereka mengklaim bisa mengusir nyamuk dengan 'vibrasi positif'! Vibrasi positif, Bas! Nyamuk mana yang peduli soal vibrasi positif? Kita harus lebih canggih! Kita harus... disruptif!"

Bas mendongak dari layar monitornya, yang menampilkan baris-baris kode yang tampak seperti hieroglif Mesir yang ditulis oleh seseorang yang sedang mabuk berat. "Disruptif, Bu? Maksudnya kita bikin obat nyamuk yang bisa main TikTok?" gumamnya, lebih pada dirinya sendiri.

"Bukan!" Bu Puspa membanting tabletnya ke meja Bas (untungnya meleset dari keyboard mekanikal kesayangannya yang berharga setara sewa kos sebulan). "Lebih baik! Obat nyamuk yang bisa diprogram! Bayangkan, Bas! Konsumen bisa mengatur sendiri strategi pembasmian nyamuk di rumah mereka! Mau fokus ke Aedes Aegypti di pagi hari? Bisa! Mau mode senyap total saat tidur tapi tetap mematikan? Bisa! Mau... mau pola semprotan berbentuk logo perusahaan kita?"

Bas mengerjap. "Memprogram obat nyamuk, Bu? Maksudnya... pakai bahasa pemrograman?"

"Tentu saja! Kamu kan programmer! Ciptakan bahasa baru! Sesuatu yang revolusioner! Sesuatu yang... nyamuk banget!" Bu Puspa tersenyum lebar, seolah baru saja memecahkan masalah kelaparan dunia dengan ide membuat roti dari serbuk gergaji.

Bas menghela napas panjang, napas yang membawa serta aroma sitronela dan keputusasaan ringan. Dia butuh pekerjaan ini. Pasar kerja untuk programmer spesialis toaster cerdas ternyata tidak seluas yang dia bayangkan. "Baik, Bu," katanya pelan. "Sebuah bahasa pemrograman. Khusus untuk obat nyamuk. Akan saya coba."

"Bagus! Namanya harus keren! Bagaimana kalau... NyamukScript? Atau MosquiCode? Atau... GigitByte?" Bu Puspa tampak berpikir keras.

"Saya akan pikirkan namanya nanti, Bu," potong Bas cepat, sebelum proposal nama yang lebih buruk muncul. "Sekarang, kalau Ibu tidak keberatan, saya perlu merenungkan... sintaks pembasmian."

Dan begitulah proyek NyamukScript dimulai. Bukan dengan dentuman besar, tapi dengan helaan napas pasrah dan janji gaji bulan depan.

## Debugging Eksistensi Serangga

Menciptakan NyamukScript ternyata lebih rumit dari sekadar menambahkan IF nyamuk THEN semprot. Bas tenggelam dalam labirin logika serangga yang absurd. Bagaimana membedakan dengungan Culex yang malas dari Aedes yang agresif hanya berdasarkan frekuensi audio? Apakah nyamuk memiliki preferensi terhadap pola semprotan tertentu? Haruskah ada fungsi AVOID_CICAK untuk mencegah pemborosan insektisida pada predator alami nyamuk?

Bas menghabiskan minggu-minggu berikutnya menulis kode yang semakin esoterik. Sintaksnya menjadi mimpi buruk tipografi:
    
    
          DEFINE CONSTANT PI = 3.1415926535... // Penting untuk pola semprot spiral
    DEFINE AREA RuangTamu = POLYGON[(0,0), (5,0), (5,4), (0,4)];
    
    FUNCTION DeteksiDengung(sensorID, minDB, maxDB, targetFreqRange) {
      // Logika rumit melibatkan FFT dan kemungkinan besar machine learning abal-abal
      RETURN boolean;
    }
    
    PROCEDURE SemprotStrategis(targetCoords, jenisNyamuk, tingkatAncaman) {
      VAR polaSemprot;
      SWITCH tingkatAncaman {
        CASE 'Rendah': polaSemprot = 'KabutHalusSenja'; DURATION = 0.1s;
        CASE 'Sedang': polaSemprot = 'ZigZagAgresif'; DURATION = 0.3s;
        CASE 'TINGGI_MERAH_DARURAT_AEDES_AEGYPTI': polaSemprot = 'PULSA_MEMATIKAN_360_DERAJAT'; DURATION = 1.0s; MESSAGE_TO_USER = "ADA DBD DI DEKAT ANDA!";
        DEFAULT: polaSemprot = 'StandarMembosankan'; DURATION = 0.2s;
      }
      ACTUATOR.Spray(coordinates=targetCoords, pattern=polaSemprot, duration=DURATION);
      IF MESSAGE_TO_USER != NULL THEN UserInterface.DisplayAlert(MESSAGE_TO_USER);
    }
    
    // Loop utama yang selalu berjalan
    WHILE (Device.IsActive()) {
      detectedNyamuk = SensorArray.ScanArea(RuangTamu);
      IF detectedNyamuk.count > 0 THEN
        FOR each NyamukInstance in detectedNyamuk {
          IF DeteksiDengung(NyamukInstance.audioSignature, 40, 70, [250Hz, 450Hz]) THEN // Target Aedes betina
            SemprotStrategis(NyamukInstance.estimatedPosition, NyamukInstance.likelySpecies, 'TINGGI_MERAH_DARURAT_AEDES_AEGYPTI');
          ELSE
            // Mungkin hanya lalat atau nyamuk jantan yang tidak berbahaya
            Log.Info("Entitas terbang terdeteksi, kemungkinan tidak berbahaya. Mengamati.");
          END IF
        }
      ELSE
        // Mode hemat energi, mungkin menyemprotkan aroma 'lautan pagi' palsu
        Actuator.EmitScent('OceanBreezeSimulated', intensity='Low');
      END IF
      WAIT(1s); // Jangan terlalu sering scan, nanti baterai habis
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Nyamukscript

IGNORE_WHEN_COPYING_END

Dalam prosesnya, Bas menemukan berbagai keanehan. Nyamuk di lab pengujian tampak bereaksi berbeda terhadap kode yang sama tergantung pada hari dalam seminggu. Hari Senin, mereka cenderung menghindari semprotan dengan manuver udara yang kompleks. Hari Jumat sore, mereka sepertinya pasrah saja. Bas mencatat ini sebagai "Anomali Temporal Serangga Minor" dan memutuskan untuk mengabaikannya demi kesehatan mentalnya sendiri.

Di tengah kegilaan coding itu, Bas, dalam momen keisengan atau kelelahan ekstrem, menambahkan sebuah fitur tersembunyi. Sebuah perintah bernama MODE_DAMAI. Alih-alih menyemprotkan insektisida, perintah ini dirancang untuk melepaskan feromon sintetis berbasis lavender yang, menurut sebuah makalah ilmiah yang sangat meragukan yang dia temukan di sudut gelap internet, seharusnya memiliki efek menenangkan pada arthropoda. Dia tidak pernah bermaksud mengaktifkannya di produk akhir; itu hanya untuk uji coba internal, atau mungkin sebagai tombol panik jika dia secara tidak sengaja menciptakan Skynet versi nyamuk.

Selain itu, ada masalah dengan komponen perangkat keras. Untuk menghemat biaya, departemen pengadaan memilih sensor aroma buatan vendor baru yang murah meriah. Sensor ini sangat sensitif, terutama terhadap linalool, senyawa kimia yang ditemukan dalam... bunga melati. Bas mengeluhkannya dalam memo internal. "Sensor Tipe-M V.0.9 menunjukkan sensitivitas berlebih terhadap senyawa floral tertentu, terutama Melati (Jasminum Sambac). Potensi positif palsu atau overload jika terpapar konsentrasi tinggi. Rekomendasi: Ganti dengan sensor Tipe-G yang lebih mahal tapi stabil." Memo itu, seperti kebanyakan memo Bas yang tidak secara eksplisit menyebutkan "kebakaran" atau "kopi gratis", langsung diarsipkan di bawah kategori "Masalah Teknis Nanti Saja Kalau Ingat".

Sementara Bas berkutat dengan bug ("Kesalahan Logika Dengungan Asinkron" adalah favoritnya), Bu Puspa secara berkala menginterupsi dengan ide-ide "brilian".

"Bas! Bagaimana kalau kita tambahkan fitur 'Mode Pesta Nyamuk'?" usul Bu Puspa suatu Selasa pagi. "Jadi, sebelum disemprot mati, nyamuknya diajak berdisko dulu? Dengan lampu kelap-kelip dari LED di alatnya?"

Bas memijat pelipisnya. "Bu, nyamuk tidak punya apresiasi terhadap musik disko. Dan LED tambahan akan menguras baterai."

"Oke, oke. Ide lain! Integrasi media sosial! Jadi alatnya bisa otomatis posting ke NyamukGram atau TwitNyamuk setiap kali berhasil membasmi seekor nyamuk! 'Baru saja melenyapkan satu Aedes! #PembasmiPro #RumahBebasNyamuk'."

"Bu," kata Bas dengan sabar, "Saya cukup yakin NyamukGram belum ada. Dan kalaupun ada, target demografisnya mungkin agak... terbatas."

"Ah, kamu tidak punya visi, Bas!" Bu Puspa mengibaskan tangannya. "Pokoknya, buat saja sesuatu yang spektakuler untuk demo internal minggu depan. Para petinggi akan datang. Mereka harus terkesan!"

Bas kembali ke kodenya, merasa seperti Sisifus modern yang batunya adalah bug tak berujung dan bos yang berhalusinasi fitur. Dia bergumam pada layar, "Spektakuler, ya? Bagaimana kalau aku buat obat nyamuk ini bisa meramal cuaca berdasarkan pola terbang nyamuk? Itu cukup spektakuler, kan?" Monitornya hanya menampilkan kursor yang berkedip-kedip, seolah setuju dalam diam yang penuh sarkasme.

## Operasi Senyap Nyamuk (Yang Ternyata Tidak Senyap)

Hari demo internal tiba dengan atmosfer yang merupakan campuran aneh antara antusiasme korporat yang dipaksakan dan ketegangan ujian akhir semester. Ruang rapat utama PT. Semprot Jaya Abadi telah disulap. Proyektor menampilkan logo perusahaan yang berputar-putar, meja panjang dipenuhi kue-kue kering yang tampak curiga, dan di sudut ruangan, berdiri sebuah akuarium kaca besar. Di dalamnya, berdengung sekitar seratus nyamuk uji coba – Subjek Alfa hingga Zeta, ditambah beberapa cadangan tak bernama – yang tampak tidak menyadari peran penting mereka dalam revolusi obat nyamuk.

Para petinggi perusahaan, sekumpulan pria dan wanita paruh baya dengan setelan mahal dan ekspresi wajah yang berkisar dari bosan hingga sedikit bingung, duduk mengelilingi meja. Bu Puspa berdiri di depan, memancarkan kepercayaan diri yang biasanya hanya dimiliki oleh orang yang benar-benar tidak tahu apa yang sedang terjadi. Bas duduk di samping proyektor dengan laptopnya, wajahnya datar seperti permukaan danau di hari tak berangin. Dia sudah begadang semalaman untuk memastikan setidaknya fungsi dasar berjalan tanpa menyebabkan kebakaran kecil.

"Selamat pagi, Bapak-bapak, Ibu-ibu!" Bu Puspa memulai dengan senyum lebar. "Hari ini, kita akan menyaksikan fajar baru dalam teknologi pengendalian hama! Sebuah lompatan kuantum! Sebuah... eh... semprotan paradigma!"

Bas menahan keinginan untuk memutar bola matanya begitu keras hingga terlepas dari rongganya.

Presentasi Bu Puspa berjalan lancar, penuh dengan jargon pemasaran ("Sinergi Inovatif!", "Ekosistem Pembasmian Cerdas!", "Pengalaman Pengguna yang Dipersonalisasi Melawan Serangga!") yang membuat para petinggi mengangguk-angguk setuju, meskipun jelas mereka lebih tertarik pada kue kering.

Lalu tiba saatnya demo live. "Sekarang," kata Bu Puspa dramatis, "Bas akan menunjukkan kekuatan NyamukScript!"

Bas menarik napas dalam. Dia mengetikkan perintah pertama: EXECUTE SemprotStrategis(AREA=RuangRapatDemo, tingkatAncaman='Rendah'). Di dalam akuarium, sebuah prototipe obat nyamuk yang tampak seperti persilangan antara diffuser aromaterapi dan senjata laser mainan, berdengung pelan dan mengeluarkan kabut halus. Beberapa nyamuk yang terbang terlalu dekat tampak sedikit limbung dan jatuh.

"Luar biasa!" seru salah satu petinggi, yang namanya Bas lupakan lima detik setelah diperkenalkan.

"Tunggu, masih ada lagi!" kata Bu Puspa. "Bas, coba tunjukkan kemampuan identifikasinya!"

Bas mengetik lagi: ANALYZE NyamukInstance(ID=SubjekGamma). Teks muncul di layar proyektor: "Analisis Subjek Gamma... Spesies: Kemungkinan Besar Culex quinquefasciatus (Nyamuk Rumahan Biasa). Tingkat Ancaman: Rendah. Rekomendasi Tindakan: Abaikan atau Semprot Ringan Jika Mengganggu Tidur Siang."

"Hampir benar," gumam Bas. Subjek Gamma sebenarnya Aedes, tapi setidaknya tidak dikira lalat buah seperti saat uji coba awal. Para petinggi tampak cukup terkesan. Fokus mereka terarah pada layar dan penjelasan Bu Puspa yang semakin bombastis. Ini adalah misdirection yang sempurna. Perhatian semua orang tertuju pada kecanggihan (yang sedikit dilebih-lebihkan) dari perangkat lunak, bukan pada perangkat kerasnya yang murah.

Saat itulah Wati, sekretaris Bu Puspa yang selalu berusaha menyenangkan, masuk diam-diam ke ruangan. Mungkin merasa ruangan itu kurang semarak, dia membawa sebuah vas kristal berisi rangkaian bunga melati segar yang baru dipetik dari taman kantor. Aroma melati yang manis dan kuat mulai memenuhi ruangan, bersaing dengan aroma sitronela dan kue kering basi.

Bas, yang terlalu fokus menjawab pertanyaan teknis dari seorang petinggi tentang "algoritma vektor serangan nyamuk", tidak menyadarinya pada awalnya. Tapi prototipe obat nyamuk di dalam akuarium menyadarinya. Sensor aroma Tipe-M V.0.9 yang terkenal sensitif itu tiba-tiba dibanjiri oleh konsentrasi linalool yang jauh di atas ambang batas toleransinya.

Di layar laptop Bas, log sistem mulai menampilkan pesan-pesan aneh:  
WARNING: Aroma Sensor 0x01 Overload. Reading: 987.5 ppm (Threshold: 50 ppm). Probable Source: Floral Compound Group J.  
ERROR: Command Queue Buffer Overflow due to cascading sensor alerts.  
SYSTEM ALERT: Switching to Failsafe Protocol... Unknown Protocol ID: 0xDEADBEEF initiated.  
DEBUG: Executing fallback routine... MODE_DAMAI selected? Confidence: 32%.

Bas mengerutkan kening melihat log itu, tapi sebelum dia sempat bereaksi, prototipe di akuarium mulai bertingkah aneh.

## Ketika Lavender Bertemu Logika Biner

Alih-alih menyemprotkan kabut insektisida lagi, prototipe itu mulai mengeluarkan kepulan asap ungu pucat yang beraroma... lavender? Aroma lavender yang pekat dan sedikit sintetis menyebar cepat, mengalahkan wangi melati dan sitronela.

"Eh, Bas," Bu Puspa berbisik panik, senyumnya sedikit goyah. "Itu... itu bukan bagian dari demo, kan? Kenapa warnanya ungu?"

Bas mengetik panik di laptopnya. "Sensor melatinya overload, Bu! Sepertinya memicu... sesuatu yang lain!"

Para petinggi mulai bergumam. "Apakah ini fitur aromaterapi?" tanya salah satu dari mereka, tampak tertarik.

Di dalam akuarium, sesuatu yang lebih aneh terjadi. Nyamuk-nyamuk itu tidak mati. Mereka tidak jatuh. Sebaliknya, dengungan kolektif mereka yang panik perlahan mereda. Mereka berhenti terbang tak menentu. Beberapa bahkan hinggap dengan tenang di dinding kaca. Yang lain mulai terbang lagi, tetapi dengan cara yang sangat teratur, membentuk formasi geometris yang samar-samar mengingatkan pada tarian balet udara yang sangat lambat dan membingungkan. Ada yang membentuk spiral, yang lain terbang dalam garis lurus bolak-balik yang presisi.

"Lihat!" seru Bu Puspa tiba-tiba, matanya berbinar melihat peluang, bukan bencana. "Ini... ini adalah fitur baru kami! Mode Penenangan Nyamuk! Kami tidak hanya membunuh mereka, kami membawa kedamaian ke dalam ekosistem rumah Anda!"

Bas menatap Bu Puspa tak percaya. Mode Penenangan Nyamuk? Dia melirik kodenya, lalu ke akuarium. Nyamuk-nyamuk itu sekarang tampak sedang melakukan sinkronisasi gerakan, membentuk pola heksagonal yang berputar pelan.

"Bas," bisik seorang petinggi di sebelahnya, "Apakah ini... aman? Nyamuknya terlihat... terorganisir."

"Ini adalah... eh... kalibrasi lanjutan," Bas tergagap, mencoba terdengar meyakinkan sambil otaknya berputar mencari penjelasan yang masuk akal (atau setidaknya terdengar ilmiah). "Resonansi harmonik kuantum serangga. Dipicu oleh... kombinasi unik frekuensi audio dan partikel aroma lavender. Sangat canggih." Dia merasa seperti penipu ulung yang menjual jembatan Brooklyn kepada turis. Dia memutuskan untuk menyalahkan bunga melati secara implisit. "Tentu saja, lingkungan yang kaya akan senyawa floral tertentu dapat memperkuat efeknya."

Wati, yang membawa vas melati, tampak pucat.

Bu Puspa, yang kini sepenuhnya mengadopsi narasi baru, melanjutkan dengan antusias. "Bayangkan! Obat nyamuk yang tidak hanya mengusir, tapi juga mendidik ulang nyamuk! Menciptakan harmoni! Kami akan menamainya... Obat Nyamuk Zen! Revolusioner!"

Para petinggi, yang awalnya bingung, kini tampak terpesona oleh absurditas situasi dan potensi pemasarannya yang aneh. Diskusi beralih dari efektivitas pembasmian menjadi strategi branding untuk "pengendalian hama holistik".

Bas hanya bisa menatap nanar pada nyamuk-nyamuk yang kini terbang membentuk simbol infinity di dalam akuarium. Dia punya bug serius di tangannya. Bug yang baru saja dipromosikan menjadi fitur utama.

## Paradigma Baru Pengendalian Hama (atau Hanya Kebingungan Massal)

Beberapa bulan kemudian, PT. Semprot Jaya Abadi meluncurkan "Re-Noz" (singkatan dari Revolusi Nyamuk Nol-Stres, nama yang dipilih setelah "Obat Nyamuk Zen" ternyata sudah dipatenkan oleh sebuah perusahaan dupa di Bali). Produk itu menjadi sensasi viral yang membingungkan.

Re-Noz, dengan kemampuannya mengeluarkan aroma lavender pekat dan (konon) membuat nyamuk menjadi tenang dan berperilaku aneh, laku keras. Tagar #NyamukZen dan #ReNozChill mendominasi media sosial. Orang-orang berbagi cerita anekdotal yang semakin absurd.

"Sejak pakai Re-Noz, nyamuk di rumah saya berhenti gigit," tulis seorang pengguna di forum parenting. "Kemarin saya lihat satu nyamuk malah kayak lagi ngelap debu di meja kopi saya pakai kakinya. Mungkin halusinasi, tapi tetep aja aneh."

"Nyamuk di kamar saya sekarang terbangnya muter-muter doang deket lampu, kayak lagi meditasi," lapor pengguna lain di Twitter. "Gak ganggu sih, malah jadi kayak hiasan dinding hidup."

Berita lokal bahkan memuat artikel tentang "Fenomena Nyamuk Sopan di Perkotaan", mengutip seorang ahli entomologi yang sama bingungnya dengan orang lain, yang berspekulasi tentang "efek neurologis tak terduga dari paparan linalool konsentrasi tinggi pada sistem saraf Diptera".

Di tengah kesuksesan yang membingungkan ini, Bas tetap merasa gelisah. Dia duduk di mejanya, yang kini sedikit lebih besar berkat bonus tak terduga dari penjualan Re-Noz. Dia masih yakin bahwa Re-Noz adalah produk cacat yang berbahaya. Sensor melati itu masih menjadi biang keladinya, dan efek "ketenangan" pada nyamuk itu hanyalah hasil dari sistem yang rusak parah, memicu MODE_DAMAI secara acak. Dia mencoba menjelaskan ini kepada Bu Puspa.

"Bu, kita harus menarik Re-Noz!" kata Bas dalam rapat evaluasi. "Ini bukan fitur, ini bug! Kita tidak tahu efek jangka panjangnya! Bagaimana jika nyamuk ini hanya 'tenang' sebelum mereka... saya tidak tahu... bermutasi menjadi nyamuk super cerdas yang kebal lavender?"

Bu Puspa hanya tersenyum. "Bas, Bas, Bas. Jangan terlalu teknis. Konsumen suka. Penjualan meroket. Saham kita naik. Ini namanya inovasi! Lagipula, siapa yang peduli kalau itu bug atau fitur selama menghasilkan uang?" Dia menepuk bahu Bas. "Fokus saja pada pengembangan Re-Noz 2.0. Mungkin bisa bikin nyamuknya menyanyikan lagu perusahaan?"

Bas menyerah. Dia kembali ke mejanya, mencoba memperbaiki bug sensor melati secara diam-diam, meskipun manajemen secara eksplisit melarangnya menyentuh "fitur Zen" tersebut. Dia merasa karyanya, NyamukScript yang kompleks dan (menurutnya) elegan itu, telah disalahartikan secara fundamental. Atau mungkin... mungkin dia yang salah? Mungkin memang ini takdir NyamukScript? Menjadi bahasa pemrograman pertama yang mencapai pencerahan serangga? Pikiran itu membuatnya semakin pusing.

Namun, alam semesta punya cara sendiri untuk menyeimbangkan absurditas. Efek samping yang sama sekali tidak terduga mulai muncul. Jutaan unit Re-Noz yang kini aktif di seluruh kota memompa keluar aroma lavender pekat secara konstan. Aroma ini, ternyata, tidak hanya menarik bagi nyamuk yang sedang mencari ketenangan batin.

Perlahan tapi pasti, spesies ngengat langka dari hutan lindung terdekat mulai tertarik ke kota. Bukan sembarang ngengat, melainkan Psychonauta Luminosa, ngengat raksasa seukuran telapak tangan dengan sayap berpola psikedelik yang berpendar lembut dalam gelap. Awalnya hanya satu atau dua, kemudian lusinan, lalu ratusan. Kota itu kini dipenuhi oleh kawanan ngengat berwarna-warni yang terbang melayang di bawah lampu jalan, hinggap di jendela, dan sesekali mencoba masuk ke kantor PT. Semprot Jaya Abadi.

Bas menatap keluar jendela kantornya. Seekor Psychonauta Luminosa hinggap di kaca, sayapnya berdenyut dengan cahaya hijau dan ungu lembut. Di dalam ruangan, beberapa ekor nyamuk terbang dengan pola spiral yang tenang di dekat langit-langit, tampak tidak terganggu oleh kehadiran ngengat raksasa itu.

Telepon di mejanya berdering. Itu Bu Puspa. "Bas! Ide baru! Bagaimana kalau kita buat produk sampingan Re-Noz? Semacam... 'Penarik Ngengat Estetis'? Bisa dijual sebagai dekorasi rumah interaktif! Saya sudah siapkan presentasinya!"

Bas menutup telepon tanpa menjawab. Dia menatap layar komputernya, tempat kursor berkedip di baris kode NyamukScript yang kosong. Dia mulai mengetik:  
FUNCTION EstablishInterspeciesCommunicationProtocol(entityType='Lepidoptera', dialect='Psychonauta')

Dia berhenti, menghapus baris itu, lalu mengetik komentar:  
// Mungkin sebaiknya aku belajar Python saja.

Di luar jendela, ngengat itu mengepakkan sayapnya sekali, melepaskan debu berkilauan yang tertiup angin malam kota, sementara di bawahnya, nyamuk-nyamuk terus menari dalam ketenangan lavender mereka yang membingungkan. Apakah ini akhir dari masalah hama, atau hanya awal dari babak baru yang lebih aneh lagi, tidak ada yang tahu pasti. Dan Bas, sang arsitek kekacauan tak sengaja ini, hanya bisa menghela napas dan bertanya-tanya apakah toaster-nya di rumah sudah berhasil memesan roti gandum yang benar hari ini.

---

**Illustration:** "A slightly chaotic office meeting room. In the foreground, a programmer (Bas) looks stressed, typing furiously on a laptop displaying bizarre code snippets and error messages about 'Aroma Sensor Overload'. Behind him, his cluelessly enthusiastic boss (Bu Puspa) beams at confused executives in suits. In a large glass tank in the corner, dozens of mosquitoes are flying in weird, synchronized geometric patterns (spirals, hexagons) amidst a faint purple lavender mist emanating from a strange-looking device. Outside the window, giant, psychedelic, glowing moths (Psychonauta Luminosa) are starting to gather, attracted by the scent escaping the building. The overall mood is a mix of corporate absurdity and impending surreal ecological chaos."
