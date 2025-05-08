# Perburuan Piksel di Lorong Kebutuhan Pokok

Baskoro Pixelar, seorang seniman grafis tiga dimensi lepas yang menganggap *wireframe* lebih menenangkan daripada pemandangan pantai, mendekati pintu masuk otomatis SuperLoka Polygonal dengan determinasi seorang *render wrangler* yang menghadapi tenggat waktu mustahil. Baginya, belanja bulanan bukanlah sekadar tugas domestik; ini adalah simulasi optimasi sumber daya yang kompleks, sebuah tantangan algoritmik yang melibatkan navigasi *mesh* (lorong supermarket), manajemen aset (daftar belanjaan), dan perhitungan fisika *real-time* (interaksi dengan pembeli lain dan properti toko). Tujuannya hari ini: menyelesaikan belanja dalam waktu kurang dari 45 menit dengan deviasi anggaran maksimal 2%, sambil memaksimalkan rasio kualitas-poligon per item.

## Inisialisasi Adegan: SuperLoka Polygonal

SuperLoka Polygonal bukanlah supermarket biasa. Dari luar, bangunannya tampak standar, tetapi begitu melewati pintu geser otomatis—yang kadang terbuka dengan sedikit *frame skip*—atmosfernya berubah. Pencahayaannya sedikit ganjil, seolah seseorang lupa mengaktifkan *global illumination* yang layak, menghasilkan bayangan yang terlalu tajam di beberapa sudut dan area datar tanpa definisi di sudut lain. Tekstur lantai keramiknya, jika diperhatikan baik-baik, menunjukkan pola pengulangan yang agak terlalu jelas, sebuah *tiling error* minor yang selalu membuat Baskoro sedikit geli. Musik latar yang diputar terdengar seperti MIDI generik tahun 90-an yang diproses melalui filter *low-pass* yang terlalu agresif.

"Baiklah, fase *environment setup* selesai," gumam Baskoro pada dirinya sendiri, mengeluarkan ponselnya yang layarnya menampilkan aplikasi catatan yang lebih mirip *asset manager* daripada daftar belanja biasa. Item-item dikategorikan berdasarkan 'tipe mesh' (sayuran, kalengan, produk susu), 'prioritas render' (harus dibeli), dan 'status tekstur' (merek spesifik yang diinginkan).

Langkah pertama adalah mengambil keranjang belanja. Di SuperLoka Polygonal, ini adalah bagian paling tidak terduga dari pengalaman berbelanja. Mereka menyediakan model standar, tetapi juga ada armada kecil Keranjang RodaGila 7000. Keranjang ini terkenal di kalangan pelanggan tetap karena memiliki—dalam istilah teknis yang dipahami Baskoro—*buggy physics engine*. Roda-rodanya kadang berputar independen, rangkanya bisa bergetar tanpa alasan jelas, dan ada rumor ia memiliki *collision detection* yang temperamental. Tentu saja, Baskoro, sebagai penganut tantangan optimasi, selalu memilih RodaGila 7000. "Menguji batas simulasi," bisiknya sambil menarik salah satu keranjang metalik yang tampak sedikit penyok di bagian depan itu. Keranjang itu berderit sebagai respons, seolah baru saja di-*load* ke dalam *scene*.

Di sakunya, Baskoro membawa senjata rahasianya: sebuah penunjuk laser kecil berwarna hijau. Bukan untuk presentasi, tentu saja. Ia menggunakannya untuk 'memvisualisasikan jalur cahaya' dan 'memeriksa pantulan specular' pada permukaan produk dari jauh. Sebuah praktik yang sering membuatnya mendapat tatapan aneh, tapi bagi Baskoro, ini adalah bagian dari *quality assurance*.

## Pemodelan Daftar Belanja dan Navigasi Mesh

Daftar belanja Baskoro bukanlah sekadar enumerasi item. Itu adalah sebuah *scene graph*. 'Akar'-nya adalah pintu masuk, dan 'cabang'-cabangnya adalah lorong-lorong yang harus dilalui. Setiap item adalah sebuah 'node' yang harus dikunjungi. Tantangannya adalah menemukan jalur terpendek yang mengunjungi semua *node* prioritas tinggi, sebuah variasi dari *Travelling Salesman Problem* yang ia coba selesaikan secara intuitif setiap bulan.

"Oke, prioritas utama: deterjen diskon di Lorong 7, diikuti oleh pasokan kopi bubuk kapal api replika 'Kopi Kapal Angkasa' di Lorong 3, lalu *backtracking* ke Lorong 1 untuk sayuran *low-poly* segar," rencananya dalam hati. Ia mulai mendorong RodaGila 7000. Keranjang itu segera menunjukkan keunikannya: roda depan kiri berputar sedikit lebih lambat, menyebabkan keranjang cenderung berbelok ke kiri jika tidak dikompensasi secara aktif. "Ah, *asymmetric friction coefficient*. Menarik."

Ia mulai bergerak menyusuri lorong utama, matanya memindai sekeliling seperti kamera yang melakukan *frustum culling*, mengabaikan lorong-lorong yang tidak relevan dengan rute optimalnya. Ia menghindari kerumunan ibu-ibu yang sedang berdiskusi sengit di depan rak bumbu—sebuah *dynamic obstacle cluster* yang harus dihindari untuk menjaga *frame rate* perjalanannya tetap tinggi.

Tiba-tiba, RodaGila 7000 tersentak. Baskoro berhenti. Ia melirik ke bawah. Tidak ada apa-apa di lantai. Keranjang itu hanya... bergetar. Seolah-olah *physics simulation thread*-nya mengalami *deadlock* sesaat sebelum pulih. "Hmm, *intermittent instability*. Mungkin perlu *recalibration* beban nanti," catatnya dalam benak. Ia melanjutkan perjalanan, kini sedikit lebih waspada terhadap perilaku keranjangnya.

## Pencarian Aset Berkualitas Tinggi (dan Diskon Tersembunyi)

Lorong sayuran dan buah-buahan adalah area favorit Baskoro untuk menguji kemampuan observasinya. Di sini, ia tidak hanya mencari kesegaran; ia mencari 'kualitas aset'. Tomat-tomat diperiksanya bukan hanya dari warna dan kekencangan, tapi juga dari 'kehalusan permukaan mesh'-nya. "Yang ini *polygon count*-nya lumayan tinggi," gumamnya sambil memutar sebuah tomat di tangannya, "tapi *specular map*-nya agak datar." Ia memilih beberapa yang dianggapnya memiliki keseimbangan terbaik antara 'detail visual' dan 'efisiensi data' (harga).

Brokoli dipilih berdasarkan 'kompleksitas fraktal' kuntumnya. Wortel dinilai dari 'kelurusan vektor' dan 'konsistensi tekstur permukaan'. Ia bahkan mengeluarkan penunjuk lasernya sejenak, mengarahkannya ke sekumpulan apel merah mengkilap dari jarak beberapa meter. "Tes pantulan *real-time*," bisiknya, memperhatikan bagaimana titik hijau itu menyebar di permukaan apel. "Hmm, *subsurface scattering*-nya kurang meyakinkan pada batch ini. Mungkin apel Fuji saja."

Perburuan sesungguhnya dimulai di Lorong 7: lorong produk pembersih. Sebuah spanduk kuning terang—dengan resolusi cetak yang agak rendah, membuat teksnya sedikit *pixelated*—mengumumkan diskon besar untuk merek deterjen tertentu, "Bersih Maksimal 5000". Masalahnya, stok deterjen itu tampaknya bercampur baur dengan merek lain yang kemasannya mirip. Ini seperti mencari *easter egg* di level permainan yang dirancang dengan buruk.

Baskoro menyipitkan mata. Ia melihat tumpukan kotak deterjen di rak paling atas, sedikit tersembunyi di balik pajangan pelembut pakaian. "Target terdeteksi," gumamnya. Ia mendorong RodaGila 7000 mendekat, tetapi lorong itu agak sempit. Seorang petugas toko sedang menata ulang botol pembersih lantai, menciptakan *bottleneck*.

"Permisi, Mas," kata Baskoro. Petugas itu, yang memakai nametag "Agus RenderPraktis", menoleh dengan gerakan lambat, seolah sedang berjalan pada 15 FPS.
"Ya, Pak?"
"Saya perlu mengakses aset di rak atas itu," kata Baskoro, menunjuk dengan dagunya. "Deterjen Bersih Maksimal 5000."
Agus menatap tumpukan itu, lalu kembali ke Baskoro. "Oh, yang itu. Stok lama, Pak. Kadang *shader*-nya suka aneh kalau kena cahaya toko."
Baskoro mengernyit. "*Shader* aneh?"
"Iya. Kadang warnanya jadi agak pudar kalau dilihat dari sudut tertentu. Tapi isinya masih bagus, katanya sih. Versi 1.0."
Ini adalah jenis informasi absurd yang Baskoro nikmati. "Baiklah, saya ambil risiko *rendering artifact*," katanya. Agus mengangguk pelan dan bergeser sedikit, memberikan ruang bagi Baskoro untuk meraih deterjen diskon tersebut.

## Simulasi Fisika Tak Terduga dan Interaksi Partikel (Lain)

Dengan beberapa item kunci sudah di dalam keranjang, RodaGila 7000 mulai terasa lebih berat. Dan sepertinya, penambahan massa ini memperburuk *bug* fisika-nya. Saat Baskoro berbelok tajam untuk menghindari troli bayi yang diparkir sembarangan (sebuah *static mesh* yang ditempatkan di lokasi yang tidak optimal), keranjang itu tidak hanya berbelok; roda belakangnya terangkat sedikit dari lantai dan seluruh keranjang meluncur ke samping beberapa sentimeter sebelum mendarat kembali dengan bunyi gedebuk.

"Whoa! *Unintended Z-axis translation*!" seru Baskoro pelan. Ia mencoba 'men-debug' dengan mengatur ulang posisi barang belanjaan di dalam keranjang, mencoba mendistribusikan berat lebih merata. Ia menempatkan sekantong beras 10kg (sebuah *high-density primitive*) di bagian depan, berharap bisa menstabilkan pusat massa.

Efeknya justru sebaliknya. Ketika ia mendorong keranjang lagi, ia merasa ada dorongan ekstra. Keranjang itu kini melaju lebih cepat dari biasanya, seolah memiliki *boost function* tersembunyi yang aktif secara acak. Baskoro harus sedikit berlari kecil untuk mengimbanginya saat menyusuri lorong makanan beku.

Tiba-tiba, dari ujung lorong, muncul seorang wanita paruh baya mendorong keranjangnya dengan kecepatan impresif dan efisiensi yang tampak aneh. Keranjangnya sudah hampir penuh, tetapi ia bergerak dengan lincah, meraih barang-barang dari rak kiri dan kanan tanpa mengurangi kecepatan, seolah mengikuti jalur yang sudah di-*precompute*. Baskoro langsung mengenalinya: Ibu Ratmi Debugita, legenda lokal SuperLoka Polygonal yang terkenal dengan metode belanja 'Generasi Prosedural'-nya. Ia tidak pernah membawa daftar; ia hanya 'menghasilkan' isi keranjangnya berdasarkan parameter acak dan heuristik internal yang hanya ia sendiri yang tahu.

Kedua keranjang—RodaGila 7000 yang kini melaju tak terkendali dan keranjang Ibu Ratmi yang bergerak dengan presisi algoritmis—berpapasan di tengah lorong.

"Wah, Pak Baskoro! Sedang menguji *build* terbaru RodaGila ya?" sapa Ibu Ratmi tanpa menghentikan lajunya, hanya sedikit memiringkan keranjangnya untuk memberi ruang.
"Bisa dibilang begitu, Bu Ratmi," jawab Baskoro, sedikit terengah-engah sambil berusaha mengendalikan keranjangnya. "Sepertinya ada *memory leak* di *physics module*-nya hari ini."
"Ah, biasa itu," sahut Ibu Ratmi sambil cekatan mengambil sekotak nugget ayam beku merek "Naget Emas". "Saya lebih suka pendekatan saya. Lebih *robust*. Tidak perlu *debugging* manual. Cukup atur *seed* yang tepat di awal." Ia tersenyum misterius, lalu menghilang di tikungan berikutnya.

Baskoro menggelengkan kepala. "Generasi prosedural... terlalu banyak *randomness*. Tidak elegan." Tepat saat ia berpikir begitu, RodaGila 7000 menabrak sudut rak pajangan sosis beku. Tidak ada kerusakan berarti, tetapi beberapa bungkus sosis berjatuhan. "Sial. *Collision event* tak terduga." Ia buru-buru memungut sosis-sosis itu, sambil merasakan keranjangnya bergetar lagi, kali ini dengan frekuensi rendah yang mengganggu.

## Pertarungan Melawan Artefak Rendering di Lorong Sabun

Setelah berhasil melewati lorong makanan beku (yang anehnya terasa lebih dingin dari biasanya, seolah *temperature value*-nya diatur terlalu rendah), Baskoro akhirnya mencapai Lorong 3, lorong sabun mandi dan produk perawatan diri. Di sini, tantangan visual sesungguhnya menanti. Entah mengapa, pencahayaan di lorong ini sangat buruk. Lampu neon di atas berkedip-kedip dengan pola yang tidak teratur, menciptakan efek *strobe light* yang subtil namun mengganggu.

Permukaan kemasan sabun yang mengkilap memantulkan cahaya ini dengan cara yang aneh, menghasilkan apa yang disebut Baskoro sebagai 'artefak rendering parah'. Tepi-tepi kotak tampak bergerigi (*aliasing*), warna-warna pada kemasan tampak bergeser tergantung sudut pandang (*iridescence glitch*), dan beberapa merek tampak memiliki *ghosting effect* tipis.

"Ini lebih buruk dari *ray tracing* tanpa *denoiser*," keluh Baskoro. Tugasnya: menemukan sabun batang merek "Lufboy" varian "Segar Membara". Masalahnya, ada merek tiruan bernama "Lifboi" dengan kemasan yang nyaris identik, diletakkan bersebelahan. Dalam kondisi pencahayaan normal saja sudah sulit dibedakan, apalagi dengan *visual glitch* seperti ini.

Ia memicingkan mata, mencoba memfokuskan pandangannya. Kotak-kotak sabun itu seolah bergetar di rak. Mana Lufboy, mana Lifboi? Semuanya tampak seperti *low-resolution texture* yang di-*stretch* paksa. Ia mundur selangkah, mencoba mendapatkan perspektif berbeda. Tidak membantu. Cahaya neon berkedip lagi, dan sejenak, semua warna di rak tampak berubah menjadi *grayscale*.

"Oke, ini tidak masuk akal," gumam Baskoro. Ia teringat penunjuk lasernya. Mungkin cahaya koheren bisa membantu menembus *visual noise* ini. Ia mengeluarkannya dan mengarahkan titik hijau ke arah deretan sabun. Titik laser itu menari-nari di atas kemasan-kemasan. Saat laser mengenai salah satu kotak Lufboy yang asli, sesuatu yang aneh terjadi. Bukan pada sabunnya, tapi pada lampu neon tepat di atasnya. Lampu itu berhenti berkedip dan mulai bersinar dengan cahaya putih terang yang stabil. Hanya satu lampu itu.

Baskoro tertegun. Ia menggerakkan lasernya ke kotak Lifboi. Lampu kembali berkedip. Ia arahkan lagi ke Lufboy. Lampu stabil. "Ini... ini semacam *debug mode* tersembunyi?" bisiknya tak percaya. Dengan bantuan pencahayaan lokal yang kini stabil, ia bisa dengan mudah membedakan Lufboy asli dari tiruannya. Ia mengambil beberapa batang, merasa seperti baru saja menemukan *cheat code*.

## Kasir Kasmawati dan Proses 'Checkout Render'

Akhirnya, dengan keranjang yang kini terasa sangat berat dan masih sesekali bergetar misterius, Baskoro mencapai area kasir. Antreannya tidak terlalu panjang, hanya tiga orang di depannya. Ia memilih jalur Kasir Kasmawati, seorang wanita paruh baya dengan ekspresi wajah datar permanen yang seolah sudah melihat semua keanehan di dunia, terutama yang terjadi di SuperLoka Polygonal.

"Estimasi waktu *render*... sekitar 7 menit," hitung Baskoro dalam hati, mengamati kecepatan Kasmawati memindai barang pelanggan di depannya. Ia mendorong RodaGila 7000 ke depan saat gilirannya tiba. Keranjang itu berderit protes.

"Wah, RodaGila 7000 lagi, Pak Baskoro?" sapa Kasmawati tanpa mengubah ekspresinya, nadanya datar seperti suara *text-to-speech* standar. "Yang ini sering *crash* kalau bebannya lebih dari 20 kilogram."
"Saya perhatikan begitu, Mbak Kasma," jawab Baskoro sambil mulai memindahkan barang-barangnya ke meja kasir. "Tadi sempat ada *clipping error* di dekat rak kacang polong kalengan."
"Oh, biasa itu," kata Kasmawati sambil memindai sekantong beras. *Bip*. "Kemarin malah ada yang rodanya copot satu pas lagi di lorong mi instan 'IndoMie'. Sampai *vertex*-nya geser itu keranjang." *Bip*. Deterjen. *Bip*. Kopi Kapal Angkasa.

Proses pemindaian berjalan lancar. Kasmawati bekerja dengan efisiensi mesin, tangannya bergerak cepat dan presisi. Baskoro memperhatikan layar monitor kasir, menampilkan daftar item dan total harga yang terus bertambah. "Fase *final rendering*," pikirnya.

Ketika semua barang sudah dipindai, Kasmawati menyebutkan totalnya. Baskoro membayar dengan kartu debitnya. Mesin EDC berbunyi, mencetak struk. "Transaksi selesai. *Render complete*," gumam Baskoro lega. Waktunya: 43 menit 12 detik. Anggaran: deviasi 1.8%. Sukses!

Sambil memasukkan belanjaannya ke dalam tas belanja ramah lingkungan (yang ia anggap sebagai *output container*), ia bertanya pada Kasmawati, "Ngomong-ngomong, Mbak Kasma, tahu kenapa lampu di lorong sabun tadi aneh sekali?"
Kasmawati mengangkat bahu sedikit. "Oh, Lorong 3? Itu memang fitur baru, Pak. Namanya 'Pencahayaan Dinamis Hemat Energi'. Katanya sih bagus buat lingkungan. Tapi kayaknya *driver*-nya belum stabil."

## Resolusi Akhir dan Bug Pascabelanja

Baskoro mendorong RodaGila 7000—yang kini kosong dan terasa ringan kembali—menuju pintu keluar. Ia merasa puas. Misi belanja bulanan berhasil diselesaikan sesuai parameter yang ditetapkan, meskipun dengan beberapa anomali tak terduga. Ia meninggalkan keranjang itu di tempat penitipan keranjang dekat pintu keluar, memberikan tepukan ringan pada pegangannya. "Sampai jumpa bulan depan, RodaGila. Semoga *patch* berikutnya memperbaiki *physics*-mu."

Ia melangkah keluar dari SuperLoka Polygonal, kembali ke dunia nyata yang... yah, terasa sedikit kurang *render*-nya dibandingkan supermarket tadi. Ia baru berjalan beberapa langkah menuju tempat parkir ketika sesuatu yang aneh terjadi. Lampu-lampu jalan di area parkir tiba-tiba berkedip serempak, lalu selama sepersekian detik, seluruh fasad bangunan SuperLoka Polygonal berubah menjadi kerangka garis hijau transparan, memperlihatkan struktur dalamnya, sebelum kembali normal. Seperti mode *wireframe* yang aktif sesaat.

"Hah?" Baskoro berhenti, mengucek matanya. "Efek samping belanja di sana atau...?"

Belum sempat ia menyelesaikan pikirannya, ia mendengar suara derit familiar di belakangnya. Ia menoleh. RodaGila 7000 yang tadi ia tinggalkan, kini bergerak perlahan keluar dari area penitipan keranjang, mengikutinya dengan kecepatan rendah namun pasti, rodanya yang sedikit miring membuatnya bergerak zig-zag pelan.

Baskoro menatap keranjang belanja otonom itu dengan campuran antara ngeri dan geli. "Oke... ini jelas *bug* baru. *Persistent object tracking*? Atau... jangan-jangan ini *loyalty program*?"

Keranjang itu terus mendekat, berhenti sekitar satu meter darinya, bergetar sedikit seolah menunggu perintah selanjutnya. Baskoro menghela napas panjang. Belanja bulanan di SuperLoka Polygonal tidak pernah sekadar belanja. Itu selalu sebuah petualangan dalam *debugging* realitas itu sendiri. Ia menatap keranjang itu. "Baiklah, RodaGila. Sepertinya kau ikut pulang denganku hari ini. Tapi awas kalau kau menabrak pot bunga di teras. *Collision mesh*-nya agak kompleks." Ia mulai berjalan lagi, dan keranjang itu dengan patuh mengikutinya, berderit lembut di bawah cahaya senja yang mulai turun. Perburuan piksel mungkin telah usai, tetapi simulasi absurd kehidupannya terus berlanjut.

---
**Illustration:** "A slightly frantic man in glasses (Baskoro Pixelar) desperately wrestling with a shopping cart (Keranjang RodaGila 7000) that is glitching halfway through a supermarket shelf stacked with brightly colored detergent boxes. Canned beans are spilling out from the glitched area. The supermarket lighting looks slightly unnatural, like a poor 3D render. The man is holding a small laser pointer aimed confusingly at the cart."