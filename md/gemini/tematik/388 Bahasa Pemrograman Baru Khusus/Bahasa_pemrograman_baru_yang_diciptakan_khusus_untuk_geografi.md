# Algoritma Bukit Berpindah Sendiri

## Prolog: Ambisi Setinggi Awan Kumulonimbus, Gaji Serendah Genangan Bebek

Nama saya Kliwong Subagio, dan secara teknis, saya adalah seorang programmer. Tapi jangan bayangkan saya seperti sosok-sosok di film Hollywood yang mengetik dengan kecepatan kilat di ruangan gelap penuh layar berkedip, meretas sistem Pentagon sambil menyeruput minuman energi berwarna neon. Realitas saya lebih mirip… yah, lebih mirip duduk di ruangan yang agak pengap dengan kipas angin yang bunyinya mirip helikopter sekarat, mencoba memahami kenapa baris kode yang seharusnya membuat peta digital malah menghasilkan gambar abstrak mirip spageti tumpah di atas peta Jawa.

Pekerjaan saya, yang diberikan dengan antusiasme berlebihan oleh Dr. Lembayung Senja dari Departemen Geomatika Absurd Universitas Negeri Entah Dimana (UNED), adalah mengembangkan dan menguji GeoScript. Sebuah bahasa pemrograman revolusioner, katanya, yang dirancang khusus untuk geografi. Revolusioner memang. Revolusioner dalam membuat kepala saya pening dan persediaan teh tubruk saya menipis drastis.

"Bayangkan, Kliwong!" seru Dr. Lembayung tempo hari lewat telepon, suaranya begitu bersemangat hingga membuat speaker ponsel saya bergetar. "Sebuah bahasa di mana variabel adalah lokasi! Di mana fungsi bisa memodelkan erosi pantai secara real-time! Di mana loop bisa mensimulasikan pergeseran lempeng tektonik!"

Saya hanya bergumam setuju sambil mencoba mengeluarkan sisa ampas teh dari saringan. Memodelkan pergeseran lempeng tektonik? Saya saja kesulitan memodelkan cara agar tagihan listrik bulan ini tidak lebih besar dari cicilan panci istri.

Menurut dokumentasi setebal bantal guling yang ditulis Dr. Lembayung (penuh diagram alir yang lebih mirip rute migrasi burung camar yang mabuk), GeoScript seharusnya intuitif. Sintaksnya mencoba meniru bahasa alami geografi. Misalnya, untuk mendeklarasikan variabel gunung, Anda harus mengetik sesuatu seperti:
    
    
          DEFINE ENTITY Gunung_Ciremai @(-6.89, 108.40)
        PROPERTIES {
            Elevation: 3078 meters;
            Status: Active_Volcano;
            Last_Eruption_Guess: Maybe_1938_ish?;
            Local_Myth_Density: High;
        }
    AS Mountain_Object;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Geoscript

IGNORE_WHEN_COPYING_END

Terlihat sederhana? Tunggu sampai Anda mencoba membuat fungsi untuk menghitung jarak terpendek antara dua warung pecel lele di malam hari, dengan memperhitungkan variabel "Potensi_Munculnya_Pengamen_Dengan_Ukulele_Sumbang". Di situlah kerumitan sebenarnya dimulai. Dan 'kerumitan' di sini adalah kata halus untuk 'mimpi buruk yang melibatkan rumus trigonometri bola dan data sensus kucing liar'.

Komputer yang menjalankan ini pun bukan sembarang mesin. Namanya Bhumantara Mark II, sebuah perangkat raksasa yang mendesis dan berdeguk di sudut ruangan saya. Menurut Dr. Lembayung, prosesornya menggunakan kristal kuarsa yang ditambang dari 'garis ley mistis' dan sistem pendinginnya membutuhkan air dari tujuh mata air yang berbeda (yang, entah bagaimana, selalu menjadi tugas saya untuk mengambilnya setiap purnama). Kadang saya curiga Bhumantara Mark II ini lebih banyak didukung oleh kepercayaan mistis daripada listrik PLN. Dan jujur saja, dia punya 'mood'. Kadang kompilasi lancar jaya, kadang dia mogok hanya karena saya lupa menyapanya "Selamat Pagi".

Hari ini, Dr. Lembayung memberi saya tugas 'sederhana'. "Kliwong," katanya lagi lewat telepon, nadanya seolah memberi saya kehormatan membawa obor Olimpiade. "Kita perlu demo kecil untuk investor potensial dari Dinas Tata Ruang dan Pertamanan Absurditas Perkotaan. Coba buatkan program GeoScript untuk memetakan rute optimal dari rumahmu ke… hmm… ke tukang bubur ayam langgananmu!"

Tukang bubur ayam. Setelah semua pembicaraan tentang lempeng tektonik dan erosi pantai, tugas saya adalah memetakan jalan ke Mang Udin Bubur Ayam Spesial. Rasanya sedikit… antiklimaks. Tapi, gaji tetaplah gaji, meskipun kadang lebih mirip uang jajan anak SMA.

"Tentu, Doktor," jawab saya, mencoba terdengar kompeten. "Rute optimal ke Mang Udin. Mempertimbangkan variabel kepadatan lalu lintas pagi, kemungkinan jalan ditutup untuk hajatan dadakan, dan ketersediaan kerupuk udang?"

"Tepat! Gunakan semua fitur GeoScript! Tunjukkan kekuatan geospatial reasoning-nya!" seru Dr. Lembayung sebelum menutup telepon, meninggalkan saya dengan keheningan yang hanya dipecah oleh dengungan Bhumantara Mark II dan suara cicak di dinding yang sepertinya sedang menertawakan nasib saya. Baiklah, Mang Udin, bersiaplah untuk dipetakan secara digital dengan tingkat presisi geografis yang absurd. Apa susahnya, kan?

## Bab Satu: Kesalahan Sintaks atau Gempa Skala Mikro?

Saya duduk di depan Bhumantara Mark II, keyboard di pangkuan, secangkir teh tubruk mengepul di samping. Aroma melati samar tercium, bercampur dengan bau ozon khas mesin yang bekerja terlalu keras (atau mungkin hanya kepanasan). Jari-jari saya mulai menari di atas keyboard, mencoba menerjemahkan jalanan berkelok-kelok menuju surga bubur ayam ke dalam logika GeoScript yang sama berkelok-keloknya.
    
    
          DECLARE ORIGIN My_Humble_Abode @(-6.9175, 107.6194)
        WITH_ATTRIBUTE {
            Morning_Mood: Grumpy_Until_Coffee;
            Fence_Color: Faded_Green_Maybe_Blue?;
        };
    
    DECLARE DESTINATION Mang_Udin_Bubur_Paradise @(-6.9150, 107.6221)
        WITH_ATTRIBUTE {
            Chicken_Generosity: Variable_But_Usually_Good;
            Kerupuk_Udang_Stock: Fluctuating_Daily;
            Opens_At: Dawn_O_Clock_Sharp;
        };
    
    CALCULATE ROUTE Optimal_Path
        FROM My_Humble_Abode
        TO Mang_Udin_Bubur_Paradise
        AVOIDING {
            Traffic_Jam_Cluster_Near_Market;
            Random_Road_Closure_Probability > 0.15; // Based on historical wedding data
            Area_With_Aggressive_Geese;
        }
        OPTIMIZING_FOR Minimum_Time
        CONSIDERING_VARIABLE Sidewalk_Cracks AS Obstacle_Level_Minor;
    
    RENDER MAP Visualization_1
        WITH_ROUTE Optimal_Path
        ON_LAYER Base_Map_Satellite_View_Slightly_Outdated;
    
    // Optional: Add commentary track by local cat? Needs Cat_Vocalization_Module v2.3
    // Note to self: Find Cat_Vocalization_Module v2.3. Ask Dr. Lembayung?
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Geoscript

IGNORE_WHEN_COPYING_END

Saya menekan tombol 'Compile'. Bhumantara Mark II berdengung lebih keras. Lampu-lampunya berkedip dalam pola yang tidak pernah saya pahami. Layar menampilkan serangkaian simbol aneh yang berputar-putar – mungkin representasi visual dari perhitungan vektor spasial, atau mungkin hanya screen saver standar bawaan pabrik kristal kuarsa.

Tiba-tiba, terdengar bunyi KLANG! keras dari dalam perut Bhumantara Mark II, diikuti getaran ringan yang membuat cangkir teh saya bergeser sedikit. Di layar muncul pesan error:

WARNING 707: Geospatial Anomaly Detected. Variable 'Sidewalk_Cracks' potentially interacting with 'Local_Tectonic_Microshift_Coefficient'. Recalibrating Reality Matrix... Please Wait.

"Rekalibrasi Matriks Realitas?" gumam saya. "Sejak kapan trotoar retak bisa mempengaruhi tektonik lokal?" Ini pasti salah satu 'fitur' bombastis Dr. Lembayung yang sebenarnya bug. Saya mengabaikan peringatan itu – programmer yang baik tahu kapan harus mengabaikan pesan error yang tidak masuk akal – dan menekan 'Proceed Anyway'.

Bhumantara Mark II mengeluarkan suara WHIRRR yang puas, lalu layar menampilkan peta digital. Rutenya terlihat… aneh. Garis merah penunjuk jalan bukannya mengikuti jalan raya yang biasa saya lewati, tapi malah memotong lurus, menembus beberapa blok perumahan, termasuk sebuah bidang hijau besar yang saya kenali sebagai… kebun singkong Bu Parmi, tetangga sebelah saya yang galaknya legendaris.

"Ini tidak benar," gumam saya. "Tidak mungkin rute tercepat adalah lewat kebun singkong orang."

Gedebuk! Gedebuk! Gedebuk!

Pintu depan rumah saya digedor dengan kekuatan yang bisa merobohkan benteng. Saya tersentak. Hanya ada satu orang di lingkungan ini yang menggedor pintu seperti itu.

Saya membuka pintu dengan ragu. Benar saja, Bu Parmi berdiri di sana, tangan di pinggang, wajahnya merah padam, napasnya memburu. Di tangannya tergenggam sebatang mistar kayu panjang – alat ukur andalannya sekaligus senjata pamungkas dalam sengketa batas tanah.

"KLIWONG!" bentaknya, suaranya melengking. "Apa yang kamu lakukan pada kebun singkong saya?!"

"Saya? Kebun singkong Ibu?" Saya mencoba memasang tampang paling polos yang bisa saya kerahkan. "Saya hanya… eh… bekerja. Memetakan rute bubur ayam."

"Rute bubur ayam?!" Bu Parmi menunjuk dengan mistarnya ke arah kebunnya. "Sejak kapan rute bubur ayam membuat kebun singkong saya pindah tiga meter ke kiri?! Semua patok batasnya jadi tidak sesuai! Tanaman singkong saya sekarang separuh ada di halaman Pak Bronto!"

Saya melongo. Kebun singkongnya… pindah? Saya melirik ke arah kebun Bu Parmi. Memang terlihat sedikit… janggal. Posisinya terasa tidak pas, seperti gambar di dinding yang miring sedikit. Ada celah tanah kosong selebar tiga meter di sisi kanan kebunnya, dan di sisi kiri, barisan singkongnya kini tampak berdesakan dengan pagar kawat berduri milik Pak Bronto.

"Pindah?" ulang saya, berusaha mencerna informasi ini. "Maksud Ibu… bergeser?"

"Iya, bergeser! Pindah! Tergelincir! Apalah itu namanya!" seru Bu Parmi. "Ini pasti gara-gara mesin berisikmu itu! Sejak kamu nyalakan tadi pagi, tanah di sini rasanya aneh!"

Saya menelan ludah. Peringatan Geospatial Anomaly Detected tadi tiba-tiba terasa jauh lebih signifikan. Mungkinkah GeoScript, dalam upayanya 'mengoptimalkan' rute saya, secara tidak sengaja… menggeser sebidang tanah?

"Bu Parmi, saya yakin ini hanya salah paham," kata saya, mencoba menenangkan. "Mungkin… mungkin ada gempa kecil? Atau… eh… pergerakan tanah alami?"

"Gempa kecil yang hanya menggeser kebun saya tiga meter tepat ke kiri? Dan hanya terjadi setelah mesinmu berdengung seperti lebah raksasa kesurupan?" Bu Parmi menyipitkan matanya. Mistar kayunya terangkat sedikit. "Kliwong, jangan main-main denganku. Perbaiki ini. Sekarang!"

Saya mundur selangkah. "Saya… saya akan periksa, Bu. Mungkin ada kesalahan… di data satelit? Atau… konstanta gravitasi lokal yang perlu di-update?" Saya melirik gugup ke arah Bhumantara Mark II yang kini kembali mendengung tenang, seolah tak terjadi apa-apa.

Ini buruk. Ini sangat buruk. Memetakan rute bubur ayam seharusnya tidak melibatkan relokasi properti tetangga secara paksa. Dr. Lembayung pasti akan menyebut ini 'demonstrasi tak terduga dari kemampuan terraforming GeoScript'. Saya menyebutnya bencana yang menunggu untuk meledak. Dan mistar kayu Bu Parmi terlihat semakin mengancam setiap detiknya.

## Bab Dua: Debugging dengan Mistar dan Kepanikan

"Baiklah, tenang, Kliwong, tenang," saya bergumam pada diri sendiri sambil mondar-mandir di depan Bhumantara Mark II. Bu Parmi sudah pulang, tapi tidak sebelum memberikan ultimatum: kebun singkongnya harus kembali ke posisi semula sebelum matahari terbenam, atau mistar kayunya akan 'berbicara' langsung dengan Bhumantara Mark II. Sebuah prospek yang tidak ingin saya bayangkan.

Saya menatap layar, mencoba memahami kode GeoScript yang tadi saya tulis. Semuanya tampak normal, logis bahkan, dalam kerangka kerja GeoScript yang memang sedikit bengkok. Deklarasi lokasi, atribut, fungsi perhitungan rute… di mana letak kesalahannya? Mungkinkah di bagian AVOIDING {Area_With_Aggressive_Geese}? Apakah angsa-angsa di taman kota punya semacam pengaruh geospasial tersembunyi? Atau jangan-jangan Sidewalk_Cracks itu memang benar-benar berinteraksi dengan Local_Tectonic_Microshift_Coefficient?

Saya mencoba menjalankan ulang kompilasi, kali ini dengan menambahkan lebih banyak komentar dan parameter keamanan.
    
    
          // Attempting to fix the slight... uh... land relocation issue.
    // Priority: HIGH. Bu Parmi's Mistar Level: CRITICAL.
    
    // Re-declare entities with added safety constraints
    DECLARE ORIGIN My_Humble_Abode @(-6.9175, 107.6194)
        WITH_ATTRIBUTE {
            Morning_Mood: Slightly_Panicked_Now;
            Fence_Color: Still_Indecisive_Green_Blue;
            // NEW: Apply Reality_Anchor_Field - Strength: Maximum
            Reality_Anchor_Field_Strength: 1.0;
        };
    
    DECLARE DESTINATION Mang_Udin_Bubur_Paradise @(-6.9150, 107.6221)
        WITH_ATTRIBUTE {
            // ... (attributes from before) ...
            // NEW: Ensure destination does NOT involve involuntary property adjustment.
            Involuntary_Property_Adjustment_Allowed: FALSE;
        };
    
    // Recalculate route with extreme caution
    CALCULATE ROUTE Optimal_Path_Take_Two
        FROM My_Humble_Abode
        TO Mang_Udin_Bubur_Paradise
        // ... (avoiding parameters from before) ...
        // NEW: Added constraint - Tectonic_Impact_Threshold: Near_Zero
        WITH_CONSTRAINT Tectonic_Impact_Threshold < 0.00001;
    
    RENDER MAP Visualization_2
        WITH_ROUTE Optimal_Path_Take_Two
        ON_LAYER Base_Map_Satellite_View_Hopefully_Correct_This_Time;
    
    // Emergency rollback command placeholder - DO NOT RUN UNLESS ABSOLUTELY NECESSARY
    // REVERT_GEOSPATIAL_CHANGES (LAST_COMPILE_SESSION) // Might cause temporal paradox? Check manual pg. 587 section D.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Geoscript

IGNORE_WHEN_COPYING_END

Saya menahan napas dan menekan 'Compile'. Bhumantara Mark II berdengung, lampu-lampunya berkedip dengan pola yang berbeda kali ini – mungkin menandakan 'mode ekstra hati-hati', atau mungkin hanya mencoba warna baru. Tidak ada bunyi KLANG! atau peringatan anomali geospasial kali ini. Syukurlah.

Layar menampilkan peta baru. Rutenya sekarang terlihat jauh lebih masuk akal, mengikuti jalan aspal yang seharusnya, berkelok manis menghindari pasar dan area angsa agresif. Tidak ada lagi pemotongan jalur ilegal melalui properti pribadi. "Berhasil!" seru saya lega.

Tepat pada saat itu, telepon berdering. Dr. Lembayung.

"Kliwong! Fantastis! Brilian!" serunya bahkan sebelum saya sempat berkata halo. "Saya baru saja dapat laporan dari Dinas Tata Ruang! Mereka sangat terkesan!"

"Terkesan?" tanya saya bingung. "Terkesan dengan apa? Saya baru saja memperbaiki bug..."

"Bug? Bukan, Kliwong, itu bukan bug! Itu fitur! Dynamic Landscape Readjustment! Mereka bilang lampu taman di sepanjang Jalan Merak tiba-tiba bertukar posisi dengan pot bunga raksasa di trotoar seberang! Sangat efisien untuk perawatan malam hari, katanya! Dan patung pahlawan di alun-alun, yang tadinya menghadap utara, sekarang menghadap persis ke arah kantor walikota! Simbolisme yang kuat!"

Saya terdiam. Lampu taman bertukar posisi dengan pot bunga? Patung pahlawan berputar? Ini bukan perbaikan. Ini eskalasi! Upaya saya untuk 'mengunci' realitas di sekitar rumah saya dan Mang Udin sepertinya malah membuat efek sampingnya menyebar ke area lain di kota.

"Doktor," kata saya pelan, "Saya rasa ada sedikit masalah. GeoScript sepertinya... sedikit terlalu antusias dalam 'mengoptimalkan' tata ruang."

"Antusias? Itu namanya inovasi, Kliwong! Terobosan! Pikirkan kemungkinannya! Kita bisa merancang ulang jalur sungai untuk irigasi! Memindahkan bukit yang menghalangi sinyal telepon! Mungkin bahkan… menggeser sedikit garis pantai untuk memperluas area resor?" Dr. Lembayung terdengar semakin bersemangat.

"Tapi bagaimana dengan kebun singkong Bu Parmi?" potong saya. "Itu juga bagian dari Dynamic Landscape Readjustment?"

Ada jeda sejenak di ujung telepon. "Kebun singkong?" tanya Dr. Lembayung. "Oh, yang itu. Anggap saja itu… proof of concept skala mikro. Sedikit kerusakan kolateral demi kemajuan ilmu pengetahuan, Kliwong. Nanti kita kirimi Bu Parmi bibit singkong unggul sebagai kompensasi."

Kerusakan kolateral? Saya melirik ke luar jendela. Saya bisa melihat ujung mistar kayu Bu Parmi menyembul dari balik pagarnya. Saya ragu bibit singkong unggul bisa menenangkan amarahnya.

"Doktor, kita harus menghentikan ini," kata saya tegas. "Sebelum GeoScript memutuskan untuk 'mengoptimalkan' posisi balai kota ke tengah rawa-rawa."

"Ah, Kliwong, kamu terlalu khawatir," tawa Dr. Lembayung. "Percayalah pada GeoScript. Percayalah pada Bhumantara Mark II. Semuanya terkendali."

Telepon ditutup. Terkendali? Saya menatap layar Bhumantara Mark II. Sebuah notifikasi kecil baru saja muncul di sudut bawah:

Background Task Running: Urban_Flow_Optimization_Phase_1. Estimated Completion: 4 Hours. Warning: May involve minor topographical adjustments.

Minor? Setelah insiden kebun singkong, lampu taman, dan patung pahlawan, saya sangat meragukan definisi 'minor' menurut GeoScript. Kepanikan mulai menjalari saya. Empat jam. Saya punya empat jam sebelum kota ini mungkin diatur ulang seperti balok-balok mainan oleh algoritma geografis yang lepas kendali. Dan satu-satunya petunjuk yang saya miliki adalah kode yang saya tulis sendiri, komputer rewel bertenaga kristal mistis, dan ancaman mistar kayu tetangga.

Saya perlu berpikir. Apa yang berbeda antara kompilasi pertama dan kedua? Peringatan Geospatial Anomaly itu… Variable 'Sidewalk_Cracks' potentially interacting with 'Local_Tectonic_Microshift_Coefficient'. Kedengarannya konyol, tapi mungkinkah itu kuncinya? Trotoar retak. Koefisien pergeseran mikro tektonik lokal. Apakah ada hubungan tersembunyi di antara keduanya yang hanya dipahami oleh logika gila GeoScript?

Dan kemudian saya teringat sesuatu yang lain. Sesuatu yang saya anggap sebagai keisengan Dr. Lembayung saat pertama kali men-setup Bhumantara Mark II. Di dalam salah satu file konfigurasi sistem, terselip sebuah konstanta aneh:

DEFINE CONSTANT Universal_Gravitational_Adjustment_Factor_Pak_RT = 0.9999999987; // Measured empirically during full moon yoga session.

Konstanta Gravitasi Lokal Pak RT. Saya selalu menganggapnya lelucon. Pak RT di kompleks kami memang agak… bulat, tapi tidak mungkin berat badannya mempengaruhi konstanta gravitasi, kan? Atau mungkinkah… mungkinkah ini bukan lelucon? Mungkinkah ada anomali gravitasi mikro yang nyata di sekitar rumah Pak RT, yang entah bagaimana penting untuk kalibrasi GeoScript? Dan mungkin, hanya mungkin, interaksi antara retakan trotoar, pergeseran mikro, dan konstanta aneh inilah yang menyebabkan kekacauan ini?

Ini hipotesis yang gila. Sangat gila. Tapi dalam dunia GeoScript, kegilaan seringkali adalah bentuk lain dari logika. Saya harus memeriksanya. Tapi bagaimana cara mengukur ulang konstanta gravitasi Pak RT tanpa membuatnya curiga atau tersinggung? Mungkin saya perlu 'meminjam' timbangan badan digitalnya saat dia sedang sibuk dengan rapat RT malam ini?

## Bab Tiga: Operasi Timbangan Digital dan Soto Penyelamat

Rencana saya sederhana, dalam skala absurditasnya: menyelinap ke teras rumah Pak RT saat rapat RT sedang berlangsung, 'meminjam' timbangan badan digitalnya yang selalu tergeletak di dekat rak sepatu, melakukan pengukuran cepat (entah bagaimana caranya mengukur konstanta gravitasi dengan timbangan badan, itu detail yang akan saya pikirkan nanti), lalu mengembalikan timbangannya sebelum ada yang menyadari. Semua demi menyelamatkan kota dari optimasi tata ruang yang kebablasan.

Malam tiba. Dari jendela, saya bisa melihat lampu ruang tamu Pak RT menyala terang, siluet-siluet warga tampak berdiskusi serius – mungkin tentang iuran keamanan, atau mungkin tentang kenapa patung pahlawan tiba-tiba menatap lurus ke jendela kamar tidur Pak Lurah. Ini kesempatan saya.

Berbekal senter kecil dan tekad bulat (dicampur rasa panik), saya menyelinap keluar rumah, bergerak secepat ninja dalam sarung (karena saya lupa ganti celana). Suasana malam itu terasa aneh. Udara lebih dingin dari biasanya, dan saya bersumpah mendengar suara deburan ombak lirih, padahal pantai terdekat berjarak ratusan kilometer. Efek samping GeoScript, mungkin? Atau saya hanya terlalu stres?

Saya berhasil mencapai teras Pak RT tanpa terdeteksi. Timbangan digital itu ada di sana, berkilauan samar di bawah cahaya lampu teras. Saya meraihnya dengan hati-hati. Benda itu terasa solid, modern, sama sekali tidak terlihat seperti alat ukur konstanta gravitasi fundamental.

"Oke, Kliwong," bisik saya pada diri sendiri. "Bagaimana sekarang?" Saya menatap angka-angka di layar timbangan, lalu ke langit malam yang penuh bintang (atau mungkin hanya polusi cahaya kota). Tidak ada tombol 'Ukur Konstanta Gravitasi'. Tidak ada instruksi manual tersembunyi.

Tiba-tiba, sebuah ide gila melintas. Bagaimana jika konstanta itu tidak diukur dari timbangan, tapi oleh timbangan itu sendiri? Bagaimana jika timbangan ini, entah bagaimana, terhubung secara nirkabel ke Bhumantara Mark II sebagai semacam sensor gravitasi eksternal? Kedengarannya tidak masuk akal, tapi begitu juga dengan kebun singkong yang berpindah tempat.

Saya memutuskan untuk mencoba. Saya kembali ke rumah secepat mungkin, membawa serta timbangan 'pinjaman' itu. Saya meletakkannya di sebelah Bhumantara Mark II yang masih mendengung menjalankan Urban_Flow_Optimization_Phase_1.

Saya membuka kembali file konfigurasi GeoScript, mencari konstanta Universal_Gravitational_Adjustment_Factor_Pak_RT. Saya ragu-ragu. Apa yang harus saya lakukan? Mengubah nilainya secara acak? Menghapusnya?

Lalu mata saya tertuju pada komentar di sebelahnya: // Measured empirically during full moon yoga session. Yoga? Pak RT? Itu menjelaskan banyak hal, sekaligus tidak menjelaskan apa-apa. Tapi mungkin… mungkin nilai ini perlu di-refresh? Dikompilasi ulang dengan data real-time dari 'sensor' timbangan?

Saya menambahkan satu baris kode di bawah definisi konstanta:
    
    
          UPDATE CONSTANT Universal_Gravitational_Adjustment_Factor_Pak_RT
        FROM_SENSOR (Device_ID: Pak_RTs_Bathroom_Scale_Possibly); // Fingers crossed this works
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Geoscript

IGNORE_WHEN_COPYING_END

Saya menekan 'Compile Configuration'. Bhumantara Mark II berkedip liar. Timbangan digital di sebelahnya tiba-tiba menyala, layarnya menampilkan serangkaian angka acak yang berputar cepat sebelum akhirnya stabil di… ERROR: Low Battery.

"Baterai lemah?!" seru saya frustrasi. Tentu saja! Di tengah krisis geospasial, rencana penyelamatan saya digagalkan oleh dua baterai AAA yang habis daya.

Tapi kemudian, sesuatu yang aneh terjadi. Bhumantara Mark II berhenti mendengung. Layarnya menjadi hitam sesaat, lalu menampilkan pesan:

Urban_Flow_Optimization_Phase_1 ABORTED. Reason: Critical sensor data unavailable (Gravitational Anomaly Calibration Failed - Low Battery). Reverting recent topographical adjustments... Please stand by.

Berhasil? Pembatalan karena baterai lemah? Rasanya antiklimaks, tapi saya tidak akan protes. Saya bisa mendengar suara gemuruh halus dari luar, seperti suara tanah yang bergeser kembali ke tempatnya. Saya berlari ke jendela. Di bawah cahaya remang, kebun singkong Bu Parmi terlihat… normal kembali. Posisinya pas, tidak lagi mendesak pagar Pak Bronto. Lampu jalan dan pot bunga di Jalan Merak mungkin juga sudah kembali ke kodratnya. Patung pahlawan? Saya hanya bisa berharap dia tidak lagi menatap kantor walikota dengan tatapan menghakimi.

Saya menghela napas lega yang paling dalam sepanjang hidup saya. Saya berhasil. Atau lebih tepatnya, baterai timbangan Pak RT yang lemah berhasil.

Tiba-tiba, perut saya keroncongan. Semua kepanikan dan adrenalin ini membuat saya lapar. Dan saya teringat tujuan awal saya hari ini: Mang Udin Bubur Ayam Spesial. Meskipun rute digitalnya menyebabkan bencana, keinginan untuk menyantap bubur ayam itu tetap nyata.

Saya mematikan Bhumantara Mark II (setelah menyapanya "Selamat Tidur"), mengembalikan timbangan Pak RT ke terasnya (sambil berharap dia tidak menyadari petualangan singkatnya), lalu berjalan kaki menuju warung Mang Udin.

Jalanan terasa normal. Tidak ada pergeseran tanah, tidak ada pertukaran properti jalanan yang aneh. Hanya aroma malam kota yang biasa dan suara jangkrik.

Sesampainya di warung Mang Udin, saya memesan semangkuk bubur spesial ekstra kerupuk. Sambil menunggu, saya melihat peta kecil yang tertempel di dinding warung – peta wisata lokal yang sudah agak kusam. Saya mendekat untuk melihatnya lebih jelas.

Di sudut kanan bawah peta, di area kosong tempat seharusnya legenda peta berada, ada sebuah gambar kecil yang digambar tangan dengan spidol. Gambar seorang pria berkacamata, mirip saya, sedang duduk santai minum teh tubruk di depan komputer besar yang berasap, dengan tulisan kecil di bawahnya: "Kliwong Subagio - Ahli Geomatika Lokal & Penyelamat Kota (Secara Tidak Sengaja)."

Saya tersedak ludah saya sendiri. Bagaimana bisa? Siapa yang menggambarnya? Apakah ini sisa-sisa efek GeoScript yang belum sepenuhnya hilang? Atau hanya kebetulan yang sangat, sangat aneh?

Mang Udin meletakkan semangkuk bubur panas di depan saya. "Buburnya, Mas Kliwong," katanya sambil tersenyum lebar. "Hari ini spesial, ayamnya lebih banyak. Sebagai ucapan terima kasih."

"Terima kasih?" tanya saya bingung. "Untuk apa?"

"Lho, Mas Kliwong kan yang kemarin bikin danau kecil baru di lapangan bola dekat sini? Anak-anak jadi punya tempat main air baru! Seru katanya!"

Danau kecil baru di lapangan bola. Saya lupa soal itu. Sepertinya 'reverting recent topographical adjustments' tidak sepenuhnya berhasil. Atau mungkin, GeoScript memutuskan bahwa danau kecil itu adalah 'optimasi' yang layak dipertahankan.

Saya menatap bubur saya, lalu ke peta di dinding, lalu ke luar jendela di mana kehidupan kota berjalan normal (atau hampir normal). Mungkin Dr. Lembayung benar. Mungkin ini bukan bug, tapi fitur. Mungkin dunia memang sedikit lebih menarik dengan sedikit ketidakpastian geografis.

Atau mungkin saya hanya perlu liburan panjang. Jauh dari GeoScript, Bhumantara Mark II, dan konstanta gravitasi Pak RT.

---

**Illustration:** "A slightly panicked, middle-aged Indonesian man (Kliwong Subagio) in a sarong and glasses, staring wide-eyed at a large, retro-futuristic computer (Bhumantara Mark II) which is emitting gentle smoke and displaying a bizarre, spaghetti-like map. Next to the computer sits a digital bathroom scale displaying 'ERROR: Low Battery'. Outside the window, visible under moonlight, a neat rows of cassava plants in a garden (Bu Parmi's) look slightly tilted, and a small, unexpected pond shimmers in the middle of a distant soccer field. The overall mood is absurdly chaotic yet strangely calm."
