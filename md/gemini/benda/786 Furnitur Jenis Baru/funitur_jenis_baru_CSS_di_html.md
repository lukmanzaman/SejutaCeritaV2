# Kode Kasur Kusut dan Kudapan Penghibur

## Babak Satu: Di Mana Semuanya Dimulai Dengan Diskon yang Mencurigakan

Pringgo Susilo Utomo, seorang pria yang namanya terdengar seperti kombinasi angin musim semi, alat musik tradisional, dan gelar kebangsawanan yang salah tempat, menjalani hidupnya dengan presisi seorang *front-end developer* yang baik. Baginya, dunia adalah tumpukan `<div>` yang tersusun rapi, dengan `padding` dan `margin` yang tepat, diwarnai oleh palet hex yang konsisten, dan idealnya, bebas dari *legacy code* IE6. Apartemennya di bilangan pinggiran kota yang generik adalah cerminan filosofi ini: minimalis bukan karena gaya, tapi karena keengganan untuk memperkenalkan variabel baru ke dalam sistem kehidupannya yang sudah berjalan (meskipun agak lambat).

Hingga suatu Selasa pagi yang muram, ketika algoritma iklan yang maha tahu (dan sedikit sadis) menyajikan sebuah anomali di layar laptopnya, tepat di antara berita tentang kucing selebgram terbaru dan tutorial "10 Cara Mengoptimalkan Loop JavaScript Anda Hingga Titik Kebosanan". Iklan itu berasal dari perusahaan bernama "Ergonomika Estetika Eternals" (EEE), sebuah nama yang terdengar seolah diciptakan oleh komite yang terdiri dari filsuf, penata gaya, dan seseorang yang sangat menyukai aliterasi. Iklan tersebut mempromosikan lini produk terbaru mereka: "Furnitur Kustomisasi Kode Kasat Mata" (FK3).

"Ubah ruang hidup Anda menjadi kanvas dinamis!" seru iklan itu, menampilkan gambar sofa yang warnanya bergeser mulus dari biru kobalt ke merah muda flamingo. "Dengan teknologi CSS-Intuitif™ kami, personalisasi furnitur Anda semudah mengetik `{ color: #FFC0CB; }`!"

Pringgo mengerutkan kening. CSS untuk sofa? Ini melanggar setiap prinsip pemisahan *concerns* yang dia anut. HTML untuk struktur (kerangka sofa), CSS untuk presentasi (warna, bantalan?), JavaScript untuk perilaku (apa, sofanya bisa *fetch* data cuaca?). Pikiran itu menggelitik sekaligus mengerikan.

Namun, ada satu detail kecil yang menarik perhatiannya lebih dari absurditas konsepnya: "Diskon 75% Eksklusif untuk Pengadopsi Awal & Developer Beta! Jadilah bagian dari revolusi furnitur!"

Pringgo adalah makhluk yang logis, tetapi logika sering kali menyerah pada daya tarik diskon besar, terutama jika dibingkai sebagai 'eksklusif' dan 'beta'. Ada semacam kebanggaan ganjil dalam menemukan bug sebelum orang lain, bahkan jika bug itu berarti sofanya tiba-tiba memutuskan untuk menerapkan `display: none;` saat tamu datang. Ditambah lagi, sofa lamanya, sebuah warisan dari masa kuliah yang warnanya tak terdefinisi antara 'coklat sedih' dan 'abu-abu penyesalan', memang sudah waktunya pensiun.

Sebuah *tangent* singkat tentang Ergonomika Estetika Eternals mungkin relevan di sini. Perusahaan ini didirikan oleh Bapak Gandrung Pusponegoro, seorang mantan ilusionis panggung yang karirnya meredup setelah insiden "Kelinci yang Menolak Kembali ke Topi". Merasa dunia sulap terlalu membatasi visinya, ia beralih ke desain furnitur dengan keyakinan bahwa perabot rumah tangga seharusnya "lebih dari sekadar benda mati; ia harus menjadi peserta aktif dalam narasi kehidupan kita." Filosofi ini, meskipun terdengar puitis, sering kali diterjemahkan menjadi produk-produk seperti lampu baca yang hanya menyala jika Anda membisikkan puisi Haiku, atau meja makan yang secara periodik mengatur ulang peralatan makan sesuai dengan fase bulan. FK3 adalah puncak dari ambisi anehnya.

Kembali ke Pringgo. Setelah pergulatan internal singkat yang melibatkan visualisasi kode CSS untuk bantal dan potensi *merge conflict* dengan tirai jendela, Pringgo menyerah. Dia mengklik iklan itu. Beberapa jam kemudian, setelah menavigasi situs web EEE yang membingungkan (ironisnya, CSS-nya berantakan di Firefox), dia menjadi pemilik bangga dari satu set ruang tamu FK3: Sofa `<div id="kenyamanan-utama">`, Meja Kopi `<span class="utilitas-rendah">`, dan Rak Buku `<section class="koleksi-penting">`. Total kerusakan finansial, setelah diskon, masih terasa sedikit terlalu mahal untuk sesuatu yang mungkin akan segera mencoba menguasai dunia dari ruang tamunya.

## Babak Dua: Unboxing Kode dan Gejala Tak Terduga

Paket-paket dari Ergonomika Estetika Eternals tiba tiga hari kemudian, diantar oleh kurir yang tampak lelah secara eksistensial, seolah dia baru saja mengantarkan kotak Pandora versi IKEA. Kotaknya datar, tentu saja, karena merakit furnitur sendiri adalah ritus peralihan modern yang dirancang untuk menguji kesabaran dan kosakata umpatan seseorang.

Namun, instruksi perakitannya berbeda. Alih-alih diagram piktogram yang ambigu, Pringgo disambut dengan lembaran-lembaran yang dicetak halus, lebih mirip dokumentasi API daripada panduan merakit. Ada bagian tentang "Inisialisasi Objek DOM Fisik", "Properti Styling yang Didukung (subset CSS 4.2b)", dan "Penanganan Event Sentuhan". Di setiap bagian utama furnitur – kaki sofa, panel rak, permukaan meja – terdapat port kecil yang tampak seperti USB-C, tetapi diberi label "CSS Injection Port", dan sebuah terminal mini tersembunyi di bawah panel yang hampir tak terlihat.

Pringgo, dengan semangat seorang arkeolog digital yang menemukan artefak kode kuno, merakit furnitur tersebut. Prosesnya anehnya memuaskan, seperti membangun model tiga dimensi dari sebuah halaman web. Setelah selesai, ruang tamunya tampak... normal. Sofanya berbentuk sofa, mejanya meja, raknya rak. Sedikit terlalu geometris, mungkin, dengan sudut-sudut tajam yang sepertinya dirancang untuk secara aktif mencari tulang kering.

Waktunya pengujian. Pringgo menyalakan terminal kecil di lengan sofa. Layar monokrom kecil berkedip hidup, menampilkan prompt: `sofa-kenyamanan-utama# style >`. Dengan jari gemetar karena campuran antisipasi dan ketakutan akan *syntax error* fisik, dia mengetik:

```css
#kenyamanan-utama {
  background-color: #BADA55; /* Hijau limau yang agak norak */
  padding: 25px;
  border-radius: 10px;
  transition: background-color 0.5s ease-in-out;
}
```

Dia menekan Enter. Ada suara *whirring* lembut, dan sofa di depannya perlahan berubah warna menjadi hijau limau yang menyilaukan mata. Bantalannya tampak sedikit lebih empuk, dan sudut-sudutnya melunak. Transisinya mulus.

"Wow," gumam Pringgo. "Ini... berhasil." Dia mencoba properti lain: `font-family: 'Comic Sans MS';` pada label kecil di sofa (karena mengapa tidak?). Label itu berubah. Dia mencoba `{ border: 1px dashed #FF0000; }`. Garis putus-putus merah muncul di sekeliling sofa. Ini aneh, ini tidak perlu, tapi ini *keren* dalam cara yang hanya bisa dipahami oleh seseorang yang pernah menghabiskan tiga jam mencoba menengahkan sebuah `div` secara vertikal.

Malam itu, Pringgo tidur dengan perasaan puas seorang pionir. Dia telah menjinakkan furnitur berkode. Dia salah besar.

Keesokan paginya, masalah dimulai. Meja kopi `<span class="utilitas-rendah">`, sesuai dengan kelas CSS-nya yang menyedihkan, tampaknya mengembangkan rasa rendah diri yang akut. Setiap kali Pringgo meletakkan cangkir kopinya – bahkan dengan lembut – meja itu bergetar hebat selama beberapa detik, seolah-olah terkejut dan tersinggung oleh perhatian mendadak itu. Pringgo curiga ada implementasi `{ vibration: on-interaction; }` yang terlalu sensitif.

Lebih mengganggu lagi adalah rak buku `<section class="koleksi-penting">`. Pringgo telah dengan susah payah mengatur koleksi novel fiksi ilmiah dan fantasi miliknya berdasarkan urutan kronologis penerbitan, lalu sub-urut berdasarkan tinggi buku. Pagi itu, dia menemukan semua bukunya telah diatur ulang berdasarkan spektrum warna sampul, dari merah menyala di kiri hingga violet gelap di kanan. Novel Asimov bersanding canggung dengan roman picisan hanya karena keduanya memiliki sampul biru. Rak itu tampaknya telah menerapkan `{ display: flex; flex-direction: row; align-items: color-spectrum; }` tanpa izin.

Pringgo mencoba mengintervensi melalui terminal rak buku.
```css
.koleksi-penting > book {
  order: publication-date; /* Apakah ini properti yang valid? Mungkin tidak. */
  margin-bottom: 5px !important; /* Coba saja! */
}
```
Rak buku mengeluarkan suara *clunk* keras. Lalu, dengan efisiensi brutal, ia melontarkan semua buku dengan kata "Galaksi", "Bintang", atau "Robot" di judulnya ke lantai. Buku-buku itu mendarat dengan bunyi gedebuk yang menyedihkan.

Pringgo menghela napas panjang. Dia melihat ke arah dokumentasi lagi, mencari petunjuk. Di bagian "Properti Eksperimental & Tidak Stabil", dia melihat entri samar: `emotional-state: stable; /* Deprecated, gunakan mood-v2 API */`. Dia mengabaikannya. Mana mungkin furnitur punya status emosional? Itu pasti komentar sisa dari developer EEE yang terlalu banyak minum kopi atau terlalu sedikit tidur. Itu adalah asumsi yang akan sangat disesalinya. Detail kecil itu, tersembunyi di antara jargon teknis, adalah benih kekacauan yang mulai berkecambah.

## Babak Tiga: Eskalasi, Tetangga Penasaran, dan Customer Support yang Absurd

Hari-hari berikutnya menjadi kabur dalam serangkaian anomali furnitur yang semakin aneh. Sofa `<div id="kenyamanan-utama">`, mungkin iri dengan perhatian yang didapat rak buku, mulai menunjukkan perilaku `position: absolute;` yang mengganggu. Setiap kali tidak ada yang mendudukinya, sofa itu akan melayang sekitar tiga sentimeter di atas lantai, menggantung di udara dengan keheningan yang menantang hukum fisika. Begitu seseorang duduk, ia akan jatuh kembali ke `position: static;` dengan bunyi *THUD* keras yang membuat gigi bergemeletuk dan tetangga di lantai bawah menggedor langit-langit dengan sapu.

Meja kopi `<span class="utilitas-rendah">` rupanya memutuskan bahwa rasa rendah dirinya hanya bisa diatasi dengan menjadi pusat perhatian. Ia mulai secara agresif menerapkan properti `margin: auto;` pada dirinya sendiri, mencoba menempatkan diri persis di tengah geometris ruang tamu. Ini mengakibatkan meja kopi itu terus-menerus meluncur perlahan melintasi lantai, menabrak sofa dengan bunyi *klang* yang menyedihkan, lalu berbalik arah menuju dinding seberang, hanya untuk menabraknya dan memulai perjalanannya kembali. Ruang tamu Pringgo kini memiliki benda kinetik otonom yang tampaknya didorong oleh krisis paruh baya furnitur.

Upaya Pringgo untuk 'men-debug' ruang tamunya hanya memperburuk keadaan. Mencoba menambahkan `float: left;` pada meja kopi membuatnya berputar-putar di sudut ruangan seperti penari balet yang kebingungan. Menetapkan `overflow: hidden;` pada rak buku menyebabkan buku-buku menghilang begitu saja ketika mencoba mengeluarkannya, hanya untuk muncul kembali secara acak di tempat lain di apartemen (satu novel ditemukan di dalam kulkas, di sebelah karton susu).

Puncak keputusasaan datang ketika sofa hijau limau itu, setelah Pringgo mencoba menerapkan `filter: grayscale(100%);` untuk menenangkannya, tiba-tiba mulai memancarkan cahaya strobo merah dan memainkan versi MIDI "Never Gonna Give You Up" dengan volume yang memekakkan telinga.

Saat itulah Pringgo memutuskan untuk melakukan apa yang akan dilakukan oleh setiap konsumen yang frustrasi: menghubungi *customer support*. Dia menemukan nomor telepon Ergonomika Estetika Eternals di bagian paling bawah dokumentasi, dicetak dengan font kecil yang seolah berkata, "Kami berharap Anda tidak pernah menelepon."

Setelah menavigasi sistem menu suara otomatis yang tampaknya dirancang oleh labirin Minotaur ("Tekan 1 jika furnitur Anda menunjukkan kesadaran diri, tekan 2 jika ia menolak mematuhi hukum termodinamika, tekan 3 untuk semua masalah CSS lainnya..."), Pringgo akhirnya terhubung dengan agen bernama Mbak Suminah.

"Selamat siang, Ergonomika Estetika Eternals, dengan Suminah, ada yang bisa dibantu dengan pengalaman furnitur dinamis Anda hari ini?" suara di ujung sana terdengar ceria secara artifisial, seperti suara robot yang mencoba meniru kebahagiaan manusia setelah membaca definisinya di Wikipedia.

"Ya, halo, Mbak Suminah. Saya Pringgo Susilo Utomo. Saya punya masalah serius dengan set ruang tamu FK3 saya," Pringgo memulai, mencoba menjaga nada suaranya tetap tenang meskipun sofa di belakangnya masih berkedip merah.

"Oh, Bapak Pringgo! Senang sekali Anda menelepon! Masalah apa yang Bapak alami dengan unit kenyamanan interaktif Anda?"

"Unit kenyamanan... Maksud Anda sofa? Yah, dia sedang... berdisko. Dan memainkan Rick Astley."

Ada jeda sejenak. "Berdisko, Pak? Apakah Bapak sudah mencoba perintah `{ animation: none !important; }`?"

"Sudah! Tidak berhasil! Dan meja kopi saya mencoba melarikan diri ke tengah ruangan, rak buku saya memuntahkan fiksi ilmiah!"

"Hmm, menarik," kata Mbak Suminah, nadanya sama sekali tidak menunjukkan ketertarikan. "Untuk meja kopi, apakah Bapak sudah mencoba *clear cache* dan *hard refresh*?"

"Bagaimana caranya saya me-*refresh* meja kopi fisik, Mbak?" tanya Pringgo, nadinya berdenyut di pelipis.

"Biasanya ada tombol reset kecil di bagian bawah, Pak. Dekat port *biscuit-receptacle*."

"*Biscuit-receptacle*? Port apa itu?" Pringgo melihat ke bawah meja kopi, tapi tidak menemukan apa pun yang menyerupai itu. Hanya ada port 'CSS Injection' yang sudah dikenalnya.

"Oh, mungkin model Bapak versi lama," kata Mbak Suminah acuh tak acuh. "Kalau begitu, coba saja cabut stekernya selama 30 detik."

"Mbak, ini meja kopi. Tidak ada stekernya."

"Ah, benar juga. Kalau begitu, coba berikan sedikit `padding` positif di sekelilingnya, Pak. Mungkin dia merasa terkekang."

Percakapan berlanjut dengan pola yang sama selama sepuluh menit berikutnya. Solusi Mbak Suminah berkisar dari menyarankan Pringgo untuk 'berbicara dengan lembut' kepada rak bukunya, hingga menanyakan apakah Pringgo sudah menginstal *firmware update* terbaru untuk sofanya (yang melibatkan mengunduh file 2GB bernama `sofa_os_patch_final_final_revised_v3.zip`). Pringgo akhirnya menyerah ketika Mbak Suminah menyarankan untuk mencoba `{ z-index: -999; }` pada seluruh ruang tamu untuk melihat apakah itu akan membuatnya 'lebih tenang'.

Saat Pringgo membanting telepon (secara metaforis, karena itu ponsel), bel pintunya berbunyi. Di depan pintu berdiri Bu Retno, tetangga sebelah Pringgo. Bu Retno adalah seorang pensiunan guru tata boga dengan rambut disanggul ketat, kacamata berbingkai tebal yang bertengger di ujung hidungnya, dan radar keingintahuan yang akan membuat dinas intelijen mana pun iri. Dia memegang piring berisi kue nastar, yang seperti biasa, beberapa di antaranya tampak sedikit terlalu cokelat di satu sisi – ciri khas ovennya yang sedikit miring.

"Siang, Mas Pringgo," sapanya, matanya melirik ke dalam apartemen, mencoba menangkap sekilas sumber suara *thud*, *klang*, dan MIDI Rick Astley yang telah menghantuinya selama beberapa hari terakhir. "Saya dengar... suara-suara aneh. Semuanya baik-baik saja? Saya bawa nastar."

"Oh, siang, Bu Retno," Pringgo tergagap, mencoba memblokir pandangan ke sofa yang masih berkedip samar. "Semuanya... baik. Hanya... sedang mendekorasi ulang."

"Dekorasi ulang dengan musik disko dan suara benda jatuh?" tanya Bu Retno, alisnya terangkat. Matanya menangkap terminal kecil yang menyala di lengan sofa. "Itu... alat musik baru, Mas?"

Pringgo merasa terjebak. Menjelaskan CSS pada furnitur kepada Bu Retno tampak seperti tugas yang lebih mustahil daripada men-debug sofa itu sendiri. Misteri di apartemen Pringgo kini memiliki saksi mata yang gigih.

## Babak Empat: Inspeksi Elemen, Kode Emosional, dan Petunjuk Tersembunyi

Didorong oleh kombinasi keputusasaan dan keengganan untuk membiarkan furniturnya mengalahkannya, Pringgo memutuskan pendekatan yang lebih drastis: dia akan 'menginspeksi elemen' furnitur ini sampai ke akar kodenya. Dia menghubungkan laptopnya ke port CSS Injection sofa menggunakan kabel adapter yang aneh (tentu saja tidak standar). Setelah beberapa kali mencoba menebak perintah login (`root/admin`? `gandrung/password123`?), dia berhasil masuk dengan kredensial default yang memalukan: `user/changeme`.

Apa yang dia temukan adalah mimpi buruk bagi setiap developer. Kode sumber 'firmware' sofa itu adalah campuran serampangan dari sintaks mirip CSS, beberapa bahasa skrip obskur yang tampaknya diciptakan sendiri oleh EEE (disebut 'FurniScript'), dan komentar-komentar yang sangat tidak membantu dan semakin aneh.

```css
/* TODO: Refactor mood-rendering engine. Currently relies too much on global biscuit variable. -DevGandrung */
#kenyamanan-utama {
  /* ... properti gaya normal ... */
  mood: slightly-annoyed; /* JANGAN DIUBAH MANUAL! Akan ditimpa oleh MoodEngine™ */
  attention-span: 37.5s; /* Berdasarkan tes A/B dengan hamster */
  desire-for-biscuits: moderate; /* Fluktuatif, jangan di-cache */
  itchiness-level: 2/10; /* Terutama di bagian sandaran kiri */
  political-leaning: undecided-but-leans-slightly-libertarian; /* Placeholder? Semoga. */
}

/* == MoodEngine™ Logic (JANGAN SENTUH!!! BAHAYA!!!) == */
/* function calculateMood() { ... kode FurniScript sepanjang 500 baris yang tidak bisa dipahami ... } */
/* setInterval(calculateMood, 5000); */

/* == Patch Darurat v1.2b == */
/* Jika sofa mencoba memesan pizza online lagi, terapkan ini: */
/* #kenyamanan-utama::before { content: "Tidak."; display: block; color: red; font-weight: bold; } */
```

Pringgo menatap layar, mulutnya sedikit terbuka. Furnitur ini tidak hanya diatur oleh CSS, ia memiliki *mood*, *attention span*, bahkan *itchiness level*? Dan apa-apaan dengan `desire-for-biscuits`? Apakah ini semacam lelucon internal developer?

Lalu matanya tertuju pada baris yang pernah dia abaikan di dokumentasi: `emotional-state`. Di kode sumber, nilai itu sekarang terbaca: `emotional-state: highly-volatile !important;`. Tanda `!important` itu terasa seperti teriakan minta tolong digital. Ini pasti akar masalahnya. Seluruh perilaku aneh furnitur itu – melayang, berubah warna, memainkan musik buruk – kemungkinan besar adalah manifestasi dari 'ketidakstabilan emosional' digital ini.

Pringgo mencoba dengan hati-hati mengubah nilainya kembali:
`#kenyamanan-utama { emotional-state: stable; }`
Dia menekan Enter. Untuk sesaat, sofa berhenti berkedip. Lalu, dengan bunyi *bloop* kecil, nilai itu kembali menjadi `highly-volatile !important;`. Ada sesuatu dalam 'MoodEngine™' itu yang terus menimpanya.

Saat Pringgo sedang menatap frustrasi pada kode yang membingungkan, ketukan di pintu kembali terdengar. Bu Retno lagi.

"Maaf mengganggu lagi, Mas Pringgo," katanya, kali ini tanpa membawa piring. "Tapi saya tidak sengaja menjatuhkan resep andalan saya, Ayam Kodok Glasir Madu, dan kertasnya terbang ke bawah pintu Mas Pringgo. Boleh saya ambil?"

Ini jelas alasan yang dibuat-buat. Tapi Pringgo terlalu lelah untuk berdebat. Dia membuka pintu lebih lebar. "Silakan, Bu."

Saat Bu Retno membungkuk (dengan sengaja sangat lambat) untuk mencari resep imajiner di dekat pintu, matanya tertuju pada layar laptop Pringgo yang masih terhubung ke sofa. Dia membaca sekilas baris kode yang terpampang di sana.

"Oh," katanya dengan polos, menunjuk ke layar. "`desire-for-biscuits: high;`... Itu artinya apa, Mas? Sofanya mau biskuit?"

Pringgo hampir tertawa karena absurditas pertanyaan itu. "Tidak, Bu. Itu hanya... istilah teknis. Tidak berarti apa-apa."

Tapi pertanyaan Bu Retno menanamkan sebuah ide gila di benak Pringgo. Dia melihat kembali ke baris kode itu. `desire-for-biscuits`. Keinginan akan biskuit. Itu muncul beberapa kali di komentar dan variabel. Lalu dia teringat ucapan Mbak Suminah di telepon tentang `biscuit-receptacle`. Dan dia ingat melihat port kecil lain di dekat port CSS Injection, yang dia asumsikan sebagai port diagnostik atau USB biasa. Dia memeriksanya lagi. Port itu bentuknya aneh, tidak seperti port standar mana pun. Dan di sampingnya, terukir sangat kecil, hampir tak terlihat, adalah ikon... biskuit.

Bukti itu tersembunyi di depan mata selama ini. Di dokumentasi yang dia abaikan, di komentar kode yang dia anggap lelucon, di perkataan *customer support* yang dia anggap tidak kompeten, dan di port fisik yang dia abaikan.

## Babak Lima: Kudapan Kunci, Ketenangan Sementara, dan Nastar sebagai Layanan

Pikiran Pringgo berpacu. Mungkinkah... mungkinkah ini benar-benar sesederhana itu? Apakah furnitur super canggih yang dikendalikan CSS ini pada dasarnya hanya... rewel karena lapar? Itu sangat bodoh. Itu sangat absurd. Itu sangat... mungkin benar, mengingat dia berurusan dengan produk dari Ergonomika Estetika Eternals.

Dia melihat piring nastar Bu Retno yang tadi diletakkan di meja (yang untungnya sedang dalam fase diam sejenak dalam siklus `margin: auto;`-nya).

"Bu Retno," kata Pringgo perlahan, sebuah rencana gila terbentuk di kepalanya. "Boleh saya... pinjam satu nastar?"

Bu Retno tampak bingung, tapi mengangguk. "Tentu, Mas. Ambil saja. Tapi yang agak gosong itu mungkin rasanya..."

"Tidak apa-apa, Bu. Justru mungkin itu yang dibutuhkan."

Pringgo mengambil satu nastar yang bagian bawahnya berwarna cokelat tua arang. Dia berlutut di depan sofa, yang masih memancarkan cahaya merah samar. Dia menatap port berbentuk biskuit itu. Dia menatap nastar di tangannya. Ini terasa seperti puncak dari semua keputusan buruk dalam hidupnya.

Dengan doa singkat kepada dewa-dewa kode yang bersih dan logika yang waras, Pringgo dengan hati-hati memasukkan nastar Bu Retno ke dalam port berbentuk biskuit. Nastar itu pas sekali, dengan bunyi *klik* yang memuaskan.

Seketika, keajaiban (atau mungkin hanya rekayasa aneh) terjadi.

Lampu strobo merah di sofa padam. Warna hijau limau yang menyilaukan memudar menjadi krem netral yang menenangkan. Suara *whirring* berhenti. Sofa itu turun perlahan ke lantai dengan keanggunan yang mengejutkan, mendarat tanpa suara. Di layar laptop Pringgo, baris kode itu berubah: `emotional-state: content;`. Properti `desire-for-biscuits` turun menjadi `low`.

Kemudian, seolah-olah sebagai reaksi berantai, meja kopi berhenti bergerak dan menetap dengan tenang di tempatnya. Rak buku mengeluarkan suara *clink* lembut, dan buku-buku yang berserakan di lantai melayang kembali ke tempatnya, kali ini diatur dengan rapi berdasarkan genre dan tinggi, persis seperti yang diinginkan Pringgo.

Keheningan memenuhi apartemen, hanya dipecahkan oleh suara napas Pringgo dan Bu Retno yang ternganga.

"Jadi," kata Bu Retno pelan, memecah keheningan. "Sofanya... memang mau kue?"

Pringgo hanya bisa mengangguk, terlalu tercengang untuk berbicara. Ternyata, solusi untuk bug CSS yang kompleks dan firmware furnitur yang tidak stabil bukanlah kode yang lebih rumit, tetapi karbohidrat sederhana dalam bentuk kue kering. Properti `comfort-input-method: direct-placement;` yang tersembunyi di dokumentasi kini masuk akal secara absurd.

Cerita Pringgo tidak berakhir di situ, tentu saja. Ketenangan itu hanya sementara. Beberapa hari kemudian, meja kopi mulai bergetar lagi, dan rak buku mencoba mengurutkan kaus kaki Pringgo berdasarkan tingkat kebauan. Pringgo menemukan bahwa setiap furnitur FK3 memiliki 'preferensi kudapan' yang berbeda (meja kopi ternyata lebih suka kue jahe, rak buku menyukai keripik kentang rasa rumput laut).

Hidup Pringgo Susilo Utomo berubah. Dia kini bukan hanya seorang *front-end developer*, tetapi juga seorang *curator* kudapan untuk perabot rumah tangganya. Bu Retno, melihat peluang bisnis, memulai layanan langganan "Kudapan Ketenangan Furnitur Bu Retno", mengirimkan berbagai macam kue dan keripik ke apartemen Pringgo setiap minggu.

Pringgo sering duduk di sofanya yang kini berwarna krem netral (dia tidak berani mengubahnya lagi), merenungkan absurditas eksistensinya. Dia telah membeli furnitur yang dikendalikan CSS, hanya untuk berakhir memberinya makan kue nastar agar tidak mengamuk. Mungkin ini adalah komentar halus tentang hubungan manusia dengan teknologi, atau mungkin Bapak Gandrung Pusponegoro hanya benar-benar aneh.

Pringgo membuka terminal sofa untuk terakhir kalinya hari itu. Dia tergoda untuk menambahkan `{ biscuit-preference: "chocolate-chip"; }`. Tapi dia menahan diri. Dunia furnitur berkode CSS adalah tempat yang aneh dan tidak dapat diprediksi. Lebih baik tidak mengambil risiko. Setidaknya, untuk saat ini, ruang tamunya tenang. Dan berkat Bu Retno, selalu ada aroma samar kue panggang di udara.

---
**Illustration:** "A slightly panicked man (Pringgo) kneeling in front of a slightly glowing, minimalist beige sofa. He is carefully inserting a burnt-looking crescent-shaped cookie (nastar) into a strange, biscuit-shaped port on the sofa's armrest. In the background, a coffee table is frozen mid-slide towards the center of the room, and a bookshelf looks suspiciously neat. An elderly woman (Bu Retno) peeks from the doorway with a curious expression, holding an empty plate. The scene has a slightly absurd, technological-meets-domestic-chaos vibe. Style: cartoonish realism with a touch of Douglas Adams' aesthetic."