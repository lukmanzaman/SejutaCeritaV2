# Kode Untuk Kengerian Kapitalis

Guntur Gelagapan menatap layar monitornya dengan ekspresi yang biasanya hanya terlihat pada orang yang baru saja diberitahu bahwa hamster peliharaannya telah menulis sebuah manifesto politik dan mencalonkan diri sebagai presiden galaksi. Di depannya, berkedip-kedip dengan semangat yang tidak pada tempatnya, adalah baris kode pertama dari proyek terbarunya: BEGIN PROGRAM SpooktacularEngine.

Proyek ini, yang disodorkan kepadanya oleh atasannya yang selalu optimis secara membabi buta, Bapak Baskoro Bingung, adalah menciptakan sebuah bahasa pemrograman baru dari nol. Bukan sembarang bahasa pemrograman, tentu saja. Itu terlalu mudah. Bahasa ini harus dirancang secara spesifik dan eksklusif untuk mengendalikan setiap aspek dari wahana rumah hantu terbaru milik Perusahaan Hiburan Gelap Gulita (PHGG), yang diberi nama bombastis "Malam Mencekam Milenial".

"Guntur, anak muda!" Suara Baskoro menggelegar dari ambang pintu kubikel Guntur, menyentakkan programmer malang itu dari perenungannya yang suram. Baskoro, seorang pria paruh baya dengan antusiasme yang hanya bisa disaingi oleh seekor anak anjing yang baru saja menemukan sekantong penuh kafein, melangkah masuk sambil membawa sebuah papan klip yang tampak lebih mengancam daripada seharusnya. "Bagaimana kemajuan SPOOKTRAN kita?"

Guntur berdeham. "Eh, masih tahap awal, Pak. Saya sedang memikirkan sintaks dasar untuk, eh, 'manifestasi entitas spektral'."

"Bagus, bagus!" Baskoro menepuk punggung Guntur cukup keras hingga paru-parunya nyaris bertukar tempat dengan lambungnya. "Pastikan sintaksnya intuitif, ya! Kita ingin tim kreatif bisa menggunakannya dengan mudah. Mungkin sesuatu seperti MakeGhostAppear(Location.CORRIDOR_THREE, ScareLevel.PRETTY_SCARY, GhostType.LONG_HAIRED_LADY)? Oh, dan tambahkan parameter opsional untuk 'tingkat kesedihan' hantunya! Penting untuk branding!"

Guntur menghela napas dalam-dalam, mencoba mengabaikan rasa sakit di punggungnya dan absurditas permintaan itu. "Tentu, Pak. Tingkat kesedihan. Saya catat." Ia mengetik dengan enggan: // TODO: Implement variable sadness levels for spectral entities. Consider existential angst parameter? No, too complex.

Bahasa yang sedang ia rancang, yang oleh Baskoro dijuluki SPOOKTRAN (SPectral Operation Oriented Kode for Terrifying Recreational ANimation), harus bisa mengontrol semuanya: mulai dari pencahayaan atmosferik yang redup, suara langkah kaki misterius yang muncul entah dari mana, mesin kabut yang bekerja terlalu baik, hingga boneka animatronik yang paling mutakhir (dan mahal) yang bisa melompat keluar sambil meneriakkan kutipan motivasi yang salah sasaran.

Masalahnya, Guntur merasa ini semua agak berlebihan. Kenapa tidak pakai saja bahasa pemrograman yang sudah ada? Python? C++? Bahkan JavaScript dengan segala keanehannya tampak lebih masuk akal.

"Pak," Guntur mencoba menyela, "dengan segala hormat, apakah kita benar-benar perlu bahasa baru? Kita bisa saja membuat library atau framework di atas..."

"Ah, Guntur," potong Baskoro, melambaikan tangannya dengan gaya seorang konduktor orkestra yang baru saja diminta memainkan simfoni menggunakan sendok garpu. "Itu pemikiran lama! Kuno! Kita ini inovator! Pelopor! Kita menciptakan pengalaman! Dan pengalaman terbaik dimulai dari fondasi yang dibuat khusus! Bayangkan potensi pemasarannya! 'Wahana Rumah Hantu Pertama yang Diprogram dengan Bahasa Spektral Revolusioner!' Itu akan menarik perhatian media!"

Guntur hanya bisa pasrah. Logika Baskoro seringkali berjalan di jalur yang berbeda dari logika manusia pada umumnya, sebuah jalur yang tampaknya diaspal dengan antusiasme murni dan ketidaktahuan yang membahagiakan.

## Sintaks Setan dan Bug Berbisik

Bulan-bulan berikutnya adalah kabut panjang malam tanpa tidur, kopi basi, dan perdebatan sengit dengan dirinya sendiri mengenai apakah kurung kurawal lebih 'menyeramkan' daripada kata kunci BEGIN dan END. Guntur memutuskan untuk mengadopsi sintaks yang aneh, campuran antara Pascal, LISP, dan buku resep masakan neneknya.

Contohnya, untuk memicu lompatan kejutan Pocong di koridor tertentu:
    
    
          PROCESS ScareEvent_PocongJump_Corridor7;
      ACTIVATE Animatronic(ID: POCONG_02, LocationRef: CorridorMap.Point_7B);
      SET Animatronic(ID: POCONG_02, Action: JUMP_FORWARD_WITH_GIGGLE);
      PLAY SoundEffect(Library: AudioGhastly, File: "Pocong_Giggle_Loop.wav", Volume: 9);
      TRIGGER LightingEffect(Preset: STROBE_PANIC_RED, Duration: 0.7s);
      IF Visitor.HeartRate > 150 THEN
        DELAY (2s); // Beri waktu untuk menenangkan diri sedikit
        WHISPER Audio(Channel: HiddenSpeaker_7C, Text: "Sudah kuduga kau akan lewat sini...", Voice: CREEPY_CHILD);
      END_IF;
    END_PROCESS;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Spooktran

IGNORE_WHEN_COPYING_END

Ada juga fungsi-fungsi yang lebih esoterik, seperti CalculateAmbience(AtmosphereType: DREAD, HumidityLevel: CLAMMY) atau ScheduleRandomObjectMovement(Object: RockingChair_OldWing, Intensity: GENTLE_CREAKING). Guntur bahkan, dalam momen keisengan yang didorong oleh kurang tidur, menambahkan sebuah fungsi eksperimental: TriggerRandomPoltergeistEvent(Probability: 0.001%, QuantumEntanglementRequired: TRUE). Ia membayangkan fungsi ini tidak akan pernah benar-benar aktif, membutuhkan kondisi acak yang hampir mustahil terjadi di dunia nyata, semacam lelucon kosmik tersembunyi di dalam kode. Ia meletakkannya di sana lebih sebagai monumen kecil untuk kewarasannya yang mulai menipis.

Tentu saja, mengembangkan bahasa baru dari nol penuh dengan tantangan. Bug-bug aneh mulai bermunculan seperti jamur di musim hujan. Suatu kali, perintah untuk membuat pintu terbanting malah memicu dispenser sabun di toilet staf mengeluarkan saus tomat. Di lain waktu, suara tangisan kuntilanak yang seharusnya menyayat hati malah terdengar seperti tawa riang seorang bayi yang baru diberi es krim.

"Guntur!" Suara melengking datang dari ujung koridor. Dewi Dengki, programmer senior lain yang tampaknya hidup dari kopi hitam pekat dan rasa iri terhadap siapa saja yang mendapat proyek menarik, berdiri di sana dengan tangan di pinggang. "Kode 'hantu berbisik' mu baru saja mengirimkan resep rendang ke sistem ticker saham di lobi! Direksi tidak senang!"

Guntur mengusap wajahnya. "Itu... bukan fitur, Dewi. Itu bug. Mungkin ada memory leak yang merembes ke modul komunikasi antar-departemen."

Dewi mendengus. "Atau mungkin SPOOKTRAN-mu itu memang dirancang oleh badut sirkus. Kenapa tidak pakai Java saja seperti orang normal?"

"Pak Baskoro ingin sesuatu yang... unik," gumam Guntur, terlalu lelah untuk berdebat. Ia tahu Dewi mengincar proyek ini sejak awal, dan kegagalannya akan menjadi sumber kebahagiaan tak terbatas bagi wanita itu.

## Pengujian Spektral dan Masukan Aneh

Akhirnya, wahana "Malam Mencekam Milenial" mulai terbentuk secara fisik. Dinding-dinding palsu didirikan, kabel-kabel menjuntai seperti usus logam, dan properti-properti menyeramkan – lukisan dengan mata yang seolah mengikuti, kursi goyang tua yang berderit sendiri, koleksi boneka porselen yang tatapannya kosong – mulai dipasang di tempatnya. Salah satu properti yang paling menonjol adalah sebuah lukisan besar di aula utama, menggambarkan seorang wanita bangsawan era kolonial dengan senyum yang ambigu dan mata yang tampak hidup. Guntur secara khusus diminta oleh tim desain untuk memastikan lampu sorot selalu mengenai mata lukisan itu dengan cara tertentu. "Detail kecil," kata desainer itu, "tapi menambah atmosfer." Guntur hanya mengangguk dan menambahkan perintah EnsureSpotlightAlignment(Target: Painting_Noblewoman.Eyes, Precision: HIGH) ke dalam kode inisialisasi.

Tibalah saatnya untuk pengujian awal. Baskoro, dengan semangatnya yang tak tergoyahkan, telah menyewa seorang 'konsultan keaslian spektral'. Guntur mengharapkan seorang aktor atau mungkin seorang akademisi paranormal. Yang muncul adalah seorang wanita paruh baya bernama Mbak Kunti Kesepian. Ia memperkenalkan dirinya bukan sebagai aktris, tapi sebagai "perwakilan independen dari komunitas non-jasadiah lokal".

Guntur menatap Baskoro, mencari tanda-tanda bahwa ini adalah lelucon. Baskoro hanya mengedipkan mata dengan antusias.

Mbak Kunti, yang penampilannya biasa saja kecuali matanya yang tampak melihat menembus lapisan realitas (atau mungkin hanya efek pencahayaan kantor yang buruk), berjalan melewati prototipe wahana dengan langkah tenang. Sesekali ia berhenti, memiringkan kepala seolah mendengarkan sesuatu yang tidak bisa didengar orang lain.

"Animatronik pocong di koridor tujuh," katanya setelah tur singkat, suaranya datar. "Lompatannya kurang... berdosa. Terlalu mekanis. Seharusnya ada sedikit keraguan, sedikit penyesalan di setiap lompatan."

Guntur mencatat dengan bingung. "Kurang berdosa. Oke."

"Dan suara tangisan di loteng," lanjut Mbak Kunti. "Frekuensinya salah. Terlalu banyak kesedihan duniawi, kurang getaran dari sisi lain. Coba naikkan sedikit di kisaran 7.83 Hz, tapi modulasi amplitudonya harus tidak teratur, seperti detak jantung yang panik."

"Saya... akan coba," jawab Guntur, bertanya-tanya bagaimana ia akan menerjemahkan 'getaran dari sisi lain' menjadi kode C++. Atau, lebih tepatnya, SPOOKTRAN.

"Oh, dan lukisan wanita bangsawan itu," tambah Mbak Kunti sambil menunjuk ke arah aula utama. "Energinya kuat di sana. Pastikan kodenya tidak terlalu... berisik di sekitarnya. Dia tidak suka diganggu dengan sinyal digital yang kasar."

Guntur melirik lukisan itu. Mata wanita itu seolah balas menatapnya dengan sedikit celaan. Ia merasakan bulu kuduknya berdiri. Mungkin hanya sugesti, pikirnya. Atau mungkin kurang tidur. Ia memutuskan untuk mengabaikan komentar terakhir Mbak Kunti sebagai omong kosong mistis.

## Debugging Eksistensial dan Fitur Absurd

Semakin dekat hari pembukaan, semakin aneh pula masalah yang dihadapi Guntur. Bug yang muncul bukan lagi sekadar kesalahan logika pemrograman biasa. Kadang-kadang, efek suara atau lampu menyala sendiri tanpa ada perintah yang tercatat di log sistem. Properti kecil seperti buku atau vas bunga ditemukan berpindah tempat di pagi hari, meskipun petugas kebersihan bersumpah tidak menyentuhnya.

Guntur mulai mencurigai sabotase dari Dewi, tapi tidak ada bukti. Kode Dewi selalu rapi, dan alibinya selalu kuat. Ia mulai menghabiskan waktu berjam-jam menelusuri log SPOOKTRAN, mencari anomali, pola tersembunyi, atau jejak campur tangan eksternal. Yang ia temukan hanyalah keheningan digital yang membingungkan, diselingi oleh perintah-perintah normal yang seharusnya tidak menyebabkan efek yang diamati.

Sementara itu, Baskoro terus datang dengan permintaan fitur baru yang semakin absurd.

"Guntur! Ide brilian!" seru Baskoro suatu pagi, menyerbu kubikel Guntur sambil membawa donat berwarna neon. "Bagaimana kalau kita buat hantu genderuwonya bisa menawarkan kopi luwak kepada pengunjung? Itu sentuhan lokal yang eksotis!"

"Pak," kata Guntur dengan sabar, "Genderuwo itu seharusnya menakutkan, bukan barista."

"Tapi bayangkan kejutannya! Pengunjung masuk, tegang, lalu tiba-tiba ditawari kopi termahal di dunia oleh makhluk berbulu besar! Itu humor gelap yang cerdas!"

"Animatroniknya tidak dirancang untuk memegang cangkir, Pak. Dan menambahkan modul penyeduh kopi ke dalamnya akan... rumit."

"Ah, detail teknis!" Baskoro melambaikan tangannya. "Pikirkan solusinya! Kamu kan jenius!"

Guntur menghela napas lagi. Rasanya seperti mencoba menjelaskan relativitas umum kepada seekor marmut yang terlalu banyak minum minuman energi. Ia memutuskan untuk menambahkan komentar // TODO: Explore feasibility of coffee-serving cryptid. Low priority. ke dalam daftar tugasnya yang sudah sepanjang sungai Amazon.

Fokus Guntur kini terbagi. Di satu sisi, ia harus mengejar deadline dan memuaskan permintaan aneh Baskoro. Di sisi lain, ia semakin yakin bahwa ada sesuatu yang aneh sedang terjadi di wahana itu, sesuatu yang tidak ada hubungannya dengan kode atau perangkat keras. Ia mulai memperhatikan lukisan wanita bangsawan itu lebih saksama. Kadang-kadang, ia bersumpah melihat senyum wanita itu sedikit berubah, atau matanya melirik ke arahnya saat ia lewat. Ia juga mulai memberi perhatian lebih pada masukan Mbak Kunti, meskipun ia masih tidak yakin apakah wanita itu benar-benar berkomunikasi dengan 'sisi lain' atau hanya seorang metode aktor yang sangat berbakat.

## Malam Sebelum Kekacauan

Malam sebelum pembukaan resmi, bencana melanda. Seluruh sistem "Malam Mencekam Milenial" tiba-tiba mati total. Layar monitor menjadi gelap, lampu darurat berkedip-kedip lemah, dan keheningan yang menindas menyelimuti wahana yang setengah jadi itu.

Guntur panik. Ia memeriksa pasokan listrik, koneksi jaringan, server utama – semuanya tampak normal. Tapi sistem tetap mati. Log terakhir tidak menunjukkan adanya error fatal, hanya pemutusan mendadak yang tidak dapat dijelaskan.

Baskoro mondar-mandir seperti singa dalam sangkar, bergumam tentang investor, reputasi perusahaan, dan kemungkinan harus kembali menjual ensiklopedia dari pintu ke pintu. Dewi Dengki muncul sebentar, memberikan senyum tipis penuh kemenangan, sebelum menghilang lagi ke dalam bayang-bayang.

Guntur duduk di depan konsol yang mati, kepalanya terkubur di tangannya. Ini akhir karirnya. PHGG akan menuntutnya hingga ia hanya punya celana pendek dan sikat gigi.

Tiba-tiba, ia merasakan hawa dingin di belakang lehernya. Ia mendongak. Tidak ada siapa-siapa. Tapi kemudian, ia mendengar suara bisikan lembut, begitu pelan hingga hampir tidak terdengar.

"Energinya... terlalu kacau..."

Guntur melompat dari kursinya. "Siapa di sana?"

Keheningan. Lalu bisikan itu kembali, seolah datang dari sudut ruangan yang paling gelap, atau mungkin dari dalam kepalanya sendiri.

"Fungsi acakmu... kau meremehkannya. Dan... lukisan itu... dia tidak suka kebisingan..."

Guntur teringat fungsi TriggerRandomPoltergeistEvent() yang ia buat sebagai lelucon. Mungkinkah? Tidak masuk akal. Kondisi kuantumnya hampir mustahil terpenuhi. Dan lukisan itu? Apa hubungannya?

Tapi keputusasaan adalah motivator yang kuat. Dengan tangan gemetar, Guntur berhasil menyalakan laptop cadangannya, terhubung ke sistem melalui jalur debug darurat yang hanya ia yang tahu. Ia membuka kode SPOOKTRAN.

Ia menatap baris TriggerRandomPoltergeistEvent(). Haruskah ia menonaktifkannya? Atau... haruskah ia melakukan sesuatu yang lebih gila? Teringat komentar Mbak Kunti dan bisikan misterius itu, ia menambahkan beberapa baris kode baru, mengikat probabilitas fungsi acak itu dengan sensor cahaya yang diarahkan ke lukisan wanita bangsawan. Semakin banyak 'kebisingan' atau aktivitas tak terduga di dekat lukisan, semakin rendah probabilitas fungsi itu aktif. Sebaliknya, jika suasana di sekitar lukisan tenang dan 'hormat', probabilitasnya akan sedikit meningkat. Itu adalah logika yang benar-benar gila, tidak berdasarkan prinsip pemrograman apa pun yang ia kenal, lebih seperti mencoba menenangkan dewa digital yang pemarah.

Dengan napas tertahan, ia mengunggah perubahan kode itu dan melakukan reboot paksa pada sistem utama.

Lampu-lampu berkedip, lalu menyala stabil. Monitor kembali hidup. Sistem berjalan. Entah bagaimana, berhasil.

## Kengerian yang Sukses Besar

Pembukaan "Malam Mencekam Milenial" adalah sukses besar. Bahkan terlalu sukses. Pengunjung keluar dengan wajah pucat pasi, beberapa tertawa histeris, yang lain menangis, tapi semuanya setuju bahwa itu adalah wahana rumah hantu paling menakutkan dan paling realistis yang pernah mereka coba.

Efeknya sempurna. Lompatan kejut terjadi di saat yang paling tidak terduga. Suara-suara muncul dari tempat yang mustahil. Benda-benda kecil bergerak sendiri dengan cara yang halus namun meresahkan. Animatronik bergerak dengan kelancaran yang mengerikan, tatapan mata mereka seolah benar-benar hidup.

Baskoro berseri-seri, menepuk punggung Guntur (lagi), dan berbicara tentang ekspansi global. Dewi Dengki mencoba wahana itu sendiri dan keluar dengan wajah lebih pucat dari biasanya, menolak berkomentar.

Guntur, meskipun lega proyeknya berhasil, merasa ada yang tidak beres. Efek-efeknya jauh lebih baik, lebih organik, lebih cerdas daripada yang ia program. Ada nuansa halus, waktu yang tepat, dan bahkan sentuhan improvisasi yang tidak mungkin dihasilkan oleh algoritmanya, secanggih apa pun SPOOKTRAN.

Malam itu, sendirian di kantornya yang sunyi, Guntur memeriksa log sistem sekali lagi. Semuanya tampak normal di permukaan. Perintah SPOOKTRAN dieksekusi, sensor melaporkan data yang diharapkan. Tapi kemudian ia melihatnya. Di sela-sela ribuan baris log standar, ada anomali-anomali kecil. Sensor suhu di dekat lukisan wanita bangsawan kadang-kadang turun beberapa derajat secara tiba-tiba tanpa alasan yang jelas. Mikrofon tersembunyi sesekali menangkap suara bisikan frekuensi rendah yang tidak cocok dengan file audio mana pun di perpustakaan suara.

Dan yang paling aneh, fungsi TriggerRandomPoltergeistEvent() yang ia modifikasi ternyata aktif beberapa kali selama jam operasional, meskipun log menunjukkan kondisi kuantum yang diperlukan sama sekali tidak terpenuhi. Namun, setiap kali fungsi itu aktif, tidak ada efek kacau yang terjadi. Sebaliknya, log hanya mencatat pesan singkat yang tidak ia program: SYSTEM HARMONIZED. AMBIENCE OPTIMIZED BY LOCAL ENTITY. PLEASE MAINTAIN RESPECTFUL SILENCE NEAR THE PORTRAIT.

Guntur menatap layar, rasa dingin menjalari tulang punggungnya. Apakah SPOOKTRAN benar-benar bekerja? Atau apakah ia, tanpa sengaja, telah menciptakan jembatan digital ke sesuatu yang lain? Sesuatu yang kini menjadi bagian dari sistem, mengoptimalkan kengerian dengan caranya sendiri?

Seminggu kemudian, Baskoro masuk ke kubikel Guntur, kali ini tidak dengan senyum lebar, melainkan dengan kerutan di dahi.

"Guntur," katanya, suaranya sedikit lebih pelan dari biasanya. "Bagian keuangan baru saja mengirimiku ini." Ia menyodorkan selembar kertas. Itu adalah faktur.

Penerima: Departemen Operasional Wahana, PHGG.  
Pengirim: Konsultan Spektral & Manajemen Atmosfer Non-Jasmani (KSMANJ).  
Deskripsi Layanan: Optimalisasi Pengalaman Horor, Penyesuaian Energi Lokal, dan Debugging Interdimensional Lanjutan (Wahana "Malam Mencekam Milenial").  
Jumlah Tagihan: "Sebuah pengakuan tulus atas keberadaan kami sudah cukup... untuk saat ini. Namun, donasi sukarela berupa sesajen kopi tubruk dan melati segar setiap Selasa Kliwon akan sangat dihargai."

Guntur menatap faktur itu, lalu ke arah Baskoro yang tampak bingung, lalu kembali ke monitor komputernya di mana kursor SPOOKTRAN berkedip-kedip dengan polosnya. Ia tidak tahu harus tertawa atau mulai mencari pekerjaan baru di bidang yang kurang... berisiko secara spektral. Mungkin akuntansi. Akuntansi terdengar aman. Relatif.

---

**Illustration:** "A stressed, slightly disheveled programmer (Guntur) sitting in a dimly lit, messy office cubicle, staring wide-eyed at a computer monitor displaying bizarre lines of code (PROCESS ScareEvent_PocongJump_Corridor7; ACTIVATE Animatronic(ID: POCONG_02); PLAY SoundEffect(File: "Pocong_Giggle_Loop.wav"); // TODO: Add variable sadness levels?). Behind him, barely visible in the shadows, the faint, translucent outline of a traditional Indonesian ghost (like a Kuntilanak) subtly adjusts a cable running into the computer, while another ghost (Pocong) peeks over the cubicle wall holding a cup of coffee. The overall mood is a mix of technological absurdity and subtle supernatural creepiness, humorous yet unsettling."
