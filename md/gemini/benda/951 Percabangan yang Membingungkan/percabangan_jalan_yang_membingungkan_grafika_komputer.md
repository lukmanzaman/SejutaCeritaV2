# Algoritma Aspal yang Tak Kunjung Selesai

Di Kota Piksellia yang selalu ramai oleh bunyi klakson yang tidak sabaran dan aroma knalpot yang bercampur aneh dengan wangi bunga kenanga sintetis dari pengharum mobil murahan, terdapat sebuah anomali geografis yang dikenal luas sebagai Simpang Lima Belas Setengah. Bukan lima belas, bukan enam belas, tapi persis di antaranya, sebuah angka yang membuat para kartografer garuk-garuk kepala dan aplikasi peta digital sering mengalami *crash* dengan pesan eror samar berbunyi "Kesalahan Pembulatan Koordinat". Persimpangan ini bukan sekadar membingungkan; ia adalah sebuah mahakarya kekacauan geometris, simpul Gordian dari aspal dan marka jalan yang tampaknya dirancang oleh seseorang yang baru belajar perangkat lunak pemodelan 3D gratisan dan terlalu banyak minum kopi tubruk.

## Babak Satu: Geometri yang Goyah dan Kopi Pagi

Pak Tejo Renderawan, seorang pria paruh baya dengan kacamata tebal yang bingkainya pernah patah lalu disambung kembali dengan selotip hitam—memberi kesan *wireframe* yang tidak disengaja—duduk di warung kopinya yang menghadap langsung ke Simpang Lima Belas Setengah. Warungnya, "Warung Kopi Poligon Kasar," adalah tempat perlindungan bagi jiwa-jiwa yang tersesat oleh logika simpang tersebut. Pak Tejo sendiri adalah pensiunan programmer grafika komputer, spesialis efek visual untuk sinetron kejar tayang bertema naga terbang dan azab penjual cilok curang. Pengalamannya dengan *rendering* obyek kompleks ber-budget rendah memberinya perspektif unik terhadap kekacauan di luar jendela warungnya.

Pagi itu, seperti biasa, simpang menunjukkan kelakuannya. Sebuah truk pengangkut ayam tampak sedikit transparan saat melewati tiang lampu lalu lintas, seolah-olah *alpha blending*-nya tidak diatur dengan benar. Beberapa meter di belakangnya, sebuah sepeda motor bebek berwarna biru cerah tiba-tiba menghilang sesaat ketika melintasi zebra cross, lalu muncul kembali di sisi lain, sebuah fenomena yang oleh Pak Tejo disebut sebagai "kegagalan *occlusion culling* lokal."

"Lihat itu, Jon," kata Pak Tejo kepada Jono, pelanggan setianya yang bekerja sebagai kurir paket antar-dimensi (setidaknya itu yang tertulis di seragamnya yang agak pudar). "Tekstur aspalnya pagi ini agak *pixelated*. Mungkin *mipmapping*-nya gagal dimuat."

Jono, yang sedang sibuk mencoba melipat peta kertas yang lebih mirip origami gagal daripada alat navigasi, hanya bergumam. "Yang penting paket sampai, Pak. Walau kadang alamatnya suka geser beberapa piksel ke kiri."

Pak Tejo menghela napas. Baginya, Simpang Lima Belas Setengah bukan sekadar masalah lalu lintas. Ini adalah sebuah *bug* visual, sebuah anomali *rendering* dalam matriks realitas itu sendiri. Marka jalannya kadang terlihat tajam dan jelas, di lain waktu kabur seolah diberi efek *Gaussian blur* berlebihan. Lampu lalu lintasnya tidak hanya berganti merah, kuning, hijau, tapi sesekali menampilkan gradasi warna pelangi atau bahkan pola papan catur hitam-putih yang biasa menandakan tekstur hilang dalam *game engine*.

"Ini bukan sekadar macet, Jon," lanjut Pak Tejo, matanya menyipit menganalisis sebuah mobil sedan yang rodanya tampak sedikit menembus permukaan jalan. "Ini masalah *shader* yang salah kompilasi."

Jono akhirnya menyerah dengan petanya dan memesan kopi lagi. "Yang penting kopinya Pak Tejo konsisten, Pak. Resolusinya selalu tinggi."

Pak Tejo tersenyum tipis. Setidaknya, algoritma kopinya masih berjalan lancar.

## Babak Dua: Patroli Poligon dan Marka yang Hilang

Di tengah kekacauan visual Simpang Lima Belas Setengah, berdirilah Bu Siska Poligoni, seorang polisi lalu lintas wanita dengan dedikasi setinggi *anti-aliasing* 16x. Bu Siska memiliki teori sendiri tentang simpang ini. Baginya, semua ini adalah masalah "aset grafis berkualitas rendah" yang digunakan oleh "Developer Realitas" (ia membayangkan sosok berjubah dengan *mouse* raksasa).

"Pagi, Pak Tejo!" sapa Bu Siska sambil mendekati warung, tongkat pengatur lalu lintasnya terselip rapi di pinggang seperti *pointer* laser. Ia membawa seember kapur putih.

"Pagi, Bu Siska. Sedang inspeksi *mesh* jalan lagi?" tanya Pak Tejo.

"Betul, Pak," jawab Bu Siska dengan nada serius. "Semalam hujan deras, sepertinya beberapa *texture map* marka jalan hanyut. Saya harus menggambarnya ulang secara manual. Kalau tidak, sistem navigasi kendaraan bisa salah kalkulasi vektor arah."

Bu Siska percaya bahwa marka jalan, rambu-rambu, bahkan trotoar adalah sekadar tekstur yang ditempelkan pada model poligon kasar yang membentuk dunia. Ketika ada lubang di jalan, itu adalah "poligon yang hilang". Ketika rambu lalu lintas pudar, itu "tekstur resolusi rendah". Tugasnya, menurutnya, adalah melakukan *patching* manual.

Ia kemudian berjalan ke tengah simpang yang sedang sedikit lengang, berjongkok, dan mulai menggambar ulang garis putus-putus dengan kapurnya. Ia menggambarnya dengan presisi matematis, memastikan setiap segmen memiliki panjang dan jarak yang sama, seolah sedang memperbaiki *UV mapping* yang berantakan.

"Kadang saya berharap Developer Realitas mau berinvestasi pada *bump mapping* atau setidaknya *normal mapping* untuk permukaan jalan," gumam Bu Siska pada dirinya sendiri. "Biar ada sedikit ilusi kedalaman, tidak datar begini."

Pak Tejo memperhatikannya dari warung. Ia menghargai dedikasi Bu Siska, meskipun pendekatannya terasa... fundamental. Pak Tejo lebih curiga pada *engine* di baliknya, bukan sekadar aset visualnya. Mungkin ada masalah dengan *pipeline rendering*-nya? Atau jangan-jangan *driver* Kartu Grafis Alam Semesta perlu diperbarui?

Tiba-tiba, sebuah angkot berwarna jingga dengan stiker besar "Kejar Tayang Sampai Akhirat" di kaca belakangnya mencoba berbelok ke kanan. Namun, alih-alih mengikuti tikungan jalan yang ada, separuh badan angkot itu menembus pagar pembatas trotoar sejenak sebelum tersentak kembali ke jalur yang benar. Beberapa penumpang di dalamnya menjerit kaget, lalu melanjutkan obrolan mereka seolah tidak terjadi apa-apa. Fenomena *clipping* seperti ini sudah biasa terjadi di Simpang Lima Belas Setengah.

"Nah, itu! *Collision detection*-nya jelas bermasalah!" seru Pak Tejo, hampir menumpahkan kopinya. "Ini bukan masalah tekstur, Bu Siska! Ini masalah fisika *engine*-nya!"

Bu Siska, yang baru selesai menggambar segmen garis terakhir, berdiri dan menepuk-nepuk debu kapur dari seragamnya. "Mungkin saja, Pak Tejo. Tapi setidaknya, kalaupun mobilnya menembus trotoar, garis jalannya terlihat jelas, kan? Prioritas!"

Logika Bu Siska, seperti simpang itu sendiri, memiliki keunikan yang sulit dibantah.

## Babak Tiga: Eksperimen Lapangan dengan Gerobak Bakso

Semakin hari, anomali di Simpang Lima Belas Setengah semakin parah. Lampu lalu lintas mulai menampilkan pesan-pesan aneh seperti "Tunggu Sebentar, Sedang Mengompilasi Bayangan..." atau "Error 404: Belok Kanan Not Found". Pohon-pohon di sekitar simpang kadang terlihat memiliki daun berbentuk segitiga sempurna (model *low-poly*), dan suara klakson mobil sesekali terdengar terdistorsi seperti efek suara 8-bit.

Pak Tejo tidak bisa tinggal diam. Jiwa *debugger*-nya bergejolak. Ia memutuskan untuk melakukan serangkaian eksperimen lapangan, menggunakan metode yang biasa ia pakai untuk mencari *bug* grafis di sinetron naga terbangnya dulu.

"Saya butuh obyek dengan warna kontras tinggi dan geometri sederhana," jelas Pak Tejo kepada Mang Udin, penjual bakso keliling yang sering mangkal di dekat warungnya. "Gerobak bakso Mang Udin sempurna. Warna birunya mencolok, bentuknya kotak. Ideal untuk tes *occlusion* dan *frustum culling*."

Mang Udin, yang tidak mengerti sepatah katapun tentang istilah teknis itu, hanya mengangguk setuju setelah Pak Tejo berjanji akan mentraktir semangkuk bakso spesial pakai tetelan *render* terbaik.

Maka, dimulailah eksperimen itu. Pak Tejo meminta Mang Udin mendorong gerobaknya perlahan melintasi titik-titik tertentu di simpang yang dicurigai sebagai pusat anomali. Pak Tejo sendiri berdiri di seberang jalan, mencatat dengan cermat menggunakan buku catatan dan pensil 2B (yang menurutnya memiliki *shader* grafit paling stabil).

"Dorong sedikit ke kiri, Mang! Dekati tiang rambu 'Dilarang Berhenti Kecuali Bingung Arah' itu," instruksi Pak Tejo.

Mang Udin mendorong gerobaknya. Saat gerobak mendekati tiang rambu, sebagian rodanya tampak sedikit tenggelam ke dalam aspal.

"Aha! Masalah *z-fighting* antara poligon gerobak dan poligon jalan!" catat Pak Tejo dengan antusias. "Kedalamannya terlalu mirip di *buffer*!"

Kemudian, ia meminta Mang Udin bergerak cepat melewati zebra cross yang baru digambar ulang Bu Siska.

"Sekarang cepat, Mang! Kita tes *motion blur*!"

Gerobak didorong cepat. Hasilnya aneh. Gerobak itu sendiri tidak kabur, tapi bayangannya tertinggal beberapa meter di belakang, bergetar hebat sebelum akhirnya menyusul dengan gerakan patah-patah.

"Hmm, *shadow mapping*-nya pakai metode *stencil shadow volumes* yang ketinggalan zaman ini, sepertinya," gumam Pak Tejo. "Tidak efisien."

Bu Siska, yang sedang mengatur lalu lintas di sisi lain, memperhatikan eksperimen Pak Tejo dengan curiga. "Pak Tejo! Jangan mengganggu aliran *vertex* lalu lintas!" teriaknya.

"Ini demi ilmu pengetahuan, Bu! Dan demi mengurangi *lag* di jam sibuk!" balas Pak Tejo.

Eksperimen mencapai puncaknya ketika Pak Tejo meminta Mang Udin memarkir gerobaknya tepat di tengah-tengah persimpangan (saat lampu sedang merah di semua arah, tentu saja). Tiba-tiba, gerobak itu mulai berkedip-kedip, bergantian antara terlihat normal dan transparan. Lalu, untuk sesaat, tekstur permukaan gerobak berubah menjadi pola kayu jati.

"Tekstur salah alamat! *Pointer* teksturnya menunjuk ke aset yang salah!" seru Pak Tejo, mencatat dengan panik.

Mang Udin, yang mulai merasa gerobaknya bukan sekadar alat jualan bakso tapi juga kelinci percobaan kosmik, memutuskan sudah cukup. "Sudah ya, Pak. Baksonya keburu dingin. Lagipula, tadi saya lihat kuahnya sempat berubah jadi hijau neon sebentar."

Pak Tejo mengangguk, pikirannya penuh dengan data aneh. Ini lebih rumit dari sekadar *bug* biasa. Ini seperti ada konflik antara beberapa *rendering engine* yang mencoba menguasai area yang sama.

## Babak Empat: Teori Konspirasi dan Algoritma Kuno

Malam harinya, Pak Tejo tidak bisa tidur. Ia membuka laptop tuanya yang bunyinya lebih keras dari blender jus dan mulai mencari informasi tentang sejarah Kota Piksellia, khususnya area Simpang Lima Belas Setengah. Ia menemukan sebuah artikel daring di situs "Piksellia Tempo Doeloe dot GeoCities dot Angelfire dot Biz" (situsnya sendiri tampak seperti artefak digital dari era internet awal).

Artikel itu menyebutkan bahwa lokasi simpang dulunya adalah sebuah taman bermain dingdong yang sangat populer di tahun 80-an, bernama "Arena Vektor Jaya". Tempat itu terkenal dengan mesin-mesin *game* arkade klasik yang menggunakan grafis vektor dan layar CRT yang sering bermasalah. Arena itu ditutup setelah insiden misterius di mana seorang pemain dilaporkan "tersedot ke dalam *game* 'Perang Asteroid Generasi Pertama'" dan tidak pernah terlihat lagi (meskipun laporan itu kemudian dianggap sebagai *hoax* yang disebarkan oleh pesaing bisnis).

"Grafis vektor... CRT... mesin arkade..." gumam Pak Tejo. Sebuah teori gila mulai terbentuk di benaknya. Bagaimana jika... bagaimana jika sisa-sisa kode atau energi dari mesin-mesin arkade tua itu masih ada di bawah tanah, dan entah bagaimana mengganggu *rendering* realitas di atasnya? Bagaimana jika Simpang Lima Belas Setengah adalah hasil dari konflik antara *engine* realitas modern berbasis poligon dengan sisa-sisa *engine* arkade berbasis vektor dari masa lalu?

Itu menjelaskan banyak hal: garis-garis yang kadang terlihat terlalu tajam (vektor?), obyek yang berkedip (masalah *refresh rate* CRT?), dan bahkan pesan eror yang kriptik. Mungkin "Error 404: Belok Kanan Not Found" bukanlah *bug* GPS, tapi sisa dari logika *game* di mana belokan kanan memang tidak diprogram?

Pak Tejo merasa seperti baru saja menemukan *cheat code* untuk memahami alam semesta, atau setidaknya simpang jalan paling aneh di kota. Ia harus memberitahu Bu Siska. Meskipun pendekatannya berbeda, mungkin mereka bisa menggabungkan pengetahuan mereka. Bu Siska dengan pemahamannya tentang "tekstur permukaan" dan Pak Tejo dengan teorinya tentang "konflik *engine*".

Keesokan paginya, Pak Tejo menghampiri Bu Siska yang sedang meniup peluitnya dengan frekuensi yang tampaknya mencoba menyamai *clock speed* prosesor lawas.

"Bu Siska! Saya punya teori!" kata Pak Tejo, sedikit terengah. "Ini bukan cuma soal tekstur atau poligon! Ini perang antara grafika vektor kuno dan grafika poligon modern!"

Bu Siska menatapnya, alisnya terangkat. "Grafika vektor? Seperti di *game* 'Asteroid Bintang Kejora' itu?" Ia ternyata juga penggemar *game* retro.

"Tepat! Saya curiga ada sisa-sisa kode dari Arena Vektor Jaya di bawah sini yang menyebabkan *interferensi rendering*!"

Bu Siska berpikir sejenak, mengetuk-ngetuk dagunya dengan tongkat pengatur lalu lintas. "Masuk akal," katanya akhirnya. "Itu menjelaskan kenapa kadang-kadang mobil terlihat seperti garis-garis putih sederhana saat dilihat dari sudut tertentu. Saya kira itu hanya efek *wireframe mode* yang tidak sengaja aktif."

"Jadi, apa yang harus kita lakukan?" tanya Pak Tejo. "Kita tidak bisa begitu saja melakukan *format* ulang pada sebuah simpang jalan, kan?"

Bu Siska tersenyum misterius. "Mungkin tidak perlu *format* ulang, Pak Tejo. Mungkin kita hanya perlu... melakukan *defragmentasi*."

## Babak Lima: Ritual Defragmentasi dan Resolusi Sementara

Rencana Bu Siska ternyata melibatkan sesuatu yang sangat absurd, bahkan untuk standar Simpang Lima Belas Setengah. Ia menyebutnya "Ritual Defragmentasi Sinkronisasi Vektor-Poligon".

Berdasarkan teorinya (yang kini bercampur aduk dengan teori Pak Tejo), kekacauan terjadi karena data vektor dan data poligon "terfragmentasi" di ruang-waktu lokal simpang tersebut. Untuk menyatukannya kembali, diperlukan sebuah tindakan sinkronisasi massal.

Maka, pada suatu Minggu pagi yang sepi (sepi relatif, tentu saja, karena selalu ada saja gerobak tahu bulat yang mangkal atau kucing oren yang menyeberang sembarangan), Bu Siska dan Pak Tejo mempersiapkan ritual tersebut. Pak Tejo membawa laptop tuanya dan sebuah *speaker* Bluetooth besar yang biasanya dipakai untuk hajatan kampung. Bu Siska membawa kapur berwarna-warni dan peluit dalam berbagai nada.

"Oke, Pak Tejo," instruksi Bu Siska. "Putar suara *startup* sistem operasi 'Jendela 95'. Menurut legenda urban programmer, suara itu punya frekuensi harmonik yang bisa menstabilkan *byte* yang tersesat."

Pak Tejo, meskipun ragu, memutar suara ikonik itu dengan volume maksimal. Suara "Tadaa!" menggema di penjuru simpang, membuat beberapa burung dara terbang panik seolah dikejar *sprite* hantu dari *game* Pac-Manusia.

Sementara suara itu diputar berulang-ulang, Bu Siska mulai menggambar simbol-simbol aneh di aspal dengan kapur warna-warni. Bukan sekadar garis lurus atau putus-putus, tapi campuran antara diagram alir pemrograman, simbol *cheat code* *game* klasik, dan pola fraktal sederhana.

"Ini adalah Algoritma Belok Kanan Semu," jelas Bu Siska saat menggambar panah yang melingkar kembali ke dirinya sendiri. "Untuk menenangkan entitas vektor yang mungkin tersinggung karena belokan kanannya tidak ada."

Beberapa pengemudi yang kebetulan lewat memperlambat laju kendaraan, menatap pemandangan aneh itu dengan campuran antara bingung dan geli. Seorang pengendara motor bahkan sempat bertanya, "Lagi syuting sinetron azab programmer, ya, Bu?"

Setelah simbol-simbol selesai digambar, Bu Siska mengambil peluitnya. "Sekarang bagian sinkronisasi!"

Ia mulai meniup peluit dengan ritme yang kompleks, kadang nada tinggi melengking (mewakili poligon?), kadang nada rendah bergetar (mewakili vektor?). Pak Tejo, mengikuti instruksi sebelumnya, menyalakan program visualisasi musik sederhana di laptopnya, menampilkan pola garis-garis abstrak yang berdenyut mengikuti irama peluit Bu Siska.

Anehnya, sesuatu tampak terjadi. Kedipan-kedipan visual di simpang itu tampak berkurang. Sebuah mobil yang separuh badannya tadi terlihat transparan, kini menjadi solid sepenuhnya. Rambu "Error 404" tiba-tiba berganti menjadi rambu "Belok Kiri Dapat Pahala" (meskipun itu juga tidak sepenuhnya benar secara peraturan lalu lintas). Tekstur aspal yang tadi *pixelated* kini terlihat lebih halus, seolah *anti-aliasing*-nya baru saja dinaikkan.

Ritual berlangsung selama hampir lima belas setengah menit. Ketika Bu Siska akhirnya berhenti meniup peluit dan Pak Tejo mematikan suara *startup* Jendela 95, suasana di simpang terasa... lebih normal. Masih sedikit membingungkan, tentu saja, karena desain awalnya memang sudah kacau. Tapi anomali grafis yang parah tampak mereda.

"Berhasil?" tanya Pak Tejo, tidak yakin.

"Untuk sementara," jawab Bu Siska, menyeka keringat di dahinya. "Defragmentasi itu tidak permanen, Pak. Data akan terfragmentasi lagi seiring waktu. Kita mungkin perlu melakukan ini secara berkala. Mungkin setiap bulan purnama, atau setiap kali ada pembaruan *firmware* kulkas pintar di sekitar sini."

Pak Tejo mengangguk. Ini bukan solusi permanen, tapi setidaknya sebuah resolusi sementara. Simpang Lima Belas Setengah mungkin akan selalu menjadi anomali, sebuah persilangan aneh antara dunia nyata dan *glitch* digital. Tapi setidaknya, untuk hari ini, mobil-mobil tidak lagi menembus trotoar, dan lampu lalu lintas menampilkan warna merah, kuning, hijau yang normal.

Dari warungnya, Jono sang kurir antar-dimensi tersenyum. "Akhirnya, alamat tujuan saya tidak bergeser lagi hari ini," gumamnya sambil menyesap kopi Pak Tejo yang resolusinya selalu konsisten.

Di Kota Piksellia, di Simpang Lima Belas Setengah, kehidupan kembali berjalan—meskipun dengan *frame rate* yang kadang masih sedikit drop saat jam sibuk. Algoritma aspal mungkin tak kunjung selesai, tapi setidaknya ia berjalan sedikit lebih mulus hari ini.

---
**Illustration:** "A middle-aged Indonesian man (Pak Tejo) wearing thick glasses taped together, excitedly pointing at a glitchy traffic sign that reads 'Error 404: Belok Kanan Not Found'. Next to him, a female traffic warden (Bu Siska) in uniform is using colorful chalk to draw complex geometric patterns and flowchart symbols directly onto the asphalt of a confusing intersection. In the background, a bright blue Indonesian food cart (gerobak bakso) is partially clipped through a lamppost, looking slightly transparent. Some cars in the distance appear subtly low-poly, with sharp edges."