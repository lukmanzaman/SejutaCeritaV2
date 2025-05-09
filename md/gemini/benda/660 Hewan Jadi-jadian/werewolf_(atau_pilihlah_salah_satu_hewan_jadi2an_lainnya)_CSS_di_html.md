# Insiden Sisik Di Tengah Kode Kaskade

Joko "Jeki" Sembiring, seorang pemuda yang hidupnya didedikasikan untuk merapikan sudut-sudut digital dunia maya, mendapati dirinya bergulat dengan masalah yang jauh melampaui perataan vertikal elemen `div` atau pemilihan palet warna yang harmonis. Sebuah potongan kode Cascading Style Sheet (CSS) yang aneh, disalin dari sudut tergelap forum pengembang yang terlupakan, tidak hanya memperbaiki bug tampilan yang menjengkelkan tetapi juga memicu transformasi biologis yang sangat tidak terduga. Dalam sekejap mata (atau lebih tepatnya, dalam transisi CSS `0.5s ease-in-out`), Jeki terlempar ke dalam dunia tersembunyi Manusia Satwa Lokal, konspirasi *stylesheet* kuno, dan perjuangan pribadi untuk men-debug identitas barunya sebagai Manusia Trenggiling Pemalu pertama di Kota Gerimis Abadi.

## Hari Senin Yang Tidak Biasa, Bahkan Untuk Ukuran Jeki

Senin pagi di Kota Gerimis Abadi biasanya dimulai dengan tiga kepastian: langit berwarna abu-abu seperti kaus kaki yang belum dicuci, suara rintik hujan yang konstan menemani sarapan mi instan, dan setidaknya satu email dari Bu Retno, Manajer Proyek di "Desain Web Cepat Kilat", yang berisi daftar revisi mendesak dengan subjek ditulis dalam huruf kapital semua, diakhiri dengan tiga tanda seru. Hari ini tidak terkecuali, kecuali email Bu Retno memiliki empat tanda seru dan lampiran tangkapan layar yang menampilkan bencana visual terbaru: tombol "Pesan Sekarang" di situs web klien terbaru mereka, sebuah produsen acar timun artisan skala rumahan, entah bagaimana secara konsisten me-render sebagai gambar acar timun berukuran besar yang mengambang aneh di sudut kanan bawah layar.

Jeki menghela napas, aroma kopi instan bercampur dengan kelembapan abadi kamarnya. Sebagai *front-end developer* junior, tugasnya adalah menerjemahkan visi desainer (yang seringkali ambigu dan melibatkan permintaan seperti "buat lebih *pop*!") menjadi kode HTML dan CSS yang berfungsi. Biasanya, ini melibatkan pertempuran sengit dengan *float*, *z-index*, dan sesekali, mimpi buruk kompatibilitas peramban Internet Explorer versi purba yang entah kenapa masih digunakan oleh satu atau dua klien penting. Tapi tombol acar timun ini? Ini level baru keanehan.

"Sudah kuperiksa semua, Bu," gumam Jeki pada layar laptopnya yang penuh stiker band indie lokal. "Tidak ada properti `background-image` yang aneh, tidak ada JavaScript nakal. Ini seperti elemen `button` itu memiliki kesadaran sendiri dan memutuskan untuk melakukan protes pasif-agresif terhadap komersialisme dengan menjadi acar."

Setelah berjam-jam menatap kode, mencoba berbagai solusi dari Stack Overflow yang tampaknya ditulis oleh orang-orang yang berkomunikasi secara eksklusif melalui teka-teki kriptik, Jeki hampir menyerah. *Deadline* presentasi klien tinggal dua hari lagi, dan Bu Retno mulai mengirim email tindak lanjut setiap lima belas menit, masing-masing dengan jumlah tanda seru yang bertambah secara eksponensial. Dalam keputusasaan, ia menemukan sebuah utas di forum pengembang yang sangat usang, dengan nama domain yang terdengar seperti dihasilkan oleh generator nama acak yang sedang mabuk. Utas itu membahas masalah *rendering* aneh pada elemen *overlay*, dan salah satu komentator menyarankan solusi yang melibatkan kombinasi properti CSS yang tampak seperti mantra dari buku sihir yang ditulis oleh programmer gila.

```css
/* SOLUSI ANEH TAPI MUNGKIN BERHASIL? DARI FORUM KUMBANGMALAM.XYZ */
.tombol-bermasalah-spesifik {
  transform-style: preserve-3d;
  backface-visibility: hidden; /* Biar belakangnya nggak kelihatan? Logis? */
  skin-rendering: optimizeLegibility !important; /* Sejak kapan kulit butuh dioptimasi? */
  --trenggiling-factor: 0; /* Variabel custom apa ini woi??? */
  transition: --trenggiling-factor 0.5s ease-in-out;
  /* Jangan tanya, copas aja dulu, deadline mepet! */
  /* Semoga tidak meledakkan server atau mengubah kucingku jadi roti bakar */
}
```

Jeki ragu sejenak. Logika pemrograman di otaknya berteriak bahwa ini omong kosong. `skin-rendering`? `--trenggiling-factor`? Tapi keputusasaan adalah ibu dari semua *copy-paste*. Dengan jari gemetar, ia menempelkan kode itu ke dalam *stylesheet* proyek, menargetkan kelas CSS spesifik dari tombol acar timun terkutuk itu, lalu me-refresh halaman di perambannya.

Ajaibnya, tombol "Pesan Sekarang" kembali normal. Tidak ada lagi acar timun mengambang. Jeki bersorak lega, mengabaikan rasa gatal aneh yang tiba-tiba muncul di punggungnya dan keinginan samar untuk menggulung badannya menjadi bola. "Yes! Entah bagaimana berhasil!" serunya, cepat-cepat mengirim pesan ke Bu Retno bahwa masalahnya "sudah teratasi melalui penyesuaian *rendering layer* yang kompleks".

Bu Retno membalas hampir seketika: "BAGUS JEKI! JANGAN LUPA PERIKSA ALIGNMENT VERTICAL JUDUL DI FOOTER, KURANG 1 PIXEL KE ATAS!!! PENTING SEKALI UNTUK KONSISTENSI BRAND!!! 👍👍👍"

Jeki mendengus. Satu piksel. Sejarah mencatat bahwa perdebatan tentang penempatan piksel tunggal ini telah memicu lebih banyak argumen sengit di kalangan desainer web daripada perdebatan tentang eksistensi kehendak bebas di kalangan filsuf Yunani Kuno. Konon, Plato dan Aristoteles pernah bertengkar hebat bukan tentang bentuk ideal, tapi tentang apakah bayangan tombol pada relief digital di Agora virtual mereka harus `2px` atau `3px`. Sejarah tidak mencatat siapa yang menang, tetapi legenda urban mengatakan bahwa perancang web modern masih merasakan getaran perdebatan itu setiap kali mereka harus menggeser elemen satu piksel ke kiri atau kanan.

Mengabaikan peringatan Bu Retno untuk sementara waktu, Jeki meregangkan punggungnya, yang kini terasa anehnya kaku dan, entah kenapa, sedikit... keras? Dia mengangkat bahu. Mungkin hanya efek samping duduk terlalu lama di depan komputer. Yang penting, tombol acar timun sudah jinak.

## Sensasi Menggelitik dan Keinginan Akan Semut Rangrang

Perjalanan pulang Jeki dari kantor "Desain Web Cepat Kilat" terasa lebih aneh dari biasanya. Gerimis abadi Kota Gerimis Abadi terasa berbeda di kulitnya, bukan sekadar basah, tapi seolah setiap tetes air menggelitik lapisan yang lebih dalam. Punggungnya bukan hanya kaku, tapi terasa seperti ada... lempengan? Dia mencoba menggaruknya melalui kemeja flanelnya, tetapi sensasinya tidak hilang, malah bertambah kuat.

Sampai di kamar kosnya yang sempit namun nyaman (jika definisi nyaman Anda mencakup tumpukan buku komik bekas dan poster film fiksi ilmiah tahun 80-an), Jeki merasakan sesuatu yang benar-benar salah. Saat ia mencoba melepas sepatunya, jari-jarinya terasa kaku dan canggung. Ia melirik tangannya dan terbelalak. Kukunya tampak lebih tebal, lebih panjang, dan melengkung seperti... cakar kecil?

Panik mulai menjalari dirinya. Ia bergegas ke cermin kamar mandi satu-satunya, yang tergantung miring di atas wastafel retak. Pantulannya membuat jantungnya serasa berhenti berdetak, lalu berdebar kencang seperti drum solo yang kacau. Wajahnya masih Jeki, tapi rambutnya tampak lebih kasar, hidungnya sedikit lebih mancung dan lembap, dan yang paling mengganggu, punggungnya... oh Tuhan, punggungnya!

Melalui kemejanya yang mulai terasa sesak, tampak jelas tonjolan-tonjolan keras berwarna cokelat keabu-abuan yang tumpang tindih, membentuk pola seperti sisik besar. Jeki merobek kemejanya dengan gerakan panik (yang secara mengejutkan mudah dilakukan dengan kuku barunya yang tajam). Di bawahnya, punggung dan bahunya tertutup lapisan sisik keratin yang keras, mengkilap samar di bawah cahaya lampu neon kamar mandi. Kakinya juga mulai terasa aneh, celana jinsnya menjadi sangat ketat di sekitar betis yang entah bagaimana menebal dan memendek.

"Tidak, tidak, tidak," bisiknya, suaranya terdengar sedikit sengau. Transformasi terus berlanjut dengan kecepatan yang mengkhawatirkan. Tubuhnya secara naluriah mencoba meringkuk, menggulung ke dalam. Ia jatuh ke lantai dengan bunyi *gedebuk* yang diikuti serangkaian suara *klesek-klesek* aneh saat sisik-sisiknya bergesekan. Dalam beberapa menit yang terasa seperti keabadian yang memalukan, Jeki Sembiring, programmer web, telah sepenuhnya berubah. Bukan menjadi manusia serigala yang gagah atau vampir yang memesona. Bukan. Dia telah menjadi... Manusia Trenggiling.

Dalam bentuk barunya, Jeki adalah makhluk setinggi sekitar satu meter lebih sedikit, ditutupi sisik dari leher hingga ujung ekor pendeknya yang kini menonjol canggung dari balik celana jinsnya yang robek. Lengannya lebih pendek, dengan cakar kuat yang jelas tidak dirancang untuk mengetik kode atau membuka sekaleng sarden. Kepalanya masih mirip manusia, tetapi dengan moncong memanjang dan mata kecil yang berkedip-kedip bingung. Yang paling aneh adalah dorongan luar biasa yang muncul dari lubuk insting barunya: keinginan yang membara untuk mencari gundukan tanah lembap dan menyantap semut rangrang atau rayap.

"Ini... ini pasti karena kode CSS sialan itu!" serunya dalam hati, karena pita suaranya tampaknya tidak dirancang untuk ucapan manusia yang kompleks dalam bentuk ini, hanya menghasilkan serangkaian decakan dan siulan lembut. Dia mencoba bangkit, tetapi pusat gravitasinya benar-benar berbeda. Dia berguling-guling tak berdaya di lantai seperti bola sisik raksasa selama beberapa saat sebelum akhirnya berhasil menyeimbangkan diri dengan canggung di atas kedua kaki belakangnya yang pendek.

Tugas pertama: kembali ke laptop dan menghapus kode terkutuk itu. Dengan susah payah, ia menggerakkan tubuhnya yang kaku dan bersisik melintasi ruangan. Membuka laptop dengan cakar ternyata jauh lebih sulit daripada yang terlihat di film monster. Setelah beberapa kali gagal dan hampir menusuk layar, ia berhasil membukanya. Menemukan file CSS yang benar membutuhkan waktu lebih lama lagi, jemarinya yang bersisik terus-menerus menekan tombol yang salah. Akhirnya, ia berhasil menghapus blok kode aneh itu dan menekan Ctrl+S dengan cakarnya.

Dia menunggu. Tidak terjadi apa-apa. Dia masih Manusia Trenggiling yang bingung di tengah kamar kosnya. Kepanikan meningkat. Apakah perubahannya permanen? Apakah dia akan menghabiskan sisa hidupnya mendambakan serangga dan mencoba menjelaskan kepada Bu Retno mengapa dia tidak bisa lagi menghadiri rapat pagi karena kesulitan melewati pintu? Dan yang lebih penting, bagaimana cara membuka kulkas untuk mencari sisa mi instan semalam dengan cakar ini? Kulkas itu tampak begitu jauh, begitu... tidak ramah trenggiling.

## Kopi Pagi dan Kode Kuno Pak Ujang

Pagi menjelang dengan Jeki yang akhirnya kembali ke bentuk manusianya setelah beberapa jam yang penuh kepanikan, eksperimen canggung dengan furnitur kamar kos (ternyata meja belajar cukup enak untuk digaruk dengan sisik), dan tidur gelisah yang dipenuhi mimpi tentang gundukan rayap seukuran gunung. Dia terbangun dengan rasa sakit di seluruh tubuhnya, seolah-olah dia baru saja mengikuti kelas aerobik paling intens di dunia sambil mengenakan baju zirah abad pertengahan. Sisik-sisiknya hilang, tetapi kulitnya terasa aneh, sedikit lebih tebal dan bertekstur.

Dengan langkah gontai, ia keluar untuk mencari dosis kafein paginya dari Pak Ujang, penjual kopi keliling legendaris di lingkungannya. Gerobak Pak Ujang, yang selalu diparkir di sudut jalan yang sama di bawah pohon ketapang rindang, bukan sekadar tempat membeli kopi; itu adalah pusat informasi lokal, tempat gosip terbaru beredar secepat kopi panas dituangkan. Pak Ujang sendiri adalah sosok yang tenang, pria paruh baya dengan senyum penuh teka-teki dan kemampuan mengingat pesanan kopi setiap pelanggannya (beserta kadar gula dan preferensi susu kental manis) dengan akurasi yang mendekati supernatural.

"Pagi, Mas Jeki," sapa Pak Ujang sambil meracik kopi hitam kental pesanan Jeki. "Tumben agak lesu hari ini? Begadang lagi oprek kode?"

"Begitulah, Pak," jawab Jeki, mencoba terdengar normal. "Ada bug aneh kemarin."

Pak Ujang menyerahkan gelas kertas berisi kopi panas. Matanya yang tajam menatap Jeki sejenak. "Hmm, kulit Mas Jeki tampak lebih... sehat hari ini. Sedikit bertekstur, ya? Seperti... yah, sudahlah." Ia tersenyum samar. "Cuaca bagus hari ini, ya? Cocok untuk cari sarapan di taman." Ia mengedipkan mata, entah kenapa.

Jeki mengerutkan kening. Komentar yang aneh. Saat ia hendak bertanya, matanya menangkap secarik kertas kecil yang terselip di antara toples gula dan kaleng susu di gerobak Pak Ujang. Kertas itu tampak tua, sedikit menguning, dan di atasnya tertulis simbol-simbol aneh yang samar-samar mirip tag HTML, tetapi jelas bukan. Ada sesuatu seperti `<gulingkanBadan prioritas='tinggi' jika='terancam'>` dan `<cariAman target='lubangTerdekat' kecepatan='maksimal'>`.

"Itu... apa, Pak?" tanya Jeki, menunjuk kertas itu.

Pak Ujang melirik kertas itu, lalu tersenyum lagi. "Oh, ini? Cuma catatan resep keluarga, Mas. Rahasia biar kopinya mantap. Ada 'bahan-bahan' khusus, turun-temurun." Ia melipat kertas itu dengan hati-hati dan memasukkannya ke saku kemejanya. "Sama seperti bikin website yang bagus, kan? Perlu 'kode sumber' yang pas."

Jawaban itu terasa terlalu mengelak, terlalu penuh makna tersembunyi. Jeki menyesap kopinya, rasa pahitnya bercampur dengan kecurigaan yang semakin kuat. Apakah Pak Ujang tahu sesuatu? Mungkinkah ada hubungannya dengan kejadian semalam? Analogi "kode sumber" itu terasa terlalu tepat sasaran. Jeki memutuskan untuk mengawasi Pak Ujang lebih dekat. Dan mungkin, mulai mempertimbangkan sarapan alternatif selain mi instan. Taman kota tiba-tiba terdengar menarik.

## Forum MSL: Mimpi Buruk Desain Web Era GeoCities

Kembali ke keamanan relatif kamar kosnya, Jeki melakukan apa yang akan dilakukan oleh setiap programmer yang menghadapi masalah anomali: dia *googling*. Frasa pencarian seperti "efek samping CSS aneh", "tiba-tiba jadi bersisik setelah coding", "kenapa saya ingin makan semut setelah pakai properti transform-style", menghasilkan serangkaian tautan yang tidak relevan tentang penyakit kulit langka dan forum reptil peliharaan.

Namun, jauh di halaman hasil pencarian kelima, terselip sebuah tautan dengan deskripsi samar: "Komunitas Harmoni Fauna Lokal - Diskusi tentang... adaptasi unik." Nama domainnya bahkan lebih aneh dari yang ia temukan kemarin: `khfl-nusantara.gerimis.net`. Dengan rasa ingin tahu yang bercampur ketakutan, Jeki mengkliknya.

Apa yang muncul di layarnya adalah sebuah portal waktu langsung ke era tergelap desain web: akhir tahun 90-an. Latar belakang halaman adalah gambar GIF animasi berkualitas rendah dari seekor trenggiling (astaga!) yang berputar tanpa henti, meninggalkan jejak piksel di belakangnya. Teksnya ditulis dalam kombinasi warna yang menyakitkan mata – kuning terang di atas latar belakang biru elektrik, dengan beberapa bagian penting (seperti aturan forum) ditulis dalam Comic Sans berwarna pelangi yang berkedip. Seluruh tata letak tampaknya dibangun menggunakan tabel HTML bersarang yang rumit, menyebabkan beberapa bagian tumpang tindih secara acak di layar Jeki. Musik MIDI instrumental dari lagu daerah yang diputar otomatis mulai mengalun dari speaker laptopnya.

Jeki meringis. Ini bukan sekadar desain web yang buruk; ini adalah kejahatan terhadap estetika digital. Namun, di tengah kekacauan visual itu, konten forumnya menarik perhatiannya. Judul-judul utasnya sangat aneh: "Tips Merawat Sisik/Bulu Saat Musim Hujan", "Debat Selector CSS: `.cakar` vs `#kukuUtama`", "Bug Transformasi Parsial: Telinga Kiri Saya Menjadi Daun!", "Panduan Memilih Gundukan Rayap Terbaik di Sekitar Kota Gerimis Abadi".

Ini dia! Komunitas Manusia Satwa Lokal (MSL), begitu mereka menyebut diri mereka secara internal. Forum ini adalah tempat mereka berkumpul secara virtual, berbagi pengalaman, dan tampaknya, berdebat tanpa henti tentang hal-hal teknis yang sangat spesifik terkait kondisi mereka. Jeki menelusuri lebih dalam, menemukan utas panjang berjudul "PERANG STYLESHEET: Faksi Sisik Tradisional vs. Faksi Bulu Modernis". Rupanya, ada perpecahan besar di komunitas tentang bagaimana forum itu sendiri harus di-styling. Faksi Sisik bersikeras mempertahankan "desain warisan" (yang mengerikan itu) sebagai penghormatan pada pendiri forum (seorang Manusia Musang Tua), sementara Faksi Bulu menginginkan desain ulang total menggunakan teknologi web modern seperti `flexbox` dan `grid`, dengan argumen bahwa desain saat ini "tidak responsif terhadap berbagai bentuk satwa".

Di tengah perang saudara digital ini, Jeki akhirnya menemukan utas yang relevan: "Bantuan! Tidak Sengaja Memicu Transformasi dengan Kode Aneh!". Utas itu penuh dengan cerita-cerita serupa dengannya: orang-orang yang secara tidak sengaja menyalin potongan kode dari tempat-tempat aneh di internet (resep masakan online, tutorial perbaikan keran bocor, bahkan komentar di video kucing lucu) dan mendapati diri mereka berubah menjadi berbagai macam makhluk – Manusia Landak Jawa, Manusia Kancil Cerdik (yang terus-menerus mencoba menipu anggota lain), bahkan satu kasus tragis Manusia Bekicot yang transformasinya memakan waktu tiga hari.

Kode yang diposting Jeki kemarin juga ada di sana, disebut sebagai "Kode Pemicu Trenggiling Tipe-3 (Varian Pemalu)". Rupanya, kode CSS itu bukan sekadar instruksi untuk peramban web, tapi semacam resonansi digital yang berinteraksi dengan "kode genetik laten" tertentu yang dimiliki oleh sebagian kecil populasi. CSS, dalam konteks ini, bukanlah Cascading Style Sheets biasa, melainkan "Kode Satwa Spiritual" atau "Corak Sifat Sintaksis". Jeki tidak sendirian. Dan masalahnya jauh lebih rumit daripada sekadar menghapus beberapa baris kode.

## Debugging Diri Sendiri dengan Gaya Kaskade

Penemuan forum KHFL membuka pandangan Jeki. Dia bukan korban bug aneh, dia adalah bagian dari fenomena aneh. Dan jika CSS bisa memicunya, mungkinkah CSS juga bisa mengendalikannya? Ide itu menggelitik sisi *debugger* dalam dirinya. Dia kembali ke potongan kode pemicu yang telah ia simpan salinannya (sebagai programmer yang baik, dia selalu menyimpan salinan kode bermasalah).

Dia membuat file HTML sederhana di komputernya, menyematkan kode CSS pemicu di dalamnya, dan membukanya di peramban. Lalu, ia membuka *Developer Tools*, alat sakti para *front-end developer*. Di panel *Styles*, ia menemukan variabel `--trenggiling-factor: 0;`. Dengan tangan sedikit gemetar, ia mengklik nilai `0` dan mengubahnya menjadi `0.1`.

Seketika, ia merasakan sensasi familiar di kuku jarinya. Mereka sedikit menebal dan memanjang. Dia menaikkannya menjadi `0.3`. Punggungnya mulai terasa kaku, sisik-sisik samar muncul di bawah kulitnya. `0.5` – setengah transformasinya terjadi. Lengannya memendek, moncong mulai terbentuk, tapi kakinya masih manusia normal. Ini sangat tidak praktis dan membuatnya terlihat seperti karakter gagal dari film monster anggaran rendah. `1` – transformasi penuh menjadi Manusia Trenggiling, lengkap dengan keinginan untuk mencari serangga. Cepat-cepat ia mengubahnya kembali ke `0`.

"Luar biasa," gumamnya, kembali ke bentuk manusia normal (meskipun sedikit pusing). "Ini seperti... *slider* biologis yang dikendalikan CSS!" Dia mulai bereksperimen lebih jauh. Bagaimana jika dia menambahkan properti lain? Dia mencoba `instinct-override: prioritize-deadline !important;`. Apakah ini akan berhasil menekan keinginan mencari semut saat Bu Retno menelepon?

Seolah dipanggil oleh pikiran Jeki, teleponnya berdering. Itu Bu Retno. "JEKI! BAGAIMANA PERKEMBANGAN ALIGNMENT FOOTER?! KLIEN INGIN LIHAT PROGRESS SEBELUM JAM MAKAN SIANG! APA KAMU SUDAH MENCOBA MENGGUNAKAN FLEXBOX DENGAN `ALIGN-ITEMS: CENTER`?! ATAU MUNGKIN `MARGIN: AUTO` PADA ELEMEN JUDULNYA SENDIRI?! JANGAN LUPA CEK PADDINGNYA JUGA!!!"

Saat Bu Retno berbicara dengan kecepatan tinggi, Jeki merasakan dorongan kuat untuk meringkuk di bawah meja dan mengabaikan dunia luar. Tapi kemudian, sesuatu yang aneh terjadi. Properti `instinct-override` yang baru saja ia tambahkan di file HTML lokalnya tampaknya... bekerja? Dorongan untuk meringkuk itu ada, tapi terasa jauh, seperti suara radio dari kamar sebelah. Sebagai gantinya, otaknya malah fokus pada masalah *alignment footer*.

"Sedang dikerjakan, Bu!" jawab Jeki, suaranya sedikit tegang. "Saya sedang mempertimbangkan apakah *negative margin* pada *container* induk akan memberikan hasil yang lebih presisi lintas peramban, sambil memastikan tidak mengganggu *box model* elemen sekitarnya. Mungkin perlu sedikit penyesuaian *line-height* juga..." Dia terus berbicara tentang teknis CSS, berhasil menekan naluri trenggilingnya dengan jargon pemrograman. Ini adalah bentuk pertahanan diri yang baru dan sangat spesifik.

## Pertemuan Tak Terduga di Taman Kota (dan Seekor Trenggiling Asli)

Merasa perlu menjernihkan pikiran setelah pembicaraan telepon yang menegangkan dengan Bu Retno dan eksperimen CSS biologisnya, Jeki memutuskan untuk mengikuti saran tersirat Pak Ujang dan pergi ke Taman Kota Gerimis Abadi. Taman itu adalah salah satu dari sedikit ruang hijau di kota, sebuah oase kelembapan dengan pohon-pohon besar, petak-petak bunga yang selalu basah, dan yang paling penting, beberapa gundukan tanah yang tampak sangat menarik bagi sebagian kecil dari dirinya.

Saat sedang merenungkan dilema `flexbox` vs `grid` sambil tanpa sadar mengamati jalur semut di dekat bangku taman, ia melihat sesosok makhluk bergerak lambat di bawah semak-semak. Itu adalah trenggiling. Trenggiling sungguhan, bukan varian manusia-hibrida seperti dirinya. Makhluk itu tampak tua dan bergerak dengan keanggunan yang lambat, sisik-sisiknya berkilauan tertimpa cahaya matahari yang berhasil menembus mendung abadi.

Entah didorong oleh apa, Jeki mendekat dan duduk di rumput basah tidak jauh dari trenggiling itu. "Hei," sapanya pelan. Trenggiling itu berhenti sejenak, mengangkat moncongnya, lalu kembali mengendus tanah, tampaknya tidak terkesan.

"Namaku Jeki," lanjut Jeki, merasa konyol berbicara dengan hewan liar. "Aku... uh... punya masalah kode. CSS. Sangat rumit. Ada variabel custom aneh, `--trenggiling-factor`. Mengubahku jadi... yah, semacam kamu. Tapi tidak sepenuhnya. Sangat membingungkan."

Trenggiling itu mendengus pelan, yang bisa berarti apa saja dari "Cerita yang menarik, lanjutkan" hingga "Bisakah kau diam? Aku sedang mencoba mencari makan siang." Jeki memutuskan untuk menganggapnya sebagai yang pertama dan melanjutkan curhatnya tentang perang *stylesheet* di forum KHFL, tekanan *deadline* Bu Retno, dan dilema moral menggunakan `!important` dalam kode CSS.

Trenggiling itu, yang kemudian Jeki putuskan untuk dinamai Guling dalam benaknya, hanya sesekali mendengus atau menggaruk tanah dengan cakarnya yang kuat. Anehnya, percakapan satu arah ini terasa menenangkan.

Tiba-tiba, sesosok bayangan jatuh di atas mereka. Itu Pak Ujang, berdiri di sana dengan senyum khasnya, membawa dua gelas kopi. "Permisi, Mas Jeki. Kelihatannya sedang konsultasi serius?"

Jeki tersipu. "Eh, tidak, Pak. Cuma... menikmati udara segar."

Pak Ujang terkekeh. "Guling memang pendengar yang baik," katanya, menyerahkan satu gelas kopi kepada Jeki. "Dia sudah melihat banyak hal. Termasuk programmer yang kebingungan." Pak Ujang kemudian mengeluarkan secarik kertas lain dari sakunya, kali ini lebih rapi dan tampak seperti hasil *print*. Di atasnya tertulis beberapa baris kode CSS.

```css
/* Kode Penstabil Dasar MSL v1.0 - Hak Cipta Komunitas */
.manusia-satwa-lokal.aktif {
  transformation-control: manual; /* Kendali penuh! (semoga) */
  lunar-influence: minimal; /* Kurangi efek bulan purnama */
  instinct-filter: caffeine-enhanced(medium); /* Kopi membantu! */
  environmental-camouflage: context-aware; /* Jangan berubah di kantor! */
  --sisik-shine-level: subtle; /* Biar nggak terlalu mencolok */
}
```

"Coba ini," kata Pak Ujang. "Ini 'kode inti' yang digunakan sebagian besar anggota komunitas. Mungkin bisa membantu menstabilkan... 'fluktuasi' Mas Jeki." Ia menjelaskan secara singkat tentang "Warisan Kode Kuno", bagaimana beberapa keluarga di wilayah itu secara turun-temurun memiliki "sensitivitas sintaksis" ini, dan bagaimana komunitas MSL mencoba memahami dan mengelola kondisi mereka melalui campuran pengetahuan kuno dan teknologi modern (meskipun desain forum mereka menyarankan sebaliknya). Kertas dengan tag aneh yang dilihat Jeki sebelumnya, jelas Pak Ujang, adalah bagian dari "Dokumentasi Metafisik" – semacam manual pengguna biologis, bukan kode aktif. Pak Ujang, ternyata, bukan sekadar penjual kopi, tapi juga semacam "admin sistem" informal untuk komunitas MSL lokal, membantu anggota baru menavigasi "kode" mereka.

## Presentasi Klien dan Krisis Identitas Bersisik

Hari presentasi klien tiba lebih cepat dari yang diinginkan Jeki. Perutnya mulas, bukan hanya karena gugup harus mempresentasikan perbaikan tombol acar timun kepada produsen acar timun yang terkenal kritis, tetapi juga karena ketakutan akan transformasi yang tidak diinginkan di tengah ruang rapat. Malam sebelumnya, ia telah begadang, bukan untuk menyempurnakan *slide* presentasi, tetapi untuk mencoba mengimplementasikan "Kode Penstabil Dasar MSL" dari Pak Ujang. Karena ia tidak bisa begitu saja memasukkannya ke *stylesheet* proyek kantor (itu akan menimbulkan pertanyaan yang sangat canggung), ia memutuskan untuk menerapkannya sebagai *userscript* pribadi di perambannya, yang secara otomatis menyuntikkan CSS tersebut ke setiap halaman yang ia buka. Itu adalah solusi *hacky*, tapi ia berharap itu cukup.

Di ruang rapat yang dingin dan ber-AC, Jeki duduk di samping Bu Retno, laptopnya terbuka, siap menampilkan situs web yang (semoga) sudah bebas acar timun. Klien, Pak Broto, seorang pria berkumis tebal dengan tatapan tajam yang seolah bisa mendeteksi *kerning* yang salah dari jarak sepuluh meter, duduk di seberang meja.

Presentasi dimulai dengan lancar. Jeki mendemonstrasikan fungsionalitas situs, menavigasi halaman-halaman dengan hati-hati. Tombol "Pesan Sekarang" berfungsi sempurna. Bu Retno tersenyum puas. Namun, saat sesi tanya jawab, Pak Broto mencondongkan tubuhnya ke depan, menyipitkan matanya ke layar proyektor.

"Tunggu sebentar," katanya, suaranya dalam. "Di bagian deskripsi produk acar timun pedas... *kerning* antara huruf 'a' dan 's' pada kata 'pedas'... rasanya sedikit terlalu rapat. Membuatnya terasa... kurang pedas, secara visual."

Jantung Jeki berdegup kencang. Kritik *kerning*! Ini adalah pemicu stres level tinggi bagi setiap desainer atau developer. Ia merasakan sensasi gatal yang familiar di punggungnya, dorongan untuk meringkuk mulai muncul. Panik! Apakah *userscript*-nya gagal?

Tapi kemudian, efek `instinct-filter: caffeine-enhanced(medium);` (ditambah dua cangkir kopi kuat dari Pak Ujang pagi itu) tampaknya bekerja. Dorongan itu ada, tapi terkendali. Alih-alih berubah menjadi bola sisik di depan klien, Jeki hanya merasakan keinginan samar untuk menggali tanah di pot bunga ficus besar di sudut ruangan dan mungkin menggigit akarnya sedikit. Dia berhasil menahannya.

"Baik, Pak Broto," jawab Jeki, suaranya hanya sedikit bergetar. "Terima kasih atas masukannya yang sangat detail. Kami akan segera melakukan penyesuaian *letter-spacing* pada kelas CSS terkait, mungkin sekitar `0.02em`, sambil memastikan *readability* tetap optimal di berbagai ukuran layar. Akan kami perbarui segera."

Pak Broto mengangguk puas. Bu Retno menepuk punggung Jeki (yang untungnya tidak bersisik saat itu) dengan bangga. "Lihat? Ketenangan Jeki di bawah tekanan memang luar biasa," bisiknya pada Pak Broto. Jeki hanya tersenyum tipis, diam-diam bersyukur atas keajaiban CSS dan kafein. Siapa sangka, sejarah *kerning*, yang konon berawal dari juru tulis abad pertengahan yang terlalu pelit menggunakan perkamen, kini memiliki kaitan tak terduga dengan resep rahasia acar timun keluarga Pak Broto *dan* stabilitas morfologis seorang Manusia Trenggiling Pemalu. Dunia memang tempat yang aneh.

## Masa Depan yang Sedikit Lebih Bertekstur

Hidup Jeki Sembiring tidak pernah kembali sepenuhnya normal, tapi ia mulai menemukan ritme baru dalam keanehannya. Dengan bantuan "Kode Penstabil" Pak Ujang dan eksperimennya sendiri (ia menemukan bahwa properti `border-radius` bisa sedikit melembutkan ujung sisiknya saat bertransformasi), ia belajar mengendalikan perubahan wujudnya. Kebanyakan. Masih ada insiden sesekali, seperti saat ia tanpa sengaja berubah sebagian saat menonton film dokumenter tentang semut di televisi, atau ketika ia hampir menggulung menjadi bola saat presentasi internal Bu Retno tentang "Pentingnya Konsistensi Penggunaan Tanda Seru dalam Komunikasi Email".

Dia menjadi anggota aktif (meskipun secara anonim dengan nama pengguna `SisikDigital77`) di forum KHFL. Desainnya masih menyakitkan mata, tapi komunitasnya, di balik perdebatan sengit tentang *stylesheet*, ternyata suportif dan penuh informasi berguna (seperti cara terbaik menghilangkan bau tanah lembap dari pakaian kerja). Jeki bahkan mencoba memberikan kontribusi dengan menyarankan penggunaan `CSS Grid` untuk tata letak forum yang lebih baik, yang secara tidak sengaja memicu perang *flame war* baru antara Faksi Sisik dan Faksi Bulu, kali ini tentang keunggulan filosofis `grid-template-areas` versus pendekatan komponen `flexbox` modular. Dia memutuskan untuk sementara waktu menjauh dari diskusi tentang *styling* forum.

Kadang-kadang, di sore hari setelah bekerja, Jeki akan pergi ke Taman Kota dan duduk di dekat Guling, si trenggiling asli. Dia akan menceritakan tentang bug terbaru yang ia hadapi di kantor (baik bug perangkat lunak maupun serangga sungguhan yang ia temukan di bawah mejanya), dan Guling akan mendengarkan dengan dengusan bijaksananya yang biasa.

Pak Ujang memberinya hadiah kelulusan tidak resmi sebagai anggota MSL: sebuah buku tebal berjilid kulit (sintetis, Pak Ujang meyakinkannya) dengan judul emas pudar: "Dasar-Dasar Markup Metafisik dan Styling Spiritual: Panduan Pemula untuk Mengelola Dualitas Kode Anda". Isinya adalah campuran membingungkan antara diagram sirkuit, puisi kuno tentang hewan totem, dan tabel properti CSS aneh seperti `aura-visibility` dan `chakra-alignment`.

Pada akhirnya, Jeki berhasil memperbaiki bug tombol acar timun secara permanen (ternyata itu adalah masalah *z-index* yang sangat sepele, tersembunyi di balik lapisan kode yang rumit). Di kantor, ia dikenal sebagai programmer yang tenang dan teliti, meskipun sedikit eksentrik karena kebiasaannya menyimpan sekantung kecil tanah lembap di laci mejanya ("Untuk menetralisir listrik statis," alasannya). Dia terus bekerja di "Desain Web Cepat Kilat", merapikan sudut-sudut digital dunia maya, sambil diam-diam menambahkan komentar di salah satu file CSS utama proyek kantornya:

```css
/* === Global Styles === */
/* ... kode normal lainnya ... */

/* Catatan untuk diri sendiri: Selalu periksa ulang nilai --trenggiling-factor sebelum push ke production. */
/* Hindari mengubahnya di bawah tekanan deadline. Kecuali ada darurat serangan semut di ruang server. */
/* Dan mungkin bawa camilan rayap untuk rapat panjang. Opsional. */

/* ... kode normal lainnya ... */
```

Hidupnya mungkin sedikit lebih bertekstur sekarang, tapi setidaknya, tidak pernah membosankan. Dan entah bagaimana, di tengah kekacauan kode dan sisik, Jeki merasa lebih utuh dari sebelumnya.

---

**Illustration:** "A slightly stressed young Indonesian man (Jeki) sitting at a messy desk with a laptop showing complex CSS code. Half of his back and one arm are covered in overlapping pangolin scales, glowing faintly. He's nervously talking on the phone while subtly trying to resist the urge to curl into a ball under the desk. On the desk, next to the laptop, is a steaming cup of coffee from a street vendor and a small, open bag of 'emergency' termites. The background shows a cramped but cozy room with indie band posters and a window showing a perpetually drizzling city."