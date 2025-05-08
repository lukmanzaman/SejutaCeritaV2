# Perjalanan Terakhir Div Kelas Kontainer

## Halte Dengan Tingkat Spesifisitas Tinggi

Barnaby Finch memandang ujung jalan dengan tatapan yang biasanya diperuntukkan bagi politisi yang berjanji memperbaiki saluran air atau kuis televisi yang hadiah utamanya adalah satu set pemanggang roti bekas. Harapan ada di sana, samar-samar, tetapi terbungkus lapisan tebal skeptisisme dan sedikit keinginan untuk minum teh. Ia sedang menunggu bus nomor 42, sebuah entitas transportasi publik yang akhir-akhir ini lebih mirip Schrödinger's Cat daripada moda transportasi yang dapat diandalkan. Kadang ia ada, kadang tidak, dan seringkali, ia ada *dan* tidak ada secara bersamaan, tergantung pada siapa yang Anda tanya dan seberapa baru pembaruan firmware sistem tiket mereka.

Di sebelahnya, Agnes Periwinkle, seorang wanita yang usianya hanya bisa ditebak sebagai "lebih tua dari roti tawar yang baru ditemukan di belakang sofa," sedang merajut sesuatu yang tampak seperti pelindung teko teh dengan ukuran yang cukup untuk menampung seekor kuda poni kecil.

"Ini semua karena warna baru halte ini," gumam Agnes, jarum rajutnya berklotakan seperti gigi palsu yang longgar. "Beige pucat. Tidak heran bus-bus itu bingung. Mereka butuh warna yang lebih tegas. Merah marun, mungkin. Atau hijau botol. Sesuatu yang mengatakan, 'Berhenti di sini, dasar kau kotak logam berjalan!'"

Barnaby mengangguk sopan. Berdebat dengan Agnes tentang psikologi warna transportasi publik terasa seperti mencoba menjelaskan relativitas umum kepada seekor hamster – sia-sia dan kemungkinan besar berakhir dengan Anda digigit.

Kemudian ada Kevin. Kevin mengenakan kaus dengan tulisan "I speak fluent <div>" dan kacamata yang bingkainya lebih tebal dari buku telepon era pra-internet. Dia mondar-mandir di depan halte, sesekali mengetuk-ngetukkan jarinya di udara seolah sedang mengetik pada keyboard tak terlihat.

"Ini bukan warnanya, Bu Agnes," kata Kevin, berhenti sejenak untuk menyesuaikan kacamatanya. "Ini semua tentang *specificity*. Sistem baru yang diterapkan dewan kota... brilian, sungguh, tapi mungkin sedikit terlalu ambisius untuk infrastruktur yang ada. Mereka menggunakan semacam Cascading Style Sheet untuk mengatur segalanya."

"Cascading... apa?" tanya Barnaby, lebih karena ingin memecah keheningan daripada benar-benar penasaran.

"CSS! Cascading Style Sheets," Kevin menjelaskan dengan antusiasme seorang misionaris yang baru saja menemukan suku terpencil yang belum pernah mendengar tentang Wi-Fi gratis. "Bayangkan saja, setiap bus, setiap rute, setiap jadwal... semuanya diatur oleh aturan gaya. Seperti mendesain halaman web, tapi untuk... yah, bus." Dia menunjuk ke arah jalan. "Masalahnya adalah, kemungkinan ada konflik *rules*. Mungkin ada ID unik yang menimpa kelas umum, atau mungkin mereka menggunakan `!important` secara berlebihan pada aturan yang salah."

Agnes mendengus. "Omong kosong. Dulu, bus datang tepat waktu. Tidak ada omong kosong soal penting-tidak penting. Hanya ada bus, dan dia datang. Atau tidak."

## Ketika Selektor Menjadi Agak Terlalu Spesifik

Saat itulah sebuah bus muncul di tikungan. Atau lebih tepatnya, *sesuatu* yang menyerupai bus muncul. Warnanya tampak berkedip-kedip antara hijau limau standar dewan kota dan warna magenta yang begitu mencolok hingga bisa menyebabkan migrain pada bunglon. Papan penunjuk tujuannya juga tidak stabil, berganti-ganti antara "Nomor 42 - Pusat Kota," "Nomor 17 - Entah Kemana," dan sesekali menampilkan pesan samar seperti `Error 404: Destination Not Found` atau, yang paling membingungkan, `border-radius: 15px;`.

"Ah, ini dia!" seru Kevin. "Lihat? Ini pasti konflik antara kelas `.bus-standard-livery` dan mungkin ID `#special-route-override-tuesday`. Dan papan tujuannya... jelas ada masalah *rendering*. Mungkin properti `content` diatur dengan buruk."

Bus itu melambat, berdecit seperti seratus tikus yang menginjak rem secara bersamaan, dan berhenti di depan mereka. Pintu mendesis terbuka, mengungkapkan seorang pengemudi bernama Gary yang tampak seperti baru saja menjalani sesi terapi kejut tanpa anestesi. Matanya berputar liar.

"Naik atau tidak?" tanya Gary, suaranya serak. "Saya tidak yakin saya ini bus nomor berapa hari ini. Dashboard saya menampilkan sesuatu yang terlihat seperti kode sumber Geocities tahun 1998."

"Apakah Anda menuju Pusat Kota?" tanya Barnaby hati-hati.

Gary menatap layar di depannya. "Menurut `div#destination-display > span.current-route`... ya. Tapi ada juga komentar di kodenya yang bilang `<!-- TODO: Fix intermittent reality fluctuation -->`. Jadi, terserah Anda."

Agnes menggelengkan kepalanya. "Magenta. Warna yang tidak bisa dipercaya. Saya tidak akan naik."

Kevin mendekati sisi bus, menyipitkan matanya. "Menarik. Garis bodinya menggunakan `border: 1px solid #ccc;` tapi ada *override* aneh yang menambahkan `box-shadow: 0 0 15px rgba(255, 0, 255, 0.8);`. Itu menjelaskan cahaya magentanya!" Dia mengeluarkan ponselnya. "Mungkin saya bisa mencoba *inspect element* dari sini..."

"Jangan sentuh bus saya dengan alat digital Anda!" bentak Gary. "Terakhir kali seseorang mencoba itu, bus ini berubah menjadi rute 31 dan berakhir di pabrik pengolahan limbah!"

Barnaby tiba-tiba teringat sesuatu. Dia merogoh sakunya dan mengeluarkan selebaran kusut yang dia ambil dari perpustakaan kota pagi itu. Selebaran tentang lokakarya merajut gratis, tapi di baliknya ada cetakan kecil tentang inisiatif "Transformasi Transportasi Digital Cerdas" dari dewan kota. Di bagian paling bawah, hampir tidak terbaca, ada catatan kaki dengan simbol aneh – semacam kurung kurawal yang bergaya. Bunyinya: *"...implementasi CSS tingkat lanjut dapat menyebabkan efek tak terduga pada properti fisik objek selama periode penerapan kelas `.temporal-flux-active`..."*

Dia menunjukkannya pada Kevin. "Apakah ini... berarti sesuatu?"

Mata Kevin membelalak di balik kacamatanya yang tebal. "Kurung kurawal... kelas `temporal-flux-active`... Ya Tuhan! Itu bukan sekadar *deskripsi*! Itu *instruksi*! CSS ini... CSS ini tidak hanya *menggambarkan* bus, tapi *mengontrol* atribut fisiknya secara langsung! Ini... ini seperti *inline style* untuk realitas itu sendiri!"

## Properti Display Berubah Menjadi None

Keheningan canggung menyelimuti halte. Bahkan Agnes berhenti merajut. Gagasan bahwa sistem penjadwalan bus yang dirancang dengan buruk kini secara aktif memanipulasi hukum fisika terasa... yah, agak berlebihan, bahkan untuk standar birokrasi dewan kota.

"Jadi," kata Barnaby perlahan, "bus ini berubah warna dan nomor karena... sebaris kode?"

"Lebih buruk lagi!" seru Kevin. "Mungkin ada aturan global yang bertentangan! Mungkin seseorang menetapkan `body { color: magenta !important; }` di *stylesheet* utama sistem transportasi!"

"Saya bilang kan, magenta itu biang keladinya," gumam Agnes puas.

Gary menghela napas panjang. "Baiklah. Saya menyerah. Hari ini saya adalah Bus Dengan Krisis Identitas. Ada yang mau ke... mana saja yang ditampilkan selanjutnya?"

Kevin, dalam kepanikan teknologinya, melihat terminal informasi digital kecil di halte bus. Itu menampilkan waktu dan iklan layanan masyarakat yang membosankan. Tapi di sudut bawah, ada ikon kecil berbentuk roda gigi. Penasaran, dia menyentuhnya. Sebuah prompt perintah muncul.

"Ini dia!" pekik Kevin. "Antarmuka debug! Mungkin saya bisa menimpa aturan bus dari sini!" Dengan jari gemetar, dia mulai mengetik: `bus#current[status="confused"] { color: green; route: 42; destination: "Pusat Kota"; reality-flux: stable !important; }`

Layar terminal berkedip. Bus di depan mereka bergetar hebat. Warnanya berubah menjadi hijau yang menenangkan. Papan tujuannya terkunci pada "Nomor 42 - Pusat Kota".

"Berhasil!" seru Kevin.

"Tunggu," kata Gary, menunjuk ke dashboardnya. "Sekarang katanya saya adalah trem. Dan saya harus mengikuti rel yang... tidak ada."

Sebelum Kevin bisa mengetikkan perbaikan lagi, Agnes, yang sudah muak dengan semua omong kosong digital itu, berjalan ke arah terminal. "Sudah cukup!" katanya. Dia melihat layar, melihat kursor berkedip setelah perintah Kevin. Dengan jarum rajutnya, dia mulai menusuk-nusuk keyboard virtual di layar.

"Bu, jangan!" teriak Kevin.

Terlambat. Agnes, dengan ketidakpedulian agung terhadap sintaksis kode, telah mengetik sesuatu. Di layar muncul: `body { display: none; }`

Detik berikutnya, bus nomor 42 – atau trem, atau entitas transportasi kuantum apa pun itu – berkedip sekali, seperti gambar di televisi tua yang dimatikan, lalu lenyap. Menghilang begitu saja. Hanya menyisakan sedikit bau ozon dan keheningan yang memekakkan telinga.

Kevin menatap ruang kosong tempat bus tadi berada. Agnes kembali merajut, senyum tipis di wajahnya. Gary berdiri di trotoar, memegang cetakan manual yang baru saja keluar dari slot tiket, berjudul "Panduan Gaya Pengemudi v. 4.0.5 - Memahami Ketidakpermanenan".

Barnaby menghela napas. Dia melihat pemberitahuan digital yang langsung muncul di layar halte: "Layanan Bus 42 Untuk Sementara Tidak Tersedia Karena Kesalahan Penataan Tampilan Global. Mohon Maaf Atas Ketidaknyamanannya." Setidaknya, pikir Barnaby sambil mulai berjalan pulang, spasi antar huruf pada pemberitahuan itu tampak sempurna.

---
**Illustration:** "A bewildered man in a slightly shabby suit (Barnaby), a stern old lady knitting aggressively (Agnes), and a frantic tech-bro type (Kevin) staring at an empty space on a city street where a bus should be. The bus stop sign flickers with CSS code like `body { display: none; }`. In the background, a confused bus driver (Gary) holds a ridiculously thick technical manual titled 'Driver Style Guide v. 4.0.5'. The overall mood is absurdly mundane chaos, bright colours clashing slightly, sunny day."