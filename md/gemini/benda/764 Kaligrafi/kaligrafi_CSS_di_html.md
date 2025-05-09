# Ketika Huruf Kehilangan Margin

## Sang Empu dan Intoleransinya Terhadap Pixel

Empu Seratanjiwo adalah seorang pria yang memandang dunia melalui prisma kuas bambu dan tinta hitam pekat. Baginya, keindahan sejati terletak pada lekukan halus huruf Arab, pada keseimbangan antara goresan tebal dan tipis, pada ruang kosong yang berbicara sama banyaknya dengan guratan tinta. Dunia digital, dengan layar berpendar dan huruf-huruf kaku yang disebut ‘font’, adalah sebuah penghinaan terhadap seni berusia ribuan tahun. Ia tinggal di sebuah padepokan sederhana di lereng gunung yang bahkan sinyal telepon genggam pun enggan mendaki sejauh itu, dikelilingi gulungan perkamen dan aroma khas tinta cumi fermentasi – sebuah resep rahasia turun-temurun yang ia sebut *Tinta Jiwa Langit*. Botol keramik kecil berisi tinta ini selalu ada di meja kerjanya, warnanya hitam kebiruan dengan kilau aneh saat tertimpa cahaya bulan purnama (sesuatu yang hanya Empu sendiri yang tahu, karena siapa lagi yang akan menatap tinta di bawah bulan purnama?).

Di sudut lain kota, di sebuah apartemen studio yang lebih mirip sarang kabel kusut daripada tempat tinggal manusia, Dito Bingung sedang berjuang melawan musuh bebuyutannya: sebuah deklarasi `div` yang menolak untuk berada di tengah halaman web kliennya. Dito adalah seorang *freelance web developer*, sebuah profesi yang menurut ibunya terdengar seperti penyakit tropis langka. Hidupnya dikuasai oleh kafein, tenggat waktu yang mustahil, dan Stack Overflow. Hari ini, ia sedang mengerjakan situs web untuk sebuah perusahaan yang menjual ‘Solusi Sinergis Holistik’ (tak seorang pun, termasuk Dito, tahu apa artinya itu). Masalahnya ada pada CSS. Selalu CSS.

“Kenapa `margin: auto;` tidak bekerja di sini?” gumam Dito pada layar laptopnya yang ditempeli stiker kucing memakai kacamata hitam. Ia mengetik dengan frustrasi, mencoba berbagai kombinasi properti CSS: `display: flex; justify-content: center; align-items: center;` lalu `position: absolute; left: 50%; transform: translateX(-50%);`, bahkan sampai pada titik putus asa mencoba `text-align: center;` pada elemen induknya, sebuah dosa besar dalam kitab suci CSS. Sambil menggerutu, ia menambahkan komentar iseng di kodenya: `/* Ayolah, geser sedikit ke tengah, dasar elemen keras kepala! Kalau perlu, paksa saja semua tulisan di dunia ini ikut ke tengah! */`. Ia menekan Ctrl+S, lalu merefresh browsernya. Div itu tetap membandel di sebelah kiri. Dito menghela napas, menyeduh kopi instan ketiganya pagi itu.

## Keganjilan Tipografi di Lereng Gunung

Kembali di padepokan, Empu Seratanjiwo sedang khusyuk menuliskan sebuah ayat suci di atas kertas samarkand pesanan khusus. Kuasnya menari, tinta mengalir membentuk huruf-huruf indah. Tiba-tiba, sesuatu yang ganjil terjadi. Huruf ‘Alif’ yang baru saja ia goreskan tampak… bergetar. Sedetik kemudian, huruf itu melayang beberapa milimeter di atas kertas, lalu mendarat kembali dengan bunyi ‘pluk’ yang sangat pelan. Empu mengucek matanya. Mungkin efek dari ubi rebus semalam.

Ia melanjutkan. Huruf ‘Ba’ berikutnya tampak sedikit lebih tebal dari biasanya, dan warnanya bukan hitam pekat, melainkan agak keabu-abuan. Lalu, huruf ‘Ta’ yang ia tulis tiba-tiba memiliki garis bawah bergelombang berwarna merah terang, seolah-olah ada guru Bahasa Indonesia tak kasat mata yang mengoreksi ejaannya.

“Astaghfirullah!” Empu terlonjak dari kursinya. “Ilmu hitam macam apa ini?” Ia menatap karyanya dengan ngeri. Beberapa huruf tampak lebih besar, beberapa lebih kecil, seolah-olah seseorang bermain-main dengan `font-size` secara acak. Spasi antar kata (`word-spacing`) menjadi tidak karuan, dan tinggi baris (`line-height`) membuat beberapa huruf bertumpukan seperti penumpang KRL di jam sibuk. Yang paling aneh, seluruh paragraf itu kini tampak sedikit bergeser ke tengah kertas, meninggalkan margin kiri yang lebih lebar dari biasanya.

Empu memeriksa tintanya. *Tinta Jiwa Langit* tampak normal di botolnya. Ia memeriksa kuasnya. Masih kuas bambu kesayangannya. Ia bahkan mengendus udara, mencari bau belerang atau kemenyan, pertanda adanya campur tangan makhluk halus. Nihil. Hanya ada aroma tinta cumi dan udara pegunungan yang segar. Satu-satunya hal yang tidak biasa adalah sekelebat pusing ringan yang ia rasakan beberapa saat lalu, seperti ada gelombang aneh yang baru saja melewatinya.

## Perspektif Sang Pengembang dan Birokrat Kebingungan

Dito Bingung akhirnya berhasil menengahkan `div` terkutuk itu (solusinya, tentu saja, adalah menghapus sebuah titik koma yang nyasar di baris kode lain). Merasa puas, ia memutuskan untuk merapikan sedikit CSS-nya, mengubah beberapa `font-family` dan `color` untuk klien lain yang menjual teh pelangsing herbal dengan testimoni dari orang-orang yang tampak terlalu bahagia. Ia mengetik: `body { font-family: 'Comic Sans MS', cursive; color: #FF69B4; /* Pink ceria biar semangat langsing! */ }`. Ia menyimpan filenya.

Di kantor Biro Regulasi Keindahan Aksara (BRKA), Bu Lurah Estetika sedang meneliti Laporan Tahunan Standarisasi Font Kabupaten. Bu Lurah adalah wanita paruh baya dengan sanggul sekokoh benteng Takeshi dan kacamata berbingkai tebal yang tampaknya secara permanen menyatu dengan pangkal hidungnya. Baginya, dunia adalah serangkaian formulir yang harus diisi dengan benar dan aturan yang harus ditaati tanpa kecuali. Departemennya baru saja mengadopsi sistem pengarsipan digital berbasis HTML dan CSS, sebuah langkah ‘modernisasi’ yang membuatnya pusing tujuh keliling.

Tiba-tiba, layar komputernya berkedip. Teks Laporan Tahunan yang tadinya berfont Times New Roman yang membosankan namun dapat diandalkan, berubah menjadi Comic Sans berwarna pink menyala.

“Sekretaris! SEKRETARIS!” teriak Bu Lurah, suaranya memecah keheningan kantor yang biasanya hanya diisi bunyi ketukan keyboard dan mesin fotokopi. Seorang pria kurus berkacamata melongok dari balik kubikelnya.
“Ada apa, Bu?”
“Lihat ini! Laporan kita! Kenapa jadi seperti undangan ulang tahun anak TK?”
Sekretaris itu mendekat, mengernyit. “Aneh, Bu. Tadi pagi masih normal. Mungkin… virus?”
“Virus? Virus macam apa yang mengubah font menjadi Comic Sans pink? Ini pasti sabotase dari Departemen Tata Ruang! Mereka iri dengan anggaran kita!” tuduh Bu Lurah Estetika, matanya menyipit curiga.

Sementara itu, di padepokan Empu Seratanjiwo, kaligrafi ayat suci yang sedang ia kerjakan kini sepenuhnya ditulis dengan gaya yang menyerupai Comic Sans, berwarna pink cerah, dan beberapa huruf bahkan tampak memiliki efek `text-shadow` tipis. Empu nyaris pingsan. Ini bukan lagi ilmu hitam, ini penghinaan estetika tingkat kosmik.

## Pertemuan Dua Dunia yang Tidak Selaras

Entah bagaimana, melalui serangkaian kebetulan yang melibatkan alamat IP klien teh pelangsing yang secara ajaib terhubung ke menara sinyal terdekat padepokan (karena pemiliknya adalah keponakan jauh Empu yang iseng memasang repeater ilegal), dan kepanikan Dito saat melihat laporan berita lokal tentang ‘fenomena huruf menari’ di lereng gunung, Dito Bingung akhirnya menemukan dirinya berdiri di depan gerbang padepokan Empu Seratanjiwo.

Pertemuan mereka berlangsung… canggung.
“Permisi, Empu… saya Dito. Saya rasa… saya mungkin tahu kenapa tulisan Anda… uh… jadi *stylish*?” kata Dito, berusaha terdengar sopan sambil menunjuk kaligrafi pink Comic Sans di dinding.
Empu menatap Dito dari atas ke bawah. Pemuda kurus, rambut acak-acakan, kaus bergambar kode biner, dan mata panda karena kurang tidur. “Stylish?!” Empu menggeram. “Ini bencana! Ini penistaan! Apa kau yang mengirim jin pixel ini ke tempatku, hah?!”
“Bukan jin, Mpu. Ini… CSS,” Dito mencoba menjelaskan. Ia mengeluarkan laptopnya, mencoba menunjukkan kode-kode itu.
Empu mundur selangkah. “Jauhkan kotak sihirmu itu dariku!”

Butuh waktu lama, melibatkan banyak teh melati (yang secara mengejutkan menenangkan Empu) dan demonstrasi sederhana (Dito mengubah warna teks di laptopnya, dan secara bersamaan, sebuah tulisan lama di sudut ruangan berubah warna), hingga Empu mulai (sedikit) menerima kemungkinan bahwa ada kekuatan aneh yang menghubungkan kotak bercahaya pemuda ini dengan kaligrafinya.

Tepat saat mereka mulai mencapai semacam pemahaman tentatif, sebuah mobil dinas berwarna krem berhenti di depan padepokan. Bu Lurah Estetika turun, diikuti sekretarisnya yang membawa tumpukan formulir.
“Selamat siang! Kami dari Biro Regulasi Keindahan Aksara. Kami menerima laporan adanya… anomali tipografi di wilayah ini,” kata Bu Lurah dengan nada datar, seolah sedang mengumumkan jadwal pemadaman listrik bergilir. Matanya langsung tertuju pada kaligrafi Comic Sans pink. “Aha! Pelanggaran Pasal 7 Ayat 3b tentang Penggunaan Font Tidak Serius pada Medium Sakral!”

## Debugging Realitas dengan Kuas dan Kode

Situasi menjadi semakin absurd. Bu Lurah bersikeras bahwa Empu harus mengisi Formulir Laporan Anomali Tipografi rangkap lima, sementara Dito mencoba menjelaskan bahwa ini adalah bug CSS global yang entah bagaimana terhubung dengan Empu. Empu sendiri lebih khawatir tentang nasib *Tinta Jiwa Langit*-nya yang mulai tampak berdenyut samar setiap kali Dito mengetik sesuatu di laptopnya.

“Tunggu sebentar,” kata Dito tiba-tiba, matanya membelalak. Ia teringat komentar iseng yang ditulisnya beberapa jam lalu. `/* Ayolah, geser sedikit ke tengah, dasar elemen keras kepala! Kalau perlu, paksa saja semua tulisan di dunia ini ikut ke tengah! */`. Mungkinkah? Tidak, itu konyol. Tapi…
“Mpu, tinta ini… ada sesuatu yang aneh dengannya?” tanya Dito, menunjuk botol keramik kecil.
Empu mengangguk muram. “*Tinta Jiwa Langit*. Resep leluhur. Dibuat dari cumi Laut Selatan yang hanya makan plankton berpendar saat gerhana bulan, dicampur embun pagi dari daun talas ungu yang tumbuh di bawah air terjun kembar.”
Dito menatap Empu, lalu ke laptopnya, lalu kembali ke tinta. “Jangan-jangan… tinta ini semacam… *CSS preprocessor* alami? Atau mungkin… *receiver* untuk properti CSS?”

Ini adalah hipotesis paling gila yang pernah Dito pikirkan, tapi melihat kaligrafi Comic Sans pink di hadapannya, kegilaan tampak relatif. Bu Lurah, yang tidak mengerti sepatah katapun, mulai mengeluarkan meteran untuk mengukur deviasi margin pada kaligrafi Empu.

Saat itulah Dito menyadari sesuatu yang lain. Komentar isengnya. Dan tinta Empu. Bagaimana jika… tinta itu tidak hanya menerima perintah CSS, tapi juga *memperkuat* dan *mengaplikasikannya* secara literal, terutama pada tulisan yang dibuat dengannya? Dan komentar `/* paksa saja semua tulisan di dunia ini ikut ke tengah! */` mungkin telah menyebabkan pergeseran halus namun signifikan pada *semua* teks yang terhubung dengan 'frekuensi' tinta itu? Ini menjelaskan kenapa `div` Dito akhirnya ke tengah, dan kenapa kaligrafi Empu juga ikut bergeser.

“Kita harus memperbaikinya!” seru Dito. “Mpu, Anda harus menulis… kode CSS.”
Empu melotot. “Menulis apa? Bahasa planet mana itu?”
“CSS, Mpu! Cascading Style Sheets! Kita perlu menulis *override* untuk mengembalikan semuanya seperti semula!”
Bu Lurah menyela, “Apakah ada formulir untuk *override* CSS? Saya perlu nomor registrasinya.”

Maka dimulailah sesi *debugging* paling aneh dalam sejarah umat manusia. Dito mendiktekan properti CSS: `body { font-family: inherit !important; color: initial !important; text-align: left !important; text-decoration: none !important; /* Tolong kembalikan semuanya, wahai tinta sakti! */ }`. Empu, dengan tangan gemetar dan ekspresi antara mual dan pasrah, mencoba menuliskan kurung kurawal, titik koma, dan kata-kata aneh seperti `inherit` dan `!important` dengan gaya kaligrafi Naskhi menggunakan *Tinta Jiwa Langit*.

Setiap goresan kuas Empu diiringi perubahan aneh di sekitarnya. Kaligrafi Comic Sans pink perlahan kembali menjadi hitam elegan. Teks di laptop Dito kembali normal. Bahkan teks pada formulir yang sedang dipegang Bu Lurah kembali ke Times New Roman (meskipun Bu Lurah sekarang tampak sedikit… transparan?).

Akhirnya, setelah goresan terakhir `}` ditulis, semuanya kembali normal. Atau hampir normal. Kaligrafi Empu kini tampak sempurna, bahkan mungkin lebih indah dari sebelumnya, namun jika dilihat dari sudut tertentu, ada bayangan tipis `border: 1px dashed #ccc;` di sekelilingnya. Dito menemukan bahwa ia hanya bisa menengahkan elemen `div` jika ia sambil menyeruput teh melati. Dan Bu Lurah Estetika? Ia menghabiskan sisa harinya mencoba mengisi Formulir Laporan Kehilangan Opasitas Diri.

Empu Seratanjiwo menyimpan kembali *Tinta Jiwa Langit* miliknya, kali ini dengan sedikit rasa hormat baru terhadap kekuatan tak terduga di dunia. Mungkin, pikirnya, ada sedikit keindahan bahkan dalam kekacauan kode dan pixel. Sedikit saja. Asal jangan Comic Sans pink.

---
**Illustration:** "An elderly, traditional calligrapher (Empu Seratanjiwo) with a confused and slightly disgusted face, is meticulously writing CSS code like `{ font-family: inherit !important; }` using a traditional calligraphy brush and special glowing blue-black ink (Tinta Jiwa Langit) onto a large parchment. Beside him, a young, nerdy web developer (Dito Bingung) with messy hair and glasses nervously dictates the code from a laptop screen displaying CSS. In the background, a stern-looking female bureaucrat (Bu Lurah Estetika) is trying to measure the text on the parchment with a ruler, looking increasingly transparent. The calligraphy on the parchment is slowly changing back from bright pink Comic Sans to elegant black script, but faint dashed border lines (`border: 1px dashed #ccc;`) are visible around the text. The scene is absurd, mixing ancient art with modern code in a chaotic yet humorous way. Style: Whimsical, slightly surreal cartoon."