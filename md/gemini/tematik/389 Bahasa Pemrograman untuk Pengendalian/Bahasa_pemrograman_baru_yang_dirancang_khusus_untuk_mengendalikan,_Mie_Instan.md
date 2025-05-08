# Kode Keriting Mencari Makna

Profesor Agamemnon Zargov bukanlah tipe ilmuwan yang fotonya akan kau pajang di dinding untuk menginspirasi anak-anak meraih bintang. Fotonya lebih cocok dipajang di kantor pos bagian "Orang Hilang Akal Sehat". Rambutnya menyerupai sarang burung dara yang baru saja mengalami perselisihan sengit mengenai batas wilayah, dan kacamatanya tebal sebelah, hasil eksperimen gagal yang melibatkan pemanggang roti dan teori relativitas khusus (jangan tanya). Namun, di balik penampilan eksentrik dan aroma samar kaldu ayam basi yang menguar dari jas labnya, bersemayam sebuah ambisi besar: merevolusi dunia kuliner melalui medium yang paling merakyat, mie instan.

Laboratoriumnya? Lupakan tabung reaksi berkilauan dan komputer super canggih. "Lab" Profesor Zargov adalah dapur sempit di apartemen sewaannya yang terletak di atas toko reparasi mesin jahit antik. Dindingnya dihiasi noda saus misterius yang usianya bisa menyaingi fosil dinosaurus, dan satu-satunya teknologi tinggi yang terlihat adalah sebuah komputer desktop uzur berwarna krem pudar yang dimodifikasi dengan antena tambahan terbuat dari dua garpu dan satu sendok sayur, dihubungkan dengan selotip dan harapan. Di sinilah, di tengah tumpukan bungkus mie kosong dari berbagai merek dan benua, NoodleScript lahir.

"Pringgo, perhatikan!" seru Profesor Zargov, jemarinya menari liar di atas keyboard yang beberapa tombolnya hilang dan diganti tutup botol limun. "Kita hampir sampai! Sintaks BoilWater() sudah stabil di 99.78 derajat Celsius. Tinggal sedikit lagi untuk mencapai kesempurnaan termodinamika kuliner!"

Pringgo Kuncoro, asisten paruh waktu Profesor Zargov (paruh waktu dibayar, paruh waktu mempertanyakan pilihan hidupnya), menghela napas panjang. Asapnya beraroma skeptisisme dan sedikit debu. "Profesor, kemarin Bapak bilang begitu, terus airnya malah membeku jadi es berbentuk angsa. Angsa yang sangat marah, kalau boleh saya tambahkan."

"Itu... eh... anomali kuantum minor, Pringgo! Biasa terjadi di garda depan penemuan ilmiah!" balas Zargov, mengabaikan fakta bahwa 'anomali' itu juga menyebabkan pemadaman listrik singkat di tiga blok sekitar. "Hari ini berbeda! Aku sudah menyempurnakan compiler-nya. NoodleScript versi 0.7 'Al Dente' siap menggebrak!"

NoodleScript, gagasan brilian (atau gila, tergantung siapa yang kau tanya) Profesor Zargov, adalah bahasa pemrograman yang dirancang spesifik untuk satu tujuan: mengendalikan proses memasak mie instan dengan presisi absolut. Bukan sekadar menyalakan kompor atau menuang air, oh tidak. NoodleScript bertujuan mengontrol setiap variabel mikroskopis: tingkat kekenyalan mie hingga ke tingkat molekuler, dispersi bumbu yang merata sempurna, suhu penyajian yang ideal untuk setiap jenis selera, bahkan, dalam visi jangka panjang Zargov, kemampuan mie untuk menyusun dirinya sendiri menjadi bentuk-bentuk artistik di atas piring.

## Sintaks yang Menggelitik Perut

Belajar NoodleScript bukanlah perkara mudah. Sintaksnya merupakan campuran membingungkan dari logika pemrograman standar, terminologi kuliner obskur, dan apa yang hanya bisa digambarkan sebagai preferensi pribadi Profesor Zargov yang sangat spesifik.

Sebagai contoh, untuk memulai proses memasak mie rasa kari ayam standar, kodenya bisa terlihat seperti ini:
    
    
          // Program Mie Kari Ayam Sempurna v.0.7b
    // Warning: Dapat menyebabkan rasa lapar akut dan/atau ledakan kecil.
    
    DECLARE NoodleType = "Keriting Spesial Merek Cap Kaki Tiga";
    DECLARE WaterVolume = 550ml +/- 0.01ml;
    DECLARE HeatSource = KomporGasBiruMerekKomporindo;
    DECLARE SeasoningProfile = CurryChickenStandard;
    
    // Fase Perebusan Awal
    PROCEDURE BoilWater {
      INITIATE HeatSource(Setting = HIGH);
      WAIT UNTIL Water.Temperature >= 99.78C;
      MAINTAIN Temperature(Duration = 120s, Tolerance = 0.05C);
      REPORT Status("Air mendidih dengan semangat membara!");
    }
    
    // Fase Penambahan Mie
    PROCEDURE AddNoodles {
      OPEN Package(NoodleType, Method = GENTLE_TEAR);
      INSERT Noodles INTO BoilingWater(Trajectory = PARABOLIC_LOW_SPLASH);
      SET NoodleTextureGoal = AL_DENTE; // Konstanta Universal Kenikmatan
      WAIT UNTIL Noodle.Texture == AL_DENTE (CheckInterval = 5s);
      REPORT Status("Mie menyelam dengan anggun!");
    }
    
    // Fase Pemberian Bumbu Kunci
    PROCEDURE AddSeasoning {
      PREPARE Bowl(Type = MangkokKeramikMotifBunga);
      EMPTY SeasoningPacket(SeasoningProfile.Powder, Target = Bowl);
      EMPTY SeasoningPacket(SeasoningProfile.Oil, Target = Bowl, Pattern = ZIGZAG_OPTIMAL);
      // BUMBU SPESIAL - HANYA UNTUK UJI COBA!
      TRY {
        EMPTY SeasoningPacket("Edisi Eksperimental X-7", Target = Bowl, CautionLevel = MAXIMUM);
      } CATCH (SpontaneousCombustionException e) {
        REPORT Status("Sedikit... terlalu bersemangat. Mungkin kurangi X-7 lain kali.");
        ABORT Operation; // Lebih baik aman daripada dapur jadi kawah.
      }
      ADD HotWaterToBowl(Volume = 50ml, Source = BoilingPot);
      STIR Gently(Duration = 15s, Motion = WHIRLPOOL_COUNTERCLOCKWISE);
      REPORT Status("Aroma surga (atau setidaknya kantin kantor) mulai tercium!");
    }
    
    // Fase Penggabungan Akhir
    PROCEDURE CombineAndServe {
      DRAIN Noodles(Method = COLANDER_SHAKE_3X);
      TRANSFER Noodles TO Bowl;
      STIR Thoroughly(Duration = 20s, Technique = FOLDING_AND_LIFTING);
      ENSURE EveryNoodleIsCoated();
      SERVE Immediately(TemperatureTarget = 65C);
      REPORT Status("Mahakarya siap disantap! Bon Appétit!");
    }
    
    // Eksekusi Utama
    RUN BoilWater();
    RUN AddNoodles();
    RUN AddSeasoning();
    RUN CombineAndServe();
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Noodlescript

IGNORE_WHEN_COPYING_END

"Lihat, Pringgo? Elegan, bukan?" Zargov berseri-seri. "Setiap langkah terdefinisi dengan jelas. Tidak ada ruang untuk kesalahan manusiawi yang merusak tekstur mie!"

Pringgo menunjuk layar dengan ujung jarinya yang berlumur sesuatu yang ia harap hanya kecap. "Profesor, apa itu SeasoningPacket(\"Edisi Eksperimental X-7\", CautionLevel = MAXIMUM)? Kedengarannya kurang... menenangkan."

Zargov melambaikan tangannya dengan santai. "Oh, itu hanya sedikit... penyedap rasa masa depan. Aku mendapatkannya dari seorang kenalan di sebuah lembaga riset yang sangat rahasia dan mungkin tidak sepenuhnya legal. Katanya bisa meningkatkan 'profil umami kuantum' mie. Detail teknisnya agak kabur, tapi bungkusnya keren, ada gambar atom meledak."

Pringgo memutuskan untuk tidak bertanya lebih lanjut. Terkadang, ketidaktahuan adalah benteng terakhir kewarasan saat bekerja dengan Profesor Zargov. Lagipula, fokus mereka saat ini adalah membuat NoodleScript berfungsi, bukan mempertanyakan asal-usul bumbu misterius yang terdengar seperti nama senjata biologis. Kesalahan ada di kode, pikir Pringgo, bukan di bumbunya. Pasti.

## Debugging dalam Genangan Kaldu

Tentu saja, jalan menuju mie instan yang dikendalikan kode tidaklah mulus. Lebih mirip jalanan berlubang setelah dilewati konvoi tank yang dikemudikan badut mabuk. Eksperimen NoodleScript seringkali berakhir dengan hasil yang jauh dari harapan, namun selalu spektakuler dalam kegagalannya.

Pernah suatu kali, perintah INSERT Noodles INTO BoilingWater(Trajectory = PARABOLIC_LOW_SPLASH) salah diinterpretasikan oleh compiler (atau mungkin oleh mie itu sendiri, siapa tahu?). Alih-alih masuk dengan anggun, sebongkah mie kering meluncur keluar dari bungkusnya dengan kecepatan peluru, memantul dari teflon penggorengan yang tergantung di dinding, mengenai saklar lampu, dan memecahkan bohlam tepat di atas kepala Pringgo, menghujaninya dengan serpihan kaca dan kegelapan mendadak.

"Kesalahan paralaks minor!" seru Zargov dari sudut dapur yang remang-remang. "Aku perlu menyesuaikan vektor gravitasi lokal dalam konstanta program!"

Di lain waktu, fungsi STIR Gently(Motion = WHIRLPOOL_COUNTERCLOCKWISE) menghasilkan mie yang berputar begitu kencang di dalam mangkuk hingga menciptakan pusaran air mini yang menyedot habis semua kuah, meninggalkan gumpalan mie kering yang tampak kebingungan di dasar mangkuk.

Yang paling aneh adalah ketika mereka mencoba perintah SET NoodleTextureGoal = EXTRA_CHEWY. Mie tersebut, entah bagaimana, mulai meregang dan berkontraksi secara ritmis di dalam panci, seolah-olah sedang melakukan senam aerobik tingkat lanjut. Puncaknya, mie itu melompat keluar dari panci dan mulai 'menari' salsa di atas meja dapur sebelum akhirnya lemas dan terkapar seperti penari yang kelelahan.

"Fascinating!" gumam Zargov, mencatat dengan antusias di buku catatannya yang sampulnya terbuat dari karton sereal. "Ada potensi kinetik tak terduga dalam struktur gluten ketika dirangsang dengan frekuensi NoodleScript yang tepat! Mungkin kita bisa membuat mie yang membersihkan piringnya sendiri setelah dimakan?"

Pringgo hanya bisa memijat pelipisnya. "Profesor, saya cukup yakin mie tidak seharusnya melakukan moonwalk. Mungkin ada bug di library NoodleMotion.dll?"

"Omong kosong, Pringgo! Bug adalah fitur yang belum dipahami!" bantah Zargov. "Kau terlalu terpaku pada logika pemrograman konvensional. Kita berhadapan dengan entitas kuliner yang kompleks! Mie ini... mereka merespons! Mereka berinteraksi! Ini bukan sekadar debugging, ini adalah dialog antarspesies! Spesies manusia dan spesies Noodlus Instantus!"

Pringgo menghela napas lagi. Dialog antarspesies yang sejauh ini lebih banyak melibatkan teriakan kaget dan bunyi benda pecah. Dia semakin yakin masalahnya ada pada kerumitan kode yang mereka tulis. Terlalu banyak variabel, terlalu banyak fungsi aneh. Pasti ada syntax error tersembunyi atau logic flaw yang menyebabkan perilaku aneh ini. Fokus mereka harus pada menyempurnakan algoritma, bukan pada filosofi mie.

## Ambisi Tingkat Kecamatan

Meskipun serangkaian kegagalan yang bisa mengisi satu musim penuh acara komedi situasi, semangat Profesor Zargov tidak pernah padam. Malah, sebuah ide baru yang lebih ambisius mulai terbentuk di benaknya yang selalu berputar.

"Pringgo!" seru Zargov suatu pagi, menyembul dari balik tumpukan jurnal ilmiah usang tentang fisika partikel dan resep kue bolu. "Aku punya ide brilian! Kita akan memamerkan NoodleScript kepada dunia!"

Pringgo, yang sedang sibuk membersihkan sisa-sisa mie hangus dari langit-langit dapur menggunakan spatula dan doa, mengangkat alis. "Dunia, Profesor? Dunia mana yang Anda maksud? Dunia di kepala Anda atau dunia yang benar-benar ada di luar apartemen ini?"

"Dunia nyata, tentu saja! Atau setidaknya, bagian kecil darinya yang cukup representatif. Aku sudah mendaftarkan kita ke... Kontes Kuliner Lokal Amatir Tingkat Kecamatan Bagian Utara Sisi Kiri!" umum Zargov dengan bangga, mengibarkan selembar formulir pendaftaran yang tampak sedikit lecek dan bernoda saus tomat.

Pringgo terdiam. Kontes Kuliner Lokal Amatir Tingkat Kecamatan Bagian Utara Sisi Kiri terkenal legendaris di lingkungan mereka, bukan karena kualitas masakannya, tapi karena tingkat kekacauan dan drama antar pesertanya yang bisa menyaingi opera sabun prime time. Tahun lalu, pemenangnya adalah seorang pensiunan guru SD yang membuat puding tiga warna yang secara misterius bisa berpindah tempat sendiri di atas meja juri.

"Profesor, apakah Anda yakin ini ide bagus?" tanya Pringgo ragu. "Mengingat rekam jejak kita, kita lebih mungkin memenangkan kategori 'Bencana Dapur Paling Fotogenik'."

"Justru itu, Pringgo! Ini kesempatan emas!" balas Zargov, matanya berbinar liar. "Di tengah para pembuat rendang konvensional dan opor ayam tradisional, kita akan hadir dengan revolusi! Mie instan yang dimasak oleh kode! Ini akan mengguncang fondasi kuliner kecamatan!"

Persiapan untuk kontes pun dimulai dengan intensitas yang... yah, khas Profesor Zargov. Pesanan bahan makanan menjadi semakin aneh. Kurir langganan mereka, seorang pemuda bernama Dodo yang selalu tampak kurang tidur, mulai menunjukkan tanda-tanda trauma setiap kali harus mengantar paket ke apartemen Zargov.

"Seratus bungkus mie merek 'Elang Terbang Rendah', lima kilogram bubuk cabai level 'Naga Bersin', dan satu botol... 'Ekstrak Umami Sintetis ZX-9'?" Dodo membaca daftar pesanan dengan suara bergetar. "Profesor, ini buat masak atau buat eksperimen senjata kimia skala kecil?"

"Ilmu pengetahuan adalah seni, anak muda!" jawab Zargov ceria, sambil menandatangani tanda terima dengan pena yang tintanya berbau seperti jahe.

Tetangga-tetangga juga mulai mengeluh. Bukan hanya tentang bau aneh campuran kaldu, ozon, dan keputusasaan yang sering merembes dari bawah pintu apartemen Zargov, tapi juga suara-suara aneh: dentuman teredam, desisan tiba-tiba, dan sesekali, apa yang terdengar seperti teriakan bernada tinggi dari sebongkah mie.

Pringgo mencoba menenangkan mereka dengan penjelasan diplomatis seperti, "Oh, itu hanya... Profesor sedang mencoba resep baru... dengan antusiasme tinggi." Penjelasan yang biasanya hanya dibalas dengan tatapan curiga dan pintu yang dibanting.

Sementara itu, Zargov sibuk menyempurnakan program andalannya untuk kontes: Operation: GrandNoodleFinale. Skrip ini dirancang untuk menjadi puncak mahakarya NoodleScript, mengintegrasikan semua fitur paling canggih, termasuk modul AestheticPlating.dll yang (secara teori) akan membuat mie menyusun diri menjadi bentuk bunga mawar mekar di atas piring. Pringgo, di sisi lain, lebih fokus pada persiapan praktis: memastikan alat pemadam api mini selalu terisi penuh dan mengetahui rute evakuasi tercepat dari gedung kelurahan tempat kontes akan diadakan.

## Hari H Mie Berdendang

Aula serbaguna Kelurahan Bagian Utara Sisi Kiri berdengung dengan energi gugup dan aroma persaingan yang kental, bercampur dengan bau beragam masakan yang saling berebut perhatian di udara. Meja-meja panjang dihiasi taplak batik lusuh, menampilkan aneka hidangan mulai dari tumpeng mini yang ambisius hingga koleksi gorengan yang tampak menantang hukum fisika dan kolesterol.

Di sudut paling jauh, diapit oleh stan perkedel jagung raksasa dan demonstrasi ukir buah semangka menjadi bentuk wajah Pak Lurah, Profesor Zargov dan Pringgo mendirikan pos komando mereka. Meja mereka kontras mencolok dengan yang lain. Alih-alih piring saji mewah, yang ada hanyalah laptop krem uzur Profesor Zargov, kini dilengkapi dengan rangkaian kabel warna-warni yang tampak lebih rumit dari sistem saraf pusat gurita, dan antena sendok-garpu yang berputar pelan seolah mencari sinyal dari dimensi lain. Sebuah kompor listrik portabel dan panci stainless steel standar melengkapi setup minimalis namun berpotensi destruktif tersebut.

Pringgo, mengenakan kemeja batik terbaiknya (yang sedikit berbau asap dari insiden 'mie terbang' terakhir), berdiri tegak di samping Profesor, menggenggam erat alat pemadam api mini berwarna merah cerah. Wajahnya tegang, matanya awas mengamati setiap pergerakan Profesor dan potensi bahaya di sekitar.

Penonton kontes tidak terlalu ramai. Mayoritas adalah keluarga dan teman-teman peserta, beberapa ibu-ibu PKK yang tampak lebih tertarik bergosip daripada mencicipi masakan, dan seorang anak kecil yang jelas-jelas dipaksa ikut oleh orang tuanya dan kini menatap nanar ke arah stan Profesor Zargov dengan ekspresi campuran antara bosan dan takut.

Juri terdiri dari tiga orang: Pak Lurah sendiri, yang tampak berjuang keras melawan kantuk; Ibu Kanti, ketua PKK yang terkenal dengan standar kebersihan dapurnya yang setara ruang operasi; dan Pak Bejo, pemilik warung makan legendaris 'Soto Ayam Kilat 7 Hari Seminggu' yang ekspresinya selalu datar seperti papan triplek.

"Baiklah, peserta nomor tujuh belas, Profesor Agamemnon Zargov!" suara MC menggema melalui pengeras suara yang sedikit kresek. "Dengan hidangan... eh... 'Mie Instan Revolusioner Berbasis Kode'?"

Profesor Zargov melangkah maju dengan percaya diri yang berlebihan. "Terima kasih, terima kasih! Hadirin sekalian, bersiaplah untuk menyaksikan masa depan kuliner!"

Dia kembali ke laptopnya, jemarinya melayang di atas keyboard. "Pringgo, siap?"

Pringgo mengangguk kaku, mencengkeram pemadam api lebih erat. "Siap untuk yang terburuk, Profesor."

"Optimislah sedikit!" tegur Zargov. "Ini akan menjadi mahakarya! Jalankan... Operation: GrandNoodleFinale!" Dia menekan tombol Enter dengan penuh gaya.

Komputer berdengung keras. Antena sendok-garpu berputar lebih cepat. Lampu indikator di kompor portabel menyala.

## GrandNoodleFinale Menggila

Awalnya, semua berjalan sesuai (atau setidaknya mendekati) rencana. Air di panci mulai mendidih dengan presisi suhu yang mengagumkan, gelembung-gelembungnya muncul serempak seperti paduan suara yang terlatih. Ketika Zargov, mengikuti instruksi di layar laptopnya, memasukkan sebungkus mie 'Elang Terbang Rendah', mie itu meluncur masuk ke air dengan keanggunan seorang penyelam Olimpiade.

Para juri dan penonton yang tersisa mulai memperhatikan. Ada gumaman kekaguman (atau mungkin hanya kebingungan) saat mie mulai dimasak tanpa campur tangan manusia yang terlihat, hanya dipandu oleh dengungan laptop dan kedipan lampu kompor.

"Luar biasa," bisik Ibu Kanti kepada Pak Bejo, matanya terpaku pada panci. "Bagaimana dia melakukannya?"

Pak Bejo hanya mengangguk pelan, ekspresinya tetap datar, meskipun seulas kerutan kecil muncul di dahinya.

Kemudian, tibalah saatnya menambahkan bumbu. Zargov dengan hati-hati membuka paket bumbu standar dan menuangkannya ke mangkuk yang telah disiapkan, mengikuti pola zig-zag yang ditentukan kode. Lalu, dengan sedikit drama, dia mengambil paket bumbu terakhir: "Edisi Eksperimental X-7", yang bungkusnya berwarna perak mengkilap dengan gambar atom meledak yang tampak semakin mengancam di bawah pencahayaan aula kelurahan.

"Dan sekarang," gumam Zargov, "sentuhan pièce de résistance!" Dia menuangkan bubuk keperakan dari paket X-7 ke dalam mangkuk.

Saat itulah segalanya mulai berjalan... aneh.

Begitu bubuk X-7 tercampur dengan bumbu lain dan sedikit air panas, campuran itu mulai memancarkan cahaya hijau redup dan mengeluarkan suara mendesis pelan, seperti minuman bersoda yang sangat antusias. Pringgo mundur selangkah, tangannya siap di picu pemadam api.

Profesor Zargov, bagaimanapun, tampak tidak terganggu. Dia melanjutkan eksekusi kode, menuangkan mie yang sudah matang ke dalam mangkuk bumbu bercahaya itu.

Sesaat, tidak terjadi apa-apa. Mie itu hanya terendam dalam kuah hijau berpendar. Lalu, perlahan tapi pasti, mie mulai bergerak. Bukan diaduk oleh Zargov, tapi bergerak dengan sendirinya. Helai-helai mie mulai berpilin dan meliuk, membentuk pola geometris yang rumit dan terus berubah. Cahaya hijau semakin terang, dan suara mendesis berubah menjadi dengungan rendah yang beresonansi.

"Profesor," Pringgo berbisik tegang, "Saya rasa AestheticPlating.dll Anda mengalami sedikit... overdosis."

"Bukan, Pringgo," balas Zargov, matanya melebar karena takjub, bukan panik. "Ini bukan bug. Ini... ini emergence! Bio-nanites dalam bumbu X-7 bereaksi terhadap frekuensi NoodleScript! Mereka mengorganisir struktur mie!"

"Mengorganisir atau merasuki?" Pringgo membalas, saat mie di mangkuk tiba-tiba membentuk formasi seperti tangan kecil yang melambai ragu ke arah juri.

Anak kecil yang tadi bosan kini matanya terbelalak, menunjuk dengan jari gemetar. Ibu-ibu PKK berhenti bergosip, mulut mereka ternganga. Pak Lurah terbangun dari kantuknya dengan kaget.

Kode di layar laptop Zargov mencapai baris terakhir: SERVE Immediately(TemperatureTarget = 65C). Dan saat itulah kekacauan sesungguhnya dimulai.

## Pemberontakan Karbohidrat

Perintah SERVE Immediately rupanya diinterpretasikan oleh mie yang kini tampaknya memiliki kesadaran kolektif (dan selera humor yang buruk) dengan cara yang sangat literal dan agresif. Alih-alih menunggu disajikan, seluruh massa mie bercahaya itu melesat keluar dari mangkuk dengan kecepatan mengejutkan, terbang lurus ke arah meja juri.

"AWAS!" teriak Pringgo, tapi terlambat.

Gumpalan mie terbang itu menghantam meja juri dengan bunyi 'splat' yang basah dan beresonansi. Sebagian menempel di taplak batik, sebagian lagi memercik ke wajah Pak Lurah yang malang, yang kini tampak seperti baru saja diserang oleh alien lumut bercahaya.

Namun, serangan itu belum selesai. Helai-helai mie yang terpisah mulai bergerak mandiri. Beberapa merayap cepat melintasi meja, mengejar potongan perkedel jagung. Yang lain melompat ke udara, menempel di langit-langit aula seperti dekorasi pesta yang sangat salah. Satu helai panjang yang sangat ambisius meluncur turun dari langit-langit dan mulai mengejar anak kecil yang tadi menunjuk, menyebabkan anak itu berlari sambil menjerit-jerit mengelilingi aula, dikejar oleh seutas karbohidrat berpendar.

Ibu Kanti menjerit histeris dan melompat ke atas kursinya. Pak Bejo, untuk pertama kalinya hari itu, menunjukkan emosi: keterkejutan murni, saat sehelai mie mencoba melilit pergelangan tangannya. Pak Lurah, setelah berhasil membersihkan wajahnya dari sebagian besar mie, mencoba mengembalikan ketertiban dengan berteriak, "Tenang! Tenang semua! Ini pasti bagian dari... pertunjukan?"

Teriakannya tenggelam oleh suara Pringgo yang akhirnya menggunakan alat pemadam apinya, menyemprotkan busa putih ke arah gerombolan mie yang kini mencoba membentuk formasi piramida di tengah aula. Busa itu tampaknya hanya membuat mie semakin marah.

Di tengah kekacauan itu, hanya satu orang yang tampak tenang, bahkan... puas. Profesor Zargov berdiri di dekat laptopnya, senyum lebar tersungging di wajahnya, matanya berbinar-binar mengamati pemberontakan karbohidrat ciptaannya. Dia sama sekali tidak mencoba menghentikan kodenya atau kekacauan yang dihasilkannya.

## Fase Satu dan Seekor Kecoa

Kontes Kuliner Lokal Amatir Tingkat Kecamatan Bagian Utara Sisi Kiri berakhir prematur hari itu. Setelah Satpam kelurahan yang gagah berani (dipersenjatai sapu ijuk dan tekad baja) berhasil menggiring sebagian besar mie bercahaya keluar dari aula, acara dibubarkan dengan alasan "insiden teknis tak terduga yang melibatkan produk gandum".

Profesor Zargov dan Pringgo diantar keluar dari gedung dengan sopan namun tegas. Laptop Zargov disita sementara sebagai 'barang bukti', meskipun tidak ada yang yakin bukti untuk kejahatan apa. Alat pemadam api Pringgo yang setengah kosong juga ikut diamankan.

Di trotoar depan kelurahan, di bawah cahaya lampu jalan yang mulai menyala, Pringgo menatap Profesor Zargov dengan campuran antara kelelahan, kekesalan, dan ketidakpercayaan.

"Mahakarya, Profesor?" sindir Pringgo. "Kita baru saja menyebabkan kepanikan massal menggunakan mie instan. Kita mungkin akan dilarang masuk ke semua acara kelurahan seumur hidup. Dan saya cukup yakin Pak Lurah sekarang fobia terhadap makanan berkuah."

Zargov hanya tersenyum, senyum seseorang yang baru saja menyaksikan alam semesta mengungkapkan salah satu rahasianya yang paling aneh. "Oh, Pringgo, kau selalu fokus pada detail-detail kecil. Kekacauan sementara, kepanikan sesaat..." Dia merapikan sisa-sisa busa pemadam api dari lengan jas labnya. "Kau tidak melihat gambaran besarnya!"

"Gambaran besar apa? Membuat mie yang bisa menyerang juri?"

"Bukan!" Zargov membungkuk sedikit, suaranya berkonspirasi. "Ini bukan hanya tentang membuat mie terenak, Pringgo. Itu hanya... Fase Satu."

"Fase Satu?" ulang Pringgo, firasat buruk mulai merayap di benaknya. "Fase Satu dari apa?"

Zargov tidak menjawab langsung. Dia malah menunjuk ke arah selokan di dekat kaki mereka. Di sana, seekor kecoa yang tampak lebih besar dan lebih berkilau dari kecoa rata-rata sedang berjuang menyeret sehelai mie sisa dari kontes tadi – sehelai mie yang masih memancarkan cahaya hijau redup. Anehnya, mie itu tampak berkedut lemah, seirama dengan gerakan kaki kecoa itu.

"Lihat itu?" bisik Zargov, matanya bersinar dengan antusiasme yang mengkhawatirkan. "Ini bukan sekadar tentang syntax error atau compiler. Ini tentang... evolusi. Peningkatan simbiosis antara teknologi, biologi... dan karbohidrat olahan."

Pringgo menelan ludah. Dia menatap kecoa itu, lalu ke Profesor Zargov, lalu kembali ke kecoa yang kini berhasil menyeret mie bercahayanya masuk ke dalam kegelapan selokan. Apa sebenarnya yang telah diciptakan oleh Profesor Zargov dengan NoodleScript dan bumbu X-7 sialan itu? Apakah Fase Dua melibatkan pasukan kecoa super cerdas yang dipersenjatai mie? Atau sesuatu yang lebih aneh lagi? Dia tidak yakin ingin tahu jawabannya. Satu hal yang pasti, pekerjaan paruh waktunya baru saja menjadi jauh, jauh lebih rumit. Dan mungkin sedikit lebih berbahaya.

---

**Illustration:** "An absurdly chaotic scene inside a community hall during a cooking contest. A panicked, stout village head judge is wiping glowing green instant noodles off his face. Other judges look horrified. A small child is being chased around the hall by a single, sentient, glowing green noodle strand. In the foreground, a mad scientist type (Professor Zargov) beams with pride next to his ancient laptop rigged with cutlery antennas, while his anxious assistant (Pringgo) reluctantly sprays a mini fire extinguisher at a pile of aggressive, glowing noodles forming a pyramid on the floor. Style: Cartoonish, vibrant, slightly grimy, reminiscent of whimsical sci-fi comedy."
