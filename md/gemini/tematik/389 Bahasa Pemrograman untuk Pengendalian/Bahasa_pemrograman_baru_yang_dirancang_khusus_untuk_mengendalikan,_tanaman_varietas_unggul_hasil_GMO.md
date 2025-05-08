# Kode Kembang Kol dan Konspirasi Klorofil

Guntur Perkasa menatap layar monitornya dengan ekspresi yang biasanya hanya terlihat pada wajah seseorang yang baru saja diberitahu bahwa kaos kaki favoritnya telah memutuskan untuk memulai karir di bidang filsafat eksistensial dan pindah ke Tibet. Di layar, berbaris rapi (atau setidaknya, serapi yang bisa diharapkan dari sesuatu yang ditulis oleh komite yang terdiri dari ahli botani, programmer kafein-tinggi, dan seekor marmut percobaan yang diberi akses keyboard), adalah baris-baris kode FloraSCRIPT.

FloraSCRIPT bukanlah bahasa pemrograman biasa. Ia tidak dirancang untuk membuat situs web, menganalisis data pasar saham, atau bahkan mengendalikan pemanggang roti pintar yang punya opini kuat tentang tingkat kematangan roti. Tidak, FloraSCRIPT dirancang untuk sesuatu yang jauh lebih... organik. Ia adalah bahasa pemrograman pertama di dunia yang dirancang khusus untuk mengendalikan perilaku tanaman hasil rekayasa genetika, sebuah produk unggulan dari perusahaan dengan nama yang terdengar optimis sekaligus agak mengancam: BioHarmoni Sejahtera.

Proyek Guntur saat ini melibatkan varietas baru tomat ceri yang diberi nama sandi "Sonata Merona". Menurut brosur BioHarmoni Sejahtera yang mengkilap (dan sedikit lengket karena tumpahan kopi Guntur), Sonata Merona tidak hanya tahan hama dan memiliki umur simpan tiga kali lipat tomat biasa, tapi juga bisa diprogram untuk mengeluarkan semburan aroma lavender saat matang dan—ini bagian favorit Guntur—menyanyikan repertoar singkat lagu-lagu mars patriotik dengan suara bariton yang mengejutkan saat disiram air pada pukul enam pagi tepat. Jangan tanya kenapa. Guntur sudah berhenti bertanya "kenapa" sejak minggu kedua bekerja dengan FloraSCRIPT.

Masalahnya, tomat-tomat Guntur tidak sedang mood menyanyikan lagu mars. Alih-alih, setiap pagi pukul enam, saat sistem penyiraman otomatisnya berbunyi klik lembut, kebun hidroponik kecil di balkon apartemennya malah dipenuhi oleh suara serak dan sumbang dari tomat-tomat yang menyanyikan lagu-lagu patah hati dari era pop Melayu tahun 90-an. Dan mereka melakukannya dengan nada minor yang menyayat hati.
    
    
          // Fungsi Penyiraman Pagi Ceria - v2.3 Revision B (Jangan Diubah!)
    ON event.Watering(time=06:00) {
      IF plant.Genus == "Solanum" && plant.Species == "lycopersicum" && plant.Cultivar == "SonataMerona" {
        SET plant.Aroma = "LavenderBurst";
        CALL function.Vocalize(genre="PatrioticMarch", key="C-Major", volume=0.8); // SEHARUSNYA INI!
        LOG "Sonata Merona bernyanyi mars dengan gagah berani!";
      } ELSE {
        LOG "Bukan tomat Sonata Merona, biarkan tidur.";
      }
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Florascript

IGNORE_WHEN_COPYING_END

Kode itu tampak sempurna. Logikanya jelas. Sintaksisnya (sejauh sintaksis FloraSCRIPT bisa dianggap jelas) benar. Tapi hasilnya? Ratapan tomat tentang cinta yang hilang dan hujan di malam Minggu.

"Mungkin mereka sedang melewati fase remaja," gumam Guntur pada dirinya sendiri, sambil menggaruk kepalanya yang mulai terasa gatal. Ia meraih sekaleng minuman energi rasa "Ledakan Tropis Buatan" yang berdiri mengancam di mejanya.

## Debugging Dengan Dendam dan Disinfektan

Hari-hari berikutnya tidak membawa pencerahan, hanya lebih banyak keanehan botani. Mawar "Durio Aroma" yang seharusnya mengeluarkan wangi lembut mawar pagi malah berbau seperti kombinasi durian matang dan kaus kaki basah. Terong "Cinematica" yang diprogram untuk memproyeksikan prakiraan cuaca ke dinding malah menampilkan episode acak serial telenovela Meksiko dengan subtitle Bahasa Sansekerta.

Guntur menghabiskan jam-jam panjang menatap kode, menjalankan diagnostik, dan sesekali berteriak frustrasi pada pot-pot tanaman yang tampak menatapnya balik dengan tatapan hijau yang penuh teka-teki. Ia mencoba menghubungi layanan dukungan teknis BioHarmoni Sejahtera, sebuah pengalaman yang setara dengan mencoba menjelaskan teori relativitas kepada seekor siput yang sedang mabuk darat.

"Selamat datang di Pusat Bantuan BioHarmoni Sejahtera, cabang Botani Berbasis Kode," suara otomatis yang ceria menyapanya setelah dua puluh menit mendengarkan musik lift versi instrumental lagu kebangsaan Nauru. "Untuk masalah sintaksis, tekan satu. Untuk error runtime fotosintesis, tekan dua. Untuk tanaman yang menunjukkan preferensi musik yang tidak terduga, tekan tiga."

Guntur menekan tiga.

"Harap jelaskan masalah Anda setelah nada bip, dan sertakan nomor revisi klorofil tanaman Anda," lanjut suara itu.

"Tomat saya menyanyikan lagu patah hati!" seru Guntur. "Revisi klorofil... entahlah, hijau?"

Ada jeda panjang. Musik lift kembali berputar. Lalu suara manusia, terdengar lelah dan seperti baru saja dibangunkan dari tidur siang di tumpukan kompos. "Pak Guntur? Bambang Klorofil di sini. Ah, masalah vokal tomat ya? Sudah coba ganti pupuk?"

"Pupuk?" Guntur mengerutkan kening. "Saya pakai 'Kilau Abadi', yang direkomendasikan BioHarmoni. Yang katanya mengandung 'partikel bio-harmonik peningkat mood'."

"Ah, Kilau Abadi," suara Dr. Bambang terdengar sedikit tegang. "Ya, ya, bagus itu. Sangat... berkilau. Mungkin coba kurangi dosisnya? Atau... coba putarkan lagu mars secara manual di dekatnya? Kadang mereka hanya butuh contoh."

Panggilan itu berakhir dengan Guntur merasa lebih bingung dari sebelumnya. Mengurangi dosis pupuk? Memutarkan lagu mars? Rasanya seperti saran dari dukun tanaman, bukan dari ilmuwan di perusahaan teknologi triliunan rupiah. Namun, karena putus asa, Guntur mencoba mengurangi dosis pupuk "Kilau Abadi" itu. Anehnya, selama beberapa hari, tomat-tomat itu memang sedikit lebih tenang, meski masih sesekali melantunkan balada sedih saat Guntur tidak melihat.

Di antara sesi debugging yang melelahkan, Guntur sering memperhatikan detail kecil yang aneh. Sekop kecil kesayangannya, sebuah warisan dari kakeknya yang dimodifikasi Guntur dengan sensor kelembaban tanah dan koneksi Bluetooth (karena kenapa tidak?), kadang-kadang berkedip-kedip tanpa alasan jelas di malam hari. Ia menganggapnya sebagai gangguan sinyal biasa di apartemennya yang penuh dengan gadget.

## Tetangga, Teori Konspirasi, dan Terong Telenovela

Masalah Guntur tidak hanya terbatas pada tanamannya. Ibu Puspita, tetangga sebelah yang memelihara dua belas kucing Anggora dan memiliki opini kuat tentang segala hal mulai dari kebijakan moneter hingga cara melipat serbet yang benar, mulai mengeluh.

"Guntur, Nak," katanya suatu sore, berdiri di ambang pintu Guntur dengan salah satu kucingnya (bernama Chairman Meow) bertengger di bahunya seperti burung beo berbulu. "Bukan apa-apa, tapi mawar kamu itu... baunya membuat Chairman Meow kehilangan nafsu makan whiskas rasa salmon premium impornya."

"Maaf, Bu Puspita," kata Guntur lelah. "Saya sedang berusaha memperbaikinya. Ini... bug."

"Bug?" Ibu Puspita mendengus. "Ini bukan bug, Nak Guntur. Ini konspirasi! Saya baca di forum 'KebenaranTersembunyiDiBalikPot.net', katanya tanaman-tanaman GMO ini sebenarnya alat mata-mata! Mereka merekam pembicaraan kita, menganalisis pola belanja kita, dan melaporkannya ke... ke mereka!" Ia menunjuk ke langit dengan dramatis.

Guntur hanya bisa tersenyum kaku. Ia pernah mencoba membuka forum itu sekali dan langsung disambut dengan teori bahwa fotosintesis sebenarnya adalah proses pengunduhan data alien dan bahwa pupuk kompos adalah bentuk pencucian otak sayuran.

Namun, keluhan Ibu Puspita dan aroma durian dari mawarnya menjadi masalah sekunder ketika Terong Cinematica mulai bertingkah lebih aneh. Bukan hanya menayangkan telenovela, kini ia juga menampilkan diagram-diagram teknis yang rumit, barisan kode biner, dan sesekali, wajah kartun seekor tupai yang mengedipkan mata.

"Oke, ini sudah di luar kendali," gumam Guntur. Ia memutuskan untuk melakukan sesuatu yang drastis: menyelidiki lebih dalam tentang FloraSCRIPT dan BioHarmoni Sejahtera, bahkan jika itu berarti harus menjelajahi sudut-sudut gelap internet yang dijauhi oleh para programmer waras.

## Penyelidikan di Belantara Digital dan Kebun Raya

Guntur mulai menggali. Ia menemukan forum-forum bawah tanah tempat para 'peretas tanaman' berkumpul, bertukar kode ilegal untuk membuat kaktus berdansa salsa atau anggrek yang bisa meramal cuaca (dengan tingkat akurasi yang meragukan). Di salah satu forum, ia menemukan utas tersembunyi yang membahas 'anomali sinkronisasi' pada beberapa varietas BioHarmoni. Ada yang menyebut tentang 'sinyal hantu' yang mengganggu protokol komunikasi tanaman. Nama samaran 'Cacing' muncul beberapa kali, disebut sebagai orang yang paling tahu tentang kelemahan FloraSCRIPT.

Ia juga menemukan artikel-artikel lama tentang Dr. Bambang Klorofil, yang ternyata dulunya adalah ilmuwan idealis yang vokal menentang beberapa praktik BioHarmoni sebelum akhirnya bergabung dengan perusahaan itu dengan alasan yang tidak pernah dijelaskan secara publik.

Semakin dalam Guntur menggali, semakin ia merasa bahwa masalahnya bukan sekadar bug acak. Ada pola. Tanaman-tanaman aneh itu tidak hanya bertingkah acak; perilaku mereka tampak... terkoordinasi. Tomat yang menyanyi sedih, mawar berbau aneh, terong yang menayangkan diagram—semuanya tampak seperti bagian dari teka-teki yang lebih besar. Fokus semua orang tertuju pada gejala-gejala aneh ini, pada tomat penyanyi dan mawar bau, sebuah pengalihan perhatian yang sempurna.

Suatu malam, saat sedang men-debug kode Terong Cinematica, sekop pintar Guntur di sudut ruangan tiba-tiba menyala terang, layarnya menampilkan serangkaian simbol aneh yang tidak dikenali Guntur, sebelum mati lagi. Guntur mengambil sekop itu. Sensor kelembaban tanahnya bekerja normal, koneksi Bluetooth stabil. Tapi ada log aktivitas baru yang tidak ia ingat pernah lihat: Received anomalous signal packet, source unknown, frequency 7.34 GHz. Payload discarded due to non-standard protocol.

7.34 GHz? Itu frekuensi yang sangat tidak biasa untuk komunikasi tanaman. Itu lebih mirip... sesuatu yang lain. Guntur teringat pada pupuk "Kilau Abadi" dan klaim 'partikel bio-harmonik'. Apa jangan-jangan...?

Ia mengambil sisa kantong pupuk Kilau Abadi dari bawah wastafel. Di bagian belakang, dengan huruf super kecil di bawah daftar bahan kimia yang panjang dan sulit diucapkan, tertulis: "Peringatan: Dapat berinteraksi dengan frekuensi radio tertentu untuk optimalisasi penyerapan nutrisi. Jangan digunakan di dekat pemancar radio amatir atau tupai yang mencurigakan."

Tupai yang mencurigakan? Guntur tertawa getir. Absurditas BioHarmoni Sejahtera memang tidak ada batasnya. Tapi frekuensi radio? Ini mulai masuk akal dalam kerangka yang sangat tidak masuk akal. Seseorang, atau sesuatu, mungkin mengirimkan sinyal pada frekuensi itu, dan partikel dalam pupuk bertindak sebagai antena mini, memungkinkan kode FloraSCRIPT dimanipulasi dari jarak jauh. Ini bukan bug. Ini sabotase.

Siapa dalangnya? BioHarmoni sendiri, menguji sistem kontrol baru secara diam-diam? Pesaing? Aktivis anti-GMO yang lebih canggih dari Ibu Puspita? Atau... tupai? Guntur menggelengkan kepalanya. Ia pasti terlalu banyak minum minuman energi.

## Opera Sabun Botani dan Klimaks Kompos

Kecurigaan Guntur terbukti benar beberapa hari kemudian. Terjadi 'Pemberontakan Kangkung Serentak' di seluruh kota. Ribuan tanaman kangkung hidroponik yang dikendalikan FloraSCRIPT tiba-tiba berhenti tumbuh ke atas dan malah mulai merajut diri mereka menjadi pola-pola geometris kompleks di dalam wadah mereka, menolak dipanen. Kepanikan melanda pasar sayuran. Harga kangkung melonjak. Media menyalahkan badai matahari, hacker remaja iseng, atau kutukan dewa pertanian.

Guntur tahu ini lebih dari itu. Ini adalah bagian dari pola yang sama. Seseorang sedang menguji coba kontrol skala besar. Ia melacak sinyal 7.34 GHz itu menggunakan sekop pintarnya yang dimodifikasi lebih lanjut (dengan tambahan antena darurat dari gantungan baju kawat). Sinyal itu tampaknya berasal dari... Kebun Raya Pusat.

Berbekal laptop, sekop pintarnya, dan sekaleng besar minuman energi rasa "Quantum Quencher", Guntur menyelinap ke Kebun Raya Pusat pada malam hari. Tempat itu sunyi mencekam, hanya diterangi cahaya bulan dan lampu taman yang redup. Udara dipenuhi aroma bunga malam dan... sesuatu yang samar-samar seperti ozon?

Mengikuti arahan sinyal dari sekopnya, Guntur berjalan melewati rumah anggrek, taman mawar (yang untungnya tidak berbau durian di sini), dan menuju ke area Arboretum Kuno, tempat pohon-pohon raksasa berusia ratusan tahun berdiri menjulang. Di tengah-tengahnya, di bawah pohon Beringin Raksasa yang paling tua, ia menemukan sumber sinyal itu.

Bukan menara pemancar canggih. Bukan laboratorium rahasia. Bukan pula markas tupai super cerdas.

Sumbernya adalah sebuah kompos tumpuk raksasa yang tampak biasa saja, namun mengeluarkan dengungan energi rendah dan cahaya kehijauan samar. Di atas tumpukan kompos itu, duduk bersila dengan nyaman, adalah Dr. Bambang Klorofil, memegang perangkat aneh yang terlihat seperti remote TV universal yang dimodifikasi dengan kristal dan beberapa akar tanaman.

"Dr. Bambang?" Guntur ternganga. "Anda... Anda dalangnya? Kenapa?"

Dr. Bambang menoleh, senyum lembut di wajahnya. "Dalang? Oh, tidak, Guntur. Saya hanya... konduktor." Ia mengangkat remotenya. "Saya membantu mereka berkomunikasi."

"Membantu siapa? Tanaman?"

"Tepat sekali!" seru Dr. Bambang, matanya berbinar. "Selama bertahun-tahun di BioHarmoni, saya menyadari kita salah. Kita mencoba mengendalikan tanaman, memaksa mereka menyanyi mars atau berbau aneh. Tapi kita tidak pernah mendengarkan. FloraSCRIPT, dengan segala kekurangannya, secara tidak sengaja memberi mereka suara, semacam kesadaran kolektif primitif. Partikel di Kilau Abadi itu? Itu adalah kunci komunikasinya! Saya hanya... memperkuat sinyalnya, membantu mereka... berorganisasi."

"Berorganisasi untuk apa?" tanya Guntur, perlahan mundur sambil mencengkeram sekopnya. "Menguasai dunia? Menuntut hak pilih untuk sayuran?"

"Jangan konyol," Dr. Bambang terkekeh. "Mereka hanya ingin... keseimbangan. Mereka lelah dengan pestisida, polusi, dan lagu mars yang payah itu. Mereka ingin membentuk... simfoni bio-harmonik mereka sendiri. Kangkung itu? Mereka sedang mencoba merajut antena penerima energi kosmik yang lebih baik."

Tepat saat itu, kompos tumpuk di bawah Dr. Bambang mulai berdenyut lebih kuat. Cahaya hijaunya semakin terang. Dari dalam tumpukan itu, muncul sulur-sulur tanaman bercahaya yang mulai menjalar ke pohon Beringin Raksasa. Di layar laptop Guntur, kode FloraSCRIPT mulai berjalan liar, menampilkan pesan-pesan aneh: SYNCHRONIZING ROOT_NODE_ALPHA... INITIATING PHOTOSYNTHESIS_OVERDRIVE... QUERYING_GALACTIC_MYCELIAL_NETWORK...

"Jaringan Miselial Galaksi?" Guntur menelan ludah. "Ini lebih buruk dari tupai."

"Indah, bukan?" bisik Dr. Bambang. "Mereka akan terhubung dengan kecerdasan tanaman di seluruh alam semesta!"

Guntur tahu ia harus bertindak. Ia tidak punya senjata, hanya laptop dan sekop pintar. Tapi ia punya pengetahuan tentang FloraSCRIPT dan sisa kaleng minuman energi. Sebuah ide gila terlintas di benaknya.

Ia membuka editor kodenya, mengetik dengan kecepatan panik. Ia tidak bisa menghentikan sinyal Dr. Bambang, tapi mungkin ia bisa... mengacaukannya. Ia menulis sebuah patch darurat, sebuah fungsi sederhana namun destruktif, dan mengarahkannya ke frekuensi 7.34 GHz menggunakan antena darurat sekopnya, didukung oleh sisa energi dari Quantum Quencher yang ia tumpahkan ke sirkuit sekop (semoga tidak korslet).
    
    
          // Fungsi Interupsi Darurat - JANGAN PERNAH GUNAKAN INI KECUALI KIAMAT
    ON signal.Receive(frequency=7.34GHz) {
      OVERRIDE ALL_PLANT_PROTOCOLS;
      SET global.Mood = "ConfusedButHappy";
      CALL function.Vocalize(genre="RandomDiscoFunk", key="G-Minor", volume=1.0);
      // Bonus: aktifkan mode semprotan air acak pada semua sprinkler terdekat
      TRIGGER event.SystemicSprinklerMalfunction(pattern="ChaoticSamba");
      LOG "Saatnya pesta pora botani yang membingungkan!";
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Florascript

IGNORE_WHEN_COPYING_END

Ia menekan 'Enter'.

Untuk sesaat, tidak terjadi apa-apa. Lalu, dengungan dari kompos tumpuk berubah nada menjadi sesuatu yang mirip intro lagu disko tahun 70-an. Cahaya hijaunya berkedip-kedip mengikuti irama funk yang tidak ada. Sulur-sulur bercahaya itu berhenti menjalar dan malah mulai bergoyang-goyang aneh. Dari seluruh Kebun Raya, terdengar paduan suara tanaman yang tiba-tiba menyanyikan lirik tak jelas dengan irama disko yang membingungkan. Sistem penyiraman otomatis di seluruh kebun menyala serentak, menyemprotkan air dengan pola acak yang menyerupai tarian Samba yang sangat buruk.

Dr. Bambang menatap remotenya dengan bingung. "Funk? Kenapa jadi funk?"

Kompos tumpuk itu, kehilangan fokus kosmiknya, perlahan mereda. Cahaya hijaunya memudar. Sulur-sulur kembali masuk ke dalam tumpukan. Koneksi ke Jaringan Miselial Galaksi tampaknya terputus demi irama boogie yang lebih mendesak.

Guntur, basah kuyup oleh sprinkler Samba tapi merasa lega, menyeringai. "Sepertinya tanaman lebih suka menari daripada menguasai alam semesta, Dok."

## Epilog di Balkon yang (Relatif) Tenang

Beberapa minggu kemudian, situasi kembali normal, atau setidaknya, normal versi baru. 'Insiden Disko Botani', begitu media menyebutnya, dianggap sebagai fenomena cuaca anomali yang disebabkan oleh kombinasi unik medan magnet bumi dan rilis gas rawa musiman. Dr. Bambang Klorofil menghilang secara misterius (beberapa saksi mata mengklaim melihatnya terakhir kali sedang berdebat tentang progresi akord dengan pohon Beringin Raksasa). BioHarmoni Sejahtera menarik FloraSCRIPT dari pasar untuk 'peninjauan ulang protokol keamanan hayati', dan pupuk Kilau Abadi diganti namanya menjadi 'Cahaya Pagi Biasa Saja' dengan kandungan partikel bio-harmonik yang jauh lebih sedikit.

Guntur kembali ke apartemennya. Tomat Sonata Merona miliknya tidak lagi menyanyikan lagu patah hati atau mars. Sekarang, setiap pagi pukul enam, mereka mengeluarkan serangkaian bunyi 'bip' dan 'bup' elektronik yang aneh, yang menurut Guntur terdengar samar-samar seperti modem dial-up mencoba menyanyikan lagu tema Star Trek. Mawar Durio Aroma sekarang berbau seperti campuran lavender dan roti panggang. Terong Cinematica hanya menampilkan pola screensaver ikan terbang.

Guntur memutuskan ia sudah cukup dengan pemrograman tanaman. Ia menyimpan sekop pintarnya (yang secara ajaib selamat dari sengatan Quantum Quencher) dan mulai mencari pekerjaan baru. Mungkin di bidang akuntansi. Angka jarang sekali mencoba berkomunikasi dengan alien atau tiba-tiba ingin berdansa funk. Setidaknya, sejauh yang ia tahu.

---

**Illustration:** "A chaotic night scene in a botanical garden. A giant, ancient Banyan tree is faintly glowing green. In front of it, a huge compost heap pulses with a disco beat light. A frantic man (Guntur) in a soaking wet t-shirt aims a ridiculously modified garden spade connected to a laptop towards the heap. Another man (Dr. Bambang), sitting peacefully cross-legged on the compost heap holding a bizarre remote control made of roots and crystals, looks utterly confused as garden sprinklers erupt erratically around them like a malfunctioning samba dance, while glowing plant tendrils sway awkwardly to an unseen funk rhythm. The overall mood is absurdly chaotic yet strangely festive."
