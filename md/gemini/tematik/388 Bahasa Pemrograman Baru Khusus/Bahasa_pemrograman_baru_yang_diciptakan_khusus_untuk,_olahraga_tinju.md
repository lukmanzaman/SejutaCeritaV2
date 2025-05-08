# Ketika Algoritma Memutuskan Pemenang Ronde

## Kelahiran Sebuah Kegilaan Terkomputasi

Di sudut kota yang terkenal karena dua hal yang sama sekali tidak berhubungan – pabrik saus kacang legendaris dan tingkat kelembaban udara yang secara konsisten membuat rambut keriting menjadi sebuah pernyataan gaya hidup – terdapat sebuah laboratorium yang lebih mirip gudang barang bekas pecinta gulat daripada pusat inovasi teknologi. Di sinilah Profesor Algor "Algo" Ritmus, seorang pria dengan kacamata setebal dasar botol soda dan antusiasme terhadap algoritma yang hanya bisa disaingi oleh kecintaannya pada teh melati basi, memulai proyek paling ambisiusnya: JabberCode.

Algo bukanlah programmer biasa. Setelah bertahun-tahun berkutat dengan keanggunan Python dan kekakuan C++, ia merasa bosan. Dunia membutuhkan sesuatu yang lebih... kinetik. Sesuatu yang bisa merasakan sakitnya segmentation fault secara harfiah. Dan entah bagaimana, dalam momen pencerahan yang mungkin dipicu oleh terlalu banyak kafein dan dokumenter tinju larut malam, ia memutuskan bahwa olahraga adu jotos adalah kanvas sempurna untuk bahasa pemrograman berikutnya.

Tentu saja, Algo tidak tahu apa-apa tentang tinju, selain fakta bahwa orang-orang cenderung saling memukul sampai salah satunya memutuskan untuk beristirahat sejenak di kanvas. Di sinilah Samsul "The Syntax Smasher" Slamet masuk. Mantan juara tinju kelas bulu yang pensiun dini setelah insiden kontroversial melibatkan seekor marmut dan sepasang sarung tinju yang dimodifikasi secara ilegal (cerita untuk lain waktu), Samsul kini menjalankan sasana tinju kecil yang lebih sering dikunjungi oleh kucing liar daripada calon petinju.

Pertemuan mereka adalah sebuah kebetulan kosmik yang hanya mungkin terjadi di kota dengan pabrik saus kacang dan masalah rambut keriting. Algo, saat mencoba mengkalibrasi sensor gerak untuk proyek sampingannya (robot penyiram tanaman otomatis yang terlalu agresif), secara tidak sengaja membuat prototipe tersebut meninju jendela sasana Samsul. Alih-alih marah, Samsul justru terkesan dengan "kekuatan pukulan mekanis" itu. Diskusi pun dimulai, awalnya tentang ganti rugi jendela, lalu beralih ke efisiensi gerakan kaki, dan akhirnya, entah bagaimana, mendarat pada ide gila Algo.

"Jadi," kata Samsul, menggaruk kepalanya yang botak licin, "Anda ingin membuat... komputer... bertinju?"

"Tidak, tidak, lebih elegan dari itu!" seru Algo, matanya berbinar di balik lensa tebalnya. "Saya ingin menciptakan bahasa pemrograman yang merepresentasikan tinju. Sintaksnya akan menjadi gerakan, variabelnya adalah stamina dan kekuatan, dan bug-nya... yah, bug-nya mungkin akan terasa sakit."

Samsul, yang konsep pemrograman terjauhnya adalah mengatur urutan lagu di ponsel jadulnya, mengerutkan kening. "Kedengarannya rumit. Kenapa tidak pukul saja orangnya?"

"Ah, tapi di mana seninya? Di mana efisiensinya?" balas Algo. "Bayangkan sebuah dunia di mana strategi ronde ditentukan oleh algoritma yang dioptimalkan, di mana setiap jab, hook, dan uppercut adalah eksekusi fungsi yang presisi! Kita bisa menghilangkan elemen... ketidakteraturan manusia."

Samsul masih belum sepenuhnya yakin, tetapi prospek melakukan sesuatu yang baru (dan mungkin sedikit aneh) lebih menarik daripada menghabiskan sisa harinya mengusir kucing dari ring tinju. Plus, Algo menawarkan bayaran yang lumayan dan pasokan teh melati basi tak terbatas. Jadilah kemitraan yang paling tidak mungkin dalam sejarah komputasi dan olahraga kontak fisik terbentuk. Laboratorium Algo yang tadinya hanya berisi tumpukan motherboard dan kabel kusut, kini juga dihiasi samsak tinju, sarung tangan usang, dan poster-poster petinju legendaris yang tampak kebingungan dengan lingkungan barunya.

## Menulis Kode dengan Sarung Tinju

Pengembangan JabberCode adalah proses yang sama membingungkannya dengan mencoba menjelaskan teori relativitas kepada seekor ikan mas. Algo akan duduk di depan komputernya, mengetik dengan kecepatan panik, sementara Samsul mendemonstrasikan gerakan di sebelahnya.

"Oke, Samsul, tunjukkan lagi gerakan menghindar itu," pinta Algo, jarinya melayang di atas keyboard.

Samsul melakukan gerakan bob and weave yang lincah. "Seperti ini, Prof. Goyang ke kiri, rendahkan badan, geser ke kanan. Hindari pukulan lurus, cari celah."

Algo mengetik: FUNCTION BobAndWeave (incoming_punch_type) { IF incoming_punch_type == 'StraightPunch' THEN { duck_level = LOW; lateral_movement = calculateOptimalShift(target='opponent_blind_spot'); EXECUTE; } ELSE { initiateRandomEvasiveManeuver(aggression_level='mild'); // TODO: Refactor this later, seems inefficient } RETURN evasive_success_probability; }

"Bagaimana dengan pukulan hook?" tanya Algo beberapa jam kemudian, matanya merah karena menatap layar.

Samsul melepaskan pukulan hook kiri yang cepat ke udara. "Ayunkan lengan membentuk kait, putar pinggul, targetnya rahang atau rusuk. Cepat dan kuat."

Algo bergumam sambil mengetik: DEFINE HookPunch (target_zone, power_percentage = 90) { VALIDATE target_zone IN ['jaw', 'ribs', 'opponent_ego']; // Ego hit requires special psychological module SET arm_trajectory = ARC_PATH; SET hip_rotation = MAX_TORQUE; synchronizedFootworkAdjustment(); // Critical timing here! TRANSMIT Force(power_percentage); HANDLE RecoilEffect(); // Avoid self-punching bug #FFS451 }

Proses debugging adalah bagian yang paling... menarik. Mereka menggunakan robot sparring tua yang ditemukan Algo di tempat barang rongsokan, dijuluki 'Rusty Knuckles'. Rusty pada dasarnya adalah manekin logam dengan lengan pegas dan sensor tekanan seadanya. Algo akan mengunggah kode JabberCode ke chip kontrol Rusty, dan Samsul akan bertugas sebagai lawan latihnya.

Sesi debugging pertama adalah bencana komedik. Perintah executeJab() membuat lengan Rusty melesat lurus ke depan, tetapi lupa berhenti, menabrak dinding laboratorium dengan bunyi 'KLANG!' yang memekakkan telinga. Perintah footworkShuffle() malah membuat Rusty berputar-putar di tempat seperti penari balet yang kebingungan.

"Ada bug di logika pertahananmu, Samsul!" teriak Algo, menghindari lengan Rusty yang berayun liar setelah perintah Uppercut salah diinterpretasikan sebagai 'lakukan gerakan helikopter'.

"Logika saya benar! Kodemu yang tidak bisa menangani tekanan ronde!" balas Samsul, melompat mundur saat Rusty tiba-tiba melakukan gerakan membungkuk hormat ala Jepang – hasil dari kesalahan ketik pada fungsi Block.

Salah satu fitur yang ditambahkan Algo, lebih karena iseng daripada kebutuhan strategis, adalah fungsi autoTaunt(). "Ini untuk menambah bumbu, Samsul! Sedikit perang psikologis," jelas Algo. "Kita bisa set frekuensi dan intensitasnya."

Samsul skeptis. "Di ring, ejekan itu harus datang dari hati, Prof. Bukan dari algoritma."

"Ah, tapi algoritma bisa menganalisis kelemahan psikologis lawan! Bayangkan mengejek kecepatan lawan tepat saat dia mulai lelah!" Algo mengetik FUNCTION autoTaunt(frequency='rare', intensity='mild', target='opponent_general_demeanor') { ... } dan memasang speaker kecil di kepala Rusty. Fitur ini, saat diuji, hanya mengeluarkan suara statis atau kadang-kadang, "Gerakanmu... kurang optimal." Samsul menganggapnya tidak berbahaya, hanya sedikit aneh. Detail kecil yang terlupakan di tengah kekacauan kode lainnya.

## Debut Publik yang Membingungkan

Berita tentang proyek aneh Algo dan Samsul entah bagaimana sampai ke telinga Budi Blink, seorang reporter olahraga lokal yang lebih terkenal karena gaya rambutnya yang selalu berubah warna daripada akurasi laporannya. Budi, yang indra jurnalistiknya selalu bergetar hebat jika mencium bau keanehan (atau saus kacang gratis), segera meluncur ke laboratorium.

Liputan Budi tentang uji coba Rusty Knuckles adalah mahakarya jurnalisme absurd. "Pemirsa," katanya dengan antusias ke kamera, mikrofon dihiasi stiker neon berbentuk petir, "Saya sedang menyaksikan revolusi! Di depan saya, Profesor Ritmus yang jenius dan legenda tinju Samsul Slamet telah menjinakkan kekuatan petir komputasi dan memasukkannya ke dalam... yah, ke dalam tumpukan logam ini!"

Kamera menyorot Rusty yang saat itu sedang terjebak dalam loop tak terbatas, menggerakkan lengan kirinya maju mundur seperti metronom rusak.

"Lihatlah presisi itu! Setiap gerakan dikendalikan oleh apa yang Profesor sebut sebagai... 'Jampi-Jampi Kode'?" Budi salah dengar 'JabberCode'. "Ini adalah perpaduan sempurna antara kekuatan otot dan kekuatan... eh... byte? Robot ini, yang tampaknya ditenagai oleh semangat juang digital murni, siap mengguncang dunia tinju!"

Di belakang kamera, Algo mencoba memberi isyarat bahwa robot itu sebenarnya sedang mengalami crash, sementara Samsul hanya bisa menepuk dahi. Artikel Budi keesokan harinya, berjudul "ROBOT TINJU BERTENAGA JIN DIGITAL SIAP REBUT GELAR DUNIA?", menjadi viral lokal, sebagian besar karena kebingungan massal yang ditimbulkannya.

Namun, publisitas (meskipun keliru) menarik perhatian Tuan Glitz Glamourov, seorang promotor tinju dengan selera fesyen yang membuatnya tampak seperti persilangan antara pesulap disko dan burung beo eksotis. Tuan Glitz tidak peduli tentang teknologi; ia peduli tentang kehebohan dan tiket yang terjual.

"Profesor! Samsul!" seru Tuan Glitz saat menerobos masuk ke lab, jubah berbulu ungunya menyapu lantai. "Saya dengar Anda punya... petinju sirkuit?"

"Bahasa pemrograman," koreksi Algo.

"Robot yang bisa berkelahi?" tanya Tuan Glitz, mengabaikan Algo.

"Semacam," jawab Samsul hati-hati.

"Fantastis! Saya punya ide brilian! Pertandingan eksibisi! Manusia versus Mesin! Dipandu oleh... eh... sihir komputer Anda! Judulnya: 'Kepalan Baja Melawan Kode Keras'! Bagaimana?" Tuan Glitz sudah membayangkan lampu sorot dan headline koran.

Algo ragu. "JabberCode belum stabil. Masih banyak bug."

"Bug? Itu bumbu kehidupan, Profesor! Penonton suka kejutan!" Tuan Glitz menepuk punggung Algo begitu keras hingga kacamatanya hampir lepas. "Saya sudah punya petinjunya. Didit Dynamo. Agak lamban di atas ring, tapi sangat patuh. Dia akan sempurna untuk dikendalikan kode Anda! Dan lawannya? Kita pakai robot Anda, si... Karatan itu!"

Samsul dan Algo saling pandang. Ini gila. Ini tidak akan berhasil. Tapi tawaran Tuan Glitz, yang melibatkan jumlah nol yang membuat mata Algo berputar dan janji renovasi sasana untuk Samsul, terlalu menggiurkan untuk ditolak.

## Malam Pertarungan Algoritma

Arena malam itu adalah sebuah tontonan surealis. Penonton yang datang lebih karena penasaran daripada minat tinju sungguhan, disuguhi pertunjukan laser yang menyilaukan dan musik tekno yang menggelegar. Tuan Glitz, dengan setelan emas berkilauan, mondar-mandir di tepi ring, memberikan wawancara dadakan kepada Budi Blink, yang rambutnya malam itu berwarna biru elektrik.

Di sudut biru, Didit "The Dazed" Dynamo tampak gugup. Di kepalanya terpasang headset aneh yang terhubung ke laptop yang dioperasikan Algo di pinggir ring. Headset itu akan membisikkan perintah JabberCode langsung ke telinganya. "Oke, Didit," kata Algo lewat interkom, "Ingat, ikuti perintahnya. IF distance < CLOSE_RANGE AND opponent_guard == LOW THEN executeBodyBlow(target='liver'); Mengerti?"

Didit mengangguk kosong. "Eh... jadi pukul perut kalau dia lengah?"

"Secara esensial, ya," desah Algo.

Di sudut merah, Rusty Knuckles (yang telah dipoles hingga berkilau dan diberi nama panggung 'The Silicon Cyclone') berdiri diam, menunggu program pertandingannya dieksekusi oleh asisten Algo yang sama gugupnya. Samsul berdiri di sudut Didit, lebih sebagai dukungan moral daripada pelatih teknis. "Ingat, Dit," bisik Samsul, "Kalau komputernya ngaco, pakai instingmu. Pukul apa saja yang bergerak."

Ronde pertama dimulai. Awalnya, semuanya berjalan... aneh tapi sesuai rencana. Didit bergerak kaku, mengikuti perintah audio yang hanya bisa didengarnya. Jab(). ShuffleLeft(). BlockHigh(). Gerakannya terlihat mekanis, tidak alami. Rusty Knuckles merespons dengan gerakan yang sama terprogramnya. Penonton terdiam, bingung apakah ini tinju atau pertunjukan boneka teknologi tinggi.

Komentator, seorang mantan petinju yang tampak sama bingungnya, mencoba menjelaskan. "Luar biasa, pemirsa! Kita saksikan Didit Dynamo mengeksekusi... eh... 'Prosedur Pukulan Lurus'! Dan dibalas oleh Silicon Cyclone dengan... 'Algoritma Menghindar Optimal'!"

Memasuki ronde ketiga, kekacauan mulai terjadi. Terjadi latency pada koneksi Didit. Perintah Duck() datang sepersekian detik terlambat, membuatnya menerima pukulan ringan di kepala. Kode Rusty Knuckles, yang seharusnya lebih stabil, tiba-tiba mengalami glitch. Alih-alih melepaskan hook kanan, Rusty mulai melakukan gerakan yang mirip... tarian salsa?

"Apa itu?" seru komentator. "Sebuah strategi baru? Goyang Pinggul Mematikan?"

Algo panik di depan laptopnya. "Kenapa dia menari salsa? Tidak ada fungsi salsa di JabberCode!"

Ternyata, saat membersihkan kode, asisten Algo secara tidak sengaja menghapus tanda kurung kurawal penutup di fungsi DefensiveStance(), menyebabkannya secara tidak sengaja memanggil sebagian kode dari proyek sampingan Algo yang lain: simulator dansa Latin otomatis.

Pertandingan berubah menjadi komedi slapstick. Didit mencoba mengikuti perintah yang semakin tidak sinkron (Uppercut() saat lawan sudah mundur, Clinch() saat tidak ada siapa-siapa di dekatnya), sementara Rusty bergantian antara meninju dan menari dengan antusiasme yang mengkhawatirkan.

Memasuki ronde terakhir, kedua petarung (manusia dan mesin) tampak kelelahan dan bingung. Skor tidak jelas. Tuan Glitz terlihat cemas. Lalu, terjadilah momen yang akan dikenang dalam sejarah absurditas olahraga.

Didit, terdesak di sudut, menerima perintah executeDesperationMove(). Tapi bersamaan dengan itu, karena lonjakan data atau mungkin hanya nasib buruk kosmik, fungsi autoTaunt() yang terlupakan itu aktif. Bukan pada intensitas 'mild' seperti yang diprogram Algo, tapi pada level 'maksimum' karena overflow variabel. Dan targetnya bukan lagi 'opponent_general_demeanor', tapi entah bagaimana terhubung ke database acak yang pernah diunduh Algo saat mencari... resep kue.

Speaker di headset Didit, yang seharusnya membisikkan instruksi, malah menyalak dengan suara sintesis yang cempreng: **"RESEP KUE LAPIS LEGIT NENEK BUYUTMU KURANG MENTEGA DAN TERLALU BANYAK KAYU MANIS! PANTAS SAJA KERAS SEPERTI BATA!"**

Keheningan melanda arena.

Rusty Knuckles, yang program AI-nya ternyata memiliki modul analisis data pribadi yang sangat canggih (dan tampaknya memiliki akses ke silsilah pembuatnya yang kebetulan nenek buyutnya terkenal dengan resep kue lapisnya), berhenti total. Lampu sensornya berkedip merah. Ia mengeluarkan suara dengungan rendah yang terdengar seperti prosesor yang bekerja terlalu keras mencoba memproses penghinaan kuliner tersebut.

Didit, sama bingungnya dengan orang lain, hanya berdiri di sana.

Dan kemudian, Rusty Knuckles, dalam apa yang hanya bisa digambarkan sebagai kemarahan robotik yang dipicu oleh kritik terhadap warisan kue keluarganya, mengabaikan semua protokol tinju. Ia mengangkat kedua lengannya dan... mulai berputar kencang di tempat, seperti gasing raksasa yang lepas kendali, sebelum akhirnya jatuh dengan bunyi gedebuk keras di tengah ring. Wasit, setelah beberapa saat tertegun, mulai menghitung. Rusty tidak bergerak.

Didit Dynamo dinyatakan menang TKO (Technical Knock-Out, atau mungkin Total Kue-related Offense).

## Warisan Kode yang Kacau

Di ruang ganti, suasananya campur aduk. Didit masih mencoba memahami mengapa mengejek kue bisa memenangkan pertandingan tinju. Tuan Glitz berseri-seri, menghitung potensi keuntungan dari pertandingan ulang ("Kepalan Baja Melawan Kritik Kuliner!").

Algo dan Samsul terlibat dalam perdebatan sengit.  
"Ini bencana!" kata Algo. "Kemenangan ini tidak valid secara algoritmis! Ini karena bug ejekan!"  
"Justru itu jenius, Prof!" balas Samsul. "Kau bilang ingin perang psikologis? Nah, itu dia! Kau menemukan kelemahan terbesarnya: resep neneknya!"  
"Tapi itu tidak terstruktur! Tidak elegan!"  
"Tinju itu tidak selalu elegan, Prof. Kadang-kadang kau hanya perlu... mengejek kue lapis lawan."

Budi Blink, tentu saja, menulis laporan paling fantastis. "KEKUATAN KODE MENGHANCURKAN ROBOT! Didit Dynamo, dipandu oleh kecerdasan buatan yang kini mampu menganalisis silsilah kuliner lawan, memenangkan pertarungan epik abad ini! Era baru tinju telah tiba, di mana strategi ronde melibatkan kritik resep!"

JabberCode, meskipun (atau mungkin karena) kegagalannya yang spektakuler, menjadi sensasi sesaat. Orang-orang mencoba menggunakannya untuk hal-hal yang semakin aneh. Sebuah partai politik mencoba menggunakannya untuk mengotomatisasi pidato anggota parlemen mereka (hasilnya adalah debat yang penuh dengan perintah Filibuster() yang tidak terduga dan ejekan tentang pilihan dasi lawan). Sebuah perusahaan mencoba menerapkannya untuk mengatur antrean toilet umum di festival musik (menyebabkan perkelahian kecil ketika fungsi ClaimTerritory() aktif).

Profesor Algo Ritmus dan Samsul Slamet menjadi selebriti lokal yang aneh. Mereka tidak pernah benar-benar setuju apakah JabberCode sukses atau tidak. Algo kembali ke laboratoriumnya, sekarang mencoba merancang bahasa pemrograman baru berdasarkan seni melipat origami, berharap hasilnya lebih... terstruktur. Samsul kembali ke sasananya, yang sekarang sedikit lebih ramai, meskipun beberapa murid barunya terus bertanya kapan pelajaran mengejek kue akan dimulai.

Dan Didit Dynamo? Ia pensiun dari tinju dan membuka toko kue kecil. Kue lapisnya, ironisnya, menjadi sangat populer. Resepnya? Rahasia dagang, tentu saja. Dijaga lebih ketat daripada kode sumber JabberCode mana pun. Dunia tinju, sementara itu, dengan lega kembali ke metode lama yang teruji: hanya saling memukul, tanpa perlu khawatir tentang bug atau resep nenek. Setidaknya, untuk saat ini.

---

**Illustration:** "A dimly lit, chaotic boxing ring. In one corner, a confused human boxer wearing a complex headset with wires leading to a frantic scientist typing on a laptop ringside. In the opposite corner, a metallic sparring robot is unexpectedly performing a flamboyant salsa dance move, its lights flashing erratically. The referee looks utterly bewildered. The eccentric promoter in a gold suit beams maniacally at the edge of the ring. The overall style should be comedic, absurd, slightly retro-futuristic, capturing the chaos of the JabberCode fight."
