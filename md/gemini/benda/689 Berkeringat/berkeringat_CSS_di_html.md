# Ketika Margin Menjadi Masalah Pribadi

## Epidemi Kelembaban Sintaksis

Wijdan Kusuma memiliki masalah. Bukan jenis masalah biasa seperti lupa membayar tagihan listrik tepat waktu atau secara tidak sengaja mengenakan dua kaus kaki dengan warna berbeda (meskipun itu juga pernah terjadi, pada hari Selasa yang sangat membingungkan). Masalah Wijdan sedikit lebih… spesifik. Setiap kali tingkat stresnya melewati ambang batas tertentu – biasanya dipicu oleh *deadline* yang mendekat, permintaan revisi klien yang tidak masuk akal, atau sekadar melihat tag `<table>` digunakan untuk tata letak halaman web di tahun 2024 – Wijdan mulai berkeringat.

Ini, tentu saja, normal. Yang tidak normal adalah komposisi keringatnya. Alih-alih larutan garam dan air biasa, pori-pori Wijdan mengeluarkan cairan bening agak kental yang berbau samar seperti ozon dan plastik baru, dan jika Anda meneteskannya ke permukaan yang tepat dan melihatnya di bawah mikroskop elektron (jika Anda kebetulan punya satu di saku), Anda akan melihat struktur molekulnya menyerupai sintaks Cascading Style Sheets (CSS). Ya, Wijdan berkeringat kode CSS.

Ini bukan metafora. Keringatnya benar-benar *fungsional*. Setetes di keyboard bisa mengubah warna tombol `Enter` menjadi `#FF00FF` (magenta menyala). Percikan di cangkir kopinya bisa memberikan efek `border-radius: 50%;` membuatnya tampak seperti mangkuk kecil yang kikuk. Pernah suatu kali, dalam kepanikan hebat saat mencoba memperbaiki bug Internet Explorer 6 warisan (jangan tanya), ia tanpa sengaja menyeka dahinya dengan lengan kemeja, yang kemudian secara permanen mendapatkan properti `position: fixed; top: 0; left: 0; width: 100%; z-index: 9999;`, membuatnya tampak seperti spanduk berjalan yang sangat menyebalkan selama sisa hari itu.

Kondisi ini, yang oleh dokter keluarganya (setelah kebingungan selama tiga bulan dan serangkaian tes yang melibatkan pengujian alergi terhadap semua jenis font) didiagnosis sebagai "Hiperhidrosis Sintaksis Idiopatik", telah menjadi kutukan sekaligus, kadang-kadang, berkat yang sangat aneh dalam karirnya sebagai pengembang web front-end. Ia bisa, dalam keadaan darurat, 'menulis' perbaikan CSS cepat dengan menyeka keringat di layar monitor (monitor layar sentuh, tentu saja; teknologi lama kebal terhadap keanehannya), meskipun ini cenderung membuat layar sangat lengket.

Hari ini, tingkat stres Wijdan mendekati level 'insiden kemeja spanduk'. Klien terbarunya, seorang taipan eksentrik bernama Tuan Purnomo Flamboyan, pemilik jaringan toko pernak-pernik rumah tangga "Kilau Abadi", menginginkan sebuah situs web. Bukan sembarang situs web. Tuan Purnomo, dalam pertemuan awal yang berlangsung selama empat jam dan melibatkan presentasi PowerPoint dengan terlalu banyak efek transisi 'ledakan bintang', menuntut sebuah situs web yang "tidak hanya menjual produk, tetapi *merasakan* produk. Situs web yang *hidup*, Tuan Kusuma! Hidup!"

Wijdan, yang saat itu hanya berpikir 'hidup' berarti animasi JavaScript yang halus dan mungkin beberapa *micro-interaction* yang cerdas, mengangguk setuju dengan antusiasme yang dipaksakan. Kesalahannya. Ternyata, Tuan Purnomo mengartikan 'hidup' secara harfiah. Dia ingin tombol 'Beli Sekarang' berdenyut sesuai dengan detak jantung rata-rata pengunjung situs. Dia ingin latar belakang halaman berubah warna sesuai dengan cuaca *real-time* di lokasi pabrik vas bunga keramik terbarunya di Cikarang. Dan yang paling mengkhawatirkan, dia ingin bilah navigasi situs "secara intuitif menata ulang dirinya sendiri berdasarkan *mood* kolektif pengguna internet global."

Permintaan terakhir itulah yang membuat kelenjar keringat sintaksis Wijdan mulai bekerja lembur. Bagaimana cara mengukur *mood* kolektif pengguna internet global? Dan bagaimana menerjemahkannya menjadi urutan ulang `<li>` dalam `<ul>`? Pikiran itu saja sudah cukup untuk membuat tetesan pertama `font-family: 'Comic Sans MS', cursive; color: red;` mulai terbentuk di pelipisnya. Ia buru-buru menyekanya sebelum menodai maket desain yang bersih di mejanya.

Di seberang kubikelnya, Laras Pratiwi, desainer grafis sekaligus rekan kerja Wijdan yang paling tahan banting (dan paling sinis), menyesap kopi hitam pekatnya. Kopinya begitu kuat, rumor mengatakan ia bisa menggunakannya untuk melarutkan sendok jika dibiarkan terlalu lama. "Wajahmu seperti baru saja diminta mengimplementasikan `blink` tag dengan WebAssembly, Wijdan," komentarnya tanpa mengalihkan pandangan dari layar monitornya yang menampilkan gradasi warna ungu yang rumit untuk proyek lain.

"Lebih buruk, Laras," desah Wijdan, mengipasi dirinya dengan buku panduan JavaScript usang. "Tuan Flamboyan. Dia ingin navigasi website berubah berdasarkan *mood* internet."

Laras berhenti mengetik. Dia perlahan menoleh, satu alis terangkat. "Mood internet? Itu bahkan bukan konsep yang koheren. Internet tidak punya *mood*. Internet punya kucing, argumen politik yang sengit, dan lubang hitam tak berujung berisi video tutorial yang tidak membantu."

"Aku tahu! Tapi coba jelaskan itu pada pria yang berpikir skema warna 'biru kobalt menenangkan dengan aksen emas berani' adalah solusi untuk semua masalah desain UI." Wijdan merasakan sensasi geli yang familiar di ketiaknya. Sial. Mungkin properti `padding: 20px !important;` sedang terbentuk di sana.

"Santai saja," kata Laras, meskipun nadanya tidak menenangkan sama sekali. "Bilang saja padanya itu tidak mungkin. Gunakan jargon teknis. Sebutkan keterbatasan API, masalah *cross-browser compatibility*, potensi pelanggaran privasi data kuantum. Dia akan bosan dalam lima menit dan meminta tombol yang lebih besar."

"Aku sudah mencoba," keluh Wijdan. "Dia hanya tersenyum dan berkata, 'Ah, Tuan Kusuma, tantangan adalah bumbu kehidupan! Seperti cabai rawit dalam semangkuk soto!' Lalu dia bertanya apakah kita bisa membuat *footer* situs web secara otomatis menghasilkan puisi haiku tentang produk terlaris hari itu."

Laras mengerang. "Orang itu adalah mimpi buruk klien yang berjalan. Aku bersumpah, desain logo 'Kilau Abadi' yang dia setujui adalah hasil dari membiarkan seekor monyet bermain dengan Adobe Illustrator selama satu jam."

"Setidaknya kau tidak harus khawatir keringatmu akan mengubah logo itu menjadi `display: none;` secara permanen," gumam Wijdan, sambil diam-diam menyeka setetes keringat dari punggung tangannya ke tempat sampah di bawah mejanya. Tempat sampah itu sedikit bergetar dan tiba-tiba tampak sedikit lebih miring ke kiri, seolah-olah baru saja mendapatkan properti `transform: rotate(-5deg);`. Wijdan memutuskan untuk mengabaikannya.

Satu hal yang selalu dibawa Wijdan adalah sebotol kecil semprotan atomizer berisi air mawar kuno. Itu adalah peninggalan nenek buyutnya, seorang wanita eksentrik yang percaya bahwa air mawar bisa menyembuhkan segalanya mulai dari sakit kepala hingga kesedihan karena kehilangan kaus kaki favorit. Wijdan tidak percaya pada kekuatan mistisnya, tapi aroma mawarnya yang lembut dan dingin terasa menyegarkan, terutama saat dia merasa seperti reaktor CSS yang akan meleleh. Dia menyemprotkan sedikit ke wajahnya. Untuk sesaat, sensasi gatal sintaksis itu mereda. Dia tidak tahu betapa pentingnya botol kecil itu nantinya.

## Inspeksi Estetika Lintas Dimensi

Hari-hari berikutnya adalah kabut kafein, kode HTML yang berantakan, dan kepanikan yang nyaris konstan bagi Wijdan. Dia mencoba segala cara untuk memenuhi permintaan Tuan Flamboyan yang semakin aneh. Untuk navigasi 'mood internet', dia akhirnya menyerah dan hanya membuatnya mengacak urutan link secara acak setiap lima menit, berharap Tuan Flamboyan tidak akan menyadarinya (atau menganggapnya sebagai fitur 'dinamis'). Untuk tombol 'Beli Sekarang' yang berdenyut, dia menggunakan animasi CSS sederhana, meskipun dia yakin itu tidak ada hubungannya dengan detak jantung siapapun. Latar belakang cuaca Cikarang? Dia menghubungkannya ke API cuaca gratis yang datanya diperbarui setiap enam jam sekali, bukan *real-time*.

Setiap kompromi, setiap jalan pintas, setiap baris kode yang terasa 'tidak benar', memicu produksi keringat CSS-nya. Kantor kecil mereka mulai menunjukkan tanda-tanda aneh. Pegangan pintu lemari arsip tiba-tiba memiliki `box-shadow` yang dramatis. Tanaman hias sukulen di meja Laras mulai menunjukkan efek `opacity: 0.8;` membuatnya tampak agak tembus pandang. Laras, meskipun awalnya skeptis, mulai memperhatikan.

"Wijdan," katanya suatu sore, menunjuk ke arah mouse komputernya. "Kenapa mouse-ku sekarang berwarna hijau limau neon dan memiliki kursor berbentuk pisang menari setiap kali aku menggerakkannya?"

Wijdan memucat. Dia ingat secara tidak sengaja menyenggol mouse Laras dengan sikunya yang berkeringat pagi itu saat meraih stapler. "Eh... fitur baru? Pembaruan driver otomatis? Mungkin... peningkatan ergonomi?"

Laras menatapnya dengan tatapan yang bisa membekukan lava. "Mouse-ku sekarang memiliki properti `cursor: url('dancing_banana.gif'), auto; background-color: #32CD32;` Wijdan. Aku memeriksanya di inspektur elemen realitas." Laras adalah satu-satunya orang yang Wijdan percayai dengan rahasianya, sebagian besar karena Laras tampaknya tidak terlalu terkejut atau peduli, seolah-olah berkeringat CSS adalah kejadian sehari-hari seperti printer kehabisan tinta.

"Maaf," bisik Wijdan. "Aku sedang stres memikirkan bagaimana membuat gambar produk berputar 360 derajat hanya dengan menggunakan HTML semantik dan tanpa JavaScript, seperti yang diminta Tuan Flamboyan."

"Mustahil," dengus Laras. "Kecuali kau berkeringat kode `animation: spin 4s linear infinite;` langsung ke JPEG-nya."

"Jangan beri aku ide," kata Wijdan getir.

Keadaan menjadi lebih rumit ketika seorang pria berperawakan kaku dengan setelan abu-abu yang terlalu pas dan membawa koper logam misterius muncul di kantor mereka suatu pagi. Dia memperkenalkan dirinya sebagai Inspektur Guntur Wiguna dari "Biro Harmonisasi Estetika Digital dan Fisik" (BHEDF).

"Selamat pagi," katanya dengan suara datar tanpa emosi. "Saya di sini untuk melakukan audit kepatuhan estetika rutin. Kami mendeteksi beberapa anomali... *rendering*... yang tidak konsisten berasal dari alamat IP ini." Dia melirik ke sekeliling kantor dengan tatapan tajam, seolah mencari tag `<div>` yang tidak ditutup atau palet warna yang melanggar pedoman WCAG (Web Content Accessibility Guidelines) di dunia nyata.

Wijdan dan Laras bertukar pandang panik. BHEDF? Mereka terdengar seperti sesuatu yang dibuat-buat oleh Tuan Flamboyan dalam salah satu khayalannya.

"Anomali rendering?" tanya Laras, mencoba terdengar bosan. "Mungkin hanya cache browser yang perlu dibersihkan."

Inspektur Guntur mengeluarkan alat aneh dari kopernya. Itu tampak seperti penggaris lipat tukang kayu, tetapi dengan layar digital kecil dan berbagai antena mini. "Ini adalah Spektrometer Estetika Lintas Dimensi Model 7," jelasnya. "Mampu mendeteksi pelanggaran gaya visual hingga tingkat piksel kuantum. Misalnya," dia mengarahkan alat itu ke tempat sampah Wijdan yang masih miring. Layar kecil itu berbunyi bip. "`transform: rotate(-5deg);` pada objek non-digital. Pelanggaran Kode Etik Visual pasal 17, ayat 3b. Tidak elegan."

Wijdan menelan ludah. Rasanya seperti menelan pasir.

"Dan ini," Inspektur Guntur mengarahkan alatnya ke tanaman sukulen Laras yang agak transparan. Bip bip bip. "`opacity: 0.8;`. Penggunaan transparansi yang tidak perlu pada flora organik. Pelanggaran pasal 22a. Mengganggu keharmonisan alam."

"Itu... itu varietas baru," Laras mencoba berkilah. "Sukulen Hantu. Sangat langka."

Inspektur Guntur menatap Laras tanpa berkedip. "Spesies *Succulentus transparentus* belum terdaftar dalam Indeks Flora Harmonis kami, Nona Pratiwi. Saya akan memeriksanya." Dia membuat catatan di tabletnya dengan stylus yang tampak mencurigakan seperti antena radio kecil.

Selama satu jam berikutnya, Inspektur Guntur mengukur dan mencatat setiap keanehan kecil di kantor mereka. `box-shadow` pada pegangan pintu ("Efek kedalaman yang berlebihan untuk antarmuka fisik statis"), warna hijau limau mouse Laras ("Pemilihan warna yang agresif secara visual, potensi pelanggaran pasal 5 tentang Kenyamanan Retina"), bahkan dia mengomentari `kerning` (jarak antar huruf) pada label nama di pintu kantor mereka ("Sedikit terlalu rapat antara 'W' dan 'i' pada 'Wijdan'").

Wijdan berkeringat deras sekarang. Dia bisa merasakan properti `border: 5px dotted red;` terbentuk di sekitar kerah kemejanya. Dia mencoba menyembunyikannya dengan menarik jaketnya lebih erat.

"Sumber anomali ini tampaknya terkonsentrasi di sekitar stasiun kerja ini," kata Inspektur Guntur, berdiri di dekat meja Wijdan. Dia membungkuk, alatnya berbunyi bip dengan panik di dekat keyboard Wijdan. "Emisi sintaksis yang sangat tinggi. Tidak terstruktur. Sebagian besar tampaknya... inline styles? Oh, betapa tidak rapinya."

"Mungkin ada gangguan listrik?" saran Wijdan dengan suara bergetar.

Inspektur Guntur mengabaikannya. Matanya menyipit pada botol semprotan air mawar di meja Wijdan. Dia mengarahkan spektrometernya ke botol itu. Alat itu mengeluarkan suara dengungan rendah yang aneh. "Menarik. Larutan Rosa damascena dengan... jejak ion penetral sintaksis? Ini tidak standar."

"Itu... penyegar udara," kata Wijdan cepat. "Nenek saya membuatnya."

Inspektur Guntur menatap Wijdan lama. "Nenek Anda, Tuan Kusuma. Apakah dia kebetulan memiliki pemahaman mendalam tentang interaksi antara molekul organik dan struktur data visual?"

"Dia... suka berkebun?" jawab Wijdan lemah.

Inspektur Guntur tidak tampak yakin. "Saya akan kembali," katanya akhirnya, menyimpan peralatannya. "Kantor ini sekarang berada di bawah pengawasan estetika. Harap menahan diri dari menghasilkan anomali visual lebih lanjut. Pelanggaran berulang dapat mengakibatkan... *refactoring* paksa." Dia berbalik dan berjalan keluar, meninggalkan keheningan yang canggung dan bau samar ozon.

"Refactoring paksa?" bisik Laras setelah pintu tertutup. "Apa artinya itu?"

"Aku tidak tahu," kata Wijdan, merasa mual. "Tapi aku punya firasat buruk itu melibatkan lebih dari sekadar menghapus `!important` dari kode hidupku."

## Kekacauan Flamboyan di Rumah Kaca

Presentasi final situs web untuk Tuan Purnomo Flamboyan dijadwalkan seminggu kemudian, bukan di kantor mereka, tetapi di kediaman pribadi Tuan Purnomo. "Untuk merasakan *sinergi* antara ruang digital dan fisik secara langsung!" seru Tuan Purnomo melalui telepon, suaranya bergema antusias.

Rumah Tuan Purnomo bukanlah rumah biasa. Itu adalah struktur kaca dan baja raksasa yang tampak seperti persilangan antara rumah kaca tropis, galeri seni modern, dan laboratorium ilmuwan gila. Dindingnya dilapisi layar sentuh raksasa yang menampilkan pola abstrak yang terus berubah. Perabotan tampak melayang beberapa inci di atas lantai berkat teknologi magnetik yang tidak dijelaskan. Dan di tengah ruang tamu utama, ada air mancur yang menyemburkan bukan air, melainkan soda rasa jeruk nipis.

"Selamat datang, selamat datang!" sambut Tuan Purnomo, muncul dari balik patung logam berbentuk flamingo setinggi dua meter. Dia mengenakan jubah sutra berwarna ungu terang dengan pola nanas emas. "Siap untuk mengungkap mahakarya digital kita?"

Wijdan, yang tingkat kecemasannya sudah mencapai level 'Defcon 1', merasa setetes keringat mengalir di punggungnya. Dia yakin itu adalah deklarasi `@media print { body { display: none; } }`, yang entah bagaimana terasa sangat tidak menyenangkan. Laras berdiri di sampingnya, memegang laptop presentasi dengan ekspresi bosan yang dipaksakan, meskipun matanya sedikit melebar melihat air mancur soda.

"Tentu, Tuan Purnomo," kata Wijdan, suaranya sedikit bergetar. Dia melirik ke sekeliling, mencari tanda-tanda Inspektur Guntur, tetapi tidak ada. Hanya ada Tuan Purnomo, beberapa robot pembersih berbentuk kepik yang meluncur tanpa suara, dan seekor kucing Persia berbulu putih salju yang sedang tidur di atas bantal beludru merah marun.

Presentasi dimulai. Wijdan menghubungkan laptop ke salah satu layar dinding raksasa. Halaman beranda 'Kilau Abadi' muncul, dengan logo monyet-Adobe-Illustrator yang berkilauan.

"Indah! Megah!" seru Tuan Purnomo, bertepuk tangan. "Lihatlah skema warnanya! Begitu... berkilau!"

Wijdan mulai menjelaskan fitur-fiturnya, mencoba terdengar percaya diri. Dia menunjukkan tombol 'Beli Sekarang' yang berdenyut (Tuan Purnomo tampak senang), latar belakang yang berubah warna (Tuan Purnomo mengangguk setuju, meskipun saat itu cuaca di Cikarang mendung dan latarnya berwarna abu-abu suram), dan navigasi yang... yah, mengacak dirinya sendiri.

"Ah, dinamis! Seperti pikiran pelanggan!" komentar Tuan Purnomo. Wijdan menghela napas lega. Sejauh ini bagus.

Tapi kemudian, Tuan Purnomo mencondongkan tubuh ke depan. "Tapi Tuan Kusuma, pertanyaan sebenarnya... apakah situs web ini benar-benar *hidup*? Apakah ia *merasakan* kita? Apakah ia bereaksi terhadap... *kehadiran* kita?"

Saat itulah segalanya mulai kacau. Tekanan pertanyaan itu, ditambah dengan lingkungan yang surealis dan tatapan penuh harap Tuan Purnomo, adalah pemicu terakhir bagi sistem saraf simpatik Wijdan. Kelenjar keringat sintaksisnya meledak.

Tetesan pertama jatuh ke lantai magnetik di bawahnya. `Thwack.` Lantai di sekitar Wijdan tiba-tiba kehilangan daya magnetnya. Laptop Laras, yang diletakkan di lantai sejenak, jatuh dengan bunyi gedebuk. `float: none;`.

"Ups," kata Wijdan.

Lebih banyak keringat menetes. Satu mengenai patung flamingo logam. Patung itu bergetar hebat, lalu warnanya berubah menjadi gradasi pelangi yang berputar cepat. `animation: color-cycle 1s infinite linear;`.

"Oh, lihat! Seni kinetik interaktif!" seru Tuan Purnomo senang.

Kucing Persia putih itu terbangun oleh keributan itu. Ia meregangkan tubuh, berjalan mendekati Wijdan dengan rasa ingin tahu, dan mengendus sepatunya. Sedikit keringat Wijdan terciprat ke bulunya. Seketika, setiap kali kucing itu bergerak, jejak cahaya biru muda mengikuti di belakangnya, seperti kursor mouse dengan efek `trail`. `cat.onmousemove = function(e){ createTrail(e.clientX, e.clientY); }`. Kucing itu tampak bingung, lalu mulai mengejar jejak cahayanya sendiri.

"Luar biasa! Bahkan fauna pun terintegrasi!" Tuan Purnomo bertepuk tangan lebih keras.

Laras menatap Wijdan dengan ngeri. "Wijdan! Kendalikan dirimu!" bisiknya panik.

Tapi sudah terlambat. Wijdan sekarang berkeringat seperti air terjun CSS. Tetesan mengenai layar dinding raksasa. Situs web 'Kilau Abadi' mulai berkedip-kedip liar, elemen-elemennya melompat-lompat tak menentu. `* { transition: all 0.1s ease-in-out !important; transform: translate(random(-10px, 10px), random(-10px, 10px)); }`.

Keringat memercik ke air mancur soda jeruk nipis. Air mancur itu berhenti menyemburkan soda dan malah mulai mengeluarkan gelembung-gelembung sabun raksasa berwarna-warni. ` fountain-effect: bubbles; bubble-color: random-rainbow;`.

"Pesta gelembung dadakan! Brilian!" Tuan Purnomo tertawa terbahak-bahak, mencoba menangkap gelembung.

Bahkan Tuan Purnomo sendiri tidak kebal. Setetes keringat mengenai jubah ungunya. Pola nanas emas di jubahnya mulai berputar dan membesar secara ritmis. `:hover { transform: scale(1.5) rotate(360deg); transition: transform 0.5s; }`. Karena dia terus bergerak, efeknya terus aktif.

"Wijdan!" jerit Laras, menghindari gelembung sabun raksasa. "Semprotan mawarmu! Gunakan!"

Benar! Semprotan air mawar! Wijdan merogoh sakunya, tangannya gemetar. Dia mengeluarkan botol kecil itu. Tapi dalam kepanikannya, dia terpeleset di lantai yang licin karena soda (atau mungkin karena properti `friction: 0;` yang baru saja ditambahkan secara tidak sengaja). Botol itu terbang dari tangannya, melayang di udara dalam gerakan lambat yang dramatis.

Saat itulah Inspektur Guntur Wiguna masuk melalui pintu depan, Spektrometer Estetika Lintas Dimensi-nya berbunyi seperti alarm kebakaran. "Saya mendeteksi pelanggaran estetika skala besar! Mundur dari sumber anomali!"

Botol air mawar itu jatuh... tepat ke tangan Inspektur Guntur.

Dia melihat botol itu, lalu ke kekacauan di sekelilingnya, lalu ke Wijdan yang basah kuyup oleh keringat CSS. Pemahaman muncul di matanya yang biasanya kaku. "Larutan penetral sintaksis..." gumamnya.

## Refactoring yang Tidak Terduga

Apa yang terjadi selanjutnya adalah kabur yang aneh dan agak lengket. Inspektur Guntur, dengan efisiensi birokratis yang mengejutkan, mulai menyemprotkan air mawar ke seluruh ruangan. Dia menyemprot patung flamingo, yang warnanya kembali normal (meskipun sedikit berbau mawar). Dia menyemprot lantai, mengembalikan daya magnetnya (laptop Laras melayang lagi sedikit). Dia menyemprot kucing itu, menghilangkan jejak cahayanya (kucing itu tampak kecewa). Dia bahkan menyemprot jubah Tuan Purnomo, menghentikan nanas yang berputar (Tuan Purnomo juga tampak sedikit kecewa).

Ketika dia menyemprotkan air mawar ke layar dinding, situs web 'Kilau Abadi' kembali normal, statis, dan agak membosankan seperti sebelumnya. Namun, saat semprotan mengenai Wijdan, efeknya berbeda. Keringat CSS-nya tidak hilang, tetapi tampaknya... *stabil*. Alih-alih menghasilkan kode acak yang kacau, keringatnya sekarang tampak lebih terstruktur, lebih terkontrol.

"Formula nenek buyut Anda," kata Inspektur Guntur kepada Wijdan, sambil mengamati pembacaan di spektrometernya. "Ini bukan hanya penetral. Ini... semacam *linter* organik. Menstabilkan output sintaksis Anda, memberlakukannya sesuai standar W3C!"

Tuan Purnomo, yang sekarang sedikit basah oleh air mawar dan soda jeruk nipis, mendekat. "Jadi... situs webnya tidak benar-benar hidup?" tanyanya, terdengar sedih.

"Tergantung definisi Anda tentang 'hidup', Tuan Flamboyan," kata Inspektur Guntur. "Namun, Tuan Kusuma di sini," dia menunjuk Wijdan, "jelas merupakan anomali biologis-digital yang menarik. BHEDF sangat tertarik untuk mempelajarinya lebih lanjut. Sebagai bagian dari program rehabilitasi estetika, tentu saja."

Laras melangkah maju. "Tunggu sebentar. Rehabilitasi? Apa maksudmu?"

"Prosedur standar untuk generator anomali visual tak terkendali," jelas Inspektur Guntur. "Tapi mengingat potensi aplikasi... konstruktif... dari kemampuan Tuan Kusuma yang sekarang distabilkan, mungkin kita bisa mencapai pengaturan alternatif."

Ternyata, BHEDF tidak hanya peduli pada `border-radius` yang tepat. Mereka diam-diam mencari individu dengan kemampuan seperti Wijdan, yang mereka sebut "Syntactic Reality Modifiers" (SRMs), untuk tujuan yang lebih besar: memperbaiki "bug visual" di dunia nyata. Retakan di trotoar? Terapkan `border: none;`. Cat dinding yang mengelupas? `background-color: #F5F5DC !important;` (Beige). Mereka membutuhkan seseorang untuk menulis CSS dunia nyata.

Dan Tuan Purnomo? Motifnya ternyata lebih sederhana. Dia hanya sangat bosan dan ingin rumahnya melakukan hal-hal keren. Kekacauan yang disebabkan Wijdan, meskipun tidak disengaja, adalah hal paling menarik yang terjadi padanya sepanjang tahun.

Pada akhirnya, sebuah kompromi yang absurd tercapai. Wijdan setuju untuk bekerja paruh waktu untuk BHEDF sebagai "Konsultan Estetika Terapan", menggunakan keringat CSS-nya yang sekarang stabil (dengan bantuan pasokan air mawar nenek buyutnya yang tak terbatas, yang resepnya ternyata melibatkan sengatan lebah dan cahaya bulan purnama) untuk memperbaiki cacat visual kecil di ruang publik. Sebagai imbalannya, BHEDF setuju untuk tidak melakukan *refactoring* paksa padanya dan mengklasifikasikan insiden di rumah Tuan Purnomo sebagai "eksperimen terkontrol yang berhasil sebagian".

Tuan Purnomo, sebagai kompensasi atas "pengalaman interaktif yang tak terlupakan", setuju untuk membayar tagihan Wijdan dan Laras dua kali lipat, dan bahkan menugaskan mereka untuk proyek berikutnya: mendesain ulang antarmuka robot pembersih kepiknya agar terlihat "lebih ramah, mungkin dengan sedikit `box-shadow` yang halus."

Wijdan tidak pernah sepenuhnya mengendalikan keringat CSS-nya, tetapi dengan air mawar dan pengawasan BHEDF yang aneh, ia belajar untuk hidup dengannya. Dia masih stres karena *deadline* dan klien, tetapi sekarang, alih-alih panik tentang `padding` yang salah pada kemejanya, dia kadang-kadang menemukan dirinya secara naluriah mencoba memperbaiki `kerning` yang buruk pada tanda jalan atau memberikan `hover effect` halus pada gagang pintu umum.

Laras tetap sinis seperti biasa, tetapi dia menyimpan botol semprotan air mawar kecil di mejanya, "untuk keadaan darurat estetika," katanya. Dia juga berhasil mendapatkan tutup botol soda jeruk nipis edisi terbatas dari air mancur Tuan Purnomo untuk koleksinya.

Kehidupan kembali ke semacam normalitas yang aneh. Setidaknya, sampai BHEDF meminta Wijdan untuk mencoba menerapkan `dark mode` pada seluruh gedung balai kota. Tapi itu, tentu saja, cerita untuk hari lain. Dan mungkin melibatkan lebih banyak keringat.

---
**Illustration:** "An eccentric man in a bright purple silk robe with pineapple patterns (Tuan Purnomo) laughs maniacally amidst chaos in a futuristic glass house. A panicked web developer (Wijdan) is drenched, sweating visibly glowing CSS code snippets (`color: red;`, `font-size: 120%;`, `border: 1px solid blue;`). A rainbow-colored metal flamingo statue stands nearby. A fluffy white Persian cat chases a glowing blue trail behind it. Giant colorful soap bubbles float from a soda fountain. Another man in a stiff grey suit (Inspektur Guntur) hesitantly sprays rose water from an atomizer bottle. A cynical woman (Laras) facepalms in the background. The style should be humorous, chaotic, slightly surreal, reminiscent of quirky sci-fi illustrations."