# Algoritma Kaleng Biskuit

## Pertemuan Pertama dengan Paradigma Primitif

Budi Pratama adalah pria yang hidup dalam dunia presisi. Dunianya terdiri dari kurung kurawal yang rapi, titik koma yang ditempatkan dengan cermat, dan keindahan logis dari `display: flex;`. Jika ada masalah di alam semestanya, solusinya biasanya melibatkan inspeksi elemen di peramban atau teriakan frustrasi pada properti `z-index` yang bandel. Jadi, bisa dibayangkan kebingungannya ketika, melalui serangkaian kejadian yang melibatkan wasiat paman buyut yang eksentrik dan kesalahpahaman birokrasi warisan yang monumental, ia mendapati dirinya menjadi anggota terbaru—dan mungkin satu-satunya anggota di bawah usia pensiun—dari "Klub Fotografi Pinhole Lensa Lubang Jarum Abadi".

Pertemuan pertamanya diadakan di ruang belakang sebuah toko kelontong yang berbau kapur barus dan nostalgia samar-samar. Ketua klub, seorang pria bernama Hardiman yang antusiasmenya jauh melampaui pemahamannya tentang hampir semua hal, menyambut Budi dengan jabat tangan yang terlalu bersemangat dan sebuah kaleng biskuit kosong yang telah dimodifikasi secara kasar.

"Selamat datang, Nak Budi!" seru Pak Hardiman, matanya berbinar di balik kacamata tebal. "Ini adalah... *alat rendering* pertamamu!" Ia menyerahkan kaleng itu dengan khidmat. "Ini bukan sekadar kaleng. Ini adalah portal menuju realitas alternatif visual! Sebuah *interface* analog untuk menangkap foton!"

Budi menatap kaleng itu. Ada lubang kecil yang ditusuk kasar di satu sisi dan tampak ditutup dengan selotip hitam. "Interface... analog?" gumam Budi, otaknya secara otomatis mencoba mencari padanan tag HTML-nya. `<analog-interface id="biscuit-tin-01" class="low-resolution potential-light-leak">`?

"Tentu saja!" kata Pak Hardiman. "Pikirkan lubang kecil itu, *pinhole* itu, sebagai... yah, sebagai *selector* CSS utamamu! Seperti `#main-aperture`! Ukurannya menentukan *resolusi* akhir gambarmu, atau lebih tepatnya, *kerning* antar foton!"

Budi mengerjap. *Kerning* antar foton? Apakah foton sekarang punya *font-family*?

## Debugging Dunia Nyata dengan Sintaks Semu

Minggu-minggu berikutnya adalah serangkaian sesi "pelatihan" yang membingungkan. Budi, yang terbiasa dengan *feedback loop* instan dari *hot-reloading* di *localhost*-nya, merasa frustrasi dengan proses pinhole yang lambat dan tidak pasti. Memasukkan kertas foto ke dalam kaleng di ruangan gelap (yang sebenarnya adalah lemari sapu di belakang toko kelontong), membawa kaleng itu keluar dengan hati-hati seolah membawa bom waktu, mengarahkannya ke objek ("subjek *rendering*", kata Pak Hardiman), membuka selotip penutup lubang untuk waktu yang ditentukan secara arbiter ("mengatur properti `exposure-duration`," jelas Pak Hardiman), menutupnya lagi, dan kemudian kembali ke lemari sapu untuk proses kimiawi yang berantakan.

"Ingat, Budi," Pak Hardiman pernah menasihati saat Budi mengeluh tentang hasil fotonya yang selalu terlalu gelap atau terlalu terang, "ini semua tentang *state management* cahaya! Kamu harus memikirkan *exposure* seperti properti `opacity` dalam CSS. Terlalu lama? `opacity: 1;` jadi putih total! Terlalu cepat? `opacity: 0.1;` jadi hitam pekat! Keseimbangan adalah kunci, seperti menengahkan `div` secara vertikal dan horizontal!"

Budi mencoba menjelaskan konsep *dynamic range* dan sensitivitas ISO, tapi Pak Hardiman hanya melambai-lambaikan tangannya. "Ah, itu hanya *framework* yang berbeda, Nak. Kami di sini menggunakan *vanilla pinhole*, murni, tanpa *library* atau *preprocessor*!"

Masalah lain muncul ketika Budi mencoba memotret gedung-gedung tinggi. Hasilnya selalu miring dan terdistorsi. "Itu karena kamu belum mengatur `transform: perspective()` dengan benar pada *viewport* kalengmu!" seru Pak Hardiman. "Dan pastikan *aspect-ratio*-nya terkunci, jangan sampai jadi *skewed*!"

Budi mulai curiga bahwa Pak Hardiman mempelajari fotografi dan pengembangan web dari sumber yang sama: serangkaian pamflet promosi yang sangat menyesatkan dari tahun 1998.

## Kompetisi Internal: Struktur Tersembunyi dan Properti `!important`

Klimaks keanggotaan Budi yang tidak disengaja datang dalam bentuk kompetisi internal tahunan klub. Temanya, yang diumumkan Pak Hardiman dengan penuh drama, adalah: "Menangkap Struktur `<body>` Tersembunyi dalam Kekacauan `<div>` Perkotaan".

Budi hampir menyerah. Bagaimana dia bisa menangkap struktur `<body>` kota dengan kaleng biskuit yang tampaknya memiliki *bug* kebocoran cahaya kronis dan *user interface* yang lebih buruk dari situs web pemerintah era Geocities?

Dalam keputusasaan, terinspirasi oleh omong kosong teknis Pak Hardiman yang tak henti-hentinya, Budi memutuskan untuk melakukan sesuatu yang radikal. Dia akan memperlakukan proses fotografi ini *persis* seperti men-debug CSS.

Dia mulai dengan "menginspeksi elemen" subjeknya – sebuah gang belakang yang penuh dengan tempat sampah meluap dan grafiti yang saling tumpang tindih. Dia mencatat "properti visual" utama: kekacauan (`chaos: 100%;`), bau tak sedap (`aroma: unpleasant !important;`), dan potensi tetanus (`risk-level: high;`).

Kemudian, dia mulai "menulis override CSS" versinya sendiri untuk kaleng biskuitnya. Untuk mengatasi *exposure* yang tidak konsisten, dia memutuskan untuk mencoba teknik *multiple exposures* pendek, yang dalam benaknya dia terjemahkan sebagai menerapkan *class* `.exposure-burst` berulang kali. Untuk mengatasi distorsi, dia memiringkan kalengnya dengan sengaja ke arah yang berlawanan, mencoba menerapkan `transform: skewX(-15deg) rotate(-5deg);` secara manual. Dan untuk lubang jarumnya, yang menurut Pak Hardiman adalah `#main-aperture`, Budi menusuknya sedikit lebih besar, berpikir itu setara dengan menambahkan `padding: 2px !important;` untuk membiarkan lebih banyak "konten" cahaya masuk.

Dia bahkan menempelkan catatan kecil di dalam kaleng (di ruangan gelap, tentu saja) yang bertuliskan: `/* TODO: Fix light leak issue - possibly z-index conflict with lid? */`.

## Hasil Rendering yang Tak Terduga

Hari penilaian tiba. Anggota klub lainnya memamerkan foto-foto hitam putih mereka yang kabur, yang sebagian besar menampilkan kucing tidur atau pot bunga yang sedikit tidak fokus. Pak Hardiman mengomentari masing-masing dengan terminologi CSS yang semakin aneh. "Ah, komposisi yang bagus! *Grid layout* alamiah yang kuat!" atau "Hmm, *negative space* ini butuh sedikit `margin-bottom`."

Kemudian giliran Budi. Dengan enggan, dia mengeluarkan hasil karyanya dari amplop. Itu adalah sebuah kekacauan visual. Gambar itu hampir sepenuhnya abstrak, dengan garis-garis cahaya liar melintasi kegelapan, bentuk-bentuk geometris yang terdistorsi tumpang tindih secara anarkis, dan beberapa bercak putih terang yang tampak seperti *error rendering* parah. Itu lebih mirip layar *glitch* daripada sebuah foto.

Budi bersiap menerima cemoohan atau, lebih buruk lagi, analisis CSS yang lebih membingungkan dari Pak Hardiman.

Namun, keheningan menyelimuti ruangan. Pak Hardiman mendekat, menyipitkan matanya. Anggota lain berkerumun. Setelah beberapa saat yang terasa seperti *server downtime* yang menegangkan, Pak Hardiman menarik napas dalam-dalam.

"Luar biasa," bisiknya, suaranya penuh kekaguman. "Nak Budi... kamu berhasil!"

Budi ternganga. "Berhasil... apa?"

"Kamu berhasil menangkapnya!" seru Pak Hardiman, kini berseri-seri. "Struktur `<body>` sejati di balik fasad `<div>` kota! Lihat! Garis-garis liar ini jelas representasi dari *asynchronous JavaScript calls* yang membentuk kehidupan urban! Bentuk-bentuk yang tumpang tindih ini adalah konflik *selector specificity* dalam jiwa metropolitan! Dan bercak putih itu... ah, itu adalah penggunaan properti `!important` yang berani untuk menembus kekacauan visual! Jenius! Kamu telah men-debug realitas itu sendiri!"

Budi memenangkan kompetisi. Hadiahnya adalah kaleng biskuit bekas lainnya (kali ini rasa jahe) dan jabatan kehormatan sebagai "Konsultan Teknis CSS Pinhole" klub.

Malam itu, Budi dengan sopan mengundurkan diri dari klub, mengutip "konflik penjadwalan *deployment*". Dia kembali ke apartemennya, membuka laptopnya, dan menatap kode CSS yang bersih dan logis di layarnya. Rasanya seperti pulang ke rumah setelah perjalanan jauh ke negeri yang sangat, sangat aneh di mana kaleng biskuit memiliki *selector* dan foton membutuhkan *kerning*. Dia bersumpah tidak akan pernah lagi mencoba menengahkan elemen apa pun secara vertikal menggunakan apa pun selain `align-items: center;`. Dan dia membuang semua kaleng biskuit di dapurnya, untuk berjaga-jaga.

---
**Illustration:** "A bewildered web developer in a modern office shirt holding a battered biscuit tin camera, looking utterly confused while staring at a laptop displaying complex CSS code. Next to him, an overly enthusiastic elderly man in a slightly mismatched vintage suit is pointing excitedly at the tiny pinhole on the tin can as if explaining a sophisticated web layout, with nonsensical CSS properties like `photon-kerning: auto !important;` and `reality-debug: true;` floating whimsically around them in the dusty backroom of a grocery store."