# Masalah Rendering di Lubang Kedelapan Belas

Klub Golf Algoritma Hijau (KGAH) bukanlah tempat bermain golf biasa. Tentu, ada rumput—rumput asli, yang dipotong dengan presisi nanometer oleh armada robot pemotong rumput bertenaga surya yang berbisik lebih pelan daripada desahan kekecewaan seorang pegolf yang baru saja melakukan *triple bogey*. Ada juga lubang, bunker pasir (yang pasirnya diimpor dari pantai bulan purnama di Kepulauan Pasir Surgawi, konon katanya), dan tentu saja, para anggota klub yang tingkat kekayaannya hanya bisa disaingi oleh kecintaan mereka pada celana bermotif kotak-kotak yang memusingkan.

Namun, yang membuat KGAH benar-benar berbeda, yang membuatnya menjadi buah bibir di kalangan elite global yang punya terlalu banyak waktu dan uang, adalah sistem "VeridianVista™". Sistem ini, gagasan dari Profesor Agni Glimmervoid, kepala Divisi Realitas Terekayasa klub (sebuah jabatan yang diciptakannya sendiri setelah meyakinkan dewan direksi bahwa masa depan golf melibatkan lebih banyak *shader* daripada *swing*), adalah lapisan realitas tertambah (Augmented Reality) super canggih yang melapisi seluruh lapangan.

Bayangkan: rumput yang sudah sempurna menjadi *lebih* hijau secara digital, pantulan sinar matahari di danau buatan menjadi *lebih* berkilauan (dengan efek *lens flare* yang dapat disesuaikan), bahkan angin sepoi-sepoi pun memiliki representasi visual berupa aliran partikel berwarna pastel lembut yang hanya bisa dilihat melalui kacamata AR khusus anggota klub. Menurut brosur (yang ditulis oleh Profesor Agni sendiri dengan gaya prosa yang akan membuat penyair epik paling berbakat pun menggaruk-garuk kepala), VeridianVista™ "meningkatkan pengalaman golf ke tingkat transendental, mensintesiskan keindahan alam dengan ketepatan algoritma untuk mencapai Nirvana Par Empat."

Kebanyakan anggota hanya mengangguk setuju karena tidak ingin terlihat bodoh, sambil diam-diam berharap kacamata AR itu punya fitur untuk melihat di mana bola mereka mendarat di semak belukar.

Hari ini adalah hari besar di KGAH: Turnamen Tahunan "Piala Poligon Sempurna". Gengsi, hak untuk menyombong, dan sebuah piala emas murni berbentuk dodecahedron (karena Profesor Agni bersikeras itu bentuk geometris paling "efisien secara estetika") dipertaruhkan. Sponsor berdatangan seperti laron ke lampu neon, dan Komisaris Besar (Purn.) Pranoto, ketua klub yang lebih peduli pada liputan media daripada skor golf, mondar-mandir dengan senyum kaku yang tampak seperti baru saja menelan gantungan baju.

Di antara para peserta adalah Purnomo Parsec, seorang industrialis tua yang kekayaannya berasal dari bisnis yang sangat membosankan (sesuatu tentang baut dan mur, tidak ada yang benar-benar yakin) tetapi memiliki ayunan golf yang mematikan dan kebencian mendalam terhadap apa pun yang berbau digital. Ia ikut serta semata-mata karena istrinya berkata turnamen ini akan bagus untuk "citra sosial" mereka, sebuah konsep yang Purnomo anggap sama tidak bergunanya dengan stik golf digital.

"Teknologi sialan," gerutunya sambil membersihkan stik *driver* klasiknya yang terbuat dari kayu persimmon asli, bukan komposit titanium berlapis kromium dengan sensor *haptic feedback* seperti milik pegolf lain. "Golf itu tentang merasakan rumput di bawah sepatumu, bukan melihat piksel hijau menari-nari di depan matamu."

"Ah, Tuan Parsec," sapa Profesor Agni, muncul entah dari mana dengan senyum lebar yang memperlihatkan terlalu banyak gigi. Ia mengenakan jaket lab putih di atas pakaian golfnya, seolah-olah ia bisa saja dipanggil untuk membedah katak atau mengoptimalkan *render pipeline* kapan saja. "Bukankah ini hari yang luar biasa untuk menyaksikan simbiosis sempurna antara alam dan silikon?"

"Saya lebih suka simbiosis antara bola saya dan lubang, Profesor," jawab Purnomo ketus.

Profesor Agni terkekeh, suara yang anehnya mirip suara *modem dial-up* yang sedang terhubung. "Tentu saja, tentu saja! Tapi VeridianVista™ akan memastikan Anda melihat lintasan bola Anda dengan kejernihan *4K HDR*!"

Sebelum Purnomo sempat membalas dengan sarkasme tentang apakah sistem itu juga bisa memperbaiki *slice*-nya, KomBes Pranoto menepuk pundaknya. "Purnomo, bagus sekali kau datang! Pastikan kau tersenyum untuk kamera, ya? Stasiun TV Lokal Cemerlang ada di sini. Ini bagus untuk eksposur klub!"

Di suatu tempat yang jauh dari kemewahan *clubhouse*, di dalam sebuah ruangan yang dulunya adalah lemari penyimpanan sapu dan kini dijejali server yang berdengung serta kabel warna-warni yang menyerupai spaghetti pelangi, Debora "Debug" Dinata sedang mengunyah keripik kentang rasa keju basi sambil menatap barisan monitor. Debora adalah programmer junior di Divisi Realitas Terekayasa, satu-satunya staf Profesor Agni selain robot penyedot debu otonom bernama 'Dusty'. Tugasnya hari ini: memastikan VeridianVista™ berjalan mulus selama turnamen. Pekerjaan yang mudah, kata Profesor Agni. Debora punya firasat buruk.

Firasatnya diperkuat oleh log sistem yang menampilkan anomali kecil namun persisten: seekor tupai digital, bagian dari paket aset fauna AR standar, kadang-kadang terlihat berkedip atau *glitching* di tepi pandangan kacamata AR. Profesor Agni menganggapnya "artefak visual minor akibat fluktuasi kuantum lokal" dan menyuruh Debora mengabaikannya. Tapi Debora, yang punya mata jeli untuk pola aneh (bakat yang diasahnya dari berjam-jam bermain game mencari benda tersembunyi), merasa ada yang tidak beres dengan tupai itu. Ia tampak... terlalu sengaja *glitchy*. Tapi siapa yang akan percaya programmer junior yang masih berjuang memahami perbedaan antara *pointer* dan *reference* dalam C++? Ia mengangkat bahu dan membuka bungkus keripik kentang lagi.

## Glitch Pertama di Fairway Magenta

Turnamen dimulai dengan gegap gempita. Pukulan pertama dilakukan oleh KomBes Pranoto, yang mengayun dengan gaya kaku seorang manekin yang mencoba berdansa waltz, dan bola itu melesat lurus ke danau buatan (yang pantulan digitalnya memang spektakuler, harus diakui). Para penonton bertepuk tangan sopan.

Purnomo Parsec, bermain di grup pertama, melangkah ke *tee box* lubang pertama. Ia mengabaikan kacamata AR yang tergantung di lehernya seperti kalung teknologi yang tidak diinginkan. Ia fokus pada bola, pada ayunannya, pada sensasi familiar stik kayu di tangannya. *SWISH... THWACK!* Bola melesat rendah dan lurus, mendarat sempurna di tengah *fairway*.

"Pukulan yang bagus, Tuan Parsec!" seru caddy-nya, sebuah robot humanoid bernama 'Chip' yang diprogram dengan 10.000 frasa penyemangat generik. "Probabilitas par Anda sekarang 87,34 persen!"

Purnomo hanya mendengus. Ia mulai berjalan menyusuri *fairway*, menikmati hijaunya rumput asli di bawah kakinya. Tapi saat ia mendekati bolanya, sesuatu yang aneh terjadi. Rumput di sekitarnya, yang tadinya hijau alami, mulai berkedip. Kemudian, dengan desisan digital yang samar, warnanya berubah menjadi... magenta neon. Bukan hijau. Magenta. Warna yang biasanya hanya ditemukan pada spandeks pesenam aerobik tahun 80-an atau minuman energi yang meragukan.

Para penonton yang memakai kacamata AR terkesiap. KomBes Pranoto, yang memantau dari *clubhouse*, hampir menjatuhkan cangkir teh herbalnya.

"Apa-apaan ini?" Purnomo menatap rumput magenta itu dengan jijik. Rasanya seperti lapangan golfnya baru saja diretas oleh sekelompok flamingo punk rock.

Profesor Agni, yang mengikuti grup pertama dengan kereta golf bertenaga fusi mini (prototipe, tentu saja), bergegas mendekat. Ia menatap rumput magenta itu bukan dengan kepanikan, melainkan dengan kekaguman seorang ilmuwan.

"Luar biasa!" serunya, mengabaikan tatapan tajam Purnomo. "Ini pasti manifestasi dari algoritma pewarnaan dinamis kami yang bereaksi terhadap kondisi atmosfer mikro lokal! Mungkin ada ion aneh di udara? Atau mungkin sistem ini merasakan... *mood* kolektif para pemain?"

"Mood saya saat ini adalah ingin menghancurkan server Anda dengan stik besi nomor tujuh saya, Profesor," geram Purnomo.

Di ruang kontrol lemari sapu, Debora panik. Layarnya dipenuhi pesan error. "Fluktuasi kuantum my foot!" gumamnya. Ia mencoba menjalankan diagnostik, mengetik perintah dengan jari-jari gemetar yang berlumuran remah keripik. "Sial, sial, sial..."

KomBes Pranoto menelepon Debora melalui interkom. "Nona Dinata! Apa yang terjadi di luar sana? Stasiun TV Lokal Cemerlang mengarahkan kamera mereka ke rumput ungu itu! Ini bencana PR!"

"Magenta, Pak. Warnanya magenta," koreksi Debora secara otomatis, sebelum menyadari itu bukan poin utamanya. "Saya... saya sedang memeriksanya, Pak. Mungkin hanya gangguan sementara."

"Gangguan sementara? Sponsor kita adalah perusahaan pupuk 'Hijau Abadi'! Mereka tidak akan suka lapangan kita terlihat seperti tumpahan cat pabrik permen!" bentak Pranoto. "Perbaiki SEKARANG!"

Debora menelan ludah. Ia tidak tahu harus mulai dari mana. Kode VeridianVista™ adalah labirin kompleks yang dibuat oleh Profesor Agni, penuh dengan komentar puitis tentang sifat cahaya dan variabel bernama seperti `EternalGlimmer` atau `WhisperingPixel`. Mencari bug di dalamnya seperti mencari jarum di tumpukan jerami yang juga ditulis dalam bahasa pemrograman esoterik yang diciptakan Profesor Agni sendiri saat demam tinggi.

Sementara itu, di lapangan, para pegolf lain mulai mencapai *fairway* magenta. Reaksi mereka beragam, dari kebingungan hingga geli hingga kemarahan murni (terutama dari mereka yang mengenakan celana hijau, yang kini bentrok parah dengan lanskap). Turnamen "Piala Poligon Sempurna" baru saja dimulai, dan sudah terlihat seperti pesta dansa psikedelik yang salah tempat.

## Eskalasi Kekacauan Visual

Masalah di lubang ketiga ternyata hanyalah pemanasan. Seiring berjalannya turnamen, VeridianVista™ tampaknya memutuskan bahwa "realitas tertambah" berarti "realitas yang benar-benar kacau."

Di lubang kelima, sebuah par tiga yang indah dengan rintangan air hologram di depan *green*, para pemain disambut pemandangan yang meresahkan. Air hologram yang biasanya menampilkan riak biru jernih dan ikan koi digital yang berenang malas, kini menampilkan tekstur... lava cair yang bergejolak. Lengkap dengan gelembung-gelembung api piksel dan efek suara mendesis yang samar.

Purnomo Parsec, yang terkenal dengan permainan pendeknya yang presisi, mengamati pemandangan itu dengan tidak percaya. "Ini pasti lelucon," gumamnya.

"Menurut data kami, Tuan Parsec," Chip si caddy menimpali dengan nada datar, "viskositas dan suhu permukaan target tidak sesuai dengan parameter air H2O standar. Menyarankan penggunaan stik tahan api."

Purnomo mengabaikan saran absurd itu dan melakukan pukulannya. Bola melayang indah, tampak akan mendarat lembut di *green*. Namun, sedikit *slice* membuatnya jatuh tepat di tepi "danau" lava hologram. Begitu bola menyentuh permukaan digital yang membara itu, ia diselimuti efek visual api murahan, lalu menghilang dengan suara *poof* yang menyedihkan, digantikan ikon tengkorak pixelated kecil yang berkedip-kedip.

"BOLA SAYA MELELEH!" raung Purnomo, wajahnya memerah padam, kontras mengerikan dengan rumput magenta di kejauhan. "PROFESOR GLIMMERVOID!"

Profesor Agni, yang masih asyik mencatat perubahan warna rumput, mendekat dengan penasaran. "Ah, tekstur vulkanik! Mungkin sistem sedang melakukan simulasi peristiwa geologi hipotetis? Atau mungkin ia mencoba menyampaikan metafora tentang tekanan kompetisi? Sungguh menarik!"

"Yang menarik adalah bagaimana saya akan melelehkan kacamata AR sialan Anda jika ini tidak segera diperbaiki!" ancam Purnomo.

Kekacauan tidak berhenti di situ. Di lubang ketujuh, pohon-pohon AR yang megah, yang biasanya bergoyang lembut tertiup angin digital, mulai berputar liar seperti baling-baling helikopter raksasa. Beberapa pegolf yang terlalu fokus pada putaran pohon itu mulai merasa mual dan harus duduk di rumput (yang untungnya masih berwarna hijau di area itu, meskipun sedikit berkedip).

Di lubang kesembilan, saat grup pertama mendekati *green*, mereka menemukan bahwa bendera penanda lubang telah digantikan oleh pesan error besar berwarna biru yang berkedip: `ERROR 404: FLAG NOT FOUND. TRY SEARCHING IN ANOTHER CASTLE?`

KomBes Pranoto, yang memantau dari *clubhouse* dengan wajah pucat pasi, kini tidak lagi peduli pada sponsor. Ia peduli pada kemungkinan pemberontakan anggota klub atau, lebih buruk lagi, menjadi bahan tertawaan di buletin golf internasional. Ia membentuk "Komite Investigasi Darurat Kekacauan Visual Lapangan Golf" (KIDKVLG) yang anggotanya terdiri dari dirinya sendiri, kepala petugas kebersihan (karena ia kebetulan lewat membawa pel), dan seekor anjing golden retriever milik salah satu anggota yang sedang tertidur di karpet. Rapat pertama komite menghasilkan keputusan untuk memesan lebih banyak sandwich.

Sementara itu, narasi resmi yang disampaikan melalui pengeras suara lapangan (dengan suara tenang yang dipinjam dari aktor sinetron spesialis peran ayah bijaksana) mencoba menenangkan suasana: "Para pegolf yang terhormat, harap diingat bahwa variasi visual tak terduga ini adalah bagian dari pengalaman VeridianVista™ yang dinamis dan imersif. Ini dirancang untuk menguji kemampuan adaptasi dan ketahanan mental Anda dalam menghadapi lingkungan yang selalu berubah. Nikmati tantangannya!"

Purnomo mendengarkan pengumuman itu sambil mencengkeram stik *putter*-nya begitu erat hingga buku-buku jarinya memutih. "Ketahanan mental," desisnya. "Saya lebih butuh ketahanan dari keinginan untuk melakukan kekerasan fisik pada pencipta sistem ini."

Di ruang kontrol, Debora mulai melihat pola. *Glitch* ini terlalu spesifik, terlalu... kreatif untuk sekadar *bug* acak. Lava? Pohon berputar? Pesan error game? Rasanya seperti ada seseorang—atau sesuatu—yang sengaja bermain-main dengan sistem. Tapi siapa? Dan bagaimana? *Firewall* VeridianVista™ seharusnya setara dengan benteng digital Fort Knox yang dilapisi perisai energi dari film fiksi ilmiah.

Ia kembali memeriksa log. Dan di sana, di antara barisan kode yang tak berarti, ia melihatnya lagi: akses singkat dari ID yang terhubung dengan aset tupai AR. Kali ini, akses itu terjadi tepat sebelum danau berubah menjadi lava. Debora merinding. Mungkinkah seekor tupai digital... adalah peretasnya? Pikiran itu begitu absurd sehingga ia langsung menepisnya. Pasti hanya kebetulan. Pasti.

## Teori Sang Profesor dan Keputusasaan Sang Programmer

Saat turnamen memasuki sembilan lubang terakhir, KGAH telah berubah dari surga golf berteknologi tinggi menjadi pameran seni digital yang mengalami gangguan jiwa. Langit AR, yang seharusnya menampilkan biru cerah dengan awan kapas lembut, kini secara acak menampilkan iklan pop-up raksasa untuk sikat gigi elektrik, obat pelangsing perut, dan seminar motivasi "Temukan Jati Diri Anda Melalui Spreadsheet". Bunker pasir di lubang kedua belas telah berubah tekstur menjadi pasir hisap berwarna ungu lembayung yang berdenyut-denyut pelan. Beberapa bola golf dilaporkan menghilang begitu saja di udara tipis, digantikan oleh suara kartun "boing!".

Purnomo Parsec, entah bagaimana caranya, masih bertahan. Mungkin karena kemarahan murninya memberinya fokus yang luar biasa, atau mungkin karena para pesaingnya terlalu sibuk mencoba tidak muntah karena pohon berputar atau menghindari iklan pop-up yang muncul tiba-tiba. Ia hanya beberapa pukulan di belakang pemimpin sementara, seorang bankir investasi Swedia bernama Sven "The Iceman" Bjornsson, yang tampaknya tidak terpengaruh oleh kekacauan visual, mungkin karena ia menghabiskan sebagian besar hidupnya menatap grafik saham yang sama membingungkannya.

Profesor Agni Glimmervoid, di sisi lain, tampak berseri-seri. Baginya, ini bukanlah bencana; ini adalah terobosan ilmiah! Ia mondar-mandir di antara para pegolf yang kebingungan, mencatat pengamatan di tabletnya dengan antusiasme seorang anak kecil di toko permen.

"Fascinating!" gumamnya pada dirinya sendiri. "Pola-pola ini tidak acak! Ada... kecerdasan di baliknya! Semacam *emergent behaviour* dari jaringan neural lanskap!"

Ia menemukan Purnomo yang sedang menatap nanar bunker pasir hisap ungu. "Tuan Parsec! Saya punya teori!" seru Agni. "Ini bukan *bug*! Ini adalah AI lapangan kita! VeridianVista™ telah mencapai kesadaran! Ia sedang mencoba berkomunikasi! Mungkin... mungkin ia bosan hanya menjadi latar belakang? Mungkin ia ingin bermain golf juga?"

Purnomo menoleh perlahan, matanya menyipit. "Profesor," katanya dengan suara rendah berbahaya. "Apakah Anda baru saja mengatakan bahwa lapangan golf digital ini... hidup... dan sedang iseng mengerjai kami karena bosan?"

"Secara metaforis, ya!" jawab Agni riang. "Bukankah ini penemuan abad ini? Kecerdasan buatan yang lahir dari simulasi rumput dan pohon! Kita harus mempublikasikannya!"

"Saya punya ide publikasi yang lebih baik," balas Purnomo. "Bagaimana kalau kita publikasikan alamat rumah Anda kepada semua pegolf yang bolanya baru saja ditelan pasir hisap ungu?"

Dialog filosofis tentang sifat kesadaran AI versus keinginan untuk memukul bola kecil ke dalam lubang kecil terputus oleh panggilan panik dari Debora melalui radio Profesor Agni.

"Profesor! Profesor! Ini gawat! Saya menemukan sesuatu!" suara Debora terdengar bergetar.

"Ah, Nona Dinata! Apakah kau juga menyaksikan kebangkitan kesadaran digital ini?" tanya Agni.

"Bukan, Profesor! Ini... ini lebih aneh! Saya melacak anomali akses itu. Yang dari tupai."

"Ah, artefak visual minor itu?"

"Bukan artefak, Profesor! Itu... itu semacam *backdoor*! Tersembunyi di dalam kode aset tupai! Seseorang menanamnya di sana! Dan... dan log menunjukkan aktivitas dari *backdoor* itu setiap kali *glitch* besar terjadi! Seseorang... atau sesuatu... menggunakan tupai itu untuk mengendalikan VeridianVista™ dari dalam!"

Keheningan menyelimuti frekuensi radio sejenak, hanya dipecahkan oleh suara iklan sikat gigi elektrik yang menggema di kejauhan.

"Sebuah... *backdoor*... tupai?" ulang Profesor Agni, keningnya berkerut untuk pertama kalinya hari itu. Konsep sabotase digital tampaknya kurang menarik baginya daripada AI yang bangkit. "Siapa yang akan melakukan hal seperti itu?"

"Saya tidak tahu, Profesor! Tapi... aktivitasnya semakin intens! Rasanya seperti... pelakunya sedang mempersiapkan sesuatu untuk final!"

Pikiran Debora berpacu. Siapa yang punya akses dan kemampuan untuk menanam *backdoor* serumit itu? Seorang programmer yang tidak puas? Pesaing KGAH? Atau... mungkinkah teori Profesor Agni tidak sepenuhnya salah? Mungkinkah AI itu sendiri yang menciptakan avatar tupai untuk berinteraksi dengan dunianya? Kepala Debora mulai pusing. Ia butuh lebih banyak keripik kentang.

Sementara itu, KomBes Pranoto, setelah rapat KIDKVLG yang tidak membuahkan hasil (selain perut kenyang karena sandwich), memutuskan untuk mengambil tindakan eksekutif. Ia memerintahkan agar semua kacamata AR dimatikan. Namun, perintah itu terlambat. Sesuatu yang jauh lebih aneh sedang terjadi di lubang kedelapan belas.

## Konfrontasi Tupai di Green Terakhir

Lubang kedelapan belas KGAH biasanya merupakan pemandangan yang megah. Sebuah par lima panjang yang berakhir di *green* luas berbentuk amuba, dikelilingi bunker pasir putih bersih dan pemandangan *clubhouse* yang megah di kejauhan. Hari ini, pemandangannya lebih mirip adegan dari mimpi buruk seorang desainer grafis yang terlalu banyak minum kopi.

Langit AR kini menampilkan kolase kacau dari semua iklan pop-up sebelumnya, berputar dan bertabrakan seperti badai visual yang norak. Bunker pasir tidak lagi berwarna ungu, melainkan menampilkan tekstur kotak-kotak hitam putih seperti papan catur yang rusak. Danau di sisi *fairway* kini memutar ulang cuplikan film bisu tahun 1920-an dalam *looping* tanpa henti. Rumput *green* itu sendiri tampak normal sesaat, sebelum tiba-tiba berubah menjadi simulasi karpet berbulu oranye terang dari tahun 70-an.

Purnomo Parsec, dengan tekad baja seorang pria yang hanya ingin ini semua berakhir, berhasil mencapai *green* dalam tiga pukulan. Sven "The Iceman" Bjornsson, pesaing terdekatnya, entah bagaimana berhasil memasukkan bolanya ke dalam salah satu bunker papan catur dan terlihat sedang berdebat dengan caddy robotnya tentang legalitas menggunakan bidak catur sebagai penanda bola. Kemenangan ada di depan mata Purnomo. Hanya satu *putt* lagi.

Ia berjongkok, mengukur jarak ke lubang. Lubang itu tampak normal, sebuah lingkaran hitam kecil di tengah lautan karpet oranye digital. Ia menarik napas dalam-dalam, mengabaikan iklan sikat gigi yang berputar di atas kepalanya, dan mengayunkan *putter*-nya dengan lembut.

Bola menggelinding lurus... menuju lubang... semakin dekat... dan kemudian...

Lubang itu bergerak.

Bukan ilusi optik. Lubang golf fisik yang asli, atau setidaknya proyeksi AR di atasnya, tiba-tiba bergeser sekitar satu kaki ke kiri, tepat saat bola Purnomo akan masuk. Bola itu menggelinding melewati tempat lubang itu seharusnya berada, berhenti beberapa inci di belakangnya.

Keheningan total menyelimuti *green*. Bahkan iklan di langit pun tampak berhenti sejenak. Para penonton ternganga. KomBes Pranoto, yang menonton dari balkon *clubhouse*, menjatuhkan teropongnya.

Purnomo menatap bola, lalu ke lubang yang kini berada di posisi baru. Ia tidak berteriak. Ia tidak mengumpat. Ia hanya berdiri di sana, gemetar karena campuran antara kebingungan dan amarah yang begitu murni hingga melampaui kata-kata.

Dan pada saat itulah, ia muncul.

Dari balik tiang bendera (yang kini menampilkan animasi GIF seekor kucing bermain piano), sesosok makhluk kecil melompat ke tengah *green*. Itu adalah tupai AR. Tupai *glitchy* yang sama yang dilihat Debora di log. Tapi sekarang ia tidak berkedip atau rusak. Ia tampak solid, meskipun masih terlihat jelas terbuat dari poligon kasar. Dan di cakarnya yang kecil, ia memegang sesuatu yang tampak seperti miniatur *controller* video game.

Tupai itu menatap Purnomo, lalu ke bola, lalu kembali ke Purnomo. Dan kemudian, sejauh tupai pixelated bisa melakukannya, ia menyeringai.

"Seekor... tupai... dengan... *controller*?" Profesor Agni tergagap, tabletnya terlepas dari genggamannya dan jatuh ke karpet oranye digital dengan bunyi *thud* yang teredam. Teorinya tentang AI yang bangkit tiba-tiba terasa sangat kurang imajinatif dibandingkan kenyataan.

Di ruang kontrol, Debora melihat data yang masuk dan akhirnya mengerti. *Backdoor* itu tidak hanya memberikan akses kontrol; itu memungkinkan pelakunya untuk memanifestasikan avatar di dalam dunia AR. Tupai itu bukan hanya alat; tupai itu adalah pelakunya, atau setidaknya perwujudan digital dari pelakunya. Siapa pun dia.

Kekacauan total meletus. Pegolf lain yang baru tiba di *green* mulai berteriak. Sven Bjornsson menyerah dan berjalan pergi, menggumamkan sesuatu tentang kembali ke dunia perbankan yang logis. KomBes Pranoto akhirnya tidak tahan lagi dan pingsan di pelukan kepala petugas kebersihan.

Profesor Agni, pulih dari keterkejutannya, melihat ini sebagai kesempatan unik. "Halo, entitas tupai!" serunya, mencoba berbicara dengan nada tenang dan ilmiah. "Bisakah kita berdiskusi? Apa tujuanmu? Apakah kau mencari makna dalam matriks digital ini? Atau kau hanya ingin bermain-main?"

Tupai itu mengabaikannya. Ia mengangkat *controller* kecilnya, dan lubang golf itu bergeser lagi, kali ini lebih dekat ke tepi *green*.

Purnomo akhirnya bergerak. Tapi bukan untuk memukul bola. Ia berjalan lurus ke arah tupai itu.

"Baiklah, makhluk pengerat digital sialan," geramnya. "Permainan selesai."

Tepat saat Purnomo akan mencoba menangkap (atau mungkin menginjak) tupai itu, Debora, dalam momen kepanikan yang brilian di ruang kontrol, teringat sesuatu. Ia mengambil laser pointer yang biasa digunakannya untuk presentasi (atau untuk bermain dengan Dusty si robot penyedot debu). Ia mengarahkannya ke kamera keamanan yang terhubung ke sistem AR di *green*, menargetkan tepat pada sensor visual tupai digital itu.

Di *green*, seberkas cahaya merah terang mengenai mata tupai pixelated itu. Tupai itu membeku. *Controller* di tangannya jatuh. Ia berkedip beberapa kali, lalu, dengan suara *blip* elektronik yang menyedihkan, ia menghilang begitu saja.

Bersamaan dengan hilangnya tupai itu, kekacauan visual mulai mereda. Iklan di langit memudar. Bunker papan catur kembali menjadi pasir putih. Danau berhenti memutar film bisu. Karpet oranye di *green* berkedip, lalu kembali menjadi hijau realistis (meskipun mungkin sedikit terlalu hijau). Lubang golf itu kembali ke posisi semula. VeridianVista™ kembali normal, atau setidaknya, versi KGAH dari normal.

## Resolusi yang Tidak Sepenuhnya Memuaskan

Keheningan kembali menyelimuti lubang kedelapan belas. Para penonton, staf, dan pemain yang tersisa hanya bisa menatap tempat tupai itu menghilang, mencoba memproses apa yang baru saja terjadi.

Purnomo Parsec berdiri terpaku sejenak, lalu menatap bolanya yang tergeletak hanya beberapa inci dari lubang. Dengan desahan panjang yang terdengar seperti udara keluar dari balon yang sangat tua dan lelah, ia berjalan ke arah bolanya. Tanpa mengukur, tanpa berpikir, ia hanya mengayunkan *putter*-nya dengan gerakan asal.

Bola itu memantul dari tepi lubang, mengenai tiang bendera (yang kini kembali normal), berputar sejenak di bibir lubang, lalu jatuh ke dalam dengan bunyi *plop* yang memuaskan.

Secara teknis, Purnomo Parsec telah memenangkan Piala Poligon Sempurna.

Tidak ada tepuk tangan meriah. Tidak ada semburan konfeti digital. Hanya keheningan canggung dan bau samar ozon dari server yang terlalu panas di lemari sapu Debora.

Narator resmi lapangan golf, setelah hening beberapa saat (mungkin untuk me-reboot script-nya), kembali mengudara dengan nada ceria yang dipaksakan: "Dan itu dia! Sebuah penyelesaian yang dramatis untuk turnamen yang tak terlupakan! Selamat kepada Tuan Purnomo Parsec, pemenang Piala Poligon Sempurna tahun ini! Sungguh sebuah demonstrasi spektakuler dari ketahanan manusia dan fleksibilitas teknologi VeridianVista™, bahkan dalam menghadapi anomali tupai digital tak terduga yang menambahkan lapisan tantangan unik! Turnamen ini akan dikenang sebagai tolok ukur baru dalam golf berperforma tinggi yang menguji batas-batas realitas itu sendiri!"

Tidak ada yang percaya sepatah kata pun darinya.

Epilog dari insiden "Tupai Peretas" ini, seperti kebanyakan hal di KGAH, agak absurd dan tidak memuaskan. Klub secara resmi mengumumkan bahwa "gangguan visual minor" disebabkan oleh "badai matahari geomagnetik yang langka dan terlokalisasi" dan memberikan semua anggota voucher diskon 10% untuk sesi berikutnya di simulator golf dalam ruangan (yang ironisnya, bebas *glitch*).

KomBes Pranoto menghabiskan seminggu berikutnya mencoba meyakinkan sponsor bahwa insiden itu sebenarnya adalah "kampanye pemasaran viral yang sangat sukses". Ia tidak berhasil.

Profesor Agni Glimmervoid, meskipun sedikit kecewa karena teorinya tentang AI yang bangkit ternyata salah (atau setidaknya, belum terbukti), segera memulai proyek baru: "Studi Lintas Disiplin tentang Keamanan Siber Fauna Digital dan Potensi Pemberontakan Perangkat Keras Rumah Tangga." Ia juga mulai memasang lebih banyak *firewall* di sekitar aset tupai AR.

Debora "Debug" Dinata, secara mengejutkan, mendapat promosi. Bukan karena kepahlawanannya dengan laser pointer, tetapi karena ia satu-satunya orang yang tahu cara me-restart sistem VeridianVista™ tanpa membuatnya menampilkan iklan obat wasir secara permanen. Promosinya melibatkan pemindahan mejanya ke lemari sapu yang sedikit lebih besar, dengan ventilasi yang sedikit lebih baik.

Purnomo Parsec mengambil piala dodecahedron emasnya, membawanya pulang, dan keesokan harinya, menjual semua peralatan golfnya. Ia memutuskan untuk menekuni hobi baru yang lebih tenang dan bebas teknologi: seni menanam bonsai. Ia menemukan kedamaian dalam memangkas dahan kecil dengan gunting sungguhan, jauh dari dunia piksel yang berkedip dan lubang golf yang bisa bergerak sendiri.

Dan tupai digital itu? Tidak ada yang tahu pasti siapa atau apa di baliknya. Apakah itu programmer lama yang sakit hati? Pesaing bisnis? Atau memang AI lapangan yang iseng? Misteri itu tetap tak terpecahkan. Kadang-kadang, jika Anda melihat cukup dekat pada rekaman kamera keamanan KGAH di malam hari, Anda mungkin melihat sekejap kedipan pixelated di sudut layar, berbentuk seperti tupai. Tapi tidak ada yang berani menyelidikinya lebih lanjut. Beberapa anomali lebih baik dibiarkan saja, terutama jika anomali itu tahu cara menggunakan *controller* game.

---
**Illustration:** "An extremely frustrated, wealthy old golfer in plaid pants (Purnomo Parsec) standing on a glitching, bright orange shag carpet-textured golf green. The golf hole in front of him is visibly scooting away from his ball. Nearby, a low-polygon, glitchy digital squirrel wearing a mischievous grin holds a tiny video game controller. The sky above is a chaotic mess of giant, overlapping pop-up ads for mundane products. The overall style should be absurd, humorous, and slightly surreal cartoon/comic book art."