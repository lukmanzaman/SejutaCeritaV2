# Kode Ikan Mentah Penentu Gaya

## Sebuah Restoran yang Sedikit Terlalu Interaktif

Budi Santoso bukanlah tipe pria yang mudah mengambil risiko, terutama dalam hal kencan pertama. Pilihan restorannya biasanya berkisar antara "tempat makan dengan porsi besar dan wifi gratis" hingga "warung tenda yang lokasinya strategis dekat halte bus". Namun, demi Rina Wulandari, seorang desainer grafis yang entah bagaimana setuju untuk keluar bersamanya, Budi memberanikan diri. Pilihannya jatuh pada "Kode Ikan", sebuah restoran sushi yang baru dibuka dan konon katanya *avant-garde*, sebuah kata yang Budi pelajari dari brosur restoran tersebut dan langsung sedikit menyesal telah membacanya.

Saat mereka masuk, interior Kode Ikan tampak… kosong. Minimalis mungkin kata yang lebih sopan. Dinding putih polos, meja kayu sederhana, lampu gantung berbentuk aneh yang tidak menyala. "Tempatnya unik ya," kata Rina, mencoba terdengar antusias. Budi hanya mengangguk, otaknya yang terbiasa dengan struktur logis kode pemrograman berusaha mencari pola dalam kekosongan ini. "Mungkin ini pendekatan *mobile-first*," gumamnya pada diri sendiri, "kontennya baru muncul kalau ada interaksi."

Seorang pelayan bernama Agus mendekat dengan keanggunan yang sedikit dipaksakan, seolah-olah dia baru saja menyelesaikan kursus kilat "Berjalan Tanpa Menumpahkan Air (Secara Metaforis)". "Selamat datang di Kode Ikan," sapanya dengan nada datar yang anehnya menenangkan sekaligus mengkhawatirkan. "Di sini, pengalaman bersantap Anda sepenuhnya dikendalikan oleh harmoni antara pilihan kuliner dan *Cascading Style Sheets*."

Budi mengerjap. "Maaf, apa tadi?"
Rina menyikutnya pelan. "CSS, Budi. Seperti yang kamu kerjakan itu."
"Ah, CSS," kata Budi, merasa sedikit lebih nyaman di wilayah yang dikenalnya, meskipun konteksnya terasa salah secara fundamental. "Jadi… restorannya pakai *framework* apa? Bootstrap? Tailwind?"

Agus tersenyum tipis, senyum yang menyimpan ribuan baris kode error yang belum ter-debug. "Bukan, Pak. Chef kami, Chef Kenji Yamamoto, atau yang lebih dikenal sebagai Chef Selector, secara pribadi menulis setiap baris kode untuk mengatur atmosfer ruangan ini sesuai dengan esensi pesanan Anda. Setiap hidangan memiliki *stylesheet*-nya sendiri."

## Ketika Salmon Bertemu Selector Universal

Rina, yang jelas lebih bisa menghargai konsep daripada Budi, tampak tertarik. "Wow, jadi kalau saya pesan sesuatu, ruangannya akan berubah?"
"Tepat sekali, Bu," jawab Agus. "Silakan coba."

Rina memutuskan untuk memulai dengan yang klasik. "Saya pesan Salmon Sashimi."
Agus mengangguk, mengeluarkan tablet yang tampak mencurigakan, lalu mengetik sesuatu dengan cepat. Di ujung ruangan, di balik meja sushi yang diterangi cahaya biru lembut, Chef Selector menerima pesanan melalui layar monitornya. Jemarinya yang lentik mulai menari di atas keyboard dengan kecepatan mengkhawatirkan. Di layar besar di belakangnya (yang sebelumnya menampilkan ikan koi digital berenang malas), muncul baris-baris kode:

```css
.salmon-sashimi-order-rina {
  target-table: #table-7;
  background-color: #FA8072; /* Salmon Pink */
  lighting-ambient: soft-warm 0.8;
  sound-element: 'gentle-stream.ogg' loop volume(0.3);
  wall-texture-opacity: 0.1;
  transition: all 2.5s ease-in-out;
}
```

Seketika, dinding di sekitar meja mereka perlahan memancarkan semburat oranye kemerahan yang hangat. Lampu di atas mereka meredup sedikit, menciptakan suasana intim. Terdengar samar-samar suara aliran air yang menenangkan. Bahkan tekstur dinding yang tadinya polos kini tampak memiliki pola gelombang halus yang nyaris tak terlihat.

"Luar biasa!" seru Rina. Sushinya datang, disajikan di atas piring batu hitam yang kontras indah dengan warna ruangan. Rasanya, menurut Rina, segar dan bersih, persis seperti suasana yang tercipta.

Budi, meskipun terkesan dengan teknologinya, merasa gatal untuk menunjukkan keahliannya. "Oke, giliran saya," katanya pada Agus. "Saya mau Unagi Nigiri. Tapi bisa nggak, nasinya itu… umm… diberi `border-radius: 5px`? Biar sudutnya lebih halus."

Agus menatap Budi sejenak, ekspresinya tak terbaca. Mungkin campuran antara kebingungan profesional dan keinginan mendadak untuk banting setir jadi peternak lele. Dia mengetik permintaan aneh itu ke tabletnya.

Chef Selector menerima pesanan kedua. Alisnya bertaut. Permintaan `border-radius` pada nasi jelas tidak ada dalam dokumentasi API kuliner miliknya. Tapi dia adalah seorang profesional. Dia mulai mengetik dengan lebih energik, seolah sedang bertarung dengan bug yang sangat membandel.

```css
#unagi-nigiri-order-budi-table-7 {
  background-color: #654321; /* Dark Eel Sauce Brown */
  lighting-spotlight: harsh-yellow 1.2 target(#table-7);
  sound-element: 'mainframe-hum.wav' loop volume(0.5);
  wall-texture: url('old-brick-pattern.jpg');
  special-request: /* Radius Nasi? Abaikan. Tambahkan Sesuatu yang Aneh */
  --quirk-factor: 5;
  font-family: 'Comic Sans MS', cursive !important; /* Karena Kenapa Tidak? */
  animation: table-light-flicker 1s infinite alternate;
}
```

Hasilnya… dramatis. Warna oranye lembut segera tergantikan oleh coklat gelap yang muram. Lampu sorot kuning yang keras menimpa meja mereka, membuat Rina menyipitkan mata. Suara aliran air lenyap, digantikan dengungan rendah seperti server komputer yang bekerja terlalu keras. Yang paling mengganggu, tulisan-tulisan elegan di menu digital dan tanda-tanda kecil di dinding tiba-tiba berubah menjadi font Comic Sans. Lampu di atas meja mereka mulai berkedip-kedip pelan.

"Nah, ini baru *styling*!" seru Budi, sama sekali tidak menyadari ekspresi ngeri di wajah Rina. "Lihat, Rin? Penggunaan `!important` pada font itu agak berlebihan sih, tapi efek `animation`-nya cukup halus, kan?"

Rina hanya bisa menatap Unagi Nigiri-nya, yang sekarang tampak disinari seperti barang bukti di TKP, sementara dengungan mainframe memenuhi udara. Nafsu makannya mendadak hilang, tergantikan oleh migrain yang mulai berdenyut.

## Perang Spesifisitas dan Kekacauan Cascade

Keadaan memburuk ketika meja di sebelah mereka, yang dihuni oleh sekelompok pria berjas yang tampak sangat penting dan sangat lapar, memesan "Volcano Tuna Roll with Extra Dynamite Sauce". Chef Selector, kini tampak berkeringat di bawah tekanan *deadline* kuliner, mengetik dengan panik.

```css
.volcano-roll-table-8.extra-dynamite {
  background-gradient: linear-gradient(to bottom, #FF4500, #FF0000);
  lighting-strobe: red 0.2s interval(0.5s);
  sound-element: 'explosion-distant.mp3' volume(0.8);
  text-shadow: 3px 3px 8px #FFFF00;
  filter: contrast(1.8) saturate(2.5);
  z-index: 9999 !important; /* HARUS TERLIHAT! */
}
```

Ruangan meledak dalam warna merah-oranye menyilaukan yang berdenyut cepat. Lampu strobo merah mulai berkedip, bertabrakan hebat dengan kedipan lampu kuning di meja Budi dan sisa-sisa warna salmon dari pesanan Rina yang belum sepenuhnya pudar. Suara ledakan samar bersaing dengan dengungan mainframe dan suara aliran air yang entah kenapa muncul lagi sebentar sebelum lenyap ditelan `z-index` yang lebih tinggi. Tulisan Comic Sans kini memiliki bayangan kuning neon yang menyakitkan mata.

"Ini… ini bencana *rendering*!" pekik Budi, kali ini terdengar khawatir. "Terlalu banyak *global style* yang bertabrakan! *Specificity*-nya kacau balau!"

Pelanggan lain mulai panik. Seorang wanita berteriak karena lampu hijaunya (mungkin dari pesanan Edamame) tiba-tiba berubah jadi ungu terang (kemungkinan efek samping dari pesanan Taro Bubble Tea di ujung ruangan). Agus sang pelayan berlari kesana kemari, mencoba menenangkan tamu sambil diam-diam menghapus properti `position: absolute; top: -9999px;` dari elemen meja yang hampir melayang ke langit-langit.

## Pencerahan di Tengah Kekacauan Kode

Di tengah kekacauan visual dan auditori itu, Rina, sang desainer grafis, mengalami momen pencerahan. Awalnya dia hanya merasa pusing dan ingin muntah. Tapi kemudian, otaknya yang terlatih untuk melihat pola dalam kekacauan mulai bekerja. Dia tidak melihat warna atau cahaya; dia melihat *hex codes*, *selectors*, *conflicting properties*. Dia melihat sebuah *stylesheet* raksasa yang ditulis dengan semangat membara tapi tanpa struktur sama sekali.

Dan tiba-tiba dia sadar. Ini bukan sekadar gimmick restoran canggih. Chef Selector ini… dia benar-benar *percaya* bahwa CSS yang ditulisnya *mengendalikan* esensi sushinya. Harmoni visual *adalah* harmoni rasa baginya. Permintaan `border-radius` Budi bukan sekadar permintaan aneh, itu adalah upaya untuk mengganggu *integritas struktural* unaginya di level fundamental! Kegilaan ini bukan pertunjukan, ini adalah sistem kepercayaan yang sangat spesifik dan sangat aneh. Restoran ini dijalankan oleh seorang pria yang mengalami semacam *synesthesia* kode-kuliner atau delusi tingkat tinggi yang melibatkan properti CSS.

Alih-alih kabur (pilihan yang sangat rasional saat itu), Rina merasa kasihan sekaligus tergelitik. Dia berdiri dan berjalan menuju Chef Selector yang kini sedang menarik-narik rambutnya sambil menatap layar penuh tanda seru merah.

"Chef," panggil Rina lembut, suaranya nyaris tak terdengar di tengah hiruk-pikuk CSS. "Mungkin… mungkin Anda perlu mencoba menggunakan *nested selectors* atau *custom properties* untuk setiap meja? Definisikan variabel global untuk tema dasar, lalu *override* secara spesifik per area?"

Chef Selector mendongak, matanya liar tapi ada secercah harapan di sana. Dia menatap Rina, lalu kembali ke kodenya. Jemarinya mulai mengetik lagi, kali ini lebih lambat, lebih hati-hati. Dia mencoba menerapkan saran Rina, membuat *container div* virtual untuk setiap meja, mengelompokkan *style* dengan lebih logis.

```css
/* Refactoring Global */
:root {
  --base-light: 0.7;
  --base-sound-volume: 0.2;
}

/* Meja Spesifik */
#table-7-container {
  background-color: var(--table7-bg, #FFFFFF); /* Default putih */
  lighting-ambient: var(--table7-light, var(--base-light));
  sound-element: var(--table7-sound, none) volume(var(--base-sound-volume));
  transition: all 1.5s ease-out;
}

/* Aplikasi ke Pesanan Budi di Meja 7 */
#table-7-container {
  --table7-bg: #654321;
  --table7-light: 1.0; /* Sedikit modifikasi */
  --table7-sound: 'mainframe-hum-muted.wav'; /* Versi lebih halus */
  font-family: 'Roboto', sans-serif !important; /* FIX DARURAT FONT */
}
```

Perlahan, keajaiban terjadi. Strobo merah meredup menjadi cahaya hangat di sekitar meja sebelah. Dengungan di meja Budi menjadi lebih lembut, dan yang terpenting, Comic Sans lenyap, digantikan font sans-serif yang jauh lebih sopan. Setiap meja mulai memiliki atmosfernya sendiri yang koheren, terisolasi dari kekacauan meja lain. Ruangan tidak lagi terasa seperti medan perang CSS, melainkan galeri seni interaktif yang… yah, masih sangat aneh, tapi setidaknya tidak menyebabkan kejang.

## Epilog dengan Sedikit Padding

Budi sama sekali tidak menangkap nuansa psikologis atau kuliner dari apa yang baru saja terjadi. Dia hanya lega bahwa tampilan restorannya kini "lebih *valid* secara W3C". Dia menghabiskan sisa malam itu menjelaskan kepada Rina tentang keuntungan menggunakan `rem` daripada `px` untuk *responsiveness*, sementara Rina sesekali bertukar pandang penuh arti (yang artinya mungkin hanya mereka berdua yang tahu) dengan Chef Selector.

Kencan itu jelas bukan sukses dalam arti konvensional. Tapi saat mereka berjalan keluar dari Kode Ikan, meninggalkan Chef Selector yang kini sedang asyik bereksperimen dengan `box-shadow` untuk menggambarkan rasa *umami*, Rina tersenyum. "Setidaknya," katanya pada Budi, "itu tidak membosankan."

Budi mengangguk setuju. "Ya. Dan aku jadi punya ide untuk *refactoring* CSS di proyek kantor besok."

Di suatu tempat di alam semesta, sebuah konstanta universal yang mengatur hubungan antara ikan mentah dan kode komputer mungkin baru saja sedikit disesuaikan. Atau mungkin tidak. Sulit untuk mengatakannya dengan pasti.

---
**Illustration:** "A frantic sushi chef with wild hair, wearing glasses perched on his nose, furiously typing CSS code onto a glowing screen. Around him, a minimalist sushi restaurant is chaotically flashing different colors (salmon pink clashing with wasabi green and eel brown), spotlights flickering erratically, and digital text on the walls glitching between elegant script and Comic Sans. A confused couple (one man looking intently at the code, one woman looking horrified at the flashing lights) sits at a table amidst the visual chaos, their sushi looking nervously vibrant under a harsh spotlight."