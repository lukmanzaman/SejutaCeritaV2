# Pergulatan Gaya di Persimpangan Rumpil

Pak Blenggo, seorang maestro kuliner kaki lima yang merangkap sebagai filsuf tata letak digital paruh waktu, sedang khusyuk mengatur ulang komposisi dagangannya. Gerobak dorongnya, yang dengan bangga ia namai "Gerobak Estetika V.3.0," bukan sekadar tempat menjajakan gorengan dan es teh manis rasa algoritma. Bagi Pak Blenggo, gerobak itu adalah kanvas hidup, sebuah *dokumen* HTML berjalan yang gaya visualnya ia kendalikan dengan presisi seorang *front-end developer* berpengalaman, meskipun pengalamannya hanya sebatas mengamati tutorial di konter pulsa langganannya.

## Bab Satu: Struktur Dasar dan Selektor Pertama

Pagi itu di Jalan Rumpil Raya, sebuah arteri perkotaan yang lebih menyerupai eksperimen perencanaan tata ruang yang gagal daripada jalan sungguhan, Pak Blenggo bergumam pada dirinya sendiri. "Hmm, `div.wadah-utama` ini... `padding`-nya kurang pas. Tahu isinya jadi terlalu mepet ke `border` penggorengan," keluhnya sambil menggeser tumpukan tahu sumedang beberapa milimeter ke kiri dengan ujung spatula.

Gerobak Estetika V.3.0 memang dirancang dengan filosofi *markup* semantik. Bagian utama penggorengan dianggap sebagai `<main>`, area minuman dingin adalah `<aside>`, dan etalase kecil tempat memajang kerupuk udang renyah berlabel `nav.kerupuk-menu`. Setiap elemen memiliki kelas atau ID unik dalam benak Pak Blenggo. Tahu Sumedang masuk dalam kelas `.gorengan.protein-kedelai`, sementara bakwan jagung diklasifikasikan sebagai `.gorengan.karbohidrat-renyah`.

"Pak Blenggo!" Sebuah suara melengking memecah konsentrasinya. Itu Bu Retno, pelanggan setia yang selalu punya permintaan aneh. "Es teh manisnya satu, tapi `font-weight`-nya jangan terlalu `bold`, ya. Kemarin kemanisan."

Pak Blenggo menghela napas. Menerjemahkan permintaan pelanggan ke dalam properti CSS yang relevan adalah tantangan tersendiri. "Baik, Bu Retno. Saya atur `opacity` gulanya jadi 0.8 saja, biar tidak terlalu dominan," jawabnya sambil mengaduk es teh dengan gerakan yang terukur, seolah sedang menyesuaikan nilai HSL pada *color picker*.

Masalah sebenarnya hari itu bukanlah permintaan Bu Retno, melainkan perilaku `div.saus-kacang` yang sulit diatur. Wadah saus kacang itu, entah kenapa, selalu tampak sedikit keluar dari *flow* normal tata letak gerobaknya. "Dasar elemen `inline-block` bandel," gerutu Pak Blenggo. "Mungkin harus saya paksa `display: block` dan kasih `margin: auto` biar dia ke tengah."

Ia mencoba mendorong wadah itu sedikit, lalu mundur selangkah untuk mengamati hasilnya dari perspektif *user*. "Belum... belum `center` sempurna. Mungkin ada `float` yang belum di-*clear* dari elemen sebelumnya?" Ia melirik curiga pada tumpukan tempe mendoan di sebelahnya. Tempe mendoan memang terkenal suka mengambang (`float: left`) jika tidak diawasi.

## Bab Dua: Konflik Float dan Munculnya Pesaing Inline

Konflik `float` ternyata lebih rumit dari dugaan Pak Blenggo. Tempe mendoan itu, dengan teksturnya yang lebar dan agak lemas setelah digoreng, memang memiliki tendensi alami untuk 'mengambang' dan mengganggu elemen-elemen di sekitarnya. Setiap kali Pak Blenggo mencoba menatanya rapi dalam wadah `.gorengan.protein-nabati`, beberapa potong pasti akan sedikit bergeser, mendorong wadah saus kacang atau bahkan mengganggu `line-height` antara barisan gorengan.

"Ah, ini pasti karena saya lupa menambahkan `clearfix` *hack* setelah wadah tempe!" seru Pak Blenggo, menepuk jidatnya. Ia segera mengambil beberapa lembar daun pisang—versi analog dari pseudo-elemen `::after` dengan `content: ''; display: table; clear: both;`—dan menyelipkannya secara strategis di antara wadah tempe dan saus kacang. Ajaib! Wadah saus kacang langsung duduk manis di tempatnya, tidak lagi terpengaruh oleh 'float' si tempe.

Namun, masalah baru muncul dari seberang jalan. Seorang penjual baru, Pak Jajang, hadir dengan gerobak yang... yah, secara estetika sangat berbeda. Gerobak Pak Jajang adalah perwujudan dari *inline styling*. Semua elemen tampak diletakkan serampangan, tanpa struktur yang jelas. Warna-warni catnya mencolok dan tidak harmonis (`color: #FF00FF; background-color: yellow; font-family: 'Comic Sans MS', cursive;` dalam bentuk nyata). Harga ditulis langsung di badan gerobak dengan spidol permanen (`style="font-size: 48px; font-weight: 900; text-decoration: underline wavy red;"`).

Pak Blenggo memandang gerobak itu dengan campuran ngeri dan kasihan. "Kasihan... dia tidak mengerti keindahan *separation of concerns*. Mencampur konten (HTML), presentasi (CSS), dan mungkin juga *behavior* (JavaScript? Siapa tahu dia punya bel otomatis?) dalam satu tempat. Tidak *maintainable* sama sekali," gumamnya pada sepotong bakwan.

Ironisnya, beberapa pelanggan tampak tertarik dengan pendekatan *brute force* Pak Jajang. Mungkin karena kesederhanaan—atau kekacauan—yang jujur. Seorang pemuda menghampiri gerobak Pak Jajang. "Bang, sosis solonya satu, tapi pedesnya level `important` ya!"

Pak Blenggo tersentak. `!important`? Itu adalah deklarasi berbahaya dalam dunia CSS, sebuah cara untuk menimpa semua aturan spesifisitas lainnya. Menggunakannya sembarangan bisa menyebabkan kekacauan gaya yang sulit diperbaiki. Apa jadinya jika konsep itu diterapkan pada tingkat kepedasan?

Pak Jajang, tanpa ragu, menyiram sosis solo pesanannya dengan sambal ekstra berkali-kali. "Siap, Mas! Pedasnya `!important` ini, dijamin nampol!"

Pak Blenggo hanya bisa menggelengkan kepala. Dunia persilatan kaki lima Jalan Rumpil Raya semakin tidak terduga.

## Bab Tiga: Debugging Rasa dan Responsivitas Pelanggan

Hari semakin siang, Jalan Rumpil Raya semakin ramai. Pelanggan datang silih berganti, masing-masing dengan *request* yang membutuhkan penyesuaian *style* unik pada pesanan mereka. Pak Blenggo merasa seperti sedang menghadapi gelombang *user agent* yang berbeda-beda, masing-masing menginterpretasikan 'rasa enak' dengan caranya sendiri.

Seorang wanita paruh baya mengeluh, "Pak, kemarin pisang gorengnya enak, tapi kok hari ini agak `kerning`-nya renggang ya? Gigitannya jadi kurang pas."

Pak Blenggo mengerutkan kening. *Kerning* pada pisang goreng? Absurd. Tapi ia adalah profesional. "Mohon maaf, Bu. Mungkin adonan tepungnya kemarin `letter-spacing`-nya sedikit negatif. Hari ini saya coba normalkan kembali `word-spacing` antar gigitannya," jawabnya diplomatis sambil memilihkan pisang goreng yang tampak paling proporsional.

Lalu datang seorang mahasiswa yang tampak lelah. "Pak, saya pesan paket hemat komplit. Tapi tolong atur `z-index`-nya ya. Saya mau nasi dulu, baru lauk, terus sambel di paling atas, tapi kerupuknya harus `position: absolute` di pojok kanan atas piring, jangan ketutupan apa-apa."

Ini adalah tantangan *layouting* yang sesungguhnya. Pak Blenggo mengambil piring sebagai *viewport*. Ia menata nasi (`z-index: 1`), lalu lauk (`z-index: 2`), dan sambal (`z-index: 3`). Untuk kerupuk, ia meletakkannya dengan hati-hati di pojok kanan atas, memastikan tidak ada elemen lain yang menimpanya. "Begini, Mas? Kerupuknya sudah `position: absolute; top: 0; right: 0; z-index: 999;`," jelas Pak Blenggo. Mahasiswa itu mengangguk puas.

Masalah terbesar datang dari seorang bapak berkumis tebal yang mengendarai sepeda motor modifikasi aneh, mirip persilangan antara skuter dan mesin jahit. Beliau memesan es jeruk. Setelah mencicipi seteguk, beliau berseru, "Pak! Ini `gradient`-nya salah! Saya minta dari manis ke asam halus (`linear-gradient(to bottom, #FFD700, #FFA500)`), tapi ini kok terasa ada `hard stop` di tengah?"

Pak Blenggo terperangah. Bagaimana mungkin rasa bisa memiliki *gradient* dengan *hard stop*? Ia mencoba mencicipi sedikit. Anehnya, ia bisa merasakan apa yang dimaksud bapak itu. Ada transisi rasa yang kurang mulus. "Wah, maaf, Pak. Sepertinya *mixer* saya tadi `transition-timing-function`-nya 'step-end', bukan 'ease-in-out'. Saya buatkan yang baru dengan *easing* yang lebih halus."

Saat Pak Blenggo sedang sibuk me-*refactor* es jeruk, ia melihat Pak Jajang di seberang jalan sedang kebingungan. Gerobak *inline style*-nya kini benar-benar kacau. Saus tumpah, gorengan tercampur aduk, dan papan harganya miring hampir lepas. Tampaknya pendekatan tanpa struktur itu akhirnya mencapai batasnya. *Maintenance hell* dalam bentuk nyata.

## Bab Empat: Pencarian Resep Tahu Tengah Sempurna dan Ancaman Media Query

Di tengah kesibukan melayani pelanggan dengan permintaan *styling* yang makin ajaib, Pak Blenggo tak pernah melupakan misi pribadinya: menemukan atau menyempurnakan Resep Tahu Tengah Sempurna. Bukan sekadar tahu isi biasa, tapi tahu yang isiannya benar-benar berada tepat di tengah, seimbang dari segala sisi, sebuah perwujudan fisik dari `margin: 0 auto; display: block; text-align: center; vertical-align: middle;` dalam dunia kuliner.

Legenda mengatakan, resep ini ditulis dalam format pseudo-CSS kuno pada daun lontar yang tersembunyi di suatu tempat, mungkin di perpustakaan arsip kota yang terkenal karena sistem katalognya yang lebih rumit dari *specificity wars* di proyek CSS besar. Mencari resep ini adalah *MacGuffin* dalam hidup Pak Blenggo, alasan mengapa ia begitu terobsesi dengan keteraturan dan keseimbangan.

"Mungkin kuncinya ada pada `flexbox`?" gumam Pak Blenggo sambil menatap tahu-tahu yang belum diisi. "Jika tahu adalah *container*, dan isian adalah *item*, maka `display: flex; justify-content: center; align-items: center;` seharusnya bisa bekerja..."

Namun, menerapkan konsep *flexbox* pada tahu goreng bukanlah hal mudah. Bagaimana cara mendefinisikan *flex container* pada bahan makanan yang bentuknya tidak konsisten? Dan bagaimana memastikan isian (sayuran, daging cincang, bihun) bertindak sebagai *flex item* yang patuh? Ini adalah tantangan yang membutuhkan lebih dari sekadar spatula dan wajan. Mungkin perlu semacam *preprocessor* adonan?

Tiba-tiba, sebuah mobil sedan hitam mengkilat berhenti di depan gerobaknya. Kaca mobil turun perlahan, memperlihatkan seorang pria berjas rapi dengan kacamata hitam, meskipun hari mulai mendung. Pria itu tidak turun, hanya berkata dengan nada datar, "Pak Blenggo, kami dari Departemen Penataan Estetika Ruang Publik (DPERP). Kami mendapat laporan bahwa `viewport width` gerobak Anda tidak sesuai dengan `@media query` peraturan tata ruang Jalan Rumpil Raya untuk `max-width: 600px`."

Pak Blenggo terkejut. `@media query`? Peraturan tata ruang menggunakan sintaks CSS?

"Maaf, Pak," jawab Pak Blenggo, mencoba tenang. "Gerobak Estetika V.3.0 ini sudah *fully responsive*. Saya sudah menerapkan *breakpoints* yang sesuai. Mungkin Bapak melihatnya dari *device* dengan *pixel density* yang tidak standar?"

Pria berjas itu mengangkat tablet. "Sistem kami mendeteksi adanya `overflow-x: scroll` pada elemen `.etalase-kerupuk` Anda saat *viewport* di bawah 600px. Ini melanggar pedoman *mobile-first*. Anda punya waktu 24 jam untuk memperbaiki *layout shift* ini, atau kami akan menerapkan `display: none !important;` pada izin usaha Anda."

Ancaman itu mengerikan. `display: none !important;` pada izin usaha? Itu berarti usahanya akan lenyap begitu saja dari *rendering* ekonomi Jalan Rumpil Raya!

## Bab Lima: Resolusi dengan !important dan Harmoni Baru

Pak Blenggo panik. Memperbaiki `overflow-x` pada etalase kerupuk dalam 24 jam sambil tetap melayani pelanggan dan memikirkan Resep Tahu Tengah Sempurna? Ini adalah *bug fixing* di bawah tekanan. Ia mencoba berbagai solusi: mengganti `display: block` menjadi `inline-block`, mencoba `white-space: nowrap` dengan `overflow: hidden`, bahkan mempertimbangkan `flex-wrap: wrap` untuk kerupuk-kerupuknya. Tapi tidak ada yang berhasil sempurna tanpa mengorbankan estetika atau kapasitas.

Sementara itu, di seberang jalan, Pak Jajang tampak semakin putus asa. Gerobaknya benar-benar tidak berfungsi. Pelanggan mulai meninggalkannya. Pak Blenggo, di tengah kepanikannya sendiri, merasa sedikit iba. Bagaimanapun, mereka adalah sesama pejuang *markup* jalanan.

Tiba-tiba, inspirasi datang dari tempat yang tak terduga. Ia teringat teriakan pelanggan Pak Jajang: "Pedesnya level `important`!"

`!important`. Deklarasi pamungkas. Berisiko, tapi kuat. Bagaimana jika... bagaimana jika ia menggunakannya bukan untuk rasa, tapi untuk tata letak?

Dengan hati-hati, Pak Blenggo mengambil catatan kecilnya (yang ia sebut `custom.css`) dan menulis sebuah aturan baru dalam benaknya, ditujukan khusus untuk etalase kerupuk pada *viewport* kecil:

```css
@media (max-width: 600px) {
  nav.kerupuk-menu {
    overflow-x: hidden !important; /* Paksa sembunyikan overflow */
    white-space: normal !important; /* Izinkan teks/item wrap */
    padding-right: 5px !important; /* Beri sedikit ruang aman */
  }
}
```

Ia tidak bisa benar-benar mengetik kode itu, tentu saja. Tapi ia menata ulang kerupuknya dengan *semangat* aturan `!important` tersebut. Ia sedikit memadatkan susunan kerupuk, memastikan tidak ada yang menonjol keluar dari batas etalase, bahkan jika itu berarti sedikit mengorbankan `margin` antar kerupuk. Hasilnya? Etalase tampak sedikit lebih padat pada 'lebar layar' sempit, tapi tidak ada lagi *overflow* yang mengganggu. Secara visual, itu berhasil.

Tepat saat ia selesai, mobil DPERP kembali. Pria berjas itu memeriksa lagi dengan tabletnya. Ia mengangguk tipis. "Hmph. `Overflow` teratasi. Anda lolos kali ini, Pak Blenggo. Tapi ingat, kami selalu meng-*inspect element*." Mobil itu melaju pergi.

Pak Blenggo menghela napas lega. Ia kemudian melihat ke seberang jalan. Pak Jajang sedang duduk lesu di samping gerobaknya yang berantakan. Didorong oleh rasa solidaritas sesama 'developer' jalanan, Pak Blenggo menghampirinya.

"Pak Jajang," sapanya lembut. "Gerobak Anda... mungkin butuh sedikit *refactoring*."

Pak Jajang mendongak, matanya sayu. "Saya tidak mengerti, Pak Blenggo. Saya hanya menaruh semuanya di mana saya suka (`style="..."`). Kenapa jadi begini?"

"Itulah masalahnya, Pak," kata Pak Blenggo. "Terlalu banyak *inline style* itu sulit di-*maintain*. Coba pisahkan strukturnya (HTML) dari gayanya (CSS). Buat *stylesheet* terpisah, meskipun hanya dalam pikiran. Gunakan *class* dan *ID* untuk konsistensi."

Pak Blenggo kemudian menghabiskan waktu setengah jam berikutnya menjelaskan konsep dasar `div`, `span`, *selector*, `padding`, `margin`, dan pentingnya `reset.css` (dalam konteks membersihkan gerobak sebelum ditata ulang) kepada Pak Jajang. Anehnya, Pak Jajang mulai mengerti.

Beberapa hari kemudian, Gerobak Pak Jajang tampak berbeda. Masih berwarna-warni, tapi lebih terstruktur. Ia bahkan mulai menggunakan wadah-wadah terpisah untuk jenis gorengan yang berbeda (`<div class="gorengan pedas">`, `<div class="gorengan manis">`). Ia masih suka menggunakan warna-warna cerah, tapi kini lebih terkendali, seolah ia sudah menemukan palet warna (`variables.css`)-nya sendiri.

Pak Blenggo tersenyum. Jalan Rumpil Raya mungkin masih kacau, tapi setidaknya kini ada sedikit lebih banyak harmoni visual. Dan soal Resep Tahu Tengah Sempurna? Ia masih mencarinya. Tapi ia punya firasat, jawabannya mungkin tidak hanya terletak pada `margin: auto` atau `flexbox`, tapi pada keseimbangan antara struktur, gaya, dan mungkin... sedikit `!important` pada saat yang tepat. Ia kembali ke Gerobak Estetika V.3.0, siap untuk *deploy* batch gorengan berikutnya.

---
**Illustration:** "A slightly chaotic Indonesian street food cart named 'Gerobak Estetika V.3.0'. The vendor, Pak Blenggo, a middle-aged man wearing a peci hat and glasses, is frowning intently at a container of peanut sauce, muttering CSS properties like 'position: absolute'. Around him, various food items (tofu, tempeh, fritters) are arranged with an uncanny sense of layout structure, some labeled with handwritten cardboard signs resembling HTML tags like `<main>` or `<div class=".gorengan">`. In the background, across the quirky street 'Jalan Rumpil Raya', another garishly colored food cart representing 'inline styles' looks messy and disorganized."