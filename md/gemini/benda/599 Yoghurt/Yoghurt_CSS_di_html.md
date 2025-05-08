# Krisis Sintaksis Probiotik

Karmuji bin Sukonto menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi pembacaan surat wasiat dari paman kaya yang terlupakan, atau mungkin saat mencoba memutuskan apakah bintik di langit-langit itu jamur atau hanya bayangan yang sangat meyakinkan. Di layarnya, sebuah halaman web yang seharusnya menampilkan keagungan pola wallpaper dinding era 70-an—permintaan spesifik dari kliennya, "Asosiasi Pelestari Motif Lancip Oranye Kecoklatan" (APMLOK)—justru menampilkan sesuatu yang lebih mirip hasil karya seni instalasi seorang balita yang diberi akses tak terbatas ke cat jari berwarna pastel dan lem super.

Elemen-elemen `<div class="wallpaper-swatch">` yang seharusnya berjajar rapi seperti pasukan semut yang sangat disiplin, kini mengambang acak, beberapa bahkan tumpang tindih dengan cara yang menentang hukum fisika digital dan selera desain yang baik. Palet warna coklat tanah, emas pudar, dan hijau alpukat yang telah susah payah ia kurasi, kini diselingi bercak-bercak merah muda pucat yang mencurigakan, warna yang mengingatkannya pada... sesuatu yang baru saja ia konsumsi.

"Ini tidak mungkin," gumam Karmuji, mengusap pelipisnya yang mulai berdenyut. "Marginnya sudah benar. Float-nya sudah di-clear. Posisi relatifnya sudah absolut... atau absolutnya sudah relatif? Sial!"

Ia menekan F12, membuka panel Developer Tools dengan gerakan yang sudah mendarah daging. Tab 'Elements' dan 'Styles' terbuka, menampilkan hutan belantara kode CSS yang seharusnya ia kuasai seperti punggung tangannya sendiri. Namun, yang ia temukan justru membuatnya semakin bingung.

```css
.wallpaper-swatch {
  display: block;
  width: 150px;
  height: 150px;
  margin: 10px;
  float: left; /* Ini seharusnya bekerja! */
  position: relative; /* Kenapa jadi relatif?! */
  background-color: var(--wallpaper-brown);
  border: 1px solid var(--wallpaper-gold);
  /* Properti aneh mulai muncul di sini */
  transition: transform 0.5s ease-in-out; /* Sejak kapan ada transisi? */
  transform: translate(17.3px, -8.9px) rotate(3deg); /* HAH?! */
  box-shadow: 3px 3px 5px rgba(255, 218, 233, 0.7); /* Warna bayangan ini... */
  fermentation-status: gently-bubbling; /* APA PULA INI?! */
}

/* Ditambahkan secara misterius */
body {
  background-color: #FFFCF8 !important; /* Warna latar jadi seperti... susu? */
  font-family: 'Comic Sans MS', cursive !important; /* TIDAK! KLIEN AKAN MEMBUNUHKU! */
}

/* Override yang tidak bisa dijelaskan */
:root {
  --wallpaper-brown: #EAD5E6; /* Ini bukan coklat! Ini... pink pucat! */
  --wallpaper-gold: #FFB6C1; /* Light Pink?! */
  --creamy-pink: #FFDAE9; /* Ini satu-satunya yang benar, ironisnya */
}
```

"Fermentation-status?" Karmuji membacanya keras-keras, seolah mengucapkan kata itu akan membuatnya lebih masuk akal. "Gently-bubbling? Sejak kapan CSS punya properti biokimia?" Matanya menyipit, meneliti kode itu baris demi baris. "Dan kenapa semua warna coklat dan emas berubah jadi variasi pink pucat? Kecuali `--creamy-pink` yang memang sengaja kuatur begitu untuk... tombol 'Donasi Sekarang' yang belum jadi?"

Ia mencoba menghapus properti-properti aneh itu, mengubah nilai warna kembali ke `#A0522D` (Sienna Brown) dan `#FFD700` (Gold) yang semestinya. Ia menekan Ctrl+S, lalu F5 untuk me-refresh halaman.

Tidak ada yang berubah. Atau lebih tepatnya, *berubah lagi*.

Kini, elemen-elemen `<div class="wallpaper-swatch">` itu mulai berdenyut lembut, membesar dan mengecil dengan ritme yang aneh, hampir seperti organisme hidup. Warna latar belakang `body` kini memiliki gradien halus dari putih susu ke pink pucat. Dan yang paling mengerikan, font Comic Sans MS itu kini berkedip-kedip.

"Ini pasti gara-gara cache," desis Karmuji, membuka pengaturan browser dan mengklik 'Clear Browsing Data' dengan brutalitas seorang algojo. Ia memilih 'All time', mencentang semua kotak, dan menekan tombol 'Clear data' seolah itu adalah tombol peluncuran rudal nuklir yang akan mengakhiri penderitaannya.

Halaman di-refresh.

Animasi denyutan menjadi lebih cepat. Font Comic Sans MS kini disertai efek `text-shadow` berwarna pelangi. Sebuah properti baru muncul di `.wallpaper-swatch`: `lactic-acid-level: increasing;`.

Karmuji mengerang. Ia menyandarkan kepalanya ke meja, di antara keyboard yang agak lengket dan sebuah wadah yoghurt stroberi setengah kosong yang terlupakan. Aroma manis asam samar menguar.

Tunggu sebentar. Lengket? Yoghurt?

## Intervensi Tetangga dan Teori Konspirasi Probiotik

Pintu apartemennya diketuk dengan pola ritmis yang khas: tiga ketukan cepat, jeda, dua ketukan lambat, jeda panjang, satu ketukan sangat keras. Itu pasti Bu Parmi, tetangga sebelah yang memiliki jadwal kunjungan tak terduga yang lebih akurat daripada jam atom, terutama jika indra keenamnya mendeteksi aroma keputusasaan atau kopi yang baru diseduh.

Karmuji, dengan enggan, bangkit dari kursinya. Kakinya tersandung kabel charger laptop yang melintang seperti ular piton malas di lantai. "Ya, Bu?" sahutnya sambil membuka pintu sedikit.

Bu Parmi, seorang wanita dengan rambut disasak tinggi yang tampaknya menentang gravitasi dan mengenakan daster bermotif bunga matahari ukuran jumbo, tersenyum lebar. Di tangannya tergenggam sebuah mangkuk kecil berisi... sesuatu berwarna putih kekuningan.

"Mas Karmuji, kelihatan pucat pasi kayak cucian kurang deterjen," sapanya riang. "Ini, Ibu bawain puding tape singkong. Katanya bagus buat pencernaan dan inspirasi."

Karmuji menatap puding itu dengan curiga. "Terima kasih, Bu. Tapi saya lagi... sibuk."

"Sibuk apa toh? Komputernya ngambek lagi?" Bu Parmi mencoba mengintip ke dalam apartemen Karmuji yang remang-remang dan berantakan. "Kemarin Ibu lihat Mas Karmuji makan yoghurt stroberi itu sambil mencet-mencet keyboard. Hati-hati lho, Mas. Yoghurt itu bukan sembarang yoghurt."

Karmuji membeku. "Maksud Ibu?"

"Itu yoghurt spesial dari sepupu jauh Ibu," Bu Parmi berbisik konspiratif, mendekatkan wajahnya. "Dia kerja di lab, katanya yoghurt itu pakai kultur bakteri super. Namanya Laktobasilus... apa gitu, pokoknya yang galak. Katanya bisa bikin tembok joget kalau difermentasi kelamaan di suhu ruangan."

Karmuji menelan ludah. Tembok joget? Dia melirik ke arah monitornya, di mana kotak-kotak wallpaper kini tampak melakukan gerakan yang bisa diinterpretasikan sebagai tarian cha-cha minimalis.

"Sepupu Ibu bilang," lanjut Bu Parmi, matanya berbinar, "bakteri itu cerdas. Bisa merespon lingkungan. Makanya nggak boleh ditaruh dekat barang elektronik yang rumit. Takutnya nanti bakterinya ikut mikir, terus korslet."

"Korslet?" ulang Karmuji, otaknya mencoba memproses informasi absurd ini. Bakteri cerdas? Merespon lingkungan? Mempengaruhi elektronik? Ini terdengar seperti plot film fiksi ilmiah kelas B yang dibintangi aktor laga yang karirnya sudah meredup.

"Iya! Atau mungkin... terinspirasi?" Bu Parmi mengangkat bahu. "Sepupu Ibu juga bilang, waktu dia coba bikin program sederhana di dekat inkubator yoghurtnya, programnya malah bikin puisi tentang keju."

Karmuji menatap wadah yoghurt setengah kosong di mejanya. Beberapa hari yang lalu, saat sedang frustrasi dengan bug JavaScript yang bandel, ia memang tidak sengaja menyenggol wadah itu. Sedikit yoghurt tumpah ke sela-sela tombol keyboard sebelah kanan—area tombol panah dan numpad. Ia membersihkannya sekadarnya, berpikir itu hanya insiden lengket biasa.

Tapi sekarang... Fermentation-status? Lactic-acid-level? Warna pink pucat yang sama persis dengan yoghurt stroberi itu? Font Comic Sans yang ceria dan kekanak-kanakan, mungkin refleksi dari sifat 'ceria' bakteri probiotik?

Ini gila. Ini benar-benar gila. Tapi di dunia di mana klien menginginkan website khusus untuk pola wallpaper lancip oranye kecoklatan, mungkin kegilaan seperti ini adalah satu-satunya penjelasan yang logis.

"Bu," kata Karmuji pelan, matanya terpaku pada wadah yoghurt. "Apakah yoghurt itu... punya nama?"

Bu Parmi mengerutkan kening, berpikir keras. "Hmm, sepupu Ibu kalau nggak salah nyebutnya Strain 7b. Atau dia manggilnya 'Bulgar' aja, biar akrab katanya."

Bulgar. Strain 7b. Laktobasilus Delbrueckii subsp. Bulgaricus. Bakteri yang kini, tampaknya, telah memutuskan untuk berkarir sebagai front-end developer.

## Operasi Penyelamatan Kode: Pendekatan Diplomatik dan Deterjen

Karmuji mengucapkan terima kasih (dan menolak puding tape singkong dengan sopan), lalu menutup pintu dengan pikiran berkecamuk. Ia kembali ke kursinya, menatap layar dengan perspektif baru yang mengerikan. Ia tidak sedang melawan bug. Ia sedang berhadapan dengan entitas biologis mikroskopis yang memiliki opini kuat tentang desain web.

Fokusnya selama ini salah. Membersihkan cache, mengganti framework, bahkan memaki monitor tidak akan berhasil. Ia perlu bernegosiasi. Atau setidaknya, mencoba memahami apa yang diinginkan oleh 'Bulgar'.

"Oke, Bulgar," Karmuji mulai berbicara pada monitor, merasa sangat konyol. "Aku tahu kau di sana. Entah bagaimana caranya, kau mempengaruhi kode CSS-ku. Aku menghargai... inisiatifmu? Tapi klienku, APMLOK, mereka sangat spesifik soal warna coklat dan emas. Mereka tidak akan suka warna pink yoghurt stroberi, percayalah."

Tidak ada jawaban, tentu saja. Hanya kotak-kotak wallpaper yang kini bergerak membentuk pola spiral lambat.

Karmuji mencoba pendekatan lain. Ia membuka file CSS-nya lagi. Dengan jari gemetar, ia menambahkan komentar.

```css
/* Dear Strain 7b / Bulgar, */
/* Mohon kembalikan warna coklat (#A0522D) dan emas (#FFD700). */
/* Klien sangat konservatif soal warna. */
/* Comic Sans MS juga... kurang cocok untuk tema wallpaper 70-an. */
/* Mungkin kita bisa kompromi? Bagaimana dengan font Papyrus? */
/* Hormat saya, */
/* Karmuji - Manusia yang Membutuhkan Pekerjaan Ini */
```

Ia menyimpan file itu. Menahan napas. Me-refresh halaman.

Untuk sesaat, tidak ada yang terjadi. Lalu, tiba-tiba, seluruh teks di halaman berubah menjadi Wingdings. Kotak-kotak wallpaper kini berputar dengan kecepatan sangat tinggi, menciptakan efek hipnotis yang memusingkan. Sebuah properti baru muncul: `mood: highly-agitated;`.

"Oke, oke! Tidak Wingdings! Tidak Papyrus!" seru Karmuji panik. "Aku tarik kembali soal Papyrus! Kita bisa pakai Helvetica! Atau Arial! Sesuatu yang... netral!"

Ia buru-buru mengedit komentarnya, menghapus saran font alternatif dan menambahkan permintaan maaf. Ia menyimpan dan me-refresh lagi.

Font kembali ke Comic Sans MS, tapi kali ini ukurannya menjadi sangat besar, memenuhi seluruh layar. Properti `mood` berubah menjadi `passive-aggressive;`.

Karmuji mengacak-acak rambutnya. Diplomasi gagal total. Mungkin ia harus mencoba pendekatan yang lebih... fisik?

Ia teringat tumpahan yoghurt di keyboard. Mungkinkah itu portalnya? Titik masuk bagi pengaruh Bulgar ke dalam sistem digitalnya?

Dengan tekad baru, Karmuji meraih botol semprot berisi cairan pembersih serbaguna (yang ironisnya beraroma lemon, mungkin akan memicu perang antar-rasa di level mikrobiologi) dan sekotak cotton bud. Ia mulai membersihkan keyboardnya dengan cermat, menggosok setiap sela di antara tombol panah dan numpad.

"Maaf, Bulgar," gumamnya sambil menggosok. "Tapi ini demi kebaikan kita bersama. Kau bisa fokus pada fermentasi, aku fokus pada CSS. Pembagian kerja yang adil, kan?"

Saat ia membersihkan tombol Enter di numpad, sesuatu yang aneh terjadi di layar. Animasi denyutan melambat. Warna pink pucat sedikit memudar. Font Comic Sans MS mengecil beberapa poin.

"Aha!" seru Karmuji. Ia menggosok lebih keras.

Di layar, properti `lactic-acid-level` mulai menurun. Properti `fermentation-status` berubah menjadi `dormant;`. Warna-warna mulai kembali mendekati spesifikasi awal, meskipun masih ada sedikit semburat pink di bayangannya.

Karmuji terus membersihkan dengan semangat seorang arkeolog yang menemukan artefak hilang. Ia membersihkan tombol Plus, Minus, Bintang (*), dan Garis Miring (/). Setiap gosokan tampaknya memperbaiki sedikit demi sedikit kekacauan di layar.

Akhirnya, setelah sepuluh menit pembersihan intensif yang melibatkan banyak cotton bud dan aroma lemon yang menyengat, halaman web itu kembali normal. Hampir normal. Kotak-kotak wallpaper berjajar rapi, warna coklat dan emas kembali dominan, font kembali ke sans-serif standar yang membosankan namun aman.

Hanya satu anomali kecil yang tersisa. Di pojok kanan bawah layar, dekat dengan footer hak cipta, muncul sebuah ikon kecil yang tidak pernah ia tambahkan: gambar kartun yoghurt tersenyum dengan kedipan mata genit. Jika di-hover, muncul tooltip bertuliskan: "Powered by Bulgar Strain 7b. Now with less Comic Sans!"

Karmuji menatap ikon itu. Ia tidak tahu harus tertawa atau menangis. Setidaknya, websitenya sudah bisa dikirim ke klien. Mungkin ia akan bilang ikon itu adalah 'fitur Paskah' yang tersembunyi.

## Warisan Laktat dan Properti Baru

Beberapa minggu kemudian, website APMLOK diluncurkan dengan sukses. Klien, meskipun sedikit bingung dengan ikon yoghurt tersembunyi yang ditemukan oleh salah satu anggota komite mereka yang sangat teliti, secara umum puas. Karmuji mendapat bayarannya, yang sebagian besar langsung ia gunakan untuk membeli keyboard baru dan persediaan cairan pembersih aroma netral dalam jumlah besar.

Wadah yoghurt stroberi Strain 7b kini menghuni bagian paling belakang kulkasnya, dibungkus rapat dalam tiga lapis kantong plastik dan diberi label "BAHAN BIOLOGIS BERBAHAYA - JANGAN DIBUKA KECUALI DALAM KONDISI DARURAT DESAIN WEB EKSTREM". Ia beralih ke yoghurt rasa plain tanpa tambahan kultur bakteri super cerdas.

Namun, insiden itu meninggalkan bekas. Karmuji tidak bisa lagi melihat kode CSS dengan cara yang sama. Setiap kali ia mengetik `background-color: pink;`, ia merasa sedikit merinding. Setiap kali ia melihat animasi transisi yang mulus, ia bertanya-tanya apakah ada mikroorganisme yang ikut campur.

Suatu sore, saat sedang mengerjakan proyek pribadi—sebuah blog tentang koleksi tutup botol limun antik miliknya—ia iseng mencoba sesuatu. Ia membuka file CSS-nya dan mengetik properti yang mustahil:

```css
.bottle-cap-image:hover {
  fermentation-hint: subtle-tang;
  probiotic-charm: slightly-enhanced;
}
```

Tentu saja, tidak terjadi apa-apa. Itu hanya omong kosong. Tapi entah kenapa, saat ia mengarahkan kursor ke gambar tutup botol limun "Raspberry Rhapsody" tahun 1958, ia bersumpah melihat sedikit kilauan ekstra, seolah-olah gambar itu tersenyum tipis padanya.

Di apartemen sebelah, Bu Parmi sedang menjelaskan kepada tukang ledeng tentang teorinya bahwa pipa air yang tersumbat disebabkan oleh akumulasi energi negatif dari tetangga sebelah yang terlalu sering mengonsumsi kafein dan menatap layar bercahaya. Di dalam kulkas Karmuji, dalam kegelapan dan dingin yang membekukan, Strain 7b mungkin sedang bermimpi tentang `<div>` yang menari dan palet warna probiotik, menunggu kesempatan berikutnya untuk 'mengoptimalkan' dunia digital, satu properti CSS absurd pada satu waktu. Dunia web mungkin belum siap untuk Lacto-Driven Design, tapi Bulgar sabar. Fermentasi membutuhkan waktu.

---
**Illustration:** "A split scene. On the left: A frustrated middle-aged Indonesian web developer, Karmuji, wearing glasses, stares in horror at his computer monitor which displays a chaotic webpage with floating, overlapping squares in sickly pink colors and Comic Sans font. Empty yoghurt containers litter his messy desk. On the right: A microscopic view inside a spilled drop of pink yoghurt on a keyboard circuit, showing cartoonish bacteria Bulgar Strain 7b wearing tiny construction hats, mischievously rewiring connections labeled 'CSS Color' and 'CSS Layout', giving thumbs up."