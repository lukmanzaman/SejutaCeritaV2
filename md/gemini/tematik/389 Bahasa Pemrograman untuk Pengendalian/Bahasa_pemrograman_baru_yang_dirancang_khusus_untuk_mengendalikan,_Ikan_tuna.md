# Saga Sirip Sintaksis Seroja

## Prolog Di Bawah Tekanan Rendah

Di kedalaman Laboratorium Akuakultur Quibble & Quench yang remang-remang dan berbau samar kaporit serta ambisi yang tidak pada tempatnya, Dr. Caspian Beluga mondar-mandir. Langkahnya terukur, hampir ritmis, seolah mengikuti metronom internal yang disetel ke frekuensi "Kegelisahan Pra-Presentasi". Udara terasa kental, bukan hanya karena kelembapan yang merembes dari tangki-tangki kaca raksasa, tetapi juga oleh ekspektasi yang membubung setinggi harga kaviar langka di pasar gelap.

"Brenda, kau yakin buffer sonar sudah dikalibrasi ulang setelah insiden... eh... 'umpan balik akustik spontan' kemarin?" tanya Beluga, menyugar rambutnya yang sudah menyerupai sarang burung camar yang baru saja bertengkar hebat dengan angin laut.

Brenda Palamida, rekan peneliti sekaligus suara kewarasan yang sering diabaikan di laboratorium ini, menghela napas panjang. Helaan napasnya terdengar seperti gelembung udara yang menyerah dalam perjalanan menuju permukaan. "Sudah tiga kali kuperiksa, Caspian. Sonar Synthesizer 5000 kini beroperasi pada tingkat desibel yang, secara teori, tidak akan membuat subjek kita mencoba memakan transdusernya sendiri lagi. Secara teori." Ia menekankan dua kata terakhir itu dengan nada seseorang yang sudah terlalu sering menyaksikan teori berbenturan keras dengan realitas basah dan bersisik.

Subjek yang dimaksud adalah Garry. Garry bukan sembarang tuna sirip biru. Garry adalah pelopor, martir tak disengaja, dan satu-satunya pengguna beta dari FinScript – bahasa pemrograman revolusioner (atau, tergantung siapa yang Anda tanya, sangat menggelikan) yang dirancang khusus untuk... yah, untuk memberi tahu ikan tuna apa yang harus dilakukan.

Di dalam tangki observasi utamanya, sebuah silinder akrilik masif yang berkilauan di bawah lampu neon industri, Garry berenang dengan ketenangan yang menipu. Sesekali siripnya berkedut. Apakah itu antisipasi? Refleks otot biasa? Atau, seperti yang diemukakan Brenda dalam salah satu sesi curhat larut malamnya, semata-mata kebosanan ikan yang mendalam? Tidak ada yang tahu pasti. Itulah, sebenarnya, inti dari seluruh proyek FinScript: mengganti ketidaktahuan itu dengan perintah IF-THEN-ELSE yang elegan.

"Para perwakilan dari Direktorat Jenderal Perikanan Sub-Akuatik dan Investasi Maritim Spekulatif (DJPSIMS) akan segera tiba," gumam Beluga, melirik jam tangannya yang kedap air hingga 200 meter – fitur yang sangat berguna mengingat kecenderungan laboratorium untuk mengalami banjir skala kecil secara sporadis. "Semua harus sempurna. FinScript bukan sekadar kode, Brenda. Ini adalah jembatan antarspesies! Ini adalah simfoni silikon dan sisik!"

Brenda hanya menggumamkan sesuatu tentang lebih memilih simfoni yang tidak melibatkan risiko sengatan listrik atau tuntutan hukum dari aktivis hak-hak ikan (sebuah kelompok yang, anehnya, benar-benar ada dan memiliki pengacara yang sangat gigih). Di sudut ruangan, sebuah perangkat yang tampak seperti persilangan antara mesin faks tua dan alat penyiksa abad pertengahan berdengung pelan. Inilah konsol FinScript, tempat keajaiban (atau malapetaka) akan terjadi. Di layarnya, baris-baris kode berkelip:
    
    
          DEFINE GARRY AS TUNA_BLUEFIN;
    SET GARRY.mood = CALM;
    SEQUENCE MainDemo {
      GARRY.swim_straight(duration: 15s, speed: MODERATE);
      WAIT(2s);
      GARRY.turn(direction: LEFT, angle: 90deg);
      WAIT(1s);
      // Perintah kompleks ditambahkan di sini nanti
      // Manuver spesifik untuk 'situasi darurat'
      FUNCTION emergency_evade() {
        GARRY.accelerate(max_speed);
        GARRY.vector_change(random(-45deg, 45deg));
        GARRY.depth_change(random(-2m, 2m));
        // Ulangi sampai aman (atau menabrak sesuatu)
      }
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Finscript

IGNORE_WHEN_COPYING_END

Brenda mengerutkan kening melihat blok emergency_evade(). "Caspian, kau yakin kita perlu fungsi itu? Sintaksnya... agak liar. vector_change acak? Bukankah itu bisa menyebabkan perilaku tak terduga?"

Beluga melambaikan tangannya dengan gaya seorang konduktor yang mengabaikan pemain trombon yang batuk. "Ah, itu hanya fitur keamanan minor, Brenda! Untuk menghindari jaring atau hiu imajiner. Tidak akan kita gunakan dalam demo. Fokus pada keanggunan swim_straight dan presisi turn. Itu yang akan membuat para birokrat itu terkesan. Mereka suka garis lurus dan sudut siku-siku. Mencerminkan pola pikir mereka."

Narator cerita ini, yang kebetulan memiliki akses terbatas ke log sistem dan catatan pribadi Dr. Beluga (yang sebagian besar berisi sketsa ikan tuna mengenakan topi bowler), merasa perlu menambahkan bahwa 'insiden umpan balik akustik spontan' kemarin melibatkan Garry yang tiba-tiba mencoba menyanyikan opera Wagner dengan frekuensi sangat tinggi setelah menerima perintah SET GARRY.mood = JOYFUL; yang salah diketik. Sonar Synthesizer 5000 tidak menghargai upaya artistik tersebut. Detail ini, tentu saja, tidak akan pernah sampai ke telinga DJPSIMS. Semuanya tampak berjalan sesuai rencana. Rencana yang sangat aneh, memang, tapi tetap sebuah rencana.

## Kilas Balik Ke Kolam Ide (Yang Agak Keruh)

Ide FinScript tidak lahir dari kebutuhan pasar atau permintaan industri. Ia muncul, seperti banyak ide paling aneh di dunia, dari kombinasi antara kebosanan akademis yang ekstrem, obsesi masa kecil, dan pizza pepperoni sisa yang dimakan pada pukul tiga pagi.

Dr. Caspian Beluga, pada masa mudanya, pernah mengalami pengalaman traumatis saat memancing bersama pamannya yang eksentrik, Paman Mort. Bukan, dia tidak hampir tenggelam atau diserang ikan todak. Traumanya jauh lebih halus: dia menyaksikan seekor tuna besar dengan anggun menghindari jaring Paman Mort dengan serangkaian manuver zig-zag yang tampak cerdas dan disengaja. "Seolah-olah dia tahu, Nak," gumam Paman Mort waktu itu, "Seolah-olah dia membaca pikiran kita."

Pikiran itu menancap di benak Caspian muda. Bukan gagasan telepati ikan (meskipun dia sempat mempertimbangkannya selama fase kuliah yang melibatkan terlalu banyak filsafat Timur dan kafein), melainkan gagasan tentang kontrol. Jika tuna bisa begitu cerdas dalam menghindari jaring, mengapa tidak menggunakan kecerdasan itu? Mengapa tidak... mengarahkan kecerdasan itu?

Bertahun-tahun kemudian, setelah meraih gelar doktor ganda dalam Ilmu Komputer Kelautan dan Linguistik Iktiologi (bidang yang dia ciptakan sendiri, sebagian besar untuk membuat kartu namanya terdengar lebih mengesankan), Dr. Beluga memulai proyek ambisiusnya. Tujuannya mulia, setidaknya di kepalanya: mengatur pola migrasi tuna untuk menghindari penangkapan berlebih, memandu mereka ke tempat pemijahan yang aman, mungkin bahkan mengajari mereka cara mengambil sampah plastik di laut (fitur collect_debris() masih dalam tahap alfa yang sangat tidak stabil).

Tantangan pertama adalah antarmuka. Bagaimana Anda 'berbicara' dengan tuna dalam bahasa yang bisa mereka proses? Beluga mencoba segalanya: sinyal listrik halus (mengakibatkan Garry berkedut tak terkendali selama seminggu), pola cahaya berkedip (Garry tampaknya mengira itu diskotik bawah air dan mulai berputar-putar), bahkan feromon sintetik (yang secara tidak sengaja menarik perhatian sekumpulan kepiting pertapa yang sangat bergairah).

Akhirnya, dia menetapkan pilihan pada sonar termodulasi. Idenya adalah menerjemahkan konstruksi pemrograman logis menjadi pola suara kompleks yang, secara teori, akan merangsang jalur saraf tertentu di otak tuna, mendorongnya untuk melakukan tindakan yang diinginkan. Di sinilah Brenda Palamida masuk. Brenda adalah insinyur akustik brilian yang dibujuk (atau lebih tepatnya, dijebak melalui serangkaian taruhan yang melibatkan catur tiga dimensi dan teka-teki silang kripto) untuk bergabung dengan proyek tersebut.

Brenda adalah orang yang membangun Sonar Synthesizer 5000, sebuah perangkat rumit yang mampu menghasilkan rentang frekuensi yang bisa membuat lumba-lumba paling canggih pun iri. Dialah yang menghabiskan malam-malam tanpa tidur mencoba mencari tahu mengapa perintah TURN_RIGHT kadang-kadang malah membuat Garry mencoba berenang mundur menembus dinding akrilik.

"Masalahnya, Caspian," Brenda pernah menjelaskan dengan sabar, sambil memegang diagram otak tuna yang tampak seperti coretan spageti, "Kita bahkan tidak yakin bagaimana tuna memproses keputusan. Kita mencoba menerapkan logika IF-THEN-ELSE pada sesuatu yang mungkin beroperasi pada prinsip 'OH-LIHAT-IKAN-KECIL-YUMMY'."

Beluga, seperti biasa, mengabaikan keraguan itu. "Nonsense, Brenda! Ada pola! Ada algoritma bawaan! FinScript hanya menyediakan API (Antarmuka Pemrograman Akuatik) untuk mengaksesnya. Kita hanya perlu menemukan sintaks yang tepat."

Maka dimulailah pencarian sintaks. Mereka mencoba pendekatan berbasis objek (GARRY.swim()), fungsional (apply_direction(GARRY, LEFT)), bahkan deklaratif (GOAL: REACH_CORNER_B). Setiap pendekatan memiliki keanehannya sendiri. Sintaks fungsional cenderung membuat Garry tampak depresi dan tidak mau bergerak, sementara sintaks deklaratif sering kali diinterpretasikan sebagai saran sopan yang dengan senang hati diabaikan oleh Garry.

Akhirnya, mereka menetap pada campuran aneh yang menggabungkan elemen dari beberapa paradigma, menghasilkan FinScript seperti yang kita kenal. Bahasa ini penuh dengan keanehan: variabel harus dideklarasikan dalam kelipatan tiga (karena tuna sirip biru sering terlihat dalam kelompok kecil), komentar harus ditulis dalam bentuk haiku tentang laut, dan satu-satunya tipe data numerik yang didukung adalah 'FathomsDeep' (yang konversinya ke meter selalu menjadi sumber perdebatan sengit).

Dan tentu saja, ada fungsi emergency_evade(). Fungsi ini ditambahkan setelah insiden di mana prototipe awal Sonar Synthesizer secara tidak sengaja menyiarkan resep bouillabaisse ke tangki Garry, menyebabkan kepanikan singkat namun hebat. Beluga bersikeras fungsi itu diperlukan untuk 'skenario tak terduga'. Brenda curiga fungsi itu lebih merupakan produk dari paranoia Beluga daripada kebutuhan nyata, sebuah artefak kode dari sesi debugging larut malam yang didorong oleh kopi dingin dan keputusasaan. Sintaksnya yang acak dan tidak deterministik membuatnya menjadi kandidat utama untuk menimbulkan masalah. Namun, Beluga begitu terpaku pada potensi 'keanggunan' perintah dasar sehingga dia menganggapnya sebagai detail minor. Sebuah detail yang, seperti yang akan segera mereka ketahui, sama minornya dengan gunung es bagi kapal pesiar yang terlalu percaya diri.

Narator (yang kini sedang menikmati secangkir teh chamomile sambil membaca log obrolan terenkripsi antara Beluga dan Brenda) mencatat bahwa selama pengembangan, ada setidaknya empat belas insiden lain yang melibatkan perilaku tuna tak terduga, mulai dari upaya Garry untuk mengatur kerikil di dasar tangki menjadi pola fraktal hingga periode dua hari di mana dia hanya mau berenang terbalik. Semua ini, tentu saja, diklasifikasikan sebagai 'anomali kalibrasi' dalam laporan kemajuan resmi. Optimisme proyek ini dibangun di atas fondasi penyangkalan yang kokoh.

## Pertunjukan Harus Berenang Terus

Pintu laboratorium mendesis terbuka, memuntahkan tiga sosok bersetelan abu-abu yang identik ke dalam ruangan yang sudah sesak oleh ketegangan. Mereka adalah perwakilan DJPSIMS: Tuan Grunion (berwajah masam, seolah baru saja menelan lemon utuh), Nyonya Flounder (tatapannya setajam kail ikan), dan seorang pria muda yang tampak gugup bernama Pike (yang tugas utamanya tampaknya adalah membawa tas kerja kulit imitasi yang terlalu besar).

"Dr. Beluga, Nona Palamida," sapa Tuan Grunion, suaranya sekering roti panggang yang dibiarkan terlalu lama. "Kami harap presentasi ini sepadan dengan waktu kami. Anggaran Direktorat Jenderal tidak tumbuh di terumbu karang, Anda tahu."

"Tentu saja, Tuan Grunion! Anda akan terpesona!" seru Beluga, senyumnya sedikit terlalu lebar, sedikit terlalu tegang. "Bersiaplah menyaksikan fajar baru dalam interaksi manusia-ikan!"

Brenda diam-diam memastikan tombol 'Panic Stop' mudah dijangkau. Pengalaman mengajarkannya bahwa antusiasme Caspian berbanding lurus dengan potensi bencana.

Demo dimulai dengan cukup baik. Beluga, dengan gaya seorang maestro yang sedikit gila, mengetikkan perintah-perintah dasar ke konsol FinScript.
    
    
          EXECUTE MainDemo;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Finscript

IGNORE_WHEN_COPYING_END

Di dalam tangki, Garry merespons. Dia berenang lurus dengan kecepatan sedang, persis seperti yang diperintahkan. Dia kemudian berbelok ke kiri dengan sudut 90 derajat yang nyaris sempurna. Para perwakilan DJPSIMS saling pandang. Ada sedikit kekaguman di mata Nyonya Flounder, mungkin. Tuan Grunion hanya mendengus, tetapi dengusannya terdengar sedikit kurang skeptis dari biasanya. Pike mencatat sesuatu di buku catatannya dengan sangat antusias.

"Luar biasa, bukan?" Beluga berseri-seri. "Presisi! Kontrol! Sekarang, mari kita tingkatkan sedikit kompleksitasnya."

Dia mulai mengetikkan perintah yang lebih rumit, sesuatu yang melibatkan pola zig-zag yang dirancang untuk meniru perilaku mencari makan alami.
    
    
          SEQUENCE FeedingPattern {
      LOOP 5 TIMES {
        GARRY.swim_pattern(type: ZIGZAG, amplitude: 1m, frequency: 0.5Hz);
        WAIT(1s);
        GARRY.perform_scan(range: 10m, target: SMALL_FISH_SIGNATURE);
        IF GARRY.scan_result == POSITIVE THEN
          // Simulasi pengejaran - belum diimplementasikan sepenuhnya
          LOG("Target terdeteksi!");
        ENDIF
      }
    }
    EXECUTE FeedingPattern;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Finscript

IGNORE_WHEN_COPYING_END

Garry mulai bergerak zig-zag. Awalnya tampak normal. Tapi kemudian, sesuatu mulai terasa salah. Gerakannya menjadi lebih... gelisah. Kedutan siripnya semakin cepat. Matanya yang biasanya tenang tampak berputar sedikit liar.

"Hmm," gumam Brenda, mendekat ke konsol. "Pembacaan biosensornya agak melonjak, Caspian."

"Hanya sedikit kegembiraan antisipatif!" balas Beluga, terlalu asyik menikmati momennya. "Dia merasakan potensi 'ikan kecil' virtual! Lihatlah kecerdasan buatannya!"

Narator, yang baru saja memeriksa ulang kode sumber FinScript (versi 3.14, revisi 'Piranha'), memperhatikan bahwa fungsi perform_scan() memiliki bug kecil yang terdokumentasi: dalam kondisi pencahayaan laboratorium tertentu, ia kadang-kadang salah menginterpretasikan pantulan dari dinding akrilik sebagai 'tanda ikan kecil yang sangat besar dan agresif'. Ini cenderung memicu respons stres pada subjek uji. Sebuah detail kecil yang terlewatkan dalam manual.

Dan kemudian, Beluga melakukan kesalahan fatal. Merasa terlalu percaya diri, dia memutuskan untuk memamerkan fitur 'keamanan' yang 'minor' itu.

"Dan sekarang, Tuan-tuan dan Nyonya," katanya dengan bangga, "untuk menunjukkan kemampuan adaptif FinScript dalam menghadapi bahaya tak terduga..."

Dia mengetik:
    
    
          // Tes fungsi darurat - HANYA UNTUK DEMO
    CALL emergency_evade();
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Finscript

IGNORE_WHEN_COPYING_END

Di layar, kata CALL emergency_evade(); berkelip sejenak. Di dalam tangki, dunia Garry berubah menjadi kaleidoskop kepanikan algoritmik.

Perintah itu, yang dirancang untuk situasi predator nyata, diaktifkan di lingkungan tangki yang terbatas dan steril. Otak Garry, yang dibanjiri sinyal sonar sintetik yang berteriak "BAHAYA! ACAK! LEBIH CEPAT!", melakukan satu-satunya hal yang logis menurut logika FinScript yang kacau: ia menjalankan fungsi emergency_evade() dengan semangat penuh.

Garry melesat seperti torpedo yang kehilangan kendali. Dia berbelok tajam secara acak, menabrak dinding akrilik dengan bunyi THUMP yang memuakkan. Dia mengubah kedalamannya secara liar, menciptakan pusaran air mini di dalam tangki. Air muncrat ke mana-mana, membasahi setelan abu-abu Tuan Grunion dan Nyonya Flounder. Pike menjerit kecil dan menjatuhkan tas kerjanya, isinya (yang ternyata sebagian besar adalah komik manga dan permen) berhamburan di lantai basah.

"Matikan! Matikan!" teriak Brenda, meraih tombol 'Panic Stop'.

Tapi terlambat. Dalam salah satu vector_change acaknya, Garry melesat ke arah sudut tangki di mana sebuah panel pemeliharaan kecil secara tidak sengaja dibiarkan sedikit terbuka oleh petugas kebersihan pagi itu (seorang pria bernama Stanislav yang lebih tertarik pada teka-teki silang daripada mengencangkan baut).

Dengan kecepatan dan momentum yang mengejutkan, Garry menabrak panel itu. Panel itu copot. Dan Garry, dalam manuver terakhir yang didorong oleh sintaks panik, meluncur keluar dari tangki, mendarat dengan bunyi basah yang mengerikan di lantai laboratorium, lalu mulai mengepak-ngepak dengan putus asa menuju... sebuah saluran pembuangan besar di lantai yang biasanya digunakan untuk menguras tangki.

"GARRY! TIDAK!" raung Beluga, berlari mengejar ikan pemberontak itu.

Tapi Garry, didorong oleh perintah accelerate(max_speed) yang masih bergema di sirkuit saraf buatannya, terlalu cepat. Dengan satu kibasan ekor terakhir yang kuat, dia menyelip masuk ke dalam kegelapan pipa pembuangan.

Keheningan yang canggung dan basah menyelimuti laboratorium. Satu-satunya suara adalah dengungan samar Sonar Synthesizer 5000, tetesan air dari setelan Tuan Grunion, dan isak tangis pelan Pike yang sedang mengumpulkan komiknya yang basah.

Nyonya Flounder menatap Beluga dengan tatapan yang bisa membekukan plankton. "Dr. Beluga," katanya dengan nada dingin membekukan, "Saya rasa 'fajar baru' yang Anda janjikan lebih terlihat seperti badai tropis kategori lima di dalam ruangan."

Tuan Grunion hanya bisa berkata, "Tas kerja saya... kulit imitasi terbaik..."

Narator merasa perlu mengklarifikasi bahwa presentasi tersebut secara teknis tidak sepenuhnya gagal. Ia berhasil menunjukkan bahwa FinScript bisa membuat tuna melakukan hal-hal yang sangat tidak terduga dengan kecepatan tinggi. Hanya saja, hal-hal itu bukanlah yang diinginkan oleh para investor. Sebuah kesuksesan interpretatif, bisa dibilang.

## Epilog Di Air Keruh

Laboratorium Akuakultur Quibble & Quench tidak bertahan lama setelah 'Insiden Evakuasi Tuna Tak Terencana'. DJPSIMS menarik dana mereka dengan kecepatan yang bahkan melebihi kecepatan Garry saat melarikan diri. Laboratorium itu sekarang menjadi gudang penyimpanan untuk perusahaan yang menjual pelampung flamingo tiup.

Dr. Caspian Beluga dan Brenda Palamida kini bekerja di 'Akuarium Dunia Air', sebuah toko ikan hias kecil yang terletak di antara salon kuku dan tempat cuci kering swalayan. Beluga bertanggung jawab atas bagian ikan mas koki, di mana dia sering terlihat bergumam pada tangki, mencoba menerapkan prinsip-prinsip FinScript untuk membuat ikan mas berenang dalam formasi sinkron (sejauh ini tidak berhasil). Brenda mengelola bagian filter dan pompa, sebuah pekerjaan yang dia anggap jauh lebih memuaskan dan tidak terlalu rentan terhadap bencana eksponensial.

Mereka masih sering berdebat.

"Aku bilang padamu, Caspian, vector_change acak itu ide buruk!" kata Brenda suatu sore, sambil membersihkan alga dari filter bekas.

"Itu bukan bug, Brenda, itu fitur tak terdokumentasi!" balas Beluga, menata ulang kerikil berwarna neon di tangki ikan cupang. "Garry hanya... menginisiasi protokol eksplorasi lingkungan baru. Dia menunjukkan potensi adaptif!"

Sementara itu, jauh di Samudra Pasifik, beberapa laporan aneh mulai muncul dari kapal-kapal nelayan dan stasiun penelitian kelautan. Laporan tentang seekor tuna sirip biru yang luar biasa besar, sering terlihat sendirian, berperilaku sangat aneh. Ia dilaporkan kadang-kadang memimpin kelompok ikan sarden dalam manuver zig-zag yang membingungkan, atau tiba-tiba melesat tak menentu seolah menghindari predator tak terlihat. Beberapa nelayan bahkan bersumpah melihatnya mencoba 'berbicara' dengan lumba-lumba menggunakan serangkaian klik dan siulan berfrekuensi tinggi yang aneh, mirip suara modem dial-up yang sedang sekarat.

Apakah itu Garry, yang kini bebas namun selamanya terjebak dalam loop emergency_evade()? Apakah dia mencoba menerapkan logika FinScript pada dunia nyata yang kacau? Atau apakah dia hanya seekor tuna yang sangat, sangat aneh? Tidak ada yang tahu pasti.

Narator, sambil menutup buku catatannya (yang sampulnya kini dihiasi stiker ikan mas koki), berpikir bahwa mungkin FinScript tidak sepenuhnya gagal. Ia mungkin tidak berhasil mengendalikan tuna, tetapi ia berhasil menciptakan legenda laut modern yang paling membingungkan. Dan dalam skema besar hal-hal aneh yang terjadi di alam semesta, itu mungkin sudah cukup. Setidaknya, itu membuat cerita yang bagus.

---

**Illustration:** "An absurdly chaotic scene inside a dimly lit, high-tech laboratory. Water splashes everywhere. In the center, a large bluefin tuna (Garry) has just flopped out of a massive cylindrical acrylic tank and is desperately wriggling towards an open floor drain. Three identical figures in soaked grey business suits look on in horror and disbelief – one man looks angrily at his ruined briefcase, another woman glares icily, a young man cries while picking up wet manga comics. A frantic scientist (Dr. Beluga) with wild hair is chasing the tuna. Another scientist (Brenda) stands by a complex console labelled 'FinScript', facepalming. The console screen shows lines of bizarre code like GARRY.vector_change(random(-45deg, 45deg));. Style: humorous, detailed cartoonish realism reminiscent of illustrations in satirical science fiction."
