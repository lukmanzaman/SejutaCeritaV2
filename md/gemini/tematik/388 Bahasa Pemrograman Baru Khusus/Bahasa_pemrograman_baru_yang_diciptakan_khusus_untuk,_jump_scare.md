# Logika yang Mengejutkan

## Di Sudut Lembap Inovasi (atau Kegilaan)

Malam itu, seperti banyak malam sebelumnya, udara di Laboratorium Komputasi Terapan Lanjutan (yang oleh mahasiswa lebih dikenal sebagai "Gua Kelelawar Digital" karena ventilasinya yang buruk dan populasi serangga nokturnal yang mencurigakan) terasa berat oleh aroma kombinasi unik: debu buku-buku pemrograman usang, solder yang baru saja mendingin, dan minuman energi rasa leci-kemangi yang merupakan bahan bakar utama Karyo Pranoto. Di sebelahnya, Profesor Agastya Jenggot, seorang pria yang jenggotnya lebih menyerupai ekosistem mini daripada hiasan wajah, sedang mengetuk-nuk ketukan ritmis yang mengganggu pada keyboard mekanisnya yang sudah menguning—sebuah artefak dari era ketika "megabyte" masih dianggap sebagai ukuran yang boros.

"Sudah hampir," gumam Profesor Jenggot, matanya yang berbinar-binar memantulkan barisan kode hijau fosfor di layar CRT kuno. "Sedikit lagi polesan pada handler exception-nya, Karyo. Kita tidak ingin pengguna mengalami serangan jantung betulan, hanya... simulasi yang sangat meyakinkan."

Karyo mengangguk, meskipun kepalanya terasa seperti dipenuhi kapas basah bercampur kafein. Mereka sedang mengerjakan sesuatu yang, dalam benak Karyo yang terlalu bersemangat dan kurang tidur, akan merevolusi... yah, sesuatu. Mungkin industri game horor indie. Atau mungkin sistem notifikasi alarm kebakaran. Atau, yang lebih mungkin, hanya akan menjadi catatan kaki paling aneh dalam sejarah ilmu komputer yang terlupakan. Mereka sedang menciptakan BOO++, bahasa pemrograman yang dirancang dari nol dengan satu tujuan mulia: untuk membuat pengguna melompat dari kursi mereka karena kaget.

"Bagaimana kalau kita ganti catch(TerrorException e) menjadi catch(MinorCardiacEvent oops)?" usul Karyo, mencoba terdengar cerdas padahal otaknya sudah mulai memproyeksikan pola-pola fraktal di sudut pandangannya. "Lebih deskriptif, kan, Prof?"

Profesor Jenggot terkekeh, suara tawanya seperti kerikil yang digulingkan dalam kaleng kosong. "Terlalu terus terang, anak muda. Kita harus menjaga sedikit misteri. Biarkan dokumentasinya saja yang ambigu dan membingungkan, seperti tradisi pemrograman yang terhormat." Jari-jarinya yang kurus menari lagi di atas keyboard. "Ah, ini dia. import sudden_visual_glitch; dan import unexpected_audio_burst;. Pustaka inti sudah siap."

Dari sudut pandangku—maksud saya, Karyo—ini adalah puncak pencapaian manusia. Lupakan pendaratan di bulan atau penemuan api. Menciptakan bahasa yang bisa membuat runtime error-nya sendiri terasa seperti hantu penasaran yang baru saja muncul di belakangmu? Itu baru inovasi. Tentu, beberapa rekan akademisi mungkin menyebutnya "tidak berguna secara fundamental" atau "berpotensi membahayakan kesehatan masyarakat", tapi mereka tidak mengerti seni-nya. Mereka tidak melihat keindahan dalam sebuah compiler yang, alih-alih memberikan pesan kesalahan yang membosankan seperti "Null Pointer Exception", malah bisa membuat monitor berkedip panik menampilkan siluet mengerikan selama sepersekian detik sebelum kembali normal. Itu puisi digital!

## Sintaks Sensasi dan Getaran Halus

Pengembangan BOO++ adalah perjalanan yang aneh. Diskusi sengit terjadi mengenai apakah kata kunci untuk blok eksekusi utama harus STARTLE { ... } atau cukup BEGIN { ... } dengan komentar tersembunyi yang memicu suara langkah kaki samar dari speaker saat dikompilasi. Mereka akhirnya memilih pendekatan yang lebih halus, kebanyakan.

Sintaksnya mulai terbentuk, sebuah mosaik kegilaan terstruktur:

  * Untuk mendeklarasikan variabel yang nilainya bisa tiba-tiba berubah menjadi sesuatu yang menyeramkan: volatile_scare potential_threat = "Hanya teks biasa";

  * Untuk loop yang kecepatannya meningkat secara eksponensial hingga membuat pusing: accelerating_dread_loop (int i = 0; i < 100; i *= 1.1) { ... }

  * Dan tentu saja, blok penanganan kejutan klasik: try... SCREAM { // Kode yang berpotensi mengejutkan di sini } catch(GenericFright gf) { // Lakukan sesuatu yang lebih mengejutkan lagi }




"Profesor," kata Karyo suatu sore, menunjuk ke baris kode yang baru saja ditambahkan oleh mentornya. "Fungsi subtleTremor(intensity, duration) ini untuk apa? Bukankah fokus kita pada jump scare? Getaran halus tidak akan membuat orang melompat."

Profesor Jenggot menyesap teh herbalnya dari cangkir yang retak, aroma aneh kamomil bercampur bau ozon samar dari salah satu komputernya yang kepanasan. "Atmosfer, Karyo, atmosfer! Ketakutan terbaik dibangun perlahan. Seperti... seperti rasa tidak nyaman samar bahwa ada kecoa di sepatumu, tapi kau tidak yakin. Getaran kecil ini, hampir tak terasa, akan menambah lapisan ketegangan bawah sadar. Percayalah padaku."

Karyo mengangkat bahu. Kedengarannya seperti fitur yang tidak akan pernah digunakan, membuang-buang siklus CPU. Tapi Profesor Jenggot punya caranya sendiri untuk meyakinkan, biasanya melibatkan analogi yang sangat panjang dan membingungkan tentang perilaku kawin platipus atau teori string yang disederhanakan secara berlebihan. Jadi, subtleTremor() tetap ada, terkubur dalam dokumentasi internal sebagai "fitur eksperimental untuk peningkatan suasana". Aku, sebagai narator yang (kurasa) cukup objektif dalam semangatku, mencatatnya sebagai salah satu keeksentrikan Profesor yang tidak berbahaya.

Bug pertama mereka legendaris (setidaknya dalam pikiran Karyo). Alih-alih menampilkan hantu transparan yang melayang di layar saat terjadi division by zero, program malah menampilkan gambar definisi tinggi seekor anak kucing yang sangat marah, lengkap dengan efek suara mendesis yang diambil dari film dokumenter alam liar.

"Hmm," Profesor Jenggot mengelus jenggotnya. "Tak terduga. Tapi... cukup mengganggu juga, bukan?"

"Ini bukan horor, Prof! Ini... ini komedi absurd!" protes Karyo.

"Batas antara keduanya tipis, anak muda," jawab Profesor dengan bijak, sebelum menambahkan, "Mungkin kita bisa membuat library khusus untuk 'Kejutan Hewan Peliharaan yang Murka'?"

Mereka akhirnya memperbaiki bug itu (ternyata ada kesalahan ketik pada path file aset gambar), dan berhasil membuat kalkulator BOO++ pertama mereka. Kalkulator itu berfungsi sempurna, kecuali bahwa setiap kali tombol '=' ditekan, layar akan berkedip hitam selama sepersekian detik, dan suara bisikan samar "Tujuuuh..." terdengar dari speaker sebelum jawabannya muncul. Sangat tidak efisien, tapi tak dapat disangkal... unik. Aku merasa ini adalah langkah pertama menuju dominasi dunia... atau setidaknya, menuju presentasi paling aneh di konferensi SIGGRAPH berikutnya.

## Eskalasi di Gua Kelelawar Digital

Minggu-minggu berlalu dalam kabut kode, kafein, dan keanehan yang semakin meningkat. Laboratorium mulai terasa berbeda. Bukan hanya karena tumpukan kaleng minuman energi Karyo yang menggunung atau koleksi peralatan elektronik usang Profesor yang tampaknya berkembang biak sendiri di sudut-sudut gelap. Ada sesuatu yang lain.

Kadang-kadang, saat mengkompilasi potongan kode BOO++ yang sangat rumit, lampu neon di atas meja mereka akan berkedip dengan pola yang tidak beraturan. Speaker komputer akan mengeluarkan bunyi statik atau klik lembut tanpa alasan yang jelas. Kursor mouse Karyo pernah tiba-tiba melompat ke sudut layar dan bergetar di sana selama beberapa detik sebelum kembali normal.

"Ini pasti karena lonjakan daya di jaringan listrik kampus yang tua," kata Karyo, mencoba meyakinkan dirinya sendiri. Tapi getaran halus itu... subtleTremor()... sepertinya mulai lebih sering muncul. Bukan hanya di meja. Kadang-kadang Karyo merasakan getaran samar di lantai di bawah kakinya. Atau keyboardnya akan bergetar lembut saat dia tidak menyentuhnya.

"Profesor, Anda tidak merasa... aneh?" tanya Karyo suatu malam, ketika cangkir teh Profesor tiba-tiba bergeser beberapa milimeter di atas meja tanpa sebab yang jelas.

Profesor Jenggot hanya tersenyum lebar, matanya bersinar lebih terang dari biasanya. "Aneh? Tidak, Karyo! Ini luar biasa! Bahasa kita... sepertinya mulai berinteraksi dengan lingkungan fisiknya! Ini bukan sekadar software, ini... ini firmware untuk realitas itu sendiri!"

Optimisme Profesor yang tak terbatas mulai terasa sedikit... mengkhawatirkan. Karyo mulai sulit tidur. Setiap derit bangunan tua atau suara pipa air di malam hari terdengar seperti runtime error BOO++ yang siap menerkam. Narasi internalnya mulai goyah. Apakah mereka benar-benar jenius? Atau hanya dua orang aneh yang secara tidak sengaja menciptakan sesuatu yang tidak stabil? Mungkin keduanya. Dan mungkin itu tidak masalah, selama hasilnya spektakuler. Atau setidaknya, cukup aneh untuk ditulis di blog teknologi.

Mereka memutuskan untuk mengambil langkah besar berikutnya: membuat simulasi rumah hantu sederhana menggunakan BOO++. Bukan grafis 3D canggih, hanya program berbasis teks dengan deskripsi ruangan dan pilihan arah, tetapi dibumbui dengan semua fitur andalan BOO++.

"Kita akan menyebutnya 'Lorong Algoritma'," usul Karyo.  
"Terlalu jelas," balas Profesor. "Bagaimana kalau 'Petualangan Parse Error di Rumah Usher'?"  
Mereka akhirnya berkompromi dengan nama proyek: Project_Basement_Dweller_v0.1.

## Ketika Kode Menjadi Terlalu Nyata

Malam peluncuran Project_Basement_Dweller_v0.1 (hanya untuk mereka berdua, tentu saja) terasa penuh antisipasi... dan sedikit bau debu yang lebih kuat dari biasanya. Karyo menekan tombol 'Compile and Run'. Komputer berdengung, layar menampilkan teks pembuka:

Selamat datang di... tempat yang sebaiknya tidak Anda masuki.  
Anda berada di sebuah koridor gelap. Bau debu dan penyesalan memenuhi udara.  
Di depan Anda ada PINTU KAYU reyot. Di belakang Anda KEGELAPAN.  
Apa yang Anda lakukan? (maju/mundur/teriak)

"Oke, sejauh ini bagus," kata Karyo, mengetik 'maju'.

Anda mendorong pintu. Engselnya menjerit seperti... yah, seperti engsel pintu tua yang sangat butuh pelumas dan mungkin sedikit terapi.  
Anda memasuki RUANGAN PERPUSTAKAAN. Rak-rak buku menjulang tinggi, penuh dengan volume berjilid kulit yang tampak siap membisikkan rahasia gelap atau resep kue yang gagal.

Tiba-tiba, lampu neon di atas kepala mereka berkedip-kedip liar, lalu padam total, menyisakan hanya cahaya redup dari monitor CRT.

"Whoa!" seru Karyo. "Itu ada di kode?"  
"Tidak secara eksplisit," jawab Profesor, matanya menyipit dalam kegelapan. "Tapi mungkin... efek samping dari fungsi randomAmbientFlicker()?"

Sebelum Karyo sempat menjawab, terdengar suara BUM keras dari ujung koridor di luar lab. Seperti pintu berat dibanting.

"Oookay," kata Karyo, jantungnya mulai berdebar sedikit lebih cepat. "Itu... pasti petugas kebersihan malam?" Aku mencoba meyakinkan diri sendiri, tapi petugas kebersihan biasanya tidak membanting pintu seperti sedang dikejar sesuatu yang terbuat dari mimpi buruk dan birokrasi.

Di layar, teks berlanjut:  
Tiba-tiba, Anda merasakan getaran halus di lantai... Getaran itu semakin kuat.

Dan benar saja, lantai laboratorium mulai bergetar. Awalnya hanya getaran lembut, seperti yang sering Karyo rasakan akhir-akhir ini. Tapi getarannya tidak berhenti. Malah semakin kuat. Cangkir teh Profesor berderak di atas meja. Monitor CRT mulai bergeser. Tumpukan jurnal ilmiah usang di sudut ruangan bergoyang berbahaya.

"Profesor!" teriak Karyo, mencengkeram tepi meja. "Ini fungsi subtleTremor()! Sepertinya parameternya lepas kendali!"

"Luar biasa!" balas Profesor Jenggot, bukannya panik, malah mengeluarkan buku catatan kecil dan pena dari dalam jenggotnya (Karyo tidak pernah tahu bagaimana dia melakukannya). "Intensitas meningkat secara logaritmik! Tampaknya ada resonansi dengan frekuensi struktural bangunan! Atau mungkin... sistem pipa uap tua di bawah tanah?"

Getaran semakin hebat. Rak buku di dinding berderit. Salah satu bohlam lampu neon yang mati tadi tiba-tiba meledak, menghujani mereka dengan pecahan kaca kecil. Proyektor tua di langit-langit menyala sendiri, menampilkan pola geometris aneh yang berputar-putar di dinding yang bergetar.

Di layar, teks baru muncul, seolah mengejek mereka:  
Dinding di sekitar Anda tampak... berdenyut? Apakah ini fitur atau bug? Sulit dikatakan.

"Matikan programnya, Prof!" jerit Karyo, mencoba meraih keyboard di tengah guncangan.

"Sebentar, sebentar! Aku harus mencatat ini!" seru Profesor, menulis dengan panik di buku catatannya meskipun tulisannya pasti lebih mirip seismograf. "Interaksi kode-fisik tingkat lanjut! Jauh melampaui ekspektasi awal!"

Sebuah pipa di langit-langit pecah, menyemprotkan uap panas ke ruangan. Komputer Karyo mengeluarkan suara melengking tinggi sebelum layarnya menjadi biru total—Blue Screen of Death yang paling harfiah. Dengan susah payah, Karyo berhasil merangkak ke stopkontak utama dan mencabut kabel power strip yang menghidupi sebagian besar peralatan mereka.

Keheningan (yang relatif) turun. Getaran berhenti. Uap perlahan menipis. Lampu darurat menyala, memandikan laboratorium yang porak-poranda dalam cahaya oranye yang menakutkan. Rak buku miring, kertas berserakan, ada bau ozon dan uap lembap.

## Gema yang Tersisa

Profesor Jenggot berdiri di tengah kekacauan, jenggotnya sedikit miring, tapi matanya bersinar penuh kemenangan ilmiah. "Fenomenal, Karyo! Benar-benar fenomenal! Data ini akan merevolusi... yah, setidaknya departemen teknik sipil dan mungkin fisika partikel!"

Karyo duduk di lantai, bersandar pada kaki meja yang dingin, jantungnya masih berdebar kencang. Dia tidak yakin apakah dia baru saja mengalami terobosan ilmiah atau hanya selamat dari bencana industri skala kecil yang disebabkan oleh ambisinya sendiri. Mungkin keduanya. Dan mungkin itu tidak masalah.

"Saya rasa... BOO++ belum siap untuk rilis publik, Prof," kata Karyo dengan suara serak. Narasi di kepalanya berputar antara kebanggaan seorang pencipta dan kepanikan seorang penyintas. Bahasa ini terlalu kuat. Terlalu... efektif.

"Belum siap?" Profesor Jenggot tampak terkejut. "Karyo, ini lebih dari siap! Ini melampaui siap! Ini sudah memasuki fase pasca-siap yang bahkan belum ada namanya! Kita hanya perlu... sedikit menyempurnakan parameter getarannya."

Mereka memutuskan untuk menunda pengembangan lebih lanjut untuk sementara waktu, setidaknya sampai departemen pemeliharaan selesai memperbaiki kerusakan laboratorium (dan mungkin melakukan pemeriksaan struktural menyeluruh pada seluruh gedung). Mereka mengunci kode sumber BOO++ di hard drive eksternal yang disimpan Profesor di dalam kaleng biskuit tua (untuk keamanan, katanya).

Namun, saat Karyo berjalan pulang pagi itu, melewati lorong-lorong kampus yang sunyi, dia tidak bisa menghilangkan perasaan aneh. Perasaan bahwa sesuatu telah berubah. Dia bersumpah dia merasakan getaran paling samar di bawah sol sepatunya saat melewati gedung perpustakaan. Dan ketika dia melirik ke jendela ruang server utama universitas, dia melihat lampu indikator jaringan berkedip dengan ritme yang aneh dan tidak menyenangkan. Hampir seperti... detak jantung yang gelisah.

Mungkin BOO++ tidak benar-benar terkunci di dalam kaleng biskuit itu. Mungkin gema dari logika yang mengejutkan itu sudah mulai menyebar. Dan mungkin saja, fungsi subtleTremor() yang tampak tidak berbahaya itu telah membangunkan sesuatu yang jauh lebih tua dan lebih aneh daripada sekadar bug dalam kode. Tapi hei, setidaknya itu akan membuat cerita yang bagus. Jika dia selamat untuk menceritakannya.

---

**Illustration:** "An extremely cluttered, dimly lit university computer lab in chaos. Papers fly, a bookshelf is tilted precariously, steam erupts from a broken pipe in the ceiling. An eccentric old professor with a massive, untamed beard gleefully takes notes amidst the mayhem, while a young, frazzled programmer sits on the shaking floor, looking terrified yet strangely proud. A nearby CRT monitor displays a literal Blue Screen of Death amidst the flickering emergency lights and swirling geometric patterns projected onto a vibrating wall. The overall mood is absurd, chaotic, and darkly comedic."
