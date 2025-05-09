# Perintah Siram Yang Membingungkan

Pak Juminten, seorang pria yang menghabiskan sebagian besar hidupnya berurusan dengan kerapian kertas dan logika biner di kantor arsip pemerintah sebelum pensiun, percaya pada dua hal: keteraturan mutlak dan keandalan teknologi pra-Windows. Baginya, dunia modern terlalu penuh warna, terlalu intuitif, dan terus terang, terlalu berisik. Itulah sebabnya, di tengah hiruk pikuk Kompleks Melati Asri yang riuh rendah, kebun kecilnya di belakang rumah adalah benteng pertahanan terakhirnya, sebuah oase keteraturan yang kini coba ia tingkatkan dengan sentuhan teknologi paling murni: Disk Operating System, atau yang lebih mesra ia sapa, DOS.

## Fajar Baru Otomatisasi Kebun Kompleks Melati Asri

Proyek ambisius Pak Juminten adalah menciptakan sistem penyiraman otomatis sepenuhnya dikendalikan oleh komputer lawasnya, sebuah mesin 8086 yang ia beri nama "Si Tua Perkasa". Mesin ini, dengan monitor monokrom hijaunya yang menenangkan dan bunyi *klak-klak* disket yang merdu, adalah puncak rekayasa di matanya. Ia menghabiskan berminggu-minggu merakit antarmuka sederhana—sebuah mahakarya kabel serabut, relay bekas radio transistor, dan beberapa komponen elektronik yang ia temukan di laci "mungkin-berguna-nanti"—untuk menghubungkan port paralel Si Tua Perkasa ke sebuah katup solenoid yang terpasang pada keran utama di kebunnya. Ujung dari semua ini adalah "Si Biru Melilit", selang air berwarna biru cerah sepanjang dua puluh meter yang meliuk-liuk anggun di antara pot-pot bunga kesayangannya.

"Lihat, Sriti," Pak Juminten menjelaskan dengan bangga kepada Bu Sriti, tetangga sebelah rumahnya yang selalu muncul di pagar pembatas tepat saat ada sesuatu yang menarik (atau aneh) terjadi. "Dengan perintah sederhana, `C:\>SIRAM.BAT`, seluruh kebun ini akan tersirami secara presisi. Efisien, teratur, sempurna."

Bu Sriti, yang lebih percaya pada kekuatan selang yang dipegang tangan dan percakapan pagi dengan tanaman, hanya manggut-manggut skeptis. Matanya menyipit, mencoba memahami diagram alir yang digambar Pak Juminten di secarik kertas buram dengan spidol yang hampir habis tintanya. Diagram itu lebih mirip sirkuit kereta mainan yang mengalami kecelakaan daripada sistem irigasi. "Jadi, itu komputernya nyuruh selangnya nyala, gitu, Pak?"

"Bukan sekadar 'menyuruh', Bu Sriti," koreksi Pak Juminten, nadanya sedikit tersinggung oleh penyederhanaan yang keterlaluan itu. "Ini adalah eksekusi *batch file*. Komputer mengirimkan sinyal terstruktur melalui port paralel, mengaktifkan relay R1, yang kemudian memberi daya pada katup solenoid KS-01, membuka aliran air dari sumber S menuju selang SB..."

Bu Sriti sudah kehilangan fokus di bagian "relay R1". Ia lebih tertarik pada seekor kupu-kupu oranye yang hinggap di ujung Si Biru Melilit. "Selangnya bagus ya, Pak. Birunya cerah."

Pak Juminten menghela napas. Menjelaskan keindahan logika DOS kepada Bu Sriti sama seperti mencoba menjelaskan teori relativitas pada seekor marmut. Ia memutuskan untuk demonstrasi langsung. Dengan penuh hormat, ia duduk di depan Si Tua Perkasa, menyalakannya dengan bunyi *beep* klasik yang membuatnya tersenyum, dan menunggu prompt `C:\>` muncul di layar hijau yang berpendar.

"Perhatikan," gumamnya, lebih pada dirinya sendiri daripada Bu Sriti. Tangannya yang sedikit gemetar mengetik: `SIRAM.BAT` lalu menekan Enter.

Terdengar bunyi *klik* lembut dari dalam kotak antarmuka buatannya. Di kebun, katup solenoid berdengung sesaat. Air mulai mengalir. Si Biru Melilit menggeliat sedikit, lalu... tidak terjadi apa-apa. Air hanya menetes pelan dari ujungnya, seperti sedang menangis tersedu-sedu.

"Lho? Kok cuma gitu, Pak?" tanya Bu Sriti, rasa ingin tahunya terusik.

Pak Juminten mengerutkan kening. "Aneh. Seharusnya tekanannya penuh. `SIRAM.BAT` berisi perintah untuk membuka katup sepenuhnya selama sepuluh menit." Ia memeriksa ulang kode sederhananya di layar:
```batch
@ECHO OFF
ECHO Mengirim sinyal buka ke LPT1...
REM Di sini seharusnya ada kode assembly atau kontrol port, tapi Pak Juminten hanya punya file .COM kecil yang ia dapat dari forum BBS 20 tahun lalu.
LPT_CTRL.COM OPEN
TIMEOUT /T 600 /NOBREAK > NUL
ECHO Mengirim sinyal tutup ke LPT1...
LPT_CTRL.COM CLOSE
ECHO Penyiraman selesai.
```
Kodenya tampak sempurna. Sederhana. Logis.

## Perintah C:\SIRAM.BAT Gagal Dieksekusi

Hari-hari berikutnya menjadi serangkaian eksperimen yang semakin membingungkan. Terkadang, perintah `SIRAM.BAT` bekerja dengan sempurna, menyemburkan air dengan kekuatan penuh, membuat bunga-bunga melati dan mawar Pak Juminten bergoyang gembira. Namun, lebih sering, hasilnya tidak terduga.

Suatu pagi, Si Biru Melilit hanya menyemprotkan air ke arah tembok garasi, mengabaikan sama sekali bedeng anggrek bulan yang jelas-jelas paling membutuhkan air. Keesokan harinya, ia menolak menyala sama sekali, meskipun Pak Juminten bisa mendengar katup solenoid berbunyi *klik* dengan patuh. Di lain waktu, selang itu menyemprotkan air dengan pola aneh—semburan pendek-pendek seperti kode Morse, atau membentuk lengkungan sempurna yang mendarat tepat di atas kepala patung kurcaci kebun yang baru dibeli Bu Sriti minggu lalu (yang tentu saja memicu protes keras dari seberang pagar).

"Saya curiga ada *bug* di sistem operasi selangnya, Pak," celetuk Bu Sriti suatu sore, sambil mengunyah rengginang dengan santai. Ia sudah mulai menikmati drama teknologi rendah ini.

Pak Juminten mengernyit. "Selang tidak punya sistem operasi, Bu Sriti. Selang hanyalah saluran pasif untuk fluida."

"Ya tapi kan selang Bapak ini pakai komputer DOS itu," balas Bu Sriti, logikanya sendiri tak kalah absurd. "Mungkin DOS-nya kena virus selang?"

Pak Juminten ingin sekali menjelaskan tentang virus komputer dan ketidakmungkinan selang air terinfeksi secara digital, tetapi ia terlalu lelah. Ia malah kembali ke Si Tua Perkasa, mencoba pendekatan diagnostik yang berbeda. Ia mengetik `CHKDSK C:`, seolah-olah memeriksa integritas file sistem selang air itu. Tentu saja, hasilnya adalah laporan standar tentang kondisi drive C:-nya, tidak ada referensi tentang penyumbatan atau preferensi penyiraman yang aneh.

"Mungkin perlu di-`FORMAT`?" usulnya pada diri sendiri, lalu segera menggeleng. Memformat selang air terdengar seperti sesuatu yang akan dilakukan dalam kartun surealis, bukan solusi teknis yang serius.

Ia mencoba memodifikasi `SIRAM.BAT`. Ia menambahkan parameter: `SIRAM.BAT /ANGGREK`, `SIRAM.BAT /MAWAR`, `SIRAM.BAT /TEMBOK_TIDAK`. Tidak ada yang berhasil. Si Biru Melilit seolah memiliki kehendaknya sendiri, sebuah kehendak yang membingungkan dan sangat tidak efisien dari sudut pandang irigasi.

## Intervensi Diagnostik ala Bu Sriti

Bu Sriti, yang merasa dirinya kini adalah konsultan ahli dalam masalah selang berkomputer ini, mulai menawarkan solusi-solusi yang semakin kreatif.

"Coba selangnya dikasih sesajen, Pak. Mungkin penunggunya marah komputernya berisik," sarannya suatu hari.

Pak Juminten hanya menatapnya kosong.

"Atau coba putarkan musik keroncong lewat speaker komputernya itu. Dulu almarhum suami saya kalau mau mesin jahitnya lancar ya disetelkan Bengawan Solo," lanjut Bu Sriti, sama sekali tidak terpengaruh oleh tatapan Pak Juminten.

Ide itu begitu konyol sehingga Pak Juminten hampir saja menolaknya mentah-mentah. Namun, keputusasaan adalah motivator yang kuat. Dan, sejujurnya, ia sudah kehabisan ide logis. Dengan enggan, ia mencari file MIDI lagu keroncong tua di salah satu disketnya yang berdebu. Ia memodifikasi `SIRAM.BAT` lagi:
```batch
@ECHO OFF
ECHO Memutar Keroncong Penyemangat...
PLAYMUSIK.EXE C:\MUSIK\KR_MORITSKO.MID /Q
ECHO Mengirim sinyal buka ke LPT1...
LPT_CTRL.COM OPEN
TIMEOUT /T 600 /NOBREAK > NUL
ECHO Mengirim sinyal tutup ke LPT1...
LPT_CTRL.COM CLOSE
ECHO Penyiraman (semoga) selesai.
```
Ia menjalankan file batch itu. Speaker PC internal Si Tua Perkasa mulai memekikkan melodi keroncong Moritsko versi 8-bit yang parau. Dan, di luar dugaan, Si Biru Melilit menyala dengan sempurna, menyirami seluruh kebun dengan merata dan anggun.

Pak Juminten dan Bu Sriti ternganga.

"Tuh kan, Pak! Apa saya bilang!" seru Bu Sriti penuh kemenangan. "Selangnya suka keroncong!"

Pak Juminten bingung bukan kepalang. Ini melanggar semua hukum fisika dan logika pemrograman yang ia kenal. Bagaimana bisa preferensi musik sebuah selang air dikendalikan oleh file batch DOS? Ia mencoba lagi keesokan harinya tanpa musik. Selang itu kembali bertingkah aneh. Ia mencoba dengan lagu dangdut koplo versi MIDI. Selang itu menyemprot liar ke segala arah, nyaris mengenai sangkar burung perkutut Pak Juminten.

"Fix," gumam Pak Juminten. "Selang ini punya selera musik yang sangat spesifik."

## Debugging Lanjutan: Antara Sintaks dan Sambungan Pipa

Merasa berada di ambang penemuan besar—atau mungkin gangguan saraf—Pak Juminten mulai melakukan eksperimen yang lebih sistematis. Ia mencoba berbagai genre musik MIDI: pop era 80-an (selang menyemprot sebentar lalu berhenti), mars perjuangan (selang menyemprot lurus ke atas setinggi tiga meter), musik klasik Beethoven (selang hanya meneteskan air dengan lambat, seolah merenung). Hanya keroncong yang memberikan hasil konsisten.

Ia bahkan mencoba mengetikkan lirik lagu keroncong langsung ke prompt DOS menggunakan perintah `ECHO`:
`C:\>ECHO DI TEPI SUNGAI SERAYU...`
Si Biru Melilit menggeliat sedikit, seolah mengerti.

"Ini tidak masuk akal," keluh Pak Juminten pada Bu Sriti, yang kini menjadi asisten riset tidak resminya. "Bagaimana bisa getaran suara dari speaker PC internal yang lemah mempengaruhi aliran air di selang dua puluh meter jauhnya?"

"Mungkin bukan getarannya, Pak," kata Bu Sriti bijak. "Mungkin... jiwanya?"

Pak Juminten memutuskan untuk mengabaikan teori jiwa selang Bu Sriti dan fokus pada elemen lain. Ia memeriksa kembali kotak antarmuka buatannya. Kabel-kabelnya masih tersambung rapi. Relay-nya berbunyi *klik* dengan meyakinkan. Ia memeriksa catu daya. Semuanya tampak normal.

Lalu matanya tertuju pada tumpukan disket tua di sebelah Si Tua Perkasa. Disket-disket itu berisi arsip program lama, game-game DOS klasik, dan backup data dari pekerjaannya dulu. Salah satu disket berlabel "DATA PENTING - JANGAN HILANG". Ia ingat disket itu ia gunakan untuk menyimpan salinan data sensus penduduk kecamatan tempat ia dulu bekerja, data yang seharusnya sudah dimusnahkan bertahun-tahun lalu.

Sebuah ide gila terlintas di benaknya. Mungkinkah... mungkinkah data pada disket itu entah bagaimana 'bocor' ke dalam sistem kontrol selang? Mungkinkah medan magnet lemah dari disket mempengaruhi relay atau katup solenoid dengan cara yang aneh dan hanya bisa 'ditenangkan' oleh frekuensi spesifik dari musik keroncong?

Itu adalah teori yang sangat, sangat, sangat tidak mungkin. Tapi dalam dunia di mana selang air memiliki selera musik, ketidakmungkinan hanyalah variabel lain yang perlu dipertimbangkan.

## Simfoni Air dan Kode Batch

Pak Juminten memutuskan untuk menguji teorinya. Ia memindahkan tumpukan disket "DATA PENTING" itu menjauh dari Si Tua Perkasa, ke ujung ruangan yang lain. Lalu, dengan napas tertahan, ia menjalankan `SIRAM.BAT` lagi, kali ini tanpa musik keroncong.

Si Biru Melilit menyala. Air menyembur dengan kekuatan penuh, merata, sempurna. Persis seperti yang seharusnya.

Pak Juminten terdiam. Ia mencoba lagi. Hasilnya sama. Ia memindahkan kembali tumpukan disket itu ke dekat komputer. Ia menjalankan `SIRAM.BAT`. Selang itu kembali bertingkah aneh, hanya menyemprot ke arah tembok.

"Bu Sriti!" panggil Pak Juminten, suaranya campuran antara kaget dan gembira. "Saya menemukannya! Bukan musiknya! Ini... ini disketnya!"

Bu Sriti bergegas ke pagar. "Disket? Disket yang itu?" tanyanya, menunjuk tumpukan disket usang.

"Iya! Entah bagaimana, data di disket ini mengganggu sinyal ke selang! Mungkin medan magnetnya, atau... atau semacam resonansi data kuantum?" Pak Juminten sendiri tidak yakin dengan penjelasannya, tapi hasilnya nyata.

Bu Sriti tampak tidak terkesan. "Oh. Jadi bukan karena suka keroncong?" tanyanya, sedikit kecewa. Teori musik lebih menarik.

"Sepertinya tidak," kata Pak Juminten. "Tapi ini tetap luar biasa! Sistem ini sangat sensitif terhadap gangguan data eksternal! Ini... ini hampir seperti... seperti selangnya bisa 'membaca' data di disket!"

Ini adalah lompatan logika yang spektakuler, bahkan untuk Pak Juminten. Tapi ia sudah terlalu jauh masuk ke dalam lubang kelinci absurditas ini untuk kembali. Ia kini percaya bahwa ia telah menciptakan sistem irigasi pertama di dunia yang sensitif terhadap data sensus penduduk tahun 1998.

## Misteri Disket Bekas dan Aroma Melati

Penemuan ini membuka babak baru dalam hubungan Pak Juminten dengan sistem otomatisasinya. Ia mulai bereksperimen dengan disket lain. Disket berisi game `Commander Keen` membuat selang menyemprot dengan pola zig-zag. Disket berisi program `WordStar` membuat air keluar dalam semburan-semburan pendek yang teratur, seolah sedang mengetik. Disket kosong tidak berpengaruh apa-apa.

"Ini revolusioner, Bu Sriti!" seru Pak Juminten beberapa hari kemudian, sambil memegang sebuah disket berlabel "Resep Sambal Nenek". "Dengan disket yang tepat, saya bisa mengatur pola siraman yang berbeda untuk setiap jenis tanaman!"

Bu Sriti hanya mengangkat bahu. "Kalau saya sih mending pakai tangan, Pak. Lebih cepat."

Namun, Pak Juminten tidak peduli. Ia merasa telah menjinakkan binatang buas teknologi rendah itu. Ia kini memiliki koleksi 'disket siram': disket keroncong untuk penyiraman umum, disket data sensus (dijauhkan) untuk aliran normal, disket `Commander Keen` untuk area yang sulit dijangkau, dan disket `WordStar` untuk penyiraman bibit yang lembut.

Kebunnya kini menjadi panggung pertunjukan teknologi retro yang aneh. Setiap pagi, Pak Juminten akan memilih 'program siram' hari itu dengan memasukkan disket yang sesuai ke drive A: Si Tua Perkasa sebelum menjalankan `SIRAM.BAT`. Para tetangga lain mulai berbisik-bisik tentang 'Pak Juminten yang bisa menyuruh selangnya menari pakai disket'.

Tapi ada satu hal yang masih mengganjal. Mengapa data sensus penduduk? Mengapa begitu spesifik? Dan mengapa keroncong bisa menetralkannya? Logika DOS, medan magnet, resonansi data kuantum—semua penjelasan itu terasa... kurang memuaskan.

Suatu sore, saat sedang merapikan area di sekitar keran utama, Pak Juminten tak sengaja menyenggol Si Biru Melilit. Ujung selang itu terlepas dari konektornya. Pak Juminten membungkuk untuk memasangnya kembali, dan saat itulah ia melihatnya.

Tepat di dalam mulut konektor selang, tersangkut dengan rapi, adalah sebuah gumpalan kecil berwarna hijau kecoklatan. Itu bukan lumut biasa. Itu tampak seperti... daun. Daun yang sudah agak lapuk.

Dengan hati-hati, ia mencabut gumpalan itu. Baunya samar-samar seperti... melati? Bukan, lebih seperti... waru? Ya, daun waru yang sudah lama terendam air. Gumpalan itu cukup besar untuk menyumbat sebagian aliran air, tetapi posisinya aneh, seolah bisa bergeser-geser.

## Resolusi Tersumbat di Ujung Selang

Pak Juminten berdiri terpaku, memegang gumpalan daun waru basah itu di tangannya. Ia menatap Si Tua Perkasa di dalam rumah, lalu ke tumpukan disket 'sakti'-nya, lalu kembali ke daun waru di tangannya.

Mungkinkah... mungkinkah seluruh drama ini—perilaku aneh selang, sensitivitas terhadap disket, respons terhadap musik keroncong—hanyalah akibat dari penyumbatan parsial yang posisinya berubah-ubah karena getaran atau tekanan air yang berbeda?

Mungkinkah 'efek' dari disket data sensus hanyalah kebetulan, terjadi saat posisi daun waru itu sedang paling menyumbat? Dan 'efek menenangkan' dari musik keroncong hanyalah getaran frekuensi rendah dari speaker PC internal yang kebetulan cukup untuk sedikit menggeser posisi daun itu, memungkinkan aliran air lebih lancar?

Penjelasan itu begitu... biasa. Begitu... *non-DOS*. Begitu... masuk akal secara membosankan.

Dengan perasaan campur aduk antara lega dan sedikit kecewa, Pak Juminten membersihkan konektor selang itu hingga bersih. Ia memasang kembali Si Biru Melilit. Ia berjalan kembali ke Si Tua Perkasa, mengabaikan tumpukan disketnya. Ia mengetik `SIRAM.BAT` dan menekan Enter.

Di luar, Si Biru Melilit menyala seketika. Air menyembur deras, merata, kuat, dan tanpa ragu-ragu. Menyirami seluruh kebun dengan efisiensi yang membosankan. Tidak ada pola aneh, tidak ada preferensi musik, tidak ada sensitivitas data kuantum. Hanya selang air yang berfungsi normal.

Bu Sriti muncul di pagar. "Lancar jaya ya, Pak, hari ini?"

Pak Juminten tersenyum tipis. "Iya, Bu. Sepertinya... sistemnya sudah stabil." Ia memutuskan untuk tidak menceritakan penemuan daun waru itu. Biarlah Bu Sriti tetap percaya pada keajaiban keroncong dan disket sakti. Terkadang, penjelasan yang paling absurd adalah yang paling menghibur.

Meskipun sistemnya kini bekerja sempurna, Pak Juminten merasa ada sesuatu yang hilang. Kebunnya memang tersirami secara efisien, tetapi tidak ada lagi misteri, tidak ada lagi tantangan debugging yang aneh, tidak ada lagi percakapan filosofis dengan Bu Sriti tentang jiwa selang air. Otomatisasi telah tercapai, tetapi keajaiban absurdnya telah lenyap, tersapu bersih bersama seonggok daun waru basah. Mungkin, pikirnya sambil melihat prompt `C:\>` yang berkedip tenang, sedikit ketidakteraturan adalah bumbu yang diperlukan, bahkan dalam dunia DOS sekalipun.

---
**Illustration:** "An elderly Indonesian man, Pak Juminten, wearing glasses and a slightly perplexed expression, typing intently on a very old beige computer with a green monochrome DOS screen. Next to the computer is a messy stack of floppy disks. Outside the window, visible in the garden, a bright blue garden hose ('Si Biru Melilit') is spraying water erratically, hitting a garden gnome instead of the flowers. The overall style is slightly whimsical and absurd."