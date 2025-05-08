# Baterai Cadangan Dengan Pendapat Estetika

### Insiden Margin Negatif di Pagi Hari

Budi Santoso adalah pria yang percaya pada keteraturan. Bukan keteraturan jenis ‘semua kaos kaki harus berpasangan’—itu level amatir. Budi percaya pada keteraturan tingkat *Cascading Style Sheets*. Baginya, alam semesta, atau setidaknya apartemen studionya yang sempit, seharusnya mematuhi logika `padding`, `margin`, dan `border` yang jelas. Setiap objek harusnya terbungkus rapi dalam `div` metaforisnya sendiri, dengan `class` dan `id` yang deskriptif. Sarapan paginya, misalnya, jelas sebuah `div` dengan `id="sarapan-penting"` berisi elemen `<p class="roti-gandum">` dan `<span style="color: #FFD700; font-weight: bold;">telur mata sapi</span>`.

Maka, bisa dibayangkan betapa terusiknya Budi pagi itu ketika ia menemukan cangkir kopinya—sebuah elemen fundamental dalam `div#rutinitas-pagi`—terlihat memiliki `margin-left: -15px;`. Secara visual, cangkir itu tampak menjorok *ke dalam* meja, seolah-olah sebagian kecil volumenya memutuskan untuk bergabung dengan dimensi kayu lapis meja tersebut.

"Tidak mungkin," gumam Budi, mengucek matanya. Ia mendekat, mencoba "menginspeksi elemen" dengan jarinya. Cangkir itu terasa solid, posisinya normal. Tapi bayangannya, tata letaknya relatif terhadap tatakan… jelas salah. Itu melanggar *box model* fundamental! "Pasti ada *override* gaya dari suatu tempat," pikirnya panik. "Mungkin *user agent stylesheet* apartemen ini kacau."

Satu-satunya hal baru di apartemen itu adalah powerbank merek "Chameleon Power XG" yang sedang mengisi daya ponselnya di dekat meja. Benda itu dibelinya kemarin karena diskon besar-besaran dan janji kapasitas 50.000 mAh (yang Budi curigai lebih merupakan angka aspiratif ketimbang pengukuran teknis). Powerbank itu memiliki lampu indikator LED biru yang berkedip dengan ritme yang menurut Budi agak terlalu *erratic*, tidak seperti transisi CSS yang mulus.

### Properti Visual yang Tidak Diinginkan

Sepanjang hari, keanehan visual terus terjadi, selalu di sekitar area di mana Chameleon Power XG berada. Saat Budi sedang bekerja (mendesain ulang tombol *checkout* sebuah situs e-commerce untuk kelima kalinya minggu ini, karena `border-radius: 4px;` terasa *sedikit* lebih ramah pengguna daripada `3px`), ia menyadari pot kaktus mininya di meja kini menampilkan properti `filter: blur(2px);`. Kaktus itu sendiri baik-baik saja, tetapi pandangan Budi terhadapnya menjadi kabur, seolah ada lapisan buram virtual yang diterapkan khusus pada objek itu.

"Ini gila," desis Budi. "Siapa yang menulis CSS global seburuk ini? Tidak ada *namespacing*, tidak ada *scoping*? Apa mereka menggunakan `!important` pada `body *`?" Ia mencabut kabel USB dari powerbank. Seketika, kaktus itu kembali tajam. `filter: none;`. Budi menatap powerbank itu dengan curiga. Lampu birunya berkedip sekali, seolah menantang.

Ia mencoba bereksperimen. Dicolokkannya lagi. Kaktus kembali buram. Dicabut. Tajam. Dicolok. Buram. Ia mencoba mendekatkan stapler. Stapler itu tiba-tiba tampak memiliki `opacity: 0.7;`. Sebuah pulpen di dekatnya? Mendadak warnanya berubah dari hitam menjadi `#BADA55` (sebuah warna hijau kekuningan yang sangat tidak estetis).

"Baiklah, Chameleon Power XG," kata Budi pada benda mati itu. "Kau jelas mengintervensi *rendering engine* realitas lokal di apartemen ini. Aku tidak tahu bagaimana, tapi perilakumu seperti *stylesheet* pihak ketiga yang ditulis dengan buruk dan dimuat paling akhir."

Powerbank itu hanya berkedip. Mungkin sedikit lebih cepat kali ini? Atau itu hanya imajinasi Budi yang dipicu kafein dan kepanikan CSS?

### Debugging Dunia Nyata

Budi memutuskan pendekatan logis. Jika powerbank ini menerapkan gaya visual yang aneh, mungkin ada polanya. Mungkin ada *media query* yang terlibat? Apakah efeknya berubah tergantung jarak? Atau sudut pandang? Ia mulai memindahkan powerbank itu keliling ruangan, sambil memegang ponselnya (yang ironisnya, sedang diisi daya oleh sumber masalah).

Ketika powerbank diletakkan di dekat rak buku, buku-buku di rak paling atas tampak menerapkan `transform: rotate(3deg);`. Ketika ditaruh di lantai dekat pintu, gagang pintu logamnya seolah mendapat `box-shadow: 5px 5px 15px rgba(255, 0, 0, 0.8);`—bayangan merah menyala yang aneh.

"Ini tidak konsisten!" seru Budi frustrasi. "Tidak ada logika *selector specificity* yang jelas. Ini seperti seseorang belajar CSS dari tutorial tahun 2005 dan memutuskan untuk mengaplikasikannya pada fisika kuantum lokal."

Ia teringat sesuatu. Nama mereknya, "Chameleon Power". Bunglon. Berubah-ubah. Apakah ini fitur? Apakah di buku manual kecil yang sudah dibuangnya tertulis: "Peringatan: Dapat menyebabkan anomali visual minor pada objek di sekitarnya. Anggap saja sebagai fitur *augmented reality* pasif"? Kemungkinan besar tidak.

Budi mencoba mengingat-ingat ulasan produk yang dibacanya sebelum membeli. Ada satu ulasan bintang dua yang menyebutkan "lampu indikatornya kadang error dan bikin pusing". Budi mengabaikannya saat itu, menganggapnya sebagai keluhan pengguna awam yang tidak mengerti keindahan estetika LED biru. Tapi sekarang... 'error'? Mungkinkah 'error' itu bukan sekadar lampu kedip, tapi... kebocoran voltase halus yang mengganggu persepsi visualnya? Atau lebih buruk, mengganggu medan elektromagnetik lokal dengan cara yang *benar-benar* aneh?

### Pencerahan Cascade

Pikiran itu—bahwa ini mungkin bukan masalah CSS metafisik, melainkan masalah kelistrikan murahan—terasa begitu... *mundane*. Begitu tidak elegan. Tidak ada hubungannya dengan *specificity wars* atau perdebatan `flexbox` vs `grid`. Hanya sekadar produk cacat.

Untuk mengujinya, Budi mengambil multimeter tuanya. Dengan hati-hati, ia mencoba mengukur voltase output USB powerbank itu. Jarum multimeter bergetar hebat sebelum menetap di angka yang... sedikit di atas normal. Dan tidak stabil. Naik turun seperti grafik *real-time analytics* situs web yang sedang *down*.

Kemudian ia menyadari lampu indikator biru itu. Ritmenya tidak *erratic*. Itu adalah kode Morse yang sangat tidak efisien. Titik-titik dan garis-garis cahaya biru itu, jika diterjemahkan (dengan banyak asumsi dan imajinasi), tampak mengeja: `LOW... BATT... PLEASE... RECHARGE... SOON...`.

Ternyata, kapasitas 50.000 mAh itu memang lebih banyak harapan daripada kenyataan. Powerbank itu sekarat. Dan seperti banyak perangkat elektronik sekarat lainnya, ia mulai bertingkah aneh. Efek visual yang dilihat Budi? Mungkin hanya kombinasi dari listrik statis minor, kedipan lampu yang mengganggu retina, dan imajinasinya yang terlalu terlatih untuk melihat properti CSS di mana-mana. `margin-left: -15px;` pada cangkir? Mungkin hanya ilusi optik pagi hari sebelum kafein bekerja. Kaktus buram? Mungkin matanya lelah. Warna pulpen `#BADA55`? Bisa jadi memang pulpen promosi gratisan dengan tinta jelek.

Budi mencabut powerbank itu dari stopkontak dan ponselnya. Ia menatap benda itu. Bukan entitas jahat yang memaksakan `!important` pada alam semesta, hanya seonggok plastik dan lithium-ion berkualitas rendah. Rasanya antiklimaks.

Ia memutuskan untuk kembali bekerja. Tombol *checkout* itu tidak akan mendesain dirinya sendiri. Dan kali ini, ia akan memastikan `z-index`-nya diatur dengan benar, hanya untuk berjaga-jaga. Siapa tahu ada powerbank lain yang punya pendapat berbeda.

---
**Illustration:** "A frantic-looking web developer wearing thick glasses, peering intensely at a coffee cup that seems visually indented into the surface of a wooden table. Next to it, a cheap-looking powerbank named 'Chameleon Power XG' sits with a single blue LED blinking erratically. Floating around the developer's head are snippets of CSS code like `margin-left: -15px !important;` and `filter: blur(2px);`. The style should be cartoonish and slightly exaggerated, capturing the absurdity."