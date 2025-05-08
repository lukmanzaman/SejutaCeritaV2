# Manual Pertahanan Terhadap Render Buruk

## Kedatangan Seorang Profesor Beresolusi Tinggi

Akademi Sihir & Algoritma Terapan Puncak Peta (ASATPP) bukanlah sekolah sihir biasa. Tentu, ia punya menara-menara miring yang menentang gravitasi dengan cara yang hanya bisa dijelaskan oleh arsitek mabuk atau algoritma penempatan objek yang sangat buruk. Ia punya hantu-hantu residen yang mengeluh tentang koneksi ectoplasmic yang lambat dan koridor-koridor yang tampaknya meregang atau menyusut tergantung pada anggaran sekolah kuartal itu. Tapi yang benar-benar membedakannya adalah komitmennya yang aneh, hampir patologis, pada titik temu antara sihir kuno dan… yah, hal-hal yang biasanya Anda temukan di departemen ilmu komputer universitas negeri yang kekurangan dana.

Dan di semester inilah, titik temu tersebut akan mengalami tabrakan frontal berkecepatan tinggi, dengan percikan api, asap, dan kemungkinan besar beberapa polygon liar beterbangan. Penyebabnya? Kedatangan Profesor Algebrius Voxel, guru Pertahanan Terhadap Ilmu Hitam (atau seperti yang tertera di silabus barunya yang membingungkan, "Manajemen Aset Gelap & Optimalisasi Pipeline Ancaman") yang baru.

Profesor Voxel bukanlah penyihir dalam pengertian tradisional. Tongkat sihirnya tampak mencurigakan seperti stylus tablet Wacom yang dimodifikasi, dan jubahnya dihiasi dengan apa yang tampak seperti diagram wireframe samar dari seekor naga yang sangat low-poly. Dia mendapatkan pekerjaan itu melalui serangkaian kesalahpahaman birokrasi yang begitu rumit sehingga melibatkan formulir aplikasi yang hilang, server email sekolah yang salah mengira CV-nya sebagai patch keamanan darurat, dan wawancara kerja yang dia kira adalah presentasi untuk konferensi SIGGRAPH cabang lokal yang sangat aneh.

"Baiklah, kelas," Profesor Voxel memulai pelajaran pertamanya, berdiri di depan kelas yang penuh dengan siswa penyihir muda yang tampak bingung. Di belakangnya, papan tulis ajaib berkedip-kedip menampilkan bukan simbol rune kuno atau diagram lingkaran perlindungan, melainkan apa yang tampak seperti screenshot dari Blender versi beta awal. "Selamat datang di DADA—maksud saya, MAA&OPA. Hari ini, kita akan memulai dengan dasar-dasar pertahanan: memahami bounding box ancaman."

Keheningan canggung memenuhi ruangan. Seorang siswa di barisan depan, seorang gadis berambut ungu terang bernama Pixelia Vertexa, mengangkat tangan dengan ragu. "Profesor, bounding box? Bukankah kita seharusnya belajar mantra perisai?"

Voxel mengerjap. "Mantra perisai? Ah, ya. Tentu saja. Tapi bagaimana Anda tahu di mana harus menempatkan perisai Anda jika Anda tidak tahu dimensi spasial ancaman? Bayangkan diserang oleh, katakanlah, Dementor—maksud saya, Entitas Afeksi Negatif Berbasis Partikel. Jika Anda tidak tahu volume yang ditempatinya di ruang tiga dimensi, perisai Anda mungkin terlalu kecil, atau lebih buruk lagi, ditempatkan di koordinat yang salah! Efisiensi, anak-anak! Semua tentang meminimalkan overhead komputasi mantra!"

Seorang siswa lain, seorang pemuda dengan rambut acak-acakan dan ekspresi permanen seolah-olah dia baru saja mencoba membagi dengan nol di kepalanya, bernama Glitchford Shaderwick—narator kita yang, jujur saja, mungkin tidak selalu menangkap rendering penuh dari situasi—menyeringai. "Jadi, seperti hitbox di video game?"

"Persis!" seru Voxel, wajahnya berseri-seri untuk pertama kalinya. "Anak ini mengerti! Poin plus untuk... uh..."  
"Glitchford, Profesor. Glitchford Shaderwick."  
"Ya, Glitchford! Analogi yang sangat baik! Sekarang, mari kita bahas tentang perbedaan antara axis-aligned bounding box dan oriented bounding box dalam konteks menangkal kutukan polymorph..."

Pelajaran berlanjut dengan nada serupa. Mantra "Lumos" dijelaskan sebagai algoritma point light sederhana, sementara kutukan Imperius dianalisis sebagai bentuk input hijacking pada korteks serebral. Para siswa, yang terbiasa dengan mantra yang diucapkan dan gerakan tongkat yang anggun, sekarang diminta untuk memikirkan shader, vertex, dan rasterization. Beberapa mencoba mengikuti, seperti Pixelia yang rajin mencatat tentang "potensi penggunaan bump mapping untuk mensimulasikan sisik naga defensif." Yang lain, seperti Glitchford, hanya menyalin apa pun yang muncul di papan tulis ajaib, berharap itu akan masuk akal nanti (spoiler: tidak akan).

Di sudut kantor barunya yang berdebu—ruangan yang sebelumnya ditempati oleh serangkaian profesor DADA yang bernasib sial, beberapa di antaranya meninggalkan noda aneh di langit-langit atau koleksi mug bertuliskan "Saya Selamat dari Kutukan Avada Kedavra dan yang Saya Dapatkan Hanyalah Mug Jelek Ini"—Voxel meletakkan sebuah kotak kardus berisi barang-barang pribadinya. Di antara tumpukan buku teks grafika komputer usang dan kabel-kabel tak dikenal, ada sebuah proyektor overhead tua, jenis yang mungkin terakhir kali terlihat di presentasi perusahaan tahun 1980-an, dan setumpuk floppy disk 3,5 inci berlabel samar seperti "Demo Raytrace '95" dan "Kode Naga Cadangan - JANGAN HAPUS!". Dia mendesah, menyisihkannya ke sudut yang paling berdebu. Mungkin berguna untuk menahan pintu, pikirnya.

Sementara itu, Glitchford menulis di buku catatannya, "Hari pertama dengan Profesor Voxel. Cukup yakin dia mencoba mengajari kami cara meng-overclock tongkat sihir kami. Bilang kalau kutukan itu cuma bug render. Mungkin benar? Makan malam tadi malam ayam panggangnya kelihatan agak blocky."

## Pikselasi Misterius dan Kepanikan Berbasis Resolusi

Beberapa minggu berlalu dalam kabut kebingungan terminologis. Siswa mencoba merapal mantra "Renderio Protego!" yang diajarkan Voxel, yang seringkali hanya menghasilkan kubus abu-abu semi-transparan melayang di depan mereka, bukannya perisai energi yang berkilauan. Percobaan untuk "men-debug" kutukan jerawat seorang siswa kelas satu mengakibatkan jerawatnya untuk sementara berubah menjadi tekstur kayu ek yang sangat detail sebelum menghilang dengan bunyi pop yang aneh.

Namun, di luar keanehan sehari-hari di kelas Profesor Voxel, sesuatu yang lebih meresahkan mulai terjadi di lorong-lorong ASATPP. Dimulai dengan potret-potret magis yang melapisi dinding. Sir Cadogan yang Sombong (bukan nama asli, tentu saja, tapi potret penyihir pemarah dengan baju zirah yang terus-menerus menantang siswa berduel) mulai tampak... buram. Bukan buram biasa karena usia atau debu, tapi buram seperti gambar JPEG yang disimpan dengan kualitas terlalu rendah. Tepi-tepinya bergerigi, warnanya tampak belang-belang, dan detail halus pada pelindung lengannya menghilang menjadi blok-blok warna yang tidak jelas.

"Ini keterlaluan!" seru potret itu suatu pagi, suaranya juga terdengar sedikit terdistorsi, seolah-olah melalui speaker murahan. "Bagaimana aku bisa menantang duel dengan benar jika hidungku terlihat seperti kumpulan delapan piksel raksasa? Ini tidak bermartabat!"

Segera, potret-potret lain mulai menunjukkan gejala serupa. Wanita Gemuk yang Menjaga Menara Gryff—maksud saya, Nyonya Ophelia Chumplebottom yang Menjaga Asrama Burung Hantu Bijak—mulai kehilangan detail pada gaun sutranya, membuatnya tampak seperti mengenakan karung goni digital. Bahkan hantu-hantu pun tidak kebal. Hantu Kepala Sekolah Emeritus, Sir Reginald Vaportex, biasanya melayang dengan anggun; sekarang gerakannya tampak tersentak-sentak, seperti animasi stop-motion yang buruk, dan ujung-ujung jubah spektralnya tampak bergerigi tajam.

Kepanikan mulai menyebar di antara staf dan siswa.  
"Ini pasti Ilmu Hitam!" bisik seorang siswa kelas tiga di Aula Besar Geometri saat sarapan. Roti panggangnya hari itu memiliki tekstur yang anehnya seragam dan kurang detail. "Kutukan Pikselasi Pemudar! Aku membacanya di buku terlarang!"  
"Omong kosong," sahut temannya. "Ini jelas ulah Poltergeist Poligon, Peeves—maksudku, Flim-Flam si Perusak—dia pasti menemukan cara baru untuk mengganggu kita!"

Kepala Sekolah Magnificus Renderor Prime, seorang penyihir berperawakan tinggi dengan janggut yang dikepang rapi dan obsesi aneh pada kualitas rendering awan di langit-langit Aula Besar yang disihir, memanggil rapat darurat staf.

"Situasinya genting!" umum Renderor Prime, mondar-mandir di depan perapian kantornya yang menampilkan log api digital yang berulang dengan pola yang jelas. "Potret-potret kita kehilangan resolusi! Hantu-hantu kita mengalami frame drop! Bahkan puding karamel di makan malam kemarin tampak memiliki jumlah poligon yang sangat rendah! Ini serangan terhadap estetika fundamental sekolah kita!"

Madam Scroll Lock, penjaga perpustakaan yang ketat dan selalu curiga terhadap teknologi baru (dia masih bersikeras bahwa katalog kartu adalah puncak efisiensi pencarian informasi), mendengus. "Sudah kubilang, Kepala Sekolah. Terlalu banyak mengandalkan sihir-sihir modern ini. Dulu, kutukan itu sederhana. Membuat hidungmu tumbuh panjang, mengubahmu menjadi katak. Jelas dan langsung. Sekarang? Pikselasi? Apa artinya itu?"

"Itu artinya," sela Profesor Voxel, yang dipanggil ke rapat meskipun baru beberapa minggu di sekolah, "bahwa ada kemungkinan terjadi masalah pada... uh... matriks rendering realitas lokal sekolah."

Semua mata tertuju padanya. Renderor Prime mengangkat alis. "Matriks rendering realitas lokal? Profesor Voxel, dengan segala hormat, ini sekolah sihir, bukan studio efek visual."

"Tapi prinsipnya bisa serupa!" bantah Voxel, menjadi bersemangat. "Mungkin ada semacam... interferensi pada mekanisme yang menampilkan objek di lingkungan kita. Seperti aliasing spasial, atau masalah dengan filter tekstur. Apakah Anda baru-baru ini menginstal patch baru pada ward pelindung sekolah?"

Renderor Prime tampak tersinggung. "Ward pelindung kita adalah artefak kuno, Profesor, dijalin dengan sihir murni, bukan... patch!"

"Mungkin ada buffer overflow di medan sihir?" Voxel mencoba lagi.  
"Atau mungkin algoritma anti-aliasing bawaan kastil perlu dioptimalkan?" tambah Glitchford dari sudut ruangan, di mana dia seharusnya membuat catatan rapat tapi malah menggambar doodle Profesor Snape—maksud saya, Profesor Severian Gloomfang—dengan kepala berbentuk kubus.

Keheningan yang lebih canggung menyelimuti ruangan. Kepala Sekolah Renderor Prime memijat pelipisnya. "Profesor Voxel, sementara saya menghargai... perspektif unik Anda, konsensus umum di antara staf yang lebih berpengalaman adalah bahwa kita sedang menghadapi bentuk baru dari Ilmu Hitam. Mungkin sisa-sisa kutukan dari Penyihir Gelap Terakhir Yang Namanya Terlalu Rumit Untuk Diucapkan, atau mungkin sabotase dari sekolah saingan, Akademi Sihir Praktis Murni Pinggir Jurang."

Voxel membuka mulut untuk berdebat, mungkin tentang kemungkinan shader jahat yang menyusup ke sistem, tetapi tatapan tajam dari Madam Scroll Lock membuatnya terdiam.

"Oleh karena itu," lanjut Renderor Prime, "Saya menugaskan Anda, Profesor Voxel, sebagai ahli Pertahanan Terhadap Ilmu Hitam kami saat ini, untuk menyelidiki dan menetralisir ancaman ini. Gunakan metode apa pun yang Anda anggap perlu." Dia berhenti sejenak, menatap Voxel dengan saksama. "Metode sihir, Profesor. Kalau bisa."

Voxel menelan ludah. Menetralisir "Ilmu Hitam" menggunakan pengetahuannya tentang grafika komputer? Ini akan lebih sulit daripada mencoba menjelaskan Z-buffering pada goblin.

Glitchford menambahkan catatan terakhir di bukunya: "Rapat Staf. Banyak teriakan. Kepala Sekolah pikir ini kutukan kuno. Profesor Voxel pikir ini masalah driver kastil. Madam Scroll Lock pikir kita semua harus kembali menggunakan batu tulis. Aku pikir aku lapar. Puding karamel memang aneh kemarin."

## Penyelidikan Wireframe dan Umpan Merah Herring

Berbekal mandat yang ambigu dan firasat buruk bahwa masalahnya lebih berkaitan dengan rasterization daripada ritual gelap, Profesor Voxel memulai penyelidikannya. Dia memutuskan untuk mendekatinya secara metodis, seperti men-debug kode yang kompleks. Langkah pertama: mengumpulkan data.

Dia menghabiskan berjam-jam mengamati potret-potret yang terkena dampak, bukan dengan mantra deteksi sihir gelap, tetapi dengan kaca pembesar dan penggaris, mencoba mengukur ukuran piksel yang terlihat. Dia bahkan mencoba mengambil sampel cat dari kanvas Sir Cadogan yang Sombong, berharap dapat menganalisis komposisi kimianya untuk mencari jejak "algoritma kompresi lossy magis." Sir Cadogan tidak senang.

"Apa yang kau lakukan pada hidungku, dasar Voxelator berpiksel?!" teriak potret itu, mengacungkan pedang bergeriginya. "Lepaskan spektrometer portabelmu dari wajah agungku!"

Voxel, dengan bantuan beberapa siswa yang enggan (termasuk Pixelia, yang tertarik secara akademis, dan Glitchford, yang diberitahu bahwa itu akan dihitung sebagai kredit ekstra), mencoba menerapkan beberapa "diagnostik" versinya sendiri. Dia mencoba merapal mantra "Revelio Resolutio!" yang dirancangnya sendiri, berharap itu akan mengungkapkan sumber distorsi. Alih-alih, itu hanya membuat semua warna di koridor terdekat untuk sementara berubah menjadi skala abu-abu, menyebabkan kebingungan massal dan beberapa siswa menabrak dinding.

"Eksperimen gagal," gumam Voxel, mencoret sesuatu di buku catatannya. "Kemungkinan masalah pada color space conversion. Atau mungkin aku salah mengeja mantranya."

Glitchford, yang bertugas memegang "tongkat antena" (sebenarnya antena TV kelinci tua yang ditemukan Voxel di kantornya), mengangkat bahu. "Atau mungkin memang kutukan, Prof. Aku dengar hantu Sir Reginald sekarang hanya bisa melayang dalam garis lurus, seperti di game Pong versi spektral."

"Itu bukan kutukan, itu degenerasi jalur pathfinding!" balas Voxel. "Jelas sekali ada masalah dengan algoritma A* hantu itu!"

Sementara Voxel terjebak dalam diagnosis teknisnya, kepanikan di sekolah mencapai puncaknya. Rumor tentang "Kutukan Pikselasi" menyebar seperti api, dihiasi dengan detail-detail mengerikan yang semakin dibuat-buat. Beberapa siswa mengklaim telah melihat sosok bayangan berpiksel berkeliaran di malam hari. Yang lain bersumpah mendengar suara statis digital yang menyeramkan dari ruang bawah tanah.

Kepala Sekolah Renderor Prime, di bawah tekanan dari dewan gubernur sekolah (yang berkomunikasi melalui serangkaian merpati pos magis yang sering salah alamat), menuntut hasil. "Voxel! Sudahkah Anda menemukan sumber Ilmu Hitam ini?"

"Saya sedang mengerjakannya, Kepala Sekolah!" jawab Voxel, sedikit panik. "Saya yakin saya hampir mengisolasi... uh... artefak rendering yang bertanggung jawab!"

Pada titik inilah Misdirection mulai bermain. Didorong oleh kepanikan umum dan mungkin sedikit imajinasi berlebihan (atau, dalam kasus Glitchford, keinginan untuk membuat cerita yang bagus), perhatian mulai terfokus pada target yang salah.

Semua berawal ketika Flim-Flam si Perusak, poltergeist residen sekolah yang terkenal suka mengerjai, terlihat melemparkan apa yang tampak seperti debu berkilauan ke arah potret Nyonya Ophelia Chumplebottom. Debu itu, pada kenyataannya, hanyalah glitter yang dicurinya dari kelas Seni Rune kelas satu. Namun, dalam suasana tegang saat ini, itu ditafsirkan sebagai tindakan sabotase magis.

"Itu dia! Flim-Flam pelakunya!" teriak seorang prefek yang kebetulan lewat. "Dia menggunakan Bubuk Piksel Terkutuk!"

Berita itu menyebar dengan cepat. Segera, seluruh sekolah yakin bahwa Flim-Flam, dalam kejenakaannya yang biasa, telah secara tidak sengaja atau sengaja melepaskan kutukan visual ini. Profesor Voxel, meskipun skeptis ("Glitter tidak memiliki properti komputasi yang cukup untuk menyebabkan distorsi tekstur skala ini," gumamnya), terpaksa mengalihkan fokus penyelidikannya.

Maka dimulailah perburuan poltergeist yang absurd. Voxel mencoba merancang "Perangkap Poltergeist Berbasis Fisika Ragdoll," yang melibatkan jaring besar dan mantra levitasi yang tidak stabil. Pixelia mencoba menggunakan pengetahuannya tentang teori warna untuk menciptakan "kamuflase optik" agar bisa mendekati Flim-Flam tanpa terlihat (hasilnya dia hanya terlihat seperti berjalan-jalan dengan jubah yang ditutupi bercak-bercak warna primer yang norak). Glitchford ditugaskan untuk mengalihkan perhatian Flim-Flam, yang dia lakukan dengan mencoba menjelaskan konsep non-fungible token (NFT) kepada poltergeist itu, sebuah upaya yang hanya berhasil membuat Flim-Flam semakin bingung dan kesal.

"Apa itu blockchain?!" pekik Flim-Flam, melayang terbalik sambil melemparkan kapur tulis berpiksel ke arah Glitchford. "Kedengarannya seperti penyakit pencernaan naga!"

Perburuan itu mencapai puncaknya di Perpustakaan Terlarang (atau seperti yang dikenal secara resmi, Bagian Referensi Tingkat Lanjut Dengan Denda Keterlambatan Yang Mengerikan). Voxel, Pixelia, dan Glitchford berhasil menyudutkan Flim-Flam di antara rak-rak buku berisi mantra-mantra yang sebaiknya tidak dibaca setelah makan berat.

"Menyerahlah, Flim-Flam!" seru Voxel, mengacungkan tongkat stylus-nya. "Hentikan Kutukan Pikselasi ini!"  
"Pikselasi apa?!" jerit Flim-Flam, menghindari mantra "Debuggo Minor!" yang ditembakkan Voxel (yang hanya berhasil membuat sebuah buku tentang ramuan batuk berubah menjadi wireframe sesaat). "Aku hanya mencoba menambahkan sedikit kilau pada potret Nyonya Chumplebottom yang membosankan itu!"

Saat itulah Madam Scroll Lock muncul, tampak lebih galak dari biasanya. "Apa yang terjadi di sini?! Hentikan keributan ini! Dan Profesor Voxel, singkirkan proyektor overhead tua itu dari meja baca!"

Voxel mengerjap. Proyektor overhead tua dari kantornya? Dia tidak membawanya. Dia menoleh dan melihat proyektor itu, tergeletak di atas meja di dekatnya, lensanya sedikit miring ke arah dinding tempat permadani magis besar tergantung—permadani yang sekarang juga menunjukkan tanda-tanda pikselasi aneh di bagian tepinya. Proyektor itu tidak menyala, tapi ada floppy disk tua yang mencuat dari slotnya. Floppy disk berlabel "Demo Efek Visual Kuno - Mungkin Berhantu?".

Glitchford, yang tampaknya baru menyadari keberadaan proyektor itu, berkata, "Oh, itu. Aku menemukannya di kantor Profesor. Kupikir mungkin bisa dipakai untuk presentasi klub Apresiasi Golem Tanah Liat minggu depan. Aku mencoba menyalakannya tadi, tapi sepertinya rusak. Hanya mengeluarkan cahaya aneh sebentar."

Kilatan pemahaman (atau mungkin hanya buffer underrun di otaknya) melanda Profesor Voxel. Proyektor tua. Floppy disk misterius. Efek visual aneh yang dimulai secara sporadis dan semakin memburuk. Fokus pada Flim-Flam adalah sebuah kesalahan. Sebuah pengalihan perhatian yang sempurna.

"Madam Scroll Lock," kata Voxel pelan, matanya tertuju pada proyektor. "Apakah Anda... apakah Anda kebetulan membersihkan atau memindahkan proyektor ini baru-baru ini?"

Madam Scroll Lock mendengus. "Tentu saja. Benda usang itu mengumpulkan debu. Aku menyekanya dan memindahkannya ke sini agar tidak menghalangi. Kenapa memangnya?"

Voxel tidak menjawab. Dia berjalan perlahan menuju proyektor, jantungnya berdebar sedikit lebih cepat dari refresh rate monitor standar. Dia punya firasat yang sangat, sangat buruk—atau mungkin sangat, sangat bagus, tergantung pada seberapa besar Anda menikmati kekacauan komputasi-magis.

## Debugging Realitas dan Algoritma Anti-Aliasing Agung

"Jangan sentuh itu!" pekik Pixelia, saat Voxel mengulurkan tangan ke arah floppy disk yang mencuat dari proyektor. "Bagaimana jika itu artefak terkutuk?"

"Ini bukan artefak terkutuk," kata Voxel, meskipun suaranya tidak seyakin yang dia inginkan. "Ini... kemungkinan besar... sebuah program." Dia menarik floppy disk itu keluar dengan hati-hati. Labelnya sudah pudar, tapi dia masih bisa membaca beberapa kata: "Proyeksi Realitas Alternatif v0.1 - BETA - Sangat Tidak Stabil - Gunakan dengan Risiko Sendiri (Serius)".

Glitchford mengintip dari balik bahu Voxel. "Jadi... bukan kutukan?"  
"Aku tidak yakin apa ini," gumam Voxel, membolak-balikkan disket itu. "Tapi aku curiga ini ada hubungannya dengan 'pikselasi' kita."

Dia teringat sesuatu yang dia baca di catatan pendahulunya yang samar—seorang penyihir yang mencoba menggabungkan sihir proyeksi dengan teknologi Muggle awal. Catatan itu menyebutkan sebuah eksperimen yang gagal total untuk menciptakan "Filter Realitas Estetika" yang dapat mengubah tampilan lingkungan agar sesuai dengan preferensi visual pengguna. Eksperimen itu ditinggalkan setelah prototipenya mulai menyebabkan "anomali rendering minor," termasuk mengubah warna teh Kepala Sekolah menjadi magenta berpola kotak-kotak.

"Proyektor ini..." Voxel menepuk mesin tua itu. "Ini bukan proyektor overhead biasa. Ini semacam... proyektor realitas. Dan disket ini..." Dia mengangkat floppy disk itu. "Ini mungkin berisi semacam filter visual kuno."

"Filter visual?" tanya Pixelia. "Seperti filter di Snap—maksud saya, di cermin sihir portabel?"

"Mirip, tapi jauh lebih kuat dan jauh lebih tidak stabil," jelas Voxel. "Ketika Glitchford mencoba menyalakannya, dan ketika Madam Scroll Lock memindahkannya dan membersihkannya, itu mungkin secara tidak sengaja mengaktifkan atau merusak sebagian dari filter ini. Filter itu sekarang memproyeksikan... yah, semacam lapisan visual resolusi rendah ke seluruh area di sekitarnya. Seperti mencoba menjalankan game modern di kartu grafis tahun 1990-an."

"Jadi," Glitchford menyimpulkan perlahan, "seluruh kepanikan tentang Kutukan Pikselasi Pemudar... disebabkan oleh proyektor tua yang rusak menjalankan semacam screensaver magis dari zaman batu digital?"

"Pada dasarnya, ya," kata Voxel. "Misdirection yang tidak disengaja."

Flim-Flam, yang telah menonton pertukaran itu dengan minat yang semakin besar, tertawa terbahak-bahak. "Jadi bukan aku! Kalian para penyihir dan mainan aneh kalian! Selalu menyalahkan poltergeist!"

Madam Scroll Lock tampak sangat tidak senang. "Proyektor realitas? Teknologi Muggle yang berbahaya di perpustakaan saya! Ini keterlaluan!"

"Pertanyaannya sekarang," kata Pixelia, mengabaikan amukan Madam Scroll Lock dan tawa Flim-Flam, "bagaimana kita mematikannya? Atau memperbaikinya?"

Voxel menatap proyektor itu, lalu ke floppy disk di tangannya. "Mematikannya mungkin tidak cukup. Jika filternya sudah 'ter-render' ke dalam matriks realitas lokal, kita mungkin perlu... menimpanya. Atau men-debugnya."

"Men-debug realitas?" Glitchford tampak skeptis. "Kedengarannya seperti sesuatu yang akan menyebabkan lebih banyak masalah."

"Kita tidak punya banyak pilihan," kata Voxel. "Efeknya tampaknya semakin kuat. Jika kita tidak melakukan apa-apa, seluruh sekolah bisa berakhir tampak seperti lukisan cat minyak yang dibuat oleh seseorang yang hanya punya delapan warna krayon dan kanvas berukuran 64x64 piksel."

Rencana pun disusun—rencana yang sangat bergantung pada keberuntungan, improvisasi, dan pemahaman Profesor Voxel yang unik tentang bagaimana sihir dan grafika komputer bisa (atau tidak bisa) bekerja sama.

Langkah pertama: mereka membutuhkan cara untuk berinteraksi dengan "kode" filter yang berjalan di proyektor. Floppy disk itu sendiri rusak dan tidak bisa dibaca oleh perangkat modern (atau bahkan perangkat kuno yang mungkin masih ada di gudang sekolah). Tapi Voxel punya ide. Dia ingat pernah membaca tentang teknik sihir kuno yang disebut "Psikometri Komputasional," kemampuan langka untuk "merasakan" atau bahkan memanipulasi data digital melalui sentuhan langsung. Tentu saja, dia tidak memiliki kemampuan itu. Tapi dia kenal seseorang yang mungkin bisa melakukannya secara tidak sengaja.

"Glitchford," kata Voxel, menoleh ke narator kita yang sering bingung. "Aku butuh bantuanmu. Aku ingin kau... memegang floppy disk ini. Dan berkonsentrasilah."

"Berkonsentrasi pada apa?" tanya Glitchford, mengambil disket itu dengan ragu.  
"Pada... uh... struktur datanya?" Voxel mengarang. "Bayangkan bit dan byte mengalir. Pikirkan tentang algoritma."  
"Aku bahkan tidak tahu apa itu algoritma," keluh Glitchford. "Bisakah aku memikirkan tentang kentang goreng saja?"  
"Cobalah saja!" desak Voxel.

Glitchford menutup matanya, memegang disket itu erat-erat. Selama beberapa saat, tidak terjadi apa-apa. Lalu, tiba-tiba, matanya terbuka lebar. "Whoa! Aku melihat... angka! Dan... huruf? Seperti... C++? Tapi dengan lebih banyak rune?"

"Berhasil!" seru Voxel. "Sekarang, bisakah kau menemukan fungsi utama? Atau sesuatu yang terlihat seperti loop render?"

Apa yang terjadi selanjutnya adalah sesi debugging paling aneh dalam sejarah sihir atau ilmu komputer. Glitchford, bertindak sebagai semacam antarmuka manusia-ke-disket yang sangat tidak bisa diandalkan, mulai meneriakkan potongan-potongan kode yang tampak ("Ada fungsi bernama 'DrawPixelatedBlob'!", "Variabel 'DoomFactor' terus meningkat!", "Aku pikir aku menemukan memory leak di bagian komentar!"), sementara Voxel dan Pixelia mencoba menafsirkannya dan mencari cara untuk menetralkannya.

"Fungsi 'DrawPixelatedBlob'!" teriak Voxel. "Itu pasti intinya! Pixelia, mantra apa yang kita tahu bisa memanipulasi piksel individual atau... atau texel?"

Pixelia berpikir keras. "Ada Mantra Penghalus Permukaan minor... tapi biasanya hanya digunakan untuk memoles perak. Dan Mantra Pengubah Warna, tapi..."

"Bagaimana dengan kebalikannya?" potong Voxel. "Sesuatu yang bisa meningkatkan detail? Seperti... supersampling magis?"

Mereka mulai bereksperimen. Pixelia mencoba merapal Mantra Penghalus Permukaan pada proyektor, yang hanya membuatnya sedikit lebih berkilau. Voxel mencoba menggabungkan mantra "Lumos" dengan mantra "Reducio" untuk menciptakan "sinar fokus resolusi tinggi," yang hampir membakar lubang di permadani.

Sementara itu, Glitchford semakin panik. "Angka-angkanya semakin cepat! Aku melihat... tengkorak berpiksel! Dengan mata menyala! Dan tertawa!"  
"Itu mungkin hanya icon programnya!" teriak Voxel. "Fokus, Glitchford! Cari sesuatu yang berhubungan dengan output! Atau display!"

Saat itulah Voxel teringat sesuatu yang lain dari catatan pendahulunya—sebuah referensi samar tentang "Algoritma Anti-Aliasing Agung," sebuah mantra teoretis yang konon dapat menghaluskan tepi realitas itu sendiri, menghilangkan semua bentuk aliasing atau pikselasi. Mantra itu dianggap mitos, terlalu kompleks untuk dirapal. Tapi Voxel punya proyektor realitas dan antarmuka manusia-disket yang sedang melihat tengkorak berpiksel. Mungkin ini saatnya untuk mencoba yang tidak mungkin.

"Pixelia, aku punya ide gila," kata Voxel. "Kita akan mencoba merapal Algoritma Anti-Aliasing Agung."  
Pixelia menatapnya seolah dia baru saja menyarankan untuk mengajari troll menari balet. "Tapi Profesor, mantra itu membutuhkan sinkronisasi sempurna dari dua belas penyihir tingkat lanjut dan kekuatan pemrosesan setara dengan seribu otak goblin yang berpikir serentak!"

"Kita tidak punya dua belas penyihir atau seribu otak goblin," kata Voxel. "Tapi kita punya proyektor ini—mesin yang dirancang untuk memanipulasi tampilan realitas. Dan kita punya Glitchford yang terhubung ke kode sumbernya. Mungkin kita bisa... mengelabui mantra itu."

Rencananya lebih mirip skrip film fiksi ilmiah anggaran rendah daripada prosedur sihir yang sebenarnya. Voxel akan mencoba merapal kerangka dasar mantra Anti-Aliasing, sementara Pixelia akan menyalurkan energi magis mentah ke proyektor. Glitchford, pada saat yang tepat, harus "menyuntikkan" perintah ke dalam kode filter—perintah yang pada dasarnya memberitahu filter untuk menjalankan algoritma anti-aliasing pada output-nya sendiri.

"Ini seperti meminta program untuk memperbaiki dirinya sendiri saat sedang berjalan!" kata Pixelia cemas.  
"Persis!" kata Voxel. "Apa yang bisa salah?"

Dengan Madam Scroll Lock yang mengawasi dengan cemas (dan Flim-Flam yang melayang di dekatnya, siap menertawakan kegagalan mereka), mereka memulai. Voxel mulai melantunkan suku kata pertama dari mantra kuno yang rumit, energinya berderak di udara. Pixelia mengarahkan tongkatnya ke proyektor, cahaya lembut mengalir darinya.

"Sekarang, Glitchford!" teriak Voxel. "Pikirkan... pikirkan bilinear filtering! Atau... atau anisotropic filtering tingkat tinggi!"

Glitchford memejamkan mata lagi, wajahnya berkerut karena konsentrasi (atau mungkin karena mencoba mengingat seperti apa anisotropic filtering itu). "Oke... aku mencoba... mengirim... perintah... 'SET RENDER_QUALITY = ULTRA_SMOOTH'..."

Proyektor itu mulai bergetar hebat. Cahaya aneh keluar dari lensanya, tidak lagi berpiksel, tetapi halus dan berputar-putar. Udara di perpustakaan terasa menebal. Potret-potret di dinding tampak membeku, piksel-piksel mereka mulai... membaur.

"Terus lakukan!" seru Voxel, berjuang untuk mempertahankan mantranya.

Tiba-tiba, dengan bunyi thwump yang lembut, proyektor itu mati. Floppy disk terlempar keluar dari slotnya dan mendarat dengan tidak berbahaya di karpet. Keheningan turun.

Perlahan, mereka melihat sekeliling. Permadani di dinding tampak normal kembali, detailnya tajam dan jelas. Mereka berlari keluar ke koridor. Potret Sir Cadogan yang Sombong sedang memoles pelindung lengannya yang sekarang mulus sempurna. Nyonya Ophelia Chumplebottom tersenyum dari bingkainya, gaunnya tampak mewah seperti biasa. Hantu Sir Reginald melayang melewati mereka dengan gerakan halus dan anggun, tanpa satu pun tepi bergerigi.

"Berhasil!" seru Pixelia, lega. "Kita berhasil!"  
Glitchford menyeka keringat di dahinya. "Aku butuh tidur. Dan mungkin kamus istilah komputer."

Profesor Voxel tersenyum tipis, meskipun dia merasa sedikit pusing. Men-debug realitas ternyata cukup melelahkan. Dia mengambil floppy disk yang tergeletak di lantai perpustakaan. Mungkin sebaiknya ini disimpan di tempat yang sangat, sangat aman. Atau mungkin dilemparkan ke gunung berapi terdekat.

## Resolusi Tinggi (dan Masalah Baru yang Tak Terhindarkan)

Berita tentang "perbaikan" menyebar dengan cepat, meskipun detailnya, seperti biasa, menjadi sangat kacau dalam prosesnya. Versi resmi yang disetujui Kepala Sekolah Renderor Prime adalah bahwa Profesor Voxel, menggunakan mantra pertahanan kuno yang canggih (bukan proyektor rusak dan siswa yang bisa merasakan kode C++), telah berhasil mengalahkan "Anomali Visual Spektral" yang disebabkan oleh sisa-sisa energi gelap (bukan filter beta yang tidak stabil). Profesor Voxel tidak membantah; lebih mudah begitu.

Dia mendapatkan sedikit rasa hormat dari beberapa siswa dan staf, meskipun Madam Scroll Lock masih menatapnya dengan curiga setiap kali dia mendekati perpustakaan. Pixelia Vertexa mulai bereksperimen dengan "mantra tekstur" di waktu luangnya, mencoba menciptakan jubah tembus pandang yang sempurna (sejauh ini hasilnya lebih mirip jubah dengan pola kotak-kotak abu-abu dan putih yang membingungkan).

Glitchford Shaderwick, sang narator kita yang secara tidak sengaja menjadi pahlawan (atau setidaknya, antarmuka biologis), menemukan bahwa kemampuannya untuk "merasakan" data telah memudar setelah insiden proyektor. Namun, dia sekarang memiliki pemahaman intuitif yang aneh tentang mengapa cache coherence itu penting, meskipun dia tidak bisa menjelaskannya dengan kata-kata. Dia juga memutuskan bahwa kentang goreng jauh lebih menarik daripada loop render. Dalam buku catatannya malam itu, dia menulis: "Menyelamatkan sekolah dari pikselasi. Ternyata bukan kutukan, cuma teknologi lama yang ngambek. Prof Voxel keren juga, meskipun caranya aneh. Aku dapat kredit ekstra. Mungkin aku akan lulus kelas ini. Atau mungkin tidak. Siapa tahu? Waktu makan malam."

Profesor Voxel kembali ke kantornya yang berdebu. Proyektor tua itu telah disita oleh Departemen Artefak Berpotensi Berbahaya (sebuah komite yang terdiri dari Kepala Sekolah dan penjaga sekolah yang bosan). Namun, floppy disk itu masih ada padanya. Dia menatapnya sejenak, lalu mengangkat bahu dan melemparkannya kembali ke sudut berdebu tempat proyektor itu dulu berada. Mungkin berguna untuk mengganjal kaki meja yang goyang.

Dia duduk di mejanya, membuka silabus MAA&OPA-nya, dan mulai merencanakan pelajaran berikutnya. Mungkin tentang bahaya buffer overflows dalam ramuan polijus, atau bagaimana menerapkan algoritma pathfinding yang tepat untuk menghindari tatapan Basilisk (versi ASATPP, yang kabarnya lebih suka bersembunyi di pipa saluran pembuangan data sekolah).

Namun, saat dia mulai menulis, dia melihat sesuatu yang aneh di sudut matanya. Mug "Saya Selamat dari..." di mejanya tampak... sedikit terlalu berkilau. Hampir seperti memiliki efek bloom yang berlebihan. Dan bayangan di bawah kursinya? Entah mengapa terlihat sangat tajam dan jelas, hampir tidak alami, seolah-olah di-render dengan ambient occlusion yang disetel terlalu tinggi.

Voxel mengerjap. Dia melihat ke luar jendela. Langit tampak normal, awan-awan yang disihir Kepala Sekolah Renderor Prime melayang dengan anggun. Tapi... apakah awan-awan itu selalu memiliki tekstur subsurface scattering yang begitu jelas?

Sebuah pikiran yang mengerikan mulai terbentuk di benaknya. Algoritma Anti-Aliasing Agung. Mereka telah merapalnya, atau setidaknya versi daruratnya, menggunakan proyektor realitas. Mereka telah menimpa filter pikselasi. Tapi... apa efek samping jangka panjang dari mengaplikasikan algoritma penghalusan tingkat lanjut pada jalinan realitas itu sendiri?

Mungkin "perbaikan" mereka tidak sesempurna yang mereka kira. Mungkin mereka hanya menukar satu set artefak visual dengan yang lain—yang lebih halus, lebih canggih, tetapi berpotensi sama mengganggunya.

Profesor Voxel mendesah. Sepertinya pekerjaannya di Akademi Sihir & Algoritma Terapan Puncak Peta belum akan membosankan dalam waktu dekat. Dia meraih tongkat stylus-nya. Pelajaran berikutnya: Pertahanan Terhadap Efek Pasca-Pemrosesan yang Tidak Diinginkan. Ini akan menjadi semester yang panjang.

---

**Illustration:** "A bizarre classroom scene in a gothic magic school. Professor Algebrius Voxel, looking like a confused IT technician in wizard robes adorned with faint wireframe patterns, stands before a magical blackboard displaying complex C++ code mixed with glowing runes. He's pointing his stylus-wand at a floating, semi-transparent, grey, low-polygon cube (the result of a failed 'Renderio Protego!' shield spell). In the front row, student Pixelia Vertexa diligently takes notes on 'bump mapping for dragon scales', while student Glitchford Shaderwick looks utterly bewildered, head tilted, as if trying to mentally divide by zero. The overall atmosphere is a chaotic blend of ancient magic and outdated computer graphics."
