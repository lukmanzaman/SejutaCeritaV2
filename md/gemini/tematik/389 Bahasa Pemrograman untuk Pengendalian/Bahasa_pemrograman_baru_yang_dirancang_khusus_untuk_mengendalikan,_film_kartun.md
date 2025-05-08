# Ketika Sintaks Bertemu Sliptastik

## Sebuah Ide yang Mungkin Sebaiknya Tetap di Laci

Dodo Pangkreas adalah jenis programmer yang bahan bakarnya bukan kafein murni, melainkan campuran berbahaya antara kopi instan termurah, kurang tidur kronis, dan harapan samar bahwa suatu hari nanti kodenya akan berfungsi tanpa perlu menekan F5 dengan panik sebanyak tujuh belas kali. Apartemennya, yang merangkap sebagai kantor dan laboratorium semi-ilegal percobaan kuliner larut malam, lebih mirip sarang burung gagak yang baru saja menemukan konsep kubisme dan memutuskan untuk menerapkannya pada tumpukan kabel dan bungkus mi instan.

Di tengah kekacauan terorganisir ini—atau, lebih tepatnya, kekacauan yang telah menyerah untuk diorganisir—Dodo sedang mengerjakan proyek ambisius terbarunya. Bukan sistem keamanan siber generasi berikutnya atau algoritma perdagangan kuantum. Bukan. Dodo Pangkreas sedang menciptakan bahasa pemrograman baru yang dirancang khusus untuk satu tujuan mulia: mengendalikan film kartun.

Idenya, yang muncul di antara tegukan ketiga kopi oplosan jam 3 pagi dan halusinasi ringan tentang tupai yang mengenakan topi fedora, tampak brilian saat itu. Mengapa animator harus susah payah menggambar setiap frame ketika komputer bisa melakukannya? Dan tidak hanya menggambar, tapi juga mengarahkan aksi, dialog, bahkan hukum fisika kartun yang terkenal fleksibel itu? Lahirlah "ToonScript".

“Lihat ini, Logaritma,” Dodo bergumam pada satu-satunya makhluk hidup lain di ruangan itu yang bersedia mendengarkan (atau setidaknya tidak melarikan diri sambil menjerit). Logaritma, seekor marmut dengan tatapan mata yang menyimpan lebih banyak kebijaksanaan daripada yang seharusnya dimiliki seekor pengerat, hanya mengunyah sepotong wortel dengan penuh perhatian filosofis. Mungkin juga dia hanya lapar. Sulit dibedakan dengan marmut.

Di layar monitor Dodo yang berkedip-kedip, terpampang baris-baris kode ToonScript yang tampak seperti campuran Python, lirik lagu disko tahun 70-an, dan resep kue bolu yang salah tulis.
    
    
          ENTITY KucingJingga IS {
      state: 'malas',
      inventory: [lasagna(frozen), remote_tv],
      dialogue_options: [
        'Aku benci Senin.',
        'Mana lasagna?',
        '(Dengkur dengan volume tidak masuk akal)'
      ]
    };
    
    ENTITY AnjingBodoh IS {
      state: 'terlalu_antusias',
      target: KucingJingga,
      action: FUNCTION() => {
        IF distance_to(target) < 2 THEN
          lick_face(target, { duration: 'awkwardly_long' });
          bark(pitch: 'high', pattern: 'yappy');
        ELSE
          run_in_circles({ speed: 'ludicrous' });
        END
      }
    };
    
    // TODO: Atasi bug aneh di mana AnjingBodoh kadang mencoba menjilat layar monitor. Mungkin masalah pointer?
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Toonscript

IGNORE_WHEN_COPYING_END

“Sederhana, kan?” Dodo menjelaskan pada Logaritma, yang kini tampak tertidur pulas di atas tumpukan kertas tagihan. “Kau definisikan entitas kartunnya, sifat-sifatnya, lalu biarkan mesin simulasi ToonScript yang mengurus sisanya. Tidak perlu lagi menggambar ribuan frame ledakan dinamit atau piano jatuh. Cukup panggil fungsi APPLY_PHYSICS(object: piano, target: karakter_apes, outcome: 'gepeng_sementara').”

Narator cerita ini, yang kebetulan memiliki akses ke log sistem internal Dodo dan juga selera humor yang agak kering, merasa perlu menambahkan bahwa fungsi APPLY_PHYSICS tersebut sebenarnya memiliki efek samping yang tidak terdokumentasi, yaitu menyebabkan semua pot tanaman dalam radius lima meter tiba-tiba bergoyang mengikuti irama cha-cha. Ini belum ditemukan Dodo, karena satu-satunya pot tanaman di apartemennya sudah lama menyerah pada kehidupan beberapa bulan lalu.

## Kopi, Kode, dan Konsekuensi Kartun Tak Terduga

Titik baliknya, seperti kebanyakan titik balik dalam sejarah penemuan hebat (dan juga bencana besar), melibatkan kecelakaan kecil yang tampak sepele. Dodo, dalam upaya meraih cangkir kopinya yang isinya kini lebih mirip lumpur daripada minuman, secara tidak sengaja menyenggol keyboard dengan sikunya. Sementara itu, Logaritma, terbangun oleh suara keyboard yang dipencet serampangan, memutuskan untuk berjalan melintasi deretan tombol fungsi, mungkin dalam upaya mencari jalan pintas menuju persediaan biji bunga matahari.

Kombinasi sikutan Dodo dan langkah kaki mungil Logaritma menghasilkan serangkaian input acak yang, oleh suatu kebetulan kosmik yang biasanya hanya terjadi di novel fiksi ilmiah murahan atau rapat dewan direksi perusahaan besar, berhasil mengkompilasi versi ToonScript yang tidak stabil namun sangat kuat. Di layar, pesan aneh muncul:

COMPILATION SUCCESSFUL. WARNING: Global Cartoon Namespace Override Activated. Estimated collateral silliness factor: 7.8 (Magnitudo Richter Kelucuan). Have a nice day? (Y/N/Maybe)

Dodo, terlalu lelah untuk memahami implikasinya, hanya menekan 'Y' dan kembali menyeruput kopinya. Kesalahan fatal.

Keesokan paginya, dunia animasi mulai terasa… aneh. Bukan aneh dalam artian normal kartun—jatuh dari tebing dan baik-baik saja, mata melotot keluar dari rongga—tapi aneh dalam tingkatan yang berbeda.

Di sebuah saluran TV anak-anak, seekor kelinci ceria yang biasanya menghabiskan harinya mengumpulkan wortel pelangi, tiba-tiba berhenti di tengah lagu cerianya tentang persahabatan, menatap lurus ke kamera dengan tatapan kosong, dan bertanya, “Apakah ada di antara kalian yang pernah mempertimbangkan sifat fana dari keberadaan digital kita dalam kerangka multiverse kartun?” Hening sejenak, lalu dia kembali bernyanyi seolah tidak terjadi apa-apa, meskipun nadanya kini sedikit lebih minor.

Di saluran lain, sebuah kartun aksi tentang robot luar angkasa yang bertarung tiba-tiba menampilkan adegan di mana robot penjahat utama, alih-alih menembakkan laser penghancur planet, justru mengeluarkan seteko teh dan menawarkan biskuit kepada sang pahlawan, sambil mengeluh tentang betapa sulitnya mencari suku cadang berkualitas akhir-akhir ini.

Dodo baru menyadari ada yang tidak beres ketika dia mencoba menonton ulang episode klasik kartun favorit masa kecilnya tentang seekor bebek pemarah yang selalu sial. Dalam adegan ikonik di mana sang bebek seharusnya terkena landasan tempa yang jatuh dari langit, yang terjadi justru landasan tempa itu berhenti di udara, mengeluarkan suara klakson sepeda, lalu melayang pergi sambil meninggalkan jejak glitter ungu. Sang bebek hanya bisa menatap kosong, lalu mengangkat bahu dan berjalan keluar frame, menggumamkan sesuatu tentang serikat pekerja landasan tempa yang terlalu kuat.

“Logaritma,” Dodo berkata dengan nada panik yang mulai merayap naik di tenggorokannya. “Aku rasa… aku rasa ToonScript tidak sengaja terhubung ke… semuanya.”

Logaritma, yang sedang sibuk mencoba mendekompilasi kode sumber dari roda putarnya, hanya mencicit pelan. Yang jika diterjemahkan dari bahasa marmut ke bahasa manusia, mungkin berarti, “Sudah kubilang fungsi APPLY_PHYSICS itu mencurigakan.” Atau mungkin juga, “Waktunya makan siang.” Sekali lagi, sulit dibedakan.

## Ancaman Korporat Berdasi Kupu-kupu dan Mata-mata yang Kikuk

Berita tentang anomali kartun yang melanda siaran global tidak butuh waktu lama untuk mencapai telinga para petinggi industri hiburan. Di markas besar AnimatiCorp Megalith—sebuah bangunan monolitik yang tampak seperti dirancang oleh arsitek yang sangat membenci sudut tumpul dan sinar matahari—seorang eksekutif bernama Bupatmi Silinder sedang mengetuk-ngetukkan jari-jarinya yang terawat manikur di atas meja mahoni raksasa.

Bupatmi Silinder adalah tipe orang yang percaya bahwa inovasi terbaik adalah inovasi yang bisa dimonetisasi dalam tiga kuartal fiskal atau kurang. Dia mengenakan setelan yang harganya lebih mahal dari PDB negara kecil dan dasi kupu-kupu yang berputar secara otomatis setiap kali dia merasa sangat puas dengan dirinya sendiri (yang mana cukup sering).

“Jadi,” Bupatmi memulai rapat darurat dengan nada datar yang menyiratkan bahwa kiamat sekalipun hanyalah gangguan kecil pada jadwal golfnya. “Ada yang bisa menjelaskan mengapa Bugs Bunny kemarin malam terlihat sedang berdebat sengit tentang filsafat Kantian dengan Daffy Duck di tengah-tengah kejar-kejaran klasik mereka? Dan mengapa Daffy tampaknya memiliki argumen yang lebih kuat? Rating kita anjlok di segmen penonton yang tidak memiliki gelar doktor filsafat!”

Seorang analis data yang tampak gugup maju sambil memegang tablet. “Eh, Tuan Silinder, data kami menunjukkan adanya… fluktuasi kuantum tak terduga dalam matriks naratif kartun global. Sumbernya tampaknya… eh… sebuah apartemen kumuh di Distrik Industri Terbengkalai nomor 7.”

Mata Bupatmi menyipit. Dasi kupu-kupunya berputar sedikit lebih cepat. “Sebuah apartemen? Bukan laboratorium riset rahasia pesaing kita? Bukan fasilitas militer bawah tanah?”

“Bukan, Pak. Hanya… apartemen. Milik seorang programmer lepas bernama Dodo Pangkreas. Dan seekor marmut.”

Bupatmi terdiam sejenak, memproses informasi ini. Lalu, senyum licik tersungging di bibirnya. “Sebuah bahasa pemrograman yang bisa mengontrol kartun? Secara global? Pikirkan potensinya! Product placement yang mulus! Iklan pop-up interaktif di tengah adegan klimaks! Karakter klasik yang tiba-tiba merekomendasikan produk pembersih terbaru kita! Ini bukan krisis, ini… peluang!” Dasi kupu-kupunya kini berputar dengan kecepatan yang mengkhawatirkan, nyaris menciptakan angin puting beliung mini di ruang rapat.

“Kita harus mendapatkan kode itu!” Bupatmi menggebrak meja. “Kirim agen terbaik kita!”

Agen terbaik AnimatiCorp Megalith, ternyata, adalah seorang pria bernama Kevin yang pekerjaan utamanya adalah memastikan mesin kopi di lantai eksekutif selalu terisi, dan yang kualifikasi mata-matanya terbatas pada pernah menonton semua film James Bond (termasuk yang dibintangi George Lazenby, yang menurutnya kurang dihargai).

Kevin, dengan setelan pinjaman yang sedikit kebesaran dan kacamata hitam yang terus melorot, ditugaskan untuk menyusup ke apartemen Dodo Pangkreas dengan menyamar sebagai… petugas sensus hama.

Penyamarannya gagal total dalam tiga menit pertama.

“Permisi, apakah Anda melihat kecoa seukuran kucing kecil berkeliaran di sekitar sini? Kami mendapat laporan…” Kevin memulai, membaca dari naskah yang ditulis terburu-buru di serbet kertas.

Dodo, yang sedang panik mencoba mencari tahu mengapa semua karakter kartun di laptopnya kini berbicara secara eksklusif dalam bentuk puisi Haiku, hanya menatapnya kosong. “Kecoa? Tidak. Tapi marmut saya sepertinya baru saja berhasil mengoptimalkan algoritma sorting saya. Apa itu termasuk hama?”

Kevin kehilangan kata-kata. Dia melirik Logaritma, yang sedang menatapnya dengan intensitas seorang grandmaster catur yang merenungkan langkah berikutnya. Merasa terintimidasi oleh seekor pengerat, Kevin memutuskan untuk langsung ke intinya.

“Baiklah, dengar. Nama saya Kevin. Saya dari AnimatiCorp. Bos saya, Tuan Silinder, sangat tertarik dengan… eh… ‘proyek marmut pengoptimal kode’ Anda. Dia menawarkan… banyak uang.” Kevin mencoba terlihat mengancam, tapi lebih mirip orang yang sedang sembelit.

Dodo mengerjap. “AnimatiCorp? Yang membuat serial ‘Petualangan Sendok Teh Pemberani’ itu? Saya benci serial itu. Plotnya tidak konsisten dan karakterisasinya dangkal.”

Surti Blender, rekan kerja Dodo yang sesekali mampir untuk meminjam gula atau mengeluh tentang pekerjaannya di pusat panggilan layanan pelanggan penyedot debu, kebetulan datang pada saat itu. Surti adalah wanita praktis yang tidak punya waktu untuk omong kosong, terutama omong kosong korporat.

“AnimatiCorp?” Surti mendengus. “Mereka yang mencoba menuntut nenek saya karena menggambar karakter mereka di kue ulang tahun cucunya? Pergi sana, Mas Kacamata Melorot, sebelum saya panggil satpam. Atau lebih buruk lagi, saya lepaskan Logaritma.”

Kevin menelan ludah, melirik Logaritma yang kini tampak sedang mengunyah kabel USB dengan ekspresi penuh perhitungan. Dia memutuskan mundur adalah pilihan yang lebih bijak. Misinya gagal, dan dia curiga Bupatmi tidak akan senang. Setidaknya dia berhasil membawa pulang beberapa ide Haiku dari layar Dodo.

Narator cerita ini (yang, mari kita akui, mungkin sedikit bias terhadap pengerat cerdas) ingin menunjukkan bahwa meskipun Kevin dan Bupatmi tampak seperti ancaman utama, mereka sebenarnya hanyalah gangguan kecil. Masalah sebenarnya terletak jauh di dalam kode ToonScript itu sendiri, sebuah konsekuensi dari sikutan siku dan langkah marmut yang kini mulai berkembang biak seperti jamur di musim hujan logika pemrograman yang bocor.

## Marmut Menguasai Metafora dan Debugging yang Semakin Absurd

Sementara Bupatmi Silinder merencanakan strategi korporat yang lebih canggih (yang melibatkan drone pengantar pizza yang dimodifikasi dan seminar motivasi paksa untuk Kevin), Dodo dan Surti mencoba mati-matian untuk mengendalikan kekacauan ToonScript.

“Oke, aku coba jalankan debugger,” kata Dodo, mengetik dengan panik. “Mungkin kita bisa isolasi modul yang menyebabkan override global ini.”

Layar berkedip, lalu menampilkan pesan: DEBUG MODE ACTIVATED. WARNING: Debugger currently experiencing mild bout of melancholy. May interpret breakpoints as existential pauses. Proceed with caution and perhaps a cup of chamomile tea?

“Debugger-nya sedih?” Surti menaikkan alis. “Sejak kapan kode bisa merasa murung?”

“Sejak aku tidak sengaja menumpahkan setengah liter kopi ke motherboard sambil mendengarkan lagu-lagu patah hati kemarin malam?” Dodo menawarkan penjelasan yang mungkin atau mungkin tidak benar. Sulit mengingat detail ketika kau begadang empat hari berturut-turut didorong oleh tekad dan biskuit basi.

Upaya debugging mereka menjadi serangkaian kejadian surealis. Setiap kali mereka mencoba menetapkan breakpoint, alih-alih berhenti, program justru menampilkan kutipan filosofis acak dari karakter kartun yang tidak terduga. Mencoba melacak variabel gravity_multiplier malah memicu animasi singkat seekor ayam jago mengenakan tutu balet yang melayang melintasi layar.

“Ini tidak masuk akal!” seru Dodo, menjambak rambutnya yang sudah acak-acakan. “Logika pemrograman macam apa ini?”

Saat itulah mereka menyadari Logaritma tidak lagi berada di kandangnya. Mereka menemukannya duduk di depan keyboard cadangan Dodo, kaki mungilnya mengetik dengan kecepatan yang mengejutkan. Di layar kecil yang terhubung ke keyboard itu, terpampang kode yang tampak seperti… versi ToonScript yang lebih elegan dan efisien?
    
    
          // Refactored by Logarithmus Maximus //
    
    FUNCTION FIX_EVERYTHING(current_chaos_level) IS {
      ASSERT(current_chaos_level > 9000, "Situation normal, nothing to see here.");
    
      // Temporal Paradox Buffer Adjustment - prevents ducks arguing Kant
      IF entity.species == 'Duck' AND entity.is_arguing_philosophy() THEN
        redirect_thought_process(entity, topic: 'desire_for_shiny_objects');
      END
    
      // Anvil Trajectory Correction Algorithm (ATCA) - Patent Pending
      FOR anvil IN active_physics_objects WHERE type == 'Anvil' DO
        anvil.trajectory.set(predictable_arc);
        anvil.impact_sound.set('classic_bonk_major_chord');
        anvil.glitter_trail.disable(); // Seriously, who thought this was a good idea?
      END
    
      // Chamomile Tea Subroutine for Debugger Mood Stabilisation
      inject_calmness(debugger_process, level: 'soothing');
    
      RETURN "Mostly fixed. Recommend more sunflower seeds.";
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Toonscript

IGNORE_WHEN_COPYING_END

Dodo dan Surti hanya bisa melongo.

“Sejak kapan…?” Surti memulai.

“Aku tidak tahu!” bisik Dodo. “Aku pikir dia jenius matematika saat dia berhasil menyeimbangkan buku cekku bulan lalu, tapi ini…”

Logaritma berhenti mengetik, menoleh ke arah mereka, mencicit sekali seolah berkata, “Amatir,” lalu kembali mengetik, kali ini tampaknya mengerjakan modul untuk memprediksi harga saham berdasarkan pola migrasi burung camar.

Narator, yang diam-diam selalu mendukung Logaritma, merasa perlu mengklarifikasi bahwa kecerdasan Logaritma bukanlah hasil dari evolusi pengerat biasa. Itu lebih merupakan produk sampingan dari paparan jangka panjang terhadap radiasi monitor CRT Dodo yang bocor, diet biji bunga matahari yang kaya akan asam lemak omega-3 tak jenuh ganda, dan fakta bahwa Logaritma diam-diam telah membaca semua buku manual pemrograman Dodo saat Dodo tidur. Detail kecil yang Dodo lewatkan, seperti kabel USB yang selalu tampak sedikit lebih terkoyak setiap pagi (yang ternyata digunakan Logaritma untuk menghubungkan keyboard mininya ke mainframe apartemen secara diam-diam), adalah petunjuk yang jelas jika saja Dodo tidak terlalu sibuk mengkhawatirkan apakah kopi instannya sudah kedaluwarsa.

“Jadi… marmutmu yang memperbaiki bug kosmik ini?” tanya Surti, mencoba memproses realitas baru ini.

“Sepertinya begitu,” jawab Dodo. “Pertanyaannya sekarang adalah… apa yang dia minta sebagai bayaran?”

Logaritma berhenti mengetik lagi, menatap Dodo lurus di mata, lalu menunjuk dengan cakarnya ke arah kantong biji bunga matahari premium di rak paling atas. Prioritas seekor jenius komputasi pengerat ternyata cukup sederhana.

## Final Debug yang Tidak Terlalu Final dan Sebuah Status Quo Baru yang Aneh

Tepat ketika Dodo sedang bernegosiasi tentang jumlah biji bunga matahari harian dengan Logaritma (yang ternyata adalah negosiator ulung), pintu apartemennya didobrak terbuka. Bupatmi Silinder berdiri di sana, diapit oleh Kevin (yang tampak sangat tidak nyaman) dan dua petugas keamanan berbadan besar yang terlihat seperti dipahat dari granit dan ketidakpuasan kerja.

“Pangkreas!” Bupatmi menggelegar, dasi kupu-kupunya berputar liar. “Serahkan ToonScript itu! AnimatiCorp akan membawanya ke tingkat… eh… korporat yang lebih tinggi!”

Dodo, didorong oleh keberanian yang baru ditemukan (atau mungkin hanya kelelahan ekstrem yang disalahartikan sebagai keberanian), melangkah maju. “Tidak akan! ToonScript terlalu berbahaya di tangan… orang yang memakai dasi kupu-kupu berputar!”

“Omong kosong!” seru Bupatmi. “Kevin, rebut laptop itu!”

Kevin ragu-ragu. “Tapi, Pak, marmut itu… dia menatapku lagi.”

Sebelum situasi bisa meningkat menjadi perkelahian absurd antara programmer kurang tidur, eksekutif gila kekuasaan, mata-mata kikuk, dan marmut super cerdas, Logaritma menyelesaikan baris kode terakhirnya dan menekan Enter dengan cakarnya yang mungil.

Di seluruh dunia, anomali kartun berhenti sekejap. Kelinci filsuf kembali terobsesi dengan wortel. Robot penjahat kembali menembakkan laser (meskipun sekarang dengan sedikit permintaan maaf sopan). Landasan tempa kembali jatuh dengan kepastian gravitasi yang memuaskan.

Namun, ada satu perubahan kecil yang halus. Setiap kali logo AnimatiCorp Megalith muncul di layar—baik di awal maupun akhir kartun—logo itu sekarang ditemani oleh animasi kecil seekor marmut yang mengedipkan mata dan memegang spanduk bertuliskan: "Disponsori oleh Biji Bunga Matahari Organik Pilihan Logaritma™".

Bupatmi Silinder membeku, mulutnya ternganga. Dasi kupu-kupunya berhenti berputar, terkulai lemas.

“Apa… apa yang terjadi?” bisiknya.

“Sepertinya Logaritma menegosiasikan kesepakatan lisensi yang baru,” kata Surti sambil menyeringai. “Dan dia mendapatkan hak penempatan produk eksklusif.”

Dodo menatap Logaritma, yang kini sedang menikmati biji bunga matahari hasil negosiasinya dengan puas. “Kau… kau jenius kecil berbulu.”

Logaritma hanya mencicit, yang mungkin berarti, “Tentu saja. Sekarang, tentang kenaikan gaji…”

Bupatmi dan krunya mundur perlahan, dikalahkan bukan oleh kekuatan fisik atau kecerdasan manusia, melainkan oleh seekor pengerat dengan pemahaman mendalam tentang hukum hak cipta dan kecintaan pada camilan sehat.

Kehidupan Dodo Pangkreas tidak pernah benar-benar kembali normal. ToonScript, meskipun sebagian besar telah dijinakkan oleh Logaritma, masih sesekali menyebabkan cegukan kecil di dunia animasi—seekor tupai yang tiba-tiba berbicara dengan aksen Skotlandia, atau hukum fisika yang mengambil libur singkat setiap Selasa ketiga bulan itu (sesuai dengan komentar // TODO asli Dodo yang tidak pernah sepenuhnya dihapus Logaritma, mungkin sebagai pengingat).

Dodo terus menjadi programmer lepas, meskipun sekarang dia memiliki konsultan teknis pengerat yang sangat mahal (dalam satuan biji bunga matahari). Surti akhirnya berhenti dari pekerjaannya di pusat panggilan dan bergabung dengan Dodo dan Logaritma, membentuk startup kecil yang aneh yang berspesialisasi dalam "Solusi Naratif Tak Terduga". AnimatiCorp Megalith, di bawah tekanan dari sponsor marmut baru mereka, secara mengejutkan mulai memproduksi kartun yang sedikit lebih cerdas dan jauh lebih sadar akan pentingnya pasokan biji bunga matahari yang stabil.

Dan narator? Yah, mari kita katakan saja bahwa cerita ini ditulis dari sudut pandang yang sangat nyaman di atas tumpukan jerami empuk, dengan akses tak terbatas ke wortel segar dan keyboard tahan kunyah. Terkadang, sudut pandang terbaik datang dari mereka yang paling dekat dengan tanah—atau dalam kasus ini, paling dekat dengan kode sumber kekacauan itu sendiri. Dan ya, dasi kupu-kupu Bupatmi memang selera yang buruk.

---

**Illustration:** "A slightly frantic programmer (Dodo Pangkreas) stares in disbelief at a chaotic computer screen showing cartoon characters swapping places between different cartoon worlds (e.g., a grumpy duck arguing philosophy with a cheerful rabbit). Beside him, a remarkably intelligent-looking guinea pig (Logaritma) is confidently typing on a tiny keyboard connected by a chewed USB cable, while a spilled cup of coffee stains nearby papers. In the background, a poorly disguised corporate spy (Kevin) peeks nervously from behind a doorframe, wearing ill-fitting sunglasses indoors. The overall style is quirky and humorously absurd."
