# Cahaya Otomatis Warisan Leluhur

### Sebuah Obsesi Bernama Otomatisasi dan Tetangga yang Aneh

Barnaby Wibisono adalah tipe pria yang percaya bahwa jika sesuatu layak dilakukan, maka layak pula diotomatisasi. Baginya, tindakan manual adalah bentuk inefisiensi purba yang harus diberantas dari muka Bumi, atau setidaknya dari lingkungan Perumahan Griya Asri Tentram Sejahtera III, tempat ia tinggal. Mulai dari menyiram tanaman kaktusnya (yang sebenarnya sudah mati dua bulan lalu tapi script penyiramannya masih berjalan sempurna), membuka tirai jendela (meskipun sering macet di tengah jalan dan membuat rumahnya tampak seperti sedang mengedip genit), hingga memberi makan ikan cupangnya (yang sekarang obesitas karena algoritma pemberian pakannya sedikit terlalu antusias), semuanya berjalan otomatis berkat rangkaian Raspberry Pi, sensor ultrasonik murah dari Tiongkok, dan ribuan baris kode Python yang elegan sekaligus membingungkan.

Tetangganya, Pak Projo, adalah antitesis Barnaby. Seorang pensiunan penjaga mercusuar pantai selatan (sebuah profesi yang menurut Barnaby seharusnya sudah diotomatisasi sejak abad ke-19), Pak Projo hidup dikelilingi barang-barang antik yang fungsinya sering kali lebih bersifat filosofis ketimbang praktis. Salah satu harta karunnya yang paling dibanggakan adalah sebuah lampu petromax merek "Mentari Abadi" buatan tahun entah kapan, yang bodinya penuh penyok dan kacanya sedikit buram seperti mata orang yang baru bangun tidur setelah mimpi dikejar tagihan kartu kredit.

Suatu sore yang cerah, ketika Barnaby sedang asyik men-debug script yang seharusnya bisa memprediksi kapan kucing liar akan buang air di tamannya (sejauh ini tingkat akurasinya masih nol persen), Pak Projo muncul di depan pagar dengan membawa lampu petromax kesayangannya itu.

"Nak Barnaby," sapa Pak Projo, suaranya serak seperti amplas menggosok kayu jati. "Bapak dengar, sampeyan ini ahli bikin alat-alat jadi pinter, ya?"

Barnaby, yang egonya mudah tersanjung oleh pengakuan kejeniusan teknologinya, mengangguk penuh semangat. "Betul, Pak Projo! Otomatisasi adalah spesialisasi saya. Ada yang bisa saya bantu? Mau bikin sistem penyiram otomatis untuk koleksi perangko Bapak?"

Pak Projo terkekeh pelan, suara tawanya mirip kerikil digelindingkan dalam kaleng biskuit kosong. "Bukan, Nak. Ini, lho," katanya sambil menunjuk lampu petromax di tangannya. "Besok malam kan ada syukuran kecil-kecilan di balai RT, merayakan keberhasilan Pak RT menangkap tikus got legendaris yang sudah meneror kompleks selama tiga purnama. Nah, Bapak mau pinjamkan lampu Mentari Abadi ini biar suasananya lebih... syahdu."

"Ide bagus, Pak," kata Barnaby, sudah membayangkan lampu LED pintar dengan kontrol warna via aplikasi ponsel.

"Tapi, ada masalah sedikit," lanjut Pak Projo, menggaruk kumisnya yang melintang gagah. "Lampu ini agak rewel kalau dinyalakan manual. Kadang nyala, kadang ngambek. Bapak pikir, mungkin Nak Barnaby bisa bikinkan... semacam... *script* otomatis?"

Barnaby terdiam sejenak. Otaknya, yang biasanya berputar secepat kipas prosesor server, mendadak seperti mengalami *buffer*. Mengotomatisasi lampu petromax? Sebuah artefak teknologi yang melibatkan pompa tangan, spirtus pre-heater, dan kaus lampu rapuh yang terbuat dari bahan yang mungkin sekarang sudah dilarang PBB? Ini tantangan yang absurd. Ini tantangan yang... menarik!

"Tentu saja bisa, Pak Projo!" seru Barnaby, matanya berbinar di balik kacamata tebalnya yang sedikit melorot. "Anggap saja beres! Saya akan buatkan sistem otomatisasi paling canggih untuk lampu kesayangan Bapak ini!" Ia sama sekali tidak bertanya *mengapa* Pak Projo menginginkan hal ini. Baginya, "bisa atau tidak" adalah pertanyaan yang jauh lebih penting daripada "untuk apa?".

### Merakit Keajaiban (atau Malapetaka) Berbasis Kode

Malam itu, garasi Barnaby berubah menjadi laboratorium Frankenstein versi teknologi rendah. Lampu petromax Mentari Abadi teronggok di tengah meja kerja, dikelilingi kabel jumper warna-warni, papan sirkuit, beberapa motor servo kecil yang diambil dari mainan robot rusak, dan tentu saja, sebuah Raspberry Pi yang menjadi otaknya.

Barnaby bekerja dengan semangat membara. Ia merancang sistem yang melibatkan:
1.  Sebuah lengan robot mini yang dimodifikasi untuk memutar tuas pompa dengan presisi (setelah tiga kali percobaan yang hampir mematahkan tuas tersebut).
2.  Sensor suhu inframerah untuk mendeteksi kapan spirtus pre-heater sudah cukup panas (ini bagian paling rumit, karena sensornya terus-menerus salah membaca pantulan cahaya dari bodi lampu yang mengkilap).
3.  Aktuator linier kecil untuk membuka katup gas secara perlahan (yang pada uji coba pertama malah membuka katup terlalu cepat dan menghasilkan semburan api kecil yang hampir membakar alis Barnaby).
4.  Dan tentu saja, script Python sepanjang 300 baris yang mengatur semua urutan ini dengan logika *if-else* yang rumit dan beberapa *delay* acak untuk meniru "karakter" lampu yang rewel.

"Eureka!" pekik Barnaby sekitar pukul tiga pagi, saat sistemnya akhirnya berhasil menyalakan lampu tanpa insiden berarti. Lampu itu menyala dengan cahaya kuning hangat yang stabil. Namun, ada sesuatu yang aneh. Suara desisnya tidak seperti biasa; lebih mirip bisikan konspirasi dalam bahasa yang tidak dikenal. Dan bau minyak tanahnya... entah kenapa mengingatkan Barnaby pada aroma ozon setelah badai petir dan sedikit bau cengkeh.

"Hmm, ada *minor glitch* di bagian *audio feedback* dan *olfactory output*," gumam Barnaby sambil mencatat di laptopnya. "Perlu *debugging* lebih lanjut, tapi secara fungsional sudah 98% berhasil. Pak Projo pasti senang." Ia sama sekali tidak mempertimbangkan kemungkinan bahwa lampu itu memang seharusnya tidak berbau cengkeh atau berbisik.

### Malam Syukuran yang Tak Terlupakan

Malam syukuran RT tiba. Warga berkumpul di balai sederhana, antusias menyambut pahlawan hari itu: Pak RT dan bangkai tikus got legendaris yang diawetkan dalam toples (sebuah keputusan dekoratif yang agak dipertanyakan). Di sudut ruangan, berdiri dengan gagah lampu petromax Mentari Abadi, kini dilengkapi dengan perangkat otomatisasi Barnaby yang tampak seperti parasit teknologi menempel di tubuh inang kuno.

Dengan bangga, Barnaby mengeluarkan ponselnya dan menekan tombol "Nyalakan Lampu Otomatis v1.0" pada aplikasi buatannya. Lengan robot mulai memompa, sensor suhu berkedip, aktuator bergerak, dan... *PSSSSHHHH...* lampu menyala! Tepuk tangan meriah membahana.

Namun, kemeriahan itu perlahan mereda saat warga mulai menyadari keanehan cahaya lampu tersebut. Cahayanya memang terang, tapi warnanya berdenyut lembut antara kuning hangat, hijau pucat, dan ungu samar. Di dinding belakang, cahaya itu membentuk pola-pola geometris kompleks yang terus berubah, mirip diagram fraktal atau peta sirkuit alien.

"Indah sekali ya, cahayanya," bisik Bu Dinar kepada suaminya, meskipun matanya menyiratkan kebingungan.

"Iya, tapi kok... agak bikin pusing ya?" balas Pak Dinar sambil memijat pelipisnya.

Kemudian, datanglah ngengat. Bukan ngengat coklat biasa yang tertarik cahaya. Ini adalah ngengat dengan sayap metalik berwarna perak dan biru, berdengung dengan nada rendah seperti hardisk tua yang sedang bekerja keras. Mereka terbang mengitari lampu, tidak mencoba mendekat, seolah-olah sedang melakukan patroli udara.

Barnaby, sang narator yang tidak bisa dipercaya dalam kisah ini, mengamati fenomena tersebut dengan kacamata seorang insinyur. "Ah, interferensi frekuensi cahaya menarik spesies Lepidoptera nokturnal yang tidak biasa. Efisiensi luminasi sepertinya sedikit di luar parameter standar. Perlu kalibrasi ulang pada *update* berikutnya," catatnya di ponsel.

Puncak keanehan terjadi sekitar satu jam kemudian. Script Barnaby, yang dirancang untuk menjaga tekanan dan suhu optimal demi efisiensi maksimal, rupanya telah mendorong lampu Mentari Abadi ke tingkat performa yang belum pernah dicapai sebelumnya. Lampu itu mulai mengeluarkan suara dengungan frekuensi sangat rendah, nyaris tak terdengar telinga, tapi jelas terasa sebagai getaran di lantai dan di tulang rusuk.

Efeknya instan dan aneh. Tiba-tiba, semua orang di balai RT merasakan dorongan tak tertahankan untuk melakukan dua hal: pertama, memakan kerupuk udang (untungnya Bu RT membawa satu kaleng besar), dan kedua, merenungkan pertanyaan-pertanyaan fundamental seperti mengapa donat memiliki lubang di tengah atau apakah kaus kaki yang hilang di mesin cuci bereinkarnasi menjadi penjepit jemuran. Balai RT yang tadinya ramai mendadak hening, hanya terdengar suara kunyahan kerupuk dan dengungan lampu petromax.

Barnaby tersenyum puas. "Luar biasa! Script ini tidak hanya mengotomatisasi penyalaan, tapi juga menciptakan *ambient mood enhancer* yang subtil namun efektif. Terjadi peningkatan interaksi partisipan dengan stimulus kuliner dan kontemplasi filosofis. Ini bisa jadi fitur unggulan!" Ia sama sekali tidak merasa aneh dengan situasi tersebut. Baginya, ini adalah data. Data yang menarik.

Acara syukuran berakhir lebih awal. Warga pulang dengan perut penuh kerupuk dan kepala penuh pertanyaan aneh. Pak Projo mengambil kembali lampunya, menepuk pundak Barnaby. "Terima kasih banyak, Nak Barnaby. Lampunya bekerja persis seperti yang Bapak bayangkan. Teknologi memang... punya caranya sendiri." Ada kilatan geli di matanya yang tidak ditangkap oleh Barnaby.

Barnaby pulang ke rumahnya, merasa sukses besar. Ia sudah mulai merancang prototipe script otomatis untuk menyeduh kopi tubruk dengan tingkat kekentalan dan suhu yang presisi hingga tiga angka di belakang koma. Ia tidak pernah tahu bahwa lampu petromax Pak Projo kini disimpan di gudang, ditutupi kain tebal, dan hanya dikeluarkan saat bulan purnama untuk sesi "meditasi kerupuk" pribadi Pak Projo. Otomatisasi memang hebat, tapi beberapa hal mungkin lebih baik dibiarkan manual, atau setidaknya, tidak terlalu *optimal*.

---
**Illustration:** "A whimsical, slightly chaotic scene inside a community hall. In the corner, an old-fashioned Petromax lantern, jury-rigged with wires, a small robotic arm, and a Raspberry Pi, glows with pulsing, multicolored light projecting fractal patterns on the wall. Metallic, iridescent moths flutter around it. Middle-aged people sit around tables, munching intensely on prawn crackers with dazed, contemplative expressions. A nerdy man with thick glasses (Barnaby) is oblivious, happily typing on his laptop amidst the weirdness. The overall style should be cartoonish and absurd, reminiscent of humorous sci-fi illustrations."