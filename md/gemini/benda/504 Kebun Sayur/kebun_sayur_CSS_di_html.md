# Petak Persegi Sempurna Pak Kasmanto

Pak Kasmanto memandang petak kebun sayurnya dengan kepuasan yang hanya bisa dipahami oleh seorang arsitek informasi yang baru saja berhasil men-deploy struktur database tanpa satu pun error validasi, atau seorang dewa minor yang bertanggung jawab atas kerapian susunan molekul dalam sebongkah granit. Kebunnya bukan sekadar sebidang tanah di belakang rumah suburban yang membosankan; itu adalah mahakarya tata letak, sebuah simfoni visual presisi horticultural yang diterjemahkan dari bahasa Cascading Style Sheets.

"Lihat, Murni," katanya kepada istrinya yang sedang berusaha keras membaca novel roman di kursi taman reyot, berusaha mengabaikan monolog suaminya yang sudah memasuki iterasi ke-empat pagi itu. "Perhatikan `div.bedengan-wortel`. Aku sudah menerapkan `padding: 10px;` dan `margin-bottom: 20px;`. Jarak antar wortel konsisten, rapi, siap untuk *rendering* optimal saat panen."

Bu Murni bergumam tanpa mengalihkan pandangan dari halaman bukunya, sesuatu yang terdengar seperti campuran antara "Ya, bagus, Mas" dan desahan lelah seekor tapir yang terjebak macet di jalan tol.

Pak Kasmanto, seorang pensiunan *frontend developer* yang menemukan panggilan hidup keduanya dalam menata ulang hukum alam sesuai spesifikasi W3C, mengabaikan gumaman tersebut. Baginya, kebun adalah *browser* alam semesta, dan tugasnya adalah menulis kode visual yang paling elegan untuk ditampilkan di dalamnya. Tanah adalah `body`, petak-petak adalah `div` dengan `id` atau `class` spesifik (`#petak-tomat-cherry`, `.baris-kubis-ungu`), dan tanaman adalah elemen (`img`, `p`, atau mungkin `span` jika ukurannya kecil) yang harus diatur posisinya dengan akurasi piksel – atau dalam kasus ini, akurasi sentimeter akar.

"Masalahnya," lanjut Pak Kasmanto, mengelus dagunya sambil menatap barisan bibit bayam yang baru tumbuh, "adalah `line-height` antar daun bayam ini. Terlalu rapat. Membuat teks… maksudku, barisan… sulit dibaca oleh mata. Mungkin aku perlu menambahkan sedikit `letter-spacing`? Atau mungkin ini masalah `font-family` bayamnya? Mungkin varietas 'Spinacia Oleracea Helvetica Neue' akan lebih baik?"

Bu Murni akhirnya menutup bukunya dengan bunyi *brak* yang cukup keras untuk mengejutkan seekor kucing tetangga yang sedang mempertimbangkan untuk melakukan *mouseover* ilegal ke petak ikan lele Pak Kasmanto. "Mas, itu bayam. Bukan paragraf di layar komputer. Mereka tumbuh begitu saja. Biarkan saja mereka tumbuh."

"Ah, Murni," Pak Kasmanto tersenyum maklum, seolah sedang menjelaskan konsep *asynchronous JavaScript* kepada suku pedalaman yang baru pertama kali melihat sendok. "Justru itu intinya! 'Tumbuh begitu saja' itu tidak efisien, tidak terstruktur, tidak… *semantic*. Kebun ini harus menjadi contoh *best practice* dalam desain agrikultural. Bayangkan jika semua kebun di dunia ini mengikuti standar *markup* yang benar! Produktivitas pangan global akan meningkat, *user experience* para petani akan membaik, dan kita bisa mulai memikirkan *dark mode* untuk musim kemarau!"

Bu Murni hanya menggelengkan kepala dan kembali membuka bukunya, kali ini dengan tekad baja untuk mencapai akhir bab meskipun alam semesta di sekitarnya – atau setidaknya kebun belakang rumahnya – sedang mengalami refaktorisasi kode besar-besaran.

## Margin, Padding, dan Misteri Perkecambahan

Minggu-minggu berlalu dalam serangkaian eksperimen tata letak yang intens. Pak Kasmanto menghabiskan paginya dengan meteran gulung, waterpas digital, dan buku catatan tebal berisi diagram skematik kebunnya, lengkap dengan anotasi CSS. Dia mencoba menerapkan `border-radius: 50%;` pada petak lobak, berharap mereka akan tumbuh dalam lingkaran sempurna. Dia mengatur barisan bawang daun dengan `display: flex; justify-content: space-between;`, berharap mereka akan secara otomatis menjaga jarak yang sama.

Namun, alam semesta, atau setidaknya *rendering engine* kebun belakang rumahnya, tampaknya memiliki interpretasi yang agak… liberal terhadap kode yang ia tulis. Wortel-wortel di petak `.bedengan-wortel` memang mulai menunjukkan lengkungan aneh pada bahu mereka, seolah-olah malu-malu mencoba meniru `border-radius`, tetapi hasilnya lebih mirip wortel yang mencoba yoga ekstrem dan gagal total.

"Hm," gumam Pak Kasmanto sambil mengamati sebuah wortel yang meliuk seperti tanda tanya terbalik. "Render `border-radius` pada elemen `carrot-root` ini agak buggy. Mungkin perlu *vendor prefix*? `-webkit-carrot-radius`? `-moz-carrot-radius`? Atau mungkin ini masalah *box-sizing*?"

Lobak-lobak di petak lingkarannya menolak tumbuh dalam formasi melingkar sempurna. Mereka berkumpul di tengah, seolah sedang berdiskusi tentang betapa tidak masuk akalnya permintaan Pak Kasmanto, meninggalkan `margin` yang lebar dan kosong di tepi lingkaran, seperti donat yang kehilangan lubangnya.

"Elemen `radish-cluster` ini tidak menghormati `width: 100%; height: 100%;` dari *parent container* `#petak-lobak-melingkar`," keluh Pak Kasmanto pada buku catatannya. "Mungkin ada *inheritance* properti yang aneh dari *global scope* tanah? Atau mungkin aku lupa mendeklarasikan `<!DOCTYPE html>` di awal petak?"

Keanehan tidak berhenti di situ. Bibit bayam yang dikhawatirkannya memiliki `line-height` terlalu rapat, kini malah tumbuh dengan jarak antar daun yang sangat renggang, seolah-olah seseorang menerapkan `letter-spacing: 5em;` pada setiap helai daun. Hasilnya adalah tanaman bayam yang tampak seperti antena TV rusak, jarang dan canggung.

Bu Murni, ketika diminta pendapatnya, hanya berkomentar datar, "Mungkin kurang pupuk, Mas. Atau terlalu banyak kamu semprot pakai cairan aneh dari botol bekas pembersih *keyboard* itu."

Pak Kasmanto mendengus. "Itu bukan cairan aneh, Murni. Itu adalah *liquid nutrient solution* dengan formula NPK yang dioptimalkan secara algoritmik. Dan botol itu sudah aku *sterilize* dengan standar ISO 9001." Ia melirik ke sudut gudang kecil tempat peralatan berkebunnya disimpan. Di sana, di antara cangkul dan sekop, tergeletak sebuah alat penyiram otomatis yang telah ia modifikasi dengan *Raspberry Pi*, sensor kelembaban tanah, dan sebuah skrip Python yang ia tulis sendiri untuk mengatur jadwal penyiraman berdasarkan data cuaca *real-time* dari API BMKG dan, entah kenapa, harga saham terbaru perusahaan teknologi. Skrip itu berjalan mulus, setidaknya menurut *log console* yang ia periksa setiap malam. Tidak mungkin alat itu penyebabnya. Itu adalah puncak efisiensi siber-agrikultural.

## Debugging Gulma dengan Semprotan Magenta

Masalah terbesar Pak Kasmanto, bagaimanapun, adalah gulma. Mereka adalah *pop-up ads* yang mengganggu, *malware* organik, elemen liar yang muncul tanpa deklarasi di *stylesheet* alam. Mereka tumbuh di `margin`, menyusup ke `padding`, dan terkadang bahkan berani muncul tepat di tengah-tengah elemen penting seperti tomat atau cabai, mengacaukan `z-index` dan merusak komposisi visual.

"Gulma ini," geram Pak Kasmanto pada suatu pagi, menatap sekelompok rumput liar yang dengan kurang ajarnya tumbuh membentuk pola *gradient* linier di antara barisan kubisnya, "jelas-jelas tidak mengikuti *grid system*! Mereka ini `display: block !important;` yang merusak segalanya!"

Dia mencoba berbagai pendekatan *debugging*. Mencabutnya secara manual terasa seperti menghapus *cache* satu per satu – melelahkan dan tidak efisien. Menggunakan herbisida kimia terasa seperti memakai `* { display: none; }` – terlalu brutal dan berisiko merusak elemen lain.

Akhirnya, ia menemukan solusi yang menurutnya brilian. Di gudangnya, tersimpan beberapa kaleng cat semprot sisa proyek *custom casing* PC lamanya. Salah satunya berwarna magenta terang yang mencolok mata, dengan kode warna heksadesimal `#FF00FF` tertulis di labelnya.

"Aha!" seru Pak Kasmanto. "Aku akan menandai setiap *bug* – maksudku, gulma – dengan warna ini. Ini akan memudahkan identifikasi saat proses *refactoring* – eh, penyiangan massal nanti. Ini seperti menggunakan *debugger tools* di *browser*!"

Maka, dimulailah Operasi Magenta. Dengan ketelitian seorang *pixel artist*, Pak Kasmanto menyemprotkan titik-titik atau garis-garis magenta terang pada setiap helai gulma yang berani menunjukkan dirinya. Kebunnya kini mulai terlihat seperti kanvas lukisan abstrak yang dibuat oleh seniman avant-garde yang terlalu banyak minum kopi, dengan bercak-bercak `#FF00FF` menghiasi lanskap hijaunya.

"Lihat, Murni!" katanya bangga, menunjukkan hasil karyanya. "Sekarang semua *error* visual terdokumentasi dengan baik. Tinggal menunggu *patch update* berikutnya."

Bu Murni melirik sekilas dari balik novelnya. "Mas," katanya pelan, "itu kaleng cat semprot buat plastik dan metal, bukan buat tanaman. Lagipula, warna magenta itu… agak norak, ya?"

"Nora?" Pak Kasmanto tampak tersinggung. "#FF00FF itu warna standar untuk *highlighting* kesalahan dalam banyak IDE! Ini bukan soal estetika, Murni, ini soal fungsionalitas *debugging*!" Ia kemudian bergumam sendiri, "Mungkin aku perlu menambahkan `filter: grayscale(100%);` pada elemen gulma setelah disemprot, untuk menandakan mereka sudah *deprecated*..."

Tanpa ia sadari, cat semprot magenta itu bukan sekadar penanda visual. Kandungan kimianya yang tidak lazim, ketika berinteraksi dengan tanah yang sudah jenuh dengan *liquid nutrient solution* algoritmiknya dan mungkin sinyal aneh dari alat penyiram otomatis *Raspberry Pi*-nya, mulai memicu reaksi berantai yang lebih aneh lagi di dalam ekosistem mikro kebunnya.

## Rendering Tomat yang Agak Lambat

Efek samping pertama yang paling nyata dari Operasi Magenta dan kondisi kebun yang semakin tidak stabil adalah pada petak tomat. Tomat-tomat Pak Kasmanto, yang ia harapkan akan mengikuti `transition: background-color 0.5s ease-in-out;` dari hijau ke merah saat matang, mulai menunjukkan perilaku *rendering* yang sangat aneh.

Beberapa tomat tetap berwarna hijau pekat meskipun ukurannya sudah sebesar kepalan tangan bayi gorila. Yang lain berubah warna menjadi merah, tapi hanya di satu sisi, seolah-olah *gradient* warnanya macet di tengah jalan. Ada juga tomat yang warnanya berkedip-kedip antara hijau dan kuning pucat, seperti lampu neon yang mau mati.

Yang paling membingungkan adalah tomat-tomat di dekat area yang paling banyak disemprot cat magenta. Tomat-tomat ini mulai menunjukkan efek `:hover`. Ketika Pak Kasmanto menyentuhnya, warnanya berubah seketika dari hijau kusam menjadi… magenta terang `#FF00FF`. Begitu tangannya ditarik, warnanya kembali hijau.

"Luar biasa!" seru Pak Kasmanto, mencatat temuannya dengan antusias. "Elemen `tomato-fruit` ini sekarang responsif terhadap *user interaction*! Ini adalah implementasi `:hover` state yang tidak disengaja! Mungkin karena *cascading effect* dari properti `#FF00FF` pada elemen gulma di dekatnya? Atau mungkin ada *event listener* alami yang aktif?"

Dia mencoba bereksperimen lebih lanjut. "Bagaimana kalau `:active` state?" gumamnya, lalu menekan sebuah tomat magenta dengan jarinya. Tomat itu tidak berubah warna lagi, tapi malah mengeluarkan bunyi 'squish' pelan dan sedikit jusnya menyembur keluar. "Ah, *state* `:active` tampaknya memicu *function* `squeeze()`. Perlu di-*refactor* agar tidak destruktif."

Bu Murni, yang kebetulan lewat membawa keranjang cucian, melihat suaminya sedang asyik 'mengklik' tomat-tomatnya. "Mas, kamu ngapain mainan tomat?"

"Ini bukan mainan, Murni! Ini *usability testing*! Aku sedang mengamati *feedback visual* dari elemen tomat ini. Ternyata *rendering engine* alam cukup canggih juga, bisa menangani *pseudo-class* seperti `:hover`."

"Itu tomatnya aneh, Mas," kata Bu Murni, menunjuk tomat yang berkedip. "Kemarin aku lihat ada ulat bulu warna-warni joget-joget di dekat situ. Mungkin tomatnya keracunan?"

"Ulat bulu warna-warni?" Pak Kasmanto mengerutkan kening. "Jangan-jangan itu bukan ulat, tapi *script* pihak ketiga yang menyebabkan *layout shifting* dan *rendering artifact*? Mungkin dari *CDN* (Cacing Delivery Network) tetangga? Harus kuinvestigasi."

Dia segera mengambil kaca pembesarnya, yang ia sebut sebagai 'Inspect Element Tool', dan mulai mencari ulat bulu warna-warni itu, bertekad untuk menemukan sumber *bug* visual di kebunnya. Sementara itu, tomat-tomatnya terus berkedip dan berubah warna seperti instalasi seni digital yang gagal.

## Ketika Kubis Memutuskan untuk Float Left (Terlalu Jauh)

Obsesi Pak Kasmanto pada tata letak mencapai puncaknya pada barisan kubis ungu. Dia telah dengan susah payah menanamnya dalam barisan lurus sempurna, dimaksudkan untuk mengikuti aturan `float: left;` agar barisan berikutnya secara otomatis menempati ruang di sebelahnya. Untuk beberapa waktu, ini tampak berhasil. Kubis-kubis itu tumbuh subur, membentuk lautan ungu yang terstruktur rapi.

Namun, suatu pagi, Pak Kasmanto menemukan pemandangan yang membuatnya mempertanyakan hukum fisika dasar – atau setidaknya, implementasi `float` dalam *rendering engine* kebunnya. Barisan kubis terdepan, yang paling dekat dengan pagar pembatas kebun tetangga, Pak Bronto, tampak sedikit… bergeser. Bukan sekadar tumbuh miring, tapi seluruh barisan itu seolah-olah terangkat sedikit dari tanah dan benar-benar 'mengambang' beberapa sentimeter ke kiri, melintasi batas petak yang telah ia tandai dengan hati-hati menggunakan pasak bambu berlabel `border: 1px solid #ccc;`.

"Tidak mungkin!" seru Pak Kasmanto, bergegas mendekat. Dia berjongkok, memeriksa pangkal batang kubis. Benar saja, akar-akar mereka tampak sedikit terangkat dari tanah, dan seluruh barisan itu kini melayang tipis di atas permukaan, menjorok ke area yang seharusnya menjadi `margin-left` dari petak kubis.

"Ini pasti karena properti `float: left;`!" gumamnya takjub sekaligus ngeri. "Tapi seharusnya tidak se-literal ini! `float` itu untuk tata letak, bukan levitasi! Apa mungkin *rendering engine* ini salah menginterpretasikan spesifikasi CSS 2.1? Atau jangan-jangan ini efek samping dari *nutrient solution* algoritmikku yang mengandung… hmm, apa ya kemarin aku tambahkan? Bubuk meteorit halus untuk elemen jejak?"

Bu Murni, yang sedang menyiram anggrek di teras, melihat suaminya berbicara sendiri pada barisan kubis. "Mas, kubisnya kenapa itu? Kok kayak mau kabur?"

"Bukan kabur, Murni!" sahut Pak Kasmanto. "Ini adalah manifestasi fisik dari properti `float`. Agak berlebihan, memang. Sepertinya aku perlu menambahkan `clear: both;` pada elemen pagar Pak Bronto untuk mencegah *overflow* ini."

Namun, keesokan harinya, situasinya semakin parah. Barisan kubis itu kini benar-benar telah melayang melintasi pagar rendah dan mendarat dengan lembut di halaman rumput Pak Bronto, meninggalkan jejak akar yang tercabut di tanah Pak Kasmanto. Kubis-kubis itu tampak puas di lokasi baru mereka, daun-daun ungunya berkilauan di bawah sinar matahari pagi.

Pak Bronto, seorang pensiunan tentara bertubuh kekar yang hobinya mengkilapkan koleksi medali perangnya, keluar rumah untuk mengambil koran dan mendapati invasi kubis ungu di halamannya. Wajahnya mengeras.

"KASMANTO!" raungnya, suaranya menggelegar seperti meriam. "KUBIS SIAPA INI YANG PARKIR SEMBARANGAN DI HALAMAN SAYA?!"

Pak Kasmanto tergopoh-gopoh menghampiri pagar. "Maaf, Pak Bronto! Itu… eh… ada sedikit masalah *layout rendering* pada elemen `.baris-kubis-ungu` saya. Properti `float: left;`-nya agak terlalu agresif. Saya sedang coba *debug*."

Pak Bronto menatapnya dengan pandangan tidak percaya. "Layout rendering? Float left? Kamu ngomong apa, Kasmanto? Ini kubis! Bukan halaman web! Ambil kembali sayuran terbangmu ini sebelum saya jadikan kompos!"

Dengan susah payah, dibantu oleh Pak Bronto yang menggerutu tanpa henti tentang disiplin militer dan batas properti, Pak Kasmanto berhasil 'mengembalikan' barisan kubis itu ke petaknya. Dia segera menancapkan serangkaian pasak bambu tambahan di sekeliling petak kubis, masing-masing dilabeli dengan spidol permanen: `overflow: hidden !important;`. Dia berharap itu cukup untuk menahan ambisi levitasi para kubisnya. Di buku catatannya, ia menulis: `/* TODO: Fix floating cabbages before Tuesday. Possibly related to anti-gravity properties of #FF00FF paint interacting with Pi-controlled sprinkler system? Investigate further. */` Catatan ini, ditulis dengan tergesa-gesa di margin, tampak tidak penting saat itu.

## Inspeksi Elemen Siput dan Konsol Kesalahan Alam

Masalah di kebun Pak Kasmanto tidak terbatas pada perilaku anomali tanaman. Fauna lokal pun tampaknya ikut terpengaruh oleh eksperimen CSS horticulturalnya. Siput, misalnya. Biasanya, siput adalah hama yang lamban dan mudah diprediksi. Namun, siput-siput di kebun Pak Kasmanto mulai menunjukkan pola pergerakan yang membingungkan.

Mereka tidak lagi merayap lurus menuju daun selada yang paling lezat. Sebaliknya, mereka bergerak dalam jalur zig-zag yang aneh, kadang berputar-putar di tempat seolah terjebak dalam *infinite loop*, atau tiba-tiba melesat lurus dengan kecepatan yang tidak wajar melintasi petak, hanya untuk berhenti mendadak di bawah daun kangkung, seolah menabrak `<div>` tak terlihat.

"Perilaku elemen `snail-entity` ini tidak konsisten," gumam Pak Kasmanto sambil mengamati seekor siput yang sedang berputar-putar di atas batu bata yang ia gunakan sebagai `border` petak. "Apakah ini *bug* navigasi? Atau mungkin *pathfinding algorithm*-nya rusak?"

Dia mengeluarkan 'Inspect Element Tool' alias kaca pembesarnya dan mendekat. "Mari kita lihat *properties*-nya." Dia mengamati cangkang siput itu. "Hmm, `background: url('spiral-pattern.png'); border-radius: 50%; box-shadow: 2px 2px 5px rgba(0,0,0,0.3);`. Tampaknya normal. Tapi `position: absolute;`? Itu menjelaskan pergerakan anehnya! Tapi kenapa `absolute`? Seharusnya `relative` terhadap *parent container* `garden-bed`!"

Dia kemudian mencoba mencari 'Konsol Kesalahan Alam'. Karena tidak ada layar fisik untuk itu, dia memutuskan untuk menggunakan telinganya. Dia berlutut, menempelkan telinga ke tanah, berharap mendengar pesan *error* dari *runtime environment* kebunnya.

"Ada suara aneh, Mas?" tanya Bu Murni, yang lagi-lagi memergokinya dalam posisi ganjil.

"Ssstt!" bisik Pak Kasmanto. "Aku sedang mencoba mendengarkan *console log*. Mungkin ada pesan *error* tentang siput ini. Ah! Aku dengar sesuatu! Seperti… 'Uncaught TypeError: Cannot read property 'lettuceTarget' of null'?"

Bu Murni menghela napas. "Itu suara jangkrik, Mas. Dan mungkin perutmu keroncongan."

Tidak puas, Pak Kasmanto memutuskan pendekatan lain. Dia mengambil beberapa siput, menandai cangkang mereka dengan titik-titik kecil cat `#FF00FF` (tentu saja), dan menempatkan mereka di dalam sebuah kotak kardus yang telah ia gambar dengan diagram alur logika percabangan `if-else`.

"Sekarang," katanya pada siput-siput itu, "mari kita lakukan *unit testing*. Jika kalian bergerak ke arah 'Daun Selada', berarti logikanya benar. Jika kalian bergerak ke 'Tembok Kardus', berarti ada *bug* dalam *conditional statement* kalian."

Siput-siput itu, tentu saja, tidak bergerak sesuai diagram alur. Mereka malah bergerombol di sudut kotak, kemungkinan besar sedang membahas betapa anehnya manusia yang menangkap mereka. Pak Kasmanto mencatat hasil ini sebagai: "*Unit test failed. Element `snail-entity` does not respond to standard flowchart protocols. Possible issue with core logic engine or compatibility with cardboard environment.*" Dia sama sekali tidak mempertimbangkan kemungkinan bahwa siput hanyalah siput.

## Tetangga Sebagai User Agent yang Tidak Kooperatif

Interaksi Pak Kasmanto dengan dunia luar, terutama tetangganya, Pak Bronto, menjadi semakin tegang seiring dengan meningkatnya keanehan di kebunnya. Pak Bronto, dengan latar belakang militernya, menghargai keteraturan dan batas yang jelas. Kebun Pak Kasmanto, dengan kubis terbang dan tomat berkedipnya, adalah antitesis dari semua yang ia yakini.

"Kasmanto," kata Pak Bronto suatu sore, berdiri kaku di depan pagar pembatas, "kemarin saya lihat ada labu di kebunmu yang warnanya berubah jadi biru neon pas ada petir. Itu normal?"

Pak Kasmanto sedang sibuk mengatur ulang posisi batu-batu kerikil di jalur setapak kebunnya, mencoba menerapkan `flex-wrap: wrap;` agar batu-batu itu tertata rapi secara otomatis. "Oh, itu, Pak Bronto?" jawabnya tanpa menoleh. "Itu bukan labu biasa. Itu `element#pumpkin-interactive`. Saya sedang menguji coba *media query* untuk kondisi cuaca ekstrem. `(@media (condition: thunderstorm)) { #pumpkin-interactive { background-color: #00FFFF; animation: pulse 1s infinite; } }`. Sepertinya berhasil, ya?"

Pak Bronto memijat pelipisnya. "Jadi, labumu itu berubah warna kalau ada petir? Sengaja?"

"Tentu saja! Itu fitur responsif! Bayangkan kalau semua tanaman bisa bereaksi terhadap lingkungan secara visual. Kita bisa tahu kapan akan hujan hanya dengan melihat warna bunga matahari!"

"Saya lebih suka lihat ramalan cuaca di TV, Kasmanto," kata Pak Bronto datar. "Dan ngomong-ngomong, kemarin saya lihat kamu menyiram tanaman pakai alat aneh yang ada lampunya kelap-kelip. Itu apa lagi?"

Pak Kasmanto tersenyum bangga. "Ah, itu *Smart Sprinkler System v2.0* saya! Ditenagai *Raspberry Pi*, terhubung ke *cloud*, menggunakan AI untuk memprediksi kebutuhan air setiap tanaman secara individual berdasarkan data sensor dan algoritma *machine learning*..."

"Bunyinya kayak mesin fotokopi rusak," potong Pak Bronto. "Dan sejak kamu pakai alat itu, sinyal Wi-Fi di rumah saya jadi sering putus-putus. Ada hubungannya?"

Pak Kasmanto mengerutkan dahi. "Hmm, *interference* Wi-Fi? Tidak mungkin. Skrip saya sudah dioptimalkan untuk penggunaan *bandwidth* minimal. Mungkin *router* Bapak yang perlu di-*update firmware*-nya? Atau mungkin Bapak menggunakan *browser* yang sudah *outdated* untuk mengakses internet?"

Pak Bronto hanya bisa menatap kosong ke arah Pak Kasmanto, lalu perlahan mundur kembali ke rumahnya, bergumam tentang betapa lebih sederhananya hidup di barak militer dulu. Pak Kasmanto menganggap ini sebagai bukti bahwa Pak Bronto adalah *user agent* yang tidak kooperatif, gagal mengapresiasi inovasi teknologi di depan matanya. Dia sama sekali tidak curiga bahwa alat penyiram canggihnya itulah yang mungkin menjadi sumber dari semua kekacauan – bukan hanya sinyal Wi-Fi Pak Bronto, tapi juga perilaku aneh tanaman dan tanah di kebunnya. Alat itu, bukti kejeniusannya, tersembunyi di depan mata sebagai biang keladi.

## Framework 'Bootstrap' untuk Timun Merambat

Merasa bahwa pendekatan CSS murni mungkin terlalu rumit untuk dikelola, Pak Kasmanto memutuskan untuk menerapkan 'framework' pada bagian kebun yang paling tidak terstruktur: tanaman timun merambat. Tanaman ini tumbuh liar, menjalar ke mana-mana tanpa aturan, seperti kode *spaghetti* yang ditulis oleh programmer magang yang terlalu banyak minum minuman berenergi.

"Ini tidak bisa dibiarkan!" deklarasi Pak Kasmanto. "Tanaman timun ini butuh struktur responsif! Butuh *grid system*! Butuh… 'Bootstrap'!"

Tentu saja, dia tidak benar-benar mengunduh *framework* Bootstrap. Sebaliknya, dia mencoba meniru prinsip-prinsipnya menggunakan bahan-bahan fisik. Dia membangun kerangka kayu rumit dengan sistem palang dan kolom yang presisi, meniru *grid layout* 12 kolom Bootstrap. Setiap titik persimpangan kayu ia tandai dengan label seperti `.col-md-4`, `.row`, dan bahkan `.container-fluid`.

Dia kemudian dengan hati-hati mencoba mengarahkan sulur-sulur timun untuk merambat mengikuti kerangka tersebut. "Kamu," katanya pada sebuah sulur, "kamu adalah `div` utama. Kamu harus mengisi 8 kolom pada *medium screen*. Jadi, merambatlah ke arah penanda `.col-md-8` itu!"

Sulur timun itu, tentu saja, tidak mengerti konsep *responsive grid system*. Ia tetap merambat ke arah sinar matahari terdekat, mengabaikan kerangka kayu canggih Pak Kasmanto.

Frustrasi, Pak Kasmanto mencoba pendekatan lain. Dia mengambil kaleng cat semprot `#FF00FF` lagi (yang isinya mulai menipis) dan menyemprotkan garis-garis magenta pada kerangka kayu di tempat-tempat di mana sulur seharusnya 'patah' atau 'membungkus' ke baris berikutnya, meniru perilaku *breakpoints* dalam desain responsif.

"Mungkin ini akan memberikan petunjuk visual yang lebih jelas bagi *rendering engine* timun," gumamnya.

Efeknya tidak terduga. Sulur-sulur timun yang terkena atau tumbuh di dekat cat magenta mulai menunjukkan perilaku yang lebih aneh lagi. Mereka tidak hanya mengabaikan kerangka, tetapi mulai tumbuh dengan kecepatan luar biasa, melilit apa saja yang ada di dekatnya – termasuk alat berkebun, sepatu bot Pak Kasmanto yang tergeletak di dekatnya, dan bahkan kaki Bu Murni ketika dia lengah saat menjemur pakaian.

"Mas! Tolong! Kaki saya di-`bind` sama timun!" seru Bu Murni panik.

Pak Kasmanto datang berlari, bukan dengan gunting, tapi dengan buku catatannya. "Luar biasa! Sepertinya cat magenta ini mengaktifkan semacam *event binding* yang agresif pada elemen `cucumber-vine`! Ini bisa jadi fitur, Murni! Bayangkan sistem pengikat otomatis untuk panen!"

Butuh waktu setengah jam dan sebilah golok tumpul untuk membebaskan Bu Murni, yang setelah itu menyatakan zona larangan terbang sejauh 10 meter dari petak timun. Pak Kasmanto mencatat insiden itu sebagai: "*Successful test of auto-binding feature on `cucumber-vine` element. Requires further refinement for user safety. Consider adding `cursor: pointer;` property to indicate interactive areas.*"

## Deployment Panen yang Penuh Kejutan Sintaksis

Akhirnya, tiba saatnya 'deployment' besar: panen. Pak Kasmanto mendekati momen ini dengan antisipasi seorang *developer* yang akan meluncurkan aplikasi baru ke jutaan pengguna. Dia menyiapkan keranjang-keranjang berlabel (`#harvest-container-tomatoes`, `.harvest-batch-cabbages`), memakai sarung tangan 'anti-statis' (sarung tangan karet cuci piring), dan membawa buku catatannya untuk mendokumentasikan hasil *output*.

Panen wortel adalah kejutan pertama. Wortel-wortel dengan `border-radius` aneh itu ternyata sangat sulit dicabut. Akarnya melilit ke dalam tanah dengan pola spiral yang kompleks, seolah-olah properti CSS itu tidak hanya mempengaruhi bentuk visual tapi juga struktur internalnya. Pak Kasmanto harus menggunakan sekop dan linggis kecil untuk 'men-debug' mereka dari tanah. Hasilnya adalah tumpukan wortel berbentuk tanda tanya, spiral, dan bentuk-bentuk absurd lainnya.

Panen tomat `:hover` juga penuh tantangan. Setiap kali tangannya mendekat, tomat berubah menjadi magenta. Dia harus bergerak sangat cepat untuk memetiknya saat masih hijau atau merah sebagian, sebelum *state* `:hover` aktif. Beberapa kali dia gagal, dan berakhir dengan keranjang penuh tomat magenta menyala yang terasa aneh saat dipegang.

Kubis `float: left` yang sudah dikembalikan ke petaknya ternyata telah mengembangkan akar udara tambahan yang menancap kuat ke tanah di lokasi barunya, seolah-olah properti `position: sticky;` telah ditambahkan secara otomatis. Mencabutnya membutuhkan tenaga dua orang dan menyebabkan kerusakan signifikan pada `border` petak.

Bayam `letter-spacing: 5em;` menghasilkan panen yang sangat sedikit, hanya beberapa helai daun renggang per tanaman. Labu biru neon tidak bisa dipanen karena setiap kali Pak Kasmanto mendekat dengan pisau, terjadi kilatan cahaya kecil (meskipun tidak ada petir) dan pisaunya terasa panas.

Siput-siput `#FF00FF` ditemukan telah membangun struktur cangkang kolektif yang aneh di sudut kebun, menyerupai miniatur Menara Eiffel yang terbuat dari lendir kering dan tanah liat, dengan titik-titik magenta berkilauan di permukaannya.

Puncak kekacauan terjadi saat panen timun 'Bootstrap'. Sulur-sulur yang tumbuh liar dan agresif itu ternyata telah menghasilkan buah timun yang bentuknya tidak beraturan, beberapa melilit seperti kabel telepon kusut, yang lain berbentuk seperti blok-blok geometris aneh, seolah mencoba meniru *grid system* tapi gagal total. Satu timun bahkan tumbuh menembus gagang cangkul yang tergeletak di dekatnya.

Di tengah kekacauan panen itu, Pak Kasmanto secara tidak sengaja menyenggol alat penyiram otomatis *Raspberry Pi*-nya. Alat itu berkedip-kedip liar, layarnya menampilkan serangkaian pesan *error* Python yang samar, sebelum akhirnya mati total dengan bunyi 'pfft' yang menyedihkan. Seketika, keanehan di kebun itu terasa sedikit mereda. Tomat berhenti berkedip, labu kembali ke warna oranye normal, dan siput-siput tampak bingung.

Pak Kasmanto menatap alat penyiram yang mati itu, lalu ke tumpukan sayuran absurd hasil panennya. Dia melihat kaleng cat semprot `#FF00FF` yang hampir kosong tergeletak di dekat alat penyiram. Dia melirik buku catatannya, ke arah catatan `/* TODO: Fix floating cabbages before Tuesday... */`. Sebuah kesadaran perlahan merayap masuk ke benaknya, seperti *script* yang berjalan lambat di *browser* tua.

## Refactoring atau Fitur Desainer?

Malam itu, Pak Kasmanto duduk di teras belakang, menatap kebunnya yang kini tampak sedikit lebih… normal, meskipun masih berantakan pasca panen. Alat penyiram otomatisnya teronggok di meja sampingnya, mati dan diam. Bu Murni membawakannya secangkir teh hangat.

"Jadi," kata Bu Murni lembut, "bagaimana hasil *deployment*-nya, Mas?"

Pak Kasmanto menghela napas panjang. "Ada… beberapa *unexpected behaviour*, Murni. Sepertinya ada konflik antara *custom script* di sistem penyiraman, properti kimia dari cat `#FF00FF`, dan mungkin *rendering engine* bawaan alam semesta." Dia menunjuk ke alat penyiram. "Aku rasa… *root cause*-nya ada di sini. Tersembunyi di depan mata selama ini."

"Jadi, bukan karena CSS?" tanya Bu Murni, ada nada geli dalam suaranya.

Pak Kasmanto terdiam sejenak. "Yah," katanya perlahan, "mungkin analogi CSS-ku sedikit… terlalu literal. Mungkin alam tidak benar-benar bekerja seperti *browser*. Mungkin `float: left` tidak seharusnya membuat kubis terbang." Narasi percaya dirinya mulai goyah, digantikan oleh keraguan yang jarang muncul.

"Terus, mau diapakan sayuran aneh hasil panen itu?" tanya Bu Murni, menunjuk ke keranjang-keranjang berisi wortel spiral, tomat magenta, dan timun geometris.

Pak Kasmanto memandang hasil karyanya yang absurd. Sebuah ide baru mulai terbentuk, sebuah *pivot* strategi. "Mungkin," katanya, matanya berbinar lagi, "ini bukan *bug*. Mungkin ini *feature*!"

Dia mengambil sebuah wortel spiral. "Lihat ini, Murni! Wortel Aerodinamis! Sempurna untuk sup!" Dia mengambil tomat magenta. "Tomat Interaktif! Bisa jadi hiasan meja makan yang bisa berubah warna!" Dia mengangkat timun berbentuk aneh. "Timun Arsitektural! Cocok untuk salad *avant-garde*!"

"Kamu mau jual sayuran ini?" tanya Bu Murni tak percaya.

"Tentu saja! Bukan sebagai sayuran biasa, tapi sebagai 'Sayuran Desainer Edisi Terbatas'! Kita pasarkan ke restoran *fine dining* dan galeri seni! Ini bukan sekadar makanan, ini adalah *statement piece*! Kebun ini tidak gagal, Murni, kebun ini hanya butuh *rebranding*!"

Dan begitulah, Pak Kasmanto, sang *frontend developer* yang mencoba menerapkan CSS pada kebunnya, secara tidak sengaja menciptakan ceruk pasar baru untuk sayuran mutan bergaya absurd. Dia mungkin gagal membuat kebun yang rapi sesuai spesifikasi W3C, tapi dia berhasil membuktikan bahwa terkadang, *bug* paling aneh bisa menjadi fitur paling menguntungkan, asalkan Anda memiliki narasi pemasaran yang tepat dan pelanggan yang cukup eksentrik. Alat penyiram otomatisnya mungkin rusak, tapi semangat inovasinya (atau delusinya?) tetap utuh, siap untuk proyek *refactoring* berikutnya. Mungkin kali ini, mencoba menerapkan *blockchain* pada kompos?

---
**Illustration:** "A hyper-realistic garden where things have gone absurdly wrong due to CSS principles being literally applied. A row of purple cabbages is visibly floating a few inches off the ground (`float: left`). Carrots are growing in bizarre spiral and question mark shapes (`border-radius`). Tomatoes on the vine glow bright magenta (`#FF00FF`) when a hand hovers near them (`:hover`). A man resembling a retired programmer (Pak Kasmanto) is inspecting a snail with a magnifying glass ('Inspect Element Tool') next to a small Eiffel Tower made of snail shells and magenta paint dots. In the background, a broken Raspberry Pi-controlled sprinkler system sits smoking slightly. The overall scene is chaotic yet meticulously arranged in failed grid patterns."