# Kode Oranye Kekacauan Hotel

## Pagi yang Menjanjikan Pepaya

Barnaby Button terbangun dengan satu misi mulia di pagi hari Selasa yang cerah itu: menyantap sepiring pepaya segar. Bukan sembarang pepaya, tentu saja, tapi pepaya yang dijanjikan oleh brosur mengkilap Hotel Pixelated Palm sebagai "pengalaman buah tropis yang direkayasa secara algoritmik untuk kesegaran optimal." Barnaby, seorang pria yang antusiasmenya terhadap buah sering kali melebihi pemahamannya tentang teknologi modern, merasa ini adalah puncak peradaban.

Hotel Pixelated Palm bukanlah tempat menginap biasa. Dindingnya tidak dicat, melainkan dilapisi layar e-ink yang menampilkan pola berbeda setiap jam (saat ini sedang motif "bata ekspos digital"). Setiap fungsi kamar, mulai dari suhu hingga tingkat kelegitan kasur, dikendalikan melalui tablet yang tertanam di samping tempat tidur, sebuah perangkat yang tampak lebih rumit daripada panel kontrol pembangkit listrik tenaga nuklir skala kecil.

Dengan tekad membara seorang ksatria mencari cawan suci pepaya, Barnaby menavigasi antarmuka tablet. Menu sarapan muncul dengan animasi tiga dimensi yang agak berlebihan. Dia menemukan kategori "Buah Segar Sinergis" dan mengetuknya. Muncul gambar pepaya digital yang berputar perlahan. Di bawahnya ada tombol besar bertuliskan "Pesan Kenikmatan Pepaya Sekarang!". Tombol itu tampak menggoda, berdenyut lembut dengan warna jingga pepaya matang. Barnaby menekannya dengan penuh harap.

## Ketika CSS Memutuskan untuk Berpesta

Apa yang terjadi selanjutnya bukanlah kedatangan troli sarapan yang sunyi. Sebaliknya, lampu kamar Barnaby mulai berkedip-kedip dalam pola disko yang panik. Dari speaker tersembunyi, alih-alih musik menenangkan, terdengar dentuman musik polka Swedia yang menggelegar. Pintu kamar mandi terbuka dan tertutup sendiri dengan ritme yang mengganggu.

"Hmm," gumam Barnaby, "Mungkin ini bagian dari 'pengalaman imersif' yang mereka sebutkan."

Namun, ketika tirai jendela mulai naik turun seperti sedang melakukan senam aerobik dan tablet di tangannya menampilkan pesan "ERROR 418: I'm a Teapot (Tapi Sedang Ingin Menjadi Mesin Pepaya)", Barnaby mulai curiga ada sesuatu yang tidak beres.

Getaran aneh terasa dari lantai. Dia mengintip keluar jendela dan matanya terbelalak. Di jalan depan hotel, sebuah truk kontainer besar berwarna oranye terang sedang menurunkan muatan. Bukan satu, tapi puluhan, mungkin ratusan, peti berisi pepaya. Pepaya dalam jumlah yang cukup untuk memberi makan seluruh resimen tentara yang sangat menyukai buah tersebut.

## Manajemen Krisis dan Misteri Properti 'Overflow'

Telepon di kamar berdering nyaring, nadanya sama persis dengan musik polka yang masih menghentak. Di ujung sana terdengar suara Clarissa Clippath, manajer hotel, yang berusaha keras terdengar tenang meskipun ada nada panik yang jelas dalam vokalnya.

"Selamat pagi, Bapak Button! Kami mendeteksi adanya... uh... aktivitas pemesanan yang sangat antusias dari kamar Anda. Apakah ada yang bisa kami bantu?" Suaranya sedikit bergetar, mungkin karena dentuman polka atau karena melihat gunung pepaya di lobi.

"Saya hanya pesan satu porsi pepaya," kata Barnaby, sedikit defensif. "Tablet Anda ini pasti agak terlalu bersemangat."

"Ah, tentu, 'semangat'. Istilah yang bagus," jawab Clarissa. "Sistem kami terkadang memiliki... inisiatif berlebih. Mungkin ada sedikit gangguan pada *cascade* datanya pagi ini. Tidak perlu khawatir, teknisi virtual kami sedang menanganinya." Teknisi virtual, sejauh yang Barnaby tahu, adalah program komputer yang cenderung mengirimkan email otomatis berisi saran untuk me-restart perangkat.

Sementara Clarissa mencoba menenangkan Barnaby dengan jargon teknologi yang tidak meyakinkan, seorang petugas hotel bernama Budi, yang memiliki ekspresi pasrah permanen di wajahnya, mengetuk pintu. Dia membawa bukan pepaya, melainkan sebuah alat pemadam api kecil. "Instruksi dari sistem, Pak," katanya datar. "Untuk berjaga-jaga kalau pepayanya... terlalu matang."

Frustrasi, Barnaby kembali menatap tablet. Dia tidak sengaja menggesek layar dengan cara yang aneh, dan tiba-tiba, alih-alih antarmuka pemesanan, yang muncul adalah baris-baris kode berwarna-warni. Sebagian besar tampak seperti omong kosong digital baginya, tetapi satu baris menarik perhatiannya, sebuah komentar dalam kode CSS:

```css
/* Tombol Pepaya Spesial - Jangan sentuh properti z-index ini! 
   Sangat penting agar tombol ini tetap di atas lapisan 'Mode Pesta Darurat Seluruh Hotel'. 
   Serius, jangan. Kecuali kamu suka polka dan pepaya dalam jumlah absurd. - K.K. */
```

"K.K.?" gumam Barnaby. "Kedengarannya seperti inisial seseorang yang punya selera humor aneh dan akses ke sistem hotel."

## Dalang di Balik Layar (dan Pantai)

Clarissa, setelah gagal menghubungi "teknisi virtual" (yang ternyata sedang melakukan pembaruan firmware terjadwal dan tidak dapat diganggu), akhirnya berhasil melacak Kevin Kern, programmer freelance eksentrik yang membangun seluruh sistem hotel ini dua tahun lalu. Kevin menjawab panggilan video dari tempat yang tampak seperti pantai tropis, lengkap dengan kacamata hitam dan minuman kelapa.

"Oh, tombol pepaya itu?" kata Kevin sambil tertawa kecil, tampak sama sekali tidak terganggu oleh kekacauan yang ditimbulkannya. "Itu semacam *easter egg* kecil yang saya buat. Iseng saja. Saya pikir lucu kalau ada fungsi tersembunyi di bawah tombol yang paling tidak berbahaya."

"Lucu?!" pekik Clarissa, citra profesionalnya mulai retak. "Hotel ini hampir tenggelam dalam lautan pepaya dan musik polka!"

"Ah, iya, soal itu," kata Kevin, menggaruk dagunya yang tidak gatal. "Seharusnya properti `overflow: hidden;` pada div induknya mencegah elemen di bawahnya aktif. Tapi sepertinya saya salah ketik jadi `overflow: Hindenburg;`. Kesalahan ketik klasik. Itu menjelaskan ledakan... eh, maksud saya, antusiasme pepaya itu." Dia terdengar lebih geli daripada menyesal.

"Dan polka?" tanya Barnaby dari belakang bahu Clarissa, masih memegang alat pemadam api untuk berjaga-jaga.

"Oh, itu? Saya hanya penggemar berat polka Swedia," jawab Kevin santai. "Saya pikir semua orang juga begitu."

Kevin, dengan enggan, mengirimkan sebaris kode CSS perbaikan melalui pesan instan. Budi, yang ternyata diam-diam cukup mahir dalam inspeksi elemen web (hobi sampingannya), berhasil menyuntikkan kode itu ke sistem melalui tablet Barnaby. Seketika, musik polka berhenti. Lampu berhenti berkedip. Tirai jendela kembali tenang. Truk pepaya terakhir di luar hotel, seolah mendapat isyarat, perlahan melaju pergi.

Keheningan yang canggung menyelimuti lobi yang kini beraroma samar pepaya. Clarissa merapikan rambutnya, berusaha mengembalikan wibawanya. Barnaby menatap tumpukan pepaya yang tersisa dengan tatapan kosong.

Budi mendekati Barnaby, membawa piring kecil. Di atasnya, tertata rapi beberapa potong pepaya segar. "Sarapan Anda, Pak," katanya dengan ekspresi wajah yang sama datarnya.

Barnaby menatap pepaya itu, lalu ke tablet, lalu ke sisa-sisa kekacauan. Dia menghela napas. Entah kenapa, nafsu makannya terhadap buah tropis yang direkayasa secara algoritmik itu tiba-tiba lenyap. Mungkin dia akan pesan roti panggang saja besok. Yang tanpa CSS.

---
**Illustration:** "A man in pajamas (Barnaby) stands bewildered in a chaotic, ultra-modern hotel lobby filled knee-deep with papayas. Disco lights flash erratically. A stressed hotel manager (Clarissa) talks into a phone while gesturing wildly. A calm hotel employee (Budi) offers the man a small plate with a single slice of papaya. On a large screen behind them, a video call shows a relaxed man in sunglasses (Kevin) on a tropical beach, shrugging nonchalantly. The style should be cartoonish and absurdly detailed."