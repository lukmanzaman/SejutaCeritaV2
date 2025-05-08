# Fenomena Penataan Gaya Tiga Belas

## Hari yang Kurang Optimal Secara Numerik

Jumat. Tanggal tiga belas. Bagi sebagian besar populasi planet ini, kombinasi tersebut hanyalah sekumpulan fonem dan angka yang kebetulan bertabrakan pada kalender. Namun, bagi Budi Santoso, seorang pengembang web junior dengan kecenderungan neurotik yang sedikit di atas rata-rata industri (yang, perlu dicatat, sudah cukup tinggi), hari itu terasa seperti alam semesta sedang mengerling jahil padanya sambil memegang palu godam berlabel 'CSS'.

Budi sedang menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi penampakan hantu atau diskon besar-besaran pada komponen komputer. Proyek terbarunya, sebuah situs web untuk perusahaan penjual pernak-pernik bertema alpukat ("Avocado Emporium: Karena Hidup Terlalu Singkat Tanpa Guacamole"), hampir selesai. Hampir. Kecuali satu hal. Satu `div` kecil yang membandel.

Elemen terkutuk itu, sebuah kotak yang seharusnya menampilkan testimoni pelanggan yang bersinar tentang keajaiban alpukat, menolak untuk patuh pada aturan gaya yang telah Budi tetapkan dengan susah payah. Ia bersikeras tampil dengan latar belakang berwarna… merah muda. Bukan merah muda lembut seperti pipi bayi atau flamingo yang sedang jatuh cinta, tetapi merah muda yang agresif, jenis yang akan Anda dapatkan jika permen karet meledak di dalam mesin fotokopi. Padahal, di dalam file `style.css`, dengan sintaks yang sempurna dan tanpa ampun, Budi telah mendeklarasikan `background-color: #87CEEB;` (biru langit yang menenangkan, warna yang konon dapat meningkatkan kepercayaan pada alpukat).

## Perang Salib Melawan Selektor

Budi mengerang. Ia mencoba segala trik dalam buku pedoman CSS yang sudah lusuh di mejanya (dan juga beberapa trik yang ia temukan di sudut-sudut gelap Stack Overflow). Ia menambahkan `!important` dengan putus asa, berharap teriakan kapital itu akan menakuti si `div` agar tunduk. Tidak berhasil. Ia membuat selektornya lebih spesifik hingga terasa seperti alamat lengkap dengan kode pos dan instruksi arah ke kamar mandi terdekat: `body > main > section.testimonials > div#testimoni-utama > article:nth-child(1) > div.kotak-konten`. Tetap saja, merah muda.

Ia memeriksa *developer tools* di perambannya seolah mencari petunjuk pembunuhan. Tidak ada aturan CSS lain yang menimpanya. Tidak ada konflik. Tidak ada penjelasan logis. Hanya… merah muda.

Lalu, sebuah pikiran dingin merayap di benaknya. Ia menghitung elemen-elemen di dalam tag `<body>`. Satu, dua, tiga… dua belas… tiga belas. Tentu saja. Elemen `div` yang membandel itu adalah anak ke-13 dari induknya. Dan hari ini adalah Jumat tanggal 13. Kebetulan? Budi tidak percaya pada kebetulan, terutama ketika melibatkan CSS dan tenggat waktu yang semakin dekat.

## Konsultasi dengan Orakel Lokal

"Santi," panggil Budi pada rekan kerjanya di kubikel sebelah, suaranya sedikit bergetar. Santi adalah seorang desainer grafis yang mendekati pekerjaannya dengan perpaduan antara ketelitian artistik dan keyakinan samar pada kekuatan kristal penyembuh.

"Ya, Bud?" Santi mendongak dari palet warna digitalnya, matanya menyipit curiga melihat ekspresi Budi.

"Apakah kamu percaya… pada kutukan CSS?" tanya Budi, nadanya serius.

Santi terdiam sejenak, mungkin mempertimbangkan apakah pertanyaan itu layak dijawab atau apakah Budi akhirnya menyerah pada tekanan industri dan mulai berbicara dengan monitornya. "Maksudmu seperti properti `float` yang tiba-tiba memutuskan untuk mengirim semua elemenmu ke dimensi lain tanpa alasan?"

"Bukan, maksudku… kutukan numerologis," bisik Budi, melirik ke sekeliling seolah takut didengar oleh *firewall* kantor. "Elemen ke-13. Di hari Jumat tanggal 13. Dia tidak mau diatur gayanya."

Santi menatap Budi, lalu ke layar Budi, lalu kembali ke Budi. "Sudah coba bersihkan *cache*?"

"Sudah!" sergah Budi, frustrasinya meluap. "Sudah coba *incognito mode*, sudah coba di peramban lain, sudah coba merestart komputer sambil menyanyikan lagu kebangsaan mundur! Tetap merah muda!"

"Mungkin memang takdirnya begitu," kata Santi dengan nada filosofis. "Mungkin elemen itu ingin mengekspresikan dirinya. Menjadi merah muda di dunia yang memaksanya menjadi biru."

"Ini bukan waktunya untuk puisi eks… eh, puitis, San!" balas Budi. "Pak Harun mau lihat demonya sore ini!" Pak Harun adalah bos mereka, seorang pria paruh baya yang baik hati yang pemahamannya tentang teknologi web terbatas pada fakta bahwa 'mengklik dua kali membuatnya lebih cepat'.

## Teori Konspirasi Kode

Budi kembali ke komputernya, pikirannya berpacu. Ia mulai mencari di internet dengan kata kunci seperti "CSS angka 13 sial", "kutukan elemen ke-13 html", dan "cara mengusir roh jahat dari stylesheet". Hasilnya kebanyakan adalah tutorial dasar CSS dan beberapa forum obskur di mana orang-orang berdebat tentang apakah menggunakan hex code `#BADA55` benar-benar membawa nasib buruk pada proyek.

Di salah satu forum itu, ia menemukan sebuah utas berjudul "CSS Numerologis: Memahami Energi Tersembunyi dalam Kode Anda". Seorang pengguna anonim (dengan avatar bergambar kucing yang memakai topi aluminium foil) mengoceh tentang bagaimana urutan elemen dapat mempengaruhi perilaku rendering, terutama pada hari-hari dengan "vibrasi numerik yang tidak stabil" seperti tanggal 13. Pengguna itu menyarankan untuk "menenangkan elemen" dengan memberinya `padding` atau `margin` dalam kelipatan angka keberuntungan, seperti 7 atau 8.

Budi hampir saja mencoba saran gila itu ketika sesuatu yang lebih aneh terjadi. Ia iseng mengubah properti `border` pada elemen ke-13. Seketika, elemen lain di halaman itu—sebuah gambar alpukat di bagian *footer*, yang secara kebetulan adalah elemen ke-31 (13 dibalik!)—tiba-tiba berputar 45 derajat.

"Oke, ini sudah tidak lucu," gumam Budi. Komputernya mengeluarkan bunyi 'bip' singkat. Ia melirik jam di sudut layar. 13:13.

## Peninggalan Programmer Masa Lalu

Putus asa, Budi mulai menggali lebih dalam. Ia membuka riwayat *commit* proyek tersebut, melacak jejak digital programmer sebelumnya—seorang pria misterius bernama Rahmat yang mengundurkan diri secara tiba-tiba setelah insiden yang melibatkan server, yogurt, dan kesalahpahaman tentang istilah 'deployment'. Budi memperhatikan pola aneh: Rahmat secara konsisten menghindari penggunaan angka 13 dalam nama *class*, *id*, atau bahkan nilai `z-index`.

Lalu, Budi melihatnya. Sebuah komentar kode yang samar di dalam file JavaScript utama, terselip di antara fungsi-fungsi validasi formulir:

`// Jangan tanya. Pokoknya jangan ubah ini antara tanggal 10 dan 15 kalau bulan dibagi dua sisa satu, kecuali Jupiter lagi sejajar sama dispenser air.`

Jantung Budi berdegup kencang. Ia memeriksa kode di bawah komentar itu. Itu adalah sebuah fungsi kecil yang tampaknya tidak melakukan apa-apa… kecuali jika tanggal saat ini adalah tanggal 13 DAN harinya Jumat. Jika kondisi itu terpenuhi, fungsi itu akan memilih elemen ke-13 dan ke-31 secara acak dan menerapkan gaya CSS inline yang aneh pada mereka. Merah muda menyala untuk elemen ke-13, dan rotasi acak untuk elemen ke-31.

Itu adalah… lelucon? Sebuah *easter egg* yang ditinggalkan oleh Rahmat si programmer eksentrik, yang mungkin berpikir lucu untuk membuat sedikit kekacauan pada hari Jumat tanggal 13?

Dengan tangan gemetar, Budi menambahkan dua garis miring di depan baris kode yang memicu fungsi jahil itu. `// biangKerok();`

Ia menekan tombol *refresh* di perambannya.

Hening sejenak. Lalu…

Elemen testimoni itu sekarang berwarna biru langit yang indah dan menenangkan. Gambar alpukat di *footer* kembali tegak lurus. Keseimbangan alam semesta CSS telah pulih.

Budi bersandar di kursinya, merasa campuran antara lega, lelah, dan sedikit konyol. Santi mengintip dari balik kubikelnya. "Sudah biru?"

"Sudah," jawab Budi. "Ternyata bukan kutukan. Hanya… programmer iseng dengan selera humor yang aneh dan pemahaman kalender yang buruk."

Sore itu, demo berjalan lancar. Pak Harun memuji warna biru langit yang "sangat profesional dan membangkitkan kepercayaan pada alpukat". Budi hanya tersenyum tipis. Ia sudah memutuskan: Jumat tanggal 13 berikutnya, ia akan mengambil cuti. Sangat jauh dari komputer mana pun. Mungkin di tempat yang tidak mengenal angka 13 atau CSS. Jika tempat seperti itu ada.

---
**Illustration:** "A frazzled web developer tearing his hair out in front of a computer screen displaying chaotic CSS code with the number 13 highlighted in alarming red; on the screen preview, a bright pink website element seems to mock him, while a colleague looks on bewildered, and a clueless boss cheerfully offers a plate of cookies."