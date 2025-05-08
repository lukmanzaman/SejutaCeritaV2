# Kode Sumber Keberuntungan Kecil

## Laboratorium Kekacauan Terstruktur (Semacam)

Doktor Purnomo Kliwontoro, seorang pria yang janggutnya tampak memiliki rencana sendiri yang seringkali bertentangan dengan arah gravitasi, memandang ciptaan terbarunya dengan sorot mata yang biasanya hanya ditemukan pada nabi-nabi gila atau orang yang baru saja menemukan kaus kaki yang hilang selama enam bulan. Di hadapannya, di atas meja kerja yang lebih mirip medan perang pasca-pertempuran antara suku alat tulis dan gerombolan kabel liar, terhampar sebuah laptop yang layarnya menampilkan baris-baris kode berwarna-warni yang membingungkan. Di samping laptop, tergeletak arena pertempuran sesungguhnya: sebuah set permainan bekel tradisional, lengkap dengan bola karet oranye pudar dan sepuluh biji kuningan yang berkilauan samar di bawah lampu neon laboratorium yang berkedip-kedip seirama dengan detak jantung Renggo yang tidak menentu.

Renggo, asisten Doktor Kliwontoro yang dibayar (secara teori) untuk membantu dan (dalam praktiknya) untuk mencegah kebakaran skala besar, berdiri di ambang pintu, memegang nampan berisi dua cangkir minuman yang lebih mirip lumpur vulkanik daripada kopi. "Dok," katanya hati-hati, nadanya datar seperti papan setrika yang sudah menyerah pada hidup. "Sudah jam… yah, sudah jam lagi. Minum?"

Purnomo tidak menoleh. Matanya terpaku pada layar, jemarinya menari liar di atas keyboard. "Sebentar, Renggo! Sebentar! Aku hampir… hampir berhasil mengoptimalkan algoritma pantulan-prediktif untuk kondisi kelembaban di atas 78 persen dengan variabel angin silang imajiner! Ini revolusioner!"

Renggo menghela napas, suara yang sudah sangat ia latih hingga nyaris tak terdengar. "Revolusioner untuk apa, Dok? Ini bekel. Permainan yang dimainkan anak-anak dengan satu bola dan segenggam biji. Anda sudah menghabiskan tiga bulan dan dana penelitian yang cukup untuk membeli pulau kecil tropis."

"Ah, Renggo, kau tidak mengerti!" Purnomo akhirnya berbalik, senyumnya begitu lebar hingga mengancam integritas struktural wajahnya. "Ini bukan sekadar bekel! Ini adalah studi kasus! Sebuah microcosm dari interaksi kompleks antara fisika probabilistik, kinetika impulsif, dan… dan seni kuno mengambil benda-benda kecil dari lantai selagi bola melayang di udara!" Ia menunjuk layar dengan bangga. "Perkenalkan: BekelScript!"

Di layar terpampang logo yang tampak seperti bola bekel yang meledak menjadi sintaks kode:
    
    
          FUNCTION MainGame(Player P) {
      DEFINE Ball BouncingThingy;
      DEFINE Seeds[10] ShinyDistractions;
      INITIATE Throw(BouncingThingy, Vector(0, 9.8, P.OptimismLevel));
    
      WHILE (BouncingThingy.Altitude > P.PanicThreshold) {
        IF (BouncingThingy.ApexReached) {
          ATTEMPT Grab(ShinyDistractions, P.Dexterity * RandomFactor(0.1, 1.9));
          IF (Grab.Success == FALSE && P.BlameExternalFactors == TRUE) {
            LOG Error("Gravitasi hari ini tidak kooperatif.");
          }
        }
        WAIT (BouncingThingy.TrajectoryPrediction);
      }
      RETURN Score(P.CollectedShinyDistractions - P.AccidentalSelfHits);
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Bekel

IGNORE_WHEN_COPYING_END

Renggo mengerjap. "Dok, itu… terlihat rumit untuk sesuatu yang biasanya selesai dengan 'Yah, kamu kalah'."

"Justru itu intinya!" seru Purnomo. "Kita membawa presisi digital ke ranah analog yang kacau! Bayangkan kemungkinan tak terbatas! Turnamen bekel global berbasis cloud! Analisis performa pemain secara real-time! DLC biji bekel edisi terbatas dengan tekstur haptik!"

Renggo hanya meletakkan nampan di satu-satunya area meja yang relatif bebas dari komponen elektronik misterius dan serpihan biskuit. Di sudut meja, di antara tumpukan jurnal ilmiah tentang aerodinamika serangga dan buku panduan perbaikan pemanggang roti tahun 1970-an, tergeletak sebuah biji bekel yang aneh. Bentuknya tidak seperti biji kuningan biasa; lebih pipih, berwarna hijau lumut kusam, dan memiliki lekukan ganjil di satu sisinya. Purnomo sering terlihat memainkannya tanpa sadar saat berpikir keras. Renggo pernah bertanya tentang itu, tapi Purnomo hanya bergumam sesuatu tentang "resonansi tak terduga" dan "prototipe awal untuk pelacak remah roti". Renggo memutuskan untuk tidak bertanya lagi.

## Debugging dan Delusi Digital

Pengembangan BekelScript, seperti yang bisa diduga, tidak berjalan mulus. Fase debugging lebih mirip sesi eksorsisme digital. Suatu hari, perintah Throw(BouncingThingy) malah membuat bola karet itu menembus lantai laboratorium dan baru ditemukan tiga hari kemudian di ruang penyimpanan arsip pajak kota di lantai bawah, terselip di antara formulir PPh Pasal 21 tahun 1998.

Di lain waktu, loop ATTEMPT Grab(ShinyDistractions) berjalan liar, menyebabkan lengan robotik yang diprogram untuk simulasi malah meraup semua benda kecil di sekitarnya—termasuk kacamata Purnomo, kunci mobil Renggo, dan hamster peliharaan laboratorium bernama Schrodinger (yang secara ironis, keberadaannya setelah insiden itu menjadi sangat tidak pasti).

"Saya pikir ada masalah di pointer arithmetic-nya, Dok," ujar Renggo datar, sambil mencoba membujuk lengan robotik untuk melepaskan stapler kesayangannya.

"Nonsens, Renggo!" bantah Purnomo, mengintip dari balik monitor cadangan yang layarnya retak. "Itu bukan bug, itu fitur emergensi! Lengan itu hanya… proaktif dalam mengumpulkan aset! Mungkin kita bisa menambahkan modul InventoryManagement ke BekelScript."

Renggo memijat pelipisnya. "Dok, hamster itu aset emosional, bukan aset fisik yang bisa di-COMMIT ke repositori."

Purnomo melambaikan tangannya. "Detail teknis! Yang penting, kompilernya sekarang berjalan 5% lebih cepat setelah saya ganti semua komentar dengan lirik lagu dangdut koplo!"

Kompiler BekelScript memang unik. Selain pesan error standar seperti Syntax Error: Missing Semicolon After ExistentialDread() atau Warning: Variable 'Hope' May Be Uninitialized, ia juga terkadang mengeluarkan pesan yang lebih personal: Critital Error: Compiler Needs Caffeine And Possibly A Hug. Please Provide Immediately.

Di tengah kekacauan ini, munculah Madam Zoya Paprika. Seorang wanita dengan selera busana yang tampaknya terinspirasi oleh burung cendrawasih yang mengalami krisis paruh baya dan kecerdasan yang tajam seperti pecahan kaca dalam roti lapis. Madam Paprika adalah rival bebuyutan Purnomo di kancah penemuan-penemuan absurd yang tidak dibutuhkan siapa pun. Kantor pusat Paprika Industries, sebuah bangunan berbentuk paprika raksasa yang secara misterius selalu tampak sedikit miring, berdiri angkuh di seberang jalan dari laboratorium Purnomo yang sederhana.

Berita tentang BekelScript sampai ke telinga Madam Paprika (kemungkinan melalui jaringan mata-mata merpati posnya yang terkenal efisien). Ia segera mencemooh ide itu di konferensi pers dadakan. "Bahasa pemrograman untuk bekel?" ejeknya, tawanya menggema seperti kaleng biskuit kosong yang ditendang menuruni tangga. "Purnomo Kliwontoro akhirnya benar-benar kehilangan akal sehatnya! Apa selanjutnya? Algoritma kuantum untuk melipat cucian? Hahahaha!"

Namun, di balik layar, matanya berkilat penuh perhitungan. Absurd? Ya. Tidak berguna? Mungkin. Tapi jika Purnomo yang membuatnya, pasti ada potensi… potensi untuk dicuri dan dikemas ulang dengan merek Paprika yang lebih mengkilap. Ia segera menugaskan Boris "Jendela Bersih" Bobinsky, mata-mata paling tidak kompeten di Paprika Industries (yang keahlian utamanya memang membersihkan jendela, sebuah kamuflase yang ironisnya sangat efektif), untuk menyusup ke laboratorium Purnomo.

## Demo Day Doom

Seminggu sebelum Pameran Teknologi Tahunan Kota Antah Berantah (PTTAB), kepanikan mulai merayap masuk ke laboratorium Purnomo, menyelinap di antara tumpukan kabel dan harapan yang menipis. Purnomo berhasil meyakinkan (atau lebih tepatnya, membingungkan hingga menyerah) seorang calon investor, Tuan Hartawan Gembul, untuk datang melihat demo BekelScript. Tuan Gembul adalah seorang pria yang kekayaannya hanya dilampaui oleh lingkar pinggangnya dan ketidakpahamannya pada teknologi di luar mesin pembuat wafel otomatisnya.

"Jadi, Doktor," Tuan Gembul memulai, matanya menyipit curiga pada bola bekel yang terhubung ke serangkaian elektroda. "Anda bilang program ini… bisa memprediksi… lemparan bola?"

"Lebih dari itu, Tuan Gembul!" seru Purnomo, keringat membasahi kerah kemejanya yang sudah meragukan kebersihannya. "BekelScript tidak hanya memprediksi, ia mengendalikan! Ia mengoptimalkan! Ia membawa permainan kuno ini ke era digital dengan presisi nanoteknologi!"

Renggo, yang berdiri di dekat tombol darurat pemutus daya (yang dipasangnya diam-diam minggu lalu), hanya bisa berdoa dalam hati.

Purnomo mengetikkan perintah EXECUTE UltimateBekelPerformance().

Apa yang terjadi selanjutnya sulit digambarkan dengan kata-kata, tetapi melibatkan:

  1. Bola bekel yang tiba-tiba memantul dengan kecepatan supersonik, memecahkan tiga tabung reaksi berisi cairan hijau berbau seperti kaus kaki basah dan harapan pupus.

  2. Biji-biji bekel yang melayang di udara dan secara spontan mengatur diri membentuk tulisan "KESALAHAN SISTEM: COBA LAGI NANTI (MUNGKIN TIDAK)".

  3. Lengan robotik simulasi yang, alih-alih mengambil biji, malah mulai melakukan gerakan tarian salsa yang aneh sambil menyemprotkan busa pemadam api ke arah Tuan Gembul.

  4. Sebuah suara sintesis wanita dari speaker laptop yang mengumumkan dengan nada ceria, "Selamat! Anda telah membuka pencapaian rahasia: Kekacauan Tingkat Omega! Sebagai hadiah, kami akan memesankan 50 kilogram Jell-O rasa durian ke alamat Anda."




Tuan Gembul tidak menunggu Jell-O datang. Ia melesat keluar laboratorium secepat yang dimungkinkan oleh fisiknya yang substansial, meninggalkan jejak kebingungan dan aroma samar wafel.

Purnomo menatap reruntuhan demo dengan tatapan kosong. "Hmm," gumamnya. "Sepertinya ada sedikit buffer overflow di modul manajemen Jell-O."

Renggo tidak berkata apa-apa. Ia hanya berjalan ke sudut ruangan dan mulai memperbarui curriculum vitae-nya di ponsel.

Sementara itu, Boris "Jendela Bersih" Bobinsky, yang sedang berpura-pura mengelap jendela dari luar (padahal tidak ada jendelanya di sisi dinding itu), berhasil merekam sebagian kekacauan dengan kamera tersembunyi di spons pembersihnya sebelum melarikan diri, hanya untuk tersandung kabel dan secara tidak sengaja mengirim rekaman itu ke saluran televisi belanja lokal alih-alih ke Madam Paprika.

## Penemuan Tak Terduga di Antara Puing-Puing

Malam itu, laboratorium terasa sunyi. Hanya suara dengungan rendah dari server BekelScript yang sedang merajuk dan isakan sesekali dari Purnomo yang sedang mencoba menjelaskan kepada layanan pelanggan Jell-O bahwa pesanan 50 kilogram itu adalah "kesalahan komputasi probabilistik". Renggo, dengan semangat yang terkuras habis, mulai membersihkan kekacauan.

Saat ia memunguti pecahan tabung reaksi dan biji-biji bekel yang tersebar, tangannya tak sengaja menyenggol biji bekel hijau lumut yang aneh itu. Biji itu menggelinding, membentur keyboard laptop yang masih menyala, dan menekan kombinasi tombol acak (Ctrl \+ Alt \+ Shift \+ Tombol Gambar Ikan Teri Asin).

Layar laptop berkedip. Kode BekelScript yang kacau menghilang, digantikan oleh satu baris teks sederhana: Memproses Permintaan Kustom: Roti Lapis Daging Asap Ekstra Keju Tanpa Acar Dengan Saus Mustard Dijon Organik. Beberapa detik kemudian, terdengar bunyi 'ping' lembut dari ponsel Renggo. Sebuah notifikasi dari aplikasi pesan antar makanan: "Pesanan Anda dari 'Warung Roti Lapis Pak Kumis' sedang disiapkan. Estimasi tiba: 12 menit."

Renggo terdiam. Ia menatap biji hijau itu, lalu ke layar, lalu ke ponselnya. Ia memeriksa riwayat pesanan. Tidak ada. Ia memeriksa dompetnya. Uangnya masih utuh.

Purnomo, yang baru saja menyerah berdebat dengan operator Jell-O, mendekat. "Ada apa, Renggo? Apa komputernya memesan lebih banyak Jell-O?"

Renggo menunjuk layar dengan jari gemetar. "Dok… saya pikir… saya pikir BekelScript baru saja memesankan saya makan malam."

Purnomo mengernyit, membaca teks di layar. Matanya melebar perlahan. Keheningan menyelimuti ruangan, hanya dipecah oleh bunyi perut Purnomo yang keroncongan. Lalu, wajahnya bersinar seperti lampu sorot stadion.

"Renggo!" pekiknya, mengguncang bahu asistennya. "Kau jenius! Ini dia! Ini fungsi sebenarnya!"

"Fungsi apa, Dok?" tanya Renggo bingung. "Memesan roti lapis?"

"Bukan sekadar memesan roti lapis!" Purnomo berjalan mondar-mandir dengan antusiasme baru. "Ini adalah… Antarmuka Gastronomi Situasional Berbasis Bekel! Sebuah sistem revolusioner yang menerjemahkan nuansa kinetik permainan bekel menjadi pesanan kuliner yang sangat spesifik! Lemparan bola menentukan jenis roti, jumlah biji yang diambil menentukan topping, sudut pantulan terakhir memilih sausnya! Ini bukan tentang permainan, Renggo! Ini tentang efisiensi pemesanan makanan yang dipersonalisasi!"

Renggo menatap biji hijau di tangannya. "Jadi… biji ini?"

"Ah, itu!" Purnomo mengambil biji itu. "Ini adalah Resonator Frekuensi Kuliner! Prototipe! Kebetulan sekali frekuensi alaminya cocok dengan sistem pemesanan nirkabel Pak Kumis! Aku tahu benda ini berguna untuk sesuatu selain melacak remah roti!"

Renggo merasa pusing. Apakah Doktor baru saja secara brilian mengubah kegagalan total menjadi kesuksesan yang absurd? Atau apakah ia hanya sangat, sangat lapar? Narator cerita ini cenderung berpikir yang kedua, tetapi siapa yang bisa yakin di tengah laboratorium yang dijalankan oleh logika yang bengkok? Yang jelas, prospek roti lapis gratis membuat Renggo memutuskan untuk menunda pengunduran dirinya. Setidaknya sampai makan malam tiba.

## Pertarungan Absurd di PTTAB

Pameran Teknologi Tahunan Kota Antah Berantah (PTTAB) dibuka dengan kemeriahan yang biasa: pidato membosankan dari walikota, robot penari yang korsleting, dan antrean panjang untuk mendapatkan balon gratis berbentuk molekul kafein. Stan Doktor Kliwontoro, yang kini dihiasi poster bertuliskan "BekelScript: Merevolusi Cara Anda Memesan Roti Lapis!", menarik perhatian yang membingungkan.

Purnomo, dengan semangat baru, mendemonstrasikan "Antarmuka Gastronomi Situasional"-nya. Ia melempar bola bekel dengan gaya dramatis, mengambil tiga biji kuningan, dan membiarkan bola memantul dua kali sebelum menangkapnya. Di layar besar, kode BekelScript yang dimodifikasi berjalan:
    
    
          // Fungsi Pemesanan Roti Lapis V 1.0 (Beta - Jangan Dimakan Mentah)
    IF (Ball.ThrowStyle == "DramaticFlair") {
      Order.BreadType = "Gandum Utuh Organik";
    }
    IF (Seeds.Collected == 3) {
      Order.AddTopping("Keju Swiss", "Selada Romaine", "Tomat Ceri");
    }
    IF (Ball.Bounces == 2 && Catch.Cleanliness > 0.8) {
      Order.Sauce = "Mayones Rendah Lemak Dengan Bisikan Bawang Putih";
    }
    SEND Order("Warung Roti Lapis Pak Kumis", Order);
    LOG Success("Semoga Anda menikmati hidangan berbasis algoritma Anda!");
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Bekel

IGNORE_WHEN_COPYING_END

Beberapa orang tampak tertarik, kebanyakan hanya bingung. Seorang wanita bertanya apakah bisa digunakan untuk memesan tiket bioskop. Purnomo menjawab, "Tentu saja! Selama bioskopnya menyajikan roti lapis sebagai camilan!"

Tiba-tiba, kerumunan terbelah. Madam Zoya Paprika melangkah maju, diikuti oleh dua pengawal berjas mengkilap dan sebuah robot setinggi pinggang yang tampak seperti persilangan antara mesin pembuat kopi dan kepiting logam.

"Purnomo!" seru Madam Paprika, senyumnya sinis. "Jadi, setelah gagal total membuat program bekel, kau beralih ke memesan makanan? Sungguh… menyedihkan!"

Purnomo menegakkan badan. "Zoya! Kau datang untuk mengakui kejeniusan Antarmuka Gastronomi Situasional?"

"Aku datang untuk menunjukkan kepadamu bagaimana teknologi bekel yang sebenarnya bekerja!" Madam Paprika menepuk robot kepitingnya. "Perkenalkan: BekelBot 3000! Diprogram dengan algoritma superior yang kuperoleh dari… sumber terpercaya. Robot ini akan mendominasi turnamen bekel manapun!" Rupanya, Boris hanya berhasil mengirim rekaman sebelum penemuan fungsi roti lapis.

Madam Paprika menyalakan BekelBot 3000. Robot itu mulai bermain bekel di meja demonya sendiri dengan kecepatan dan presisi yang mengerikan. Namun, ada yang aneh. Setiap kali robot itu menyelesaikan satu putaran, sebuah printer kecil di punggungnya mengeluarkan struk.

Renggo menyipitkan mata membaca salah satu struk yang terbang. "Struk… pesanan 50 kotak permen karet rasa ikan teri?"

Ternyata, Boris tidak hanya salah mengirim rekaman, tetapi juga salah menyalin kode. Fragmen kode BekelScript yang ia curi, yang berisi sisa-sisa logika pemesanan Purnomo yang belum sempurna dan beberapa variabel acak bernama FishyBusiness, telah diinterpretasikan oleh para insinyur Paprika Industries sebagai bagian dari algoritma permainan. Hasilnya, BekelBot 3000 tidak hanya bermain bekel dengan sempurna, tetapi juga secara kompulsif memesan permen karet rasa ikan teri dalam jumlah besar setiap kali berhasil mengambil biji.

Kedua sistem—BekelScript Purnomo yang mencoba memesan roti lapis dan BekelBot 3000 yang terobsesi dengan permen karet ikan teri—mulai saling mengganggu. Frekuensi nirkabel mereka bertabrakan. Layar Purnomo mulai menampilkan pesanan aneh: "Roti Lapis Gandum Utuh isi Permen Karet Ikan Teri dengan Saus Mustard". Printer BekelBot mulai mencetak resep roti lapis yang rumit. Bola-bola bekel di kedua stan mulai memantul tak menentu. Biji-biji bekel beterbangan seperti pecahan peluru kuningan.

Puncaknya adalah ketika BekelScript Purnomo, dalam upaya terakhir memesan roti lapis pamungkas, secara tidak sengaja merutekan pesanan seumur hidup permen karet rasa ikan teri ke akun pribadi Madam Paprika, lengkap dengan tagihan otomatis.

Wajah Madam Paprika memucat saat notifikasi tagihan muncul di jam tangan pintarnya. Dengan teriakan frustrasi yang melengking, ia memerintahkan pengawalnya untuk menarik BekelBot 3000 dan mundur teratur dari PTTAB, meninggalkan Purnomo di tengah hujan biji bekel dan kebingungan massal.

"Kemenangan!" seru Purnomo, mengangkat tinjunya ke udara, meskipun pesan di layarnya kini menampilkan: "Pesanan Gagal: Warung Pak Kumis kehabisan roti. Kami mengirimkan satu buah zaitun sebagai gantinya."

Renggo menghela napas panjang, mengambil zaitun tunggal dari nampan pengiriman yang baru saja tiba secara misterius. Setidaknya ini lebih baik daripada Jell-O durian. Ia melirik biji bekel hijau lumut yang kini tergeletak tenang di meja. Mungkin benda itu memang punya semacam keberuntungan kecil, dalam artian yang sangat, sangat aneh.

Di sudut lain kota, sebuah truk besar bertuliskan "Pabrik Permen Karet Cap Jangkar" sedang berjuang mencari alamat Paprika Industries. Sopirnya bergumam, "Seumur hidup rasa ikan teri? Siapa sih yang pesan beginian?"

---

**Illustration:** "A chaotic tech expo booth. In the center, a flustered, wild-haired scientist (Dr. Purnomo) gestures wildly at a laptop displaying bizarre code (Order.AddTopping('Anchovy Gum');). A small orange rubber ball bounces erratically, hitting a nearby chrome crab-like robot (BekelBot 3000) which is spewing out long paper receipts. Brass game pieces (bekel seeds) fly through the air. A bewildered assistant (Renggo) holds a single olive on a plate, looking defeated. In the background, a glamorous rival businesswoman (Madam Paprika) storms off angrily, looking at a massive bill on her smartwatch. The style is colorful, slightly exaggerated, and comically absurd."
