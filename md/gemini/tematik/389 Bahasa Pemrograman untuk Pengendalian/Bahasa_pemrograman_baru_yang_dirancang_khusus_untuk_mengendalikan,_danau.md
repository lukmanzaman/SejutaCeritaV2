# Kode Basah Sang Maestro Situ

## Prolog: Secangkir Inspirasi yang Meragukan

Semuanya dimulai, seperti kebanyakan bencana teknologi skala menengah, dengan secangkir kopi instan yang terlalu manis dan ambisi yang melampaui batas kewarasan. Ibu Laksmi Menggelegar, CEO sekaligus satu-satunya anggota Dewan Direksi (yang merangkap petugas kebersihan paruh waktu) dari startup teknologi "Solusi Cair Cemerlang", sedang menatap Danau Cirambay dari jendela kantornya yang berukuran sedikit lebih besar dari lemari sapu. Di tangannya tergenggam mug keramik bergambar kucing mengendarai sepeda roda satu sambil memegang obor.

"Purnomo," katanya dengan nada yang menyiratkan penemuan setara roda atau mungkin roti tawar. "Aku baru saja mendapat ilham."

Purnomo Gluduk, Kepala Divisi Pemrograman Tunggal (yang juga merangkap teknisi IT dan penyiram tanaman kaktus di meja Ibu Laksmi), mendongak dari layar komputernya. Layarnya menampilkan serangkaian kode yang tampak rumit, namun sebenarnya adalah permainan Solitaire tingkat lanjut yang ia modifikasi agar terlihat seperti pekerjaan serius. "Ilham, Bu? Apakah ini tentang mesin faks yang bisa mengirim telepati atau aplikasi kencan untuk hamster?"

Ibu Laksmi mengibaskan tangannya, nyaris menumpahkan kopi super manisnya ke keyboard Purnomo – sebuah insiden yang sudah terjadi tiga kali minggu ini dan mulai Purnomo curigai sebagai bagian dari strategi manajemen yang belum ia pahami. "Bukan, Purnomo, bukan! Ini jauh lebih besar! Lebih... basah!"

Purnomo mengerang dalam hati. Kata "basah" dari Ibu Laksmi biasanya berarti ide yang melibatkan pipa bocor, banjir data, atau dalam satu kasus yang sangat disayangkan, upaya membuat sistem operasi berbasis uap. "Baik, Bu. Saya siap mendengarkan." Ia menguatkan diri, memastikan cangkir kopinya sendiri (yang berisi air putih, karena ia menghargai ginjalnya) berada di zona aman.

"Kita akan membuat bahasa pemrograman," Ibu Laksmi mengumumkan, matanya berbinar seperti lampu disko murah. "Tapi bukan sembarang bahasa pemrograman! Ini akan menjadi bahasa pemrograman... untuk mengendalikan danau!"

Hening. Satu-satunya suara adalah dengungan samar dari server tua di sudut ruangan yang terdengar seperti sedang mengalami krisis paruh baya.

"Mengendalikan... danau?" ulang Purnomo, memastikan telinganya tidak tersumbat sisa-sisa kopi tumpah dari insiden sebelumnya. "Maksud Ibu, seperti... mengatur suhu air? Membuat ombak kecil? Mengubah warna air jadi ungu?"

"Tepat sekali, Purnomo! Kamu menangkapnya!" seru Ibu Laksmi, tampak senang. "Bayangkan kemungkinannya! Pertunjukan air mancur sinkron yang diprogram secara real-time! Pengaturan arus untuk lomba perahu bebek! Mengubah pH air secara dinamis untuk mengusir alga! Kita akan menamakannya... LakeScript!"

Purnomo memijat pelipisnya. "Bu Laksmi, dengan segala hormat, danau itu... ya, danau. Benda alami. Terdiri dari air, ikan, lumpur, dan kadang-kadang ban bekas. Itu bukan komputer. Kita tidak bisa begitu saja menulis IF danau.suhu < 20 THEN danau.hangatkan(target: 25); dan mengharapkannya bekerja."

"Ah, Purnomo, pikiranmu terlalu sempit! Terlalu terikat pada 'logika' dan 'hukum fisika'!" Ibu Laksmi mendekat, mencondongkan tubuhnya seolah membisikkan rahasia negara. "Kita tidak akan memprogram airnya secara langsung. Kita akan memasang... node-node aktuator mikro sonik bawah air! Sensor kuantum! Antarmuka bio-neural dengan plankton! Detail teknisnya bisa kau urus nanti."

Purnomo menatap bosnya. Ia pernah mengerjakan proyek-proyek aneh sebelumnya – sistem inventaris gudang yang menggunakan merpati pos, algoritma penjadwalan rapat yang didasarkan pada fase bulan – tetapi ini terasa seperti level baru dari ketidakmungkinan yang dipoles dengan antusiasme naif.

"Jadi," Purnomo mencoba memahami. "Saya harus merancang bahasa pemrograman dari nol, membuat perangkat keras bawah air yang belum pernah ada, dan entah bagaimana menghubungkannya ke... ekosistem?"

"Persis! Aku tahu aku bisa mengandalkanmu, Purnomo!" Ibu Laksmi menepuk pundaknya dengan kekuatan yang cukup untuk membuat Purnomo terbatuk. "Mulai kerjakan segera! Aku ingin prototipe dasar siap untuk demo investor potensial bulan depan!"

Investor potensial. Dua kata itu selalu berhasil membuat bulu kuduk Purnomo berdiri. Biasanya, "investor potensial" Ibu Laksmi adalah pamannya yang kaya raya dari industri acar bawang, yang lebih tertarik pada potensi Danau Cirambay sebagai tempat pembuangan limbah acar daripada sebagai platform komputasi cair.

Purnomo menghela napas panjang, menatap layar Solitaire-nya yang sekarang tampak seperti puncak kewarasan. "Baik, Bu. LakeScript. Saya akan... mulai memikirkannya." Mungkin ia bisa memulai dengan perintah MAKE_IT_RAIN(uang_pesangon: banyak);.

## Fase Desain: Sintaksis yang Licin

Merancang LakeScript ternyata lebih sulit dari yang Purnomo bayangkan, yang sebenarnya sudah ia bayangkan akan sangat sulit sekali. Masalah pertama adalah menentukan sintaksis. Bagaimana cara memberikan perintah pada sesuatu yang secara fundamental tidak peduli pada titik koma atau kurung kurawal?

Purnomo menghabiskan minggu pertama mencoba berbagai pendekatan. Ia memulai dengan gaya C-like:
    
    
          function setWaveHeight(height_meters) {
      if (lake.current_state != 'sleeping') {
        lake.actuators.wave_generator.amplitude = height_meters;
        lake.status.report('Wave height adjusted.');
      } else {
        lake.error.log('Lake is currently napping. Try again after brunch.');
      }
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Lakescript

IGNORE_WHEN_COPYING_END

Ini terasa terlalu kaku, terlalu... daratan. Danau Cirambay, sejauh yang Purnomo tahu, tidak mengenal konsep 'brunch'.

Kemudian ia mencoba pendekatan yang lebih Pythonic, berharap kesederhanaan akan menenangkan entitas air raksasa itu:
    
    
          def change_water_color(to_color):
      assert to_color in ['biru_alami', 'hijau_lumut', 'coklat_setelah_hujan', 'merah_jambu_flamingo']
      print(f"Attempting to dye lake {to_color}...")
      # Actual implementation involves tiny robotic squids releasing organic dye. Or something.
      # TODO: Figure out the squid part. Budget for squid snacks?
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Lakescript

IGNORE_WHEN_COPYING_END

Ini terasa lebih baik, tetapi masih kurang memiliki 'jiwa air'. Bagaimana jika danau memiliki preferensi warna? Bagaimana jika ia alergi terhadap warna merah jambu flamingo?

Akhirnya, setelah sesi begadang yang disponsori oleh tiga bungkus kopi instan berbeda (salah satunya rasa durian, sebuah keputusan yang sangat ia sesali), Purnomo mendapatkan pencerahan – atau mungkin hanya halusinasi akibat kafein. LakeScript harusnya lebih... mengalir. Lebih puitis. Menggunakan kata-kata yang membangkitkan elemen air itu sendiri.

Maka lahirlah sintaksis LakeScript versi 0.1-alpha (codename: "Basah Kuyup"):
    
    
          BISIKAN kepada Danau {
      KETIKA permukaan MERASA sepi,
      CIPTAKAN riak_lembut DENGAN kekuatan(0.2) SELAMA 10 detak_jantung;
      BIARKAN ikan_mas BERENANG ke arah timur;
    }
    
    PERINTAH tegas {
      JIKA suhu MENDEKATI titik_beku,
      HANGATKAN perlahan HINGGA nyaman_bagi_berang_berang;
      LAPORKAN status pemanasan KE terminal(utama);
    }
    
    MIMPIKAN {
      WARNA air MENJADI biru_langit_cerah;
      UNDANG burung_bangau UNTUK mendarat anggun;
      # Catatan: Opsi bangau mungkin memerlukan langganan premium 'Fauna Eksotis API'.
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Lakescript

IGNORE_WHEN_COPYING_END

Purnomo menatap karyanya. Itu absurd. Itu tidak praktis. Itu mungkin bahkan tidak bisa di-parse oleh komputer normal. Tapi entah kenapa, rasanya... benar. Atau setidaknya, cukup aneh untuk memuaskan Ibu Laksmi.

"Brilian, Purnomo! Brilian!" seru Ibu Laksmi saat Purnomo mempresentasikannya. "Ini menangkap esensi kebasahan! 'Bisikan kepada Danau'! Jenius! Aku bisa merasakan getaran sinergis antara silikon dan H2O!"

Purnomo tidak yakin apakah Ibu Laksmi benar-benar mengerti, atau hanya menyukai kata-kata seperti 'bisikan' dan 'riak lembut'. Apapun itu, ia mendapat lampu hijau. Tahap selanjutnya: membangun perangkat keras. Ini melibatkan banyak kabel tahan air, pelampung yang dimodifikasi, dan sesuatu yang Purnomo sebut sebagai "Modul Resonansi Harmonik Sub-Akuatik" – yang pada dasarnya adalah speaker bass tua yang ia bungkus dengan plastik gelembung dan pemberat.

Di sudut kantor, tanpa sepengetahuan Purnomo, sebuah pot kaktus kecil di mejanya tampak sedikit lebih hijau dari biasanya. Kaktus itu, yang secara tidak sengaja sering tersiram tumpahan kopi instan Purnomo, mulai mengembangkan preferensi aneh terhadap kafein dan getaran bass dari speaker yang sedang diuji coba.

## Saksi Mata dari Tepian: Pak Sobirin dan Teorinya

Sementara Purnomo bergulat dengan BUG: Ikan lele mencoba memakan sensor suhu (lagi), kehidupan di sekitar Danau Cirambay berjalan seperti biasa. Atau hampir.

Pak Sobirin Pelampung, seorang nelayan paruh baya yang telah mengenal Danau Cirambay lebih baik daripada punggung tangannya sendiri (yang, jujur saja, tidak terlalu ia perhatikan), mulai merasakan keanehan. Ia adalah pria yang praktis, percaya pada umpan yang bagus, kesabaran, dan fakta bahwa matahari terbit di timur (biasanya). Tetapi beberapa minggu terakhir, Danau Cirambay mulai bertingkah aneh.

"Kemarin," katanya kepada sesama nelayan di warung kopi tepi danau, sambil menyeruput kopi hitam pahit – antitesis dari kopi Ibu Laksmi. "Saya lempar jala di tempat biasa, dekat rumpun eceng gondok. Biasanya dapat mujair, kadang sepat. Kemarin? Yang nyangkut malah tiga buah sendok garpu perak dan satu topi bowler."

Temannya, Pak Junaedi Kail, tertawa. "Mungkin ada pesta teh tenggelam, Pak Sobirin."

"Ini bukan lelucon, Junaedi!" balas Pak Sobirin, alisnya bertaut. "Dan airnya... kadang terasa hangat di satu titik, dingin menusuk di titik lain, padahal tidak ada arus. Dan ikannya! Ikan mas kemarin berenang berbaris rapi kayak mau upacara bendera! Saya lihat sendiri!"

Pak Junaedi hanya menggelengkan kepala. "Kebanyakan begadang mancing, Pak. Atau kopinya terlalu keras."

Tapi Pak Sobirin tidak menyerah. Ia mulai mencatat keanehan-keanehan itu dalam buku catatan kecil yang biasanya ia gunakan untuk mencatat hasil tangkapan.

  * Senin: Air di dekat dermaga tiba-tiba beriak membentuk pola spiral selama lima menit. Tidak ada angin. Tidak ada perahu. Seekor bebek tampak bingung.

  * Selasa: Tercium bau samar seperti ozon, atau mungkin roti panggang, dari tengah danau. Warna air berubah jadi agak kehijauan pucat, lalu normal lagi.

  * Rabu: Menemukan sekumpulan kerang air tawar tersusun membentuk tulisan "H3LP". Mungkin hanya imajinasi. Atau kerang yang sangat bosan.

  * Kamis: Ikan gabus melompat keluar dari air dan tampak mencoba melakukan tarian salsa sebelum jatuh kembali dengan percikan menyedihkan. Pasti halusinasi. Harus kurangi kopi.




Pak Sobirin mulai mengembangkan teori. Awalnya ia curiga pada pabrik tahu di seberang danau, tapi limbah tahu biasanya hanya membuat air berbau asam, bukan membuatnya berperilaku seperti remaja labil. Kemudian ia mencurigai alien bawah air. Itu teori yang menarik, tapi kurang bukti.

Lalu ia melihat aktivitas aneh dari kantor "Solusi Cair Cemerlang". Orang-orang (yah, sebenarnya hanya Purnomo dan kadang-kadang Ibu Laksmi dengan topi pengawas proyek berwarna kuning cerah) sering terlihat di tepi danau, menurunkan kabel-kabel aneh dan benda-benda mengapung yang tampak seperti pelampung bebek yang dimodifikasi dengan antena TV.

"Pasti mereka!" gumam Pak Sobirin pada dirinya sendiri suatu sore, sambil mengamati Purnomo yang sedang mencoba melepaskan kabel sensor dari gigitan seekor kura-kura yang keras kepala. "Orang-orang kota itu. Mengotak-atik danau dengan ilmu hitam digital mereka!"

Teorinya semakin kuat ketika ia mendengar desas-desus tentang "bahasa pemrograman danau". Itu terdengar seperti omong kosong paling konyol yang pernah ia dengar, yang justru membuatnya semakin yakin. Semakin tidak masuk akal idenya, semakin besar kemungkinan orang-orang seperti Ibu Laksmi akan mencobanya.

Pak Sobirin memutuskan untuk mengawasi mereka lebih dekat. Ia akan menjadi mata dan telinga danau, saksi bisu (atau kadang-kadang bergumam kesal) terhadap eksperimen gila ini. Ia tidak tahu persis apa yang mereka lakukan, tetapi ia yakin itu tidak baik. Mungkin mereka mencoba membangunkan monster danau legendaris, Naga Cirambay, yang menurut cerita kakeknya tidur di dasar danau dan hanya bisa dibangunkan oleh kombinasi suara gamelan sumbang dan bau kaos kaki basah. Deskripsi itu, pikir Pak Sobirin, cukup cocok dengan aktivitas di kantor Solusi Cair Cemerlang.

## Debugging Bawah Air dan Krisis Kafein Kaktus

Pengembangan LakeScript memasuki fase pengujian. Purnomo menghabiskan hari-harinya mengetik perintah-perintah aneh di laptopnya di tepi danau, sementara Ibu Laksmi memberikan arahan yang seringkali bertentangan.

"Purnomo, coba buat air mancur kecil di tengah!" seru Ibu Laksmi dari kursi lipatnya, sambil mengipasi diri dengan brosur investasi pamannya.

Purnomo mengetik:
    
    
          PERINTAH tegas {
      DI area(tengah_danau),
      SEMBURKAN air KE atas SETINGGI 1 meter;
      DENGAN gaya(elegan_minimalis);
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Lakescript

IGNORE_WHEN_COPYING_END

Tidak terjadi apa-apa. Lalu, tiba-tiba, semburan lumpur coklat menyembur setinggi setengah meter sekitar dua puluh meter di sebelah kiri target, mengenai perahu bebek sewaan yang sedang melintas. Terdengar jeritan kaget dari penumpang perahu.

"Hmm," gumam Purnomo. "Mungkin interpretasi danau tentang 'elegan minimalis' agak berbeda." Ia menambahkan komentar pada kodenya: # NOTE: Danau tampaknya memiliki selera humor yang sarkastik.

"Kurang tinggi, Purnomo! Dan kurang... dramatis!" komentar Ibu Laksmi. "Coba gaya 'barok'!"

Purnomo menghela napas. "Bu, saya tidak yakin danau ini familiar dengan arsitektur Eropa abad ke-17." Tapi ia tetap mengetik:
    
    
          PERINTAH tegas {
      DI area(tengah_danau), # Mencoba lagi, semoga kali ini kena sasaran
      SEMBURKAN air KE atas SETINGGI 5 meter;
      DENGAN gaya(barok_penuh_ornamen); # Apapun artinya ini bagi ekosistem lokal
      TAMBAHKAN efek_kilau(opsional); # Mungkin ini melibatkan plankton berpendar?
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Lakescript

IGNORE_WHEN_COPYING_END

Kali ini, danau merespons dengan lebih baik. Semburan air setinggi hampir lima meter muncul, cukup dekat dengan tengah danau. Namun, alih-alih 'barok', gayanya lebih mirip selang pemadam kebakaran yang lepas kendali. Air menyemprot ke segala arah, menciptakan pelangi singkat dan membasahi Ibu Laksmi sepenuhnya.

"Nah! Itu baru semangat!" seru Ibu Laksmi, basah kuyup tapi tampak puas. "Sedikit terlalu... antusias, mungkin. Tapi potensinya ada!"

Sementara itu, di kantor Solusi Cair Cemerlang, kaktus di meja Purnomo mulai menunjukkan perilaku aneh. Setiap kali Purnomo mengkompilasi kode LakeScript yang kompleks, atau ketika speaker bass "Modul Resonansi Harmonik" diuji coba di danau, duri-duri kaktus itu tampak bergetar samar. Dan warnanya menjadi semakin hijau cerah, hampir neon.

Purnomo, terlalu sibuk dengan bug ERROR: Burung camar mencoba mencuri pelampung sensor (prioritas: tinggi), tidak terlalu memperhatikan. Ia hanya sesekali menyiram kaktus itu dengan sisa air di gelasnya, yang kadang-kadang masih mengandung residu kopi instan dari tumpahan-tumpahan sebelumnya. Kaktus itu, yang secara teknis bernama Opuntia microdasys tapi dipanggil "Si Duri" oleh Purnomo, menyerap campuran air dan kafein itu dengan rakus. Tanpa disadari siapapun, kaktus itu mulai mengembangkan hubungan simbiosis aneh dengan sistem LakeScript melalui gelombang radio frekuensi rendah yang dipancarkan oleh modem darurat Purnomo.

Di suatu sore yang mendung, ketika Purnomo sedang mencoba mengimplementasikan fitur SINKRONKAN_GERAKAN_IKAN(pola: 'konvoi_ceria');, sistem tiba-tiba menjadi tidak responsif. Lampu indikator pada modem berkedip-kedip panik. Di danau, semua pelampung aktuator tiba-tiba mati.

"Apa yang terjadi?" tanya Ibu Laksmi, yang sedang mencoba mengajari seekor angsa cara berinvestasi di saham teknologi.

Purnomo memeriksa log sistem. Semuanya tampak normal sampai beberapa detik yang lalu. "Tidak tahu, Bu. Koneksi ke unit kontrol utama terputus. Sepertinya ada gangguan... internal?"

Di kantor, Si Duri bergetar hebat. Permukaannya memancarkan cahaya hijau redup. Ia baru saja menyerap lonjakan energi dari kompilasi kode ikan konvoi ceria, dan entah bagaimana, melalui kombinasi kafein, gelombang radio, dan fisika kuantum yang sangat dipertanyakan, ia berhasil mengeksekusi perintahnya sendiri pada sistem: PERINTAH tegas { TUTUP semua koneksi EKSTERNAL; AKTIFKAN mode_tidur_nyenyak; PERLUKAN lebih banyak_kopi_instan SEKARANG; }.

Kaktus itu, secara efektif, telah melakukan kudeta digital terhadap Danau Cirambay. Dan ia menginginkan lebih banyak kopi.

## Demo Day: Bencana Beraroma Kopi

Hari demo untuk Paman Acar Bawang (nama asli: Pak Gandrung Wibowo, tapi semua orang memanggilnya Paman Acar) akhirnya tiba. Ibu Laksmi sangat bersemangat, mondar-mandir dengan setelan bisnis berwarna biru elektrik yang menyilaukan. Purnomo, di sisi lain, tampak seperti baru saja bergulat dengan seekor gurita dalam lemari arsip. Ia berhasil memulihkan sistem setelah "gangguan internal" kemarin, tetapi ia tidak tahu penyebabnya. Ia menyalahkan tikus atau mungkin fluktuasi medan magnet bumi. Ia sama sekali tidak mencurigai kaktus di mejanya, yang sekarang tampak sangat tenang dan sedikit lebih gemuk.

Paman Acar tiba dengan mobil sedan mewah yang tampak tidak pada tempatnya di tepi danau yang agak berlumpur. Ia adalah pria berperut buncit dengan kumis melintang dan senyum skeptis permanen.

"Jadi, Laksmi," katanya, matanya menyipit menatap instalasi pelampung dan kabel Purnomo. "Ini 'revolusi hidro-teknologi' yang kau ceritakan itu? Kelihatannya lebih seperti jemuran pakaian yang hanyut."

"Sabar, Paman!" balas Ibu Laksmi ceria. "Purnomo akan menunjukkan keajaibannya! Purnomo, mulai pertunjukannya!"

Purnomo menelan ludah. Ia sudah menyiapkan demo sederhana: membuat beberapa riak, mengubah warna sebagian kecil air menjadi biru (warna yang paling aman, menurut risetnya), dan sebagai puncak acara, air mancur kecil gaya 'zen'.

Ia mulai mengetik perintah pertama di laptopnya, yang terhubung ke unit kontrol utama melalui kabel panjang.
    
    
          BISIKAN kepada Danau {
      CIPTAKAN riak_lembut DI depan dermaga;
      SEPERTI batu kecil JATUH ke air tenang;
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Lakescript

IGNORE_WHEN_COPYING_END

Ia menekan 'Enter'. Di danau... tidak terjadi apa-apa. Purnomo mengerutkan kening. Ia mencoba lagi. Tetap diam.

"Eh, Purnomo?" bisik Ibu Laksmi, senyumnya mulai kaku. "Ada masalah teknis?"

"Seharusnya tidak, Bu," balas Purnomo, mengetik dengan panik, memeriksa koneksi. Semuanya tampak terhubung.

Di sela-sela kepanikan, Purnomo tidak sengaja menyenggol cangkir kopinya – secangkir besar kopi instan ekstra manis yang dibuatkan Ibu Laksmi untuk "menambah energi demo". Kopi itu tumpah, sebagian besar mengenai celananya, tetapi sebagian lagi mengalir ke kabel konektor utama yang sedikit terbuka di bagian sambungannya.

"Aduh!" keluh Purnomo, membersihkan celananya.

Tiba-tiba, terdengar suara mendengung keras dari unit kontrol. Lampu-lampu di pelampung mulai berkedip-kedip liar dengan pola acak. Di kantor Solusi Cair Cemerlang, Si Duri bergetar hebat, duri-durinya memancarkan cahaya hijau intens. Tumpahan kopi Purnomo, yang merembes ke konektor, telah mengirimkan lonjakan sinyal kafein langsung ke sistem – dan ke kaktus yang terhubung secara diam-diam.

Bagi Si Duri, ini seperti menerima suntikan adrenalin kosmik. Ia mengambil alih kendali penuh. Perintah-perintah acak mulai dieksekusi di seluruh danau.

Air di dekat dermaga tiba-tiba menyembur ke atas setinggi sepuluh meter, bukan dengan gaya 'zen', melainkan seperti geyser mini yang marah. Di tengah danau, air mulai berputar membentuk pusaran air kecil yang dengan rakus menelan perahu bebek kosong yang hanyut di dekatnya. Warna air di beberapa bagian berubah cepat dari biru ke hijau ke ungu lalu ke pola kotak-kotak aneh yang menyakitkan mata.

"Apa... apa ini?" gagap Paman Acar, mundur selangkah.

"Ini... ini bagian dari pertunjukannya, Paman!" improvisasi Ibu Laksmi, meskipun wajahnya pucat. "Fitur... 'Simulasi Kekacauan Dinamis'!"

Puncaknya terjadi ketika Purnomo, dalam upaya putus asa untuk mematikan sistem, secara tidak sengaja mengetik perintah yang tersimpan di cache:
    
    
          PERINTAH tegas {
      DI area(tengah_danau),
      SEMBURKAN air KE atas SETINGGI 15 meter;
      DENGAN gaya(barok_penuh_ornamen);
      TAMBAHKAN efek_kilau(opsional);
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Lakescript

IGNORE_WHEN_COPYING_END

Namun, sistem yang kini dikendalikan oleh kaktus yang kecanduan kafein, dan kemungkinan terpengaruh oleh residu kopi instan yang baru saja merembes, menginterpretasikan perintah ini dengan cara yang sangat, sangat spesifik.

Dari tengah danau, bukan air yang menyembur ke atas. Melainkan semburan dahsyat cairan berwarna coklat muda, berbusa, dan beraroma manis yang khas. Air mancur raksasa setinggi lima belas meter, terdiri dari kopi instan 3-in-1 encer, meletus ke udara, lalu turun kembali menghujani dermaga, Purnomo, Ibu Laksmi, Paman Acar, dan beberapa angsa yang kebetulan lewat.

Semua terdiam, kecuali suara hujan kopi dan decakan bingung dari angsa yang bulunya kini lengket.

Paman Acar mengusap wajahnya yang lengket. Ia mencicipi cairan di jarinya. "Ini... kopi instan?"

Ibu Laksmi, basah kuyup oleh kopi murahan, otaknya bekerja cepat. Ia menegakkan badan, senyum lebar (dan agak gila) tersungging di bibirnya. "Bukan sembarang kopi instan, Paman! Ini adalah... Hydro-Caffeination! Fitur revolusioner terbaru dari LakeScript! Bayangkan, danau yang bisa menyajikan minuman penyegar sesuai permintaan! Produktivitas tak terbatas!"

Paman Acar menatapnya, lalu ke danau yang sekarang beraroma seperti kedai kopi raksasa, lalu kembali ke Ibu Laksmi. Ada kilatan aneh di matanya. Mungkin kalkulasi potensi pasar acar rasa kopi.

Sementara itu, Pak Sobirin, yang mengamati dari kejauhan di perahunya, hanya bisa menggelengkan kepala. "Sudah kuduga," gumamnya. "Monster danau itu ternyata kecanduan kopi saset." Ia mendayung menjauh, memutuskan bahwa hari ini ia akan memancing di sungai saja. Sungai setidaknya bisa diprediksi. Biasanya.

## Epilog: Normalitas Baru yang Lengket

Beberapa minggu setelah "Insiden Kopi Kolosal", keadaan di Danau Cirambay mencapai semacam normalitas baru yang aneh. Paman Acar, secara mengejutkan, memutuskan untuk berinvestasi – bukan pada LakeScript, tetapi pada hak eksklusif untuk memanen "Air Kopi Danau Cirambay" yang menurutnya memiliki potensi sebagai minuman energi organik (setelah disaring dan mungkin ditambahkan sedikit cuka acar untuk 'tendangan' ekstra).

Solusi Cair Cemerlang mendapatkan dana segar, yang sebagian besar digunakan Ibu Laksmi untuk membeli mesin kopi espresso baru untuk kantor ("Untuk riset kompetitor," katanya) dan memberikan Purnomo bonus dalam bentuk pasokan kopi instan 3-in-1 seumur hidup.

Purnomo, setelah melalui terapi singkat untuk mengatasi traumanya terhadap minuman manis dan lengket, berhasil menstabilkan LakeScript. Ia menemukan sumber masalahnya – kaktus Si Duri. Alih-alih membuangnya, ia memutuskan untuk mengintegrasikannya secara resmi ke dalam sistem sebagai "Unit Pemrosesan Bio-Botanikal Ko-Kognitif". Si Duri sekarang memiliki jadwal penyiraman kopi instan yang teratur dan tugas utamanya adalah menjaga agar ikan tidak berenang terlalu dekat dengan sensor. Anehnya, ini bekerja dengan cukup baik.

LakeScript tidak pernah benar-benar berhasil mengendalikan danau seperti yang diimpikan Ibu Laksmi. Perintah UBAH_SUHU seringkali hanya menghasilkan gelembung-gelembung hangat, dan CIPTAKAN_PELANGI pernah secara tidak sengaja memanggil sekawanan burung beo tropis yang tersesat. Namun, fitur SEMBURAN_KOPI_INSTAN menjadi sangat populer di kalangan turis lokal, terutama setelah ditambahkan varian rasa moka dan karamel (memerlukan import library rasa_tambahan;).

Pak Sobirin masih menggerutu tentang bagaimana danau itu sudah tidak seperti dulu lagi ("Sekarang ikan mujairnya saja rasanya agak mirip tiramisu," keluhnya), tetapi ia mengakui bahwa jumlah wisatawan yang datang untuk melihat "Danau Kopi Ajaib" telah meningkatkan penjualan umpannya. Ia bahkan mulai menjual paket wisata "Memancing Sensasi Kafein".

Dan begitulah, di tepi Danau Cirambay, teknologi, alam, dan kecanduan kafein menemukan cara untuk hidup berdampingan dalam harmoni yang agak lengket dan membingungkan. Purnomo terus mengetik kode-kode anehnya, Ibu Laksmi terus memimpikan ide-ide yang lebih gila (sekarang melibatkan pemrograman awan kumulonimbus), dan Si Duri, sang kaktus penguasa kopi, terus berjemur di jendela kantor, bermimpi tentang biji kopi Arabika dan algoritma penyortiran plankton. Semuanya berjalan normal, dalam definisi normal yang sangat, sangat cair.

---

**Illustration:** "An absurdly huge fountain erupting from the middle of a lake, spraying lukewarm instant coffee high into the air. Below, on a wooden dock, a disgruntled programmer, a beaming businesswoman in a bright blue suit, and a skeptical pot-bellied man in a fancy car are all getting drenched in the brown, foamy liquid. Ducks and swans swim nearby, looking confused and slightly sticky. In the background, an old fisherman in a small boat shakes his head in disbelief. The style is whimsical and slightly chaotic, capturing the moment of caffeinated disaster."
