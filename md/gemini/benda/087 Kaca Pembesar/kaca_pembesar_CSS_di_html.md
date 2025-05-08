# Ketika Bingkai Dunia Sedikit Miring ke Kiri

Pak Tejo, seorang pensiunan juru ketik spesialis font *Times New Roman* ukuran 12pt (dan hanya itu, ia menolak font lain atas dasar prinsipil yang tak pernah ia jelaskan), menemukan bahwa dunia di luar jendela dapurnya hari itu terlihat sedikit… salah. Bukan salah dalam artian ada perampokan bank atau meteor jatuh, melainkan salah dalam artian estetika digital yang meresahkan. Warung Bu Siti di seberang jalan, misalnya, tampak memiliki *padding* yang berlebihan di sisi kanannya, membuatnya terlihat sedikit gemuk secara asimetris. Pohon mangga Pak RT tampak memiliki properti `float: left;` yang membuatnya sedikit melayang beberapa senti di atas tanah, sementara bayangannya tetap menempel di bumi seperti stiker yang enggan dilepas. Awalnya Pak Tejo mengira ini efek samping dari kopi tubruk merek "Kopi Cap Luwak Nggak Jadi" yang baru dicobanya pagi itu.

Namun, keganjilan visual ini terus berlanjut dan semakin aneh. Seekor Kucing Oren legendaris kampung yang biasanya berjalan dengan gaya preman pasar, kini terlihat bergerak dengan animasi *keyframe* yang agak patah-patah, seolah properti `transition: all 0.5s ease-in-out;` miliknya mengalami konflik dengan `animation-timing-function: steps(4, end);`. Ini jelas bukan sekadar masalah kafein. Ini adalah masalah yang lebih mendasar, masalah yang menyangkut struktur visual realitas itu sendiri. Dan Pak Tejo curiga, benda kuningan berdebu yang baru ia beli dari pasar loak kemarin sore adalah biang keladinya. Sebuah kaca pembesar dengan gagang berukir motif awan mega mendung dan lensa yang tampak terlalu jernih untuk usianya.

## ## Lensa Inspektorat Realitas dan Font yang Berteriak

Kaca pembesar itu tergeletak di atas tumpukan koran bekas berisi berita-berita yang sudah basi bahkan saat baru dicetak. Pak Tejo mengambilnya. Beratnya terasa pas di tangan, seperti alat yang memang dirancang untuk tujuan penting, bukan sekadar untuk membaca tulisan kecil di kemasan obat batuk. Ia iseng mengarahkannya kembali ke warung Bu Siti.

Dan di sanalah keajaiban—atau mungkin kutukan—itu terjadi. Melalui lensa, dunia tidak hanya membesar, tapi juga menampilkan lapisan-lapisan kode aneh yang melayang di udara seperti catatan kaki kosmik. Di atas warung Bu Siti, melayang tulisan:

```css
#warungBuSiti {
  position: relative;
  padding-right: 50px; /* Ini pasti kerjaan iseng semalam */
  border: 1px solid #ccc;
  box-shadow: 5px 5px 15px rgba(0,0,0,0.3);
  font-family: "Arial", sans-serif; /* Standar, tapi membosankan */
}
```

Pak Tejo terbelalak. Ia, yang seumur hidupnya hanya berurusan dengan *kerning* dan *leading* di mesin ketik manual, tiba-tiba dihadapkan pada bahasa pemrograman visual yang mengatur dunia nyata. Ia mencoba mengarahkan lensa ke pohon mangga Pak RT.

```css
.pohonManggaBesar {
  float: left; /* Sengaja biar gak nutupin jemuran Bu RT */
  margin-bottom: 20px;
  filter: drop-shadow(0 0 10px green);
  z-index: 5; /* Lebih penting dari tiang listrik */
}
```

"Z-index lima?" gumam Pak Tejo. "Pantas saja kadang layangan nyangkut *di belakang* daunnya."

Lalu ia mengarahkan lensa ke Kucing Oren yang sedang menjilati cakarnya dengan gerakan patah-patah.

```css
#kucingOrenLegend {
  animation: jalanGagah 2s steps(4, end) infinite;
  transition: transform 0.2s linear; /* Ini bug kayaknya */
  cursor: pointer; /* Jangan diklik, suka gigit */
  background-color: #FFA500; /* Kode warna standar oren */
}

@keyframes jalanGagah {
  from { transform: translateX(0); }
  to { transform: translateX(10px); } /* Animasinya minimalis */
}
```

Pak Tejo merasa pusing sekaligus tercerahkan. Ternyata dunia ini berjalan di atas semacam *Cascading Style Sheets* raksasa. Dan entah bagaimana, kaca pembesar ini—Lensa Inspektorat Realitas, begitu ia menjulukinya dalam hati—bisa membaca, bahkan mungkin... mengeditnya? Sebuah gagasan berbahaya sekaligus menggoda mulai terbentuk di benaknya yang terbiasa dengan keteraturan monoton *Courier New*. Bagaimana jika ia mencoba mengubah sesuatu? Sesuatu yang kecil saja.

## ## Eksperimen Warna Ungu dan Kepanikan Bougenville

Target pertamanya adalah tanaman bougenville Bu Siti yang legendaris. Bunga kertas berwarna merah muda menyala itu selalu menjadi pemenang lomba tanaman hias tingkat RT, mengalahkan anggrek Pak Tejo yang selalu terlihat murung (`opacity: 0.7;` mungkin?). Dengan tangan sedikit gemetar, Pak Tejo mengarahkan Lensa Inspektorat Realitas ke arah pot bunga tersebut. Kode CSS-nya muncul.

```css
.bougenvilleJuara {
  color: #FF69B4; /* Hot Pink standar PKK */
  border-radius: 50%; /* Potnya biar imut */
  padding: 15px;
  font-weight: bold; /* Bunganya harus tampil percaya diri */
}
```

Pak Tejo menarik napas. Ia ingat pernah membaca sekilas tentang kode warna heksadesimal di majalah komputer bekas milik cucunya. Bagaimana jika ia mengganti warna `#FF69B4` itu? Ia berkonsentrasi, membayangkan warna ungu terang yang mencolok, warna stabilo kesukaannya. Ia membisikkan kode warna yang ia ingat samar-samar, lebih seperti mantra daripada perintah teknis, sambil mengetuk-ngetukkan jarinya pada gagang lensa: "`#FF00FF !important;`"

Seketika, bunga bougenville Bu Siti berubah warna. Dari merah muda ceria menjadi ungu elektrik yang begitu menyala hingga hampir menyakitkan mata. Daun-daunnya bahkan tampak sedikit bergetar, seolah kaget dengan perubahan drastis tersebut. Properti `!important` rupanya benar-benar sakti di dunia nyata.

"Tejo! Ya ampun, Tejo!" Suara Bu Siti melengking dari seberang jalan. Ia keluar rumah dengan wajah panik, menunjuk-nunjuk bougenville ungunya. "Kamu lihat ini? Bungaku jadi ungu! Ini pasti gara-gara pupuk cair oplosan yang kamu kasih kemarin! Sudah kubilang jangan pakai merek 'Subur Atau Kabur'!"

Pak Tejo buru-buru menyembunyikan lensanya di balik badan. "Eh, anu, Bu Siti... mungkin itu... varietas baru? Mutasi spontan?" kilahnya, berusaha terdengar meyakinkan sambil menahan tawa gugup. `font-style: italic; text-decoration: underline;` melayang samar di atas kepalanya sejenak sebelum menghilang. Rupanya sistem juga mendeteksi kebohongan.

Bu Siti tampak tidak yakin. Ia mengamati bunganya dengan curiga, lalu menatap Pak Tejo dengan tatapan menyelidik. "Awas kamu ya, Jo. Kalau sampai bunga ini luntur pas disiram, kamu yang ganti rugi!" Ancamnya, sebelum kembali masuk ke dalam rumah sambil bergumam tentang konspirasi pupuk dan tetangga usil.

Pak Tejo menyeka keringat dingin di dahinya. Eksperimen berhasil, tapi konsekuensinya bisa merepotkan. Kekuatan sebesar ini jelas membutuhkan tanggung jawab besar. Atau setidaknya, kemampuan untuk berbohong dengan lebih meyakinkan. Ia melirik Kucing Oren yang kini duduk tegak di atas pagar, menatapnya dengan ekspresi yang sulit diartikan. Apakah kucing itu tahu? Ataukah `cursor: help;` yang muncul sekejap saat Pak Tejo menatapnya hanya imajinasinya?

## ## Ketika Gravitasi Memilih Kasih dan Teks Melayang

Kabar bougenville ungu Bu Siti menyebar lebih cepat dari diskon minyak goreng di supermarket. Namun, itu baru permulaan. Keisengan Pak Tejo, atau mungkin ketidaksengajaannya dalam memegang lensa sambil memikirkan hal-hal acak, mulai menimbulkan kekacauan visual yang lebih luas di Kampung Cibaduyut Cyberpunk (begitu anak-anak muda menyebutnya, entah kenapa).

Gerobak siomay Mang Udin tiba-tiba memiliki properti `position: fixed; top: 10px; left: 10px;`, membuatnya melayang permanen di sudut pandang semua orang, tak peduli mereka berjalan ke mana. Mang Udin sendiri kebingungan kenapa pelanggannya harus mendongak untuk memesan, sementara ia merasa tetap mendorong gerobak di tanah seperti biasa.

Tiang listrik di depan rumah Pak RT secara misterius mendapatkan `border: 5px dotted #FFFF00;`, membuatnya terlihat seperti properti panggung pertunjukan disko tahun 70-an. Anak-anak kecil mulai menggunakannya sebagai latar belakang foto *selfie* dengan gaya aneh.

Lebih mengganggu lagi, beberapa warga mulai memiliki teks melayang di atas kepala mereka, mirip *tooltip* atau atribut `alt` pada gambar. Misalnya, Pak Lurah yang sedang berpidato tentang pentingnya gotong royong, di atas kepalanya muncul tulisan kecil: `content: "Sebenarnya lagi mikirin cicilan motor..."; font-size: 8pt; color: grey;`. Untungnya, hanya Pak Tejo yang bisa melihatnya dengan jelas berkat Lensa Inspektorat Realitas. Tanpa lensa, teks itu hanya tampak seperti noda samar atau mungkin debu kosmik.

Kucing Oren, anehnya, tampak kebal dari semua anomali ini. Ia tetap berjalan (meski masih patah-patah), melompat, dan tidur siang di bawah mobil seolah tidak ada yang aneh dengan dunia yang CSS-nya sedang diobrak-abrik. Bahkan, ketika Pak Tejo iseng mengarahkan lensa padanya dan mencoba mengganti `background-color: #FFA500;` menjadi `background-image: url('kucing_polkadot.gif');`, tidak terjadi apa-apa. Hanya muncul pesan error samar: `/* Error 403: Forbidden. Hak akses ditolak oleh Meow-dmin */`. Pak Tejo mulai curiga, Kucing Oren ini bukan sekadar hewan peliharaan biasa. Mungkin ia adalah *administrator* sistem, atau setidaknya memiliki *user role* dengan privilese tinggi.

Kegelisahan mulai merayap di hati Pak Tejo. Awalnya lucu, tapi kini kekacauan ini mulai mengganggu stabilitas visual kampung. Ia harus mencari cara mengembalikan semuanya seperti semula. Tapi bagaimana? Dokumentasi penggunaan Lensa Inspektorat Realitas jelas tidak disertakan saat pembelian di pasar loak.

## ## Mata-Mata Berkacamata Tebal dan Obsesi Keramik Antik

Di tengah kekacauan visual yang melanda Kampung Cibaduyut Cyberpunk, muncul sosok baru yang menambah kerumitan: Pak Broto. Seorang kolektor barang antik saingan Pak Tejo, terkenal dengan kacamata setebal dasar botol kecap dan obsesinya pada keramik Dinasti Ming (atau setidaknya keramik yang *terlihat* seperti dari Dinasti Ming setelah sedikit dipoles ulang). Pak Broto mendengar desas-desus tentang keanehan di kampung Pak Tejo dan insting kolektornya langsung berteriak: "Pasti ada artefak langka yang baru ditemukan!"

Pak Broto mulai berkeliaran di sekitar rumah Pak Tejo, berpura-pura sedang mencari alamat palsu atau mengagumi arsitektur pagar bambu yang mulai melengkung secara aneh (`transform: skewY(-5deg);`). Ia mengamati Pak Tejo dari kejauhan dengan teropong opera murahan, mencoba mencari tahu sumber keajaiban—atau keanehan—tersebut.

Suatu sore, Pak Tejo sedang duduk di teras, mencoba memahami manual CSS dasar yang ia pinjam dari perpustakaan keliling (yang anehnya hari itu memiliki `overflow: scroll;` sehingga buku-bukunya harus digulir secara vertikal untuk dilihat). Pak Broto, bersembunyi di balik gerobak siomay Mang Udin yang masih melayang (`z-index: 1000;` rupanya, mengalahkan segalanya), mencoba menguping.

"Jadi... `margin: auto;` itu untuk menengahkan elemen blok..." gumam Pak Tejo sambil mengernyitkan dahi, mencoba menghubungkan konsep itu dengan posisi bulan sabit yang tampak sedikit terlalu ke kanan malam sebelumnya.

Pak Broto salah dengar. "Margin? Auto?" bisiknya pada diri sendiri. "Mungkinkah itu nama dewa kuno? Dewa Margin Pengatur Keseimbangan Otomatis? Pasti artefaknya ada hubungannya dengan dewa itu!"

Obsesi Pak Broto pun beralih dari keramik Dinasti Ming ke artefak Dewa Margin Auto yang misterius. Ia mulai melakukan tindakan-tindakan spionase yang lebih canggung. Mencoba menyelinap ke halaman rumah Pak Tejo di malam hari (tapi tersandung pot bougenville ungu Bu Siti yang kini bersinar redup dalam gelap - `box-shadow: 0 0 20px #FF00FF;`). Mencoba menyuap Kucing Oren dengan ikan asin (kucing itu hanya menatapnya datar, lalu `cursor: not-allowed;` muncul di atas kepalanya).

Kehadiran Pak Broto sebenarnya tidak terlalu mengancam, malah cenderung komikal. Namun, bagi Pak Tejo yang sudah pusing tujuh keliling (`transform: rotate(360deg); animation-duration: 5s; animation-iteration-count: infinite;`), kehadiran mata-mata amatir ini menambah satu lagi variabel aneh dalam hidupnya yang mendadak penuh kode dan *glitch*. Ia tahu harus segera membereskan kekacauan CSS ini sebelum Pak Broto salah paham lebih jauh dan mencoba melakukan ritual pemanggilan Dewa Margin Auto menggunakan sesajen keramik pecah dan teropong opera.

## ## Banjir Mi Instan dan Perangkap `Overflow: Hidden;`

Upaya Pak Tejo untuk "memperbaiki" realitas seringkali berakhir lebih buruk. Ia mencoba mengembalikan posisi gerobak Mang Udin dengan menerapkan `position: static;`, namun malah membuat gerobak itu menembus aspal hingga setengah badan (`bottom: -50px;`). Ia mencoba menghilangkan `border` norak di tiang listrik, tapi malah tak sengaja memberinya `display: none;`, membuat tiang itu menghilang begitu saja dan menyebabkan pemadaman listrik singkat di separuh kampung.

Puncak kegagalannya terjadi saat ia mencoba mengatasi masalah mesin penjual otomatis (vending machine) di dekat pos ronda. Mesin itu mengalami *glitch* parah, bukannya mengeluarkan satu bungkus mi instan rasa kari ayam favorit Pak Tejo (`id: "mie_kari_spesial_TJ"`), mesin itu malah memuntahkan mi instan tanpa henti, menciptakan banjir mi kering dan bumbunya di sekitar pos ronda.

```css
#vendingMachine01 .slot[data-product="mie_kari_spesial_TJ"] {
  animation: muntahMie 0.1s linear infinite; /* BUG KRITIS! */
}

@keyframes muntahMie {
  from { transform: translateY(0); opacity: 1; }
  to { transform: translateY(100px); opacity: 0; /* Harusnya keluar 1 */ }
}
```

"Ini tidak bisa dibiarkan!" seru Pak Tejo, melihat tumpukan mi instan sudah setinggi lutut. Para hansip yang biasanya nongkrong di pos ronda terpaksa mengungsi ke atap.

Ia teringat properti CSS yang mungkin bisa membantu: `overflow: hidden;`. Properti ini biasanya digunakan untuk menyembunyikan konten yang meluber keluar dari wadahnya. Dengan penuh harapan, ia mengarahkan Lensa Inspektorat Realitas ke mesin penjual otomatis yang menggila itu, berkonsentrasi, dan membisikkan mantranya: "`#vendingMachine01 { overflow: hidden !important; }`"

Hasilnya tidak seperti yang diharapkan. Mesin itu memang berhenti memuntahkan mi instan keluar. Namun, properti `overflow: hidden;` rupanya diterapkan terlalu kuat. Mi instan yang seharusnya keluar kini tertahan *di dalam* mesin, menumpuk dengan cepat. Mesin itu mulai menggembung, bergetar hebat, mengeluarkan suara berderak seperti kaleng kerupuk raksasa yang mau meledak.

"Astaga!" Pak Tejo panik. Ia mencoba membatalkan perintahnya, mencari cara menerapkan `overflow: visible;` atau `overflow: auto;`, tapi terlambat. Dengan suara ledakan teredam yang aneh (`filter: blur(5px); sound-effect: muffled_pop.mp3;`), mesin penjual otomatis itu pecah dari dalam, menyebarkan serpihan plastik, kabel, dan tentu saja, ribuan bungkus mi instan rasa kari ayam ke segala penjuru. Beberapa bungkus bahkan mendarat di kepala Pak Broto yang masih mengintai dari kejauhan, membuatnya yakin ini adalah bagian dari ritual pemanggilan Dewa Margin Auto.

Pak Tejo menatap nanar ke hamparan mi instan yang kini mengotori setengah kampung. Ia menghela napas panjang. Memperbaiki CSS dunia nyata ternyata jauh lebih rumit daripada sekadar mengganti font di mesin ketik. Ia melirik Lensa Inspektorat Realitas di tangannya. Benda ini terlalu berbahaya di tangan seorang pensiunan juru ketik.

## ## Kopi Tubruk, Langit Kotak-Kotak, dan Reset Universal

Di puncak keputusasaannya, dengan kampung yang semakin terlihat seperti halaman web yang dirancang oleh programmer mabuk, Pak Tejo melakukan kesalahan fatal. Sambil memegang Lensa Inspektorat Realitas, ia mencoba menenangkan diri dengan membuat secangkir kopi tubruk "Kopi Cap Luwak Nggak Jadi" kesukaannya. Ampas kopi yang hitam pekat itu mengepulkan aroma yang biasanya menenangkan.

Namun, saat ia tanpa sadar mengarahkan lensa ke arah cangkir kopinya sambil bergumam tentang betapa kacaunya `layout` kampung ini, sesuatu yang aneh terjadi. Ukiran awan mega mendung di gagang lensa mulai berpendar redup. Ampas kopi di dalam cangkir tampak berputar membentuk pola-pola aneh, seperti kode QR yang terus berubah.

Ternyata, ampas kopi merek "Kopi Cap Luwak Nggak Jadi" memiliki komposisi kimia unik yang bereaksi dengan energi Lensa Inspektorat Realitas, bertindak sebagai semacam *amplifier* atau mungkin *compiler* darurat. Gumaman Pak Tejo tentang "layout kacau" diterjemahkan oleh kombinasi lensa dan kopi menjadi perintah CSS global yang serampangan.

Seketika, langit di atas Kampung Cibaduyut Cyberpunk berubah. Bukan lagi biru atau mendung, melainkan sebuah pola kotak-kotak raksasa berwarna biru muda dan putih, persis seperti latar belakang transparan di aplikasi edit gambar.

```css
body {
  background-image: repeating-linear-gradient(
    45deg,
    #ADD8E6 25%,
    #FFFFFF 25%, #FFFFFF 50%,
    #ADD8E6 50%, #ADD8E6 75%,
    #FFFFFF 75%, #FFFFFF 100%
  );
  background-size: 50px 50px; /* Pola kotak-kotak global */
}
```

Warga kampung keluar rumah, menatap langit dengan mulut ternganga. Gerobak Mang Udin yang melayang kini tampak seperti ikon rusak di depan latar belakang *error*. Bougenville ungu Bu Siti terlihat semakin sureal dengan latar langit kotak-kotak. Bahkan Kucing Oren sempat mendongak sejenak, mungkin sedikit terganggu `background-repeat: repeat;` yang monoton.

Pak Broto, melihat langit kotak-kotak, langsung bersujud. "Dewa Margin Auto telah menunjukkan diri! Kuasa-Mu sungguh... geometris!"

Pak Tejo tahu ini sudah keterlaluan. Ia harus melakukan sesuatu yang drastis. Ia teringat satu perintah pamungkas dari buku CSS yang dipinjamnya, sebuah perintah yang bisa mereset segalanya ke pengaturan awal. Dengan sisa-sisa keberanian dan kafein dari kopi yang gagal dinikmatinya, ia mengangkat Lensa Inspektorat Realitas tinggi-tinggi, mengarahkannya ke langit kotak-kotak, dan berteriak sekuat tenaga:

"`* { all: unset !important; }`"

## ## Normalitas Baru yang Sedikit Berkilau

Perintah `unset` universal itu bergema—entah secara harfiah atau hanya di lapisan kode realitas. Langit kotak-kotak berkedip sejenak, lalu kembali menjadi biru cerah, meskipun ada sedikit efek *gradient* halus dari biru muda ke biru agak tua di cakrawala yang sebelumnya tidak ada di sana.

Perlahan tapi pasti, beberapa keganjilan mulai kembali normal. Gerobak Mang Udin mendarat kembali ke tanah dengan bunyi gedebuk pelan (`transition: bottom 1s ease-out;`). Tiang listrik kembali solid, meskipun kilauan kuningnya masih tersisa samar (`border: 1px solid rgba(255, 255, 0, 0.3);`). Teks-teks aneh di atas kepala warga menghilang. Bougenville Bu Siti kembali berwarna merah muda, walau ada satu-dua kelopak yang tetap ungu membandel di sudut (`li:nth-child(odd) { color: #FF00FF; }`?).

Namun, tidak semuanya kembali seperti semula. Ada perubahan-perubahan kecil yang menetap, seolah perintah `unset` tidak sepenuhnya berhasil atau beberapa properti lokal menolak di-reset. Kucing Oren kini berjalan dengan animasi yang lebih halus (`transition: all 0.8s cubic-bezier(0.25, 0.1, 0.25, 1);`), membuatnya terlihat lebih anggun, meski tetap mempertahankan aura premannya. Mesin penjual otomatis yang hancur kini digantikan oleh model baru yang lebih canggih, tapi hanya menjual mi instan rasa rumput laut dan wasabi. Pak Broto, setelah gagal memanggil Dewa Margin Auto, menemukan sebuah sepatu Cibaduyut tua di dekat tempat ia bersujud. Sepatu itu secara misterius selalu bersih mengkilap (`text-shadow: 1px 1px 2px white; box-shadow: inset 0 0 10px silver;`), membuatnya melupakan obsesi keramik dan artefak dewa, lalu fokus pada potensi bisnis semir sepatu otomatis.

Pak Tejo memutuskan bahwa Lensa Inspektorat Realitas terlalu kuat dan terlalu membingungkan. Dengan hati-hati, ia membungkus lensa itu dengan kain lap bekas, memasukkannya ke dalam kaleng kerupuk blek paling besar yang ia punya (`opacity: 0; visibility: hidden; position: absolute; left: -9999px;` dalam versi dunia nyata), lalu menyembunyikannya di bagian terdalam gudang rumahnya, di belakang tumpukan mesin ketik tua yang berdebu.

Kampung Cibaduyut Cyberpunk kembali ke rutinitasnya, meskipun kini dengan sentuhan visual yang sedikit berbeda, sedikit lebih *stylish*, sedikit lebih aneh. Warga kampung perlahan menerima normalitas baru ini. Mungkin memang sesekali, sedikit perubahan `margin` atau `padding` dalam hidup tidak ada salahnya. Asalkan tidak ada lagi langit kotak-kotak atau banjir mi instan. Dan Pak Tejo? Ia kembali ke mesin ketiknya, tapi kali ini, ia diam-diam mulai bereksperimen dengan font *Wingdings*. Siapa tahu.

---
**Illustration:** "A chaotic Indonesian kampung street scene under a bizarre blue-and-white checkered sky (like a transparent background pattern). A food cart is floating awkwardly mid-air. An old man (Pak Tejo) holds a large, ornate magnifying glass towards a gushing vending machine spewing instant noodles everywhere, creating a noodle flood. An orange cat sits calmly on a fence nearby, watching the chaos with a knowing look. Another man with thick glasses (Pak Broto) is prostrating on the ground towards the checkered sky."