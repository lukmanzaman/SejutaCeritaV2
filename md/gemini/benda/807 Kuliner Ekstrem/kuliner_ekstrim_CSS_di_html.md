# Piring Berbasis Kelas dan Kudapan Melayang

## Kedatangan yang Mencurigakan

Barjo Sukamto adalah pria yang memandang dunia melalui prisma logika biner yang dingin dan efisiensi basis data. Sebagai seorang *backend developer* yang menghabiskan sebagian besar hidupnya berinteraksi dengan API dan skema database yang kompleks, konsep seperti "estetika" atau "pengalaman pengguna" seringkali terasa seperti bahasa asing yang diucapkan oleh suku pedalaman yang baru ditemukan di lembah terpencil Amazon, yang kebetulan juga memiliki obsesi aneh pada gradien warna dan animasi halus pada tombol. Baginya, makanan adalah *input*, perut adalah *database*, dan rasa kenyang adalah *response code 200 OK*. Prosesnya harus efisien, datanya (nutrisi) harus valid, dan *error handling*-nya (sakit perut) harus minimal.

Maka, ketika jam makan siang berdentang—sebuah peristiwa yang ditandai oleh pemberitahuan kalender sinkron di tiga perangkat berbeda dan bunyi alarm lembut yang menyerupai suara *server* yang berhasil melakukan *reboot*—Barjo memulai pencarian *endpoint* kuliner terdekat. Algoritmanya sederhana: jarak minimal, ulasan *online* dengan *rating* di atas 3.5 (setelah memfilter *outlier* yang jelas-jelas ditulis oleh bot atau kerabat pemilik), dan kemungkinan minimal untuk bertemu dengan mantan rekan kerja yang akan bertanya tentang *framework* JavaScript terbaru.

Perutnya, yang kini mengirimkan *request* HTTP GET dengan *header* `Urgency: High`, menuntunnya menyusuri jalanan kota yang ramai namun secara arsitektural membingungkan. Bangunan-bangunan tampak seperti didesain oleh komite yang anggotanya saling membenci, menghasilkan campuran gaya Art Deco yang kikuk, Brutalisme yang muram, dan sentuhan ‘minimalis modern’ yang lebih mirip ‘anggaran terbatas’. Di tengah kekacauan visual itulah, matanya menangkap sebuah anomali: sebuah papan nama sederhana bertuliskan "Warung Estetika Digital".

Namanya saja sudah memicu *warning flag* level oranye di sistem pemrosesan Barjo. "Estetika"? "Digital"? Kata-kata itu seharusnya tidak pernah muncul bersamaan dalam konteks makanan, kecuali mungkin jika makanan itu disajikan dalam bentuk NFT atau dimakan sambil memakai *headset VR*. Namun, perutnya mengirimkan *request* lain, kali ini dengan *status code 418 I'm a teapot* (yang dalam bahasa perut berarti "Aku sangat lapar sampai rela mencoba apa saja, bahkan teh dari teko sungguhan"). Ditambah lagi, tidak ada ulasan *online* sama sekali, yang menurut logika terpelintir Barjo, bisa berarti tempat itu sangat baru, sangat eksklusif, atau sangat buruk sehingga para pengulas sebelumnya terlalu trauma untuk mengetik. Sebuah tantangan.

Dengan keraguan yang setara dengan mempertimbangkan penggunaan `GOTO` dalam kode produksi, Barjo mendorong pintu. Interior warung itu... membingungkan. Satu dinding dilapisi bata ekspos yang kokoh dan industrial. Dinding di seberangnya ditutupi *wallpaper* polkadot berwarna magenta dan hijau limau yang seolah menjeritkan tahun 1980-an yang ingin dilupakan. Lantainya adalah mosaik gila dari parket kayu mahoni yang elegan, ubin keramik kamar mandi berwarna biru pucat, dan beberapa petak karpet berbulu oranye terang. Pencahayaannya pun tidak konsisten; beberapa lampu sorot hangat menerangi meja tertentu, sementara sudut lain diselimuti cahaya neon dingin yang berkedip-kedip dengan pola yang tidak teratur, hampir seperti kode Morse yang gagal dikirimkan. Di salah satu sudut gelap itu, Barjo samar-samar melihat retakan di plester dinding yang anehnya membentuk pola heksagram, atau mungkin itu hanya imajinasinya yang mulai terpengaruh oleh kelaparan dan desain interior yang menyerang indra.

Seorang wanita dengan senyum kaku yang terpampang permanen—seolah di-*render* dengan *cache* yang tidak pernah kedaluwarsa—mendekatinya. Seragamnya berwarna abu-abu medium (#808080, mungkin?) dengan kerah asimetris yang aneh. Nametag-nya berkilauan di bawah cahaya neon yang berkedip: "Mbak Wati Bersinar - Spesialis Antarmuka Pelanggan".

"Selamat datang di Warung Estetika Digital," sapanya, suaranya datar namun dengan sedikit *reverb* yang tidak bisa dijelaskan. "Apakah Anda siap untuk mengalami sinergi kuliner dan *markup* yang harmonis?"

Barjo hanya bisa mengangguk pelan, merasa seperti baru saja masuk ke dalam *website* yang dibuat oleh desainer grafis yang terlalu banyak minum kopi dan diberi akses *root* ke dunia nyata.

## Menu yang Membingungkan

Mbak Wati Bersinar mengantar Barjo ke sebuah meja yang kakinya tampak tidak rata—satu terbuat dari krom mengkilap, satu dari kayu lapuk, satu dari tumpukan disket bekas, dan yang keempat... tidak ada, menyebabkan meja sedikit miring seperti elemen `div` yang kehilangan `float`-nya. Ia kemudian menyodorkan sebuah benda pipih berlaminasi yang ternyata adalah menu.

Namun, ini bukan menu biasa. Alih-alih daftar hidangan dengan deskripsi menggugah selera, menu itu tampak seperti lembar contekan properti CSS yang dicetak dengan buruk. Judul besarnya adalah `<menu id="pilihan-utama">`. Di bawahnya, alih-alih nama makanan, terdapat entri seperti:

*   `.ayam-panggang { display: block; padding: 15px; background-color: #8B4513; border-radius: 5px; }`
*   `#nasi-goreng-spesial { float: left; width: 60%; margin-right: 5%; }`
    *   `#telur-ceplok { position: absolute; top: -10px; left: 45%; z-index: 99; }`
*   `ul.sup-sayuran > li { list-style-type: none; border-bottom: 1px dashed #ccc; }`
*   `.kerupuk { box-shadow: 3px 3px 5px rgba(0,0,0,0.3); transform: rotate(3deg); }`
*   `p.sambal-terasi:hover { background-color: red !important; }`

Barjo menatap menu itu dengan pandangan kosong. Sebagai *backend developer*, pemahamannya tentang CSS terbatas pada pengetahuan bahwa itu adalah semacam sihir hitam yang digunakan *frontend developer* untuk membuat tombol menjadi bulat dan teks berubah warna saat kursor melintas di atasnya. Ini sama sekali tidak membantunya memutuskan apa yang ingin ia masukkan ke dalam *database* perutnya.

"Mbak," panggil Barjo, berusaha menjaga suaranya tetap stabil. "Ini... ini menu?"

"Tentu saja, Pak," jawab Mbak Wati dengan senyum kakunya yang tidak goyah. "Ini adalah spesifikasi visual dan struktural untuk pengalaman bersantap Anda. Sangat intuitif, bukan?"

"Intuitif?" Barjo menunjuk entri `#nasi-goreng-spesial`. "Jadi, nasi gorengnya... mengambang di kiri? Dengan telur yang posisinya absolut dan punya `z-index` tinggi?"

"Tepat sekali!" seru Mbak Wati, tampak senang Barjo 'mengerti'. "Chef kami, Bapak Sugondo, sangat percaya pada penyajian yang semantik dan terstruktur. `#nasi-goreng-spesial` akan menempati 60% lebar *viewport* piring, memberikan ruang (`margin-right`) untuk elemen lain. Dan `#telur-ceplok` akan diposisikan secara absolut relatif terhadap *parent container*-nya, sedikit di atas (`top: -10px`) dan di tengah (`left: 45%`), serta selalu tampil di atas elemen lain berkat `z-index` yang superior. Ini mencegah *overlap* yang tidak diinginkan secara visual."

Barjo memijat pelipisnya. "Tapi... rasanya bagaimana?"

Mbak Wati tampak sedikit bingung, seolah pertanyaan itu berasal dari *browser* versi lama yang tidak mendukung fitur standar. "Rasa? Oh, rasa itu... itu lebih ke atribut *backend*, Pak. Di sini kami fokus pada presentasi *frontend*. Tapi tenang saja, Chef Gondol memastikan semua *variable* rasa telah didefinisikan dengan benar dalam *function* resepnya. *Error handling* untuk rasa hambar atau terlalu asin sudah diimplementasikan."

"Chef Gondol?"

"Sugondo Prapangripta," jelas Mbak Wati. "Sang Maestro CSS Kuliner. Beliau yang mendesain semua *layout* hidangan kami."

Barjo menghela napas. Mencoba mencari jalan paling aman, ia menunjuk baris paling sederhana yang bisa ia temukan. "Oke, saya pesan... Nasi Putih Polos. Yang ini," ia menunjuk sebuah entri yang hanya bertuliskan `body { background-color: #FFFFFF; font-family: 'Arial', sans-serif; }`, berharap itu berarti nasi putih biasa.

Mbak Wati mencatat pesanan itu di sebuah tablet yang layarnya menampilkan terminal *command line*. "Baik. Nasi Putih dengan *default styling*. Ada permintaan *custom CSS*? Mungkin sedikit `padding` atau `border`?"

"Tidak, tidak," potong Barjo cepat. "Hanya... nasi putih. Standar. Tanpa *override*."

"Dimengerti. Menggunakan *user agent stylesheet* default," gumam Mbak Wati sambil mengetik sesuatu yang tampak seperti `git commit -m "Pesanan baru: Nasi Putih standar untuk user non-compliant"`. Ia kemudian meluncur pergi, meninggalkan Barjo sendirian dengan meja miringnya dan cahaya neon yang terus berkedip-kedip di sudut ruangan, membentuk pola titik-garis-titik yang semakin terlihat seperti... S-O-S?

## Pertemuan dengan Sang Maestro CSS

Beberapa menit kemudian, yang terasa seperti waktu kompilasi proyek *legacy* yang sangat besar, pintu dapur berayun terbuka dengan dramatis. Muncul seorang pria berperawakan sedang, mengenakan celemek putih bersih yang dihiasi diagram *CSS Box Model* yang rumit. Kacamata tebal bertengger di hidungnya, memperbesar matanya hingga tampak seperti dua *bug* yang baru ditemukan dalam *codebase*. Rambutnya sedikit acak-acakan, seolah-olah ia baru saja berdebat sengit dengan properti `float` yang bandel. Inilah dia, Chef Sugondo "Gondol" Prapangripta.

Ia mendekati meja Barjo dengan langkah terukur, tatapannya tajam menganalisis postur duduk Barjo seolah sedang melakukan *usability testing*. "Ah, Tuan..." ia melirik catatan Mbak Wati, "...Sukamto. Pengguna baru di *platform* kami. Saya dengar Anda memesan elemen `body` dasar?"

"Saya pesan nasi putih," koreksi Barjo.

Chef Gondol mengibaskan tangannya. "Detail implementasi! Yang penting adalah struktur dan presentasinya. Saya harap *rendering engine* Anda—maksud saya, sistem pencernaan Anda—siap untuk memproses *markup* kuliner yang bersih dan efisien."

"Saya hanya lapar, Chef," kata Barjo datar.

Chef Gondol tersenyum tipis, senyum seseorang yang baru saja berhasil membuat elemen `div` tetap berada di tengah layar secara vertikal dan horizontal hanya dengan CSS murni. "Kelaparan adalah *user requirement* yang paling mendasar. Tapi di sini, kami tidak hanya memenuhi *requirement*. Kami melampauinya dengan estetika visual yang presisi. Anda tahu," ia membungkuk sedikit, suaranya merendah seperti sedang membocorkan rahasia negara atau *exploit zero-day*, "terlalu banyak koki di luar sana yang memasak seperti menggunakan tabel HTML untuk *layout*. Berantakan! Tidak semantik! Mereka mencampur aduk presentasi dengan konten!"

Ia menegakkan tubuhnya lagi, matanya berkilat di balik kacamata tebal. "Saya," ia menepuk dadanya yang berhias diagram *padding*, *border*, *margin*, "menganut filosofi *progressive enhancement* dan *graceful degradation*. Hidangan saya harus terlihat bagus di semua 'browser', dari mulut penikmat kuliner berpengalaman hingga... yah, pengguna seperti Anda." Ada sedikit nada merendahkan dalam kata 'Anda'.

Barjo mulai merasa kesabarannya menipis, seperti *server* yang *request queue*-nya mulai penuh. "Jadi, kapan nasi saya... elemen `body` saya... siap?"

"Sedang dalam proses *rendering*!" jawab Chef Gondol antusias. "Saya harus memastikan setiap butir nasi memiliki `margin` yang tepat, tidak ada *overflow* yang tidak diinginkan, dan `line-height` antar butir konsisten untuk keterbacaan... eh, kemudahan mengunyah yang optimal."

Tiba-tiba, pandangan Chef Gondol menerawang, seolah mengakses memori *cache* yang jauh. "Dulu," gumamnya, nadanya sedikit melankolis, "saya bekerja di dunia *web*. Mencoba menjelaskan pentingnya `BEM (Block, Element, Modifier)` kepada manajer proyek yang hanya peduli pada *deadline* dan *keyword density*. Mereka tidak mengerti seni dari *selector* yang elegan! Mereka tidak menghargai keindahan *spritesheet* CSS! Mereka... mereka menyuruh saya menggunakan *framework* Bootstrap!" Suaranya bergetar karena ngeri pada kata terakhir.

"Saya dipecat," lanjutnya getir, "karena menghabiskan tiga hari untuk menyempurnakan animasi *hover* pada tombol 'Beli Sekarang' hingga benar-benar *jank-free* pada 120Hz. Mereka bilang saya tidak fokus pada 'konversi'. Bodoh! Mereka tidak sadar bahwa konversi sejati terletak pada kepuasan estetika pengguna!"

Ia kembali ke masa kini dengan sentakan. "Tapi di sini," matanya menyapu interior warung yang kacau, "saya bebas! Saya bisa menerapkan standar W3C (*Warung Wonderful Cookery Consortium*) saya sendiri! Saya bisa memastikan setiap `padding` kuah, setiap `border-radius` potongan daging, setiap `box-shadow` kerupuk... sempurna!"

Ia berbalik menuju dapur. "Tunggu sebentar, Tuan Sukamto. Elemen Anda hampir selesai di-*compile*."

Barjo ditinggalkan sekali lagi, merenungkan betapa tipisnya garis antara jenius dan seseorang yang perlu segera di-*reboot* paksa. Ia melirik lagi ke sudut gelap tempat lampu berkedip. Polanya masih sama: titik-titik-garis... S-O... tidak, itu lebih seperti tiga kedipan pendek, tiga kedipan panjang, tiga kedipan pendek. S-O-S. Tapi ada jeda aneh di antaranya. Mungkin itu bukan S-O-S. Mungkin itu... `color: #F00`? Merah? Apa artinya itu? Dan retakan di dinding itu... kalau dilihat dari sudut ini, bentuknya lebih mirip tanda kurung kurawal `{` daripada heksagram. Aneh.

## Penyajian dan Debugging Kuliner

Akhirnya, setelah penantian yang terasa seperti mengunduh *dependency* Node.js melalui koneksi *dial-up*, Mbak Wati Bersinar kembali dengan sebuah piring. Di atas piring porselen putih bersih itu, terdapat gundukan nasi putih yang... anehnya... sempurna. Terlalu sempurna. Bentuknya setengah bola yang presisi, permukaannya halus tanpa cela, dan warnanya putih bersih seperti nilai heksadesimal `#FFFFFF`. Tidak ada satu butir nasi pun yang keluar jalur atau menempel satu sama lain secara tidak estetis. Itu bukan gundukan nasi; itu adalah *primitive object* 3D yang di-*render* dengan *anti-aliasing* maksimal.

"Silakan, Pak," kata Mbak Wati. "Elemen `body` Anda, disajikan dengan *default browser style*. Sesuai permintaan, tanpa *inline style* atau *external stylesheet override*."

Barjo menatap nasi itu dengan curiga. "Ini... benar-benar hanya nasi putih?"

"Secara teknis, ya," jawab Mbak Wati. "Setiap `grain` telah diposisikan menggunakan algoritma *layout* terbaru kami untuk memastikan `whitespace` yang optimal dan `visual hierarchy` yang jelas."

Barjo mengambil sendok—sebuah sendok logam standar yang untungnya tidak memiliki properti CSS aneh—dan mencoba menyendok nasi. Anehnya, nasi itu terasa... padat. Seperti gumpalan yang kohesif. Ketika ia mengangkat sendok, nasi yang terambil membentuk potongan setengah bola kecil yang sempurna, tidak ada butiran yang rontok. Rasanya seperti mencoba menyendok *styrofoam* yang dibentuk seperti nasi.

Ia memasukkan sesendok ke mulutnya. Teksturnya aneh. Kenyal tapi juga sedikit keras, seperti karet penghapus yang sudah lama tidak dipakai. Rasanya... hambar. Bukan hambar seperti nasi putih biasa yang memang netral, tapi hambar seperti `null value`. Hampa. Tidak ada rasa sama sekali.

"Ini... ini tidak ada rasanya," keluh Barjo.

Chef Gondol, yang rupanya mengamati dari ambang pintu dapur dengan intensitas seorang *debugger* yang melacak *memory leak*, segera melangkah maju. "Tidak ada rasa? Tidak mungkin! Spesifikasi rasa `neutral-base` sudah didefinisikan dengan jelas dalam *variable* global!" Ia mendekat dan mengendus piring Barjo. "Aneh. *Rendering*-nya tampak sempurna secara visual."

Mbak Wati mencondongkan tubuhnya. "Mungkin ada masalah *compatibility*, Pak? Coba *refresh cache* mulut Anda dengan minum air?" sarannya, yang sama sekali tidak membantu. Ia kemudian menambahkan, "Atau mungkin *viewport* mulut Bapak tidak sesuai dengan *aspect ratio* suapan yang optimal? Coba buka mulut lebih lebar, mungkin properti `overflow: hidden` sedang aktif?"

Barjo mengabaikan saran yang semakin absurd itu. Rasa frustrasinya mencapai titik didih, seperti *CPU* yang bekerja 100% terlalu lama. Ia butuh solusi. Matanya liar mencari sesuatu, apa saja, yang bisa 'memperbaiki' situasi ini. Pandangannya kembali tertuju pada sudut gelap itu. Lampu yang berkedip. Titik-titik-garis... pola heksadesimal... retakan berbentuk kurung kurawal...

Tunggu sebentar.

Lampu berkedip: `... --- ...` (SOS) tapi dengan jeda aneh, seperti `... --- ... {`.
Retakan: `{`.

Jika digabungkan... `... --- ... { }`? Itu adalah blok CSS kosong! Tapi lampu itu juga tampak berkedip dengan warna merah samar sesekali. `color: #F00`? Jadi... `... --- ... { color: #F00; }`? Tapi apa *selector*-nya?

Barjo melihat sekeliling. Apa yang bisa menjadi *selector*? Meja miring? Dinding polkadot? Nametag Mbak Wati? Tidak masuk akal. Lalu matanya tertuju pada satu-satunya elemen lain di mejanya selain piring nasi: tempat garam dan merica. Tempat garamnya standar, tapi tempat mericanya... berbentuk aneh. Kecil, silinder, terbuat dari logam kusam, dan di bagian atasnya ada satu lubang besar di tengah, bukan banyak lubang kecil. Tampak seperti... tombol? Atau mungkin... *class* atau *ID*? Di bagian bawahnya ada ukiran kecil yang nyaris tak terlihat: `id="rasa-patch"`.

Sebuah ide gila, seabsurd tempat makan ini, mulai terbentuk di benak Barjo. Bagaimana jika... bagaimana jika 'bug' hambar ini bisa di-*patch*? Bagaimana jika warung ini benar-benar beroperasi dengan logika CSS, dan ada cara untuk 'meng-*override*' *style* default?

Ia meraih tempat merica `id="rasa-patch"`. Ia memutarnya, menekannya. Tidak terjadi apa-apa. Lalu ia melihat ke arah lampu berkedip dan retakan `{` lagi. `... --- ... { color: #F00; }`. Mungkin ini bukan sekadar petunjuk, tapi... instruksi?

Dengan tangan gemetar karena campuran lapar dan kegilaan sesaat, Barjo melakukan sesuatu yang belum pernah ia lakukan sebelumnya: ia mencoba 'menulis CSS' pada makanannya. Ia mengambil botol saus sambal dari meja sebelah (yang untungnya terlihat normal). Ia membuka tutupnya.

Ia menatap nasi putih `body` di depannya. Ia membidik. Lalu, dengan hati-hati, ia meneteskan saus sambal merah terang (`#F00`?) ke atas nasi, mencoba meniru pola titik-titik-garis lampu berkedip itu. Tiga tetes kecil, jeda, tiga tetes lebih besar membentuk garis, jeda, tiga tetes kecil lagi.

`... --- ...`

Lalu, ia menggunakan ujung sendoknya untuk 'menggambar' kurung kurawal `{` di sekitar pola saus sambal itu. Akhirnya, ia menaburkan sedikit merica dari tempat `id="rasa-patch"` ke tengah-tengah 'deklarasi' saus sambalnya, berharap itu berfungsi sebagai `!important`.

`#rasa-patch { ... --- ... { color: #F00 !important; } }` ? Sintaksnya kacau, tidak valid sama sekali dalam CSS sungguhan, tapi di tempat ini, siapa tahu?

Ia menatap hasil karyanya. Nasi putih bersih kini dihiasi pola S-O-S merah menyala yang dikurung oleh saus sambal dan ditaburi merica. Terlihat mengerikan.

Chef Gondol dan Mbak Wati menatap horor pada apa yang baru saja dilakukan Barjo pada 'elemen `body`' yang sempurna itu.

"Apa... apa yang Anda lakukan?!" seru Chef Gondol, tampak seperti baru saja menyaksikan seseorang menggunakan `!important` pada *reset CSS*. "Anda... Anda merusak *rendering*-nya! Anda melakukan *inline styling* yang jorok!"

"Saya lapar," jawab Barjo singkat. Dengan perasaan pasrah, ia menyendok nasi yang kini berlumuran 'kode' saus sambal dan merica itu. Ia memasukkannya ke mulut.

Dan keajaiban (atau mungkin kutukan) terjadi.

Rasanya... ada! Bukan hanya ada, tapi kompleks. Ada rasa gurih nasi yang pulen, pedas menggigit dari sambal, aroma lada yang hangat, dan... entah bagaimana... sedikit rasa umami seperti kaldu ayam? Seolah-olah 'kode' yang ia tulis secara acak itu telah berhasil 'meng-*import*' *stylesheet* rasa yang hilang.

Barjo mengunyah dengan takjub. Ini... ini enak!

## Resolusi (atau Kekacauan Lebih Lanjut)

Chef Gondol ternganga. Mulutnya membuka dan menutup tanpa suara, seperti *tag* `<blink>` yang sudah usang. Ia mendekat, mengendus piring Barjo lagi, lalu dengan ragu mengambil sedikit nasi bercampur saus dengan ujung jarinya dan mencicipinya.

Matanya melebar di balik kacamata tebal. "Ini... ini... *valid*?" gumamnya tak percaya. "Strukturnya rusak, semantiknya hancur... tapi... rasanya... *kompatibel*?"

Ia menatap Barjo dengan pandangan baru, campuran antara ngeri dan kekaguman. "Anda... Anda melakukan *hotfix* langsung di *production*? Menggunakan saus sambal sebagai *inline style* dengan *flag* `!important` dari merica?"

Barjo hanya mengangkat bahu sambil terus makan. Nasi putih hambar itu kini terasa seperti nasi uduk paling lezat yang pernah ia coba.

Mbak Wati Bersinar tampak sama bingungnya. "Jadi... *bug*-nya bukan di *rendering engine* atau *viewport*?" tanyanya pada Chef Gondol.

"Bukan," jawab Chef Gondol pelan, matanya masih tertuju pada Barjo. "Sepertinya ada *dependency* rasa yang hilang di *build* standar elemen `body`. Dan... Tuan Sukamto ini... secara intuitif... berhasil meng-*inject* *polyfill* menggunakan... saus." Ia mengucapkan kata 'saus' seolah itu adalah nama *library* JavaScript eksperimental yang berbahaya.

Chef Gondol tiba-tiba bertepuk tangan sekali, mengejutkan Barjo. "Brilian! Benar-benar di luar *box model*! Tuan Sukamto, Anda memiliki bakat alami untuk *debugging* kuliner!"

Ia membungkuk hormat. "Saya salah menilai Anda. Anda bukan sekadar *user* biasa. Anda adalah... *penetration tester* rasa! Saya menawarkan Anda posisi di sini, sebagai Kepala Divisi *Quality Assurance* dan *Regression Testing* Rasa!"

Barjo, yang hampir menghabiskan nasinya, berhenti mengunyah. Tawaran pekerjaan? Di warung paling aneh yang pernah ia masuki? Sebagai tukang 'debug' makanan pakai saus?

Ia memandang Chef Gondol yang antusias, Mbak Wati yang masih tersenyum kaku, interior warung yang kacau, dan lampu S-O-S merah yang kini tampak berkedip lebih tenang, seolah *bug*-nya telah teratasi.

Untuk sesaat, ia tergoda. Hidup sebagai *backend developer* terkadang monoton. Mungkin sedikit kekacauan CSS kuliner bisa menyegarkan?

Tapi kemudian ia membayangkan harus menjelaskan pekerjaannya kepada ibunya. "Jadi, Jo, kerjaanmu sekarang ngapain?" "Debugging rasa nasi pakai saus sambal, Bu, memastikan *cross-browser compatibility* di mulut pelanggan."

Tidak.

Barjo menghabiskan suapan terakhir nasinya. Ia berdiri, merogoh dompet, dan meletakkan selembar uang di atas meja miring itu—lebih dari cukup untuk membayar 'elemen `body`' dan 'patch' saus sambalnya.

"Terima kasih atas tawarannya, Chef," kata Barjo sopan. "Tapi saya rasa, saya lebih cocok menangani *database* daripada *dessert*."

Ia berjalan menuju pintu keluar, melewati dinding bata dan polkadot, lantai kayu dan keramik, di bawah cahaya hangat dan neon berkedip. Tepat sebelum ia membuka pintu, ia berhenti dan berbalik.

"Satu saran, Chef," katanya. "Mungkin... coba tambahkan `salt: auto !important;` di *stylesheet* global Anda?"

Chef Gondol tampak berpikir keras. "Hmm... `salt: auto`... Menarik. Mungkin bisa mengatasi masalah *specificity* pada elemen dasar..."

Barjo tersenyum tipis dan keluar dari Warung Estetika Digital, kembali ke dunia nyata yang logikanya mungkin sama kacaunya, tapi setidaknya nasinya terasa seperti nasi tanpa perlu di-*debug* dengan saus sambal berpola S-O-S. Meskipun, ia harus mengakui, mulai sekarang ia mungkin akan selalu sedikit curiga setiap kali melihat nasi yang terlalu putih atau terlalu sempurna. Dan mungkin, hanya mungkin, ia akan mulai menambahkan komentar pada kode *backend*-nya dengan sedikit lebih... estetis.

---
**Illustration:** "An eccentric chef (Chef Gondol) wearing a thick pair of glasses and an apron with a CSS Box Model diagram, meticulously arranging a single grain of rice on a plate using tweezers inside a chaotically designed restaurant (mismatched walls, floors). Next to him, a flickering neon light in the corner subtly flashes a red SOS pattern. A bewildered customer (Barjo) stares at a plate of perfectly hemispherical white rice that has a bright red SOS pattern drawn on it with chili sauce, surrounded by curly braces also made of sauce, and sprinkled with pepper. The scene is absurd, colorful, and slightly unsettling. Style: humorous, slightly surreal cartoon."