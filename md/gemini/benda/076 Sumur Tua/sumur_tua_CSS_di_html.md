# Pergulatan Gaya di Tepi Sumur Keramat

## Debugging dengan Aroma Lumut

Baskoro Aji Nugroho, atau yang lebih suka dipanggil "Ban" (karena menurutnya lebih efisien dan hemat suku kata), sedang berada di ambang krisis keputusasaan tingkat menengah ke atas. Bukan karena deadline klien yang mendekat seperti asteroid menuju bumi prasejarah, bukan pula karena kopi instan sachet ketiganya pagi itu terasa seperti air bekas cucian kaos kaki atlet maraton. Masalahnya jauh lebih spesifik, jauh lebih *aneh*, dan berbau... lumut basah.

Setiap kali Ban mencoba mengkompilasi kode CSS untuk situs web terbaru kliennya—sebuah toko online yang menjual pernak-pernik berbahan dasar batok kelapa daur ulang dengan harga yang membuat dompet menangis—sesuatu yang ganjil terjadi. `div` yang seharusnya berada manis di tengah (`margin: auto;`) malah melipir malu-malu ke pojok kanan atas seolah takut ketahuan. Gambar produk batok kelapa yang tadinya jernih (`filter: none;`) mendadak memiliki efek *sepia* dengan *vignette* kehijauan (`filter: sepia(70%) brightness(80%) contrast(120%) hue-rotate(90deg);`), membuatnya tampak seperti artefak kuno yang baru digali dari rawa-rawa. Dan yang paling menjengkelkan, *font* yang seharusnya 'Montserrat' yang modern dan bersih, berubah menjadi sesuatu yang mirip tulisan cakar ayam seorang dokter yang sedang dikejar waktu sambil naik kuda (`font-family: 'Wingdings' !important;`? Serius?).

Semua ini hanya terjadi ketika Ban bekerja di teras belakang rumah kontrakannya yang baru, sebuah bangunan semi-permanen dengan cat yang mengelupas dan atap yang kadang bocor saat gerimis manja. Teras itu menghadap langsung ke sebuah sumur tua yang ditumbuhi lumut tebal dan tampak lebih cocok menjadi properti film horor anggaran rendah daripada sumber air bersih.

"Ini tidak masuk akal," gumam Ban pada laptopnya, yang layarnya kini menampilkan halaman web batok kelapa yang tampak seperti baru saja selamat dari kiamat digital. "Bagaimana bisa sebuah struktur batu bata dan air keruh mengacaukan *Cascading Style Sheets*? Apa sumur ini punya *built-in preprocessor* SASS yang rusak parah?"

## Teori Resonansi Struktural Hipertekstual Pak Sobirin

Ketukan pelan di pagar bambu reyot menginterupsi monolog putus asa Ban. Sosok Pak Sobirin, tetangga sebelah sekaligus penjaga tak resmi sumur keramat (meskipun tidak ada yang tahu siapa yang mengkeramatkannya), muncul dengan senyum penuh teka-teki dan sebatang rokok kretek yang menyala di sudut bibirnya.

"Pagi, Mas Ban. Tampaknya sedang khusyuk sekali menatap layar bercahaya itu," sapa Pak Sobirin. Suaranya serak dan berderak, seperti kerikil yang digiling pelan.

"Pagi, Pak," jawab Ban, mencoba menyembunyikan kepanikannya. "Cuma kerjaan biasa, Pak. Kode-kode ini kadang suka ngambek."

Pak Sobirin terkekeh pelan. "Ngambek, ya? Atau mungkin... *beresonansi*?"

Ban mengangkat alis. "Beresonansi? Maksud Bapak?"

"Sumur itu, Mas," Pak Sobirin menunjuk dengan dagunya ke arah bangunan batu tua itu. "Bukan sumur biasa. Dia punya... *frekuensi*. Getaran purba. Mungkin saja getarannya itu tidak cocok dengan *gelombang digital* dari alat Mas Ban."

Ban hampir tersedak kopinya. "Getaran purba? Gelombang digital? Pak, ini CSS, bukan siaran radio AM."

"Ah, anak muda," Pak Sobirin mengembuskan asap rokok membentuk cincin-cincin kecil yang anehnya tampak stabil di udara lembap pagi itu. "Kalian pikir semua bisa dijelaskan dengan logika 'nol' dan 'satu'. Padahal alam semesta ini penuh dengan... *tag* yang belum terdefinisi. Sumur itu, dia semacam... *root element* untuk area ini. Semua *styling* di sekitarnya harus tunduk padanya. Mungkin kode Mas Ban terlalu... *!important*," Pak Sobirin mengucapkan kata terakhir dengan penekanan aneh, seolah itu adalah mantra kuno.

Ban menatap Pak Sobirin, lalu ke sumur, lalu kembali ke laptopnya yang menampilkan *font* Wingdings. Teori Pak Sobirin sama sekali tidak masuk akal. Absurd. Gila. Tapi... entah kenapa, di tengah kekacauan kode dan aroma lumut ini, teori itu terasa... mungkin? Mungkin sumur ini adalah *bug* dalam matriks lokal? Atau mungkin Pak Sobirin diam-diam adalah *sysadmin* alam semesta yang menyamar jadi pensiunan?

"Jadi," kata Ban pelan, mencoba memproses. "Bapak bilang sumur ini... meng-override CSS saya?"

"Bisa dibilang begitu," angguk Pak Sobirin. "Dia punya *stylesheet* sendiri. Sangat *legacy*. Mungkin dibangun pakai... batu dan doa." Ia terdiam sejenak, matanya menerawang. "Atau mungkin tabel. Zaman dulu orang suka pakai tabel untuk *layout*."

## Eksperimen Gaya dan Ember Keramat

Terinspirasi oleh absurditas percakapan dengan Pak Sobirin, atau mungkin hanya karena sudah benar-benar putus asa, Ban memutuskan melakukan eksperimen. Dia menyalin kode CSS-nya ke dalam *text editor* di ponselnya, lalu berjalan menjauh dari sumur, ke teras depan rumah. Dia menekan tombol *compile*. Hasilnya? Sempurna. `div` di tengah, gambar jernih, *font* Montserrat yang elegan.

Dia kembali ke teras belakang, mendekat ke sumur. *Compile* lagi. Hasilnya? Kekacauan visual batok kelapa kembali terjadi. Bahkan kali ini, tombol "Beli Sekarang" tampak bergetar samar (`animation: subtle-trembling 0.5s infinite;`) dan *background color* halaman berubah menjadi hijau lumut pudar (`background-color: #8FBC8F; /* DarkSeaGreen versi sumur? */`).

"Oke, ini gila," gumam Ban. Dia menatap sumur itu lekat-lekat. Di bibir sumur, tergeletak sebuah ember kayu tua yang lapuk, diikat dengan tali tambang yang sudah berserabut. Sebuah ide gila, terinspirasi oleh omongan *root element* dan *legacy stylesheet* Pak Sobirin, muncul di benaknya.

"Pak Sobirin!" panggil Ban. "Boleh saya pinjam ember itu sebentar?"

Pak Sobirin, yang sedang asyik mengamati pola lumut di dinding sumur, menoleh. "Ember keramat? Untuk apa, Mas?"

"Saya mau coba... *debugging*," jawab Ban samar.

Dengan hati-hati, Ban mengambil ember itu. Bagian dalamnya lembap dan berbau tanah. Dia membuka *text editor* di laptopnya, lalu dengan jari gemetar, mengetikkan sesuatu yang benar-benar tidak pernah diajarkan di kursus *web development* mana pun:

```css
/* Sumur Tua Legacy Override Stylesheet - Emergency Fix */
#sumur-keramat {
  resonance-frequency: stable;
  digital-wave-interference: none !important;
  legacy-layout-engine: flexbox; /* Coba paksa pakai flexbox, siapa tahu ngerti */
  moss-filter-effect: disabled;
  font-family-override: 'Montserrat', sans-serif;
  margin-auto-enforcement: true;
  background-color-influence: neutral;
}

/* Semoga ini bekerja... atau setidaknya tidak membuat laptopku meledak */
```

Dia menyalin kode itu, lalu (dan ini bagian paling gilanya) menempelkan secarik kertas kecil berisi cetakan kode tersebut ke bagian dalam ember kayu lapuk itu menggunakan sisa selotip yang ada di tas laptopnya. Rasanya seperti melakukan ritual pengusiran setan digital.

Dia meletakkan kembali ember itu di bibir sumur, persis di posisi semula. Lalu, dengan napas tertahan, dia kembali ke laptopnya dan menekan tombol *compile*.

Keajaiban (atau mungkin kebetulan statistik yang sangat aneh) terjadi.

Halaman web batok kelapa itu tampil... normal. Sempurna. `div` di tengah, gambar jernih, *font* Montserrat. Tidak ada *sepia*, tidak ada Wingdings, tidak ada getaran misterius. Seolah-olah sumur itu baru saja membaca dan mematuhi *stylesheet* darurat yang ditempelkan di embernya.

Ban menatap layar, lalu ke sumur, lalu ke Pak Sobirin yang tersenyum penuh arti.

"Sudah saya bilang, Mas," kata Pak Sobirin. "Semua ini soal *kompatibilitas gaya*."

Ban tidak tahu harus tertawa atau menangis. Dia baru saja men-debug sebuah sumur tua menggunakan CSS yang ditempel di ember. Kliennya tidak akan pernah percaya ini. Mungkin sebaiknya memang jangan diceritakan. Cukup kirim tagihannya saja, dengan tambahan biaya "konsultasi arsitektur gaya lingkungan".

Sejak hari itu, Ban selalu memastikan ember keramat itu tetap di tempatnya, dengan secarik kertas berisi kode CSS darurat yang tersembunyi di dalamnya. Terkadang, jika angin bertiup kencang, dia bersumpah bisa mendengar suara samar dari arah sumur, seperti desisan *minifier* CSS yang sedang bekerja lembur. Atau mungkin itu hanya suara air. Siapa yang tahu pasti di dunia yang *layout*-nya bisa dipengaruhi oleh sumur tua?

---
**Illustration:** "A frustrated programmer in a worn t-shirt frantically typing on a laptop next to an ancient, moss-covered well. Ghostly, semi-transparent website elements (buttons, images of coconuts, chunks of text in Wingdings font) are visibly drifting from the laptop screen towards the dark opening of the well. An old man with a knowing smile and a kretek cigarette watches from the background. The overall style is quirky, slightly cartoonish, and absurd."