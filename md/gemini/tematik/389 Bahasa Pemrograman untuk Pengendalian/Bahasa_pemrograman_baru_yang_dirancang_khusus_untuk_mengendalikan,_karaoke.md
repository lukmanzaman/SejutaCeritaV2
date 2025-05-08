# Algoritma Nada Sumbang Terstruktur

## Kelahiran Sebuah Keajaiban (atau Malapetaka) Sintaksis

Di sudut kota yang terkenal karena dua hal—kemacetan lalu lintasnya yang legendaris dan pilihan kulinernya yang secara konsisten mengecewakan—berdirilah sebuah monumen ketidaksempurnaan vokal: Tempat Karaoke "Gema Nada Sumbang Abadi". Tempat ini, seperti namanya, tidak pernah berpura-pura menjadi panggung bagi calon bintang. Ia adalah suaka bagi mereka yang percaya bahwa antusiasme dapat (dan seringkali harus) menggantikan bakat, bahwa volume adalah substitusi yang sah untuk intonasi, dan bahwa beberapa gelas minuman berwarna cerah dapat secara ajaib meningkatkan jangkauan oktaf seseorang (spoiler: tidak bisa, tapi keyakinan itu sendiri adalah bagian dari kesenangan).

Pemilik dan kurator utama dari simfoni sumbang ini adalah Bu Retno Wulandari, seorang wanita paruh baya dengan kesabaran setipis lapisan krom di mikrofon termurah Gema Nada Sumbang Abadi dan selera humor sekering gurun Atacama setelah musim kemarau panjang. Bisnisnya berjalan, yah, seperti bisnis karaoke pada umumnya: cukup untuk membayar tagihan listrik (yang selalu mengejutkan tingginya), gaji dua karyawan paruh waktu yang lebih sering terlihat bermain game ponsel daripada membersihkan tumpahan, dan sesekali mengganti bola lampu disko yang pecah akibat lemparan spontan sepatu hak tinggi saat klimaks lagu rock balada tahun 80-an.

Namun, ketenangan relatif (jika Anda bisa menyebut suara orang mencoba nada tinggi Mariah Carey sebagai 'tenang') di Gema Nada Sumbang Abadi akan segera terusik. Pengusiknya adalah Kasmirun Sang Pembangun Kata, seorang pria yang namanya terdengar seperti karakter dari dongeng yang salah belok ke seminar teknologi. Kasmirun adalah seorang programmer. Bukan sembarang programmer, tentu saja. Dia adalah jenis programmer yang percaya bahwa segala sesuatu di alam semesta, mulai dari pola migrasi burung walet hingga dinamika emosional dalam hubungan percintaan yang rumit, pada dasarnya dapat direduksi menjadi serangkaian fungsi, loop, dan variabel boolean. Dan obsesi terbarunya adalah karaoke.

"Bu Retno," Kasmirun memulai percakapan suatu Selasa sore yang lembap, matanya berbinar dengan semangat yang biasanya hanya terlihat pada ilmuwan gila sesaat sebelum menarik tuas besar bertuliskan 'Jangan Tarik Tuas Ini', "Saya punya solusi untuk semua masalah Anda."

Bu Retno, yang saat itu sedang berjuang membuka kaleng biskuit kedaluwarsa dengan obeng, hanya mendengus. "Masalah saya yang mana, Kasmirun? Yang tagihan air mendadak naik tiga kali lipat, atau yang pelanggan kamar nomor 3 kemarin ngotot kalau hantu Elvis menyanyikan duet 'Love Me Tender' bersamanya?"

"Bukan, Bu! Masalah yang lebih fundamental!" Kasmirun melebarkan tangannya seolah hendak memeluk seluruh konsep karaoke itu sendiri. "Ketidakefisienan! Subjektivitas! Kurangnya struktur dalam ekspresi vokal spontan!"

Bu Retno akhirnya berhasil membuka kaleng biskuit. Aroma debu dan sesuatu yang samar-samar mirip kapur barus menguar. "Maksudmu orang nyanyi fals?"

"Tepat! Tapi lebih dari itu!" Kasmirun mengeluarkan sebuah laptop yang penuh stiker kode QR dan gambar kucing memakai kacamata tebal. "Saya telah menciptakan... VokalScript!"

"Vokal... apa?"

"VokalScript! Bahasa pemrograman revolusioner yang dirancang khusus untuk mengendalikan, menganalisis, dan—ini bagian terbaiknya—mengoptimalkan pengalaman karaoke secara real-time!" Kasmirun mengetik beberapa baris kode dengan kecepatan jari yang mengaburkan batas antara manusia dan burung pelatuk yang terlalu banyak minum kopi. Di layar muncul baris-baris teks berwarna-warni yang tampak seperti campuran resep masakan rahasia dan diagram sirkuit pesawat ruang angkasa.
    
    
          FUNCTION nyanyi_lagu (judul_lagu, penyanyi) {
      IMPORT library:melodi_standar;
      IMPORT library:emosi_dasar;
    
      LET nada_awal = DETECT_NADA_INPUT(penyanyi.mikrofon);
      LET tempo_ideal = GET_TEMPO_LAGU(judul_lagu);
      LET tingkat_kepercayaan_diri = ESTIMATE_PD(penyanyi.volume, penyanyi.postur); // TODO: Perbaiki bug estimasi jika penyanyi mabuk
    
      IF (nada_awal < melodi_standar[judul_lagu].nada_minimum - TOLERANSI_FALS) {
        APPLY_AUTOTUNE(agresif: true, target_nada: melodi_standar[judul_lagu].nada_minimum);
        DISPLAY_WARNING("Nada Anda terlalu rendah! Coba lagi dengan semangat 45!", penyanyi.layar_monitor);
      } ELSE IF (nada_awal > melodi_standar[judul_lagu].nada_maksimum + TOLERANSI_FALS) {
        APPLY_AUTOTUNE(agresif: sangat_agresif, mode: 'penyelamatan_darurat');
        PLAY_SOUND_EFFECT("suara_kucing_kejepit.wav"); // Placeholder, ganti nanti
      }
    
      WHILE (penyanyi.sedang_bernyanyi) {
        SYNC_TEMPO(penyanyi.kecepatan_nyanyi, tempo_ideal);
        ANALYZE_EMOTION(penyanyi.ekspresi_wajah, lirik.makna_semantik); // Fitur Beta, sering crash
    
        // Filter Sumbang Dinamis
        IF (DETECT_SUMBANG(penyanyi.output_vokal) > AMBANG_BATAS_MENYEBALKAN) {
          FILTER_SUMBANG(level: 'halus'); // Opsi: 'halus', 'kasar', 'bungkam_total'
        }
    
        // Auto-Emoticon Feedback
        emotion_level = CALCULATE_EMOTIONAL_COHERENCE(penyanyi.vokal, emosi_dasar[judul_lagu].profil);
        DISPLAY_EMOTICON(emotion_level, layar_utama); // TODO: Tambah emoji baru (tertawa miris?)
      }
    
      CALCULATE_SCORE(akurasi_nada, sinkronisasi_tempo, koherensi_emosional_algoritmik);
      RETURN "Terima kasih telah menggunakan VokalScript! Skor Anda mungkin tidak penting, tapi data Anda sangat berharga bagi kami.";
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Vokalscript

IGNORE_WHEN_COPYING_END

Bu Retno menatap layar dengan ekspresi kosong. "Jadi... ini semacam... spell check untuk nyanyi?"

"Jauh lebih dari itu, Bu!" seru Kasmirun. "Ini adalah paradigma baru! Bayangkan, karaoke yang terstruktur, terukur, dan bebas dari penderitaan telinga akibat nada-nada yang tersesat! VokalScript akan menganalisis suara penyanyi secara real-time, mengoreksi nada sumbang secara otomatis, menyesuaikan tempo, bahkan memberikan feedback emosional berbasis algoritma!"

"Feedback emosional?" Bu Retno mengangkat alis. "Maksudnya komputernya bakal bilang 'Nyanyianmu barusan bikin aku pengen melompat dari jendela'?"

"Secara metaforis, mungkin," Kasmirun mengakui dengan sedikit enggan. "Tapi lebih ke menampilkan emoji yang sesuai di layar. Senyum untuk penampilan ceria, air mata untuk balada sedih..."

"Bagaimana kalau lagunya ceria tapi nyanyinya menyedihkan?"

Kasmirun berhenti sejenak. "Itu... kasus tepi yang menarik. Mungkin perlu conditional statement tambahan. Saya catat."

Dan begitulah, setelah negosiasi alot yang melibatkan janji Kasmirun untuk memperbaiki mesin kasir Bu Retno yang sering salah menghitung kembalian dan diskon besar-besaran untuk biaya instalasi (baca: gratis, dengan imbalan menjadi kelinci percobaan), VokalScript resmi dipasang di seluruh ruang karaoke Gema Nada Sumbang Abadi. Era baru karaoke terstruktur, atau setidaknya karaoke yang sangat membingungkan, telah dimulai.

## Instalasi Kabel dan Keraguan Eksistensial (Bu Retno)

Proses instalasi VokalScript bukanlah pemandangan yang menenangkan bagi Bu Retno. Kabel-kabel berwarna pelangi menjalar seperti tanaman rambat sintetis di sepanjang dinding, menghubungkan mikrofon, layar, speaker, dan unit pemrosesan pusat VokalScript (sebuah kotak hitam besar yang berdengung pelan dan sesekali mengeluarkan bunyi 'bloop' misterius) ke server utama yang ditempatkan Kasmirun di gudang belakang, di sebelah tumpukan kursi rusak dan koleksi kaset Betamax terlupakan.

"Kasmirun, yakin ini aman?" tanya Bu Retno, menunjuk ke sebuah kabel tebal berwarna ungu neon yang melilit gagang pintu darurat. "Warnanya kok mencurigakan?"

"Oh, itu kabel Quantum Harmonic Resonator," jawab Kasmirun santai, sambil mengencangkan baut pada perangkat aneh yang dipasangnya di langit-langit. "Untuk menstabilkan medan vokal kolektif. Masih prototipe, tapi teorinya solid."

"Medan vokal kolektif?" ulang Bu Retno. "Kedengarannya seperti sesuatu yang bisa menyebabkan orang tiba-tiba bernyanyi serempak tanpa alasan."

Kasmirun tertawa. "Haha, imajinasi Ibu liar sekali! Itu tidak mungkin. Paling banter hanya sedikit meningkatkan... empati auditori antar pengunjung. Sedikit saja." Ia lalu mengeluarkan sebuah remote kontrol gemuk berwarna abu-abu kusam, penuh tombol dengan simbol-simbol yang tidak Bu Retno kenali. Ada satu tombol yang sangat mencolok: besar, bulat, berwarna ungu terang, dengan ukiran spiral aneh di tengahnya.

"Remote universal VokalScript," Kasmirun memperkenalkannya dengan bangga. "Satu untuk mengendalikan semuanya. Pilih lagu, atur volume, aktifkan efek khusus..."

"Tombol ungu itu untuk apa?" tanya Bu Retno, menunjuk tombol mencolok itu.

Kasmirun tampak sedikit ragu. "Yang ungu itu... eh... prototipe stabilisator medan vokal kuantum. Teorinya sih begitu. Fungsinya untuk mereset semua parameter VokalScript ke default pabrik jika terjadi crash katastropik. Tapi... sebaiknya jangan disentuh dulu. Belum waktunya. Masih perlu kalibrasi." Ia menempelkan stiker kecil bertuliskan 'JANGAN DITEKAN (SERIUS)' di atas tombol itu. Bu Retno merasa tidak lebih tenang.

Demo pertama dilakukan di Ruang Melati, ruang karaoke terkecil yang biasanya dipesan oleh pasangan yang lebih tertarik saling menatap daripada menyanyi. Kasmirun memilih lagu pop generik dan mulai menyanyi dengan suara datar namun antusias.

PROCESSING INPUT... muncul di layar.  
DETECTING VOCAL SIGNATURE: KASMIRUN_S_K_V0.9BETA  
ANALYZING PITCH... WARNING: DEVIATION DETECTED +/- 15 SEMITONES  
APPLYING AUTO-TUNE LEVEL: AGGRESSIVE

Suara Kasmirun yang keluar dari speaker terdengar... aneh. Seperti suara manusia yang diproses melalui blender bersama beberapa robot mainan dan kaleng kerupuk. Nadanya memang tepat sasaran, tapi tanpa emosi, tanpa dinamika, hanya serangkaian nada steril yang dipaksakan.

ANALYZING EMOTIONAL CONTENT... RESULT: AMBIGUOUS (42% JOY, 38% MILD PANIC, 20% CONFUSION)  
Di sudut layar, muncul emoji wajah kuning dengan senyum kaku dan setetes keringat di dahi.

"Lihat, Bu Retno!" seru Kasmirun, mengabaikan kualitas suaranya yang mengerikan. "Bekerja! Koreksi nada real-time! Dan analisis emosi! Ini revolusioner!"

Bu Retno hanya bisa memijat pelipisnya. "Revolusioner atau mengerikan, aku belum yakin, Kasmirun. Tapi yang jelas, tagihan listrikku pasti akan revolusioner naiknya." Ia menatap tanaman plastik di pojok ruangan. Aneh, kenapa daunnya tampak sedikit lebih hijau dari biasanya? Dan apakah ia baru saja melihat potnya bergetar pelan? Mungkin hanya matanya yang lelah.

## Malam Pertama Bersama VokalScript: Sebuah Opera Kekacauan

Malam Jumat. Malam keramat bagi para pejuang vokal Gema Nada Sumbang Abadi. Dan malam ini adalah malam perdana VokalScript berinteraksi dengan populasi umum. Kasmirun duduk di sudut ruangan utama, laptop terbuka, dikelilingi kabel dan cangkir kopi kosong, wajahnya berseri-seri seperti seorang alkemis yang baru saja berhasil mengubah timah menjadi... lebih banyak timah, tapi dengan kilau yang sedikit berbeda.

Bu Retno berdiri di dekat pintu, memegang remote universal VokalScript dengan hati-hati, seolah itu adalah granat aktif dengan sumbu yang sangat pendek. Stiker 'JANGAN DITEKAN (SERIUS)' di tombol ungu itu seakan mengejeknya.

Pelanggan pertama yang menjadi korban—maaf, pengguna—VokalScript adalah Renggo Saputra. Renggo adalah legenda lokal. Bukan karena suaranya bagus (jauh dari itu), tapi karena kombinasi unik antara kepercayaan diri yang tak tergoyahkan, volume paru-paru yang mengalahkan klakson truk tronton, dan pilihan lagu yang selalu melibatkan nada tinggi yang sebaiknya diserahkan kepada profesional atau lumba-lumba terlatih.

"Malam, Bu Retno! Malam, Mas Kasmirun!" sapa Renggo dengan riang, membawa tiga temannya yang sudah tampak sedikit terpengaruh gravitasi (dan mungkin minuman lain). "Wah, ada mainan baru apa nih?" Ia menunjuk layar yang menampilkan logo VokalScript berputar-putar.

"Ini VokalScript, Mas Renggo," jelas Bu Retno dengan senyum paksa. "Sistem karaoke terbaru. Otomatis. Canggih."

"Otomatis benerin suara fals?" tanya Renggo, matanya berbinar.

"Secara teori," jawab Kasmirun dari sudutnya. "Silakan dicoba. Pilih lagu favorit Anda."

Renggo, tanpa ragu, memilih lagu rock klasik yang terkenal dengan jeritan vokalisnya yang melengking. Ia meraih mikrofon dengan gaya seorang bintang rock kawakan.

DETECTING VOCAL SIGNATURE: RENGGO_S_V1.0 (UNVERIFIED)  
SELECTED SONG: 'BOHEMIAN RHAPSODY' (QUEEN)  
WARNING: HIGH VOCAL DIFFICULTY DETECTED. PROCEED WITH CAUTION (AND EARPLUGS).

Musik intro mengalun. Renggo mengambil napas dalam-dalam, siap meluncurkan serangan vokal pertamanya.

"Mama... just killed a man..." ia memulai, dengan nada yang lebih mirip panggilan kawin seekor badak daripada Freddie Mercury.

Seketika, VokalScript bereaksi.  
PITCH DEVIATION EXCEEDS TOLERANCE! APPLYING EMERGENCY CORRECTION LEVEL: ROBOTIC OVERLORD

Suara Renggo yang keluar dari speaker berubah drastis. Nadanya memang benar, tepat di kunci yang seharusnya, tapi terdengar sangat tidak alami, metalik, dan tanpa jiwa. Seolah-olah C-3PO mencoba menyanyikan lagu Queen setelah menelan helium.

Renggo berhenti menyanyi, bingung. "Lho? Kok suaraku jadi kayak gini?"

SYSTEM MESSAGE: Vocal input detected. Please continue singing. Your efforts are being algorithmically enhanced for optimal auditory experience (results may vary).

Teman-teman Renggo mulai tertawa terbahak-bahak. Bu Retno meringis. Kasmirun mengetik sesuatu dengan panik di laptopnya. "Tenang, Mas Renggo! Itu fitur Auto-Tune! Mungkin... sedikit terlalu sensitif. Saya kurangi agresivitasnya."

Renggo mencoba lagi, kali ini di bagian "Galileo, Galileo..." Nadanya meleset lagi, kali ini ke arah yang berbeda. VokalScript kembali bereaksi, tapi kali ini dengan cara yang berbeda.

SYNTAX ERROR AT LINE 234: EMOTIONAL VARIABLE 'ANGST_REMAJA' NOT COMPATIBLE WITH 'OPERATIC_BAROQUE'.  
Lirik di layar tiba-tiba menghilang, digantikan oleh pesan error tersebut. Musik terus berjalan, meninggalkan Renggo tanpa panduan.

"Lho! Liriknya mana?!" seru Renggo, panik.

SYSTEM MESSAGE: An unexpected error occurred. Suggestion: Improvise using only vowels. Maintain enthusiasm.

Renggo, dalam kebingungannya, mencoba mengikuti saran itu, menghasilkan serangkaian bunyi "Aaaaaa... Eeeee... Ooooo..." yang terdengar lebih aneh lagi ketika diproses oleh Auto-Tune yang masih aktif sebagian.

Skor akhir muncul:  
NADA ACCURACY: 98% (Forced)  
TEMPO SYNC: 75%  
EMOTIONAL COHERENCE (ALGORITHMIC): -12.7  
OVERALL SCORE: 35/100 (Consider exploring a career in interpretive dance)

Renggo menatap skor itu dengan tidak percaya. "Tiga puluh lima?! Biasanya aku dapat delapan puluh! Sistem apaan ini?!"

Kasmirun mendekat. "Skornya memang menggunakan metrik baru, Mas Renggo. Lebih objektif. Berbasis data. Angka -12.7 untuk koherensi emosional itu sebenarnya sangat menarik dari sudut pandang riset..."

Sebelum Kasmirun sempat menjelaskan lebih lanjut tentang 'keindahan matematis dalam kegagalan vokal', pelanggan lain sudah tidak sabar ingin mencoba. Malam itu menjadi parade keanehan VokalScript.

Seorang gadis mencoba menyanyikan lagu cinta yang manis, tapi fitur FILTER_SUMBANG yang terlalu aktif malah membuat suaranya terdengar seperti bisikan terputus-putus dari balik dinding. Di layar, AUTO_EMOTICON_DISPLAY menampilkan emoji hati retak dan tengkorak secara bergantian.

Sekelompok pria mencoba menyanyikan lagu mars yang gagah berani. VokalScript, mungkin karena bug atau kesalahpahaman semantik, mengaktifkan efek suara latar berupa kicauan burung kenari dan dentingan gelas sampanye.

Setiap kali ada masalah, Kasmirun akan muncul dengan laptopnya, bergumam tentang null pointer exceptions, buffer overflows, atau 'anomali resonansi harmonik tak terduga'. Bu Retno semakin sering memegangi kepalanya, sesekali melirik ke arah tombol ungu di remote dengan tatapan penuh harap sekaligus ngeri.

Di tengah kekacauan itu, detail-detail aneh mulai bermunculan, hampir tak kentara. Lampu disko yang seharusnya berputar acak, kini tampak berkedip mengikuti irama detak jantung penyanyi yang paling gugup. Beberapa pengunjung mengeluh merasa geli aneh di siku kiri setiap kali seseorang berhasil mencapai (atau dipaksa mencapai oleh VokalScript) nada C# oktaf kelima. Tanaman plastik di sudut ruangan sekarang jelas-jelas bergoyang mengikuti irama, bahkan saat tidak ada musik yang diputar, seolah sedang melakukan tarian interpretatifnya sendiri terhadap kode VokalScript. Narator yang mengamati semua ini (yaitu, saya) mulai merasa sedikit pusing, seolah-olah logika naratif itu sendiri sedang diregangkan hingga batasnya oleh medan vokal kuantum Kasmirun.

## Kompetisi Dadakan dan Tombol Terlarang

Menjelang tengah malam, suasana di Gema Nada Sumbang Abadi telah mencapai tingkat absurditas baru. Sebagian besar pengunjung merasa frustrasi dengan VokalScript, namun ada daya tarik aneh yang membuat mereka tetap di sana, seperti menonton kecelakaan kereta api dalam gerakan lambat yang diiringi musik robotik.

Renggo, setelah beberapa gelas lagi minuman penambah keberanian (yang menurut VokalScript menurunkan variabel koordinasi_motorik miliknya sebesar 37%), memutuskan bahwa ia tidak bisa menerima skor 35. Ia naik kembali ke panggung mini.

"Oke! Satu lagu lagi!" serunya, disambut sorakan setengah mengejek, setengah penasaran. "Kali ini, lagu yang benar-benar dari hati!" Ia memilih sebuah balada dangdut melayu paling menyayat hati yang pernah diciptakan, sebuah lagu tentang cinta yang hilang, harapan yang pupus, dan kemungkinan besar, ikan asin yang lupa dijemur.

"Mas Renggo, yakin?" tanya Bu Retno ragu. "Sistemnya agak... labil malam ini."

"Justru itu! Aku mau buktikan, Bu! Hati manusia lebih kuat dari algoritma!" Renggo memberi isyarat pada operator (salah satu karyawan paruh waktu yang berhasil melepaskan diri dari game ponselnya).

Musik dimulai. Melodi seruling bambu digital yang menyayat hati memenuhi ruangan. Renggo menutup matanya, menghayati.

DETECTING SONG: 'RINDU DI BALIK JERUJI BAMBU'  
ANALYZING EMOTIONAL PROFILE: HIGH MELANCHOLY, TRACE ELEMENTS OF DANGDUT RHYTHM  
PREPARING VOCAL ASSISTANCE... LEVEL: EMPATHETIC ROBOT

Renggo mulai menyanyi. Kali ini, mungkin karena kombinasi emosi tulus dan alkohol, nadanya tidak terlalu melenceng. VokalScript hanya menerapkan koreksi halus. Suaranya, meskipun masih jelas suara Renggo, terdengar lebih... bulat, lebih beresonansi.

Namun, di tengah verse kedua, sesuatu yang aneh terjadi. Layar mulai berkedip-kedip. Logo VokalScript muncul dan menghilang bergantian dengan pesan:  
WARNING: HARMONIC FIELD INSTABILITY DETECTED!  
QUANTUM VOCAL RESONANCE APPROACHING CRITICAL THRESHOLD!  
ERROR! ERROR! FUNCTION 'cry_nicely()' NOT FOUND!

Suara Renggo mulai bergetar tak terkendali, bukan karena emosi, tapi karena sistem yang mencoba menerapkan dan membatalkan seratus efek berbeda dalam satu detik. Speaker mengeluarkan bunyi dengung rendah yang semakin keras. Lampu disko berputar liar. Tanaman plastik bergoyang hebat seperti sedang kesurupan.

"Kasmirun! Lakukan sesuatu!" jerit Bu Retno panik.

Kasmirun sedang membeku, menatap laptopnya dengan ngeri. "Astaga! Ini... ini cascade failure! Loop tak terbatas di modul empati! Medan vokalnya... tidak stabil!"

"Matikan saja!" teriak Bu Retno.

"Tidak bisa! Sistemnya hang! Satu-satunya cara..." Mata Kasmirun tertuju pada remote kontrol di tangan Bu Retno. "...tombol ungu itu! Reset darurat!"

Bu Retno menatap tombol ungu dengan simbol spiral itu. Stiker 'JANGAN DITEKAN (SERIUS)' seakan berdenyut mengejek. Di panggung, Renggo masih mencoba menyanyi, wajahnya memerah karena usaha dan kebingungan, suaranya kini terdengar seperti kaset rusak yang diputar mundur. Dengungan semakin keras. Gelas-gelas di meja mulai bergetar.

Dalam kepanikan, antara ingin menyelamatkan tempat usahanya atau sekadar menghentikan siksaan auditori itu, Bu Retno melakukan satu-satunya hal yang terpikirkan: ia menekan tombol ungu besar itu.

## Harmoni Kolektif yang Meresahkan

Hening.

Untuk sesaat, hanya itu yang ada. Dengungan berhenti. Lampu kembali normal. Layar VokalScript menjadi hitam. Renggo berhenti menyanyi, terengah-engah.

Lalu, sesuatu yang jauh lebih aneh terjadi.

Perlahan, dari sudut ruangan tempat Kasmirun berdiri, terdengar senandung pelan. Nada yang sempurna, mengalun lembut, mengiringi melodi 'Rindu di Balik Jeruji Bambu' yang masih terngiang di udara. Itu adalah bagian backing vocal.

Kemudian, karyawan paruh waktu di meja operator ikut bersenandung, dengan harmoni yang berbeda namun sama sempurnanya. Lalu teman-teman Renggo. Lalu pengunjung di meja sebelah. Satu per satu, semua orang di dalam Gema Nada Sumbang Abadi, termasuk Bu Retno yang masih memegang remote dengan tangan gemetar, mulai menyenandungkan backing vocal untuk lagu yang sudah berhenti dimainkan.

Mata mereka semua tampak sedikit berkaca-kaca, menatap kosong ke depan. Tidak ada yang berbicara. Hanya harmoni vokal yang mengalir, sempurna secara teknis, namun mengerikan dalam keseragamannya. Renggo berdiri terpaku di panggung, menatap kerumunan yang kini menjadi paduan suara dadakannya.

Kasmirun, setelah beberapa saat ikut bersenandung tanpa sadar, tiba-tiba tersentak. Matanya melebar. Ia meraih laptopnya. "Astaga... bukan reset pabrik! Tombol itu... mengaktifkan MODE_HARMONI_KOLEKTIF! Prototipe yang belum stabil! Dia... dia menyinkronkan korteks auditori semua orang melalui medan vokal kuantum!"

"Artinya apa?!" tanya Bu Retno, suaranya sedikit serak karena ikut bersenandung tanpa sadar.

"Artinya," Kasmirun mengetik dengan panik, "kita semua terjebak dalam loop harmoni paksa sampai sistemnya kehabisan daya atau... seseorang menyanyikan nada yang secara matematis mustahil dicapai untuk memicu overflow."

Semua mata (yang masih bisa fokus) tertuju pada Renggo. Ia adalah satu-satunya yang tidak bersenandung. Ia adalah penyanyi utamanya.

Renggo menelan ludah. Tekanannya luar biasa. Menyelamatkan semua orang dari paduan suara zombi dengan kekuatan vokalnya? Ia bahkan tidak yakin nada apa yang 'secara matematis mustahil' itu. Mungkin nada F# minor ketujuh belas?

Ia mengambil napas dalam-dalam. Dan kemudian, melakukan satu-satunya hal yang ia kuasai: ia berteriak. Bukan teriakan bernada. Bukan bagian dari lagu. Hanya teriakan keras, panjang, dan penuh keputusasaan yang berasal dari lubuk hatinya yang lelah dengan teknologi dan nada sumbang.

BRRRZZZZTTTT!

Layar VokalScript berkedip liar sekali lagi, menampilkan pesan terakhir:  
FATAL ERROR: UNEXPECTED INPUT ' primal_scream.wav'. SHUTTING DOWN ALL SYSTEMS. HAVE A NICE DAY.

Kemudian, semuanya mati. Lampu utama menyala terang, menampakkan kekacauan ruangan. Senandung serempak berhenti. Orang-orang mengerjap, tampak bingung, seolah baru saja terbangun dari mimpi aneh.

## Puing-puing Algoritma dan Masa Depan Karaoke

Keheningan pasca-harmoni terasa canggung. Beberapa orang mulai tertawa gugup. Yang lain memegangi kepala mereka. Renggo turun dari panggung, kakinya sedikit gemetar.

Bu Retno menatap Kasmirun. Kasmirun menatap laptopnya, lalu ke sekeliling ruangan. Wajahnya tidak menunjukkan kekecewaan, melainkan... kegembiraan seorang peneliti.

"Luar biasa!" gumamnya, mulai mencatat dengan cepat. "Fenomena resonansi kuantum vokal yang terinduksi! Koherensi harmonik spontan! Dan dipatahkan oleh input vokal non-deterministik! Data ini... data ini tak ternilai!"

Bu Retno berjalan ke arah unit pemrosesan pusat VokalScript yang kini diam dan gelap. Ia menendangnya pelan. "Tak ternilai, katamu? Hampir saja tempatku berubah jadi sekte paduan suara aneh!"

"Tapi potensinya, Bu Retno! Bayangkan VokalScript 2.0! Dengan fitur 'Pengendali Mimpi Kolektif berbasis Karaoke'!"

"Tidak ada VokalScript 2.0 di tempatku, Kasmirun," kata Bu Retno tegas. "Besok pagi, semua kabel ini dicopot. Kita kembali ke CD player dan mikrofon yang kadang nyetrum sedikit. Setidaknya itu kekacauan yang kukenal."

Namun, Bu Retno tidak menyuruh Kasmirun membuang semua perangkat VokalScript. Ia meminta satu unit pemrosesan dan remote kontrolnya (dengan tombol ungu yang kini ditutupi lakban tebal) disimpan di gudang. "Untuk... pajangan," katanya. "Atau mungkin... untuk acara khusus. Sangat khusus."

Malam itu berakhir dengan Gema Nada Sumbang Abadi kembali ke mode analognya. Suara sumbang kembali menggema tanpa koreksi otomatis. Skor kembali subjektif. Tidak ada lagi emoji aneh atau pesan error kriptik. Namun, sesuatu telah berubah. Ada ikatan aneh di antara mereka yang mengalami 'Malam Harmoni Kolektif'. Mereka saling melempar pandangan penuh pengertian.

Renggo, secara mengejutkan, mendapatkan ketenaran sesaat. Orang-orang datang ke Gema Nada Sumbang Abadi hanya untuk melihat "Pria yang Membuat Karaoke Menangis (dan Bernyanyi) Serempak". Ia bahkan diminta menyanyikan 'Rindu di Balik Jeruji Bambu' beberapa kali, meskipun tanpa VokalScript, efeknya tidak pernah sama.

Kasmirun Sang Pembangun Kata kembali ke laboratoriumnya (baca: kamar tidurnya yang penuh papan sirkuit dan bungkus mi instan), sudah sibuk merancang iterasi berikutnya, bergumam tentang perlunya variabel tingkat_kewarasan_pengguna dan fungsi PREVENT_MASS_HYSTERIA(). Dunia mungkin belum siap untuk VokalScript, pikirnya, tapi VokalScript jelas siap untuk dunia. Atau setidaknya, siap untuk menyebabkan lebih banyak kekacauan terstruktur. Dan di suatu tempat, sebuah tanaman plastik mungkin masih sedikit bergoyang, mengenang simfoni algoritma yang pernah ada.

---

**Illustration:** "An eccentric programmer (Kasmirun) looking ecstatic while typing furiously on a glowing laptop amidst chaotic karaoke cables. In the background, a middle-aged woman (Bu Retno) looks horrified as karaoke patrons, including a man on stage (Renggo), are singing eerie perfect harmonies with glazed-over eyes. A plastic plant in the corner is inexplicably vibrating. A large purple button on a remote control lies discarded on the floor with a 'DO NOT PRESS (SERIOUSLY)' sticker half-peeled off. The style should be humorous, slightly surreal, detailed, reminiscent of quirky science fiction illustrations."
