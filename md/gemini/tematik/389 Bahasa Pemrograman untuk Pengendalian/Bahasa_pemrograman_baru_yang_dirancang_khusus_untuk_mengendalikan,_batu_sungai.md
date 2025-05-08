# Kode Keras Kepala dari Dasar Sungai

## Prolog: Di Mana Ambisi Bertemu Sedimen

Dunia akademis, seperti yang sering dibayangkan oleh mereka yang belum pernah menginjakkan kaki di dalamnya lebih dari sekadar tur kampus hari terbuka, adalah tempat berkumpulnya pikiran-pikiran cemerlang yang berdiskusi tentang partikel subatomik sambil menyesap teh Earl Grey dari cangkir porselen tipis. Kenyataannya, setidaknya di Fakultas Teknik Terapan Universitas Negeri Tepian Mimpi (UNTM), lebih mirip bengkel sepeda yang baru saja mengalami ledakan kecil di bagian suku cadang, dikelola oleh orang-orang yang kecemerlangannya seringkali tersesat di antara tumpukan formulir permintaan dana dan kabel-kabel kusut yang menolak bekerja sama.

Di jantung kekacauan terorganisir ini, atau mungkin lebih tepatnya kekacauan yang hanya sedikit terorganisir, bersemayamlah Profesor Agastya Bramantyo. Seorang pria yang garis rambutnya telah mundur sejauh batas kesabaran dekan, Profesor Agastya memiliki antusiasme seorang penemu yang baru saja menemukan cara mengubah timah menjadi emas, meskipun penemuannya sebenarnya lebih sering mengubah kopi paginya menjadi sesuatu yang samar-samar berbau belerang. Proyek terbarunya, yang ia yakini akan merevolusi… yah, sesuatu, adalah LithoScript.

LithoScript, Profesor Agastya akan menjelaskan kepada siapa saja yang cukup sial untuk terjebak dengannya di lift (atau di radius sepuluh meter dari mejanya), adalah bahasa pemrograman pertama di dunia yang dirancang khusus untuk berinteraksi dengan, berkomunikasi dengan, dan pada akhirnya—ini bagian yang selalu ia bisikkan dengan penuh semangat—mengendalikan batu sungai. Ya, batu sungai. Benda-benda keras, lembap, dan umumnya tidak kooperatif yang biasanya hanya berguna untuk dilempar ke air atau menjadi tempat lumut membangun peradaban mikro mereka.

"Bayangkan potensinya, Juwita!" seru Profesor Agastya pada suatu Selasa pagi yang gerimis, sambil menunjuk tumpukan kerikil berbagai ukuran yang memenuhi salah satu sudut laboratoriumnya yang sudah sesak. "Manajemen lanskap otomatis! Sistem peringatan dini banjir berbasis getaran kerikil! Fondasi bangunan yang bisa menyesuaikan diri! Atau, eh... seni instalasi kinetik yang sangat, sangat lambat!"

Juwita Lestari, mahasiswi magang jurusan Teknik Informatika yang ditugaskan ke Profesor Agastya karena, seperti yang kemudian ia sadari, tidak ada dosen lain yang cukup berani (atau putus asa) untuk menerimanya, hanya mengangguk pelan. Ia sedang sibuk mencoba membersihkan tumpahan cairan tak dikenal dari keyboard satu-satunya komputer di lab yang masih berfungsi—sebuah mesin beige peninggalan akhir abad ke-20 yang mengeluarkan suara seperti traktor sekarat setiap kali dinyalakan. "Potensial sekali, Prof. Terutama bagian seni instalasi lambat itu. Sangat... kontemplatif."

"Tepat!" Profesor Agastya tidak menangkap nada sarkasme yang begitu kental hingga hampir bisa dioleskan ke roti. "Kontemplatif! Itu kata yang tepat! LithoScript tidak hanya soal perintah, Juwita. Ini soal dialog dengan keheningan abadi batu!"

Narator cerita ini merasa perlu menyela sejenak untuk mengklarifikasi beberapa hal, semata-mata demi akurasi historis dan untuk mencegah pembaca berasumsi bahwa Profesor Agastya telah sepenuhnya kehilangan akal sehatnya (meskipun juri masih berunding tentang hal itu). Sang Profesor, dalam momen-momen kejernihan yang langka, memiliki teori yang rumit melibatkan resonansi frekuensi mikro, struktur kristal kuantum, dan pengaruh medan geomagnetik lokal pada matriks silikat. Tentu saja, sebagian besar teori ini terdengar seperti omong kosong yang dibumbui istilah ilmiah, tetapi Profesor Agastya menyampaikannya dengan keyakinan yang begitu membara sehingga beberapa orang—terutama dekan yang sangat ingin melihat UNTM masuk berita karena alasan selain skandal kafetaria—hampir mempercayainya. Narator, yang memiliki akses ke catatan laboratorium Profesor yang ditulis dengan cakar ayam dan sering ternoda kopi, dapat memastikan bahwa setidaknya terdapat logika internal dalam pemikiran Profesor, meskipun logika tersebut tampaknya beroperasi pada dimensi yang sedikit berbeda dari dimensi kita.

## Sintaksis Sedimen dan Sendok Perak yang Misterius

Inti dari LithoScript, sejauh yang Juwita pahami dari penjelasan Profesor yang berbelit-belit, adalah menerjemahkan perintah digital menjadi pola getaran sub-sonik yang sangat spesifik. Getaran ini, secara teori, akan merambat melalui struktur internal batu dan memicu respons tertentu. Sintaksisnya aneh, campuran notasi musik, simbol alkimia, dan apa yang tampak seperti resep kue bolu yang salah ketik.

Sebuah perintah sederhana seperti BATU#7.GESER(3, UTARA) memerlukan baris kode yang tampak seperti ini:
    
    
          BEGIN_SEQUENCE(target: BatuSungai<ID=7>) {
      SET_MODE(vibration.pattern = AllegroMaNonTroppo);
      APPLY_FORCE(vector = [0, 3, 0.1*GeomagneticNorthOffset], duration = 1.5s);
      // Komentar: Pastikan frekuensi tidak mengganggu populasi cacing tanah lokal. Sensitif.
      // Juga, tambahkan sedikit rasa vanila? Mungkin tidak. Perlu riset lebih lanjut.
      AWAIT_RESPONSE(timeout = 300s, expected_state = MOVED);
    } END_SEQUENCE;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Lithoscript

IGNORE_WHEN_COPYING_END

"Kenapa ada komentar soal cacing tanah dan vanila, Prof?" tanya Juwita suatu hari, menunjuk layar dengan ekspresi bingung.

Profesor Agastya melambai santai. "Oh, itu hanya catatan untuk diriku sendiri. LithoScript ini holistik, Juwita. Kita harus mempertimbangkan ekosistem! Dan siapa tahu, mungkin sedikit aroma vanila bisa membuat batu lebih kooperatif. Aku belum mengujinya, tentu saja. Masih menunggu dana hibah untuk spektrometer aroma."

Di tengah kekacauan kabel, batu, dan kode yang membingungkan, ada satu benda yang selalu ada di dekat Profesor Agastya: sebuah sendok perak antik. Sendok itu tampak tidak pada tempatnya di laboratorium, dengan ukiran rumit di gagangnya dan kilau kusam yang menandakan usia. Profesor sering terlihat memegangnya, mengetuk-ngetukkannya ke meja saat berpikir, atau bahkan menggunakannya untuk mengaduk kopinya (yang mungkin menjelaskan rasa belerang tadi).

"Sendok keberuntungan, Prof?" tanya Juwita, mencoba mengalihkan pembicaraan dari potensi penggunaan vanila dalam pemrograman batu.

"Ah, ini?" Profesor mengangkat sendok itu, memandangnya dengan tatapan sayang. "Warisan keluarga. Konon katanya, sendok ini pernah digunakan oleh leluhurku untuk mengaduk ramuan yang bisa membuat bebek bernyanyi opera. Tentu saja itu hanya legenda… kurasa." Ia meletakkannya kembali di samping tumpukan batu yang diberi label "Kelompok Kontrol - Jangan Disentuh atau Diajak Bicara". Keberadaan sendok itu tampak begitu acak, begitu tidak relevan dengan penelitian batu sungai, sehingga Juwita segera melupakannya. Sebuah kelalaian yang, seperti yang sering terjadi dalam kisah-kisah yang melibatkan ilmuwan eksentrik dan sendok antik, akan terbukti signifikan.

Narator, yang kebetulan memiliki pandangan mata burung yang sangat baik dari atas rak buku yang goyah (dan sesekali harus menghindar dari debu yang jatuh), ingin menambahkan bahwa legenda bebek bernyanyi opera itu mungkin tidak sepenuhnya salah. Ada catatan kaki di buku harian leluhur Profesor yang menyebutkan "insiden kuak minor" setelah eksperimen ramuan tertentu. Tapi itu cerita untuk lain waktu. Yang penting saat ini adalah sendok itu ada di sana, berkilauan samar di bawah lampu neon laboratorium yang berkedip-kedip.

## Uji Coba Lapangan dan Keengganan Batu #7

Setelah berminggu-minggu melakukan simulasi komputer yang menghasilkan grafik berwarna-warni tapi tidak meyakinkan (salah satu simulasi menunjukkan batu sungai secara spontan berubah menjadi puding tapioka, yang dengan cepat dihapus Profesor sambil bergumam tentang "anomali kuantum"), tiba saatnya untuk uji coba lapangan. Lokasinya adalah tepi sungai kecil yang mengalir malas di belakang kampus, sebuah tempat yang lebih dikenal sebagai tempat mahasiswa bolos kuliah daripada lokasi revolusi geoteknikal.

Tim terdiri dari Profesor Agastya, yang membawa laptop tuanya dan sebuah antena parabola kecil yang tampak seperti tutup panci raksasa; Juwita, yang membawa tas berisi kabel, baterai cadangan, dan persediaan plester luka yang banyak (karena pengalaman mengajarkannya bahwa bekerja dengan Profesor Agastya seringkali melibatkan cedera ringan yang aneh); dan Pak Ujang, penjaga keamanan kampus paruh baya yang ditugaskan untuk "mengawasi aset universitas"—yang dalam hal ini tampaknya adalah tumpukan batu sungai yang mereka bawa dengan gerobak.

Pak Ujang adalah pria yang tidak banyak bicara, tetapi tatapannya menyimpan skeptisisme yang mendalam terhadap seluruh proyek ini. Ia lebih sering terlihat mengamati lumut yang tumbuh di batu-batu itu daripada mendengarkan penjelasan Profesor tentang "paradigma interaksi mineral-digital".

"Batu yang ini lumutnya beda, Pak Profesor," kata Pak Ujang datar pada satu titik, menunjuk ke Batu #7, sebuah bongkahan andesit berwarna abu-abu gelap yang tampak sangat biasa saja. "Yang lain hijau biasa, yang ini ada bintik-bintik oranyenya. Kayak kena penyakit kulit."

Profesor Agastya melirik sekilas. "Ah, variasi biologis minor, Pak Ujang. Tidak signifikan. Fokus kita pada struktur internal, bukan lapisan superfisial." Ia kembali mengetik perintah di laptopnya dengan semangat.

Batu #7, yang telah dipilih sebagai subjek uji coba utama karena ukurannya yang sedang dan bentuknya yang relatif simetris, diletakkan di tengah lingkaran kecil yang digambar di tanah. Antena tutup panci diarahkan padanya.

"Baiklah, Juwita! Saatnya membuat sejarah!" seru Profesor Agastya. "Perintah pertama: BATU#7.GETAR(frekuensi=Rendah, amplitudo=Sedang, durasi=5s). Hanya pemanasan."

Ia menekan Enter. Laptop mengeluarkan serangkaian bunyi bip dan derit. Antena bergetar sedikit. Batu #7… tidak melakukan apa-apa. Sama sekali. Tetap diam seperti… yah, seperti batu.

"Hmm," gumam Profesor. "Mungkin ada interferensi dari… tupai di pohon itu?"

Juwita memeriksa koneksi. "Semua terhubung, Prof. Sinyal terkirim."

"Coba lagi! Tingkatkan amplitudo!"

Perintah dikirim ulang. Laptop mengerang lebih keras. Antena berdengung. Batu #7 tetap tak bergeming.

"Aneh," kata Profesor, mulai terlihat sedikit cemas. "Di simulasi, seharusnya ia bergetar seperti jeli."

"Mungkin batunya lagi nggak mood, Prof?" celetuk Juwita, setengah bercanda.

Pak Ujang, yang sedang berjongkok mengamati lumut oranye di Batu #7, mendongak. "Atau mungkin dia nggak suka sama frekuensinya. Kayak saya kalau dengar lagu dangdut koplo terlalu pagi."

Profesor Agastya mengabaikan mereka. Ia mencoba perintah yang lebih kompleks: BATU#7.GESER(1, BARAT_DAYA). Hasilnya sama. Batu #7 tampak menolak dengan keras kepala untuk berpartisipasi dalam revolusi geoteknikal ini. Batu-batu lain di tumpukan cadangan, ketika dicoba, merespons dengan getaran samar atau pergeseran milimeter yang nyaris tak terlihat, tetapi Batu #7 tetap menjadi monumen ketidakpedulian.

Narator merasa perlu menunjukkan ironi situasi ini. Profesor Agastya, seorang pria yang percaya bisa berkomunikasi dengan keheningan abadi batu, tampaknya tidak dapat membuat satu batu pun bergeser satu sentimeter. Namun, narator juga mencatat bahwa saat Profesor mengetikkan perintah GESER, ada kedutan sangat kecil, hampir tak terlihat, pada salah satu bintik lumut oranye di Batu #7. Sebuah detail yang, tentu saja, diabaikan oleh semua orang yang hadir, yang terlalu sibuk mengkhawatirkan kegagalan teknologi atau memikirkan kapan jam makan siang.

## Tekanan Dekan dan Demo yang Ditakdirkan Gagal

Berita tentang uji coba lapangan yang kurang spektakuler itu entah bagaimana sampai ke telinga Dekan Fakultas, Profesor Wibisono Adiprakoso, seorang pria yang senyumnya sama meyakinkannya dengan garansi produk elektronik murah. Dekan memanggil Profesor Agastya ke kantornya, sebuah ruangan yang didekorasi dengan gaya "minimalis birokratik" (baca: kosong dan membosankan).

"Agastya," kata Dekan Wibisono, menyilangkan jari-jarinya di atas meja mahoni imitasi yang mengkilap. "Saya dengar proyek LithoScript Anda… mengalami sedikit hambatan?"

"Hanya tantangan teknis minor, Pak Dekan!" jawab Profesor Agastya dengan optimisme yang dipaksakan. "Kalibrasi frekuensi resonansi sedikit meleset. Dan ada kemungkinan interferensi tupai."

Dekan tersenyum tipis. "Tupai. Tentu saja. Begini, Agastya. Dewan penyandang dana akan berkunjung minggu depan. Mereka sangat tertarik—dan saya gunakan kata itu dengan hati-hati—dengan riset-riset inovatif kita. Saya telah, ehm, sedikit melebih-lebihkan kemajuan LithoScript dalam laporan saya."

Profesor Agastya menelan ludah. "Melebih-lebihkan seberapa banyak, Pak?"

"Saya mungkin secara tidak sengaja memberi kesan bahwa Anda sudah bisa membuat batu menari cha-cha."

Keheningan memenuhi ruangan, hanya dipecahkan oleh suara AC yang berdengung seperti lebah kelebihan kafein.

"Cha-cha?" ulang Profesor Agastya lemah.

"Atau setidaknya berguling sesuai perintah," tambah Dekan cepat. "Intinya, Agastya, kita butuh demo. Demo yang berhasil. Minggu depan. Di depan dewan. Mengerti?"

Profesor Agastya mengerti. Ia mengerti bahwa karirnya, dana penelitiannya, dan kemungkinan untuk pernah lagi mendapatkan mesin kopi yang berfungsi di labnya, semuanya bergantung pada kemampuannya membuat sebongkah batu keras kepala melakukan sesuatu yang lebih menarik daripada sekadar diam.

Minggu berikutnya adalah periode kerja panik di laboratorium. Profesor Agastya mencoba segala macam variasi kode, frekuensi, dan pola getaran. Ia bahkan, dalam keputusasaan, mencoba menambahkan baris SET_PARAMETER(mood = KOOPERATIF) ke dalam kodenya, yang tentu saja tidak melakukan apa-apa selain menghasilkan pesan error yang membingungkan. Juwita bekerja tanpa lelah, memeriksa ulang setiap kabel, mengoptimalkan algoritma (sejauh mungkin untuk algoritma yang melibatkan resep kue bolu), dan mencoba mencegah Profesor mengganti cairan pendingin komputer dengan air sungai ("Untuk koneksi yang lebih alami!" seru Profesor).

Di tengah kesibukan itu, sendok perak antik Profesor Agastya entah bagaimana terjatuh dari meja dan mendarat dengan bunyi 'ting' lembut di atas Batu #7, yang kebetulan sedang 'beristirahat' di sudut lab setelah sesi pengujian yang sia-sia lainnya. Tidak ada yang memperhatikan. Sendok itu tergeletak di sana selama beberapa jam, gagangnya bersentuhan langsung dengan lumut berbintik oranye yang aneh itu.

Hari demo tiba. Laboratorium telah dibersihkan (atau setidaknya, kekacauan telah didorong ke sudut-sudut yang kurang terlihat). Dewan penyandang dana—tiga orang berjas mahal yang tampak bosan—berdiri dengan canggung di antara meja-meja lab, ditemani oleh Dekan Wibisono yang berkeringat deras meskipun ruangan ber-AC. Pak Ujang berdiri di dekat pintu, mengamati dengan ekspresi stoik seperti biasa.

Profesor Agastya berdiri di depan Batu #7, yang kini ditempatkan dengan megah di atas platform kecil di tengah ruangan. Laptopnya terhubung ke antena tutup panci yang sekarang dipoles hingga berkilau. Juwita berdiri di sampingnya, memegang tablet yang menampilkan status sistem (dan diam-diam mencari rute pelarian terdekat).

"Hadirin sekalian," mulai Profesor Agastya, suaranya sedikit bergetar. "Hari ini, Anda akan menyaksikan fajar baru dalam interaksi manusia-mineral! Dengan LithoScript, kita tidak lagi hanya melihat batu sebagai objek pasif, tetapi sebagai… sebagai mitra!"

Ia menarik napas dalam-dalam dan mengetikkan perintah sederhana: BATU#7.PUTAR(sumbu=Y, derajat=90).

Ia menekan Enter. Keheningan yang menegangkan. Laptop berderit. Antena berdengung.

Dan kemudian… sesuatu terjadi.

Batu #7 bergetar hebat. Bukan getaran halus seperti yang diharapkan, tetapi getaran keras yang membuat platform bergoyang. Kemudian, dengan gerakan tiba-tiba yang mengejutkan semua orang, batu itu melompat sekitar tiga puluh sentimeter ke udara, berputar tidak menentu seperti gasing mabuk, dan mendarat kembali di platform dengan bunyi gedebuk keras, sedikit miring dari posisi semula.

Dewan penyandang dana tersentak kaget. Dekan Wibisono membelalak.

"Luar biasa!" seru Profesor Agastya, mencoba menutupi keterkejutannya sendiri. "Lihat? Ia merespons! Sedikit… energik, memang, tapi ini bukti konsep!"

Sebelum ada yang bisa bereaksi, batu-batu lain di laboratorium—batu-batu cadangan, kerikil di sudut, bahkan batu pemberat kertas di meja Dekan yang entah bagaimana ikut terbawa—mulai bergetar serempak. Getaran itu semakin kuat, menciptakan dengungan rendah yang memenuhi ruangan. Beberapa kerikil kecil mulai melompat-lompat di lantai seperti popcorn geologis.

"Profesor?" tanya Juwita cemas, melihat lampu indikator di tabletnya berkedip merah semua. "Sistem kelebihan beban! Ada semacam… resonansi balik!"

"Resonansi balik?" Profesor Agastya tampak bingung. "Itu tidak ada di manual!" Tentu saja tidak ada manual, karena dialah yang seharusnya menulisnya.

Kekacauan meningkat. Batu #7 mulai berputar lagi, kali ini lebih cepat, mengeluarkan suara gesekan yang memekakkan telinga. Batu-batu lain mulai bergerak, bukan secara acak, tetapi membentuk pola-pola aneh di lantai—spiral, segitiga yang tidak sempurna, dan sesuatu yang samar-samar mirip logo sponsor minuman energi yang sering diminum Profesor.

"Matikan! Matikan sistemnya!" teriak Dekan Wibisono panik, berusaha menghindari kerikil yang memantul di dekat sepatunya yang mahal.

Profesor Agastya mengetik dengan panik di laptopnya, mencoba perintah STOP_ALL_PROCESSES(), tetapi tidak ada efek. Batu-batu itu tampaknya memiliki kehendak sendiri sekarang, menari dalam tarian anarkis mereka.

Di tengah kepanikan itu, Juwita melihat sesuatu. Sendok perak antik Profesor Agastya, yang sebelumnya tergeletak di dekat Batu #7, kini berdiri tegak di atas platform, gagangnya menunjuk lurus ke antena tutup panci, bergetar hebat seolah-olah sedang menyalurkan sesuatu. Dan lumut oranye di Batu #7… tampak bersinar redup.

"Prof! Sendoknya!" teriak Juwita. "Dan lumutnya!"

Tapi Profesor Agastya tidak mendengar. Ia terlalu sibuk mencoba mengingat kombinasi tombol untuk mematikan paksa laptop tuanya. Pak Ujang, satu-satunya orang yang tampak tenang, hanya menggelengkan kepala dan bergumam, "Sudah kubilang lumutnya aneh."

Narator, dari posisi amannya di rak buku (yang sekarang bergoyang cukup mengkhawatirkan), harus mengakui bahwa situasinya telah berkembang dari sekadar 'absurd' menjadi 'berpotensi merusak properti universitas'. Tampaknya 'dialog dengan keheningan abadi batu' telah berubah menjadi pertengkaran sengit yang melibatkan getaran sonik dan kemungkinan cedera akibat kerikil terbang.

## Epilog: Gema Perak dan Kesalahpahaman Lumut

Saat kekacauan mencapai puncaknya, dengan batu-batu membentuk menara goyah yang mengancam runtuh di atas kepala dewan penyandang dana, Profesor Agastya, dalam kepanikannya, secara tidak sengaja menyenggol meja tempat sendok perak itu bergetar. Sendok itu jatuh, mengenai sisi Batu #7 dengan bunyi 'KLING!' yang anehnya nyaring di tengah hiruk-pikuk.

Seketika, semua getaran berhenti. Batu-batu jatuh kembali ke tempatnya dengan bunyi gedebuk kolektif. Keheningan yang tiba-tiba terasa memekakkan telinga. Sendok perak itu tergeletak diam di lantai. Lumut oranye di Batu #7 kembali ke warna normalnya.

Semua orang menatap sendok itu, lalu ke Profesor Agastya, yang balas menatap dengan bingung.

"Apa… apa yang terjadi?" tanya salah satu anggota dewan, merapikan dasinya yang sedikit miring.

Profesor Agastya, melihat kesempatan untuk menyelamatkan situasi (dan dana penelitiannya), segera mengambil sikap. "Ah! Tentu saja! Itu adalah… fitur keamanan darurat!" ia mengumumkan dengan percaya diri yang baru ditemukan. "Frekuensi resonansi perak murni! Saya memprogram LithoScript untuk mengenali tanda sonik unik dari sendok ini sebagai perintah 'berhenti darurat' universal. Untuk mencegah… yah, antusiasme berlebihan dari subjek uji coba kita."

Dekan Wibisono mengangguk cepat. "Ya! Keamanan adalah prioritas utama kami!"

Dewan penyandang dana tampak skeptis, tetapi juga sedikit terkesan (atau mungkin hanya lega karena tidak tertimpa batu). Mereka saling berbisik sejenak.

Juwita menatap Profesor Agastya dengan pandangan tidak percaya. Ia tahu betul tidak ada fitur keamanan seperti itu. Ia yang menulis sebagian besar kode tingkat rendahnya. Tapi ia memutuskan untuk diam saja. Kadang-kadang, dalam dunia akademis, kebohongan yang meyakinkan lebih berharga daripada kebenaran yang membingungkan.

Pak Ujang mendekati Batu #7 dan berjongkok lagi, mengamati lumutnya. "Jadi bukan karena lumutnya ya, Pak Profesor?"

"Tentu saja bukan!" jawab Profesor Agastya sedikit terlalu cepat. "Hanya lumut biasa. Mungkin sedikit… bersemangat."

Namun, narator, yang memiliki ingatan fotografi (sesuatu yang berguna ketika Anda menghabiskan sebagian besar waktu Anda bertengger di rak), cukup yakin bahwa kontak antara sendok perak dan lumut oranye itulah yang memicu seluruh kekacauan—dan menghentikannya. Ada sesuatu tentang kombinasi logam mulia tertentu dan jenis jamur eksotis yang tumbuh di batu sungai tertentu yang tidak diperhitungkan oleh Profesor Agastya dalam persamaannya yang rumit. Solusinya, atau setidaknya pemicu masalahnya, telah tersembunyi di depan mata sepanjang waktu, dalam bentuk lumut yang dianggap tidak signifikan dan sendok warisan yang dianggap hanya jimat keberuntungan.

Dewan penyandang dana akhirnya pergi, menjanjikan "pertimbangan lebih lanjut" (yang biasanya berarti "tidak"), tetapi setidaknya tidak ada tuntutan hukum atas kerusakan properti atau trauma psikologis akibat batu menari. Dekan Wibisono menepuk punggung Profesor Agastya dengan lega.

"Kerja bagus, Agastya," katanya. "Meskipun mungkin lain kali, kita targetkan tarian yang lebih… tenang? Mungkin waltz?"

Profesor Agastya, yang kini memegang sendok peraknya seolah-olah itu adalah artefak suci, hanya mengangguk linglung. Ia punya teori baru sekarang. Teori yang melibatkan medan energi perak, simbiosis lumut-batu, dan kemungkinan bahwa leluhurnya yang membuat bebek bernyanyi opera mungkin sebenarnya tahu satu atau dua hal tentang mengendalikan materi anorganik.

LithoScript mungkin belum siap untuk merevolusi dunia, tetapi setidaknya telah berhasil membuat Selasa sore di UNTM menjadi jauh lebih menarik daripada biasanya. Dan Batu #7? Ia kembali diam seperti batu, menyimpan rahasia lumut oranyenya dan mungkin diam-diam menunggu kesempatan berikutnya untuk sedikit ber-cha-cha. Atau mungkin hanya berharap seseorang akan membersihkan lumut itu karena rasanya sedikit gatal. Siapa yang tahu apa yang dipikirkan batu? Itulah, mungkin, pertanyaan yang sebenarnya coba dijawab oleh Profesor Agastya, meskipun ia belum menyadarinya.

---

**Illustration:** "A chaotic university laboratory after a demonstration gone wrong. An eccentric, balding professor in a stained lab coat holds an antique silver spoon aloft like a holy relic, looking bewildered amidst scattered river stones. Some stones are arranged in a collapsed, nonsensical tower. A young, exasperated female intern is sweeping up small pebbles with a dustpan, rolling her eyes. A skeptical security guard stands near a large river stone with peculiar orange moss, poking the moss cautiously with a gloved finger. Code snippets like SET_MODE(vibration.pattern = AllegroMaNonTroppo) are faintly visible on a cracked monitor screen in the background. The overall style is whimsical, detailed, and captures the aftermath of absurd scientific chaos."
