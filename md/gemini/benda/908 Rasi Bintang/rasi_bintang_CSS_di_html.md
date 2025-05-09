# Algoritma Langit Malam Van Java

Raditya Pangkasastro, atau Radit bagi mereka yang cukup berani menyingkat namanya yang terdengar seperti campuran gelar bangsawan dan obat sakit kepala, telah mencapai kesimpulan yang tak terhindarkan: alam semesta dijalankan pada semacam kerangka kerja CSS yang ditulis dengan buruk. Ini bukan metafora. Bukan pula efek samping dari terlalu banyak mengonsumsi minuman energi rasa buah naga sintetis yang sedang populer di kalangan *programmer* yang kurang tidur. Ini, Radit yakin seyakin-yakinnya bahwa tombol *Caps Lock* selalu aktif saat kau paling tidak membutuhkannya, adalah fakta harfiah kosmik.

Semuanya dimulai beberapa bulan lalu, setelah insiden klien terakhirnya yang bersikeras bahwa logo perusahaan mereka harus berputar 360 derajat setiap kali kursor *mouse* melayang di atasnya, sambil memutar lagu tema serial TV tahun 80-an yang hak ciptanya diragukan. Setelah menghabiskan tiga hari penuh perjuangan melawan properti `transform`, `transition`, dan kewarasan dirinya sendiri, Radit memutuskan karir sebagai *freelance web designer* tidak sepadan dengan risiko aneurisma dini. Ia mengundurkan diri dari dunia digital dan, dalam upaya mencari ketenangan analog, beralih ke hobi kakeknya: menatap langit malam dari balkon apartemennya yang sempit di lantai 17 sebuah bangunan yang arsitekturnya tampak terinspirasi oleh tumpukan kotak sepatu yang kelelahan.

Kakeknya, seorang pria eksentrik yang mengklaim pernah berkorespondensi dengan alien melalui telegraf (klaim yang selalu dibantah oleh layanan pos setempat), mewariskan sebuah teleskop kuningan besar yang tampak lebih cocok menjadi properti film bajak laut steampunk daripada alat astronomi serius. Teleskop itu berat, berornamen rumit, dan memiliki satu tombol tambahan misterius di samping fokusnya, berlabel samar "Inspeksi Elemen". Radit selalu menganggapnya sebagai lelucon khas kakeknya yang aneh.

## Kegelisahan Rasi Bintang Biduk

Malam itu, Radit sedang mencoba melacak rasi bintang Biduk, atau Ursa Major jika ingin terdengar lebih ilmiah dan kurang seperti nama merek panci. Langit Jakarta, seperti biasa, lebih menyerupai sup keruh cahaya kota daripada kanvas hitam bertabur berlian. Namun, melalui lensa teleskop tua itu, bintang-bintang tampak lebih jelas, meski sedikit... goyah.

Bukan goyah karena getaran gedung atau tangannya yang gemetar karena kafein. Bintang Dubhe dan Merak, dua bintang penunjuk di ujung "gayung" Biduk, tampak sedikit... tidak sejajar. Seperti elemen `div` yang diberi `margin-left: 1px;` terlalu banyak di satu sisi. Radit mengucek matanya. Mungkin hanya kelelahan. Ia menyesap kopi dari cangkir bertuliskan "/* TODO: Minum Kopi */" – hadiah dari mantan rekan kerjanya.

Tapi keanehan itu tidak hilang. Semakin lama ia menatap, semakin jelas terlihat. Bintang-bintang lain di konstelasi itu juga tampak sedikit berantakan. Alkaid, bintang di ujung gagang gayung, seolah memiliki `padding-bottom` negatif, membuatnya sedikit lebih rendah dari yang seharusnya.

"Ini tidak mungkin," gumam Radit. "Ini seperti... seperti *layout* yang rusak."

Ia teringat pada buku panduan bintang tua milik kakeknya, sebuah volume berjilid kulit retak yang terselip di antara tumpukan buku resep masakan Padang dan manual perbaikan mesin tik. Radit mengambil buku itu, debunya beterbangan seperti *sprite* CSS yang gagal dimuat. Di halaman tentang Ursa Major, di samping diagram konstelasi yang digambar tangan, terdapat anotasi tulisan tangan kakeknya yang rapi namun sedikit miring.

`#ursa-major-container { display: grid; grid-template-areas: "dubhe merak ." ". . phecda" "alioth mizar alkaid"; gap: 10px; /* Penyesuaian diperlukan untuk kompatibilitas antar-galaksi */ }`

Di bawahnya, lebih banyak lagi kode aneh:

`#dubhe { grid-area: dubhe; color: var(--star-color-bright); animation: slight-wobble 5s infinite ease-in-out; }`
`#merak { grid-area: merak; opacity: 0.98; /* Sedikit redup, mungkin perlu di-debug */ }`
`#alkaid { grid-area: alkaid; position: relative; bottom: -3px; /* Bug minor, abaikan sementara */ }`

Radit ternganga. Ini bukan anotasi astronomi. Ini... CSS. Kode CSS yang menjelaskan posisi dan tampilan bintang-bintang di rasi Biduk. Jantungnya berdebar lebih kencang daripada *loop* `while(true)` tanpa kondisi berhenti. Apakah kakeknya hanya seorang eksentrik, atau... jenius gila yang menemukan rahasia alam semesta?

## Debugging Alam Semesta dan Kopi Mencurigakan

Keesokan harinya, Radit mencoba menjelaskan penemuannya kepada Wulan, tetangganya di seberang lorong. Wulan adalah seorang insinyur mesin kopi presisi tinggi yang menghabiskan hari-harinya berurusan dengan tekanan bar, suhu air yang presisi hingga desimal ketiga, dan pengguna yang panik karena mesin seharga mobil kecil mereka gagal menghasilkan busa susu yang sempurna. Ia adalah lambang pragmatisme dan skeptisisme, dibungkus dalam overall kerja yang selalu sedikit ternoda bubuk kopi.

"Jadi," kata Radit, sambil menunjukkan buku kakeknya dengan antusiasme seorang konspirator. "Kau lihat? Rasi bintang itu bukan sekadar bola gas raksasa yang terbakar miliaran kilometer jauhnya. Itu adalah elemen-elemen visual, diatur oleh stylesheet kosmik! Semalam aku melihat Ursa Major, *layout*-nya agak rusak. Alkaid itu `position: relative; bottom: -3px;` dari posisi seharusnya!"

Wulan menatap Radit datar, sambil mengaduk cangkir kopinya sendiri – ramuan eksperimental pagi itu yang berbau samar seperti kapulaga dan ban terbakar. "Radit," katanya pelan, "Kau yakin tidak salah minum kopi? Atau mungkin kau butuh liburan. Yang jauh. Sangat jauh."

"Tapi ini nyata, Wulan! Lihat kode ini!" Radit menunjuk halaman buku.

Wulan mendekat, menyipitkan matanya. "Hmm, sintaksnya lumayan rapi," akunya enggan. "Tapi ini pasti lelucon rumit dari kakekmu. Mungkin dia juga mantan *programmer* yang frustrasi?"

"Kakekku pensiunan ahli telegraf!" seru Radit. "Satu-satunya kode yang dia tahu adalah Morse!"

"Mungkin dia belajar CSS dari alien telegrafisnya?" Wulan mengangkat bahu, menyesap kopinya, dan sedikit meringis. "Oke, kopi pagi ini mungkin terlalu kuat. Aku mulai melihat titik-titik ungu kecil."

Radit menghela napas. Menjelaskan hal ini akan lebih sulit daripada mencoba membuat Internet Explorer 6 merender `border-radius` dengan benar. Namun, ia tidak menyerah. Malam-malam berikutnya, ia menghabiskan waktunya di balkon, teleskop diarahkan ke langit, buku kakeknya terbuka di samping laptopnya. Ia mulai "menginspeksi" rasi bintang lain.

Orion? Sabuknya (`#orion-belt { display: flex; justify-content: space-between; }`) tampak sempurna, tapi Betelgeuse (`#betelgeuse { color: #FF4500; /* Warna agak pudar, periksa variabel */ }`) sedikit lebih oranye dari biasanya. Pleiades? Gugus bintang itu tampak seperti sekumpulan `<span>` kecil yang diberi `float: left;` tanpa `clear: both;` yang benar, menyebabkan sedikit tumpang tindih visual pada malam-malam tertentu.

Narasinya sendiri mulai berubah. Ia tidak lagi melihat bintang, nebula, dan galaksi. Ia melihat `<div>`, `<span>`, `id`, `class`, properti `z-index` yang saling bertabrakan, dan *bug rendering* skala kosmik. Langit malam menjadi *browser* raksasa, dan ia adalah satu-satunya *developer* yang menyadari ada sesuatu yang salah dengan *frontend*-nya.

Semakin dalam ia menyelami "kode" langit, semakin ia merasa diawasi. Kadang-kadang, saat ia sedang asyik mencatat properti CSS Sirius (`#sirius { font-weight: bold; text-shadow: 0 0 5px #FFFFFF; }`), koneksi internetnya tiba-tiba melambat hingga kecepatan modem *dial-up* era purba. Di lain waktu, kursor *mouse*-nya di layar laptop bergerak sendiri sebentar, seolah ada tangan tak terlihat yang mencoba mengambil alih.

Wulan, meskipun skeptis, mulai memperhatikan hal-hal kecil yang aneh. Kucingnya, si Gembul, yang biasanya terikat gravitasi seperti batu bata, suatu sore ditemukan melayang sekitar dua sentimeter di atas sofa, mendengkur dengan damai seolah itu hal paling normal di dunia. Ketika Wulan mencoba menyentuhnya, Gembul jatuh kembali ke sofa dengan bunyi 'pluk' lembut. "Mungkin hanya gas perut," gumam Wulan, meskipun ia tahu kucing tidak biasanya menghasilkan gas yang cukup untuk levitasi.

Lalu, suatu malam, saat Radit sedang menatap konstelasi Crux (Salib Selatan) dan mencatat kemungkinan penggunaan `transform: rotate(45deg);` pada salah satu bintangnya, layar laptopnya berkedip hitam. Sesaat kemudian, muncul sebuah antarmuka login yang sangat minimalis, dengan latar belakang abu-abu korporat dan kolom input untuk "Nomor Identifikasi Birokratik Universal" dan "Kata Sandi Tingkat Akses Gamma". Di bawahnya, sebuah pesan kecil berkedip:

`PERINGATAN: Terdeteksi akses tidak sah ke Stylesheet Alam Semesta Sektor 7G. Harap identifikasi diri Anda atau sesi Anda akan dihentikan secara paksa (dan mungkin sedikit menyakitkan).`

Radit menelan ludah. Ini jelas bukan *popup* iklan biasa.

## Intervensi Birokrasi Kosmik

Sebelum Radit bisa memutuskan apakah harus mencoba menebak kata sandi ("admin"? "password123"?) atau mencabut kabel laptopnya dan lari ke luar negeri, sesosok makhluk muncul begitu saja di balkonnya. Bukan melalui pintu, bukan melompat dari atap. Ia hanya... *muncul*, seperti elemen `<div>` yang properti `display`-nya baru saja diubah dari `none` menjadi `block`.

Makhluk itu humanoid, tetapi dengan cara yang membuatmu curiga perancangnya kehabisan ide di tengah jalan. Tingginya sekitar dua meter, mengenakan seragam abu-abu kusam yang tampak dijahit dari bahan taplak meja bekas. Di dadanya tersemat lencana aneh berbentuk kurung kurawal `{}` dengan tulisan kecil "Divisi Penyelarasan Estetika Universal (DPEU)". Wajahnya panjang, ekspresinya datar seperti halaman HTML tanpa CSS, dan matanya berkedip tidak sinkron.

"Selamat malam, Unit Biologis Karbon 774-B, juga dikenal sebagai Raditya Pangkasastro," kata makhluk itu dengan suara monoton yang terdengar seperti pembaca layar yang bosan. "Saya Jendral Gorp, Sub-Direktur Pelaksana Departemen Penyelarasan Estetika Universal, Divisi Pemeriksaan Properti Visual Minor. Kami mendeteksi aktivitas pengamatan yang tidak biasa terhadap *framework* visual lokal Anda."

Radit hanya bisa melongo. "Jen... Jendral Gorp? DPEU?"

"Benar," kata Jendral Gorp, mengeluarkan sebuah *clipboard* digital yang tampak setebal kamus. "Kami bertanggung jawab memastikan konsistensi visual di seluruh kuadran ini. Termasuk, namun tidak terbatas pada, penempatan bintang, palet warna nebula, kecepatan animasi rotasi planet, dan memastikan *padding* yang cukup antara galaksi untuk menghindari tabrakan visual yang tidak sedap dipandang."

"Jadi... CSS kosmik itu nyata?" tanya Radit, setengah tak percaya, setengah merasa dibenarkan.

"Kami lebih suka menyebutnya Kerangka Penataan Semesta Terdistribusi atau KPST," koreksi Jendral Gorp. "Istilah 'CSS' agak... terdegradasi di kalangan profesional. Terlalu banyak *!important*." Ia berdeham. "Unit 774-B, kami menghargai keingintahuan Anda, tetapi mengamati kode sumber secara langsung tanpa otorisasi Tingkat Delta adalah pelanggaran serius terhadap Protokol Visual Universal pasal 1138, sub-pasal c. Terutama menggunakan..." Jendral Gorp menunjuk teleskop Radit dengan jari panjang kurus. "...perangkat inspeksi warisan yang tidak terdaftar itu."

"Tombol 'Inspeksi Elemen'?" Radit menunjuk tombol misterius itu.

"Tepat. Itu adalah artefak dari era *debugging* awal pasca-Big Bang. Sangat tidak stabil. Seharusnya sudah dihancurkan ribuan tahun lalu, tapi birokrasi, Anda tahu..." Jendral Gorp menghela napas kosmik. "Pergeseran minor pada Ursa Major yang Anda amati itu, misalnya, adalah *bug* kecil yang sedang kami tangani. Seseorang secara tidak sengaja mengetik `margin-bottom: 3px` bukannya `margin-bottom: 0;` pada elemen `#alkaid`. Kami sedang menunggu *deployment hotfix* pada siklus pemeliharaan berikutnya."

"Tapi... tapi ini luar biasa!" seru Radit. "Ini berarti kita bisa..."

"Tidak bisa," potong Jendral Gorp tegas. "KPST adalah sistem yang sangat kompleks dan rapuh. Satu perubahan kecil yang salah dapat menyebabkan efek riak yang tak terduga. Bayangkan jika seseorang secara tidak sengaja mengubah `gravity: 9.8m/s²;` menjadi `gravity: none;` pada *stylesheet* planet ini? Kekacauan."

Radit merinding membayangkannya. Tapi rasa ingin tahunya lebih besar. "Bagaimana dengan buku kakekku? Bagaimana dia bisa tahu semua ini?"

Jendral Gorp memeriksa *clipboard*-nya. "Ah, Unit Eksperimental G-7, alias 'Kakek Telegrafis'. Dia secara tidak sengaja menemukan *backdoor* ke dokumentasi sistem saat mencoba mengirim pesan Morse ke rasi Cygnus. Kami membiarkannya, menganggapnya sebagai *sandbox* lokal yang tidak berbahaya. Sebagian besar 'kodenya' sebenarnya hanya komentar dan spekulasi yang salah."

## Bug Beruang Ungu dan Kekuatan Kopi

Radit merasa sedikit kecewa, tapi juga lega. Jadi kakeknya tidak sepenuhnya benar, tapi juga tidak sepenuhnya salah. Dan alam semesta memang dijalankan oleh sesuatu yang mirip CSS, diawasi oleh birokrat antargalaksi yang kaku.

"Jadi, apa yang harus saya lakukan sekarang?" tanya Radit.

"Hentikan penggunaan perangkat inspeksi itu," kata Jendral Gorp. "Kembali ke pengamatan visual standar. Abaikan anomali minor. Dan demi Kerapian Universal, jangan pernah mencoba mengedit apapun." Jendral Gorp tampak siap untuk *dematerialize* saat Radit, dalam gerakan kikuk karena gugup, tersandung kabel laptopnya. Tangannya terulur untuk menahan diri, dan secara tidak sengaja menekan... tombol "Inspeksi Elemen" di teleskopnya.

Teleskop itu, yang kebetulan masih mengarah ke Ursa Major, mengeluarkan bunyi 'bip' pelan. Di langit, bintang Mizar dan Alcor, bintang ganda di gagang Biduk, tiba-tiba berkedip terang, lalu berubah warna menjadi... ungu neon.

Jendral Gorp membeku. Matanya yang biasanya tidak sinkron kini melebar sinkron. "Apa... apa yang kau lakukan?" desisnya.

"Aku... aku tidak sengaja!" panik Radit.

Layar laptop Radit, yang masih menampilkan antarmuka login DPEU, kini dipenuhi pesan *error* merah menyala:

`ERROR 503: Style Conflict Detected. Property 'color' pada #mizar, #alcor tidak valid. Fallback ke Default Darurat 'ungu-neon-yang-menyilaukan'.`
`WARNING: Perubahan tidak sah menyebar melalui Dependency Graph. Mempengaruhi semua elemen dengan class '.beruang'.`
`STATUS: Menerapkan perubahan pada instance terikat secara gravitasi...`

"Oh tidak," bisik Jendral Gorp. "Tidak, tidak, tidak. Ini akan mempengaruhi semua beruang!"

Benar saja, ponsel Radit mulai berdering. Panggilan dari Wulan.
"RADIT!" suara Wulan terdengar panik di ujung sana. "Kau tidak akan percaya ini! Aku sedang menonton dokumenter alam liar, dan semua beruang kutub... mereka berubah jadi ungu! Ungu neon! Dan mereka mulai berjalan mundur!"

Radit menatap Jendral Gorp dengan ngeri. Jendral Gorp balas menatap, wajahnya kini berwarna abu-abu yang lebih pucat dari biasanya.

"Ini bencana!" seru Jendral Gorp. "Perubahan ini akan masuk ke *cache* permanen dalam... oh, sekitar sepuluh menit waktu standar bumi! Kita harus mengembalikannya!"

"Bagaimana?!" tanya Radit.

"Aku tidak tahu! Tombol itu seharusnya hanya membaca properti, bukan menulisnya! Ini *bug* warisan yang parah!" Jendral Gorp mondar-mandir di balkon sempit itu, hampir menabrak jemuran Radit. "Kita perlu mengakses konsol *override*, tapi aku butuh otorisasi Tingkat Omega!"

Radit berpikir cepat. Otaknya yang terbiasa *debugging* panik mulai bekerja. "Tunggu, buku kakekku! Mungkin ada sesuatu di sana!"

Ia membuka buku tua itu lagi, mencari halaman Ursa Major. Ada bagian kecil yang robek di sudut bawah. Ia tidak pernah memperhatikannya sebelumnya. Tapi di halaman sebelumnya, ada catatan kaki kecil: "Untuk *reset* darurat properti visual lokal, lihat Lampiran Gamma-7 (jika tidak hilang dimakan ngengat arsip)."

Lampiran Gamma-7? Radit membolak-balik halaman belakang yang tipis dan rapuh. Tidak ada lampiran.

"Hilang!" seru Radit putus asa.

"Tentu saja hilang!" gerutu Jendral Gorp. "Manajemen dokumen kami terkenal buruk sejak Era Quark Awal."

Waktu berjalan. Di TV di dalam apartemen Radit, berita kilat menunjukkan panda-panda di kebun binatang Beijing kini berwarna ungu neon dan mencoba memanjat pohon bambu secara terbalik.

Tiba-tiba, Wulan muncul di pintu balkon Radit, membawa secangkir kopi yang baru diseduh. "Aku tidak tahu apa yang terjadi," katanya, masih terguncang, "tapi aku pikir kita semua butuh kopi." Asap dari cangkir itu berputar membentuk pola aneh yang samar-samar menyerupai... kurung kurawal?

Radit menatap asap itu, lalu ke buku kakeknya, lalu ke halaman robek. Sesuatu terlintas di benaknya. "Wulan, kopimu! Kopi pagimu tadi membuatmu melihat titik-titik ungu, kan?"

"Uh, ya?" Wulan mengerutkan kening. "Kenapa?"

"Dan kopi ini," Radit menunjuk cangkir baru, "asapnya..." Ia mengambil buku kakeknya. Ia meletakkan sudut halaman yang robek di samping cangkir Wulan. Pola asap kopi itu... cocok dengan robekan di buku!

"Ini dia!" seru Radit. "Lampiran Gamma-7! Bukan teks, tapi... resep kopi?!"

Di bawah pola asap yang kini lebih jelas, tampak tulisan tangan samar di dasar cangkir yang baru kosong sebagian: `/* Override Lokal: campurkan bubuk kopi X, ekstrak bunga Y, dan sedikit antimateri (opsional). Aduk berlawanan arah jarum jam. */`

"Antimateri?!" seru Wulan dan Jendral Gorp bersamaan.

"Mungkin bagian opsionalnya penting?" tebak Radit. "Wulan, kau punya bahan-bahan ini?"

Wulan berpikir sejenak. "Bubuk Kopi X itu merek murah dari supermarket. Ekstrak Bunga Y... aku pakai itu untuk membersihkan kerak mesin kemarin. Antimateri... well, aku tidak punya itu, tapi aku punya pemanis buatan eksperimental baru yang rasanya agak... kosong."

"Cukup!" kata Jendral Gorp. "Cepat buat ramuannya!"

Dengan panik, Wulan berlari ke dapurnya, kembali beberapa saat kemudian dengan secangkir kecil cairan berwarna kecoklatan yang berbau lebih aneh dari biasanya. Jendral Gorp menatapnya curiga. "Kau yakin ini aman?"

"Relatif," jawab Wulan.

Radit mengambil cangkir itu. "Bagaimana cara menerapkannya?"

Jendral Gorp menunjuk teleskop. "Tuangkan ke lensa okuler! Itu satu-satunya *input* yang kita punya sekarang!"

Dengan tangan gemetar, Radit menuangkan kopi eksperimental Wulan ke lensa teleskop tua itu. Cairan itu mendesis dan mengeluarkan asap ungu sejenak. Di langit, bintang Mizar dan Alcor berkedip hebat, lalu kembali ke warna putih normal mereka. Di layar laptop Radit, pesan *error* menghilang, digantikan oleh:

`STATUS: Rollback berhasil. Properti visual '.beruang' dikembalikan ke default. Membersihkan cache lokal...`

Ponsel Radit berdering lagi. Wulan. "Mereka kembali normal!" serunya lega. "Beruang-beruangnya putih (atau coklat, atau hitam) lagi! Dan mereka berjalan maju!"

Jendral Gorp menghela napas lega yang terdengar seperti ban kempes. "Kerja bagus, Unit 774-B dan Unit Pendukung Lokal." Ia merapikan seragamnya yang kusut. "Namun, insiden ini akan dicatat. Anda akan menerima Formulir Laporan Insiden Antar-Dimensi rangkap tujuh dalam tiga sampai lima abad kerja standar."

Dengan itu, Jendral Gorp menghilang secepat ia muncul, meninggalkan bau samar ozon dan birokrasi.

## Epilog: Realitas Sebagai Opsi Tampilan

Radit dan Wulan berdiri terdiam di balkon, menatap langit malam yang kini tampak membosankan normal. Teleskop itu sedikit lengket karena kopi.

"Jadi," kata Wulan akhirnya, "Alam semesta dijalankan pakai CSS, diperbaiki pakai kopi anehku. Biasa saja."

Radit tertawa gugup. Ia mendekati teleskop, ragu-ragu menekan tombol "Inspeksi Elemen" lagi. Kali ini, tidak ada yang berubah di langit. Tapi di lensa okuler, sebuah pesan kecil muncul dalam font sans-serif yang rapi:

`Error 404: Reality Not Found. Try clearing your cache or contacting the Universe Administrator.`

Radit tersenyum. Mungkin ia tidak akan pernah tahu pasti apakah semua itu nyata atau hanya halusinasi akibat stres dan kafein. Tapi satu hal yang pasti: ia tidak akan pernah melihat langit malam, atau secangkir kopi, dengan cara yang sama lagi. Dan mungkin, hanya mungkin, ia akan mulai menambahkan lebih banyak komentar pada kodenya sendiri. Siapa tahu siapa (atau apa) yang mungkin membacanya suatu hari nanti. Ia melirik buku kakeknya, ke halaman robek yang kini ia tahu adalah resep kopi paling penting di alam semesta. Tersembunyi di tempat terbuka sepanjang waktu.

---
**Illustration:** "A slightly panicked man (Raditya) frantically looking through an antique brass telescope on a cramped apartment balcony at night. The telescope lens is dripping with weird coffee. Projected from the telescope's eyepiece onto the night sky is CSS code overlaying the stars of Ursa Major, with two stars glowing bright neon purple. On a nearby laptop screen, a stern, grey-uniformed, blocky alien official (Jendral Gorp) appears on a glitching login screen filled with red error messages. Next to Raditya, a pragmatic woman (Wulan) in overalls holds a steaming mug of coffee, looking bewildered at the purple bears walking backwards on a TV screen visible through the apartment window. Style: humorous, absurd, slightly chaotic, Douglas Adams-esque."