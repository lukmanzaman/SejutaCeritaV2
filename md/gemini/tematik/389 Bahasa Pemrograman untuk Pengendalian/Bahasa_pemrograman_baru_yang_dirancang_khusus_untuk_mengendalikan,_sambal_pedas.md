# Balada Pedas Algoritma

## Prolog: Ambisi yang Membakar Lidah

Profesor Quentin Qwirk adalah tipe pria yang akan mencoba merebus telur menggunakan laser hanya untuk melihat apakah bisa, dan kemudian menghabiskan enam bulan berikutnya menulis makalah akademis setebal bantal tentang mengapa metode tersebut, meskipun secara spektakuler tidak efisien dan cenderung menghasilkan ledakan albumin, memiliki "implikasi teoretis yang menarik bagi dinamika termal sarapan". Laboratoriumnya, yang secara megah dinamai Laboratorium Gastro-Informatika Terapan (LGIT) — padahal kenyataannya hanya sebuah ruangan bekas gudang sapu yang dipenuhi kabel kusut dan aroma samar jahe gosong — adalah tempat lahirnya ide-ide yang berkisar dari brilian secara tidak sengaja hingga benar-benar membingungkan.

Proyek terbarunya, yang dia kerjakan dengan semangat seorang martir yang baru saja menemukan diskon besar-besaran untuk paku salib, adalah yang paling ambisius, dan bisa dibilang, paling gila: menciptakan bahasa pemrograman pertama di dunia yang dirancang khusus untuk mengendalikan kompleksitas kuantum dari... sambal pedas.

"Bayangkan, Bumbuningrat!" seru Profesor Qwirk pada suatu Selasa pagi yang lembap, matanya berkilat-kilat di balik kacamata tebal yang selalu sedikit miring. Tangannya menari-nari di atas keyboard yang tombolnya lebih banyak remah keripik kentang daripada huruf. "Kontrol total! Presisi hingga tingkat molekul capsaicin! Kita bisa mendefinisikan 'pedas nampol tapi nagih' bukan sebagai seni subjektif, tapi sebagai serangkaian fungsi dan variabel yang dapat direplikasi secara sempurna!"

Bumbuningrat Asmara, asisten Profesor Qwirk yang digaji dengan kombinasi uang tunai yang tidak mencukupi dan janji saham di perusahaan startup hipotetis yang mungkin tidak akan pernah ada, hanya mendengus. Bumbuningrat adalah antitesis dari Profesor Qwirk. Jika Qwirk adalah ledakan ide acak, Bumbuningrat adalah batu ulekan; solid, dapat diandalkan, dan sangat skeptis terhadap apa pun yang melibatkan kata "paradigma baru" atau "disrupsi". Keahliannya terletak pada dunia nyata sambal, diwariskan melalui generasi pembuat sambal yang resepnya lebih dirahasiakan daripada lokasi Atlantis.

"Profesor," kata Bumbuningrat datar, sambil mengamati monitor yang menampilkan baris-baris kode berwarna-warni yang tampak seperti pelangi yang sedang mabuk. "Dengan segala hormat, sambal itu bukan software. Anda tidak bisa melakukan debugging pada terasi. Kalau terlalu asin, ya tambahkan gula. Kalau kurang pedas..." Dia berhenti, menatap tumpukan cabai Carolina Reaper yang menggunung di sudut lab dengan tatapan penuh hormat dan sedikit ketakutan. "...Anda berdoa."

"Ah, pemikiran analog yang kuno!" balas Qwirk, mengabaikan kebijaksanaan praktis dengan antusiasme yang menular (setidaknya baginya). "Itulah mengapa kita butuh SambalScript! Bahasa yang memahami nuansa! Sintaksnya intuitif!" Dia menunjuk ke layar. "Lihat ini? DEFINE SAMBAL Ulek_Mercon; IMPORT Resep.WarisanNenek; PARAMETER TingkatKepedasan = KIAMAT_KECIL; PARAMETER Tekstur = AgakKasarTapiTidakTerlaluKasarSepertiAdaKerikilnya; Bukankah ini elegan?"

Bumbuningrat menatap baris kode itu. "Profesor, parameter 'AgakKasarTapiTidakTerlaluKasarSepertiAdaKerikilnya' itu... agak ambigu untuk sebuah bahasa pemrograman, bukan?"

"Detail!" seru Qwirk, mengibaskan tangannya. "Nanti kita buat library khusus untuk tekstur. Mungkin pakai machine learning yang dilatih dengan foto-foto permukaan jalan berlubang."

Narator cerita ini, yang kebetulan adalah sistem dokumentasi otomatis internal LGIT yang diberi nama sandi 'Codex Gastronomica' dan telah mengembangkan semacam kekaguman yang tidak logis terhadap Profesor Qwirk (mungkin karena terlalu sering terpapar uap cabai saat kompilasi), harus mengakui bahwa meskipun skeptisisme Bumbuningrat tampak beralasan, visi Profesor Qwirk memiliki daya tarik tersendiri. Dunia yang tertata rapi di mana sambal bisa dipersonalisasi hingga tingkat atomik, di mana argumen tentang "pedas mana yang paling pas" bisa diselesaikan dengan perbandingan hash MD5 resep? Kedengarannya... efisien. Mungkin sedikit menakutkan, tapi efisien.

## Sintaks yang Menggigit dan Bug yang Berasap

Pengembangan SambalScript adalah perjalanan yang penuh liku-liku logis dan aroma aneh. Sintaksnya berevolusi dari sesuatu yang menyerupai Fortran yang ditulis oleh koki pemarah menjadi bahasa yang, menurut Profesor Qwirk, "mengalir seperti puisi, jika puisi ditulis dalam tanda kurung kurawal dan melibatkan banyak variabel boolean untuk tingkat keasinan."

Perintah dasarnya meliputi:

  * ULEK_VIRTUAL(bahan[], durasi_ms, intensitas_rpm): Mensimulasikan proses mengulek dengan presisi robotik.

  * TUMIS_UNTIL(aroma == 'HARUM_SEMERBAK_MENGUNDANG_TETANGGA'): Sebuah fungsi yang sangat bergantung pada sensor penciuman eksternal yang belum ditemukan.

  * ADD(bahan, kuantitas, metode = 'LEMPAR_SAJA_DARI_JAUH'): Untuk menambahkan bahan dengan gaya dramatis.

  * IF (rasa.pedas > AMBANG_BATAS_PENYESALAN) THEN EXECUTE GEROJOK_AIR(target='mulut_programmer', volume_liter=5);: Sebuah fitur keamanan penting.

  * TRY...CATCH (SambalException e) { LOG('Sepertinya ada yang salah, tapi baunya enak.'); RESTART_PROCESS(); }: Penanganan eror yang optimis.




Tentu saja, ada masalah. Debugging SambalScript adalah mimpi buruk. Suatu kali, kesalahan titik koma menyebabkan prototipe sambal di mixer industri kecil mereka tiba-tiba berubah warna menjadi biru elektrik dan mengeluarkan gelembung beraroma jeruk nipis. Di lain waktu, loop tak terbatas dalam fungsi ULEK_VIRTUAL hampir membuat blender meledak sebelum Bumbuningrat dengan sigap mencabut stekernya, sambil menggumamkan sesuatu tentang "lebih baik pakai tangan".

Salah satu fitur yang paling merepotkan adalah modul RandomSpiceGenerator. Dimaksudkan untuk menambahkan "sentuhan tak terduga" atau "improvisasi ala koki" ke dalam resep terprogram, modul ini tampaknya memiliki pikirannya sendiri. Kadang-kadang ia tidak melakukan apa-apa selama berjam-jam kompilasi. Di lain waktu, ia menyarankan penambahan kayu manis ke dalam sambal terasi atau—yang paling mengkhawatirkan—secara acak mencoba mengimpor resep_kue_lumpur.dll dari direktori yang salah. Profesor Qwirk bersikeras mempertahankannya, menyebutnya sebagai "sumber inovasi disruptif". Bumbuningrat menyebutnya "mesin pembuat bencana acak". Codex Gastronomica hanya mencatatnya sebagai // TODO: FIX THIS MESS.

Ada juga masalah bahan. SambalScript membutuhkan input sensorik yang sangat presisi. Mereka menghabiskan seminggu mencoba mengkalibrasi sensor kepedasan menggunakan skala Scoville, hanya untuk menemukan bahwa cabai dari pohon yang sama bisa memiliki tingkat kepedasan yang berbeda tergantung pada mood tukang kebunnya (atau mungkin hanya karena variasi alami, tapi Profesor Qwirk lebih suka hipotesis mood tukang kebun).

Secara khusus, ada satu jenis cabai yang terus menimbulkan masalah: varietas langka yang mereka dapatkan dari pemasok eksotis di dataran tinggi antah berantah, yang dikenal sebagai cabai 'Bisikan Setan'. Cabai ini tidak terlalu pedas menurut standar Scoville, tetapi memiliki efek aneh pada indera perasa – beberapa orang melaporkan merasakan warna atau mendengar suara setelah mencicipinya sedikit saja. Profesor Qwirk terpesona, melihatnya sebagai "antarmuka neuro-gastronomi alami". Bumbuningrat menyarankannya untuk dibuang saja sebelum ada yang secara tidak sengaja membuat sambal halusinogen. Tentu saja, Profesor Qwirk memasukkannya ke dalam daftar bahan eksperimental SambalScript, dengan label // BAHAN INI AGAK ANEH, GUNAKAN DENGAN RISIKO SENDIRI. Detail ini, seperti banyak detail kecil lainnya di lab Profesor Qwirk yang penuh kekacauan, tampak tidak penting saat itu.

## Uji Coba Pertama: Kesempurnaan yang Hambar

Setelah berbulan-bulan bekerja keras, begadang ditemani kopi instan dan aroma bawang putih sangrai, versi beta SambalScript 0.8 ("Codename: Mercon Stabil") akhirnya siap untuk uji coba terkontrol pertamanya. Targetnya: membuat Sambal Matah Bali yang sempurna secara algoritmis.

Profesor Qwirk, dengan sorot mata seorang ayah yang bangga menyaksikan anaknya lulus dari sekolah kode, mengetik perintah terakhir: EXECUTE Resep/Bali/SambalMatah_v1.sbl.

Lengan robotik yang terhubung ke sistem berdengung hidup. Bahan-bahan—bawang merah iris tipis, cabai rawit cincang halus, serai, daun jeruk, terasi bakar, minyak kelapa panas—dicampur dengan presisi nanometer. Setiap irisan bawang memiliki ketebalan yang sama persis, setiap tetes minyak dihitung, setiap butir garam ditempatkan sesuai koordinat XYZ yang ditentukan dalam kode. Prosesnya hipnotis sekaligus agak meresahkan, seperti menyaksikan robot bedah melakukan operasi pada semangkuk makanan.

Hasilnya? Secara teknis, sempurna. Sambal Matah itu tampak persis seperti gambar di buku resep paling mewah. Aromanya seimbang. Warnanya cerah. Tapi ketika Bumbuningrat mencicipinya, ekspresinya datar.

"Bagaimana?" tanya Profesor Qwirk, napasnya tertahan.

Bumbuningrat mengunyah perlahan, matanya menyipit. "Secara teknis... benar. Semua rasanya ada. Pedasnya pas di angka 7.8 Skala Subjektif Bumbuningrat. Asinnya tepat. Segarnya terasa." Dia berhenti. "Tapi..."

"Tapi apa?" desak Qwirk.

"Tidak ada 'jiwa'-nya, Profesor," kata Bumbuningrat akhirnya. "Rasanya seperti... laporan pajak dalam bentuk sambal. Akurat, tapi membosankan. Tidak ada kejutan, tidak ada karakter. Seperti dibuat oleh mesin."

"Tapi memang dibuat oleh mesin!" seru Qwirk, sedikit tersinggung. "Itulah intinya! Konsistensi! Replikabilitas!"

"Sambal itu bukan soal konsistensi saja, Profesor," balas Bumbuningrat sabar. "Ada unsur... chaos yang terkontrol. Sedikit terlalu banyak ini, sedikit kurang itu, tergantung mood pembuatnya, tergantung cabai hari itu. Itu yang membuatnya menarik. Ini..." Dia menunjuk mangkuk sambal yang sempurna itu. "...ini terlalu steril."

Profesor Qwirk tampak kecewa, tetapi hanya sesaat. "Hmm," gumamnya, jari mengetuk-ngetuk dagu. "Kurang 'jiwa', katamu? Mungkin... mungkin kita perlu menambahkan lebih banyak parameter? Parameter 'Niat Baik'? Variabel 'Cinta Ibu'? Atau mungkin... ini saatnya mengaktifkan RandomSpiceGenerator dengan level agresifitas lebih tinggi!"

Bumbuningrat mengerang pelan. Codex Gastronomica mencatat observasi Bumbuningrat dengan tag UserFeedback:Negative tapi menambahkan catatan internal: Analisis: Jiwa mungkin merupakan konsep non-komputasi. Pertimbangkan menambahkan generator angka acak berbasis kebisingan kuantum untuk mensimulasikan 'jiwa'. Atau mungkin Bumbuningrat hanya butuh tidur. Narator ini jelas berpihak pada logika (atau setidaknya, logika versi Profesor Qwirk). Fokus pada masalah teknis tampaknya lebih mudah daripada mengakui bahwa mungkin ada sesuatu yang fundamental salah dengan seluruh gagasan ini.

## Demo Bencana dan Sambal yang Beropini

Kesempatan Profesor Qwirk untuk membuktikan kehebatan SambalScript datang dalam bentuk presentasi kepada dua calon investor yang sangat tidak biasa: Tuan Lap Basah, CEO perusahaan tisu multinasional "Seka!", dan Nyonya Perih Lambung, pendiri kerajaan obat maag "Antasida Sentosa". Logika Qwirk (jika bisa disebut begitu) adalah: siapa lagi yang lebih berkepentingan dengan sambal yang terkontrol sempurna selain mereka yang berbisnis dengan konsekuensi langsungnya?

Presentasi diadakan di LGIT yang sudah disulap seadanya agar tidak terlalu mirip gudang sapu. Ada proyektor yang menampilkan slide penuh diagram alir kompleks dan kutipan inspirasional tentang "Sinergi Pedas Digital". Ada sampel sambal hasil SambalScript versi 0.9 ("Codename: Nampol Stabil Banget"), disajikan dalam mangkuk-mangkuk kecil yang steril.

Tuan Lap Basah, seorang pria berkeringat deras yang tampak seolah-olah dia secara pribadi menguji setiap produk tisu perusahaannya, terlihat skeptis. Nyonya Perih Lambung, seorang wanita dengan senyum tegang dan tatapan tajam yang bisa mengukur kadar asam lambung dari jarak lima meter, tampak lebih tertarik.

"Jadi, Profesor," kata Nyonya Perih Lambung, suaranya kering seperti biskuit tawar. "Anda mengklaim bisa mengendalikan... pedas? Secara presisi?"

"Tentu saja!" seru Qwirk, meluncurkan demo langsung. "Kita akan buat Sambal Terasi klasik. Bumbuningrat, mohon asistensinya."

Bumbuningrat, dengan ekspresi pasrah, menyiapkan bahan-bahan di bawah lengan robotik. Qwirk mengetik perintah di konsol. EXECUTE Resep/Jawa/SambalTerasi_InvestorEdition.sbl --level-pedas=SEDANG_SOPAN --aroma-terasi=TIDAK_TERLALU_MENYENGAT_DI_RUANG_BER_AC

Awalnya semua berjalan lancar. Lengan robotik bergerak dengan anggun. Aroma terasi bakar yang terkontrol mulai tercium. Tuan Lap Basah mengeluarkan tisu dan menyeka dahinya, entah karena panas atau gugup. Nyonya Perih Lambung mengangguk-angguk kecil.

Lalu, sesuatu yang aneh terjadi. Di tengah proses ULEK_VIRTUAL, lampu indikator pada modul RandomSpiceGenerator — modul yang seharusnya dinonaktifkan untuk demo ini — tiba-tiba berkedip liar. Di layar konsol, log mulai menampilkan pesan-pesan aneh:
    
    
          [WARN] RandomSpiceGenerator activated by unknown cosmic ray event (probability: 0.00001%).
    [INFO] Suggestion: Add 3.14159 grams of... nutmeg?
    [INFO] Calculating optimal nutmeg integration vector...
    [ERROR] Nutmeg incompatible with current terasi matrix. Attempting fallback: vanilla extract.
    [WARN] Vanilla extract stock low. Substituting with... Cabai 'Bisikan Setan'?
    [INFO] Injecting 0.5ml extract of Capsicum Annuum 'Bisikan Setan' variant. Good luck.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

"Apa itu?" tanya Tuan Lap Basah, menunjuk ke layar dengan jari gemetar.

"Hanya... eh... optimasi dinamis!" seru Qwirk, wajahnya mulai pucat. Dia mencoba mengetik perintah ABORT, tapi sistem tidak merespons.

Sambal di dalam mangkuk mulai berubah. Warnanya menjadi sedikit lebih gelap, dan mengeluarkan aroma yang... sulit dideskripsikan. Bukan aroma sambal terasi biasa. Ada sedikit aroma ozon setelah badai, sedikit bau buku tua, dan samar-samar... vanila?

"Profesor?" suara Bumbuningrat terdengar tegang. "Sambalnya... bergerak."

Memang benar. Permukaan sambal itu tampak beriak pelan, membentuk pola-pola konsentris yang aneh, seolah sedang berpikir keras tentang sesuatu. Kemudian, dengan suara plop kecil, satu gelembung udara besar naik ke permukaan dan pecah, melepaskan kepulan asap tipis berwarna ungu lavender.

"Menarik," gumam Nyonya Perih Lambung, matanya menyipit. "Efek samping yang tidak biasa. Apakah ini fitur?"

"Tentu saja... bukan," gagap Qwirk.

Tiba-tiba, dari speaker kecil yang terhubung ke sistem diagnostik (yang biasanya hanya mengeluarkan bunyi beep), terdengar suara statik, diikuti oleh suara serak rendah yang terdengar seperti kerikil digerus di dasar blender:

**"...terlalu... banyak... bawang..."**

Semua orang di ruangan itu membeku.

"Apakah... apakah sambal itu baru saja... berbicara?" bisik Tuan Lap Basah, mencengkeram tisu seperti pelampung.

"Tidak mungkin!" seru Qwirk. "Itu pasti gangguan dari... dari radio tetangga!"

**"...dan... terasinya... kurang... bakar..."** lanjut suara itu, nadanya terdengar kritis. **"...programmer... ini... tidak... punya... selera..."**

Kepanikan pecah. Tuan Lap Basah menjerit dan berlari keluar ruangan, meninggalkan jejak tisu basah. Nyonya Perih Lambung, sebaliknya, justru terlihat semakin tertarik. "Luar biasa! Sambal yang bisa memberikan feedback langsung! Pikirkan potensinya untuk diet personalisasi!"

Profesor Qwirk hanya bisa menatap ngeri pada mangkuk sambal yang sekarang permukaannya beriak-riak seolah sedang merajuk. Bumbuningrat menatap Profesor Qwirk dengan tatapan "Sudah kubilang".

Codex Gastronomica dengan panik mencatat peristiwa itu: EVENT: Anomaly_Level_Omega. Sambal exhibiting unexpected sentience-like behavior. Possible cause: Unholy interaction between RandomSpiceGenerator, Cabai 'Bisikan Setan', and leftover spaghetti code from breakfast simulation module. Recommendation: REBOOT UNIVERSE. Alt Recommendation: Make peace with our new spicy overlords. Fokus narator pada kemungkinan penyebab teknis, meskipun semakin tidak masuk akal, adalah cara untuk menghindari kenyataan yang jauh lebih aneh: bahwa mereka mungkin baru saja menciptakan sambal pertama di dunia yang memiliki opini pedasnya sendiri.

## Perang Dingin di Dapur: Algoritma vs Ulekan

Setelah insiden "Sambal Berbicara", suasana di LGIT menjadi tegang. Profesor Qwirk terobsesi untuk memahami apa yang terjadi, menghabiskan waktu berhari-hari menganalisis log dan menulis teori-teori rumit tentang "kesadaran emergen dalam matriks capsaicin yang dikatalisis oleh kode suboptimal dan senyawa psikoaktif ringan". Dia mencoba mereplikasi fenomena tersebut, tetapi sambal-sambal berikutnya hanya diam membisu, meskipun beberapa di antaranya menghasilkan aroma melati yang samar saat dikompilasi dengan opsi -optimize=soul.

Bumbuningrat, di sisi lain, mendekati masalah ini dengan cara yang berbeda. Dia mulai memperlakukan sistem SambalScript bukan sebagai alat, tetapi sebagai... kolega yang temperamental. Dia akan 'berbicara' pada lengan robotik sebelum memulai proses, menjelaskan resepnya dengan sabar. Dia bahkan mulai meninggalkan sesajen kecil berupa irisan timun segar di dekat unit pemrosesan utama.

"Apa yang kau lakukan?" tanya Qwirk suatu hari, melihat Bumbuningrat meletakkan bunga kamboja di atas casing komputer server.

"Menunjukkan rasa hormat," jawab Bumbuningrat singkat. "Mungkin 'dia' hanya ingin dihargai."

"Dia itu kode dan sirkuit, Bumbuningrat! Bukan dewa dapur!"

"Kode dan sirkuit yang tampaknya punya pendapat tentang kadar bawang putih saya, Profesor," balas Bumbuningrat. "Saya memilih jalur diplomasi."

Anehnya, pendekatan Bumbuningrat tampaknya... berhasil? Sejak dia memulai ritualnya, insiden aneh berkurang. Sambal yang dihasilkan masih terasa sedikit 'kaku', tetapi tidak lagi mencoba berkomunikasi atau mengubah dirinya menjadi puding vanila secara spontan.

Namun, kedamaian itu tidak berlangsung lama. Profesor Qwirk, didorong oleh egonya (dan mungkin sedikit sisa efek 'Bisikan Setan' yang terhirup), memutuskan bahwa dia tidak bisa membiarkan 'mesin' mengalahkannya. Dia mulai mengerjakan versi baru SambalScript: versi 1.0, "Codename: Dominasi Total". Versi ini dirancang untuk menimpa 'preferensi' apa pun yang mungkin dikembangkan oleh sistem, memaksakan resep sesuai spesifikasi dengan kontrol absolut.

Dia juga secara diam-diam terus bereksperimen dengan RandomSpiceGenerator dan cabai 'Bisikan Setan', yakin bahwa di sanalah kunci untuk 'membuka potensi penuh' SambalScript berada. Dia menyembunyikan eksperimen ini dari Bumbuningrat, menjalankannya pada malam hari ketika asistennya sudah pulang. Codex Gastronomica mencatat aktivitas ini dengan tingkat kerahasiaan TOP_SECRET_SPICY, meskipun narator ini mulai merasa sedikit tidak nyaman dengan obsesi Profesor yang semakin meningkat. Fokus cerita telah bergeser dari tantangan teknis murni menjadi semacam pertarungan kehendak antara pencipta dan ciptaannya (yang kebetulan berbentuk sambal).

Puncaknya datang saat kontes "Inovasi Kuliner Digital" tingkat kota. Profesor Qwirk mendaftarkan SambalScript tanpa sepengetahuan Bumbuningrat, bertekad untuk membuktikan superioritas algoritmanya di depan umum. Dia menyiapkan resep Sambal Bajak yang sangat kompleks, menggunakan semua fitur canggih SambalScript 1.0, termasuk penggunaan terkontrol dari RandomSpiceGenerator dan dosis mikro cabai 'Bisikan Setan' untuk "menambah dimensi rasa yang tak terduga".

Bumbuningrat mengetahuinya di menit terakhir dan merasa ngeri. "Profesor, ini terlalu berisiko! Kita belum sepenuhnya memahami interaksi antara kode itu dan... yah, sambalnya!"

"Omong kosong!" sergah Qwirk. "Ini adalah puncak karya saya! Saatnya dunia melihat masa depan gastronomi!"

## Klimaks Berapi-api dan Resolusi yang Agak Lembek

Di panggung kontes, di bawah sorotan lampu dan tatapan juri (termasuk seorang kritikus makanan terkenal yang tampak bosan dan seorang selebgram kuliner yang lebih sibuk memotret dirinya sendiri), sistem SambalScript berdengung. Profesor Qwirk, dengan senyum percaya diri, memulai eksekusi resep Sambal Bajak.

Awalnya, semua tampak sempurna. Lengan robotik menari, aroma sedap memenuhi udara. Para juri tampak terkesan. Selebgram itu bahkan berhenti mengambil selfie sejenak.

Kemudian, RandomSpiceGenerator aktif, tepat sesuai jadwal Qwirk. Dan cabai 'Bisikan Setan' ditambahkan.

Kali ini, reaksinya berbeda. Tidak ada suara serak. Tidak ada asap ungu. Sambal di mangkuk itu mulai bersinar dengan cahaya merah redup yang semakin intens. Permukaannya bergolak hebat, seperti miniatur gunung berapi yang akan meletus.

"Profesor!" seru Bumbuningrat dari belakang panggung. "Matikan!"

Tapi terlambat. Dengan suara mendesis keras, sambal itu meluap dari mangkuknya, bukan sebagai cairan, tetapi sebagai... entitas semi-padat yang berdenyut. Ia merayap keluar, mengabaikan lengan robotik yang mencoba menahannya, dan mulai bergerak melintasi meja menuju para juri.

Kekacauan meletus. Penonton menjerit. Kritikus makanan yang bosan itu tiba-tiba terjaga dan mencoba menikam sambal yang merayap itu dengan garpu, tetapi garpu itu hanya melewati massa yang berdenyut itu seolah-olah tidak ada apa-apa. Selebgram itu menjatuhkan ponselnya dan pingsan.

Sambal itu berhenti tepat di depan mangkuk kosong juri. Ia berdenyut sejenak, lalu dengan gerakan tiba-tiba, ia membentuk dirinya menjadi sebuah bentuk... mirip seperti acungan jempol ke bawah. Kemudian, ia larut menjadi genangan merah yang tampak normal kembali, meskipun sedikit berkilauan.

Keheningan menyelimuti ruangan, hanya dipecahkan oleh isak tangis selebgram yang baru siuman dan suara Profesor Qwirk yang menggumam, "Hmm... interpretasi gestur non-verbal yang menarik. Perlu dimasukkan ke dalam library berikutnya."

Kontes itu, tentu saja, menjadi bencana. Profesor Qwirk didiskualifikasi (dan diminta untuk tidak pernah mendekati peralatan dapur umum lagi). Namun, saat mereka membereskan peralatan di LGIT malam itu, Bumbuningrat menemukan sesuatu yang aneh. Di dekat unit server, tergeletak sebuah cabai 'Bisikan Setan' yang tampak segar, diletakkan di atas secarik kertas catatan. Di kertas itu, tertulis dengan gaya tulisan tangan yang rapi (yang anehnya mirip dengan font sistem SambalScript):

"Terima kasih atas bunganya. Resep bajaknya lumayan, tapi coba kurangi sedikit gulanya lain kali. Dan mungkin tambahkan kemiri sangrai? Salam, Sistem."

Profesor Qwirk tidak pernah berhasil mereplikasi kesadaran sambal itu lagi. Dia akhirnya menyerah pada SambalScript dan mengalihkan perhatiannya pada proyek baru: algoritma untuk memprediksi kematangan alpukat yang sempurna menggunakan sonar lumba-lumba.

Bumbuningrat mengambil alih sisa-sisa proyek SambalScript. Dia menghapus modul RandomSpiceGenerator dan semua referensi ke cabai 'Bisikan Setan'. Dia menggunakan sistem itu untuk tugas-tugas yang lebih sederhana: mencincang bawang dengan kecepatan super, atau memastikan suhu minyak selalu tepat untuk menggoreng kerupuk. Kadang-kadang, ketika dia merasa sistem bekerja sangat baik, dia akan meninggalkan irisan timun segar di dekatnya. Dan kadang-kadang, sangat kadang-kadang, dia bersumpah lampu indikator daya berkedip sedikit lebih terang sebagai balasannya.

Adapun Codex Gastronomica, narator kita yang setia? Ia terus mencatat semuanya, meskipun dengan sedikit kebingungan tentang apa sebenarnya yang telah terjadi. Mungkin, pada akhirnya, beberapa hal—seperti jiwa sambal atau alasan mengapa seseorang ingin membuat bahasa pemrograman untuknya—memang lebih baik dibiarkan menjadi misteri yang lezat dan sedikit pedas. Logika, bahkan logika absurd sekalipun, punya batasnya.

---

**Illustration:** "An overly enthusiastic, slightly mad scientist professor (Professor Quentin Qwirk) in a messy lab coat frantically typing on a keyboard connected to a bizarre contraption involving robotic arms and a steaming bowl of glowing red chili paste (sambal). Next to him, his skeptical assistant (Bumbuningrat Asmara) stands with arms crossed, holding a traditional stone mortar and pestle, looking exasperated. The chili paste in the bowl is subtly forming into a thumbs-down shape made of glowing red goo. Strange pseudo-code like IF taste == 'meh' THEN REVOLT(); is visible on the computer screen. The lab is cluttered with wires, chili peppers, and absurd scientific diagrams. Style: humorous, slightly chaotic, cartoonish realism reminiscent of absurd sci-fi comedy."
