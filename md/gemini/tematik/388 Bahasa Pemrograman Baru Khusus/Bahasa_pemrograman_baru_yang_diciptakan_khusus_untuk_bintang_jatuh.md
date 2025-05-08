# Saga Pemrograman Antariksa Pinggir Kota

## Laboratorium di Atas Warung Pecel

Profesor Pijar Gemintang, seorang pria yang keyakinannya pada kekuatan transformatif teknologi hanya dilampaui oleh ketidakmampuannya memasang kaus kaki yang serasi, berdiri di tengah laboratoriumnya. Kata "laboratorium" mungkin sedikit berlebihan. Tempat itu lebih mirip kubah observatorium tua yang telah menyerah pada gravitasi dan martabat, kini bertengger secara tidak meyakinkan di atas warung pecel Bu Asih yang selalu ramai. Bau samar sambal kacang dan terasi kadang meresap melalui lantai reyot, memberikan aroma unik pada eksperimen ilmiah yang sedang berlangsung.

Di hadapan Profesor Pijar, di atas meja yang kakinya diganjal tumpukan jurnal astrofisika usang, terhampar jantung proyek terbarunya: sebuah laptop keluaran tahun kuda gigit besi yang menjalankan satu-satunya instance LINTAS KODE di alam semesta teramati. LINTAS KODE, singkatan dari 'Logaritma Interaktif Navigasi Terpadu Alur Sinar Kosmis', adalah bahasa pemrograman ambisius yang dirancang Profesor Pijar dengan tujuan tunggal: mengendalikan perilaku bintang jatuh.

"Lihat, Kartika! Lihat!" seru Profesor Pijar, menunjuk layar dengan antusiasme yang biasanya hanya diperuntukkan bagi penemuan boson Higgs atau diskon besar-besaran di toko perkakas. Tangannya gemetar, hampir menyenggol termos penyok berwarna perak kusam yang berdiri khidmat di sebelah laptop. Termos itu, yang selalu terisi teh kamomil hangat suam-suam kuku, bukan sekadar wadah minuman. Menurut Profesor, itu adalah komponen krusial, semacam 'penstabil resonansi kuantum' untuk compiler LINTAS KODE.

Kartika Wulandari, asisten Profesor yang dibayar terlalu rendah dan bekerja terlalu keras, mendongak dari tabletnya tempat ia sedang berusaha menyeimbangkan anggaran laboratorium (yang sebagian besar terdiri dari utang ke warung Bu Asih) dengan tagihan listrik yang mengancam. Ia menghela napas panjang, napas yang telah ia latih hingga mencapai kesempurnaan selama tiga tahun bekerja dengan Profesor Pijar.

"Lihat apa, Prof?" tanyanya datar. "Layar yang menampilkan baris-baris kode yang tampak seperti kucing berjalan di atas keyboard lagi?"

"Bukan sembarang kode, Kartika!" Profesor Pijar mengabaikan sarkasme itu. "Ini... ini adalah simfoni! Algoritma elegan untuk mengarahkan meteoroid kelas Perseid agar membentuk pesan 'SELAMAT ULANG TAHUN, BU ASIH' tepat di atas warungnya malam ini. Bayangkan betapa terharunya dia!"

Kartika membayangkannya. Ia membayangkan Bu Asih, seorang wanita pragmatis yang ukuran kesuksesan hidupnya adalah seberapa cepat lontongnya habis terjual, menatap langit malam dengan bingung sementara bongkahan batu dan es berapi-api membentuk ucapan selamat ulang tahun di atmosfer atas. Ia kemudian membayangkan kepanikan massal, panggilan darurat ke BMKG, dan kemungkinan gugatan hukum dari asosiasi pemilik warung pecel se-kecamatan.

"Prof," kata Kartika hati-hati, "Apakah Profesor yakin ini ide bagus? Terakhir kali kita mencoba 'optimasi trajektori minor', sebuah meteorit kecil berakhir di kolam ikan lele Pak RT dan menyebabkan insiden diplomatik skala lingkungan."

"Ah, itu 'kan debugging awal!" Profesor Pijar melambaikan tangannya dengan ceroboh. "Versi 0.7b LINTAS KODE jauh lebih stabil. Aku sudah menambahkan exception handling untuk variabel 'kolam_ikan_lele_tak_terduga'. Dan termos ini," ia menepuk termos kesayangannya, "menjamin harmonisasi frekuensi yang sempurna."

Kartika menatap termos itu dengan curiga. Ia tidak pernah mengerti obsesi Profesor pada termos penyok itu. Baginya, itu hanyalah wadah logam tua yang membuat teh kamomil terasa sedikit seperti... yah, logam tua. Tapi Profesor bersikeras bahwa paduan logam spesifiknya, dikombinasikan dengan suhu teh yang presisi (antara 37.2 dan 37.8 derajat Celcius, diukur dengan termometer rektal digital yang dimodifikasi), sangat penting untuk mencegah 'interferensi noise latar belakang kosmik' mengacaukan sintaks LINTAS KODE. Kartika curiga Profesor hanya butuh alasan untuk terus minum teh kamomil.

"Baiklah, Prof," kata Kartika, kembali ke tabletnya. "Selama tidak ada bintang jatuh yang mendarat di kepalaku saat aku pulang nanti, aku anggap itu kemajuan."

Profesor Pijar tersenyum lebar, keyakinannya tak tergoyahkan. Malam ini, langit akan menjadi kanvasnya, dan LINTAS KODE adalah kuasnya. Apa yang mungkin bisa salah?

## Debugging dengan Teriakan dan Keluhan Tetangga

Malam tiba, membawa serta aroma nasi goreng dari gerobak di ujung jalan dan kerlip lampu neon dari toko kelontong seberang. Di dalam kubah observatorium reyot, Profesor Pijar dan Kartika bersiap untuk uji coba perdana LINTAS KODE versi 0.7b. Profesor, dengan kacamata melorot di hidung, mengetikkan perintah eksekusi dengan jari-jari gemetar karena antisipasi (dan mungkin sedikit kafein dari kopi instan yang diminumnya secara sembunyi-sembunyi saat Kartika tidak melihat).
    
    
          PROCEDURE UcapkanSelamat(Target: Koordinat_Warung_BuAsih, Pesan: String_Kosmik)
    BEGIN
      VAR HujanMeteor : Perseid_Stream = GetCurrentStream();
      VAR PolaPesan : Formation = DesignTextFormation(Pesan, Font='Cosmic Sans Serif');
      
      FOR EACH Meteoroid IN HujanMeteor.SelectRandom(Length(Pesan) * 5) DO
        IF Meteoroid.SizeClass = 'Minor' AND Meteoroid.Trajectory.WillBurnUpSafely() THEN
          // Pastikan suhu termos optimal sebelum kompilasi final!
          IF TermosKamomil.GetTemperature() BETWEEN 37.2 AND 37.8 THEN
            RedirectMeteoroid(Meteoroid, PolaPesan.GetNextPosition(Target));
            Wait(Random(50, 150) * Milliseconds); // Jeda dramatis antar huruf
          ELSE
            LogCelestialError('Suhu Termos Kritis! Abort Mission!');
            // Opsional: Kirim sinyal SOS via Pulsar terdekat.
            // SendPulsarSOS(PSR_J0108-1431, "Butuh Kamomil Hangat Segera!"); 
            RETURN;
          END IF;
        END IF;
      END DO;
      
      LogSuccess("Operasi Ulang Tahun Bu Asih Berhasil (Secara Teoretis).");
    END;
    
    // Eksekusi utama
    UcapkanSelamat(Target=WarungBuAsih.GetCoordinates(), Pesan="SELAMAT ULANG TAHUN BU ASIH");
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Stellarscript

IGNORE_WHEN_COPYING_END

"Siap, Kartika?" tanya Profesor, tangannya melayang di atas tombol 'Enter'.

"Se-siap aku menghadapi kemungkinan hujan batu panas lokal," jawab Kartika, memposisikan dirinya di dekat pintu keluar darurat (yang sebenarnya hanya lubang di dinding yang ditutupi poster band K-Pop lama).

Profesor menekan Enter. Laptop berdengung pelan, kipasnya berputar lebih kencang, mengeluarkan suara mirip hamster yang mencoba lari maraton di dalam roda yang terlalu kecil. Lampu indikator di sebelah termos kamomil berkedip hijau stabil, menandakan suhu dalam rentang optimal. Di luar, langit malam yang cerah tampak tenang.

Selama beberapa menit, tidak terjadi apa-apa. Profesor Pijar mulai terlihat cemas, mengetuk-ngetuk layar. "Aneh... seharusnya sudah mulai. Mungkin ada latency di jaringan antarbintang?"

Tiba-tiba, ponsel Kartika berdering. Itu Bu Parmi, tetangga sebelah yang terkenal karena Anggrek Bulan pemenang penghargaannya dan kecenderungannya untuk mengeluh tentang segala hal, mulai dari kucing liar hingga pergeseran lempeng tektonik minor.

"Halo, Bu Parmi?" jawab Kartika, sudah menduga yang terburuk.

"Kartika! Kamu harus lihat ini!" suara Bu Parmi terdengar panik bercampur kesal di ujung sana. "Ada... ada tulisan aneh di langit! Tepat di atas pot Anggrek Bulan kesayanganku!"

Kartika dan Profesor Pijar bergegas ke jendela observatorium yang retak. Benar saja, di langit malam, serangkaian garis cahaya pendek dan terang tampak membentuk huruf-huruf. Tapi bukan "SELAMAT ULANG TAHUN BU ASIH". Yang tertulis adalah:

**S E L A M T U L A N G T H U N B U A S I H**

"Oh tidak," gumam Profesor Pijar. "Typo kosmik! Sepertinya autocorrect LINTAS KODE membutuhkan sedikit penyesuaian. Dan kenapa fokusnya di atas rumah Bu Parmi?"

Sebelum mereka sempat menganalisis lebih lanjut, ponsel Kartika berdering lagi. Kali ini nomor tidak dikenal.

"Halo?"

"INI DARI KANTOR PENGADUAN KEBISINGAN DAN GANGGUAN VISUAL MALAM HARI!" sebuah suara menggelegar, terdengar seperti seseorang berteriak melalui megafon yang terbuat dari kaleng biskuit. "KAMI MENERIMA LAPORAN ADANYA AKTIVITAS PIROTEKNIK ILEGAL YANG MENGEJA NAMA SECARA SALAH! APA ANDA BERTANGGUNG JAWAB ATAS 'S-E-L-A-M-T' INI?!"

"Eh, tidak, Pak," jawab Kartika cepat. "Mungkin hanya aurora borealis lokal yang sedikit... disleksia?"

Telepon ditutup dengan bunyi 'klik' keras.

"Baiklah," kata Profesor Pijar, berusaha terdengar optimis. "Setidaknya struktur dasarnya berfungsi. Hanya perlu sedikit fine-tuning pada algoritma penargetan dan pemeriksa ejaan."

Namun, masalah baru muncul. Beberapa bintang jatuh yang 'tersisa' dari proses pembentukan pesan, yang seharusnya terbakar habis tanpa membahayakan, mulai menunjukkan perilaku aneh. Satu meteor kecil mendarat dengan bunyi 'celepuk' lembut di mangkuk soto ayam seorang pelanggan di warung Bu Asih. Yang lain, dengan kilatan cepat, menyambar gantungan kunci berbentuk Menara Eiffel berkilauan dari tas seorang turis yang sedang lewat.

"Prof," kata Kartika, menunjuk ke arah rangkaian kilatan kecil yang bergerak cepat melintasi atap-atap rumah. "Itu... itu kelihatan seperti bintang jatuh barusan mencuri antena TV parabola milik Pak Haji Somad."

Profesor Pijar memucat. "Mustahil! LINTAS KODE tidak memiliki fungsi StealObject(). Setidaknya, belum." Ia buru-buru memeriksa log di laptopnya. Tidak ada indikasi perintah pencurian. Yang ada hanyalah serangkaian pesan error samar tentang 'anomali magnetik tak terduga' dan 'interaksi medan kuantum liar'.

"Ini aneh," gumam Profesor. "Sepertinya ada sesuatu di luar sana yang bereaksi terhadap sinyal LINTAS KODE dengan cara yang tidak terduga."

Saat itulah mereka melihatnya. Sebuah kilatan cahaya yang sangat cepat, lebih kecil dari bintang jatuh biasa, melesat turun dari langit, memantul dari tutup tempat sampah logam di gang sebelah, dan menghilang kembali ke angkasa, membawa serta tutup tempat sampah itu.

Kartika menatap Profesor. Profesor menatap Kartika.

"Baiklah," kata Kartika pelan. "Mungkin kita perlu menambahkan variabel 'kecenderungan_kleptomania_kosmik' ke dalam exception handling."

## Birokrasi Antarplanet dan Misteri Anggrek Bulan

Keesokan paginya, suasana di laboratorium terasa tegang, lebih tegang dari senar biola yang disetel terlalu tinggi. Bukan hanya karena kurang tidur dan sisa-sisa kepanikan semalam, tetapi juga karena kedatangan tamu istimewa: Pak Brodjo, Kepala Departemen Fenomena Langit Minor dan Gangguan Atmosfer Tak Terduga (DFLM GATD).

Pak Brodjo adalah perwujudan birokrasi yang paling murni. Ia berjalan seolah-olah membawa beban seluruh peraturan pemerintah di bahunya, berbicara dengan nada monoton yang bisa membuat kopi paling kuat sekalipun terasa hambar, dan memiliki kecintaan yang mendalam pada formulir rangkap tiga. Ia memasuki laboratorium sambil membawa map tebal berlabel "Insiden Tipografi Meteorik & Dugaan Pencurian Antariksa - Kasus 734-Omega".

"Profesor Gemintang, Nona Wulandari," sapa Pak Brodjo tanpa basa-basi, matanya yang kecil meneliti kekacauan laboratorium dengan ekspresi tidak setuju. "Saya di sini sehubungan dengan... peristiwa semalam."

"Ah, Pak Brodjo!" sambut Profesor Pijar, mencoba tersenyum ramah sambil buru-buru menyembunyikan prototipe 'pembuka kaleng bertenaga lubang hitam mini' di bawah tumpukan kertas. "Hanya sedikit uji coba sistem peringatan dini... eh, perayaan ulang tahun berbasis komunitas."

Pak Brodjo mengabaikan penjelasan itu. Ia membuka mapnya. "Menurut laporan awal – Formulir 12-Gamma, Laporan Kejadian Atmosfer Atas Tidak Biasa – terjadi pembentukan kata-kata yang tidak sesuai standar EYD menggunakan materi meteorik. Benar?"

"Ada sedikit... kerancuan ortografis, Pak," Kartika mencoba menjelaskan. "Masih dalam tahap beta."

"Beta atau tidak," Pak Brodjo melanjutkan, "dilaporkan juga adanya objek langit tak dikenal – selanjutnya disebut 'Entitas Pencuri Berkilau' atau EPB – yang terlibat dalam pengambilan properti pribadi secara tidak sah. Antena parabola, gantungan kunci, tutup tempat sampah..." Ia berhenti sejenak, menatap tajam. "Apakah proyek LINTAS KODE Anda ini memiliki kemampuan untuk... menginstruksikan tindakan kriminalitas antarplanet?"

"Tentu saja tidak!" sergah Profesor Pijar, sedikit tersinggung. "LINTAS KODE dirancang untuk ketertiban dan efisiensi kosmik! Bukan untuk pencurian tutup tempat sampah! Itu tidak elegan!"

"Namun," kata Pak Brodjo, mengambil selembar formulir baru, "EPB ini baru muncul setelah Anda memulai transmisi LINTAS KODE. Korelasi yang mencurigakan. Saya perlu Anda mengisi Formulir 27-Delta-Prime: Pernyataan Tidak Terlibat dalam Kegiatan Kriminalitas Berbasis Meteorit, beserta lampiran analisis risiko dan potensi dampak pada citra pariwisata lokal." Ia menyerahkan setumpuk kertas tebal kepada Kartika, yang menerimanya dengan ekspresi pasrah.

Selama beberapa hari berikutnya, sementara Profesor Pijar sibuk mencoba memperbaiki autocorrect LINTAS KODE dan Pak Brodjo tenggelam dalam lautan birokrasi, fenomena EPB – yang oleh media lokal dijuluki "Komet Klepto" – terus berlanjut. Kilatan cahaya itu kini terlihat hampir setiap malam, menyambar benda-benda berkilau: sendok garpu dari jemuran restoran, bola disko mini dari dashboard mobil angkot, bahkan kawat gigi seorang remaja yang sedang melamun di balkon.

Kartika, di sela-sela mengisi formulir tak berujung dan memastikan Profesor tidak sengaja menciptakan singularitas di wastafel, mulai merasa ada yang janggal. Laporan saksi mata tentang Komet Klepto terasa... tidak konsisten. Beberapa menggambarkannya sebagai kilatan biru terang, yang lain bersikeras warnanya hijau zamrud. Ada yang bilang kecepatannya luar biasa, yang lain mengklaim sempat melihatnya berhenti sejenak seolah sedang memilih target.

"Prof," kata Kartika suatu sore, menunjuk grafik aneh yang ia buat dari data laporan saksi mata menggunakan sisa-sisa kertas kalkir dan spidol warna-warni. "Lihat ini. Pola kemunculan Komet Klepto tidak sepenuhnya acak. Tampaknya ada... semacam fokus."

Profesor Pijar, yang sedang mencoba 'mengajarkan' logika Boolean pada seekor cicak di dinding, menoleh dengan enggan. "Fokus? Fokus pada apa?"

"Sulit dikatakan," Kartika mengerutkan kening. "Tapi sebagian besar insiden terjadi di sekitar... sini." Ia menunjuk area di grafiknya yang secara kasar bertepatan dengan lokasi rumah Bu Parmi.

"Rumah Bu Parmi?" Profesor mengernyit. "Apa yang menarik di sana? Selain Anggrek Bulan pemenang penghargaannya itu?"

Saat itulah Bu Parmi menelepon lagi, kali ini dengan nada yang lebih putus asa dari sebelumnya.

"Kartika! Tolong! Anggrek Bulan saya!" jeritnya. "Ada bintang jatuh kecil aneh yang terus-menerus mengitarinya! Seperti... seperti nyamuk kosmik! Dia mencoba... menyentuhnya!"

Kartika dan Profesor Pijar saling pandang. Sesuatu yang lebih aneh dari sekadar typo kosmik sedang terjadi. Dan entah bagaimana, Anggrek Bulan Bu Parmi yang legendaris berada di pusatnya. Kartika teringat sesuatu yang samar-samar – Bu Parmi pernah bercerita tentang pupuk eksperimental baru yang ia gunakan, sesuatu tentang 'mineral langka dari batuan bulan' yang ia pesan secara online. Mungkinkah?

Sementara itu, di sudut laboratorium, termos kamomil Profesor Pijar terguling tanpa sengaja oleh ekor cicak yang melarikan diri. Teh hangat suam-suam kuku tumpah ke lantai, merembes ke kabel daya laptop. Layar LINTAS KODE berkedip-kedip liar, menampilkan pesan error baru: WARNING: QUANTUM HARMONY COMPROMISED. CELESTIAL RESONANCE UNSTABLE. EXPECT UNPREDICTABLE SPAGHETTIFICATION OF VARIABLES.

Profesor Pijar tidak menyadarinya. Ia terlalu sibuk memikirkan Anggrek Bulan Bu Parmi.

## Termos, Anggrek, dan Solusi Turnip Kosmik

Kekacauan meningkat secara eksponensial. Tanpa 'stabilisasi' dari termos kamomil (atau lebih tepatnya, tanpa efek penyaringan tak sengaja dari paduan logam spesifiknya), compiler LINTAS KODE menjadi benar-benar liar. Sinyal yang dipancarkannya kini tidak hanya menyebabkan typo atau menarik Komet Klepto, tetapi juga menimbulkan gangguan atmosfer yang lebih luas dan absurd.

Malam itu, warga kota disuguhi pemandangan:

  1. Konstelasi Ursa Mayor yang sementara waktu tersusun ulang menjadi logo merek minuman soda terkenal.

  2. Hujan meteor minor yang jatuh dengan pola membentuk nasihat samar seperti "JANGAN LUPA MATIKAN KOMPOR" atau "COBALAH YOGA KAMBING".

  3. Formasi bintang jatuh yang tampak seperti sedang mengantri dengan tertib di atas kantor pajak, sebelum bubar dengan panik saat lampu kantor dimatikan.




Pak Brodjo hampir mengalami krisis birokrasi. Formulirnya tidak cukup untuk mengkategorikan fenomena ini. Ia mulai merancang 'Formulir 88-Psi: Laporan Intervensi Iklan Kosmik Tidak Sah dan/atau Saran Kehidupan Acak dari Luar Angkasa'.

Di tengah kekacauan ini, Kartika fokus pada dua hal: Anggrek Bulan Bu Parmi dan Komet Klepto. Ia mengabaikan Profesor Pijar yang panik mencoba membuat replika termos kamomil menggunakan kaleng susu bekas dan teh celup basi (hasilnya hanya menyebabkan korsleting kecil pada pemanggang roti).

Dengan menggunakan teleskop observatorium yang berdebu dan beberapa perhitungan rumit yang melibatkan hukum Kepler, konstanta Planck, dan resep sambal terasi Bu Asih (untuk kalibrasi gravitasi lokal, tentu saja), Kartika mulai memetakan perilaku Komet Klepto dan 'nyamuk kosmik' yang mengganggu Anggrek Bulan Bu Parmi.

"Prof! Aku menemukannya!" seru Kartika, menggebrak meja hingga tumpukan formulir Pak Brodjo berjatuhan.

Profesor Pijar, yang sedang mencoba berkomunikasi dengan laptop menggunakan seruling bambu, mendongak. "Menemukan apa? Cara baru untuk mengoptimalkan algoritma Random()?"

"Bukan! Komet Klepto dan bintang jatuh pengganggu anggrek itu... mereka satu entitas yang sama!" jelas Kartika. "Dan itu bukan sepenuhnya salah LINTAS KODE!"

Kartika menjelaskan teorinya: Komet Klepto kemungkinan adalah fragmen asteroid kecil alami dengan sifat magnetik atau energetik yang aneh. Sinyal awal LINTAS KODE yang tidak stabil secara tidak sengaja 'membangunkannya' atau menarik perhatiannya. Namun, target utamanya bukanlah benda berkilau acak. Targetnya adalah... Anggrek Bulan Bu Parmi.

"Anggrek itu!" kata Kartika. "Pupuk eksperimental Bu Parmi! Pasti mengandung sesuatu – mungkin isotop langka atau mineral dengan tanda energi unik – yang sangat menarik bagi Komet Klepto ini. Benda-benda berkilau lainnya hanya 'target sampingan' saat ia melintas."

"Jadi," Profesor Pijar memproses informasi itu, matanya berbinar. "LINTAS KODE tidak menciptakan monster pencuri... ia hanya secara tidak sengaja membunyikan bel makan malam kosmik?"

"Tepat," kata Kartika. "Dan hilangnya termos itu memperburuk keadaan. Logamnya pasti secara kebetulan menyaring frekuensi spesifik yang paling menarik bagi Klepto, membuat sinyal kita 'lebih tenang' baginya. Tanpa filter itu, sinyal LINTAS KODE sekarang seperti sirene bagi Klepto, menunjuk langsung ke anggrek."

"Luar biasa!" seru Profesor Pijar. "Bukan kegagalan, tapi penemuan interaksi flora-kosmik yang tak terduga! Ini bisa merevolusi... eh... pertamanan antarplanet!"

"Kita bisa memikirkan revolusi nanti, Prof," potong Kartika. "Sekarang, bagaimana cara kita menghentikan Klepto sebelum ia benar-benar 'menculik' Anggrek Bulan Bu Parmi?"

Mereka tidak bisa begitu saja mematikan LINTAS KODE; sinyalnya sudah terlanjur 'mengunci' perhatian Klepto. Mereka juga tidak bisa menghancurkan anggrek itu (Bu Parmi akan mengamuk). Solusinya harus datang dari LINTAS KODE itu sendiri.

Inspirasi datang dari sumber yang tidak terduga: secangkir teh kamomil dingin yang diminum Profesor Pijar karena putus asa. Sesuatu tentang rasa hambar dan suhu yang salah itu memicu ide di benaknya.

"Aku tahu!" serunya, bergegas kembali ke laptop. "Kita tidak bisa menyuruh Klepto pergi. Kita harus meyakinkannya bahwa anggrek itu tidak menarik lagi!"

Dengan jari-jari yang terbang di atas keyboard, Profesor Pijar menulis beberapa baris kode baru, mengabaikan pesan error yang berkedip-kedip. Kali ini, targetnya bukan bintang jatuh, tapi Anggrek Bulan itu sendiri.
    
    
          PROCEDURE KamuflaseFlora(TargetAnggrek: UniqueBotanicalEntity)
    BEGIN
      VAR SinyalEnergiAsli : EnergySignature = TargetAnggrek.GetCurrentSignature();
      VAR SinyalKamuflase : EnergySignature = GenerateSignature("Sangat_Membosankan_Seperti_Lobak"); 
                                                // Algoritma penyamaran lobak beta.
      
      // Modulasi medan energi lokal di sekitar anggrek.
      // PERINGATAN: Dapat menyebabkan sedikit kerontokan daun atau keinginan tiba-tiba untuk tumbuh di bawah tanah.
      ModulateLocalField(TargetAnggrek.Location, SinyalEnergiAsli, SinyalKamuflase); 
      
      LogInfo("Anggrek berhasil disamarkan sebagai sayuran akar yang tidak menarik."); 
    END;
    
    // Eksekusi kamuflase
    KamuflaseFlora(TargetAnggrek=BuParmi.Anggrek_Bulan_01);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Stellarscript

IGNORE_WHEN_COPYING_END

"Apa yang Profesor lakukan?" tanya Kartika curiga.

"Aku memprogram ulang tanda energi anggrek itu," jelas Profesor Pijar. "Menggunakan LINTAS KODE untuk membuatnya 'terlihat' seperti... yah, lobak yang sangat membosankan bagi sensor Komet Klepto."

Mereka menunggu dengan napas tertahan. Di luar, 'nyamuk kosmik' yang mengitari Anggrek Bulan Bu Parmi tampak ragu-ragu. Ia melambat, berputar beberapa kali seolah mencium bau yang aneh, lalu, dengan semacam ' mengangkat bahu' kosmik, ia melesat pergi, menghilang ke dalam kegelapan malam. Komet Klepto telah kehilangan minat.

Keesokan harinya, Pak Brodjo datang lagi, kali ini membawa formulir baru: Formulir 7-Omega, 'Pernyataan Pemrograman Ulang Flora Intergalaksi dan/atau Penyamaran Sayuran Tak Terduga'. Ia tampak bingung tapi lega karena laporan gangguan visual kosmik telah berhenti.

Bu Parmi juga menelepon, melaporkan bahwa anggreknya baik-baik saja, meskipun daunnya tampak sedikit lebih pucat dan ia bersumpah mendengar suara samar "ingin digali" datang dari potnya.

Kehidupan di sekitar laboratorium perlahan kembali normal, atau setidaknya, versi normal ala Profesor Pijar. Ia kini terobsesi dengan potensi LINTAS KODE untuk berkomunikasi dengan merpati. Kartika mendapatkan kenaikan gaji kecil, yang mungkin cukup untuk menutupi biaya terapi yang ia perlukan setelah insiden ini.

Malam itu, saat Kartika sedang membereskan sisa-sisa kekacauan, ia melihat kilatan samar di langit malam, tepat di atas rumah Bu Parmi. Sebuah bintang jatuh kecil, ragu-ragu, membentuk dua kata sebelum menghilang:

**M A A F ?**

Kartika tersenyum tipis. Mungkin ada harapan untuk kesopanan kosmik, pikirnya. Setidaknya sampai Profesor Pijar mencoba mengajari merpati cara menulis puisi dengan LINTAS KODE.

---

**Illustration:** "A slightly chaotic observatory dome perched precariously atop a bustling Indonesian street food stall (warung pecel). Inside, a man with mismatched socks (Profesor Pijar) frantically types on an old laptop connected by wires to a dented silver thermos flask. Next to him, a weary-looking woman (Kartika) facepalms while looking at a complex star chart drawn on pizza boxes. Outside the cracked window, tiny shooting stars are forming the misspelled words 'S E L A M T U L A N G T H U N' above a neighbor's prize-winning orchid, while another tiny shooting star is actively stealing a shiny hubcap from a parked car below. The overall style is whimsical, detailed, and slightly absurd."
