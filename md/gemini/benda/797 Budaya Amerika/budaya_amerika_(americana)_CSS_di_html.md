# Kode Merah Putih Biru di Possum Gulch

Possum Gulch, Nebraska, adalah jenis kota yang peta cenderung lupakan, bukan karena kebencian, melainkan karena rasa malu yang samar-samar. Kota itu ada di suatu tempat antara "Tidak Ada Tempat Khusus" dan "Belok Kiri di Sapi Ketiga Setelah SPBU Terakhir". Penduduknya adalah campuran yang menarik antara petani jagung yang filosofis, pensiunan yang hobi merajut penutup teko berbentuk politisi terkenal, dan sejumlah orang yang tampaknya hanya ada untuk mengisi ruang kosong di trotoar saat parade tahunan. Dan parade tahunan itu, oh, itu adalah acara puncaknya: Pekan Pai Apel & Peluncuran Roket Botol Soda, sebuah perayaan yang menggabungkan bahaya diabetes dengan risiko cedera mata ringan akibat proyektil berkarbonasi.

Tahun ini, Walikota Eustace Crumb, seorang pria yang bentuknya menyerupai kentang yang terlalu lama dibiarkan di bawah sofa, memutuskan bahwa Possum Gulch perlu "melompat ke abad ke-21, atau setidaknya melompat ke trotoar abad ke-21." Solusinya? Sebuah situs web baru untuk festival tersebut. Bukan sekadar situs web biasa, tentu saja. Walikota Crumb menginginkan sesuatu yang "Americana banget," katanya, sambil menepuk perutnya yang bergelombang seperti perbukitan Appalachia setelah makan siang besar. "Sesuatu yang berteriak 'Elang Botak!' dan 'Pai Apel Nenek Gertie!', tapi, tahu kan, secara digital."

Tugas berat nan ambigu ini jatuh ke pangkuan Klemensia Panglepet, satu-satunya penduduk Possum Gulch di bawah usia enam puluh yang tahu perbedaan antara Java dan secangkir kopi Jawa (meskipun terkadang dia juga bingung). Klemensia adalah seorang *web developer* otodidak dengan semangat yang membara dan pemahaman CSS yang, katakanlah, unik. Dia percaya bahwa kode bukan hanya instruksi untuk komputer, tetapi puisi digital, mantra visual. Dia yakin properti CSS seperti `border-style: picket-fence;` atau `background-image: url('bau-rumput-baru-dipotong.png');` seharusnya ada dan bisa diimplementasikan jika saja para pengembang browser tidak terlalu kaku.

"Jadi, Klem," kata Walikota Crumb dalam pertemuan pertama mereka di kantornya, yang didekorasi dengan gaya yang hanya bisa digambarkan sebagai "Gudang Garasi Bertemu Penjualan Barang Bekas Gereja". "Saya mau situs web ini... *pop*. Seperti popcorn di bioskop malam Jumat. Harus terasa seperti piknik tanggal Empat Juli, tapi tanpa semut dan paman mabuk yang bercerita lelucon itu lagi."

Klemensia mengangguk dengan sungguh-sungguh, matanya berbinar. "Saya mengerti, Pak Walikota. Estetika Americana. Saya memikirkan palet warna merah, putih, dan biru, tentu saja. Mungkin tekstur kayu kasar untuk latar belakang? Dan font yang... patriotik!"

"Patriotik!" seru Walikota. "Ya! Seperti huruf-huruf di Deklarasi Kemerdekaan, tapi lebih mudah dibaca di layar ponsel. Dan pastikan tombol 'Donasi'-nya berwarna *persis* seperti selai blueberry buatan istri saya. Saya punya sampel di toples." Dia mulai mengobrak-abrik laci mejanya, mengeluarkan koleksi sendok bengkok, kancing lepas, dan seekor tikus mainan berbulu.

Klemensia mencatat dengan cermat: `button.donate { background-color: #3a2a75; /* Warna selai blueberry Bu Crumb - VERIFIKASI! */ }`. Dia juga menambahkan catatan pribadi: *Cari properti CSS untuk 'kehangatan pai apel'. Mungkin `element-warmth: baked-apple;`?*. Ini akan menjadi tantangan, tapi dia menyukainya. Ini adalah kesempatannya untuk membuktikan bahwa CSS bisa lebih dari sekadar mengatur tata letak; itu bisa menangkap jiwa sebuah bangsa... atau setidaknya jiwa sebuah kota kecil yang terobsesi pai.

Namun, ada satu hal kecil yang mengganggunya, sebuah bug aneh yang dia temui di proyek sebelumnya saat bermain-main dengan lapisan elemen. Properti `z-index`. Kadang-kadang, elemen-elemennya tampak berdebat tentang siapa yang seharusnya berada di atas, seperti politisi di musim pemilu. Dia mengabaikannya saat itu, menganggapnya hanya keanehan browser atau mungkin karena dia kurang tidur. Dia bergumam pada dirinya sendiri sambil berjalan keluar dari kantor walikota, "Semoga `z-index` tidak bikin ulah lagi di proyek sepenting ini..." Tentu saja, seperti kebanyakan gumaman samar tentang masalah teknis potensial dalam cerita semacam ini, alam semesta mendengarnya dan mencatatnya dengan penuh minat jahat.

Oh, dan ngomong-ngomong soal pai, pai apel Nenek Gertie memang legendaris. Bukan hanya karena rasanya, tapi karena ukurannya yang bisa menyaingi tutup lubang got dan kemampuannya untuk tetap hangat selama tiga hari setelah dipanggang. Beberapa orang bilang itu karena resep rahasianya, yang lain bilang itu karena ovennya sedikit radioaktif. Saya pribadi berpikir itu kombinasi keduanya.

## Kode Mulai Berbicara (Secara Harfiah Hampir)

Klemensia mengunci diri di ruang kerjanya, sebuah kamar tidur cadangan yang dipenuhi tumpukan buku pemrograman usang, cangkir kopi kosong dengan berbagai tingkat fosilisasi, dan poster motivasi bergambar kucing yang tergantung miring sambil berkata "Percayalah Pada Proses... Meow?". Komputernya, sebuah mesin rakitan sendiri yang mengeluarkan suara dengungan samar seperti lebah yang sedang merenungkan makna hidup, menjadi altar pengabdiannya.

Dia mulai mengetik, jari-jarinya menari di atas keyboard dengan kecepatan yang akan membuat pianis konser iri. Dia menetapkan dasar-dasarnya: HTML semantik yang rapi (dia bangga akan hal itu), dan kemudian, bagian favoritnya, CSS.

```css
body {
  background-color: #f0e68c; /* Khaki - Warna debu jalanan Nebraska? */
  background-image: url('subtle-barnwood-texture.jpg'); /* Semoga terlihat otentik */
  font-family: 'Patriot Sans Serif Deluxe', cursive; /* Font baru! Katanya punya 'jiwa Amerika' */
  color: #2c3e50; /* Biru malam yang dalam, seperti langit di atas ladang jagung */
}

h1.site-title {
  color: #b22222; /* Firebrick Red - Merah membara! */
  text-shadow: 2px 2px #ffffff; /* Bayangan putih, seperti awan di bendera */
  border-bottom: 5px dashed #000080; /* Navy Blue - Garis putus-putus seperti jahitan quilt */
  /* TODO: Cari cara agar garisnya berbau pai apel */
}

.event-schedule {
  border: 10px solid;
  border-image: url('picket-fence-realistic.png') 30 round; /* HARUSNYA BEKERJA! */
  padding: 20px;
  margin: 30px auto;
  width: 80%;
  max-width: 800px; /* Responsif itu penting, bahkan di Possum Gulch */
}

button.donate {
  background-color: #3a2a75; /* Warna selai Bu Crumb FIX! */
  color: white;
  padding: 15px 30px;
  border: none;
  border-radius: 8px; /* Sedikit modern tidak apa-apa kan? */
  font-size: 1.2em;
  cursor: pointer; /* Tangan kecil yang menunjuk! Lucu! */
  transition: transform 0.2s ease-in-out; /* Efek hover kecil */
}

button.donate:hover {
  transform: scale(1.1); /* Sedikit membesar saat disentuh */
  box-shadow: 0px 0px 15px 5px rgba(255,215,0,0.7); /* Aura emas? Seperti pai juara? */
}
```

Masalah mulai muncul ketika Klemensia mencoba mengimplementasikan ide-ide Americana-nya yang lebih... ambisius. Dia tidak bisa menemukan properti `border-style: picket-fence;`, jadi dia mencoba menggunakan `border-image` dengan gambar pagar kayu putih yang realistis. Hasilnya? Di beberapa browser, pagarnya tampak terdistorsi seperti di lukisan surealis. Di browser lain, pagarnya muncul, tetapi *di luar* kotak jadwal acara, melayang canggung di ruang kosong halaman seperti pagar hantu.

Lebih aneh lagi adalah font 'Patriot Sans Serif Deluxe' yang baru dia unduh dari situs bernama `www.totally-legit-fonts-and-free-screensavers.biz`. Font itu memang terlihat gagah, tetapi setiap kali Klemensia mengetik sesuatu yang agak kritis tentang pemerintah atau pajak, huruf-hurufnya tampak sedikit bergetar dan memudar. Dia mengabaikannya, menganggapnya sebagai fitur "patriotik" yang halus.

Kemudian datanglah properti `float`. Klemensia ingin gambar pai apel yang menggiurkan melayang di sebelah kanan teks deskripsi lomba makan pai. Dia mengetik `img.apple-pie { float: right; margin-left: 15px; }`. Di layarnya, gambar pai itu memang pindah ke kanan. Namun, pada saat yang sama, di dapur rumahnya sendiri, sebuah pai apel sungguhan yang baru saja dia beli dari toko kelontong tiba-tiba meluncur dari meja dan melayang sekitar lima belas sentimeter ke kanan sebelum jatuh ke lantai dengan bunyi *splat* yang menyedihkan.

"Aneh," gumam Klemensia, membersihkan kekacauan lengket itu. "Pasti getaran dari lalu lintas di luar." Lalu lintas di Possum Gulch biasanya terdiri dari satu traktor setiap dua jam dan kadang-kadang seekor anjing yang mengejar ekornya sendiri.

Kabar tentang situs web baru ini menyebar seperti gosip di salon kecantikan (satu-satunya di kota, dijalankan oleh wanita bernama Flo yang juga merangkap sebagai notaris dan peramal cuaca tidak resmi). Antusiasme bercampur dengan kebingungan.

"Saya dengar situsnya nanti bisa bikin kita *merasakan* pai apel," kata Pak Henderson, si petani jagung filosofis, kepada teman-temannya di kedai kopi. "Secara digital, tentu saja."

"Digital atau tidak, asal jangan bikin gigi palsuku lengket," sahut Bu Gable, si perajut penutup teko.

Di tengah hiruk-pikuk ini, muncul Brenda "Blinky" Flanagan dari kota tetangga, Coyote Creek. Blinky adalah antitesis Klemensia: pragmatis, sinis, dan percaya bahwa CSS seharusnya membosankan dan fungsional, seperti formulir pajak. Dia mendengar tentang proyek Klemensia dan datang berkunjung dengan kedok "menawarkan bantuan" tetapi dengan niat jelas untuk mencemooh.

"Jadi, Klem," kata Blinky, melirik layar Klemensia dengan ekspresi jijik yang disamarkan dengan buruk. "Aku dengar kau mencoba membuat CSS berbau seperti pai? Semoga berhasil dengan itu. Mungkin coba `aroma: baked-goods !important;`?"

"Itu bukan properti sungguhan, Brenda," kata Klemensia, sedikit tersinggung.

"Oh, aku tahu," Blinky menyeringai. "Tapi melihat kodemu, aku tidak yakin kau tahu. `border-image: picket-fence`? Apa kau serius? Dan font apa itu? Kelihatannya seperti gabungan Times New Roman dan poster propaganda Perang Dunia II."

"Itu Patriot Sans Serif Deluxe!" balas Klemensia. "Punya jiwa Amerika!"

"Jiwa Amerika atau bukan, itu membuat mataku sakit," kata Blinky. "Dan apa ini? Kenapa ada `z-index: 9999;` di hampir setiap elemen?"

Klemensia tersentak. "Itu... untuk memastikan semuanya terlihat. Kadang suka tumpang tindih aneh." Dia belum sepenuhnya mengatasi bug `z-index` itu. Rasanya seperti mencoba menumpuk pancake yang licin di atas piring yang miring. Terkadang lapisan paling atas malah berakhir di bawah.

"Tumpang tindih aneh?" Blinky mengangkat alis. "Klem, itu bukan cara kerja `z-index`. Kau akan menyebabkan... yah, sesuatu yang aneh." Dia pergi sambil menggelengkan kepala, meninggalkan Klemensia dengan perasaan tidak enak dan secangkir kopi yang sudah dingin.

Narator (yaitu saya, penduduk Possum Gulch yang tahu segalanya, atau setidaknya berpikir begitu) harus mengakui, Blinky memang menyebalkan. Selalu merasa paling pintar. Padahal, pai apel di Coyote Creek rasanya seperti kardus basah. Jelas dia hanya iri dengan bakat alami Klemensia dan pai apel Nenek Gertie yang superior. Soal `z-index` itu, siapa peduli? Itu kan cuma angka di komputer. Apa ruginya?

## Ketika Piksel Menjadi Nyata

Hari-hari menjelang Pekan Pai Apel & Peluncuran Roket Botol Soda dipenuhi dengan antisipasi dan serangkaian insiden kecil namun semakin aneh yang tampaknya tidak berhubungan.

Pertama, sudut-sudut beberapa bangunan di Main Street mulai terlihat... membulat. Tidak drastis, hanya sedikit melunak, seolah-olah seseorang telah mengamplas tepiannya. Pak Henderson bersumpah sudut gudang jagungnya sekarang memiliki `border-radius` sekitar `10px`. Tidak ada yang percaya padanya, tentu saja. Mereka pikir dia terlalu banyak menghirup pupuk.

Kemudian, bayangan mulai bertingkah aneh. Bukan bayangan biasa yang disebabkan oleh matahari. Ini adalah bayangan gelap, jelas, yang muncul entah dari mana di belakang benda-benda tertentu: tiang lampu, kotak surat, bahkan beberapa penduduk kota yang berjalan terlalu lambat. Bayangan ini tampak solid, dan setidaknya tiga orang tersandung olehnya. Bu Gable menyalahkan "hantu pajak properti" yang tidak senang. Klemensia, yang baru saja menerapkan `text-shadow` yang rumit pada judul situs web, merasakan firasat buruk tetapi dengan cepat mengabaikannya.

Efek paling dramatis terjadi pada sungai kecil yang berkelok-kelok di tepi kota, yang biasanya berwarna coklat keruh seperti teh yang terlalu lama diseduh. Suatu pagi, penduduk kota terbangun dan mendapati sungai itu berwarna biru pekat yang tidak wajar. Bukan biru langit yang indah, tapi biru kimiawi yang hampir menyala, seperti tinta stabilo. Ikan-ikan tampak bingung, berenang dalam lingkaran dengan ekspresi yang hanya bisa digambarkan sebagai keputusasaan akuatik. Walikota Crumb, setelah memastikan tidak ada pabrik pewarna ilegal yang baru dibuka (tidak ada pabrik apa pun di Possum Gulch, ilegal atau tidak), menyalahkan fenomena aneh pada "ganggang biru-hijau jenis baru yang sangat patriotik." Klemensia, yang baru saja menetapkan warna `#0000FF` (biru murni) untuk tautan di situs webnya, mulai berkeringat dingin. Dia memeriksa kodenya. Tidak ada yang salah, kan? `a { color: #0000FF; text-decoration: none; }`. Standar sekali. Bagaimana mungkin itu mempengaruhi sungai?

"Ini pasti ulah Blinky!" seru Walikota Crumb dalam rapat darurat dewan kota (yang diadakan di lorong boling karena Balai Kota sedang direnovasi – atau lebih tepatnya, sedang menunggu seseorang menyumbangkan cat). "Dia pasti meretas sistem kita! Mencoba menyabotase festival kita!"

Dewan kota (terdiri dari Pak Henderson, Bu Gable, Flo si pemilik salon, dan seorang pria bernama Jed yang pekerjaannya tidak pernah jelas tetapi selalu hadir) mengangguk setuju. Menyalahkan orang luar selalu lebih mudah daripada menghadapi kemungkinan bahwa kota mereka perlahan-lahan menyerah pada logika kode CSS yang ditulis dengan buruk. Fokus pun beralih pada bagaimana cara membuktikan kesalahan Blinky, sebuah pengalihan perhatian yang sempurna dari sumber masalah sebenarnya yang sedang berdetak di laptop Klemensia.

Klemensia sendiri semakin panik. Setiap kali dia mengubah sesuatu di CSS-nya, sesuatu yang aneh terjadi di dunia nyata. Dia mencoba mengubah warna tautan dari biru menjadi hijau (`#008000`). Keesokan harinya, semua rumput di halaman Balai Kota berubah menjadi warna hijau neon yang menyilaukan. Dia mencoba menghapus `text-shadow`. Bayangan-bayangan aneh itu menghilang, tetapi sekarang semua teks di papan nama toko terlihat datar dan tidak bernyawa, seolah-olah kehilangan jiwanya.

Dia mencoba memperbaiki `border-image` pagar kayu putih di jadwal acara. Dia menghapus baris kode itu. Keesokan paginya, semua pagar kayu putih di seluruh kota lenyap. Bukan roboh, bukan dicuri. Lenyap begitu saja, meninggalkan lubang-lubang misterius di tanah tempat tiang-tiangnya dulu berdiri. Penduduk mulai mengikat anjing mereka ke pohon atau kaki meja piknik.

"Ini tidak mungkin," bisik Klemensia pada komputernya. "CSS seharusnya hanya... gaya. Presentasi. Bukan... ini." Dia mulai mencurigai font 'Patriot Sans Serif Deluxe'. Mungkin ada sesuatu yang tersembunyi di dalamnya? Semacam skrip jahat? Dia mencoba menggantinya kembali ke Arial standar. Tiba-tiba, dia merasa sangat ingin membeli obligasi pemerintah dan menyanyikan lagu kebangsaan. Dia cepat-cepat menggantinya kembali ke Patriot Sans Serif Deluxe, merasa sedikit pusing.

Dan masalah `z-index` itu? Semakin parah. Saat melihat pratinjau situs, terkadang gambar pai apel muncul *di belakang* teks jadwal, terkadang tombol donasi melayang *di atas* judul utama. Dia terus menaikkan nilai `z-index` secara acak pada elemen-elemen penting – `9999`, `10000`, bahkan `999999 !important` – berharap salah satunya akan berhasil. Dia tidak tahu bahwa dia sedang bermain-main dengan lapisan realitas Possum Gulch itu sendiri.

Saya harus katakan, sebagai narator yang objektif (sebagian besar), ini mulai sedikit mengkhawatirkan. Saya suka pai apel saya berada di piring, bukan melayang melewati telinga saya. Dan pagar kayu putih itu bagus untuk menopang tanaman tomat saya. Tapi hei, setidaknya rumput Balai Kota terlihat meriah sekarang.

## Hari Peluncuran: Kekacauan Berbasis Piksel

Hari H Pekan Pai Apel & Peluncuran Roket Botol Soda tiba dengan langit biru cerah yang ironis dan bau samar pai apel panggang yang bercampur dengan aroma ozon yang aneh. Lapangan kota dipenuhi kios-kios yang menjual segala sesuatu mulai dari selai buatan sendiri hingga penutup ponsel rajutan bergambar jagung. Ada panggung kecil untuk lomba menatap pai (peserta harus menatap pai apel selama mungkin tanpa berkedip atau meneteskan air liur) dan area peluncuran roket botol soda yang ditandai dengan hati-hati (setelah insiden tahun lalu yang melibatkan jendela rumah Walikota).

Di tengah keramaian, Klemensia Panglepet berdiri di samping Walikota Crumb di depan sebuah laptop yang terhubung ke proyektor besar yang diarahkan ke dinding Balai Kota (yang sudutnya masih sedikit membulat). Inilah saatnya: peluncuran resmi situs web Possum Gulch Festival.

"Warga Possum Gulch yang terhormat!" seru Walikota Crumb ke mikrofon yang berdengung. "Hari ini, kita tidak hanya merayakan tradisi pai dan soda kita yang tercinta, tetapi kita juga melangkah maju ke era digital! Dengan bangga saya persembahkan... situs web festival baru kita!"

Klemensia menelan ludah, tangannya gemetar saat mengarahkan kursor ke tombol "Go Live". Dia mengklik.

Untuk sesaat, tidak terjadi apa-apa. Proyektor menampilkan halaman depan situs web. Tampak... patriotik. Merah, putih, biru. Pagar kayu putih (yang sekarang secara ajaib muncul kembali di dunia nyata dan di layar). Font Patriot Sans Serif Deluxe yang gagah. Tombol donasi berwarna selai blueberry yang sempurna.

Kemudian, neraka CSS pecah.

Pertama, `animation: spin 2s infinite;` yang secara tidak sengaja ditambahkan Klemensia ke logo elang botak di header situs (dia pikir itu akan terlihat dinamis) mulai berlaku pada objek terbesar di dekatnya yang berbentuk mirip: Balai Kota itu sendiri. Perlahan, lalu semakin cepat, seluruh bangunan mulai berputar pada porosnya, membuat batu bata berderak dan jendela bergetar. Orang-orang menjerit dan berlari menjauh.

"Fitur interaktif!" teriak Walikota Crumb, mencoba menyelamatkan situasi. "Rasakan sensasi... eh... sentrifugal pemerintahan daerah!"

Selanjutnya, `text-shadow` yang telah dihapus dan ditambahkan kembali oleh Klemensia beberapa kali dalam kepanikannya, kembali dengan kekuatan penuh. Bayangan fisik yang solid muncul di mana-mana, tidak hanya di belakang tiang lampu, tetapi juga di bawah pai apel di meja pameran, di bawah roket botol soda yang siap diluncurkan, bahkan di bawah kaki orang-orang, membuat mereka tersandung dan jatuh seperti dalam film komedi slapstick.

Font Patriot Sans Serif Deluxe mulai bertingkah. Teks di layar proyektor mulai menampilkan pesan-pesan aneh di sela-sela jadwal acara: "BELI OBLIGASI PERANG!", "AWAS PENDATANG ASING PEMBAWA IDE BURUK!", "PAI APEL ADALAH BAHAN BAKAR KEBEBASAN!". Beberapa penduduk mulai mengulang slogan-slogan ini tanpa sadar.

Lalu, datanglah bencana `z-index`. Akibat nilai `z-index` yang sangat tinggi dan saling bertentangan yang diberikan Klemensia pada elemen-elemen berbeda, lapisan realitas Possum Gulch mulai tumpang tindih seperti tab browser yang terlalu banyak dibuka. Pai apel pemenang kontes mulai melayang menembus stan jagung rebus. Roket botol soda yang diluncurkan tampak menembus Balai Kota yang berputar tanpa meninggalkan bekas, hanya untuk muncul kembali di sisi lain dan mengenai tumpukan jerami dengan bunyi *thump* yang basah. Orang-orang mulai berjalan menembus dinding tipis atau mendapati diri mereka tiba-tiba berdiri di atas meja piknik tanpa tahu bagaimana mereka sampai di sana. Itu adalah mimpi buruk visual, perpaduan antara lukisan Dali dan halaman web Geocities tahun 1998 yang menjadi hidup.

"Ini... ini bukan salahku!" pekik Klemensia di tengah kekacauan. "Pasti `z-index`! Aku tahu itu!"

"Z-index?" Walikota Crumb tampak bingung. "Apakah itu semacam pajak baru?"

Brenda Blinky muncul dari kerumunan, wajahnya pucat tapi matanya menyala karena campuran kengerian dan kepuasan "Sudah kubilang". "Kau merusak tumpukan render kota ini, Klem! Kau memberikan `z-index` seperti permen gratis!"

"Aku harus memperbaikinya!" Klemensia kembali ke laptopnya, jari-jarinya terbang panik di atas keyboard. Dia mencoba menghapus aturan `z-index`, tetapi itu hanya membuat semuanya menjadi lebih datar dan kacau. Dia mencoba menambahkan lebih banyak `z-index`, berharap menemukan kombinasi ajaib.

Dalam keputusasaan, dia melihat properti CSS yang jarang digunakan yang pernah dia baca di blog pemrograman yang meragukan: `display: none;`. Mungkin jika dia menyembunyikan elemen yang paling bermasalah? Dia menargetkan `div#main-content` yang berisi hampir semua hal di halaman itu. Dia mengetik:

```css
#main-content {
  display: none !important; /* SEMBUNYIKAN SEMUANYA! */
}
```

Dia menekan Enter.

Dan seluruh kota Possum Gulch, beserta penduduknya, pai apelnya, roket botol sodanya, dan Balai Kota yang berputar, berkedip... lalu lenyap.

Hanya Klemensia, Walikota Crumb, Brenda, dan laptop yang masih ada di lapangan kosong yang sunyi. Proyektor sekarang menampilkan halaman putih bersih.

"Oh," kata Klemensia pelan. "Sepertinya itu agak berlebihan."

Walikota Crumb menatap ruang kosong tempat kotanya dulu berada. "Hmm," katanya. "Setidaknya lalu lintasnya lancar sekarang."

Saya, sebagai narator, harus mengakui, saya sedikit terkejut. Saya sedang dalam perjalanan untuk mengambil pai apel gratis ketika semuanya menjadi... putih. Agak tidak sopan, jika Anda bertanya kepada saya. Setidaknya tinggalkan pai-nya.

## Resolusi Gaya Cascading

Keheningan yang canggung menyelimuti lapangan kosong itu. Keheningan yang hanya bisa terjadi ketika sebuah kota kecil di Nebraska baru saja dihapus dari keberadaan oleh properti CSS `display: none;`.

"Baiklah," kata Brenda Blinky, memecah keheningan sambil membersihkan debu imajiner dari blazernya. "Ini jelas akan masuk dalam portofolioku. 'Kasus Studi: Bagaimana CSS yang Buruk Dapat Menyebabkan Penghapusan Kota Skala Kecil'."

"Brenda! Ini tidak lucu!" seru Klemensia, air mata mulai menggenang di matanya. "Aku... aku membuat Possum Gulch menghilang!"

"Secara teknis," kata Brenda, memeriksa sesuatu di ponselnya (yang secara ajaib masih mendapat sinyal), "kau hanya menyembunyikannya dari pandangan. Seperti menyembunyikan div di halaman web. Mereka mungkin masih ada... di suatu tempat... di lapisan render yang berbeda."

Walikota Crumb tampak merenung. "Jadi... seperti bermain petak umpet? Aku benci permainan itu. Aku selalu kalah."

"Bagaimana kita mengembalikannya?" tanya Klemensia putus asa, menatap laptopnya seolah-olah itu adalah kotak Pandora yang baru saja dia buka dengan sembrono.

"Coba hapus baris `display: none;` itu?" saran Brenda dengan nada datar.

Klemensia dengan cepat menghapus baris kode bencana itu dan menekan Simpan.

Perlahan, seperti gambar yang dimuat di koneksi dial-up lambat, Possum Gulch mulai muncul kembali. Berkedip-kedip pada awalnya, lalu semakin solid. Bangunan-bangunan kembali ke tempatnya (meskipun Balai Kota tampak sedikit pusing dan miring). Orang-orang muncul kembali, tampak bingung, beberapa masih mengunyah pai apel hantu atau memegang botol soda kosong. Sungai kembali berwarna biru pekat, bayangan solid masih mengintai di sudut-sudut, dan sudut bangunan masih sedikit membulat. Kekacauan `z-index` tampak sedikit mereda, meskipun Pak Henderson sekarang terjebak setengah jalan menembus dinding kedai kopi.

"Syukurlah!" Klemensia hampir pingsan karena lega.

"Jangan senang dulu," kata Brenda, menunjuk ke layar laptop. "Lihat konsol error-mu."

Klemensia melihat. Ada ratusan pesan error, kebanyakan tentang konflik `z-index` yang belum terselesaikan dan properti tidak dikenal seperti `element-warmth: baked-apple;`. Tapi ada satu pesan baru yang menonjol: `WARNING: Font 'Patriot Sans Serif Deluxe' has embedded reality-warping script. Recommend immediate uninstall and system scan. Also, buy war bonds.`

"Aku tahu font itu aneh!" seru Klemensia.

"Jadi," kata Walikota Crumb, "ini semua salah font? Bukan pajak?"

"Sepertinya begitu," kata Brenda. "Kombinasi font jahat dan... yah, kode yang sangat, sangat buruk." Dia menatap Klemensia.

Klemensia menghela napas. Dia tahu apa yang harus dilakukan. Dengan berat hati, dia mulai menghapus semua aturan CSS kustomnya yang ambisius. `border-image`, `text-shadow` yang berlebihan, `animation: spin`, dan tentu saja, semua deklarasi `z-index` yang gila. Dia mengganti font Patriot Sans Serif Deluxe dengan Arial yang membosankan namun aman. Dia bahkan mengubah warna tombol donasi menjadi biru standar web, mengabaikan toples selai blueberry Walikota yang sekarang tampak menuduh.

Saat dia menghapus setiap baris kode, efeknya di dunia nyata mulai memudar. Sudut bangunan kembali tajam. Bayangan menjadi normal. Sungai perlahan kembali ke warna coklat keruhnya. Pak Henderson berhasil menarik dirinya keluar dari dinding kedai kopi, hanya sedikit berdebu. Balai Kota berhenti berputar, meskipun masih sedikit miring.

Akhirnya, situs web itu terlihat... biasa saja. Fungsional, bersih, tapi tanpa "jiwa Americana" yang diinginkan Walikota atau "puisi digital" yang diimpikan Klemensia. Itu hanyalah sebuah situs web.

"Yah," kata Walikota Crumb, menatap hasil akhirnya di proyektor. "Kurasa... ini cukup bagus. Sangat... abad ke-20 akhir, bukan?"

Klemensia mengangguk sedih. "Maafkan aku, Pak Walikota. Aku terlalu bersemangat."

"Tidak apa-apa, Nak," kata Walikota, menepuk punggungnya. "Kau sudah mencoba. Dan kau memberi kami festival paling berkesan yang pernah ada! Kami akan membicarakan 'Hari Ketika Kota Berkedip' selama bertahun-tahun!" Dia berhenti sejenak. "Omong-omong, kau dipecat dari proyek situs web. Tapi sebagai kompensasi, kau mendapatkan pasokan pai apel Nenek Gertie seumur hidup."

Klemensia tidak tahu harus merasa senang atau sedih. Pai seumur hidup memang menggiurkan.

Brenda Blinky mendapatkan kontrak untuk mengelola situs web tahun depan, dengan klausul ketat yang melarang penggunaan `border-image`, `z-index` di atas 10, dan font apa pun yang mengklaim memiliki "jiwa".

Possum Gulch perlahan kembali normal, atau senormal mungkin untuk kota yang pernah mengalami penghapusan CSS sementara. Beberapa efek samping kecil tetap ada: setiap Selasa ketiga, semua lampu lalu lintas (hanya ada satu) akan berkedip sebentar dengan warna merah, putih, dan biru. Dan kadang-kadang, jika angin bertiup tepat, orang bersumpah bisa mencium bau samar pai apel hangat yang berasal dari server Balai Kota.

Dan saya? Saya akhirnya mendapatkan pai apel saya. Rasanya sedikit... digital, tapi tetap enak. Dan saya punya cerita bagus untuk diceritakan. Meskipun, terkadang saya bertanya-tanya apakah semua ini benar-benar terjadi, atau apakah saya hanya makan pai apel yang agak basi malam itu dan bermimpi aneh. Siapa yang tahu? Di Possum Gulch, batas antara CSS dan kenyataan menjadi sangat, sangat tipis. Dan `z-index`? Jangan pernah mulai membicarakannya.

---
**Illustration:** "A chaotic scene in a small American town square during a festival. The town hall building is visibly spinning on its axis like a top. People are running in panic, some tripping over solid, dark shadows cast by inanimate objects like lamp posts. Pies are seen floating and phasing through vendor stalls. In the foreground, a flustered woman (Klemensia) types frantically on a laptop connected to a projector displaying CSS code with extremely high z-index values and error messages about a malicious font called 'Patriot Sans Serif Deluxe'. A bewildered mayor resembling a potato stands beside her. The overall style is absurd, slightly cartoonish, capturing the moment CSS code physically warps reality in a humorous, disastrous way. Americana decorations (flags, bunting) are visible amidst the chaos."