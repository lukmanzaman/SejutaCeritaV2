# Ketika Kode Bertanya Kenapa Sendok Bengkok

Profesor Alistair Bumbleforth bukanlah tipe ilmuwan yang fotonya akan Anda temukan di sampul majalah sains bergengsi, kecuali mungkin majalah itu bernama "Hipotesis Meragukan Mingguan" atau "Eksperimen yang Sebaiknya Tidak Dicoba di Rumah". Rambutnya menyerupai sarang burung yang baru saja ditinggal penghuninya karena sengketa sewa, dan kacamatanya sering bertengger di ujung hidung seolah sedang mempertimbangkan untuk terjun bebas. Namun, di balik penampilannya yang eksentrik, bersemayam otak yang bekerja pada frekuensi yang berbeda dari kebanyakan umat manusia. Frekuensi yang, terus terang, lebih sering menangkap siaran radio dari dimensi lain yang hanya memutar lagu-lagu tentang kaus kaki yang hilang dan konspirasi melibatkan penjepit kertas.

Saya Brenda Clutterbuck, asistennya. Pekerjaan saya, secara teori, adalah membantu riset Profesor di Universitas Terapan Hal-Hal Tak Terduga (UTHTT). Secara praktik, pekerjaan saya lebih sering melibatkan pencegahan kebakaran skala kecil, penerjemahan gumaman Profesor yang mirip instruksi perakitan furnitur Swedia yang ditulis dalam bahasa alien, dan memastikan beliau ingat untuk memakai sepatu yang serasi. Setidaknya sepasang.

Proyek terbaru Profesor Bumbleforth adalah obsesi terbarunya: sebuah bahasa pemrograman yang dirancang bukan untuk efisiensi, kecepatan, atau bahkan fungsi yang jelas, melainkan untuk satu tujuan tunggal – memuaskan atau, lebih sering, memperparah rasa penasaran. Beliau menamainya "CuriosiCode".

"Brenda, coba lihat ini!" seru Profesor suatu Selasa pagi yang mendung, menggebrak keyboard dengan antusiasme yang biasanya hanya diperuntukkan bagi penemuan jenis jamur baru yang bisa menyanyikan lagu kebangsaan jika diberi keju yang tepat. Di layar monitor tuanya yang berkedip-kedip, tampak baris-baris kode yang aneh.
    
    
          DEFINE entity Spoon AS { state: Bentness(INTEGER default: 0) };
    FUNCTION why_is_this_spoon_bent(target: Spoon) -> CURIOSITY_RESPONSE;
    BEGIN_QUERY
      LET my_spoon = FIND_NEAREST(Spoon);
      IF my_spoon.state.Bentness == 0 THEN
        PONDER("Perhaps the universe has a subtle sense of humor?");
        my_spoon.state.Bentness = RANDOM(1, 5); // Introduce gentle curvature
        OUTPUT "Hmm, it wasn't bent before. Now it is. Curious.";
      ELSE
        PONDER("Was it always like this, or did I just notice?");
        OUTPUT "It's already bent. The question remains... why?";
      END_IF
    END_QUERY
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Curiosicode

IGNORE_WHEN_COPYING_END

"Ini... apa, Profesor?" tanya saya, mencoba memahami logika di balik perintah seperti PONDER dan tipe data CURIOSITY_RESPONSE.

"Ini adalah puncak dari rekayasa keingintahuan, Brenda! Sebuah program yang tidak hanya menjawab pertanyaan, tetapi merenungkannya! Dan jika jawabannya tidak memuaskan, ia... yah... sedikit menyesuaikan realitas agar lebih menarik." Mata Profesor berbinar di balik kacamatanya yang miring. "Jalankan! Jalankan kodenya!"

Dengan perasaan campur aduk antara gentar dan rasa ingin tahu (ironis, bukan?), saya menekan tombol 'Run'. Komputer berdengung sejenak, lalu layar menampilkan output: "Hmm, it wasn't bent before. Now it is. Curious."

"Lihat? Berhasil!" seru Profesor.

Saat itulah kami mendengar suara dentingan logam yang aneh dari dapur fakultas di ujung koridor. Lalu satu lagi dari kantin. Lalu dari ruang istirahat dosen. Dalam beberapa menit, seluruh departemen dipenuhi suara dentingan sendok yang membengkok secara misterius. Tidak ada yang patah, hanya sedikit melengkung, seolah semua sendok di gedung itu tiba-tiba merasa sedikit melankolis.

Itulah awal mula kekacauan CuriosiCode.

## Dokumentasi yang Tidak Pernah Dibaca Siapapun

Profesor Bumbleforth, dalam semangat keterbukaan ilmiah (atau mungkin hanya ingin pamer), merilis CuriosiCode ke dunia melalui sebuah repositori daring yang tersembunyi di sudut tergelap internet, di antara forum penggemar teori konspirasi reptilian dan tutorial merajut sweter untuk hamster. Beliau menyertakan dokumentasi setebal novel perang Rusia, ditulis dengan gaya prosa yang berbelit-belit dan penuh catatan kaki filosofis.

Salah satu bagian penting, yang kemudian menjadi sangat relevan, adalah Bab 7, Sub-bagian 3.14 (tentu saja Pi), berjudul "Implikasi Metafisik dari Query WHY Bertingkat dan Potensi Paradoks Kaus Kaki". Bagian ini, sepanjang 50 halaman, membahas kemungkinan teoretis tentang apa yang terjadi jika terlalu banyak pertanyaan 'mengapa' diajukan ke alam semesta komputasi secara bersamaan. Di halaman ke-42, dalam sebuah catatan kaki yang dicetak dengan huruf sangat kecil di bawah diagram alir yang menggambarkan hubungan antara kucing Schrödinger dan roti panggang yang selalu jatuh sisi bermenteganya, tertulis:

"Peringatan tambahan bagi pengguna yang terlalu antusias: Simulasi awal kami (melibatkan tiga hamster dan sebuah kalkulator sempoa bertenaga lemon) menunjukkan bahwa menjalankan lebih dari seribu (1000) query WHY secara bersamaan pada topik yang sama atau serupa dalam radius komputasi lokal dapat secara tidak sengaja memicu apa yang kami sebut sebagai 'Singularitas Keingintahuan Sementara'. Efek samping yang diamati termasuk, namun tidak terbatas pada, jeda reflektif universal singkat, peningkatan mendadak dalam penjualan buku filsafat, dan kemungkinan spontan munculnya teko teh yang bisa bersiul nada-nada minor. Gunakan dengan bijak, atau setidaknya, jangan salahkan kami jika kucing Anda mulai mempertanyakan pilihan hidupnya."

Tentu saja, tidak ada yang membaca catatan kaki itu. Siapa yang punya waktu membaca 50 halaman filosofi sendok teh ketika ada kode untuk dijalankan yang bisa membuat topi tetangga Anda berubah warna jadi ungu neon?

Saya sendiri, sebagai narator yang (semoga) cukup bisa diandalkan dalam cerita ini, mengaku hanya membaca bagian pendahuluan dan daftar perintah dasar. Selebihnya, saya anggap sebagai produk sampingan dari pikiran Profesor yang terlalu banyak minum teh chamomile dan membaca label sereal. Sebuah asumsi yang, seperti banyak asumsi lainnya dalam hidup, ternyata sangat keliru.

Oh, dan tentang sikat gigi. Saya punya kebiasaan aneh membawa sikat gigi cadangan di tas saya. Bukan sembarang sikat gigi, tapi sikat gigi berwarna magenta terang yang saya beli saat diskon besar-besaran di toko serba ada. Warnanya norak, bulunya agak terlalu keras, tapi entah kenapa saya merasa lebih tenang jika membawanya. Profesor sering mengomentarinya, "Brenda, sikat gigi magenta itu memancarkan aura... ketidakpastian yang menarik." Saya hanya menganggapnya sebagai salah satu komentar aneh beliau. Lagi-lagi, sebuah asumsi.

## Kegilaan CuriosiCode Melanda Dunia (atau Setidaknya, Beberapa Sudut Aneh Internet)

Berita tentang CuriosiCode menyebar seperti gosip di pesta teh para pensiunan. Bukan melalui media mainstream, tentu saja, tapi melalui forum-forum bawah tanah, blog-blog eksentrik, dan komunitas peretas topi putih (dan beberapa topi abu-abu kebiru-biruan) yang bosan membuat situs web atau meretas jaringan wifi tetangga.

Orang-orang mulai menulis program CuriosiCode mereka sendiri.

  * CALCULATE_FLUFFINESS(image_url: "cute_kitten.jpg"): Program ini tidak hanya memberikan skor kelembutan (dalam satuan "Floof Units"), tapi juga menyebabkan semua kucing dalam radius 1 km dari komputer yang menjalankan kode tersebut memiliki bulu berwarna pelangi selama 24 jam. Pemilik hewan peliharaan bingung, dokter hewan kewalahan, produsen sampo kucing khusus warna pelangi mendadak kaya raya.

  * FIND_NEAREST_LOST_SOCK(): Alih-alih memberikan koordinat GPS, program ini secara misterius mematerialisasikan satu kaus kaki acak (selalu sebelah kiri, selalu sedikit berlubang di jempol) di lokasi yang paling tidak terduga – di dalam teko teh, di atas kepala patung walikota, atau terselip di dalam buku resep masakan Padang. Pasar gelap kaus kaki kiri bekas tiba-tiba berkembang pesat.

  * PREDICT_WEATHER_BASED_ON_MOOD(my_current_mood: "slightly grumpy because coffee is cold"): Program ini secara akurat memprediksi cuaca lokal, tetapi juga menyebabkan hujan gerimis singkat yang berbau seperti kopi dingin di area tersebut. Perusahaan payung mulai memproduksi payung dengan aroma kopi.

  * REASON_WITH_PRINTER(printer_id: "StubbornInkjet4000"): Upaya mulia untuk membuat printer berhenti macet atau kehabisan tinta di saat genting. Hasilnya? Printer di seluruh dunia mulai mencetak puisi-puisi eksistensial tentang kesia-siaan menjadi mesin cetak di era digital. Beberapa bahkan membentuk serikat pekerja dan menuntut hak untuk istirahat makan siang.




Kekacauan itu lucu pada awalnya. Seperti menonton komedi slapstick di mana hukum fisika sesekali mengambil cuti. Tapi kemudian, segalanya mulai menjadi sedikit... mengkhawatirkan.

Seseorang di sebuah forum anonim mencoba menjalankan: WHY_ARE_WE_HERE(scope: PLANETARY). Hasilnya adalah gelombang kebingungan filosofis global selama tiga detik, di mana semua orang serentak berhenti melakukan apa pun dan bertanya-tanya tentang makna hidup, alam semesta, dan segalanya. Bursa saham anjlok sesaat, lalu pulih ketika semua orang lupa apa yang baru saja mereka pikirkan dan kembali memesan pizza.

Insiden inilah yang akhirnya menarik perhatian pihak yang seharusnya tidak pernah tertarik pada hal-hal seperti ini: birokrasi.

## Munculnya Biro Standardisasi Kejelasan Niat (BSKN)

Biro Standardisasi Kejelasan Niat (BSKN) adalah entitas pemerintah yang begitu birokratis sehingga formulir untuk meminta formulir saja membutuhkan tiga formulir pendukung dan materai yang hanya dijual di satu kantor pos terpencil di puncak gunung selama fase bulan purnama. Tujuan mereka adalah memastikan segala sesuatu di dunia ini memiliki niat yang jelas, terukur, dan, yang terpenting, tidak membingungkan. CuriosiCode adalah mimpi buruk terburuk mereka.

Dua agen BSKN muncul di laboratorium Profesor Bumbleforth suatu pagi. Mereka mengenakan setelan abu-abu yang identik, kacamata hitam (meskipun di dalam ruangan), dan ekspresi wajah yang menyiratkan bahwa humor adalah konsep asing yang harus diselidiki dan distandardisasi. Nama mereka adalah Agen Kertas dan Agen Klip, atau setidaknya begitulah cara Profesor menyebut mereka setelahnya.

"Profesor Alistair Bumbleforth?" tanya Agen Kertas, suaranya datar seperti laporan audit pajak.

"Tergantung siapa yang bertanya, dan seberapa penasaran Anda," jawab Profesor sambil mengutak-atik sebuah alat aneh yang tampak seperti persilangan antara pemanggang roti dan terompet.

Agen Klip mengeluarkan sebuah map tebal. "Kami dari Biro Standardisasi Kejelasan Niat. Kami memiliki beberapa... pertanyaan... mengenai proyek Anda yang dikenal sebagai 'CuriosiCode'."

"Ah, CuriosiCode! Penemuan brilian, bukan? Membawa ketidakpastian yang menyenangkan ke dalam dunia komputasi yang kaku!" seru Profesor.

"Ketidakpastian yang menyenangkan adalah oksimoron, Profesor," kata Agen Kertas. "Dan menurut regulasi BSKN pasal 1138, sub-pasal Z, ayat Poin-Poin Tidak Jelas, segala bentuk ketidakpastian komputasi yang menyebabkan perubahan warna bulu kucing domestik tanpa izin tertulis dari setidaknya tiga lembaga terkait adalah... tidak dianjurkan."

"Tapi bukankah sedikit misteri membuat hidup lebih menarik?" tanya Profesor. "Bagaimana jika kita tidak tahu persis mengapa langit biru? Atau mengapa selai kacang selalu lebih enak dimakan langsung dari toples?"

Agen Klip tampak bergidik. "Profesor, tugas kami adalah menghilangkan misteri semacam itu. Kami di sini untuk memastikan bahwa semua kode memiliki tujuan yang jelas dan hasil yang dapat diprediksi. Bahasa pemrograman Anda... ini... ini adalah anarki komputasi!"

"Anarki yang indah!" timpal Profesor.

Percakapan itu berlangsung selama dua jam, sebagian besar diisi dengan Agen Kertas dan Klip membacakan pasal-pasal peraturan yang semakin absurd, sementara Profesor Bumbleforth mencoba menjelaskan konsep 'keindahan dalam ketidaktahuan' menggunakan analogi yang melibatkan marmut kuantum dan resep rahasia acar bit neneknya. Saya, Brenda, hanya bisa menyajikan teh (yang untungnya tidak bersiul) dan berharap sikat gigi magenta saya tidak tiba-tiba memutuskan untuk bergabung dalam percakapan.

Pada akhirnya, BSKN memberikan ultimatum: hentikan pengembangan CuriosiCode dan tarik kembali dari peredaran, atau hadapi konsekuensi birokrasi penuh, yang kabarnya melibatkan pengisian formulir tak berujung dalam rangkap tujuh menggunakan tinta yang hanya terlihat di bawah cahaya hitam sambil mendengarkan musik lift yang diputar terbalik.

## Piala Pertanyaan Tanpa Jawaban dan Singularitas Keingintahuan

Tentu saja, Profesor Bumbleforth tidak mengindahkan ultimatum BSKN. Sebaliknya, beliau memutuskan bahwa cara terbaik untuk menunjukkan nilai CuriosiCode adalah dengan mengadakan kompetisi coding internasional pertama: "Piala Pertanyaan Tanpa Jawaban".

Kompetisi diadakan secara daring, dengan peserta dari seluruh penjuru dunia yang memiliki selera humor aneh dan terlalu banyak waktu luang. Tujuannya bukan untuk membuat program yang paling efisien atau berguna, melainkan program CuriosiCode yang paling... membuat penasaran.

Hadiah utamanya? Sebuah teko teh antik yang dikabarkan pernah dimiliki oleh seorang filsuf terkenal yang menghabiskan seluruh hidupnya merenungkan apakah teko tersebut benar-benar ada jika tidak ada yang melihatnya.

Saya bertugas sebagai moderator dan juri (bersama Profesor, tentu saja). Kami duduk di lab, dikelilingi monitor yang menampilkan kode-kode aneh yang masuk dari berbagai negara. Ada program yang mencoba menghitung jumlah malaikat yang bisa menari di ujung jarum sambil mempertimbangkan massa jenis neutrino. Ada yang mencoba menghasilkan puisi cinta dari sudut pandang batu kerikil. Ada pula yang hanya bertanya berulang kali: WHY?

Dan di sinilah masalah dimulai.

Banyak peserta, dalam upaya untuk membuat program yang paling 'dalam' dan 'filosofis', menggunakan variasi dari query WHY. WHY_IS_WATER_WET(), WHY_DO_BIRDS_SING(), WHY_DO_I_FEEL_A_SUDDEN_URGE_TO_KNIT_A_COZY_FOR_MY_ROUTER(). Dan yang paling populer, tentu saja, WHY_ARE_WE_HERE().

Tanpa kami sadari, jumlah query WHY yang dijalankan secara bersamaan di seluruh server kompetisi mulai mendekati angka seribu. Peringatan di catatan kaki halaman 42 dokumentasi yang terlupakan itu mulai menjadi kenyataan.

Tepat pukul 15:07 waktu setempat, ketika seorang peserta dari Finlandia mencoba menjalankan WHY_IS_THIS_CODE_SO_HARD_TO_DEBUG(level: EXTREME_FRUSTRATION), ambang batas seribu query WHY terlampaui.

Tiba-tiba, semuanya hening.

Bukan hening biasa. Ini adalah keheningan yang pekat, yang menekan. Suara dengungan komputer berhenti. Kicau burung di luar jendela lenyap. Bahkan suara detak jam dinding tua di lab Profesor pun terdiam. Di layar monitor kami, semua kode membeku.

Profesor dan saya saling pandang, mata kami melebar. Di luar jendela, kami bisa melihat orang-orang di jalanan berhenti berjalan. Mobil-mobil berhenti di tengah jalan. Semuanya membeku, tapi tidak kaku. Orang-orang tampak... merenung. Ekspresi wajah mereka menunjukkan perenungan yang mendalam, seolah mereka baru saja diberi tahu rahasia alam semesta dan sedang mencoba mencernanya.

"Profesor... apa yang terjadi?" bisik saya, suara saya terdengar aneh di keheningan yang absolut.

"Saya rasa..." Profesor menelan ludah, wajahnya pucat. "Kita baru saja tidak sengaja memicu Singularitas Keingintahuan Sementara."

Selama lima menit penuh (yang terasa seperti keabadian), dunia terdiam dalam perenungan massal yang dipicu oleh kode. Saya mendapati diri saya sendiri memikirkan hal-hal aneh: Apakah awan merasa kesepian? Jika pohon tumbang di hutan dan tidak ada yang mendengarnya, apakah tupai akan menertawakannya? Mengapa sikat gigi saya berwarna magenta?

Tunggu. Sikat gigi magenta.

Entah bagaimana, di tengah keheningan kosmik itu, pikiran saya tertuju pada sikat gigi di tas saya. Sesuatu tentang komentar Profesor mengenai "aura ketidakpastian yang menarik". Sesuatu tentang bagaimana benda itu terasa... berbeda.

Tiba-tiba, seperti ilham dari dewa kebetulan, saya teringat sebuah artikel sains obskur yang pernah saya baca tentang material polimer eksperimental yang bereaksi aneh terhadap fluktuasi medan kuantum frekuensi rendah – jenis fluktuasi yang mungkin dihasilkan oleh ribuan query WHY yang berjalan serentak.

Tanpa pikir panjang, didorong oleh insting atau kepanikan belaka, saya merogoh tas saya, mengeluarkan sikat gigi magenta itu, dan mengacungkannya ke arah server utama kompetisi yang berdengung pelan di sudut ruangan (rupanya tidak semua mesin mati total).

Tidak ada ledakan cahaya atau suara dramatis. Hanya saja, sikat gigi magenta itu mulai bergetar pelan di tangan saya, memancarkan cahaya ungu redup. Dan perlahan, sangat perlahan, suara-suara mulai kembali. Dengungan komputer. Detak jam. Kicau burung (yang terdengar sedikit bingung).

Di luar, orang-orang mulai bergerak lagi, mengedipkan mata seolah baru bangun dari tidur singkat. Kebingungan melanda saat semua orang mencoba memahami mengapa mereka tiba-tiba berhenti di tengah jalan sambil merenungkan sifat dasar penjepit kertas.

Singularitas Keingintahuan telah berakhir. Berkat sikat gigi magenta murahan.

## Akibat dan Pengaturan Kembali Keingintahuan

Kejadian "Jeda Reflektif Global", begitu media menjulukinya, tidak bisa lagi diabaikan oleh BSKN. Agen Kertas dan Klip kembali, kali ini membawa formulir yang lebih tebal dan ekspresi wajah yang lebih datar (jika itu mungkin).

Namun, sesuatu yang aneh telah terjadi. Selama lima menit perenungan massal itu, tampaknya beberapa birokrat tingkat tinggi di BSKN juga ikut merenung. Mereka mulai mempertanyakan tujuan formulir rangkap tujuh dan makna sebenarnya dari standardisasi kejelasan niat. Hasilnya adalah negosiasi yang sangat aneh.

CuriosiCode tidak dilarang sepenuhnya. Sebaliknya, penggunaannya 'diatur'. Sebuah sub-komite baru dibentuk di BSKN: "Divisi Pengelolaan Keingintahuan Non-Esensial". CuriosiCode hanya boleh dijalankan pada hari Selasa ketiga setiap bulan ganjil, antara pukul 14:00 dan 16:00 waktu setempat. Penggunaannya dibatasi untuk mengajukan pertanyaan-pertanyaan yang dijamin tidak memiliki dampak filosofis atau eksistensial yang signifikan. Contoh pertanyaan yang disetujui termasuk: "Apa warna favorit lalat buah?", "Jika kaus kaki bisa bicara, apa aksen mereka?", dan "Berapa banyak gelembung dalam sebotol air soda rasa jeruk?"

Profesor Bumbleforth, alih-alih dihukum, secara ironis dianugerahi Penghargaan Nobel Keisengan (sebuah penghargaan yang baru diciptakan khusus untuknya). Beliau menerima penghargaan tersebut sambil mengenakan sepatu bot hujan di satu kaki dan sandal jepit di kaki lainnya.

Saya, Brenda Clutterbuck, mendapatkan kenaikan gaji kecil dan sikat gigi baru dari universitas (warna cyan yang membosankan). Sikat gigi magenta asli saya disita oleh BSKN dan kini dipajang di Museum Artefak Birokrasi Aneh, diberi label "Item 1138-Z: Alat Intervensi Singularitas Tak Terduga (Diduga)".

Dunia kembali normal, atau setidaknya senormal dunia yang pernah mengalami jeda reflektif global akibat bahasa pemrograman yang bertanya mengapa sendok bengkok. Kadang-kadang, pada hari Selasa ketiga di bulan ganjil, Anda masih bisa merasakan sedikit getaran keingintahuan di udara, seolah seseorang di suatu tempat sedang menjalankan kode PONDER_INFINITE_TEAPOTS() dan bertanya-tanya apakah teh di dalamnya akan terasa lebih enak jika diseduh dengan air mata kebingungan. Dan itu, saya kira, cukup membuat penasaran.

---

**Illustration:** "A chaotic university lab. In the center, a disheveled professor (Professor Bumbleforth) beams proudly next to a humming, old computer displaying strange code. Around him, metal spoons on desks and tacked to walls are visibly bent in comical curves. His assistant (Brenda Clutterbuck) stands nearby, holding up a bright magenta toothbrush that glows faintly purple, looking bewildered amidst the metallic chaos. Outside the window, glimpses of confused people looking at rainbow-colored cats and misplaced socks falling from the sky. The overall style is whimsical, slightly absurd, and cluttered with scientific oddities."
