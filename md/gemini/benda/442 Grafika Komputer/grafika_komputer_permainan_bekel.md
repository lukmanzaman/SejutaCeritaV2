# Algoritma Biji Kuningan

## Di Mana Piksel Bertemu Pantulan

Kantor PT Gemilang Piksel Nusantara bukanlah tempat yang dirancang untuk menginspirasi puisi epik atau revolusi besar. Ia lebih mirip sebuah wadah raksasa berwarna krem pucat di mana ratusan manusia dewasa menghabiskan sebagian besar jam bangun mereka dengan menatap layar bercahaya, sesekali diselingi oleh ziarah khusyuk ke mesin kopi yang terkenal rewel atau perdebatan sengit tentang siapa yang terakhir menggunakan stapler jumbo berwarna oranye neon. Di salah satu bilik yang tidak terlalu berbeda dari ratusan bilik lainnya, duduklah Barnaby Kliwontoro, seorang pria yang memandang pekerjaannya dalam grafika komputer bukan sekadar sebagai karier, melainkan sebagai panggilan suci untuk mereplikasi realitas hingga ke tingkat atomik yang paling membosankan sekalipun.

Barnaby baru saja menerima tugas dari atasannya, Pak Djatmiko, seorang pria yang senyumnya tampak seperti dipaksakan oleh sistem katrol tersembunyi dan antusiasmenya terhadap detail teknis setara dengan antusiasme seekor tapir terhadap aljabar linier. Tugasnya: menciptakan demo singkat untuk memamerkan *rendering engine* terbaru perusahaan, "KilauVis V.7.2".

"Buat sesuatu yang... *wow*," kata Pak Djatmiko, menggunakan kata "wow" seolah itu adalah istilah teknis yang sangat spesifik. "Sesuatu yang menunjukkan kekuatan KilauVis. Cepat, simpel, tapi *wow*. Klien datang minggu depan. Anggaran? Anggap saja kita sedang berhemat untuk membeli oksigen."

Barnaby, yang otaknya selalu beroperasi pada frekuensi yang sedikit berbeda dari mayoritas spesies manusia, langsung menangkap esensi tugas itu dengan caranya sendiri. "Simulasi permainan bekel, Pak?" usulnya dengan mata berbinar.

Pak Djatmiko mengerjap. "Bekel? Yang pakai bola karet membal dan biji-biji logam itu? Yang biasanya dimainkan anak perempuan di teras rumah?"

"Tepat!" seru Barnaby. "Bayangkan, Pak! Kita bisa mensimulasikan fisika pantulan bola dengan akurasi sub-milimeter, menghitung *subsurface scattering* pada permukaan karetnya, *ray tracing* waktu-nyata pada setiap goresan mikro di biji kuningan, bahkan dinamika fluida udara di sekitar objek saat dilempar! Ini akan menjadi demonstrasi *realisme* yang belum pernah ada sebelumnya!"

Pak Djatmiko memijat pelipisnya. "Barnaby, klien kita dari konsorsium manufaktur traktor dan alat berat. Mereka mungkin lebih tertarik melihat simulasi realistis lumpur yang menempel di ban traktor, bukan... biji kuningan."

"Tapi lumpur itu mudah ditebak, Pak! Bekel? Itu adalah tarian chaos yang elegan! Setiap lemparan adalah studi kasus dalam teori probabilitas dan mekanika klasik!" desak Barnaby.

"Baiklah, baiklah," desah Pak Djatmiko, menyerah. "Bekel saja. Tapi ingat, *wow*. Dan cepat. Kalau klien sampai tertidur, presentasi selanjutnya kamu yang membuat kopi. Dengan mesin rewel itu."

## Obsesi Tingkat Piksel

Bagi Barnaby, "cepat" dan "simpel" adalah konsep alien yang ia pandang dengan kecurigaan. Ia terjun ke dalam proyek simulasi bekel dengan semangat seorang penjelajah kutub yang baru menemukan benua baru yang seluruhnya terbuat dari cokelat. Ia tidak hanya memprogram fisika dasar; ia membangun model matematis untuk setiap aspek permainan yang bisa dibayangkan, dan beberapa yang tidak bisa.

Ia menghabiskan tiga hari penuh hanya untuk menyempurnakan algoritma yang mensimulasikan bagaimana debu mikroskopis di lantai akan mempengaruhi koefisien gesekan biji kuningan saat disebar. Ia berdebat sengit dengan dirinya sendiri selama enam jam tentang apakah refleksi lampu neon kantor pada bola bekel harus dihitung menggunakan *Phong shading* atau *Blinn-Phong shading* (ia akhirnya memilih Blinn-Phong, tapi tetap merasa sedikit tidak puas). Ia bahkan mencoba memasukkan variabel untuk kelembaban udara dan pengaruh medan magnet bumi minor pada lintasan bola.

"Ini bukan sekadar simulasi, ini adalah penciptaan ulang digital dari sebuah fenomena!" gumamnya pada layar monitornya, yang kini menampilkan biji bekel virtual dengan detail yang begitu tinggi sehingga orang bisa melihat goresan-goresan individual yang ditinggalkan oleh proses manufaktur pabrik di Tiongkok.

Rekan-rekan kerjanya mulai menatapnya dengan campuran antara kasihan dan kekhawatiran. Ibu Warung di seberang kantor, Bu Laksmi, yang bijaksana dalam cara yang hanya bisa dimiliki oleh seseorang yang telah menyaksikan ribuan transaksi Indomie dan es teh manis, berkomentar saat Barnaby membeli kopi ketiga sebelum jam makan siang, "Hidup itu kayak main bekel, Mas. Kadang bolanya mantul lurus, kadang melenceng kena biji yang nggak disangka. Jangan terlalu dipikirin goresannya, yang penting bisa diambil semua sebelum bolanya jatuh lagi." Barnaby hanya mengangguk kosong, pikirannya masih terpaku pada *shader graph* yang kompleks untuk mensimulasikan noda sidik jari samar di permukaan bola karet.

## Ketika Simulasi Mulai Aneh

Masalah dimulai ketika Barnaby menjalankan simulasi versi 0.8.7b. Bola bekel virtual itu memantul dengan presisi yang matematis sempurna, terlalu sempurna. Biji-biji kuningan virtual, ketika ditinggalkan sendirian dalam simulasi, mulai secara spontan mengatur diri mereka dalam pola-pola geometris yang rumit – terkadang spiral Fibonacci, terkadang fraktal Mandelbrot mini.

"Aneh," gumam Barnaby. "Mungkin ada *bug* di *random number generator*-nya."

Tapi keanehan itu meningkat. Suatu pagi, simulasi bekelnya menampilkan bola yang memantul tepat tiga kali sebelum berhenti, dan beberapa detik kemudian, mesin kopi di pantry mengeluarkan suara tersedak yang mengerikan dan mati total. Keesokan harinya, simulasi menunjukkan tujuh biji kuningan berbaris rapi menghadap pintu keluar, dan tak lama kemudian, Pak Djatmiko menerima telepon bahwa traktor mainan cucunya hilang.

Barnaby mulai curiga bahwa KilauVis V.7.2, dikombinasikan dengan algoritmanya yang terlalu rinci, telah secara tidak sengaja menciptakan sesuatu yang lebih dari sekadar simulasi. Sesuatu yang... mengamati? Atau mungkin hanya sangat, sangat pandai menebak berdasarkan data mikro yang tidak terlihat? Ia mencoba "men-debug" keanehan itu, menambahkan lebih banyak variabel acak dan "noise" ke dalam sistem. Hasilnya? Simulasi mulai menampilkan visualisasi samar tentang peristiwa masa depan yang sangat spesifik dan absurd.

"Ini tidak bagus," pikir Barnaby, saat simulasi menunjukkan gambaran buram tentang hamster peliharaan akuntan kantor yang mengenakan topi koboi kecil. "Ini benar-benar tidak bagus."

## Hari Demo yang Tak Terlupakan

Hari demo tiba lebih cepat dari yang diinginkan Barnaby. Klien – tiga pria berjas mahal yang tampak seolah-olah mereka lebih suka berada di lapangan golf atau di ruang rapat yang membahas akuisisi perusahaan baja – duduk dengan ekspresi bosan di ruang presentasi. Pak Djatmiko berkeringat dingin di sebelah Barnaby.

"Baiklah," Barnaby memulai, suaranya sedikit bergetar. "Ini adalah demonstrasi *rendering engine* KilauVis V.7.2, menampilkan... simulasi permainan bekel dengan tingkat realisme yang belum pernah tercapai sebelumnya."

Ia menjalankan simulasi. Di layar besar, bola bekel virtual memantul dengan indah, biji-biji kuningan berkilauan dengan refleksi yang sempurna. Para klien tampak sedikit tertarik, mungkin karena ini adalah hal paling berwarna yang mereka lihat sepanjang hari.

"Perhatikan detailnya," kata Barnaby, mencoba mengabaikan firasat buruknya. "Setiap goresan, setiap pantulan cahaya..."

Tiba-tiba, simulasi berkedip. Alih-alih permainan bekel, layar kini menampilkan visualisasi *wireframe* dari salah satu klien – pria paling tinggi dengan dasi kuning cerah – berjalan keluar ruangan, lalu tersandung sesuatu yang tidak terlihat, dan jatuh dengan gaya yang sangat tidak elegan. Di bawah visualisasi itu, muncul teks: "Probabilitas Kejadian: 87.4%. Penyebab: Kulit Pisang Hipotetis."

Ruangan menjadi sunyi senyap. Klien berdasi kuning menatap layar, lalu ke lantai di depannya (yang bersih tanpa kulit pisang), lalu kembali ke layar dengan ekspresi bingung bercampur marah. Pak Djatmiko tampak seperti baru saja menelan bola bekel sungguhan.

"Kulit pisang?" tanya klien itu dengan nada berbahaya.

"Eh... itu... bagian dari simulasi chaos probabilistik?" gagap Barnaby. "Menunjukkan kemampuan *engine* untuk memprediksi... kemungkinan acak?"

Presentasi berakhir dengan sangat cepat setelah itu. Tidak ada tepuk tangan. Hanya keheningan yang canggung dan tatapan tajam dari Pak Djatmiko.

## Epilog di Departemen Bunyi

Barnaby tidak dipecat. Sebagai gantinya, ia dipindahkan ke departemen baru yang misterius bernama "Divisi Optimalisasi Pengalaman Audio Taktil Keyboard", di mana tugas utamanya adalah memastikan bunyi ketukan keyboard di seluruh kantor memiliki tingkat "klik" yang memuaskan secara psikologis namun tidak mengganggu.

Proyek simulasi bekel dibatalkan secara resmi. Namun, beberapa minggu kemudian, file simulasi versi 0.9.1 (versi terakhir sebelum demo bencana) secara misterius bocor ke internet. File itu menjadi sensasi kultus di kalangan fisikawan teoretis yang terpesona oleh perilakunya yang aneh, programmer grafis yang mengagumi *rendering*-nya, dan, yang paling aneh, para pemain bekel profesional semi-kompetitif yang menggunakannya untuk menganalisis strategi lemparan tingkat lanjut.

Barnaby, sambil menguji sampel suara ketukan tombol "spacebar" ke-47 hari itu, kadang-kadang bertanya-tanya apakah simulasi bekelnya benar-benar hanya algoritma yang terlalu rumit, atau apakah ia, secara tidak sengaja, telah membuka pintu ke pemahaman yang lebih dalam tentang alam semesta melalui pantulan bola karet dan biji kuningan. Lalu ia mengangkat bahu. Setidaknya bunyi keyboard ini cukup memuaskan.

---
**Illustration:** "A hyper-realistic, almost photograph-like rendering of a single brass 'bekel' seed resting on a polished wooden floor. The seed has incredibly detailed micro-scratches. Reflected in its shiny surface is not the room, but a bizarre, swirling starscape reminiscent of a nebula, hinting at the complex simulation running within. The overall mood is absurdly serious and technologically advanced for such a mundane object."