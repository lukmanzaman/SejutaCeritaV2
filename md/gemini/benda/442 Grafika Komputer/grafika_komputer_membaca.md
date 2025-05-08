# Kronik Kelurahan Render Bawah

Pak Sardono Piksel, seorang pensiunan ahli tipografi yang menemukan manual perangkat lunak grafika 3D antik di pasar loak, kini mendedikasikan sisa hidupnya untuk membaca dunia melalui kacamata resolusi rendah dan poligon kasar. Baginya, Kelurahan Render Bawah bukanlah sekadar tempat tinggal, melainkan sebuah adegan digital yang butuh banyak optimasi. Kisah ini mengikuti usahanya yang sia-sia namun tulus untuk 'men-debug' realitas sehari-hari, dari tekstur lontong sayur hingga *framerate* layang-layang yang tersangkut.

## Bab Satu: Kalibrasi Pagi dan Isu Aliasing Trotoar

Matahari pagi di Kelurahan Render Bawah, bagi kebanyakan orang, adalah pemandangan biasa. Kuning hangat, menyinari atap-atap seng dan jemuran batik yang berkibar malas. Tapi bagi Pak Sardono Piksel, matahari pagi adalah *directional light source* utama yang *render pass*-nya kadang terasa agak lambat. Ia berdiri di teras rumah mungilnya, memicingkan mata, bukan karena silau, tapi karena sedang menilai kualitas *anti-aliasing* pada tepi bayangan pagar bambu tetangganya.

"Hmm, *jaggies*," gumamnya sambil mengelus dagu. "Perlu *supersampling* setidaknya 4x ini, kalau tidak mau merusak pemandangan." Tentu saja, tidak ada yang bisa ia lakukan soal itu, kecuali mungkin menyarankan pada Pak RT untuk mengadakan rapat tentang "Peningkatan Kualitas Visual Lingkungan Berbasis Komputasi Grafis"—sebuah usulan yang pernah ia ajukan dan ditanggapi dengan tatapan kosong serta anggukan sopan yang jelas-jelas berarti "Bapak ini kenapa, ya?".

Pak Sardono memulai ritual paginya: inspeksi visual lingkungan sekitar. Ia berjalan pelan menyusuri gang sempit di depan rumahnya. Langkahnya terhenti di depan sebuah retakan di permukaan jalan aspal. Ia berjongkok, mengamati retakan itu dengan saksama seolah sedang memeriksa *wireframe* model 3D yang korup.

"Struktur *mesh*-nya tidak rapi," keluhnya pada seekor kucing belang tiga yang kebetulan lewat. Kucing itu mengeong sekali, yang diinterpretasikan Pak Sardono sebagai persetujuan atas analisis teknisnya. "Lihat, kan? *Vertex* di sini jelas *out of place*. Perlu di-*tweak* manual ini." Ia mengeluarkan buku catatan kecil dan pensil dari saku kemeja batiknya, mulai menggambar diagram topologi retakan aspal tersebut, lengkap dengan panah-panah bertuliskan "geser vertex ke Z-axis positif" atau "perbaiki *edge flow*."

Perjalanannya berlanjut ke ujung gang, tempat trotoar utama dimulai. Di sinilah masalah visual yang lebih serius muncul. Tepi trotoar yang tidak rata dan sedikit bergelombang adalah sumber kekesalan visual harian Pak Sardono.

"Ya ampun, *aliasing*-nya!" serunya lirih, cukup keras untuk didengar oleh Ibu Parmi yang sedang menyapu halaman warungnya di seberang jalan. Ibu Parmi hanya tersenyum maklum. Pak Sardono dan istilah-istilah anehnya sudah menjadi bagian dari kolorit pagi Kelurahan Render Bawah.

"Ini pasti karena resolusi *render target*-nya terlalu rendah," lanjut Pak Sardono, lebih pada dirinya sendiri. "Atau mungkin algoritma *anti-aliasing*-nya pakai metode *nearest neighbor* murahan. Harusnya pakai FXAA atau TAA biar lebih mulus." Ia berjalan di tepi trotoar dengan hati-hati, seolah takut kakinya akan 'terjebak' di antara piksel-piksel bergerigi yang hanya ada dalam persepsinya.

Ia lalu berhenti di depan warung Mbak Retno Raster, tujuan utamanya setiap pagi untuk secangkir kopi dan sepiring *overlay*, eh, maksudnya, sarapan.

## Bab Dua: Warung Mbak Retno dan Diskusi Tekstur Lontong

Warung Mbak Retno Raster adalah sebuah oasis kewarasan di tengah lanskap mental Pak Sardono yang penuh *glitch*. Mbak Retno, wanita paruh baya dengan senyum sabar dan celemek bergambar motif *bitmap* bunga-bunga (ironi yang luput dari perhatian Pak Sardono), selalu menyambutnya dengan hangat.

"Pagi, Pak Sardono! Kopi hitam biasa?" sapa Mbak Retno sambil mengelap meja kayu yang permukaannya, menurut Pak Sardono, memiliki *normal map* yang cukup menarik.

"Pagi, Mbak Retno. Iya, kopi hitam satu. Gulanya tolong di-*render* terpisah, ya," jawab Pak Sardono, duduk di bangku panjang.

Mbak Retno, yang sudah hafal kamus Pak Sardono, hanya mengangguk dan meletakkan dua bungkus gula sachet di samping cangkir kosong. "Lontong sayurnya sekalian, Pak? Hari ini tekstur labu siamnya bagus, tidak terlalu *low-poly*." Mbak Retno kadang mencoba menggunakan istilah Pak Sardono, meski seringkali salah konteks, sebagai bentuk keramahan.

Pak Sardono tersenyum tipis. "Wah, bagus kalau begitu. Kemarin saya perhatikan *UV mapping* pada kerupuknya agak meregang di bagian pinggir. Semoga hari ini *texture artist*-nya lebih teliti."

Mbak Retno hanya terkekeh sambil menyajikan kopi panas. "Yang masak masih sama kok, Pak. Mungkin kemarin *cahaya dapurnya* lagi kurang pas aja."

Sarapan disajikan. Sepiring lontong sayur mengepul. Pak Sardono mengambil sendok, namun tidak langsung makan. Ia mengamati piring itu dengan intensitas seorang *quality assurance tester* yang mencari *bug* visual.

"Hmm," ia bergumam. "Kuah santannya... *specular highlight*-nya agak terlalu tajam. Mungkin *roughness map*-nya perlu diatur sedikit. Dan lihat ini," ia menunjuk sepotong tahu goreng. "Ada sedikit *artifacting* di bagian tepinya. Mungkin efek *ambient occlusion*-nya kurang presisi."

Mbak Retno yang sedang melayani pelanggan lain hanya melirik sekilas. "Dimakan saja, Pak. Keburu dingin nanti *rendering*-nya."

Pak Sardono akhirnya mulai makan, meskipun setiap suapan diiringi analisis mental tentang "komposisi material PBR (Physically Based Rendering)" dari setiap komponen lontong sayur tersebut. Ia mengunyah perlahan, seolah sedang memproses data piksel demi piksel. "Rasa gurihnya ini... pasti dari *shader node* khusus," pikirnya dalam hati.

Di tengah kunyahannya, masuklah Adik Vektor. Seorang remaja tanggung berseragam SMP, lengkap dengan kacamata tebal dan tas ransel yang menggembung penuh buku (dan mungkin satu-dua *graphic tablet* bekas). Adik Vektor adalah satu-satunya orang di kelurahan yang sedikit banyak *mengerti*—atau setidaknya *mengira* ia mengerti—apa yang dibicarakan Pak Sardono.

"Pagi, Pak De Sardono! Pagi, Mbak Retno!" sapanya ceria.

"Pagi, Dik Vektor," jawab Pak Sardono. "Baru berangkat sekolah?"

"Iya, Pak De. Eh, Pak De lagi *nganalisis* sarapan ya?" tanya Adik Vektor sambil memesan teh manis. "Kemarin saya baca artikel baru lho, Pak De, soal *path tracing* waktu nyata. Katanya bisa bikin *global illumination* jadi super realistis! Bayangin aja, cahaya matahari mantul dari kuah lontong ini terus kena ke kerupuk, warnanya jadi agak kuning gitu, semua dihitung presisi!"

Mata Pak Sardono berbinar, namun pemahamannya agak melenceng. "*Path tracing*? Melacak jalur? Maksudmu kita harus mengikuti jejak setiap foton cahaya dari matahari sampai ke piring ini?" Ia menatap keluar jendela, mencoba melihat 'jalur' cahaya matahari. "Wah, repot sekali itu. Pasti butuh *CPU cycles* yang banyak. Pantas saja kadang pagi terasa agak *laggy*."

Adik Vektor mencoba menjelaskan lebih lanjut tentang algoritma Monte Carlo dan *ray bouncing*, tapi Pak Sardono sudah terlanjur membayangkan kurir-kurir kecil berseragam foton mengantarkan cahaya ke setiap objek di dunia. Konsep itu membuatnya semakin yakin bahwa realitas adalah simulasi grafis yang kompleks, meski kadang kurang optimal.

## Bab Tiga: Insiden Papan Reklame dan Upaya Debugging Realitas

Beberapa hari kemudian, sebuah peristiwa mengguncang persepsi visual Pak Sardono. Di persimpangan jalan utama kelurahan, sebuah papan reklame digital baru dipasang. Besar, terang, dan menampilkan iklan sirup rasa buah naga dengan warna-warna yang menurut Pak Sardono "keluar dari *gamut* sRGB standar."

Pak Sardono berdiri terpaku di depan papan reklame itu selama hampir setengah jam, mengabaikan klakson motor dan tatapan heran orang-orang. Ia mengamati transisi antar gambar, pergantian teks, dan terutama, gradasi warna pada gambar buah naga yang menurutnya "memiliki *banding artifact* yang memalukan untuk ukuran *display* sebesar ini."

"Resolusi teksturnya jelas tidak sesuai dengan ukuran *viewport*," gumamnya sambil mencatat di buku kecilnya. "Dan *bit depth* warnanya ini... mencurigakan. Jangan-jangan hanya 8-bit per *channel* tapi di-*dither* dengan buruk."

Ia merasa terpanggil. Sebagai seorang 'pengamat kualitas grafis' senior di Kelurahan Render Bawah, ia tidak bisa membiarkan 'polusi visual' ini begitu saja. Ia harus melakukan sesuatu. Ia harus men-*debug* papan reklame ini.

Tentu saja, ia tidak bisa begitu saja membongkar panel LED raksasa itu. Maka, ia memutuskan untuk melakukan *debugging* dari jarak jauh, dengan metode yang hanya masuk akal dalam kerangka berpikirnya.

Pertama, ia mencoba "mengatur *white balance*" dengan memegang selembar kertas putih HVS di depan matanya sambil memandang papan reklame. Hasilnya nihil, kecuali tatapan semakin heran dari pengendara yang lewat.

Kedua, ia mencoba "menurunkan *brightness* dan *contrast*" dengan menyipitkan mata sekuat tenaga. Ini hanya membuatnya pusing.

Ketiga, terinspirasi oleh konsep *shader programming*, ia mencoba 'mengirimkan instruksi' ke papan reklame itu. Ia berdiri tegak, mengambil napas dalam-dalam, lalu membisikkan perintah-perintah imajiner: "*set pixel_color = clamp(pixel_color, 0.0, 1.0); apply_gamma_correction(2.2); reduce_saturation(0.1);*"

Papan reklame itu tetap menampilkan iklan sirup buah naga dengan warna menyilaukan yang sama. Pak Sardono menghela napas kecewa. "Sepertinya *driver* grafisnya tidak responsif," simpulnya.

Kegagalannya dengan papan reklame tidak menyurutkan semangat *debugging*-nya. Ia mengalihkan perhatian pada masalah-masalah 'grafis' lain di kelurahan. Ia mencoba "memperbaiki *collision detection*" antara gerobak bakso dan lubang di jalan dengan menumpuk beberapa batu bata di sekitar lubang (yang malah membuat gerobak bakso nyaris terbalik).

Ia juga mencoba "mengoptimasi *level of detail* (LOD)" pada pohon beringin tua di alun-alun. Ia berpendapat pohon itu terlalu detail jika dilihat dari jauh, menghabiskan "sumber daya *rendering*" yang tidak perlu. Solusinya? Ia meminjam galah panjang dari hansip dan mencoba merontokkan daun-daun di cabang terluar agar terlihat lebih 'simple' dari kejauhan. Aksi ini segera dihentikan oleh hansip yang sama, yang menjelaskan dengan sabar bahwa pohon beringin memang seharusnya rindang.

"Tapi Pak Hansip," protes Pak Sardono, "kalau dari jarak 100 meter, kita tidak perlu melihat setiap helai daun! Cukup *billboard sprite* atau model *low-poly* saja sudah cukup! Ini pemborosan *polygon budget*!"

Hansip itu hanya bisa menggaruk kepala yang tidak gatal.

## Bab Empat: Festival Kelurahan dan Overload Sensorik

Puncak dari petualangan grafis Pak Sardono terjadi saat festival tahunan Kelurahan Render Bawah. Alun-alun diubah menjadi lautan manusia, lampu warna-warni, suara musik dangdut dari pengeras suara yang pecah, dan aroma sate ayam bercampur kembang api. Bagi orang normal, ini adalah kemeriahan. Bagi Pak Sardono, ini adalah mimpi buruk *rendering*.

"Terlalu banyak *draw call*!" keluhnya pada Mbak Retno yang kebetulan juga hadir, berjualan es teh di pojok alun-alun.

"Apanya yang banyak, Pak?" tanya Mbak Retno sambil menyerahkan segelas es teh.

"Semuanya! Lihat kerumunan ini! *Instance rendering*-nya pasti kacau. Dan lampu kelap-kelip itu! *Shader*-nya pasti kompleks sekali. Belum lagi *particle effects* dari kembang api dan konfeti itu!" Pak Sardono menunjuk ke udara, di mana sisa-sisa kertas konfeti berwarna-warni melayang turun. "Jumlah partikel per emitternya terlalu tinggi! Ini bisa menyebabkan *framerate drop* parah!"

Mbak Retno hanya tersenyum. "Rame ya, Pak? Namanya juga pesta rakyat."

Pak Sardono mencoba menikmati suasana, tapi otaknya terus-menerus menganalisis. Suara musik yang terlalu keras ia anggap sebagai "audio *clipping*". Penari jaipong di panggung ia lihat sebagai "animasi *skeletal* dengan *skinning weight* yang butuh penyesuaian". Bahkan balon gas yang dijual di pinggir jalan ia kritik karena "kurang *subsurface scattering*, jadi kelihatan terlalu plastik."

Semakin malam, semakin ramai, semakin terang, semakin bising. Sensorik Pak Sardono mulai *overload*. Ia merasa pusing. Pandangannya mulai kabur, tapi bukan kabur biasa. Ia mulai melihat dunia dalam bentuk *wireframe*. Garis-garis hijau tipis membentuk kerangka manusia, bangunan, pohon, bahkan gelas es teh di tangannya. Wajah Mbak Retno menjadi jaring-jaring poligon tanpa tekstur.

"Wah... wah... ini tidak benar," bisiknya panik. "Kenapa mode *debug view*-nya aktif sendiri? Saya tidak menekan F3!" Ia mencoba mengucek matanya, berharap bisa kembali ke mode *shaded view*, tapi dunia tetap terlihat seperti sketsa teknis 3D.

Ia merasa perlu mencari "panel kontrol" atau "menu pengaturan grafis" realitas ini. Ia mulai berjalan limbung di antara kerumunan, mencari sesuatu yang tampak seperti tombol atau layar tersembunyi. Orang-orang menatapnya aneh saat ia meraba-raba dinding panggung atau mencoba 'mengklik' tombol pada tiang lampu.

"Dimana *render settings*-nya?" tanyanya pada seorang penjual kerak telor, yang hanya mengangkat bahu sambil terus mengipasi arangnya.

Akhirnya, ia terduduk lemas di bawah pohon beringin (yang kini tampak seperti kumpulan garis hijau rumit). Kepalanya berdenyut. Dunia *wireframe* berputar di sekelilingnya. Ia merasa tersesat dalam *viewport* realitas yang rusak.

## Bab Lima: Resolusi Analog dan Font Bervariasi

Mbak Retno, yang melihat Pak Sardono tampak pucat dan kebingungan, menghampirinya. Ia membawa bukan es teh, tapi sebuah buku cerita bergambar anak-anak yang sampulnya sudah agak kusam, yang ia temukan di lapak loak tadi sore.

"Pak Sardono kenapa? Pusing ya?" tanyanya lembut. "Ini, coba lihat ini. Mungkin bisa sedikit mengalihkan pikiran." Ia menyerahkan buku itu.

Pak Sardono menerima buku itu dengan tangan sedikit gemetar. Pandangannya perlahan mulai kembali normal, *wireframe* memudar digantikan warna dan tekstur—meski masih terasa sedikit 'berisik' oleh *noise* kelelahan. Ia membuka buku itu secara acak. Halamannya berisi ilustrasi sederhana seekor kancil dan buaya, serta teks cerita dengan huruf cetak yang jelas.

Ia mulai membaca. Bukan menganalisis *kerning* atau *leading* seperti dulu saat masih menjadi tipografer, tapi benar-benar membaca ceritanya. Kata demi kata. Kalimat demi kalimat. Ia fokus pada tinta hitam di atas kertas kekuningan. Pada alur cerita sederhana tentang kecerdikan si kancil.

Tidak ada piksel yang perlu dihitung. Tidak ada poligon yang perlu dioptimasi. Tidak ada *shader* yang perlu di-*compile*. Hanya ada huruf, gambar, dan imajinasi yang terbangun dari kombinasi keduanya. Ini adalah 'grafika' yang berbeda. Grafika analog.

Ia membaca halaman demi halaman, perlahan-lahan tenggelam dalam narasi. Kebisingan festival seolah meredup. Kepadatan visual alun-alun tergantikan oleh dunia sederhana di dalam buku. Ia merasakan ketenangan yang sudah lama tidak ia rasakan sejak menemukan manual 3D terkutuk itu. Ini adalah resolusi yang berbeda. Resolusi cerita, resolusi makna.

Setelah beberapa saat, ia menutup buku itu sambil tersenyum tipis. Ia merasa lebih baik. Dunia di sekitarnya masih tampak seperti dunia yang sama—ramai, berwarna-warni, kadang sedikit 'burik' di beberapa sudut—tapi tekanannya terasa berkurang.

"Terima kasih, Mbak Retno," katanya tulus. "Buku ini... *rendering*-nya sangat efisien."

Mbak Retno tersenyum lega. "Syukurlah kalau Bapak suka."

Pak Sardono tidak serta-merta sembuh dari obsesi grafisnya. Kelurahan Render Bawah mungkin akan selalu menjadi dunia digital yang belum sempurna di matanya. Tapi malam itu, sambil memegang buku cerita anak-anak, ia menemukan apresiasi baru untuk 'teknologi' yang lebih tua.

Ia menatap huruf-huruf di sampul buku itu. "Hmm," gumamnya pada diri sendiri, kali ini dengan nada lebih tenang. "Font ini... sepertinya menggunakan *outline vector* yang cukup rapi. Lihat lekukan huruf 'K'-nya, *bezier curve*-nya halus sekali."

Setidaknya, kali ini, analisis grafisnya kembali ke ranah yang lebih ia kenal: dunia huruf dan cetak. Sebuah langkah kecil kembali ke 'realitas' analog, meski tetap dengan terminologi digitalnya yang unik. Mungkin besok ia akan mulai menganalisis *anti-aliasing* pada cetakan koran pagi.

---
**Illustration:** "A slightly bewildered elderly Indonesian man (Pak Sardono Piksel) wearing batik, crouching on a cracked asphalt street, meticulously drawing diagrams of the crack in a small notebook, labeling parts with arrows saying 'Tweak Vertex Z+' and 'Fix Edge Flow'. A curious striped cat watches him nearby. The setting is a typical Indonesian neighborhood street with visible pixelated/jagged edges on distant objects like rooftops and power lines, subtly representing his perception."