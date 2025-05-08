# Entitas Digital dan Kesalahan Pemformatan di Lorong Gelap

Dodo, seorang pemuda yang meyakini keahliannya dalam menata elemen di layar setara dengan kemampuan spiritualis mengusir jin, mengunjungi wahana rumah hantu paling aneh di pinggiran kota. Bukan karena mencari adrenalin, tapi lebih karena mendengar rumor bahwa efek visual di dalamnya memiliki *kerapian kode* yang patut diacungi jempol, walau seringkali error. Petualangan ini membawanya pada perjumpaan tak terduga dengan logika pemrograman yang merasuki dunia spektral, membuktikan bahwa masalah *padding* bisa lebih menyeramkan dari penampakan itu sendiri.

## ## Selamat Datang di Istana Spektral Pak Marmoyo (Margin: auto;)

Gerbang "Istana Spektral Pak Marmoyo" tampak megah sekaligus janggal. Gaya arsitekturnya campuran gotik Eropa dan rumah joglo, dengan sentuhan neon warna ungu dan hijau yang berkedip tak beraturan. Di sebelahnya, sebuah papan pengumuman digital kecil menampilkan tulisan "Tiket Masuk: Harga Bersaing (display: inline-block;)", dengan kata "Bersaing" yang kadang melompat ke baris baru tanpa alasan jelas, seolah menderita *layout shift* akut.

Dodo membeli tiket dari seorang petugas wanita bermuka datar bernama Siti, yang mengenakan seragam hitam pudar dengan emblem kecil bertuliskan `<staff class="jaded">`.

"Satu tiket," kata Dodo, mencoba terdengar antusias. "Saya dengar efek di sini cukup... *well-structured*?"

Siti menghela napas panjang, seperti baru saja menemukan *bug* di Internet Explorer 6. "Ya, Pak. Terstruktur. Kadang terlalu terstruktur sampai lupa fungsinya untuk menakuti orang. Kadang juga strukturnya ambruk total. Nikmati saja perjalanannya. Atau tidak. Sama saja." Ia menyerahkan selembar tiket kertas yang anehnya terasa sedikit *sticky*, seolah properti CSS `position: sticky;` termanifestasi secara fisik.

"Ada tips khusus?" tanya Dodo lagi, menyimpan tiketnya dengan hati-hati.

"Jangan sentuh dinding berwarna `#BADA55`," jawab Siti datar. "Render engine-nya agak sensitif. Dan kalau ketemu kuntilanak yang warnanya jadi *negative*, itu bukan bagian dari pertunjukan. Itu cuma *filter: invert(100%);* yang gagal di-reset."

Dodo mengangguk-angguk paham, padahal tidak sepenuhnya mengerti bagaimana filter CSS bisa berlaku pada entitas non-fisik. "Baiklah. Terima kasih."

Pintu masuk terbuka dengan derit dramatis yang diikuti suara *error beep* dari speaker tersembunyi. Gelap. Udara di dalam terasa dingin dan berbau debu bercampur ozon samar, seperti ruangan server yang lama tidak dibersihkan. Lorong pertama remang-remang, diterangi cahaya biru redup dari retakan-retakan di dinding palsu.

## ## Lorong Divisi Pertama dan Properti Float yang Kacau

Lorong itu berkelok-kelok. Di dindingnya, terpasang pigura-pigura kosong yang kadang menampilkan gambar wajah menyeramkan secara tiba-tiba. Namun, alih-alih muncul di tengah pigura, wajah-wajah itu seringkali muncul menempel di sudut kiri atas, atau malah melayang sebagian di luar bingkai.

"Hmm, jelas ini masalah `background-position`," gumam Dodo pada dirinya sendiri. "Atau mungkin `object-fit: contain;` tidak diterapkan dengan benar. Amatir."

Tiba-tiba, sesosok bayangan hitam melesat dari ujung lorong. Sosok itu tampak seperti jubah usang yang melayang, tetapi gerakannya patah-patah dan tidak alami. Ia melayang ke kanan, lalu tiba-tiba melompat ke kiri bawah, kemudian menempel di langit-langit seolah properti `float: right;` bertabrakan dengan `clear: both;` dalam satu *container* yang sama.

"Wah, hantu `float`," Dodo terkekeh. "Klasik. Harusnya Pak Marmoyo ini belajar *Flexbox* atau *Grid*. Lebih modern dan responsif."

Sosok bayangan itu berhenti sejenak, seolah mendengar komentar Dodo. Ia berputar di tempat dengan kecepatan ganjil, lalu mengeluarkan suara statis yang mirip koneksi *dial-up* gagal.

"Maaf, Pak Hantu," kata Dodo sambil berjalan melewatinya. "Bukan maksud merendahkan, tapi layout Anda benar-benar kacau."

Sosok itu hanya bisa bergetar hebat, mungkin karena *margin* negatif yang berlebihan atau sekadar tersinggung.

Di tikungan berikutnya, Dodo disambut oleh suara tawa cekikikan anak kecil. Sumber suara berasal dari sebuah boneka porselen retak yang duduk di kursi goyang. Namun, suara itu tidak sinkron. Tawa terdengar beberapa detik sebelum bibir boneka itu bergerak, atau kadang setelahnya.

"Problem *latency* audio," Dodo mendiagnosis lagi. "Atau mungkin *event listener* untuk animasinya salah diatur. `onClick` malah jadi `onHover`, mungkin?"

Boneka itu berhenti tertawa dan menatap Dodo dengan mata porselennya yang kosong. Tiba-tiba, kepalanya berputar 360 derajat dengan mulus, sebuah animasi `@keyframes` yang dieksekusi dengan sempurna.

"Nah, yang ini bagus!" puji Dodo. "Transisinya mulus, *easing function*-nya tepat. `transform: rotate(360deg); duration: 1s; timing-function: ease-in-out;`. Keren!"

Kepala boneka itu berhenti berputar, menghadap Dodo lagi. Lalu, salah satu matanya copot dan menggelinding di lantai, berhenti tepat di depan sepatu Dodo.

"Oke, itu mungkin bukan bagian dari *script*," Dodo mengakui, sedikit bergidik saat memungut mata porselen itu. Rasanya dingin dan anehnya memiliki atribut `draggable="true"`.

## ## Ruang Makan dengan Z-Index Bertumpuk

Dodo memasuki sebuah ruangan yang ditata seperti ruang makan kuno. Meja panjang penuh dengan piring-piring berdebu dan sisa makanan palsu yang tampak menjijikkan. Di ujung meja, duduk sesosok pria pucat berjubah hitam, tampak seperti vampir generik.

"Selamat datang," kata vampir itu dengan suara berat yang disintesis secara digital. Suaranya sedikit terdistorsi, seolah mengalami *clipping*. "Silakan bergabung... jika berani."

Saat vampir itu mengangkat gelas berisi cairan merah kental (yang Dodo curigai hanyalah `background: linear-gradient(to bottom, #8B0000, #FF0000);`), tiba-tiba sesosok pocong melompat keluar dari balik tirai jendela. Pocong itu melayang dengan gaya `position: absolute;`, mencoba menakut-nakuti Dodo.

Namun, terjadi keanehan. Pocong itu tampak melayang *di belakang* vampir, padahal secara logika ia berada di depan.

"Ah, masalah `z-index`," kata Dodo sambil menunjuk. "Pak Vampir, `z-index` Anda sepertinya lebih tinggi dari Pak Pocong. Harusnya pocongnya `z-index: 10;` dan Anda `z-index: 5;` biar efeknya benar."

Vampir itu mengerutkan keningnya yang pucat. "Apa maksudmu `z-index`? Aku adalah Pangeran Kegelapan! Tuan dari Malam!"

"Iya, Pangeran Kegelapan dengan `z-index` yang superior," balas Dodo. "Tapi itu merusak ilusi kedalaman ruang. Pocongnya jadi kelihatan seperti stiker yang ditempel di belakang Anda."

Pocong itu berhenti melayang dan menoleh ke arah vampir, seolah setuju dengan Dodo. Ia mengeluarkan suara gemerisik kain kafan yang terdengar seperti keluhan.

Vampir itu tampak bingung. "Aku... aku tidak mengerti."

Tiba-tiba, dari langit-langit, turun seutas jaring laba-laba raksasa palsu. Jaring itu seharusnya jatuh menutupi Dodo, tapi karena masalah kalkulasi `top` dan `left` yang keliru, jaring itu malah mendarat tepat di atas kepala vampir.

"Nah, kan!" seru Dodo. "Itu pasti elemen dengan `position: fixed;` tapi koordinatnya salah hitung saat *scroll*. Atau mungkin *viewport unit*-nya ngaco."

Vampir itu meronta-ronta di bawah jaring laba-laba palsu, sambil bergumam tentang martabat kegelapan yang ternodai oleh properti CSS. Pocong di belakangnya tampak... menahan tawa? Sulit dikatakan dari balik kafannya.

Dodo berjalan santai melewati kekacauan itu, menuju pintu berikutnya. "Permisi, Pangeran. Semoga `z-index` Anda segera diperbaiki."

## ## Koridor Javascript yang Tidak Responsif

Lorong berikutnya lebih interaktif. Lantainya berupa panel-panel yang menyala ketika diinjak, dan dindingnya menampilkan animasi hantu terbang ketika sensor gerak mendeteksi pengunjung. Setidaknya, itulah teorinya.

Saat Dodo menginjak panel pertama, tidak terjadi apa-apa. Ia menginjak panel kedua, ketiga, keempat. Tetap gelap. Baru ketika ia hampir sampai di ujung lorong, semua panel yang tadi ia injak tiba-tiba menyala serempak dengan kedipan acak, diikuti suara *crash* aplikasi dari speaker.

"Event `onLoad` terlambat dieksekusi," simpul Dodo. "Atau mungkin ada *blocking script* yang berat di *header*. Harusnya pakai `defer` atau `async`."

Ia mencoba melambai ke sensor gerak di dinding. Setelah jeda sekitar lima detik, animasi hantu terbang muncul, tetapi terpotong setengah dan bergerak dengan *framerate* yang sangat rendah, seperti presentasi PowerPoint yang dijalankan di kalkulator.

"Animasi Javascript yang buruk," komentar Dodo. "Pasti memanipulasi DOM secara berlebihan tanpa *throttling* atau *debouncing*. Atau mungkin *requestAnimationFrame* tidak digunakan dengan benar."

Tiba-tiba, terdengar suara geraman dari belakang. Dodo menoleh. Sesosok Genduruwo besar berbulu hitam (yang bulunya tampak seperti tekstur `repeating-linear-gradient`) berdiri kaku di tengah lorong. Matanya merah menyala, tapi tatapannya kosong.

"Oke, yang ini kelihatan menjanjikan," pikir Dodo.

Genduruwo itu mengangkat tangannya yang besar, bersiap menerkam. Tapi tidak terjadi apa-apa. Ia hanya diam dalam posisi itu, seolah-olah *event handler* untuk serangan macet total.

Dodo menunggu beberapa saat. Tidak ada pergerakan. Ia mendekat dengan hati-hati.

"Halo? Ada masalah dengan *function call*?" tanya Dodo pada Genduruwo itu. "Mungkin ada *undefined variable* atau *null pointer exception*?"

Genduruwo itu hanya diam, matanya yang merah berkedip sekali dengan lambat.

Dodo menghela napas. "Ya sudahlah." Ia berjalan mengitari Genduruwo yang membeku itu. Saat melewatinya, ia tak sengaja menyenggol lengan Genduruwo tersebut. Tiba-tiba, terdengar suara *klik* mouse dari speaker, diikuti Genduruwo itu yang langsung melanjutkan gerakan menerkamnya, tetapi karena Dodo sudah lewat, ia malah menerkam dinding di seberangnya dengan keras. Debu plester berjatuhan.

"Ah, serangannya ternyata terpicu `onClick`," gumam Dodo. "Desain interaksi yang aneh untuk Genduruwo."

## ## Debugging Hantu di Ruang Kontrol Pak Marmoyo

Setelah melewati beberapa ruangan lagi dengan fenomena serupa (kuntilanak yang warnanya berubah sesuai `:hover`, tuyul yang menghilang karena `display: none;` yang salah target, dan suara jeritan yang terpotong karena `overflow: hidden;`), Dodo akhirnya sampai di sebuah ruangan yang berbeda. Ruangan ini terang benderang, dipenuhi monitor-monitor tua, kabel berseliweran, dan papan sirkuit terbuka. Di tengah ruangan, ada sebuah kursi kerja usang menghadap konsol utama.

Di layar utama konsol itu, tampak baris-baris kode yang familier bagi Dodo: HTML, CSS, dan sedikit Javascript kuno. Judul file yang terbuka adalah `istana_spektral_v1.css`.

Tiba-tiba, muncul sesosok figur transparan di depan konsol. Sosok itu tampak seperti pria tua kurus berkacamata tebal, mengenakan kemeja flanel kotak-kotak. Ia melayang-layang gelisah di depan layar, tangannya yang tembus pandang menunjuk-nunjuk baris kode.

"Siapa... siapa Anda?" tanya Dodo, sedikit terkejut akhirnya bertemu sesuatu yang tampak seperti hantu sungguhan, bukan sekadar efek visual yang *buggy*.

Sosok itu menoleh. "Saya Marmoyo," jawabnya dengan suara bergema halus. "Arsitek digital tempat ini. Dan saya punya masalah besar!"

"Masalah?"

"Ya! Lihat ini!" Arwah Marmoyo menunjuk ke baris kode CSS di layar. "Selector `#kuntilanak::before` ini! Kenapa properti `content: 'Hihihi';` tidak mau muncul di *browser* spektral tertentu? Padahal validator W3C bilang valid!"

Dodo mendekat dan melihat kode itu. "Hmm, Pak Marmoyo, mungkin ini masalah *specificity*? Atau bisa jadi *font family* yang Anda gunakan tidak ter-load dengan benar di *runtime* hantunya?"

Arwah Marmoyo tampak berpikir. "Specificity... ya, mungkin saja! Ada elemen lain dengan ID yang sama tapi didefinisikan belakangan? Atau mungkin ada `!important` terkutuk di suatu tempat?" Ia mulai menggulir kode dengan panik.

"Dan soal Genduruwo yang macet tadi," lanjut Dodo. "Saya lihat log konsolnya sekilas di monitor sebelah sana. Sepertinya ada error `TypeError: Cannot read property 'attack' of null`. Mungkin objek Genduruwo-nya belum terinisialisasi penuh saat *event listener* `onClick`-nya dipasang."

Mata arwah Marmoyo membelalak di balik kacamata spektralnya. "Benar juga! *Race condition*! Aku selalu lupa menangani *asynchronous initialization* dengan benar! Sialan!"

"Dan vampir yang tertimpa jaring laba-laba?" tambah Dodo.

"Ah, itu! Itu karena saya mencoba mengimplementasikan *parallax scrolling* manual pakai Javascript, tapi kalkulasi posisi `offset().top`-nya kacau kalau resolusi pengunjung tidak standar!" keluh Marmoyo. "Saya harusnya pakai pustaka saja, tapi gengsi!"

Mereka berdua terdiam sejenak, menatap layar penuh kode yang tampak kacau.

"Jadi," kata Dodo perlahan. "Semua 'hantu' di sini... sebenarnya adalah manifestasi digital dari kode Anda, yang berjalan di semacam... *engine* aneh?"

"Tepat!" seru Marmoyo. "Saya menyebutnya 'Mesin Manifestasi Materi Semu berbasis DOM'. Versi 1.0. Masih banyak *bug*." Arwahnya tampak sedikit bangga sekaligus frustrasi. "Setelah saya meninggal karena terlalu banyak begadang sambil minum kopi dan makan mi instan saat mencoba men-debug *memory leak* di modul pocong, entah bagaimana kesadaran saya terjebak di dalam sistem ini. Sekarang saya menghabiskan keabadian saya mencoba memperbaiki kode saya sendiri!"

"Berat juga," komentar Dodo simpatik. "Hidup sebagai *developer* memang berat, bahkan setelah..." Dodo ragu sejenak, "...tidak hidup lagi."

"Kau mengerti!" seru Arwah Marmoyo. "Bisakah kau bantu aku sebentar? Hanya satu *bug* kecil ini saja. Masalah `z-index` pocong dan vampir tadi. Aku tidak bisa menemukan di mana deklarasinya saling tumpang tindih!"

Dodo tersenyum. "Tentu saja. Mari kita lihat *inspector tool* spektralnya."

## ## Refactoring Kode dan Akhir yang Rapi

Dodo duduk di kursi Pak Marmoyo (yang ternyata terasa sangat nyaman, seolah memiliki `padding: 20px;` yang pas) dan mulai mengetik di keyboard virtual yang melayang di udara. Arwah Marmoyo melayang di sebelahnya, memberikan saran dan kadang mengeluh tentang *framework* lama yang ia gunakan.

Mereka bekerja sama selama hampir satu jam. Dodo membantu Marmoyo merapikan beberapa *selector* CSS yang terlalu spesifik, mengganti `float` dengan *Flexbox* untuk layout hantu bayangan, menambahkan `try...catch` di beberapa fungsi Javascript kritis milik Genduruwo, dan tentu saja, memperbaiki `z-index` antara pocong dan vampir.

"Nah," kata Dodo setelah menyimpan perubahan terakhir. "Seharusnya sekarang lebih stabil. Tapi Pak Marmoyo, ini hanya perbaikan sementara. Kode dasarnya perlu di-*refactor* besar-besaran."

Arwah Marmoyo mengangguk lesu. "Aku tahu. Tapi setidaknya, untuk malam ini, Pangeran Kegelapan tidak akan malu lagi karena kalah `z-index` dari pocong."

Tiba-tiba, semua lampu di ruangan berkedip, dan monitor menampilkan pesan: `System Restarting... Applying new styles...`

"Terima kasih, anak muda," kata Arwah Marmoyo, sosoknya mulai memudar. "Kau telah memberikan ketenangan... setidaknya sampai *update browser* spektral berikutnya merusak segalanya lagi."

"Sama-sama, Pak," balas Dodo. "Senang bisa membantu sesama *coder*."

Arwah Marmoyo menghilang sepenuhnya. Pintu keluar di ujung ruangan terbuka otomatis, menampilkan cahaya terang dari dunia luar.

Dodo berjalan keluar, kembali ke area Taman Riang Gembira Selalu Walau Kadang Sedih Juga yang ramai. Ia merasa puas, bukan karena berhasil melewati rumah hantu, tapi karena berhasil men-debugnya.

Ia melihat Siti masih di loket tiket, dengan ekspresi datar yang sama.

"Bagaimana perjalanannya, Pak?" tanya Siti tanpa minat.

"Cukup... *well-rendered*," jawab Dodo sambil tersenyum. "Tapi ada beberapa *bug minor* yang berhasil saya perbaiki."

Siti mengangkat alisnya sedikit. "Oh ya? Pak Marmoyo pasti senang. Dia sering mengeluh soal kodenya dari alam sana."

Dodo tertegun. "Anda tahu soal Pak Marmoyo?"

Siti mengangguk. "Tentu saja. Kadang kalau sistemnya *crash* parah, arwahnya muncul di monitor kasir, minta di-*reboot*. Sudah biasa."

Dodo hanya bisa menggelengkan kepala sambil tertawa kecil. Dunia memang penuh dengan hal-hal aneh, baik yang bersifat spektral maupun sintaksis. Setidaknya, ia pulang dengan cerita yang lebih menarik daripada sekadar ditakut-takuti hantu biasa. Ia bahkan punya ide untuk properti CSS baru: `ghost-alignment: spectral-center;`.

---
**Illustration:** "An Indonesian man (Dodo) wearing glasses, sitting at a dusty computer console inside a dimly lit haunted house control room. Floating beside him is the transparent, slightly annoyed ghost of an old man in flannel (Marmoyo), pointing frantically at lines of CSS code displayed on a flickering CRT monitor. Wires dangle everywhere, and a small, unimpressed cartoonish ghost with CSS float issues (`float: left;` causing it to clip into a wall) peeks from behind a server rack."