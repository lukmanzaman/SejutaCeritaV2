# Algoritma Pelipatan Ruang dalam Sebuah Dompet Kulit Imitasi

Di sudut Laboratorium Simulasi Saku Universitas Tekno-Estetika Kembang Jepun, Profesor Argus Pikel sedang khusyuk menatap sebuah dompet kulit imitasi berwarna cokelat kusam yang tergeletak pasrah di atas meja logam dingin. Dompet itu, yang ia beri nama panggilan sayang Dompetius Kusut, tampak lelah setelah bertahun-tahun mengabdi. Namun, bagi Profesor Argus, Dompetius bukanlah sekadar wadah uang dan kartu; ia adalah sebuah mikrokosmos grafis yang kompleks, menunggu untuk di-render dan dioptimalkan. Asistennya, Siti Lumina, seorang mahasiswi tingkat akhir yang mengambil mata kuliah 'Pemodelan Poligonal Objek Sehari-hari Tingkat Lanjut', berdiri di sampingnya dengan ekspresi campuran antara kagum dan bingung—ekspresi standar bagi siapa saja yang bekerja dengan Profesor Argus lebih dari lima menit.

## Bab I: Inisialisasi Dompetius dan Masalah Tekstur Usang

"Lihat, Siti," Profesor Argus memulai, menunjuk ke arah Dompetius dengan ujung pen digital yang ujungnya berkedip hijau redup. "Perhatikan *texture mapping* pada permukaan kulit imitasinya. Resolusinya menurun drastis di area lipatan. Ini bukan sekadar aus, ini degradasi *mipmap* yang parah! Kita perlu menerapkan *anisotropic filtering* setidaknya 16x untuk mengembalikan kejayaannya."

Siti Lumina mengangguk pelan, mencoba menghubungkan istilah-istilah canggih itu dengan dompet bapuk di depannya. "Tapi, Prof... bukankah itu hanya... lecet?"

Profesor Argus mendecakkan lidahnya. "Lecet? Siti, itu adalah *artifacting* visual akibat kompresi data spasial yang berlebihan! Setiap goresan adalah *shader* yang gagal dieksekusi, setiap noda adalah *rendering artifact* dari interaksi dengan objek eksternal ber-poligon tinggi—seperti kunci motor atau koin seribu rupiah bergambar angklung."

Ia kemudian mengaktifkan Mesin Render Realitas Saku (MRRS), sebuah perangkat buatannya yang tampak seperti gabungan antara mesin fotokopi tahun 80-an dan pemanggang roti futuristik. Kabel-kabel berwarna-warni menjulur darinya, salah satunya terhubung ke sebuah sensor kecil yang ditempelkan dengan hati-hati ke permukaan Dompetius. Layar monitor di sebelah mesin mulai menampilkan citra 3D Dompetius yang berputar perlahan.

"Kita mulai dengan *scan* resolusi tinggi," gumam Profesor Argus, matanya berbinar. "Kita akan memetakan setiap *vertex*, setiap *polygon*, setiap *normal map* dari ekosistem Dompetius ini."

Di layar, model 3D dompet itu mulai terisi detail. Goresan-goresan tampak jelas, bahkan serat-serat benang jahitan di tepinya terlihat seperti jaring-jaring *wireframe* yang rumit.

"Polygon count-nya ternyata cukup tinggi untuk objek sekecil ini," komentar Siti, mulai terbawa suasana. "Terutama di bagian lipatan uang kertas."

"Tepat!" seru Profesor Argus. "Itu karena setiap lipatan menciptakan topologi baru. Dompet ini bukan sekadar objek statis, Siti. Ia adalah *procedurally generated landscape* yang terus berubah berdasarkan input data—yaitu, seberapa sering saya membukanya dan apa saja yang saya masukkan ke dalamnya."

## Bab II: Menjelajahi Kompartemen Data: Slot Kartu dan Kantung Koin

Dengan *scan* eksterior selesai, Profesor Argus mengarahkan sensor MRRS ke bagian dalam Dompetius. Ia membukanya dengan hati-hati, seolah sedang melakukan operasi bedah mikro pada artefak kuno.

"Sekarang, kita masuk ke level berikutnya: analisis *hierarchical data structure*," katanya, lebih pada dirinya sendiri. "Kompartemen-kompartemen ini adalah *nodes* dalam *scene graph* Dompetius."

Sensor diarahkan ke slot kartu pertama. Di layar, muncul visualisasi KTP Profesor Argus. Namun, ada yang aneh. Foto Profesor Argus di KTP digital itu tampak sedikit menyeringai.

"Prof," kata Siti ragu, "apakah foto KTP Anda memang... tersenyum seperti itu?"

Profesor Argus mendekatkan wajahnya ke layar. "Hmm, anomali. Mungkin *shader* emosinya mengalami *buffer overflow*. Atau mungkin ini efek *subsurface scattering* yang tidak terduga dari material kartu plastiknya. Kita catat ini sebagai *known bug*."

Mereka melanjutkan ke slot berikutnya. Kartu anggota perpustakaan desa Mawar Mekar, yang sudah tidak berlaku sejak lima tahun lalu. Di layar, kartu itu tampak normal, tetapi saat Profesor Argus mengklik ikon 'info', muncul metadata aneh: `Status: Aktif (Mode Baca-Saja Universal); Buku Terakhir Dipinjam: 'Manual Perawatan Mesin Waktu Skala Saku (Edisi Revisi)'; Denda Keterlambatan: 3.7 Quark Energi Negatif`.

"Ini... tidak mungkin benar," gumam Siti. "Setahu saya perpustakaan desa hanya punya koleksi novel roman dan buku resep."

"Ah, metadata tersembunyi!" seru Profesor Argus gembira. "Mungkin ada *steganography* tingkat lanjut yang disematkan dalam *barcode*-nya. Atau mungkin perpustakaan desa itu hanyalah *front-end interface* untuk sesuatu yang lebih... kompleks."

Mereka beralih ke kantung koin, sebuah ruang kecil yang ritsletingnya sedikit macet. Setelah sedikit perjuangan (yang di layar divisualisasikan sebagai *collision detection error* antara *mesh* ritsleting), kantung itu terbuka. Di dalamnya hanya ada tiga koin: dua koin seratus rupiah berwarna perak kusam dan satu koin lima ratus rupiah berwarna emas pudar.

MRRS memindai koin-koin itu. Di layar, model 3D koin tampak sangat sederhana, nyaris seperti objek *low-poly* dari game awal tahun 2000-an.

"Lihat *polygon count*-nya, Siti!" kata Profesor Argus, terdengar sedikit kecewa. "Sangat rendah! Bahkan tidak ada *bump mapping* yang layak. Koin-koin ini seperti aset *placeholder* yang lupa diganti oleh *developer*."

Namun, saat ia mencoba memperbesar tampilan salah satu koin seratusan, terjadi *glitch*. Koin itu tiba-tiba meregang secara vertikal, lalu memipih, sebelum akhirnya kembali ke bentuk semula dengan bunyi 'plink' digital yang samar.

"Interferensi kuantum?" tanya Siti.

"Atau mungkin hanya *floating-point inaccuracy* dalam kalkulasi *vertex position*," jawab Profesor Argus, sambil mencatat lagi. "Atau... mungkin koin ini memiliki properti *non-Euclidean geometry* pada skala mikro. Menarik!"

Yang lebih aneh adalah koin lima ratusan. Saat dipindai, MRRS menampilkan label: `Objek: Koin Keberuntungan Poligonal. Material: Logam Campuran + 0.001% Harapan Murni. Properti Khusus: +5 Keberuntungan saat Melempar Undian Parkir`.

"Sejak kapan koin punya *stat attributes*?" gumam Siti.

"Sejak kita memutuskan untuk melihat dunia melalui lensa *gamification* realitas, Siti," jawab Profesor Argus dengan senyum misterius.

## Bab III: Struk Belanja sebagai Catatan Temporal dan Kupon Kedaluwarsa sebagai Artefak Paradoks

Fokus beralih ke kompartemen utama tempat menyimpan uang kertas dan struk belanja. Profesor Argus menarik keluar selembar uang sepuluh ribu rupiah yang lecek dan beberapa lembar kertas struk yang terlipat tak beraturan.

MRRS memindai uang kertas itu. "Hmm, *texture resolution* pada gambar Kapitan Pattimura cukup baik," komentar Profesor Argus. "Tapi perhatikan *watermark*-nya. Jika kita terapkan filter *UV spectrum*, kita bisa melihat pola geometris tersembunyi. Mungkin semacam *DRM* fisik?"

Lalu ia mengambil selembar struk dari warung kopi 'Ngantuk Pagi'. Di layar, struk itu terbaca jelas: Kopi Hitam Gula Aren, Rp 15.000. Tanggal: Kemarin. Namun, saat Profesor Argus mengaktifkan fitur 'Analisis Prediktif Temporal', teks di struk itu berkedip dan berubah.

`Objek Proyeksi: Struk Belanja Masa Depan (Probabilitas 78.3%)`
`Item: Es Teh Manis Jumbo (Promo Beli 1 Gratis 0.5), Donat Antimateri Rasa Pandan`
`Total: 25 Kredit Interdimensional`
`Tanggal: Besok Lusa Pukul 14:32:07 GMT+7`

"Donat Antimateri?" Siti membaca dengan dahi berkerut. "Warung kopi 'Ngantuk Pagi' bahkan tidak punya donat biasa, Prof."

"Mungkin mereka akan ekspansi menu," jawab Profesor Argus santai. "Atau mungkin struk ini menangkap *echo temporal* dari transaksi paralel. Efek samping dari dompet yang terlalu sering berada dekat dengan Mesin Pembuat Kopi Bertenaga Lubang Cacing di kantin fakultas."

Struk lain, dari sebuah toko swalayan 'Serba Dijual Mart', menampilkan daftar belanjaan normal: sabun mandi, pasta gigi, mi instan rasa rendang sintentik. Namun, di bagian bawah, tercetak: `Poin Loyalitas Anda: -500. Status: Terlacak oleh Divisi Pencegahan Anomali Konsumen`.

"Minus lima ratus poin?" tanya Siti. "Bagaimana bisa?"

"Mungkin karena saya pernah mencoba membayar pakai Koin Keberuntungan Poligonal itu," gumam Profesor Argus. "Mereka tidak suka hal-hal yang tidak bisa di-scan *barcode*-nya."

Selanjutnya adalah tumpukan kupon diskon. Sebagian besar sudah kedaluwarsa bertahun-tahun lalu. Satu kupon menawarkan 'Potongan 10% untuk Pembelian Mesin Jahit Bertenaga Uap'. Kupon lain menjanjikan 'Gratis Satu Porsi Kentang Goreng Vektor di Restoran Cepat Saji PolyBurger'.

"Kentang Goreng Vektor?" ulang Siti. "Apakah itu kentang yang... tidak punya *pixel*?"

"Mungkin," jawab Profesor Argus. "Kentang yang didefinisikan oleh persamaan matematis, bukan *bitmap*. Pasti lebih renyah dan tidak berminyak. Sayang sekali kuponnya kedaluwarsa tahun 2019."

Tapi ada satu kupon yang paling aneh. Warnanya ungu pudar dengan tulisan emas yang hampir tak terbaca. Setelah MRRS melakukan *upscaling* dan *sharpening*, tulisannya terbaca: `KUPON SPESIAL: Tukarkan dengan Satu Pelukan Hangat dari Realitas Alternatif Terdekat. Syarat & Ketentuan Berlaku. Tidak Dapat Diuangkan atau Dirender Ulang`.

"Ini... agak menyentuh," kata Siti pelan.

"Tapi perhatikan *fine print*-nya," tunjuk Profesor Argus. Layar memperbesar tulisan super kecil di bagian bawah: `Peringatan: Dapat menyebabkan disosiasi ringan, kerinduan pada dunia yang tidak pernah ada, atau alergi terhadap paradoks temporal. Penukaran hanya berlaku di persimpangan antara Kemungkinan dan Ketiadaan, setiap Selasa ketiga di bulan yang tidak memiliki huruf 'R'`.

"Jadi, tidak akan pernah bisa dipakai," simpul Siti.

"Sebuah artefak paradoks yang sempurna," kata Profesor Argus puas. "Menambah nilai *lore* dari ekosistem Dompetius."

## Bab IV: Foto Misterius dan Kebenaran yang Ter-Render

Terselip di belakang slot kartu terakhir, ada selembar foto kecil, jenis foto instan yang warnanya sudah agak pudar. Foto itu menunjukkan Profesor Argus saat masih muda, berdiri di depan sebuah bangunan aneh yang tampak seperti persilangan antara observatorium dan kincir angin, tersenyum canggung. Di sampingnya berdiri... tidak ada siapa-siapa. Hanya ruang kosong yang aneh.

"Foto lama, Prof?" tanya Siti.

"Ya, dari masa studi S1 saya di Institut Teknologi Absurdistan," jawab Profesor Argus. "Gedung di belakang itu adalah Laboratorium Fisika Non-Sekuensial."

MRRS memindai foto itu. Awalnya tampak normal. Tapi kemudian, Profesor Argus mengaktifkan fitur 'Analisis Lapisan Tersembunyi'. Perlahan, di ruang kosong di sebelah Profesor Argus muda, sesosok figur mulai muncul, seperti *ghosting* pada layar CRT lama. Sosok itu samar, transparan, tetapi bentuknya cukup jelas: seorang wanita dengan rambut dikuncir kuda dan kacamata bulat besar, tersenyum lembut.

"Siapa itu, Prof?" tanya Siti terkejut.

Profesor Argus terdiam lama, menatap layar. Wajahnya menunjukkan ekspresi yang jarang terlihat: campuran antara nostalgia dan... *error message* internal?

"Itu... Elara," jawabnya pelan. "Teman sekelas. Ahli teori *string cheese*. Dia... menghilang saat eksperimen dengan *shader* realitas dimensi keempat."

"Menghilang?"

"Lebih tepatnya, dia berhasil me-render dirinya ke *layer* eksistensi yang berbeda," koreksi Profesor Argus. "Kami kehilangan jejaknya. Foto ini satu-satunya... *cache memory* fisik yang tersisa."

Tiba-tiba, layar MRRS berkedip liar. Data mulai mengalir tak terkendali. Model 3D Dompetius Kusut mulai bergetar hebat, *polygon*-nya meregang dan menyusut secara acak. Suara *static* keras memenuhi laboratorium.

"Apa yang terjadi, Prof?" seru Siti panik.

"Sepertinya... analisis foto itu memicu *cascade failure*!" jawab Profesor Argus, berusaha mengendalikan MRRS. "Data Elara... mungkin bertindak sebagai *seed* untuk *procedural generation* yang tidak stabil!"

Di layar, citra Dompetius Kusut meledak menjadi hujan *pixel* warna-warni, lalu menyatu kembali menjadi bentuk yang berbeda. Bukan lagi dompet, tapi sebuah... portal kecil yang berputar, memancarkan cahaya ungu lembut, seperti kupon diskon pelukan realitas alternatif.

"Mesinnya... mencoba me-render portal?" tanya Siti tak percaya.

"Bukan," kata Profesor Argus, matanya melebar saat ia membaca log *error* yang muncul cepat di layar. "Bukan mesinnya. Ini... Dompetius sendiri."

Log *error* terakhir menampilkan pesan: `SYSTEM ALERT: Wallet Entity 'Dompetius Kusut' (UID: DK-ARGUS-001) attempting dimensional fold. Reason: Excessive data accumulation from non-standard reality streams. Core program 'PocketReality.dll' corrupted by paradox artifact (Coupon_AltHug_ID: PARADOX-PURPLE). Initiating emergency data offload protocol... Target: Nearest compatible cognitive matrix.`

Sebelum Siti sempat bertanya apa artinya 'cognitive matrix', cahaya ungu dari portal di layar melonjak, menyelimuti sensor MRRS, dan menjalar melalui kabel ke... kepala Profesor Argus.

Profesor Argus tersentak, matanya terbelalak, lalu terkulai lemas di kursinya.

Siti berteriak memanggil namanya, tapi Profesor Argus tidak merespons. Di layar, portal itu menghilang, digantikan oleh citra Dompetius Kusut yang tenang, namun kini tampak sedikit lebih... penuh. Seolah baru saja menerima *update firmware* yang sangat besar.

## Bab V: Kompilasi Akhir dan Sebuah Dompet yang Berisi Kesadaran

Siti memeriksa Profesor Argus. Nafasnya teratur, tapi ia tampak tertidur sangat pulas. Siti menatap layar MRRS, lalu ke Dompetius Kusut yang tergeletak diam di meja. Perlahan, ia mengambil dompet itu. Rasanya sedikit lebih berat dari sebelumnya.

Dengan ragu, ia membukanya. Isinya tampak sama: KTP, kartu perpustakaan, koin *low-poly*, struk aneh, kupon paradoks, foto pudar. Tapi saat ia menyentuh KTP Profesor Argus, ia bersumpah merasakan getaran samar, dan seolah mendengar suara Profesor Argus bergumam di benaknya, *"Jangan lupa defragmentasi slot kartu setiap minggu, Siti..."*

Ia melihat foto pudar itu lagi. Sosok Elara kini tampak sedikit lebih jelas, dan di ruang kosong di sebelahnya... kini ada siluet samar Profesor Argus muda, seolah baru saja di-*paste* ke dalam gambar.

Dompetius Kusut bukan sekadar mikrokosmos grafis. Entah bagaimana, melalui eksperimen gila Profesor Argus, dompet kulit imitasi itu telah menjadi wadah—sebuah *hard drive* portabel untuk data realitas alternatif, kenangan yang ter-render, dan sekarang... mungkin sebagian dari kesadaran penciptanya.

Siti Lumina menutup Dompetius Kusut dengan hati-hati. Ia menatap Profesor Argus yang tertidur, lalu ke mesin MRRS yang kini menampilkan *screensaver* default: ikan koi digital berenang di antara *wireframe* tak berujung.

Pekerjaan rumahnya untuk mata kuliah 'Pemodelan Poligonal Objek Sehari-hari Tingkat Lanjut' tiba-tiba terasa jauh lebih rumit. Mungkin ia hanya akan memodelkan tempat pensil saja. Lebih aman.

Sementara itu, di dalam lipatan ruang-waktu saku Dompetius Kusut, sebuah kesadaran baru mulai mengorganisir data. Profesor Argus, atau setidaknya versi *cache*-nya, mulai menganalisis *metadata* Koin Keberuntungan Poligonal, bertanya-tanya apakah +5 Keberuntungan itu cukup untuk membantunya menemukan jalan kembali ke *layer* realitas utama. Atau setidaknya, cukup untuk mendapatkan diskon di warung kopi yang menjual donat antimateri itu. Render kehidupan barunya baru saja dimulai.

---
**Illustration:** "A detailed, slightly grimy faux leather wallet (Dompetius Kusut) lies open on a metal lab table under the beam of a strange scanning device (MRRS). Inside the wallet, instead of normal contents, we see miniature, glowing, glitching representations: an ID card photo where the person is subtly winking with digital artifacts around the eye, low-polygon coins shimmering oddly, a receipt displaying futuristic items like 'Antimatter Donut', and a strange purple coupon emitting faint paradoxical energy waves. In the background, the eccentric Professor Argus Pikel looks intently at a monitor displaying a chaotic 3D render of the wallet's interior landscape, filled with technical jargon and error messages."