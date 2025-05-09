# Markup Mengambang Milik Purnomo

## Prolog: Krisis Piksel di Pinggir Sungai

Purnomo Padding menatap aliran Sungai Sintaksis dengan tatapan nanar. Bukan, bukan karena debit airnya yang sedang naik daun setelah hujan semalaman, atau karena ia baru saja kehilangan sandal jepit kesayangannya yang hanyut entah ke muara peradaban mana. Tatapan nanarnya berasal dari sumber yang jauh lebih fundamental, lebih… *terstruktur*. Rakit bambu yang baru setengah jadi di hadapannya adalah penyebabnya. Rakit itu, dalam istilah yang hanya Purnomo sendiri yang pahami di Desa Elemen Mengapung ini, mengalami *masalah layout* yang parah.

"Marginnya berantakan," gumam Purnomo pada seekor capung yang kebetulan hinggap di ujung sebatang bambu petung paling kanan. Capung itu, tentu saja, tidak merespons. Ia mungkin lebih sibuk memikirkan aerodinamika sayapnya atau prospek makan siang berupa nyamuk gembul. "Dan `padding`-nya… astaga, `padding`-nya seperti hasil kerja *developer* magang yang baru belajar `div` kemarin sore."

Purnomo menghela napas panjang, hembusan yang membawa aroma campuran tanah basah, bambu segar, dan sedikit keputusasaan digital yang salah alamat. Dahulu kala, di kehidupan sebelumnya yang terasa seperti galaksi yang berbeda, Purnomo adalah seorang *frontend developer* yang disegani. Ia mampu menjinakkan CSS paling liar, membuat *layout* responsif yang bahkan bisa menyesuaikan diri dengan layar kalkulator usang, dan menulis kode HTML semantik yang begitu indah hingga para *validator* W3C akan menitikkan air mata haru.

Namun, dunia digital yang serba cepat dan tuntutan klien yang seringkali melanggar hukum fisika dan estetika telah membuatnya jenuh. Suatu hari, setelah diminta untuk membuat tombol *call-to-action* yang bisa "bergetar dengan aura positif dan meningkatkan konversi sebesar 500% dalam semalam", Purnomo memutuskan cukup sudah. Ia mengemas ranselnya, mengucapkan selamat tinggal pada *framework* JavaScript favoritnya, dan pindah ke Desa Elemen Mengapung, sebuah tempat antah berantah yang ironisnya memiliki nama yang sangat relevan dengan masa lalunya.

Tujuannya? Menerapkan prinsip-prinsip desain web yang elegan dan terstruktur ke dalam seni pembuatan rakit bambu tradisional. Sebuah ide yang, di atas kertas (atau lebih tepatnya, di layar monitor imajiner di kepalanya), terdengar brilian. Dalam praktiknya? Sedikit… rumit.

## Struktur Dasar dan Tantangan Semantik

Masalah pertama yang dihadapi Purnomo adalah menerjemahkan konsep HTML ke dunia bambu. Apa *tag* `<html>` untuk sebuah rakit? Apakah itu keseluruhan struktur bambunya? Atau hanya tali pengikatnya? Setelah berdebat sengit dengan dirinya sendiri selama tiga hari (yang membuat Bu Marginah, pemilik warung bambu langganannya, mulai khawatir dan menawarinya ramuan penenang dari daun kecubung), Purnomo memutuskan bahwa keseluruhan rakit adalah `<body>`. Bambu-bambu utama yang membentuk lantai adalah serangkaian `<div>` atau mungkin `<section>`. Bambu penyangga di bawahnya adalah `<footer>`, dan tiang kecil untuk bendera (jika ada) adalah `<header>`. Tali pengikat? Itu jelas adalah bagian dari *styling*, bukan struktur. Itu adalah ranah CSS.

"Pagi, Mas Purnomo!" sapa sebuah suara riang. Itu Budi Borderbox, rival tak resmi Purnomo dalam dunia perakitan Desa Elemen Mengapung. Budi adalah tipe pria praktis yang percaya bahwa rakit yang baik adalah rakit yang mengapung, tidak bocor, dan bisa membawamu dari titik A ke titik B tanpa perlu memikirkan apakah *border-radius*-nya konsisten atau tidak.

"Pagi, Budi," jawab Purnomo, masih terpaku pada 'masalah layout'-nya. "Sedang mengamati *rendering engine* alam semesta bekerja pada struktur rakit saya."

Budi mengerutkan kening. "Mesin apa, Mas? Yang penting itu bambunya tua, ikatannya kuat." Ia menunjuk rakitnya sendiri yang tampak kokoh dan… yah, kotak. Sangat *border-box*. "Ini, lihat. Simpel, kuat, tidak rewel."

"Itu bukan intinya, Budi," desah Purnomo. "Rakitmu mungkin fungsional, tapi apakah ia *elegan*? Apakah *user experience*-nya optimal saat mengarungi arus? Apakah ia *accessible* bagi pengguna dengan kebutuhan khusus… misalnya, orang yang mabuk sungai?"

Budi hanya bisa menggaruk kepalanya yang tidak gatal. "Yang penting ngapung, Mas. Kalau mabuk sungai ya jangan naik rakit toh?"

Purnomo memutar bola matanya. Budi tidak akan pernah mengerti. Baginya, rakit bukan sekadar alat transportasi air. Ia adalah kanvas, sebuah medium untuk mengekspresikan keindahan struktur dan harmoni visual. Rakitnya harus memiliki *whitespace* yang tepat (jarak antar bambu), *alignment* yang presisi, dan *responsiveness* terhadap dinamika aliran sungai.

Masalah utamanya saat ini adalah beberapa bambu di bagian tengah tampak 'tumpang tindih' secara visual dengan bambu di tepi. Dalam istilah CSS Purnomo, ini adalah bencana `z-index`. Atau mungkin masalah `float` yang tidak di-*clear* dengan benar? Atau jangan-jangan, ini adalah kasus klasik `position: absolute` yang keluar dari *parent container*-nya?

Ia mengeluarkan buku catatan kecilnya, yang penuh dengan diagram rakit yang diberi anotasi kode CSS. `div.lantai-utama { display: grid; grid-template-columns: repeat(auto-fit, minmax(15cm, 1fr)); gap: 1cm; }`. `bambu.tepian { border: 2px solid #333; /* Pakai cat hitam? */ padding: 0.5cm; }`. `bambu.penyangga { position: relative; bottom: -5cm; /* Perlu diuji! */ }`.

Budi melirik catatan itu sekilas. "Itu gambar rakit, Mas? Kok ada tulisan aneh-aneh?"

"Ini bukan sekadar tulisan, Budi," kata Purnomo dengan nada sedikit tersinggung. "Ini adalah *blueprint* untuk keindahan struktural. Ini adalah CSS… Cascading Style Sheets… untuk rakit."

"Oh," kata Budi, jelas tidak paham tapi terlalu sopan untuk mengakuinya. "Kayak resep masakan gitu ya? Tapi buat bambu?"

"Kurang lebih," jawab Purnomo, terlalu lelah untuk menjelaskan lebih lanjut.

## Eksperimen dengan Properti Visual dan Struktural

Hari-hari berikutnya dihabiskan Purnomo untuk 'me-*refactor*' kode… maksudnya, membongkar pasang rakitnya. Ia mencoba berbagai 'properti' CSS dalam bentuk fisik. Untuk `background-color`, ia mencoba mengecat beberapa bambu dengan warna berbeda, berharap bisa membedakan 'elemen' lebih jelas. Hasilnya? Rakit yang tampak seperti habis diserang sekelompok pelukis ekspresionis yang sedang mabuk tuak.

Untuk `border`, ia mencoba mengikatkan tali rotan tipis di sekeliling bambu tertentu. Ini sedikit berhasil memberikan definisi visual, tapi secara struktural tidak banyak membantu.

Untuk `font-family`, ia bahkan mencoba mengukir nama-nama *tag* HTML (`<div>`, `<section>`) pada bambu yang bersangkutan dengan pisau ukir. Ini memakan waktu lama dan membuat tangannya pegal, tanpa efek signifikan pada 'layout'.

Masalah `padding` dan `margin` adalah yang paling memusingkan. Bagaimana cara memberi 'ruang kosong' di sekitar bambu secara presisi? Ia mencoba menyisipkan potongan gabus di antara bambu-bambu, tapi gabus itu mudah lepas dan hanyut. Ia mencoba mengukur jarak dengan penggaris secara obsesif, memastikan setiap 'gap' sesuai dengan spesifikasi di buku catatannya.

"Mas Purnomo ini aneh-aneh saja," komentar Bu Marginah saat Purnomo datang lagi ke warungnya untuk membeli lebih banyak tali. "Kemarin beli bambu petung paling lurus katanya buat `grid-column`. Hari ini beli tali warna-warni katanya buat `border-style`. Rakit kok kayak baju peragawati?"

"Ini seni, Bu," kata Purnomo sambil memilih seikat tali rafia berwarna biru terang. "Ini adalah perpaduan antara rekayasa struktural dan estetika digital."

"Estetika digital itu apa toh, Mas? Bisa dimakan?"

"Tidak bisa, Bu. Tapi bisa membuat jiwa tenang… kalau berhasil," gumam Purnomo.

Di antara tumpukan tali biasa, ada satu gulungan tali yang warnanya sangat mencolok: jingga neon. Tali itu tampak lebih tebal dan teksturnya agak kenyal.
"Ini tali apa, Bu?" tanya Purnomo, tertarik.
"Oh, itu tali 'Fleksi'," jawab Bu Marginah. "Katanya sih impor dari negeri antah berantah. Kuat sekali, dan lentur kayak karet. Jarang ada yang beli, warnanya norak katanya. Tapi ada satu turis aneh dulu bilang ini bagus buat 'membungkus barang yang bentuknya nggak beraturan'."
"Fleksi?" Alis Purnomo terangkat. Nama itu membangkitkan sesuatu dalam benaknya. *Flexbox*? Mungkinkah?
"Saya ambil satu gulung, Bu," kata Purnomo tiba-tiba, merasakan getaran inspirasi. Harganya sedikit lebih mahal, tapi intuisinya mengatakan tali ini mungkin berguna. Ia belum tahu untuk apa, tapi ia menyimpannya dengan baik di gubuk kerjanya, di samping tumpukan bambu 'cadangan' dan cat 'background' yang gagal.

## Kegagalan Rendering di Arus Deras

Hari penentuan akhirnya tiba. Desa Elemen Mengapung mengadakan Lomba Rakit Tahunan, sebuah ajang adu gengsi dan keterampilan mengarungi Sungai Sintaksis. Budi Borderbox sudah siap dengan rakit kotaknya yang kokoh. Warga desa lain membawa rakit-rakit tradisional mereka, dihias seadanya dengan daun kelapa dan bunga-bunga liar.

Dan Purnomo? Ia mendorong 'Markup Mengambang'-nya ke tepi sungai dengan penuh percaya diri. Rakitnya memang tampak… berbeda. Beberapa bambu dicat warna-warni (meskipun sedikit luntur), ada ukiran-ukiran kecil `<div>` dan `<p>` di beberapa tempat, dan jarak antar bambunya diatur dengan presisi (menurut penggaris Purnomo).

"Rakitmu aneh, Purnomo," kata Pak Lurah, yang bertugas sebagai juri kehormatan sekaligus pemberi aba-aba start. "Tapi ya… unik."

"Ini bukan sekadar rakit, Pak Lurah," ujar Purnomo bangga. "Ini adalah implementasi *best practices* desain web dalam bentuk fisik. Responsif, semantik, dan secara visual… sedang dalam proses *debugging*."

Pak Lurah hanya mengangguk-angguk, mungkin berpikir 'debugging' adalah sejenis teknik mengusir serangga dari bambu.

Perlombaan dimulai. Rakit-rakit meluncur ke sungai. Rakit Budi Borderbox melaju stabil dan lurus. Rakit-rakit lain mengikuti dengan kecepatan bervariasi. Rakit Purnomo? Awalnya tampak baik-baik saja. Ia mengapung. Itu awal yang bagus.

Namun, begitu memasuki bagian sungai dengan arus yang sedikit lebih deras, bencana *layout* terjadi. Bambu-bambu yang tadinya tersusun rapi mulai bergeser. Bambu 'tepian' (`border`) tampak menekan bambu 'lantai utama' (`div.lantai-utama`), menyebabkan beberapa di antaranya terangkat secara aneh. Bambu 'penyangga' (`footer`) seolah kehilangan `position: relative`-nya dan mulai miring.

"Astaga! *Layout shift*!" seru Purnomo panik. "Elemen-elemennya tidak menghormati *box model*!"

Rakitnya mulai berputar tak menentu. Bambu yang dicat biru (`background-color: blue;`) kini berada di atas bambu yang dicat hijau (`background-color: green;`), jelas melanggar hierarki visual yang telah ia rancang dengan susah payah. Ini lebih buruk dari *Internet Explorer 6 rendering bug*!

"Tahan, Purnomo!" teriak Budi dari rakitnya yang melaju di depan. "Rakitmu oleng!"

"Ini bukan oleng biasa, Budi!" balas Purnomo frustrasi. "Ini *collapse margin* yang tidak terduga! Dan sepertinya ada masalah *specificity* pada selector ikatannya!"

Penonton di tepi sungai mulai tertawa, mengira Purnomo sedang melawak atau mungkin kemasukan roh penunggu sungai yang kebetulan mantan programmer.

Rakit Purnomo semakin kacau. Beberapa ikatan mulai longgar. Satu bambu penyangga terlepas dan hanyut. Rakitnya miring berbahaya. Purnomo berusaha menyeimbangkan badan sambil otaknya berputar kencang, mencoba 'menginspeksi elemen' masalahnya. Apakah ini masalah `display: block` vs `inline`? Atau `overflow: hidden` yang gagal?

Ia melihat ke sekeliling rakitnya yang mulai menyerupai tumpukan kayu bakar yang hanyut. Fokusnya selama ini adalah pada struktur individual bambu (`div`, `section`) dan properti visualnya (`color`, `border`). Ia melupakan sesuatu yang fundamental. Sesuatu yang menyatukan semuanya. *Container*!

## Solusi Fleksibel yang Tak Terduga

Tiba-tiba matanya tertuju pada gulungan tali jingga neon 'Fleksi' yang ia letakkan di sudut rakit sebagai pemberat darurat. Tali 'Fleksi'. *Flexbox*. Turis aneh yang bilang bagus untuk 'membungkus barang yang bentuknya nggak beraturan'.

Sebuah ilham menyambar Purnomo secepat koneksi *fiber optic*. Bukan bambu-bambu individual yang harus diatur propertinya satu per satu! Ia perlu membungkus 'elemen-elemen' ini dalam sebuah *flex container*!

Dengan gerakan panik namun terarah, Purnomo meraih gulungan tali jingga itu. Mengabaikan arus yang mencoba memutar rakitnya, ia mulai melilitkan tali Fleksi itu mengelilingi seluruh perimeter rakitnya. Bukan sekadar mengikat, tapi membungkusnya dengan erat, seperti properti `flex-wrap: wrap;` yang memaksa elemen-elemen untuk tetap berada dalam batas *container* induknya.

Tali jingga itu, dengan kelenturannya yang aneh, menarik bambu-bambu yang tadinya berantakan kembali ke posisi yang lebih teratur. Tidak sempurna seperti desain awal Purnomo, tapi secara ajaib, rakit itu menjadi jauh lebih stabil. Bambu-bambu yang tadinya saling tindih kini duduk berdampingan dengan 'gap' yang lebih konsisten, seolah-olah mereka tiba-tiba mengerti konsep `justify-content: space-around;`.

"Berhasil!" seru Purnomo, nyaris tidak percaya. "Aku berhasil menerapkan *Flexbox* pada rakit!"

Rakitnya memang tidak memenangkan lomba. Ia tiba di garis finis paling akhir, dengan tampilan yang masih agak eksentrik – sebuah rakit bambu biasa yang dibungkus rapi dengan tali jingga neon menyala. Tapi bagi Purnomo, ini adalah kemenangan yang lebih besar. Ia telah berhasil menjembatani dunia digital dan fisik dengan cara yang paling absurd. Rakitnya kini 'responsif' terhadap arus, dalam arti yang sangat harfiah.

## Epilog: Validasi Gaya Mengambang

Budi Borderbox, sang juara lomba, menghampiri Purnomo di garis finis. "Selamat, Mas. Rakitmu… uh… berwarna."

"Terima kasih, Budi," kata Purnomo, tersenyum lebar. "Ini bukan sekadar warna. Ini adalah deklarasi `display: flex;` yang sukses."

"Oh," kata Budi lagi, masih bingung. "Jadi… sudah tidak ada masalah 'mesin rendering'?"

"Sudah teratasi," Purnomo menepuk tali jingga Fleksi yang melilit rakitnya. "Tinggal sedikit *fine-tuning* pada `align-items` dan mungkin menambahkan sedikit `transition` untuk animasi yang lebih mulus saat berbelok."

Sejak hari itu, Purnomo Padding menjadi legenda lokal di Desa Elemen Mengapung. Bukan sebagai pembuat rakit tercepat, tapi sebagai yang paling… *well-styled*. Ia terus bereksperimen, mencoba menerapkan konsep `Grid Layout` dengan pola anyaman bambu yang rumit, dan bahkan bermimpi tentang 'Rakit Berbasis Komponen' yang modular.

Bu Marginah, melihat kesuksesan (yang relatif) Purnomo, mulai memasarkan Tali Fleksi jingga neon itu sebagai "Tali Penstabil Rakit Anti-Layout-Shift Berteknologi Digital". Anehnya, tali itu laris manis, meskipun kebanyakan pembeli hanya menyukai warnanya yang cerah.

Dan narator cerita ini? Yah, saya hanya seorang pengamat biasa di Desa Elemen Mengapung. Saya mencoba memahami logika Purnomo, tapi jujur saja, kepala saya ikut pusing memikirkan `z-index` bambu dan `padding` antarrotan. Mungkin Purnomo benar, mungkin juga tidak. Yang jelas, Sungai Sintaksis kini memiliki satu rakit yang tidak hanya mengapung, tapi juga memiliki 'kode sumber' yang sangat unik, terbungkus rapi dalam seutas tali jingga yang mencolok. Sebuah markup mengambang di atas arus deras logika yang dipelintir. Kadang-kadang, saya bertanya-tanya, apakah tali jingga itu benar-benar hanya tali biasa, atau memang punya semacam properti 'flex' kuantum yang hanya bisa dipahami oleh mantan *frontend developer* yang sedikit sinting? Ah, entahlah. Yang penting, rakitnya kini stabil. Atau setidaknya, itulah yang *terlihat* oleh mata awam saya.

---
**Illustration:** "An absurdly complex bamboo raft floating awkwardly on a river. The raft has some bamboos painted in random bright colors (like blue and green), tiny labels like `<div>` carved onto some bamboos. The entire raft is tightly wrapped and held together by a ridiculously bright neon orange rope. A man wearing glasses, looking stressed but proud (Purnomo Padding), is standing precariously on the raft, holding a tape measure and pointing at the neon orange rope as if explaining a complex technical concept. The style should be whimsical and slightly cartoonish, capturing the humor and absurdity of applying CSS concepts literally to a physical raft. Maybe a confused duck swims nearby."