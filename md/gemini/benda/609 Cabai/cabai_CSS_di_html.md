# Kode Merah Membara di Griyo Element Indah

Agus Pangaribuan menatap layar laptopnya dengan tatapan yang biasanya diperuntukkan bagi formulir pajak yang sudah lewat tenggat atau kecoa yang baru saja melakukan manuver terbang tak terduga di dapur. Di layar, baris-baris kode CSS menari mengejeknya. `float: left;`, `position: absolute;`, `z-index: 9999;` – serangkaian mantra digital yang seharusnya mengatur tata letak elemen-elemen di halaman web, tapi bagi Agus, lebih terasa seperti instruksi untuk merakit furnitur Swedia tanpa gambar panduan dan hanya menggunakan sumpit.

"Kenapa?!" Agus mengerang pelan, jemarinya mengetuk-ngetuk meja dengan irama putus asa. "Kenapa div sialan ini tidak mau ke tengah? Aku sudah mencoba `margin: auto;`, `text-align: center;` di parent-nya, bahkan mencoba membujuknya dengan janji secangkir kopi virtual!"

Di sudut lain ruangan sempit apartemennya di Komplek Perumahan Griyo Element Indah – sebuah nama yang ironis mengingat keindahan elemen desain interiornya lebih mirip gudang yang baru saja mengalami ledakan pabrik cat – sistem hidroponik rakitannya sendiri mendengung lembut. Sebuah jaringan pipa PVC bekas, botol plastik air mineral, dan pompa akuarium murah yang berisik, menampung beberapa tanaman cabai rawit yang tampak sama stresnya dengan pemiliknya. Ini adalah proyek sampingan Agus, upaya untuk mendapatkan sedikit kehijauan di hutan beton dan mungkin, hanya mungkin, cabai gratis untuk mi instannya.

Di samping sistem hidroponik itu, bertengger sebuah objek yang anehnya tidak pada tempatnya: sebuah *bug zapper*, alat pembasmi serangga listrik, berbentuk buah nanas yang terbuat dari plastik kuning mencolok. Bukan sembarang nanas, namun nanas yang dilengkapi lampu disko mini berwarna-warni di bagian "daun"-nya, yang berkedip-kedip acak setiap kali berhasil menyetrum serangga malang. Agus membelinya seharga lima belas ribu rupiah di sebuah toko barang bekas yang dikelola oleh seorang pria tua yang mengklaim nanas itu dulunya milik seorang DJ terkenal yang banting setir jadi pembasmi hama. Agus tidak terlalu percaya ceritanya, tapi harganya murah dan bentuknya... unik. Ia menyalakannya sesekali, lebih untuk hiburan visual daripada fungsi utamanya, karena satu-satunya serangga di apartemennya adalah semut-semut kecil yang tampaknya kebal terhadap sengatan listrik dan hanya tertarik pada remah-remah biskuit di keyboardnya.

Seekor kucing berwarna oranye belang, dengan ekspresi wajah datar yang permanen seolah baru saja membaca semua komentar di internet, tidur pulas di atas tumpukan buku. Salah satu buku itu berjudul "CSS: The Definitive Guide", yang lainnya "JavaScript: The Good Parts", dan yang paling bawah, sebuah buku tipis berjudul "Merawat Kucing Anda: Panduan untuk Pemula yang Kebingungan". Kucing itu bernama Div. Ya, seperti tag `<div>` dalam HTML. Agus memberinya nama itu dalam momen kelemahan setelah begadang semalaman mencoba memperbaiki layout website yang rusak.

Kembali ke kode CSS. Agus, dalam puncak frustrasinya, memutuskan untuk mencoba pendekatan baru: mengetik secara acak. Ia menghubungkan sensor kelembaban tanah berbasis Arduino yang baru dirakitnya (yang entah kenapa ia pikir akan membantu proyek hidroponiknya) ke laptopnya. Dengan mata setengah terpejam dan didorong oleh kombinasi kafein dan keputusasaan, ia mulai mengetik properti CSS ngawur ke dalam sebuah file `style.css` kosong yang terhubung ke antarmuka sensor tersebut. Sesuatu seperti:

```css
#cabe-rawit-01 {
  color: random;
  border: 5px dashed pink;
  transform: rotate(360deg) scale(2);
  animation: goyang-dumang 1s infinite;
  /* Semoga berhasil, wahai dewa kode! */
}
```

Tiba-tiba, terdengar suara percikan kecil dari arah sistem hidroponik. Lampu di apartemen Agus berkedip sesaat. Laptopnya mengeluarkan bunyi *bloop* aneh. Div si kucing mengangkat kepalanya, menatap Agus dengan pandangan 'Sudah kubilang jangan main-main dengan `!important`', lalu kembali tidur. Agus, terlalu lelah untuk peduli, hanya menutup laptopnya dan menyeret dirinya ke kasur.

## Styling yang Tak Terduga dan Mata-Mata di Balkon Seberang

Keesokan paginya, cahaya matahari yang malu-malu menerobos jendela apartemen Agus yang berdebu. Saat ia berjalan gontai menuju dapur untuk membuat kopi instan andalannya (yang rasanya lebih mirip air bekas cucian kaus kaki dengan sedikit aroma kopi), matanya menangkap sesuatu yang ganjil di sistem hidroponiknya.

Salah satu cabai rawitnya, yang kemarin masih hijau segar, kini berwarna... biru langit cerah. Bukan sekadar biru, tapi biru neon yang berpendar lembut, seolah-olah cabai itu baru saja menelan kunang-kunang ukuran jumbo. Kode CSS dari semalam! `color: random;` ternyata diterjemahkan oleh sistem sensor-Arduino-hidroponik-korsletnya menjadi `color: #00FFFF;`.

Agus mendekat, mengucek matanya. Ini tidak mungkin. Ia menyentuh cabai biru itu. Rasanya tetap seperti cabai, teksturnya sama. Tapi warnanya...

Sebuah ide gila mulai terbentuk di benaknya. Jika `color` bekerja, bagaimana dengan properti lain? Didorong oleh rasa penasaran ilmiah (atau mungkin hanya kebosanan ekstrem), Agus kembali ke laptopnya. Ia membuka kembali file `style.css` misterius itu dan mulai bereksperimen.

`width: 150px; height: 30px;` – Cabai itu memanjang seperti sosis biru.
`border-radius: 50%;` – Cabai itu berubah menjadi bola biru sempurna.
`font-weight: bold;` – Tidak terjadi apa-apa secara visual, tapi ketika Agus (dengan sangat hati-hati) menggigit ujungnya sedikit, rasanya... lebih *tegas*? Pedasnya terasa memiliki semacam otoritas yang tidak dimiliki cabai biasa.
`text-shadow: 2px 2px 4px rgba(0,0,0,0.5);` – Bayangan tipis muncul di sekitar cabai, membuatnya tampak sedikit melayang meskipun masih menempel di tangkai.

Puncaknya adalah ketika Agus mencoba properti animasi dan posisi. Setelah beberapa kali percobaan dan kesalahan (termasuk satu cabai yang bergetar hebat seolah sedang kedinginan ekstrem – hasil dari `animation: shivering 0.1s infinite;`), ia berhasil!

```css
#cabe-rawit-03 {
  position: absolute;
  top: -10px; /* Sedikit di atas tangkai */
  background-color: yellow;
  box-shadow: 0 0 10px yellow;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0% { transform: translateY(0px); }
  50% { transform: translateY(-5px); }
  100% { transform: translateY(0px); }
}
```

Sebuah cabai kuning cerah, bersinar lembut, kini melayang-layang naik turun dengan anggun sekitar satu sentimeter di atas tangkainya. Agus ternganga. Ia telah menciptakan... cabai melayang ber-CSS.

Namun, penemuan revolusioner ini tidak luput dari perhatian. Di gedung apartemen seberang, Bu Puspita Wardani sedang menikmati teh paginya di balkon sambil mengamati dunia dengan teropong opera tua warisan almarhum suaminya (yang menurut gosip kompleks, meninggal karena syok setelah Bu Puspita mencoba menjelaskan teori konspirasi terbaru tentang kadal pengendali cuaca). Mata Bu Puspita yang terlatih (untuk mencari kesalahan tetangga) langsung tertuju pada anomali di balkon Agus.

"Astaga!" Bu Puspita tersentak, hampir menumpahkan tehnya ke tanaman lidah mertuanya. "Benda terbang tak dikenal! Kecil, kuning, bersinar... Pasti drone mata-mata model baru! Atau... jangan-jangan... alien mini penjajahan tahap awal?!"

Sejak saat itu, Bu Puspita menjadikan pengawasan terhadap Agus Pangaribuan sebagai misi utamanya. Ia mencatat setiap aktivitas Agus di buku catatan bersampul bunga-bunga, menafsirkan setiap gerakan sebagai bagian dari rencana jahat. Agus menyiram tanaman? "Mengisi bahan bakar senjata biologis." Agus membawa kantong sampah? "Membuang bukti eksperimen gagal." Agus memesan piza? "Komunikasi terselubung dengan markas alien."

Bu Puspita, dalam semangat berbagi informasi (atau kepanikan), memposting temuannya di grup WhatsApp "Warga Griyo Element Indah Bersatu". "PERHATIAN WARGA! ADA AKTIVITAS MENCURIGAKAN DI BLOK C LT 5! OBJEK TERBANG MINI TERLIHAT! DIDUGA TEKNOLOGI ASING ATAU AGEN PEMERINTAH BARU! WASPADA!!!" Postingan itu disertai foto buram cabai melayang yang diambil dengan zoom maksimal ponselnya, membuatnya lebih mirip noda kuning pada lensa kotor.

Rumor menyebar lebih cepat dari api di tumpukan kode JavaScript yang ditulis dengan buruk. Dalam beberapa jam, berita tentang "cabai ajaib dari Griyo Element Indah" mencapai telinga seseorang yang selalu mencari sensasi kuliner berikutnya: Chef Rempah Rengganis.

## Duel Rasa dan Ritme Dangdut

Chef Rempah Rengganis bukanlah sekadar koki. Ia adalah seorang *gastronomical influencer*, seorang *curator of comestibles*, seorang *maestro of mouthfeels*. Setidaknya, begitulah ia mendeskripsikan dirinya di bio Instagram-nya yang diikuti jutaan orang (dan mungkin beberapa bot). Dengan rambut ditata klimis ke belakang, kacamata berbingkai tebal tanpa lensa, dan syal sutra yang selalu tersampir di lehernya (bahkan saat memasak di dapur yang panas), Chef Rempah adalah perwujudan dari pretensi kuliner. Restorannya, "Esensi Rasa", hanya menyajikan hidangan dekonstruksi dengan nama-nama seperti "Bisikan Laut dalam Emulsi Busa Udara" atau "Tanah Subuh yang Direbus Perlahan".

Ketika asistennya yang setia (dan selalu tampak kurang tidur), Bambang, menunjukkan postingan viral tentang cabai ajaib, mata Chef Rempah berbinar di balik kacamata kosongnya. "Cabai melayang? Berwarna aneh? Ini... ini *disruptif*! Ini melampaui *molecular gastronomy*! Ini... *CSS Gastronomy*! Bambang, siapkan mobil! Kita harus mendapatkan spesimen ini!"

Beberapa jam kemudian, pintu apartemen Agus Pangaribuan digedor dengan kekuatan yang biasanya hanya digunakan oleh petugas penagih utang atau tim SWAT. Agus, yang sedang mencoba membuat cabai berwarna pelangi (`background: linear-gradient(to right, red, orange, yellow, green, blue, indigo, violet);`), membuka pintu dengan ragu.

Di depannya berdiri Chef Rempah, menjulang dengan aura percaya diri yang berlebihan, diapit oleh Bambang yang membawa tas pendingin kosong berlogo "Esensi Rasa".

"Ah, Tuan Pangaribuan, sang *visionary horticulturist*!" sapa Chef Rempah dengan senyum lebar yang tidak mencapai matanya. "Saya Chef Rempah Rengganis. Saya dengar Anda memiliki... *komoditas* yang sangat menarik."

"Ko-komoditas?" Agus tergagap, mundur selangkah.

"Ya, ya, cabai Anda! Yang bisa di-*style*! Sungguh sebuah *paradigm shift* dalam dunia *flavor profiling*! Bayangkan, cabai dengan `padding` rasa yang bisa diatur! Cabai dengan `border` kepedasan yang jelas! Cabai dengan `hover effect` yang mengubah warna saat disentuh lidah!" Chef Rempah berbicara cepat, tangannya bergerak-gerak seolah sedang mengarahkan orkestra rasa yang tak terlihat. "Saya ingin membelinya. Teknologi Anda. Hak eksklusif. Tawarkan harga Anda."

Agus panik. Teknologi? Ini hanya kecelakaan kode! Ia tidak punya apa-apa untuk dijual. "Ma-maaf, Chef, tapi ini... ini hanya... kebetulan. Saya tidak tahu cara kerjanya."

Chef Rempah mendengus. "Omong kosong! Setiap inovasi pasti ada *blueprint*-nya, *source code*-nya! Jangan merendah, Tuan Pangaribuan. Saya tahu Anda jenius. Sekarang, serahkan `stylesheet` cabai itu, atau... yah, mari kita tidak membuatnya menjadi tidak menyenangkan." Ada nada ancaman halus dalam suaranya.

Agus benar-benar ketakutan sekarang. Ia harus menakuti orang ini. Ide muncul di kepalanya. Cabai super pedas! Itu pasti akan membuat Chef Rempah lari terbirit-birit. Ia berlari kembali ke laptopnya, Chef Rempah dan Bambang mengikutinya masuk tanpa diundang. Dengan jari gemetar, Agus mulai mengetik kode untuk membuat cabai paling mengerikan yang bisa ia bayangkan.

```css
#cabe-pemusnah {
  background-color: red;
  border: 3px solid black;
  box-shadow: 0 0 20px darkred;
  font-weight: 900; /* SUPER PEDAS! */
  text-shadow: 1px 1px 2px red; /* Efek membara! */
  /* Ini dia! */
  audio: url('koplo-maut.mp3'); /* Eh, typo! Harusnya font-family atau apa gitu! */
  play-state: running;
  volume: 1.5; /* Maksimal! */
}
```

Terjadi kesalahan fatal. Dalam kepanikannya, alih-alih mengetik properti yang berhubungan dengan tampilan atau 'rasa' (seperti `font-weight` yang sebelumnya ia coba), Agus malah mengetik `audio`. Dan bukan sembarang audio. Sistemnya, dalam logika absurdnya, entah bagaimana mengakses folder musik Agus dan memilih file MP3 pertama yang ditemukannya: "Goyang Koplo Sampai Pagi.mp3".

Hasilnya seketika. Sebuah cabai di sistem hidroponik menyala merah membara, dikelilingi aura gelap. Tapi alih-alih hanya diam mengintimidasi, cabai itu mulai bergetar hebat dan... *memutar musik dangdut koplo dengan volume memekakkan telinga!* Dentuman gendang dan melodi organ tunggal yang ceria tapi agresif memenuhi apartemen sempit itu.

`DUG DUG CESS! TAK TAK GENDANG! OOOOAAAA OOOEEE!`

Agus terpaku ngeri. Chef Rempah terdiam sesaat, ekspresinya tak terbaca. Bambang menutup telinganya.

Lalu, Chef Rempah tertawa. Tawa yang menggelegar, bahkan melebihi volume musik dangdut itu. "HA HA HA! BRILLIANT! SUNGGUH DI LUAR NALAR! Cabai dengan *soundtrack* bawaan! Sebuah pengalaman multi-sensori! Pedas di lidah, panas di telinga! Ini... ini adalah masa depan! Pangaribuan, Anda benar-benar jenius gila!"

Chef Rempah kini menatap Agus dengan tatapan baru, campuran antara kekaguman dan keinginan posesif yang membara. "AgroSpectaGanza 3000 dimulai lusa. Pameran pertanian terbesar abad ini. Cabai ini... cabai ini akan menjadi bintangnya! Dan saya yang akan memperkenalkannya pada dunia!" Ia menunjuk cabai dangdut itu. "Aku akan mendapatkanmu, wahai *Capsicum Codus Dangdutus*!"

Agus menyadari dua hal: pertama, ia baru saja secara tidak sengaja menciptakan genre musik botani baru. Kedua, hidupnya akan menjadi jauh lebih rumit.

## Perlombaan Gila Menuju AgroSpectaGanza 3000

Keputusan dibuat dalam kabut panik dan dentuman musik koplo yang masih terngiang: Agus akan ikut AgroSpectaGanza 3000. Bukan hanya untuk melindungi ciptaan anehnya dari Chef Rempah, tapi juga karena ada hadiah uang tunai untuk kategori "Inovasi Hortikultura Terunik" yang cukup untuk membeli laptop baru yang tidak akan korslet jika terkena percikan air dari sistem hidroponik.

Perjalanan menuju lokasi pameran – sebuah kompleks raksasa di pinggir kota yang terlihat seperti persilangan antara bandara futuristik dan lumbung padi overdosis steroid – adalah sebuah epik tersendiri. Agus mengemas cabai-cabai CSS-nya dengan hati-hati dalam wadah styrofoam bekas makanan, masing-masing diberi label dengan properti CSS-nya (seperti `#00FFFF-pendar`, `#FFFF00-melayang`, dan tentu saja, `#FF0000-koplo`). Cabai koplo diletakkan di wadah terpisah yang dilapisi bahan peredam suara seadanya (handuk bekas dan beberapa lapis kardus). Ia juga membawa serta *bug zapper* nanasnya, karena mendengar rumor area pameran banyak nyamuk mutan seukuran burung pipit. Div si kucing ditinggal di rumah dengan persediaan makanan kering cukup untuk seminggu dan instruksi tegas untuk tidak menyentuh laptop (instruksi yang kemungkinan besar akan diabaikan).

Tanpa sepengetahuan Agus, perjalanannya tidak sendirian. Bu Puspita, dengan teropong opera dan buku catatannya, menguntitnya dari jarak aman menggunakan sepeda listrik sewaan. Ia yakin Agus sedang dalam misi membawa "benih anomali" ke pusat kendali musuh. Setiap belokan Agus dicatat, setiap lampu merah diinterpretasikan sebagai sinyal rahasia.

Sementara itu, Chef Rempah dan timnya (termasuk Bambang yang membawa semprotan penyegar ruangan beraroma *lemongrass* untuk menetralisir potensi bau aneh) melaju dengan van hitam mewah berlogo "Esensi Rasa", merencanakan strategi untuk 'mengakuisisi' cabai Agus di pameran.

Suasana di AgroSpectaGanza 3000 adalah hiruk-pikuk yang terorganisir (atau mungkin hanya hiruk-pikuk). Stan-stan memamerkan segala macam keajaiban pertanian modern: semangka berbentuk kubus sempurna ("Untuk penyimpanan yang efisien!"), tomat yang bisa mengirim notifikasi email singkat saat matang ("Jangan pernah lewatkan puncak kesegaran!"), hingga sapi perah yang menghasilkan susu rasa *bubble tea* (lengkap dengan *boba* alami – jangan tanya bagaimana).

Agus menghadapi tantangan pertamanya di meja pendaftaran. Petugas pendaftaran, seorang wanita paruh baya dengan kacamata tebal dan ekspresi lelah, menatap formulir Agus dengan bingung.

"Kategori... 'Sayuran Berinteraksi dengan Kode Styling'?" Petugas itu membaca dengan suara datar. "Maaf, Pak, kategori itu tidak ada. Pilihannya 'Buah Unggul', 'Sayur Organik Raksasa', 'Tanaman Hias Eksotis', atau 'Inovasi Teknologi Pertanian'."

"Ini... ini semacam inovasi teknologi pertanian?" Agus mencoba.

"Teknologinya apa, Pak? Pupuk baru? Sistem irigasi?"

"Bukan, Bu. Ini... CSS. Cascading Style Sheets."

Petugas itu menghela napas panjang. "Pak, ini pameran pertanian, bukan kursus web desain. Coba kategori 'Tanaman Hias Eksotis' saja, ya? Yang penting bentuknya aneh, kan?"

Agus menyerah. Ia didaftarkan di bawah kategori "Tanaman Hias Eksotis", diapit oleh stan yang memamerkan kaktus yang bisa menyanyikan lagu ulang tahun (dengan suara sumbang) dan stan lain yang menjual anggrek yang warnanya berubah sesuai mood pemiliknya (menurut brosurnya).

Chef Rempah, tentu saja, tidak mengalami masalah pendaftaran. Dengan status selebritinya, ia mendapatkan stan utama di aula pameran, tepat di sebelah panggung utama. Ia tidak membawa cabai asli (karena belum berhasil mencurinya), tapi ia membawa presentasi multimedia canggih dengan render 3D cabai CSS impiannya dan konsep "menu masa depan" berbasis *styling*.

Hari penilaian tiba. Suasana tegang, setidaknya bagi Agus. Bu Puspita berhasil menyelinap masuk dengan menyamar sebagai petugas kebersihan (lengkap dengan sapu dan kemoceng yang mencurigakan), matanya terus awas mencari "aktivitas subversif".

## Klimaks Koplo, Nanas Penyetrum, dan Penghargaan untuk Stopkontak

Panggung utama AgroSpectaGanza 3000 berkilauan di bawah sorotan lampu. Juri, terdiri dari seorang profesor botani tua yang tampak bosan, seorang birokrat dari kementerian pertanian yang terus menerus memeriksa ponselnya, dan seorang selebgram gaya hidup sehat yang lebih tertarik pada pencahayaan panggung untuk *selfie*, duduk dengan ekspresi menilai.

Chef Rempah tampil pertama untuk kategori "Inovasi Hortikultura Terunik" (entah bagaimana ia berhasil masuk kategori ini). Dengan gaya flamboyannya, ia memaparkan visinya tentang "Cabai Haute Couture", "Flavor Gradients", dan "Responsive Gastronomy". Penonton (kebanyakan penggemarnya dan beberapa petani yang tersesat) bertepuk tangan meriah, meskipun tidak ada yang benar-benar mengerti apa yang ia bicarakan.

Lalu, giliran Agus. Dengan lutut gemetar, ia membawa wadah-wadah styrofoamnya ke atas panggung. Ia mencoba menjelaskan konsep cabai CSS-nya, tapi suaranya tercekat. Ia menunjukkan cabai biru berpendar dan cabai kuning melayang. Penonton bergumam, beberapa tertarik, beberapa skeptis. Profesor botani mengangkat alis. Birokrat itu mulai mengetik sesuatu di ponselnya (mungkin memesan makan siang). Selebgram itu mencoba mencari sudut terbaik untuk foto cabai melayang.

"Dan... dan ini yang paling spesial," kata Agus, suaranya bergetar. Ia membuka wadah terakhir yang dilapisi handuk.

Seketika, keheningan pecah. Musik dangdut koplo meledak dari cabai merah membara itu, lebih keras dari sebelumnya.

`DHUAR! GENDANG BERTALU! SERULING MENYAYAT! OOOOAAAA OOOEEE!`

Reaksi penonton beragam. Beberapa menutup telinga, beberapa mulai bergoyang tanpa sadar, beberapa tampak bingung mencari sumber suara. Chef Rempah tersenyum penuh kemenangan dari sisi panggung.

Namun, ada konsekuensi tak terduga dari konser botani dadakan ini. Musik koplo yang keras dan bersemangat itu ternyata menarik perhatian sekelompok makhluk yang biasanya tidak diundang ke pameran pertanian: tikus got. Bukan sembarang tikus, tapi sekawanan tikus got berukuran lumayan besar yang tampaknya memiliki apresiasi mendalam terhadap irama dangdut koplo. Mereka muncul dari saluran pembuangan terdekat, hidung mereka berkedut mengikuti irama, mata kecil mereka berbinar-binar.

Dalam sekejap, area depan panggung berubah menjadi lantai dansa tikus. Mereka berlari-lari kecil, melompat-lompat, bahkan ada beberapa yang mencoba melakukan gerakan *breakdance* sederhana di sekitar cabai koplo Agus.

Kekacauan meletus. Penonton menjerit dan melompat ke kursi. Petugas keamanan yang kebingungan mencoba mengusir tikus dengan sapu, tapi tikus-tikus itu terlalu asyik bergoyang. Bu Puspita, dari balik pilar, bergumam, "Sudah kuduga! Tikus-tikus mutan yang dikendalikan! Ini pasti bagian dari rencana!"

Di tengah kekacauan itu, Chef Rempah melihat kesempatannya. Ia menyelinap ke panggung, berniat merebut cabai koplo yang menjadi pusat perhatian. "Milikku!" desisnya.

Agus, melihat Chef Rempah mendekati cabainya, bereaksi instinctively. Ia melangkah maju untuk melindungi ciptaannya. Dalam gerakannya yang panik, ia tidak sengaja menyenggol meja kecil di sampingnya, tempat ia meletakkan barang bawaannya, termasuk *bug zapper* nanas kesayangannya yang sudah ia colokkan ke stopkontak panggung karena nyamuk-nyamuk di sana memang seukuran burung pipit.

*Bug zapper* nanas itu terjatuh, tapi kabelnya masih terhubung. Saat menghantam lantai panggung, terjadi korsleting kecil. Lampu disko mini di daun nanasnya berkedip liar, dan sengatan listrik biru melompat dari kisi-kisinya, bukan ke serangga, tapi ke udara lembab yang dipenuhi... entah apa energi aneh dari cabai-cabai CSS itu.

Terjadi lonjakan energi yang sunyi namun terasa. Seluruh cabai CSS di atas panggung – milik Agus, dan beberapa prototipe awal yang dibawa Chef Rempah sebagai properti – tiba-tiba berkedip serempak. Lalu, semuanya berubah.

Warna biru neon, kuning melayang, merah koplo, semua lenyap. Yang tersisa hanyalah cabai-cabai berwarna abu-abu kusam (`color: #808080;`), tampak sedikit layu dan sangat, sangat biasa. Cabai yang melayang jatuh ke tangkainya dengan bunyi 'pluk' yang menyedihkan. Dan yang terpenting, musik dangdut koplo berhenti mendadak di tengah-tengah gebukan gendang.

Keheningan total menyelimuti panggung, hanya diselingi oleh suara decitan kecewa dari tikus-tikus yang pestanya tiba-tiba berakhir. Mereka saling pandang, mengangkat bahu tikus mereka, lalu bubar kembali ke saluran pembuangan, mungkin mencari sumber musik lain.

## Resolusi Abu-abu dan Masa Depan Berkangkung

Semua orang – penonton, juri, petugas keamanan, Chef Rempah, Agus, bahkan Bu Puspita di persembunyiannya – terdiam membisu, menatap tumpukan cabai abu-abu yang kini tampak sangat antiklimaks di atas panggung.

Para juri saling berbisik dengan bingung. Setelah beberapa menit berdiskusi penuh gestur ketidakpercayaan, profesor botani maju ke mikrofon. "Ehem... setelah pertimbangan yang... unik... para juri memutuskan untuk memberikan penghargaan khusus 'Inovasi Paling Membingungkan Tahun Ini' kepada..." Ia berhenti sejenak, menatap catatan di tangannya dengan ragu. "...Stopkontak Panggung Nomor 3. Atas kontribusinya yang tak terduga dalam mengembalikan... ee... keseimbangan estetika hortikultura."

Chef Rempah menggeram frustrasi. Cabai uniknya hilang, berubah menjadi komoditas pasar biasa. "Ini sabotase!" teriaknya pada Agus. "Anda sengaja merusak properti estetika kuliner saya! Anda akan mendengar dari pengacara saya tentang pelanggaran hak cipta *styling*!" Ia pergi dengan marah, diikuti Bambang yang dengan sigap menyemprotkan penyegar ruangan di belakangnya.

Agus hanya bisa menghela napas lega. Ia tidak menang (laptop baru harus menunggu), tapi setidaknya kekacauan ini berakhir. Ia mengumpulkan cabai-cabai abu-abunya, yang kini terasa berat dan membosankan. Mungkin memang lebih baik begini.

Bu Puspita menyelinap keluar dari pameran, pikirannya sudah menyusun teori konspirasi baru yang melibatkan senjata pemusnah estetika berbentuk nanas, tikus penari sebagai agen pengalih perhatian, dan stopkontak sebagai pusat kendali rahasia. Laporan panjang akan segera ia ketik untuk grup WA kompleks.

Kembali di apartemennya, Agus menemukan Div si kucing sedang tidur siang dengan damai di atas keyboard laptopnya yang menyala. Di layar, terlihat jendela terminal dengan satu baris perintah terakhir yang baru saja dieksekusi: `git revert HEAD --hard`. Semua file `style.css` berisi kode cabai ajaib telah terhapus permanen, dikembalikan ke versi sebelumnya yang kosong. Div mendengkur pelan, seolah baru saja menyelamatkan dunia (atau setidaknya kewarasan pemiliknya).

Agus Pangaribuan menatap pot-pot hidroponiknya. Cabai-cabai itu, setelah efek sengatan nanas dan pembersihan kode oleh Div, kini benar-benar normal. Hijau, merah, kecil, pedas biasa. Tidak ada lagi warna neon, tidak ada lagi yang melayang, tidak ada lagi irama koplo. Semuanya kembali seperti semula.

Ia tersenyum tipis. Mungkin dunia belum siap untuk CSS Gastronomy. Mungkin ia juga belum siap. Ia berjalan ke dapur, mengambil sebungkus benih baru dari laci. Bukan cabai.

"Mungkin kangkung lebih mudah," gumamnya pada diri sendiri. "Setidaknya aku tahu properti CSS apa yang cocok untuknya: `display: block; width: 100%;`."

Di sudut ruangan, *bug zapper* nanas berkedip sekali dengan lampu disko mininya, seolah setuju.

---
**Illustration:** "An absurd scene at a chaotic agricultural fair (AgroSpectaGanza 3000). On a brightly lit stage, a nervous young man (Agus) stands beside a hydroponic setup with dull grey chili peppers. In front of the stage, a crowd of large sewer rats wearing tiny party hats are disappointedly leaving after dancing to music that has suddenly stopped. A flamboyant celebrity chef (Chef Rempah) is yelling angrily at Agus. In the background, a pineapple-shaped bug zapper with mini disco lights lies on the stage floor near an electrical socket that has a blue ribbon prize attached to it. A middle-aged woman (Bu Puspita) disguised poorly as a cleaner peeks from behind a pillar, taking notes frantically."