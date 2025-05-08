# Algoritma Dadu yang Bersin

## Prolog: Ambisi di Atas Kotak-Kotak Berwarna

Di sudut sebuah bangunan perkantoran yang secara arsitektural tampak seperti seseorang mencoba melipat angsa kertas dari beton dan menyerah di tengah jalan, berdirilah markas besar "Solusi Logika Lepas Kendali" (SLLK), sebuah perusahaan rintisan teknologi yang tujuan utamanya, sejauh yang bisa diketahui siapa pun, adalah menciptakan solusi untuk masalah yang belum tentu ada. Saat ini, proyek unggulan mereka, yang lahir dari sesi sumbang saran larut malam yang melibatkan terlalu banyak minuman berkafein dan kurangnya pemahaman mendalam tentang pasar mainan anak-anak, adalah menciptakan bahasa pemrograman definitif untuk... permainan ular-tangga.

Profesor Alistair Quibble, sang visioner (atau setidaknya, orang dengan gelar paling mengesankan di ruangan itu), mondar-mandir di depan papan tulis yang dipenuhi diagram alir yang menyerupai usus kusut seekor cacing pita kosmik. "Bayangkan, rekan-rekan!" serunya, janggut putihnya yang tipis bergetar karena antusiasme. "Sebuah dunia di mana setiap lemparan dadu, setiap pergerakan pion, setiap luncuran ular yang kejam, dan setiap pendakian tangga yang mulia... dikendalikan oleh sintaks yang elegan! Kita akan menyebutnya... Pythonidae++!"

Brenda "BitShift" Bolkiah, programmer utama SLLK yang logikanya setajam pecahan kaca tetapi kesabarannya setipis kertas tisu basah, menghela napas panjang dari balik monitornya yang menampilkan baris-baris kode berwarna neon. "Profesor, dengan segala hormat," katanya, nadanya kering seperti gurun Atacama di musim kemarau, "kita sudah membahas ini. Nama Pythonidae++ terlalu mirip dengan bahasa yang sudah ada dan secara biologis tidak akurat untuk sebagian besar tangga. Bagaimana dengan 'Skala & Anak Tangga Script', disingkat SAS?"

"Terlalu... birokratis, Brenda!" balas Profesor Quibble. "Kita butuh sesuatu dengan pizzazz! Sesuatu yang menjerit 'revolusi dalam rekreasi berbasis papan'! Bagaimana dengan 'Serpentine Syntax System', atau SSS?"

"Itu terdengar seperti desisan, Profesor," sahut Gerry "Glitch" Gumilar, teknisi perangkat keras residen SLLK, dari sudut ruangan tempat ia sedang mencoba menyolder pemanggang roti ke motherboard komputer tua. Gerry adalah penganut setia teori bahwa semua teknologi pada akhirnya akan bangkit melawan penciptanya, dimulai dengan peralatan dapur. "Dan desisan mengingatkan saya pada ular. Ular itu licik. Seperti bug dalam sistem."

"Baiklah, baiklah," Profesor Quibble mengalah, mengusap dahinya. "Kita akan menunda penamaan ini. Yang penting adalah fungsionalitasnya! Brenda, bagaimana kemajuan fungsi NaikTangga() dan TurunUlar()?"

"Secara teoritis, sempurna," jawab Brenda, jari-jarinya menari di atas keyboard. "Logikanya tak terbantahkan. Jika pion mendarat di kotak N, dan N adalah pangkal tangga yang menuju kotak M, maka PosisiPion = M. Begitu pula sebaliknya untuk ular. Masalahnya bukan di kode saya, Profesor." Ia melirik sinis ke arah Gerry.

"Hei!" protes Gerry, hampir menjatuhkan besi soldernya. "Antarmuka Papan-ke-Komputer Universal Mark III saya bekerja dengan sempurna! Saya mengujinya dengan papan catur kemarin. Pionnya bergerak mulus. Mungkin papan ular-tangga ini yang aneh."

Ah, papan ular-tangga itu. Bukan sembarang papan. Ini adalah "Ouroboros Mark IV", sebuah artefak kayu mahoni berukir indah yang ditemukan Gerry di sebuah toko barang antik yang pemiliknya tampak terlalu bersemangat untuk menyingkirkannya. Papan itu besar, berat, dengan gambar ular dan tangga yang dilukis tangan dengan detail yang hampir meresahkan. Ular-ularnya tampak terlalu... lapar. Tangga-tangganya tampak sedikit reyot. Dan ada satu sekrup kecil yang tampak agak longgar di dekat pangkal tangga terpanjang, tangga yang melesat dari kotak 8 ke 92. Detail kecil yang hampir tak terlihat, tenggelam dalam kemegahan ukiran papan.

"Papan itu sebuah karya seni, Gerry," kata Profesor Quibble dengan nada membela. "Ia memiliki... karakter. Jiwa."

"Jiwa yang tampaknya membenci fungsi INTEGER_ROLL(1, 6) saya," gumam Brenda. "Karena setiap kali kita menjalankan simulasi dengan Ouroboros Mark IV, hasilnya selalu... tidak terduga."

## Keganjilan di Kotak 37

Ketidakdugaan adalah pernyataan yang meremehkan. Sesi pengujian Pythonidae++ (nama itu akhirnya melekat, terlepas dari keberatan Brenda) dengan Ouroboros Mark IV lebih mirip pertunjukan sulap yang serba salah daripada validasi perangkat lunak.

"Oke, jalankan tes sekuensial 001," perintah Profesor Quibble, memegang clipboard dengan tatapan serius seorang jenderal yang merencanakan invasi ke toko kelontong.

Brenda menekan Enter. Di layar, dadu virtual bergulir: angka 4. Pion virtual, sebuah kerucut hijau sederhana, bergerak maju empat langkah dari 'Start'. "Sejauh ini bagus," gumam Brenda.

Di papan fisik Ouroboros Mark IV, lengan robotik kecil yang dirancang Gerry dengan cermat (dijuluki "Dexter Tangan Ketiga") berdengung. Ia mengambil pion hijau fisik dan dengan hati-hati memindahkannya... ke kotak 12.

"Apa-apaan?" seru Brenda. "Seharusnya ke kotak 4!"

"Mungkin interferensi medan kuantum dari mesin kopi," usul Gerry, mengetuk-ngetuk sisi papan dengan kunci pas. "Espresso ganda cenderung mengganggu konstanta Planck lokal."

"Jangan salahkan Signora Espressina!" tegur Profesor Quibble. "Dia hanya melakukan tugasnya. Coba lagi, Brenda. Lemparan berikutnya."

Dadu virtual: 6. Pion virtual bergerak ke kotak 10. Dexter Tangan Ketiga mengambil pion fisik dari kotak 12 dan, setelah ragu-ragu sejenak yang tampak seperti sedang mempertimbangkan pilihan hidupnya, meletakkannya di kotak... 37. Yang merupakan mulut seekor ular hijau berbisa yang meliuk turun ke kotak 3.

"Ini tidak masuk akal!" pekik Brenda, memeriksa ulang kodenya untuk kesekian kalinya. "Fungsi GERAKKAN_PION(pion, langkah) saya sempurna! Tidak ada kondisi IF KOTAK = 12 THEN LOMPAT_KE_MULUT_ULAR_SECARA_ACA!"

"Mungkin papannya tidak suka warna hijau?" Profesor Quibble merenung, mengelus dagunya. "Coba pion biru."

Mereka mencoba pion biru. Pion biru, setelah lemparan pertama menghasilkan angka 2, entah bagaimana berakhir di puncak tangga di kotak 92, meskipun seharusnya hanya di kotak 2.

"Lihat? Bukan warnanya!" seru Brenda penuh kemenangan, meskipun situasinya sama sekali tidak menang.

"Mungkin papannya... pemilih?" Profesor Quibble mendekati Ouroboros Mark IV, menatapnya dengan saksama. "Halo, papan yang terhormat," katanya dengan suara lembut. "Apakah ada preferensi pergerakan tertentu yang ingin Anda diskusikan? Mungkin kita bisa mencapai semacam kesepakatan?"

Gerry menggelengkan kepala. "Sudah kubilang, Profesor. Ini medan elektromagnetik. Atau mungkin firmware papannya ditulis dalam bahasa COBOL kuno oleh suku Maya yang hilang."

Brenda memutar matanya begitu keras hingga dia khawatir salah satunya akan lepas dan menggelinding di bawah meja. Fokusnya tetap pada satu hal: kodenya pasti benar. Logikanya tidak dapat disangkal. Jika papan bertingkah aneh, itu pasti masalah perangkat keras Gerry atau, kemungkinan yang lebih kecil namun tetap ada, Profesor Quibble secara tidak sengaja menumpahkan teh chamomile ke sirkuitnya lagi. Ia sama sekali tidak mempertimbangkan kemungkinan bahwa ada sesuatu yang secara inheren... aneh... dengan papan itu sendiri. Atau bahwa interpretasinya terhadap peristiwa itu mungkin sedikit diwarnai oleh keinginannya yang kuat untuk tidak menjadi orang yang salah.

Mereka mencoba papan ular-tangga plastik murah dari supermarket terdekat. Pythonidae++ bekerja tanpa cela. Setiap lemparan dadu, setiap gerakan pion, setiap ular dan tangga, berfungsi persis seperti yang diprogram.

"Nah, kan!" seru Brenda, menunjuk ke arah papan plastik itu seolah-olah itu adalah bukti penuntut utama dalam persidangan abad ini. "Ini membuktikan! Kode saya benar! Masalahnya ada pada... benda kayu berhantu itu!"

Profesor Quibble tampak kecewa. "Tapi yang plastik ini tidak punya... kepribadian," keluhnya. "Ouroboros Mark IV memiliki kedalaman, nuansa..."

"Nuansa yang membuat pion kita melakukan tarian cha-cha acak melintasi kotak," potong Brenda. "Profesor, kita ada demo investor besok. Kita tidak bisa menggunakan papan yang tampaknya memiliki dendam pribadi terhadap angka ganjil."

"Jangan khawatir," kata Gerry, menyeringai sambil mengacungkan obeng kecil. "Saya punya firasat tentang ini. Saya akan melakukan beberapa... penyesuaian perangkat keras malam ini." Matanya tertuju pada sekrup kecil yang longgar di dekat tangga kotak 8.

## Hari Penghakiman (dan Dadu yang Terus Menggigit)

Investor yang dimaksud adalah Tuan Reginald Pumble, seorang pria bertubuh besar dengan kumis yang begitu lebat hingga tampak seperti seekor tupai sedang tidur siang di wajahnya. Ia adalah perwakilan dari "Mainan Megah Mengglobal", sebuah korporasi raksasa yang terkenal karena mengubah permainan papan klasik menjadi tontonan kompetitif beroktan tinggi dengan sponsor minuman energi dan komentator yang berteriak.

"Jadi," kata Tuan Pumble, suaranya bergemuruh seperti truk sampah yang mundur menuruni bukit kerikil. "Anda mengklaim telah... mengotomatiskan... ular-tangga? Untuk apa?"

"Untuk efisiensi, Tuan Pumble!" seru Profesor Quibble. "Untuk presisi! Untuk menghilangkan faktor keberuntungan manusia yang tidak dapat diandalkan dan menggantinya dengan keindahan algoritma murni!"

"Dan untuk potensi liga e-sports ular-tangga global!" tambah Gerry, matanya berbinar membayangkan turnamen di stadion yang penuh sesak.

Tuan Pumble tampak skeptis. "Liga ular-tangga? Kedengarannya... membosankan."

"Tidak jika dikendalikan oleh Pythonidae++!" Brenda menimpali, mencoba menyuntikkan antusiasme yang tidak sepenuhnya ia rasakan. "Sistem kami memungkinkan manuver strategis tingkat lanjut, analisis prediktif lemparan dadu, dan... eh... pembaruan firmware over-the-air untuk ular."

"Hmm," gumam Tuan Pumble, mengelus kumisnya. "Tunjukkan pada saya."

Dengan jantung berdebar kencang, tim SLLK memulai demo. Ouroboros Mark IV diletakkan di tengah meja, tampak lebih mengkilap dari biasanya setelah "penyesuaian" Gerry semalam. Brenda meluncurkan Pythonidae++. Pion Tuan Pumble adalah emas berkilauan; pion SLLK adalah perak sederhana.

Lemparan pertama, Tuan Pumble (melalui algoritma): 5. Pion emas bergerak ke kotak 5. Semua normal.  
Lemparan kedua, SLLK: 3. Pion perak bergerak ke kotak 3. Semua normal.  
Lemparan ketiga, Tuan Pumble: 6. Pion emas bergerak ke kotak 11. Semua normal.  
Lemparan keempat, SLLK: 1. Pion perak bergerak ke kotak 4. Semua normal.

Brenda mulai sedikit rileks. Mungkin Gerry benar-benar memperbaiki apa pun yang salah. Mungkin itu hanya koneksi yang longgar.

Lemparan kelima, Tuan Pumble: 2. Pion emas bergerak ke kotak 13.  
Kotak 13.  
Mulut ular terpanjang kedua di papan, yang meluncur turun ke kotak 7.

"Ah, sial," gumam Tuan Pumble. Dexter Tangan Ketiga dengan patuh memindahkan pion emas ke kotak 7.

Lemparan keenam, SLLK: 6. Pion perak melompat ke kotak 10.

Lemparan ketujuh, Tuan Pumble: 6. Pion emas kembali ke... kotak 13.  
Dan kembali meluncur ke kotak 7.

"Ini mulai menjengkelkan," gerutu Tuan Pumble.

Lemparan kedelapan, SLLK: 4. Pion perak ke kotak 14.

Lemparan kesembilan, Tuan Pumble: 6. Pion emas ke... kotak 13. Lagi. Turun lagi ke 7.

"APA YANG TERJADI DI SINI?" raung Tuan Pumble, kumisnya bergetar karena marah. "Apakah algoritma Anda bias terhadap investor potensial?"

"Tidak, tidak, tentu saja tidak!" gagap Profesor Quibble. "Ini... eh... variasi acak! Sangat acak!"

"Ini sabotase!" seru Gerry, menatap tajam ke arah papan. "Papan ini melakukannya dengan sengaja!"

"Omong kosong!" balas Brenda, wajahnya memerah karena panik. "Pasti ada bug logika minor yang terlewatkan..." Tapi dia tahu kodenya. Dia tahu fungsi SNAKE_DOWN tidak memiliki klausa IF PION = EMAS_PUMBLE THEN REPEAT_UNTIL_FRUSTRASI.

Lemparan kesepuluh, SLLK: 5. Pion perak ke kotak 19.  
Lemparan kesebelas, Tuan Pumble: 6. Pion emas... KOTAK 13. TURUN KE 7.

Tuan Pumble berdiri, wajahnya memerah padam. "Saya sudah cukup melihat omong kosong ini! Liga ular-tangga? Kalian bahkan tidak bisa membuat pion saya melewati kotak terkutuk itu!"

Saat itulah kepanikan mengambil alih. Profesor Quibble mulai mencoba "menenangkan" papan itu lagi, menepuk-nepuk kayunya seolah-olah itu adalah kuda poni yang gugup. Brenda dengan panik mengetik perintah di konsol debug, mencari kesalahan yang tidak ada. Dan Gerry, didorong oleh keyakinan bahwa papan itu memang jahat, meraih obeng kecilnya.

"Mungkin jika aku mengencangkan ini sedikit..." gumamnya, mendekati Ouroboros Mark IV. Matanya tertuju pada sekrup kecil yang tampak longgar di dekat pangkal tangga kotak 8. Sekrup yang sama yang telah ia perhatikan sebelumnya. Dengan tangan gemetar karena adrenalin (dan mungkin sedikit kafein berlebih dari mesin kopi Signora Espressina), ia menyentuhkan ujung obengnya ke kepala sekrup.

Ada percikan kecil. Lampu di ruangan berkedip sesaat. Dexter Tangan Ketiga tersentak mundur seolah tersengat listrik. Dan kemudian, keheningan.

Di papan Ouroboros Mark IV, sesuatu yang aneh terjadi. Semua pion – emas Tuan Pumble dan perak SLLK – meluncur kembali secara serempak ke posisi 'Start'. Seolah-olah seluruh permainan telah di-reset secara instan.

Tuan Pumble, yang tadinya siap badai keluar, berhenti. Ia menatap papan, lalu ke tim SLLK yang membeku. Ekspresi kemarahannya perlahan berubah menjadi... ketertarikan.

"Tunggu sebentar," katanya, mendekati meja lagi. "Apakah itu... fitur?"

Profesor Quibble, Gerry, dan Brenda saling pandang, kebingungan total melintas di antara mereka.

"Fitur...?" ulang Profesor Quibble, otaknya yang cepat mencoba mengejar ketinggalan.

"Ya!" Tuan Pumble menunjuk ke papan. "Tombol panik? Reset strategis? Kemampuan untuk memulai kembali permainan jika Anda merasa terjebak dalam siklus ular yang tidak menguntungkan? Itu... itu jenius!"

"Ah... ya! Tentu saja!" Profesor Quibble mengambil alih, nadanya kembali percaya diri. "Itu adalah... 'Fitur Reset Darurat Ouroboros', atau FRDO! Dirancang untuk memperkenalkan elemen ketidakpastian strategis yang lebih dalam ke dalam permainan!"

"FRDO..." Tuan Pumble mengelus kumisnya lagi, kali ini dengan senyum licik. "Saya suka itu. Ini menambahkan... drama. Baiklah, Profesor Quibble. Anda telah meyakinkan saya. Mainan Megah Mengglobal tertarik. Sangat tertarik. Kirimkan proposal pendanaan lengkap pada hari Senin."

## Epilog: Sekrup, Keraguan, dan Aroma Kopi Kuantum

Tim SLLK mendapatkan pendanaan mereka. Pythonidae++ (dengan tambahan modul FRDO yang sekarang harus mereka ciptakan secara nyata) dipuji sebagai inovasi berikutnya dalam teknologi permainan papan. Tuan Pumble pergi dengan gembira, sudah merencanakan merchandise FRDO.

Di kantor SLLK yang sekarang sunyi, di tengah sisa-sisa demo yang kacau, Brenda menatap Ouroboros Mark IV. Kemenangan terasa... hampa. Aneh.

"Jadi," katanya perlahan, menoleh ke Gerry. "Sekrup itu?"

Gerry mengangkat bahu, menyimpan obengnya. "Siapa tahu? Mungkin hanya koneksi yang longgar yang menyebabkan korsleting aneh. Atau mungkin itu adalah titik akses ke matriks ular-tangga yang tersembunyi. Sulit dikatakan dengan teknologi antik."

"Tapi kodenya..." Brenda bergumam, lebih pada dirinya sendiri. Apakah mungkin dia benar-benar membuat kesalahan? Kesalahan logika halus yang entah bagaimana hanya terwujud pada papan spesifik itu, di bawah kondisi spesifik itu, dan secara kebetulan diperbaiki oleh sengatan listrik acak pada sekrup yang tidak relevan? Atau apakah papan itu benar-benar... sesuatu yang lain? Sesuatu yang lebih tua, lebih aneh, yang merespons sentuhan Gerry dengan caranya sendiri yang tidak dapat dipahami?

Dia melirik ke arah Profesor Quibble, yang sedang dengan gembira menjelaskan konsep FRDO kepada Signora Espressina, mesin kopi yang sekarang tampaknya mengeluarkan dengungan yang sedikit self-satisfied.

Narasi yang nyaman – bahwa dia, Brenda Bolkiah, sang ratu logika, telah menulis kode yang sempurna dan semua keanehan adalah kesalahan perangkat keras eksentrik atau fisika kuantum yang disebabkan kafein – terasa sangat menarik. Jauh lebih menarik daripada mengakui kemungkinan bahwa dia mungkin telah melewatkan sesuatu, atau bahwa alam semesta (atau setidaknya bagian alam semesta yang mengatur permainan ular-tangga) pada dasarnya lebih absurd dan tidak dapat diprediksi daripada yang ingin dia akui.

Sekrup itu tetap ada di sana, tidak lagi longgar, menjadi pengingat diam tentang sore yang aneh itu. Sebuah detail kecil yang mungkin merupakan kunci segalanya, atau mungkin hanya sekrup biasa pada papan permainan tua yang aneh. Brenda tidak yakin. Dan bagian yang paling mengganggu adalah, dia tidak yakin apakah dia ingin tahu jawabannya. Misteri itu, entah bagaimana, terasa lebih aman daripada kebenaran yang berpotensi mempermalukan. Mungkin beberapa ular lebih baik dibiarkan tidur, dan beberapa tangga lebih baik tidak dipertanyakan.

---

**Illustration:** "A chaotic office scene. An eccentric old professor with a wild white beard (Professor Quibble) is earnestly patting a large, ornately carved, slightly menacing-looking snakes and ladders board game (Ouroboros Mark IV). A visibly frustrated female programmer (Brenda) stares intently at lines of neon code on her monitor. A male technician (Gerry), wearing a slightly dented colander on his head like a helmet, triumphantly holds up a small screwdriver next to the game board where a tiny spark effect lingers near a screw. A large, pompous businessman with an enormous moustache (Mr. Pumble) beams approvingly at the scene, while game pieces are frozen mid-reset, sliding back towards the 'Start' position on the board. Absurdist, detailed, humorous, slightly retro-tech style."
