# Sajian Piksel di Ujung Sendok

Di Distrik Poligon Rendah, makan malam adalah sebuah peristiwa yang lebih menyerupai pemecahan masalah teknis ketimbang pemenuhan kebutuhan biologis. Penduduknya, yang telah lama melupakan rasa asli mentimun atau tekstur nasi hangat, kini bertahan hidup dari ransum digital yang diproyeksikan oleh mesin-mesin uzur bernama Nutri-Render 3000. Kualitasnya, tentu saja, setara dengan nama distriknya: rendah.

## ## Bab Satu: Keluhan Tekstur dan Kenangan Analog

Pak Brotoseno menatap piring di hadapannya dengan kerutan dalam di dahi. Di atas piring keramik sungguhan—salah satu dari sedikit peninggalan era pra-digital—terhampar apa yang seharusnya menjadi seporsi gado-gado. Seharusnya. Kenyataannya, itu adalah tumpukan bentuk geometris berwarna kusam. Kentangnya berbentuk heksagon tak beraturan, tahu menyerupai kubus dengan tekstur kayu yang jelas-jelas salah alamat, dan lontongnya? Lontongnya tampak seperti silinder hijau pucat yang permukaannya berkedip-kedip antara halus dan kasar, seolah ragu akan eksistensinya sendiri.

"Retno," panggil Pak Brotoseno, suaranya serak oleh usia dan kekecewaan visual yang kronis. "Lihat ini. Lontongku mengalami *z-fighting* lagi."

Ibu Retno, tetangganya yang sedang sibuk mencoba menukar kode *shader* untuk bayangan telur rebus yang lebih realistis, menoleh dari depan Mesin Nutri-Render miliknya. "Ah, biasa itu, Pak Broto. Coba digeser sedikit piringnya ke kiri. Kadang masalah *occlusion culling*-nya."

Pak Brotoseno menggeser piringnya hati-hati. Kedipan pada lontong berkurang sedikit, namun kini sebagian kecil tauge tampak menembus permukaan kentang heksagonal. "Lebih buruk," gumamnya. "Hari ini *render distance*-nya juga payah. Kerupuk udangnya baru muncul kalau wajahku sudah hampir menyentuh piring."

Ibu Retno menghela napas. "Setidaknya Bapak masih dapat jatah kerupuk. Mesinku kemarin salah memuat aset. Aku dapat tiga porsi kangkung poligon rendah dan sebongkah objek tak dikenal berwarna magenta terang. Tidak bisa dimakan, tentu saja. Terlalu banyak *vertex* liar."

Kehidupan di Distrik Poligon Rendah memang berkisar pada hal-hal semacam itu. Percakapan di warung kopi (yang kopinya sendiri adalah proyeksi hitam pekat dengan *specular highlight* yang terlalu tajam) didominasi oleh keluhan tentang *frame rate* saat makan sup, debat tentang versi *driver* Nutri-Render mana yang menghasilkan tekstur tempe paling mendekati asli (versi 4.2b, menurut konsensus umum, meski ada minoritas vokal yang bersikeras pada stabilitas versi 3.9c), dan tentu saja, pasar gelap kode *hex* untuk membuka variasi makanan yang lebih eksotis, seperti "Soto Lamongan dengan Efek Kuah Berkilau v.2.1".

Pak Brotoseno, bagaimanapun, menyimpan kerinduan yang lebih dalam. Bukan sekadar visual yang lebih baik, tapi sebuah legenda urban di distrik tersebut: 'Rendang Resolusi Tinggi'. Sebuah mahakarya digital yang konon diciptakan oleh Grafikus Agung Pixelonius sendiri di masa jayanya, sebelum ia mengasingkan diri ke Lembah Vektor yang lebih makmur. Rendang itu, menurut cerita dari mulut ke mulut (atau dari *chat buffer* ke *chat buffer*), memiliki jumlah poligon mendekati tak terhingga, tekstur daging yang difoto dari sapi asli terakhir yang pernah ada, dan *shader* bumbu yang begitu kompleks hingga mampu membuat Mesin Nutri-Render paling canggih sekalipun bekerja keras. Konon, rasanya—meski tetap merupakan simulasi data—begitu meyakinkan hingga mampu memicu memori leluhur tentang rasa makanan sungguhan.

"Rendang itu..." desah Pak Brotoseno, menyendok sepotong tahu kubus yang teksturnya tiba-tiba berubah menjadi bata merah sebelum kembali menjadi kayu. "...pasti tidak punya masalah *texture mapping* seperti ini."

Ibu Retno memutar bola matanya, yang untungnya asli dan beresolusi tinggi. "Pak Broto, itu cuma dongeng untuk menakut-nakuti anak-anak agar mau menghabiskan jatah sayur *wireframe* mereka. Fokus saja pada apa yang kita punya. Nih, mau coba kode untuk 'Sambal Terasi dengan Partikel Cabai Dinamis'? Baru dapat dari pasar gelap kemarin."

Pak Brotoseno menggeleng pelan. Sambal terasi partikel dinamis memang terdengar menarik, tapi hatinya sudah terpaut pada legenda rendang itu. Ia yakin rendang itu nyata. Dan ia bertekad menemukannya, entah bagaimana caranya. Sambil mengunyah kentang heksagonal yang anehnya terasa sedikit seperti karet penghapus, ia mulai menyusun rencana.

## ## Bab Dua: Algoritma Apel Segitiga dan Pasar Gelap Shader

Rencana Pak Brotoseno dimulai dengan observasi. Ia mulai memperhatikan ransum hariannya dengan seksama, bukan hanya mengeluhkan kualitas visualnya, tapi mencari pola, anomali, atau petunjuk tersembunyi. Kebanyakan ransum memang menyedihkan—nasi jagung yang terlihat seperti tumpukan kerikil kuning kecil, ikan asin yang kadang melayang beberapa sentimeter di atas piring, sayur asem yang kuahnya kadang transparan total—tetapi ada satu item yang selalu muncul, setidaknya tiga kali seminggu: Apel Segitiga.

Apel Segitiga adalah buah pencuci mulut standar di Distrik Poligon Rendah. Bentuknya benar-benar piramida tiga sisi berwarna merah kusam dengan satu poligon hijau kecil di puncaknya sebagai daun. Teksturnya datar, tanpa kilau, tanpa bayangan yang meyakinkan. Semua orang membencinya. Anak-anak sering menggunakannya untuk bermain lempar tangkap karena bentuknya yang aerodinamis (dan karena tidak ada yang mau memakannya).

Pak Brotoseno biasanya mengabaikan apel ini. Tapi kini, ia memeriksanya lebih dekat. Setiap kali muncul, apel itu selalu memiliki orientasi yang sama persis di piring proyeksinya. Selalu menunjuk ke arah yang sama, relatif terhadap posisi Nutri-Render. Aneh. Terlalu konsisten untuk sebuah sistem yang terkenal penuh *bug* dan ketidakteraturan.

"Retno," katanya suatu sore, sambil memegang Apel Segitiga di tangannya (rasanya padat dan sedikit hangat, seperti plastik yang baru keluar dari cetakan). "Pernah perhatikan apel ini? Kenapa selalu menghadap ke barat laut?"

Ibu Retno, yang sedang mencoba meretas *firmware* mesinnya untuk mendapatkan porsi ganda tahu kubus, hanya mengangkat bahu. "Mungkin itu *default orientation*-nya, Pak Broto. Jangan terlalu dipikirkan. Mau bantu saya mencari alamat memori untuk variabel 'jumlah_tahu'?"

Tapi Pak Brotoseno tak bisa melepaskannya. Barat laut. Arah itu menuju ke perbatasan distrik, ke arah Lembah Vektor, tempat Grafikus Agung Pixelonius dikabarkan tinggal. Mungkinkah ini petunjuk? Sebuah *breadcrumb* digital yang ditinggalkan sang maestro?

Ia memutuskan untuk menyelidiki lebih jauh. Langkah berikutnya adalah mengunjungi pasar gelap *shader* dan aset digital. Pasar ini tidak memiliki lokasi fisik; ia beroperasi di jaringan data bawah tanah distrik, diakses melalui terminal-terminal tersembunyi di lorong-lorong belakang atau melalui koneksi Nutri-Render yang dimodifikasi secara ilegal. Pak Brotoseno, dengan pengetahuannya yang terbatas tentang teknologi (ia lebih ahli dalam mengeluh tentangnya), meminta bantuan seorang remaja kurus bernama Kodek, yang dikenal sebagai peretas ransum paling lihai di bloknya.

"Mau cari apa, Kek?" tanya Kodek, matanya terpaku pada layar terminalnya yang menampilkan baris-baris kode berwarna hijau neon. Antarmukanya menggunakan perangkat lunak bajakan yang namanya mirip sekali dengan produk terkenal: 'Adobi FotoCop Versi Minus Tiga'. "Tekstur roti gandum utuh terbaru? Atau *shader* kuah soto dengan efek kilau minyak ayam fotorealistik?"

"Aku mencari informasi," kata Pak Brotoseno. "Tentang Grafikus Agung Pixelonius. Dan tentang... Rendang Resolusi Tinggi."

Kodek berhenti mengetik. Ia menoleh, menatap Pak Brotoseno dengan campuran rasa geli dan kasihan. "Kakek serius? Itu kan cuma mitos, Kek. Seperti cerita tentang 'Nasi Putih Pulen Tanpa Kompresi' atau 'Es Teh Manis dengan Refraksi Cahaya Akurat'."

"Aku yakin itu nyata," tegas Pak Brotoseno. "Dan aku pikir Apel Segitiga adalah petunjuknya."

Kodek tertawa kecil. "Apel Segitiga? Benda paling tidak berguna di seluruh sistem ransum? Itu cuma aset *placeholder* yang lupa dihapus, Kek. Legenda mengatakan Pixelonius membuatnya saat sedang belajar *modeling* 3D dasar."

"Tetap saja. Coba cari di arsip-arsip lama. Mungkin ada log, catatan desain, atau apa pun yang menghubungkan apel itu dengan Pixelonius atau rendang."

Dengan enggan, Kodek mulai menjelajahi sudut-sudut gelap jaringan data. Ia melewati direktori-direktori berisi *mod* ilegal (seperti pengganti tekstur sayur bayam menjadi daun uang), forum-forum diskusi tentang cara mengoptimalkan *anti-aliasing* pada mi instan virtual, dan repositori *file* ransum yang sudah kedaluwarsa. Setelah hampir satu jam menggali melalui tumpukan data sampah digital, Kodek berseru.

"Nah, ini aneh," katanya. "Aku menemukan sebuah *file* log terenkripsi dari Nutri-Render pusat, dari era Pixelonius. Terkubur dalam sub-direktori bernama 'Aset_Fundamental_Jangan_Dihapus'. Dan coba tebak *file* apa yang paling sering dirujuk di log ini sebelum enkripsi total diberlakukan?"

Pak Brotoseno mencondongkan tubuhnya lebih dekat. "Apa?"

"SegitigaMerah_Buah_v1.0.model," jawab Kodek. "Nama internal untuk Apel Segitiga."

Jantung Pak Brotoseno berdebar sedikit lebih cepat. Mungkin ia tidak gila. Mungkin apel sederhana itu memang kunci menuju sesuatu yang lebih besar. "Apa lagi isinya? Bisakah kau buka enkripsinya?"

Kodek menggeleng. "Enkripsinya tingkat Lembah Vektor, Kek. Menggunakan algoritma 'PixelGuard Ultra'. Perlu kunci kuantum atau mungkin kata sandi pribadi Pixelonius sendiri. Tapi ada satu baris *plaintext* terakhir sebelum log terenkripsi penuh: 'Iterasi ke-7. Geometri dasar stabil. Mempersiapkan penyematan data sekunder. Proyek R.R.T. berlanjut sesuai jadwal'."

"R.R.T..." bisik Pak Brotoseno. Matanya berbinar. "Rendang Resolusi Tinggi!"

Kodek tampak skeptis. "Bisa juga 'Rencana Rotasi Tauge', Kek. Atau 'Riset Roti Tawar'. Tapi... memang mencurigakan."

Pak Brotoseno merasa secercah harapan. Apel Segitiga bukan sekadar aset *placeholder*. Itu adalah wadah, sebuah kunci digital. Dan sepertinya, hanya ada satu orang yang tahu cara membukanya. Ia harus pergi ke Lembah Vektor. Ia harus bertemu Grafikus Agung Pixelonius.

## ## Bab Tiga: Perjalanan ke Lembah Vektor dan Filsafat Poligon

Perjalanan dari Distrik Poligon Rendah ke Lembah Vektor bukanlah perkara mudah. Bukan karena jaraknya jauh—secara geografis, keduanya bertetangga—tetapi karena perbedaan fundamental dalam infrastruktur digital dan, terus terang, tingkat keangkuhan penduduknya. Perbatasan dijaga oleh apa yang disebut "Filter Resolusi", sebuah medan tak terlihat yang konon akan membuat pusing dan mual bagi siapa saja yang terbiasa dengan visual berkualitas rendah. Kendaraan umum tidak ada; penduduk Lembah Vektor menganggap berjalan kaki atau menggunakan transportasi massal sebagai konsep yang primitif dan tidak efisien secara *rendering*.

Pak Brotoseno, berbekal tekad bulat dan sebungkus kecil ransum darurat (terdiri dari biskuit berbentuk segi enam dan kapsul air yang kadang bocor data), memulai perjalanannya saat fajar digital menyingsing—semburat warna jingga dan ungu berpola *dithering* di langit virtual.

Ia berjalan menyusuri jalanan Distrik Poligon Rendah yang retak-retak (tekstur aspalnya jelas berulang setiap lima meter). Melewati gedung-gedung apartemen kusam yang sudut-sudutnya terlalu tajam, taman-taman kota yang pohon-pohonnya tampak seperti gumpalan hijau bersegi banyak, dan sesekali menghindari *glitch* visual acak—seperti kucing liar yang setengah badannya transparan atau tiang lampu yang tiba-tiba meregang secara absurd ke langit.

Semakin dekat ia ke perbatasan, semakin terasa efek aneh. Udara tampak sedikit lebih jernih, seolah *noise filter*-nya ditingkatkan. Objek-objek di kejauhan mulai terlihat lebih detail, tidak lagi kabur menjadi gumpalan warna. Pak Brotoseno merasa sedikit pusing, matanya seperti dipaksa untuk memproses lebih banyak informasi visual daripada biasanya. Filter Resolusi itu nyata.

Di perbatasan, tidak ada gerbang fisik, hanya sebuah garis cahaya biru lembut yang melintang di jalan. Saat Pak Brotoseno melangkah melewatinya, sensasi pusing itu meningkat tajam selama beberapa detik, disertai dengungan frekuensi tinggi yang samar. Lalu, semuanya menjadi... jelas. Terlalu jelas.

Lembah Vektor terhampar di hadapannya. Bangunan-bangunannya melengkung mulus, tanpa sudut kaku. Jalanannya halus mengkilap, memantulkan langit biru cerah tanpa *banding* warna sedikit pun. Pohon-pohon memiliki daun individual yang bergerak lembut ditiup angin digital yang disimulasikan dengan sempurna. Bahkan udaranya terasa berbeda, lebih ringan, seolah memiliki *frame rate* yang lebih tinggi.

Penduduk Lembah Vektor berlalu lalang. Pakaian mereka memiliki tekstur kain yang rumit dan realistis. Wajah mereka... Pak Brotoseno tertegun. Ia bisa melihat pori-pori di kulit virtual mereka, helai rambut individual, pantulan cahaya di mata mereka. Dibandingkan dengan ini, penduduk Distrik Poligon Rendah tampak seperti karikatur kasar yang dibuat dengan *mouse*.

Seorang wanita anggun dengan gaun perak melayang melewatinya menggunakan platform anti-gravitasi pribadi. Ia melirik Pak Brotoseno sekilas, hidungnya sedikit terangkat, seolah mencium bau *rendering* berkualitas rendah.

Pak Brotoseno merasa kecil dan kuno. Ia merapikan kemejanya yang teksturnya kini terlihat sangat kasar dan berulang. Ia harus menemukan kediaman Grafikus Agung Pixelonius. Menurut informasi dari Kodek (yang didapat dengan meretas direktori publik Lembah Vektor dengan susah payah), sang maestro tinggal di sebuah menara observasi di puncak bukit tertinggi, menghadap ke seluruh lembah.

Perjalanan mendaki bukit itu seperti berjalan melalui galeri seni digital. Setiap sudut menampilkan pemandangan yang sempurna, setiap objek dirancang dengan presisi matematis. Pak Brotoseno melewati taman-taman yang dipenuhi bunga-bunga virtual dengan kelopak transparan berisi cairan bercahaya, air mancur yang menari mengikuti irama musik algoritmik, dan patung-patung abstrak yang terus berubah bentuk. Semuanya indah, steril, dan terasa... dingin.

Akhirnya, ia sampai di depan menara observasi. Menara itu terbuat dari kaca pintar yang menampilkan visualisasi data kompleks di permukaannya. Tidak ada pintu yang terlihat. Pak Brotoseno berdiri ragu, tidak yakin bagaimana cara masuk.

Tiba-tiba, sebagian permukaan kaca menjadi transparan, menampilkan sosok tinggi kurus berjubah abu-abu gelap. Rambutnya putih panjang, diikat ke belakang. Wajahnya tirus, dengan mata tajam yang seolah bisa melihat *wireframe* dunia. Itu pasti Grafikus Agung Pixelonius.

"Pengunjung dari Distrik Poligon Rendah?" suara Pixelonius bergema, datar dan tanpa emosi, seperti suara sintesis berkualitas tinggi. "Jarang sekali ada yang berhasil melewati Filter Resolusi tanpa mengalami keruntuhan persepsi visual."

"Grafikus Agung," Pak Brotoseno membungkuk sedikit. "Saya datang jauh-jauh... saya perlu bicara dengan Anda."

Pixelonius mengamatinya dari atas ke bawah. "Tentang *artifacting* pada ransum tahu Anda? Atau keluhan mengenai *aliasing* pada tepi lontong? Kirim saja laporan *bug* melalui saluran resmi."

"Bukan, Tuan," kata Pak Brotoseno. "Ini tentang... Rendang Resolusi Tinggi."

Ekspresi Pixelonius tidak berubah, tetapi Pak Brotoseno melihat sedikit kedutan di sudut matanya. Keheningan menggantung sejenak, hanya dipecah oleh suara dengungan lembut menara.

"Ah," kata Pixelonius akhirnya. "Legenda itu. Masih bertahan rupanya di alam primitif sana." Ia memberi isyarat, dan bagian kaca di depan Pak Brotoseno bergeser tanpa suara, membuka jalan masuk. "Masuklah. Sudah lama sekali tidak ada yang menanyakan tentang proyek ambisius nan naif itu."

Pak Brotoseno melangkah masuk ke dalam menara. Interiornya minimalis, didominasi oleh layar-layar besar yang menampilkan grafik-grafik rumit dan model-model 3D yang berputar pelan. Di tengah ruangan, sebuah podium menampilkan satu objek yang diterangi sorotan lembut: sebuah Apel Segitiga. Tapi apel ini berbeda. Warnanya merah menyala, permukaannya halus sempurna, dan daun hijaunya berkilauan samar.

"Fondasi dari segalanya," kata Pixelonius, menunjuk apel itu. "Geometri paling efisien untuk menyimpan data dalam jumlah besar tanpa menarik perhatian. Anda benar, Pak...?"

"Brotoseno, Tuan."

"Pak Brotoseno. Apel Segitiga itu lebih dari sekadar buah digital rendahan. Itu adalah kunci." Pixelonius berjalan ke sebuah konsol dan mengetikkan beberapa perintah. Salah satu layar besar menampilkan model 3D rendang yang luar biasa detail. Dagingnya tampak berserat, bumbunya kental dan berminyak, dengan butiran kelapa sangrai yang terlihat jelas. Itu adalah Rendang Resolusi Tinggi.

"Indah, bukan?" kata Pixelonius, nadanya sedikit melunak, mungkin oleh nostalgia. "Setiap poligon ditempatkan dengan tangan. Setiap tekstur dipindai dari sampel asli. *Shader*-nya mensimulasikan interaksi cahaya dengan molekul bumbu hingga tingkat kuantum."

"Jadi... itu nyata?" tanya Pak Brotoseno, terpana oleh keindahan visual rendang itu.

"Secara digital, ya. Sangat nyata," jawab Pixelonius. "Tetapi ada masalah. Data *file*-nya terlalu besar. Terlalu kompleks. Tidak ada Nutri-Render di Distrik Poligon Rendah, bahkan di Lembah Vektor sekalipun, yang mampu memprosesnya tanpa *crash* total. Itu sebabnya proyek ini dihentikan dan datanya disematkan dalam bentuk terenkripsi di dalam aset paling sederhana yang bisa saya pikirkan: Apel Segitiga. Disebar ke seluruh distrik, berharap suatu hari teknologi akan cukup maju."

Pak Brotoseno merasa kecewa. "Jadi... tidak bisa dimakan?"

Pixelonius tertawa kecil, suara kering seperti kertas. "Dimakan? Pak Brotoseno, tujuannya bukan untuk dimakan. Itu adalah karya seni! Pernyataan tentang potensi tertinggi dari representasi digital! Mencapai fotorealisme sempurna dalam domain kuliner virtual! Memakannya akan... merusak intinya!"

Sang Grafikus Agung tampak bersemangat sekarang. "Orang-orang di distrik Anda terobsesi dengan 'rasa', dengan 'nutrisi' simulasi rendahan. Mereka tidak mengerti keindahan bentuk murni! Keanggunan algoritma! Rendang ini adalah puncak pencapaian estetika digital, bukan sekadar data kalori!"

Pak Brotoseno menatap layar, lalu ke Apel Segitiga di podium. Ia memikirkan tetangganya, Ibu Retno, yang berjuang setiap hari untuk mengoptimalkan nilai gizi minimal dari tahu kubus dan lontong berkedip. Ia memikirkan anak-anak yang bermain lempar tangkap dengan Apel Segitiga karena tidak ada lagi yang bisa dilakukan dengannya.

"Tapi Tuan," kata Pak Brotoseno pelan. "Kami lapar. Visual yang indah memang bagus, tapi perut kami tetap keroncongan dalam poligon rendah."

Pixelonius berhenti. Ia menatap Pak Brotoseno lama, seolah baru menyadari sesuatu. "Lapar..." gumamnya. "Konsep biologis yang... tidak efisien." Ia terdiam sejenak, lalu menghela napas panjang. "Mungkin Anda ada benarnya. Mungkin seni setinggi apa pun kehilangan makna jika fondasi kebutuhannya tidak terpenuhi."

Ia kembali ke konsol. "Tidak ada mesin yang bisa me-*render* rendang ini secara utuh. Tapi mungkin... mungkin ada cara untuk mengekstrak... esensinya."

Jari-jarinya menari di atas keyboard virtual. Baris-baris kode melintas di layar. Model rendang di layar utama berputar, lalu mulai terurai menjadi komponen-komponen dasarnya.

"Saya tidak bisa memberi Anda rendang utuh," kata Pixelonius. "Tapi saya bisa mengkompilasi ulang *shader* bumbunya. Mengoptimalkannya untuk *hardware* kelas rendah. Ini tidak akan fotorealistik. Poligonnya akan terlihat. Tapi... data rasanya—simulasi kimianya—sebagian besar akan utuh. Saya akan menyematkannya kembali ke dalam Apel Segitiga Anda."

Ia mengambil Apel Segitiga milik Pak Brotoseno, meletakkannya di sebuah slot di konsol. Cahaya biru memindainya. Setelah beberapa saat yang menegangkan, diiringi suara dengungan dan klik lembut, Pixelonius mengembalikan apel itu.

"Sudah selesai," katanya. "Kode aktivasinya sederhana: gigit saja."

## ## Bab Empat: Gigitan Segitiga dan Rendang Minimalis

Pak Brotoseno mengucapkan terima kasih kepada Grafikus Agung Pixelonius, yang hanya mengangguk singkat sebelum kembali tenggelam dalam visualisasi datanya. Perjalanan kembali ke Distrik Poligon Rendah terasa berbeda. Keindahan steril Lembah Vektor kini tampak hampa baginya. Filter Resolusi di perbatasan terasa kurang mengganggu kali ini, seolah pikirannya sudah terlalu penuh dengan antisipasi.

Ia tiba kembali di depan Mesin Nutri-Render miliknya saat senja digital mulai turun, mewarnai langit dengan gradasi ungu dan oranye yang sedikit kasar. Ibu Retno sedang duduk di depan mesinnya, menatap nanar pada sepiring sayur lodeh yang tekstur santannya tampak seperti semen basah.

"Bagaimana perburuan mitosnya, Pak Broto?" tanyanya tanpa menoleh. "Sudah ketemu rendang impian?"

Pak Brotoseno tidak menjawab. Ia duduk, mengeluarkan Apel Segitiga yang kini terasa sedikit lebih berat di tangannya. Apel itu masih terlihat sama persis: merah kusam, bersegi tiga, dengan daun poligon hijau tunggal. Tidak ada tanda-tanda perubahan.

Dengan tangan sedikit gemetar, ia mengangkat apel itu ke mulutnya. Ia ragu sejenak. Bagaimana jika Pixelonius hanya mempermainkannya? Bagaimana jika ini hanya Apel Segitiga biasa?

Ia menarik napas dalam-dalam dan menggigit.

Tidak ada ledakan cahaya. Tidak ada suara dramatis. Apel itu pecah di mulutnya dengan tekstur yang aneh, seperti pasir padat yang sedikit manis. Awalnya, hanya itu. Rasa *placeholder* apel yang biasa.

Lalu, perlahan, sesuatu mulai berubah. Sensasi rasa yang kompleks mulai menyebar di lidahnya. Bukan visual, bukan suara, tapi murni data rasa. Pedas, gurih, sedikit manis, dengan aroma rempah yang kaya dan dalam. Ada jejak santan, lengkuas, serai, cabai, dan puluhan nuansa lain yang belum pernah ia rasakan dari ransum digital mana pun. Itu bukan rendang sungguhan, tentu saja. Teksturnya masih seperti pasir. Tapi rasanya... luar biasa mendekati. Itu adalah esensi rendang, disuling menjadi data murni. Rendang minimalis.

Air mata menggenang di sudut mata Pak Brotoseno. Bukan karena sedih, tapi karena luapan sensasi yang telah lama hilang.

Ibu Retno, melihat ekspresi aneh di wajah Pak Brotoseno, akhirnya menoleh. "Pak Broto? Bapak tidak apa-apa? Apelnya beracun?"

Pak Brotoseno menggeleng, tidak bisa berkata-kata. Ia mematahkan sisa apel di tangannya dan menyodorkannya pada Ibu Retno. "Coba," bisiknya serak.

Ibu Retno menatap apel itu dengan curiga, lalu pada Pak Brotoseno, lalu kembali ke apel. Dengan ragu, ia memasukkan potongan kecil ke mulutnya. Matanya melebar seketika. "Ini..." gumamnya. "Ini... bumbu rendang? Tapi... bagaimana?"

Pak Brotoseno tersenyum tipis, senyum pertama yang benar-benar tulus dalam waktu yang sangat lama. "Ceritanya panjang," katanya. "Tapi intinya, kadang-kadang, bahkan dalam dunia poligon rendah, kita masih bisa menemukan sedikit resolusi tinggi."

Kabar tentang 'Apel Rasa Rendang' menyebar dengan cepat di Distrik Poligon Rendah. Tentu saja, tidak ada yang percaya pada awalnya. Tapi ketika Pak Brotoseno membagikan gigitan-gigitan kecil dari apel berikutnya (Nutri-Render miliknya sekarang secara ajaib menghasilkan satu Apel Segitiga berisi data rendang setiap hari), orang-orang mulai percaya.

Distrik itu tidak berubah secara drastis. Mereka masih makan tahu kubus dan lontong berkedip. Keluhan tentang *z-fighting* dan *texture mapping* masih terdengar. Tapi kini, ada sesuatu yang dinanti-nantikan. Sebuah gigitan kecil dari apel sederhana yang membawa ledakan rasa kompleks, pengingat akan sesuatu yang lebih kaya, lebih nyata, bahkan jika itu hanya simulasi data yang cerdas.

Pak Brotoseno tidak pernah lagi merindukan Rendang Resolusi Tinggi yang fotorealistik. Ia telah menemukan sesuatu yang lebih berharga: kepuasan sederhana dalam ketidaksempurnaan, dan bukti bahwa bahkan dalam sistem yang paling terbatas sekalipun, selalu ada ruang untuk sedikit keajaiban—atau setidaknya, *shader* bumbu yang sangat bagus. Ia bahkan mulai menghargai Apel Segitiga itu sendiri, bukan sebagai kunci, tapi sebagai simbol harapan rasa di tengah lautan piksel.

---
**Illustration:** "A close-up shot in a gritty, low-polygon digital world. An old man (Pak Brotoseno) with a slightly pixelated face holds a starkly geometric, three-sided red pyramid (the Triangle Apple) to his mouth. His eyes are closed in bliss. Around him, his food ration – poorly rendered cubes and flickering cylinders meant to be gado-gado – sits on a real ceramic plate, looking comically inadequate compared to the implied flavor sensation from the simple apple. The background shows the drab, angular architecture of the Low Polygon District."