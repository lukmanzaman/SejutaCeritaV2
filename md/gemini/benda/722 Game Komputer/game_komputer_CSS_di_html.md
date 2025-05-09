# Ketika Gaya Menguasai Benda

## Kode yang Sedikit Terlalu Hidup

Komet Wiryawan adalah seorang pria yang percaya pada keteraturan. Bukan jenis keteraturan yang membuat Anda melipat kaus kaki berdasarkan gradasi warna atau menyusun bumbu dapur sesuai abjad, melainkan keteraturan yang lebih fundamental: keteraturan bahwa jika Anda menulis kode `color: blue;`, maka teks akan menjadi biru. Bukan hijau limau, bukan menghilang, dan tentu saja tidak menyebabkan teko teh di dapur Anda mulai bersenandung lagu mars provinsi yang sudah lama terlupakan.

Sayangnya, bagi Komet, keteraturan fundamental ini sedang mengalami hari libur yang tampaknya tak berkesudahan. Ia sedang mengerjakan proyek ambisiusnya, "Kebun Raya Digital 3000", sebuah game simulasi berkebun yang ia yakini akan merevolusi cara orang berinteraksi dengan tanaman virtual. Masalahnya, tanaman virtualnya tampaknya memiliki kehendak sendiri, atau lebih tepatnya, kehendak dari Cascading Style Sheet (CSS) yang sangat, sangat membingungkan.

"Kenapa," gumam Komet pada layar monitornya yang berkedip-kedip menampilkan baris-baris kode penuh warna, "kenapa bunga matahari ini bersikeras memiliki `margin-left: -500px;`? Dia seharusnya ada di pot, bukan mencoba memeluk jendela dari sisi luar layar!"

Di layar, bunga matahari digital itu memang terlihat ganjil. Batangnya melengkung secara tidak wajar, kepalanya menempel pada batas kiri jendela aplikasi, seolah putus asa ingin melarikan diri dari pot terakotanya yang kini menampilkan tekstur kotak-kotak abu-abu, hasil dari properti `background-image: url('tekstur_yang_belum_jadi.png');` yang lupa Komet hapus.

Komet menghela napas panjang, aroma kopi basi dan keputusasaan samar menguar dari sudut mejanya. Ini sudah hari ketiga ia berjibaku dengan file `gaya_utama.css`. File itu telah tumbuh menjadi monster kusut selebar gulungan papirus kuno, penuh dengan komentar samar, perbaikan cepat yang malah menimbulkan masalah baru, dan beberapa eksperimen liar yang seharusnya tidak pernah melihat cahaya hari. Salah satu komentar, yang ditulisnya sekitar pukul tiga pagi dua bulan lalu, berbunyi: `/* TODO: Ganti unit 'sm' (sentimeter-metafisik) ini jadi 'px'. Semoga tidak mengubah struktur realitas. */` Komet terkekeh kecil saat membacanya lagi. Humor programmer di tengah malam memang aneh.

Ia memutuskan untuk mencoba pendekatan klasik: menghapus bagian kode secara acak dan melihat apa yang terjadi. Dengan keyakinan seorang ahli bedah yang menggunakan gergaji mesin untuk operasi mata, Komet menyeleksi blok besar CSS yang mengatur layout utama game dan menekan tombol 'Delete'. Lalu, karena ia adalah penggemar efisiensi (atau kemalasan, tergantung sudut pandang), ia mengaktifkan fitur *live reload* di *framework* pengembangannya. Setiap perubahan pada file CSS akan langsung diterapkan pada game yang berjalan, tanpa perlu me-refresh manual.

"Baiklah, dasar kode pemberontak," katanya pada layar. "Mari kita lihat bagaimana kau tanp—"

*KLANG!*

Komet terlonjak. Cangkir kopinya, yang tadinya aman bertengger di tepi meja, tiba-tiba melesat ke kiri dan menempel dengan keras ke dinding, seolah ditarik oleh magnet tak terlihat. Isinya tumpah, menciptakan pola abstrak berwarna cokelat yang artistik sekaligus menyebalkan di cat dinding putih gadingnya.

"Aneh," gumam Komet, matanya menyipit. Ia melirik layar. Game-nya kini benar-benar kacau. Tanpa layout utama, semua elemen grafis menumpuk di sudut kiri atas, tumpang tindih dalam kekacauan piksel yang menyakitkan mata. "Mungkin aku menyenggolnya?"

Ia mengembalikan kode yang dihapus dengan Ctrl+Z. Di layar, game kembali ke kondisi semula yang sedikit kurang kacau. Anehnya, cangkir kopinya tetap menempel di dinding. Komet mencoba menariknya, tapi cangkir itu menempel sekuat lintah pada seekor kerbau yang malang. Rasanya seperti ada gaya tak terlihat yang mendorongnya ke dinding.

"Oke," kata Komet, lebih pada dirinya sendiri daripada pada cangkir yang keras kepala itu. "Ini baru."

## Properti yang Sedikit Terlalu Global

Ia kembali ke kode. Mungkin masalahnya ada pada selector universal (`*`) yang sering ia gunakan untuk mereset *margin* dan *padding* default. Ia pernah membaca di forum *online* bahwa penggunaan berlebihan bisa menyebabkan "efek samping tak terduga", meskipun penulisnya mungkin tidak membayangkan efek sampingnya melibatkan peralatan dapur yang menentang gravitasi.

Ia menemukan baris kode mencurigakan di bagian paling atas file:

```css
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  /* transition: all 0.3s ease; -- Komentar ini ditambahkan saat debugging animasi */
  border: 1px dotted rgba(255, 0, 0, 0.1); /* Untuk debugging layout, hapus nanti! */
}

html, body {
  height: 100%;
  overflow-x: hidden; /* Mencegah scroll horizontal sialan */
  position: relative; /* Mungkin ini sumber masalahnya? Entahlah. */
  /* padding: 20sm; -- EKSPERIMEN GAGAL, JANGAN AKTIFKAN LAGI! */
}
```

"Aha!" seru Komet. "Mungkin `position: relative;` di `body`? Atau `border` debugging itu?"

Ia memutuskan untuk mengomentari properti `position: relative;` pada `html, body`. *Live reload* berputar sejenak.

*GEDEBUK!*

Kali ini bukan cangkir. Itu adalah rak buku di seberang ruangan. Rak buku itu, beserta isinya yang terdiri dari manual pemrograman usang, beberapa novel fiksi ilmiah, dan koleksi patung bebek karet yang membingungkan, tiba-tiba miring 45 derajat ke kanan. Buku-buku berjatuhan dengan suara protes yang teredam karpet.

"Baiklah, bukan itu," kata Komet, jantungnya berdebar sedikit lebih cepat. Ia mengembalikan `position: relative;` dan menghapus `border` debugging pada selector universal.

Kali ini, tidak ada suara keras. Namun, ketika Komet melihat sekeliling, ia menyadari karpet di bawah kakinya kini menampilkan pola kotak-kotak abu-abu yang sama persis dengan pot bunga matahari digital di layarnya. Tekstur `error.png` yang kasar terasa aneh di bawah kaus kakinya.

"Ini tidak mungkin," bisik Komet. Ia menatap layar, lalu ke karpet, lalu ke cangkir di dinding, lalu ke rak buku yang miring. Sebuah gagasan liar, absurd, dan sangat tidak masuk akal mulai terbentuk di benaknya. Mungkinkah... mungkinkah CSS-nya mempengaruhi dunia nyata?

Pikiran itu begitu konyol sehingga ia hampir tertawa. Tapi kemudian ia teringat komentar lama itu: `/* TODO: Ganti unit 'sm' (sentimeter-metafisik) ini jadi 'px'. Semoga tidak mengubah struktur realitas. */`

Sentimeter-metafisik. Unit ukuran yang ia ciptakan suatu malam saat otaknya terlalu lelah untuk memproses perbedaan antara `em`, `rem`, `vh`, dan `vw`. Ia mendefinisikannya secara iseng di awal proyek, hanya untuk melihat apakah *preprocessor* CSS-nya akan menerimanya. Rupanya, tidak hanya diterima, tapi juga... berfungsi? Sedikit terlalu baik?

Ponselnya berdering. Nama "Pak Bronto - Tetangga Sebelah" muncul di layar. Komet ragu-ragu menjawab.

"Halo, Komet?" suara serak Pak Bronto terdengar panik. "Kamu tidak akan percaya ini, tapi... pagar tanaman saya... dia... dia tenggelam!"

"Tenggelam, Pak?" tanya Komet, mencoba membayangkan pagar tanaman melakukan gaya dada.

"Iya! Masuk ke tanah begitu saja! Sekarang puncaknya rata dengan rumput! Dan... dan pot anggrek bulan kesayangan istri saya sekarang berbentuk bola sempurna! Bulat licin seperti bola biliar! Ada apa sebenarnya di apartemenmu itu, Nak?"

Komet menutup telepon dengan tangan gemetar. `z-index: -1;` untuk pagar, dan `border-radius: 50%;` untuk pot anggrek. Ini benar-benar terjadi. CSS-nya bocor ke realitas.

## Debugging Darurat Tingkat Realitas

Kepanikan mulai menjalari Komet. Ini bukan lagi sekadar bug visual di game. Ini adalah bug eksist... eh, bug *struktural* pada fabric ruang-waktu lokalnya. Ia harus menemukan baris kode penyebabnya sebelum seluruh apartemennya di-render ulang menjadi sesuatu yang abstrak atau, lebih buruk lagi, mendapatkan `display: none;`.

Ia mulai menggulir file `gaya_utama.css` dengan panik. Matanya melesat mencari properti aneh, nilai absurd, atau selector yang terlalu kuat. Fokusnya kini bukan lagi pada game di layar (Misdirection!), tapi pada kode itu sendiri. Di mana letak kesalahannya?

Ia memeriksa ulang selector universal (`*`). Tidak ada yang aneh di sana sekarang. Ia memeriksa `html` dan `body`. Komentar tentang `padding: 20sm;` masih ada di sana, tapi sudah dinonaktifkan. Atau jangan-jangan...?

Ia melihat lebih dekat pada baris yang dikomentari:
`/* padding: 20sm; -- EKSPERIMEN GAGAL, JANGAN AKTIFKAN LAGI! */`

Tunggu sebentar. Komentar CSS dimulai dengan `/*` dan diakhiri dengan `*/`. Tapi di baris itu...

`/* padding: 20sm; -- EKSPERIMEN GAGAL, JANGAN AKTIFKAN LAGI! * /`

Ada spasi antara tanda bintang dan garis miring penutup. Itu berarti komentar itu tidak pernah benar-benar ditutup! Baris `padding: 20sm;` masih aktif! Dan karena berada di selector `html, body`, properti itu diterapkan ke... yah, ke segalanya. Termasuk, tampaknya, struktur fundamental apartemennya. Itu tersembunyi di tempat yang paling jelas (Hidden in Plain Sight!), sebuah kesalahan ketik sederhana di penutup komentar.

Dan unit `sm` itu? Sentimeter-metafisik? Apa sebenarnya pengaruhnya? Komet tidak tahu pasti, tapi `padding` sebesar 20 unit aneh ini tampaknya cukup untuk membuat realitas sedikit... longgar. Cukup longgar sehingga properti CSS lain mulai bocor dan diterapkan secara serampangan pada objek fisik.

Dengan jari gemetar, Komet menghapus seluruh baris `padding: 20sm;` yang bermasalah itu, memastikan tidak ada komentar atau kesalahan ketik lain yang tersisa. Ia menahan napas dan menekan 'Save'. *Live reload* berputar.

Perlahan, sangat perlahan, hal-hal mulai kembali normal. Cangkir kopi terlepas dari dinding dengan bunyi *plop* lembut, mendarat di genangan kopi kering. Rak buku berderit saat kembali tegak lurus, meskipun beberapa buku tetap berserakan di lantai. Karpet kembali menampilkan pola anyaman standarnya yang membosankan.

Komet menghela napas lega. Ia mendengar suara gembira dari luar jendela. "Sudah kembali! Pagarnya muncul lagi!" seru Pak Bronto.

Namun, tidak semuanya kembali sempurna. Ketika Komet pergi ke dapur untuk membersihkan kekacauan kopi, ia melihat teko tehnya. Teko itu tidak lagi bersenandung, tetapi sekarang miring sekitar tiga derajat ke kiri secara permanen. Komet samar-samar teringat pernah menambahkan `transform: rotate(3deg);` pada sebuah tombol di game-nya untuk efek lucu, dan sepertinya properti itu menemukan rumah baru yang permanen di teko tehnya.

Komet menatap komputernya, lalu ke teko tehnya yang miring. Mungkin sudah waktunya mencari hobi baru. Mungkin berkebun sungguhan? Tapi kemudian ia membayangkan betapa repotnya menyiram tanaman tanpa bisa mengubah gradasi warna daunnya dengan satu baris kode.

Ia kembali ke mejanya, membuka file `gaya_utama.css`, dan dengan hati-hati menambahkan komentar baru di paling atas:

`/* PERINGATAN KERAS: Mengedit file ini dapat menyebabkan perubahan tak terduga pada struktur realitas lokal. Jangan gunakan unit 'sm'. Jangan gunakan live reload. Mungkin sebaiknya jangan disentuh sama sekali. Gunakan dengan risiko Anda sendiri (dan tetangga Anda). */`

Setidaknya, kali ini ia memastikan komentar itu ditutup dengan benar.

---
**Illustration:** "Absurdist cartoon style: A frantic, nerdy man (Komet Wiryawan) types furiously on a keyboard in a chaotic apartment. Around him, reality is distorted by CSS rules: a coffee mug floats attached to the wall (margin-left: -200px), a rug displays a pixelated gray checkerboard pattern (background-image: error.png), a bookshelf leans precariously (transform: rotate(45deg)), and outside the window, a hedge appears half-sunk into the ground (z-index: -1). The man looks panicked, surrounded by lines of code visible in the air. Bright, chaotic colors."