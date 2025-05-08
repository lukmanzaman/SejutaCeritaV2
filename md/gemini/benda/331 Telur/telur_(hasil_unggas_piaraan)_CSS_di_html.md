# Elegi Telur dengan Sudut Tumpul dan Bayangan Mengambang

Pak Broto menatap kandang ayamnya dengan kening berkerut, bukan karena bau amonia yang samar-samar menusuk hidung atau suara kotekan yang kadang melengking sumbang, melainkan karena persoalan yang jauh lebih fundamental: konsistensi properti `border-radius` pada telur-telur yang dihasilkan unggas-unggas kesayangannya. Bagi Pak Broto, seorang peternak ayam di Desa Telur Bergaya, telur bukan sekadar sumber protein; telur adalah kanvas, manifestasi fisik dari kode yang elegan, sebuah *interface* antara ayam dan penikmatnya. Dan akhir-akhir ini, *interface*-nya tampak bermasalah. Beberapa telur keluar dengan sudut yang terlalu tajam, seolah properti `border-radius`-nya gagal di-render. Beberapa lagi memiliki `margin` yang tidak rata antara kuning dan putihnya. Ini adalah bencana estetika berskala kecil.

Bu Susi, istrinya, hanya bisa menggelengkan kepala sambil memilah telur-telur 'normal' untuk dijual ke pasar. Baginya, telur ya telur. Bulat lonjong, kuning di tengah, putih di luar, enak diceplok atau didadar. Obsesi suaminya pada "Cascading Style Sheets Unggas"—istilah yang diciptakan Pak Broto sendiri—adalah sesuatu yang ia terima dengan campuran antara geli dan pasrah. Selama ayam-ayam tetap bertelur dan ada yang bisa dijual, biarlah Pak Broto dengan dunia `div` dan `span` imajinernya di kandang belakang.

## Kandang Ayam sebagai Kerangka HTML

Pak Broto memandang struktur kandang ayamnya bukan sekadar sebagai tempat berteduh unggas. Baginya, setiap bilah bambu, setiap sekat, setiap tempat bertengger adalah elemen dalam sebuah dokumen HTML yang kompleks. Kandang utama adalah `<body>`. Setiap kompartemen ayam adalah `<div class="ayam-container">`. Tempat bertelur adalah `<section class="output-telur">` yang idealnya harus terstruktur dengan baik agar *styling* CSS yang ia 'terapkan'—melalui pakan khusus berpigmen heksadesimal dan musik latar berfrekuensi terstruktur—bisa berjalan mulus.

"Masalahnya mungkin di *nesting*," gumam Pak Broto sambil mengukur jarak antar bilah bambu dengan penggaris laser yang biasa dipakai tukang bangunan. "Atau jangan-jangan ada *tag* yang tidak tertutup dengan benar? Mungkin `<ayam>` lupa ditutup dengan `</ayam>`?"

Bu Susi yang kebetulan lewat membawa ember pakan, nyeletuk, "Pak, itu ayam bukan kode. Kasih makan saja yang benar, nanti juga telurnya bagus."

"Justru itu, Bu!" sergah Pak Broto dengan semangat. "Pakan ini adalah *inline style*! Tapi kalau struktur dasarnya, HTML kandangnya, sudah salah, *inline style* sebagus apa pun bisa dioverride oleh *selector* yang lebih spesifik atau—amit-amit—aturan `!important` dari ayam lain!"

Bu Susi menghela napas. Diskusi teknis macam ini selalu berakhir dengan ia yang tidak paham dan Pak Broto yang semakin tenggelam dalam analogi web-nya. Ia hanya meletakkan ember pakan di dekat pintu kandang. "Ya sudah, terserah Bapak saja. Asal jangan lupa ayamnya tetap dikasih makan, bukan cuma dikasih teori `padding` dan `margin`."

Pak Broto mengabaikan sindiran halus itu. Matanya tertuju pada Kuning Telur Emas, ayam primadona di kandangnya. Kuning Telur Emas, seekor ayam kampung dengan bulu berkilau aneh seperti dilapisi pernis, adalah satu-satunya ayam yang konsisten menghasilkan telur dengan `border-radius: 50%` sempurna dan warna cangkang `#F5F5DC` (Beige, menurut standar web) yang presisi. Ayam ini adalah validasi konsep Pak Broto. Jika Kuning Telur Emas bisa, berarti ayam lain juga bisa. Masalahnya pasti ada di 'kode' lingkungan mereka.

Ia memutuskan untuk melakukan *refactoring* pada kandang. Dimulai dengan memisahkan ayam-ayam berdasarkan 'kelas'. Ada kelas `.ayam-petelur-reguler`, `.ayam-jago-alpha` (yang sering mengganggu *layout*), dan tentu saja, Kuning Telur Emas di kelas spesialnya sendiri, mungkin `.ayam-hero-section`.

## Konflik Selector dan Tag `!important` Darurat

Hari berikutnya, masalah baru muncul. Telur dari ayam di kompartemen `.ayam-petelur-reguler` warnanya malah jadi belang-belang aneh, seperti ada properti `background-image: linear-gradient(to right, #FF0000, #FFFF00);` yang tidak sengaja ter-apply. Pak Broto panik. Ini jelas bukan *styling* yang ia inginkan.

"Ini pasti ulah Si Jago Alpha!" tuding Pak Broto sambil menunjuk seekor ayam jantan besar yang sedang mematuk-matuk tanah dengan angkuh. "Dia pasti mendeklarasikan *style global* yang meng-override aturan spesifik per kompartemen! *Selector*-nya terlalu kuat!"

Ia mengambil spidol permanen dan selembar karton kecil. Dengan hati-hati, ia menulis: `!important`. Ia kemudian mencoba menempelkan karton itu di punggung salah satu ayam petelur reguler dengan selotip dua sisi. Ayam itu, tentu saja, kaget dan berlarian panik, membuat karton `!important` itu terlepas dan jatuh ke tempat minum.

"Gagal," keluh Pak Broto. "Implementasi `!important` secara fisik ternyata lebih sulit dari yang dibayangkan."

Ia merenung. Mungkin masalahnya bukan *selector specificity*. Mungkin ini masalah *inheritance*. Gaya dari elemen induk (`<body>` kandang) mungkin secara keliru diwariskan ke elemen anak (`<div class="ayam-container">`) tanpa bisa di-override oleh gaya lokal. Atau, kemungkinan yang lebih mengerikan: ada *JavaScript* liar yang berjalan di kandang. Mungkin dari serangga malam yang membawa 'skrip' asing?

Bu Susi datang lagi, kali ini membawa sapu lidi. "Pak, daripada melamun soal *skrip-skripan*, ini kandangnya dibersihkan dulu. Kotor begini, jangankan telur bagus, ayamnya bisa sakit."

"Tapi, Bu, kebersihan ini juga bagian dari *environment setup*!" balas Pak Broto. "Kode yang bersih berjalan di lingkungan yang bersih. Mungkin kotoran ini menyebabkan *bug rendering*!"

"Ya sudah, ayo dibersihkan kalau begitu," kata Bu Susi, menyerahkan sapu lidi satunya kepada Pak Broto. Mau tak mau, Pak Broto ikut membersihkan kandang, sambil terus bergumam tentang potensi *cache* kotoran yang menyebabkan *styling* lama tetap muncul.

## Kunjungan Pak Lurah Digital dan Konsep Telur Responsif

Kabar tentang metode peternakan aneh Pak Broto sampai ke telinga Pak Lurah Digital, kepala desa yang baru terpilih dengan platform "Mendigitalkan Desa Telur Bergaya Menuju Era Industri Unggas 4.0". Pak Lurah, yang nama aslinya adalah Slamet tapi lebih suka dipanggil "Admin Desa", datang berkunjung dengan membawa tablet keluaran terbaru dan kacamata pintar yang sebenarnya hanya kacamata biasa dengan lampu LED biru kecil di sampingnya.

"Selamat pagi, Pak Broto! Saya dengar Anda sedang mengimplementasikan prinsip-prinsip *front-end development* dalam manajemen unggas?" sapa Pak Lurah Digital dengan antusiasme berlebihan.

Pak Broto, yang sedang mencoba mengatur `z-index` tempat bertengger agar ayam yang lebih 'penting' tampak di depan, merasa mendapat validasi. "Betul, Pak Lurah! Saya sedang berusaha menerapkan CSS untuk standarisasi output telur."

"Brilian! Visioner!" seru Pak Lurah Digital sambil menggeser-geser layar tabletnya. "Tapi, Pak Broto, apakah Anda sudah mempertimbangkan *responsive design*? Telur Anda mungkin terlihat bagus di 'layar' piring sarapan, tapi bagaimana jika disajikan dalam mangkuk sup? Atau di atas roti tawar? *Layout*-nya harus adaptif!"

Pak Broto tertegun. Ia belum pernah memikirkan sejauh itu. Telur responsif? Bagaimana caranya?

"Kita perlu *media queries* untuk telur!" lanjut Pak Lurah Digital. "Mungkin berdasarkan ukuran wadah penyajian? Atau suhu lingkungan? Telur yang bisa menyesuaikan bentuk dan warna kuningnya secara dinamis! Bayangkan, telur yang `border-radius`-nya berubah dari 50% menjadi 0% saat dimasukkan ke dalam kotak bekal!"

Pak Broto mulai pusing. Konsep ini terlalu maju, bahkan untuknya. "Tapi, Pak Lurah, bagaimana cara implementasinya? Apakah kita perlu *framework* baru? Mungkin 'Bootstrap Egg' atau 'Tailwind Chook'?"

"Tepat! Kita bisa mulai dengan meng-upgrade kandang Anda menjadi 'HTML5 Compliant Coop'," kata Pak Lurah sambil menunjuk ke arah kandang bambu sederhana milik Pak Broto. "Struktur semantik yang lebih baik. Mungkin menggunakan elemen `<article>` untuk setiap telur yang dihasilkan? Dan tentu saja, kita perlu sedikit *JavaScript* untuk interaktivitas kuning telur!"

Bu Susi, yang dari tadi menyimak di ambang pintu dapur sambil mengupas bawang, akhirnya angkat bicara. "Pak Lurah, Pak Broto, maaf menyela. Tapi itu ayam, bukan *website*. Dikasih makan teratur, kandang bersih, dijaga kesehatannya, telurnya pasti bagus. Mau responsif atau tidak, yang penting bisa dimakan."

Pak Lurah Digital tersenyum meremehkan. "Ibu Susi, ini adalah inovasi! Kita tidak bisa terus berpikir konvensional. Desa Telur Bergaya harus menjadi *trendsetter* dalam industri perunggasan digital!"

Kunjungan Pak Lurah Digital berakhir dengan janji akan mengirimkan tim 'Ahli UX Unggas' dari kecamatan dan meninggalkan Pak Broto dengan lebih banyak kebingungan daripada pencerahan. Telur responsif? *JavaScript* kuning telur? Dunia per-CSS-an unggas ternyata lebih kompleks dari yang ia duga.

## Sejarah Singkat Styling Telur di Desa Telur Bergaya (Sebuah Penyimpangan Naratif yang Mungkin Perlu)

Perlu dicatat bahwa obsesi pada estetika telur bukanlah hal baru di Desa Telur Bergaya. Jauh sebelum Pak Broto mengenal CSS, para leluhur desa sudah memiliki standar tersendiri. Konon, ditemukan sebuah lontar kuno yang terbuat dari kulit jengger ayam purba, berisi piktogram-piktogram rumit yang menggambarkan bentuk telur ideal. Ada bagian yang membahas "Kelengkungan Cangkang Paripurna" (mirip `border-radius`), "Distribusi Titik Noda Ideal" (mungkin analogi untuk `background-position`), dan "Keseimbangan Massa Kuning Telur" (bisa jadi `text-align: center` untuk kuning telur).

Metode yang digunakan tentu saja berbeda. Bukan pakan heksadesimal atau musik latar, melainkan ritual-ritual mistis, jamu-jamu khusus dari tumbuhan langka yang tumbuh hanya saat bulan purnama miring 15 derajat, dan pembacaan mantra-mantra kuno yang iramanya mirip struktur perulangan `for` loop. Salah satu legenda paling terkenal adalah tentang Mbah Djojo CSS-epuh (nama asli diragukan keasliannya), seorang peternak abad ke-17 yang kabarnya bisa membuat ayam-ayamnya bertelur dengan cangkang berpola batik hanya dengan meniup seruling bambu dengan pola nada tertentu. Tentu saja, kebenaran legenda ini masih diperdebatkan oleh para sejarawan unggas lokal, sebagian besar menganggapnya sebagai *hoax* pra-internet.

Namun, warisan inilah yang mungkin secara tidak sadar membentuk pola pikir Pak Broto. Ia hanya menerjemahkan kearifan lokal kuno itu ke dalam bahasa modern yang ia pahami: bahasa markah dan gaya. Obsesinya mungkin tampak absurd bagi orang luar (dan bagi istrinya), tetapi di Desa Telur Bergaya, itu hanyalah evolusi alami dari tradisi panjang menghargai telur tidak hanya sebagai makanan, tetapi juga sebagai karya seni. Atau setidaknya, sebagai *output* yang *well-rendered*.

## Terobosan Flexbox dan Telur Kubus Kuning Telur Emas

Setelah kunjungan Pak Lurah Digital yang membingungkan, Pak Broto memutuskan untuk kembali ke dasar. Ia mengabaikan sementara konsep telur responsif dan *JavaScript* kuning telur. Ia fokus pada masalah *layout* di kandangnya. Ia teringat pada sebuah konsep CSS yang baru ia pelajari dari tutorial daring: Flexbox.

"Mungkin aku harus mengatur kandang ini sebagai *flex container*!" pikirnya. "Dan setiap ayam sebagai *flex item*! Aku bisa mengatur `justify-content` untuk meratakan mereka, dan `align-items` untuk posisi vertikalnya!"

Dengan semangat baru, Pak Broto mulai merombak total kandang ayamnya. Ia memindahkan tempat pakan dan minum ke posisi baru, mengatur ulang tempat bertengger dengan logika `flex-direction: row;` dan `flex-wrap: wrap;`. Ia bahkan membuat 'zona' khusus untuk Kuning Telur Emas dengan properti `order: -1;` agar secara visual (dan mungkin secara hirarkis) berada di posisi paling utama.

Bu Susi hanya bisa pasrah melihat suaminya memindahkan bambu dan tali rafia ke sana kemari, sambil sesekali bergumam "justify-content: space-between;" atau "align-self: center;". Ayam-ayam tampak sedikit bingung dengan perubahan tata letak mendadak ini, berlarian dengan arah yang kurang jelas, seolah *pathfinding algorithm* mereka sedang error.

Namun, keesokan paginya, terjadi sesuatu yang luar biasa. Di kompartemen khusus Kuning Telur Emas, tergeletak sebuah telur. Tapi bukan telur biasa. Telur itu berbentuk... kubus. Sempurna. Dengan sisi-sisi yang rata dan sudut 90 derajat yang presisi. Cangkangnya berwarna `#F5F5DC` seperti biasa, tapi bentuknya benar-benar menyimpang dari norma per-telur-an universal.

Pak Broto ternganga. Ia mengambil telur kubus itu dengan hati-hati. Anehnya, telur itu terasa pas di tangannya. Ia memeriksanya dari segala sisi. Tidak ada retak, tidak ada cacat. Hanya sebuah kubus telur yang solid.

"Berhasil!" seru Pak Broto. "Penerapan Flexbox-ku berhasil! Ini pasti hasil dari *alignment* yang sempurna! Kuning Telur Emas merespons struktur baru ini! Ini bukan *bug*, ini *feature*!"

Bu Susi datang untuk melihat apa yang diributkan suaminya. Matanya membelalak melihat telur kubus itu. "Pak... ini telur apa kotak sabun?"

"Ini revolusi, Bu! Revolusi geometris dalam dunia perunggasan!" kata Pak Broto dengan mata berbinar. Ia tidak tahu *bagaimana* Flexbox bisa menghasilkan telur kubus, logikanya tidak nyambung sama sekali, tapi ia tidak peduli. Hasilnya ada di tangannya. Sebuah telur kubus yang presisi. Mungkin ini adalah manifestasi dari `display: block;` yang ekstrem? Atau mungkin Kuning Telur Emas salah menginterpretasikan properti `aspect-ratio: 1/1;`? Detail teknisnya bisa dipikirkan nanti. Yang penting, ini adalah sebuah terobosan.

## Kontes Styling Telur Desa dan Kemenangan Rasa

Berita tentang telur kubus Pak Broto menyebar cepat di Desa Telur Bergaya. Pak Lurah Digital langsung menyatakan bahwa ini adalah bukti keberhasilan program "Digitalisasi Unggas" dan segera mengumumkan diadakannya "Kontes Styling Telur Tingkat Desa Pertama".

Antusiasme warga meluap. Para peternak lain, yang selama ini hanya fokus pada kuantitas dan ukuran telur, mulai mencoba metode-metode aneh mereka sendiri untuk menghasilkan telur yang 'bergaya'. Ada Pak Bejo yang mencoba memainkan musik Keroncong Metal untuk ayam-ayamnya, berharap menghasilkan telur dengan cangkang berpola abstrak. Ada Bu Wati yang memberi ayamnya makan kunyit dan bunga telang, berharap telurnya berwarna biru dengan kuning oranye terang (`#0000FF` dengan kuning `#FFA500`). Ada pula Mbah Karto yang kembali ke metode leluhur, membacakan mantra sambil mengelus-elus ayamnya, mengklaim bisa menghasilkan telur dengan `box-shadow` alami.

Hari kontes tiba. Lapangan desa dihias meriah dengan pita warna-warni dan spanduk bertuliskan "Selamat Datang di Masa Depan Telur!". Meja-meja panjang disiapkan untuk memamerkan hasil karya para peternak. Pak Broto datang dengan bangga membawa telur kubusnya, diletakkan di atas bantalan beludru merah.

Peserta lain memamerkan kreasi mereka yang tak kalah absurd. Ada telur lonjong sempurna dengan kilau metalik (hasil rendaman air aki bekas, kata gosip). Ada telur yang sedikit transparan, memperlihatkan kuning telur yang melayang-layang (kemungkinan efek `position: absolute;` yang tidak disengaja). Ada juga telur yang, saat disentuh, mengeluarkan suara "kotek" lirih (diduga menggunakan microchip ilegal).

Juri kontes terdiri dari Pak Lurah Digital (yang lebih sibuk berfoto selfie dengan telur-telur aneh), Bu Susi (yang ditunjuk karena dianggap paling 'normal' dan mengerti telur), serta seekor kambing milik desa yang bernama Mbek-Netral (karena dianggap memiliki penilaian objektif dan tidak bias oleh tren digital).

Penilaian berlangsung alot. Pak Lurah Digital terkesan dengan semua inovasi, memberikan skor tinggi berdasarkan 'tingkat disrupsi' dan 'potensi viral'. Mbek-Netral hanya mengembik tidak tertarik pada semua telur kecuali rumput di bawah meja. Penilaian akhir jatuh pada Bu Susi.

Dengan tenang, Bu Susi mengambil satu telur dari setiap peserta (termasuk telur kubus Pak Broto), memecahkannya satu per satu ke dalam mangkuk terpisah, mengocoknya sedikit, lalu menggorengnya menjadi telur mata sapi sederhana di atas kompor portabel. Ia mencicipi setiap telur mata sapi itu dengan saksama.

Setelah mencicipi semua, Bu Susi mengumumkan keputusannya. "Pemenangnya adalah telur dari Pak Karto."

Semua orang terkejut, termasuk Pak Karto sendiri. Telurnya tadi hanya telur kampung biasa, sedikit lebih besar dari rata-rata, tanpa *styling* aneh.

"Kenapa?" tanya Pak Lurah Digital, sedikit kecewa karena telur kubus atau telur bersuara tidak menang.

"Karena rasanya paling enak," jawab Bu Susi singkat. "Gurih, kuningnya pas, putihnya tidak amis. Styling boleh aneh-aneh, Pak. Tapi pada akhirnya, telur itu untuk dimakan."

Pak Broto sedikit kecewa telur kubusnya tidak menang. Tapi melihat Bu Susi tersenyum puas setelah mencicipi telur Pak Karto, ia mulai berpikir. Mungkin Bu Susi benar. Mungkin *styling* terpenting bukanlah `border-radius` atau `background-color`, tapi *property* rasa. Mungkin ia harus mulai meneliti 'CSS Rasa'? Bagaimana cara mengatur properti `flavor: savory;` atau `texture: creamy;`?

Kontes berakhir dengan Pak Karto menerima hadiah utama (seekor ayam jago baru dan voucher pakan), sementara warga desa mengerubungi telur mata sapi sisa untuk dicicipi. Pak Broto pulang ke rumah, membawa telur kubusnya yang belum sempat digoreng. Ia meletakkannya di meja kerja, di samping buku catatan berisi kode-kode CSS unggasnya. Mungkin telur kubus ini bukan tujuan akhir, tapi sebuah *milestone* penting dalam perjalanannya memahami hubungan kompleks antara ayam, kode, dan sarapan pagi. Dunia per-CSS-an unggas masih menyimpan banyak misteri.

---

**Illustration:** "A middle-aged Indonesian man (Pak Broto) wearing glasses and a slightly confused expression, standing inside a rustic bamboo chicken coop rearranged according to Flexbox principles. He is proudly holding a perfectly cubical chicken egg. Around him, chickens look bewildered by the rearranged perches and feeders. One prize chicken (Kuning Telur Emas) with unusually shiny feathers looks nonchalantly from its 'hero section' coop compartment. The overall mood is sunny, rural, and subtly bizarre."