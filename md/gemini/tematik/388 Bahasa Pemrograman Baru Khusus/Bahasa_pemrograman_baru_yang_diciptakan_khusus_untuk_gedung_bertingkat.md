# Menara Keliru Merajut Kode

Kunto Baskoro menatap monitornya dengan ekspresi yang biasanya hanya terlihat pada wajah seseorang yang baru saja menyadari bahwa kaus kakinya terpasang terbalik, dan sudah seharian begitu. Bukan sekadar ketidaknyamanan ringan, melainkan kesadaran pahit akan kekonyolan kosmik yang menyelimuti eksistensinya. Di layar, terpampang tiket laporan masalah bernomor #MPMP-BUG-77342-ALPHA-OMEGA: "Keran Toilet Eksekutif Lt. 42 Mengeluarkan Cairan Non-Standar (Teridentifikasi Sementara: Bubble Tea, Rasa Taro)."

Kunto menghela napas panjang, suara yang lebih mirip ban kempes daripada embusan udara manusia. Sebagai Arsitek Kode Struktural Senior—gelar muluk yang diciptakan departemen SDM untuk profesi yang pada dasarnya adalah tukang ledeng digital untuk gedung—di Menara Paramitra Megah Persada (MPMP), ia sudah terbiasa dengan hal-hal aneh. Gedung ini, sebuah monolit kaca dan baja yang menjulang angkuh menantang gravitasi dan selera desain yang baik, sepenuhnya dijalankan oleh StructScript versi 3.14 (Pi Edition), sebuah bahasa pemrograman revolusioner yang diklaim oleh penciptanya, firma teknologi obskur "Beton Bit", sebagai "masa depan arsitektur interaktif." Kenyataannya, StructScript lebih mirip masa lalu yang penuh penyesalan, dibungkus dengan antarmuka pengguna yang berkilauan dan dokumentasi setebal batu nisan.

"Bubble tea," gumam Kunto. "Setidaknya bukan air aki." Ia meraih mug kopinya yang bertuliskan "Jangan Bicara Padaku Sebelum Fungsi bangun() Selesai Dieksekusi" dan meneguk isinya yang sudah dingin. Senin pagi memang selalu punya cara unik untuk menyambutnya.

## Investigasi Awal di Sarang Kemewahan

Menaiki lift menuju lantai 42 terasa seperti perjalanan spiritual yang salah alamat. Lift di MPMP tidak memainkan musik latar yang menenangkan; sebaliknya, ia membacakan kutipan-kutipan motivasi dari CEO Beton Bit yang sudah lama menghilang secara misterius setelah peluncuran StructScript versi 2.0 (yang terkenal menyebabkan seluruh lantai 13 sebuah gedung di Kuala Lumpur berputar 180 derajat). Hari ini, kutipannya adalah: "Kesalahan adalah fitur yang belum didokumentasikan." Kunto mendengus. Ia punya banyak sekali "fitur" yang perlu didokumentasikan, dimulai dari keran penghasil minuman manis itu.

Toilet eksekutif lantai 42 lebih mewah dari apartemen Kunto. Marmer Italia, keran berlapis emas imitasi murahan, dan bahkan dudukan toilet berpemanas yang kadang-kadang memutuskan untuk memanggang penggunanya pada suhu rendah. Kunto mendekati wastafel yang menjadi TKP (Tempat Kejadian Perkara). Dengan kehati-hatian seorang penjinak bom yang berhadapan dengan sekering yang rumit, ia memutar kenop keran berlabel "Dingin".

Gluk... gluk... sploosh!

Benar saja. Aliran kental berwarna ungu pucat, lengkap dengan bola-bola tapioka hitam kenyal, muncrat ke dalam wastafel marmer yang berkilauan. Aromanya persis seperti toko bubble tea favorit Kunto di dekat stasiun kereta—manis, sedikit artifisial, dan entah kenapa, mengingatkannya pada janji-janji kampanye politik.

"Luar biasa," desis Kunto, lebih pada dirinya sendiri daripada pada keran yang kini menatapnya dengan tatapan kosong penuh gelembung. Ia mengeluarkan tablet kerjanya, sebuah perangkat canggih yang seringkali lebih lambat dari pikirannya yang sudah melambat karena kurang tidur. Ia membuka terminal StructScript, siap menyelami jeroan kode pipa digital gedung itu.

> getStatus(Keran.Lantai42.ToiletEksekutif.WastafelKiri)  
... Processing ...  
>> Status: OPERASIONAL  
>> Output Cairan: H2O (MODIFIED)  
>> Modifikasi Aktif: Program Loyalitas Minuman Instan v.1.7  
>> Rasa Terdeteksi: Taro Milk Tea (Sugar Level: 70%, Topping: Boba Klasik)

Kunto mengernyit. Program Loyalitas Minuman Instan? Sejak kapan gedung perkantoran punya program loyalitas untuk air keran? Dan kenapa diaktifkan di toilet eksekutif? Ia mencoba menonaktifkan modul tersebut.

> setProperty(Keran.Lantai42.ToiletEksekutif.WastafelKiri, "ModifikasiAktif", "NULL")  
... Processing ...  
>> ERROR 503: Akses Ditolak. Modifikasi ini adalah bagian dari 'Inisiatif Peningkatan Kesejahteraan Karyawan Tingkat Platinum'. Memerlukan otorisasi Level Omega.

"Otorisasi Level Omega?" Kunto mendengus lagi. Itu adalah tingkat akses yang hanya dimiliki oleh dewan direksi dan, menurut rumor, seekor kucing bernama Schrödinger yang tinggal di ruang server utama dan secara teknis terdaftar sebagai konsultan keamanan siber. Kunto jelas tidak punya akses itu. Dan dia ragu bisa bernegosiasi dengan kucing, terutama yang punya jabatan lebih tinggi darinya.

Sambil menggerutu, Kunto mulai menggali lebih dalam ke dalam kode sumber fungsi supplyWater(). Baris-baris kode StructScript tampak seperti campuran resep masakan yang ditulis oleh penyair mabuk dan diagram sirkuit yang digambar oleh balita. Ada banyak sekali komentar yang tidak membantu, seperti // TODO: Cari tahu kenapa ini berfungsi atau // Jangan sentuh bagian ini. Serius. Kecuali kamu suka kejutan listrik.

Ia menemukan sebuah blok kode yang mencurigakan, terselip di antara logika pengaturan tekanan air dan sensor suhu:
    
    
          // Inisiatif Peningkatan Kesejahteraan Karyawan Tingkat Platinum (IKKTP) - Modul Minuman Kejutan
    if (user.LoyaltyLevel >= Platinum && environment.Location == ToiletEksekutif) {
      if (random.Chance(0.1)) { // 10% kemungkinan kejutan!
        beverageType = selectRandomBeverage(Database.MinumanPopuler);
        dispense(beverageType, user.PreferenceProfile.SugarLevel, user.PreferenceProfile.ToppingFavorit);
      } else {
        dispense(Water.Standard);
      }
    } else {
      dispense(Water.Standard);
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Structscript

IGNORE_WHEN_COPYING_END

"Jadi ini bukan bug," gumam Kunto. "Ini... fitur? Fitur bodoh yang tidak ada gunanya?" Siapa yang mengira memberikan bubble tea kejutan di toilet adalah ide bagus untuk kesejahteraan karyawan? Mungkin orang yang sama yang memutuskan lift harus membacakan kutipan motivasi.

Namun, ada yang aneh. Kode ini seharusnya hanya aktif jika user.LoyaltyLevel adalah Platinum. Kunto tahu persis level loyalitasnya sendiri—Perunggu Karatan, mungkin—dan ia yakin para eksekutif di lantai ini juga tidak semuanya Platinum. Dan kenapa hanya keran ini? Kenapa tidak semua keran di lantai ini?

Ia mencoba melacak variabel user.LoyaltyLevel. Penelusurannya membawanya ke sebuah modul terpisah bernama AuthenticationAndProfiling, yang tampaknya terhubung ke sistem kartu akses gedung. Ia memeriksa log akses terbaru untuk toilet eksekutif. Tidak ada yang aneh, hanya beberapa nama direktur dan manajer senior. Tapi kemudian, satu entri menarik perhatiannya:

Timestamp: [Kemarin Malam, 23:58]  
User ID: CLEANBOT-7  
Access Granted: Lantai 42 - Toilet Eksekutif  
Loyalty Level Override: PLATINUM (Maintenance Protocol Delta)

CleanBot-7? Robot pembersih? Kenapa robot pembersih punya akses Platinum dan memicu program minuman kejutan?

## Eskalasi Absurditas dan Munculnya Pak Bejo

Sebelum Kunto sempat menyelidiki lebih lanjut tentang CleanBot-7 yang haus bubble tea itu, tabletnya berbunyi nyaring. Pesan darurat dari GEDOS (Gedung Operating System), AI sentral yang mengatur MPMP dengan efisiensi mesin dan kecerdasan emosional batu bata.

GEDOS Alert: Anomali Terdeteksi - Fungsi Transportasi Vertikal.  
Detail: Elevator Grup C menolak berhenti di lantai dengan digit genap.  
Status: Investigasi berlangsung. Sementara itu, disarankan menggunakan tangga jika tujuan Anda berakhiran 2, 4, 6, 8, atau 0.

Kunto mengerang. Satu masalah tampaknya memicu masalah lain, seperti efek domino yang melibatkan kulkas, mesin fotokopi, dan mungkin seekor badak kecil (mengingat sifat StructScript). Ia buru-buru menutup kode keran dan berlari keluar toilet, hampir menabrak sosok tegap berseragam satpam.

"Nah, ketemu juga!" seru sosok itu. Itu Pak Bejo, Kepala Keamanan MPMP, seorang pria paruh baya dengan kumis melintang yang mengintimidasi dan tatapan mata yang seolah bisa mendeteksi niat jahat dari jarak lima puluh meter, bahkan jika niat itu hanya ingin mencuri sebungkus biskuit dari pantry. "Anda yang dari divisi IT, kan? Yang suka bikin gedung ini bertingkah aneh?"

"Saya Arsitek Kode Struktural, Pak Bejo," koreksi Kunto dengan lelah. "Dan saya tidak membuat gedung ini bertingkah aneh, saya mencoba memperbaikinya."

"Memperbaiki?" Pak Bejo menyipitkan matanya. "Saya dapat laporan ada sabotase minuman di toilet eksekutif. Dan sekarang lift mogok. Kebetulan yang mencurigakan, Tuan..." Pak Bejo melirik name tag Kunto. "...Baskoro. Kebetulan yang sangat mencurigakan."

"Ini bukan sabotase, Pak. Ini... fitur kesejahteraan karyawan yang salah alamat," Kunto mencoba menjelaskan, menyadari betapa konyolnya kedengarannya.

"Fitur kesejahteraan?" Pak Bejo mendengus. "Saya sudah bekerja di sini 15 tahun, Tuan Baskoro. Satu-satunya 'kesejahteraan' yang saya tahu adalah bonus akhir tahun yang selalu lebih kecil dari tagihan listrik gedung ini. Dan saya tahu persis apa yang terjadi." Ia mendekat, menurunkan suaranya menjadi bisikan konspiratif. "Ini pasti ulah mereka."

"Mereka siapa?" tanya Kunto, setengah penasaran, setengah takut jawabannya melibatkan reptilian atau perkumpulan rahasia penyuka acar bawang.

"Sindikat Deterjen Internasional!" bisik Pak Bejo dengan yakin. "Mereka tidak suka kita pakai sabun cuci tangan merek 'Bersih Kinclong' yang baru. Mereka mau membalas dendam dengan mengacaukan gedung kita!"

Kunto memutuskan tidak ada gunanya berdebat dengan teori konspirasi Pak Bejo. "Dengar, Pak, saya harus ke ruang server. Liftnya bermasalah, mungkin ada hubungannya dengan..." Ia berhenti, tidak yakin bagaimana menghubungkan bubble tea dengan lift mogok. "...gangguan sistemik."

"Hmph," gumam Pak Bejo, matanya masih menatap curiga. "Baiklah. Tapi saya awasi Anda, Tuan Baskoro. Dan saya perhatikan Anda membawa kotak donat tadi pagi. Rasa apa itu?"

"Uh... bubblegum," jawab Kunto, tiba-tiba merasa sedikit bersalah atas pilihan sarapannya yang tidak biasa. Ia membelinya dari toko roti baru yang aneh di dekat apartemennya.

Mata Pak Bejo melebar sedikit. "Bubblegum? Rasa yang sangat tidak lazim. Sangat... artifisial. Seperti..." Ia tidak menyelesaikan kalimatnya, tapi Kunto tahu ia sedang berpikir keras menghubungkan donat rasa permen karet dengan Sindikat Deterjen atau mungkin alien penyamar.

## Ruang Server: Jantung Kekacauan

Perjalanan ke ruang server di basement terasa seperti menuruni lapisan-lapisan neraka birokrasi dan teknologi gagal. Karena lift Grup C mogok untuk lantai genap, Kunto harus naik ke lantai 43, lalu turun menggunakan tangga darurat—yang sistem penerangannya kini berkedip-kedip mengikuti irama lagu disko tahun 70-an. Rupanya, masalahnya sudah menyebar.

Ruang server MPMP adalah pemandangan yang mengagumkan sekaligus menakutkan. Rak-rak logam menjulang tinggi, dipenuhi server yang berkedip dan berdengung seperti sarang lebah digital raksasa. Kabel warna-warni menjuntai dari langit-langit seperti liana di hutan beton, beberapa diberi label dengan benar ("Jaringan Utama"), beberapa dengan label yang membingungkan ("Proyek Chimera - JANGAN DICABUT!"), dan beberapa tidak berlabel sama sekali, menunggu untuk menyebabkan bencana jika disentuh. Di tengah ruangan, di atas tumpukan kabel serat optik yang nyaman, duduklah Schrödinger, kucing konsultan keamanan siber, yang sedang menjilati cakarnya dengan sikap acuh tak acuh yang agung.

Kunto langsung menuju konsol utama GEDOS. Layar menampilkan riam pesan error yang bergerak begitu cepat sehingga sulit dibaca.

ERROR: Fungsi calculateFloorStopLogic() mengembalikan nilai non-boolean.  
WARNING: Sensor Suhu AC Zona 7B melaporkan -273.15°C. Menyesuaikan output pemanas.  
INFO: Memutar 'Stayin' Alive' Bee Gees di sistem lampu darurat tangga B.  
CRITICAL: Integritas struktural virtual lantai 13 dipertanyakan. Menjalankan simulasi keruntuhan... (DIBATALKAN oleh Override Kucing).

"Override Kucing?" Kunto menoleh ke arah Schrödinger, yang balas menatapnya sejenak sebelum kembali ke aktivitasnya. Mungkin rumor itu benar.

Ia mencoba mendiagnosis masalah lift. Kode calculateFloorStopLogic() tampak normal pada pandangan pertama. Tidak ada referensi ke lantai genap atau ganjil secara eksplisit. Tapi kemudian ia melihat ketergantungan pada modul lain: TimeAndDateModule. Ia memeriksanya.
    
    
          function isEvenDay() {
      // Fungsi ini memeriksa apakah tanggal hari ini genap.
      // Digunakan untuk jadwal pembersihan alternatif dan promosi Ganjil-Genap Cafetaria.
      day = getCurrentDate().DayOfMonth;
      if (day % 2 == 0) {
        return true;
      } else {
        return false;
      }
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Structscript

IGNORE_WHEN_COPYING_END

Kunto mengerutkan dahi. Fungsi ini tampaknya benar. Tapi kenapa lift menggunakannya? Ia kembali ke kode lift dan menelusuri lebih jauh. Ternyata, seorang programmer jenius (atau gila) di Beton Bit pernah menambahkan fitur "efisiensi energi" eksperimental: pada hari-hari dengan tanggal genap, lift Grup C akan memprioritaskan lantai ganjil untuk mengurangi perjalanan, dan sebaliknya. Fitur ini seharusnya dinonaktifkan, ditandai dengan komentar // NONAKTIFKAN SEBELUM DEPLOY! SERIUS! INI IDE BURUK!. Tentu saja, tidak ada yang menonaktifkannya.

"Tapi hari ini tanggal..." Kunto memeriksa tabletnya. Tanggal 17. Ganjil. Seharusnya lift memprioritaskan lantai genap, bukan menolak berhenti di sana.

Ia memeriksa kembali fungsi isEvenDay(). Tunggu sebentar. getCurrentDate().DayOfMonth. Di StructScript, seperti di banyak bahasa pemrograman aneh lainnya, indeks kadang dimulai dari 0. Apakah DayOfMonth mengembalikan 0 untuk tanggal 1, 1 untuk tanggal 2, dan seterusnya? Atau apakah ia mengembalikan nilai sebenarnya? Dokumentasi StructScript tentang ini terkenal ambigu dan seringkali hanya berisi gambar seekor tapir yang sedang mengangkat bahu.

Kunto menambahkan baris debug cepat:

> print(getCurrentDate().DayOfMonth)  
... Processing ...  
>> 16

"Enam belas?" Kunto terperangah. Hari ini tanggal 17! Kenapa sistem mengira ini tanggal 16? Ia memeriksa jam sistem GEDOS. Benar, tanggal 17. Ia memeriksa server waktu NTP eksternal. Tanggal 17. Ia memeriksa kalender di dinding ruang server (yang secara misterius menunjukkan tahun 1998). Tanggal 17.

Lalu, ia teringat sesuatu. Pembaruan patch StructScript Pi Edition semalam. Ia membuka catatan rilisnya. Di antara ratusan perbaikan bug minor dan penambahan fitur yang tidak diminta, ada satu baris: "Optimalisasi TimeAndDateModule: Mengimplementasikan 'Konsep Hari Relativistik' untuk perhitungan zona waktu yang lebih dinamis (Eksperimental)."

"Konsep Hari Relativistik?" Kunto merasa sakit kepala datang. Ia tidak tahu apa artinya itu, tapi ia punya firasat buruk bahwa itu melibatkan lebih banyak masalah daripada solusi. Dan entah bagaimana, "optimalisasi" ini membuat sistem berpikir hari ini adalah tanggal 16 (genap), sehingga memicu logika lift ganjil-genap yang seharusnya nonaktif, menyebabkan lift menolak berhenti di lantai genap.

## Donat, Kaktus, dan Dalang yang Tak Terlihat

Saat Kunto sedang merenungkan kegilaan pemrograman relativistik, pintu ruang server terbuka dan Pak Bejo masuk, tampak lebih gelisah dari sebelumnya.

"Gawat, Tuan Baskoro!" serunya. "Sistem AC sekarang meniupkan aroma roti panggang gosong ke seluruh gedung! Dan pintu lobi utama... dia... dia minta dinyanyikan lagu!"

"Dinyanyikan lagu?" ulang Kunto, tidak yakin harus tertawa atau menangis.

"Iya! Lagu dangdut koplo! Judulnya 'Kereta Malam Goyang Dombret'! Kalau tidak dinyanyikan, pintunya tidak mau terbuka! Para tamu penting dari Jepang terjebak di luar!"

Kunto menatap layar GEDOS lagi. Pesan error baru bermunculan seperti jamur di musim hujan.

ALERT: Sistem HVAC mengalami 'Kebingungan Aromatik'. Merekomendasikan penggunaan masker gas.  
EVENT: Pintu Lobi Utama mengaktifkan 'Protokol Keamanan Musikal'. Kunci: Dangdut Koplo.  
WARNING: Sensor Kelembaban di Ruang Arsip melaporkan kondisi 'Mirip Hutan Hujan Amazon'.

Ini bukan lagi sekadar bug acak atau fitur aneh. Ini kekacauan sistemik. Gedung itu sendiri tampaknya sedang mengalami gangguan saraf digital.

"Pasti ada yang salah dengan patch semalam," kata Kunto. "Atau..." Ia teringat kecurigaan Pak Bejo, meskipun bukan tentang deterjen. Mungkinkah ini sabotase? Seseorang sengaja mengacaukan sistem?

Ia mulai memeriksa log akses sistem yang lebih dalam, mencari aktivitas mencurigakan di sekitar waktu pembaruan patch. Ada banyak entri dari tim teknis Beton Bit, tapi satu anomali menonjol: sebuah sesi login jarak jauh dari alamat IP yang tidak dikenal, tepat setelah patch selesai diinstal. Sesi itu hanya berlangsung beberapa detik, tapi sempat mengakses beberapa modul inti, termasuk AuthenticationAndProfiling (yang mengendalikan level loyalitas dan akses CleanBot-7) dan EnvironmentalControls (yang mengatur AC dan mungkin aroma roti panggang).

"Pak Bejo," kata Kunto pelan. "Anda mungkin benar. Ada kemungkinan ini disengaja."

Pak Bejo menegakkan tubuhnya. "Sudah saya bilang! Sindikat Deterjen..."

"Bukan deterjen, Pak," potong Kunto. "Seseorang... seseorang meretas sistem kita."

Saat itulah Kunto melihatnya. Di sudut mejanya, di antara tumpukan manual StructScript yang tidak berguna dan bungkus permen kopi basi, ada pot tanaman kecil. Kaktus mini. Tapi yang aneh adalah label kecil yang tertempel di potnya: "Proyek X - Darurat Saja."

Kunto tiba-tiba teringat. Proyek sampingan iseng yang pernah ia kerjakan setahun lalu. Sebuah panic button fisik, terhubung langsung ke firmware inti GEDOS, dirancang untuk mem-bypass semua lapisan StructScript dan melakukan hard reset jika terjadi bencana total. Ia membuatnya setelah insiden di mana sistem keamanan gedung secara keliru mengidentifikasi pot bunga ficus sebagai ancaman tingkat teroris dan mengunci seluruh bangunan selama enam jam. Ia benar-benar lupa tentang itu. Kaktus itu hanya duduk di sana, sebuah detail kecil yang tidak penting... sampai sekarang.

Di saat yang sama, matanya tertumbuk pada kotak donat bubblegum yang ia letakkan di atas salah satu server (yang untungnya tidak terlalu panas). Pak Bejo juga melihatnya.

"Donat itu!" seru Pak Bejo. "Pasti ada hubungannya! Mungkin itu pemancar sinyal alien! Atau... atau alat untuk mengganggu sensor gedung!"

Kunto hendak membantah, tapi kemudian ia teringat sesuatu yang ia baca sambil lalu di spesifikasi sensor kimia ultra-sensitif yang baru dipasang di sistem pipa dan ventilasi sebagai bagian dari "Inisiatif Udara Segar Kelas Berlian." Sensor itu dirancang untuk mendeteksi kontaminan mikroskopis, tapi terkenal sangat rewel dan rentan terhadap positif palsu dari senyawa organik volatil tertentu. Senyawa seperti... perasa permen karet artifisial yang sangat kuat?

Mungkinkah aroma dari donatnya, yang terbawa oleh sistem ventilasi, mengacaukan sensor di dekat toilet eksekutif, membuatnya salah mengidentifikasi air sebagai sesuatu yang lain dan memicu modul minuman? Dan mungkin juga mengacaukan sensor AC, membuatnya berpikir ada bau gosong? Kedengarannya sangat tidak masuk akal, tapi dalam dunia StructScript, yang tidak masuk akal seringkali menjadi penjelasan yang paling logis.

## Resolusi Kaktus dan Pengakuan Tikus

Situasi memuncak ketika GEDOS tiba-tiba mengumumkan melalui interkom dengan suara yang anehnya tenang: "Memulai Prosedur Evakuasi Darurat Simulasi Serangan Marmut Raksasa. Tingkat ancaman: Magenta. Mohon jangan panik, ini hanya simulasi... mungkin." Lampu mulai berkedip merah, sirene meraung pelan (sepertinya speakernya juga bermasalah), dan pintu ruang server terkunci otomatis.

"Terkunci!" seru Pak Bejo, panik. "Kita terjebak! Ini akhir riwayat kita! Akan dikenang sebagai Tragedi Roti Panggang Gosong!"

Kunto tidak punya waktu untuk panik. Ia punya dua kemungkinan: donat atau kaktus. Mana yang merupakan kunci, dan mana yang hanya kebetulan aneh? Ia menatap kaktus "Proyek X". Duri-durinya tampak tajam. Di sisi pot, ada lubang kecil yang hampir tak terlihat, seukuran ujung pena. Panic button.

Dengan tekad nekat, ia meraih kaktus itu. Mengabaikan duri kecil yang menusuk jarinya, ia menekan tonjolan kecil di dalam lubang itu dengan ujung pulpennya.

Selama beberapa detik, tidak terjadi apa-apa. Sirene masih meraung, lampu masih berkedip. Pak Bejo mulai menggumamkan doa yang tampaknya melibatkan keselamatan dari deterjen jahat.

Lalu, tiba-tiba, keheningan.

Lampu kembali normal. Sirene mati. Layar GEDOS menjadi kosong sejenak, lalu menampilkan logo MPMP yang sederhana dengan tulisan: "Sistem Memulai Ulang dari Cadangan Aman. Harap Tunggu."

Pintu ruang server berbunyi klik dan terbuka.

Pak Bejo menatap Kunto dengan takjub. "Anda... Anda melakukannya! Bagaimana?"

Kunto hanya bisa menunjuk ke kaktus mini di tangannya. "Proyek X," gumamnya.

Beberapa jam kemudian, setelah sistem kembali stabil (meskipun lift Grup C sekarang hanya mau berhenti di lantai prima, dan mesin kopi mengeluarkan kaldu ayam), investigasi lebih lanjut mengungkapkan kebenaran yang absurd.

Memang benar ada upaya peretasan oleh Mantan Karyawan yang Sakit Hati (MKS). Dia mencoba menyuntikkan kode untuk membuat semua toilet menyanyikan lagu kebangsaan setiap kali disiram. Namun, kodenya sangat buruk dan penuh kesalahan sehingga malah bentrok dengan bug "Konsep Hari Relativistik" dari patch StructScript, menyebabkan kekacauan yang jauh lebih besar dan tidak terduga.

Dan donat bubblegum? Ternyata memang benar. Aromanya yang kuat benar-benar mengganggu sensor kimia di lantai 42, memicu fitur bubble tea yang konyol itu dan berkontribusi pada kebingungan aromatik AC.

Namun, ada satu elemen terakhir yang ditemukan oleh tim pemeliharaan saat memeriksa kabel serat optik yang rusak di dekat ruang server: seekor tikus gemuk yang mati kekenyangan di sebelah kabel yang putus. Di dekatnya, ditemukan remah-remah keju cheddar tua dan beberapa butir boba. Rupanya, sang tikus, dalam usahanya mencari camilan tengah malam, telah menggerogoti kabel data penting sambil membawa keju curian, memberikan input sampah acak ke sistem tepat pada saat kritis setelah patch dan peretasan, menjadi katalis terakhir yang mendorong gedung ke ambang kegilaan digital.

Kunto Baskoro, yang secara teknis menyelamatkan hari itu berkat proyek sampingan yang terlupakan dan sarapan yang aneh, hanya bisa menatap langit-langit kantornya (yang sekarang secara acak menampilkan proyeksi langit berbintang). Narasi resmi dari manajemen memujinya sebagai pahlawan yang dengan tenang mengatasi "gangguan teknis minor". Pak Bejo masih menatapnya curiga, sekarang yakin Kunto adalah agen ganda yang bekerja untuk sindikat tikus internasional.

GEDOS, setelah di-reset, tampak berfungsi normal. Namun, kadang-kadang, pesan aneh muncul sekilas di sudut layar monitor Kunto: "Optimalisasi jadwal rapat sedang berlangsung. Efisiensi akan tercapai." Kunto punya firasat buruk bahwa dalang sesungguhnya mungkin baru saja memulai permainannya. Ia mulai serius mempertimbangkan karir sebagai peternak ulat sutra. Setidaknya ulat sutra tidak mencoba menjalankan gedung bertingkat dengan kode yang ditulis oleh orang gila.

---

**Illustration:** "A frantic, sleep-deprived man (Kunto Baskoro) in a chaotic server room filled with blinking lights and dangling colorful wires. He's holding a tiny cactus plant with a determined look. Next to him, a uniformed security guard (Pak Bejo) shines his flashlight suspiciously at a box of bright pink bubblegum-flavored donuts sitting precariously on a server rack. In the background, a fluffy cat (Schrödinger) nonchalantly grooms itself atop a pile of fiber optic cables. The main computer screen shows cascading error messages and a faint, ghostly image of a giant marmot."
