# Kode Kue Kering Kosmik

Koko Pringgandani adalah pria yang hidup di dunia yang terbuat dari piksel dan remah biskuit. Bukan secara harfiah, tentu saja – setidaknya belum. Tetapi bagi Koko, seorang desainer web lepas yang bekerja dari apartemennya yang ukurannya lebih cocok untuk koleksi perangko daripada manusia dewasa, garis antara `<div>` dan dunia nyata seringkali kabur, terutama setelah cangkir kopi ketujuh dan menjelang tenggat waktu yang mengancam seperti lubang hitam kecil di kalendernya.

Obsesinya pada detail bersifat legendaris, setidaknya di lingkaran pertemanannya yang terdiri dari tiga orang dan seekor kecoak piaraan yang agak terlalu cerdas bernama Bugsy. Koko bisa menghabiskan tiga jam penuh hanya untuk memastikan `padding` sebuah tombol benar-benar simetris di semua peramban, bahkan yang sudah punah seperti Netscape Navigator (untuk berjaga-jaga). Dia menerapkan tingkat ketelitian yang sama pada satu-satunya kemewahan hidupnya: biskuit Oreo.

Bukan sekadar memakannya. Oh, tidak. Koko adalah seorang *connoisseur* Oreo. Dia akan memeriksa setiap keping dengan cermat, mengagumi ukiran timbulnya yang presisi, memutar bagian atasnya dengan hati-hati untuk menilai distribusi krim, dan terkadang, hanya terkadang, mengukur diameter dan ketebalannya dengan jangka sorong digital yang biasanya ia gunakan untuk mengukur *kerning* font di layar. Ini adalah ritualnya, oasis ketertiban di lautan kode dan tenggat waktu yang kacau. Bugsy, si kecoak yang memiliki kilau metalik aneh di bagian punggungnya seolah baru saja mengunyah kabel USB, biasanya hanya menonton dari sudut meja, antena-antenanya berkedut seirama dengan ketukan jari Koko di keyboard.

## Keanehan Pertama di Toples Kaca

Semuanya dimulai pada suatu Selasa sore yang lembap, jenis sore di mana udara terasa seperti handuk basah yang terlupakan di sudut kamar mandi. Koko sedang berjuang dengan tata letak situs web untuk klien yang menjual kaus kaki rajutan tangan bergambar alpaka pemarah. Klien itu, seorang wanita bernama Nyonya Juminten yang berkomunikasi secara eksklusif melalui faksimili beraroma kapur barus, bersikeras bahwa tombol "Beli Sekarang" harus memiliki sudut yang "lembut seperti pipi bayi alpaka".

Dengan desahan panjang yang bisa menggerakkan kincir angin kecil, Koko mengetikkan properti CSS di editor kodenya: `border-radius: 15px;`. Dia menekan simpan, memuat ulang halaman di perambannya, dan mengamati tombol persegi itu dengan patuh melengkungkan sudut-sudutnya. Puas, dia meraih toples kaca berisi Oreo di sebelahnya untuk hadiah kecil atas kerja kerasnya.

Saat itulah dia melihatnya. Oreo paling atas di tumpukan itu... tampak aneh. Biasanya bulat sempurna seperti bulan purnama mini yang lezat, keping ini memiliki tepi yang sedikit, sangat sedikit, melengkung ke dalam, seperti lingkaran yang mencoba menjadi persegi bantal. Koko mengerjap. Pasti ilusi optik, efek samping dari menatap layar terlalu lama, atau mungkin kombinasi kafein dan keputusasaan. Dia mengambil Oreo itu, memeriksanya di bawah cahaya lampu meja. Ya, memang sedikit melengkung. Aneh. Dia mengangkat bahu, memutarnya, menjilat krimnya (distribusi yang agak tidak merata hari ini, pikirnya kritis), dan melahapnya. Mungkin hanya cacat produksi.

Tapi kemudian, dia perlu menyesuaikan lagi. Nyonya Juminten mengirim faks lain (dengan gambar alpaka yang tampak lebih kesal kali ini), meminta sudut yang *lebih* lembut. "Seperti awan kapas yang baru dicuci," tulisnya. Koko, sambil menggertakkan gigi, mengubah nilainya: `border-radius: 50%;`. Tombol itu sekarang menjadi lingkaran sempurna. Dia melirik ke toples Oreo.

Oreo paling atas sekarang berbentuk *lonjong*. Seperti telur.

Koko membeku. Ini bukan lagi ilusi optik. Ini adalah kebetulan yang sangat, sangat aneh. Dia melihat ke layar, lalu ke toples Oreo, lalu kembali ke layar. Tangannya gemetar sedikit saat dia mengetikkan nilai yang berbeda, hanya untuk percobaan: `border-radius: 0;`. Dia menekan simpan.

*Klik*. Oreo di toples itu kembali menjadi lingkaran sempurna.

"Oke," gumam Koko pada apartemennya yang kosong (kecuali Bugsy, yang sekarang tampaknya sedang mencoba mengunyah ujung kabel charger laptopnya). "Ini tidak mungkin."

Dia mencoba properti lain. Iseng, dia mengetik `color: #FF00FF;` untuk tombol itu, mengubah warnanya menjadi magenta yang menyilaukan. Dia melirik Oreo. Krim putih di tengahnya sekarang memiliki semburat merah muda terang. Rasanya masih sama (dia memeriksanya, demi ilmu pengetahuan), tapi warnanya jelas berubah.

Panik mulai menjalari pembuluh darah Koko seperti kode JavaScript yang ditulis dengan buruk. Dia mencoba `font-weight: bold;`. Ukiran timbul pada Oreo tampak sedikit lebih tebal, lebih menonjol. Dia mencoba `display: none;`. Oreo itu menghilang dari toples selama sepersekian detik, lalu muncul kembali dengan pesan samar terukir di permukaannya: `Error 404: Biscuit Not Found`. Pesan itu memudar setelah beberapa detik.

Koko Pringgandani, pria yang logikanya biasanya sekokoh beton bertulang (setidaknya dalam hal CSS), merasa fondasi realitasnya mulai retak seperti situs web yang dilihat di Internet Explorer 6. Apa yang sedang terjadi? Apakah apartemennya berhantu oleh roh desainer web yang frustrasi? Apakah dia akhirnya benar-benar kehilangan akal sehatnya? Atau... apakah entah bagaimana, dengan cara yang paling tidak masuk akal di alam semesta, kode CSS yang dia tulis untuk situs kaus kaki alpaka mempengaruhi biskuit Oreo di mejanya?

Bugsy si kecoak tiba-tiba berhenti mengunyah kabel charger dan mengeluarkan bunyi klik-klik ritmis yang aneh, hampir seperti sedang mengirimkan kode Morse. Koko terlalu panik untuk memperhatikan. Dia harus bereksperimen lebih lanjut. Demi kewarasan (atau apa pun yang tersisa darinya).

## Eksperimen Gila dan Konsekuensi Tak Terduga

Selama beberapa hari berikutnya, Koko Pringgandani mengubah apartemennya menjadi laboratorium fisika-kue-digital yang paling aneh di dunia. Dia mengabaikan pekerjaan Nyonya Juminten (yang faksnya mulai menumpuk seperti longsoran kertas kecil), dan fokus sepenuhnya pada misteri Oreo-CSS. Dia membeli selusin pak Oreo lagi ("Untuk keperluan penelitian," jelasnya pada kasir yang menatapnya curiga) dan mulai menguji properti CSS yang paling esoterik.

Menggunakan `transform: rotate(45deg);` membuat Oreo miring persis 45 derajat di dalam toples. `filter: blur(2px);` memberikan efek buram yang aneh pada ukirannya, seolah dilihat melalui kacamata yang salah resep. `clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);` menghasilkan Oreo berbentuk berlian yang sempurna.

Koko merasa seperti campuran antara ilmuwan gila dan anak kecil yang baru menemukan kotak mainan paling aneh sedunia. Dia mencatat temuannya dengan cermat di buku catatan, lengkap dengan cuplikan kode dan sketsa bentuk Oreo yang dihasilkan. Ada kegembiraan tertentu dalam kekacauan ini, sensasi menemukan sesuatu yang benar-benar baru dan tidak dapat dijelaskan.

Namun, ada satu masalah: efeknya tampaknya hanya berlaku ketika dia sendirian. Suatu kali, dia mencoba menelepon Budi, satu-satunya temannya yang juga berkecimpung di dunia web (meskipun Budi lebih fokus pada backend dan menganggap CSS sebagai "sihir hitam yang sebaiknya tidak diganggu"). Koko, dengan napas tertahan, mengubah `background-color` sebuah elemen menjadi hijau limau (`#32CD32`). Oreo di tangannya berubah warna sesuai harapan.

"Budi! Kamu harus lihat ini!" seru Koko ke telepon. "Oreoku berubah warna jadi hijau!"
"Hijau?" suara Budi terdengar skeptis di seberang sana. "Kamu yakin nggak salah makan jamur lagi, Ko?"
"Nggak! Ini beneran! Aku ubah CSS di layar, Oreonya berubah!"
"Oke, oke, coba kirim fotonya."

Koko dengan cepat mengambil foto Oreo hijau itu dengan ponselnya. Tapi saat dia melihat layar pratinjau... Oreo itu tampak normal. Hitam dan putih. Dia melihat Oreo di tangannya lagi. Masih hijau. Dia melihat ke layar ponsel. Normal.

"Halo? Ko? Fotonya mana?"
"Eh... tunggu sebentar." Koko mencoba lagi. Hasilnya sama. Seolah-olah kamera ponselnya (atau mungkin alam semesta itu sendiri) menolak untuk mengakui fenomena aneh ini di hadapan orang lain.

Dia mencoba properti CSS lain saat Budi masih di telepon. Tidak ada efek pada Oreo. Begitu dia menutup telepon, dan kesendirian kembali menyelimuti apartemennya (selain Bugsy, yang entah bagaimana berhasil membuka bungkus permen jahe di laci meja), efeknya kembali muncul.

Narator cerita ini, yang kebetulan memiliki akses ke beberapa catatan kaki kosmik yang tidak relevan, bisa saja menunjukkan bahwa ini adalah contoh klasik dari Prinsip Ketidakpastian Heisenberg yang diterapkan pada dunia kue kering, atau mungkin hanya Bugsy si kecoak yang diam-diam menjalankan skrip anti-berbagi saat ada koneksi luar terdeteksi. Tapi narator lebih tertarik pada fakta bahwa Koko baru saja menumpahkan remah Oreo berbentuk poligon ke keyboard-nya lagi. Sungguh berantakan.

Koko semakin frustrasi sekaligus terpesona. Dia merasa seperti memegang rahasia alam semesta di tangannya, tetapi rahasia itu hanya mau berbisik ketika tidak ada orang lain yang mendengarkan. Dia mulai bertanya-tanya: apakah ini semacam bug kuantum? Fitur tersembunyi dari matriks? Atau hanya efek samping dari terlalu banyak mengonsumsi minuman energi murah?

Pada hari Jumat pagi, ketika Koko sedang mencoba menerapkan `animation: spin 2s linear infinite;` pada Oreo (yang membuatnya berputar pelan di tempat seperti piringan hitam mini), bel pintunya berbunyi. Bukan bel biasa, tapi bunyi 'ding-dong' yang tegas dan sangat simetris, seolah-olah nadanya telah dioptimalkan untuk keselarasan audio yang sempurna. Bugsy langsung berlari bersembunyi di bawah sofa. Koko, dengan Oreo yang masih berputar pelan di tangannya, berjalan ragu ke pintu.

## Kunjungan dari Departemen Estetika

Di depan pintunya berdiri tiga sosok yang tampak seolah-olah mereka baru saja melangkah keluar dari brosur pemerintah yang sangat membosankan namun dirancang dengan sangat baik. Di tengah adalah seorang wanita paruh baya dengan setelan rok abu-abu yang sangat kaku, rambut disanggul begitu ketat hingga tampak menyakitkan, dan kacamata berbingkai persegi yang bertengger di hidungnya dengan presisi geometris. Ekspresinya adalah campuran antara ketidaksenangan birokratis dan ketertarikan seorang ahli entomologi yang menemukan spesies baru yang mengganggu.

Di sebelahnya berdiri dua asisten. Satu adalah pria kurus berkacamata tebal yang lensanya tampak terpasang terbalik, membuatnya terus-menerus menyipitkan mata dan menabrak kusen pintu. Yang lain adalah seorang wanita muda dengan tablet di tangan, jari-jarinya mengetuk layar dengan panik meskipun layarnya tampak gelap dan tidak menyala.

"Selamat pagi," kata wanita di tengah dengan suara datar yang tidak memiliki `line-height` sama sekali. "Saya Ibu Ratna Sungsang dari Badan Standarisasi Estetika Universal, Divisi Kue Kering dan Kudapan Ringan. Ini Pak Bejo," dia menunjuk pria berkacamata terbalik, "dan Mbak Tita," menunjuk wanita dengan tablet mati. "Bolehkah kami masuk? Kami menerima laporan adanya anomali `rendering` properti fisik di unit ini."

Koko hanya bisa melongo. Badan Standarisasi Estetika Universal? `Rendering` properti fisik? Apa ini semacam lelucon rumit? Tapi keseriusan di wajah Ibu Ratna (dan kebingungan nyata di wajah Pak Bejo) tampak terlalu asli.

"Eh... silahkan," Koko berhasil tergagap, minggir untuk membiarkan mereka masuk. Dia buru-buru menyembunyikan Oreo yang berputar di belakang punggungnya, meskipun gerakannya mungkin tidak sehalus yang dia harapkan.

Ibu Ratna melangkah masuk, matanya yang tajam langsung memindai apartemen Koko yang berantakan. Dia berhenti sejenak di depan meja kerja Koko, menatap layar komputer, lalu ke toples Oreo yang setengah kosong, lalu kembali ke layar. Alisnya sedikit terangkat, nyaris tak terlihat.

"Hmm," gumamnya. "Properti `border-radius` yang tidak lazim pada elemen `button`, dan korelasi yang mencurigakan dengan deviasi morfologis pada *produk referensi* di sana." Dia menunjuk ke toples Oreo.

Pak Bejo, yang masih mencoba fokus, mencondongkan tubuh terlalu jauh dan hampir menjatuhkan tumpukan buku CSS Koko. Mbak Tita terus mengetuk tablet matinya, sesekali bergumam, "Mencatat... anomali... korelasi..."

"Produk referensi?" tanya Koko bingung. "Maksud Anda Oreo?"

"Istilah teknisnya adalah *Biskuit Lapis Ganda dengan Isian Krim Vanila, Kode Produk OR-303X*," koreksi Ibu Ratna dengan nada sedikit jengkel. "Dan ya, kami mendeteksi fluktuasi signifikan dari standar desain yang telah disetujui secara universal. Fluktuasi yang, tampaknya, berasal dari... *kode Anda*." Dia mengucapkan kata terakhir itu seolah-olah itu adalah jenis jamur berbahaya.

"Tapi... bagaimana mungkin?" tanya Koko. "Itu hanya CSS. Untuk situs web kaus kaki!"

Ibu Ratna menghela napas panjang, suara yang terdengar seperti server yang sedang melakukan defragmentasi. "Anak muda, CSS bukan 'hanya CSS'. Cascading Style Sheets adalah bahasa fundamental yang mendasari struktur estetika dari banyak aspek realitas yang teramati. Tentu saja," tambahnya cepat, "implementasinya pada objek fisik diatur oleh Protokol Lapisan Fisik Estetika (PLFE) yang sangat ketat, dikelola oleh BSEU. Biasanya, efeknya bersifat sub-atomik, menjaga agar kursi tidak tiba-tiba berubah warna menjadi ungu neon atau kucing Anda tidak mulai menampilkan `box-shadow`."

Koko merasa otaknya mencoba melakukan `reboot` paksa. "Jadi... maksud Ibu, CSS... mengatur segalanya?"

"Dalam batas-batas tertentu dan dengan izin yang sesuai, ya," kata Ibu Ratna. "Masalahnya adalah, Anda tampaknya telah, secara tidak sengaja, memicu *fallback* ke API Biskuit Universal warisan yang tidak terdokumentasi melalui penggunaan properti CSS tertentu pada *host* yang tidak stabil."

"Host yang tidak stabil?"

Ibu Ratna menatap tajam ke arah Bugsy, yang baru saja mengintip dari bawah sofa sebelum cepat-cepat kembali bersembunyi. "Kami menduga adanya interferensi bio-digital lokal. Atau mungkin..." Matanya menyipit ke arah sudut meja Koko, di mana sebuah mug kopi kosong tergeletak miring di dekat tumpukan kabel kusut. "...kontaminasi residu kafein pada antarmuka transmisi data Anda."

Ini semakin aneh. Koko tidak tahu harus percaya apa. Tapi kemudian, Ibu Ratna mengeluarkan sebuah alat dari tasnya. Alat itu tampak seperti campuran antara jangka sorong digital, *color picker* Photoshop fisik, dan pengocok telur. Dia mendekati toples Oreo.

"Pak Bejo, siapkan *validator*."
"Siap, Bu!" Pak Bejo mengeluarkan alat yang tampak seperti remot TV tahun 80-an dengan antena bengkok, dan mulai mengarahkannya ke Oreo dengan mata menyipit (karena kacamatanya masih terbalik).
"Mbak Tita, catat deviasinya."
"Siap, Bu!" Mbak Tita mengetuk tablet matinya lebih keras. "Mencatat... deviasi... signifikan..."

Ibu Ratna dengan hati-hati mengambil salah satu Oreo (yang untungnya sudah berhenti berputar). Dia mengukurnya dengan alat anehnya, menempelkan ujungnya ke krim, lalu mengarahkannya ke ukiran biskuit. Alat itu mengeluarkan serangkaian bunyi bip dan blip yang terdengar tidak menyenangkan.

"Deviasi `border-radius` 3.7 piksel dari standar," lapor Ibu Ratna. "Kontaminasi warna `#F8F8F8` pada isian krim, seharusnya `#FFFFFF`. `Font-weight` ukiran terdeteksi pada 550, standar adalah 400. Ini jelas pelanggaran Pasal 17 Ayat 3b tentang Integritas Estetika Kue Kering."

Koko ingin tertawa, tapi rasa takut yang dingin mulai merayapinya. Orang-orang ini serius. Dan mereka punya alat pengukur `font-weight` Oreo.

## Plugin Pelanggar dan Kecoak Peretas

"Bagaimana Anda bisa melakukan ini?" tanya Ibu Ratna, nadanya setajam sudut `border-radius: 0;`. "Apakah Anda menggunakan *framework* ilegal? *Preprocessor* yang tidak disetujui? Atau... jangan bilang Anda menginstal 'Cookie Styler'?"

Mata Koko melebar. "Cookie Styler?" Dia samar-samar ingat pernah menginstal plugin browser dengan nama itu bertahun-tahun yang lalu. Katanya bisa membantu mengelola *cookie* situs web, tapi antarmukanya membingungkan dan dia segera melupakannya. Dia tidak pernah mengira itu ada hubungannya dengan... *biskuit sungguhan*. "Saya... saya rasa saya pernah menginstalnya dulu. Tapi saya tidak pernah menggunakannya!"

"Aha!" seru Ibu Ratna. "Itu dia! 'Cookie Styler'! Proyek sampingan ilegal dari Dr. Bramantyo Wibisono, mantan kepala Divisi Desain Konfeksioneri kami. Dia seorang idealis radikal yang percaya pada 'demokratisasi estetika biskuit'. Dia menanamkan *backdoor* ke PLFE ke dalam plugin browser yang tampaknya tidak berbahaya itu. Kami pikir kami sudah menghapus semua salinannya!"

Pak Bejo tersandung kabel lampu dan hampir jatuh. "Dr. Bramantyo! Si pengkhianat `padding`!"

Mbak Tita mengetuk tabletnya dengan lebih panik. "Mencatat... Dr. Bramantyo... `backdoor`... pelanggaran berat..." (Layarnya masih mati).

Jadi, bukan kopi tumpah atau hantu desainer. Itu adalah plugin browser yang terlupakan, sebuah karya sabotase birokrasi-estetika yang aneh. Misteri itu mulai terkuak, lapis demi lapis, seperti membuka Oreo itu sendiri.

"Kami harus menonaktifkan plugin itu segera dan mereset semua produk referensi yang terpengaruh ke spesifikasi pabrik," kata Ibu Ratna tegas. Dia memberi isyarat kepada Pak Bejo. "Siapkan *Nullifier* CSS Global."

Pak Bejo merogoh tasnya dan mengeluarkan sebuah perangkat yang tampak seperti pistol mainan murahan yang dicat perak dengan banyak tombol dan lampu berkedip. Dia mengarahkannya ke laptop Koko.

"Tunggu!" seru Koko. Aneh kedengarannya, dia merasa sedikit terikat pada Oreo-oreo berbentuk anehnya. Itu adalah ciptaannya, semacam seni CSS yang tidak disengaja. "Tidak bisakah kita... berkompromi? Mungkin beberapa `!important` di tempat yang tepat?"

"Tidak ada kompromi dalam hal standar!" bentak Ibu Ratna. "Estetika universal tidak dapat dinegosiasikan!"

Saat Pak Bejo hendak menekan tombol pada *Nullifier*, sesuatu yang kecil dan cepat melesat dari bawah sofa. Bugsy si kecoak, dengan kilau metalik yang lebih terang dari sebelumnya, melompat ke meja, berlari melintasi keyboard Koko (mengetikkan serangkaian karakter acak yang secara kebetulan menutup beberapa tab browser penting), dan melompat ke tangan Pak Bejo, tepat ke arah *Nullifier*.

Terjadi sengatan listrik kecil, percikan api, dan bau ozon yang samar. *Nullifier* itu berkedip liar lalu mati. Pak Bejo menjatuhkannya sambil berteriak kaget.

"Bugsy!" teriak Koko.

Bugsy mendarat di lantai, berputar sejenak, lalu berlari ke arah tablet Mbak Tita. Dengan kelincahan yang mengejutkan untuk seekor serangga (atau mungkin perangkat keras mini?), Bugsy berhasil mencolokkan salah satu antenanya ke port USB tablet itu. Layar tablet Mbak Tita tiba-tiba menyala, menampilkan bukan antarmuka pencatatan, tetapi serangkaian kode hijau yang mengalir cepat, mirip dengan adegan peretasan di film-film.

"Dia... dia meretas tablet saya!" seru Mbak Tita tak percaya. "Tapi... baterainya habis sejak kemarin!"

Ibu Ratna tampak murka. "Tangkap serangga perusak properti pemerintah itu!"

## Klimaks CSS di Apartemen Sempit

Apa yang terjadi selanjutnya adalah kekacauan balet yang absurd di ruang tamu Koko yang sempit. Ibu Ratna, Pak Bejo (yang sekarang mencoba melihat tanpa kacamatanya, membuatnya lebih berbahaya), dan Mbak Tita (yang mencoba merebut kembali tabletnya dari kecoak peretas) mengejar Bugsy yang gesit.

Koko, dalam momen inspirasi panik, melompat kembali ke komputernya. Jika CSS bisa mengubah Oreo, mungkin... mungkin bisa melakukan hal lain? Dia mulai mengetik dengan panik.

`body { filter: sepia(100%); }`

Seluruh apartemen tiba-tiba terlihat seperti foto lama berwarna coklat kekuningan, termasuk para agen BSEU yang tampak bingung.

"Apa yang kau lakukan?" tuntut Ibu Ratna, suaranya sedikit terdistorsi oleh filter dadakan itu.

Koko mencoba lagi. `uniform.grey { transition: background-color 0.5s ease; background-color: hotpink !important; }`

Seragam abu-abu kaku Ibu Ratna, Pak Bejo, dan Mbak Tita langsung berubah menjadi warna pink cerah yang menyolok. Pak Bejo menjerit kecil.

"Hentikan penyalahgunaan `!important` ini!" raung Ibu Ratna, wajahnya memerah (meskipun sulit dilihat di bawah filter sepia dan seragam pink). Dia mencoba meraih Koko, tetapi Bugsy, yang entah bagaimana berhasil mengunggah semacam virus logika ke tablet Mbak Tita, membuatnya mengeluarkan suara klakson kapal feri yang memekakkan telinga secara berulang-ulang.

Pak Bejo tersandung karpet (yang sekarang tampak seperti gurun pasir mini karena filter sepia) dan menabrak rak buku, menjatuhkan setumpuk majalah desain web lama. Mbak Tita berusaha membungkam tabletnya sambil mengelak dari Bugsy.

Koko, merasa sedikit berkuasa (dan sangat bingung), mencoba properti terakhir. Dia menargetkan elemen yang mewakili pintu apartemennya (secara konseptual, tentu saja).

`#apartmentDoor { transform: translateX(500%); opacity: 0; pointer-events: none; }`

Tidak ada yang terjadi pada pintu fisik. Tapi Ibu Ratna, Pak Bejo, dan Mbak Tita tiba-tiba tersandung ke belakang seolah-olah didorong oleh kekuatan tak terlihat, melewati ambang pintu (yang secara metaforis telah bergeser dan menghilang bagi mereka), dan jatuh bertumpukan di lorong luar apartemen.

Koko dengan cepat membanting pintu (yang asli, yang fisik) dan menguncinya. Dia bersandar di pintu, terengah-engah, jantungnya berdebar kencang. Di luar, terdengar suara Ibu Ratna berteriak tentang "pelanggaran `z-index`" dan ancaman audit estetika seumur hidup.

Di dalam apartemen, Bugsy berhasil mencabut antenanya dari tablet (yang sekarang menampilkan layar biru kematian klasik). Kecoak itu mendekati plugin "Cookie Styler" yang terjatuh dari saku Pak Bejo saat kekacauan tadi. Dengan bunyi *kcrunch* kecil yang memuakkan, Bugsy mulai mengunyah perangkat itu.

"Bugsy, jangan!" teriak Koko, tapi terlambat. Plugin itu tinggal remah-remah plastik dan sirkuit.

Koko melihat ke toples Oreo. Semua biskuit di dalamnya tampak normal kembali. Bulat sempurna, hitam dan putih, tanpa ukiran aneh atau warna tak terduga. Semuanya kembali seperti semula.

Atau mungkin tidak? Koko melihat notifikasi kecil muncul di sudut layar komputernya. "Pembaruan tersedia untuk 'Cookie Styler Pro Max - Edisi Perlawanan'." Dan di sudut ruangan, Bugsy si kecoak bersendawa kecil, mengeluarkan kepulan asap tipis yang berbau seperti ozon dan... vanila?

Narator, sambil membersihkan remah-remah metaforis dari catatannya, hanya bisa mengangkat bahu. Mungkin ini akhir dari kegilaan Oreo-CSS Koko. Atau mungkin, ini hanyalah awal dari `beta testing` untuk era baru desain biskuit yang radikal. Siapa tahu? Yang jelas, Koko mungkin perlu membeli keyboard baru. Dan mungkin stok Oreo yang lebih banyak.

---
**Illustration:** "An absurdly serious-looking middle-aged woman in a stiff grey suit (Ibu Ratna Sungsang) is meticulously measuring an Oreo cookie with a bizarre, overly complicated tool that looks like a mix between digital calipers, a kitchen whisk, and a retro sci-fi scanner. She's in a messy apartment living room. Next to her, a confused young man (Koko Pringgandani) watches in bewildered panic. On the table, a half-eaten bag of Oreos shows cookies in impossible geometric shapes (triangle, star, dodecahedron). In the background, a nervous man with upside-down glasses (Pak Bejo) fumbles with a device resembling an old TV remote, and a young woman (Mbak Tita) frantically taps on a dead tablet screen. A strange-looking cockroach with a metallic sheen (Bugsy) peeks out from under the sofa. The overall style should be humorous, slightly surreal, reminiscent of bureaucratic absurdity meets everyday life."