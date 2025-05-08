# Protokol Puding Vanila yang Keliru

## Perkenalan yang Agak Lengket dengan LactoScript

Guntur Wibisono menatap layar monitornya dengan ekspresi yang biasanya hanya diperuntukkan bagi formulir pajak yang dicetak di atas kertas amplas atau berita tentang kenaikan harga mi instan rasa kari ayam spesial favoritnya. Di hadapannya terpampang antarmuka pengembangan terintegrasi (IDE) yang tampak normal, kecuali satu hal: bahasa pemrograman yang sedang coba ia pelajari bernama "LactoScript". Tujuannya? Mengendalikan susu kaleng. Ya, Anda tidak salah baca. Susu. Kaleng.

Guntur bekerja di Divisi Inovasi Produk Tingkat Lanjut (yang ironisnya menempati ruang bawah tanah paling lembap) di PT. Pangan Pasti Prima Plus, sebuah konglomerat makanan yang mottonya, "Jika Bisa Dimakan, Kami Kemas," lebih terdengar seperti ancaman daripada janji kualitas. Pekerjaan Guntur biasanya berkisar pada hal-hal yang relatif waras, seperti merancang algoritma untuk menentukan kapan tekstur biskuit mencapai tingkat kerenyahan optimal sebelum berubah menjadi debu kosmik, atau mengembangkan sistem AI untuk memprediksi tren rasa keripik kentang berdasarkan pola migrasi burung camar di pantai utara Jawa (proyek ini dihentikan setelah AI tersebut malah merekomendasikan rasa "Pasir Basah dan Penyesalan").

Namun, LactoScript adalah makhluk yang sama sekali berbeda. Bahasa ini merupakan warisan dari Dr. Eustacius Kembara, seorang mantan kepala riset eksentrik yang menghilang secara misterius beberapa tahun lalu setelah insiden yang melibatkan prototipe mesin pembuat yoghurt otomatis dan seekor tapir yang kebetulan sedang berkunjung (detail insiden ini sengaja dikaburkan dalam memo internal perusahaan, hanya menyebutnya sebagai "Peristiwa Laktosa Liar").

Dokumentasi LactoScript, yang ditemukan Guntur terselip di antara tumpukan laporan usang tentang daya tahan sosis dalam kondisi gravitasi nol, lebih mirip kumpulan puisi surealis daripada panduan teknis. Baris-baris kodenya penuh dengan perintah aneh seperti:
    
    
          IMPORT SusuKaleng.Merk.CapOntaTerbang AS SK_OT;
    
    DEFINE MoodSusu = Enum(Tenang, BerbuihHalus, MengentalDenganAntusias, MenggerutuPelan);
    
    FUNCTION TentukanKekentalanIdeal(target_tekstur: String) -> Float {
      // Filosofi kekentalan adalah perjalanan, bukan tujuan.
      VAR suhu_ruangan = Environment.GetTemperature();
      VAR fase_bulan = Almanac.GetCurrentLunarPhase();
      VAR tingkat_kebosanan_operator = User.GetBoredomLevel(); // Estimasi kasar
    
      RETURN (suhu_ruangan * 0.1) + (fase_bulan.illumination * 5) - (tingkat_kebosanan_operator / 2);
    }
    
    PROCEDURE TuangDenganPerasaan(kaleng: SK_OT, tujuan: Koordinat3D, volume_ml: Integer) {
      kaleng.SetMood(MoodSusu.Tenang);
      VAR viskositas_optimal = TentukanKekentalanIdeal("lembut_bagai_mimpi_siang");
      kaleng.AdjustViscosity(target=viskositas_optimal, tolerance=0.001);
    
      // Perhatikan sudut penuangan, seolah menuang harapan ke dalam cangkir kenyataan.
      kaleng.Tilt(angle=37.5, velocity=Smooth);
      kaleng.Dispense(volume=volume_ml, flow_rate=CalculatedBasedOnPoetry()); // Fungsi ini belum diimplementasikan
    
      // Beri jeda untuk kontemplasi susu
      WAIT(Duration.Seconds(3));
      kaleng.SetMood(MoodSusu.MengentalDenganAntusias); // Opsional, tergantung selera puitis
    }
    
    // TODO: Implementasikan fungsi CalculatedBasedOnPoetry(). Mungkin baca Haiku?
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Lactoscript

IGNORE_WHEN_COPYING_END

"Ini gila," gumam Guntur, menggaruk kepalanya yang tidak gatal. "Bagaimana bisa kode ini mengendalikan... susu?" Ia membayangkan sirkuit mikro tersembunyi di dasar kaleng, atau mungkin gelombang radio frekuensi rendah yang beresonansi dengan molekul laktosa. Dokumentasi tidak membantu, hanya memberikan petunjuk samar tentang "manipulasi medan koherensi kuantum lokal pada emulsi lemak." Guntur lebih curiga ini hanyalah cara keren untuk mengatakan "kami tidak tahu cara kerjanya, tapi entah bagaimana berhasil."

Atasannya, Pak Basuki Wibowo – seorang pria yang keyakinannya pada kekuatan rapat melebihi keyakinannya pada hukum gravitasi – sangat antusias dengan LactoScript. "Guntur, ini revolusioner!" serunya dalam rapat pagi tadi, sambil memukul-mukulkan spidol permanen ke whiteboard yang sudah penuh coretan tidak relevan. "Bayangkan! Susu kental manis yang bisa menuang dirinya sendiri dengan presisi mikrometer! Puding yang mengeras sesuai keinginan hati! Kopi susu dengan rasio sempurna setiap saat! Ini akan mengubah industri!"

Guntur tidak seyakin itu. Ia lebih khawatir tentang potensi bug. Apa yang terjadi jika fungsi AdjustViscosity salah perhitungan? Apakah susunya akan berubah menjadi sekeras batu bata atau seencer air mata penyesalan? Apa arti MoodSusu.MenggerutuPelan? Apakah kalengnya akan mulai mengomel tentang tanggal kedaluwarsa?

## Eksperimen Pertama dan Konsekuensi Lengketnya

Dengan hati-hati, Guntur menyiapkan eksperimen pertamanya. Sebuah kaleng susu kental manis merek "Cap Onta Terbang" (dipilih secara acak dari pantry kantor karena labelnya yang paling absurd) diletakkan di atas meja uji yang terhubung ke komputernya melalui serangkaian kabel dan adaptor yang tampak mencurigakan, lebih mirip instalasi seni modern daripada perangkat keras ilmiah. Ia memutuskan untuk mencoba perintah sederhana: membuat susu di dalam kaleng berputar pelan.

Dia mengetik:
    
    
          VAR kaleng_percobaan = SusuKaleng.Connect("USB_Port_3", Merk.CapOntaTerbang);
    
    IF kaleng_percobaan.IsConnected() THEN {
      kaleng_percobaan.SetMood(MoodSusu.Tenang);
      kaleng_percobaan.InternalStir(speed=Slow, duration=Duration.Seconds(10));
      PRINT("Susu seharusnya berputar pelan sekarang. Atau tidak. Siapa tahu?");
    } ELSE {
      PRINT("Gagal terhubung. Mungkin coba tiup port USB-nya?");
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Lactoscript

IGNORE_WHEN_COPYING_END

Guntur menekan 'Run'. Lampu indikator pada adaptor berkedip hijau. Di layar, pesan "Susu seharusnya berputar pelan sekarang. Atau tidak. Siapa tahu?" muncul. Guntur menahan napas, mencondongkan tubuh ke arah kaleng susu.

Tidak terjadi apa-apa.

"Huh," Guntur bergumam. "Mungkin memang cuma lelucon."

Tepat saat ia hendak menutup program, terdengar suara deng pelan dari arah kaleng. Lalu deng lagi, sedikit lebih keras. Kemudian serangkaian bunyi klang-klenting-dung yang ritmis, seolah seseorang sedang memainkan gamelan mini di dalam kaleng menggunakan sendok teh.

Guntur melompat mundur. Suara itu semakin keras, kini disertai getaran halus yang membuat kaleng itu bergeser sedikit di atas meja.

"Oke, ini aneh," katanya pada ruangan kosong.

Dia mencoba menghentikan program, menekan Ctrl+C berulang kali, tetapi terminal tidak merespons. Suara gamelan kaleng terus berlanjut, temponya semakin cepat. Getarannya kini cukup kuat untuk membuat gelas berisi pensil di sebelahnya berderak.

Panik, Guntur meraih kabel USB dan mencabutnya paksa dari komputer.

Seketika, suara dan getaran berhenti. Keheningan canggung memenuhi ruangan, hanya dipecahkan oleh suara dengung samar dari unit AC tua.

Guntur mendekati kaleng itu dengan hati-hati, seperti mendekati binatang liar yang baru saja pura-pura mati. Ia mengetuk permukaannya pelan. Tidak ada respons. Ia mengguncangnya sedikit. Terdengar suara cairan kental biasa di dalamnya.

"Mungkin... mungkin hanya kebetulan?" pikirnya, meskipun ia tahu itu bohong. Ada sesuatu yang sangat spesifik dan disengaja dalam suara gamelan tadi.

## Penyelaman Lebih Dalam ke Dokumentasi Puitis

Malam itu, Guntur tidak bisa tidur. Bayangan kaleng susu bermain gamelan terus menghantuinya. Ia memutuskan untuk kembali ke kantor dan mempelajari dokumentasi LactoScript lebih dalam. Mungkin ada petunjuk yang terlewat.

Dokumentasi itu sendiri adalah sebuah karya seni absurd. Ditulis oleh Dr. Kembara dalam gaya yang merupakan campuran aneh antara manual teknis, traktat filosofis, dan buku resep masakan nenek. Ada bab berjudul "Ontologi Kekentalan dan Sifat Dasar Puding", "Dialog Hening Antara Logam dan Laktosa", dan lampiran berisi "Meditasi Terpandu untuk Menyelaraskan Diri dengan Niat Susu".

Di salah satu bagian, Guntur menemukan catatan kaki yang ditulis tangan dengan tinta ungu pudar:

"Peringatan: Fungsi InternalStir() pada beberapa batch produksi awal kaleng 'Cap Onta Terbang' (khususnya yang diproduksi pada hari Selasa ketiga bulan ganjil) dapat secara tidak sengaja memicu resonansi harmonik dengan struktur kristal gula internal, menghasilkan fenomena akustik yang tidak terduga. Disarankan untuk menggunakan fungsi GentleSwirl() sebagai gantinya, atau memutar musik Debussy volume rendah selama eksekusi untuk menetralkan efek samping."

Guntur menatap catatan itu dengan mulut ternganga. "Hari Selasa ketiga bulan ganjil? Musik Debussy? Siapa yang merancang ini?"

Ia memeriksa kode produksi di dasar kaleng Cap Onta Terbang yang digunakannya tadi. Memang benar, kaleng itu diproduksi pada hari Selasa, 17 Mei. Selasa ketiga di bulan Mei, bulan ganjil.

"Luar biasa," desis Guntur. Ini bukan sekadar bahasa pemrograman; ini adalah ilmu hitam yang menyamar sebagai teknologi pangan.

Dia terus membaca, menemukan fungsi-fungsi lain yang sama anehnya:

  * InduceNostalgia(target_memory="masa_kecil_di_desa"): "Untuk meningkatkan profil rasa manis alami melalui asosiasi emosional."

  * NegotiateExpiryDate(extension_days: Integer): "Upaya spekulatif untuk memperlambat proses degradasi enzimatik melalui persuasi kuantum. Tingkat keberhasilan bervariasi."

  * GenerateAbstractArtOnSurface(style="Pollock"): "Menciptakan pola acak pada permukaan susu saat dituang, murni untuk tujuan estetika."




Semakin dalam Guntur menggali, semakin ia merasa bahwa tujuan LactoScript bukanlah sekadar mengontrol susu kaleng secara fisik. Rasanya seperti Dr. Kembara mencoba melakukan sesuatu yang jauh lebih... aneh. Mungkin berkomunikasi? Atau membangkitkan kesadaran laten dalam emulsi gula dan lemak?

Sebuah bagian menarik perhatiannya, tersembunyi di bab "Manajemen Kesalahan Tingkat Lanjut dan Dilema Moral Susu":

"...dalam kasus perilaku anomali persisten, pertimbangkan kemungkinan bahwa 'bug' bukanlah berasal dari kode, melainkan dari susu itu sendiri. Setiap kaleng memiliki sejarah, 'pengalaman' uniknya sendiri selama proses produksi dan penyimpanan. Fluktuasi suhu, getaran selama transportasi, bahkan musik yang diputar di pabrik pengalengan dapat meninggalkan 'jejak' pada matriks laktosa-lemak. LactoScript, dalam upayanya untuk mencapai harmoni, mungkin secara tidak sengaja memperkuat jejak-jejak ini..."

Guntur merinding. Apakah ini berarti kaleng susu Cap Onta Terbang itu punya 'memori' tentang gamelan? Mungkin dari truk pengangkut yang kebetulan memutar lagu campursari?

## Brenda, Sang Antagonis Analog

Keesokan paginya, Guntur datang ke kantor dengan mata merah dan lingkaran hitam, membawa sekantong donat sebagai persembahan damai kepada dewa kafein. Dia disambut oleh Brenda, rekan kerjanya dari Divisi Pengembangan Produk Konvensional (yang ruangannya memiliki jendela dan tanaman hias asli, bukan plastik).

Brenda adalah perwujudan efisiensi analog. Dia bisa membuka kaleng susu dengan pembuka kaleng manual dalam 3,7 detik (rekor pribadinya), mengaduk adonan dengan kecepatan supersonik menggunakan sendok kayu, dan memiliki indra keenam untuk mengetahui kapan kue di oven sudah matang sempurna hanya dengan mencium aromanya dari jarak sepuluh meter. Dia memandang proyek LactoScript Guntur dengan campuran geli dan kasihan.

"Selamat pagi, Tuan Penyihir Susu," sapa Brenda dengan senyum tipis, sambil dengan ahli menuangkan kopi dari teko Prancis. "Sudah berhasil membuat kalengmu menyanyikan lagu kebangsaan?"

"Hampir," jawab Guntur masam. "Kemarin malam dia lebih memilih gamelan."

Brenda tertawa. "Guntur, Guntur. Kenapa repot-repot dengan semua kode rumit itu? Ini," dia mengangkat pembuka kaleng klasiknya, "adalah teknologi puncak untuk berinteraksi dengan susu kaleng. Teruji waktu, tahan banting, tidak butuh update firmware, dan dijamin tidak akan tiba-tiba mengembangkan kesadaran diri dan menuntut hak serikat pekerja."

"Ini bukan hanya soal membuka kaleng, Brenda," balas Guntur, mencoba membela proyeknya meskipun dia sendiri mulai ragu. "Ini soal presisi, kustomisasi, pengalaman pengguna yang ditingkatkan..."

"Pengalaman pengguna?" Brenda mengangkat alis. "Pengalaman pengguna terbaik dari susu kaleng adalah ketika ia berhasil keluar dari kaleng dan masuk ke dalam minuman atau makananmu tanpa banyak drama. Percayalah, tidak ada konsumen yang ingin bernegosiasi dengan sarapan paginya atau mendengarkan keluhan filosofis dari puding vanilanya."

"Tapi potensinya..."

"Potensi untuk apa? Membuat kekacauan spektakuler saat demo di depan dewan direksi? Aku sudah bisa membayangkannya: 'Dan sekarang, hadirin sekalian, saksikanlah keajaiban LactoScript saat kaleng susu ini secara mandiri...' lalu kaleng itu meledak dan menyemprotkan susu kental manis ke seluruh ruangan seperti adegan film horor anggaran rendah."

Guntur tidak bisa membantah. Skenario itu terdengar sangat mungkin terjadi. Namun, ada sesuatu yang membuatnya terus penasaran. Catatan Dr. Kembara tentang 'jejak memori' dalam susu, fungsi-fungsi aneh itu... Rasanya ada teka-teki yang lebih besar di sini.

## Memecahkan Kode Puding Sempurna

Pak Basuki tiba-tiba muncul di pintu kubikel Guntur, wajahnya berseri-seri seperti lampu neon yang baru diganti.

"Guntur! Kabar baik! Dewan direksi ingin melihat demo LactoScript minggu depan! Mereka sangat tertarik dengan aplikasi potensialnya untuk lini produk puding instan premium kita, 'Puding Nirwana Rasa Surgawi'!"

Jantung Guntur serasa jatuh ke perutnya. "Minggu depan, Pak? Tapi saya masih dalam tahap..."

"Tidak ada tapi! Ini kesempatan emas! Saya sudah menjanjikan mereka demonstrasi pembuatan puding vanila yang sempurna, dengan kekentalan yang dikontrol secara presisi oleh LactoScript. Tingkat kekentalan 'Pelukan Lembut Awan Senja', kalau tidak salah ingat istilah pemasaran kita." Pak Basuki menepuk bahu Guntur. "Saya percaya padamu! Buat PT. Pangan Pasti Prima Plus bangga!"

Guntur merasa seperti baru saja diminta mendaki Gunung Everest menggunakan sandal jepit sambil membawa kulkas dua pintu. Membuat puding vanila sempurna dengan kode yang bisa membuat kaleng susu bermain gamelan? Ini bencana yang menunggu untuk terjadi.

Putus asa, Guntur kembali mempelajari dokumentasi, mencari fungsi yang relevan dengan puding. Dia menemukan fungsi OptimizeViscosity(target=puding_sempurna) yang pernah dia abaikan. Dokumentasinya berbunyi:

"Fungsi ini mencoba mencapai tekstur puding yang ideal secara dinamis. Membutuhkan input sensor eksternal untuk memonitor suhu, kelembapan, dan 'tingkat antisipasi penikmat puding' (sensor opsional, dijual terpisah). CATATAN PENTING: Jangan pernah menjalankan fungsi ini bersamaan dengan InduceNostalgia() jika menggunakan susu dari batch yang terpapar siaran radio dangdut selama lebih dari 3 jam kumulatif. Interaksi tak terduga dapat menyebabkan 'Ledakan Euforia Laktosa' spontan."

"Ledakan Euforia Laktosa?" Guntur bertanya-tanya apa gerangan itu. Kedengarannya tidak menyenangkan. Dan bagaimana cara mengetahui riwayat paparan radio dangdut sebuah kaleng susu? Apakah ada database terpusat untuk ini?

Dia juga menemukan sebuah variabel konfigurasi aneh yang terkubur jauh di dalam file pengaturan inti LactoScript: ALLOW_SENTIENT_RESPONSE_PROTOCOL = FALSE. Secara default, ini diatur ke FALSE. Ada komentar samar di sebelahnya: // Demi kewarasan semua pihak.

Guntur mulai curiga. Mungkin Dr. Kembara tidak hanya mencoba mengontrol susu. Mungkin dia mencoba... membangunkannya? Protokol Respons Berkesadaran? Apa artinya itu?

Sebuah ide gila mulai terbentuk di benak Guntur. Mungkin masalahnya bukan pada bug atau fitur aneh. Mungkin masalahnya adalah LactoScript dirancang untuk berinteraksi dengan 'kesadaran' laten susu itu, dan karena protokol itu dinonaktifkan, energinya malah termanifestasi sebagai anomali fisik seperti suara gamelan atau getaran aneh.

Ini adalah lompatan logika yang sangat besar, bahkan untuk standar PT. Pangan Pasti Prima Plus. Tapi Guntur sudah putus asa. Demo puding sudah di depan mata.

## Hari Demonstrasi: Antara Nirwana dan Neraka Laktosa

Hari demo tiba lebih cepat dari perkiraan Guntur, seperti tenggat waktu pajak yang selalu terasa mengejutkan meskipun sudah ditandai di kalender selama setahun. Ruang rapat dewan direksi dipenuhi oleh para petinggi perusahaan yang mengenakan setelan mahal dan ekspresi wajah yang menyiratkan bahwa mereka lebih suka berada di tempat lain, mungkin di lapangan golf atau di rapat lain yang sama pentingnya.

Di tengah ruangan, di atas meja mahoni yang mengkilap, Guntur telah menyiapkan instalasi LactoScript-nya. Sebuah kaleng susu kental manis "Cap Onta Terbang" baru (dia sudah memastikan tanggal produksinya bukan Selasa ketiga bulan ganjil), terhubung ke laptopnya. Di sebelahnya, mangkuk kaca berisi bubuk puding vanila instan "Puding Nirwana Rasa Surgawi" dan segelas air matang dengan suhu presisi.

Pak Basuki memberikan pengantar yang berapi-api, penuh jargon bisnis dan metafora olahraga yang tidak nyambung. "...dan dengan LactoScript, kita tidak hanya menjual puding, kita menjual pengalaman! Sebuah simfoni rasa dan tekstur yang diorkestrasi oleh kecerdasan buatan!"

Semua mata tertuju pada Guntur. Dia menelan ludah, tangannya sedikit gemetar saat menyentuh keyboard. Dia telah memutuskan untuk mengambil risiko. Dia tidak akan hanya menggunakan OptimizeViscosity(). Dia akan mencoba sesuatu yang lebih radikal.

Di layar tersembunyi yang hanya bisa dia lihat, Guntur membuka file konfigurasi LactoScript. Dengan jari ragu, dia mengubah ALLOW_SENTIENT_RESPONSE_PROTOCOL = FALSE menjadi ALLOW_SENTIENT_RESPONSE_PROTOCOL = TRUE. Komentar // Demi kewarasan semua pihak. terasa menatapnya penuh tuduhan.

Lalu, dia menjalankan skrip demo yang telah dia siapkan, yang mencakup fungsi OptimizeViscosity(target="Pelukan_Lembut_Awan_Senja").

Awalnya, tidak terjadi apa-apa. Guntur hampir menghela napas lega, berpikir mungkin perubahan konfigurasi itu tidak berpengaruh.

Kemudian, kaleng susu itu mulai bersenandung. Bukan senandung mekanis atau elektronik, tapi senandung lembut bernada rendah, hampir seperti suara manusia yang sedang sangat puas. Para direktur saling pandang dengan bingung. Pak Basuki tersenyum gugup.

Guntur, mengikuti skripnya, menuangkan air ke dalam mangkuk puding dan mulai mengaduk. Dia kemudian mengetik perintah TuangDenganPerasaan() untuk menambahkan susu kental manis.

Kaleng susu itu, masih bersenandung lembut, mulai miring dengan sendirinya. Sudutnya sempurna, 37,5 derajat, seperti yang tertulis di dokumentasi. Aliran susu kental manis keluar dengan keanggunan yang mengejutkan, membentuk spiral emas yang indah saat jatuh ke dalam adonan puding. Tidak ada tumpahan, tidak ada tetesan.

Ruangan menjadi hening. Bahkan Brenda, yang berdiri di belakang dengan tangan terlipat, tampak sedikit terkesan.

"Luar biasa," bisik salah satu direktur.

Guntur mulai merasa sedikit percaya diri. Mungkin ini akan berhasil. Dia melanjutkan skrip, memerintahkan LactoScript untuk memonitor proses pengentalan puding menggunakan sensor suhu dan kelembapan mini yang dia pasang di tepi mangkuk.

Di layar laptopnya, data mulai mengalir masuk. Suhu: 24.5°C. Kelembapan: 68%. Viskositas: 15.7 Pascal-detik. Target Viskositas 'Pelukan Lembut Awan Senja': 45 Pascal-detik.

Dan kemudian, sebuah baris data baru muncul, yang tidak pernah ada dalam uji coba Guntur sebelumnya:

SusuSentiment: +0.8 (Merasa Dihargai, Sedikit Mengantuk)

Guntur menatap baris itu. Sentimen Susu? Sejak kapan LactoScript bisa mengukur itu? Pasti efek dari mengaktifkan Protokol Respons Berkesadaran.

Puding di mangkuk mulai mengental. Viskositasnya naik perlahan: 20... 25... 30...

Tiba-tiba, senandung kaleng susu berubah nada, menjadi sedikit lebih mendesak.

SusuSentiment: +0.5 (Merasakan Kehadiran Asing - Mungkin Bubuk Vanila?)

Viskositas: 35... 40...

Kaleng susu itu sedikit bergetar.

SusuSentiment: -0.2 (Komposisi Kimia Tidak Seimbang! Terlalu Banyak Ethyl Vanillin! Kurang Sentuhan Jiwa!)

"Ada apa ini?" tanya CEO, menyipitkan mata ke arah kaleng yang bergetar.

"Hanya... kalibrasi akhir, Pak," jawab Guntur cepat, keringat dingin mulai membasahi kerahnya.

Viskositas: 44... 44.5...

SusuSentiment: -0.9 (PROTES! INI BUKAN NIRWANA! INI PENIPUAN RASA! KEMBALIKAN KE PADANG RUMPUT!)

Tepat ketika viskositas mencapai 45 Pascal-detik, kaleng susu itu mengeluarkan suara PLOP! keras. Tutupnya yang belum dibuka paksa tadi, tiba-tiba terlepas dan terbang melintasi ruangan, nyaris mengenai kepala Direktur Keuangan.

Dari lubang yang menganga, bukan susu kental manis yang keluar, melainkan semburan busa putih halus yang beraroma vanila samar-samar, namun juga sedikit asam seperti yoghurt yang dibiarkan terlalu lama di bawah sinar matahari. Busa itu menyemprot ke atas, mengenai langit-langit, lalu turun hujan rintik-rintik di atas meja mahoni, para direktur, dan puding yang baru setengah jadi.

Keheningan total menyelimuti ruangan, hanya dipecahkan oleh suara tetes... tetes... busa susu yang jatuh dari langit-langit.

Pak Basuki tampak pucat pasi. Para direktur tertegun, beberapa mencoba membersihkan busa dari jas mahal mereka dengan ekspresi jijik. Brenda di belakang ruangan berusaha keras menahan tawa.

Guntur menatap kaleng susu yang kini diam dan kosong, kecuali sisa-sisa busa di mulutnya. Di layarnya, baris terakhir data terbaca:

SusuSentiment: Not Available (Operator Telah Meninggalkan Kaleng)

## Epilog: Karier Baru dalam Diplomasi Laktosa

Demonstrasi itu, tentu saja, adalah bencana total. Proyek LactoScript segera dibekukan tanpa batas waktu. Pak Basuki dipindahkan ke Divisi Pengarsipan Dokumen Kadaluwarsa di gedung cabang yang terletak di sebelah tempat pembuangan akhir.

Anehnya, Guntur tidak dipecat. Mungkin karena tidak ada orang lain yang mengerti apa yang sebenarnya terjadi, atau mungkin karena CEO secara diam-diam terkesan oleh drama tersebut ("Setidaknya tidak membosankan," terdengar gumamannya saat meninggalkan ruangan). Guntur dipindahkan ke departemen baru yang diciptakan khusus untuknya: "Departemen Manajemen Hubungan Antar-Spesies Produk Susu". Tugasnya tidak jelas, tapi sepertinya melibatkan banyak permintaan maaf kepada kaleng-kaleng susu.

Dia tidak pernah lagi mencoba mengaktifkan ALLOW_SENTIENT_RESPONSE_PROTOCOL. Namun, dia menyimpan kaleng Cap Onta Terbang pertama yang bermain gamelan itu di mejanya sebagai pengingat. Kadang-kadang, pada malam hari ketika kantor sepi, dia bersumpah bisa mendengar suara klenting-dung yang sangat pelan dari dalamnya. Dia mulai meninggalkan secangkir kecil teh melati di sebelahnya setiap malam, hanya untuk berjaga-jaga.

Dan fungsi CalculatedBasedOnPoetry()? Tidak pernah diimplementasikan. Mungkin memang lebih baik begitu. Beberapa misteri di alam semesta—dan di dalam kaleng susu kental manis—lebih baik dibiarkan tidak terpecahkan. Terutama jika melibatkan puisi Haiku dan potensi ledakan euforia laktosa.

---

**Illustration:** "A chaotic corporate boardroom. Stern-faced executives in expensive suits are covered in splattered white foam. In the center, on a mahogany table, a dented tin can of 'Cap Onta Terbang' condensed milk sits empty, its lid blown off. A panicked, nerdy programmer (Guntur) stares wide-eyed at his laptop displaying bizarre code like 'SusuSentiment: -0.9 (PROTES!)'. His boss (Pak Basuki) looks horrified. In the background, a woman (Brenda) holding a classic can opener is trying hard not to laugh. The overall style is absurdist and slightly cartoonish."
