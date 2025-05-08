# Papan Permainan Penentu Posisi Piksel

## Petak Kata dan Kekacauan Kode

Barnaby Button sedang mengalami hari yang bisa dideskripsikan sebagai "Senin kuadrat". Di layar laptopnya, sebuah halaman web yang seharusnya menampilkan galeri anggrek eksotis untuk kliennya, Nyonya Agnes Periwinkle, malah terlihat seperti kolase surealis yang dibuat oleh balita hiperaktif dengan akses tak terbatas ke lem stik dan gunting tumpul. Elemen-elemen saling tumpang tindih dengan semangat anarkis, teks memutuskan untuk berlibur ke luar batas wadahnya, dan *footer*—oh, *footer* terkutuk itu—melayang entah di mana dekat bagian tengah, seolah-olah ia menganggap konsep "bawah" hanyalah sebuah saran opsional. Ini adalah pemberontakan CSS dalam skala penuh.

Di seberang meja kopi reyotnya, duduklah sumber sebagian besar kekacauan visual di layarnya, meskipun secara tidak langsung: Nyonya Agnes Periwinkle sendiri. Dengan postur tegak lurus yang menentang hukum gravitasi dan tatapan setajam potongan kertas pada kornea mata, Nyonya Periwinkle sedang menatap papan Scrabble di antara mereka dengan intensitas seorang ahli bedah saraf yang sedang mempertimbangkan potongan pertama. Mereka sedang bermain Scrabble. Atau lebih tepatnya, Nyonya Periwinkle sedang memainkan simfoni keheningan yang menegangkan, sementara Barnaby berusaha keras untuk tidak melemparkan laptopnya—atau Nyonya Periwinkle—ke luar jendela.

"Giliranmu, Barnaby," kata Nyonya Periwinkle, suaranya sekering roti panggang yang terlupakan. "Sudah tiga menit dua puluh tujuh detik. Menurut Aturan Turnamen Bagian 7, Sub-bagian 4c, paragraf kedua, kelambatan yang tidak perlu dapat dikenakan penalti pengurangan skor atau, dalam kasus ekstrem, penyitaan huruf vokal."

Barnaby menggerutu, melirik rak hurufnya yang menyedihkan. Dia memiliki kumpulan konsonan yang tampak seperti batuk kering dalam bentuk alfabet, ditambah satu ubin kosong yang menatapnya dengan potensi kosong yang mengejek, dan huruf 'Q' yang kesepian tanpa 'U' pendampingnya, seperti tamu pesta yang datang terlalu awal dan tidak mengenal siapa pun. Di layar laptopnya, sebuah gambar anggrek *Phalaenopsis* raksasa tiba-tiba memutuskan properti `z-index`-nya adalah saran yang sopan dan melompat ke depan, menutupi tombol "Beli Sekarang".

"Sebentar," gumam Barnaby, jarinya terbang di atas *trackpad*, mencoba menerapkan `z-index: -999 !important;` dengan keputusasaan seorang pria yang mencoba menyumbat bendungan yang bocor dengan plester luka.

"Fokus pada permainan, Barnaby," tegur Nyonya Periwinkle. "Struktur dan aturan adalah fondasi peradaban. Dan skor tinggi."

Dengan putus asa, Barnaby melihat sebuah peluang. Dia bisa membentuk kata "KODE". Lumayan, 12 poin. Dia meletakkan ubin-ubin itu di papan. "KODE," umumnya.

Tiba-tiba, di layar laptopnya, seluruh *stylesheet* tampak berkedip. Kode CSS di *inspector tool*-nya berubah menjadi komentar semua. `#main-content { display: /* none? maybe? ask Agnes */ }`.

"Tidak valid," Nyonya Periwinkle mengumumkan, menunjuk dengan jari kurus ke ubin 'E' milik Barnaby. "Penempatanmu melanggar properti `margin-bottom`. Ubin 'E' ini secara ilegal menyerbu ruang pribadi ubin 'X' di bawahnya. Tarik kembali dan terapkan `clear: both;` pada strategimu."

Barnaby menatapnya, lalu ke papan, lalu ke layar laptopnya yang semakin kacau. Mungkinkah? Tidak, itu konyol. Benar-benar absurd. Itu pasti kebetulan. Dia menghapus kata "KODE" dan mencoba memperbaiki CSS-nya lagi.

## Properti Universal yang Tidak Diinginkan

Nyonya Periwinkle, setelah bermeditasi selama empat menit penuh (mungkin menghitung permutasi optimal untuk tujuh ubinnya), dengan hati-hati meletakkan kata "FLEKSIBEL". Itu melintasi dua kotak skor tiga kali lipat kata. Skornya meroket.

Di layar Barnaby, semua elemen di halaman webnya tiba-tiba mendapatkan properti `display: flex;`. Gambar anggrek, teks deskripsi, tombol, bahkan *footer* yang bandel itu, semuanya berbaris rapi dalam satu baris horizontal yang mengerikan, meremas satu sama lain seperti penumpang di kereta komuter jam sibuk.

"Ini tidak mungkin!" seru Barnaby, menunjuk antara papan Scrabble dan bencana digital di layarnya. "Setiap kali Anda bermain kata, CSS saya... itu... itu merespons!"

Nyonya Periwinkle mengangkat alisnya sepersekian milimeter, sebuah ekspresi yang pada wajah orang lain bisa dianggap sebagai keterkejutan ringan, tetapi padanya tampak seperti gunung berapi emosi yang terkendali. "Omong kosong, Barnaby. Korelasi tidak menyiratkan sebab-akibat. Mungkin kau hanya seorang *developer* yang buruk yang secara kebetulan juga pemain Scrabble yang biasa-biasa saja."

Tetapi Barnaby sekarang melihat polanya. Ketika dia mencoba memainkan "LEBAR", kontainer utama di layarnya meregang hingga memenuhi lebar layar secara horizontal, mengabaikan semua aturan `max-width`. Ketika Nyonya Periwinkle memainkan "STATIS", *footer* terkutuk itu membeku di tempatnya, tepat di tengah halaman, menolak untuk bergerak tidak peduli seberapa banyak Barnaby menggulir. Dan ketika Nyonya Periwinkle dengan penuh kemenangan meletakkan "WARISAN", seluruh halaman web Barnaby tiba-tiba mengadopsi skema warna *default browser* tahun 1998—biru terang untuk tautan, ungu untuk tautan yang dikunjungi, dengan latar belakang abu-abu yang menyedihkan.

"Papan ini!" Barnaby tiba-tiba menyadari, matanya terpaku pada papan Scrabble kayu tua yang sedikit melengkung itu. "Ada sesuatu dengan papan ini!" Itu bukan papan Scrabble biasa. Ada goresan-goresan aneh di tepinya, hampir seperti diagram sirkuit mini, dan ada bau samar ozon dan keputusasaan pengembang web di sekitarnya. "Ini... ini semacam antarmuka?"

Nyonya Periwinkle mendengus. "Istilah teknisnya adalah 'Matriks Penataan Leksikal Berbasis Konteks'. Peninggalan dari penyewa sebelumnya. Seorang fanatik tata bahasa dan *frontend developer* yang agak eksentrik. Dia percaya bahwa sintaks yang sempurna dapat membentuk realitas. Papan ini adalah prototipenya. Hanya bekerja dalam radius lima meter dan tampaknya memiliki afinitas khusus untuk merender mesin berbasis HTML." Dia menyesap tehnya. "Agak berguna untuk menegosiasikan ulang sewa atau memastikan pengiriman pizza tepat waktu."

## Deklarasi Penting Terakhir

Barnaby merasa otaknya mencoba melakukan *force-quit*. Jadi, Nyonya Periwinkle telah dengan sengaja menyabotase pekerjaannya, sedikit demi sedikit, kata demi kata, menggunakan papan Scrabble terkutuk sebagai senjata CSS-nya? Ini melampaui kejahatan kecil; ini adalah kejahatan *stylesheet* tingkat tinggi!

Dia melihat raknya lagi. Konsonan yang menyedihkan, 'Q' yang tidak berguna, dan ubin kosong itu. Kosong. *Blank*. Seperti nilai *default* atau... `null`? Dia melihat papan. Ada satu kotak skor tiga kali lipat kata yang terbuka. Jika dia bisa menempatkan kata yang tepat di sana... sebuah perintah override universal...

Nyonya Periwinkle sedang menyusun kata berikutnya, sesuatu yang tampak mencurigakan seperti "INVALIDASI". Barnaby harus bertindak cepat.

Ubin kosong itu bisa menjadi huruf apa saja. 'Q' itu... apa gunanya 'Q' tanpa 'U'? Kecuali... dalam konteks pemrograman? `Q` sering digunakan dalam query... atau sebagai simbol...

Dia melihat potensi kata: `NIHIL`. Menggunakan ubin kosong sebagai 'H'. Itu akan melintasi kotak skor tiga kali lipat kata. Tapi apakah itu cukup kuat? Dia membutuhkan sesuatu yang lebih... *penting*.

Dia meraih ubin 'Q'. Jika papan ini merespons logika leksikal *dan* logika kode... Mungkin 'Q' tidak memerlukan 'U' jika itu mewakili sesuatu yang lain? Seperti... *query selector* universal? `*`?

Dia meletakkan ubinnya dengan cepat: Ubin kosong ('N'), 'I', 'H', 'I', 'L', dan di ujungnya, di kotak skor tiga kali lipat kata, dia meletakkan 'Q'. Bukan sebagai bagian dari kata "NIHIL", tetapi sebagai penentu terpisah. Sebuah deklarasi.

"Aku memainkan 'NIHIL'," kata Barnaby, "dengan deklarasi `!important`!" Dia menunjuk ke 'Q'.

Nyonya Periwinkle tampak bingung untuk pertama kalinya. "Itu... itu bukan aturan Scrabble!"

"Mungkin bukan aturanmu," balas Barnaby.

Di papan, ubin 'Q' bersinar sejenak dengan cahaya biru lembut. Di layar laptop Barnaby, terjadi keajaiban. Semua gaya inline aneh yang diterapkan oleh papan menghilang. *Stylesheet* aslinya mengambil alih. Elemen-elemen kembali ke tempatnya. Gambar anggrek tertata rapi. Teks berada di dalam wadahnya. Dan *footer*—*footer* yang mulia—dengan patuh duduk di bagian paling bawah halaman, persis di tempatnya seharusnya. `* { all: unset; }` dalam bentuk Scrabble.

Nyonya Periwinkle menatap papan, lalu ke layar, mulutnya sedikit terbuka. Papan Scrabble itu sekarang tampak seperti kayu biasa, bau ozon telah hilang.

Barnaby tersenyum lebar. Dia menutup laptopnya. "Baiklah, Nyonya Periwinkle. Mengenai tagihan saya... Saya rasa perlu ada penyesuaian untuk 'Konsultasi Interferensi Leksikal-Styling Lintas Dimensi Rendah'." Dia menyebutkan angka yang membuat mata Nyonya Periwinkle melebar lebih dari properti `width: 100vw;`. Permainan berakhir. Setidaknya untuk hari ini.

---
**Illustration:** "A frazzled man (Barnaby) looking relieved in front of a perfectly laid-out orchid gallery website on his laptop, while across a rickety coffee table, a stern old lady (Agnes) stares in disbelief at a Scrabble board where the 'Q' tile on the word 'NIHILQ' is glowing faintly blue. Scrabble tiles are scattered haphazardly, and CSS code snippets like `z-index: -999 !important;` and `display: flex;` float whimsically in the air around the laptop."