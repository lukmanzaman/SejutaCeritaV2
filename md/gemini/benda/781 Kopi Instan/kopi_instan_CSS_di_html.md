# Perang Properti Dan Secangkir Pagi

Baskoro Wibisono menatap layar monitornya dengan nanar. Bukan tatapan nanar seorang filsuf yang merenungi arti kehidupan semesta, melainkan tatapan nanar seorang web developer freelance yang baru saja menyaksikan portofolio klien terpentingnya berubah menjadi abstraksi digital yang lebih mirip hasil karya balita hiperaktif yang diberi akses tak terbatas ke palet warna neon dan fitur `transform: skew();`. Website "Kondefast", penyedia sanggul modern revolusioner ("Sanggul Cepat, Gaya Kilat!"), kini menampilkan gambar-gambar sanggul yang melayang acak, teks deskripsi yang tumpang tindih seperti kecelakaan kereta api tipografi, dan skema warna yang akan membuat bunglon paling berpengalaman pun pusing tujuh keliling.

"Ini pasti CSS-nya," gumam Baskoro, jemarinya menari panik di atas keyboard yang sudah mulai lengket oleh remah-remah biskuit dan tumpahan kopi samar. Di sebelahnya, cangkir bergambar tupai bermain ukulele mengepulkan aroma tajam. Isinya adalah kopi instan "Kilat Menyambar Pagi", sebuah merek lokal yang menjanjikan "Bangunkan Nenek Moyangmu!" pada kemasannya. Baskoro sudah menenggak tiga cangkir pagi itu. Peringatan kecil di bagian belakang sachet, yang dicetak dengan font ukuran mikroskopis, menyarankan dosis maksimum satu cangkir per siklus bulan purnama, sesuatu yang Baskoro anggap sebagai humor pemasaran belaka. Sama seperti saran "sajikan selagi hangat" yang jelas-jelas mustahil diikuti oleh orang yang dikejar tenggat waktu dan kepanikan.

Dia membuka *inspector tool* di perambannya, berharap menemukan baris kode jahat yang bertanggung jawab atas kekacauan visual ini. Mungkin sebuah titik koma yang hilang? Atau kurung kurawal yang kabur dari rumah? Tapi semua tampak… normal. Secara sintaksis, setidaknya. Secara estetika, ini adalah bencana yang membutuhkan tim ahli bedah digital dan mungkin seorang pengusir setan.

## Krisis Kode dan Kucing Biru

"Oke, tenang, Baskoro," katanya pada diri sendiri, meraih cangkir kopinya lagi. "Mari kita mulai dari yang paling dasar. Mungkin ada properti global yang mengacau."

Dia mengetikkan baris sakti pertama untuk diagnosis:

```css
* {
  border: 1px solid red !important;
}
```

Sebuah trik lama untuk melihat kotak pembatas setiap elemen. Di layar, website Kondefast kini terlihat seperti peta zona perang yang ditandai dengan garis merah menyala. Tapi saat dia menekan Enter, sesuatu yang aneh terjadi di luar jendela apartemennya. Kucing belang tiga milik Bu Sumi, tetangga sebelah yang terkenal galak, yang sedang berjemur manja di pagar balkon, tiba-tiba saja seluruh bulunya berubah menjadi warna... merah solid. Persis seperti properti `border` yang baru saja dia ketik. Kucing itu menatap bulunya sendiri dengan ekspresi bingung yang amat sangat, lalu melolong protes dengan nada yang tidak wajar.

Baskoro mengucek matanya. "Efek samping kurang tidur," gumamnya, menyeruput kopinya lagi. "Atau mungkin Bu Sumi mencoba tren pewarnaan bulu hewan peliharaan yang sedang viral itu."

Dia menghapus baris kode tadi dan mencoba memperbaiki warna latar belakang utama yang entah kenapa berubah jadi hijau lumut kusam.

```css
body {
  background-color: #FFFFFF; /* Putih bersih! */
}
```

Klik. Di luar, langit yang tadinya mendung kelabu tiba-tiba berubah menjadi putih menyilaukan, seolah seseorang mengganti bola lampu raksasa di angkasa dengan tipe LED paling terang. Beberapa burung yang sedang terbang tampak kebingungan dan mulai terbang mundur.

"Oke, ini mulai sedikit aneh," pikir Baskoro, jantungnya berdegup sedikit lebih kencang. Dia melirik cangkir kopinya. "Mungkin kopinya terlalu kuat?"

Dia memutuskan untuk mengabaikan keanehan eksternal dan fokus pada masalah utama: elemen yang melayang. Salah satu gambar sanggul "Primadona Pagi" melayang jauh ke sudut kanan atas, menutupi logo Kondefast.

"Mari kita paksa dia kembali," gumam Baskoro.

```css
.gambar-sanggul-primadona {
  float: none;
  position: relative;
  left: 0;
  top: 0;
}
```

*BRUK!*

Terdengar suara keras dari arah dapur. Baskoro melompat dari kursinya. Lemari esnya, yang tadinya berdiri tenang di sudut, kini telah bergeser sekitar setengah meter ke kiri, menabrak dispenser air hingga terguling dan menciptakan genangan kecil di lantai linoleum. Posisi barunya tampak sangat... *relative*, dan jelas tidak *float*.

"Ini tidak mungkin..." bisik Baskoro. Keringat dingin mulai membasahi pelipisnya.

## Telepon dari Ratu Sanggul

Ponselnya berdering nyaring, memecah keheningan yang tegang. Nama "Nyonya Puspita Kencana - Kondefast" berkedip di layar. Baskoro menelan ludah, lalu mengangkatnya dengan tangan sedikit gemetar.

"BASKORO!" Suara Nyonya Puspita melengking dari seberang sana, cukup keras untuk membuat daun telinga Baskoro bergetar. "Website kita! Ini bencana! Pelanggan menelepon, mereka bilang sanggul pesanan mereka tiba-tiba terbang keluar jendela!"

"Terbang keluar... jendela?" Baskoro mengulang, mencoba mencerna informasi itu.

"Iya! Terbang! Melayang seperti balon udara! Salah satu pelanggan saya, istri Pak Lurah, bilang sanggul 'Anggun Senja'-nya sekarang tersangkut di antena parabola tetangga! Dia menyalahkan saya! Dia bilang ini pasti karena saya pakai teknologi sanggul anti-gravitasi ilegal!"

"Anti-gravitasi?" Baskoro melirik kode CSS-nya. Dia memang sempat mencoba `position: absolute;` dan `z-index: 9999;` pada beberapa elemen gambar. Mungkinkah...? Tidak, itu tidak masuk akal.

"Dan warnanya! Kenapa semua jadi... norak begini? Saya minta palet warna elegan, Baskoro! Elegan! Seperti sutra Thailand di bawah sinar rembulan! Bukan seperti muntahan pelangi setelah pesta diskon cat tembok!" Nyonya Puspita terisak dramatis. "Ini lebih buruk dari waktu server kita diretas oleh kelompok pecinta rajutan radikal tahun lalu!"

"Saya sedang menanganinya, Nyonya Puspita," kata Baskoro, mencoba terdengar tenang dan kompeten, padahal di dalam hatinya dia sedang mempertimbangkan untuk pindah ke pedalaman hutan dan hidup sebagai petapa digital. "Ini sepertinya ada masalah... *caching* di *browser* global. Atau mungkin... suar matahari?"

"Jangan beri saya alasan teknis, Baskoro! Perbaiki saja! Kondefast punya reputasi! Saya tidak mau dikenal sebagai 'Ratu Sanggul Terbang Tak Terkendali'!" Klik. Telepon ditutup.

## Eksperimen CSS yang Semakin Liar

Ditinggal sendirian dengan kepanikannya dan sisa kopi yang mulai dingin, Baskoro merasa terpojok. Dia harus mencoba sesuatu yang drastis. Bagaimana jika ini bukan salah CSS-nya, tapi salah *font*? Kadang-kadang font yang korup bisa menyebabkan *rendering* yang aneh.

Dia memutuskan untuk mengganti semua font menjadi sesuatu yang pasti aman dan tersedia di mana-mana. Sesuatu yang... sederhana.

```css
* {
  font-family: 'Comic Sans MS', cursive, sans-serif !important;
}
```

Dia tahu ini adalah dosa besar di dunia desain web, setara dengan memakai kaus kaki dengan sandal jepit ke acara pernikahan kerajaan. Tapi keadaan darurat membutuhkan tindakan darurat.

Segera setelah dia menyimpan perubahan itu, koran pagi yang tergeletak di meja kopinya secara ajaib mengubah semua jenis hurufnya menjadi Comic Sans. Judul berita utama "Krisis Ekonomi Global Mengancam" kini tampak seperti undangan pesta ulang tahun anak TK. Bahkan iklan baris tentang penjualan tanah kuburan terlihat ceria dan tidak pada tempatnya.

"Baiklah," kata Baskoro pada dirinya sendiri, sambil menatap koran Comic Sans dengan ngeri. "Ini sudah pasti bukan kebetulan."

Dia menatap cangkir kopinya. "Kilat Menyambar Pagi". Bangunkan Nenek Moyangmu. Mungkin slogan itu lebih literal dari yang dia kira. Dia teringat peringatan kecil di belakang sachet. Dengan tangan gemetar, dia mengambil sachet kosong dari tempat sampah. Membutuhkan kaca pembesar darurat (yang untungnya dia punya untuk memeriksa *pixel-perfect*) untuk membacanya:

*"Peringatan: Konsumsi berlebihan dapat menyebabkan sinkronisasi sementara antara korteks serebral pengguna dengan matriks realitas lokal melalui emisi partikel sub-kuantum tak stabil yang dipicu oleh kafein sintetis tipe-Zeta. Efek samping mungkin termasuk namun tidak terbatas pada: perubahan warna mendadak pada fauna domestik, pergeseran properti spasial objek rumah tangga, manipulasi tipografi lingkungan, anomali cuaca lokal, dan/atau sanggul terbang. Jika Anda mengalami salah satu gejala ini saat melakukan aktivitas berbasis logika abstrak (misalnya, coding, mengisi teka-teki silang, memikirkan pajak), segera hentikan konsumsi dan minum teh herbal."*

"Teh... herbal?" Baskoro merasa perutnya mual membayangkannya. Dia benci teh herbal. Rasanya seperti air rendaman kaus kaki bekas berkebun.

## Momen Pencerahan Teh Herbal

Tapi dia kehabisan pilihan. Dan yang lebih penting, dia kehabisan kopi "Kilat Menyambar Pagi". Dengan enggan, dia menuju dapur, menghindari genangan air dispenser dan lemari es yang berdiri canggung di tengah ruangan. Dia menemukan sekotak teh chamomile yang sudah berdebu di sudut lemari, mungkin hadiah dari bibinya bertahun-tahun lalu.

Sambil menunggu air mendidih (yang anehnya memakan waktu lebih lama dari biasanya, seolah hukum termodinamika juga sedang terkena *bug*), dia melirik ke luar jendela. Kucing Bu Sumi masih berwarna merah menyala, tapi setidaknya dia sudah berhenti melolong dan mulai menjilati bulunya dengan pasrah. Langit sudah tidak seputih tadi, kembali ke warna abu-abu normal Kota Gerimis Abadi.

Dia menyeduh teh itu, aromanya yang lembut terasa aneh di hidungnya yang sudah terbiasa dengan aroma kopi yang membakar. Dia menyesapnya sedikit. Rasanya... yah, seperti air rendaman kaus kaki bekas berkebun. Tapi begitu cairan hangat itu menyentuh tenggorokannya, dia merasakan sesuatu yang aneh. Semacam... ketenangan. Denyut panik di kepalanya mereda.

Dia kembali ke komputernya. Website Kondefast masih berantakan. Tapi sekarang, dia melihatnya dengan cara berbeda. Bukan sebagai masalah CSS murni, tapi sebagai kanvas realitas yang sedang dia lukis secara tidak sengaja dengan kuas kafein Zeta.

"Jika aku bisa mengacaukannya dengan CSS," pikirnya, "mungkin aku bisa memperbaikinya dengan CSS juga?"

Dia membuka editor kodenya lagi. Kali ini, dia tidak panik. Dia menuangkan sisa teh chamomile ke tenggorokannya, mengabaikan rasanya.

## Penjinakan Realitas dengan Sintaks

Pertama, dia mencoba sesuatu yang sederhana. Dinding kamarnya, entah sejak kapan, berubah menjadi ungu polkadot. Mungkin efek samping dari properti `background-image` yang salah ketik tadi.

Dia mengetik dengan hati-hati, sambil memastikan tidak ada kopi di dekatnya:

```css
body {
  background-color: #FAFAFA; /* Warna dinding asli... semoga */
}
```

Klik. Dinding kamarnya kembali ke warna krem kusam yang familiar. Baskoro tersenyum tipis. Ini berhasil.

Sekarang, tantangan sebenarnya: website Kondefast dan efek samping globalnya. Bagaimana cara mengembalikan semuanya tanpa sengaja mengubah walikota menjadi kodok atau membuat Sungai Ciliwung mengalir mundur?

Dia butuh solusi universal. Sebuah *reset* besar-besaran. Dia teringat properti CSS yang jarang dipakai tapi sangat kuat.

Dia menarik napas dalam-dalam, memastikan secangkir teh chamomile ada dalam jangkauan untuk menetralkan efek samping jika diperlukan. Lalu, dia mengetikkan mantra pamungkas:

```css
* {
  all: revert !important;
}
```

Properti `all: revert;` pada dasarnya memerintahkan setiap elemen untuk kembali ke gaya *default* *user-agent*, mengabaikan semua gaya dari *stylesheet*. Secara teori, ini akan membuat website tampak sangat polos, tapi setidaknya tidak kacau balau. Dan mungkin, hanya mungkin, ini akan me-reset efek samping di dunia nyata juga.

Dia menekan Enter dengan mata terpejam.

Sunyi.

Dia membuka matanya perlahan. Di layar, website Kondefast kini tampil... sangat dasar. Teks hitam di latar putih, gambar-gambar tersusun rapi dari atas ke bawah. Tidak ada warna, tidak ada layout mewah, tidak ada sanggul terbang. Hanya konten mentah.

Dia melirik ke luar jendela. Langit normal. Kucing Bu Sumi... yah, warnanya masih agak kebiru-biruan pudar di beberapa bagian, seolah pewarna merahnya luntur tidak merata. Tapi setidaknya dia tidak lagi merah menyala.

Dia memeriksa ponselnya. Tidak ada panggilan panik dari Nyonya Puspita. Mungkin sanggul-sanggul itu sudah mendarat kembali ke bumi. Atau mungkin Nyonya Puspita sedang terlalu sibuk menjelaskan kepada istri Pak Lurah kenapa sanggulnya sekarang berbau seperti antena parabola.

Di dapurnya, lemari es masih berdiri di tempat yang salah, dan genangan air masih ada. Rupanya `all: revert;` tidak berlaku untuk objek fisik yang sudah terlanjur bergeser. Beberapa *bug* memang persisten.

## Resolusi (Sementara) dan Sisa Warna

Baskoro menghela napas lega. Krisis tampaknya telah teratasi, atau setidaknya diturunkan levelnya dari "kiamat CSS kosmik" menjadi "perlu sedikit bersih-bersih dan mungkin konsultasi dengan ahli fisika kuantum".

Dia mengirim email singkat ke Nyonya Puspita: "Masalah server caching global telah teratasi. Website kembali fungsional, sedang dalam proses restorasi estetika. Mohon bersabar." Dia sengaja tidak menyebut soal kopi, partikel Zeta, atau kucing biru. Beberapa hal lebih baik disimpan sebagai rahasia dapur developer.

Dia membuang sisa teh chamomile ke wastafel dan memandang sachet kosong "Kilat Menyambar Pagi" dengan campuran rasa takut dan hormat. Mungkin dia akan menyimpannya sebagai pengingat. Atau mungkin menggunakannya sebagai senjata pamungkas jika suatu saat nanti perlu memindahkan lemari berat tanpa bantuan.

Untuk saat ini, dia memutuskan akan beralih ke air putih saja. Dan mungkin mulai belajar JavaScript. Katanya, itu lebih aman. Kecuali jika ada merek minuman energi baru bernama "Node.js Nuklir" yang harus diwaspadai. Di dunia ini, kau tak pernah tahu. Kucing Bu Sumi yang kebiruan di luar sana adalah bukti nyatanya.

---
**Illustration:** "A chaotic office scene. A stressed web developer, Baskoro, stares in horror at his computer screen displaying a glitched website. Around him, reality warps according to CSS code: a bright blue cat yowls on the windowsill (`color: blue`), his refrigerator has visibly shifted (`margin-left: 20px`), and a newspaper on his desk has all its text in Comic Sans (`font-family: 'Comic Sans MS'`). An empty, brightly colored instant coffee sachet labeled 'Kilat Menyambar Pagi' lies near his keyboard. The overall style is absurdist cartoonish, capturing the panic and surreal humor."