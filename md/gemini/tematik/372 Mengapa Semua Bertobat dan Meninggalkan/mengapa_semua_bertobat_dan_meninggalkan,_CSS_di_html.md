# Deklarasi Pemurnian DOM yang Meresahkan

Wimpy Kodek terbangun oleh suara yang seharusnya tidak ada di pagi hari Selasa yang tenang: suara robekan kertas massal yang penuh semangat, diikuti sorak-sorai ganjil. Bukan jenis sorakan kemenangan pertandingan sepak bola, lebih seperti sorakan orang yang baru saja berhasil membuka toples acar yang sangat membandel setelah berjuang selama tiga hari. Penasaran, dan sedikit khawatir kalau-kalau tetangganya, Pak Gugun Gergaji, akhirnya memutuskan untuk mempraktikkan hobi barunya memahat patung es raksasa berbentuk flamingo dari blok es industri di halaman depan rumahnya lagi, Wimpy menyeret dirinya ke jendela.

Apa yang dilihatnya membuatnya mengucek mata, lalu menguceknya lagi dengan sedikit lebih panik. Di seberang jalan, di taman kota kecil yang biasanya hanya dihuni oleh pensiunan yang bermain catur dan beberapa merpati yang tampak bosan secara profesional, kerumunan orang berkumpul. Mereka tidak sedang piknik. Mereka sedang melakukan sesuatu yang jauh lebih meresahkan bagi jiwa seorang front-end developer yang berdedikasi seperti Wimpy: mereka membakar tumpukan kertas cetak yang tampak mencurigakan seperti... ya Tuhan... stylesheets.

Lembaran-lembaran kode CSS yang rapi, terstruktur dengan baik, penuh dengan selector, properti, dan nilai yang elegan, kini dilalap api unggun dadakan. Asapnya membubung, membawa aroma kertas terbakar yang bercampur aneh dengan bau ozon samar dan, entah kenapa, sedikit aroma saus spageti basi. Orang-orang menari-nari di sekeliling api, beberapa memegang spanduk bertuliskan slogan-slogan membingungkan seperti "BEBASKAN DIRIMU DARI KETERPISAHAN!" dan "SATUKAN KONTEN DAN GAYA, SELAMANYA DALAM SATU TAG!" dan yang paling mengerikan, "<font> ADALAH MASA DEPAN!".

Wimpy merasa mual. Ini bukan sekadar aksi vandalisme acak. Ini terorganisir. Ini... ideologis. Dia buru-buru menyalakan komputernya, jantungnya berdebar lebih kencang daripada saat dia mencoba men-debug layout Internet Explorer 6 dulu. Dia membuka beberapa situs web lokal favoritnya: portal berita Kota RapiJali, toko roti daring langganannya, bahkan situs web resmi Klub Pecinta Kucing Anggora Berbulu Ekstra Panjang cabang setempat.

Horor. Semuanya tampak... salah. Hancur. Berantakan. Teksnya tumpah keluar dari wadahnya seperti pasta gigi yang dipencet terlalu keras. Gambar-gambar saling tumpang tindih dengan sudut-sudut aneh. Warna-warnanya norak dan tidak serasi, seolah-olah seorang anak berusia lima tahun yang terlalu banyak minum minuman bersoda diberi akses tak terbatas ke palet warna web-safe tahun 1998. Tapi yang paling mengerikan adalah ketika Wimpy iseng mengklik "View Page Source".

Ribuan baris kode HTML membentang di depan matanya, dan hampir setiap tag – setiap tag – memiliki atribut style yang panjangnya minta ampun. style="color: #FF00FF; font-family: 'Comic Sans MS', cursive, sans-serif; font-size: 18pt; background-color: yellow; border: 5px dashed green; margin-left: 15px; margin-right: 17px; padding-top: 10px; padding-bottom: 12px; text-decoration: blink; /* Ya, blink! */" dan itu baru untuk satu elemen paragraf sialan. Seluruh source code adalah mimpi buruk inline styles, labirin kekacauan visual dan struktural. CSS eksternal? CSS internal di <head>? Lenyap. Seolah-olah konsep pemisahan antara struktur dan presentasi tidak pernah ada.

"Tidak... tidak mungkin," gumam Wimpy, tangannya gemetar di atas mouse. "Ini... ini genosida kode!"

## Sang Nabi Inline dan Polisi Gaya

Keputusasaan Wimpy membawanya kembali ke taman kota, tempat api unggun stylesheet masih menyala, meskipun sekarang lebih mirip tumpukan arang berasap yang dijaga oleh beberapa orang berwajah fanatik. Di tengah taman, berdiri di atas tumpukan monitor CRT bekas yang mengeluarkan dengungan listrik statis yang mengganggu, seorang pria berjas beludru berwarna ungu terong sedang berpidato dengan penuh semangat. Dialah Estilo Mundano, sang nabi baru dari gerakan "Pemurnian DOM".

"Saudara-saudara seperjuangan dalam kesederhanaan!" seru Estilo, suaranya diperkuat oleh megafon bertenaga baterai yang tampaknya hampir habis. "Terlalu lama kita diperbudak oleh belenggu file terpisah! Terlalu lama kita dipaksa memikirkan specificity, cascading, dan warisan yang membingungkan! Mereka bilang CSS itu efisien! Mereka bilang itu rapi! Bohong! Itu adalah tirani pemisahan, konspirasi untuk membuat kita bergantung pada alat-alat rumit dan kerangka kerja yang membengkak!"

Kerumunan bersorak setuju. Wimpy memperhatikan beberapa wajah yang dikenalnya – desainer grafis ternama, programmer veteran, bahkan pustakawan kota yang biasanya pendiam kini mengangguk-angguk dengan antusias.

"Tapi sekarang," lanjut Estilo, mengangkat tangannya secara dramatis, "mata kita telah terbuka! Kebenaran ada di depan mata kita, di dalam setiap tag! Satukan apa yang seharusnya bersatu! Letakkan gayamu tepat di tempatnya, di dalam elemen itu sendiri! style="..." adalah mantra kebebasan! style="..." adalah jalan menuju pencerahan markup!"

Wimpy ingin muntah. Ini adalah kegilaan massal. Bagaimana mungkin orang-orang ini, yang sebagian besar berpendidikan dan berpengalaman di bidang teknologi, bisa termakan omong kosong ini? Inline styles untuk segala hal? Itu mimpi buruk pemeliharaan, skalabilitas, dan aksesibilitas! Belum lagi betapa mengerikannya kode itu terlihat.

Tiba-tiba, bahu Wimpy ditepuk keras. Dia berbalik dan mendapati dirinya berhadapan dengan dua sosok berseragam aneh. Seragam mereka berwarna abu-abu kusam, dengan aksen pita ukur kuning di lengan dan lencana berbentuk palet warna yang kaku di dada. Di ikat pinggang mereka terselip penggaris logam dan semprotan kecil berlabel "Pembersih Cache Instan".

"Permisi, Tuan," kata salah satu petugas dengan nada datar tanpa emosi. "Kami dari Departemen Kepatuhan Estetika Terpadu, divisi Polisi Gaya. Kami mendeteksi adanya keraguan ideologis dalam postur tubuh Anda."

"A-apa?" gagap Wimpy. "Polisi Gaya?"

"Benar," kata petugas kedua, matanya menyipit saat melihat hoodie Wimpy yang menampilkan logo CSS3 dengan bangga. "Kami memastikan semua warga mematuhi Deklarasi Pemurnian DOM. Apakah Anda sudah mengkonversi semua properti gaya pribadi Anda ke format inline?"

"Properti gaya pribadi?" Wimpy semakin bingung.

"Pakaian Anda, Tuan," jelas petugas pertama, menunjuk hoodie Wimpy. "Itu jelas mereferensikan ideologi pemisahan yang sudah usang. Seharusnya, warna, potongan, dan teksturnya didefinisikan langsung pada serat kain itu sendiri. Mungkin dengan bordiran style='color: #333; background-color: #EEE; border-radius: 5px;' di setiap jahitannya."

Wimpy mundur selangkah. "Ini... ini gila! Ini hanya hoodie!"

"Gila adalah mengandalkan abstraksi yang tidak perlu!" bentak petugas kedua, tangannya bergerak ke arah semprotan Pembersih Cache. "Sekarang, ikut kami ke posko untuk menjalani sesi 'Re-Styling Kesadaran'. Kami akan membantu Anda 'merender ulang' pandangan dunia Anda."

Sebelum Wimpy sempat bereaksi, keributan lain pecah di dekat api unggun. Beberapa anggota Polisi Gaya lainnya sedang menyeret seorang pria tua yang meronta-ronta.

"Lepaskan aku!" teriak pria tua itu. "Aku hanya mencoba menyelamatkan stylesheet normalize.css milikku! Kalian tidak mengerti! Tanpa itu, inkonsistensi browser default akan merajalela!"

"Diam, pemberontak usang!" balas seorang Polisi Gaya. "Inkonsistensi adalah bagian dari keindahan inline! Setiap elemen unik, setiap gaya adalah deklarasi independen!"

Di tengah kekacauan itu, Wimpy melihat kesempatannya. Dia berbalik dan lari secepat kakinya yang sudah lama tidak dipakai berlari lebih jauh dari mesin kopi ke mejanya. Dia tidak tahu ke mana harus pergi, tetapi dia tahu dia harus menjauh dari kegilaan ini. Dia harus mencari tahu apa yang sebenarnya terjadi.

## Jejak Petunjuk yang Aneh dan Sekop Ungu Neon

Wimpy bersembunyi di gang belakang sebuah toko roti yang kini etalasenya menampilkan roti-roti dengan frosting berwarna #FF69B4 solid dan taburan meses yang diaplikasikan dengan properti position: absolute; top: 5px; left: 10px;. Udara berbau manis yang memuakkan bercampur dengan bau samar kepanikan. Dia perlu berpikir. Bagaimana mungkin seluruh kota, atau setidaknya komunitas teknologinya, tiba-tiba menjadi fanatik inline style dalam semalam?

Apakah ini konspirasi? Mungkin salah satu raksasa perusahaan browser mencoba menyederhanakan mesin rendering mereka dengan melenyapkan CSS? Atau mungkin ini ulah kelompok bawah tanah misterius yang dikenal sebagai Klub Filateli Radikal, yang menurut rumor (yang mungkin dimulai oleh Wimpy sendiri setelah kalah taruhan tentang perangko langka) membenci segala bentuk organisasi dan struktur, termasuk aturan CSS? Teori terakhir ini terdengar cukup menarik dalam absurditasnya.

Wimpy mengeluarkan ponselnya, berharap menemukan petunjuk di dunia maya yang belum terkontaminasi. Setelah berjuang melewati beberapa situs web yang memaksanya menyipitkan mata karena kombinasi warna lime di atas fuchsia, dia menemukan sebuah forum developer bawah tanah yang tampaknya masih berfungsi normal, mungkin karena moderatornya terlalu sibuk berdebat tentang penggunaan semicolon di JavaScript untuk memperhatikan kiamat CSS.

Di salah satu utas diskusi berjudul "Fenomena Aneh di RapiJali - Ada yang Tahu?", Wimpy menemukan beberapa kesaksian yang membingungkan. Beberapa orang melaporkan mendengar dengungan frekuensi rendah yang aneh selama beberapa hari terakhir, terutama di dekat pusat kota. Yang lain menyebutkan munculnya selebaran-selebaran misterius yang mempromosikan "keindahan inheren dari gaya yang melekat" dengan desain yang mengingatkan pada brosur sekte kiamat. Ada juga yang mengklaim melihat kilatan cahaya ungu aneh dari arah menara radio utama kota pada malam sebelum kegilaan dimulai.

Dengungan? Selebaran? Kilatan ungu? Ini semakin aneh. Dan apa hubungannya semua ini dengan CSS vs inline styles? Apakah Estilo Mundano hanya memanfaatkan situasi, atau dia memang dalangnya? Dan di mana Klub Filateli Radikal dalam semua ini? Mungkin mereka menggunakan frekuensi radio untuk menyebarkan pesan anti-struktur mereka melalui perangko yang dimodifikasi secara sonik? Otak Wimpy mulai terasa seperti spaghetti code.

Saat dia merenungkan kemungkinan-kemungkinan yang semakin absurd, matanya menangkap sesuatu yang berkilauan di sudut gang, bersandar di dinding bata yang kotor. Itu adalah sekop. Bukan sembarang sekop, tapi sekop taman standar dengan satu perbedaan mencolok: seluruh permukaannya, dari gagang kayu hingga bilah logamnya, dicat dengan warna ungu neon yang menyilaukan. Warnanya begitu cerah sehingga tampak berdenyut sedikit di cahaya remang-remang gang. Di gagangnya, ada stiker kecil bertuliskan: "Properti Departemen Kebersihan & Ornamen Lanskap Kota RapiJali - Divisi Eksperimen Warna Malam Hari".

Wimpy mengerutkan kening. Sekop ungu neon? Apa gunanya ini? Apakah petugas kebersihan sekarang bekerja dalam gelap gulita dan membutuhkan alat yang bisa menyala? Dan mengapa ada divisi "Eksperimen Warna Malam Hari"? Ini tidak masuk akal. Tapi kemudian, tidak ada yang masuk akal lagi hari ini. Untuk sesaat, Wimpy teringat tanaman monstera kesayangannya di rumah yang tampak sedikit layu pagi ini. Dia butuh sekop baru untuk mengganti potnya. Sekop ungu neon ini... yah, setidaknya unik. Hampir tanpa berpikir, lebih didorong oleh kebutuhan hortikultura mendadak daripada logika investigasi, Wimpy mengambil sekop aneh itu. Rasanya agak hangat saat disentuh.

Dia baru saja akan meninggalkan gang ketika ponselnya berdering. Itu nomor tidak dikenal. Dengan ragu, Wimpy menjawab.

"Halo?"  
"Apakah ini Wimpy Kodek, pembela terakhir stylesheet yang waras?" suara di seberang terdengar berbisik dan penuh statis, seperti radio tua yang mencoba menangkap siaran dari galaksi lain.  
"Siapa ini?" tanya Wimpy, mencengkeram sekop ungu itu lebih erat.  
"Tidak penting siapa saya. Yang penting adalah apa yang saya tahu," bisik suara itu. "Mereka salah menuduh. Ini bukan Estilo. Ini bukan filatelis gila. Jawabannya jauh lebih... banal. Dan mungkin melibatkan properti kota yang salah tempat."  
"Apa maksudmu?"  
"Pergi ke menara radio. Lihat baik-baik antena utamanya. Terutama bagian penopang strukturalnya. Dan bawa... bawa sekopmu itu. Mungkin berguna."  
"Bagaimana kau tahu aku punya sekop?"  
"Kami melihat segalanya, Tuan Kodek. Terutama hal-hal berwarna ungu neon yang mencolok. Sekarang pergilah!"

Klik. Panggilan terputus.

Wimpy berdiri terpaku, sekop ungu di tangan, menatap ke arah menara radio yang menjulang di kejauhan. Banal? Properti kota yang salah tempat? Dan sekop ini? Ini semakin tidak masuk akal, yang dalam konteks hari ini, mungkin berarti dia mulai mendekati kebenaran.

## Resolusi yang Sedikit Antiklimaks di Menara Radio

Perjalanan ke menara radio ternyata lebih sulit dari yang dibayangkan. Jalanan dipenuhi oleh warga yang sedang sibuk "memperindah" fasad bangunan dengan semprotan cat warna-warni secara acak, menggumamkan mantra style="...". Polisi Gaya berpatroli dalam kelompok-kelompok kecil, mengukur panjang poni pejalan kaki dan mengeluarkan surat tilang untuk kombinasi warna kaus kaki dan sepatu yang "tidak harmonis secara inheren". Wimpy harus menyelinap melalui gang-gang belakang, menggunakan sekop ungu neonnya (yang ironisnya cukup efektif sebagai pengalih perhatian) untuk melewati beberapa situasi canggung.

Akhirnya, dia tiba di kaki menara radio – struktur logam tinggi yang berdengung pelan dengan listrik dan, ya, frekuensi rendah yang aneh itu terasa lebih kuat di sini. Tidak ada penjaga. Tampaknya dalam kekacauan estetika ini, keamanan infrastruktur dasar agak terabaikan.

Wimpy mulai mendaki tangga logam darurat di sisi menara. Angin bersiul di sekelilingnya, membawa aroma samar spageti basi yang sama dari taman kota. Saat dia naik lebih tinggi, dengungan itu semakin keras, beresonansi di tulang-tulangnya. Dia merasa sedikit pusing, dan anehnya, muncul keinginan kuat untuk menata ulang folder-folder di komputernya berdasarkan warna ikon. Dia menggelengkan kepalanya, mencoba fokus.

Dia mencapai platform observasi tepat di bawah antena pemancar utama. Dan di sanalah dia melihatnya. Bukan konspirasi rumit, bukan teknologi alien, bukan pula ulah Klub Filateli Radikal yang menyembunyikan pemancar rahasia di dalam perangko edisi terbatas Ratu Victoria.

Terselip di antara kabel-kabel tebal dan penyangga logam antena, terjepit dengan canggung seolah-olah digunakan sebagai baji darurat atau mungkin tempat menyandarkan sesuatu oleh pekerja yang lalai, adalah... sebuah kotak logam kecil berkarat dengan beberapa tombol dan lampu yang berkedip redup. Dari kotak itu keluar kabel yang terhubung ke salah satu panel daya antena. Dan bersandar dengan santai di kotak itu, hampir seperti dekorasi yang tidak disengaja, adalah pasangan dari sekop ungu neon yang dipegang Wimpy. Sekop ungu neon lainnya.

Stiker di sekop kedua ini sedikit berbeda: "Properti Departemen Kebersihan & Ornamen Lanskap Kota RapiJali - Eksperimen Pengusir Hama Sonik Frekuensi Rendah (Model Ungu)".

Wimpy menatap nanar. Pengusir hama sonik? Dijepitkan ke antena radio utama kota? Dia mendekat dan melihat label kecil di kotak logam itu: "Pembangkit Subliminal Audio Model PS-3000 - PERHATIAN: Dapat menyebabkan preferensi gaya tak terduga pada subjek biologis dan silikon."

Semuanya tiba-tiba menjadi jelas dalam kebodohannya yang agung. Seseorang – mungkin petugas kebersihan yang lelah dengan merpati atau tikus di sekitar menara – telah memasang alat pengusir hama eksperimental ini. Entah bagaimana, alat itu salah terhubung, atau mungkin memang dirancang dengan buruk oleh divisi Eksperimen Warna Malam Hari (yang mungkin juga merangkap divisi Eksperimen Sonik Aneh). Alih-alih hanya mengusir hama, alat itu mulai menyiarkan pesan subliminal frekuensi rendah ke seluruh kota melalui antena radio. Pesan itu, kemungkinan besar dirancang secara tidak sengaja atau karena bug aneh, entah bagaimana diterjemahkan oleh otak manusia (dan mungkin beberapa mesin rendering yang sensitif) sebagai perintah kuat untuk meninggalkan CSS dan memeluk kekacauan inline styles. Sekop ungu neon itu? Mungkin hanya penanda visual untuk unit eksperimental, atau mungkin logamnya memiliki sifat resonansi aneh yang memperkuat sinyal. Siapa yang tahu? Logika telah meninggalkan gedung beberapa jam yang lalu.

Panggilan telepon misterius itu? Mungkin dari teknisi radio yang menyadari kesalahannya tetapi terlalu takut untuk mengaku, atau mungkin dari anggota Klub Filateli Radikal yang kecewa karena bukan mereka penyebab kekacauan ini dan ingin orang lain membereskannya.

Wimpy menatap sekop di tangannya, lalu ke sekop yang bersandar di alat itu. Tanaman monstera-nya benar-benar butuh pot baru. Dan sekop ungu neon ini, meskipun absurd, cukup kokoh. Dia perlu mengambil sekop kedua itu juga, sebagai cadangan.

Dengan hati-hati, dia meraih sekop ungu neon yang bersandar di kotak. Saat dia menariknya, sekop itu menyenggol kotak logam kecil itu. Ada bunyi klik pelan, dan lampu di kotak itu padam. Dengungan frekuensi rendah yang konstan tiba-tiba berhenti. Keheningan yang menggantikannya terasa hampir memekakkan telinga.

Di bawah, di jalanan kota, Wimpy bisa melihat kebingungan mulai menyebar. Orang-orang berhenti menyemprotkan cat, menatap tangan mereka seolah baru sadar apa yang mereka lakukan. Beberapa Polisi Gaya tampak saling pandang, lalu buru-buru melepas lencana palet warna mereka dan menyembunyikannya di saku. Di kejauhan, dari arah taman kota, terdengar Estilo Mundano tergagap di tengah kalimatnya, seolah-olah inspirasi ilahi inline-nya tiba-tiba menguap.

Wimpy menghela napas panjang. Dia tidak sengaja telah menyelamatkan Kota RapiJali dari tirani inline styles. Bukan dengan pidato heroik atau peretasan cerdas, tetapi dengan keinginan impulsif untuk memiliki dua sekop ungu neon demi kesehatan tanaman hiasnya.

Saat dia menuruni menara, membawa kedua sekopnya, dia bertanya-tanya apakah orang-orang akan mengingat hari ini. Apakah akan ada trauma kolektif setiap kali seseorang melihat atribut style? Apakah Estilo Mundano akan diadili, atau akankah dia menghilang begitu saja, mungkin untuk membuka kursus "Meditasi Melalui <div> Kosong"?

Wimpy tidak tahu. Yang dia tahu hanyalah bahwa dia sangat ingin pulang, membuat secangkir teh kental, membuka editor kodenya, dan menulis beberapa baris CSS yang indah, rapi, dan terpisah dengan benar. Dan mungkin, hanya mungkin, dia akan menambahkan komentar kecil di bagian atas stylesheet-nya: /* Jangan pernah remehkan kekuatan sekop ungu neon. */

---

**Illustration:** "A bewildered man, Wimpy Kodek, standing on a radio tower platform high above a city. He holds two identical, absurdly bright neon purple shovels. Below him, a small, rusty metal box attached to the antenna cables has just gone dark. In the chaotic city streets far below, people are stopping their bizarre 'inline styling' activities (like spray-painting buildings randomly) and looking around in confusion. Uniformed 'Style Police' are awkwardly removing their color palette badges. The overall mood is one of abrupt, comical anti-climax following widespread absurdity. Douglas Adams-esque visual humor."
