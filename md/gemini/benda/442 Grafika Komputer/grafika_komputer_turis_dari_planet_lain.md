# Resolusi Rendah Sang Pelancong Antargalaksi

Kota Kelap-Kelip bukanlah tempat yang dirancang dengan mempertimbangkan presisi visual. Lampu-lampu jalannya berkedip dengan irama yang tidak sinkron, papan reklame digitalnya sering menampilkan artefak kompresi yang aneh, dan bahkan bayangan di bawah pohon mangga depan kantor kelurahan kadang tampak bergerigi seperti belum di-anti-alias. Bagi Budi Santoso, seorang desainer grafis spesialis menu rumah makan karedok, ini adalah latar belakang kehidupan yang biasa saja. Namun, bagi seorang turis dari Planet Pixelon Prime, kota ini adalah sebuah tantangan rendering yang membingungkan.

## Bab 1: Kedatangan yang Kurang Optimal

Budi Santoso sedang mengamati karyanya di layar komputer tuanya. Gradasi warna pada gambar terong ungu untuk menu "Karedok Spesial Maknyus" tampak sedikit *banding*. Ia mendesah. Kliennya, Pak Kumis, pemilik warung karedok paling populer ketiga di kecamatan, sangat rewel soal gradasi. "Harus mulus, Bud! Semulus pipi perawan desa!" begitu instruksinya, sebuah metafora yang selalu membuat Budi sedikit tidak nyaman.

Saat itulah getaran aneh terasa. Bukan getaran gempa bumi biasa yang sesekali menggoyang Kota Kelap-Kelip (konon karena kota ini dibangun di atas sarang jangkrik raksasa yang sedang puber), melainkan getaran berfrekuensi tinggi yang membuat giginya terasa ngilu dan gambar terong di layarnya bergetar seperti jeli. Di luar jendela, langit yang biasanya berwarna biru keabu-abuan khas polusi perkotaan, kini dihiasi oleh sebuah objek yang... yah, sulit dideskripsikan. Bentuknya seperti teko raksasa, tapi permukaannya tampak terdiri dari poligon-poligon besar yang kasar, seolah-olah model 3D-nya belum selesai dihaluskan. Teksturnya pun buram, mengingatkan Budi pada gambar JPEG yang disimpan dengan kualitas terendah.

Objek itu turun perlahan, mengabaikan hukum aerodinamika dan selera desain yang baik, lalu mendarat dengan bunyi 'PLOP!' yang tidak mengesankan di alun-alun kota, tepat di atas petak bunga anyelir yang baru ditanam oleh dinas pertamanan dengan susah payah (dan anggaran pas-pasan). Pintu teko itu terbuka, bukan dengan mekanisme hidrolik canggih, melainkan lebih seperti pintu lemari es tua yang engselnya perlu dilumasi.

Dari dalamnya, keluarlah sesosok makhluk. Tingginya sekitar satu setengah meter, bentuknya humanoid, tapi kulitnya tampak... beresolusi rendah. Alih-alih kulit halus, permukaannya seperti mozaik piksel-piksel berwarna krem dan coklat muda. Matanya besar dan bulat, seperti dua bola lampu 5 watt yang menyala redup. Makhluk itu mengenakan sesuatu yang mirip seragam, tapi warnanya terus berubah-ubah dalam gradasi aneh antara ungu terong dan hijau alpukat busuk.

Budi, bersama beberapa warga lain yang kebetulan sedang melintas atau sekadar nongkrong di warung kopi seberang alun-alun, hanya bisa melongo. Ini jelas bukan bagian dari simulasi evakuasi bencana yang kadang diadakan pemkot.

Makhluk itu melihat sekeliling, kepalanya bergerak dalam putaran-putaran kaku seperti animasi *keyframe* yang kurang halus. Ia mengangkat sebuah alat aneh yang mirip remot TV universal dengan terlalu banyak tombol dan antena dari sedotan bengkok. Ia mengarahkannya ke gedung balai kota.

"Indeks Refraksi Atmosfer: tidak konsisten," suara makhluk itu terdengar, datar dan monoton seperti suara Google Translate versi beta. "Tingkat Detail Geometri Lingkungan: variabel dan seringkali suboptimal. Terdeteksi *aliasing* signifikan pada objek 'tiang bendera'."

Seorang pedagang asongan yang kebetulan lewat nyeletuk, "Mas, kalau mau komplain soal tiang bendera, langsung ke kelurahan saja, jangan pakai alat aneh gitu."

Makhluk itu menoleh ke pedagang asongan. Matanya yang berpiksel berkedip. "Entitas biologis terdeteksi. Resolusi tekstur: cukup memadai untuk jarak ini, namun *shader* kulit tampak sederhana. Apakah Anda unit pemrosesan lokal?"

Pedagang asongan itu menggaruk kepalanya. "Saya jualan cilok, Mas. Mau coba? Saus kacangnya lagi promo."

Budi memutuskan ini saat yang tepat untuk kembali fokus pada gradasi terongnya. Mungkin ini hanya ilusi optik akibat terlalu lama menatap layar. Atau mungkin ini semacam promosi aneh untuk produk minuman energi baru. Di Kota Kelap-Kelip, hal-hal aneh sering terjadi dan biasanya diabaikan dalam waktu kurang dari lima menit.

## Bab 2: Debugging Realitas Ala Kadarnya

Makhluk berpiksel itu, yang kemudian memperkenalkan dirinya sebagai Zorp Glorbax VII dari gugus bintang Proxima Centauri (namun meminta dipanggil "Joko" agar lebih mudah diucapkan lidah lokal yang menurutnya memiliki keterbatasan fonetik), mulai berkeliling Kota Kelap-Kelip. Ia tidak tampak seperti turis biasa yang mengambil foto atau membeli oleh-oleh. Sebaliknya, ia tampak seperti seorang *quality assurance tester* yang frustrasi dengan *build* terbaru sebuah game.

"Perhatikan *becak* itu," katanya pada Budi suatu sore, ketika Budi sedang dalam perjalanan pulang dari menyerahkan revisi menu karedok (Pak Kumis masih belum puas dengan kehalusan gradasi terongnya). Joko menunjuk sebuah becak yang sedang mangkal di bawah pohon ketapang. "Terjadi *Z-fighting* yang jelas antara roda depan dan spatbornya. Objek-objek itu saling menembus secara visual pada sudut pandang tertentu. Ini adalah *rendering error* dasar!"

Budi hanya mengangguk sopan. Ia tidak yakin bagaimana menjelaskan bahwa spatbor becak itu memang sedikit penyok dan menempel aneh ke roda karena sang pemilik, Mang Udin, pernah tidak sengaja menabrak gerobak es dawet.

Joko mendekati becak itu, mengeluarkan alat remot TV-nya lagi, dan mulai menekan tombol-tombol sambil bergumam, "Menyesuaikan *depth buffer*... Mengaktifkan *occlusion culling*... Mungkin perlu *shader patch*..."

Mang Udin, yang sedang tertidur di jok penumpang, terbangun oleh suara bip-bip aneh. "Eh, ada apa ini? Mau narik, Mas?" tanyanya, masih setengah mengantuk.

"Struktur poligonal Anda menunjukkan kebutuhan optimasi," jawab Joko datar. "Terutama di area wajah. Jumlah *vertex* bisa dikurangi tanpa kehilangan detail signifikan."

Mang Udin mengerjap. "Muka saya dibilang kurang optimal? Enak saja! Ini muka warisan leluhur!"

Di lain waktu, Budi menemukan Joko sedang berjongkok di depan warteg langganannya, Warteg Barokah Jaya milik Ibu Warteg yang legendaris karena ketenangannya menghadapi segala situasi. Joko sedang mengarahkan alatnya pada etalase kaca berisi lauk-pauk.

"Bu," kata Joko pada Ibu Warteg yang sedang sibuk membungkus nasi rames. "Saya mendeteksi anomali pencahayaan pada hidangan 'Tumis Pare'. *Specular highlight*-nya terlalu tajam dan tidak realistis untuk material organik lembab. Apakah *shader* minyaknya perlu diperbarui?"

Ibu Warteg, tanpa mengalihkan pandangan dari nasi bungkusnya, menjawab dengan tenang, "Oh, itu memang sengaja dibikin agak mengkilap, Mas Joko. Biar kelihatan seger. Kalau mau, saya tambahin minyaknya sedikit lagi."

Joko tampak bingung. "Menambahkan 'minyak' secara manual? Pendekatan yang primitif. Di Pixelon Prime, kami cukup menyesuaikan parameter *roughness* dan *metallic* pada material *shader*."

"Ya, di sini kita pakai minyak jelantah, Mas," sahut Ibu Warteg, sambil menyerahkan sebungkus nasi rames kepada pelanggan lain.

Budi mulai menyadari bahwa Joko benar-benar memandang realitas sebagai sebuah simulasi grafis komputer. Planet asalnya, menurut cerita Joko yang kadang sulit diikuti karena penuh istilah teknis seperti *anisotropic filtering* dan *tessellation*, adalah dunia di mana hukum fisika identik dengan algoritma rendering. Mereka tidak 'hidup' dalam pengertian biologis kita, melainkan 'dirender' oleh semacam mesin kosmik. Kedatangannya ke Bumi adalah bagian dari studi banding untuk memahami 'mesin rendering alternatif' yang menghasilkan realitas yang begitu... *glitchy* namun persisten.

"Kalian menyebutnya 'fisika'," jelas Joko suatu hari sambil menunjuk seekor kucing kampung yang sedang meregangkan badan di bawah sinar matahari. "Tapi dari sudut pandang kami, itu hanyalah serangkaian *script* yang kompleks dan seringkali tidak efisien. Lihat kucing itu. *Fur rendering*-nya cukup impresif, harus saya akui, menggunakan semacam teknik *shell-based* yang rumit. Tapi perhatikan bayangannya! *Soft shadow*-nya bagus, tapi ada artefak aneh di tepiannya. Perlu penyesuaian *shadow map resolution*."

Budi hanya bisa menghela napas. Menjelaskan konsep bulu kucing asli pada makhluk yang terbiasa dengan *shader* bulu digital terasa sia-sia.

## Bab 3: Festival Cahaya dan Kekacauan Poligonal

Kota Kelap-Kelip memiliki satu acara tahunan yang paling ditunggu-tunggu: Festival Cahaya Kelap-Kelip. Ini adalah malam di mana seluruh kota, terutama alun-alun, dihiasi dengan lebih banyak lampu daripada biasanya. Puncak acara adalah pertunjukan multimedia di layar *videotron* raksasa di alun-alun, yang biasanya menampilkan sejarah kota (versi yang sudah disensor dan diperhalus oleh humas pemkot) dan tentu saja, sambutan dari Bapak Walikota.

Tahun ini, ada tekanan ekstra. Bapak Walikota baru saja mengikuti seminar tentang "Branding Kota Berbasis Gradasi Warna" dan terobsesi dengan tampilan visual yang mulus. Ia secara spesifik meminta agar pertunjukan *videotron* tahun ini menampilkan "gradasi paling halus se-Jawa Barat" sebagai latar belakang pidatonya.

Budi, secara kebetulan (atau mungkin karena nasib sial), diminta membantu tim teknis *videotron* karena pengalamannya dengan gradasi warna pada menu karedok Pak Kumis (yang akhirnya disetujui setelah revisi ke-17, dengan gradasi terong yang begitu halus hingga nyaris tak terlihat).

Malam festival tiba. Alun-alun penuh sesak. Lampu-lampu hias berkedip lebih semarak dari biasanya, menciptakan pemandangan yang menurut Joko, "Meningkatkan *light complexity* secara signifikan, berpotensi menyebabkan penurunan *frame rate* pada unit pemrosesan visual yang lebih tua."

Joko, tentu saja, hadir di tengah kerumunan, masih dengan alat remot TV anehnya. Ia tampak gelisah. "Terlalu banyak *dynamic light sources* tanpa *baked lighting* yang memadai," gumamnya. "Ini resep bencana *rendering*."

Budi, yang berada di dekat panel kontrol *videotron* bersama tim teknis, merasa sedikit gugup. Ia sudah memastikan fail presentasi walikota memiliki gradasi latar belakang sehalus sutra.

Saat Bapak Walikota naik ke panggung dan mulai berpidato tentang pentingnya "transparansi anggaran dan gradasi pembangunan yang merata", Joko tiba-tiba mengangkat alatnya tinggi-tinggi.

"Saya mendeteksi *bottleneck* parah pada *rendering pipeline* utama!" serunya. "Sistem pencahayaan ini tidak teroptimasi! Saya akan mencoba menerapkan *global illumination patch* darurat!"

Sebelum Budi atau siapa pun bisa menghentikannya, Joko menekan serangkaian tombol pada alatnya. Alat itu mengeluarkan bunyi 'ZZZT!' keras, dan antena sedotannya memancarkan seberkas cahaya ungu aneh ke arah *videotron* raksasa.

Seketika, layar *videotron* yang tadinya menampilkan wajah Bapak Walikota dengan latar belakang gradasi biru langit yang sempurna, berubah menjadi... kekacauan.

Wajah Bapak Walikota berubah menjadi kumpulan poligon segitiga berwarna krem dan merah jambu yang kasar. Gradasi biru di belakangnya pecah menjadi blok-blok warna solid seperti palet warna 8-bit. Lalu, gambar itu berkedip dan berubah lagi. Muncul gambar Balai Kota, tapi bentuknya seperti terbuat dari balok-balok mainan anak-anak. Kemudian muncul gambar Tugu Selamat Datang kota, tapi dengan tekstur yang tampak seperti corak batik Kawung yang di-render dengan resolusi 16x16 piksel.

Penonton terdiam sejenak, lalu mulai berbisik. Ada yang tertawa, mengira ini bagian dari pertunjukan komedi. Bapak Walikota di atas panggung tampak membeku, mulutnya setengah terbuka, gradasi kemarahan mulai terbentuk di wajah aslinya.

"Joko! Apa yang kau lakukan?!" seru Budi panik.

"Saya hanya mencoba mengoptimalkan *render engine*-nya!" balas Joko, tampak bingung dengan hasilnya. "Sepertinya ada ketidakcocokan antara *shader library* saya dengan arsitektur sistem lokal ini. Mungkin *driver* grafisnya perlu di-*update*?"

Layar *videotron* kini menampilkan pemandangan aneh: lanskap geometris berwarna cerah dengan objek-objek terbang berbentuk teko berpiksel. Mungkin pemandangan dari Pixelon Prime.

Tim teknis panik. Mereka mencoba me-restart sistem, mencabut kabel, bahkan memukul-mukul sisi *videotron* (metode perbaikan standar di Kota Kelap-Kelip), tapi tidak berhasil. Layar itu terjebak dalam *looping* animasi lanskap berpiksel.

## Bab 4: Solusi Karedok dan Perpisahan Antar-Dimensi (Visual)

Bapak Walikota turun dari panggung dengan wajah merah padam, gradasinya kini mencapai merah bata solid. "Saya mau layar itu normal KEMBALI! SEKARANG! Atau anggaran Dinas Kominfo saya potong untuk beli pupuk anyelir!" teriaknya.

Kepala Dinas Kominfo hampir pingsan. Tim teknis semakin panik. Budi berpikir keras. Kekacauan ini disebabkan oleh 'patch' dari Joko, yang logikanya berbasis grafis komputer. Mungkin... mungkin solusinya juga ada di sana?

Ia teringat pekerjaannya. Gradasi. Karedok. Pak Kumis. Sesuatu terlintas di benaknya. Itu konyol, tapi di Kota Kelap-Kelip, yang konyol seringkali berhasil.

"Joko!" panggil Budi. "Bisakah kau membalikkan prosesnya? Atau mungkin... meng-input sesuatu yang sangat... 'analog' ke dalam sistemmu?"

Joko mengerjap. "Input analog? Maksudmu data dengan tingkat *entropy* tinggi dan kuantisasi tak terhingga? Itu bisa menyebabkan *buffer overflow* atau... hasil yang tidak terduga."

"Coba saja!" desak Budi. Ia berlari ke arah warung karedok Pak Kumis yang kebetulan buka stan di festival itu. Ia kembali membawa sepiring Karedok Spesial Maknyus. "Ini! Pindai ini!"

Joko menatap piring karedok itu dengan curiga. "Komposisi material: mayoritas organik. Struktur: kompleks dan tidak beraturan. Tingkat detail permukaan: sangat tinggi. Memindai ini bisa memakan waktu siklus prosesor yang signifikan."

"Lakukan saja!" kata Budi. "Anggap saja ini... *texture map* resolusi ultra tinggi dengan *normal map* yang sangat kompleks!"

Dengan enggan, Joko mengarahkan alatnya ke piring karedok. Alat itu berdengung lebih keras dari sebelumnya. Lampu indikatornya berkedip-kedip liar.

"Memproses data input... Mendeteksi tingkat detail fraktal... Kompresi tekstur gagal... Mencoba *lossy compression* dengan algoritma 'Bumbu Kacang Halus Versi 3.1'... Kernel *shader* mengalami *overload*..."

Tiba-tiba, layar *videotron* raksasa berkedip hebat. Lanskap Pixelon Prime menghilang. Selama beberapa detik, layar itu menampilkan gambar close-up super detail dari sepotong mentimun, lalu beralih ke tekstur kacang tanah yang diulek halus, kemudian close-up tauge dengan resolusi yang membuat setiap lekukannya terlihat jelas.

Lalu, layar itu menjadi hitam. Hening sejenak. Kemudian, perlahan, gambar normal kembali muncul: logo Kota Kelap-Kelip dengan latar belakang gradasi biru langit yang (agak) mulus.

Penonton bertepuk tangan lega, meskipun tidak ada yang benar-benar mengerti apa yang baru saja terjadi. Bapak Walikota menghela napas lega, rona merah di wajahnya mulai memudar kembali ke gradasi normal.

Joko menatap alatnya, lalu ke piring karedok (yang kini tampak sedikit layu), lalu ke Budi. "Sungguh... tidak terduga. Sepertinya *engine* rendering lokal ini memiliki afinitas yang aneh terhadap input data kuliner berbasis sayuran mentah dan saus kacang. Sangat tidak efisien, tapi... berhasil."

Beberapa hari kemudian, Joko bersiap untuk pergi. Teko berpikselnya sudah diperbaiki (dengan bantuan selotip industri dan doa dari Mang Udin).

"Pengalaman di 'Bumi' ini sangat mencerahkan," kata Joko pada Budi di alun-alun yang kini kembali normal (kecuali petak bunga anyelir yang masih gepeng). "Realitas kalian ini... penuh dengan *bugs*, *glitches*, dan *workaround* yang aneh. Tapi harus kuakui, ada pesona tersendiri dalam ketidaksempurnaannya. Seperti *rendering* gaya *lo-fi* yang disengaja."

Sebagai oleh-oleh, Joko memberikan Budi sebuah USB drive berbentuk aneh (seperti brokoli kecil berpiksel). "Ini beberapa *shader* eksperimental yang saya kembangkan berdasarkan observasi di sini. Mungkin berguna untuk pekerjaanmu. Hati-hati, beberapa mungkin menyebabkan distorsi realitas ringan jika tidak digunakan dengan benar."

Budi menerima USB itu dengan ragu. "Terima kasih, Joko. Selamat jalan. Semoga perjalananmu... lancar."

Dengan bunyi 'PLOP!' yang sama tidak mengesankannya, teko berpiksel itu melesat ke langit dan menghilang di antara awan polusi Kota Kelap-Kelip.

Kehidupan Budi kembali normal. Hampir. Ia kembali mendesain menu karedok, tapi sekarang dengan sentuhan baru. Menggunakan salah satu *shader* dari Joko (setelah dengan hati-hati mencobanya di salinan fail cadangan), ia berhasil membuat gambar terong di menu Pak Kumis memiliki efek kilauan subtil yang berubah tergantung sudut pandang, seolah-olah memiliki *anisotropic reflection* yang halus. Pak Kumis sangat senang, menyebutnya "sentuhan magis karedok".

Kadang-kadang, saat berjalan di Kota Kelap-Kelip, Budi melihat kedipan aneh di sudut matanya, bayangan yang tampak sedikit bergerigi, atau gradasi warna langit sore yang tampak sedikit *banding*. Ia hanya tersenyum. Mungkin Joko ada benarnya. Mungkin realitas memang hanya masalah *rendering*. Dan mungkin, sedikit *glitch* sesekali membuat hidup lebih menarik. Di kejauhan, lampu jalan kembali berkedip tak beraturan, sebuah pengingat konstan akan pesona resolusi rendah Kota Kelap-Kelip. Ibu Warteg, saat Budi mampir makan siang, hanya bertanya datar, "Mas Budi, temanmu yang aneh itu jadi benerin lampu jalan nggak sih? Kedipannya bikin pusing."

---
**Illustration:** "A low-poly, pixelated alien resembling Zorp Glorbax VII ("Joko") holding a bizarre TV remote with a straw antenna, pointing it intently at a hyper-realistic plate of Indonesian Karedok (vegetable salad with peanut sauce) held by a confused-looking Indonesian man (Budi). In the background, a giant outdoor videotron screen is glitching, displaying close-ups of cucumber slices and peanut texture instead of the mayor's face. The setting is a slightly chaotic Indonesian city square at night during a festival, with flickering decorative lights."