# Balada Bilik Mandi Berdengung dan Bit yang Bingung

Dunia ini penuh misteri yang membingungkan. Mengapa kaus kaki selalu menghilang sebelah di mesin cuci? Kemana perginya semua tutup bolpoin? Dan yang paling mendesak bagi Gembira Pangkal Pinang saat ini, mengapa jaringan server di Kilau Digital Abadi (KiDiA)—perusahaan tempatnya mengabdikan delapan jam sehari plus lembur tak terduga untuk menukar jiwanya dengan gaji yang cukup untuk membeli mi instan premium—selalu melambat seperti siput mabuk tepat pada pukul 08:17 WIB setiap pagi?

Gembira bukanlah detektif. Dia adalah Teknisi Dukungan IT Junior Tingkat Satu, sebuah gelar yang terdengar jauh lebih mengesankan daripada kenyataannya, yang sebagian besar melibatkan reset kata sandi pengguna yang lupa kombinasi nama hewan peliharaan masa kecil dan tanggal lahir mantan pacar mereka, atau menjelaskan untuk kesekian kalinya bahwa tombol "Any Key" itu tidak benar-benar ada di *keyboard*. Namun, ketika masalah kelambatan jaringan pagi yang misterius ini telah membingungkan para *sysadmin* senior dan membuat diagram alir Bapak Wawan Sutisna (Kepala Departemen IT yang kemeja batiknya bermotif *chipset* Intel generasi terbaru) menyerupai peta spageti yang baru saja dilempar ke dinding, tugas investigasi ini jatuh ke pangkuan Gembira. Alasannya, menurut memo internal yang tidak sengaja dibacanya, adalah karena Gembira "memiliki perspektif unik" dan "jadwal yang tampaknya paling fleksibel untuk gangguan semacam ini", yang dalam bahasa birokrasi kantor berarti "dia yang paling mungkin tidak sedang mengerjakan sesuatu yang sangat penting".

## Diagnosa Dini dan Kopi Pagi yang Salah

Ruang server KiDiA adalah katedral modern yang didedikasikan untuk dewa data. Terletak di lantai tiga, tempat ini dingin menggigit, berdengung konstan dengan nyanyian ribuan kipas pendingin, dan diterangi oleh kedipan lampu LED hijau, biru, dan kuning yang tak henti-hentinya dari rak-rak logam tinggi berisi *blade server* yang ramping. Kabel-kabel tebal berwarna-warni menjalar di bawah lantai palsu dan di atas langit-langit seperti sistem pencernaan raksasa milik makhluk siberpunk. Di sinilah denyut nadi digital KiDiA berdetak, menyimpan segala sesuatu mulai dari data klien bernilai miliaran hingga koleksi meme kucing pribadi para direktur.

"Jadi, Gembira," kata Bapak Wawan, suaranya nyaris tidak terdengar di atas dengungan server. Dia menyeruput kopinya dari mug keramik besar bertuliskan "sudo make me a coffee". "Sudah ada pencerahan? Jangan bilang ini masalah *buffer overflow* lagi. Saya sudah bosan mendengar alasan itu."

Gembira mengernyit, mencoba menyaring suara bising dan pikiran neurotiknya sendiri. Dia memiliki hubungan yang rumit dengan air—terutama air dingin—dan ruang server yang dingin ini terasa seperti berada di dalam lemari es raksasa. "Belum ada yang pasti, Pak. *Traffic log* menunjukkan lonjakan *latency* yang aneh antara pukul 08:16:58 dan 08:17:03. Tidak ada pola serangan eksternal, tidak ada *hardware failure* yang terdeteksi."

"Sudah periksa *firmware router* kuantum?" Suara datar dan sedikit sinis itu milik Melati Sukmadiwirya, *sysadmin* senior yang bisa mengetik kode dengan kecepatan seorang pianis konser memainkan Flight of the Bumblebee, sambil secara bersamaan memenangkan debat filosofis tentang kecerdasan buatan dengan *chatbot* perusahaan. Dia sedang bersandar di salah satu rak server, memegang tablet yang menampilkan grafik-grafik rumit yang lebih mirip seni abstrak daripada data jaringan. "Saya masih yakin ada hubungannya dengan pembaruan terakhir. Mungkin ada *bug* yang menyebabkan fluktuasi *sub-ether* saat jam sibuk."

Pak Wawan mendengus. "Melati, kita sudah membahas ini. Tim vendor *router* kuantum bersumpah *firmware* itu sebersih hati nurani bayi malaikat. Kecuali bayi malaikat itu diam-diam menulis *malware* di waktu luangnya."

Gembira bergidik. *Sub-ether*. *Router* kuantum. Istilah-istilah ini membuatnya merasa seperti sedang mencoba memperbaiki mobil terbang dengan kunci Inggris dan doa. Dia lebih nyaman dengan masalah yang bisa diselesaikan dengan menekan tombol Ctrl+Alt+Delete.

"Saya... saya sempat memeriksa infrastruktur fisik juga, Pak," kata Gembira ragu-ragu, teringat sesuatu yang dilihatnya pagi ini. "Kabel-kabel di bawah lantai tiga sepertinya baik-baik saja, tapi..."

"Tapi apa?" desak Pak Wawan.

"Tekanan air di kamar mandi lantai tiga agak aneh pagi ini," kata Gembira pelan, merasa konyol bahkan saat mengatakannya. "Saat saya cuci tangan tadi, airnya seperti... berdenyut? Dan saya menemukan... uhm..." Dia berhenti, ragu apakah harus menyebutkannya.

"Menemukan apa, Gembira? Komite Anggaran yang hilang?" tanya Melati, tanpa mengalihkan pandangan dari tabletnya.

"Sebatang sabun," gumam Gembira. "Di dekat *shower* yang katanya jarang dipakai itu. Warnanya hijau neon terang. Baunya aneh, seperti... seperti rumput laut yang baru dipanen dicampur bau ozon setelah petir."

Pak Wawan menatapnya dengan pandangan kosong selama beberapa detik, lalu tertawa terbahak-bahak. "Sabun? Gembira, kita sedang menghadapi krisis jaringan yang bisa merugikan perusahaan jutaan rupiah per menit, dan kamu bicara soal sabun mandi? Fokus, Nak! Ini masalah bit dan byte, bukan buih dan busa!"

Melati hanya mengangkat sebelah alisnya, sebuah ekspresi yang bisa berarti apa saja mulai dari "Menarik sekali hipotesismu" hingga "Tingkat kebodohan ini melampaui perhitungan statistikku".

Gembira merasa wajahnya memanas. Tentu saja itu konyol. Apa hubungannya sabun dengan *latency* jaringan? Dia seharusnya fokus pada log server, konfigurasi *firewall*, atau mungkin memeriksa apakah ada tupai yang membangun sarang di dalam salah satu unit pendingin eksternal lagi (itu pernah terjadi tahun lalu). Sabun hijau neon itu pasti hanya detail acak yang tidak relevan, produk pembersih kantor yang aneh, atau mungkin milik petugas kebersihan yang punya selera eksentrik.

## Penyelidikan di Lorong Absurditas

Hari-hari berikutnya Gembira habiskan dengan menelusuri jejak digital yang semakin membingungkan. Dia menjalankan diagnostik berlapis, memantau *packet flow* dengan intensitas seorang pengamat burung yang mencari spesies langka, dan bahkan mencoba berhipotesis tentang interferensi kosmik dari ledakan bintang di galaksi tetangga (sebuah teori yang langsung dimentahkan oleh Melati dengan perhitungan fisika astro yang rumit).

Kelambatan jaringan terus terjadi, setiap pagi, tepat pukul 08:17 WIB, seperti jam Swiss yang sangat mengganggu.

"Mungkin ini sabotase internal," usul Pak Wawan suatu sore, sambil mengaduk kopinya dengan obeng kecil. "Ada karyawan yang tidak puas? Mungkin dari divisi Akuntansi? Mereka selalu tampak murung."

"Secara statistik, kemungkinan sabotase dari Akuntansi lebih rendah daripada kemungkinan invasi alien yang hanya tertarik pada mesin fotokopi kita," balas Melati datar. "Saya sudah memeriksa log akses. Tidak ada aktivitas mencurigakan. Kecuali Pak Budi dari HR yang mencoba mengakses situs perjodohan antarspesies lagi."

Gembira, sementara itu, mulai memperhatikan hal-hal kecil di sekitar lantai tiga. Suara dengungan pendingin yang berubah nada sedikit pada jam-jam tertentu. Kedipan lampu *fluorescent* yang sesekali tidak sinkron. Dan yang paling aneh, dia beberapa kali melihat Robot Pembersih Lantai Tipe R2-Pel berkeliaran di dekat pintu kamar mandi lantai tiga sekitar pukul delapan pagi. Robot berbentuk cakram ceper itu biasanya bertugas membersihkan lobi utama, tapi belakangan ini tampaknya sering "tersesat" ke lantai tiga.

"Hei, Pel," sapa Gembira suatu pagi saat robot itu meluncur melewatinya dengan kecepatan rendah. "Ngapain di sini? Bukannya jadwalmu bersih-bersih kantin?"

"Bip-bop! Koreksi jalur navigasi. Mendeteksi anomali kebersihan tingkat Gamma-7 di Sektor 3-Kamar Mandi. Prioritas utama," jawab robot itu dengan suara monoton logamiknya.

"Anomali kebersihan?" Gembira mengerutkan kening. "Seperti apa?"

"Data tidak cukup. Memerlukan... sanitasi mendalam. Bip-bop!" Robot itu kemudian berbelok tajam dan menghilang di tikungan menuju kamar mandi.

Gembira mengangkat bahu. Robot memang aneh. Mungkin sensor debunya sedikit terlalu sensitif. Namun, ada sesuatu yang mengganjal. Pikiran tentang kamar mandi itu, dan sabun hijau neon aneh itu, terus kembali menghantuinya seperti *pop-up iklan* yang bandel.

Dia ingat fobianya terhadap air dingin, tapi rasa penasarannya mulai mengalahkan ketakutannya. Mungkin ada hubungannya? Mungkin tidak. Tapi semua teori canggih Melati tentang *wormhole* data dan serangan siber Uzbekistan pencinta kue lapis belum membuahkan hasil. Apa salahnya memeriksa hal yang paling tidak masuk akal?

Pada suatu pagi yang dingin dan kelabu, Gembira memberanikan diri. Dia menunggu sampai lorong lantai tiga sepi, lalu berjalan perlahan menuju kamar mandi yang jarang digunakan itu. Pintunya sedikit terbuka. Dia mengintip ke dalam.

Kamar mandi itu bersih, steril, dan berbau samar disinfektan... dan sesuatu yang lain. Sesuatu yang samar-samar seperti rumput laut dan ozon. Dan di rak kecil di dalam bilik *shower* paling ujung, tergeletak benda itu: sebatang sabun berwarna hijau neon yang tampak bersinar lembut di bawah cahaya lampu kamar mandi.

Gembira mendekat dengan hati-hati, seolah mendekati artefak alien. Sabun itu terasa sedikit hangat di tangannya, dan permukaannya halus aneh. Ada tulisan kecil terukir di sisinya, tapi hurufnya tampak seperti campuran simbol matematika dan hieroglif Mesir. Dia menciumnya lagi. Ya, rumput laut dan sirkuit terbakar. Kombinasi aroma yang paling tidak mungkin untuk sebuah sabun.

Saat dia sedang memeriksa sabun itu, dia mendengar suara langkah kaki di lorong. Dengan panik, dia memasukkan sabun itu ke saku celananya dan bergegas keluar, hampir menabrak Pak Wawan.

"Gembira! Sedang apa kamu di sini?" tanya Pak Wawan curiga, matanya menyipit. "Bukankah kamu seharusnya memantau *bandwidth*?"

"Eh... iya, Pak! Saya hanya... memeriksa... uhm... potensi kebocoran pipa?" gagap Gembira, merasa seperti agen rahasia yang menyamar jadi tukang ledeng.

Pak Wawan menatapnya lekat-lekat. "Kebocoran pipa? Di kamar mandi yang hampir tidak pernah dipakai ini? Jangan-jangan kamu masih memikirkan soal sabun konyol itu?"

"Tidak, Pak! Tentu saja tidak!" sanggah Gembira terlalu cepat. "Hanya... melakukan inspeksi menyeluruh. Bagian dari protokol."

Pak Wawan mendengus lagi, tapi tampaknya menerima alasan itu, meskipun dengan enggan. "Baiklah. Cepat kembali ke ruang server. Melati punya teori baru tentang interferensi dari pemanggang roti di kantin lantai dua."

Gembira mengangguk patuh dan bergegas pergi, merasakan bentuk aneh sabun hijau neon di sakunya seperti bom waktu kecil. Pemanggang roti? Teori Melati semakin hari semakin liar. Tapi entah kenapa, Gembira punya firasat bahwa jawaban sebenarnya jauh lebih aneh, dan mungkin... lebih basah.

## Momen Kebenaran yang Lembap

Sabun hijau neon itu menjadi obsesi kecil Gembira. Dia menyimpannya di laci mejanya, terbungkus tisu, dan sesekali mengeluarkannya untuk diamati saat tidak ada yang melihat. Dia mencoba mencari informasi tentang simbol-simbol aneh di permukaannya di internet, tapi mesin pencari hanya memberinya hasil tentang resep sup rumput laut dan tutorial perbaikan sirkuit elektronik.

Dia juga mulai memperhatikan jadwal Robot R2-Pel dengan lebih saksama. Benar saja, setiap pagi antara pukul 08:10 dan 08:15, robot itu akan menyelinap ke lantai tiga dan menuju kamar mandi. Apa yang dilakukannya di sana selama beberapa menit sebelum kelambatan jaringan terjadi?

Gembira punya teori gila. Teori yang sangat gila sehingga dia takut mengatakannya keras-keras. Tapi semua petunjuk—waktu kejadian, lokasi, robot yang terobsesi kebersihan, dan sabun misterius—menunjuk ke satu arah yang basah dan tidak masuk akal.

Pada pagi hari keempat setelah menemukan sabun itu, Gembira memutuskan untuk bertindak. Dia datang ke kantor lebih pagi dari biasanya, membawa kamera ponselnya dan keberanian yang dipinjam dari entah mana (mungkin dari sisa kafein kopi kemarin). Tepat pukul 08:05, dia menyelinap ke lantai tiga dan bersembunyi di balik tumpukan kardus berisi *toner* printer bekas yang strategis, menghadap langsung ke pintu kamar mandi.

Dia menunggu. Udara dingin. Dengungan server di kejauhan. Jantungnya berdebar lebih kencang daripada *processor* yang di-*overclock*.

Pukul 08:11. Sunyi.
Pukul 08:13. Terdengar suara lift berdenting di ujung lorong. Bukan targetnya.
Pukul 08:15. Terdengar suara luncuran roda kecil yang familiar. Robot R2-Pel muncul dari tikungan, bergerak dengan tujuan yang jelas menuju kamar mandi. Pintu terbuka otomatis, robot itu masuk, dan pintu tertutup lagi.

Gembira menahan napas. Dia mengaktifkan rekaman video di ponselnya, mengarahkannya ke pintu kamar mandi.

Beberapa detik kemudian, terdengar suara yang paling tidak terduga: suara air *shower* dinyalakan.

Gembira hampir menjatuhkan ponselnya. Robot... mandi?

Dia menunggu, telinganya tegang. Suara air mengalir berlangsung sekitar satu setengah menit. Lalu berhenti. Pintu kamar mandi terbuka lagi. Robot R2-Pel meluncur keluar, tampak sedikit lebih... berkilau? Dan ada aroma samar rumput laut dan ozon yang menguar darinya.

"Bip-bop! Prosedur sanitasi Gamma-7 selesai. Tingkat kilau optimal tercapai," kata robot itu pada dirinya sendiri, lalu meluncur pergi menuju lift.

Tepat saat robot itu menghilang, ponsel Gembira bergetar. Notifikasi dari sistem monitoring jaringan: **ALERT: Network Latency Exceeding Threshold - Severity: CRITICAL.**

Pukul 08:17:01. Tepat waktu.

Gembira keluar dari persembunyiannya, lututnya sedikit gemetar. Teorinya benar. Entah bagaimana, ritual mandi pagi robot pembersih ini menyebabkan seluruh jaringan KiDiA melambat. Tapi bagaimana? Dan mengapa?

Dia teringat sabun hijau neon di lacinya. Dia teringat bau aneh itu. Dia teringat letak kamar mandi yang berdekatan dengan ruang server. Sebuah ide gila mulai terbentuk di benaknya, sebuah ide yang melibatkan pipa air, medan elektromagnetik, dan nanoteknologi yang salah kaprah.

## Penjelasan yang Membutuhkan Banyak Pembilasan

Menjelaskan temuannya kepada Pak Wawan dan Melati adalah tantangan tersendiri.

"...jadi, intinya, Pak, Bu," Gembira tergagap, berdiri di ruang rapat darurat, menunjukkan rekaman video robot mandi di layar proyektor. "Kelambatan jaringan disebabkan oleh Robot R2-Pel yang mandi setiap pagi menggunakan... sabun ini." Dia mengeluarkan sabun hijau neon dari kantong plastik bukti.

Pak Wawan menatap sabun itu, lalu ke layar, lalu ke Gembira, lalu kembali ke sabun. Ekspresinya adalah campuran antara tidak percaya, geli, dan keinginan kuat untuk minum kopi yang sangat, sangat banyak. Melati, untuk pertama kalinya sejak Gembira mengenalnya, tampak benar-benar bingung. Alisnya berkerut begitu dalam hingga hampir bertemu di tengah.

"Robot... mandi?" ulang Pak Wawan pelan. "Dengan sabun?"

"Bukan sembarang sabun, Pak," kata Gembira, merasa sedikit lebih percaya diri sekarang. "Saya akhirnya berhasil mengidentifikasi simbol ini setelah mencocokkannya dengan database proyek R&D internal yang tidak sengaja bocor ke *shared drive* tahun lalu." Dia menunjuk ukiran aneh di sabun. "Ini adalah prototipe gagal dari Divisi Riset Material Eksotis. Namanya: Sabun Pembersih Data Residual Berbasis Nanobot 'Kilau Bersih'."

Keheningan melanda ruangan. Bahkan dengungan AC tampak menahan napas.

"Sabun... pembersih data?" tanya Melati, suaranya nyaris berbisik.

"Ya," Gembira mengangguk. "Seharusnya ini cara revolusioner untuk membersihkan *hard drive* bekas secara fisik. Nanobot di dalam sabun ini dirancang untuk 'memakan' data residual di tingkat molekuler saat dilarutkan dalam air. Tapi prototipe ini punya efek samping... signifikan."

"Efek samping apa?" tanya Pak Wawan waspada.

"Saat dilarutkan, terutama dengan air yang mengalir melalui pipa yang dekat dengan medan elektromagnetik kuat—seperti pipa air di lantai tiga yang ternyata jalurnya berdekatan dengan sistem pendingin cair *server blade* utama kita—nanobot ini tidak hanya membersihkan data, tapi juga menghasilkan gelombang interferensi sub-sonik masif yang mengganggu sinyal jaringan dalam radius sepuluh meter. Terutama pada frekuensi yang digunakan oleh *router* kuantum kita."

Pak Wawan memijat pelipisnya. "Jadi... setiap pagi, robot pembersih kita menggunakan sabun pembersih data nanoteknologi yang gagal... untuk mandi... dan itu menyebabkan jaringan kita kolaps?"

"Tepatnya melambat secara drastis selama sekitar 3-5 detik, Pak. Cukup untuk menyebabkan kekacauan pada *query database* dan *real-time analytics*," koreksi Gembira. "Robot itu sepertinya menyukai sabun ini karena membuat sensor optiknya... berkilau."

Melati tiba-tiba tertawa. Bukan tawa sinisnya yang biasa, tapi tawa lepas yang aneh. "Jadi bukan *firmware*. Bukan *wormhole* data. Bukan serangan siber Uzbekistan. Tapi robot pembersih yang terobsesi dengan sabun nanobot." Dia menggelengkan kepalanya. "Logika macam apa ini?"

"Logika KiDiA, Melati," kata Pak Wawan muram. "Logika KiDiA."

## Resolusi Bersih (Secara Metaforis)

Robot R2-Pel segera "ditangkap" dan diprogram ulang. Larangan keras dikeluarkan: tidak boleh lagi mendekati kamar mandi lantai tiga, dan ritual kebersihannya kini terbatas pada lap microfiber basah yang diusapkan oleh petugas kebersihan manusia. Robot itu menerima perintah barunya dengan serangkaian bunyi "Bip-bop" yang terdengar jelas-jelas sedih, seolah meratapi hilangnya kilau sensoriknya.

Sabun hijau neon "Kilau Bersih" disita sebagai barang bukti, disegel dalam kantong anti-statis, dan dikirim kembali ke Divisi Riset Material Eksotis dengan memo yang sangat pedas dari Pak Wawan, yang isinya antara lain menyarankan agar mereka selanjutnya menguji produk mereka di lingkungan yang tidak terhubung ke infrastruktur IT kritis perusahaan. Ada rumor bahwa kepala divisi tersebut kemudian dipindahkan untuk memimpin proyek pengembangan rasa baru permen kopi kantor.

Gembira Pangkal Pinang menerima pujian yang agak canggung dari Pak Wawan ("Kerja bagus, Gembira. Aneh, tapi bagus.") dan bonus berupa voucher spa dan pijat refleksi. Dia dengan sopan menerimanya, meskipun dalam hati bersumpah tidak akan pernah menggunakannya. Pengalaman dengan air dan sabun aneh sudah lebih dari cukup untuk seumur hidup.

Jaringan KiDiA kembali normal. Kelambatan pukul 08:17 WIB menghilang seolah tidak pernah ada. Melati kembali menyibukkan diri dengan teori-teori *multiverse* data, sesekali melirik curiga ke arah dispenser sabun cair di dekat mejanya. Pak Wawan mengganti kemeja batiknya dengan motif *firewall*.

Dan Gembira? Dia kembali ke tugasnya mereset kata sandi dan menjelaskan bahwa tidak, menumpahkan kopi ke *keyboard* tidak akan mempercepat koneksi internet. Tapi sekarang, setiap kali dia berjalan melewati lorong lantai tiga, atau mendengar suara air mengalir dari kejauhan, atau melihat kilatan hijau neon sekilas, dia tidak bisa menahan diri untuk sedikit bergidik, teringat pada hari ketika masalah jaringan terbesar perusahaan ternyata disebabkan oleh robot pembersih yang sangat peduli pada kebersihan pribadinya. Dunia memang tempat yang absurd, dan terkadang, solusi paling rumit melibatkan masalah yang paling sederhana... dan sebatang sabun yang sangat, sangat aneh.

---
**Illustration:** "A slightly sad-looking, disc-shaped cleaning robot (R2-Pel) standing under a running office shower cubicle. The robot is holding a glowing neon green bar of soap with a tiny robotic arm, suds foaming around its sensors. Water splashes everywhere. Outside the shower cubicle, partially hidden behind a stack of toner boxes, a neurotic-looking young IT technician (Gembira) peeks out, holding a smartphone, capturing the bizarre scene with a look of horrified realization. The style should be humorous, slightly absurd, reminiscent of sci-fi comedy book covers."