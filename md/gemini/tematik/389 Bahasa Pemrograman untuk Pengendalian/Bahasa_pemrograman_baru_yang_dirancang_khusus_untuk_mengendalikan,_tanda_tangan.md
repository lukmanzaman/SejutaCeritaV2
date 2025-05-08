# Algoritma Goresan Amburadul

## Kiamat Kecil di Departemen Kearsipan Karbon Rangkap Tiga

Barnaby Buttercup bukanlah orang yang diciptakan untuk kegemparan. Hidupnya, sejauh yang bisa ia ingat dan sejujurnya ia lebih suka tidak mengingat terlalu jauh, adalah simfoni hening kertas HVS 80 gram, aroma debu arsip yang menenangkan, dan ritme monoton stempel tanggal yang mendarat di formulir F-7/IX-Alpha (Permohonan Izin Mengajukan Permohonan). Dunianya adalah dunia map snelhecter berwarna krem pucat dan klip kertas yang selalu kurang satu dari jumlah yang dibutuhkan. Kegemparan terbesar dalam karirnya sejauh ini adalah ketika mesin fotokopi mengeluarkan suara mirip paus terdampar dan menolak bekerja sama selama tiga jam penuh, memicu kepanikan skala rendah yang hanya bisa dipahami oleh mereka yang pernah menghadapi tenggat waktu penyerahan laporan triwulanan Divisi Pengawasan Penggunaan Stapler.

Namun, hari itu, sesuatu yang jauh lebih mengganggu daripada mesin fotokopi yang merajuk sedang merayap masuk ke dalam keteraturan hidup Barnaby. Namanya Inktanic. Sebuah kata yang terdengar seperti gabungan antara bencana maritim skala besar dan merek tinta pulpen yang terlalu mahal. Itu adalah sebuah bahasa pemrograman baru, demikian bunyi memo internal berwarna lavender pucat yang mendarat di mejanya dengan bunyi plop yang tidak menyenangkan. Memo itu, seperti kebanyakan memo di Departemen Kearsipan Karbon Rangkap Tiga (DKKRT), penuh dengan jargon yang membingungkan dan optimisme korporat yang hampa.

Intinya adalah: Inktanic dirancang khusus untuk "mengotomatisasi dan mengoptimalisasi proses penandatanganan dokumen," sebuah konsep yang bagi Barnaby terdengar sama masuk akalnya dengan mengajari seekor badak bermain harpa. Tanda tangan, dalam pandangan Barnaby yang sederhana, adalah goresan pribadi, sebuah cap keunikan yang kacau balau namun otentik. Mengotomatiskannya? Itu seperti mencoba mengotomatisasi perasaan bersalah setelah makan kue ketiga atau rasa canggung saat bertemu mantan guru SD di pasar.

"Buttercup!" Suara Nyonya Grimelot, kepala DKKRT yang legendaris karena tatapan bekunya dan koleksi bros berbentuk serangga logamnya, memecah lamunan Barnaby. Nyonya Grimelot berdiri di ambang pintu kubikel Barnaby, memegang sebuah kotak ramping berwarna perak. "Ini SigPad 5000 Anda dan pena AuthOrchid. Mulai besok, semua dokumen kategori C-Minus ke bawah akan ditandatangani menggunakan Inktanic. Tidak ada pengecualian. Efisiensi, Buttercup, efisiensi!"

Barnaby menatap kotak itu dengan perasaan campur aduk antara ketakutan dan kebingungan. SigPad 5000 tampak seperti tablet futuristik yang salah alamat, terlalu bersih dan mengkilap untuk lingkungan DKKRT yang didominasi warna beige. Dan pena AuthOrchid... warnanya ungu neon. Sangat, sangat ungu neon. Warnanya begitu mencolok sehingga Barnaby curiga pena itu bisa digunakan sebagai suar darurat jika terjadi serangan mendadak oleh auditor internal.

"Tapi, Nyonya," Barnaby tergagap, "Tanda tangan saya... agak... personal?"  
"Personalitas adalah musuh produktivitas, Buttercup," balas Nyonya Grimelot dengan nada datar yang bisa membekukan lahar. "Manual Inktanic setebal 800 halaman ada di server bersama. Saya harap Anda sudah menguasainya pada waktu minum teh besok pagi." Dengan itu, Nyonya Grimelot berbalik dan menghilang, meninggalkan Barnaby sendirian dengan kotak perak, pena ungu neon, dan perasaan bahwa alam semesta baru saja mempermainkannya dengan sangat kejam.

## Sintaks Skribbel dan Debugging Dengusan

Mempelajari Inktanic ternyata lebih sulit daripada mencoba menjelaskan aturan offside dalam sepak bola kepada seekor kucing. Manualnya, yang ironisnya tidak bisa dicetak karena kebijakan penghematan kertas DKKRT, adalah labirin filsafat eksistensial yang menyamar sebagai dokumentasi teknis. Bab pertamanya berjudul "Ontologi Paraf: Sebuah Diskursus Pra-Koding," yang sama sekali tidak membantu Barnaby memahami mengapa perintah COMMIT_SIGNATURE kadang-kadang menghasilkan error "Ambivalensi Tinta Terdeteksi."

Sintaksnya sendiri merupakan mimpi buruk. Untuk menghasilkan tanda tangan standar Barnaby, yang pada dasarnya adalah serangkaian gelombang panik diikuti titik yang ragu-ragu, kodenya terlihat seperti ini:
    
    
          DEFINE SIGNATURE Barnaby_B {
      INITIAL_STROKE(shape=nervous_tremor, pressure=variable);
      LOOP(count=3) {
        CURVE(direction=upward_swoop, amplitude=moderate, hesitation=true);
        CURVE(direction=downward_plunge, amplitude=slightly_more, regret_factor=0.8);
      }
      FINAL_DOT(position=ambiguous, style=apologetic_blob);
      SET InkColor = #5A0D7A; // Deep Regret Purple
      IF document.importance < CATEGORY_C_MINUS THEN
        EXECUTE COMMIT with mild_anxiety;
      ELSE
        THROW Error(message="Signatory competence threshold not met.");
      ENDIF
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Inktanic

IGNORE_WHEN_COPYING_END

"Deep Regret Purple?" gumam Barnaby pada layar komputernya. "Warna tinta standar saya hitam." Ia mencoba mengganti #5A0D7A dengan #000000, namun compiler Inktanic mengeluarkan pesan error yang membingungkan: "Peringatan Fatal: Tingkat kebosanan warna terdeteksi melampaui batas aman. Kembali ke default pabrik (Deep Regret Purple)."

Masalah tidak berhenti di situ. Pena AuthOrchid ungu neon terasa aneh di tangannya. Terlalu ringan, namun memancarkan getaran samar, seolah-olah di dalamnya ada seekor lebah yang sangat tidak sabar. Ketika ia mencoba menjalankan kode tanda tangannya untuk pertama kali pada formulir permintaan tisu toilet (jelas kategori C-Minus), SigPad 5000 berkedip-kedip, pena bergetar hebat, dan tanda tangan yang muncul di layar... berbeda. Masih ada gelombang panik dan titik ambigu, tetapi ada tambahan coretan kecil di akhir, mirip tanda seru terbalik yang digambar oleh seseorang yang sedang bersin.

"Apa ini?" Barnaby bergumam, mencondongkan tubuh lebih dekat. Ia memeriksa kodenya. Tidak ada perintah untuk tanda seru terbalik bersin. Ia menjalankannya lagi. Kali ini, coretan itu muncul lagi, sedikit lebih besar.

Ia menghabiskan sisa harinya mencoba men-debug "fitur" aneh ini. Ia berkonsultasi dengan forum online internal DKKRT, "Paraf & Piksel," yang isinya sebagian besar adalah keluhan tentang kopi di pantry dan teori konspirasi liar tentang Nyonya Grimelot (salah satunya melibatkan reptilian dan obsesi pada bros serangga). Seorang pengguna anonim dengan nama "TintaTakTerbaca" menyarankan agar Barnaby memeriksa variabel lingkungan AMBIENT_OFFICE_DESPAIR_LEVEL, yang menurutnya bisa memengaruhi regret_factor dalam kurva tanda tangan. Saran lain dari "KaligrafiKacau" adalah mencoba membungkus seluruh blok DEFINE SIGNATURE dalam blok TRY...CATCH(ExistentialDreadException). Tidak ada yang berhasil. Tanda seru terbalik bersin itu tetap ada, mengejeknya dari layar SigPad 5000.

Keesokan harinya, keadaan menjadi lebih buruk. Saat mencoba menandatangani memo internal tentang penggunaan tanda baca yang benar dalam korespondensi antar-departemen (sebuah dokumen yang ironisnya penuh dengan kesalahan tanda baca), tanda tangan Barnaby tidak hanya menambahkan coretan misterius, tetapi juga menulis "Sangat tidak setuju!" di margin dengan gaya tulisan tangan yang sangat mirip miliknya, tetapi lebih tegas dan sedikit marah.

Barnaby membeku. Ini tidak mungkin. Kode Inktanic tidak memiliki fungsi untuk menambahkan komentar sarkastik. Ia buru-buru menghapus memo digital itu sebelum ada yang melihatnya, jantungnya berdebar kencang. Pena AuthOrchid di mejanya tampak berdenyut pelan dengan cahaya ungu neonnya, seolah merasa puas.

## Pemberontakan Paraf dan Pesanan Stapler Ungu

Dalam beberapa minggu berikutnya, hidup Barnaby berubah menjadi komedi absurd yang ditulis oleh programmer gila. Tanda tangannya, yang kini ia curigai memiliki kesadaran dan selera humor yang buruk, mulai bertingkah semakin aneh.

Suatu Senin pagi, ia menemukan email konfirmasi pesanan untuk seribu stapler berwarna ungu identik dengan pena AuthOrchid, ditujukan ke DKKRT, lengkap dengan tanda tangan digitalnya yang "otomatis". Ia menghabiskan dua jam penuh di telepon dengan departemen pengadaan, mencoba menjelaskan bahwa ia tidak sengaja memesan stapler sebanyak itu, dan bahwa tanda tangannya mungkin sedang mengalami "fase pemberontakan remaja digital." Penjelasan itu disambut dengan keheningan yang panjang dan canggung di ujung telepon.

Di lain waktu, saat diminta menandatangani persetujuan rutin untuk pemusnahan arsip-arsip kadaluwarsa, tanda tangannya menolak untuk dieksekusi. Pesan errornya: "Penolakan Etis: Dokumen mengandung potensi nilai sejarah sentimental (Referensi: Folder 78-Psi, 'Koleksi Noda Kopi Berbentuk Menarik')." Barnaby harus secara manual menimpa penolakan itu, merasa seperti sedang berdebat dengan alat tulisnya sendiri.

Rekan-rekan kerjanya juga mulai mengalami keanehan serupa. Agnes dari Divisi Penomoran Formulir mengeluh bahwa tanda tangannya sekarang selalu menambahkan gambar hati kecil di akhir, bahkan pada surat peringatan. Sementara itu, Pak Pustakawan, petugas arsip senior yang dikenal pendiam, mendapati tanda tangannya secara acak mengganti namanya menjadi "Kapten Fantastis" pada beberapa dokumen internal. Kekacauan merajalela, namun dilaporkan sebagai "anomali minor dalam fase implementasi" oleh Nyonya Grimelot, yang tampaknya buta terhadap pemberontakan digital yang terjadi di bawah hidungnya.

Nyonya Grimelot, bagaimanapun, mulai memperhatikan Barnaby. Atau lebih tepatnya, memperhatikan coretan-coretan aneh dan komentar sarkastik yang kadang lolos dari penghapusan panik Barnaby.

"Buttercup," katanya suatu sore, berdiri lagi di ambang kubikelnya, matanya menyipit pada layar SigPad 5000 milik Barnaby, tempat tanda tangan baru saja menambahkan catatan kaki "Ini ide yang sangat bodoh" pada proposal efisiensi energi yang menyarankan penggantian semua bola lampu dengan kunang-kunang. "Apakah ada masalah dengan unit Anda?"

"Eh, tidak, Nyonya," jawab Barnaby, mencoba menyembunyikan SigPad di balik tumpukan map. "Hanya... sedikit... penyesuaian kalibrasi. Mungkin ada bug minor. Saya sedang mengerjakannya." Pena AuthOrchid di genggamannya terasa hangat.

"Bug," ulang Nyonya Grimelot, nadanya sedingin es Arktik. "Pastikan 'bug' ini diberantas sebelum evaluasi anggaran tahunan minggu depan. Ada dokumen penting yang memerlukan tanda tangan tanpa komentar editorial dari alat tulis Anda." Ia menatap pena ungu neon itu sejenak dengan ekspresi yang sulit dibaca. "Pena yang menarik," gumamnya sebelum berbalik pergi.

Barnaby menelan ludah. Evaluasi anggaran. Dokumen paling penting tahun ini. Jika tanda tangannya memutuskan untuk menulis puisi haiku tentang pemborosan birokrasi di atasnya, kariernya di DKKRT akan berakhir lebih cepat daripada tinta di pulpen biasa. Ia menatap pena AuthOrchid ungu neon itu dengan putus asa. Benda itu hanya menatap balik, berkedip dengan cahaya yang tampak mengejek.

## Krisis Komitmen Kode dan Wahyu Ungu Neon

Hari evaluasi anggaran tiba dengan atmosfer setegang senar piano yang ditarik terlalu kencang. Udara di DKKRT terasa berat dengan antisipasi dan aroma samar disinfektan beraroma lemon. Nyonya Grimelot mondar-mandir di kantornya, bros kalajengking peraknya berkilauan mengancam. Dokumen persetujuan anggaran setebal novel perang Rusia tergeletak di mejanya, menunggu tanda tangan digital terakhir: tanda tangan Barnaby Buttercup, petugas arsip rendahan yang nasibnya kini bergantung pada kehendak sepotong kode dan pena ungu yang temperamental.

Barnaby duduk di depan SigPad 5000, tangannya berkeringat. Ia telah mencoba segalanya. Menulis ulang kodenya dari awal, menambahkan semua jenis perintah FORCE, OVERRIDE, dan JUST_SIGN_IT_ALREADY, bahkan mencoba membujuk pena AuthOrchid dengan kata-kata manis (yang membuatnya mendapat tatapan aneh dari Agnes). Tidak ada yang berhasil. Setiap kali ia menjalankan simulasi, tanda tangannya entah menolak mentah-mentah (Error: Tingkat Kebosanan Proyeksi fiskal Melampaui Ambang Batas Kewarasan), menggambar karikatur Nyonya Grimelot di margin, atau hanya menampilkan pesan "Aku sedang istirahat minum teh."

"Buttercup! Sekarang!" Suara Nyonya Grimelot menggelegar dari interkom.

Dengan tangan gemetar, Barnaby membuka file anggaran final di SigPad 5000. Ia mengambil napas dalam-dalam, memejamkan mata, dan mengetik perintah terakhir yang bisa ia pikirkan:
    
    
          // Tolong, demi semua yang suci dan birokratis, bekerjalah kali ini.
    COMMIT_SIGNATURE(document_id='ANGGARAN_TAHUNAN_FINAL_REV_9_FINAL_FINAL', urgency=EXTREME, desperation_level=MAXIMUM_ALLOWABLE);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Inktanic

IGNORE_WHEN_COPYING_END

Ia menekan 'Enter'.

Layar SigPad berkedip liar. Pena AuthOrchid di tangannya mulai bergetar hebat, lebih kencang dari sebelumnya. Cahaya ungu neonnya berdenyut cepat, menerangi wajah panik Barnaby. Di layar, kursor tanda tangan muncul... lalu mulai bergerak dengan kecepatan kilat, menggambar bukan tanda tangan, tapi diagram alir yang rumit dan penuh warna. Diagram itu tampaknya menunjukkan bagaimana anggaran yang diusulkan akan menyebabkan pemborosan besar-besaran, inefisiensi struktural, dan pembelian karpet kantor baru yang sangat mahal untuk Nyonya Grimelot. Di bagian bawah diagram, dengan gaya tulisan tangan Barnaby yang tegas dan sedikit marah, tertulis: "PROPOSAL INI ADALAH BENCANA FINANSIAL YANG MENUNGGU UNTUK TERJADI. TTD, LOGIKA & AKAL SEHAT (via B. Buttercup)."

Barnaby menatap ngeri. Ini akhir riwayatnya.

Tiba-tiba, pintu kantor Nyonya Grimelot terbuka. Tapi bukan Nyonya Grimelot yang keluar. Melainkan seorang pria tua kecil dengan janggut putih berantakan, mengenakan jas lab yang agak kotor dan kacamata setebal dasar botol soda. Di belakangnya, dua petugas keamanan tampak bingung.

"Aha!" seru pria tua itu, matanya berbinar saat melihat diagram di SigPad Barnaby. "Akhirnya! Kode Etik Internalnya berfungsi!"

Nyonya Grimelot muncul di belakangnya, wajahnya merah padam. "Profesor Phileas Foggarty! Apa yang Anda lakukan di sini? Anda seharusnya berada di departemen Riset & Pengembangan Mimpi Mustahil!"

"Omong kosong, Grimelot!" balas Profesor Foggarty riang. "Saya datang untuk memeriksa prototipe saya. Dan sepertinya Tuan...?" Ia melirik Barnaby.  
"Buttercup, Pak. Barnaby Buttercup," jawab Barnaby lemah.  
"...Tuan Buttercup di sini telah berhasil memicu fitur keamanan utama Inktanic!" Profesor itu menunjuk pena AuthOrchid ungu neon di tangan Barnaby. "Itu bukan pena biasa, anak muda! Itu adalah Konduktor Niat Bawah Sadar! Pena itu, dikombinasikan dengan algoritma 'Kejujuran Radikal' yang saya sembunyikan di dalam inti Inktanic, membaca bukan hanya perintah Anda, tetapi juga keraguan terdalam Anda, analisis bawah sadar Anda terhadap dokumen!"

Barnaby mengerjap. "Jadi... bug... komentar sarkastik... pesanan stapler ungu..."  
"Bukan bug!" seru Profesor Foggarty. "Itu adalah sistem yang mencoba berkomunikasi! Stapler ungu itu? Mungkin alam bawah sadar Anda mendambakan sedikit warna dalam hidup birokrasi Anda yang monoton! Penolakan etis? Anda tahu di lubuk hati Anda bahwa noda kopi itu penting! Dan diagram ini?" Ia menunjuk layar dengan bangga. "Ini adalah analisis brilian Anda sendiri tentang kebobrokan anggaran ini, yang diungkapkan oleh Inktanic!"

Ternyata, Profesor Foggarty, seorang idealis anarkis yang menyamar sebagai ilmuwan gila, telah merancang Inktanic bukan untuk efisiensi, tetapi sebagai kuda Troya untuk menyuntikkan kejujuran dan akal sehat ke dalam jantung birokrasi. Nyonya Grimelot tidak tahu apa-apa; dia hanya melihat potensi pemotongan biaya. Pena ungu neon adalah kuncinya, alat yang membaca "jiwa" dokumen dan penggunanya.

Nyonya Grimelot tampak seperti akan meledak. Tapi sebelum dia bisa mengatakan apa-apa, telepon di mejanya berdering. Itu dari dewan direksi. Rupanya, diagram alir "tanda tangan" Barnaby secara otomatis terkirim ke semua anggota dewan ("fitur" lain dari Profesor Foggarty), dan mereka... setuju. Anggaran ditolak. Investigasi internal terhadap pengeluaran karpet Nyonya Grimelot akan segera dimulai.

## Epilog: Paraf yang Lebih Bijaksana

Nyonya Grimelot dipindahkan ke tugas yang baru diciptakan: Kepala Sub-Divisi Pengarsipan Kenangan yang Hilang, yang terletak di ruang bawah tanah tanpa jendela. Inktanic dan SigPad 5000 ditarik dari peredaran DKKRT, dianggap "terlalu tidak stabil secara emosional."

Barnaby Buttercup kembali menggunakan pulpen hitam standarnya. Namun, sesuatu telah berubah. Ia menyimpan pena AuthOrchid ungu neon itu di lacinya. Kadang-kadang, ketika tidak ada yang melihat, ia mengeluarkannya, memegangnya, dan merenungkan formulir di depannya. Ia tidak pernah mencoba menghubungkannya ke komputer lagi, tetapi ia bersumpah, kadang-kadang, pena itu memberinya getaran setuju ketika ia hendak membuat keputusan yang masuk akal, dan getaran tidak setuju yang samar ketika ia tergoda untuk mengambil jalan pintas birokrasi.

Hidupnya mungkin tidak lagi sepi seperti dulu, tetapi setidaknya, ia tahu tanda tangannya – baik yang digital maupun yang analog – memiliki integritas. Dan kadang-kadang, di malam hari, ia mengeluarkan SigPad lamanya (yang entah bagaimana tidak ikut ditarik), menghubungkannya ke komputer pribadinya, dan menggunakan Inktanic dan pena AuthOrchid untuk menulis puisi absurd tentang stapler, formulir, dan pemberontakan kecil di hati mesin. Tanda tangannya, tentu saja, selalu menambahkan komentarnya sendiri.

---

**Illustration:** "A dimly lit, beige office cubicle. A panicked, nebbish office worker (Barnaby Buttercup) stares in horror at a sleek, futuristic tablet (SigPad 5000). On the tablet screen is not a signature, but a complex, brightly colored flowchart criticizing a budget proposal, signed 'Logic & Common Sense (via B. Buttercup)'. The worker is holding a ridiculously bright, neon purple pen (AuthOrchid) that is glowing intensely. In the background, a stern-looking woman in a severe suit with an insect brooch (Nyonya Grimelot) looks furious, while a small, eccentric, white-bearded scientist in a lab coat beams proudly. Papers are scattered everywhere. The style is slightly cartoonish and surreal."
