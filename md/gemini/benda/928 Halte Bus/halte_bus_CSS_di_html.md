# Kegaduhan Selektor Global di Persimpangan Prapagansa

Kasminto Teknovalus adalah pria yang percaya pada keteraturan. Bukan keteraturan kosmik yang megah atau harmoni universal yang membosankan, tetapi jenis keteraturan yang lebih spesifik dan jauh lebih menjengkelkan: keteraturan Cascading Style Sheets. Baginya, alam semesta yang ideal adalah alam semesta di mana setiap elemen visual mematuhi properti `margin`, `padding`, dan `border` yang didefinisikan dengan baik, tanpa ada peramban kuno yang berani menginterpretasikannya secara berbeda. Sayangnya, Kasminto tidak tinggal di alam semesta yang ideal. Dia tinggal di Jakarta, dan saat ini, dia sedang menunggu bus di halte yang bernama—dengan ironi yang tampaknya hanya dia yang menghargai—"Desain Rata Kiri".

Halte Desain Rata Kiri, pada hari-hari biasa, adalah contoh sempurna dari desain publik yang… ada. Tidak menyinggung, tidak menginspirasi, hanya sebuah struktur fungsional dari logam dan plastik yang dirancang oleh komite yang kemungkinan besar berdebat selama enam bulan tentang apakah warna abu-abu #CCCCCC terlalu berani atau kurang memiliki *gravitas*. Tapi hari ini, sesuatu terasa… salah. Salah dalam cara yang membuat bulu kuduk Kasminto—yang biasanya hanya berdiri saat melihat kode JavaScript yang ditulis tanpa *semicolon*—meremang.

## Properti yang Tidak Diundang

Semuanya dimulai dengan bangku. Bangku halte standar, biasanya datar dan tidak nyaman secara merata, kini memiliki lekukan aneh di kedua ujungnya. Bukan lekukan ergonomis yang dipikirkan dengan matang, melainkan lengkungan sempurna setengah lingkaran.

"Aneh," gumam Kasminto pada dirinya sendiri, menyipitkan mata. "Sepertinya seseorang menerapkan `border-radius: 50%` pada sumbu horizontal tanpa memikirkan konsekuensi fungsionalnya. Amatir."

Dia mencoba duduk, tetapi pantatnya terus meluncur ke tengah, memaksanya ke posisi yang canggung dan tidak bermartabat. Di sebelahnya, seorang wanita paruh baya dengan sanggul ketat dan tatapan tajam yang bisa membekukan lahar sedang mengipasi dirinya dengan setumpuk formulir. Wanita itu, yang memperkenalkan dirinya sebagai Ibu Pertiwi Angkasa dari Dinas Penataan Ruang Absolut dan Estetika Perkotaan (disingkat DPERAEP, karena birokrasi menyukai akronim yang terdengar seperti penyakit langka), mendengus.

"Tidak sesuai standar SNI 784-B/Hal/2019 tentang Kelengkungan Minimum Permukaan Duduk Fasilitas Publik," katanya dengan nada datar, seolah membacakan vonis mati untuk sebuah kursi. "Ini jelas pelanggaran terhadap Pasal 14 Ayat 3b yang melarang modifikasi struktur tanpa izin tertulis dari setidaknya tiga departemen berbeda dan seekor capybara bersertifikat."

Kasminto membuka mulut untuk menjelaskan konsep *border-radius*, tetapi kemudian menyadari bahwa menjelaskan CSS kepada Ibu Pertiwi mungkin sama produktifnya dengan mencoba menjelaskan relativitas umum kepada seekor hamster. Jadi, dia hanya mengangguk sopan dan kembali mengamati halte dengan kecurigaan yang semakin besar.

Keanehan tidak berhenti di bangku. Papan pengumuman digital di atas halte, yang biasanya menampilkan jadwal bus yang selalu optimis (atau iklan obat kuat dengan efek samping yang meragukan), kini menampilkan teks dalam font yang paling dibenci Kasminto di seluruh galaksi digital: Comic Sans MS. Dan bukan hanya Comic Sans biasa, tetapi Comic Sans yang berkedip-kedip dengan warna neon hijau dan magenta, seolah-olah sebuah pesta disko tahun 90-an meledak di dalam sirkuitnya.

"`font-family: 'Comic Sans MS', cursive !important;`," desis Kasminto, giginya bergemeletuk. "Dan `text-decoration: blink;`? Siapa monster yang melakukan ini?"

"Gangguan visual yang tidak dapat diterima," komentar Ibu Pertiwi, mencatat sesuatu di salah satu formulirnya dengan pulpen yang mengeluarkan bunyi klik yang memuaskan. "Melanggar Peraturan Keterbacaan Publik No. 11/Font/2023. Akan saya laporkan."

Kemudian, hal-hal menjadi lebih aneh. Pak Bejo Sporadis, penjual asongan lokal yang biasanya menjajakan keripik singkong dan permen karet dengan antusiasme yang lesu, mendekati halte. Hari ini, ada sesuatu yang berbeda pada gerobak dorongnya. Semua bungkus keripik dan permen tertata rapi dalam barisan horizontal yang sempurna, dengan jarak yang sama persis di antara setiap item.

"Wah, Pak Bejo tumben rapi banget dagangannya?" tanya Kasminto, mencoba mengalihkan perhatian dari Comic Sans yang menyiksa matanya.

Pak Bejo menggaruk kepalanya yang tidak gatal, tampak bingung sekaligus sedikit bangga. "Nggak tau, Mas. Tadi pagi pas saya tata, tiba-tiba jadi begini sendiri. Kayak ada magnetnya gitu, tapi buat ngatur jarak." Dia mengambil sebungkus keripik. "Mau keripik `display: flex` spesial, Mas? Rasanya lebih… terdistribusi secara merata."

Kasminto menatap keripik itu. Entah hanya imajinasinya, atau bungkus keripik itu memang memiliki bayangan tipis yang aneh di bawahnya, seolah-olah diberi properti `box-shadow: 2px 2px 5px rgba(0,0,0,0.3);`. Dia menggelengkan kepala, merasa pusing.

## Debugging Realitas

Situasi memuncak ketika bus pertama akhirnya muncul di kejauhan. Namun, alih-alih mendekat dengan kecepatan konstan yang membosankan, bus itu melaju dengan gerakan tersendat-sendat yang aneh. Maju cepat sepersekian detik, berhenti sejenak, maju lagi sedikit lebih cepat, berhenti lagi.

"Astaga," bisik Kasminto. "Itu… itu `transition: all 0.5s ease-in-out;`! Diterapkan pada objek fisik!"

Orang-orang di halte mulai bergerak untuk bersiap naik bus. Seorang pria gemuk bergeser ke kiri, tetapi gerakannya tidak mulus. Tubuhnya meluncur perlahan selama setengah detik, lalu berhenti mendadak. Seorang gadis muda melangkah maju, dan kakinya tampak 'memudar' sedikit saat bergerak, seolah-olah properti `opacity` miliknya berubah.

"Ini tidak benar," kata Kasminto, kini berdiri dan mondar-mandir dengan gelisah. "Ini seperti… seperti *stylesheet* global yang rusak bocor ke dunia nyata. Tapi bagaimana?"

Ibu Pertiwi mendengus lagi. "Ketidakteraturan kinetik yang membingungkan. Jelas menyalahi Hukum Gerak Newton dan, yang lebih penting, Jadwal Kedatangan Tepat Waktu Transportasi Umum Paragraf 7."

Kasminto mengabaikannya. Matanya memindai sekeliling halte dengan panik, mencari sumber anomali. Dia adalah seorang *debugger* dalam hati. Masalah ada, dan dia harus menemukan penyebabnya, bahkan jika masalahnya melibatkan hukum fisika yang tampaknya mengambil cuti sakit dan digantikan oleh aturan CSS yang ditulis dengan buruk.

Pandangannya tertuju pada tiang listrik di dekat halte. Tiang itu tampak biasa saja, kecuali satu detail kecil yang mencolok: sebuah kotak panel logam di bagian bawahnya sedikit terbuka, dan dari celah itu menjuntai seutas kabel serat optik berwarna pelangi yang tampak tidak pada tempatnya. Kabel itu berkilauan aneh di bawah sinar matahari, dan jika Kasminto menyipitkan mata, dia bisa melihat tulisan kecil tercetak di sepanjang kabel: "Proyek Percontohan Realitas Tertambah V.0.1 Beta - Divisi Eksperimen Gagal Total - JANGAN SENTUH ATAU PIKIRKAN TENTANG MARGIN."

"Aha!" pikir Kasminto. Tapi kemudian dia menggelengkan kepala. "Tidak mungkin. Itu pasti hanya instalasi seni modern yang mencoba terlalu keras untuk menjadi 'edgy'. Tidak mungkin kabel jelek itu..."

Dia merogoh sakunya, sebuah kebiasaan saat berpikir keras, dan jarinya menyentuh permukaan dingin sebuah *flash drive* USB. Bukan sembarang *flash drive*, melainkan *flash drive* kesayangannya yang berisi senjata pamungkasnya: "UltronCSS", sebuah *framework* CSS eksperimental yang dia kembangkan secara diam-diam. UltronCSS dirancang untuk menjadi *stylesheet* paling kuat, paling fleksibel, dan paling berbahaya di dunia, mampu menata ulang tata letak apa pun, bahkan jika itu berarti harus melanggar beberapa aturan dasar desain (dan mungkin beberapa hukum termodinamika). Dia belum pernah mencobanya di proyek nyata, tentu saja. Itu terlalu berisiko.

Tiba-tiba, sebuah pikiran liar melintas di benaknya. Mungkinkah? Mungkinkah *flash drive* di sakunya, yang berisi kode CSS yang begitu kuat hingga berpotensi merusak tatanan web, entah bagaimana berinteraksi dengan kabel pelangi aneh itu? Mungkinkah ada semacam… kebocoran nirkabel kode CSS ke dalam matriks realitas melalui infrastruktur eksperimental yang gagal?

Itu adalah ide yang sangat, sangat bodoh. Tapi di tengah halte bus yang tiba-tiba patuh pada aturan `padding` dan `transition`, ide bodoh tampak seperti penjelasan yang paling masuk akal.

## !important

"Saya harus melakukan sesuatu!" seru Kasminto, lebih pada dirinya sendiri daripada siapa pun.

Dia mendekati tiang listrik dengan hati-hati, mengabaikan tatapan bingung dari Ibu Pertiwi dan Pak Bejo. Kabel pelangi itu berdengung pelan, memancarkan aura aneh yang membuatnya merasa seperti sedang berdiri di dekat modem *dial-up* raksasa yang sedang mencoba mengunduh seluruh internet melalui saluran telepon yang terbuat dari spageti.

"Oke, realitas," gumam Kasminto, merasa sangat konyol. "Dengarkan aku. Aku akan mencoba menimpa *stylesheet* global ini."

Dia menarik napas dalam-dalam dan berteriak ke arah kotak panel: "`* { all: initial !important; }`"

Tidak terjadi apa-apa. Bangku masih melengkung. Comic Sans masih berkedip. Bus masih bergerak dengan efek `ease-in-out`.

"Sial," umpat Kasminto. "Mungkin spesifisitasnya terlalu tinggi. Coba ID?" Dia melihat sekeliling. "Oke, `#halte-desain-rata-kiri { border-radius: 0 !important; font-family: 'Arial', sans-serif !important; }`"

Masih tidak ada. Ibu Pertiwi menatapnya seolah dia baru saja mencoba membayar pajak dengan daun pisang. Pak Bejo perlahan mundur, memegangi gerobak keripik `flexbox`-nya seolah takut Kasminto akan mencoba menerapkan `position: absolute;` padanya.

Frustrasi, Kasminto menatap *flash drive* di tangannya, lalu ke kabel pelangi. Bagaimana cara memutuskan koneksi aneh ini? Dia tidak bisa begitu saja mencabut kabelnya; dia tidak tahu apa efeknya, dan kemungkinan besar dia akan disetrum atau, lebih buruk lagi, menyebabkan seluruh kota terjebak dalam mode `wireframe`.

Tiba-tiba, matanya menangkap sesuatu yang lain. Poster iklan digital di halte, yang tadi menampilkan Comic Sans terkutuk, kini berkedip dan menampilkan serangkaian kode CSS yang berantakan. Di antara baris-baris kode yang kacau itu, ada logo kecil yang berputar-putar: logo perusahaan "Kirimin Aja Dulu Nanti Dipikirin Logistiknya Corp." – perusahaan yang sama dengan drone pengantar paket yang terbang zig-zag tadi. Dan di bawah logo itu, ada baris kode yang menarik perhatian Kasminto:

`/* Menerima input gaya eksternal via port 7777 - Fitur Eksperimental - Jangan Lupa Matikan Nanti */`
`@import url('udp://[::]:7777/external_styles.css');`

"Port 7777?" bisik Kasminto. "UDP? Mereka mengimpor CSS melalui UDP? Tanpa enkripsi? Tanpa otentikasi? Dari *semua* sumber?!" Dia merasa ingin tertawa dan menangis pada saat bersamaan. Ini bukan sekadar desain yang buruk; ini adalah kelalaian keamanan siber tingkat kosmik yang secara tidak sengaja menargetkan struktur realitas itu sendiri.

Dan *flash drive* UltronCSS miliknya? Mungkin saja *flash drive* itu memiliki fitur nirkabel tersembunyi (dia memang membeli versi murah dari toko online yang meragukan) yang secara otomatis menyiarkan isinya ke jaringan lokal melalui UDP sebagai fitur "berbagi cepat" yang tidak terdokumentasi. Kombinasi antara kabel pelangi sebagai antena penerima realitas-tertambah dan poster iklan bodoh yang secara membabi buta mengimpor apa pun yang diterimanya melalui port terbuka adalah resep sempurna untuk kekacauan CSS di dunia nyata.

"Oke, ini gila," kata Kasminto. "Tapi aku punya ide."

Dia tidak bisa menghentikan poster iklan menerima data atau menonaktifkan kabel pelangi. Tapi dia bisa menghentikan sumbernya. Dia bisa menghentikan *flash drive*-nya menyiarkan UltronCSS.

Dengan tekad baru, Kasminto mengangkat *flash drive* itu tinggi-tinggi. Dia tidak punya palu. Dia tidak punya perangkat lunak untuk memformatnya dari jarak jauh. Tapi dia punya sepatu. Dan dia punya trotoar.

Dengan teriakan perang yang lebih mirip pekikan tupai terjepit, Kasminto membanting *flash drive* itu ke trotoar sekuat tenaga. Plastiknya retak. Sekali lagi. Logamnya penyok. Sekali lagi. Dia menginjak-injaknya seperti sedang memadamkan api imajiner yang mengancam koleksi *action figure* langka miliknya.

Tiba-tiba, terdengar bunyi *klik* keras dari kotak panel di tiang listrik. Kabel pelangi berhenti berdengung dan warnanya meredup menjadi abu-abu kusam yang membosankan. Poster iklan di halte berkedip hebat, menampilkan pesan "Error 404: Stylesheet Not Found", lalu kembali menampilkan jadwal bus dalam font Arial standar.

Perlahan, keajaiban (atau lebih tepatnya, kengerian) mulai memudar. Bangku halte kembali menjadi datar dan tidak nyaman secara merata. Tulisan Comic Sans lenyap. Bayangan di bawah keripik Pak Bejo menghilang. Bus yang mendekat kini melaju dengan kecepatan normal yang membosankan. Orang-orang bergerak tanpa efek transisi yang aneh.

Kasminto terengah-engah, menatap sisa-sisa *flash drive*-nya yang hancur. Dia berhasil. Entah bagaimana, dia berhasil melakukan *debug* pada realitas dengan kekerasan fisik terhadap perangkat penyimpanan data.

## Kembalinya Kenormalan yang Meresahkan

Ibu Pertiwi Angkasa mengerjap beberapa kali, melihat sekeliling halte yang kini tampak normal kembali. Dia merapikan formulirnya. "Hmm, sepertinya gangguan spasial temporer telah teratasi. Namun, saya tetap akan mengajukan laporan tentang potensi ketidakstabilan struktural dan penyimpangan font minor." Dia berjalan menuju bus yang akhirnya tiba dengan gaya birokrat yang efisien.

Pak Bejo menatap dagangannya yang kini terlihat biasa saja. "Yah, balik lagi jadi keripik biasa. Gak jadi naik harga," keluhnya, lalu mengangkat bahu dan mulai menjajakan lagi.

Kasminto memungut kepingan *flash drive*-nya dengan perasaan campur aduk antara lega dan sedih karena kehilangan UltronCSS (meskipun mungkin itu yang terbaik). Dia naik ke bus, merasa lelah seolah baru saja melawan naga digital dengan keyboard sebagai pedangnya.

Saat dia duduk, dia melirik ke depan. Sopir bus itu sedang bersiul riang, tidak menyadari kekacauan yang baru saja terjadi. Namun, ada satu hal yang aneh pada sopir itu. Topi seragamnya. Topi itu tidak benar-benar menempel di kepalanya. Topi itu melayang sekitar satu sentimeter di atas rambutnya, mengikuti gerakan kepalanya dengan sempurna.

Kasminto menghela napas panjang. Sepertinya seseorang lupa mereset properti `z-index` sopir bus itu. Atau mungkin, hanya mungkin, dunia memang sedikit lebih aneh daripada yang bisa dijelaskan oleh CSS paling rapi sekalipun. Dia memutuskan untuk tidak memikirkannya. Setidaknya, dia bisa sampai ke kantor tepat waktu. Mungkin. Jika busnya tidak tiba-tiba memutuskan untuk menerapkan `position: fixed;` di tengah jalan tol.

---
**Illustration:** "A chaotic bus stop scene in Jakarta. A panicked, nerdy man (Kasminto) is shouting CSS commands (`* { all: initial !important; }`) towards an open electrical panel on a pole, from which a rainbow-colored fiber optic cable is dangling. The bus stop bench is absurdly curved (`border-radius: 50%`). The digital sign flashes 'Comic Sans MS' in neon colors. Another woman (Ibu Pertiwi) sternly writes on a clipboard, ignoring the chaos. A street vendor (Pak Bejo) looks confused at his neatly arranged snacks (`display: flex`). A bus approaches with jerky movements (`transition: all 0.5s ease-in-out`). The overall style is humorous, slightly surreal, and detailed, capturing the absurdity of CSS rules manifesting in reality. Indonesian urban setting."