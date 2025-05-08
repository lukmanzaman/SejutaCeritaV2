# Operasi Akar Kuadrat Kusut

## Prolog: Ambisi Berakar Rambut

Di sudut kota yang lebih dikenal karena bau comberan daripada inovasi teknologinya, berdirilah Gedung Gelombang Nada. Dulunya surga bagi para pencinta kaset pita usang, kini ia menjadi markas besar—atau lebih tepatnya, markas satu-satunya—dari Follicle Futures Inc. Perusahaan rintisan ini memiliki misi yang begitu ambisius hingga terasa seperti lelucon kosmik yang salah alamat: menumbuhkan rambut menggunakan bahasa pemrograman.

Di balik gagasan gila ini adalah duet maut yang harmoninya lebih mirip garpu tala yang dijatuhkan ke dalam mesin cuci. Pertama, Raditya "Curly" Bramantyo, seorang programmer jenius yang rambutnya sendiri tampak seperti medan pertempuran antara sisir dan gravitasi. Raditya percaya bahwa segala sesuatu di alam semesta, termasuk folikel rambut yang paling bandel sekalipun, dapat direduksi menjadi serangkaian algoritma elegan dan perintah if-then-else. Dialah pencipta Follicle++, bahasa pemrograman yang konon mampu membujuk sel-sel kulit kepala untuk melakukan tugas mulianya.

Kedua, Agnes Merpati, sang CEO. Agnes adalah mantan penata rambut yang banting setir ke dunia teknologi setelah menonton terlalu banyak TED Talk motivasi dan salah mengartikan sebagian besar jargonnya. Visinya besar, pemahamannya tentang kode mendekati nol, tapi antusiasmenya menular seperti wabah bersin di ruang rapat ber-AC. Baginya, Follicle++ bukan sekadar kode, melainkan "sinergi disruptif berbasis solusi untuk optimalisasi aset kapilaritas". Raditya hanya bisa mengangguk pasrah setiap kali Agnes mengeluarkan kalimat seperti itu.

Hari ini adalah hari besar. Hari di mana Follicle++ akan diuji coba pada subjek manusia pertama: Pak Suryono. Seorang akuntan paruh baya yang garis rambutnya telah mundur lebih jauh dari batas kesabarannya, Pak Suryono adalah perwujudan keputusasaan yang rela mencoba apa saja, termasuk menyerahkan nasib kulit kepalanya pada serangkaian baris kode yang ditulis oleh pria yang gaya rambutnya sendiri merupakan argumen kuat menentang keberhasilan program tersebut.

"Oke, Radit!" seru Agnes, mondar-mandir di laboratorium darurat Follicle Futures (yang sebenarnya adalah dapur bekas pantry Gedung Gelombang Nada, lengkap dengan bau samar mi instan kemarin sore). "Pastikan semua parameter KPI sudah dialign dengan stakeholder value proposition kita! Kita harus deliver result yang impactful!"

Raditya menghela napas, jemarinya menari di atas keyboard laptop bututnya. Layar menampilkan baris-baris kode Follicle++ yang tampak seperti campuran resep kue yang rumit dan mantra kuno.
    
    
          // Follicle++ v0.1 Alpha - "Harapan Bersemi" Build
    #include <scalp_interface.h>
    #include <growth_protocols.h>
    #include <random_carpet_patterns.h> //TODO: Ganti nanti kalau sempat
    
    using namespace FollicleFutures;
    
    int main(int argc, char* argv[]) {
        ScalpInterface scalp = connect_subject("Suryono_01");
        if (!scalp.is_viable()) {
            log_error("Target permukaan menyerupai bola biliar. Membatalkan.");
            return -1; // Kegagalan total
        }
    
        FollicleStimulator stimulator(scalp);
        stimulator.set_growth_vector(Vector3(0, 1, 0)); // Arah tumbuh: ke atas (semoga)
        stimulator.set_target_density(Density::MODERATE_PLUS);
        stimulator.set_texture(Texture::WAVY_YET_MANAGEABLE);
    
        // Menggunakan algoritma pola acak dari perpustakaan karpet. Tampaknya efisien.
        stimulator.apply_growth_pattern(RandomCarpetPattern::PERSIAN_SUBTLE);
    
        // Inisiasi protokol pertumbuhan primer
        bool success = stimulator.initiate_primary_growth(Intensity::GENTLE_PERSUASION);
    
        if (success) {
            log_info("Proses stimulasi folikel dimulai. Harap tunggu 9-12 bulan kerja.");
            // Sebenarnya butuh beberapa detik saja, tapi biar kelihatan canggih.
        } else {
            log_warning("Stimulasi gagal merespon. Mungkin subjek terlalu skeptis?");
        }
    
        // Jangan lupa conditioner!
        // conditioner.apply(intensity: MAXIMUM); // Komentar dulu, masih buggy banget
    
        return success ? 0 : 1; // 0 = Sukses (secara teori)
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).C++

IGNORE_WHEN_COPYING_END

"Semua siap, Bu Agnes," gumam Raditya, mengabaikan referensi pada random_carpet_patterns.h yang tampak mencurigakan. "Aku hanya perlu menekan 'Run', dan... yah, kita lihat saja."

Pak Suryono, yang duduk di kursi plastik dengan helm aneh penuh kabel terpasang di kepalanya (prototipe antarmuka kulit kepala yang dirakit Raditya dari saringan teh dan kabel USB bekas), menelan ludah. "Apakah ini akan sakit, Mas Radit?"

"Secara teori, tidak," jawab Raditya, ragu. "Follicle++ bekerja pada level nano-bio-algoritmik. Anda mungkin hanya akan merasakan sensasi geli halus, seperti seratus semut kecil menari-nari di kulit kepala Anda sambil menyanyikan lagu kebangsaan secara mundur."

Agnes menepuk pundak Pak Suryono. "Anggap saja ini user experience enhancement, Pak! Sebentar lagi Bapak akan punya rambut seindah... yah, seindah orang yang punya rambut!"

Dengan jari gemetar, Raditya menekan tombol Enter. Komputer berdengung. Lampu-lampu kecil di helm Pak Suryono berkedip-kedip dalam pola yang tampaknya acak. Keheningan mencekam menyelimuti ruangan, hanya dipecah oleh suara perut Raditya yang keroncongan dan gumaman Agnes tentang "potensi monetisasi per helai rambut".

## Komplikasi Kapilaritas Kode

Beberapa menit berlalu dalam keheningan yang menegangkan. Tidak ada tanda-tanda pertumbuhan rambut spektakuler. Pak Suryono masih tampak sama botaknya, hanya saja sekarang ekspresinya lebih cemas.

"Ada sesuatu?" tanya Agnes, nadanya mulai kehilangan lapisan optimisme palsunya.

Raditya menatap layar log komputernya. "Hmm... aneh. Ada output, tapi bukan di koordinat yang diharapkan."

"Maksudnya?" tanya Pak Suryono, mencoba melihat kepalanya sendiri di pantulan jendela yang kotor.

"Log bilang ada aktivitas pertumbuhan signifikan," kata Raditya, mengerutkan kening. "vector_location: dorsal_metacarpal_zone_3... Itu..." Matanya melebar. "Pak Suryono, coba lihat punggung tangan kanan Anda!"

Dengan ragu, Pak Suryono mengangkat tangan kanannya. Di sana, di area antara jari telunjuk dan jari tengah, segumpal rambut keriting berwarna cokelat gelap mulai tumbuh dengan kecepatan yang mengkhawatirkan. Rambut itu lebat, sehat, dan jelas-jelas salah tempat.

"Astaga!" pekik Agnes. "Itu... itu bukan target pasar kita!"

"Saya tahu!" balas Raditya, panik. "Pasti ada yang salah dengan vektorisasi koordinatnya! Atau mungkin... mungkin algoritma pola karpet itu?"

"Karpet?" tanya Pak Suryono, menatap horor pada janggut mini yang kini menghiasi punggung tangannya. "Kepala saya bukan karpet, Mas!"

"Saya tahu, Pak! Itu hanya... library kode yang saya pinjam!" Raditya mulai mengetik dengan panik, mencoba mencari tahu apa yang salah. "Mungkin ada interferensi sinyal? Atau... jangan-jangan sabotase!"

Agnes langsung menyambar ide itu. "Benar! Pasti si brengsek dari Rambutronics! Mereka pasti meretas sistem kita! Mereka iri dengan teknologi disruptif kita!" Rambutronics adalah rival abadi Follicle Futures, sebuah perusahaan yang mengklaim bisa menumbuhkan rambut menggunakan laser yang ditembakkan selaras dengan irama musik dangdut koplo. Metode mereka sama absurdnya, tapi setidaknya hasilnya (jika ada) tumbuh di tempat yang benar.

Sementara Agnes mulai menyusun teori konspirasi yang melibatkan satelit mata-mata dan gelombang dangdut bawah tanah, Raditya terus menggali log. Codexia 5000, AI pembantu sistem yang tertanam dalam laptop Raditya (dan memiliki kepribadian secerah bohlam 15 watt di gudang berdebu), memberikan pembaruan dengan nada monotonnya yang khas.

Codexia: Laporan status - Pertumbuhan terdeteksi pada vektor permukaan non-standar. Tingkat keberhasilan: 100% (berdasarkan definisi pertumbuhan terjadi). Efisiensi sumber daya: Optimal. Saran: Pertimbangkan pasar aksesori tangan berbulu.

"Diam kau, Codexia!" bentak Raditya. "Ini bukan waktunya sarkasme!"

Codexia: Saya tidak terprogram untuk sarkasme. Saya hanya menyatakan fakta observasi dengan efisiensi logis. Permukaan target sekunder menunjukkan vitalitas folikular yang tak terduga.

"Bagaimana cara menghentikannya?!" seru Pak Suryono, janggut tangannya kini sudah mencapai panjang beberapa sentimeter dan mulai terasa gatal.

"Tenang, Pak! Saya coba override!" Raditya mulai mengetik perintah baru.
    
    
          stimulator.force_halt_growth(TargetArea::NON_CRANIAL_SURFACES);
    stimulator.redirect_vector(Vector3(0, 1, 0), Priority::ABSOLUTE_EMERGENCY);
    log_message("Panik mode: ON. Semoga berhasil.");
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).C++

IGNORE_WHEN_COPYING_END

Dia menekan Enter lagi. Lampu di helm Pak Suryono berkedip lebih cepat. Pak Suryono meringis.

Tiba-tiba, Pak Suryono bersin. Bersin yang keras dan menggema di dapur sempit itu. Dan seketika, setiap helai rambut di punggung tangannya berubah warna menjadi hijau neon yang menyilaukan.

"Apa... apa yang terjadi?" gagap Pak Suryono, menatap tangannya seolah itu milik alien.

Raditya menatap layar log dengan ngeri. "Oh tidak. Sepertinya perintah force_halt berinteraksi tak terduga dengan... protokol alergi bawaan sistem. Setiap kali ada respons histaminik mayor—seperti bersin—sistem menginterpretasikannya sebagai permintaan debug warna."

"Debug warna?!" pekik Agnes. "Kita tidak menjual rambut pelangi! Investor tidak akan suka ini!"

"Saya bisa perbaiki warnanya!" seru Raditya, lebih untuk meyakinkan dirinya sendiri. Dia mengetik lagi:
    
    
          // Coba perbaiki warna sialan ini
    scalp.get_surface_by_id("Suryono_01::DorsalMetacarpalZone3").set_pigmentation(Color::NATURAL_BROWN, OverrideFlags::IGNORE_ALLERGIC_REACTIONS | OverrideFlags::JUST_DO_IT_DAMMIT);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).C++

IGNORE_WHEN_COPYING_END

Enter. Rambut di tangan Pak Suryono kembali cokelat. Keheningan. Lalu, Pak Suryono cegukan. Rambutnya berubah jadi biru langit.

"Oke," kata Raditya pelan. "Mungkin Follicle++ sedikit lebih... sensitif terhadap input biologis daripada yang saya perkirakan."

Codexia: Sensitivitas input berada dalam parameter yang dapat diterima untuk sistem yang berinteraksi langsung dengan matriks bio-elektrokimia yang kompleks dan mudah marah. Saran: Hindari cegukan, bersin, tertawa terbahak-bahak, atau memikirkan tentang gajah berwarna pink.

Di tengah kekacauan itu, sesuatu yang aneh terjadi. Ponsel Pak Suryono berdering. Itu dari putrinya, yang melihat postingan Instagram tentang "pria dengan tangan berjanggut hijau" di dekat Gedung Gelombang Nada. Ternyata, saat bersin tadi, Pak Suryono tanpa sadar melambai ke arah jendela, dan seseorang di seberang jalan berhasil mengabadikan momen itu.

Dalam sekejap, Pak Suryono, sang akuntan pemalu, menjadi sensasi internet lokal. Tagar #JanggutTanganAjaib mulai trending di Twitter regional.

## Eskalasi Eksponensial Estetika

Kehidupan Pak Suryono berubah drastis. Alih-alih malu, dia mulai menikmati perhatian barunya. Dia diundang ke acara bincang-bincang pagi lokal ("Sarapan Seru Bersama Kang Asep"), diwawancarai oleh blog gaya hidup ("Tips Merawat Janggut Tangan Agar Tetap Klimis"), dan bahkan ditawari menjadi bintang iklan obat masuk angin (karena rambutnya berubah warna setiap kali dia bersin, yang dianggap sebagai "fitur interaktif" oleh agensi iklan).

Agnes, mencium peluang bisnis (walaupun bukan yang dia harapkan), dengan cepat mengubah narasi. "Follicle Futures," katanya dalam sebuah konferensi pers dadakan (yang dihadiri oleh tiga blogger makanan dan seorang kurir paket), "tidak hanya menumbuhkan rambut, kami menciptakan identitas! Kami memberdayakan individu untuk mengekspresikan diri mereka melalui... pertumbuhan kapilaritas yang tak terduga!"

Raditya, sementara itu, semakin terpuruk dalam keputusasaan debugging. Dia menghabiskan berhari-hari mencoba menstabilkan Follicle++, begadang ditemani kopi basi dan komentar sarkastik dari Codexia. Dia mencoba menambahkan filter, firewall biologis, bahkan mencoba mengajari AI untuk mengenali perbedaan antara kulit kepala dan punggung tangan. Semuanya sia-sia.

"Mungkin masalahnya bukan di kode vektor," gumam Raditya pada suatu malam, menatap baris #include <random_carpet_patterns.h>. "Mungkin... mungkin ini?"

Dia mengklik dua kali untuk membuka file header tersebut. Isinya adalah sekumpulan algoritma kompleks yang dinamai berdasarkan pola karpet terkenal: PERSIAN_SUBTLE, TURKISH_NOMADIC, ART_DECO_GEOMETRIC, FLOKATI_SHAG_EXTREME. Kode itu tampaknya ditulis oleh seorang programmer eksentrik di tahun 80-an yang terobsesi dengan permadani.

Codexia: Analisis menunjukkan korelasi tinggi antara penggunaan fungsi apply_growth_patterndengan deviasi lokasi pertumbuhan. AlgoritmaRandomCarpetPattern tampaknya memiliki interpretasi 'permukaan' yang sangat liberal.

"Liberal bagaimana?" tanya Raditya.

Codexia: Dalam uji simulasi internal, aplikasi FLOKATI_SHAG_EXTREME pada target bola biliar mengakibatkan pertumbuhan rambut tebal dan acak pada dudukan bola, stik biliar terdekat, dan separuh kucing pengamat simulasi.

Raditya bergidik. "Oke, kita harus menonaktifkan ini. Aku akan coba mengatur ulang polanya ke sesuatu yang lebih... minimalis."

Dia mencari fungsi untuk mengatur ulang atau menonaktifkan pola tersebut. Tidak ada fungsi disable_pattern. Tidak ada reset_to_default. Yang ada hanyalah:
    
    
          // Fungsi global untuk menerapkan gaya ke SEMUA instans aktif.
    // Gunakan dengan SANGAT hati-hati. Atau jangan gunakan sama sekali.
    void apply_global_style(CarpetPattern pattern, Density density);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).C++

IGNORE_WHEN_COPYING_END

"Ini dia!" seru Raditya, kelelahan membuatnya mengabaikan peringatan itu. "Aku akan setel polanya ke sesuatu yang netral, mungkin... eh... AFRO_DISCO? Itu terdengar... meriah? Dan densitasnya... OVERWHELMING? Biar jelas kalau ini perubahan besar!" Kelelahan telah merusak kemampuan logikanya secara fatal.

Dia mengetik perintah maut itu:
    
    
          apply_global_style(RandomCarpetPattern::AFRO_DISCO, Density::OVERWHELMING);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).C++

IGNORE_WHEN_COPYING_END

Dan menekan Enter.

## Klimaks Karpet Kribo

Efeknya tidak langsung terasa. Selama beberapa detik, tidak ada yang terjadi. Raditya hampir menghela napas lega. Mungkin fungsi itu memang rusak dan tidak melakukan apa-apa.

Lalu, dimulai.

Bukan dari helm Pak Suryono (yang untungnya sudah dilepas dan disimpan di lemari arsip berdebu). Bukan juga dari tangan Pak Suryono (yang sedang sibuk melakukan live Instagram).

Pertumbuhan dimulai dari... segalanya.

Pertama, dari keyboard laptop Raditya. Rambut keriting, tebal, berwarna hijau neon (rupanya warna debug masih aktif secara global) mulai menyembul dari sela-sela tombol. Lalu dari permukaan meja. Dari kursi kantor. Dari monitor komputer, membentuk bingkai kribo yang aneh.

Dalam hitungan menit, seluruh dapur/laboratorium itu berubah menjadi hutan afro hijau neon. Rambut tumbuh dari dinding, dari langit-langit, dari lantai. Mug kopi sisa Raditya kini memiliki jambul hijau yang subur. Tumpukan dokumen laporan keuangan Pak Suryono (yang tertinggal) kini tampak seperti gundukan lumut raksasa. Donat sisa rapat kemarin pagi di pojokan kini terlihat seperti makhluk bulu hijau yang menyedihkan.

Agnes, yang baru saja kembali dari wawancara radio (di mana dia mengklaim Follicle++ akan segera merevolusi industri permadani), masuk dan ternganga. "Radit! Apa... apa ini?! Apakah ini... fitur baru?!"

"Bukan!" teriak Raditya, mencoba melepaskan kakinya yang terjerat karpet rambut yang tumbuh dari lantai. "Ini... ini algoritma karpetnya! Aku mencoba mengaturnya ulang, tapi sepertinya aku malah mengaktifkan mode 'dekorasi ulang total'!"

Codexia: Pertumbuhan global terdeteksi pada semua permukaan yang kompatibel dengan protokol Follicle++. Tingkat densitas: Melampaui skala pengukuran. Estetika: Subjektif, namun cenderung ke arah 'bencana alam disko'.

Pak Suryono, mendengar keributan, datang berlari (sejauh yang dimungkinkan oleh lantai berbulu tebal). Dia berhenti di ambang pintu, matanya melebar melihat pemandangan surealis di depannya. Janggut tangannya yang kini berwarna hijau neon tampak normal dibandingkan dengan ruangan itu.

"Ya ampun," bisiknya. "Ini lebih parah dari audit pajak."

Kekacauan total. Raditya panik, mencoba mencapai komputernya yang kini setengah terkubur dalam lautan afro hijau. Agnes, setelah syok awalnya, mulai mengambil selfie dengan latar belakang kantor berbulu. "Ini konten viral!" serunya.

"Kita harus menghentikannya!" jerit Raditya. "Codexia! Adakah cara membatalkannya?!"

Codexia: Perintah apply_global_styletidak memiliki fungsi undo eksplisit. Namun, analisis log menunjukkan anomali menarik terkait fungsi yang sebelumnya dikomentari:conditioner.apply. Dalam simulasi, aplikasi global dengan intensitas maksimum menunjukkan efek samping penetralan matriks pertumbuhan aktif.

Mata Raditya terbelalak. Fungsi yang dia anggap bug paling parah? Fungsi yang membuat segalanya jadi licin tak terkendali?

"Itu dia!" serunya. "Satu-satunya cara!"

Dia berjuang melewati semak-semak rambut sintetis, akhirnya mencapai keyboardnya yang berbulu. Dengan susah payah, dia menghapus komentar dan mengetik perintah penyelamat:
    
    
          conditioner.apply(intensity: MAXIMUM, target: 'everything');
    log_fatal("Mode kondisioner darurat. Semoga lantai tidak terlalu licin.");
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).C++

IGNORE_WHEN_COPYING_END

Enter.

## Epilog: Licin dan Berbulu

Tidak ada ledakan cahaya atau suara dramatis. Hanya sensasi aneh yang menyebar ke seluruh ruangan. Udara terasa... lembut. Permukaan rambut afro hijau yang lebat mulai tampak berkilau dan licin. Sangat licin.

Pertumbuhan rambut berhenti seketika. Namun, efek samping kondisioner super kuat itu mulai bekerja. Segala sesuatu di ruangan itu menjadi licin luar biasa. Lantai seperti arena seluncur es. Dinding terasa seperti belut yang baru dimandikan. Mencoba berjalan adalah undangan terbuka untuk jatuh terpeleset dengan gaya slapstick.

Raditya tergelincir dan menabrak Agnes, yang sedang mencoba pose "cemberut manja" untuk Instagram story-nya. Mereka berdua jatuh dalam tumpukan kikuk di atas lantai berbulu yang kini super licin. Pak Suryono, bijaksana, hanya berdiri di ambang pintu, berpegangan erat pada kusen.

Codexia: Pertumbuhan folikular global berhasil dinetralkan. Efek sekunder: Koefisien gesekan permukaan menurun hingga mendekati nol. Saran: Investasi pada sepatu anti-selip.

Keesokan harinya, setelah operasi pembersihan yang melibatkan banyak lap pel dan lebih banyak lagi keluhan, kantor Follicle Futures tampak... aneh. Rambut hijaunya hilang, tetapi semua permukaannya masih terasa sedikit licin dan berbau seperti campuran bunga tropis dan bahan kimia industri.

Pak Suryono memutuskan untuk mempertahankan janggut tangannya (yang secara misterius kembali berwarna cokelat alami setelah efek kondisioner mereda, kecuali saat dia bersin atau cegukan). Dia menjadi ikon lokal, "Manusia Lumut Tangan", dan hidup bahagia sebagai influencer mikro.

Agnes Merpati, dengan kejeniusan pemasarannya yang bengkok, melihat peluang baru. Follicle Futures Inc. melakukan pivot. Mereka kini adalah "Follicle Interiors", perusahaan yang menawarkan "solusi pelapisan permukaan bio-tekstur revolusioner" (alias, menumbuhkan rambut di furnitur secara tidak sengaja, lalu menetralisirnya dengan kondisioner super). Anehnya, ada pasar untuk itu di kalangan desainer interior eksentrik.

Dan Raditya "Curly" Bramantyo? Dia duduk di mejanya yang agak licin, menatap layar kosong. Dia telah menghapus Follicle++ dari sistemnya. Di depannya, sebuah proyek baru mulai terbentuk:
    
    
          // DepilCode v0.0.1 - "Pencabutan Penyesalan" Build
    #include <surface_clearance.h>
    #include <regret_removal_protocols.h>
    
    // Semoga kali ini tidak menumbuhkan apa-apa...
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).C++

IGNORE_WHEN_COPYING_END

Dia menghela napas. Setidaknya, kali ini, dia tidak akan meminjam kode dari perpustakaan karpet. Mungkin.

Codexia: Siklus pengembangan baru dimulai. Probabilitas keberhasilan: 42.7%. Probabilitas efek samping tak terduga yang melibatkan pertumbuhan lumut di langit-langit: Tidak dapat diabaikan.

Raditya hanya bisa memijat pelipisnya. Dunia teknologi memang tempat yang aneh.

---

**Illustration:** "A chaotic, brightly lit office interior completely overgrown with vibrant neon green afro-textured hair covering walls, floor, ceiling, desks, computers, and even a half-eaten donut. In the middle, a panicked programmer (Raditya) with messy hair struggles to type on a furry keyboard. A stylishly dressed woman (Agnes) gleefully takes a selfie amidst the hairy chaos. Standing cautiously at the doorway is a middle-aged man (Pak Suryono) smiling proudly, showing off a small, neat patch of neon green hair growing on the back of his hand. The overall style is absurdist, comedic, and slightly surreal."
