# Debugging Dosa Darah Digital

## Kelahiran yang Kurang Diharapkan di Larut Malam

Probo Widianto menatap layar monitornya dengan ekspresi yang merupakan campuran kompleks antara kelelahan kafein tingkat lanjut, keputusasaan eksistensia… bukan, keputusasaan proyek, dan sesuatu yang mirip dengan rasa ingin tahu seekor hamster yang baru saja menemukan tombol merah besar bertuliskan "Jangan Ditekan". Di luar jendela kantor lantai 17 Gedung Menara Aspirasi Kebablasan, Jakarta menggeliat dalam tidurnya yang penuh polusi cahaya. Jam dinding digital di atas kubikelnya menunjukkan pukul 03:17 AM, waktu yang oleh banyak peradaban dianggap tidak sopan untuk terjaga, kecuali Anda adalah penjaga mercusuar, pembuat roti sourdough artisan, atau programmer yang dikejar tenggat waktu oleh bos bernama Pak Lumut.

Pak Lumut, nama asli Subagyo Lumut Pranoto, adalah seorang visioner. Setidaknya, itulah yang tertulis di kartu namanya yang dicetak pada kertas daur ulang beraroma nilam. Visi terbarunya, yang ia sampaikan kepada Probo tiga minggu lalu dengan antusiasme seorang penjual panci anti lengket di arisan ibu-ibu, adalah menciptakan "Bahasa Pemrograman Disruptif Generasi Berikutnya™". Apa yang akan diprogram? Itu detail kecil yang belum terpikirkan. Yang penting disruptif.

Maka, Probo, programmer senior (senior dalam artian sudah bekerja di sana lebih dari enam bulan, sebuah rekor di perusahaan startup Pak Lumut yang perputaran karyawannya secepat mode fesyen remaja), ditugaskan menciptakan bahasa ini dari nol. Nama proyeknya: "Proyek Chimera". Nama bahasa sementaranya, yang terlintas di benak Probo saat melihat poster film horor kelas B di bus kota: "FangScript".

Malam ini adalah tenggat waktu internal (baca: Pak Lumut akan mulai mengirim emoji marah via WhatsApp jika tidak ada kemajuan). Probo, dalam keputusasaannya, mulai mengetik sintaks-sintaks aneh, mencampurkan elemen Python, sedikit Lisp untuk gaya eksotis, dan beberapa baris yang ia yakini berasal dari resep rendang ibunya yang salah ia salin. Ia mencoba membuat fungsi sederhana: hidupkan_lampu().
    
    
          // Fungsi untuk menyalakan lampu, mungkin?
    DEFINE FUNCTION nyala_terang (INTENSITAS: integer DEFAULT 100)
      REQUIRES MOONLIGHT_LEVEL < 5 // Hanya bekerja saat gelap? Kenapa tidak?
      INVOKE ABILITY: Illuminate(Target=LampuMejaProbo, Brightness=INTENSITAS)
      ON_SUCCESS: PRINT "Klik! Terang benderang seperti harapan palsu."
      ON_FAILURE: EMIT_SOUND('kelelawar_bingung.wav') // Placeholder, harusnya error log
      MAYBE_ALSO { // Blok opsional yang Probo tambahkan karena bosan
        REVERSE_GRAVITY(Target=Stapler, Duration=2s)
      }
    END FUNCTION
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Fangscript

IGNORE_WHEN_COPYING_END

Probo menekan 'Run'. Tidak terjadi apa-apa pada lampu mejanya. Namun, dari luar jendela terdengar suara kepakan sayap panik diikuti bunyi gedebuk pelan. Lalu sunyi. Probo mengangkat bahu. Mungkin hanya kucing jatuh dari pohon. Atau drone pengantar paket yang kehilangan sinyal. Ia mencoba lagi, kali ini dengan fungsi matikan_kipas_angin().
    
    
          DEFINE FUNCTION hembusan_berhenti (TARGET_DEVICE: string)
      ASSERT target_device HAS_PROPERTY 'RotatingBlades'
      IF system.time.hour > 22 OR system.time.hour < 5 // Hanya efektif malam hari? Absurd.
        SET PROPERTY (TARGET_DEVICE, 'RotationSpeed', 0)
        WHISPER "Psst... tidur sana." // Komentar kode yang sangat tidak profesional
      ELSE
        YELL "BELUM WAKTUNYA MALAS-MALASAN!" // Mode Pak Lumut?
      ENDIF
      SIDE_EFFECT { // Efek samping acak, untuk 'disrupsi'
        SCHEDULE_MEETING(Topic="Evaluasi Kinerja Kelelawar Kompleks", Time=Tomorrow, Attendees=@NocturnalFlyingMammals)
      }
    END FUNCTION
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Fangscript

IGNORE_WHEN_COPYING_END

Kipas angin di sudut ruangannya tetap berputar santai. Namun, Probo bersumpah mendengar suara decitan protes bernada tinggi dari ventilasi udara. Dan entah mengapa, kalender digitalnya tiba-tiba menambahkan jadwal rapat baru untuk besok pagi dengan peserta yang sangat spesifik. Di luar, suara kepakan sayap panik terdengar lagi, kali ini lebih banyak dan lebih kacau.

Probo mulai curiga. Ia menambahkan satu fungsi iseng, terinspirasi dari film vampir murahan yang ia tonton semalam suntuk.
    
    
          DEFINE FUNCTION modus_menghindar_matahari (SUBJEK: entity)
      REQUIRES SUBJEK.allegiance == 'CreaturesOfTheNight' // Ini pasti tidak akan cocok dengan apa pun... kan?
      ENSURE SUBJEK.location.indoors == TRUE
      APPLY_EFFECT(SUBJEK, 'SunlightAversion', Level=11) // Skala 1-10, tapi Probo suka angka 11.
      FORCE_ACTION(SUBJEK, 'SeekNearestCoffinOrDarkCloset')
      LOG "Subjek disarankan mencari tempat teduh. Atau peti mati. Terserah."
      // Tambahan iseng:
      SET PREFERENCE(SUBJEK, 'FavoriteBeverage', 'TomatoJuice_BrandX')
    END FUNCTION
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Fangscript

IGNORE_WHEN_COPYING_END

Ia menjalankan kode itu tanpa target spesifik, hanya untuk melihat apakah compiler-nya akan error. Tidak ada error. Yang ada adalah suara gedebuk yang jauh lebih keras dari luar, diikuti serangkaian teriakan frustrasi dalam aksen Eropa Timur yang kental, dan samar-samar terdengar keluhan tentang noda jus tomat di kerah jubah.

Probo Widianto membeku. "Oh tidak," bisiknya pada kaktus mini di mejanya, yang ia beri nama Pakis. "Kurasa FangScript bukan hanya sekadar nama."

## Subjek Uji Coba Pertama dan Keluhan Seputar Sinetron

Pak Lumut tiba keesokan paginya dengan semangat membara, mengenakan kemeja batik sutra bergambar skema sirkuit terpadu. "Probo! Anak Emasku! Bagaimana Proyek Chimera? Sudah disruptif? Sudah siap mengubah paradigma?" semburnya, menepuk punggung Probo cukup keras hingga kacamata Probo melorot.

Probo, yang hanya tidur dua jam dan menghabiskan sisa malamnya dengan paranoid melihat bayangan bergerak di langit, mencoba menjelaskan penemuannya yang tidak disengaja. "...jadi, Pak, sepertinya FangScript... entah bagaimana... bisa berinteraksi dengan... yah... makhluk malam?"

Mata Pak Lumut membelalak, bukan karena ngeri, tapi karena melihat potensi pasar baru. "Makhluk malam? Maksudmu...?"

"Kelelawar, Pak. Dan... mungkin... ehm... folklor Eropa Timur tertentu?" Probo menelan ludah.

Pak Lumut terdiam sejenak, jarinya mengetuk-ngetuk dagu. Lalu, senyum lebar tersungging di wajahnya. "Brilian! Ini lebih baik dari yang kubayangkan! Otomatisasi Nokturnal! Manajemen Sumber Daya Undead! Bayangkan efisiensinya, Probo! Kita bisa optimalkan rute penerbangan mereka, jadwalkan gigitan sesuai KPI, bahkan mungkin A/B testing jenis darah!"

"Tapi, Pak..." Probo mencoba menyela, "Ini mungkin berbahaya? Dan ilegal? Dan melanggar beberapa hukum fisika serta kesopanan?"

"Nonsense!" potong Pak Lumut. "Inovasi tidak mengenal batas, Probo! Kita butuh subjek uji coba. Yang kooperatif. Ada kenalan?"

Probo ingin menjawab "Tidak, Pak, saya biasanya bergaul dengan sesama programmer yang alergi sinar matahari dan hidup dari mi instan," tapi ia teringat sesuatu. Beberapa bulan lalu, saat mencari kontrakan murah di pinggiran kota, ia tak sengaja bertemu dengan seorang pria eksentrik bernama Vladislav Popescu di sebuah kedai kopi 24 jam yang terkenal dengan kopi hitamnya yang sekuat penyesalan pagi hari. Vladislav, atau 'Vladdy' begitu ia memperkenalkan diri, bekerja sebagai 'konsultan gaya hidup nokturnal independen' (Probo curiga itu kode untuk pengangguran), selalu berpakaian serba hitam, dan mengeluh tentang kualitas layanan antar darah sintetis lokal.

"Ada... satu orang, Pak," kata Probo ragu. "Namanya Vladdy. Dia... unik."

Singkat cerita, setelah negosiasi yang melibatkan janji pasokan jus tomat premium selama setahun dan langganan platform streaming khusus sinetron Turki, Vladdy setuju menjadi 'beta tester' FangScript.

Sesi pengujian pertama diadakan di ruang server kantor yang remang-remang (Vladdy menolak keras pencahayaan fluorescent). Probo duduk di depan terminal, jari-jarinya gemetar. Pak Lumut berdiri di sampingnya, mencatat dengan antusias di tabletnya. Brenda Sitompul, kepala bagian QA (Quality Assurance merangkap Quantity of Annoyance), bersandar di dinding dengan tangan bersedekap, wajahnya skeptis seperti biasa. Vladdy duduk di kursi putar yang terlalu modern untuk jubah beludru hitamnya, mengipasi diri dengan pamflet perusahaan.

"Oke, Vladdy," kata Probo. "Kita mulai dengan yang simpel. Perintah: TERBANG_KELILING_RUANGAN(Durasi=10s, Gaya=Elegan)."
    
    
          EXECUTE COMMAND terbang_keliling_ruangan ON VladislavPopescu_ID7883
      WITH Duration = 10 seconds
      WITH Style = 'Elegant' // Semoga dia tidak menabrak AC
      LOG_PERFORMANCE = TRUE
      REPORT_EMOTIONAL_STATE = TRUE // Fitur baru Pak Lumut
    END COMMAND
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Fangscript

IGNORE_WHEN_COPYING_END

Probo menekan Enter. Vladdy menghela napas panjang, lalu melayang perlahan dari kursinya. Namun, alih-alih terbang elegan, gerakannya kaku dan canggung, seperti drone yang baterainya hampir habis. Ia berputar dua kali, nyaris menabrak proyektor, sebelum mendarat kembali dengan bunyi gedubrak pelan.

"Kurang elegan," komentar Brenda datar.

"Bagaimana perasaanmu, Vladdy?" tanya Pak Lumut bersemangat.

"Seperti penari balet yang terjebak dalam jeli," gerutu Vladdy. "Dan sedikit mual. Bisakah kita coba perintah yang lebih berguna? Misalnya, GANTI_CHANNEL_TV_KE_SINETRON_BARU(Judul='CintaAbadiDiBosporus')?"

Probo mengabaikan permintaan itu. "Baik, coba yang ini: BERUBAH_BENTUK(TargetBentuk=KelelawarKecil)."
    
    
          INITIATE TRANSFORMATION FOR VladislavPopescu_ID7883
      TARGET_FORM = 'Chiroptera_Miniature'
      ENSURE Reversibility = TRUE // Penting!
      AVOID CollateralDamage = TRUE // Semoga tidak ada bulu rontok di server
    END TRANSFORMATION
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Fangscript

IGNORE_WHEN_COPYING_END

Hasilnya lebih... tak terduga. Vladdy memang menyusut, tapi bukan menjadi kelelawar. Ia berubah menjadi sesuatu yang menyerupai hamster gemuk dengan sayap kecil yang mengepak-ngepak putus asa dan kumis yang bergetar marah.

"Ini penghinaan!" cicit suara bernada tinggi dari makhluk hamster-kelelawar itu. "Saya terlihat seperti aksesori tas tangan yang gagal!"

Pak Lumut mencatat: "Perlu kalibrasi ukuran dan spesies target. Potensi pasar di industri hewan peliharaan eksotis?"

Brenda hanya memutar bola matanya.

Sesi berlanjut dengan serangkaian kegagalan yang semakin absurd. Perintah HIPNOTIS_TARGET(Target=Brenda, Pesan='BerikanSemuaKopiDinginmu') hanya membuat Brenda mengangkat alis dan bertanya, "Anda bicara pada saya?". Perintah PANGGIL_SERIGALA_PELIHARAAN() menghasilkan suara lolongan dari ponsel Probo (itu nada deringnya).

Probo mulai putus asa. Ia melirik catatan lamanya dan menemukan sebuah perintah yang ia tulis sebagai lelucon: AKTIFKAN_MODE_BAWANG_PUTIH(Level=Rendah). Ia tak pernah bermaksud menjalankannya.
    
    
          // INI HANYA UNTUK BERCANDA! JANGAN DIJALANKAN!
    SET CONFIGURATION VladislavPopescu_ID7883
      PROPERTY = 'GarlicSensitivity'
      VALUE = 'MildAnnoyance' // Tingkat 'bersin sesekali'
      // GARLIC_MODE = TRUE // INI BARIS YANG BERBAHAYA! JANGAN AKTIFKAN!
    END CONFIGURATION
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Fangscript

IGNORE_WHEN_COPYING_END

Entah karena lelah atau jarinya terpeleset, Probo tanpa sengaja menghapus dua garis miring di depan baris GARLIC_MODE = TRUE dan menekan Enter.

Seketika, Vladdy, yang sudah kembali ke bentuk normalnya, mulai bersin. Bukan bersin biasa, tapi bersin yang menggema, bersin yang seolah merobek struktur ruang-waktu. "Hatchii! Aduh! Kenapa tiba-tiba... hatchiii!... hidungku gatal sekali? Apa ada yang pesan... hatchiii!... pizza dengan topping bawang putih ekstra?"

"Menarik," gumam Pak Lumut. "Reaksi alergi terkontrol. Bisa jadi fitur keamanan!"

Brenda menyipitkan mata. "Probo, apa yang baru saja kau lakukan?"

Probo memucat. "Saya... saya tidak sengaja."

Di luar dugaan, setelah bersin hebat beberapa kali, Vladdy berhenti. Ia mengendus udara. "Aneh. Sudah hilang. Tapi sekarang saya jadi ingin makan roti bawang." Ia lalu kembali mengipasi dirinya. "Jadi, soal sinetron Turki itu..."

Probo mencatat dalam hati: efek GARLIC_MODE=TRUE level rendah tampaknya hanya sementara dan menyebabkan keinginan makan roti bawang. Sebuah detail kecil yang ia anggap remeh saat itu. Sangat remeh.

## Rapat Dewan Taring Tengah Malam dan Birokrasi Abadi

Berita tentang 'manusia fana yang bisa menyuruh vampir menari seperti hamster bersayap' menyebar lebih cepat daripada gosip di grup WhatsApp ibu-ibu kompleks. Komunitas vampir lokal, yang ternyata jauh lebih terorganisir (dan birokratis) daripada yang dibayangkan Probo, terusik. Sebuah Rapat Dewan Taring Darurat diadakan di lokasi yang sangat rahasia: ruang bawah tanah sebuah restoran Padang 24 jam yang terkenal dengan rendangnya yang sekeras argumen politisi.

Probo dan Pak Lumut (Brenda menolak ikut, dengan alasan "Saya punya standar, dan rapat di bawah restoran Padang bukan salah satunya") dipanggil untuk 'memberikan klarifikasi'. Vladdy ikut serta, lebih karena penasaran apakah rendangnya benar-benar enak.

Ruang bawah tanah itu didekorasi dengan gaya campuran antara ruang rapat kantor kelurahan dan kastil Drakula versi hemat anggaran. Ada meja panjang dari kayu jati imitasi, kursi lipat logam, proyektor tua yang layarnya sedikit miring, dan beberapa obor listrik yang berkedip-kedip (hemat energi, rupanya). Di dinding tergantung potret-potret para 'Tetua' dengan ekspresi muram, beberapa di antaranya tampak mencurigakan mirip selebriti tahun 80-an yang diedit dengan taring palsu.

Dewan terdiri dari lima vampir yang tampak sangat penting dan sangat bosan. Ada Baron Von Klemperer, seorang pria Jerman dengan monocle dan aksen yang lebih kental dari saus kacang sate; Lady Araminta Dubois, seorang wanita Prancis anggun yang terus menerus memeriksa kukunya yang runcing; Dimitri Volkov, pria Rusia bertubuh besar yang sepertinya bisa menghancurkan meja dengan satu tangan; Kenji Tanaka, vampir Jepang pendiam yang hanya berkomunikasi lewat haiku samar; dan Pangeran Raden Mas Aryo Sukamto III, vampir Jawa ningrat yang berbicara dengan bahasa halus dan penuh sindiran.

"Jadi," Baron Von Klemperer memulai, suaranya serak seperti pintu makam yang jarang dibuka. "Anda ini Tuan... Lumut? Dan Tuan... Probo? Yang menciptakan mainan baru untuk mengganggu tidur abadi kami?"

"Bukan mainan, Yang Mulia Baron!" sahut Pak Lumut dengan senyum bisnisnya. "Ini adalah solusi manajemen sumber daya nokturnal yang revolusioner! FangScript akan meningkatkan efisiensi Anda! Bayangkan pelaporan mangsa secara real-time! Analisis prediktif pola patroli hansip! Integrasi dengan kalender fase bulan!"

Lady Araminta mendengus. "Efisiensi? Mon Dieu, kami ini makhluk malam yang elegan, bukan pabrik tekstil. Apa selanjutnya? Kartu absen sidik jari darah?"

Dimitri Volkov menggeram. "Teknologi ini... melemahkan. Tradisi adalah kekuatan."

Kenji Tanaka berdehem pelan, lalu berkata, "Bulan pucat di layar / Kode menari, taring tumpul / Angin membawa debu."

Semua mata memandang Probo, yang berusaha keras untuk tidak terlihat seperti ingin melarikan diri. Pangeran Aryo Sukamto tersenyum tipis. "Mas Programmer," sapanya halus. "Niat panjenengan mungkin baik, kadosipun. Namun, perlu diingat, jagad lelembut niki punya aturan sendiri. Ibaratnya, jangan mencoba mengajari kelelawar terbang pakai remote control."

"Tapi... tapi ini bisa membantu!" Probo membela diri. "Contohnya Vladdy! Kami berhasil mengoptimalkan jadwal tidurnya sehingga dia tidak lagi melewatkan episode perdana sinetron favoritnya!"

Vladdy, yang sedang asyik mencicipi sampel rendang, mengangguk setuju. "Benar! Sangat efisien! Episode kemarin seru sekali, si Mehmet akhirnya tahu kalau Aisyah itu..."

Baron Von Klemperer memotong dengan batuk keras. "Tuan Popescu, kesaksian Anda dicatat, tapi kurang relevan dengan isu strategis jangka panjang eksistensi kita." Ia menatap tajam Probo dan Pak Lumut. "Dewan khawatir teknologi ini bisa jatuh ke tangan yang salah. Pemburu vampir, misalnya. Atau lebih buruk lagi... marketer asuransi jiwa."

Pak Lumut melihat peluang lain. "Ah, soal keamanan! Kami sudah memikirkannya! FangScript dilengkapi enkripsi AES-256 dan fitur two-factor authentication menggunakan sampel darah! Plus, ada paket premium dengan firewall anti-air suci!"

Pembicaraan berlanjut alot selama berjam-jam, terjebak dalam labirin birokrasi vampir yang melibatkan pengisian formulir rangkap tujuh (ditulis dengan tinta khusus yang hanya terlihat di bawah sinar bulan purnama), perdebatan sengit tentang revisi anggaran jubah seragam dewan, dan usulan pembentukan sub-komite untuk mengkaji dampak FangScript pada harga pasar darah golongan O negatif.

Di tengah kekacauan itu, Vladdy, yang mulai bosan, mendekati Probo. "Psst, Probo," bisiknya. "Jangan terlalu percaya pada mereka. Mereka itu kolot. Sebenarnya, kebanyakan vampir sekarang lebih suka pesan makanan online daripada berburu. Dan Lady Araminta itu alergi beludru, makanya dia kesal terus." Ia juga menambahkan bahwa Dimitri Volkov sebenarnya takut gelap dan tidur dengan lampu tidur berbentuk anak ayam.

Probo mencatat informasi ini. Entah mengapa, ia merasa kesaksian Vladdy agak terlalu spesifik dan mungkin sedikit... bias? Terutama karena Vladdy kemudian menambahkan, "Oh ya, kalau nanti FangScript ada fitur filter berita palsu, tolong blokir semua review negatif tentang sinetron Turki."

Saat Probo dan Pak Lumut akhirnya diizinkan pergi (dengan status 'kasus ditunda sambil menunggu kajian sub-komite'), matahari hampir terbit. Pak Lumut tetap optimis. "Ini kemajuan, Probo! Kita sudah masuk radar mereka! Tinggal siapkan presentasi bisnis yang memukau!"

Probo hanya bisa menghela napas. Ia merasa seperti baru saja keluar dari rapat pemegang saham yang berlangsung selama satu abad dan melibatkan lebih banyak jubah daripada yang seharusnya. Ia melirik catatan Vladdy. Kesaksiannya tentang vampir lain terdengar aneh. Mungkinkah Vladdy sengaja mengalihkan perhatian dari sesuatu? Atau dia hanya vampir aneh yang terobsesi sinetron?

## Presentasi yang Menggigit dan Debug Bawang Putih Skala Besar

Pak Lumut memutuskan cara terbaik untuk meyakinkan Dewan Vampir (dan calon investor bayangan yang ia klaim 'sangat tertarik') adalah dengan demo langsung FangScript skala besar. Lokasinya: gudang tua milik Pak Lumut di daerah industri Pulogadung, yang biasanya digunakan untuk menyimpan prototipe gagal (seperti mesin pembuat kopi bertenaga hamster dan aplikasi kencan untuk tanaman hias).

Malam presentasi tiba. Gudang didekorasi seadanya dengan kain hitam dan lampu sorot ungu. Beberapa anggota Dewan Vampir hadir, duduk dengan enggan di kursi plastik. Vladdy ada di sana, tentu saja, sudah menyiapkan daftar permintaan fitur baru untuk FangScript (termasuk integrasi dengan aplikasi pengantar makanan). Brenda juga dipaksa hadir, berdiri di sudut terjauh sambil memeriksa ponselnya, tampak jelas berharap ada bencana alam kecil yang bisa membatalkan acara ini.

"Selamat malam, para pionir nokturnal!" Pak Lumut memulai presentasinya dengan proyektor yang menampilkan slide berjudul "FangScript: Sinergi Silikon dan Supernatural". "Malam ini, Anda akan menyaksikan lompatan kuantum dalam manajemen eksistensi abadi!"

Probo, di belakang laptopnya, merasa perutnya mulas. Ia sudah menyiapkan serangkaian perintah demo yang (semoga) aman: membuat beberapa kelelawar peliharaan Vladdy terbang dalam formasi logo perusahaan, meredupkan lampu secara otomatis saat Pangeran Aryo Sukamto merasa silau, bahkan mencoba fitur beta PREDIKSI_KORBAN_BERIKUTNYA() yang hanya menampilkan gambar acak kucing di internet (untuk menghindari masalah etis).

Awalnya berjalan lancar. Kelelawar terbang membentuk logo "LumutCorp" yang sedikit miring. Lampu meredup dengan sukses. Prediksi korban menghasilkan gambar kucing oranye yang menggemaskan. Para vampir tampak... tidak terlalu terkesan, tapi setidaknya tidak marah.

Namun, Pak Lumut, dalam semangatnya yang meluap-luap, memutuskan untuk 'meningkatkan taruhan'. "Sekarang, Probo! Tunjukkan fitur keamanan pamungkas! Mode Anti-Pemburu!"

Probo membeku. "Pak, itu... itu masih eksperimental..."

"Nonsense! Jalankan!" perintah Pak Lumut.

Dengan tangan gemetar, Probo membuka file perintah. Ia ingat pernah membuat prototipe bernama DEFENSE_MODE_ALPHA, tapi ia tidak yakin apa isinya. Ia menjalankannya.
    
    
          ACTIVATE DEFENSE_PROTOCOL 'AlphaVampSecure'
      DEPLOY Countermeasures = ['SonicScream_LowFrequency', 'IllusionaryMist', 'TemporaryInvisibility']
      // CATATAN PENGEMBANG: Perlu ditambahkan opsi non-letal yang lebih... manusiawi?
      // Mungkin... aktifkan penyiram tanaman?
      SET GLOBAL_CONFIG: GARLIC_MODE = TRUE // UPS, INI HARUSNYA FALSE! TERLALU BANYAK KOPI!
      BROADCAST TO @AllNearbyUndead
    END PROTOCOL
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Fangscript

IGNORE_WHEN_COPYING_END

Kesalahan itu fatal. Satu kata: TRUE bukannya FALSE. Dan BROADCAST TO @AllNearbyUndead.

Dalam sekejap, suasana berubah. Udara terasa menebal. Semua vampir di ruangan itu – Baron Von Klemperer, Lady Araminta, Dimitri Volkov, Kenji Tanaka, Pangeran Aryo Sukamto, bahkan Vladdy – mulai bersin serempak. Bukan bersin biasa. Ini adalah simfoni bersin apokaliptik yang membuat lampu bergetar dan debu beterbangan dari langit-langit gudang.

"HATCHIII!" raung Dimitri, suaranya cukup keras untuk memecahkan kaca jendela (jika gudang itu punya jendela kaca).  
"Aduh! Hidungku! Mon Dieu! Hatchooo!" seru Lady Araminta, keanggunannya lenyap seketika.  
Baron Von Klemperer bersin begitu keras hingga monoklenya terbang dan mendarat di mangkuk kacang bawang yang disajikan sebagai camilan.  
Kenji Tanaka hanya bisa mengeluarkan suara "Kshuuu..." yang tertahan sebelum terdiam, matanya berair.  
Pangeran Aryo Sukamto bersin dengan gaya ningrat, "Haa... haa... kersaning jawata, bersin!"

Kekacauan total melanda. Para vampir bersin tak terkendali, beberapa berguling-guling di lantai, yang lain mencoba terbang tapi malah menabrak dinding karena mata berair. Jubah beterbangan, taring bergemeletuk, dan aroma samar bawang putih entah bagaimana mulai tercium di udara.

Pak Lumut menatap horor. "Probo! Apa yang terjadi?!"

Probo menatap layar laptopnya, wajahnya pucat pasi. "Saya... saya salah ketik, Pak! Saya mengaktifkan Mode Bawang Putih... untuk semua orang!"

Di tengah kekacauan, Brenda adalah satu-satunya yang tetap tenang. Ia berjalan santai ke arah laptop Probo, menyingkirkan tangan Pak Lumut yang panik, dan mengetik beberapa baris kode dengan cepat.
    
    
          // Perbaikan darurat oleh orang yang sebenarnya tahu apa yang dia lakukan.
    FORCE_CANCEL_ALL_PROTOCOLS
    SET GLOBAL_CONFIG: GARLIC_MODE = FALSE
    SET GLOBAL_CONFIG: GARLIC_SENSITIVITY = 0
    BROADCAST TO @AllNearbyUndead MESSAGE="Alarm palsu. Silakan kembali menikmati... apa pun ini."
    // Tambahkan catatan: pecat Probo besok. Atau beri dia kenaikan gaji karena kekacauan ini lucu. Belum memutuskan.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Fangscript

IGNORE_WHEN_COPYING_END

Perlahan, simfoni bersin mereda. Para vampir, terengah-engah dan tampak sangat kesal, perlahan bangkit. Ruangan itu sunyi senyap, hanya terdengar suara isakan kecil dari Vladdy yang sepertinya sangat trauma dengan pengalaman barusan (atau mungkin dia hanya sedih ketinggalan episode sinetronnya).

Baron Von Klemperer, setelah menemukan kembali monoklenya, menatap tajam Probo dan Pak Lumut. "Ini... tidak bisa... ditolerir," desisnya di sela-sela napas.

Namun, sebelum ia bisa melanjutkan, pintu gudang terbuka. Serombongan vampir lain yang tampak lebih tradisionalis dan lebih marah masuk, dipimpin oleh sesosok vampir tua yang keriput dengan jubah compang-camping. "Dewan! Kami datang untuk menghentikan kegilaan teknologi ini!" seru pemimpin mereka.

Tapi mereka terlambat. Mereka semua mulai bersin hebat saat melewati ambang pintu, terkena sisa-sisa efek GARLIC_MODE yang masih mengambang di udara. Kelompok penyerbu itu langsung lumpuh oleh serangan alergi massal.

Dalam ironi yang hanya bisa diciptakan oleh alam semesta yang memiliki selera humor aneh, kesalahan fatal Probo justru menyelamatkan mereka dari konfrontasi yang lebih serius.

## Epilog di Kedai Kopi dan Masa Depan yang Tidak Pasti

FangScript segera ditarik dari 'pasar' (yang sebenarnya tidak pernah ada). Proyek Chimera dibekukan tanpa batas waktu. Pak Lumut, setelah pulih dari syok (dan setelah menerima tagihan ganti rugi kerusakan gudang dan biaya terapi trauma untuk Vladdy), sudah beralih ke ide berikutnya: aplikasi penerjemah bahasa tubuh biawak peliharaan.

Probo tidak dipecat. Sebaliknya, ia dipindahkan ke departemen 'Riset Fenomena Kurang Mendesak', dengan tugas pertama menganalisis pola lendir siput kebun di musim hujan. Ia menerimanya dengan pasrah. Setidaknya tidak melibatkan makhluk undead yang alergi bawang putih.

Brenda mendapat kenaikan gaji dan jabatan baru sebagai 'Kepala Departemen Pencegahan Kebodohan Teknologi'. Tugas utamanya adalah memastikan Probo dan Pak Lumut tidak menyebabkan kiamat skala kecil lagi.

Vladdy kembali ke rutinitasnya menonton sinetron Turki, meskipun sekarang ia selalu membawa semprotan hidung antihistamin untuk berjaga-jaga. Ia sesekali mengirim email ke Probo berisi ide fitur FangScript (yang diabaikan), seperti 'Mode Jangan Ganggu Saat Adegan Sedih' dan 'Integrasi Dengan Layanan Ramal Cuaca Fase Bulan'. Kesaksiannya yang tidak bisa diandalkan tentang para tetua vampir ternyata sebagian besar benar, menyebabkan sedikit skandal internal di Dewan Taring yang berhasil ditutup-tutupi dengan rapat sub-komite lainnya.

Kesalahan GARLIC_MODE=TRUE menjadi legenda urban di kalangan programmer yang tahu cerita itu, sering disebut sebagai 'Kesalahan Tipe Bawang Putih'. Di kalangan vampir, insiden itu dikenal sebagai 'Malam Bersin Hebat', sebuah peristiwa memalukan yang lebih baik dilupakan, meskipun beberapa vampir muda diam-diam mencoba mereplikasi efeknya menggunakan aplikasi ponsel tiruan murahan (dengan hasil yang umumnya hanya menyebabkan hidung tersumbat).

Apakah FangScript benar-benar mati? Tidak ada yang tahu pasti. Probo bersumpah ia kadang-kadang melihat kaktus mininya, Pakis, sedikit bergetar saat ada kelelawar terbang di dekat jendela kantor barunya. Dan suatu malam, saat bekerja lembur, ia menemukan sebuah file tersembunyi di server lama perusahaan bernama FangScript_v2_StealthMode.bat. Ia memilih untuk tidak membukanya. Beberapa kotak Pandora lebih baik dibiarkan tertutup. Atau setidaknya, sampai Pak Lumut punya ide gila berikutnya.

---

**Illustration:** "A dimly lit, chaotic warehouse scene. In the center, a group of vampires in elegant but dusty robes (a German baron with a monocle, a French lady, a large Russian, a quiet Japanese man, a Javanese prince, and the slightly goofy Vladdy) are all sneezing uncontrollably, some stumbling, some floating erratically. Standing near a laptop amidst the chaos is a flustered programmer (Probo) looking horrified at his screen, while his eccentric boss (Pak Lumut) gestures wildly. A cynical woman (Brenda) calmly types on the laptop, ignoring the pandemonium. Garlic bulbs seem to float subtly in the air. Style: humorous, slightly absurd cartoonish realism."
