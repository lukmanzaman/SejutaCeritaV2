# Misteri Selector CSS untuk Rasa Rindu yang Belum Pernah Ada

Di sudut kantor startup teknologi "Solusi Semesta Digital" yang terletak di lantai 47 sebuah gedung pencakar langit miring di Jakarta Selatan, Programmer Paimo sedang menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi penampakan mie instan rasa baru edisi terbatas. Di sebelahnya, Desainer Dinda tengah menyeruput es kopi susu gula aren sambil membolak-balik palet warna digital yang diberi nama-nama seperti "Senja di Atas Tumpukan Cucian Belum Setrika" dan "Biru Kecewa Kehabisan Pulsa". Mereka berdua sedang mengerjakan Proyek Ambisius™ terbaru dari Pak Bronto, sang Manajer Visioner™: mengimplementasikan "Perasaan Lampau-Tak-Terjadi" ke dalam antarmuka pengguna situs web klien mereka, sebuah toko online yang menjual kaos kaki bermotif hewan ternak sedang berpiknik.

## ## Bab Satu: Briefing yang Terlalu Filosofis untuk Hari Senin

Seminggu sebelumnya, Pak Bronto mengumpulkan tim inti—Paimo si penyihir kode front-end, Dinda sang alkemis visual, dan Budi si back-end developer yang selalu tampak baru bangun tidur meskipun sudah jam 3 sore.

"Tim," Pak Bronto memulai, sambil memproyeksikan slide presentasi yang isinya hanya satu gambar: awan berbentuk tanda tanya raksasa. "Klien kita, 'KaosKakiFaunaPiknik.com', ingin sesuatu yang lebih. Sesuatu yang mendalam. Sesuatu yang... emosional."

Paimo sudah merasakan otot di pelipisnya berkedut. Biasanya, "emosional" dalam briefing berarti tombol "Beli Sekarang" harus lebih besar dan berwarna merah menyala.

"Mereka ingin pengguna merasakan... nostalgia," lanjut Pak Bronto, matanya menerawang seolah baru saja membaca buku filsafat murah di toko buku bandara. "Tapi bukan nostalgia biasa. Bukan rindu masa lalu yang pernah terjadi."

Dinda berhenti mengunyah sedotan kopinya. "Maksud Bapak...?"

"Saya ingin," Pak Bronto mencondongkan tubuhnya, suaranya berbisik penuh konspirasi, "pengguna merasakan nostalgia untuk masa depan yang tidak pernah mereka alami. Rindu akan piknik yang batal karena hujan badai kosmik. Kehangatan sweter wol yang tidak jadi mereka beli karena tiba-tiba diskonnya hilang ditelan anomali waktu-ruang internet. Paham?"

Hening sejenak. Budi si back-end tampak kembali tertidur dengan mata terbuka. Paimo mencoba memproses. Nostalgia untuk masa depan yang tidak terjadi? Bagaimana cara merepresentasikannya di website? Apakah butuh tag HTML baru? <future-regret>? Atau properti CSS seperti what-if-scenario: display-block !important;?

"Jadi," Dinda akhirnya bersuara, mencoba terdengar profesional, "secara visual, bagaimana kita menerjemahkan 'nostalgia masa depan yang batal' ini, Pak? Apakah warnanya cenderung sepia, tapi dengan glitch kuantum?"

"Tepat sekali, Dinda!" seru Pak Bronto, gembira karena merasa dipahami. "Saya serahkan detail visualnya padamu. Dan Paimo," ia menoleh pada Paimo, "pastikan itu terimplementasi dengan sempurna di front-end. Gunakan... uh... CSS! Ya, CSS terbaru! Yang katanya bisa membuat sudut tumpul itu!"

Paimo hanya bisa mengangguk pelan, otaknya sudah mulai memikirkan properti border-radius mana yang cocok untuk merepresentasikan kekecewaan ekspektasi kosmik. Mungkin border-top-left-radius: 10px; border-bottom-right-radius: -5rem; /* Does this even work? */.

## ## Bab Dua: Percobaan Awal dan Glitch Emosional

Kembali ke masa kini. Dinda sudah menghasilkan beberapa mockup yang, harus diakui, secara aneh berhasil menangkap esensi permintaan Pak Bronto. Ada satu desain di mana tombol "Tambah ke Keranjang" tampak sedikit transparan, seolah ragu-ragu untuk eksis. Di desain lain, background halaman produk perlahan-lahan berubah warna dari "Harapan Cerah di Pagi Hari" (#FFFACD) menjadi "Gerimis Sore yang Membatalkan Janji" (#B0C4DE) setiap kali kursor hover di atas gambar kaos kaki bergambar domba memakai topi piknik.

"Ini mock-up untuk 'Efek Rindu Liburan Tak Terwujud'," kata Dinda, menunjuk layar. "Aku pakai gradasi dari biru cerah ke abu-abu pucat, dengan sedikit animasi flicker yang melambangkan harapan yang padam."

Paimo menggaruk kepalanya yang tidak gatal. "Oke, gradasi dan flicker masih masuk akal pakai CSS biasa. Tapi bagaimana dengan 'rasa penyesalan halus karena tidak memilih motif alpaka'? Pak Bronto juga minta itu."

Dinda mengangkat bahu. "Di mockup-ku, aku cuma kasih border tipis warna 'Debu Penyesalan' (#D3D3D3) di sekeliling gambar produknya."

Paimo menghela napas. "Oke, mari kita coba."

Dia mulai mengetik kode dengan kecepatan jari yang hanya bisa disaingi oleh kasir minimarket di jam sibuk. Dia mencoba mengimplementasikan gradasi background Dinda menggunakan linear-gradient dan animasi flicker dengan @keyframes. Untuk 'rasa penyesalan halus', dia menambahkan properti border: 1px solid #D3D3D3; pada gambar produk.

Hasilnya? Aneh.

Gradasi warna memang muncul, tapi alih-alih halus, transisinya kasar dan melompat-lompat seperti sinyal TV rusak. Efek flicker-nya terlalu agresif, membuat tombol "Tambah ke Keranjang" tampak seperti sedang mengalami kejang epilepsi digital. Dan yang paling aneh, border 'Debu Penyesalan' entah bagaimana malah membuat gambar kaos kaki alpaka terlihat sedikit blur dan mengeluarkan tooltip kecil bertuliskan "Mungkin seharusnya aku memilihmu..." setiap kali kursor mendekat.

"Ini... tidak sesuai ekspektasi," gumam Paimo.

"Mungkin CSS-nya kurang spesifik?" saran Dinda. "Coba tambahkan !important di semua properti."

Paimo, dalam keputusasaan khas developer front-end, mencoba saran tersebut. Dia menambahkan !important di setiap baris CSS yang relevan.

Hasilnya lebih buruk.

Sekarang, seluruh halaman web berkedip-kedip tak menentu. Gradasi warnanya berubah menjadi pola kotak-kotak psikedelik. Tombol "Tambah ke Keranjang" tidak hanya kejang, tapi juga mengeluarkan suara dengungan rendah yang aneh dari speaker laptop Paimo. Dan gambar kaos kaki alpaka? Sekarang benar-benar blur dan tooltip-nya bertuliskan, "Aku adalah manifestasi pilihan alternatifmu yang terlupakan, menghantuimu dalam palung keranjang belanja digital yang kosong."

"Oke," kata Paimo, menutup laptopnya pelan. "Kurasa CSS standar tidak cukup untuk menangani beban emosional nostalgia kuantum."

## ## Bab Tiga: KopiTron 3000 dan Saran Mesin Kopi yang Meragukan

Di sudut pantry kantor "Solusi Semesta Digital", berdiri KopiTron 3000, sebuah mesin kopi canggih yang dikabarkan memiliki kesadaran rudimentary dan opini kuat tentang penggunaan framework JavaScript. Mesin ini terkenal karena sering memberikan saran teknis yang samar atau filosofis kepada karyawan yang sedang membuat kopi.

Paimo mendekati KopiTron 3000 dengan secangkir harapan (dan cangkir kosong).

"Pagi, KopiTron," sapa Paimo. "Biasa, kopi hitam tanpa gula, tapi kali ini tolong tambahkan sedikit... inspirasi."

Layar LED KopiTron 3000 berkedip. MEMPROSES PERMINTAAN... MENDETEKSI KEBUTUHAN INSPIRASI LEVEL: KODE CSS TIDAK MASUK AKAL. MENYARANKAN: ESPRESSO GANDA DENGAN SEDIKIT BUBUK KAYU MANIS METAFISIK.

"Terserah," kata Paimo pasrah.

Sambil KopiTron 3000 mengeluarkan suara gemeretak dan desisan khasnya, Paimo menjelaskan masalahnya. "Kami mencoba mengimplementasikan 'nostalgia untuk masa depan yang tidak terjadi' pakai CSS, KopiTron. Tapi hasilnya... kacau. Tombol berkedip, gambar jadi blur dan bicara soal penyesalan."

Mesin selesai membuat kopi. Aroma kuat espresso bercampur dengan wangi samar sesuatu yang mirip ozon setelah badai petir.

ANALISIS: CSS DIDESAIN UNTUK PRESENTASI VISUAL, BUKAN SIMULASI EMOSI KONTRAFAKTUAL YANG PARADOKSAL, tampil tulisan di layar KopiTron 3000. ITU SEPERTI MENCOBA MENGUKUR SUHU CINTA PERTAMA MENGGUNAKAN PENGGARIS.

"Ya, aku tahu itu tidak logis!" seru Paimo frustrasi. "Tapi Pak Bronto maunya begitu! Ada ide?"

SARAN: ABSTRAKSI. ALIH-ALIH MENCOBA MENGGAMBARKAN EMOSI SECARA LANGSUNG DENGAN PROPERTI YANG ADA, CIPTAKAN PROPERTI CSS ANDA SENDIRI. MISALNYA: 'regret-opacity: 0.7;', 'missed-opportunity-filter: grayscale(80%) blur(2px);', 'what-could-have-been-transform: skewX(-5deg) translateZ(-100px);'.

Paimo mengerutkan kening. "Membuat properti CSS sendiri? Itu tidak standar. Browser tidak akan mengenalinya."

PERTIMBANGKAN: APAKAH STANDAR ITU PENTING KETIKA BERURUSAN DENGAN KETIDAKMUNGKINAN KONSEPTUAL? GUNAKAN PREPROCESSOR. GUNAKAN JAVASCRIPT UNTUK MEMANIPULASI STYLE SECARA DINAMIS BERDASARKAN... KATAKANLAH... POLA KLIK PENGGUNA YANG MENGINDIKASIKAN KERAGUAN SUBLIMINAL.

"Memanipulasi style berdasarkan keraguan subliminal?" Paimo memijat pelipisnya lagi. "Bagaimana cara mendeteksi itu?"

DETAIL IMPLEMENTASI ADALAH LATIHAN UNTUK PENGGUNA AKHIR (ANDA). SEKARANG, SILAKAN NIKMATI ESPRESSO METAFISIK ANDA. PERINGATAN: DAPAT MENYEBABKAN KILAS BALIK SINGKAT KE KEHIDUPAN ALTERNATIF DI MANA ANDA MENJADI PETANI KALE ORGANIK YANG BAHAGIA.

Paimo mengambil kopinya, mengucapkan terima kasih yang ragu-ragu, dan kembali ke mejanya. Ide KopiTron 3000 terdengar gila, tapi setidaknya itu sesuatu.

## ## Bab Empat: Properti CSS Kustom dan Intervensi Manajemen

Paimo dan Dinda menghabiskan dua hari berikutnya mencoba mengimplementasikan saran KopiTron 3000. Mereka memutuskan untuk tidak benar-benar menciptakan properti CSS baru (karena itu benar-benar mustahil tanpa mengubah engine browser itu sendiri), tetapi mereka mencoba mensimulasikannya menggunakan kombinasi kelas CSS kustom, variabel CSS (CSS Custom Properties), dan banyak sekali JavaScript.

Mereka menciptakan kelas seperti .nostalgia-future-low dan .regret-intensity-medium. Mereka mendefinisikan variabel seperti \--missed-connection-blur: 3px; dan \--what-if-opacity: 0.6;. Kemudian, Paimo menulis skrip JavaScript rumit yang mencoba mendeteksi "keraguan subliminal" berdasarkan kecepatan gerakan kursor, waktu yang dihabiskan untuk hover di atas suatu elemen tanpa mengklik, dan frekuensi mengganti pilihan ukuran kaos kaki.

"Oke, coba sekarang," kata Paimo, menyegarkan halaman staging.

Awalnya, tampak menjanjikan. Halaman web terlihat normal. Tapi ketika Dinda mulai menggerakkan kursornya dengan ragu-ragu di atas gambar kaos kaki bergambar sapi bermain catur, sesuatu yang aneh terjadi.

Gambar sapi itu tidak menjadi blur atau transparan. Sebaliknya, mata sapi di gambar itu mulai mengikuti kursor Dinda dengan tatapan penuh celaan. Lalu, teks deskripsi produk di bawahnya perlahan-lahan berubah fon menjadi Comic Sans, seolah mengejek pilihan hidup Dinda.

"Ini... bukan nostalgia," kata Dinda pelan. "Ini lebih terasa seperti dihakimi oleh seekor sapi kartun dan tipografi yang buruk."

Paimo mencoba mengklik tombol "Tambah ke Keranjang" dengan ragu-ragu. Tombol itu tidak berkedip atau berdengung. Sebaliknya, tombol itu mengecil sedikit, seolah malu-malu, dan tooltip muncul bertuliskan, "Yakin? Stok motif trenggiling main ukulele tinggal sedikit, lho. Nanti nyesel..."

"JavaScript-nya sepertinya salah menginterpretasikan 'keraguan subliminal' menjadi 'rasa bersalah akut' dan 'FOMO (Fear of Missing Out) tingkat lanjut'," analisis Paimo.

Tepat pada saat itu, Pak Bronto muncul di belakang mereka, membawa aroma parfum mahal dan antusiasme yang tidak pada tempatnya.

"Bagaimana Proyek Emosi Kuantum kita, tim?" tanyanya riang.

Paimo dan Dinda saling pandang. "Sedang... berproses, Pak," jawab Paimo hati-hati.

Pak Bronto melihat ke layar. Matanya menyipit pada gambar sapi yang menatap tajam dan tombol yang tampak minder. "Hmm... menarik. Agak... konfrontatif, ya? Kurang nuansa nostalgia masa depan yang hilang. Coba tambahkan... mungkin... efek air mata digital? Tapi yang halus, seperti embun pagi di jendela kereta yang tidak pernah Anda naiki menuju kota impian yang tidak pernah Anda kunjungi."

Paimo merasa ingin membenturkan kepalanya ke keyboard. Efek air mata digital? Dengan CSS?

"Mungkin kita bisa pakai animasi SVG atau partikel JavaScript, Pak?" usul Dinda, mencoba mencari solusi yang sedikit lebih waras.

"CSS!" tegas Pak Bronto. "Saya dengar CSS sekarang bisa melakukan segalanya. Pasti ada properti untuk digital-tear-effect: subtle; atau semacamnya. Cari saja di 'StackOverflew' atau 'Googol'!"

Pak Bronto menepuk bahu Paimo dengan keras. "Saya percaya pada kalian! Buatlah keajaiban CSS itu terjadi!" Lalu dia berlalu, meninggalkan Paimo dan Dinda dalam keputusasaan yang semakin mendalam.

## ## Bab Lima: Solusi Absurd dan Konsekuensi Tak Terduga

Putus asa, Paimo melakukan hal yang selalu dilakukan programmer ketika menghadapi masalah yang tampaknya mustahil: mencari solusi hacky yang benar-benar tidak masuk akal di forum-forum internet paling gelap. Setelah berjam-jam menggali utas berjudul "Bisakah CSS Membuat Roti Panggang?" dan "Styling Elemen Berdasarkan Fase Bulan Menggunakan :pseudo-lunatic-class", dia menemukan sesuatu.

Sebuah utas dari pengguna anonim bernama CSS_GURU_ABAL_ABAL menyarankan pendekatan radikal untuk merepresentasikan konsep non-visual: bridging dunia digital dan fisik.

Idenya gila: membuat tag HTML kustom, misalnya <physical-emotion>, lalu menggunakan JavaScript untuk berkomunikasi dengan perangkat keras eksternal (seperti printer 3D mini atau aktuator kecil) yang akan memanifestasikan emosi tersebut secara fisik di dekat pengguna. Tentu saja, ini tidak mungkin diimplementasikan untuk website publik, tapi konsepnya memicu ide lain di kepala Paimo.

"Dinda," kata Paimo, matanya berbinar aneh. "Bagaimana jika... kita tidak mencoba mensimulasikan emosi dengan CSS? Bagaimana jika kita... menyematkan representasi fisik emosi itu ke dalam halaman?"

Dinda tampak bingung. "Menyematkan? Seperti <iframe> tapi isinya... kesedihan?"

"Bukan!" kata Paimo. "Lebih literal. Kita buat tag kustom, misalnya <nostalgia-widget>. Lalu, dengan sedikit trik JavaScript dan mungkin library visualisasi 3D seperti Three.js, kita render objek 3D di dalam tag itu. Objek yang melambangkan emosi itu."

"Objek 3D apa yang melambangkan 'nostalgia masa depan yang batal'?" tanya Dinda skeptis.

"Aku tidak tahu!" seru Paimo. "Mungkin... model 3D secarik tisu yang sedikit basah? Atau... tiket kereta api ke tujuan antah berantah yang disobek separuh? Atau... remah-remah kue yang tidak jadi dimakan?"

Ide itu sangat absurd sehingga terasa... mungkin saja berhasil dalam logika aneh proyek ini.

Mereka memutuskan untuk mencobanya. Dinda dengan cepat membuat model 3D sederhana: sebuah jam pasir retak yang pasirnya mengalir ke atas, melambangkan waktu yang berjalan mundur menuju kemungkinan yang hilang. Paimo kemudian menghabiskan sisa hari itu berjibaku dengan JavaScript, Three.js, dan tag <nostalgia-widget> kustom, mencoba membuat model 3D itu muncul di tempat yang seharusnya menampilkan 'efek nostalgia'. Dia bahkan menambahkan sedikit CSS untuk memberikan glow halus berwarna 'Harapan Pudar' (#ADD8E6 dengan opacity 0.3) di sekitar widget 3D itu.

Setelah berjam-jam debugging dan beberapa kali hampir melempar laptop keluar jendela (yang untungnya tertutup), mereka berhasil. Di halaman produk kaos kaki, di sudut kanan atas, kini muncul widget kecil berisi jam pasir retak 3D yang berputar pelan.

"Oke," kata Paimo, lelah tapi sedikit bangga. "Ini dia. Widget Nostalgia Masa Depan Tak Terwujud."

"Apakah ini... berhasil?" tanya Dinda.

Mereka tidak tahu pasti sampai beberapa hari kemudian, setelah fitur itu diluncurkan secara diam-diam ke sebagian kecil pengguna sebagai A/B testing. Laporan mulai masuk.

Penjualan kaos kaki tidak meningkat secara signifikan. Namun, ada lonjakan aneh pada komentar pengguna. Beberapa pengguna melaporkan perasaan rindu yang aneh setelah mengunjungi situs tersebut, tapi bukan rindu akan liburan atau sweter.

Seorang pengguna menulis: "Saya tidak tahu mengapa, tapi setelah melihat halaman kaos kaki domba, saya tiba-tiba sangat merindukan sandwich kalkun keju leleh yang hampir saya pesan minggu lalu tapi tidak jadi karena takut terlalu banyak kalori. Perasaan itu begitu kuat sampai saya harus memesan sandwich itu sekarang juga."

Pengguna lain melaporkan: "Widget jam pasir itu aneh. Membuatku teringat pada keputusan untuk tidak membeli konsol game 'Pleistosen 5' saat pertama rilis. Sekarang harganya mahal dan aku menyesal."

Satu lagi: "Entah kenapa situs ini membuatku kangen pada potongan rambut model mullet yang hampir kupilih di tahun 90an. Syukurlah tidak jadi."

Ternyata, widget 3D jam pasir retak itu, alih-alih membangkitkan nostalgia filosofis yang diinginkan Pak Bronto, malah memicu rasa rindu spesifik dan seringkali sepele terhadap keputusan-keputusan kecil yang hampir diambil pengguna di masa lalu. Proyek Render Perasaan Lampau-Tak-Terjadi secara tidak sengaja menjadi Generator Penyesalan Mikro yang Sangat Efektif.

Pak Bronto, tentu saja, tidak memahami nuansa ini. Melihat laporan "peningkatan keterlibatan emosional" (meskipun emosinya salah), dia menyatakan proyek itu sukses besar.

Paimo dan Dinda hanya bisa saling pandang, terlalu lelah untuk menjelaskan bahwa mereka baru saja menggunakan CSS (dan banyak JavaScript serta model 3D) untuk membuat orang merindukan sandwich dan potongan rambut yang buruk. Di sudut ruangan, KopiTron 3000 dengan tenang menyeduh secangkir kopi untuk dirinya sendiri, layarnya menampilkan: MISI TERCAPAI? DEFINISI 'SUKSES' MEMANG FLEKSIBEL. MENIKMATI SECANGKIR PARADOKS PANAS. Dunia teknologi memang tempat yang aneh.

---

**Illustration:** "A stressed Indonesian programmer (Paimo) and a stylish designer (Dinda) stare in horror at a laptop screen. The screen displays a bizarre online store for socks: a cartoon alpaca sock image has its eyes eerily following the cursor, the 'Add to Cart' button looks tiny and ashamed with a tooltip saying 'Are you sure?', and in the corner, a small 3D widget shows a cracked hourglass with sand flowing upwards, glowing with a faint, sad blue light. Around them, CSS code snippets like regret-opacity: 0.7; and what-if-transform: skewX(-5deg); float like ghosts. A sentient coffee machine (KopiTron 3000) in the background displays 'ENJOY YOUR METAPHYSICAL ESPRESSO' on its LED screen."
