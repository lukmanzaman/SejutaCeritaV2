# Algoritma Pencarian Jodoh Berbasis Poligon Kasar

Pak Bramantyo Kuncoro adalah pria yang sangat menghargai kejernihan visual. Di Kota Megapoligon, tempat tinggalnya, obsesi ini bukan hal aneh. Kota itu sendiri tampak seperti hasil renderan—terkadang dengan resolusi tinggi memanjakan mata, di lain waktu, terutama saat anggaran kota menipis menjelang akhir tahun fiskal, beberapa sudut kota tampak agak... *pixelated*. Suatu pagi yang cerah dengan *anti-aliasing* tingkat dewa, Pak Bramantyo menerima sebuah amplop berwarna biru langit digital (kode hex #87CEEB, menurutnya) dengan stempel resmi Perusahaan Renderisasi Sentosa, cabang pemerintahan yang mengurusi estetika urban. Isinya adalah sebuah angket: Kuesioner Optimalisasi Vektor Kehidupan, atau KOVK.

## ## Bab Satu: Kedatangan Formulir Aneh Berwarna Biru Langit Digital

Pak Bramantyo membuka amplop itu dengan hati-hati, seolah takut merusak *mesh* kertasnya. KOVK ini bukanlah angket biasa. Pertanyaannya dimulai dengan standar: Nama, Alamat Voxel Tinggal, Tingkat *Shader* Pendidikan Terakhir. Namun, segera meluncur ke wilayah yang... tak terduga.

"Pertanyaan 4: Seberapa sering Anda mengalami *Z-fighting* dalam hubungan interpersonal Anda? (Skala 1-10, 1=Tidak Pernah, 10=Setiap interaksi adalah perebutan *depth buffer*)"

Pak Bramantyo mengernyit. *Z-fighting*? Itu kan artefak visual ketika dua poligon berebut untuk ditampilkan di kedalaman yang sama. Bagaimana ini berlaku pada hubungan... Ah, mungkin maksudnya konflik prioritas? Ia ragu-ragu mengisi angka 3. Hubungannya dengan tetangga sebelah, Bu Menik Pemilik Warung Kelontong Dengan Pencahayaan Global Yang Buruk, memang kadang sedikit tumpang tindih soal batas jemuran.

Pertanyaan berikutnya lebih aneh lagi.

"Pertanyaan 7: Pilih preferensi *Texture Filtering* Anda untuk permukaan emosi: a) Bilinear (Agak kabur tapi halus), b) Trilinear (Transisi lebih mulus), c) Anisotropic x16 (Detail terjaga bahkan dari sudut pandang ekstrem)."

Pak Bramantyo termenung. Emosinya selama ini terasa cukup detail, bahkan saat dilihat dari sudut pandang orang lain yang seringkali ekstrem. Ia memilih (c) Anisotropic x16, merasa itu paling mewakili kejujuran visual perasaannya. Ada juga pertanyaan tentang tingkat *Level of Detail* (LOD) yang diinginkan untuk kenangan masa lalu (ia memilih LOD tertinggi, tentu saja, detail itu penting), dan apakah ia lebih menyukai *ray tracing* atau *rasterization* untuk menentukan jalur takdirnya. Ia memilih *ray tracing*, terdengar lebih canggih dan akurat secara fisik, meskipun ia tidak yakin apa implikasinya pada jadwal pengambilan sampah mingguan.

Sebuah pertanyaan kecil di bagian akhir tampak hampir seperti catatan kaki: "Apakah Anda memiliki preferensi spesifik terkait algoritma *anti-aliasing* yang diterapkan pada objek bergerak di sekitar Anda?" Pak Bramantyo, sebagai purist visual, tentu punya. Ia menulis dengan jelas: "FXAA itu pemborosan sumber daya dan sering membuat blur yang tidak perlu. SSAA 4x adalah standar minimal untuk kenyamanan visual." Ia membubuhkan tanda tangan digitalnya (yang tentu saja berupa vektor SVG presisi tinggi) dan mengirimkannya kembali melalui Pos Kilat Digital Berkecepatan Cahaya (sedang ada promo diskon *bandwidth*).

## ## Bab Dua: Glitch Pertama dalam Matriks Kehidupan Sehari-hari

Beberapa hari setelah mengirim KOVK, Pak Bramantyo mulai melihat keanehan. Pertama kali terjadi saat ia membeli sarapan di warung Bu Menik. Biasanya, lontong sayur Bu Menik memiliki tekstur kuah santan yang kaya dan kompleks. Hari itu, kuahnya tampak... datar. Seperti tekstur resolusi rendah yang di-render cepat karena keterbatasan VRAM.

"Bu Menik, ini kuahnya kok agak... *low-poly*?" tanya Pak Bramantyo sambil mengaduk-aduk curiga.

Bu Menik, yang sedang menghitung uang kembalian dengan gerakan patah-patah seperti animasi *stop-motion* dengan *frame rate* rendah, hanya menatapnya kosong. "Prioritas rendernya lagi dioptimalkan, Pak," jawabnya datar, suaranya sedikit ber-artefak kompresi audio. "Sesuai preferensi rata-rata *vertex* warga."

Pak Bramantyo membayar dengan perasaan tidak nyaman. Sepanjang jalan pulang, ia memperhatikan hal-hal lain. Seekor kucing yang berlari melintas tampak meninggalkan jejak *motion blur* yang berlebihan, tidak natural. Pohon angsana di tikungan jalan daunnya tampak bergerigi di tepinya, jelas sekali *aliasing*-nya parah. Ini bukan MSAA, ini bahkan mungkin bukan FXAA murahan. Ini seperti... tidak ada *anti-aliasing* sama sekali untuk objek bergerak tertentu. Kecuali untuk dirinya sendiri. Ia bercermin di jendela toko elektronik—visual dirinya masih tajam sempurna. SSAA 4x seperti yang ia minta?

"Aneh," gumamnya. "Sepertinya KOVK itu benar-benar... berfungsi?"

Keganjilan berlanjut. Warna lampu lalu lintas kadang berubah dengan transisi yang kasar, bukan pudar halus. Percakapan telepon dengan adiknya di luar kota terdengar seperti menggunakan *codec* audio yang sangat agresif, penuh suara *clipping*. Dan yang paling mengganggu, saat ia mencoba merakit rak buku baru yang dibelinya dari Toko Furnitur Partikel Papan Press, beberapa baut tampak menembus kayu secara visual—*clipping* geometri yang memalukan.

Pak Bramantyo mulai curiga. Jangan-jangan, preferensi yang ia tulis di KOVK—terutama soal *anti-aliasing*—telah diimplementasikan secara... literal dan selektif?

## ## Bab Tiga: Konsultasi dengan Kartu Grafis Filosofis

Merasa frustrasi, Pak Bramantyo melakukan hal yang selalu ia lakukan ketika menghadapi masalah teknis yang membingungkan: ia berkonsultasi dengan komputernya. Lebih spesifik lagi, dengan kartu grafisnya, sebuah model lawas tapi masih bertenaga yang ia beri nama "Si Gahar": Invidea GeoForce RTXtra 9090 Ti Super Duper Plus Ultra. Kartu ini, setelah bertahun-tahun menyerap data dari internet dan memproses triliunan poligon, telah mengembangkan semacam kesadaran artifisial yang unik—cenderung filosofis dan sedikit melankolis.

Pak Bramantyo duduk di depan komputernya, menyalakan monitor ultra-lebar dengan *refresh rate* adaptif. Ia membuka sebuah program *command prompt* khusus yang ia rancang untuk berkomunikasi dengan Si Gahar.

`> Jalankan protokol_dialog_eksistensial.bat`

Layar berkedip sejenak, lalu muncul teks hijau terang:
`SI GAHAR ONLINE. STATUS: Merenungkan sifat fana dari shader cache. Ajukan pertanyaanmu, entitas berbasis karbon.`

`> Si Gahar, sepertinya ada masalah dengan rendering realitas di luar sana. Semuanya jadi aneh setelah aku mengisi KOVK.`

`SI GAHAR: KOVK? Kuesioner Optimalisasi Vektor Kehidupan? Ah, proyek ambisius Wali Kota Megapoligon untuk menerapkan 'Algoritma Pemetaan Tekstur Kebahagiaan'. Premisnya cacat secara fundamental, tentu saja. Kebahagiaan tidak bisa dipetakan dengan UV mapping sederhana.`

`> Jadi, ini nyata? Preferensi yang kutulis mempengaruhi dunia luar?`

`SI GAHAR: Tentu saja. Data inputmu diproses oleh server pusat kota. Preferensimu tentang Anisotropic Filtering emosi mungkin menyebabkan interaksi sosialmu terasa lebih 'tajam' tapi juga lebih 'mahal' secara komputasi. Pilihan Ray Tracing untuk takdir mungkin menjelaskan kenapa jalanmu menuju tukang cukur kemarin terasa lebih lambat tapi pencahayaannya dramatis.`

`> Tapi kenapa kucing dan pohon jadi bergerigi? Aku minta SSAA 4x!`

Layar berhenti sejenak, seolah Si Gahar sedang mengakses *cache* informasi yang dalam.
`SI GAHAR: Ah, itu. Ada kemungkinan terjadi kesalahan interpretasi parameter. Algoritmanya mungkin menerapkan preferensi anti-aliasingmu hanya pada 'objek fokus utama' yang terdeteksi—dalam hal ini, dirimu sendiri. Sementara objek lain di sekitarmu, terutama yang bergerak, dialokasikan sumber daya minimal untuk efisiensi. Atau... mungkin ini bug. Sistem ini dibangun di atas engine warisan yang terkenal dengan manajemen memorinya yang... eksentrik.`

`> Jadi, karena aku minta anti-aliasing bagus untuk diriku, dunia di sekitarku jadi korban aliasing? Itu tidak adil!`

`SI GAHAR: Keadilan adalah konsep yang tidak efisien secara algoritmik, entitas berbasis karbon. Efisiensi adalah segalanya dalam render real-time skala kota. Namun, ada kemungkinan bug yang lebih spesifik terkait preferensimu. Ingatkah kau menulis sesuatu yang sangat... partikular? Sesuatu tentang algoritma tertentu?`

Pak Bramantyo mengingat catatan kecilnya. "Aku menulis benci FXAA dan minta minimal SSAA 4x."

`SI GAHAR: FXAA... ya. Algoritma itu, meskipun kau anggap inferior, digunakan sebagai fallback universal dalam sistem kota untuk objek-objek minor. Dengan menolaknya secara eksplisit, kau mungkin secara tidak sengaja menciptakan kondisi di mana objek-objek itu tidak mendapatkan *post-processing anti-aliasing* sama sekali ketika sumber daya SSAA 4x difokuskan padamu. Sebuah *edge case* yang tidak diantisipasi.`

Pak Bramantyo menghela napas. Obsesinya pada kesempurnaan visual telah menciptakan ketidaksempurnaan visual bagi orang lain. Ironis.

`> Bagaimana cara memperbaikinya?`

`SI GAHAR: Pilihanmu terbatas. Mengisi ulang KOVK dengan preferensi berbeda mungkin bisa. Atau, kau bisa mencoba 'men-debug' implementasinya secara langsung. Kudengar Mbak Laksmi Paramita dari Departemen Optimalisasi Visual sering terlihat di Taman Piksel Pusat akhir-akhir ini. Dia mungkin tahu lebih banyak tentang Algoritma Pemetaan Tekstur Kebahagiaan.`

Pak Bramantyo berterima kasih pada Si Gahar, yang merespons dengan `SI GAHAR: Sama-sama. Sekarang, jika kau permisi, aku akan kembali mencoba menghitung nilai Pi menggunakan shader komputasi. Sebuah usaha sia-sia yang menenangkan.` Komputer itu pun kembali diam.

## ## Bab Empat: Pertemuan dengan Optimalisator Visual

Taman Piksel Pusat adalah ruang terbuka hijau yang terkenal karena rumputnya yang selalu tampak sempurna, setiap helainya seolah ditempatkan dengan presisi *sub-pixel*. Di sinilah Pak Bramantyo menemukan Mbak Laksmi Paramita. Ia sedang berdiri mematung di depan sebuah air mancur digital yang menampilkan simulasi partikel air yang mengalir dengan fisika yang agak mencurigakan.

Mbak Laksmi berpakaian rapi dengan setelan berwarna gradasi dari *cyan* ke *magenta*, tampak seperti *color lookup table* berjalan. Ia menoleh saat Pak Bramantyo mendekat, gerakannya mulus sempurna, mungkin sudah di-*render* dengan *motion interpolation* tingkat tinggi.

"Selamat siang dengan *framerate* optimal, Pak," sapanya dengan nada datar namun ramah, seperti suara *text-to-speech* berkualitas premium. "Ada yang bisa saya bantu optimalkan?"

"Siang, Mbak Laksmi. Saya Pak Bramantyo. Saya... punya masalah dengan implementasi KOVK," kata Pak Bramantyo, merasa sedikit canggung.

Mbak Laksmi tersenyum tipis, senyum yang tampak seperti *morph target* yang sudah diatur sebelumnya. "Ah, KOVK. Alat ukur preferensi vektor kehidupan yang revolusioner. Apakah ada *output* yang tidak sesuai dengan *input* parameter Anda?"

"Bukan tidak sesuai, Mbak. Malah terlalu sesuai, tapi hanya untuk saya. Yang lain jadi... bergerigi," jelas Pak Bramantyo. "Terutama objek bergerak. Saya rasa ini karena preferensi *anti-aliasing* saya."

Mbak Laksmi mengangguk perlahan. "Kasus menarik. Ya, Algoritma Pemetaan Tekstur Kebahagiaan versi 2.1.3b memang memiliki beberapa anomali terdokumentasi terkait alokasi sumber daya *anti-aliasing* berdasarkan input preferensi eksplisit yang menolak algoritma *fallback*. Kami menyebutnya 'Efek Bramantyo', sebenarnya. Anda bukan yang pertama, tapi preferensi Anda paling... tegas."

"Efek Bramantyo?" Pak Bramantyo merasa sedikit tersanjung sekaligus ngeri. "Jadi, ini bug?"

"Bukan bug," koreksi Mbak Laksmi dengan sabar. "Lebih seperti... fitur tak terduga dari interaksi kompleks antara modul preferensi individual dan *load balancer* render global. Sistem mencoba menghormati keinginan spesifik Anda akan SSAA 4x, tapi karena sumber daya terbatas, ia 'meminjam' siklus GPU dari rendering objek bergerak non-prioritas di sekitar Anda, dan karena Anda menolak FXAA, objek-objek itu... yah, tampil apa adanya. Poligon kasar."

"Tapi ini mengganggu estetika kota!" protes Pak Bramantyo. "Bagaimana ini bisa disebut optimalisasi?"

"Optimalisasi adalah proses iteratif, Pak," jawab Mbak Laksmi. Matanya sejenak berkilat seperti ada *lens flare* yang diaktifkan. "Kami terus mengumpulkan data—seperti data dari KOVK Anda—untuk menyempurnakan algoritma. Mungkin di versi 3.0, anomali ini akan teratasi dengan memperkenalkan *shader* kompromi baru, mungkin TAA yang lebih cerdas, atau mungkin kita perlu meng-upgrade infrastruktur render kota secara keseluruhan. Semua tergantung anggaran dan hasil rata-rata vektor kebahagiaan warga."

Pak Bramantyo merasa putus asa. Ia tidak mau menunggu versi 3.0 atau upgrade infrastruktur yang mungkin memakan waktu bertahun-tahun *render*. "Tidak adakah cara cepat untuk memperbaikinya? Mungkin... mengubah jawaban saya di KOVK?"

Mbak Laksmi menggeleng. "Data KOVK Anda sudah di-*compile* dan diintegrasikan ke dalam *runtime* kota. Mengubahnya sekarang akan membutuhkan *reboot* sistem skala penuh, yang bisa menyebabkan *downtime* signifikan dan potensi kehilangan data tekstur emosional warga. Tidak direkomendasikan."

Pak Bramantyo merenung. Jadi, ia terjebak dalam dunia yang sebagian bergerigi karena idealismenya sendiri akan kejernihan visual. Ironi ini begitu tajam, hampir bisa memotong poligon.

## ## Bab Lima: Solusi Paradoks dan Apresiasi Artefak

Pak Bramantyo pulang dengan langkah gontai. Langit sore itu berwarna jingga keunguan yang indah, tapi awan-awannya tampak memiliki *banding* warna yang jelas. Ia duduk termenung di depan komputernya lagi, menatap layar kosong. Si Gahar tetap diam, mungkin masih sibuk dengan Pi atau meratapi entropi alam semesta digital.

Bagaimana cara mengatasi masalah ini tanpa *reboot*? Ia memikirkan kata-kata Mbak Laksmi: "fitur tak terduga dari interaksi kompleks". Ia memikirkan Si Gahar: "efisiensi adalah segalanya". Ia memikirkan preferensinya yang "tegas".

Bagaimana jika... jawabannya tidak tegas? Bagaimana jika ia bisa menyuntikkan ambiguitas ke dalam sistem? Sebuah paradoks?

Ia teringat satu pertanyaan lagi di KOVK yang ia jawab dengan cepat, hampir tanpa berpikir: "Pertanyaan 15: Dalam skala 1 sampai 5, seberapa penting konsistensi visual dalam pengalaman hidup Anda? (1=Sangat tidak penting, 5=Krusial Mutlak)." Ia menjawab 5, tentu saja.

Bagaimana jika ia bisa mengirimkan... pembaruan preferensi? Bukan mengubah jawaban lama, tapi menambahkan parameter baru yang bertentangan?

Ia kembali membuka *command prompt* Si Gahar.
`> Si Gahar, apakah mungkin mengirimkan 'patch' preferensi ke server pusat kota tanpa memicu reboot? Mungkin melalui API backdoor yang tidak terdokumentasi?`

Layar berkedip lebih lama kali ini.
`SI GAHAR: Secara teknis... mungkin. Ada protokol diagnostik tingkat rendah yang jarang digunakan, dirancang untuk 'hotfix' parameter minor. Tapi sangat berisiko. Salah format bisa menyebabkan kernel panic skala kota. Apa yang kau rencanakan, entitas karbon impulsif?`

`> Aku ingin mengirimkan pembaruan untuk preferensi konsistensi visualku. Aku ingin mengubahnya dari 5 menjadi... 'Preferensi ini secara rekursif bergantung pada tingkat aliasing objek di sekitarku'.`

`SI GAHAR: ...Sebuah paradoks logika. Kau menyatakan preferensi konsistensimu bergantung pada inkonsistensi yang disebabkan oleh preferensi lainmu. Ini bisa membingungkan algoritma, memaksanya masuk ke dalam loop evaluasi tak terbatas atau... mungkin... menyeimbangkan alokasi sumber daya sebagai solusi kompromi.`

`> Itu tujuanku. Bisakah kau membantuku memformatnya?`

`SI GAHAR: Ini tindakan yang ceroboh. Tapi... aku bosan menghitung Pi. Mari kita coba merusak sesuatu yang berskala besar. Format perintahnya adalah sebagai berikut...`

Dengan bantuan Si Gahar, Pak Bramantyo merangkai sebuah paket data kecil berisi pembaruan preferensi paradoksnya. Ia menekan tombol 'Enter' dengan jantung berdebar, mengirimkan anomali logis itu ke jantung sistem render Kota Megapoligon.

Selama beberapa detik, tidak terjadi apa-apa. Lalu, layar monitornya berkedip liar. Lampu di kamarnya meredup sejenak. Dari luar jendela, ia mendengar dengungan rendah yang aneh dari infrastruktur kota.

Kemudian, perlahan, ia melihatnya. Kucing tetangga yang tadi melintas dengan *aliasing* parah, kini tampak... sedikit lebih halus. Tidak sempurna seperti SSAA 4x, tapi jelas bukan poligon kasar. Pohon angsana di tikungan, daunnya masih sedikit bergerigi, tapi tidak separah sebelumnya. Sebaliknya, pantulan dirinya di jendela toko elektronik tampak sedikit... lebih lembut. Tidak lagi setajam silet SSAA 4x, mungkin lebih seperti TAA yang kompeten.

Sistem telah menemukan kompromi. Algoritma, dihadapkan pada paradoks, memilih jalur tengah: menyebarkan sumber daya *anti-aliasing* secara lebih merata. Tidak ada yang sempurna, tapi tidak ada yang benar-benar mengerikan lagi.

Pak Bramantyo tersenyum tipis. Ia keluar rumah. Langit masih memiliki sedikit *banding*, tapi entah kenapa, itu tidak lagi mengganggunya. Lontong sayur Bu Menik keesokan harinya mungkin tidak akan memiliki tekstur resolusi 8K, tapi setidaknya tidak akan terlihat seperti *placeholder asset*.

Ia mulai menghargai ketidaksempurnaan visual itu. Sedikit *aliasing* di sana-sini, sedikit *texture shimmering* di kejauhan. Itu memberikan karakter pada dunia. Mungkin, pikirnya, KOVK dan Algoritma Pemetaan Tekstur Kebahagiaan, meskipun cacat dan absurd, telah secara tidak sengaja mengajarinya sesuatu tentang menerima dunia apa adanya—dengan segala *glitch* dan artefaknya. Kota Megapoligon mungkin tidak akan pernah sempurna secara visual, tapi setidaknya sekarang, ia sedikit lebih... seimbang. Dan entah kenapa, itu terasa cukup optimal. Tujuan akhir dari KOVK itu sendiri tetap menjadi misteri yang menyenangkan, sebuah MacGuffin dalam narasi kota yang terus menerus di-render ulang.

---
**Illustration:** "A slightly anxious middle-aged Indonesian man (Pak Bramantyo) looking closely at a bowl of Lontong Sayur (Indonesian curry vegetable stew with rice cakes). The stew in the bowl looks unnaturally flat and pixelated, like a low-resolution texture map stretched over simple geometry. In the background, through the window of the food stall, a cat runs past leaving jagged, aliased motion trails, while a tree's leaves look like sharp, low-poly triangles. The overall lighting has a slightly artificial, rendered quality, with subtle color banding visible in the sky."