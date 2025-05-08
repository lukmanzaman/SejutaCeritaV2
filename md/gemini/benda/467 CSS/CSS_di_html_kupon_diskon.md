# Warna Yang Lenyap di Rabu Siang

## Sebuah Permulaan yang Tampak Normal, Jika Anda Mengabaikan Kaus Kaki

Budi Santoso, seorang individu yang baru-baru ini dianugerahi gelar "Frontend Developer Junior Paling Berkeringat Dingin Minggu Ini" (gelar yang ia berikan pada dirinya sendiri, tentu saja), menatap layar komputernya dengan intensitas yang biasanya hanya diperuntukkan bagi orang yang mencoba membaca tanggal kedaluwarsa pada sebungkus susu diskon di supermarket remang-remang. Hari ini adalah hari Rabu, hari yang terkenal karena posisinya yang canggung di tengah minggu, tidak cukup dekat dengan akhir pekan untuk merasa lega, tetapi cukup jauh dari Senin untuk melupakan trauma awalnya. Bagi Budi, Rabu ini memiliki potensi bencana tambahan.

Dia bekerja di "Keniscayaan Absurd", sebuah perusahaan rintisan *e-commerce* yang, sesuai namanya, menjual barang-barang yang tampaknya didesain oleh komite yang terdiri dari filsuf eksentrik, insinyur bosan, dan seekor tupai yang hiperaktif. Katalog mereka termasuk hal-hal seperti sisir untuk orang botak (dengan jaminan "mengurangi gesekan udara"), selai rasa penyesalan pagi hari, dan produk andalan mereka: kaus kaki khusus untuk kaki kiri. Mengapa hanya kiri? Pertanyaan itu sering muncul dalam rapat, dan jawabannya selalu sama: "Karena riset pasar menunjukkan potensi ceruk yang belum tergarap," yang merupakan cara korporat untuk mengatakan, "Kami tidak tahu, tapi kedengarannya pintar."

Hari ini, tim pemasaran, yang dipimpin oleh Siska—seorang wanita dengan antusiasme yang berbanding terbalik dengan pemahamannya tentang teknologi—telah meluncurkan senjata pamungkas mereka: Kupon Diskon "HEMATSAMPAIKIAMAT77". Kupon ini, sebuah mahakarya kerumitan yang tidak perlu, menawarkan diskon 99.999% untuk pembelian produk ketiga Anda (asalkan produk pertama adalah penghapus pensil rasa durian dan yang kedua adalah buku panduan merakit pesawat dari tusuk gigi), khusus pada hari Rabu, antara pukul 14:03 dan 14:04 Waktu Indonesia Bagian Absurd, dan hanya jika pengguna mengunggah foto diri memakai topi berbentuk nanas saat *checkout*.

Budi punya firasat buruk tentang ini. Firasat buruknya biasanya seakurat ramalan cuaca yang dibuat dengan melempar koin, tapi kali ini rasanya berbeda. Lebih spesifik. Lebih… berwarna CSS.

## Pukul 14:03: Kepanikan Berwarna Transparan

Tepat pukul 14:03 dan satu detik, telepon di meja Budi berdering dengan nada dering standar yang entah bagaimana terdengar seperti jeritan minta tolong. Di ujung sana adalah suara Ibu Ratna, manajer proyek yang memiliki kemampuan luar biasa untuk membuat permintaan sederhana terdengar seperti ultimatum nuklir.

"Budi! Website! Kosong!" Suara Ibu Ratna terdengar terkompresi oleh kepanikan dan kemungkinan kualitas sinyal yang buruk.

"Kosong, Bu? Maksudnya tidak ada produk?" tanya Budi, mencoba membayangkan katalog Keniscayaan Absurd yang tiba-tiba lenyap, sebuah prospek yang anehnya menenangkan.

"Bukan produknya, Budi! Tulisannya! Semua teks hilang! Layar putih! Pelanggan mengira kita bangkrut atau diculik alien! Perbaiki dalam lima menit atau… atau… akan ada rapat!" Ancaman terakhir itu diucapkan dengan nada paling mengerikan. Rapat di Keniscayaan Absurd adalah pengalaman yang bisa membuat orang mempertanyakan pilihan karirnya, makna hidupnya, dan mengapa mereka tidak memilih menjadi peternak alpaka saja.

Budi membuka *browser*-nya, mengetikkan alamat *website* dengan jari gemetar. Benar saja. Latar belakang putih bersih. Gambar produk masih ada, melayang canggung di kehampaan tanpa deskripsi atau harga. Seolah-olah seluruh kosakata Bahasa Indonesia di *website* itu memutuskan untuk mogok kerja serentak.

"CSS!" desis Budi. Pasti ada yang salah dengan *Cascading Style Sheets*, kumpulan aturan rumit yang menentukan bagaimana sebuah *website* terlihat, dan yang terkenal suka ngambek tanpa alasan jelas. Dia membuka *developer tools*, matanya memindai baris demi baris kode dengan kecepatan seorang pembaca cepat yang dikejar lebah. `color: black;`, `font-size: 14px;`, `margin: auto;`… semuanya tampak normal, membosankan, dan sama sekali tidak menjelaskan mengapa *website* itu kini menyerupai kanvas kosong seorang seniman minimalis yang terlalu bersemangat.

## Teori Konspirasi, Variabel Aneh, dan Pengakuan Mengejutkan

Pintu ruangan IT terbuka, dan masuklah Pak Joko, *backend developer* senior perusahaan itu. Pak Joko adalah tipe orang yang percaya bahwa setiap *bug* adalah bagian dari konspirasi global yang melibatkan reptilian, Illuminati, dan produsen kabel USB tipe C yang sengaja membuatnya mudah rusak. Dia membawa cangkir kopi yang isinya tampak lebih tua dari peradaban itu sendiri.

"Sudah kuduga," kata Pak Joko dengan nada penuh kemenangan. "Ini pasti serangan *Man-in-the-Middle* yang disponsori oleh kartel kaus kaki kanan internasional. Mereka tidak suka monopoli kita."

Budi mengabaikannya, matanya terpaku pada sebaris kode CSS peninggalan *developer* sebelumnya, seseorang yang dikenal hanya sebagai "Gandalf Si Kode" karena kebiasaannya meninggalkan komentar samar dan variabel magis. Di sana, di dalam `body`, tersembunyi kode aneh:

```css
body {
  --discount-visibility-factor: 1; /* Jangan tanya. Pokoknya penting. Mungkin. */
  color: rgba(0, 0, 0, var(--discount-visibility-factor));
}
```

Variabel CSS kustom? Dengan nama `--discount-visibility-factor`? Dan digunakan untuk mengatur *alpha* (transparansi) warna teks global? Ini seperti menggunakan palu godam untuk memasang paku payung. Budi merasakan keringat dinginnya kini memiliki level kegawatdaruratan yang baru.

Tepat saat itu, Siska muncul di pintu, tersenyum cerah sambil memegang cetakan kupon "HEMATSAMPAIKIAMAT77" yang sebesar nampan saji. "Bagaimana? Lancar kuponnya? Aku minta *freelancer* kemarin menambahkan sedikit 'sentuhan ajaib' biar lebih dramatis pas diskonnya aktif!"

Budi, Ibu Ratna, dan Pak Joko menoleh serempak. "Sentuhan ajaib?" tanya Ibu Ratna, nadanya berbahaya.

"Iya!" kata Siska riang. "Aku bilang ke dia, 'Tolong dong, pas kuponnya valid, bikin tulisannya jadi… kayak… agak nggak kelihatan gitu? Biar orang fokus ke harganya yang murah banget!' Keren kan?"

Keheningan melanda ruangan. Bahkan Pak Joko kehabisan teori konspirasi sejenak.

"Agak… nggak kelihatan?" ulang Budi pelan, otaknya mulai menghubungkan titik-titik yang seharusnya tidak pernah ada. Kupon diskon… variabel CSS aneh bernama `--discount-visibility-factor`… permintaan Siska yang ambigu… *freelancer* yang mungkin menafsirkan "agak nggak kelihatan" sebagai `opacity: 0` atau sesuatu yang sama destruktifnya, yang entah bagaimana dipicu oleh *backend* saat kupon divalidasi dan berinteraksi dengan variabel `--discount-visibility-factor`.

"Siska," kata Ibu Ratna dengan suara tenang yang menakutkan, "Tolong jelaskan *bagaimana* backend memicu… 'sentuhan ajaib' ini."

Siska mengangkat bahu. "Oh, *freelancer* bilang dia cuma nyambungin ke *logic* kupon. Katanya kalau kupon oke, dia kirim sinyal 'bikin-tak-terlihat' ke CSS. Gampang kok katanya."

Gampang. Kata itu menggema di kepala Budi seperti lonceng kiamat.

## Ketika Tak Terlihat Menjadi Terlalu Terlihat

"Budi! Perbaiki SEKARANG!" bentak Ibu Ratna, menunjuk jam dinding seolah itu adalah bom waktu.

Panik, Budi kembali ke kode CSS. Variabel `--discount-visibility-factor` itu biang keroknya. Mungkin jika diubah nilainya… otaknya bekerja cepat, terlalu cepat. Dia harus mengembalikannya ke nilai normal. Normal itu `1`. Tapi tadi sudah `1` dan tidak bekerja saat kupon aktif. Mungkin harus `0`? Atau…

Dalam kepanikannya, jari Budi tergelincir. Alih-alih mengetik `1` atau `0`, dia tidak sengaja mengetik `-1`. Dia menekan Enter.

Seketika, layar monitornya meledak dalam kerusuhan warna. Teks yang tadinya hilang kini muncul kembali, tetapi tidak dengan warna hitam yang sopan. Oh, tidak. Teks itu kini berpendar dengan warna neon ungu menyala yang menusuk mata, berdenyut-denyut seperti jantung diskotik yang overdosis kafein. Setiap huruf tampak berteriak, "LIHAT AKU! AKU ADA DAN AKU SANGAT UNGU!"

"Apa yang terjadi?!" pekik Ibu Ratna.

Website Keniscayaan Absurd kini terlihat seperti hasil persilangan antara papan reklame Las Vegas dan mimpi buruk seorang desainer grafis. Namun, anehnya… telepon berhenti berdering. Laporan *error* berhenti masuk. Sebaliknya, notifikasi penjualan mulai bermunculan. Satu, dua, sepuluh, dua puluh…

Di *channel* Slack perusahaan, pesan dari tim layanan pelanggan mulai masuk: "Pelanggan suka tampilan barunya!", "Katanya 'unik' dan 'futuristik'!", "Penjualan kaus kaki kiri meroket 300%!"

Siska tersenyum lebar. "Sudah kubilang kan? Sentuhan ajaib! Ini pasti bagian dari rencana brilian *freelancer* itu! Aku akan klaim ini sebagai *viral marketing campaign*!"

Pak Joko manggut-manggut. "Jelas ini ulah *hacker* topi putih. Mereka mencoba memperingatkan kita tentang kartel kaus kaki kanan dengan cara yang… artistik."

Budi hanya bisa menatap layar neon ungu itu, bingung, lelah, dan sangat ingin berganti karir menjadi peternak alpaka. Dia diam-diam menambahkan komentar baru di bawah variabel CSS laknat itu:

```css
/* --discount-visibility-factor: -1; // Jangan tanya. Jangan sentuh. Mungkin ini menyelamatkan perusahaan. Atau mungkin ini portal ke dimensi lain. Entahlah. */
```

Ibu Ratna, melihat angka penjualan yang meroket, menepuk bahu Budi. "Kerja bagus, Budi. Sebagai bonus… ini kupon diskon 50% untuk sesi terapi manajemen stres."

Budi hanya bisa menghela napas. Setidaknya, warnanya tidak lagi transparan.

---
**Illustration:** "A frantic junior web developer stares in horror at a computer screen displaying a website glowing with chaotic neon purple text. Beside him, a stern manager points furiously at her watch. In the background, a senior developer sips coffee while conspiratorially pointing upwards, and a cheerful marketer proudly holds a giant pineapple-shaped coupon. The office setting is slightly messy and surreal. Comic, absurd style."