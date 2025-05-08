# Perkara Tampilan dan Kincir Angin Miring

## HTML yang Menyusahkan Hati

Budi menatap layar laptopnya dengan ekspresi yang biasanya hanya terlihat pada orang-orang yang baru saja menyadari bahwa mereka lupa di mana memarkir unta mereka di tengah gurun pasir seluas Jawa Barat. Di hadapannya terpampang kode HTML dari situs web Pasar Malam "Semarak Senja", sebuah entitas digital yang tampaknya dirakit oleh seekor bekantan mabuk yang diberi akses ke keyboard dan terlalu banyak kopi. Tag-tag bersarang secara acak, atribut ditulis dengan ejaan kreatif, dan struktur keseluruhannya lebih mirip tumpukan pakaian kotor daripada kerangka logis sebuah halaman web.

"Ini bukan HTML," gumam Budi pada monitornya, yang tentu saja tidak menjawab. "Ini adalah jeritan minta tolong dalam bentuk kode."

Tugas Budi sebenarnya sederhana: membuatnya terlihat… yah, tidak terlalu memalukan. Klien, seorang pria gempal bernama Pak Lurah Sentosa yang komunikasinya terbatas pada anggukan dan gumaman setuju, hanya ingin "sedikit dirapikan". Sedikit. Seperti hanya perlu sedikit merapikan tumpukan puing setelah ledakan pabrik kembang api. Budi memutuskan senjata pamungkasnya adalah CSS – Cascading Style Sheets, alat ajaib yang konon bisa membuat kode terburuk sekalipun tampak menawan, atau setidaknya tidak menyebabkan sakit mata permanen.

Dia mulai mengetik dengan semangat seorang martir digital. `body { font-family: 'Comic Sans MS', cursive; }` – sengaja, sebagai bentuk protes pasif-agresif. Lalu `h1 { color: #FF00FF; text-shadow: 2px 2px #00FFFF; }`. Dia menyeringai. Jika mereka menginginkan pasar malam di layar, mereka akan mendapatkannya, lengkap dengan estetika norak yang menyilaukan.

## Ketika Gaya Menjadi Kekacauan

Malam harinya, Budi memutuskan untuk mengunjungi Pasar Malam Semarak Senja secara langsung, mencari inspirasi atau mungkin sekadar melarikan diri dari kode HTML yang menghantuinya. Suasana pasar malam itu persis seperti situs webnya sebelum disentuh CSS: riuh, kacau, penuh warna mencolok, dan dengan tata letak yang tampaknya menentang hukum fisika dan akal sehat. Namun, malam ini, ada yang *lebih* aneh dari biasanya.

Bianglala raksasa di tengah lapangan terlihat… miring. Bukan miring karena rusak, tapi miring dengan sudut presisi yang mencurigakan, seolah seseorang menerapkan `transform: skew(15deg);` padanya. Budi mengucek matanya. Di sebelahnya, tenda penjual arum manis tiba-tiba berubah warna dari merah muda ceria menjadi biru elektrik yang menyakitkan mata (#00FFFF, jika Budi tidak salah ingat), lalu kembali lagi ke merah muda (#FF00FF), berkedip-kedip seperti bug rendering di browser tua.

"Aneh," gumam Budi.

"Aneh itu relatif, Nak," sebuah suara serak menyahut di sampingnya. Budi menoleh dan mendapati Pak Jajang, penjual gulali legendaris pasar malam, sedang memutar-mutar tongkatnya dengan gerakan hipnotis. Gulali yang dihasilkannya tampak sempurna secara struktural, tetapi warnanya tidak konsisten, seolah properti `background-color` -nya tidak stabil. "Kadang, struktur yang tampak kokoh pun bisa kehilangan *alignment*-nya jika *parent element*-nya tidak jelas."

Budi mengerjap. "Maaf, Pak?"

"Intinya," lanjut Pak Jajang, menyerahkan gulali berwarna ambigu pada Budi, "Semua tergantung pada *inheritance*. Gaya dari atas akan terus mengalir ke bawah, kecuali ada yang secara spesifik menimpanya. Seperti takdir. Atau CSS."

Budi menatap gulali di tangannya, lalu ke bianglala yang miring, lalu ke tenda yang berkedip. Sebuah gagasan gila, tidak masuk akal, dan benar-benar absurd mulai terbentuk di benaknya. Mungkinkah…? Tidak. Itu konyol.

## Investigasi Gaya Bebas

Semakin Budi berjalan mengelilingi pasar malam, semakin banyak keanehan yang ditemuinya. Kios-kios penjual makanan tampak bergeser posisi secara acak, beberapa menempel terlalu rapat (`margin: 0; padding: 0;`), sementara yang lain terpisah jauh seolah memiliki `margin-left: 50px;`. Wahana kora-kora bergerak dengan kecepatan yang tidak wajar, kadang melambat drastis (`transition-duration: 5s;`), kadang menyentak cepat (`transition-duration: 0.1s;`). Bahkan aroma popcorn terasa memiliki `opacity` yang bervariasi.

Dia mendekati Marni, operator bianglala yang tampak pucat pasi. "Mbak, bianglalanya kenapa miring begitu?"

Marni menatap nanar ke arah wahananya yang berputar dengan sudut aneh. "Saya tidak tahu, Mas! Tadi pagi baik-baik saja. Tiba-tiba saja dia… dia kehilangan *vertical-align*-nya! Saya sudah coba atur ulang kontrolnya, tapi rasanya seperti ada *override* dari sumber lain! Ini melanggar semua prinsip *grid layout* yang saya anut!" ratapnya, nyaris menangis.

Budi mulai panik. Dia mengeluarkan ponselnya, mencoba memeriksa koneksi internet. Mungkin ada peretas? Sabotase dari Pasar Subuh Ceria di seberang jalan? Atau mungkin laptopnya kemasukan virus yang bisa memanipulasi realitas melalui Wi-Fi pasar malam yang terkenal lemah sinyalnya itu? Semua terasa mungkin dalam kekacauan ini. Dia bahkan sempat mencurigai Pak Jajang sebagai semacam *bug* humanoid yang menyebarkan anomali gaya.

## Pencerahan !important

Saat sedang merenungkan teori konspirasi paling gila, Budi tanpa sengaja menabrak mesin capit boneka. Mesin itu mengeluarkan suara berdengung aneh, dan layarnya menampilkan pesan error: `Syntax Error: Unexpected token '}' at line 2317`. Itu adalah baris kode terakhir yang Budi tulis di file CSS-nya.

"Tunggu sebentar," Budi bergumam pada mesin capit itu. "Kamu… kamu menjalankan CSS-ku?"

Mesin itu hanya berdengung lebih keras, lampu-lampunya berkedip dengan pola warna `#FF00FF` dan `#00FFFF`.

Saat itulah komentar Pak Jajang tentang *inheritance* dan *override*, keluhan Marni tentang *vertical-align* dan *grid layout*, serta pesan error mesin capit itu menyatu dalam benak Budi seperti selector CSS yang kompleks namun sempurna. Ini bukan virus. Ini bukan sabotase. Ini adalah *literal interpretation* dari kodenya! Entah bagaimana, infrastruktur—atau mungkin jiwa—Pasar Malam Semarak Senja ini salah mengartikan file `style.css` miliknya sebagai serangkaian perintah untuk mengatur ulang realitas fisiknya. HTML pasar malam ini, dalam arti yang paling harfiah dan mengerikan, sedang di-render secara *live*.

"Oh, tidak," bisik Budi. Dia baru ingat dia menambahkan beberapa properti eksperimental menggunakan `!important` untuk mengetes.

## Debugging Dunia Nyata

Panik melanda Budi. Jika CSS-nya mempengaruhi pasar malam, apa yang akan terjadi jika dia tidak sengaja menghapus sebuah *div* penting di HTML-nya? Apakah sebagian pasar malam akan lenyap begitu saja? Dia harus memperbaikinya, sekarang!

Dia berlari kembali ke laptopnya yang ditinggalkannya di kantor administrasi pasar malam (sebuah gubuk triplek di belakang toilet umum). Dengan jari gemetar, dia mulai menghapus kode-kode ofensif. Dia menghapus `transform: skew(15deg);` dari `#bianglala-utama`. Di luar jendela, terdengar sorakan lega Marni saat wahananya perlahan kembali tegak. Dia mengubah `animation: blink 1s infinite;` pada `.tenda-arummanis` menjadi `display: block;`. Kedipan warna norak berhenti.

Dia bekerja dengan panik, menghapus properti `float`, mengatur ulang `margin` dan `padding` pada elemen `.kios-makanan`, dan memastikan tidak ada lagi properti aneh yang tersisa. Dia bahkan menambahkan komentar di CSS-nya: `/* TOLONG JANGAN RENDER INI DI DUNIA NYATA */`.

Akhirnya, setelah menghapus baris terakhir yang mencurigakan dan menekan Simpan, Budi menahan napas. Di luar, suara pasar malam perlahan kembali normal. Kios-kios berhenti bergeser, wahana bergerak dengan kecepatan wajar, dan tidak ada lagi tenda yang berkedip seperti disko murahan. Kekacauan yang *normal* telah kembali.

Budi bersandar di kursinya, basah oleh keringat dingin. Masalahnya teratasi, setidaknya untuk saat ini. Tapi dia tidak akan pernah bisa melihat CSS dengan cara yang sama lagi. Setiap kali dia mengetik `color: red;`, sebagian dirinya akan bertanya-tanya apakah ada sesuatu di dunia nyata yang baru saja berubah menjadi merah menyala. Dan dia bersumpah, dia melihat Pak Jajang mengedipkan sebelah mata padanya dari balik kepulan asap gulali, seolah berkata, "Struktur elemenmu sudah benar sekarang, Nak." Atau mungkin itu hanya imajinasinya. Dengan pasar malam ini, siapa yang tahu pasti?

---
**Illustration:** "A chaotic night market scene where a giant Ferris wheel is tilted at a comical 15-degree angle. A food stall tent rapidly blinks between bright pink and cyan. Kiosks are haphazardly arranged, some too close, some too far apart. In the foreground, a confused-looking man (Budi) stares at a cotton candy machine displaying a CSS syntax error message on its tiny screen, while an old man selling structurally perfect but weirdly colored cotton candy (Pak Jajang) watches him with a knowing, amused expression. The overall style should be colorful, busy, and absurdly funny, capturing the essence of a real-world rendering bug."