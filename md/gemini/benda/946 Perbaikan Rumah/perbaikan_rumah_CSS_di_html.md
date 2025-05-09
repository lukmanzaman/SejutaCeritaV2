# Properti Tak Terdefinisi Milik Kasmiran

Kasmiran menatap dinding ruang tamunya dengan ekspresi yang biasanya hanya ditemukan pada orang yang baru saja diberitahu bahwa kucing kesayangannya diam-diam telah menulis dan menerbitkan novel laris tentang kesia-siaan kepemilikan kaleng tuna. Dinding itu, yang seharusnya berwarna krem lembut—warna yang dipilihnya dengan susah payah setelah perdebatan internal selama seminggu yang melibatkan lima sampel cat dan konsultasi singkat dengan diagram feng shui yang ia temukan tertempel di bagian bawah kotak sereal lamanya—kini menampilkan gradasi warna yang membingungkan. Warnanya berubah dari hijau lumut di dekat lantai, menjadi semburat merah muda salmon di tengah, dan berakhir dengan warna biru langit cerah di dekat langit-langit. Itu bukan efek *ombre* yang artistik. Itu adalah pemberontakan pigmen.

"Ini pasti masalah *rendering*," sebuah suara nyaring memecah keheningan penuh kebingungan Kasmiran.

Bu Laksmi, tetangga sebelah Kasmiran yang pensiunan guru tata boga dan kini mendedikasikan hidupnya untuk menerapkan prinsip-prinsip Cascading Style Sheets pada setiap aspek kehidupan, berdiri di ambang pintu. Ia memegang laptop kuno berwarna beige dengan stiker "I ❤️ Valid HTML" yang sudah menguning di bagian penutupnya. Matanya yang tajam, terbingkai kacamata bacanya yang melorot di hidung, memindai dinding itu seolah sedang menginspeksi kode sumber yang berantakan.

"Browser dinding Anda," lanjut Bu Laksmi, mendekat sambil mengetuk-ngetuk dinding dengan jari telunjuknya, "jelas gagal menginterpretasikan properti `background-color`. Mungkin ada konflik dengan *stylesheet* bawaan rumah ini. Apakah Anda sudah mencoba membersihkan *cache* temboknya?"

Kasmiran menghela napas. Rumah ini adalah warisan dari Paman Hadi, seorang pria eksentrik yang menghabiskan tahun-tahun terakhirnya mencoba membangun "Arsitektur Adaptif" – sebuah konsep yang, sejauh Kasmiran bisa pahami, melibatkan pemasangan engsel di tempat-tempat yang sangat tidak perlu dan penggunaan kabel data sebagai pengganti tali jemuran. Rumah itu sendiri adalah labirin keanehan arsitektural: sebuah tangga yang berakhir abrupt di dinding bata polos, jendela di kamar mandi yang menghadap langsung ke bagian dalam lemari pakaian di kamar tidur utama, dan sistem pipa yang mengeluarkan suara seperti paus terdampar setiap kali keran dapur dibuka lebih dari seperempat putaran. Memperbaikinya terasa seperti mencoba menambal jaring laba-laba dengan semen.

"Bu Laksmi," kata Kasmiran dengan sabar, "Ini dinding. Dari batu bata dan plester. Saya rasa tidak ada *cache* yang bisa dibersihkan. Mungkin catnya saja yang kualitasnya jelek?"

Bu Laksmi mendengus. "Kualitas cat itu seperti *framework* CSS, Kasmiran. Ada yang bagus, ada yang *bloated*. Tapi masalah mendasarnya selalu pada implementasi *selector*-nya. Coba kita lihat... elemen `div.wall-livingroom` ini... warnanya seharusnya `#F5F5DC`, kan? Beige. Tapi sepertinya ada *inline style* atau mungkin *rule* dengan `!important` yang menimpanya." Ia membuka laptopnya dan mulai mengetik dengan kecepatan mengkhawatirkan. Bunyi ketukan keyboardnya menggema di ruangan yang anehnya terasa semakin miring itu.

"Ngomong-ngomong soal miring," kata Kasmiran, menyadari bahwa ia harus sedikit mencondongkan tubuh ke kiri agar tetap tegak, "Apakah Ibu merasa lantainya agak... tidak horizontal?"

Bu Laksmi berhenti mengetik, mengangkat satu alis. "Ah, itu! Saya sudah menduganya. Itu pasti properti `transform: skewY();` yang diaplikasikan pada elemen `<body>` rumah ini. Mungkin Pamanmu mencoba membuat *layout* yang lebih dinamis. Sangat tidak aksesibel, tentu saja. Bagaimana pengguna kursi roda bisa bernavigasi di sini? Kita perlu menyetel ulang *matrix transform*-nya."

Sebelum Kasmiran bisa bertanya apa itu *matrix transform* dan apakah itu bisa dimakan, Bu Laksmi sudah kembali mengetik, menggumamkan sesuatu tentang `transform-origin: center center;` dan `perspective: none;`. Tiba-tiba, seluruh rumah bergetar hebat. Cangkir teh di meja kopi bergeser beberapa senti, dan lukisan abstrak Paman Hadi (yang terlihat seperti diagram sirkuit yang dilemparkan ke kanvas dari jarak jauh) di dinding seberang bergoyang liar. Getaran berhenti sejenak, lalu lantai terasa *lebih* miring dari sebelumnya.

"Nah, kan!" seru Bu Laksmi penuh kemenangan, meskipun ia sendiri kini harus berpegangan pada kusen pintu agar tidak tergelincir. "Saya yakin *value*-nya salah ketik. Mungkin seharusnya `skewY(5deg)` bukan `-5deg`. Atau mungkin unitnya salah? Apakah rumah ini menggunakan `rem` atau `vw` untuk kemiringannya?"

Kasmiran memijat pelipisnya. Ia hanya ingin dinding berwarna krem dan lantai yang datar. Apakah itu permintaan yang terlalu muluk di alam semesta ini?

## Inspeksi Elemen oleh Ahli Tata Boga

Hari-hari berikutnya tidak membawa perbaikan signifikan. Upaya Kasmiran untuk 'memperbaiki' warna dinding dengan mengecat ulang hanya menghasilkan lapisan warna baru yang entah bagaimana tetap menunjukkan gradasi aneh di bawahnya, seolah cat baru itu memiliki properti `opacity: 0.7;`. Bu Laksmi, sementara itu, semakin tenggelam dalam upayanya 'men-debug' rumah tersebut dengan laptopnya. Ia berkeliaran dari ruangan ke ruangan, menempelkan post-it notes berwarna-warni bertuliskan kode CSS (`#door-main { border: 1px dashed red; /* Needs refactoring */ }`, `.window-bathroom { visibility: hidden; /* Overlaps with wardrobe element */ }`) di berbagai permukaan.

Masalah baru pun muncul. Keran di kamar mandi mulai bocor. Bukan bocor biasa yang menetes ritmis, tapi semburan air kecil yang tidak menentu, kadang deras, kadang berhenti total, seolah memiliki *event listener* yang rusak.

"Ini jelas `overflow: leaky;` pada elemen `pipe.sink-connector`," diagnosis Bu Laksmi tanpa ragu, setelah mengamati keran itu selama lima menit penuh sambil menggigit ujung kacamatanya. "Solusi cepatnya adalah menerapkan `overflow: hidden !important;`. Tapi itu hanya menyembunyikan masalah, tidak memperbaikinya secara fundamental."

Kasmiran, yang sudah mulai putus asa, bertanya, "Jadi... apa solusi fundamentalnya, Bu?"

"Kita perlu me-*refactor* seluruh *plumbing system* ini," jawab Bu Laksmi dengan serius. "Mungkin menggunakan *grid layout* untuk pipa-pipa ini? Atau *flexbox*? Pasti akan lebih responsif terhadap tekanan air."

Kasmiran memutuskan untuk mencoba solusi yang lebih pragmatis. Ia mengambil gulungan selotip ungu neon yang ia temukan di laci meja Paman Hadi – selotip aneh yang sepertinya lebih cocok untuk menghias sepeda BMX tahun 80-an daripada untuk perbaikan rumah. Ia melilitkannya dengan kencang di sekitar sambungan keran yang bocor. Anehnya, bocorannya tidak berhenti. Namun, air yang keluar sekarang berwarna ungu neon terang, menetes dengan pola yang lebih teratur.

"Lihat?" kata Bu Laksmi, menunjuk ke air ungu itu. "Selotipmu itu pasti menambahkan *pseudo-element* `::after` dengan `content: ' '; display: block; background-color: #FF00FF; animation: drip 2s infinite linear;`. Sangat tidak efisien."

Kasmiran hanya bisa menatap tetesan ungu neon itu dengan nanar. Setidaknya sekarang bocorannya terlihat... artistik?

## Konflik Selector di Pipa Kamar Mandi

Keanehan tidak berhenti di situ. Suatu pagi, saat Kasmiran mencoba menyeduh kopi, ia menemukan bahwa air dari keran dapur terasa sedikit... berbusa. Dan berbau seperti sabun lemon. Investigasi lebih lanjut (yang melibatkan penelusuran pipa di bawah bak cuci piring dengan senter dan banyak umpatan) mengungkapkan bahwa entah bagaimana, pipa air bersih telah terhubung dengan pipa pembuangan mesin cuci.

Bu Laksmi, ketika dipanggil, langsung menyalahkan "konflik *selector specificity*".

"Pipa air bersih mungkin memiliki *class* `.water.clean`," jelasnya sambil membuat diagram di udara dengan jari-jarinya. "Sementara pipa pembuangan mesin cuci punya ID `#drain-washer-output`. Jelas, ID memiliki *specificity* yang lebih tinggi daripada kombinasi dua *class*. Akibatnya, *style* (dalam hal ini, aliran air sabun) dari `#drain-washer-output` menimpa *style* dari `.water.clean`. Kita perlu meningkatkan *specificity selector* pipa air bersih. Mungkin dengan menambahkan atribut *selector*? Seperti `pipe[type='potable'].water.clean`?"

"Atau," sela sebuah suara monoton yang dalam dari arah pintu belakang, "Mungkin tukang sebelumnya menggunakan sambungan T yang salah ukuran dan sedikit lem super."

Itu adalah Pak Tugiman, tukang bangunan panggilan yang Kasmiran akhirnya berhasil hubungi setelah nomor teleponnya ditemukan tertulis di balik kalender bergambar kucing bermain piano. Pak Tugiman adalah seorang pria kurus dengan kumis melintang dan tatapan mata yang seolah sedang merenungkan misteri lubang hitam saat diminta memperbaiki talang air. Ia membawa tas perkakas yang tampak lebih tua darinya, dan selalu berbicara dengan nada filosofis yang membingungkan.

Pak Tugiman mendekati area bawah bak cuci, mengamati kekacauan pipa dengan seksama. Ia mengeluarkan sebuah kunci inggris besar yang gagangnya dibungkus dengan apa yang tampak seperti perban. "Entropi," gumamnya. "Kecenderungan alami sistem menuju ketidakteraturan. Pipa-pipa ini adalah metafora kosmik."

"Bukan entropi, Pak Tugiman," sela Bu Laksmi tidak sabar. "Ini masalah *cascading order* dan *specificity*! Kalau saja Paman Hadi menggunakan metodologi BEM (Block, Element, Modifier) dalam penamaan pipa-pipanya..."

Pak Tugiman mengabaikannya. Ia dengan hati-hati menyentuh sambungan pipa yang bermasalah. "Dualitas," katanya lagi. "Air bersih dan air kotor. Yin dan Yang dalam bentuk PVC. Pertanyaannya bukanlah bagaimana memisahkannya, tapi bagaimana menerima kesatuan fundamental mereka."

Kasmiran mengerang. "Pak Tugiman, bisakah Anda... memisahkannya saja? Saya agak keberatan minum air rasa deterjen."

Pak Tugiman menghela napas panjang, seolah Kasmiran baru saja meminta penjelasan tentang teori string. "Baiklah," katanya. "Tapi ingat, setiap tindakan perbaikan hanyalah penundaan sementara terhadap ketidakteraturan yang tak terhindarkan." Ia mulai membongkar sambungan pipa dengan gerakan lambat dan penuh perenungan.

## Gravitasi dan Krisis Paruh Bayanya

Sementara Pak Tugiman berjibaku dengan dualitas pipa di dapur, masalah lantai miring di ruang tamu semakin parah. Kemiringannya kini begitu curam sehingga Kasmiran harus memasang pegangan tangan di sepanjang dinding hanya untuk berjalan dari sofa ke pintu depan. Furnitur harus diikat ke kait di dinding agar tidak meluncur ke satu sisi ruangan. Kucing Kasmiran, seekor makhluk belang tiga bernama Semikolon (karena kebiasaannya muncul di akhir kalimat pembicaraan, tepat sebelum jeda yang canggung), kini lebih suka berjalan di dinding daripada di lantai.

Bu Laksmi masih bersikeras bahwa ini adalah masalah `transform: skewY();`. Ia bahkan mencoba 'meng-override' properti tersebut dengan menempelkan selembar kertas besar bertuliskan `body { transform: none !important; }` di tengah lantai menggunakan selotip ungu neon Kasmiran. Hasilnya nihil, kecuali lantai itu sekarang memiliki dekorasi ungu yang sangat mencolok.

Pak Tugiman, setelah berhasil (dengan enggan) memisahkan air bersih dari air sabun, datang untuk mengamati fenomena lantai miring. Ia berdiri di tengah ruangan, memejamkan mata, dan bergoyang perlahan mengikuti kemiringan.

"Hmm," gumamnya setelah beberapa saat. "Menarik. Saya rasa ini bukan masalah properti CSS, Bu Laksmi."

"Tidak mungkin!" bantah Bu Laksmi. "Semua masalah tata letak visual pada dasarnya adalah CSS!"

"Mungkin," kata Pak Tugiman, membuka matanya. Tatapannya tertuju pada sudut ruangan, tempat retakan halus mulai muncul di pertemuan dinding dan lantai. "Tapi mungkin juga gravitasi sedang mengalami semacam krisis paruh baya di properti ini. Atau, kemungkinan yang lebih membosankan, salah satu tiang fondasi rumah ini amblas ke dalam sesuatu yang lunak di bawah sana."

Ia berjalan ke sudut, berjongkok, dan mengetuk-ngetuk lantai dengan buku jarinya. "Ada kekosongan di bawah sini," katanya. "Mungkin sumur tua? Atau portal ke dimensi lain tempat konsep 'datar' dianggap ofensif?"

Kasmiran menelan ludah. Sumur tua? Itu menjelaskan mengapa Paman Hadi selalu bersikeras menanam pohon pisang di sudut ruang tamu itu.

## Debugging dengan Selotip Neon

Kekacauan mencapai puncaknya pada suatu malam badai. Hujan deras mengguyur atap, petir menyambar di kejauhan, dan di dalam rumah Kasmiran, sistem kelistrikan memutuskan untuk ikut serta dalam drama kosmik tersebut. Lampu-lampu mulai berkedip-kedip dengan pola yang tidak menentu, seperti efek strobo di diskotik yang sangat buruk. Kadang semua lampu menyala terang benderang selama sepersekian detik, lalu mati total, lalu hanya lampu kamar mandi yang menyala redup, diikuti oleh lampu dapur yang berkedip cepat tiga kali.

"Ya Tuhan!" seru Bu Laksmi, laptopnya menyala terang di tengah kegelapan yang berkedip-kedip. "Ini jelas konflik `z-index` antara sirkuit fase dan netral! Atau mungkin *animation timing function*-nya disetel ke `steps()` yang salah! Kasmiran, cepat, di mana panel sekringmu? Kita perlu menambahkan `position: relative;` pada sirkuit utama!"

Kasmiran, yang sudah mencapai batas kesabarannya dan kini hanya ingin kegelapan total yang damai, tersandung menuju panel sekring tua di lorong belakang. Panel itu sendiri adalah karya seni Paman Hadi: sekring-sekring keramik kuno bercampur dengan pemutus sirkuit modern, semuanya dihubungkan oleh jaringan kabel berwarna-warni yang tampak seperti usus robot pelangi.

"Saya tidak tahu yang mana sirkuit utama, Bu!" teriak Kasmiran di tengah kedipan lampu yang menyilaukan. "Semuanya terlihat seperti spaghetti listrik!"

Pak Tugiman muncul di sampingnya, membawa senter yang cahayanya redup dan berkedip-kedip simpatik dengan lampu rumah. "Kekacauan adalah tatanan yang belum kita pahami," ujarnya tenang. "Mungkin sistem ini tidak rusak. Mungkin ia hanya mencoba berkomunikasi dalam bahasa biner kedipan."

"Saya tidak peduli bahasanya apa, saya hanya ingin berhenti!" raung Kasmiran. Dalam keputusasaan dan kegelapan yang diselingi kilatan cahaya, matanya tertuju pada gulungan selotip ungu neon yang tergeletak di atas panel sekring – ia lupa membawanya kembali setelah 'memperbaiki' keran. Tanpa pikir panjang, didorong oleh insting primitif untuk 'membungkus' masalah, Kasmiran menarik selotip itu dan mulai melilitkannya secara acak di sekitar kumpulan kabel paling tebal dan paling berantakan di tengah panel. Ia membungkusnya berulang kali, hingga gumpalan kabel itu kini terbungkus rapat dalam kepompong ungu neon yang bersinar redup.

Dan kemudian, keajaiban (atau setidaknya, sesuatu yang sangat aneh) terjadi.

Kedipan liar berhenti. Lampu-lampu tidak mati total, tetapi juga tidak kembali normal. Sebaliknya, semua lampu di rumah kini memancarkan cahaya ungu lembut yang stabil, mirip dengan warna selotip itu sendiri. Ruangan-ruangan diselimuti suasana klub malam yang tenang atau mungkin interior pesawat ruang angkasa murahan.

Bu Laksmi ternganga. "Luar biasa! `!important` pada selotip ungu itu berhasil meng-override semua *inline style* dan konflik `z-index` lainnya! Kasmiran, Anda secara tidak sengaja telah menerapkan solusi CSS global yang paling elegan!"

Pak Tugiman mengangguk perlahan. "Atau," katanya, "Selotip itu memiliki sifat isolasi dielektrik yang aneh pada frekuensi kedipan spesifik ini. Atau mungkin warnanya menenangkan medan elektromagnetik yang gelisah. Siapa yang tahu?"

Kasmiran hanya bisa menatap tangannya yang sedikit lengket oleh lem selotip. Ia tidak tahu apa yang baru saja ia lakukan, tapi setidaknya rumahnya tidak lagi mencoba memberinya serangan epilepsi. Cahaya ungu itu... sebenarnya cukup menenangkan.

## Ketika !Important Benar-Benar Penting

Dengan masalah listrik yang secara aneh 'stabil' dan lantai yang masih miring, Kasmiran mulai berpikir mungkin ia harus belajar menerima keunikan properti warisannya ini. Perbaikan konvensional sepertinya hanya memicu lebih banyak masalah absurd.

Namun, masih ada satu misteri: lantai miring dan dugaan Pak Tugiman tentang sesuatu di bawahnya. Sementara Bu Laksmi sibuk mendokumentasikan 'solusi selotip ungu' di blog CSS-nya ("Studi Kasus: Menggunakan Properti Visual untuk Menstabilkan Konflik Elektrikal DOM Rumah"), Kasmiran dan Pak Tugiman memutuskan untuk menyelidiki sudut ruang tamu yang mencurigakan itu.

Mereka menyingkirkan pohon pisang dalam pot (yang daunnya tampak sedikit layu karena kemiringan yang konstan) dan mulai memeriksa lantai kayu di bawahnya. Ada beberapa papan yang terlihat sedikit longgar.

"Perlahan," kata Pak Tugiman, berlutut. "Kita tidak ingin mengganggu keseimbangan kosmik... atau membangunkan apa pun yang tidur di bawah sana."

Dengan hati-hati, mereka berhasil mencungkil beberapa papan lantai. Di bawahnya bukan tanah solid, melainkan kegelapan. Dan bau tanah lembab yang samar.

"Sebuah rongga," bisik Pak Tugiman. "Seperti yang kuduga."

Saat itulah sesuatu yang tidak terduga terjadi. Lampu sorot kecil yang mereka gunakan untuk penerangan, yang kabelnya tersangkut kaki Kasmiran, tiba-tiba jatuh. Lampu itu tidak pecah, tetapi mendarat dengan posisi aneh, sinarnya kini menyorot ke dinding seberang – tepat ke arah sebuah benda yang selama ini dianggap Kasmiran sebagai hiasan dinding eksotis.

## Manual Sansekerta dan Cahaya Kebetulan

Benda itu adalah sebuah plakat kayu tebal berukir rumit, warisan lain dari Paman Hadi. Pamannya pernah berkata itu adalah "manual pengguna rumah" yang ditulis dalam "bahasa arsitektur kuno". Kasmiran selalu menganggapnya lelucon. Tulisannya tampak seperti campuran huruf Sansekerta dan simbol-simbol aneh yang tidak bisa ia mengerti.

Namun, cahaya dari lampu sorot yang jatuh itu tidak menyinari tulisannya. Cahayanya jatuh pada pola ukiran geometris yang rumit di *bingkai* plakat kayu itu. Dan karena sudut jatuhnya cahaya yang kebetulan sempurna, pola ukiran itu memproyeksikan bayangan yang jelas ke dinding putih di seberangnya.

Bayangan itu bukan sekadar pola acak. Itu adalah diagram sederhana. Sebuah denah kecil dari sudut ruangan tempat mereka berada, dengan sebuah tanda panah menunjuk ke panel dinding tertentu di dekat lantai, disertai simbol yang tampak seperti tombol reset.

"Luar biasa," gumam Pak Tugiman, matanya melebar sedikit – sebuah ekspresi emosi yang langka baginya. "Petunjuknya tersembunyi di depan mata selama ini. Dalam bentuk bayangan yang hanya muncul pada sudut pencahayaan yang tepat."

Bu Laksmi, yang mendengar keributan itu, datang tergopoh-gopoh. "Apa ini? *Easter egg* dalam *source code* rumah? Pamanmu benar-benar..."

Kasmiran, mengikuti diagram bayangan itu, mendekati panel dinding yang ditunjuk. Panel itu memang terasa sedikit longgar. Dengan sedikit usaha, ia berhasil membukanya. Di baliknya, tertanam di dinding bata, ada sebuah tuas logam besar berkarat dengan label tulisan tangan Paman Hadi yang hampir pudar: "PENYEIMBANG STRUKTURAL HIDROLIK (JANGAN DITARIK KECUALI GRAVITASI NGAMBEK)".

"Penyeimbang struktural hidrolik?" ulang Kasmiran, bingung.

Pak Tugiman memeriksa mekanisme di balik tuas itu. "Sepertinya Pamanmu mengantisipasi masalah amblasnya fondasi ini. Dia memasang sistem dongkrak hidrolik darurat, terintegrasi langsung ke struktur rumah."

"Jadi," kata Kasmiran perlahan, "Selama ini, solusinya bukan CSS atau penerimaan filosofis terhadap ketidakteraturan..."

"...tapi sebuah tuas besar berkarat yang tersembunyi di balik panel longgar, yang petunjuknya ada di bayangan bingkai manual Sansekerta?" Bu Laksmi menyelesaikan kalimatnya, tampak sedikit kecewa karena solusinya begitu... mekanis.

"Terkadang," kata Pak Tugiman sambil meraih tuas itu, "Solusi paling elegan adalah yang paling sederhana. Atau yang paling tidak terduga."

Dengan tarikan kuat yang diiringi bunyi derit logam dan desisan hidrolik, Pak Tugiman menarik tuas itu ke bawah. Terdengar bunyi gemuruh pelan dari bawah lantai. Perlahan, sangat perlahan, lantai ruang tamu mulai bergerak. Kemiringannya berkurang. Furnitur yang tidak diikat mulai bergeser kembali ke posisi yang lebih normal. Semikolon si kucing melompat turun dari dinding dengan ekspresi bingung.

Dalam beberapa menit, lantai itu kembali datar. Sempurna datar.

## Keseimbangan Gaya yang Miring

Rumah Kasmiran tidak pernah benar-benar 'normal'. Lantainya memang sudah datar, tetapi dinding ruang tamunya masih menampilkan gradasi warna psikedelik di bawah lapisan cat krem yang baru. Keran kamar mandi tidak lagi bocor air ungu neon setelah Pak Tugiman mengganti beberapa bagian internalnya dengan "komponen yang lebih selaras dengan aliran kosmik air", tetapi air dari keran dapur terkadang masih memiliki sedikit aroma lemon yang samar pada hari Selasa ketiga setiap bulan.

Dan lampu-lampu di seluruh rumah? Mereka tetap memancarkan cahaya ungu lembut yang stabil itu. Kasmiran mencoba melepas selotip ungu dari panel sekring, tetapi begitu selotip itu dilepas, lampu-lampu kembali berkedip-kedip liar seperti sebelumnya. Akhirnya, ia menyerah dan memasangnya kembali. Rumahnya kini secara permanen diterangi cahaya ungu. Anehnya, ia mulai menyukainya. Memberi suasana tersendiri.

Bu Laksmi mengklaim kemenangan total. "Lihat? Kombinasi *override* `!important` pada listrik dan penyesuaian properti `transform` fundamental pada elemen `<body>` rumah telah berhasil menstabilkan keseluruhan *layout*!" Ia bahkan menulis makalah tentang hal itu untuk konferensi web lokal (yang ditolak dengan sopan karena dianggap "terlalu metaforis").

Pak Tugiman, setelah menerima bayarannya (yang ia minta dalam bentuk tiga buah kelapa tua dan sebuah buku puisi Sufi), hanya berkomentar, "Rumah ini telah menemukan keseimbangan barunya. Sebuah harmoni antara niat arsitek, hukum fisika yang fleksibel, dan solusi darurat yang penuh warna."

Kasmiran sendiri akhirnya merasa damai dengan rumahnya. Ia belajar hidup dengan dinding yang berubah warna, sesekali menikmati air soda lemon dari keran dapur, dan menganggap cahaya ungu sebagai fitur unik. Ia bahkan berhenti mencoba menjualnya. Rumah itu mungkin memiliki 'properti tak terdefinisi' dan 'sintaks error' di mana-mana, tetapi entah bagaimana, itu terasa seperti rumah. Rumahnya yang miring, berwarna aneh, diterangi cahaya ungu, tapi datar dan miliknya. Dan setidaknya, tidak ada lagi yang mencoba menerapkan CSS padanya. Untuk saat ini.

---
**Illustration:** "An interior scene of a bizarrely lit house. The living room floor is noticeably tilted, furniture is haphazardly secured with ropes to wall hooks. The walls display a strange, shifting gradient of colors (moss green near the floor, salmon pink in the middle, sky blue near the ceiling) despite looking recently painted cream. A middle-aged man (Kasmiran) looks exasperated. An elderly woman (Bu Laksmi) excitedly points her ancient laptop at a dripping faucet from which bright neon purple water is coming out. A thin, philosophical-looking handyman (Pak Tugiman) calmly observes the tilted floor while holding a spirit level filled with bubbling soda water. The entire scene is bathed in a steady, soft purple glow emanating from the ceiling lights. A cat walks casually along one of the tilted walls. A large wooden plaque with Sanskrit-like carvings hangs prominently, casting an unnoticed, intricate shadow diagram on the opposite wall."