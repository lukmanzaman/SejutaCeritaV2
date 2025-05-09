# Proyek Presipitasi Prosedural Paripurna

Desa Kering Kentang sudah kering kerontang selama—yah, mari kita bilang saja, cukup lama hingga sumur-sumur mulai berdebat tentang siapa yang lebih kosong dan kaktus-kaktus lokal mulai mempertimbangkan karier di bidang penagihan utang. Situasi ini, dalam terminologi birokrasi desa yang terkenal imajinatif namun membingungkan, diklasifikasikan sebagai "Kondisi Kekurangan Kelembaban Tingkat Mengkhawatirkan Sekali (KKKTMKS)". Solusi? Tentu saja bukan irigasi modern atau doa bersama yang khusyuk. Bukan. Kepala Desa, Pak Lurah Purnomo Adi Negoro (yang namanya lebih panjang dari musim kemarau itu sendiri), setelah sesi curah pendapat intensif yang melibatkan tiga bungkus keripik singkong dan satu teko teh melati basi, memutuskan solusi yang paling logis: memanggil hujan menggunakan Cascading Style Sheets. Atau lebih tepatnya, Tarian Hujan Berbasis CSS.

Penanggung jawab proyek—atau lebih tepatnya, korban yang ditunjuk—adalah Basuki Wiryawan. Basuki adalah seorang programmer junior di Dinas Komunikasi dan Informatika Kabupaten Sebelah, yang dipinjamkan ke Desa Kering Kentang karena, menurut surat tugasnya, "memiliki afinitas inheren terhadap struktur logis dan potensi sinergis dengan elemen air (pernah juara lomba makan kerupuk tingkat RT saat acara tujuhbelasan)". Basuki tidak ingat pernah bersinergi dengan air, kecuali saat ia nyaris tenggelam di kolam renang waktu kecil karena mencoba menerapkan algoritma *bubble sort* pada bebek karet.

Kecemasan adalah teman akrab Basuki. Kecemasan adalah selimutnya di malam hari, saus sambal di nasi gorengnya, dan filter Instagram default dalam hidupnya. Proyek Tarian Hujan CSS ini menaikkan level kecemasannya ke tingkat `z-index: 9999 !important;`. Bagaimana caranya menerjemahkan `padding: 10px;` menjadi gerakan kaki? Apakah `border-radius: 50%;` berarti berputar-putar sampai pusing? Dan yang paling penting, bagaimana jika langit—sebagai *browser* universal—mengalami masalah kompatibilitas dengan koreografi mereka? Bagaimana jika langit lebih suka Internet Explorer 6? Pikiran itu saja sudah cukup membuat perut Basuki terasa seperti diisi sekumpulan kode JavaScript yang ditulis dengan buruk.

Untuk membantunya (baca: menambah keruwetan), dibentuklah sebuah Komite Ad Hoc Implementasi Koreografi Klimatologis (KAHIKK). Anggotanya adalah cerminan sempurna dari kekacauan terorganisir yang menjadi ciri khas birokrasi desa.

## Komite Ad Hoc yang Lebih Ad Hoc dari Dugaan

Pertama, ada Joko "Flexbox" Prasetyo. Joko adalah seorang desainer web lepas yang baru pindah ke desa setelah mengalami *burnout* mendesain ulang situs web perusahaan penjual kaus kaki bermotif politisi. Antusiasmenya terhadap CSS modern, terutama Flexbox dan Grid, sungguh menular, sekaligus berbahaya. "Kita harus memastikan formasi penari kita *responsive*, Bas!" serunya dalam rapat pertama, sambil menggambar diagram *grid* rumit di atas serbet kertas bekas bungkus gorengan. "Bayangkan! Penari utama sebagai *parent container*, yang lain sebagai *flex items*. Kita bisa atur `justify-content: space-around;` untuk efek dramatis saat memanggil awan kumulonimbus!" Basuki hanya bisa membayangkan penari saling bertabrakan dalam upaya menerapkan `align-items: center;`.

Kedua, Agnes "Span" Paramita. Sebelum pensiun dini karena stres melihat penggunaan `<table>` untuk layout, Agnes adalah seorang *Quality Assurance Tester* legendaris di sebuah perusahaan *startup* yang gagal. Dedikasinya pada detail sungguh luar biasa. "Gerakanmu tadi `margin-left`-nya kurang 2 piksel, Joko!" pekiknya saat latihan pertama, mengacungkan penggaris kayu yang selalu dibawanya. "Dan Basuki, `<body>`-mu getarannya tidak *semantically correct*! Itu lebih mirip tag `<blink>` yang sudah *deprecated*!" Agnes adalah definisi berjalan dari *pixel perfection*, diaplikasikan pada seni tari yang—sejujurnya—lebih mirip sekelompok orang panik mencoba mengusir lalat raksasa.

Ketiga, dan mungkin yang paling membingungkan, adalah Ibu Rembulan. Beliau adalah sesepuh desa, penjaga tradisi, dan satu-satunya orang yang benar-benar tahu cara melakukan tarian hujan *asli*. Beliau duduk di pojok lapangan latihan (bekas lapangan voli yang kini dihiasi garis-garis kapur menyerupai struktur `<div>` bersarang), mengunyah sirih dengan tenang, dan sesekali melontarkan komentar kriptik. "Akar propertimu kurang dalam," ujarnya pada Joko yang sedang mendemonstrasikan gerakan `position: absolute;`. "Dan kamu, Nak Basuki," katanya pada Basuki yang sedang mencoba gerakan `float: left;` dan nyaris menabrak tiang bendera, "Warnamu terlalu `#FFFFFF`, kurang menyatu dengan *background* langit." Komentar-komentarnya ini, tentu saja, langsung diterjemahkan oleh tim menjadi properti CSS baru yang lebih rumit. `#FFFFFF` mungkin berarti mereka kurang kontras? Mungkin perlu properti `filter: drop-shadow()`? Diskusi sengit pun terjadi.

Sebagai bahan bakar utama Basuki dalam menghadapi semua ini adalah Kopi Kilat Plus++. Kopi instan super pekat dengan kadar kafein yang diragukan legalitasnya, dijual dalam kemasan kaleng berwarna ungu menyala dengan gambar roket terbang menembus awan petir. Basuki menenggaknya seperti air putih, terutama saat tingkat kecemasannya mulai mendekati *overflow error*. Efek sampingnya? Jantung berdebar, tangan gemetar, dan kadang-kadang ia bersumpah melihat *hex code* warna melayang-layang di udara. Kaleng ungu mencolok itu selalu ada di meja kerjanya, atau di saku celananya saat latihan.

## Latihan Perdana: Debugging Gerakan di Dunia Nyata

Lapangan voli yang dialihfungsikan menjadi "Kanvas Koreografi CSS" kini tampak seperti papan sirkuit raksasa yang digambar oleh anak TK. Garis-garis kapur menandai `<div>` utama, `<span>` untuk detail, dan bahkan ada area khusus untuk `<header>` dan `<footer>`, meskipun tidak ada yang yakin apa fungsi koreografisnya.

Latihan pertama adalah bencana yang bisa diprediksi. Joko "Flexbox" bersikeras memulai dengan tarian pembuka yang mensimulasikan `display: flex; justify-content: center; align-items: center;`. Hasilnya adalah lima penari desa (yang direkrut dengan janji upah setara satu karung beras per minggu) bertabrakan di tengah lapangan dalam kekacauan yang lebih mirip simulasi Big Bang daripada penataan elemen halaman web.

"Tidak, tidak! Kalian harus merasakan *flow*-nya!" teriak Joko, sambil mencoba mengatur ulang formasi. "Bayangkan kalian adalah *child elements* yang merespon *parent container*!"
"Mereka lebih terlihat seperti *orphan elements* sekarang," gumam Basuki, mencengkeram kaleng Kopi Kilat Plus++-nya erat-erat.

Agnes "Span" sibuk mengukur jarak antar penari dengan penggarisnya. "Jarakmu dari penari B tidak konsisten! Ini melanggar prinsip *box model*! Harusnya `margin-right: 15px;` bukan `13.7px`!" pekiknya pada seorang penari bernama Sugeng yang tampak bingung. Sugeng hanya ingin menari, bukan memikirkan *pixel* imajiner di udara.

Basuki, sebagai pemimpin yang ditunjuk, mencoba menenangkan suasana dengan mendemonstrasikan gerakan `transition: all 0.5s ease-in-out;`. Ia bergerak perlahan dari satu posisi ke posisi lain, berusaha terlihat anggun. Sayangnya, efek Kopi Kilat Plus++ mulai terasa. Gerakannya menjadi tersentak-sentak, lebih mirip animasi GIF yang rusak daripada transisi CSS yang mulus. Puncaknya adalah ketika ia mencoba gerakan `transform: rotate(360deg);` dan berakhir tersungkur di debu, melihat bintang-bintang kecil berbentuk kurung kurawal `{}`.

Dari pojok lapangan, Ibu Rembulan berkomentar pelan, "Sepertinya *selector*-mu kurang spesifik, Nak Basuki."

Langit tetap biru membosankan. Satu-satunya perubahan cuaca adalah awan debu yang beterbangan akibat kekacauan di lapangan. KA, atau Komputer Awan (nama panggilan Basuki untuk entitas cuaca hipotetis yang mereka coba pengaruhi), tampaknya tidak terkesan. Sore itu, satu-satunya respons dari langit adalah munculnya awan tunggal berbentuk sempurna seperti kursor tetikus yang membeku.

Malamnya, Basuki tidak bisa tidur. Ia duduk di depan laptop tuanya, bukan untuk *coding*, tapi untuk mencoba memetakan gerakan tari ke properti CSS yang sebenarnya. Apakah gerakan melompat itu `padding-top` atau `margin-top`? Apakah goyangan pinggul sensual (yang coba dilakukan salah satu penari dengan hasil yang meragukan) bisa dianggap sebagai `box-shadow` yang halus? Pikiran-pikiran ini, ditambah tiga cangkir lagi Kopi Kilat Plus++, membuatnya merasa seperti otaknya sedang mencoba me-*render* halaman web yang ditulis dalam bahasa Klingon. Ia mulai curiga bahwa kecemasannya bukan lagi fitur, tapi *bug* utama dalam sistem operasinya. Ia bahkan sempat berpikir, mungkin masalahnya bukan di CSS, tapi di HTML dasarnya. Mungkin struktur `<body>` desa ini yang salah?

## Iterasi Gagal dan Teori Aneh

Hari-hari berikutnya diisi dengan lebih banyak latihan, lebih banyak argumen, dan lebih banyak kopi ungu. Tim mencoba berbagai pendekatan.

Joko memperkenalkan konsep "CSS Grid Dance". Lapangan dibagi menjadi kotak-kotak imajiner. "Kamu, Sugeng, kamu adalah `grid-area: header;`. Kamu, Marni, `grid-area: sidebar;`..." Penari tampak semakin bingung. Sugeng bertanya apakah menjadi *header* berarti ia harus memakai topi tinggi.

Agnes bersikeras pada validasi W3C (World Wide Weather Consortium, sebuah organisasi imajiner yang ia ciptakan dalam benaknya). Setiap gerakan harus divalidasi silang dengan "standar" yang hanya ada di kepalanya. "Gerakan `border-collapse: collapse;` itu tidak efisien! Harusnya `separate` untuk kejelasan visual!" debatnya dengan Joko.

Basuki, semakin terjerumus dalam kabut kafein dan kecemasan, mulai mengembangkan teori-teori aneh. Mungkin langit tidak merespons karena mereka menggunakan *selector* yang terlalu generik? "Bagaimana kalau kita coba *pseudo-class*?" usulnya pada suatu pagi yang panas. "Misalnya, `:hover`. Kita suruh penari melambai histeris setiap kali ada burung atau serangga terbang melintas di atas mereka!"

Ide itu dicoba. Hasilnya adalah kekacauan sporadis setiap kali seekor lalat capung memutuskan untuk melintasi lapangan. Penari tiba-tiba melompat dan melambai tak menentu, merusak formasi `flexbox` yang sudah rapuh. Langit tetap diam membisu, mungkin geli, mungkin bingung.

Ibu Rembulan terus memberikan komentar samar. "Warna `gradient`-nya kurang halus," katanya saat melihat penari mencoba simulasi `background: linear-gradient(to bottom, #ffffff, #000000);` dengan cara berjongkok perlahan. "Dan *font*-nya terlalu kaku," tambahnya, menunjuk pada postur Basuki yang tegang.

Basuki, dalam keputusasaannya, mulai mencampuradukkan konsep. Ia mencoba meneriakkan perintah CSS sambil menari. "BORDER-RADIUS: 50% ! IMPORTANT!" teriaknya sambil berputar, nyaris menabrak gerobak penjual es dawet yang kebetulan lewat. Penjual es dawet itu hanya menatapnya heran sebelum melanjutkan perjalanannya, mungkin berpikir ini adalah bagian dari festival desa yang aneh.

Suatu sore, setelah sesi latihan yang sangat melelahkan dan sama sekali tidak menghasilkan hujan, Basuki duduk termenung di bawah pohon mangga, kaleng Kopi Kilat Plus++ terakhirnya tergolek kosong di sampingnya. Ia merasa gagal. Mungkin memang mustahil mengontrol cuaca dengan CSS. Mungkin Pak Lurah Purnomo Adi Negoro hanya... yah, sedikit eksentrik. Saat itulah ia melihat sesuatu yang aneh. Sensor cuaca otomatis desa, sebuah tiang logam reyot dengan beberapa alat pengukur yang tampak meragukan, berkedip-kedip dengan pola yang tidak biasa. Biasanya hanya menyala hijau stabil atau merah jika ada badai (yang sudah lama tidak terjadi). Sekarang, lampunya berkedip ungu. Warna yang sama persis dengan kaleng Kopi Kilat Plus++ miliknya.

"Ah, mungkin baterainya mau habis," pikir Basuki, mengabaikannya. Ia terlalu lelah dan terlalu pusing oleh kafein untuk memikirkan korelasi yang aneh. Ia memutuskan, besok adalah kesempatan terakhir. Mereka akan melakukan "Pementasan Final Implementasi Prosedural Presipitasi v1.0".

## Pementasan Final dan Hujan yang Tak Terduga

Hari Pementasan Final tiba. Langit masih biru cerah, seolah mengejek usaha mereka. Penduduk desa berkumpul di pinggir lapangan, sebagian besar karena tidak ada hiburan lain, sebagian kecil karena benar-benar berharap hujan. Pak Lurah duduk di kursi kehormatan, kipas-kipas dengan selembar kertas berisi diagram alir birokrasi yang rumit.

Tarian dimulai. Kali ini, mereka mencoba menggabungkan semua elemen: formasi *flexbox* Joko, validasi *pixel-perfect* Agnes (yang kini membawa meteran laser), teriakan perintah CSS Basuki, dan beberapa gerakan "spiritual" yang mereka interpretasikan dari saran Ibu Rembulan (gerakan `box-shadow` kini melibatkan ayunan dupa yang berasap).

Kekacauan mencapai puncaknya. Penari bertabrakan, Joko meneriakkan perintah `order: -1;` pada penari yang salah, Agnes meniup peluit setiap kali ada *padding* yang tidak rata, dan Basuki... Basuki mulai kehilangan kendali. Efek gabungan dari kelelahan, kecemasan kronis, dan mungkin sisa-sisa kafein dosis tinggi dari Kopi Kilat Plus++ terakhirnya, membuatnya memasuki semacam kondisi *trance*.

Ia melupakan semua koreografi CSS yang rumit. Ia melupakan `<div>`, `<span>`, `flexbox`, dan `grid`. Ia hanya bergerak. Gerakannya aneh, tak terduga, campuran antara kejang-kejang kecil, lompatan tak menentu, dan putaran limbung. Ia bergumam tidak jelas, bukan perintah CSS, tapi lebih mirip log *error* sistem. "Undefined property... unexpected token... null reference exception..."

Agnes hendak meniup peluitnya, Joko hendak berteriak "Itu bukan bagian dari *layout*!", tapi sesuatu menghentikan mereka. Langit mulai berubah. Bukan biru lagi. Awan-awan kelabu mulai berkumpul dengan kecepatan yang tidak wajar. Angin mulai bertiup, membawa aroma aneh seperti ozon bercampur... kopi?

Dan kemudian, hujan turun.

Tapi bukan hujan biasa.

Pertama, hanya gerimis kecil. Lalu, tetesannya menjadi lebih besar. Dan lebih hangat. Dan berwarna... kecoklatan? Seorang warga desa menadahkannya dengan tangan, menjilatnya, dan matanya terbelalak. "Ini... ini Kopi Kilat Plus++!"

Benar saja. Hujan yang turun adalah larutan encer Kopi Kilat Plus++. Manis, sedikit pahit, dengan aroma kafein yang kuat. Penduduk desa yang awalnya terkejut, kini mulai bersorak. Beberapa mengeluarkan cangkir dan gelas. Kekeringan mungkin belum berakhir, tapi setidaknya mereka punya minuman berkafein gratis dalam jumlah tak terbatas.

Di tengah kebingungan dan perayaan aneh itu, Basuki berhenti menari, terengah-engah. Ia menatap langit kopi dengan pandangan kosong. Apakah ia berhasil? Apakah tarian anehnya yang memicu ini? Atau...

Pandangannya jatuh pada tiang sensor cuaca reyot di ujung lapangan. Lampu ungunya kini menyala terang, tidak lagi berkedip. Di sebelahnya, Ibu Rembulan berdiri tenang, tersenyum tipis. Di tangannya, ia memegang sesuatu yang Basuki tidak perhatikan sebelumnya: sebuah kaleng Kopi Kilat Plus++ kosong, yang ia gunakan untuk... menuangkan isinya ke dasar tiang sensor?

Apakah sensor itu salah menginterpretasikan tumpahan kopi sebagai indikator kelembaban ekstrem? Apakah sistem cuaca otomatis desa, dalam logikanya yang kacau, mencoba "menyeimbangkan" kadar kafein di atmosfer dengan menurunkan hujan kopi? Atau apakah Ibu Rembulan, dengan pengetahuannya yang misterius, sengaja "meretas" sistem dengan cara paling analog?

Basuki tidak tahu. Narasi di kepalanya tentang keberhasilan CSS Rain Dance mulai goyah. Ia melihat Joko sudah bersemangat menjelaskan bagaimana hujan kopi ini pasti hasil dari properti `filter: saturate(200%) hue-rotate(45deg);` yang mereka terapkan di bagian akhir tarian. Agnes sedang sibuk mencatat "Bug Report: Presipitasi tidak sesuai spesifikasi tipe data (expected: H2O, received: C8H10N4O2 aq.)".

Pak Lurah menyatakan Proyek Presipitasi Prosedural Paripurna sebagai "sukses dengan catatan kaki minor mengenai komposisi kimiawi output". Desa Kering Kentang kini berganti nama menjadi Desa Kopi Instan. Basuki Wiryawan? Ia memutuskan untuk mengambil cuti panjang. Sangat panjang. Dan mungkin beralih ke teh herbal. Ia tidak yakin apakah ia seorang pahlawan programmer, korban keadaan, atau sekadar alat dalam lelucon kosmik yang melibatkan kafein dan sensor cuaca yang terlalu sensitif. Yang jelas, ia tidak akan pernah melihat kode CSS atau secangkir kopi dengan cara yang sama lagi. Kaleng Kopi Kilat Plus++ ungu itu, yang tadinya hanya detail kecil dalam rutinitasnya, ternyata adalah kunci dari seluruh kekacauan absurd ini.

---
**Illustration:** "An anxious, jittery Indonesian man in programmer glasses (Basuki) performing a bizarre, chaotic dance resembling buggy code glitches in a dusty village square marked with chalk lines like HTML divs. Around him, other dancers collide awkwardly trying to follow complex 'flexbox' formations shouted by another man (Joko). An old woman (Ibu Rembulan) calmly pours the contents of a bright purple instant coffee tin onto a rickety weather sensor pole nearby. In the sky, dark clouds are gathering, and instead of rain, lukewarm brown coffee is starting to fall onto bewildered villagers holding out cups. Style: Absurd, humorous, slightly surreal."