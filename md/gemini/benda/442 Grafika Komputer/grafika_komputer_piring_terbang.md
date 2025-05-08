# Insiden Interpolasi Antar Dimensi di Langit Kriptografi

Renderina Pikseliawati sedang menyesap kopi instan rasa *mocha-polygon*-nya ketika anomali visual pertama kali terdeteksi di cakrawala Kota Kriptografi. Sebagai seniman grafis junior di Divisi Optimalisasi *Mesh* Departemen Keindahan Geometris Perkotaan, matanya terlatih untuk mengenali artefak render, *aliasing* yang tak diinginkan, dan *shader* yang gagal kompilasi. Namun, apa yang melayang di atas Gurun Poligon yang membentang di luar batas kota bukanlah kesalahan *rendering* biasa. Objek-objek itu... bergerigi. Sangat, sangat bergerigi.

Bentuknya menyerupai piringan klasik, tetapi seolah-olah dibuat oleh seorang desainer 3D pemula yang kehabisan anggaran poligon di tahun 1998. Sudut-sudutnya tajam, permukaannya datar tanpa gradasi halus, dan teksturnya tampak seperti resolusi rendah yang direntangkan paksa hingga pecah. Mereka bergerak dengan sentakan-sentakan kecil yang aneh, seolah-olah *keyframe* animasinya kurang atau *tweening*-nya diatur ke mode *linear* paling kasar. Anehnya, tak ada satupun algoritma penghalusan tepi yang tampak aktif pada objek-objek tersebut.

## ## Diagnosis Awal: Kesalahan Tekstur atau Invasi Beresolusi Rendah?

"Profesor Algebram!" Renderina berseru melalui komunikator internal kantor, nyaris menumpahkan kopi *mocha-polygon*-nya ke *tablet* Wacom edisi terbatas berukir rumus Bézier. "Anda harus melihat ini. Ada... ada *bug* visual masif di Sektor Langit 7G!"

Profesor Algebram Nusantara, kepala Divisi Optimalisasi *Mesh* dan seorang puritan *NURBS* (Non-Uniform Rational B-Splines) yang terkenal, muncul dari ruangannya dengan ekspresi wajah yang sama kakunya dengan model *wireframe* tanpa *subdivision*. Beliau adalah pria paruh baya dengan rambut yang ditata menyerupai kurva parametrik kompleks dan kacamata dengan lensa yang tampaknya memiliki pengaturan *anti-aliasing* sendiri.

"Bug visual, Pikseliawati?" dengusnya, mendekati jendela panorama kantor mereka yang menghadap Gurun Poligon. Matanya menyipit. "Omong kosong. Itu pasti ulah Studio Vektor Sebelah lagi. Selalu mencoba pamer dengan efek atmosferik murahan mereka. Lihat saja, tekstur langitnya bahkan tidak menggunakan *mipmapping* yang benar."

"Tapi, Profesor," Renderina menunjuk dengan jari gemetar, "Objek-objek itu... mereka solid. Dan bergerak mendekat. Dan... ya Tuhan, apakah itu *flat shading*?"

Profesor Algebram terbelalak. Kengerian estetika murni terpancar di wajahnya. "*Flat shading*? Di era *physically based rendering* ini? Barbar!" Beliau merogoh sakunya, mengeluarkan perangkat genggam yang menyerupai kalkulator ilmiah yang terlalu rumit. "Mari kita analisis *vertex normal*-nya. Ini tidak bisa dibiarkan. Ini penghinaan terhadap segala sesuatu yang mulus dan terinterpolasi dengan baik!"

Perangkatnya berbunyi bip-bip aneh saat mencoba memindai objek-objek bergerigi yang kini melayang semakin dekat, cukup dekat untuk melihat pantulan kasar matahari gurun di permukaan poli rendah mereka. "Data aneh," gumam Profesor. "Jumlah poligon per objek... di bawah seratus? Ini... ini primitif! Bahkan demo teknologi konsol permainan dari tiga dekade lalu lebih canggih!"

Tiba-tiba, salah satu piringan bergerigi itu memiringkan badannya dengan kaku, seperti objek 3D yang dirotasi pada satu sumbu tanpa *gimbal lock correction*. Sebuah panel persegi panjang terbuka di bagian bawahnya dengan suara *klik* digital yang mengingatkan pada efek suara *freeware* tahun 90-an. Seberkas cahaya berpiksel kasar menyorot ke tanah gurun di bawah.

"Mereka mau mendarat?" tanya Renderina, campuran antara takut dan geli.
"Mendarat? Dengan *collision detection* seburuk itu?" cibir Profesor Algebram. "Saya bertaruh mereka akan menembus geometri tanah jika tidak hati-hati. Lihat saja *bounding box*-nya, jelas tidak optimal."

## ## Perkenalan dengan Entitas Bersegi Banyak

Beberapa piringan bergerigi itu memang mendarat, atau lebih tepatnya, menancap beberapa sentimeter ke pasir Gurun Poligon dengan bunyi *thunk* yang kurang memuaskan. Debu beterbangan, tetapi anehnya, debu itu sendiri tampak sedikit... berpiksel.

Dari piringan utama, panel persegi panjang yang tadi terbuka kini menurunkan sebuah tanjakan yang juga sama kakunya. Turun dari tanjakan itu sesosok figur... atau kumpulan poligon yang membentuk figur. Tingginya sekitar satu setengah meter, berbentuk humanoid kasar dengan kepala berbentuk prisma segitiga, tubuh balok, dan lengan serta kaki silinder bersegi delapan. Seluruh permukaannya menampilkan *flat shading* yang sama menyakitkannya dengan piringan mereka.

Figur itu berjalan—atau meluncur kaku—mendekati batas Kota Kriptografi, berhenti tepat di depan medan gaya estetika tak kasat mata yang melindungi kota dari segala bentuk keburukan visual (dan kebetulan juga menahan badai pasir). Ia mengangkat lengan silindernya.

"Salam," sebuah suara datar, monoton, dan sedikit terdistorsi seperti suara dari *sound card* 8-bit keluar dari area kepala prisma segitiga itu. "Kami. Datang. Mencari. Kehalusan."

Profesor Algebram dan Renderina, bersama beberapa staf Divisi Optimalisasi *Mesh* lainnya yang kini berkumpul di jendela, saling pandang.

"Kehalusan?" ulang Renderina bingung.
"Mungkin maksudnya perdamaian?" tebak seorang staf.
"Tidak, tidak," Profesor Algebram menggelengkan kepala dengan serius. "Saya kenal sintaksis itu. Itu jargon *rendering*. Mereka benar-benar mencari kehalusan. *Smoothing groups*, *Phong shading*, *tessellation*!"

Profesor mengaktifkan sistem pengeras suara eksternal kantor. "Identifikasi dirimu, entitas poli rendah!" serunya, suaranya menggema melintasi gurun. "Dan demi *Gouraud*, aktifkan setidaknya *vertex coloring* dasar! Kalian menyakiti mata kami!"

Figur prisma itu sedikit memiringkan kepalanya. "Kami. Adalah. Kaum. Oktagon. Pelarian. Dari. Simulasi. Purba. Dimensi. Render. Awal."

"Simulasi Purba?" gumam Renderina. "Seperti... *game* lama?"
"Nama. Kapten. Oktahedron," lanjut suara monoton itu. "Kami. Lelah. Hidup. Dalam. Dunia. *Integer*. Kami. Rindu. *Floating. Point. Precision*. Kami. Ingin. Di-*shader*. Dengan. Benar."

Kapten Oktahedron menggerakkan lengannya yang lain, menunjuk ke arah menara-menara berkilauan Kota Kriptografi, yang fasadnya menampilkan refleksi *ray-tracing* *real-time* yang sempurna dan permukaan melengkung mulus hasil algoritma *subdivision surface* tercanggih.

"Kota. Kalian. Memiliki. *GPU*. Kuat. Algoritma. Halus. Kami. Minta. Akses. Ke. *Rendering. Farm*. Kalian. Untuk. Mencapai. Pencerahan. *Anti-Aliased*."

Keheningan canggung menyelimuti. Staf Divisi Optimalisasi *Mesh* tampak terkejut, bingung, sekaligus sedikit tersinggung.

"Minta akses?" Profesor Algebram mendengus marah. "Setelah muncul begitu saja dengan topologi seburuk ini? Apakah kalian sadar betapa tidak efisiennya *mesh* kalian? Terlalu banyak *vertex* yang tidak perlu di permukaan datar, dan terlalu sedikit di lekukan! Dan *UV mapping* kalian... jangan buat saya mulai bicara soal *UV mapping* kalian!"

## ## Negosiasi Estetika dan Ancaman Z-Fighting

Kapten Oktahedron tampak tidak terpengaruh oleh kritik pedas Profesor. "Topologi. Adalah. Relatif. Kehalusan. Adalah. Absolut. Kami. Butuh. *Shader*. Kompleks. *Bump. Mapping*. Mungkin. Sedikit. *Specular. Highlight*."

"Anda tidak bisa begitu saja menerapkan *shader* kompleks pada geometri sampah!" balas Profesor Algebram, wajahnya memerah karena indignasi teknis. "Sampah masuk, sampah keluar! Itu prinsip dasar grafika komputer! Tingkatkan dulu jumlah poligon kalian! Lakukan *retopology*! Pertimbangkan penggunaan *quads* daripada *tris* yang serampangan itu!"

Renderina mencoba menengahi. "Profesor, mungkin kita bisa kompromi? Bagaimana kalau kita tawarkan mereka *post-processing filter*? Sedikit *FXAA* atau *SMAA* mungkin bisa membantu menyamarkan sudut-sudut tajam mereka?"

"Filter murahan?" Profesor memandang Renderina seolah dia menyarankan menggunakan *Comic Sans* untuk dokumen resmi. "Itu hanya menipu mata! Itu bukan kehalusan sejati! Kehalusan sejati datang dari geometri yang elegan dan *shading* yang dihitung per-piksel!"

Di luar, Kapten Oktahedron tampaknya mulai tidak sabar. Ia memberi isyarat kaku kepada piringan-piringan bergerigi lainnya. "Jika. Negosiasi. Gagal. Kami. Paksa. Optimalisasi."

Tiba-tiba, piringan-piringan itu mulai bergerak lagi, kali ini membentuk formasi yang aneh di langit. Mereka terbang terlalu dekat satu sama lain, dan pemandangan mengerikan pun terjadi: *Z-fighting*. Permukaan dari satu piringan tampak berkedip-kedip saat bertabrakan secara digital dengan permukaan piringan lain dalam perebutan *depth buffer* yang sama. Efek visualnya sungguh memusingkan dan sangat tidak sedap dipandang.

"Mereka melakukan *Z-fighting*!" pekik seorang staf ngeri. "Mataku! *Depth precision*-nya pasti buruk sekali!"

"Ini ancaman!" seru Profesor Algebram. "Mereka mengancam kita dengan artefak *rendering*! Sungguh biadab!"

Kemudian, situasi memburuk. Piringan-piringan itu mulai memproyeksikan sesuatu ke dinding bangunan-bangunan di pinggir Kota Kriptografi. Bukan sinar penghancur, bukan pesan damai. Mereka memproyeksikan tekstur. Tekstur beresolusi sangat rendah. Gambar JPEG yang dikompresi berulang kali, pola *checkerboard* yang kabur, dan—yang paling mengerikan—tekstur kayu palsu dari aset *default* program 3D gratisan.

Warga Kota Kriptografi yang terbiasa dengan visual definisi ultra-tinggi mulai panik. Bukan karena takut invasi, tapi karena serangan estetika yang frontal. Beberapa bahkan dilaporkan mengalami mual visual dan sakit kepala *pixelated*.

"Cukup!" raung Profesor Algebram. "Ini sudah keterlaluan! Pikseliawati, siapkan Proyeksi Kurva Bézier Pertahanan! Kita akan tunjukkan pada mereka apa arti kehalusan sejati!"

## ## Penemuan Solusi di Tengah Kekacauan Geometris

Sementara Profesor Algebram sibuk menyiapkan proyektor pertahanan berbasis vektor (yang pada dasarnya menembakkan kurva-kurva matematika yang sangat halus ke arah musuh, dengan efek yang belum teruji), Renderina berpikir keras. Melawan poligon dengan kurva terasa... tidak efisien. Pasti ada cara lain.

Ia teringat sesuatu. Beberapa bulan lalu, Profesor Algebram sedang mengerjakan proyek sampingan yang sangat ambisius dan, terus terang, agak gila. Sebuah mesin *rendering* eksperimental yang disebut "Realitas Cair." Tujuannya bukan sekadar menghasilkan gambar realistis, tapi untuk secara aktif *membuat* realitas itu sendiri menjadi lebih... cair dan halus. Profesor mengklaimnya bisa menghaluskan sudut tajam pada tingkat kuantum, menginterpolasi celah dalam ruang-waktu, dan bahkan menerapkan *anti-aliasing* pada argumen filosofis. Proyek itu dihentikan karena dianggap "terlalu mulus untuk kebaikan umat manusia" dan memakan daya komputasi yang absurd.

"Profesor!" Renderina menyela persiapan peluncuran kurva. "Bagaimana dengan Realitas Cair?"

Profesor Algebram berhenti, tangannya membeku di atas tombol aktivasi proyektor Bézier. "Realitas Cair? Itu... itu berbahaya, Pikseliawati! Tidak stabil! Kita bahkan belum menguji efeknya pada materi dengan *topology* serendah... *itu*!" Ia menunjuk dengan jijik ke arah piringan yang sedang memproyeksikan tekstur bata berkualitas rendah ke Gedung Opera Parametrik kota.

"Tapi bukankah tujuannya menghaluskan segalanya?" desak Renderina. "Mereka *ingin* dihaluskan! Mungkin ini satu-satunya cara untuk memuaskan mereka tanpa harus mengajari mereka prinsip dasar *subdivision modeling*."

Profesor Algebram tampak ragu, jarinya mengetuk-ngetuk dagunya. Logika Renderina, meskipun lahir dari keputusasaan, secara teknis masuk akal. Menghadapi entitas yang mendambakan kehalusan absolut, memberikan kehalusan absolut mungkin adalah solusi paling langsung.

"Risikonya tinggi," gumam Profesor. "Jika *shader* cairnya lepas kendali, seluruh kota bisa berubah menjadi sup geometris yang mulus tanpa definisi. Tapi..." Matanya berkilat dengan semangat seorang ilmuwan gila yang diberi kesempatan untuk menyalakan penemuan terliarnya. "...potensi hasil visualnya bisa jadi... spektakuler."

"Kita harus memancing mereka ke Menara Rendering Utama," kata Renderina cepat. "Di sanalah inti prosesor Realitas Cair berada."

"Memancing mereka?" Profesor Algebram mengernyit. "Bagaimana caranya?"

Renderina tersenyum tipis. "Kita tawarkan apa yang paling mereka inginkan. Kita janjikan mereka... *demo reel*."

## ## Klimaks Mulus yang Menyilaukan

Menggunakan sistem pengeras suara lagi, Profesor Algebram, di bawah arahan Renderina, mengumumkan tawaran baru. "Kapten Oktahedron! Kami... mempertimbangkan kembali permintaan Anda. Sebagai itikad baik, kami akan memberikan demonstrasi kemampuan *rendering* kami di Menara Rendering Utama. Sebuah pratinjau... kehalusan tertinggi."

Di luar, Kapten Oktahedron dan piringan-piringannya berhenti memproyeksikan tekstur buruk. Ada jeda sejenak, seolah-olah AI primitif mereka sedang memproses tawaran itu.

"Demo. Reel?" suara monoton itu bertanya. "Dengan. *Bloom. Effect*? Dan. *Ambient. Occlusion*?"

"Tentu saja!" jawab Profesor Algebram, berusaha terdengar antusias meski hatinya menjerit ngeri membayangkan pemborosan sumber daya komputasi. "Dan... *motion blur* per-objek! Resolusi 8K! *HDR*!"

Tawaran itu tampaknya terlalu menggiurkan untuk ditolak oleh entitas yang terobsesi dengan grafis. Piringan-piringan bergerigi itu, dengan gerakan kaku mereka, mulai terbang perlahan menuju Menara Rendering Utama, sebuah struktur kristalin raksasa yang berdenyut dengan cahaya data di jantung Kota Kriptografi. Mereka melayang tepat di atas puncak menara, tempat emitor Realitas Cair disiapkan.

"Sekarang, Pikseliawati!" perintah Profesor Algebram dari ruang kontrol menara. "Aktifkan pada daya... katakanlah... 70%! Kita tidak ingin langsung mengubah mereka jadi puding kuantum!"

Renderina menekan tombol besar berlabel "AKTIVASI KEHALUSAN RADIKAL (GUNAKAN DENGAN HATI-HATI EKSTREM)".

Dari puncak menara, bukan sinar atau ledakan yang muncul, melainkan gelombang tak kasat mata yang menyebar ke udara. Saat gelombang itu menyentuh piringan-piringan bergerigi, sesuatu yang luar biasa terjadi. Sudut-sudut tajam mulai membulat. Permukaan datar mulai melengkung mulus. *Flat shading* yang mengerikan digantikan oleh gradasi *Phong* yang sempurna. Tekstur resolusi rendah mereka seolah-olah di-*upscale* oleh algoritma AI dewa, menjadi detail dan jernih.

Dalam hitungan detik, armada piringan terbang bergerigi itu berubah menjadi kumpulan objek metalik cair yang mengkilap sempurna, memantulkan langit Kota Kriptografi dengan *ray-tracing* yang tanpa cela. Mereka tidak lagi tampak seperti aset *game* tahun 90-an, melainkan seperti bola-bola krom cair yang mengambang anggun.

Kapten Oktahedron, atau bentuk baru yang diambil oleh kesadarannya, kini adalah sebuah bola oval metalik yang sangat halus. Sebuah suara baru, yang kaya, beresonansi, dan penuh gema halus (mungkin sedikit *reverb* digital ditambahkan oleh Realitas Cair), terdengar di udara.

"Kehalusan... Tercapai," desah suara itu, penuh kepuasan estetika. "Interpolasi... Sempurna. *Vertex normal*... Bersatu. Kami... Lengkap."

Bola-bola metalik cair itu mulai naik perlahan, memancarkan cahaya lembut yang menenangkan. Mereka tidak lagi bergerak kaku, melainkan melayang dengan keanggunan balerina digital. Mereka naik semakin tinggi, hingga akhirnya menghilang ke langit biru yang kini tampak sedikit lebih jernih, seolah-olah Realitas Cair juga sempat melakukan sedikit *color grading* pada atmosfer. Yang tersisa hanyalah aroma samar ozon dan udara yang terasa sedikit... ter-rasterisasi.

Di ruang kontrol, Renderina menghela napas lega. "Berhasil."

Profesor Algebram mendekati konsol, mengamati data *rendering* terakhir dari objek-objek yang menghilang. "Hmm," gumamnya sambil menyipitkan mata. "Berhasil, memang. Tapi lihat *specular map* pada Oktahedron yang sudah halus itu... sedikit terlalu seragam. Kurang variasi mikro-permukaan. Masih ada ruang untuk perbaikan."

Renderina hanya bisa tersenyum kecil. Setidaknya, tidak ada lagi *Z-fighting* di langit Kota Kriptografi. Untuk saat ini.

---
**Illustration:** "A low-polygon, jagged, flat-shaded flying saucer (looking like a bad 90s 3D model) hovering awkwardly next to a sleek, perfectly smooth, chrome sphere version of itself, bathed in a soft, ethereal light emanating from a crystalline tower labeled 'Realitas Cair Engine'. In the background, the hyper-realistic, geometrically perfect towers of Kota Kriptografi loom under a clear sky. The overall mood is absurdly serene yet technically bizarre."