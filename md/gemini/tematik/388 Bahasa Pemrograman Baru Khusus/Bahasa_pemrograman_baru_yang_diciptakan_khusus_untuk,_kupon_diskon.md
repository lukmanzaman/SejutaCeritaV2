# Kode Merah di Lorong Promo

## Prolog: Sebuah Tugas yang Tampak Sederhana (Namun Tidak Pernah Sesederhana Itu)

Raditya Pringgodigdo menatap layar monitornya dengan ekspresi yang merupakan campuran antara kebingungan seorang filsuf yang baru saja disuguhi teka-teki silang dalam bahasa Klingon, dan keputusasaan seorang koki yang menyadari resep supnya secara tidak sengaja meminta satu sendok makan dinamit. Di hadapannya terpampang baris-baris kode yang tampak seperti hasil perselingkuhan antara hieroglif Mesir kuno dan notasi musik avant-garde. Ini adalah DiskonSyntax, bahasa pemrograman legendaris (atau lebih tepatnya, terkenal buruk) yang menjadi tulang punggung (atau mungkin lebih mirip usus buntu yang meradang) sistem manajemen kupon diskon di Semesta Mart, jaringan supermarket raksasa tempat Raditya baru saja memulai karirnya sebagai Junior Software Engineer.

Tugasnya terdengar menipu sederhana: perbaiki bug kecil. Sebuah bug yang, menurut memo singkat dari Ibu Nirmala Sutjipto, Kepala Departemen Pemasaran yang energinya bisa menyalakan kota kecil selama seminggu (dengan asumsi kota itu hanya butuh kerlap-kerlip sporadis dan banyak teriakan motivasi), menyebabkan beberapa kupon "sedikit" salah sasaran. "Sedikit" dalam kamus Ibu Nirmala, Raditya curiga, bisa berarti apa saja dari diskon 5% ekstra untuk pembelian tisu toilet hingga, katakanlah, penawaran beli-satu-gratis-satu untuk helikopter pribadi jika Anda membeli tiga bungkus permen karet mint.

"Hanya perlu penyesuaian kecil pada logika if-else di modul validasiKuponGandaNonSekuensial, Raditya," suara Ibu Nirmala bergema di kepalanya, nadanya ceria namun mengancam, seperti instruktur aerobik yang memegang granat. "Pastikan parameter nilaiMinimumPembelianDenganMempertimbangkanFaseBulanPurnama berfungsi optimal. Tim legal sedikit khawatir setelah insiden yoghurt minggu lalu."

Raditya menelan ludah. Insiden yoghurt. Ia hanya mendengar desas-desusnya: seorang pelanggan berhasil mendapatkan pasokan yoghurt gratis seumur hidup hanya dengan membeli sebungkus korek api, semua berkat interpretasi DiskonSyntax yang terlalu literal terhadap frasa "pelanggan setia selamanya".

Dia menggulir layar, mencoba memahami sintaksnya. Operator logika standar seperti && dan || tampaknya digantikan oleh emoji. Sebuah emoji mengangkat bahu (🤷) tampaknya berarti "atau mungkin", sementara emoji wajah berpikir (🤔) jelas merupakan operator kondisional yang lebih kompleks, mungkin melibatkan probabilitas kuantum atau preferensi pribadi prosesor terhadap merek kopi tertentu. Ada juga fungsi bernama hitungPotonganHargaDenganSedikitKeberuntungan() yang tampaknya tidak menerima argumen apa pun tetapi memiliki komentar samar: // Jangan tanya. Percayalah saja.

Di sudut dokumentasi yang ditulis dengan buruk (lebih mirip kumpulan teka-teki silogisme yang ditulis oleh seseorang yang sedang demam tinggi), Raditya menemukan sebuah catatan kaki yang ganjil: "PERINGATAN: Fungsi Stabilisasi Kopi Internal (FSKI) belum sepenuhnya diuji. Penggunaan di luar jam minum kopi standar (09:00-11:00 dan 14:00-16:00 WIB) dapat menyebabkan ketidakstabilan harga produk susu secara acak."

Raditya menghela napas panjang. Ini akan menjadi hari yang sangat, sangat panjang. Dia bahkan belum menyentuh teko kopi otomatis yang dimodifikasi secara aneh yang duduk dengan angkuh di sudut ruang server lantai bawah, terhubung ke rak utama dengan kabel USB berwarna pelangi yang tampak tidak pada tempatnya. Itu pasti tidak ada hubungannya dengan apa pun, pikirnya naif. Itu hanyalah teko kopi.

## Kekacauan Kecil di Lorong Sereal dan Kepanikan Korporat

Beberapa jam kemudian, setelah berjuang memahami perbedaan semantik antara emoji tersenyum (😊) dan emoji tersenyum dengan mata berbinar (🤩) dalam konteks validasi tanggal kedaluwarsa kupon, Raditya merasa telah membuat sedikit kemajuan. Dia berhasil mengisolasi bagian kode yang tampaknya bertanggung jawab atas insiden yoghurt dan mengganti operator emoji tanda tanya terbalik (¿) dengan emoji mengangkat alis (🤨), berharap itu akan memperketat logika validasi.

Dia menekan 'Compile'. Layar berkedip hijau. Sukses! Atau setidaknya, tidak ada pesan error eksplisit yang melibatkan ancaman fisik terhadap keluarganya, yang merupakan pertanda baik dalam dunia DiskonSyntax.

Tepat saat Raditya mulai merasa sedikit lega, telepon di mejanya berdering dengan nada dering standar perusahaan yang entah bagaimana selalu terdengar seperti jeritan banshee yang terjepit pintu otomatis. Itu Ibu Nirmala.

"Raditya! Bagus sekali pekerjaanmu!" seru Ibu Nirmala, suaranya terlalu ceria, tanda bahaya berbunyi di kepala Raditya. "Sistem kupon di cabang Semesta Mart Cilandak berjalan... eh... unik sekarang!"

"Unik, Bu?" tanya Raditya hati-hati.

"Ya! Sangat inovatif! Setiap pembelian sereal merek 'Gandum Emas Kebahagiaan' sekarang secara otomatis memberikan diskon 73.4% untuk produk pembersih toilet merek 'Kilau Maksimal Anti Noda Bandel'! Sinergi lintas kategori yang luar biasa! Hanya saja... tim logistik sedikit bingung mengapa permintaan pembersih toilet tiba-tiba melonjak 5000% dan gudang sereal kita hampir kosong."

Raditya merasakan darahnya surut dari wajahnya. 73.4%? Untuk pembersih toilet? Logika apa di balik itu? Dia melirik kodenya lagi. Mungkinkah emoji mengangkat alis (🤨) secara tidak sengaja ditafsirkan oleh sistem sebagai "berikan diskon aneh pada produk kimia rumah tangga jika pelanggan terlihat ragu saat memilih sereal"? Dengan DiskonSyntax, segalanya mungkin.

"Dan itu belum semuanya!" lanjut Ibu Nirmala, tanpa jeda untuk menarik napas. "Di cabang Kelapa Gading, setiap kupon diskon untuk daging sapi impor sekarang malah memberikan poin loyalitas ganda untuk pembelian sayuran hidroponik organik. Para vegetarian sangat senang, tapi divisi daging kita... yah, mari kita sebut mereka sedang 'mengalami restrukturisasi emosional'."

"Saya... saya akan segera memeriksanya, Bu," gagap Raditya.

"Bagus! Teruslah berinovasi, Raditya! Ingat, DiskonSyntax adalah masa depan! Masa depan... yang sedikit membingungkan, tapi tetap masa depan!" Klik. Ibu Nirmala menutup telepon.

Raditya menatap layar dengan putus asa. Ini bukan bug kecil. Ini adalah pemberontakan logika. Sistem kupon Semesta Mart tidak hanya rusak; ia tampaknya telah mengembangkan selera humor yang aneh dan agak jahat. Dia perlu bantuan. Dia perlu menemukan orang yang bertanggung jawab atas kekacauan ini. Dia perlu menemukan pencipta DiskonSyntax.

Sebuah nama muncul dari kedalaman dokumentasi yang keruh dan ingatan samar dari sesi orientasi: Baskoro Wibisono. Seorang programmer legendaris, seorang jenius eksentrik, yang konon pensiun dini untuk mengejar hasratnya pada budidaya bonsai kaktus dan pembuatan puisi haiku tentang algoritma sorting. Menemukannya mungkin akan lebih sulit daripada men-debug kode yang menggunakan emoji sebagai variabel.

## Menelusuri Jejak Sang Maestro Kode yang Absurd

Mencari Baskoro Wibisono terbukti persis seperti yang dibayangkan Raditya: sebuah latihan dalam kesia-siaan yang absurd. Departemen SDM hanya memiliki alamat terakhir yang terdaftar sepuluh tahun lalu dan nomor telepon yang sekarang terhubung ke layanan pesan suara otomatis sebuah pabrik pengolahan limbah di Bekasi. Jejak digitalnya nyaris tidak ada, kecuali beberapa komentar samar di forum online tentang "keunggulan filosofis penggunaan titik koma sebagai penanda akhir pemikiran, bukan hanya akhir baris kode" dan sebuah blog usang bernama "Meditasi Biner Baskoro" yang postingan terakhirnya adalah resep sambal terasi yang sangat detail dengan instruksi kompilasi opsional.

Putus asa, Raditya mencoba pendekatan yang tidak konvensional. Dia ingat catatan kaki aneh tentang "Fungsi Stabilisasi Kopi Internal". Mungkinkah ada petunjuk di sana? Dia memberanikan diri turun ke ruang server yang dingin dan berdengung. Di sana, di sudut, teko kopi otomatis yang dimodifikasi itu masih duduk dengan tenang, kabel pelangi terhubung ke server utama. Di sampingnya ada secarik kertas post-it yang sudah agak kuning, tertulis dengan tulisan tangan yang rapi namun sedikit miring:

Untuk Debugging Darurat Kopi:  
1\. Pastikan biji kopi berasal dari lereng Gunung Kerinci (fase bulan baru).  
2\. Giling dengan kecepatan 7.2 rotasi per detik (toleransi +/- 0.01 rps).  
3\. Suhu air: 93.7°C (Jangan Pernah 94°C! Penting!).  
4\. Tekanan ekstraksi: 9 bar pas.  
5\. Jika sistem crash, tambahkan sejumput kapulaga. Jika masih crash, coba nyanyikan lagu daerah sambil mengaduk berlawanan arah jarum jam.  
-BW

BW. Baskoro Wibisono. Ini dia! Tapi informasi ini lebih membingungkan daripada membantu. Apakah teko kopi ini benar-benar bagian dari sistem? Dan apa hubungannya kapulaga dan lagu daerah dengan stabilitas kode kupon?

Raditya memperhatikan detail lain. Di bawah teko kopi itu ada tatakan gelas yang terbuat dari... papan sirkuit bekas? Dan di atas papan sirkuit itu terukir alamat kecil: "Kompleks Griya Pustaka Algoritma, Blok C#, No. 10."

Griya Pustaka Algoritma? Raditya belum pernah mendengarnya. Pencarian cepat di internet tidak membuahkan hasil. Dia bertanya pada satpam gedung, seorang pria paruh baya bernama Pak Bejo yang tampaknya tahu segalanya tentang gosip kantor tetapi sangat sedikit tentang geografi lokal di luar radius lima kilometer dari gedung Semesta Mart.

"Griya Pustaka Algoritma?" Pak Bejo mengernyitkan dahi. "Oh, tempat aneh di pinggiran kota itu? Yang rumah-rumahnya dinamai pakai bahasa komputer? Dulu ada programmer nyentrik tinggal di sana. Katanya sih, dia pindah ke pedalaman buat jadi pertapa digital atau semacamnya."

"Blok C#, Pak?" tanya Raditya penuh harap.

"Ah, iya. Blok C Sharp. Seberangnya Blok Pascal, dekat tikungan Jalan Loop Tak Terhingga. Hati-hati di sana, Mas. Denger-denger anjing penjaganya galak, namanya 'Buffer Overflow'."

Berbekal informasi yang meragukan ini dan firasat buruk yang semakin kuat, Raditya memesan ojek online, memasukkan alamat yang terdengar seperti lelucon programmer ke dalam aplikasi, dan berharap yang terbaik. Perjalanan itu sendiri adalah sebuah petualangan, membawa mereka melewati jalanan ramai, gang-gang sempit, dan akhirnya ke sebuah kompleks perumahan yang tampak normal dari luar, kecuali papan nama jalannya: Jalan Variabel Global, Jalan Fungsi Rekursif, Bulevar Kompilasi Sukses.

Di Blok C#, No. 10, berdiri sebuah rumah yang tampak biasa saja, kecuali tamannya yang dipenuhi bonsai kaktus dalam berbagai bentuk dan ukuran yang aneh, dan sebuah plakat kecil di pintu bertuliskan: "Maaf, sedang melakukan garbage collection. Kembali lagi nanti (atau tidak)."

Raditya menarik napas dalam-dalam dan menekan bel. Alih-alih suara ding-dong standar, yang terdengar adalah serangkaian bunyi bip dan boop yang familier, diikuti oleh suara robotik datar: "Error 404: Penghuni Tidak Ditemukan. Coba bersihkan cache Anda dan coba lagi."

Raditya menekan bel lagi. Kali ini, suara yang berbeda menjawab, suara manusia yang terdengar agak kesal dan teredam, seolah-olah berasal dari balik tumpukan buku atau di dalam lemari. "Siapa di sana? Apakah Anda membawa kupon diskon untuk pupuk kaktus organik?"

"Eh... nama saya Raditya Pringgodigdo, dari Semesta Mart," jawab Raditya. "Saya perlu bicara dengan Pak Baskoro Wibisono tentang DiskonSyntax."

Hening sejenak. Lalu pintu terbuka sedikit, memperlihatkan seorang pria paruh baya dengan rambut acak-acakan, kacamata tebal yang bertengger di ujung hidungnya, dan jubah mandi sutra bermotif diagram flowchart. Dia memegang gunting bonsai di satu tangan dan secangkir kopi di tangan lainnya.

"DiskonSyntax?" pria itu menghela napas, nadanya seperti seorang seniman besar yang diminta membahas karya masa mudanya yang memalukan. "Ah, ya. Eksperimen kecil saya dalam linguistik komputasi terapan berbasis kafein. Masuklah, anak muda. Tapi jangan sentuh kaktus-kaktus itu. Mereka sedang dalam proses refactoring spiritual."

## Penjelasan yang Lebih Membingungkan dari Sang Pencipta

Rumah Baskoro Wibisono adalah perwujudan fisik dari pikirannya yang kacau namun brilian. Dindingnya dipenuhi papan tulis dengan rumus-rumus matematika yang rumit bercampur resep masakan dan notasi tarian Tango. Buku-buku bertumpuk di mana-mana, mulai dari "Teori String untuk Pemula" hingga "Sejarah Singkat Peniti Jemuran". Dan di tengah ruang tamu, sebuah instalasi seni kinetik yang terbuat dari keyboard bekas dan sendok garpu berputar perlahan, mengeluarkan bunyi denting lembut.

"Jadi," kata Baskoro, setelah menyajikan Raditya secangkir kopi yang rasanya aneh (sedikit pedas, dengan aftertaste kapulaga yang samar), "Semesta Mart masih menggunakan artefak kecil saya itu? Saya pikir mereka sudah beralih ke sesuatu yang lebih... membosankan. Seperti Java atau Python."

"Masih, Pak," kata Raditya. "Dan... ada sedikit masalah. Sistem kuponnya jadi agak... kreatif." Raditya menjelaskan insiden sereal-pembersih toilet dan daging sapi-sayuran hidroponik.

Baskoro mendengarkan dengan saksama, sesekali mengangguk atau menyesap kopinya. "Ah, ya," katanya setelah Raditya selesai. "Itu terdengar seperti efek samping dari Modul Asosiasi Kontekstual Sembarang yang saya tambahkan di versi 2.7b. Saya mencoba membuatnya belajar dari pola pembelian pelanggan untuk menawarkan diskon yang 'mengejutkan dan menyenangkan'. Sepertinya ia menjadi sedikit terlalu antusias."

"Modul Asosiasi Kontekstual Sembarang?" ulang Raditya.

"Tentu saja! Bagaimana lagi Anda bisa menghubungkan pembelian deterjen dengan keinginan tersembunyi pelanggan untuk berlibur ke pantai? Atau menghubungkan diskon popok bayi dengan rekomendasi buku filsafat? Itu semua tentang koneksi tak terduga! Seperti... seperti algoritma kencan buta untuk produk!" Baskoro terkekeh.

"Tapi, Pak," kata Raditya, mencoba menjaga nada suaranya tetap tenang, "itu menyebabkan kekacauan. Diskon 73.4% untuk pembersih toilet?"

"Angka yang spesifik," gumam Baskoro, mengelus janggutnya. "73.4... hmm... itu dekat dengan konstanta Pi pangkat dua dikalikan akar kuadrat dari jumlah rata-rata langkah kaki per hari seorang kasir paruh waktu, dibagi dengan... ah, tidak penting. Mungkin ada sedikit overflow di buffer variabel acaknya. Atau mungkin sistemnya hanya merasa bahwa kebersihan toilet adalah prioritas utama hari itu." Baskoro mengangkat bahu. "Logika DiskonSyntax itu cair, anak muda. Seperti... seperti interpretasi mimpi."

Raditya merasa kepalanya mulai pening. Penjelasan Baskoro sama sekali tidak membantu. Justru sebaliknya, itu membuka lebih banyak pertanyaan. Dia merasa seperti mencoba memahami peta harta karun yang digambar oleh seekor gurita mabuk di atas serbet basah.

"Lalu, bagaimana cara memperbaikinya, Pak?" tanya Raditya. "Ibu Nirmala mulai panik. Dia bilang ini bisa mengancam stabilitas finansial perusahaan."

Baskoro melambaikan tangannya dengan acuh. "Panik itu tidak efisien. Itu hanya meningkatkan entropi sistem. Solusinya sederhana, meskipun mungkin sedikit... tidak ortodoks." Dia menunjuk ke arah teko kopi otomatis yang dimodifikasi di ruang server Semesta Mart (yang entah bagaimana dia tahu detailnya). "Apakah FSKI masih berjalan?"

"FSKI? Fungsi Stabilisasi Kopi Internal?" tanya Raditya, mengingat catatan kaki itu. "Saya rasa begitu. Tekonya masih terhubung."

"Bagus!" seru Baskoro. "Itu adalah jantung dari DiskonSyntax! Bukan server utamanya, tapi teko itu! Saya merancangnya untuk menyuntikkan dosis kafein metaforis (dan kadang-kadang literal) ke dalam inti logika sistem untuk menjaganya tetap 'terjaga' dan 'kreatif'. Masalahnya adalah, seperti halnya programmer, DiskonSyntax bisa menjadi terlalu bersemangat jika terlalu banyak kafein, atau terlalu lamban jika kurang."

"Jadi... masalahnya ada di kopi?" tanya Raditya tak percaya.

"Secara tidak langsung, ya! Keseimbangan kafeinnya mungkin terganggu. Atau mungkin seseorang menggunakan biji kopi yang salah! Apakah Anda memeriksa asal biji kopinya? Lereng Gunung Kerinci, fase bulan baru?"

Raditya menggeleng. "Saya tidak tahu, Pak."

"Ah, amatir!" decak Baskoro. "Itu krusial! Kopi dari daerah lain atau fase bulan yang salah bisa menyebabkan fluktuasi tak terduga dalam interpretasi emoji! Emoji mengangkat bahu bisa tiba-tiba berarti 'diskon 90% untuk semua produk berwarna ungu' jika kopinya berasal dari dataran rendah!"

Raditya memijat pelipisnya. Ini semakin absurd. Seluruh sistem kupon bernilai miliaran rupiah bergantung pada jenis biji kopi dan fase bulan?

"Kita harus kembali ke Semesta Mart," kata Baskoro tiba-tiba, melompat dari kursinya dengan energi yang mengejutkan. "Kita harus memeriksa FSKI. Dan bawa kapulaga. Untuk berjaga-jaga."

## Operasi Penyelamatan Kopi dan Kode

Kembali ke kantor pusat Semesta Mart terasa seperti memasuki zona perang komedi. Telepon berdering tanpa henti. Karyawan berlarian dengan panik membawa tumpukan kertas berisi laporan penjualan yang tidak masuk akal. Di layar monitor besar di lobi, iklan Semesta Mart yang biasanya menampilkan keluarga bahagia tersenyum sambil mendorong troli penuh belanjaan, kini menampilkan pesan error acak dan sesekali gambar kucing yang memakai topi bajak laut.

Ibu Nirmala mencegat mereka di dekat lift, wajahnya pucat pasi, rambutnya yang biasanya tertata rapi kini sedikit mencuat ke segala arah. "Baskoro! Raditya! Syukurlah kalian di sini! Ini bencana! Sistem baru saja mengeluarkan kupon 'Diskon 100% untuk Semua Barang Jika Nama Anda Mengandung Huruf 'Q' dan Anda Memakai Kaus Kaki Berbeda Warna'! Ada antrean orang bernama Qosim dan Quintessa di luar, semuanya memakai kaus kaki belang!"

"Tenang, Nirmala," kata Baskoro dengan nada menenangkan seorang dokter yang akan memberikan berita buruk. "Kami sedang menanganinya. Ini hanya masalah ketidakseimbangan kafein algoritmik."

"Kafein?" ulang Ibu Nirmala, matanya melebar. "Jadi ini semua karena mesin kopi sialan itu?"

Mereka bertiga bergegas menuju ruang server. Suasana di dalam lebih dingin dan lebih berdengung dari sebelumnya. Teko kopi FSKI tampak bergetar sedikit, mengeluarkan suara mendesis pelan. Layar kecil di sampingnya menampilkan grafik aneh yang berfluktuasi liar dan pesan: "Level Kafein Kritis. Memulai Protokol Pantun Acak."

"Ah, ini lebih buruk dari yang kuduga," gumam Baskoro. "Protokol Pantun Acak hanya aktif jika sistem merasa sangat stres atau sangat bosan."

Tiba-tiba, speaker kecil di dekat teko berbunyi, mengeluarkan suara monoton:  
"Jalan-jalan ke pasar beli pepaya,  
Jangan lupa beli terasi.  
Diskon besar datang menyapa,  
Untuk pembelian lemari besi."

"Lihat?" kata Baskoro. "Benar-benar tidak relevan. Ini tanda bahaya."

"Apa yang harus kita lakukan?" tanya Raditya panik.

"Pertama, periksa kopinya!" perintah Baskoro. Raditya membuka wadah biji kopi di atas teko. Alih-alih biji kopi gelap dari Lereng Gunung Kerinci, isinya adalah campuran biji kopi instan murahan dan... permen cokelat?

"Siapa yang melakukan ini?" seru Baskoro marah. "Ini sabotase! Atau mungkin petugas kebersihan yang kehabisan kopi di pantry dan melakukan substitusi darurat. Kecerobohan semacam ini bisa menghancurkan peradaban!"

"Jadi, apa solusinya?" desak Ibu Nirmala. "Apakah kita cabut saja stekernya?"

"Jangan!" teriak Baskoro dan Raditya bersamaan.

"Mencabut FSKI secara paksa bisa menyebabkan cascade failure total!" jelas Baskoro. "Kita harus menstabilkannya secara manual. Raditya, siapkan kapulaga. Nirmala, apakah Anda tahu lagu daerah?"

Ibu Nirmala tampak bingung. "Lagu daerah? Saya... saya hanya tahu jingle iklan Semesta Mart."

"Itu cukup!" kata Baskoro. "Nyanyikan! Dengan perasaan! Sementara saya mencoba menyeimbangkan kembali input kafeinnya."

Maka, dimulailah adegan paling absurd dalam sejarah korporat Semesta Mart. Baskoro Wibisono, sang programmer jenius eksentrik, dengan hati-hati menuangkan air panas bersuhu tepat (diukurnya dengan termometer laser saku) ke dalam teko FSKI sambil menggumamkan konstanta matematika. Raditya Pringgodigdo, sang programmer junior yang malang, menaburkan sejumput kapulaga ke dalam aliran kopi dengan konsentrasi seorang ahli bedah saraf. Dan Ibu Nirmala Sutjipto, Kepala Departemen Pemasaran yang ambisius, berdiri tegak di tengah ruang server yang dingin, menyanyikan jingle iklan Semesta Mart ("Belanja hemat, hati senang, hanya di Semesta Mart!") dengan nada sumbang namun penuh semangat, sambil sesekali melirik cemas ke arah grafik kafein di layar FSKI.

Perlahan, getaran teko mulai mereda. Grafik di layar mulai stabil. Suara speaker berhenti membacakan pantun tentang diskon alat berat.

"Berhasil!" bisik Raditya.

"Hampir," koreksi Baskoro. "Sekarang, kita perlu melakukan soft reboot pada modul validasi kupon utama menggunakan perintah... ah, ini dia..." Dia mengetikkan serangkaian karakter dan emoji yang rumit ke terminal darurat.

sudo reboot --dengan-penyesalan module:kuponValidator /flag:jangan_lakukan_hal_aneh_lagi 🙏☕️

Layar berkedip. Sunyi sejenak. Lalu terdengar bunyi 'ding' yang merdu dari sistem.

"Stabil," kata Baskoro sambil menyeka keringat di dahinya. "Setidaknya untuk saat ini."

## Epilog: Normalitas Baru yang Sama Anehnya

Keesokan harinya, suasana di Semesta Mart jauh lebih tenang. Kupon diskon kembali berfungsi dengan tingkat kewajaran yang... yah, bisa diterima. Tidak ada lagi diskon 73.4% untuk pembersih toilet atau penawaran aneh berbasis nama atau kaus kaki.

Raditya dipanggil ke kantor Ibu Nirmala. Dia mengira akan mendapat teguran, atau mungkin ucapan terima kasih yang canggung. Sebaliknya, Ibu Nirmala menyambutnya dengan senyum lebar.

"Raditya! Kerja bagus kemarin! Luar biasa!" katanya riang. "Manajemen sangat terkesan dengan 'Inisiatif Sinergi Kopi-Kode' Anda!"

"Inisiatif Sinergi Kopi-Kode?" ulang Raditya bingung.

"Ya! Cara Anda menggunakan... eh... prinsip-prinsip kafein termodinamika untuk menstabilkan sistem kupon! Brilian! Kami bahkan mempertimbangkan untuk menjadikannya SOP resmi. Setiap departemen akan mendapatkan FSKI mereka sendiri!"

Raditya hanya bisa menganga. Ibu Nirmala jelas telah mengarang narasi versinya sendiri tentang kejadian kemarin, sebuah narasi di mana dia adalah pahlawan visioner dan kekacauan itu adalah bagian dari strategi pemasaran yang cerdas.

"Sebagai penghargaan," lanjut Ibu Nirmala, "Anda dipromosikan menjadi Senior Engineer Divisi Optimalisasi Kafein Algoritmik!"

Raditya tidak tahu harus tertawa atau menangis. Dia sekarang bertanggung jawab atas teko kopi terkutuk itu.

Adapun Baskoro Wibisono, dia kembali ke pertapaan digitalnya di Griya Pustaka Algoritma, tetapi tidak sebelum meninggalkan catatan terakhir untuk Raditya: "PS: Jika sistem mulai mengeluarkan kupon untuk perjalanan waktu, coba ganti kapulaga dengan kayu manis. Semoga berhasil. BW."

Kehidupan di Semesta Mart kembali normal, atau setidaknya, versi normalitas ala Semesta Mart. Kupon diskon berfungsi, pelanggan berbelanja, dan di suatu tempat di ruang server yang dingin, sebuah teko kopi otomatis yang dimodifikasi dengan hati-hati mengeluarkan secangkir kopi bersuhu 93.7°C, menjaga agar logika absurd yang menopang kerajaan ritel itu tidak sepenuhnya runtuh. Setidaknya, untuk hari ini. Raditya hanya bisa berharap persediaan kapulaga dan lagu daerahnya tidak akan pernah habis. Dan dia mulai curiga bahwa emoji wajah berpikir (🤔) di DiskonSyntax sebenarnya hanya placeholder untuk "Tuhan, tolong kami semua."

---

**Illustration:** "An eccentric, middle-aged programmer with messy hair and glasses (Baskoro), wearing a silk robe patterned with flowcharts, frantically adjusts a complex, modified coffee machine connected with rainbow USB cables to a server rack. Next to him, a nervous young programmer (Raditya) carefully sprinkles cardamom into the coffee stream. Beside them, a stressed-out, formally dressed businesswoman (Ibu Nirmala) stands rigidly and sings awkwardly into the cold server room air. The coffee machine has a small screen displaying fluctuating graphs and the text 'Caffeine Level Critical. Initiating Random Pantun Protocol.' The scene is lit by the cold, sterile light of the server room, filled with humming machines."
