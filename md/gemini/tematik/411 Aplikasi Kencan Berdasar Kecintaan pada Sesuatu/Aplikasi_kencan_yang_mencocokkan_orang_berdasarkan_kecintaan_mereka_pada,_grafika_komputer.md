# Algoritma Asmara Berbasis Piksel

## Babak Pertama: Optimisme dan Overfitting

Di sudut alam semesta digital yang diterangi oleh cahaya biru layar monitor dan dilumuri remah-remah keripik kentang rasa rumput laut sintetis, lahirlah sebuah gagasan. Gagasan ini, seperti banyak gagasan brilian lainnya (dan juga yang benar-benar kacau), muncul dari kombinasi antara keputusasaan, kafein berlebih, dan keyakinan yang salah kaprah bahwa dunia membutuhkan satu lagi aplikasi kencan. Namun, aplikasi ini berbeda. Namanya RenderVouz, sebuah permainan kata yang cerdasnya hanya bisa disaingi oleh tingkat kebingungan yang ditimbulkannya pada pengguna awam.

RenderVouz tidak peduli pada foto liburan Anda di pantai (kecuali jika pasirnya dirender dengan subsurface scattering yang akurat), atau apakah Anda menyukai anjing atau kucing (kecuali jika bulu mereka disimulasikan dengan algoritma strand-based hair yang canggih). Tidak, RenderVouz memiliki misi yang lebih luhur, lebih spesifik, dan jauh lebih mungkin membuat Anda tetap melajang: mencocokkan jiwa-jiwa kesepian berdasarkan kecintaan mereka yang mendalam dan seringkali membingungkan pada grafika komputer.

Penciptanya adalah Profesor Zulkifli Quibble, seorang pria yang rambutnya tampak seperti hasil wireframe yang belum dihaluskan dan yang kacamata tebalnya mampu membiaskan cahaya menjadi artefak kromatik yang menarik secara teknis. Profesor Quibble percaya bahwa kompatibilitas sejati tidak terletak pada selera humor yang sama atau tujuan hidup yang sejalan, melainkan pada apresiasi bersama terhadap anti-aliasing multisampel dan debat sengit tentang keunggulan Vulkan versus DirectX 12. Algoritma perjodohannya, yang diberi nama sandi "Proyeksi Perspektif Sempurna", konon mampu menganalisis kedalaman pemahaman seseorang tentang shader, preferensi pipeline rendering, dan bahkan sentimen laten terhadap bump mapping versus normal mapping hanya dari beberapa unggahan portofolio dan jawaban kuis yang obskur.

Di antara para pionir pemberani yang memutuskan untuk mempertaruhkan hati mereka pada algoritma Profesor Quibble adalah Baskoro Waskito. Baskoro adalah tipe pria yang menganggap kencan pertama yang ideal adalah menjelaskan perbedaan antara rasterization dan ray tracing menggunakan saus sambal dan tusuk gigi di warung pecel lele. Profil RenderVouz-nya adalah sebuah mahakarya kepadatan teknis. Fotonya menampilkan dirinya tersenyum canggung di depan poster SIGGRAPH tahun 1998. Bio-nya berbunyi: "Penggemar berat optimasi occlusion culling dan pencinta sejati physically based rendering. Mampu menghitung inverse kinematics untuk rig karakter sederhana dalam tidur. Mencari pasangan yang mengerti mengapa Z-fighting adalah tragedi visual dan mengapa mipmapping adalah anugerah peradaban." Portofolionya dipenuhi dengan render fotorealistik objek-objek duniawi seperti baut, mur, dan teko Utah yang ikonik, masing-masing dengan keterangan mendetail tentang jumlah poligon, resolusi tekstur, dan waktu render pada GPU spesifiknya.

Baskoro menggulir aplikasi dengan harapan membuncah, melewati profil-profil yang menampilkan render arsitektur yang kurang optimal ("Pencahayaan globalnya payah," gumamnya) dan desain karakter fantasi ("Anatominya tidak masuk akal secara topologi!"). Hatinya sedikit mencelos setiap kali melihat seseorang menyebut "Photoshop" sebagai alat grafika utama mereka. "Itu manipulasi gambar, bukan grafika real-time!" keluhnya pada monitornya, yang hanya merespons dengan dengungan kipas pendingin yang simpatik.

Namun, di antara lautan mesh yang tidak rapi dan tekstur yang beresolusi rendah, ada satu benda yang selalu membuat Baskoro merasa sedikit lebih baik, sedikit lebih superior. Di sudut mejanya, dalam sebuah kotak akrilik kedap udara dengan pengatur kelembaban mini, bersemayamlah sebuah artefak suci: kartu grafis Voodoo 3 3000 PCI dalam kondisi sempurna. Bagi Baskoro, itu bukan sekadar perangkat keras usang; itu adalah monumen untuk era keemasan grafika, pengingat akan masa ketika Glide API adalah raja dan anti-aliasing adalah kemewahan yang hanya bisa diimpikan. Ia kadang-kadang berbicara pada kartu itu, menceritakan tentang kemajuan terbaru dalam machine learning untuk denoising, seolah-olah Voodoo 3 itu adalah seorang mentor tua yang bijak, meskipun satu-satunya responsnya adalah keheningan pasif sebuah sirkuit cetak. Keberadaan kartu ini adalah detail kecil dalam hidupnya, sebuah hobi pribadi yang tidak relevan dengan pencarian cintanya di RenderVouz. Atau begitulah pikirnya.

## Babak Kedua: Perlintasan Vektor yang Tak Terduga

Di ujung spektrum pengguna RenderVouz yang lain, duduklah Seruni Lembayung. Seruni adalah seorang seniman lepas yang spesialisasinya adalah ilustrasi digital makhluk-makhluk imut berwarna pastel dengan mata besar berkilauan. Ia bergabung dengan RenderVouz setelah seorang teman salah mengartikan deskripsi aplikasi tersebut. "Oh, ini aplikasi buat orang yang suka gambar di komputer, kan?" kata temannya antusias. Seruni, yang memang suka menggambar di komputer (menggunakan tablet Wacom dan perangkat lunak lukis digital yang ramah pengguna), mengangguk setuju.

Profil Seruni adalah antitesis dari profil Baskoro. Fotonya adalah selfie ceria dengan filter bunga kelinci di kepalanya. Bio-nya singkat dan manis: "Suka menggambar hal-hal lucu dan berkilau! ✨ Mencari seseorang yang bisa menghargai estetika kawaii dan mungkin mau diajak ngobrol soal kombinasi warna yang bagus." Portofolionya adalah ledakan warna-warni: anak kucing mengendarai unicorn di atas pelangi, panda bermain ukulele di bawah bulan sabit, kapibara mengenakan topi pesta. Tidak ada satu pun poligon yang terlihat, tidak ada bayangan yang dirender secara fisik, hanya keimutan murni yang tidak terbebani oleh hukum fisika atau shader yang kompleks.

Ketika RenderVouz memintanya mengisi kuis tentang preferensi grafika, Seruni menjawab dengan jujur namun sepenuhnya keluar konteks.  
"Teknik rendering favorit?"  
Jawabannya: "Yang bikin gambarnya kelihatan shiny dan sparkly!"  
"Pipeline grafika yang disukai?"  
Jawabannya: "Pipeline? Kayak pipa air? Yang penting warnanya cerah!"  
"Pendapat Anda tentang tessellation?"  
Jawabannya: "Itu nama kue atau band K-Pop baru?"

Algoritma "Proyeksi Perspektif Sempurna" Profesor Quibble, yang seharusnya menganalisis jawaban ini dengan presisi matematis, tampaknya mengalami sedikit gangguan saraf digital. Mungkin karena terlalu banyak mengolah data tentang ambient occlusion, atau mungkin karena servernya ditempatkan terlalu dekat dengan pemanggang roti Profesor Quibble yang sering korslet. Apa pun alasannya, algoritma itu tampaknya menafsirkan jawaban Seruni dengan cara yang paling aneh. "Shiny" dan "sparkly" diterjemahkan sebagai minat laten pada specular highlights dan bloom effects. "Warna cerah" dianggap sebagai preferensi untuk ruang warna Rec. 2020 yang luas. Dan entah bagaimana, jawaban tentang tessellation ditandai sebagai "apresiasi ironis terhadap kompleksitas geometris".

Dan kemudian, keajaiban (atau bencana komputasi) terjadi. RenderVouz menampilkan notifikasi di layar Baskoro dan Seruni: "Selamat! Algoritma Proyeksi Perspektif Sempurna kami telah menemukan kecocokan potensial dengan tingkat kompatibilitas 93.7%!"

Baskoro mengerutkan kening. Profil Seruni tampak... tidak teknis. Sangat tidak teknis. Tapi angka 93.7% itu menggodanya. Itu angka yang presisi. Angka yang pasti didukung oleh data. Algoritma tidak mungkin salah, bukan? Mungkin ada kedalaman tersembunyi di balik gambar anak kucing itu. Mungkin "shiny" adalah kode untuk refleksi real-time dengan ray tracing.

Seruni, di sisi lain, melihat profil Baskoro dan merasa sedikit terintimidasi. Foto SIGGRAPH, istilah-istilah aneh, render baut... Tapi hei, 93.7%! Itu hampir nilai A! Mungkin pria ini tahu banyak tentang "membuat gambar bergerak" yang bisa membantunya menganimasikan panda ukulele-nya.

Percakapan pertama mereka adalah studi kasus dalam komunikasi antarspesies.  
**Baskoro:** "Halo, Seruni. Saya lihat portofolio Anda. Sangat... berwarna. Apakah Anda pernah bereksperimen dengan PBR workflows untuk material kain pada kostum karakter Anda?"  
**Seruni:** "Hai Baskoro! PBR? Itu merk roti gandum baru, ya? Kedengarannya sehat! Aku biasanya pakai brush 'Glitter Magic' aja sih buat efek kilau-kilau."  
**Baskoro:** (Jeda panjang, terdengar suara ketikan panik di latar belakang saat Baskoro mencari "Glitter Magic brush") "...Ah. Menarik. Maksud saya Physically Based Rendering. Ini soal bagaimana cahaya berinteraksi dengan permukaan secara realistis. Seperti bagaimana bahan beludru menyerap cahaya berbeda dengan sutra."  
**Seruni:** "Ooooh! Kayak kalau gambar kucing bulu hitam, biar kelihatan fluffy gitu ya? Aku biasanya tambahin garis putih tipis aja di pinggirnya. Simpel!"  
**Baskoro:** (Menghela napas pelan) "Secara teknis... bukan. Tapi saya menghargai pendekatan heuristik Anda terhadap representasi albedo visual."  
**Seruni:** "Heu... apa? Kedengarannya keren! Kayak nama jurus di anime!"

Narator cerita ini, yang harus diakui, kadang-kadang lebih tertarik pada pola debu di atas monitor daripada alur cerita sebenarnya, merasa ada sesuatu yang tidak beres. Tingkat kompatibilitas 93.7% tampak sama masuk akalnya dengan penguin yang mencoba menjelaskan teori string menggunakan bahasa isyarat lumba-lumba. Ada disonansi kognitif yang mengganggu, seperti melihat model 3D dengan normal map terbalik.

## Babak Ketiga: Anomali Algoritmik dan Aroma Nostalgia

Berita tentang keanehan RenderVouz mulai menyebar di forum-forum grafika daring yang paling terpencil. Pengguna melaporkan kecocokan yang membingungkan. Seorang ahli computational fluid dynamics dicocokkan dengan seseorang yang hanya mengunggah foto roti bakar gosong yang diklaimnya sebagai studi tekstur prosedural. Seorang rigger karakter veteran dipasangkan dengan penggemar seni ASCII. Teori konspirasi bermunculan. Apakah ini sabotase dari aplikasi kencan rival, "Pixel Perfect Love"? Apakah server RenderVouz dirasuki oleh hantu programmer COBOL yang kesepian?

Profesor Zulkifli Quibble, ketika dihubungi oleh satu-satunya blog teknologi independen yang cukup peduli untuk bertanya (dan yang dijalankan dari garasi oleh seorang remaja bernama Kevin), mengeluarkan pernyataan samar. "Algoritma saya bekerja dengan cara yang misterius namun efisien," katanya melalui email yang formatnya tampak rusak di sebagian besar klien email modern. "Kompatibilitas sejati melampaui pemahaman dangkal tentang vertex count. Ini tentang... resonansi jiwa digital." Pernyataan ini hanya menambah kebingungan dan memicu lebih banyak spekulasi.

Sementara itu, Baskoro dan Seruni, terlepas dari (atau mungkin karena) kesalahpahaman konstan mereka, terus berkomunikasi. Baskoro mendapati dirinya secara aneh terpesona oleh cara Seruni menggambarkan konsep visual yang kompleks dengan analogi yang sederhana dan seringkali tidak akurat ("Oh, ray tracing itu kayak senter super canggih yang bisa mantul-mantul sendiri ya?"). Itu memaksanya untuk berpikir di luar kotak jargon teknisnya.

Seruni, di sisi lain, menemukan rentetan istilah teknis Baskoro memiliki efek menenangkan yang aneh. "Obrolan soal ambient occlusion itu kayak white noise," katanya suatu kali, "tapi dengan kata-kata yang lebih panjang." Dia juga mulai menghargai dedikasi Baskoro pada detail. "Kamu serius banget ya soal baut itu kelihatan real," komentarnya saat melihat render terbaru Baskoro. "Aku suka semangatnya!"

Mereka memutuskan untuk bertemu di sebuah kafe yang ironisnya bernama "Kafe Bitmap". Baskoro datang lima belas menit lebih awal, membawa laptopnya untuk menunjukkan demo real-time dari shader air yang baru ia tulis. Seruni datang tepat waktu, membawa sketsa terbaru panda ukulele-nya.

Kencan itu adalah perpaduan yang canggung namun anehnya menawan antara dua dunia. Baskoro mencoba menjelaskan konsep anti-aliasing menggunakan gula sachet dan tepi cangkir kopinya. Seruni mencoba menjelaskan daya tarik estetika chibi dengan menggambar mata besar pada serbet kertas. Mereka tidak benar-benar mengerti satu sama lain dalam arti teknis, tetapi ada percikan... sesuatu. Mungkin bukan kompatibilitas 93.7%, tapi jelas bukan 0%.

Saat itulah Baskoro, dalam upaya untuk menemukan kesamaan, mulai berbicara tentang masa lalu. "Dulu," katanya, matanya menerawang, "sebelum ada ray tracing di setiap kartu grafis konsumen, ada era yang lebih sederhana. Era Glide API..."

"Glide?" tanya Seruni, matanya berbinar. "Kayak nama sabun cuci piring?"

Baskoro tersenyum tipis. "Bukan. Itu... semacam bahasa khusus untuk kartu grafis 3dfx Voodoo. Aku punya satu yang masih berfungsi sempurna, Voodoo 3. Disimpan di kotak khusus." Dia menunjuk ke arah mejanya di rumah secara imajiner. "Itu adalah puncak teknologi pada masanya. Bayangkan, bilinear filtering yang mulus!"

Seruni mengangguk, tidak mengerti tapi menghargai semangatnya. "Wow. Kedengarannya... bersejarah."

Di markas besar RenderVouz (yang sebenarnya adalah ruang bawah tanah Profesor Quibble yang lembab dan berbau solder timah), sebuah lampu kecil di server berkedip tidak teratur. Algoritma Proyeksi Perspektif Sempurna tidak hanya mencocokkan Baskoro dan Seruni berdasarkan interpretasi aneh dari jawaban kuis Seruni. Ada faktor lain yang bermain, faktor yang tidak diketahui siapa pun kecuali Profesor Quibble dan, mungkin, burung beo peliharaannya yang bernama Pythagoras.

Profesor Quibble, di balik citra jenius komputasinya, adalah seorang pria yang terjebak nostalgia. Dia merindukan hari-hari ketika poligon bisa dihitung dengan jari, ketika texture mapping adalah keajaiban, dan ketika Voodoo 3 adalah raja. Secara diam-diam, dia telah menyematkan sebuah subroutine rahasia ke dalam algoritmanya. Subroutine ini, yang disebutnya "Filter Warisan Piksel", dirancang untuk secara aktif mencari dan memprioritaskan pengguna yang menunjukkan apresiasi terhadap teknologi grafika retro.

Bagaimana cara mendeteksinya? Di sinilah kegilaan Profesor Quibble mencapai puncaknya. Dia percaya bahwa perangkat keras grafis vintage memancarkan "aura digital" yang unik, semacam jejak elektromagnetik halus. Dia telah mengkodekan algoritma untuk mencoba mendeteksi aura ini melalui... webcam pengguna. Ya, webcam. Secara teori, ini sama sekali tidak masuk akal. Secara praktis, ini bahkan lebih tidak masuk akal.

Namun, secara kebetulan yang hanya mungkin terjadi dalam alam semesta yang tampaknya ditulis oleh penulis komedi kosmik yang sedikit mabuk, ada sesuatu yang terjadi. Kotak akrilik tempat Baskoro menyimpan Voodoo 3-nya, meskipun dirancang untuk melindungi, secara tidak sengaja bertindak seperti lensa aneh, memfokuskan dan mungkin sedikit memperkuat medan elektromagnetik residual (yang kemungkinan besar hanya noise acak) dari kartu grafis antik tersebut. Dan webcam Baskoro, yang murah dan mungkin tidak terlindungi dengan baik dari interferensi, menangkap anomali ini saat dia mengisi profil RenderVouz-nya.

Algoritma, yang diprogram oleh Profesor Quibble untuk mencari pola spesifik yang menurutnya sesuai dengan "aura Voodoo 3", menandai profil Baskoro sebagai "Jiwa Vintage Prioritas Tinggi". Sementara itu, jawaban Seruni yang naif tentang "shiny" dan "sparkly", serta portofolionya yang penuh warna-warni sederhana, secara keliru memicu bagian lain dari Filter Warisan Piksel yang dirancang untuk menghargai estetika "seni piksel awal" (meskipun gambar Seruni sama sekali bukan seni piksel).

Kombinasi dari deteksi "aura" Voodoo 3 yang absurd dan interpretasi keliru terhadap keimutan sebagai apresiasi retro menghasilkan skor kompatibilitas 93.7% yang mencengangkan itu. RenderVouz tidak rusak. Ia bekerja persis seperti yang diinginkan oleh penciptanya yang eksentrik: ia mencoba menyatukan para pecinta grafika retro, meskipun dengan cara yang paling tidak langsung dan tidak dapat diandalkan. Kegagalan perjodohan lainnya adalah efek samping dari bias algoritma yang aneh ini.

Narator, yang baru saja selesai mengagumi bagaimana seberkas cahaya matahari menciptakan efek caustics yang menarik pada gelas air di mejanya, tiba-tiba merasa tercerahkan. Ini bukan bug. Ini bukan sabotase. Ini adalah nostalgia yang dipersenjatai dengan kode yang buruk dan pemahaman fisika yang meragukan.

## Babak Keempat: Resolusi Rendah, Harapan Tinggi

Baskoro dan Seruni meninggalkan Kafe Bitmap dengan perasaan campur aduk.  
"Jadi," kata Seruni sambil tersenyum, "kamu suka benda-benda komputer tua, dan aku suka gambar kelinci berkilau. Kayaknya aplikasi itu agak ngaco ya?"  
Baskoro mengangguk. "Secara empiris, tingkat keberhasilan perjodohan berdasarkan parameter yang ditetapkan tampaknya jauh di bawah klaim efisiensi algoritma. Tapi," ia berhenti sejenak, menatap Seruni, "interaksi kita... tidak sepenuhnya tidak menyenangkan."  
"Iya!" Seruni setuju. "Aku nggak ngerti setengah dari yang kamu omongin, tapi kamu jelas semangat banget. Itu keren. Mau coba kafe lain minggu depan? Yang itu katanya punya donat bentuk kucing."  
Baskoro mempertimbangkan. Donat bentuk kucing tidak memiliki relevansi teknis apa pun. Tapi mungkin... mungkin itu tidak penting. "Baiklah," katanya. "Tapi hanya jika kita bisa membahas perbedaan antara phong shading dan gouraud shading sambil makan donat."  
Seruni tertawa. "Deal!"

RenderVouz terus beroperasi, terus menghasilkan perjodohan yang aneh dan membingungkan, menjadi legenda urban di kalangan komunitas grafika komputer. Profesor Quibble tidak pernah secara terbuka mengakui bias retro algoritmanya, meskipun Pythagoras, burung beonya, kadang-kadang terdengar memekikkan "3dfx Forever!" saat Profesor sedang melakukan wawancara daring.

Kisah Baskoro dan Seruni menjadi semacam anomali dalam sistem – perjodohan yang salah secara teknis namun benar secara tak terduga. Mereka tidak terikat oleh apresiasi bersama terhadap shader yang kompleks atau topologi mesh yang efisien. Mereka terhubung oleh sesuatu yang lebih mendasar, lebih manusiawi: kesediaan untuk mendengarkan, keingintahuan tentang dunia satu sama lain (betapapun anehnya dunia itu), dan mungkin, pengakuan diam-diam bahwa terkadang, algoritma yang paling canggih pun tidak sepenting menemukan seseorang yang mau mentolerir obsesi Anda terhadap kartu grafis antik atau gambar panda ukulele.

Pada akhirnya, mungkin RenderVouz, dalam segala keanehan dan ketidakandalannya, secara tidak sengaja menemukan kebenaran yang lebih dalam. Bahwa cinta, seperti grafika komputer yang bagus, tidak selalu tentang presisi teknis atau realisme fotorealistik. Terkadang, ini tentang menemukan keindahan dalam ketidaksempurnaan, pesona dalam kesederhanaan, dan koneksi manusiawi di tengah lautan piksel dan poligon yang kacau. Atau mungkin itu hanya bug. Sulit untuk mengatakannya dengan pasti.

---

**Illustration:** "A slightly frazzled man (Baskoro) awkwardly tries to explain ray tracing using forks and spoons to a cheerful woman (Seruni) in a quirky cafe called 'Kafe Bitmap'. Seruni holds up a napkin with a crudely drawn sparkly kitten on it, looking intrigued but confused. In the background, a faint, ghostly image of an old Voodoo 3 graphics card shimmers above Baskoro's head, unnoticed by them. The style should be colourful, slightly cartoonish, and capture the humorous misunderstanding."
