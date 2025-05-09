# Hieroglif Mengambang di Luar Wadah

## Sang Firaun dan Kegelisahan Digitalnya

Firaun Phteven VII, penguasa seluruh Mesir Hulu, Hilir, dan beberapa bagian lahan parkir unta yang strategis di Kadesh, sedang tidak senang. Bukan karena Sungai Nil terlambat banjir sepersekian detik dari jadwal kosmiknya, bukan pula karena persediaan anggur kurma di gudang istana mulai menipis (meskipun itu juga masalah yang akan segera ia delegasikan dengan penuh semangat). Ketidaksenangan Firaun kali ini bersifat lebih... digital. Atau setidaknya, sedigital mungkin di era ketika satu-satunya 'jaringan' yang dikenal adalah jaringan irigasi dan satu-satunya 'bug' adalah kumbang scarab sungguhan yang kadang menyelinap ke dalam roti.

"Nebkaure!" suara Firaun menggema di Aula Tablet Agung, sebuah ruangan yang baru saja direnovasi dengan lapisan emas tambahan dan apa yang oleh arsitek kerajaan disebut sebagai 'ventilasi silang yang optimal untuk perenungan ilahi dan troubleshooting'. "Kemari kau, wahai Kepala Divisi Teknologi Papirus Terpadu ku yang entah kenapa selalu tampak selangkah di belakang inovasi!"

Nebkaure Scriptos, seorang pria kurus dengan lingkaran hitam permanen di bawah matanya yang menandakan terlalu banyak malam dihabiskan menatap gulungan papirus yang berpendar redup, tergopoh-gopoh masuk. Ia membawa sebuah tablet tanah liat tipis yang anehnya terhubung ke gulungan papirus besar di dinding melalui serangkaian kabel tembaga yang rumit. Ini adalah 'Antarmuka Kerajaan V.3.2b', sebuah proyek ambisius Firaun untuk mendigitalkan seluruh aspek pemerintahannya, dari dekrit ilahi hingga daftar belanja mingguan Ratu. Tentu saja, kata 'digitalkan' di sini digunakan dengan sangat longgar, lebih merujuk pada upaya menampilkan hieroglif di papirus bercahaya daripada barisan nol dan satu.

"Ada apa, Paduka Cahaya Gurun Pasir, Pelindung Buaya Nil, dan Pelanggan Setia Layanan Streaming Doa?" tanya Nebkaure, berusaha menyembunyikan kelelahannya di balik formalitas.

"Lihat ini!" Firaun menunjuk dengan tongkat kerajaannya – yang ujungnya baru saja dimodifikasi menjadi *stylus* – ke arah papirus raksasa yang menampilkan halaman depan Portal Resmi Kerajaan Mesir. "Lihatlah kehinaan ini! Penghinaan visual yang membuat Dewa Ra pun ingin memakai kacamata hitam!"

Nebkaure menyipitkan mata. Halaman itu tampak seperti biasa: gambar Firaun Phteven VII yang gagah berani (hasil *retouching* intensif menggunakan arang dan doa), berita terbaru tentang panen gandum (selalu 'melimpah ruah', sesuai mandat kerajaan), dan tautan ke 'Galeri Proyek Pembangunan Piramida Terkini'.

"Saya... saya tidak melihat ada yang salah, Yang Mulia," kata Nebkaure hati-hati. "Semua elemen tampak berada dalam `<div>` yang telah ditentukan. `Margin`-nya konsisten, `padding`-nya..."

"Padding?!" Firaun memotong. "Jangan bicara padaku soal padding ketika Anubis-ku melayang seperti hantu penasaran di luar kotak persembahannya! Lihat!" Ia menusuk-nusuk layar dengan *stylus*-nya. Memang benar, ikon kecil Dewa Anubis berkepala jakal, yang seharusnya berada rapi di samping daftar ritual pemakaman terbaru, kini malah sedikit mengambang ke kiri, menutupi sebagian teks tentang pentingnya membayar pajak tepat waktu. "Ini bencana! Bagaimana rakyatku bisa serius mempersiapkan kehidupan setelah kematian jika ikon dewa kematiannya saja tidak bisa diam di tempat? Ini merusak seluruh *user experience* keabadian!"

Narator kisah ini, seorang juru tulis rendahan yang bertugas mencatat kehebatan Firaun (dan sesekali melebih-lebihkan demi bonus akhir tahun berupa keranjang buah ara), merasa perlu menambahkan bahwa Firaun Phteven VII memiliki visi desain yang jauh melampaui zamannya. Ketidakmampuan Nebkaure untuk memahami konsep estetika ilahi inilah yang seringkali menyebabkan frustrasi bagi sang penguasa bijak. Tentu saja.

## Debugging dengan Sesajen dan Umpatan

"Mungkin ini masalah `float`, Paduka," Nebkaure mencoba menjelaskan dengan sabar, meskipun urat di pelipisnya mulai berkedut. "Atau mungkin ada konflik dengan properti `z-index` dari elemen Piramida Latar Belakang..."

"Float? Z-index?" Firaun mendengus. "Kedengarannya seperti mantra murahan dari penyihir Nubia. Aku tidak peduli dengan jargonmu, Nebkaure! Aku ingin Anubis kembali ke kotaknya! Sekarang! Sebelum ia memutuskan untuk benar-benar melayang ke alam baka dan meninggalkan kita tanpa panduan!"

Nebkaure menghela napas dalam-dalam, aroma dupa dan ozon samar dari teknologi papirus aneh itu memenuhi paru-parunya. Ia mulai memeriksa 'kode sumber' – serangkaian hieroglif rumit yang tertulis di tablet tanah liatnya. Hieroglif ini, menurut legenda istana (yang mungkin disebarkan oleh Nebkaure sendiri untuk menaikkan gajinya), diilhami langsung oleh Dewa Thoth saat ia sedang bosan menunggu giliran main Senet.

"Hmm, aneh," gumam Nebkaure. "Selector `.anubis-container` terlihat benar. `position: relative;` sudah diatur. Di dalamnya, `.ikon-anubis` seharusnya `position: absolute; top: 10px; left: 10px;`..." Ia menggaruk-garuk kepalanya yang mulai botak. "Tidak ada yang aneh di sini."

"Mungkin ini ulah bangsa Het!" seru Firaun tiba-tiba, matanya menyala-nyala dengan paranoia khas penguasa absolut. "Mereka pasti meretas sistem kita! Mereka iri dengan desain responsif kuil Karnak kita!"

"Dengan segala hormat, Paduka," kata Nebkaure datar, "Untuk meretas sistem kita, bangsa Het pertama-tama perlu menemukan cara menyalakan benda ini. Saya ragu mereka sudah melewati tahap 'memukulkan dua batu'."

"Kalau begitu... roh jahat!" Firaun bersikeras. "Roh jahat yang iri dengan keindahan gradasi warna matahari terbenam di header situs kita! Mungkin kita perlu melakukan ritual pengusiran `!important`!"

Nebkaure memijat pangkal hidungnya. "Paduka, saya cukup yakin masalahnya ada di CSS, bukan di alam gaib. Meskipun, terkadang, keduanya terasa sangat mirip." Ia kembali menatap kode hieroglif itu. Sesuatu menarik perhatiannya. Di beberapa baris acak, terselip hieroglif yang tidak biasa: gambar burung hantu dengan ekspresi sangat bingung. Itu bukan bagian dari set karakter standar Thoth.

"Apa ini?" gumamnya, menunjuk hieroglif burung hantu itu. "Saya tidak ingat pernah menggunakan ini."

"Oh, itu?" Firaun berkata acuh tak acuh. "Itu Burung Hantu Kebingungan. Aku menambahkannya kemarin. Kelihatannya lucu. Memberi sentuhan... *whimsical*."

Narator merasa perlu mencatat betapa jeniusnya Firaun menambahkan elemen humor halus ke dalam kode yang sakral, sebuah bukti kecerdasan artistiknya yang tak tertandingi. Nebkaure, di sisi lain, merasakan firasat buruk yang familiar.

"Paduka," kata Nebkaure sepelan mungkin, "Apakah Paduka... *menambahkan* hieroglif ini... ke dalam *stylesheet*?"

"Tentu saja! Aku menempatkannya di beberapa tempat yang terlihat kosong. Seperti dekorasi. Kenapa?"

Nebkaure merasakan darahnya surut dari wajahnya. "Paduka... hieroglif itu... apakah Paduka memberinya nama kelas atau ID?"

"Nama? Untuk apa? Itu hanya gambar lucu."

Nebkaure menutup matanya sejenak, mengumpulkan sisa-sisa kewarasannya. Ia tahu apa yang terjadi. Entah bagaimana, sistem interpretasi hieroglif-ke-CSS yang rewel itu mengenali Burung Hantu Kebingungan sebagai selector CSS yang tidak valid namun tetap mencoba memprosesnya, menyebabkan kekacauan pada elemen-elemen berikutnya, termasuk Anubis malang yang kini mengambang tanpa tujuan.

Namun, sebelum Nebkaure bisa menjelaskan teori ini, fokus mereka teralihkan.

## Misteri Stylus yang Tertidur

"Tunggu sebentar," kata Firaun, menyipitkan mata ke sudut ruangan. "Sejak kapan Meowses tidur di atas *itu*?"

Meowses adalah kucing kuil kesayangan Firaun, seekor makhluk berbulu oranye gembul yang diyakini sebagai titisan Dewi Bastet dalam mode 'sangat malas'. Dan 'itu' yang dimaksud Firaun adalah tablet *stylus* kerajaan – perangkat input utama untuk mengedit Portal Kerajaan. Meowses memang sedang tertidur pulas di atas permukaan datar tablet itu, dagunya bersandar nyaman di area yang biasanya digunakan untuk menggambar hieroglif baru.

"Meowses!" Nebkaure berseru, lebih karena terkejut daripada marah. Kucing itu hanya membuka sebelah mata, mendengkur lebih keras, lalu kembali tidur.

"Singkirkan dia!" perintah Firaun. "Bulu kucing bisa menyebabkan *error rendering*! Aku pernah membacanya di suatu tempat... mungkin di pamflet kesehatan dari tabib istana."

Dengan hati-hati, Nebkaure mengangkat Meowses dari tablet. Kucing itu menggeliat malas, memprotes gangguan tidurnya dengan suara 'mrowrr' yang terdengar sangat tidak ilahi. Saat Nebkaure meletakkan Meowses di atas bantal sutra terdekat, matanya menangkap sesuatu di layar papirus raksasa.

Ikon Anubis tiba-tiba kembali ke posisinya yang benar di dalam kotaknya.

Hening sejenak. Firaun dan Nebkaure saling pandang, lalu menatap layar, lalu menatap kucing yang kini sedang menjilati kakinya seolah tidak terjadi apa-apa.

"Apa... apa yang baru saja terjadi?" tanya Firaun, bingung.

Nebkaure menatap tablet *stylus* yang kini bebas dari kucing. Lalu ia menatap hieroglif Burung Hantu Kebingungan yang masih ada di kode sumber. Sebuah teori baru, yang lebih absurd namun anehnya lebih masuk akal dalam konteks ini, mulai terbentuk di benaknya.

"Paduka," kata Nebkaure perlahan, "Saya rasa... saya rasa Meowses tidak hanya tidur di atas tablet."

"Lalu apa?"

"Saya rasa... dagunya yang bergetar saat mendengkur... secara tidak sengaja menghasilkan input acak pada tablet. Dan entah bagaimana," Nebkaure menelan ludah, "Input acak itu... adalah hieroglif Burung Hantu Kebingungan yang Paduka tambahkan. Setiap kali Meowses mendengkur cukup keras di titik yang tepat, ia secara efektif 'mengetikkan' hieroglif itu ke dalam *stylesheet* kita, menyebabkan bug."

Keheningan yang mengikuti penjelasan ini begitu pekat, Anda bisa mengawetkannya dan menjualnya sebagai suvenir turis.

Narator, tentu saja, melihat ini sebagai bukti lain kehebatan Firaun. Bahkan hewan peliharaannya pun secara naluriah terlibat dalam proses kreatif dan *debugging*! Sungguh sebuah rumah tangga yang diberkahi secara ilahi!

## Resolusi Berbulu dan Visi Baru

Firaun Phteven VII menatap Meowses, lalu ke layar, lalu ke Nebkaure. Ekspresinya berubah dari kebingungan menjadi... pencerahan?

"Jadi," kata Firaun, seulas senyum aneh tersungging di bibirnya. "Kucingku... memperbaiki CSS-nya?"

"Secara teknis, Paduka, kucing Paduka *menyebabkan* masalahnya, lalu secara tidak sengaja *berhenti* menyebabkannya ketika saya memindahkannya," koreksi Nebkaure hati-hati.

"Detail teknis!" Firaun melambaikan tangannya dengan acuh. "Intinya adalah, intervensi ilahi melalui agen berbulu telah menyelamatkan citra digital kerajaan! Ini pertanda!"

"Pertanda untuk apa, Paduka?" tanya Nebkaure, takut-takut.

"Pertanda bahwa kita selama ini salah mendekati teknologi! Kita terlalu bergantung pada logika manusia yang rapuh!" Firaun mengangkat Meowses tinggi-tinggi. Kucing itu hanya menguap. "Mulai hari ini, Nebkaure, aku ingin kau mengembangkan antarmuka baru! Antarmuka yang ditenagai oleh... Kucing!"

Nebkaure hanya bisa menatap kosong. "Antarmuka... ditenagai kucing, Paduka?"

"Tepat! Biarkan dengkuran mereka mengontrol *server*! Biarkan cakaran mereka mendesain *layout*! Biarkan ketidakpedulian agung mereka menentukan *user flow*! Ini akan merevolusi cara kita berinteraksi dengan papirus digital! Kita akan menyebutnya... *Feline User Experience*! Atau disingkat... FUX!"

Nebkaure Scriptos tidak mengatakan apa-apa. Ia hanya membayangkan masa depannya: mencoba menjelaskan konsep *grid layout* kepada sekumpulan kucing kuil yang lebih tertarik mengejar titik laser atau tidur siang di atas *hardware* paling mahal. Ia mendesah dalam hati. Setidaknya, ini akan menjadi tantangan teknis yang menarik. Dan mungkin, hanya mungkin, gajinya akan dinaikkan. Atau ia akan berakhir sebagai mumi prematur yang diisi dengan catnip. Di Mesir era Firaun Phteven VII, keduanya tampak sama mungkinnya.

Sementara itu, di layar papirus raksasa, ikon Anubis duduk manis di kotaknya, tidak menyadari bahwa stabilitasnya yang baru saja ditemukan mungkin akan segera diganggu oleh seekor kucing oranye gembul yang ditunjuk sebagai Direktur Kreatif baru.

---
**Illustration:** "An ancient Egyptian Pharaoh (Phteven VII) looking stressed, pointing angrily at a glowing digital papyrus screen displaying a broken website layout with misplaced hieroglyphs (specifically a floating Anubis icon and random confused owl hieroglyphs in the code). Next to him, his exasperated tech advisor (Nebkaure Scriptos) facepalms. The clear cause of the problem: a large, fluffy orange temple cat (Meowses) is peacefully sleeping directly on the Pharaoh's ornate stylus tablet which is connected by glowing wires to the papyrus screen. The style should be humorous, slightly cartoonish, mixing ancient Egyptian motifs (hieroglyphs, gold decorations, Pharaoh attire) with absurd retro-futuristic digital elements (glowing screens, wires, blinking lights in the pyramid interior background)."