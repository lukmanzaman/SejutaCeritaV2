# Anomali Elastisitas Merah Delima

Ardiwiryo Penatarupa, atau Ardi bagi mereka yang tidak punya waktu luang tiga detik ekstra untuk menyebut nama lengkapnya (dan sejujurnya, siapa yang punya?), sedang mengalami hari Senin yang terasa seperti hari Senin kuadrat, dipangkatkan lagi dengan rasa frustrasi akut akibat *bug* pada sistem *auto-complete* mesin kopi kantor yang bersikeras menyarankan "Kopi Rasa Penyesalan Eksistens" padahal yang ia inginkan hanyalah Americano biasa. Ardi adalah seorang Penata Visual Realitas Tingkat 3 di Departemen Penataan Visual Realitas (DPVR), sebuah entitas birokratis yang tugas utamanya, setidaknya di atas kertas, adalah memastikan alam semesta terender dengan benar sesuai dengan Pedoman Gaya Global (Global Style Guide - GSG) versi terbaru, yang saat ini sudah mencapai revisi 17.3.4b-hotfix-zeta.

Di dunianya Ardi, atau setidaknya di kota metropolis tempat ia tinggal yang bernama—setelah melalui serangkaian rapat komite yang melelahkan dan survei publik yang hasilnya diabaikan—Kota Megapolitan Dinamis Terpadu (KMDT), prinsip-prinsip Cascading Style Sheets bukan hanya mengatur tampilan laman web, melainkan fondasi dari realitas fisik itu sendiri. Sebuah kursi, misalnya, bukanlah sekadar kumpulan atom kayu atau plastik, melainkan sebuah elemen `<div>` dengan `class="perabot-duduk"` dan atribut `style="width: 50cm; height: 80cm; background-color: var(--warna-kayu-standar); border-radius: 5px;"`. Mengubah `border-radius` menjadi `50%` akan membuat sudut kursi itu membulat sempurna, asalkan Anda memiliki izin akses yang tepat dan tidak melanggar aturan kontras warna minimum di bagian 7, sub-bagian 12, paragraf 3c dari GSG.

Pagi itu, panggilan darurat masuk melalui komunikator pergelangan tangannya, sebuah perangkat yang tampak seperti jam tangan digital murahan dari tahun 90-an tapi sebenarnya memiliki kemampuan komputasi setara superkomputer mini, selama baterainya tidak habis (yang sering terjadi tepat saat dibutuhkan). Suara panik di ujung sana, yang terdistorsi oleh *static* digital dan kemungkinan besar oleh kepanikan murni, adalah milik Jeng Sri Rejeki, pemilik Warung Kelontong "Sumber Berkah Jaya Abadi Sentosa" di Distrik Perumahan Kluster Melati Blok C-Revised.

"Mas Ardi! Tolong! Ini gawat! Bola! Bolanya!" seru suara itu, diselingi bunyi gedebuk dan pekikan tertahan.

"Tenang, Jeng Sri," kata Ardi, mencoba menyuntikkan ketenangan yang tidak ia rasakan ke dalam suaranya. "Bola apa yang bermasalah? Apakah properti `border` nya tidak terdefinisi? Atau `margin` nya kolaps dengan elemen tetangga?"

"Bukan itu, Mas! Ini... ini... aduh!" Terdengar bunyi 'PLINK!' yang aneh, diikuti suara pecahan kaca. "Bolanya nembus tembok etalase rokok saya! Terus sekarang mantul-mantul di langit-langit kayak kesetanan! Warnanya juga ganti-ganti sendiri! Merah, terus ijo neon, terus biru dongker! Cucu saya nangis kejer, Mas! Pelanggan pada kabur!"

Ardi menghela napas panjang. Ini jelas bukan masalah `padding` sederhana. "Baik, Jeng Sri. Jangan sentuh bolanya. Saya segera ke sana. Kirimkan koordinat *rendering* lokasinya."

## Inspeksi Elemen Darurat di Sumber Berkah

Warung Kelontong "Sumber Berkah Jaya Abadi Sentosa" adalah contoh klasik dari apa yang oleh para desainer realitas disebut sebagai 'legacy code'. Bangunannya merupakan campuran tambal sulam dari gaya arsitektur yang berbeda (`<div>` dalam `<div>` dalam `<span>` tanpa struktur semantik yang jelas), dengan beberapa properti CSS yang jelas-jelas sudah *deprecated* tapi entah bagaimana masih berfungsi. Aroma campuran antara kapur barus, mi instan, dan deterjen bubuk menyambut Ardi (`filter: mix-blend-mode(multiply); opacity: 0.8;`).

Jeng Sri, seorang wanita gempal dengan rambut disanggul ketat dan daster bermotif bunga matahari yang warnanya sedikit pudar (`background-image: url('corak-matahari.jpg'); filter: saturate(70%);`), sedang berusaha menenangkan cucunya yang meraung-raung sambil menunjuk ke langit-langit. Di sana, sebuah bola plastik merah sederhana, berdiameter sekitar 20 sentimeter, sedang melakukan tarian balet anarkis. Ia memantul dari dinding ke langit-langit, kadang-kadang fasenya tampak sedikit menembus permukaan padat (`z-index: 9999 !important; /* Kenapa ini bisa?? */`), dan warnanya berkedip-kedip tak menentu seperti lampu diskotik yang kelebihan kafein (`animation: gila-warna 0.5s infinite alternate;`).

"Itu dia, Mas Ardi! Bola neraka!" seru Jeng Sri, menunjuk dengan gagang sapu ijuk yang ujungnya sedikit hangus (kemungkinan akibat insiden terpisah yang melibatkan pemanggang roti dan kesalahpahaman tentang properti `box-shadow`).

Ardi mengeluarkan alat andalannya: Stylus Inspeksi Universal Mark VII. Bentuknya seperti pena perak gemuk dengan ujung kristal kecil yang berpendar lembut. Ia mengarahkannya ke bola yang sedang bergerak liar itu. Di layar holografik mini yang muncul di udara di samping Stylus, data mulai mengalir.

```css
/* Inspeksi Elemen: #BolaPlastikMerah_ID_7X3Y9Z */
element: div;
id: BolaPlastikMerah_ID_7X3Y9Z;
class: "bola-standar-merah mainan-anak interaktif-ringan";
/* Properti Terhitung (Calculated Properties): */
display: block;
position: absolute; /* SEHARUSNYA RELATIVE! */
top: 127.34px; /* Nilai terus berubah acak */
left: 389.01px; /* Nilai terus berubah acak */
width: 20cm;
height: 20cm;
border-radius: 50%;
background-color: #FF0000; /* Nilai dasar, tapi di-override */
color: var(--warna-labil-universal); /* INI APA LAGI?! */
bounce-physics: quantum-tunneling !important; /* ASTAGA! */
animation: gila-warna 0.5s infinite alternate;
z-index: 9999 !important;
/* ... (properti standar lainnya diabaikan untuk kewarasan) ... */
```

Ardi menelan ludah. Ini lebih buruk dari yang ia bayangkan. `bounce-physics: quantum-tunneling`? Itu properti eksperimental yang dilarang keras di lingkungan produksi sipil karena efek sampingnya yang... yah, persis seperti yang terjadi sekarang. Dan `var(--warna-labil-universal)`? Variabel CSS itu bahkan tidak ada dalam GSG! `position: absolute` dengan koordinat acak? Pantas saja bolanya terbang ke mana-mana. Dan `!important` di mana-mana! Seseorang benar-benar ingin properti ini diterapkan.

"Jeng Sri, bola ini... stylenya kacau balau," gumam Ardi. "Ini pelanggaran serius terhadap setidaknya lima belas pasal GSG."

"Saya nggak peduli pasal, Mas! Yang penting cucu saya diem dan saya bisa jualan lagi!" balas Jeng Sri ketus. "Bisa dibenerin nggak?"

Ardi mencoba pendekatan standar: *override* paksa dengan *inline style*. Ia mengetik cepat pada keyboard virtual di layar holografik Stylusnya: `style="position: relative !important; bounce-physics: normal !important; background-color: #FF0000 !important; animation: none !important; z-index: 1 !important;"`. Ia menekan tombol 'Terapkan Perubahan'.

Untuk sesaat, bola itu berhenti di udara, warnanya stabil menjadi merah cerah. Ia jatuh ke lantai dengan bunyi 'buk' yang normal dan memantul beberapa kali dengan ketinggian yang semakin berkurang.

"Nah, gitu dong!" seru Jeng Sri lega. Cucu nya berhenti menangis, mulai tertarik pada bola yang kini tampak jinak.

Namun, kelegaan itu hanya bertahan sekitar tujuh detik. Tiba-tiba, bola itu bergetar hebat. Warnanya kembali berkedip-kedip liar, lalu melesat vertikal, menabrak langit-langit dengan keras (`impact-sound: loud-thump.ogg;`), dan kembali menari-nari tak menentu, bahkan kali ini fasenya menembus atap sedikit sebelum kembali lagi.

"Astaganaga!" pekik Jeng Sri. Cucu nya kembali meraung.

Ardi mengernyit. *Inline style* nya ditimpa lagi. Ini berarti ada sesuatu dengan spesifisitas yang lebih tinggi atau aturan `!important` lain yang datang dari sumber yang lebih kuat. Mungkinkah *stylesheet* eksternal? Atau... sabotase? Pikiran Ardi langsung tertuju pada Baskoro 'KodeKeras' Wibisono, rival abadinya di DPVR. Baskoro selalu pamer tentang 'framework CSS-Realitas' buatannya sendiri yang diklaimnya lebih efisien, meskipun seringkali tidak stabil dan cenderung menyebabkan *rendering artifact* aneh di sudut-sudut visual. Apakah Baskoro iseng menguji coba sesuatu pada bola plastik malang ini?

Narator cerita ini, yang kebetulan memiliki akses terbatas ke pikiran Ardi (dan cenderung mengisi kekosongan dengan asumsi dramatis), cukup yakin bahwa ini adalah ulah Baskoro. Pasti dia! Orang itu selalu iri dengan keanggunan subtil pendekatan 'Vanilla CSS-Realitas' Ardi dan ingin membuktikan bahwa metode *over-engineered*-nya lebih unggul. Sungguh picik!

## Menggali Lebih Dalam dengan Stylus Berasap

Ardi menatap Stylus Inspeksi Universal Mark VII di tangannya. Alat ini adalah model standar DPVR, handal tapi tidak terlalu canggih. Namun, ada satu fitur eksperimental yang jarang ia gunakan: 'Deep Element Scan'. Fitur ini dirancang untuk menggali struktur DOM (Document Object Model) Realitas hingga ke tingkat terdalam, melewati *shadow DOM* dan bahkan mengintip *pseudo-element* yang paling tersembunyi. Risikonya? Prosesnya sangat intensif, sering membuat Stylus *overheat*, dan kadang-kadang menyebabkan *kernel panic* lokal yang bisa membuat objek di sekitarnya mengalami *glitch* visual sementara (seperti kucing tetangga yang tiba-tiba berwarna magenta selama beberapa detik).

Tapi Ardi tidak punya pilihan. *Override* biasa tidak mempan. Ia harus tahu apa yang sebenarnya terjadi di dalam bola itu. "Jeng Sri, munduran sedikit. Ini mungkin akan sedikit... berisik," kata Ardi, mengaktifkan mode Deep Scan.

Ujung kristal Stylus berpendar lebih terang, mengeluarkan bunyi dengung bernada tinggi. Layar holografik menampilkan bar kemajuan yang bergerak lambat, disertai peringatan suhu inti Stylus yang terus meningkat. Ruangan warung sedikit bergetar. Kaleng-kaleng kerupuk di rak berderak. Poster kalender bergambar pemandangan gunung (`background-image: url('gunung-indah.png'); filter: sepia(20%);`) tampak beriak sesaat.

"Mas, itu alatnya nggak apa-apa?" tanya Jeng Sri cemas, sambil memeluk cucunya erat-erat.

"Semoga saja," gumam Ardi, matanya terpaku pada layar. "Hampir... selesai..."

*BEEP!* Scan selesai. Stylus terasa panas di genggaman Ardi, hampir seperti memegang kentang rebus. Tapi data yang muncul di layar membuatnya melupakan rasa panas itu.

```css
/* Deep Element Scan Result: #BolaPlastikMerah_ID_7X3Y9Z */
... (struktur div utama) ...
  └── span#inti-takstabil (Hidden Nested Element)
      display: none; /* Tapi propertinya bocor ke parent? Aneh! */
      /* Properti Warisan dari Sumber Tak Dikenal: */
      --warna-labil-universal: linear-gradient(90deg, red, orange, yellow, green, blue, indigo, violet);
      animation: putar-gila 3s linear infinite, ubah-fisika 10s steps(4, end) infinite;
      @keyframes ubah-fisika {
        0% { bounce-physics: normal; }
        25% { bounce-physics: high-restitution; }
        50% { bounce-physics: quantum-tunneling !important; } /* Nah! Ini dia! */
        75% { bounce-physics: anti-gravity-lite; }
      }
      /* Sumber Warisan Terdeteksi: */
      /* Stylesheet: https://cloud-archive.pelita-ceria-plastikindo.co.id/styles/mainan-eksperimental-v0.7.css */
      /* Status Server Sumber: AKTIF (Tidak Terkelola) */
```

Ardi terbelalak. Sebuah `<span>` tersembunyi di dalam bola, dengan `id="inti-takstabil"`? Dan properti gilanya diwariskan dari *stylesheet* eksternal milik... Pelita Ceria Plastikindo? Pabrik mainan legendaris yang sudah bangkrut bertahun-tahun lalu? Mereka terkenal pada masanya karena mainan 'interaktif' yang menggunakan teknologi CSS-Realitas generasi awal, teknologi yang kini dianggap primitif dan penuh lubang keamanan.

"Servernya... masih aktif?" gumam Ardi tak percaya. "Dan masih menyuntikkan *style* ke objek acak yang cocok dengan *selector* lama mereka?" Ini bukan sabotase. Ini adalah hantu digital dari masa lalu, sebuah *bug* warisan skala besar.

"Pelita Ceria?" Jeng Sri mengerutkan kening. "Oh, iya! Saya ingat! Dulu mereka bikin boneka yang bisa nangis kalau `font-size` lingkungannya terlalu kecil. Cucu saya yang dulu suka banget."

Ini adalah potongan puzzle yang hilang. Bola ini kemungkinan besar adalah prototipe atau produk cacat dari Pelita Ceria yang entah bagaimana masuk ke rantai pasokan normal setelah pabrik tutup. Dan `span#inti-takstabil` di dalamnya masih merespons pada *stylesheet* zombie dari server *cloud* yang terlupakan. Misteri bola liar ini ternyata berlapis-lapis, seperti bawang busuk digital.

## Ekspedisi ke Reruntuhan Kode Kuno

Petunjuknya jelas: `cloud-archive.pelita-ceria-plastikindo.co.id`. Ardi harus melacak sumber fisik server itu, atau setidaknya mencoba mengaksesnya dari jarak jauh untuk menonaktifkan *stylesheet* sialan itu. Pencarian cepat di basis data DPVR menunjukkan bahwa infrastruktur fisik Pelita Ceria Plastikindo terakhir kali terdeteksi di sebuah kawasan industri tua di pinggiran KMDT, kini sebagian besar terbengkalai.

"Jeng Sri, saya harus pergi ke sumber masalahnya," kata Ardi, memasukkan Stylusnya yang sudah sedikit mendingin kembali ke sakunya. "Untuk sementara, coba jauhkan cucu Anda dari bola itu. Mungkin bungkus dengan kain tebal yang memiliki properti `overflow: hidden;` kuat?"

"Saya bungkus pakai karung goni saja, Mas. Lebih tebal," jawab Jeng Sri praktis.

Ardi mengendarai skuter antigravitasinya—sebuah model standar DPVR dengan `max-speed: 50km/h;` dan `hover-effect: subtle-wobble;`—menuju kawasan industri tua. Udara di sana terasa berat dengan aroma debu, karat, dan nostalgia industri yang gagal (`filter: grayscale(30%) blur(0.5px);`). Gudang Pelita Ceria Plastikindo tampak menjulang seperti monumen usang bagi ambisi teknologi yang kebablasan. Pintunya (`<door id="main-entrance" class="industrial rusty">`) terkunci, tapi sedikit paksaan dengan menerapkan `transform: rotate(2deg) translateX(5px);` pada engselnya sudah cukup untuk membukanya dengan bunyi derit memilukan.

Di dalam, gudang itu adalah kuburan mainan plastik. Tumpukan boneka dengan mata kosong (`filter: brightness(50%);`), mobil-mobilan dengan roda kempes (`transform: scaleY(0.8);`), dan berbagai prototipe aneh berserakan di mana-mana. Beberapa di antaranya menunjukkan *glitch* visual minor—sebuah robot mainan kecil tampak sedikit transparan (`opacity: 0.9;`), sebuah puzzle kubus warnanya terus bergeser perlahan (`transition: background-color 60s linear;`). Jelas, *stylesheet* zombie itu mempengaruhi lebih dari sekadar bola Jeng Sri.

Di sudut ruangan, di antara tumpukan manual instruksi yang menguning (`color: #F5F5DC; /* Beige */`), Ardi menemukan sebuah terminal komputer kuno, layarnya retak tapi masih menyala redup. Ia mencoba mengakses sistem. Tentu saja, dilindungi kata sandi.

"Sial," gumam Ardi. Ia baru saja akan mencoba beberapa teknik *brute-force* standar (`password-attempt: common-passwords.txt;`), ketika sebuah suara angkuh terdengar dari belakangnya.

"Mencari sesuatu, Penatarupa? Tersesat di antara artefak digital?"

Ardi berbalik. Baskoro 'KodeKeras' Wibisono berdiri di ambang pintu gudang, menyeringai. Ia mengenakan jaket kulit hitam mengkilap (`material: synthetic-leather; shininess: 80%;`) dan kacamata hitam, meskipun di dalam gudang cukup gelap (`filter: brightness(110%); /* Pamer */`).

"Baskoro!" seru Ardi, curiga. "Apa yang kau lakukan di sini? Ini pasti ulahmu!"

Baskoro tertawa, suara yang terdengar seperti campuran antara ejekan dan *cache miss*. "Ulahku? Jangan konyol, Penatarupa. Aku di sini karena alasan yang sama denganmu. Aku mendeteksi anomali CSS-Realitas tingkat tinggi yang berasal dari sektor ini. Beberapa *widget* cuaca di pusat kota mulai menampilkan suhu dalam satuan Kelvin dan berputar 360 derajat setiap lima detik. Aku melacaknya ke server Pelita Ceria ini."

Jadi, Baskoro bukan pelakunya. Dia hanya... kompetitor yang kebetulan tiba di tempat yang sama. Ardi merasa sedikit bodoh karena langsung menuduh. Tapi hanya sedikit.

"Servernya masih aktif," kata Ardi. "Menyuntikkan *stylesheet* eksperimental lama ke objek acak."

"Aku tahu," kata Baskoro, mendekati terminal. "Dan aku sudah mencoba mematikannya dari kantor. Tapi lihat ini." Ia mengeluarkan tablet ultra-tipisnya dan menampilkan log akses. `Akses Ditolak. Error 403: Diperlukan Otorisasi Multi-Faktor Birokratis Tingkat Omega. Silakan isi formulir Z-79 Sub-Paragraf Delta dan tunggu persetujuan dari Komite Keamanan Siber Antar-Generasi.`

Ardi mengerang. Birokrasi. Musuh bebuyutan efisiensi. "Jadi, kita tidak bisa mematikannya?"

"Tidak dalam waktu dekat," kata Baskoro. "Kecuali..." Matanya tertuju pada terminal kuno itu. "Jika kita bisa mendapatkan akses root lokal, mungkin kita bisa mengunggah *stylesheet* baru yang meng-*override* aturan lama itu. Sesuatu dengan spesifisitas sangat tinggi dan... yah, kau tahu."

"...`!important` yang lebih penting lagi?" sambung Ardi.

Baskoro mengangguk. "Tepat. Kita perlu membuat aturan CSS yang begitu spesifik dan begitu memaksa sehingga bahkan server zombie ini pun tidak bisa menolaknya."

## Pertempuran Spesifisitas dan !important Ganda

Maka dimulailah sesi *pair programming* paling aneh dalam sejarah DPVR. Ardi, dengan Stylus Inspeksinya yang masih sedikit hangat, digunakan untuk menganalisis struktur DOM target yang terpengaruh dan mengidentifikasi *selector* paling unik. Baskoro, dengan laptop gamingnya yang dilengkapi keyboard mekanikal berlampu RGB (`animation: rainbow-cycle 2s linear infinite;`), mengetik kode dengan kecepatan jari yang mengaburkan batas antara manusia dan mesin tik bertenaga kafein.

Mereka harus meretas kata sandi terminal dulu. Setelah mencoba "PelitaCeria123", "Admin", "Password", dan beberapa variasi nama CEO lama, Ardi iseng mencoba `bola-merah-nakal`. *BING!* Akses diberikan. Rupanya, teknisi terakhir yang bekerja di sini punya selera humor yang aneh atau sangat frustrasi.

Tantangan berikutnya adalah membuat *selector* yang cukup spesifik. Mereka tidak bisa hanya menargetkan `span#inti-takstabil` karena mungkin ada elemen lain dengan ID serupa di tempat lain. Mereka perlu menggabungkan ID, kelas induk, dan mungkin atribut data unik jika ada.

"Bagaimana dengan ini?" usul Ardi, setelah melakukan Deep Scan lagi pada bola Jeng Sri (dari jarak jauh, menggunakan koneksi darurat Stylusnya). "Targetkan elemen `span` dengan `id='inti-takstabil'` yang merupakan anak langsung dari `div` yang memiliki `class` mengandung 'bola-standar' DAN atribut `data-source` yang dimulai dengan 'PelitaCeria'."

"Bagus!" kata Baskoro, jari-jarinya menari di atas keyboard. "Selectornya jadi... `div[class*='bola-standar'][data-source^='PelitaCeria'] > span#inti-takstabil`. Cukup spesifik."

"Sekarang, deklarasinya," kata Ardi. "Kita tidak bisa hanya menimpa properti yang bermasalah. Terlalu banyak dan mungkin ada yang lain tersembunyi. Kita perlu me-reset semuanya ke nilai awal."

"Properti `all: initial;`?" tanya Baskoro.

"Terlalu berisiko. Mungkin ada properti *default* yang penting. Bagaimana dengan `all: revert;`? Mengembalikan ke *style* *user-agent* atau *style* warisan normal sebelum *stylesheet* zombie ini masuk."

"Oke, `all: revert;`. Dan sekarang... bagian pentingnya." Baskoro berhenti sejenak, dramatis.

"Tambahkan `!important`," kata Ardi.

"Tentu saja. Tapi apakah itu cukup? *Stylesheet* zombie ini sudah menggunakan `!important` pada `quantum-tunneling`."

Ardi berpikir keras. Ini adalah perang spesifisitas dan prioritas. "Bagaimana jika... kita tambahkan komentar `!important` di dalam deklarasi? Mungkin parser CSS kuno ini akan bingung dan memberikan prioritas lebih?"

Baskoro tampak ragu. "Itu... tidak standar. Bahkan mungkin tidak valid."

"Kita berhadapan dengan server zombie dan bola kuantum! Standar sudah keluar jendela sejak bola itu menembus etalase rokok!" sergah Ardi. "Coba saja!"

Baskoro mengangkat bahu. "Baiklah. Demi ilmu pengetahuan... dan menghentikan *widget* cuaca berputar." Ia mengetik baris terakhir:

```css
/* OVERRIDE DARURAT GLOBAL - JANGAN DIHAPUS KECUALI ANDA TAHU APA YANG ANDA LAKUKAN! */
div[class*='bola-standar'][data-source^='PelitaCeria'] > span#inti-takstabil {
  all: revert !important; /* HARUS! PENTING BANGET INI WOY! */
}
```

Ia menekan Enter untuk mengunggah *stylesheet* baru itu ke server Pelita Ceria via koneksi lokal terminal. Lampu indikator server berkedip-kedip liar sejenak, lalu kembali tenang.

Ardi segera memeriksa status bola Jeng Sri melalui Stylusnya. Properti `bounce-physics` kini terbaca `normal`. Properti `color` kembali ke `#FF0000`. Properti `position` menjadi `relative`. Animasi hilang. `z-index` kembali ke nilai wajar.

"Berhasil!" seru Ardi lega.

"Tentu saja berhasil," kata Baskoro, mencoba terdengar tidak terkesan, meskipun ada sedikit senyum puas di wajahnya. "Kombinasi kejeniusan pemrogramanku dan... yah, idemu tentang *selector* itu lumayan."

## Epilog yang Sedikit Meragukan

Ardi kembali ke Warung Kelontong "Sumber Berkah Jaya Abadi Sentosa". Jeng Sri menyambutnya dengan senyum lebar. Cucu nya sedang bermain dengan gembira, melempar-lempar bola plastik merah itu ke udara dan menangkapnya lagi. Bola itu memantul dengan fisika yang membosankan dan dapat diprediksi.

"Sudah normal, Mas! Terima kasih banyak!" kata Jeng Sri. "Sebagai ucapan terima kasih, ini ambil minuman soda rasa buah naga edisi terbatas."

Ardi menerima minuman itu. Rasanya... ungu. Ia memutuskan untuk tidak terlalu memikirkannya. Tugasnya selesai. Ia menyelamatkan hari dari anomali CSS.

Namun, narator cerita ini (yang, mari kita ingat, mungkin tidak sepenuhnya dapat diandalkan dan cenderung melihat konspirasi di balik setiap koma yang salah tempat) merasa perlu menambahkan beberapa catatan kaki yang meresahkan. Pertama, saat Ardi melakukan pemeriksaan terakhir pada bola Jeng Sri dengan Stylusnya, ia sempat melihat sekilas adanya *pseudo-element* `::after` baru pada `span#inti-takstabil`. Kontennya tampak seperti teks terenkripsi base64. Jika diterjemahkan (menggunakan alat online yang meragukan, tentu saja), hasilnya adalah sesuatu seperti: `Reboot scheduled. T-minus 10... 9...`. Apakah perbaikan itu hanya sementara?

Kedua, narator ini cukup yakin melihat Baskoro diam-diam menyalin seluruh isi direktori `/styles/` dari server Pelita Ceria ke dalam hard drive eksternal berenkripsi miliknya sebelum mereka meninggalkan gudang. Untuk 'riset', katanya. Uh-huh. Riset untuk menciptakan kekacauan CSS yang lebih besar lagi, mungkin?

Ardi sendiri tidak menyadari potensi masalah ini. Ia hanya merasa lelah dan sedikit pusing. Ia butuh kopi. Kopi sungguhan kali ini. Ia berjalan menuju kedai kopi terdekat, memutuskan bahwa ia memerlukan dosis kafein dengan `margin-top: 20px;` dan `padding: 15px;` yang cukup signifikan dari sisa harinya yang absurd. Setidaknya, untuk saat ini, dunia tampak terender dengan benar. Atau begitulah yang ia pikirkan.

---
**Illustration:** "A slightly frazzled man in a mundane office outfit (Ardiwiryo) is frantically pointing a smoking, oversized silver stylus pen towards a simple red plastic ball. The ball is absurdly half-phased through the plaster wall of a cluttered Indonesian corner store (warung), glowing erratically with shifting neon colors (red, green, blue). An exasperated, stout woman in a floral duster (Jeng Sri) stands nearby, covering her ears while her small grandchild cries dramatically. The scene has a subtle digital glitch effect, like a bad CSS render. Douglas Adams-esque absurd humor style."