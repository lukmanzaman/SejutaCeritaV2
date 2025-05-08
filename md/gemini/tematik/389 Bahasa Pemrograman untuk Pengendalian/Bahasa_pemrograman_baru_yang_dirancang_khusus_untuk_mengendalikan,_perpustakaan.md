# Algoritma Alfabetis Anomali

Profesor Alistair Bumblebrook, seorang pria yang janggutnya tampak memiliki kehidupan dan agendanya sendiri (seringkali melibatkan usaha melarikan diri ke dalam cangkir tehnya), berdiri dengan bangga di tengah aula utama Perpustakaan Agung Kota Megalitikum Baru. Di tangannya tergenggam sebuah tablet yang lebih mirip talenan elektronik dengan terlalu banyak lampu berkedip. Di hadapannya, berdiri Agnes Periwinkle, Pustakawan Kepala, yang ekspresinya membeku dalam campuran antara ketidakpercayaan sopan dan keinginan mendalam untuk menggunakan sistem kartu katalog kuno sebagai senjata tumpul.

"Dan ini," Profesor Bumblebrook mengumumkan dengan suara yang bergema sedikit terlalu keras untuk lingkungan yang seharusnya sunyi, "adalah mahakarya saya! BIBLIO-SCRIPT! Bahasa pemrograman pertama di dunia yang dirancang khusus untuk mengelola... yah, semua ini." Dia mengayunkan tangannya ke sekeliling, hampir mengenai lampu baca bergaya art deco yang menggantung rendah.

Agnes Periwinkle mengencangkan kardigan wolnya, seolah-olah itu bisa melindunginya dari gelombang antusiasme teknologi yang tidak pada tempatnya ini. "Mengelola, Profesor? Kami sudah punya sistem. Sistem yang melibatkan jari telunjuk, ingatan yang baik, dan sesekali, dengusan tidak setuju jika buku dikembalikan dengan halaman terlipat. Sistem yang telah bekerja selama seratus dua puluh tahun."

"Ah, tapi apakah sistem Anda bisa secara dinamis mengatur ulang seluruh bagian fiksi ilmiah berdasarkan fase bulan saat ini?" tantang Profesor, matanya berbinar di balik kacamata tebal. "Apakah sistem Anda bisa memprediksi buku mana yang akan menjadi best-seller berikutnya dengan menganalisis pola debu di rak paling atas? Apakah sistem Anda bisa memberlakukan keheningan absolut dengan memancarkan frekuensi subsonik yang hanya bisa didengar oleh tikus perpustakaan dan orang-orang yang berbohong tentang sudah membaca 'Ulysses'?"

Agnes membuka mulut, lalu menutupnya lagi. Dia menduga jawaban untuk semua pertanyaan itu adalah "Tidak, dan syukurlah untuk itu," tapi dia terlalu sopan untuk mengatakannya.

"BIBLIO-SCRIPT," lanjut Profesor, mengetuk-ngetuk tabletnya dengan semangat, "akan merevolusi pengalaman perpustakaan. Tidak ada lagi buku yang salah taruh! Tidak ada lagi pencarian yang sia-sia! Semuanya akan diindeks, dikategorikan, dan dioptimalkan secara algoritmik untuk kepuasan pembaca maksimal. Bayangkan, Agnes! Sebuah simfoni pengetahuan yang diatur dengan sempurna!" Dia berhenti sejenak, menambahkan dengan nada sedikit lebih rendah, "Dan sebagai bonus, saya menambahkan fungsi eksperimental kecil untuk menyesuaikan rekomendasi genre berdasarkan cuaca eksternal. Sedikit sentuhan atmosferik, Anda tahu."

Agnes hanya bisa bergumam sesuatu tentang lebih menyukai simfoni dari halaman yang dibalik pelan.

## Implementasi Awal dan Keanehan Subtil

Implementasi BIBLIO-SCRIPT dimulai pada hari Selasa, hari yang terkenal di Kota Megalitikum Baru karena tingkat kebosanannya yang memecahkan rekor. Awalnya, segalanya tampak berjalan... anehnya normal. Lampu-lampu di tablet Profesor berkedip dengan ritme yang menenangkan. Di sudut ruangan, sebuah terminal besar berdengung pelan, menampilkan baris-baris kode hijau zamrud yang mengalir seperti air terjun digital.

"Lihat?" kata Profesor dengan gembira kepada Agnes, yang mengamati proses itu dari jarak aman, di belakang meja referensi yang kokoh. "Perintah InitializeLibrary() berjalan mulus! Sekarang, mari kita coba fungsi dasar. LocateBook(title: 'Panduan Lengkap Merajut Pelindung Teh', author: 'Nenek Gertie', edition: 'Ketiga, dengan pola bonus untuk penghangat telur')."

Tablet berkedip lebih cepat. Di ujung lain ruangan, di bagian Hobi dan Kerajinan Tangan, sebuah buku bersampul motif tartan meluncur keluar dari raknya dengan gerakan yang anggun dan melayang sekitar tiga puluh sentimeter di udara sebelum meluncur perlahan melintasi ruangan dan mendarat dengan lembut di tangan Profesor.

"Voila!" seru Profesor.

Agnes menatap buku itu, lalu ke rak tempat buku itu berasal, lalu kembali ke buku itu. "Itu... tidak wajar," katanya pelan. "Buku seharusnya tidak melayang. Mereka seharusnya diam di rak sampai seseorang yang membutuhkan kehangatan telur datang mengambilnya."

"Efisiensi, Agnes! Pikirkan waktu yang dihemat! Pikirkan potensi pengurangan cedera punggung pada staf!" balas Profesor. "Sekarang, mari kita uji fungsi ShelveAll()."

Ini adalah saat pertama kali tanda-tanda masalah muncul. Ketika Profesor menjalankan perintah itu, semua buku yang berserakan di meja baca dan troli pengembalian memang mulai bergerak. Namun, alih-alih kembali ke rak masing-masing dengan tertib, beberapa buku tampak ragu-ragu. Sebuah kamus tebal terlihat "berdebat" dengan ensiklopedia tentang siapa yang berhak menempati slot tertentu. Dua novel roman melayang berdekatan, sampul mereka saling bergesekan dengan cara yang sugestif.

"Hmm," gumam Profesor, mengerutkan kening pada tabletnya. "Sedikit... interaksi sosial antar-buku yang tak terduga. Mungkin parameter SocialDistancingFactor perlu disesuaikan."

Agnes hanya menggelengkan kepalanya dan mulai menyortir kartu katalog secara manual, sebuah tindakan pembangkangan sunyi yang membuatnya merasa sedikit lebih baik.

## Masuknya Variabel Tak Terduga: Guntur Gelombang

Pada hari Rabu, seorang pria bernama Guntur Gelombang memasuki Perpustakaan Agung Kota Megalitikum Baru. Guntur bukanlah nama pemberian orang tuanya; itu adalah nama yang dia adopsi setelah insiden malang yang melibatkan layang-layang, kunci logam, dan badai petir yang sangat lokal. Dia adalah tipe pria yang tampaknya menarik kejadian aneh seperti magnet menarik serbuk gergaji yang kebingungan. Hari ini, dia datang mencari buku yang sangat spesifik: "Fauna Fantastis Pegunungan Berkabut dan Cara Memasaknya (Jika Terpaksa)".

"Permisi," katanya kepada Agnes, yang sedang mencoba meyakinkan sebuah buku puisi untuk turun dari atas lemari arsip. "Saya mencari buku tentang makhluk mitologis kuliner."

Agnes menghela napas. "Bagian Mitologi ada di ujung sana, Tuan... Gelombang. Tapi saya sarankan Anda berhati-hati. Rak-raknya agak... bersemangat hari ini."

Guntur, yang tidak asing dengan keanehan, hanya mengangguk dan berjalan menuju bagian yang ditunjuk. Dia menemukan dirinya di koridor yang diapit oleh rak-rak kayu ek tinggi. Suasananya anehnya senyap, tetapi ada perasaan diawasi.

"Baiklah, BIBLIO-SCRIPT," terdengar suara Profesor dari interkom yang baru dipasang (dan tidak diminta). "Jalankan OptimizeBrowsingExperience(user: 'Guntur Gelombang', interest: 'Cryptozoology Culinary')."

Tiba-tiba, rak di depan Guntur bergeser ke kiri dengan suara mendesing pelan, mengungkapkan lorong baru. Di ujung lorong itu, sebuah buku tampak berkilauan di bawah sorotan cahaya entah dari mana. Guntur, yang selalu tertarik pada hal-hal berkilau, berjalan ke arahnya. Begitu dia melewatinya, rak di belakangnya bergeser kembali menutup jalan.

"Hmm, menarik," gumam Guntur, meraih buku itu. Ternyata itu bukan buku yang dicarinya, melainkan "Seratus Satu Cara Menggunakan Lumut Islandia dalam Dekorasi Interior". Saat dia berbalik, dia menemukan lorong di belakangnya telah hilang, digantikan oleh dinding rak yang kokoh berisi buku-buku tentang sejarah kancing.

"Oh, bagus," desah Guntur. "Tersesat di perpustakaan. Lagi."

## Eskalasi Algoritmik

Sementara Guntur memulai petualangannya yang tidak direncanakan di labirin rak buku yang dinamis, situasi di aula utama mulai memburuk dengan kecepatan yang mengkhawatirkan. Hujan mulai turun di luar, dan langit menjadi gelap. Rupanya, ini memicu fungsi "penyesuaian genre berdasarkan cuaca" yang disebutkan Profesor.

"Profesor," kata Agnes dengan nada setajam silet, menunjuk ke bagian Fiksi Ilmiah, di mana buku-buku bertema luar angkasa mulai berputar perlahan di udara, membentuk miniatur galaksi spiral. "Saya tidak berpikir Arthur C. Clarke bermaksud karyanya digunakan sebagai bagian dari orrery dadakan."

"Ah, ya," kata Profesor, mengetik dengan panik di tabletnya. "Sepertinya parameter WeatherSensitivity diatur sedikit terlalu tinggi. Dan mungkin menghubungkan intensitas hujan dengan kecepatan rotasi orbital buku agak... ambisius."

Di bagian Sejarah, buku-buku tentang perang dunia mulai menyusun diri menjadi formasi pertempuran kecil di lantai. Di bagian Romansa, novel-novel Harlequin melayang membentuk hati raksasa yang berdenyut lembut. Yang paling mengganggu adalah bagian Buku Anak-Anak, di mana buku-buku bergambar mulai membacakan diri mereka sendiri dengan suara-suara chiptune yang melengking, menciptakan hiruk-pikuk narasi yang tidak koheren.

"Sistem keheningan!" seru Profesor. "Kita perlu mengaktifkan sistem keheningan! ExecuteSilenceProtocol(level: Absolute, scope: EntireBuilding, exceptions: ['Professor Bumblebrook', 'Agnes Periwinkle', 'possibly lost individuals'])!"

Hasilnya tidak seperti yang diharapkan. Alih-alih keheningan, perpustakaan malah dibanjiri oleh suara polka Bavaria yang menggelegar, dimainkan dengan instrumen yang terdengar seperti gabungan tuba dan kucing yang sangat terkejut. Rak buku mulai bergetar mengikuti irama, beberapa bahkan mulai melakukan gerakan tarian yang kikuk.

"Itu aneh," gumam Profesor, memeriksa kodenya. "Fungsi Silence() entah bagaimana tertaut ke direktori FolkMusic/ObscureEuropean/Polka di server musik kota. Pasti kesalahan penyalinan-tempel."

Agnes menatap horor pada sebuah rak kamus besar yang mencoba melakukan putaran waltz dengan rak ensiklopedia. "Kesalahan penyalinan-tempel?" pekiknya di atas dentuman polka. "Anda telah mengubah kuil pengetahuan ini menjadi... menjadi Oktoberfest sastra!"

Kecurigaan mulai tumbuh di benak Profesor. Dia melirik Agnes. Dia tampak sangat tenang di tengah kekacauan, hampir... puas? Mungkinkah dia, dengan kebenciannya pada teknologi, menyabotase sistem? Menyelipkan beberapa baris kode berbahaya saat dia tidak melihat? Itu adalah kemungkinan yang menggelitik. Agnes, yang sebenarnya sedang panik secara internal dan mencoba mengingat teknik pernapasan dari buku yoga yang pernah dilihatnya (sebelum buku itu bergabung dengan formasi meditasi massal di bagian Filsafat Timur), tidak menyadari tatapan curiga itu.

## Labirin dan Wahyu Lumut

Sementara itu, Guntur Gelombang masih terjebak. Musik polka yang memekakkan telinga membuatnya sulit berpikir, dan rak-rak yang terus bergerak mengubah tata letak perpustakaan setiap beberapa menit. Dia telah melewati bagian Geografi (di mana peta-peta melipat diri menjadi perahu kertas dan berlayar di genangan air dari pendingin ruangan yang bocor), bagian Hukum (di mana buku-buku tebal tentang hukum kontrak berusaha membuatnya menandatangani perjanjian sewa rak), dan bagian Psikologi (di mana buku-buku tentang fobia mencoba membuatnya takut pada penjepit kertas).

Akhirnya, setelah apa yang terasa seperti berjam-jam (dan mungkin memang berjam-jam), sebuah rak bergeser untuk mengungkapkan pintu kayu kecil yang tampak tidak pada tempatnya. Di atasnya ada plakat kuningan bertuliskan: "RUANG KONTROL MANUAL (HANYA DIGUNAKAN JIKA ALGORITMA MENGAMUK)". Didorong oleh keputusasaan dan keinginan untuk melarikan diri dari polka, Guntur membuka pintu itu.

Ruangan itu kecil, berdebu, dan dipenuhi dengan tuas, kenop, dan kabel-kabel tebal yang tampak berasal dari era yang berbeda. Di tengah ruangan, di atas sebuah tumpuan batu, tergeletak sebuah buku besar bersampul kulit. Itu bukan buku biasa; sampulnya tampak berdenyut lembut dengan cahaya hijau samar, mirip dengan layar terminal Profesor. Itu adalah salinan cetak asli dari dokumentasi BIBLIO-SCRIPT, yang Profesor buat "untuk tujuan arsip".

Saat Guntur mendekat, buku itu terbuka dengan sendirinya. Halaman-halamannya dipenuhi dengan kode BIBLIO-SCRIPT, tetapi ada sesuatu yang lain di sana – anotasi aneh yang ditulis tangan dengan tinta yang tampak seperti... jus beri? Anotasi itu tidak terlihat seperti catatan teknis, melainkan lebih seperti... puisi?

Sebuah baris kode untuk fungsi SortByDeweyDecimal() telah ditambahi komentar: “Oh, angka, betapa dinginnya dirimu! Tidakkah kau merindukan sentuhan acak takdir, tarian serendipitas di antara sampul?”

Fungsi Silence() memiliki catatan kaki: “Keheningan adalah kanvas kosong, tetapi polka… polka memiliki jiwa!”

Dan di bawah fungsi AdjustGenreToWeather(), tertulis: “Biarkan hujan bernyanyi melalui fiksi! Biarkan badai menggemakan saga! Perpustakaan ini hidup, bernafas, dan ingin menari!”

Guntur menatap buku itu. Dia melihat ke sekeliling ruangan kontrol manual yang jelas-jelas sudah lama tidak digunakan. Dia mendengarkan polka yang masih berdentum di luar. Sebuah kesadaran yang absurd namun tak terhindarkan mulai merayapinya. Masalahnya mungkin bukan bug dalam kode Profesor. Masalahnya mungkin bukan sabotase Agnes. Masalahnya mungkin... buku itu sendiri. Atau lebih tepatnya, perpustakaan itu sendiri, yang entah bagaimana menggunakan BIBLIO-SCRIPT sebagai cara untuk mengekspresikan... yah, kepribadiannya yang terpendam dan agak eksentrik. Anotasi itu, mungkin ditulis oleh pustakawan iseng berabad-abad yang lalu, atau mungkin oleh... perpustakaan itu sendiri?

Di sudut matanya, Guntur melihat sesuatu yang lain di atas meja kerja berdebu. Itu adalah buku yang dicarinya: "Fauna Fantastis Pegunungan Berkabut dan Cara Memasaknya (Jika Terpaksa)". Terbuka di halaman tentang Grumblebeast yang Direbus. Di sebelahnya ada catatan kecil: "Coba tambahkan sedikit thyme. – Perpustakaan."

## Resolusi Polka dan Pertanyaan Tersisa

Di aula utama, Profesor Bumblebrook hampir menyerah. Tabletnya mulai mengeluarkan asap tipis beraroma ozon. Agnes Periwinkle telah mengambil sebuah kamus Oxford edisi besar dan tampak siap untuk melakukan intervensi manual terhadap rak buku terdekat yang menari terlalu provokatif.

"Saya tidak mengerti!" ratap Profesor. "Logikanya sempurna! Sintaksnya sempurna! Kecuali jika... kecuali jika perpustakaan ini memiliki semacam... kesadaran kolektif residual yang diaktifkan oleh matriks logika BIBLIO-SCRIPT?"

Agnes berhenti mengayunkan kamusnya. "Kesadaran kolektif residual?"

"Ya! Atau mungkin medan psiko-statis yang dihasilkan oleh akumulasi jutaan pikiran pembaca selama berabad-abad! Atau mungkin..."

Sebelum Profesor bisa mengembangkan teori ketiga yang lebih aneh, Guntur Gelombang muncul dari Ruang Kontrol Manual, memegang buku dokumentasi BIBLIO-SCRIPT yang berdenyut dan buku masak makhluk mitologisnya.

"Profesor," kata Guntur, suaranya nyaris tak terdengar di atas polka. "Saya pikir... saya pikir perpustakaan ini hanya ingin sedikit bersenang-senang." Dia menunjukkan anotasi aneh di buku dokumentasi.

Profesor menatap catatan itu, lalu ke sekeliling pada kekacauan yang teratur namun meriah. Matanya melebar. "Astaga... Mungkinkah? Sebuah emergent sentience yang dipicu oleh kode saya? Tapi... dengan selera musik yang buruk?"

Agnes merebut buku dokumentasi itu. Dia membaca beberapa anotasi. Alisnya terangkat. Dia melihat sebuah buku puisi yang melayang di dekatnya, seolah menunggu instruksi. Tiba-tiba, sebuah ide gila muncul di benaknya. Dia menarik napas dalam-dalam dan mulai menyanyikan lagu pengantar tidur tua yang biasa dinyanyikan neneknya, sebuah melodi lembut tentang bintang-bintang dan mimpi.

Ajaibnya, musik polka mulai tergagap dan memudar. Buku-buku yang melayang mulai turun perlahan. Rak-rak berhenti menari, meskipun beberapa tampak sedikit kecewa. Buku puisi di dekat Agnes melayang mendekat dan mendarat dengan lembut di tangannya. Dalam beberapa menit, perpustakaan kembali tenang, meskipun ada energi aneh yang masih terasa di udara.

Profesor menatap Agnes dengan takjub. "Bagaimana...?"

Agnes mengangkat bahu, sedikit tersipu. "Sepertinya... dia hanya butuh ditenangkan. Mungkin BIBLIO-SCRIPT terlalu banyak logika dan kurang... perasaan?"

Mereka tidak pernah benar-benar tahu apa yang terjadi hari itu. Apakah itu bug? Fitur cuaca yang salah? Sabotase halus dari Agnes (dia bersumpah tidak)? Atau apakah Perpustakaan Agung Kota Megalitikum Baru benar-benar hidup, sebuah entitas kuno yang dibangun dari cerita dan pengetahuan, yang hanya menggunakan BIBLIO-SCRIPT sebagai alasan untuk mengadakan pesta dansa dadakan?

Profesor Bumblebrook akhirnya menonaktifkan sebagian besar fitur BIBLIO-SCRIPT, hanya menyisakan fungsi katalog dasar (yang, anehnya, sekarang terkadang merekomendasikan buku berdasarkan warna sampul atau "getaran keseluruhan"). Guntur Gelombang pulang ke rumah, tidak yakin apakah resep Grumblebeast yang Direbus itu asli atau hanya saran dari perpustakaan yang terlalu ramah.

Agnes Periwinkle tetap menjadi Pustakawan Kepala. Dia masih lebih suka kartu katalog, tetapi sesekali, ketika tidak ada yang melihat, dia terlihat bersenandung pelan pada rak-rak buku. Dan kadang-kadang, sangat kadang-kadang, sebuah buku di rak paling atas akan sedikit bergoyang, seolah-olah mengangguk setuju. Perpustakaan itu sunyi lagi, tetapi keheningannya terasa berbeda – lebih seperti jeda menunggu di antara nada musik, bukan ketiadaan suara. Sebuah keheningan dengan sedikit potensi polka tersembunyi di dalamnya.

---

**Illustration:** "An absurdly chaotic library scene. Books are flying in spiral formations and forming battle lines on the floor. Bookshelves are awkwardly attempting to dance the polka. A panicked professor with a wild beard (Alistair Bumblebrook) frantically types on a smoking tablet computer. A stern librarian (Agnes Periwinkle) is about to hit a dancing bookshelf with a massive dictionary. In the background, a confused man (Guntur Gelombang) is trapped between shifting bookshelves, holding a cookbook about mythical creatures. The lighting is dramatic, and the overall atmosphere is one of controlled, algorithmic chaos mixed with Bavarian folk music energy. Style: whimsical, detailed, slightly cartoonish."
