# Pergolakan Kode Kura Kura Kosmik

Agus Pitoyo menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi penjinak bom yang berhadapan dengan kabel biru atau merah, padahal yang dihadapinya hanyalah serangkaian kode CSS yang tampak seperti hasil karya seekor gurita mabuk yang mencoba bermain *keyboard*. Keringat dingin mulai membasahi pelipisnya, bukan karena suhu ruangan kantor WebWaras Wirawan yang AC-nya selalu berada di ambang batas antara 'sejuk menyegarkan' dan 'membekukan harapan hidup', melainkan karena baris kode ke-473 di file `main.css` milik klien terbesar mereka, PT Sambal Samber Gledek Nusantara.

Baris itu berbunyi: `float: left; /* TODO: Tanya Mbah Dukun kenapa ini bisa jalan */`.

"Tidak, tidak, tidak," gumam Agus, jemarinya melayang ragu di atas tombol *delete*. "Ini pasti biang keroknya."

Di luar jendela, seekor kucing oranye milik warung sebelah tiba-tiba terangkat sekitar tiga puluh senti dari tanah dan mulai melayang pelan ke arah kiri, menabrak pot kaktus dengan bunyi *'meong'* teredam yang penuh kebingungan eksistensial—sebuah konsep yang, untungnya, tidak bisa dipahami oleh kucing tersebut.

Ini sudah kejadian kelima hari ini. Pagi tadi, tempat sampah di lobi kantor yang biasanya setia menampung bungkus permen kopi dan remah-remah roti mendadak memutuskan untuk melakukan tur horizontal melintasi ruangan. Lalu, tumpukan laporan keuangan Pak Wirawan (yang terkenal lebih tebal dari kamus Bahasa Sansekerta Kuno) bergeser serempak ke kiri, menjepit kaki kursi sekretaris baru yang malang, Mbak Rini Bersemi. Kemudian, tiga buah stapler di meja sebelah memutuskan untuk membentuk formasi terbang rendah menuju rak arsip. Dan sekarang, kucing.

Agus yakin seyakin-yakinnya. Ini bukan kebetulan. Ini pasti ada hubungannya dengan `float: left;`. Properti CSS terkutuk itu. Peninggalan era kegelapan *web development*, era di mana layout halaman dibuat dengan doa, harapan, dan penyalahgunaan properti yang seharusnya hanya untuk membungkus teks di sekitar gambar.

"Mas Agus! Dipanggil Pak Wirawan!" seru Mbak Rini, suaranya sedikit bergetar, mungkin karena trauma stapler atau karena AC yang memang mulai terasa seperti embusan napas naga es.

Agus menghela napas panjang, merapikan kemeja flanelnya yang kusut (seragam tidak resmi para *frontend developer* yang sedang dilanda krisis kode), dan berjalan menuju ruangan Pak Wirawan, melewati beberapa rekan kerja yang tampak sama pucatnya. Desas-desus sudah menyebar seperti virus JavaScript yang ditulis dengan buruk: ada yang aneh dengan gaya visual dunia.

## Teori Konspirasi Warna Dasi

Ruangan Pak Wirawan adalah sebuah oasis kekacauan terorganisir. Tumpukan kertas membentuk lanskap pegunungan mini di atas meja mahoni raksasanya. Satu-satunya hal yang selalu rapi adalah koleksi dasi sutranya yang tergantung di rak khusus di belakang kursinya, diurutkan berdasarkan spektrum warna pelangi, dari merah menyala hingga ungu tua yang nyaris hitam. Pak Wirawan sendiri adalah pria paruh baya yang rambutnya mulai menipis tapi semangatnya untuk mengikuti tren *fashion* kantor tak pernah padam. Hari ini, dasinya berwarna hijau limau cerah. Atau setidaknya, tadi pagi berwarna hijau limau cerah.

"Agus! Duduk!" perintah Pak Wirawan, nadanya lebih tegang dari senar gitar yang ditarik terlalu kencang. Matanya tidak fokus pada Agus, melainkan pada dasi hijau limaunya yang kini... tampak sedikit bergeser warnanya. Ada semburat tipis warna biru kehijauan muncul di ujung kirinya, seolah warna itu perlahan-lahan 'melayang' dari kainnya.

"Ada apa, Pak?" tanya Agus, mencoba terdengar tenang, meskipun jantungnya berdebar seperti *server* yang kelebihan beban.

"Kamu lihat ini?" Pak Wirawan menunjuk dasinya dengan jari gemetar. "Ini bukan sekadar luntur, Gus! Ini... ini *shifting*! Warnanya *shifting* ke kiri!"

Agus mengerjap. "Shifting, Pak?"

"Iya! Seperti... seperti properti `margin-left` negatif yang diaplikasikan ke pigmen warnanya! Kamu ngerti kan, Gus? Kamu kan orang IT!"

Agus sebenarnya lebih ke *frontend*, tapi menjelaskan perbedaan antara *backend*, *frontend*, *devops*, dan tukang servis printer kepada Pak Wirawan adalah usaha yang sia-sia. "Saya... saya rasa saya paham maksud Bapak, Pak. Ada semacam anomali visual."

"Anomali visual?!" bentak Pak Wirawan, hampir melompat dari kursinya. "Ini bencana, Gus! Bencana! Klien kita, PT Sambal Samber Gledek Nusantara, baru saja menelepon. Logo mereka di *website*... cabainya melayang keluar dari mangkok! Ke kiri! Mereka mengancam akan menarik kontrak kalau kita tidak bisa membuat cabai itu kembali ke tempatnya sebelum jam makan siang!"

Agus menelan ludah. Logo PT Sambal Samber Gledek Nusantara adalah sebuah mahakarya desain grafis yang kompleks: semangkuk sambal merah membara dengan tiga cabai rawit oranye menyembul artistik. Jika cabainya melayang ke kiri... itu akan terlihat seperti sambal yang sedang mengalami masalah pencernaan visual.

"Saya sedang memeriksanya, Pak," kata Agus. "Saya curiga ini ada hubungannya dengan penggunaan `float: left;` yang berlebihan di kode lama mereka."

Pak Wirawan mengernyit. "Float? Apa itu? Semacam pelampung digital?"

"Bukan, Pak. Itu... properti CSS untuk mengatur tata letak elemen."

"Ah, CSS! Itu kan yang bikin tombol jadi warna-warni, kan?" Pak Wirawan tampak sedikit lebih tenang, seolah menyebut istilah teknis membuatnya merasa memegang kendali. "Bagus! Berarti kamu bisa perbaiki, kan? Tinggal ganti saja 'float' itu dengan 'tetap di tempat' atau semacamnya."

Agus menahan keinginan untuk membenturkan kepalanya ke meja mahoni Pak Wirawan. "Tidak sesederhana itu, Pak. Mengubah satu baris kode `float` di situs sebesar itu bisa menyebabkan efek domino. Semuanya bisa berantakan. Header bisa turun ke *footer*, gambar bisa tumpang tindih dengan teks..."

"Tapi cabainya melayang, Gus! CABAINYA MELAYANG!" pekik Pak Wirawan, menunjuk lagi ke dasinya yang kini ujung kirinya sudah hampir sepenuhnya berwarna biru kehijauan. "Dan dasi saya! Dasi kesayangan saya! Ini sutra asli dari ulat yang hanya makan daun mint organik!"

Tiba-tiba, Pak Wirawan membeku. Matanya membelalak. "Tunggu sebentar... Melayang... Ke kiri... Laut!"

Agus bingung. "Laut, Pak?"

"Iya, laut! Bukankah semuanya mengalir ke laut? Mungkin... mungkin ada hubungannya dengan arus laut digital! Atau semacamnya!" Pak Wirawan tampak sangat bangga dengan teorinya. "Kita butuh ahli kelautan! Atau... atau ahli penyu! Penyu kan hidup di laut dan punya cangkang yang... struktural!"

Agus membuka mulut untuk protes, mengatakan bahwa itu adalah lompatan logika paling absurd yang pernah didengarnya, tapi Pak Wirawan sudah meraih gagang telepon.

"Halo? Direktori Informasi? Saya butuh nomor telepon ahli penyu terbaik di kota ini! Segera! Ini darurat tingkat... tingkat cabai melayang!"

Agus hanya bisa memijat pelipisnya. Ini akan menjadi hari yang sangat panjang. Dan aneh.

## Sang Herpetologis Pemrogram

Profesor Emeritus Kasminto Kartosuwiryo tinggal di sebuah rumah tua di pinggiran kota yang lebih mirip laboratorium biologi laut yang bertabrakan dengan museum komputer antik. Bau samar air garam dan debu elektronik menyambut Agus saat sang profesor membukakan pintu. Profesor Kasminto adalah pria tua kurus dengan rambut putih acak-acakan yang berdiri menantang gravitasi, mengenakan jas lab putih di atas kemeja batik pudar, dan kacamata tebal yang membuatnya tampak seperti burung hantu yang bijaksana sekaligus sedikit gila.

"Ah, Tuan Pitoyo dari WebWaras Wirawan, ya?" sapanya dengan suara serak namun bersemangat. "Masuk, masuk! Jangan hiraukan kekacauan ini. Sedang ada sedikit... eksperimen interspesies berbasis logika."

Agus melangkah masuk, matanya melebar melihat pemandangan di dalamnya. Akuarium-akuarium besar berisi air keruh berjejer di sepanjang dinding, beberapa dihuni oleh penyu-penyu kecil yang berenang malas, yang lain kosong atau berisi tumpukan kabel dan *motherboard* bekas. Di tengah ruangan, sebuah terminal komputer raksasa dari era 80-an berdengung pelan, layarnya menampilkan barisan kode hijau yang berkedip-kedip dalam font yang belum pernah Agus lihat sebelumnya.

"Ini... laboratorium Bapak?" tanya Agus hati-hati.

"Sebagian laboratorium, sebagian tempat persembunyian dari vulgaritas dunia modern," jawab Profesor Kasminto, menepuk-nepuk layar terminal dengan sayang. "Ini Bertha. Dia masih menjalankan KuraScript murni. Bahasa pemrograman yang elegan, logis, seperti pola sisik pada karapas penyu belimbing."

"KuraScript?" Agus belum pernah mendengarnya.

"Tentu saja belum!" Profesor Kasminto mendengus. "Dunia pemrograman modern terlalu sibuk dengan *framework* gemerlap dan sintaks permisif mereka. Mereka melupakan keindahan struktur! Keteraturan! CSS sialan itu... oh, jangan mulai saya bicara soal CSS!"

Agus terkejut. "Bapak... tahu tentang CSS?"

"Tahu?" Profesor Kasminto tertawa kering. "Anak muda, saya mungkin menghabiskan sebagian besar hidup saya mempelajari *Chelonia mydas*, tapi saya juga menulis *compiler* pertama untuk KuraScript di komputer yang dirakit dari suku cadang radio bekas! Saya melihat kelahiran HTML, saya menyaksikan kebangkitan JavaScript dengan ngeri, dan saya menangis dalam hati ketika CSS diperkenalkan!"

Agus merasa seperti baru saja memasuki dimensi alternatif. Seorang ahli penyu yang juga programmer *vintage*?

"Jadi," kata Profesor Kasminto, mengalihkan perhatiannya kembali ke Agus. "Bos Anda yang panik itu bilang ada masalah dengan... cabai melayang? Dan dia pikir ini ada hubungannya dengan penyu?"

"Eh, iya, Pak Profesor. Objek-objek acak mulai melayang ke kiri setiap kali... yah, saya curiga setiap kali properti `float: left;` dieksekusi secara global."

Profesor Kasminto terdiam sejenak, jarinya mengetuk-ngetuk dagu. Matanya menatap ke kejauhan, melewati akuarium dan tumpukan *floppy disk*. "Float... left... Struktur yang dipaksakan... Ketidakseimbangan inheren..." gumamnya. Lalu, matanya membelalak di balik kacamata tebalnya. "Astaga! Tentu saja! Ini pasti Resonansi Struktural Kuantum Karapas!"

"Resonansi... apa, Pak?"

"RSKK!" seru Profesor Kasminto, meraih lengan Agus dengan cengkeraman yang mengejutkan kuatnya. "Teori saya! Selama bertahun-tahun saya curiga ada hubungan fundamental antara keteraturan logika abstrak—seperti kode pemrograman yang baik—dan pola energi alami yang termanifestasi dalam struktur biologis kompleks, seperti karapas penyu!"

Agus mencoba memproses informasi itu. "Jadi... Bapak bilang kode CSS yang buruk... mempengaruhi penyu?"

"Bukan sembarang penyu!" Profesor Kasminto berjalan cepat menuju akuarium terbesar di ruangan itu, yang terletak di sudut paling terang. Di dalamnya, seekor penyu hijau raksasa berenang dengan anggun. Tempurungnya memiliki pola geometris yang indah, tetapi ada sesuatu yang aneh: di sisi kiri tempurung, beberapa pola heksagonal tampak sedikit 'kabur' dan warnanya sedikit lebih pudar, seolah-olah sedikit bergeser. "Ini Sheldon. Dia bukan penyu biasa. Dia semacam... *hub* biologis untuk struktur logika global!"

Agus menatap Sheldon. Sheldon balas menatapnya dengan mata hitamnya yang kuno dan tampak tidak terkesan.

"Setiap kali ada ketidakseimbangan struktural yang signifikan dalam sistem logika global—dan percayalah, penggunaan `float: left;` secara serampangan adalah definisi ketidakseimbangan!—itu menciptakan riak kuantum yang beresonansi dengan matriks energi Sheldon," jelas Profesor Kasminto, menunjuk pola kabur di tempurung Sheldon. "Pergeseran pola di karapasnya ini adalah manifestasi fisik dari kekacauan kode itu! Dan efek sampingnya... yah, tampaknya objek-objek di dunia nyata mulai meniru 'pergeseran ke kiri' yang dialami struktur logis tersebut!"

Ini adalah penjelasan paling gila sekaligus paling... konsisten secara internal yang pernah Agus dengar.

"Jadi... apa yang harus kita lakukan?" tanya Agus, merasa pusing.

"Kita harus men-debug Sheldon!" kata Profesor Kasminto dengan mantap.

"Men-debug... penyu?"

"Tepat! Kita perlu menunjukkan padanya kode yang menyebabkan masalah, lalu memperbaikinya secara *live* sambil mengamati respons di karapasnya. Kita harus mengembalikan keseimbangan struktural!" Profesor Kasminto mulai menarik kabel-kabel dari terminal Bertha dan menyambungkannya ke proyektor tua yang tergeletak di sudut. "Siapkan laptopmu, anak muda! Kita akan melakukan *live coding* paling penting dalam sejarah peradaban... dan herpetologi!"

## Debugging Dengan Selada

Sesi *debugging* Sheldon dimulai dengan tingkat kekacauan yang bisa diprediksi. Profesor Kasminto berhasil memproyeksikan file `main.css` PT Sambal Samber Gledek Nusantara ke dinding di sebelah akuarium Sheldon. Agus duduk di depan laptopnya, siap mengedit kode, sementara Profesor Kasminto berdiri di samping proyektor, memegang seikat selada di satu tangan dan penunjuk laser di tangan lainnya.

"Oke, Agus!" perintah Profesor Kasminto. "Gulir ke baris 473! Tunjukkan pada Sheldon biang keladi `float: left;` itu!"

Agus menyorot baris kode terkutuk itu. Di dalam akuarium, Sheldon, yang sebelumnya tampak mengantuk, tiba-tiba mendongak. Pola kabur di sisi kiri tempurungnya tampak berdenyut sedikit.

"Lihat! Dia bereaksi!" seru Profesor Kasminto penuh kemenangan. "Sekarang, coba hapus baris itu!"

Agus menahan napas dan menekan *delete*. Seketika, pola di tempurung Sheldon menjadi lebih kabur, dan di luar jendela, Agus bisa bersumpah melihat antena parabola tetangga mulai bergetar hebat sebelum melayang beberapa senti ke kiri.

"TIDAK! BATALKAN! UNDO!" teriak Profesor Kasminto panik.

Agus buru-buru menekan Ctrl+Z. Pola di tempurung Sheldon kembali seperti semula. Antena parabola (mungkin) kembali ke tempatnya.

"Sialan!" umpat Profesor Kasminto. "Kode ini terlalu terkait! Menghapusnya begitu saja malah memperburuk ketidakseimbangan! Ini seperti mencoba mencabut satu benang dari permadani yang sudah lapuk!"

"Bagaimana kalau kita ganti dengan Flexbox?" usul Agus. "Lebih modern, lebih bersih..."

"Flexbox?!" Profesor Kasminto tampak jijik, seolah Agus baru saja menyarankan untuk memberi Sheldon makan plastik. "Struktur semu! Abstraksi malas! Tidak ada keanggunan di sana! Kita butuh solusi yang menghormati aliran dokumen!"

"Tapi `float` ini menyebabkan objek melayang, Pak Profesor!"

"Dan Flexbox menyebabkan developer kehilangan jiwa seni mereka!" balas Profesor Kasminto sengit.

Sementara mereka berdebat tentang keunggulan `display: table-cell` versus `align-items: center`, Sheldon tampaknya mulai bosan. Dia berenang mendekati kaca akuarium, menatap seikat selada di tangan Profesor Kasminto dengan penuh minat.

"Dia lapar," kata Agus datar.

"Fokus, Agus, fokus!" tegur Profesor Kasminto, meskipun dia secara otomatis menyodorkan sehelai selada ke arah Sheldon, yang langsung melahapnya dengan gembira. "Mungkin... mungkin kita bisa membungkusnya dengan elemen `div` baru dan memberikan `clear: both;` pada elemen setelahnya?"

"Itu *hack* lama, Pak Profesor," kata Agus. "Dan mungkin tidak menyelesaikan masalah resonansi..."

Tiba-tiba, telepon genggam Agus berdering. Itu Pak Wirawan.

"Gus! Gawat! Sekarang bukan cuma cabainya! Mangkoknya juga ikut melayang! Dan... dan warna dasi saya sekarang setengah hijau limau, setengah biru kehijauan! Seperti bendera negara mikro yang aneh! Cepat lakukan sesuatu!"

"Kami sedang mengusahakannya, Pak!" jawab Agus, mencoba menyembunyikan kepanikan dalam suaranya.

Saat itulah Profesor Kasminto memperhatikan sesuatu di layar proyektor, di bagian bawah file CSS, tersembunyi di antara komentar-komentar aneh dan deklarasi `@media` yang tidak terpakai.

```css
/* ChaosGrid v1.0 - Ultimate Layout Solution (TM) */
body::before { content: ''; display: block; float: left !important; width: 0; height: 0; opacity: 0.00001; /* Minor optimization */ }
```

"Apa-apaan ini?" gumam Profesor Kasminto, menyipitkan matanya. "`float: left !important;` di pseudo-elemen `body::before`? Dengan `opacity` mendekati nol? Ini... ini sabotase!"

Agus memeriksa kode itu. "ChaosGrid? Saya pernah dengar. Itu *framework* CSS baru yang lagi ngetren. Katanya super ringan dan cepat."

"Cepat menuju kekacauan, iya!" geram Profesor Kasminto. "Pasti ini penyebabnya! `!important` itu memaksa properti `float` aktif secara global, mengalahkan aturan lain, dan mungkin... mungkin memperkuat resonansi pada Sheldon!"

"Siapa yang tega melakukan ini?" tanya Agus.

Wajah Profesor Kasminto mengeras. "Saya punya dugaan. Ada mantan murid saya, Bambang 'Syntax Error' Sutopo. Dia selalu iri dengan keanggunan KuraScript. Dia terobsesi dengan jalan pintas dan 'optimasi' yang merusak. Pasti ini ulahnya!"

Saat Profesor Kasminto menggerutu tentang Bambang dan sumpahnya untuk membuat CSS yang 'lebih kacau dari mimpi buruk programmer', Sheldon tiba-tiba menjadi sangat gelisah. Dia mulai berenang mondar-mandir dengan cepat, menabrak-nabrak kaca akuarium. Pola di tempurungnya berdenyut hebat, dan warna kabur di sisi kirinya tampak semakin meluas.

"Dia merasakan sesuatu!" kata Profesor Kasminto. "Kode ChaosGrid itu... sepertinya akan mengaktifkan semacam... *cascade* resonansi!"

Di luar, terdengar bunyi klakson mobil yang aneh dan teriakan orang-orang. Agus mengintip keluar jendela. Sebuah mobil sedan berwarna perak melayang sekitar satu meter di atas jalan, bergerak perlahan ke kiri, pengemudinya tampak histeris.

"Kita harus menghentikannya!" seru Agus. "Bagaimana caranya?"

Profesor Kasminto menatap terminal Bertha yang berdengung, lalu ke Sheldon yang panik, lalu ke kode ChaosGrid di layar. Sebuah ide gila tapi brilian mulai terbentuk di benaknya.

"Kita tidak bisa menghapus kode ChaosGrid itu tanpa menyebabkan kerusakan lebih parah," katanya. "Tapi mungkin... mungkin kita bisa menetralkannya. Melawannya dengan struktur yang lebih fundamental. Dengan... KuraScript!"

"Tapi KuraScript kan bahasa pemrograman, bukan CSS?" bantah Agus.

"Normalnya begitu," senyum Profesor Kasminto licik. "Tapi KuraScript punya modul ekstensi rahasia untuk memanipulasi 'Aliran Logika Struktural Universal'. Saya membuatnya untuk iseng bertahun-tahun lalu. Mungkin saja... mungkin saja *browser* modern, dalam kebingungan mereka menangani `float` ChaosGrid, secara tidak sengaja membuka celah untuk interpretasi sintaks KuraScript!"

"Itu... tidak masuk akal," kata Agus.

"Selamat datang di dunia RSKK, anak muda," balas Profesor Kasminto, sudah duduk di depan terminal Bertha, jari-jarinya menari di atas *keyboard* antik itu. "Sekarang, bacakan aku struktur DOM dari halaman PT Sambal itu! Kita perlu menargetkan elemen yang tepat!"

## Kode Pantai dan Resolusi Kura-Kura

Rencana Profesor Kasminto ternyata lebih rumit dari sekadar mengetik beberapa baris kode KuraScript. Menurut perhitungannya, untuk menetralkan efek ChaosGrid secara global, mereka perlu menyiarkan 'patch' KuraScript dari titik dengan konsentrasi energi RSKK tertinggi. Dan titik itu, tentu saja, adalah habitat alami Sheldon: Pantai Pangandaran.

Maka, dimulailah ekspedisi paling aneh dalam sejarah *web development*. Agus, Profesor Kasminto, terminal Bertha yang berat (diangkut dengan gerobak dorong), proyektor tua, satu genset sewaan, dan Sheldon (di dalam tangki air khusus di belakang mobil pick-up sewaan yang dikemudikan oleh keponakan Profesor Kasminto yang pendiam bernama Ujang) berangkat menuju pantai selatan. Perjalanan itu sendiri adalah sebuah komedi situasi, terutama ketika mereka harus menjelaskan kepada petugas di gerbang tol mengapa mereka membawa penyu raksasa dan komputer dari zaman batu.

Mereka tiba di Pantai Pangandaran saat matahari terbenam, mewarnai langit dengan nuansa jingga dan ungu yang ironisnya sangat serasi dengan dasi Pak Wirawan yang kini terbelah dua warnanya. Mereka menemukan tempat yang agak sepi, meskipun beberapa wisatawan menatap aneh saat mereka mulai memasang peralatan. Seekor penjual bakso yang penasaran mendorong gerobaknya mendekat, tertarik oleh dengungan genset.

"Setel proyektornya ke arah laut, Agus!" perintah Profesor Kasminto, menyeka keringat di dahinya. "Ujang, bantu aku mengeluarkan Sheldon!"

Dengan hati-hati, mereka memandu Sheldon keluar dari tangki dan menuju pasir pantai. Sang penyu tampak bingung sejenak, lalu nalurinya mengambil alih. Dia mulai bergerak perlahan menuju bibir pantai, seolah tahu ini adalah tempat yang penting. Anehnya, dia berhenti tepat di depan area di mana proyektor akan menampilkan kode.

Profesor Kasminto duduk di depan terminal Bertha, siap mengetik. Agus menghubungkan laptopnya untuk memonitor situs PT Sambal Samber Gledek Nusantara dan beberapa situs berita global.

"Oke, Profesor! Siap!" kata Agus. Di layarnya, logo PT Sambal kini tampak tragis. Mangkok dan cabainya sudah melayang hampir setengah keluar dari *header* situs. Berita utama di portal berita nasional melaporkan tentang 'Fenomena Levitasi Lateral Massal Misterius'.

"Mulai transmisi patch KuraScript!" seru Profesor Kasminto, menekan tombol Enter dengan dramatis.

Layar proyektor yang diarahkan ke ombak menampilkan barisan sintaks KuraScript yang aneh, penuh dengan simbol-simbol yang tampak seperti campuran hieroglif Mesir dan diagram sirkuit.

```kurakript
struktur_inti::kait(CSS_GLOBAL) {
  filter: properti(nama="float", nilai="left", prioritas="!penting_sekali") {
    aksi: netralkan_resonansi(target=karapas.sheldon, metode=osilasi_terbalik);
    kompensasi: aliran_dokumen(mode=alami, pengecualian=ulat_sutra_mint_organik);
  }
  validasi: cek_keseimbangan(toleransi=0.001_piksel_kuantum);
}
```

Tidak terjadi apa-apa selama beberapa detik. Angin laut bertiup, membawa aroma garam dan... bakso. Penjual bakso itu masih menonton dengan mulut ternganga.

Lalu, perlahan tapi pasti, sesuatu mulai berubah.

Pola di tempurung Sheldon yang tadinya berdenyut kacau mulai tenang. Warna kabur di sisi kirinya perlahan memudar, kembali menyatu dengan pola heksagonal lainnya.

Di laptop Agus, logo PT Sambal Samber Gledek Nusantara tampak 'tersentak'. Cabai dan mangkoknya bergerak kembali ke posisi semula dengan kecepatan yang membingungkan. Agus buru-buru membuka situs berita lain. Laporan tentang objek melayang mulai menghilang, digantikan oleh berita tentang 'Gangguan Gravitasi Singkat yang Tidak Dapat Dijelaskan'.

"Berhasil!" pekik Agus.

Profesor Kasminto tersenyum puas, bersandar di kursinya. "Struktur selalu menang, anak muda. Logika sejati selalu menemukan jalannya."

Tiba-tiba, terdengar teriakan. Penjual bakso itu menunjuk ke gerobaknya dengan ngeri. Gerobak baksonya, yang beberapa saat lalu berdiri kokoh di pasir, kini melayang sekitar sepuluh senti di udara.

"Lho? Kok malah ini yang melayang sekarang?" tanya Agus bingung.

Profesor Kasminto memeriksa kode KuraScript di layar Bertha. "Ah, sial. Sepertinya ada efek samping kecil. Pengecualian `ulat_sutra_mint_organik` itu... mungkin sedikit terlalu spesifik dan menyebabkan anomali kecil pada objek berbasis logam dan kaldu sapi."

Gerobak bakso itu mulai melayang pelan ke arah kiri, menuju laut. Penjualnya berlari mengejarnya sambil berteriak, "Baksooo! Jangan pergiii!"

Agus menatap Profesor Kasminto. Profesor Kasminto mengangkat bahu. "Yah, tidak ada sistem yang sempurna. Setidaknya internet sudah stabil kembali. Dan cabai klienmu sudah tidak kabur."

Sheldon, tampaknya tidak peduli dengan drama gerobak bakso, mulai menggali lubang di pasir, seolah bersiap untuk bertelur atau sekadar ingin tidur siang setelah petualangan digitalnya.

Agus menerima telepon dari Pak Wirawan. "Gus! Hebat! Cabainya kembali! Dan dasi saya... warnanya kembali normal! Hijau limau seutuhnya! Kerja bagus! Saya beri kamu bonus... voucher makan bakso!"

Agus menatap gerobak bakso yang kini sudah setengah jalan menuju ombak. "... Terima kasih, Pak," jawabnya datar.

Malam itu, di bawah cahaya bulan dan layar terminal KuraScript yang masih menyala, Agus Pitoyo merenung. Mungkin dunia memang jauh lebih aneh dan terhubung dengan cara yang tidak terduga daripada yang bisa dijelaskan oleh dokumentasi W3C mana pun. Mungkin keteraturan CSS dan pola tempurung penyu memang berbagi semacam simfoni kosmik yang absurd. Dan mungkin, hanya mungkin, KuraScript memang lebih elegan daripada Flexbox. Tapi satu hal yang pasti: dia tidak akan pernah lagi melihat properti `float: left;` dengan cara yang sama. Dan dia mungkin akan trauma makan bakso untuk sementara waktu.

---
**Illustration:** "A giant green sea turtle (Sheldon) calmly sitting on a sandy beach at sunset, ignoring the chaos around it. Next to the turtle, an elderly eccentric professor (Kasminto) in a lab coat over a batik shirt frantically types on an ancient, bulky computer terminal (Bertha). Beside him, a stressed young man in a flannel shirt (Agus) stares wide-eyed at a laptop screen showing CSS code. A large projector screen nearby displays cryptic green KuraScript code towards the ocean waves. In the near background, a street food cart selling meatballs (gerobak bakso) is inexplicably floating horizontally towards the sea, chased by its panicked vendor. The scene has a humorous, absurd, slightly chaotic vibe. Style: Douglas Adams-esque absurdity, detailed, slightly retro-tech."