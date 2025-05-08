# Logika Render Pasar Malam

## Krisis Kompilasi Awan Kumulus

Budi Pranoto, seorang pria yang hidupnya berputar di antara kurung kurawal, titik koma, dan keputusasaan algoritmis, sedang menatap monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi objek yang berutang uang dalam jumlah besar. Di layar, alih-alih hamparan awan kumulus fotorealistik yang lembut dan megah seperti yang dijanjikan kliennya (sebuah perusahaan game ambisius yang ingin membuat simulator cuaca paling akurat sedunia, mungkin karena bosnya pernah kehujanan saat piknik), yang muncul adalah serangkaian polihedron berwarna putih keabu-abuan yang bergerigi tajam, melayang dengan kaku di langit digital biru terang yang menyakitkan mata. Awan-awan itu lebih mirip sekumpulan batu apung raksasa yang lupa dihaluskan sudutnya daripada gumpalan uap air atmosferik.

"Ini bukan awan," gumam Budi pada keyboardnya, yang tetap diam membisu, tidak menawarkan solusi atau bahkan simpati murahan. "Ini... ini artefak kompresi JPEG yang entah bagaimana mendapatkan kesadaran spasial tiga dimensi dan memutuskan untuk menginvasi langitku."

Kegagalan *procedural generation*-nya kali ini terasa sangat personal. Setelah berminggu-minggu menyempurnakan *noise function*, mengatur parameter *scattering*, dan mencoba merayu *shader*-nya agar berperilaku baik, hasilnya tetap saja sebuah bencana geometris. Kliennya, seorang pria bernama Pak Hardiman yang berkomunikasi nyaris sepenuhnya melalui emoji jempol ke bawah, pasti tidak akan senang.

Merasa otaknya mulai me-render pesan *error* 404 eksistensial (meskipun dia bersumpah tidak akan menggunakan kata itu), Budi memutuskan butuh udara segar. Atau setidaknya, udara yang tidak berbau ozon samar dari komputernya yang bekerja terlalu keras. Pilihan jatuh pada Pasar Malam Gelombang Sinus, sebuah institusi lokal yang terkenal karena tingkat keanehannya yang berfluktuasi secara tidak terduga, mirip, yah, gelombang sinus. Orang bilang tempat itu punya daya tarik tersendiri, meskipun daya tarik itu seringkali berupa medan magnet aneh yang membuat kompas berputar liar dan nafsu makan jagung bakar meningkat secara eksponensial.

## Titik Masuk dan Artefak Visual Pertama

Memasuki gerbang Pasar Malam Gelombang Sinus terasa seperti melangkah ke dalam sebuah *engine* grafis yang sedang mengalami *memory leak* parah. Lengkungan gerbang yang seharusnya megah tampak sedikit miring, seolah-olah titik pivotnya salah ditempatkan beberapa piksel ke kiri. Lampu-lampu neon yang menghiasinya berkedip dengan pola yang tidak berirama, dan tepian cahayanya menunjukkan *aliasing* yang begitu parah sehingga Budi merasa perlu mengaktifkan opsi *anti-aliasing* FXAA di otaknya, yang tentu saja tidak ada.

Suara hiruk pikuk khas pasar malam terdengar, tetapi seperti di-encode dengan *bitrate* yang terlalu rendah. Tawa anak-anak terdengar pecah dan terdistorsi, musik dangdut dari pengeras suara rombeng terdengar seperti versi 8-bit yang dimainkan melalui modem dial-up, dan teriakan penjual "Dua ribu tiga! Dua ribu tiga!" terdengar seperti sampel audio yang diulang secara *looping* dengan buruk.

Di sebelah kiri, wahana Kora-Kora berayun dengan gerakan yang aneh. Alih-alih busur pendulum yang mulus, kapal bajak laut itu bergerak dalam serangkaian segmen lurus pendek yang patah-patah, seolah mengikuti *pathfinding algorithm* yang ditulis oleh programmer magang yang baru belajar konsep vektor. Penumpang di dalamnya berteriak, entah karena keseruan atau karena hukum fisika yang dilanggar secara terang-terangan.

Di depan, sebuah stan permainan lempar gelang ke botol menarik perhatian Budi. Botol-botolnya disusun rapi, tetapi ketika seorang anak mencoba melempar, gelangnya tampak menembus leher botol tanpa efek apa pun. "Ah, maaf Dik," kata penjaganya dengan cengiran lebar yang memperlihatkan gigi berlapis krom. "Sepertinya *collision detection*-nya lagi agak *glitchy* malam ini. Coba lagi besok, mungkin sudah di-*patch*."

Budi mulai curiga bahwa keputusannya datang ke sini mungkin bukan untuk mencari udara segar, melainkan untuk terjun lebih dalam ke lubang kelinci *bug* dan anomali komputasional. Setidaknya, jagung bakarnya pasti normal, kan?

## Interogasi Tekstur Kerak Telor

Perut Budi, yang tampaknya tidak terpengaruh oleh distorsi realitas di sekitarnya, menuntut perhatian. Dia mengikuti aroma gurih yang anehnya stabil dan menemukan sebuah gerobak kerak telor yang dikelola oleh seorang pria tua dengan tatapan mata yang terlalu bijaksana untuk seseorang yang pekerjaannya melibatkan membalik adonan telur di atas wajan arang.

"Satu porsi, Pak," kata Budi.

Pria tua itu mengangguk pelan, gerakannya lambat dan terukur, seolah setiap frame animasinya di-render dengan hati-hati. "Ah, anak muda. Mencari resolusi di tengah kekacauan *noise* ini?" tanyanya, sambil menuangkan adonan ke wajan.

Budi mengerjap. "Maaf, Pak?"

"Pasar malam ini," lanjut pria tua itu, menaburkan kelapa sangrai dan ebi, "adalah sebuah kanvas besar. Setiap wahana, setiap teriakan, setiap aroma jagung bakar... hanyalah *pixel shader* yang berbeda, mencoba menampilkan tekstur kehidupan." Dia membalik kerak telornya dengan spatula yang gagangnya terbuat dari sesuatu yang tampak seperti *heatsink* prosesor bekas. "Kadang, teksturnya tampak jelas, *high-definition*. Kadang... yah, kadang seperti peta *bump map* yang korup."

Budi, yang terbiasa dengan metafora aneh dari rekan-rekan programmernya, memutuskan untuk bermain ikut. "Jadi, Bapak ini semacam... *rendering engine* untuk kerak telor?"

Pria tua itu tertawa, suara tawanya seperti *cache* yang sedang dibersihkan. "Bisa dibilang begitu. Saya hanya memastikan *alpha channel* pada telur ini tepat, agar transparansi maknanya tidak hilang." Dia menyerahkan kerak telor yang sudah matang kepada Budi. Keraknya tampak normal, syukurlah. "Ingat, anak muda," tambahnya dengan nada konspiratif, "semua ini berjalan di atas Algoritma Inti. Jika Algoritma itu mulai kehilangan presisi *floating-point*-nya... yah, kita semua bisa berakhir sebagai *wireframe*."

Budi membayar dengan perasaan campur aduk antara geli dan sedikit khawatir. Apakah pria ini benar-benar filosofis, atau hanya terlalu banyak menghirup asap arang yang tercampur dengan anomali spasial pasar malam? Sambil menggigit kerak telornya (yang rasanya, untungnya, sangat normal dan lezat), Budi melanjutkan perjalanannya, kini lebih waspada terhadap 'tekstur' di sekitarnya.

## Bianglala dan Pergulatan Anti-Aliasing

Bianglala raksasa di tengah pasar malam tampak seperti kandidat pelarian berikutnya dari logika konvensional. Putarannya tidak konstan; kadang cepat, kadang melambat tanpa alasan jelas, seolah *frame rate*-nya tidak stabil. Gondola-gondolanya berayun sedikit lebih liar dari yang seharusnya, mungkin karena masalah *physics engine*. Tapi Budi butuh perspektif, secara harfiah.

Operator bianglala adalah seorang pemuda kurus dengan kacamata tebal yang lensanya membiaskan cahaya seperti prisma yang rusak. Dia sedang sibuk mengelap panel kontrol dengan kain mikrofiber. "Naik, Mas? Pemandangannya lumayan malam ini, kalau Anda bisa mengabaikan *aliasing* di lampu-lampu gedung sana," katanya tanpa menoleh.

"Aliasing?" ulang Budi, merasa seperti menemukan sesama penderita di dunia yang aneh ini.

"Iya! Lihat itu!" Pemuda itu menunjuk ke arah cakrawala kota yang gemerlap di kejauhan saat gondola Budi mulai naik. "Tepi gedungnya bergerigi! Kurang *supersampling*, jelas. Saya sudah bilang ke manajemen, kita perlu *upgrade* realitas ini ke resolusi 4K minimal, tapi mereka bilang anggarannya cuma cukup untuk *bilinear filtering*." Dia menghela napas dramatis. "Orang tidak menghargai keindahan *render* yang mulus zaman sekarang."

Dari ketinggian, Pasar Malam Gelombang Sinus tampak lebih aneh lagi. Tata letaknya tidak simetris atau bahkan logis. Jalan setapak berkelok-kelok membentuk pola fraktal yang rumit. Stan-stan tampak berkumpul dalam klaster-klaster aneh, dipisahkan oleh ruang kosong yang tidak bisa dijelaskan. "Apakah ini... sengaja dibuat seperti ini?" tanya Budi lebih pada dirinya sendiri.

"Oh, tentu," sahut si operator dari bawah melalui interkom yang berderak. "Ini desain *procedural*, katanya. Menggunakan algoritma 'Kesenangan Tak Terduga versi 2.7'. Hasilnya memang agak... abstrak. Tapi hei, setidaknya *draw distance*-nya lumayan."

Gondola Budi mencapai puncak, lalu mulai turun dengan kecepatan yang tiba-tiba meningkat, membuat perutnya serasa di-*unzip*. Dia mencengkeram pegangan erat-erat, bertanya-tanya apakah algoritma kesenangan tak terduga itu juga mencakup simulasi jatuh bebas yang tidak disengaja.

## Debugging Rumah Hantu

Setelah selamat dari bianglala (atau mungkin hanya berhasil melewati *beta testing*-nya), Budi memutuskan untuk menghadapi ketakutan terakhir: Rumah Hantu. Biasanya dia menghindari tempat seperti ini, tapi rasa penasarannya kini melebihi rasa takutnya pada boneka seram yang digerakkan pneumatik.

Pintu masuknya adalah mulut monster raksasa yang giginya tampak seperti poligon kasar yang belum di-*smooth*. Di dalam, lorongnya gelap gulita, tetapi alih-alih suara jeritan atau tawa jahat, yang terdengar adalah dengungan rendah server dan ketukan keyboard yang sporadis.

Di sebuah tikungan, alih-alih hantu kuntilanak, Budi menemukan sebuah ruangan kecil yang terang benderang. Di dalamnya, seorang wanita muda dengan rambut dikuncir kuda sedang menatap beberapa monitor yang menampilkan diagram alir kompleks dan baris-baris kode. Di dinding tergantung papan tulis putih besar bertuliskan: "TODO: Fix Pocong V.2.1 Clipping Bug (Issue #734), Optimize Bat Swarm Particle Effect, Reduce Latency on Chainsaw Scare Trigger."

Wanita itu menoleh, tampak kaget melihat Budi. "Lho? Pengunjung? Maaf, jalur ini seharusnya ditutup untuk *debugging*."

"Debugging?" tanya Budi, otaknya langsung berputar.

"Iya," kata wanita itu sambil menghela napas. "Algoritma Inti yang disebut Pak Tua Kerak Telor tadi itu... yah, agak rewel akhir-akhir ini. Kami mencoba menjaga agar 'pengalaman pasar malam' ini tetap berjalan, tapi terus menerus ada *glitch*. Hantu menembus dinding, suara jeritan tidak sinkron, mesin asap mengeluarkan bau durian..." Dia menunjuk ke sebuah diagram. "Ini semacam... instalasi seni interaktif berskala besar, atau mungkin simulasi sosial yang salah arah. Jujur, dokumentasinya sangat buruk."

Budi terdiam. Jadi, semua keanehan ini... disengaja? Atau setidaknya, merupakan hasil dari sistem yang sengaja dibuat rumit dan sekarang mulai rusak?

"Jadi, jagung bakar berbentuk dodecahedron itu...?"

Wanita itu mengernyit. "Ah, itu *bug* lama di *generator mesh* makanan. Kami sudah memasukkannya ke *backlog*, tapi prioritasnya rendah."

## Resolusi atau Sekadar Reboot?

Budi keluar dari Rumah Hantu, bukan dengan perasaan takut, melainkan dengan semacam pencerahan yang membingungkan. Dia berjalan kembali melewati keramaian pasar malam, kini melihat semuanya dengan kacamata baru. Kora-Kora yang bergerak patah-patah, permainan lempar gelang yang *glitchy*, lampu neon yang *aliased* – semuanya adalah bagian dari desain, entah itu disengaja atau tidak.

Dia melihat Pak Tua Kerak Telor di kejauhan, sedang melayani pelanggan lain. Pria tua itu menangkap pandangan Budi dan tersenyum penuh arti, seolah berkata, "Sudah kubilang, kan?"

Apakah ada solusi? Apakah 'Algoritma Inti' itu bisa diperbaiki? Atau apakah Pasar Malam Gelombang Sinus ini memang ditakdirkan untuk selamanya menjadi taman bermain digital yang semi-fungsional dan sangat absurd? Budi tidak tahu, dan anehnya, dia tidak terlalu peduli lagi.

Dia berjalan ke arah penjual jagung bakar terdekat. "Satu, Pak," katanya.

Penjual itu menyerahkan sebuah jagung bakar yang, benar saja, setiap bijinya berbentuk dodecahedron kecil yang sempurna, berkilauan karena mentega. Budi menatapnya sejenak, lalu mengangkat bahu dan menggigitnya. Rasanya tetap seperti jagung bakar. Mungkin sedikit lebih... terstruktur.

Mungkin, pikir Budi sambil berjalan keluar dari gerbang pasar malam yang masih miring itu, tidak semua *bug* perlu diperbaiki. Beberapa di antaranya mungkin hanya... fitur tak terduga dari realitas yang aneh ini. Dan awan polihedron di komputernya? Mungkin itu bukan kegagalan, tapi awal dari gaya seni baru. Atau mungkin dia hanya butuh tidur.

---
**Illustration:** "A slightly chaotic night market scene where everything has a subtle low-polygon, glitchy aesthetic. A confused programmer type character is buying a corn on the cob, but the corn kernels are shaped like perfect tiny dodecahedrons. In the background, a Ferris wheel has jagged, aliased lights, and a Kora-Kora ride swings in jerky, straight-line segments. An old man selling 'kerak telor' (egg crepes) nearby has a wise, knowing expression, and his stall subtly incorporates computer heatsinks."