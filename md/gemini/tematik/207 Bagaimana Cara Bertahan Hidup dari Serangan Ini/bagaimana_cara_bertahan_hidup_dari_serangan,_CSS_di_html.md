# Riwayat Warung Pak Bejo dan Badai Gaya Tak Diundang

Pak Bejo menatap nanar gerobak kerupuknya. Pagi ini, gerobak kesayangannya yang biasanya berwarna biru langit cerah dengan tulisan "Kerupuk Gurih Renyah Sejak 1998" berwarna putih solid (#FFFFFF), tiba-tiba saja menampilkan perilaku visual yang, terus terang saja, sangat tidak kooperatif. Warnanya kini berkedip-kedip antara merah muda neon (#FF69B4) dan hijau lumut kusam (#8FBC8F) dengan interval animation: blink 0.5s infinite alternate;. Lebih parah lagi, tulisan di sampingnya kini menggunakan font-family: 'Comic Sans MS', cursive; dengan efek text-shadow: 2px 2px 5px yellow;. Ini adalah penghinaan estetika tingkat tinggi.

Kota Koding Depok memang selalu punya kejutan. Di kota ini, spesifikasi teknis merembes ke dalam realitas sehari-hari seperti air hujan menembus atap bocor. Lampu lalu lintas tidak hanya merah, kuning, hijau; kadang-kadang mereka menampilkan Error 404: Green Light Not Found atau terjebak dalam infinite loop kuning. Pengumuman publik seringkali disiarkan melalui console.log() yang muncul sekilas di sudut pandang warga jika mereka cukup fokus. Tapi pagi ini, ada yang berbeda. Ini bukan sekadar glitch biasa. Ini terasa... disengaja. Terasa seperti ada seseorang, atau sesuatu, yang sedang iseng mengubah stylesheet global kota.

## ## Kekacauan Cascading di Gang Melati

"Astaga, Bejo!" Suara melengking itu milik Ibu Siti, tetangga sebelah rumah yang juga merangkap sebagai rival abadi dalam lomba kebersihan RT. Ibu Siti berlari tergopoh-gopoh, mukanya panik. Di tangannya tergenggam sebuah pot berisi sesuatu yang dulunya adalah Bonsai Beringin Juara Nasional miliknya. Sekarang, pohon mini itu berbentuk... bola sempurna. Daun, batang, akar, semuanya terkompresi paksa menjadi sebuah obyek bulat kehijauan, seolah seseorang menerapkan border-radius: 50%; width: 150px; height: 150px; object-fit: cover; pada aset paling berharganya.

"Bonsaiku, Jo! Bonsaiku jadi bola!" ratap Ibu Siti. "Ini pasti ulah si Iseng Digital itu lagi!"

Pak Bejo menghela napas. "Bukan glitch biasa ini, Bu. Ini lebih parah. Coba lihat gerobak saya. Rasanya ingin menangis tapi dalam format font-style: italic;."

Mereka berdua memandang berkeliling Gang Melati. Kekacauan visual merajalela. Pagar rumah Pak RT yang biasanya lurus kokoh (border: 2px solid black;) kini meliuk-liuk seperti animasi wave. Seekor kucing kampung (<cat id="oyen-01" class="stray domestic short-hair">) berjalan dengan gaya terpatah-patah, seolah setiap langkahnya diinterupsi oleh properti margin: 10px !important; yang diterapkan secara acak. Di ujung gang, Tugu Selamat Datang yang terbuat dari beton (<div class="monument concrete">) kini tampak semi-transparan (opacity: 0.6;) dan sedikit melayang di atas pondasinya (position: relative; top: -5px;).

"Ini... ini seperti serangan Cascading Style Saboteur," bisik Pak Bejo, mengingat istilah yang pernah ia dengar dari keponakannya yang kuliah di jurusan Teknik Informatika Absurditas Terapan.

"Siapa itu?" tanya Ibu Siti, masih mengelus-elus bonsai bulatnya.

"Entahlah, Bu. Legenda urban di kalangan programmer. Katanya sih, entitas iseng yang suka merusak tatanan visual dunia maya. Tapi... kok bisa sampai ke dunia nyata begini?" Pak Bejo menggaruk kepalanya yang tidak gatal, berharap menemukan cache solusi di sana. "Ini pasti karena ada yang pakai direktif !important secara berlebihan."

Percakapan mereka terhenti ketika tiba-tiba semua bayangan di gang itu memanjang secara tidak wajar ke arah barat, meskipun matahari baru saja terbit di timur. Seolah properti box-shadow global diatur ulang dengan nilai yang absurd (box-shadow: 100px 0px 5px rgba(0,0,0,0.5) !important;).

"Kita harus lakukan sesuatu, Jo!" seru Ibu Siti. "Sebelum rumah saya ikut-ikutan jadi bulat!"

## ## Divisi Debugging Darurat dan Sambal Pilihan

Pak Bejo setuju. Mereka memutuskan untuk melaporkan kejadian ini ke kantor Divisi Debugging Darurat (DDD) Kota Koding Depok, sebuah badan semi-pemerintah yang reputasinya... yah, bisa dibilang status: mixed.

Kantor DDD terletak di sebuah bangunan yang arsitekturnya tampak seperti hasil copy-paste yang gagal dari tiga template berbeda. Lobi utamanya memiliki lantai dengan pola checkerboard (background-image: repeating-linear-gradient(...)) yang membuat pusing, dan seorang resepsionis duduk di balik meja yang sesekali bergetar (animation: shake 0.2s linear infinite;) tanpa alasan jelas.

Setelah menunggu selama 45 menit (yang terasa seperti setTimeout(wait, 2700000)), mereka akhirnya dipanggil menghadap Petugas Debug Senior Kelas III, Bapak Purnomo Sintaksis. Beliau adalah pria paruh baya dengan kacamata tebal yang lensanya kadang menampilkan kode hex warna secara acak.

"Jadi," kata Pak Purnomo, mengetuk-ngetuk keyboard virtual yang hanya terlihat olehnya, "Anda melaporkan adanya anomali visual berskala lokal dengan potensi cascading effect?"

"Iya, Pak!" jawab Pak Bejo. "Gerobak saya jadi norak begini. Dan bonsai Ibu Siti..."

"Sudah bulat, Pak! Bulat!" potong Ibu Siti.

Pak Purnomo mengangguk pelan. "Hmm, menarik. Kami menerima beberapa laporan serupa pagi ini. Ada laporan tentang awan berbentuk tooltip, sungai yang alirannya menjadi reversed, dan seorang pejabat yang pidatonya tiba-tiba hanya bisa menggunakan font-variant: small-caps;. Kami menduga ini adalah akibat dari injeksi stylesheet ilegal pada root element realitas lokal."

"Lalu? Apa solusinya, Pak?" tanya Pak Bejo penuh harap.

Pak Purnomo tersenyum tipis. "Prosedur standarnya adalah kami akan membentuk tim investigasi, melakukan analisis DOM tree lingkungan terdampak, mengidentifikasi selector yang bermasalah, lalu mengajukan proposal override ke Dewan Pengawas Kode Etik Kota. Proses ini biasanya memakan waktu 3-6 bulan kerja, tergantung pada tingkat birokrasi dan jumlah merge conflict antar departemen."

Pak Bejo dan Ibu Siti saling pandang. Wajah mereka sama-sama menampilkan ekspresi 脸色:失望 (wajah: kecewa).

"Enam bulan?!" seru Ibu Siti. "Dalam enam bulan, mungkin saya sudah tinggal di dalam bola juga!"

"Tidak ada cara yang lebih cepat, Pak?" tanya Pak Bejo.

Pak Purnomo mengangkat bahu, yang menyebabkan bahunya sedikit bergeser ke kiri (transform: translateX(-10px);) sebelum kembali normal. "Kecuali jika Anda memiliki akses ke user agent stylesheet pribadi dengan prioritas tinggi, atau mungkin... inline style darurat."

Kecewa, Pak Bejo dan Ibu Siti meninggalkan kantor DDD. Hari semakin siang, dan kekacauan visual semakin menjadi-jadi. Beberapa bangunan di kejauhan tampak miring (transform: skewX(15deg);), dan suara klakson mobil terdengar seperti di-filter melalui efek pitch-shift.

Pak Bejo merasa lapar dan putus asa. Dia membuka kotak bekal yang selalu dibawanya. Nasi putih, tempe goreng, dan sebotol kecil sambal favoritnya: "Sambal Selector Sakti". Sambal ini terkenal pedasnya nendang, dan punya nama yang aneh. Pak Bejo menyukainya karena rasanya yang unik, perpaduan cabai rawit, bawang, terasi, dan entah apa lagi resep rahasianya.

Saat ia membuka botol sambal, aroma pedas yang khas langsung menyeruak. Tiba-tiba, sesuatu yang aneh terjadi. Warna gerobak kerupuknya yang tadi berkedip-kedip, mendadak stabil menjadi warna biru langit aslinya di area sekitar botol sambal yang terbuka. Tulisan "Kerupuk Gurih Renyah" kembali ke font-family: Arial, sans-serif; dan text-shadow-nya menghilang.

Pak Bejo ternganga. Dia menggerakkan botol sambal itu. Area yang kembali normal ikut bergerak, seperti sebuah kuas yang menghapus efek aneh tersebut.

"Bu Siti! Lihat ini!" seru Pak Bejo.

Ibu Siti mendekat, matanya membelalak. "Apa itu, Jo?"

"Sambal saya! Sambal Selector Sakti! Sepertinya... sepertinya ini bisa melawan efek aneh itu!"

Pak Bejo, dengan tangan sedikit gemetar, mencolek sedikit sambal dengan jarinya dan mengoleskannya pada salah satu roda gerobaknya yang tadinya berputar dengan kecepatan tidak normal (animation: spin 3s linear infinite;). Seketika, roda itu berhenti berputar liar dan kembali normal.

"Luar biasa!" pekik Ibu Siti. "Coba oleskan ke bonsai saya, Jo! Cepat!"

Dengan hati-hati, Pak Bejo mengoleskan sedikit Sambal Selector Sakti ke permukaan bonsai bulat Ibu Siti. Perlahan tapi pasti, bentuk bola itu mulai mengendur. Daun-daun mulai terlihat lagi, batang kembali tegak. Dalam beberapa menit, bonsai itu kembali ke bentuk aslinya, meskipun sedikit layu dan berbau sambal.

Ibu Siti memeluk bonsainya dengan haru. "Sambalmu ini ajaib, Jo! Namanya benar-benar sakti!"

Pak Bejo menatap botol sambal di tangannya. Sambal Selector Sakti. Mungkin namanya bukan sekadar gimmick pemasaran. Mungkin sambal ini benar-benar memiliki kemampuan untuk menarget dan meng-override style rule yang paling bandel sekalipun. Sebuah inline style dalam bentuk kuliner.

## ## Legenda Penenun Web Jahat dan Tugu Tag

Saat mereka berdua merayakan penemuan tak terduga ini, Pak Bejo teringat sebuah cerita lama yang pernah didengarnya dari kakeknya, seorang 'Arsitek Struktur Informasi' generasi pertama di Kota Koding Depok. Cerita tentang Penenun Web Jahat.

Konon, pada masa awal pembentukan 'struktur' kota, ada seorang Penenun Web yang sangat berbakat namun juga sangat arogan. Dia mampu menenun kode visual yang indah, tetapi dia terobsesi dengan kontrol absolut atas tampilan segala sesuatu. Dia mulai menyalahgunakan direktif !important pada setiap aturan gaya yang dibuatnya, menimpa semua desain lain dan menciptakan kekacauan estetika. Para Penenun Web lain mencoba menasihatinya, tetapi dia tidak mau mendengar. Akhirnya, dalam sebuah sidang kode etik yang dramatis (yang menurut legenda melibatkan debat sengit tentang penggunaan float versus flexbox), dia diusir dari komunitas dan stylesheet-nya yang berbahaya disegel di lokasi yang tidak diketahui.

"Jangan-jangan," gumam Pak Bejo, "kekacauan ini disebabkan oleh stylesheet si Penenun Jahat yang entah bagaimana bocor atau aktif kembali?"

"Terus bagaimana kita menghentikannya, Jo?" tanya Ibu Siti, kini lebih tenang setelah bonsainya selamat. "Sambalmu ini hebat, tapi kita tidak mungkin mengolesi seluruh kota."

Pak Bejo berpikir keras. Jika ini adalah serangan stylesheet global, pasti ada titik pusat penyebarannya. Sesuatu yang berfungsi sebagai root atau anchor dari mana gaya-gaya aneh ini 'mengalir' (cascade). Matanya tertuju ke pusat kota, ke arah Tugu Tag <Tugu />, monumen paling ikonik di Kota Koding Depok. Tugu itu berbentuk kurung sudut raksasa (< >) yang terbuat dari logam mengkilap.

"Tugu Tag!" seru Pak Bejo. "Itu pasti pusatnya! Itu adalah elemen paling dasar dalam DOM tree kota kita. Jika kita bisa menetralisir efek di sana, mungkin seluruh kota akan kembali normal."

Ide itu terdengar gila, tetapi dalam situasi di mana bonsai bisa menjadi bola dan gerobak kerupuk berdisko, kegilaan adalah logika baru. Mereka memutuskan untuk pergi ke Tugu Tag, berbekal sisa Sambal Selector Sakti.

## ## Misi Menuju Pusat Gaya

Perjalanan menuju pusat kota adalah tantangan tersendiri. Jalanan aspal kini memiliki properti display: flex; flex-direction: column;, membuat mobil-mobil bertumpuk secara vertikal. Pak Bejo dan Ibu Siti harus berjalan kaki, menyusuri trotoar yang kadang-kadang menerapkan float: left; atau clear: both; secara tiba-tiba, memaksa mereka melompat atau berpegangan pada tiang lampu yang warnanya terus berubah (filter: hue-rotate(180deg);).

Mereka melewati sebuah taman kota di mana semua bangku taman (<bench>) kini memiliki position: absolute; top: 50px; left: 50px;, melayang canggung di udara. Anak-anak yang bermain di sana tampak kebingungan karena ayunan (<swing>) bergerak dengan timing function ease-in-out-back, memberikan sensasi sentakan yang tidak menyenangkan.

Pak Bejo sesekali mengoleskan sedikit sambal ke sol sepatunya untuk mendapatkan traction: stable !important; sementara Ibu Siti menggunakan daun pisang yang diolesi sambal sebagai perisai visual sementara (filter: none !important;).

Akhirnya, mereka tiba di Alun-Alun Kode, tempat Tugu Tag <Tugu /> berdiri megah. Atau setidaknya, biasanya megah. Kini, tugu itu dikelilingi oleh aura visual yang berdenyut (box-shadow: 0 0 20px 10px rgba(255, 0, 255, 0.7) inset !important;) dan permukaannya menampilkan teks berjalan (<marquee>) berisi kode CSS yang kacau dan sesekali diselingi emoji terong (🍆).

"Itu dia sumber masalahnya!" kata Pak Bejo. "Kita harus mendekat dan mengoleskan sambal ini ke dasarnya."

Namun, mendekati tugu tidak mudah. Area di sekitarnya dipenuhi anomali z-index. Beberapa merpati terbang menembus bangunan seolah bangunan itu tidak ada (z-index: -1;), sementara selembar koran bekas melayang di depan pandangan mereka, menutupi segalanya (z-index: 9999 !important;).

"Bagaimana cara kita melewatinya?" tanya Ibu Siti cemas.

Pak Bejo melihat gerobak kerupuknya, yang kini sudah stabil berkat lapisan tipis sambal di beberapa bagian. Dia mendapat ide. "Kita gunakan gerobak ini sebagai perisai rendering! Olesi seluruh permukaannya dengan sambal!"

Mereka berdua bekerja cepat, mengoleskan sisa Sambal Selector Sakti ke seluruh permukaan gerobak Pak Bejo. Gerobak itu kini memancarkan aura normalitas yang samar, menolak efek-efek aneh di sekitarnya. Dengan gerobak didorong di depan mereka, mereka perlahan maju menembus kekacauan z-index dan position: sticky; yang menjengkelkan.

Akhirnya, mereka mencapai dasar Tugu Tag <Tugu />. Pak Bejo, dengan sisa-sisa sambal terakhir di ujung jarinya, mengoleskannya tepat di bagian logam tempat tugu itu menyentuh tanah.

Seketika, denyutan ungu di sekitar tugu meredup. Teks berjalan di permukaannya menghilang. Efek !important yang agresif itu seolah kehilangan daya cengkeramnya.

Perlahan, seperti riak air yang tenang, normalitas mulai menyebar kembali ke seluruh Kota Koding Depok. Bangunan kembali tegak, warna-warna kembali stabil, kucing Oyen berjalan normal, dan bayangan kembali sesuai dengan posisi matahari. Di kejauhan, mereka bisa mendengar suara klakson mobil yang normal dan teriakan lega dari warga.

Pak Bejo dan Ibu Siti terduduk lemas di samping gerobak kerupuk yang kini berbau sambal terasi. Mereka berhasil. Badai gaya tak diundang itu telah reda.

## ## Epilog: Kerupuk Coder dan Permintaan Sambal

Kota Koding Depok kembali ke tingkat absurditas normalnya. Penyebab pasti serangan Cascading Style Saboteur tidak pernah terungkap. Apakah itu ulah Penenun Web Jahat? Glitch kuantum? Atau hanya seseorang yang lupa menutup tag </style>? Tidak ada yang tahu pasti.

Namun, Pak Bejo menjadi pahlawan lokal dadakan. Kisah tentang penjual kerupuk yang mengalahkan kekacauan visual dengan sambal menyebar seperti viral function. Dia dijuluki "Kerupuk Coder". Gerobaknya, meskipun sedikit berbau sambal permanen, kini menjadi ikon ketahanan visual.

Sambal Selector Sakti, yang diproduksi oleh sebuah pabrik kecil di pinggiran kota yang bahkan tidak memiliki website (presence: offline;), mendadak menjadi barang paling dicari. Orang-orang membelinya bukan hanya untuk rasa pedasnya, tetapi juga sebagai 'asuransi' terhadap anomali styling di masa depan. Harganya melambung tinggi di marketplace lokal.

Pak Bejo sendiri tetap rendah hati. Dia kembali berjualan kerupuk setiap hari, meskipun sekarang dia selalu membawa botol Sambal Selector Sakti ekstra, untuk berjaga-jaga. Kadang-kadang, jika ada glitch kecil—misalnya, lampu teras rumahnya tiba-tiba menjadi color: papayawhip;—dia hanya perlu membuka tutup botol sambalnya sebentar, dan masalah pun teratasi.

Ibu Siti berhasil memenangkan kembali gelar Juara Nasional Bonsai tahun berikutnya, meskipun juri sempat berkomentar tentang aroma samar terasi pada pohonnya. Dia dan Pak Bejo kini menjadi sahabat karib, terikat oleh pengalaman absurd menyelamatkan kota dengan bumbu dapur.

Dan di suatu tempat, mungkin di balik firewall realitas yang paling dalam, Cascading Style Saboteur—atau apapun itu—mungkin sedang merencanakan serangan berikutnya. Mungkin kali ini menggunakan properti grid atau variabel custom yang lebih canggih. Tapi untuk saat ini, Kota Koding Depok aman, berkat keberanian seorang penjual kerupuk dan sebotol sambal dengan nama yang sangat tepat.

---

**Illustration:** "A slightly bewildered middle-aged Indonesian man (Pak Bejo) standing next to his modest food cart ('Gerobak Kerupuk'). The cart is mitad blue, mitad chaotically blinking neon pink and green with distorted Comic Sans text. In the background, buildings are slightly skewed ('transform: skewX(15deg);'), a cat walks with glitchy margins ('margin: 10px !important;'), and a prize-winning Bonsai tree held by a worried woman (Ibu Siti) is shaped like a perfect green sphere ('border-radius: 50%;'). Pak Bejo is holding up a small, unassuming glass bottle labeled 'Sambal Selector Sakti', which seems to emit a faint aura normalizing the area immediately around it. The overall style is mundane Indonesian life mixed with jarring digital/CSS visual glitches, presented with subtle humor."
