# Kode Krio Kebablasan

Wimbakarna Kutilang membenci rasa dingin lebih dari ia membenci komentar kode yang tidak jelas atau variabel dengan nama satu huruf. Baginya, suhu di bawah 24.7 derajat Celcius adalah sebuah penghinaan pribadi, sebuah serangan langsung terhadap kenyamanan eksistensialnya yang rapuh—meskipun tentu saja ia tidak akan pernah menggunakan kata ‘eksistensial’ karena terdengar terlalu filosofis untuk masalah sepraktis pengaturan suhu ruangan. Saat ini, termostat digital di dinding apartemennya yang agak sempit menunjukkan angka 24.6. Sebuah bencana minor, tentu saja, tapi cukup untuk membuatnya mengerutkan kening dan merasakan getaran samar ketidaknyamanan merayap di tulang punggungnya.

"Tidak bisa dibiarkan," gumamnya pada layar monitor yang menampilkan baris-baris kode berwarna cerah. "Ketidakpresisian ini sungguh barbar."

Masalahnya bukan pada sistem pemanas gedung Apartemen Cemara Asri VII yang terkenal rewel itu. Tidak, masalahnya terletak pada ketidakmampuan sistem tersebut untuk mempertahankan suhu *ideal* secara konsisten. Kadang terlalu panas, kadang—seperti sekarang—turun sepersepuluh derajat di bawah ambang batas toleransi Wimbakarna. Ini membutuhkan intervensi manual, sesuatu yang dianggap Wimbakarna sebagai pemborosan waktu komputasi otaknya yang berharga. Solusinya? Jelas: otomatisasi.

Maka, dimulailah Proyek Termo-Otomatisasi Pribadi Wimbakarna (PTO PW), sebuah upaya ambisius untuk menciptakan skrip Python sederhana yang akan memonitor suhu ruangan melalui sensor USB murah yang ia beli online dan secara otomatis mengirimkan sinyal ke termostat pintar yang baru dipasangnya (menggantikan termostat analog bawaan gedung yang menurutnya berasal dari Zaman Batu termal). Skrip ini, yang ia beri nama 'Pembawa Kehangatan versi 0.1-alpha-pra-beta', seharusnya menjadi puncak efisiensi termal pribadi.

"Oke, logikanya sederhana," jelas Wimbakarna pada dirinya sendiri, jari-jarinya menari di atas keyboard mekanikal yang berisik. "Jika suhu < 24.7, kirim sinyal 'naikkan suhu'. Jika suhu > 25.3, kirim sinyal 'turunkan suhu sedikit saja, jangan berlebihan'. Jika suhu di antaranya, lakukan... tidak ada. Brilian!"

Ia menambahkan beberapa baris kode lagi untuk menangani kasus-kasus tepi, seperti pembacaan sensor yang tiba-tiba menjadi minus seratus derajat (kemungkinan sensornya rusak atau ada lubang hitam mini terbuka di dekatnya) atau termostat yang tidak merespons (kemungkinan dicuri oleh bajing mutan pencuri termostat yang akhir-akhir ini sering diberitakan di koran lokal yang tidak terlalu kredibel). Untuk menghubungkan laptopnya ke termostat pintar secara semi-permanen—karena ia terlalu malas untuk memasang Raspberry Pi khusus—ia menggunakan satu-satunya kabel ekstensi USB yang cukup panjang yang ia miliki: sebuah kabel berwarna ungu neon menyilaukan yang ia dapatkan sebagai hadiah gratis saat membeli hard disk eksternal bertema unicorn beberapa tahun lalu. Kabel itu tampak sangat tidak pada tempatnya di tengah kekacauan kabel hitam dan abu-abu lainnya, mencolok seperti flamingo di rapat dewan direksi.

Setelah beberapa jam debugging yang melibatkan kopi instan tiga-dalam-satu dan sumpah serapah halus yang ditujukan pada pustaka perangkat lunak pihak ketiga, 'Pembawa Kehangatan v.0.1' akhirnya siap dijalankan. Wimbakarna menekan Enter dengan penuh kemenangan.

*Klik.* Lampu indikator pada termostat pintar berkedip hijau. Pemanas sentral di sudut ruangan mengeluarkan suara *wussssh* yang memuaskan. Suhu mulai merangkak naik. 24.6... 24.7... 24.8...

"Ah, sempurna," desah Wimbakarna, bersandar di kursinya. Ia merasa seperti Prometheus modern, membawa api (atau setidaknya, panas yang dikontrol secara digital) kepada umat manusia (atau setidaknya, kepada dirinya sendiri).

## Intervensi Termal Tak Terduga

Kenyamanan itu berlangsung selama tepat tujuh belas menit.

Tiba-tiba, pemanas berhenti. Hening. Lalu, terdengar suara *klik-klak-klok* aneh dari dalam dinding, diikuti hembusan udara dingin yang menusuk dari ventilasi AC, padahal AC seharusnya tidak aktif. Suhu di termostat anjlok: 24.5... 23.8... 22.1...

"Apa-apaan ini?!" seru Wimbakarna, melompat dari kursinya. Skripnya seharusnya mendeteksi penurunan suhu dan menyalakan pemanas lagi. Ia memeriksa log di komputernya. Tidak ada error. Skripnya masih berjalan, mengirimkan perintah 'naikkan suhu' berulang kali. Tapi termostatnya seolah membeku, dan yang lebih aneh, AC malah menyala.

Pintu apartemennya digedor keras. "Wimbakarna! Buka pintunya! Apa yang kau lakukan di sana? Di sini seperti di kutub utara!" Itu suara Bu Menur dari apartemen sebelah, seorang wanita paruh baya yang memiliki teori konspirasi untuk setiap kejadian di gedung, mulai dari lift yang lambat (ulah alien yang mencuri energi kinetik) hingga kualitas air keran yang menurun (konspirasi perusahaan air mineral).

Wimbakarna membuka pintu dengan enggan. Bu Menur berdiri di sana, mengenakan tiga lapis sweter, syal wol tebal, dan topi kupluk berumbai, meskipun di luar sedang musim kemarau yang cukup hangat.

"Bu Menur? Ada apa?" tanya Wimbakarna, mencoba terdengar tidak bersalah. Udara dingin dari apartemennya langsung menyergap lorong.

"Ada apa katamu?" pekik Bu Menur, giginya gemeretak. "Sejak sepuluh menit lalu, apartemenku berubah jadi freezer raksasa! Tanaman kaktus kesayanganku mulai menunjukkan tanda-tanda hipotermia! Ini pasti ulahmu lagi dengan alat-alat anehmu itu!"

"Saya? Saya hanya... mengkalibrasi sistem pemanas pribadi," jawab Wimbakarna defensif. "Pasti ada masalah dengan sistem sentral gedung."

"Omong kosong!" balas Bu Menur. "Kemarin apartemenku seperti sauna gara-gara 'eksperimen' termostatmu yang sebelumnya! Sekarang jadi tundra! Kau ini mau membuat ekosistem ekstrem di lantai tiga, ya?"

Sebelum Wimbakarna bisa menjawab, pintu lift di ujung lorong terbuka, dan keluarlah Pak Brongkos, pengelola gedung yang legendaris. Pak Brongkos adalah sosok kurus tinggi dengan kumis melintang yang mengesankan dan tatapan mata yang seolah bisa melihat menembus lapisan cat dinding dan langsung ke pipa ledeng yang bocor. Ia selalu membawa tas perkakas kulit usang dan sebuah alat yang ia sebut 'Obeng Sonik Penyetel Realitas', yang tampak mencurigakan seperti obeng biasa dengan lampu LED biru kecil yang ditempel selotip.

"Selamat siang, warga," sapa Pak Brongkos dengan nada datar yang khas, seolah mengumumkan jadwal pemadaman air berikutnya. Matanya menyapu Wimbakarna, lalu Bu Menur yang menggigil. "Saya mendeteksi adanya anomali termal signifikan di sektor 3B. Ada laporan tentang fluktuasi suhu yang tidak sesuai dengan parameter operasional standar."

"Ini dia biang keroknya, Pak Brongkos!" tuding Bu Menur ke arah Wimbakarna. "Dia pasti sedang meretas sistem pemanas lagi!"

Pak Brongkos mendekati pintu apartemen Wimbakarna, mengernyit saat merasakan embusan udara dingin. Ia mengeluarkan 'Obeng Sonik'-nya dan mengarahkannya ke dinding dekat termostat Wimbakarna. Lampu LED biru berkedip-kedip tanpa tujuan yang jelas.

"Hmm," gumam Pak Brongkos setelah beberapa saat. "Terjadi interferensi frekuensi rendah pada loop kontrol termostatik. Mungkin disebabkan oleh... resonansi harmonik dari medan kuantum lokal."

Wimbakarna menatapnya kosong. "Maksud Bapak...?"

"Maksud saya," kata Pak Brongkos, menurunkan obengnya, "ada sesuatu yang mengganggu sistem. Sesuatu yang... tidak standar. Apakah Anda baru-baru ini memasang perangkat elektronik non-regulasi di dekat unit kontrol suhu, Pak Wimbakarna?" Ia melirik ke arah kabel ungu neon yang menjulur dari laptop Wimbakarna ke termostat pintar di dinding.

Wimbakarna merasa sedikit gugup. "Itu... hanya kabel USB biasa, Pak. Untuk... transfer data suhu."

Pak Brongkos menyipitkan matanya ke arah kabel ungu itu. "Ungu neon," gumamnya pelan, seolah warna itu memiliki makna tersembunyi yang hanya diketahui oleh para pengelola gedung senior dan fisikawan kuantum eksentrik. "Sangat tidak standar."

Tiba-tiba, dari apartemen lain di ujung lorong, terdengar teriakan. "Panas! Panas sekali! Seperti di dalam oven!" Disusul suara barang pecah.

Pak Brongkos menghela napas panjang. "Sepertinya anomali ini menyebar. Saya harus memeriksa Panel Kontrol Utama di rubanah." Ia menatap Wimbakarna dengan tajam. "Saya sarankan Anda *sementara waktu* menonaktifkan... *eksperimen* Anda, Pak Wimbakarna. Demi kestabilan termodinamika komunal."

Dengan enggan, Wimbakarna kembali ke komputernya dan menghentikan skrip 'Pembawa Kehangatan'. Anehnya, AC tetap menyala, meniupkan udara dingin.

"Sudah saya matikan," lapor Wimbakarna.

Pak Brongkos hanya mengangguk pelan, tatapannya masih tertuju pada kabel ungu neon itu sebelum akhirnya berbalik dan berjalan menuju lift. "Tetap waspada terhadap fluktuasi tak terduga," pesannya sebelum pintu lift tertutup.

Bu Menur mendengus. "Sudah kubilang. Ulahmu." Ia pun kembali ke apartemennya, mungkin untuk membungkus kaktusnya dengan selimut termal.

Wimbakarna menutup pintu, merasa bingung dan sedikit kedinginan. Skripnya sudah mati, tapi masalahnya belum selesai. Dan ada sesuatu yang aneh dengan tatapan Pak Brongkos pada kabel ungu itu. Itu kan hanya kabel USB biasa? Atau... bukan?

## Misteri Kabel Ungu dan Permen Karet Mint

Merasa bertanggung jawab (sedikit) dan penasaran (sangat), Wimbakarna memutuskan untuk menyelidiki. Pertama, ia mencoba mencabut kabel ungu neon itu dari laptopnya. Seketika, AC di apartemennya mati. Pemanas kembali menyala dengan suara *wussh* lembut. Suhu mulai normal kembali.

"Aneh," gumamnya. "Seolah-olah kabel ini... yang mengendalikan sistem?"

Ia mencolokkan kembali kabel ungu itu. AC langsung menyala lagi, menghembuskan dingin. Ia mencabutnya. Pemanas menyala. Colok lagi. AC menyala.

"Ini tidak masuk akal!" seru Wimbakarna. "Ini hanya kabel data USB! Seharusnya tidak bisa mengontrol sistem HVAC gedung!"

Ia memeriksa kabel itu lebih teliti. Tidak ada merek, hanya warna ungu yang mencolok dan konektor USB standar di kedua ujungnya. Namun, saat ia meraba bagian tengah kabel, ia merasakan ada benjolan kecil yang tidak biasa di bawah lapisan karetnya. Sesuatu yang keras, seperti chip kecil.

Ingatannya melayang kembali saat ia mendapatkan kabel ini. Hadiah gratis dari pembelian hard disk bertema unicorn. Toko elektroniknya agak kumuh, terletak di gang sempit di belakang pasar loak. Penjualnya seorang pria tua dengan kacamata tebal yang berbicara tentang "konvergensi teknologi trans-dimensi" saat Wimbakarna hanya ingin membayar hard disknya. Mungkin kabel ini bukan kabel biasa? Mungkin ini... artefak teknologi hilang dari proyek pemerintah rahasia? Atau lebih mungkin, produk cacat dari pabrik di antah berantah yang secara tidak sengaja memiliki fungsi tambahan yang aneh?

Sementara Wimbakarna merenungkan asal-usul kabel ungu misterius itu, ia memutuskan untuk turun ke rubanah, mencari Panel Kontrol Utama yang disebutkan Pak Brongkos. Mungkin di sana ada petunjuk.

Rubanah Apartemen Cemara Asri VII adalah tempat yang suram dan lembap, berbau debu dan sedikit jamur. Di sudut terjauh, di balik tumpukan kardus berisi brosur apartemen dari dekade lalu dan beberapa sapu ijuk yang tampak lelah, terdapat sebuah panel logam besar berwarna krem kusam. Panel itu dipenuhi lampu-lampu kecil yang berkedip tidak menentu, beberapa tombol besar berlabel samar ("Pompa Sirkulasi Sekunder", "Filter Udara Partikulat Halus", "Mode Hibernasi Darurat"), dan sebuah layar LCD kecil yang menampilkan serangkaian angka dan simbol yang tidak berarti apa-apa bagi Wimbakarna.

Dan di sana, di depan panel kontrol, berdiri Pak Brongkos, sedang melakukan sesuatu yang sangat aneh. Ia memegang sekantong permen karet rasa mint dan selembar plester kain hangat yang biasa digunakan untuk meredakan nyeri otot. Dengan hati-hati, ia membuka bungkus permen karet, mengunyahnya sebentar dengan ekspresi serius, lalu menempelkan permen karet yang sudah dikunyah itu ke salah satu sensor suhu yang menonjol dari panel. Kemudian, ia mengambil plester hangat, mengaktifkannya dengan meremasnya, dan menempelkannya di sensor lain di sebelahnya.

Wimbakarna menganga. "Pak Brongkos? Apa yang sedang Bapak lakukan?"

Pak Brongkos sedikit terkejut, tapi dengan cepat menguasai diri. "Oh, Pak Wimbakarna. Hanya melakukan kalibrasi manual rutin."

"Kalibrasi... dengan permen karet dan plester hangat?" tanya Wimbakarna tak percaya.

Pak Brongkos merapikan kumisnya. "Metode tradisional yang teruji waktu, Pak. Sistem kontrol ini sedikit... temperamental. Ia merespons lebih baik terhadap input termal analog langsung. Permen karet mint memiliki efek pendinginan lokal yang stabil pada sensor T-Alpha-7, sementara plester hangat memberikan bias positif pada pembacaan sensor R-Beta-3. Ini membantu menyeimbangkan fluktuasi energi termal residual."

Wimbakarna mencoba memproses informasi itu. Pengelola gedung ini secara harfiah menggunakan permen dan plester untuk mengatur suhu seluruh gedung apartemen. Ini menjelaskan banyak hal tentang fluktuasi suhu yang sering terjadi.

"Tapi... kenapa tadi suhu di lantai tiga jadi kacau sekali?" tanya Wimbakarna. "Dingin di satu sisi, panas di sisi lain?"

Pak Brongkos menatap Wimbakarna, lalu ke arah tangga menuju lantai atas, seolah bisa merasakan kehadiran kabel ungu itu dari jauh. "Saya menduga," katanya pelan, "ada sinyal asing yang masuk ke sistem. Sinyal digital yang entah bagaimana diterjemahkan oleh sistem analog kuno ini sebagai perintah termal ekstrem. Sinyal itu tampaknya mengganggu keseimbangan halus yang saya ciptakan dengan... metode kalibrasi saya." Ia menunjuk ke arah permen karet mint yang menempel di sensor. "Sinyal itu tampaknya memiliki 'rasa dingin' digital yang sangat kuat, mengalahkan efek permen karet saya, dan menyebabkan loop pendinginan darurat di beberapa zona."

Wimbakarna teringat kabel ungu neonnya. Kabel dengan chip misterius di dalamnya. Kabel yang saat dicolokkan, memicu AC. Mungkinkah kabel itu, entah bagaimana, mentransmisikan perintah 'dingin' digital yang begitu kuat sehingga mengacaukan sistem permen karet Pak Brongkos?

"Kabel ungu..." gumam Wimbakarna.

Pak Brongkos mengangguk pelan. "Warna ungu sering dikaitkan dengan frekuensi elektromagnetik tinggi dalam beberapa teori pinggiran fisika terapan," katanya, seolah itu penjelasan yang masuk akal. "Mungkin kabel Anda itu bukan sekadar kabel USB biasa, Pak Wimbakarna. Mungkin itu... sebuah *konduit*."

Konduit? Konduit untuk apa? Dingin digital? Kedengarannya seperti nama band rock alternatif yang gagal.

"Jadi," kata Wimbakarna perlahan, "skrip otomatis saya tidak secara langsung menyebabkan masalah. Tapi kabel yang saya gunakan untuk menghubungkannya... secara tidak sengaja mengirimkan sinyal 'dingin' ke sistem kontrol kuno Bapak, yang kemudian diinterpretasikan secara salah karena Bapak menggunakan permen karet mint dan plester hangat sebagai... regulator?"

Pak Brongkos mengangkat bahu dengan gaya birokratis yang sempurna. "Itu adalah salah satu hipotesis operasional yang sedang saya pertimbangkan. Tentu saja, perlu studi lebih lanjut dan pengajuan formulir F-7B rangkap tiga ke Departemen Pemeliharaan Properti."

Wimbakarna menatap panel kontrol yang dihiasi permen karet dan plester, lalu teringat pada skripnya yang elegan (menurutnya) dan termostat pintarnya yang canggih. Ironisnya, teknologi tinggi bertemu dengan solusi tingkat rendah yang absurd, dan hasilnya adalah kekacauan termal.

## Solusi Rendah Teknologi untuk Masalah Tinggi Teknologi

Kembali di apartemennya, Wimbakarna merenung. Ia bisa saja mencabut kabel ungu itu selamanya dan kembali ke rutinitas menyesuaikan termostat secara manual setiap kali suhu turun 0.1 derajat. Tapi itu terasa seperti sebuah kekalahan. Jiwa programmernya memberontak. Harus ada solusi yang lebih... elegan.

Ia menatap kabel ungu neon itu, lalu ke layar komputernya. Skrip 'Pembawa Kehangatan' masih ada di sana, tidak bersalah dalam kekacauan yang ditimbulkannya secara tidak langsung. Lalu ia teringat pada Pak Brongkos dan metode kalibrasinya yang aneh.

Sebuah ide gila mulai terbentuk di benaknya. Ide yang begitu absurd, begitu tidak praktis, namun begitu sesuai dengan semangat Apartemen Cemara Asri VII.

Jika masalahnya adalah interaksi antara sinyal 'dingin' digital dari kabel ungu dan kalibrasi permen karet analog Pak Brongkos, maka solusinya bukanlah menghilangkan salah satunya, melainkan... mengotomatisasi keduanya!

Wimbakarna mulai mengetik lagi, kali ini dengan semangat baru yang sedikit gila. Ia tidak akan memperbaiki skrip 'Pembawa Kehangatan'. Ia akan membuat skrip baru. Skrip yang akan mengontrol... lengan robot kecil.

Ia memiliki sebuah lengan robot mainan murah yang ia beli karena iseng beberapa bulan lalu. Ia juga memiliki suku cadang dari pemanggang roti tua yang baru saja rusak (pemanggang itu mulai memanggang roti dengan pola wajah selebriti yang tidak jelas, yang menurut Wimbakarna cukup mengganggu). Dengan sedikit modifikasi, lem tembak panas, dan beberapa perintah Arduino dasar, ia yakin bisa menciptakan sistem pengiriman permen karet dan plester hangat otomatis.

Skrip barunya, yang ia beri nama 'Pengatur Suhu Permen-Plester Otomatis v.1.0-beta-sekali-jalan-langsung-jadi', akan bekerja seperti ini:
1.  Memonitor suhu ruangan menggunakan sensor USB (yang terhubung dengan kabel USB *biasa* kali ini).
2.  Jika suhu terlalu dingin, skrip akan mengirim sinyal ke lengan robot (yang ditempatkan secara strategis di rubanah dekat panel kontrol utama, mungkin disamarkan sebagai hiasan dinding abstrak).
3.  Lengan robot akan mengambil plester hangat dari dispenser buatan sendiri (dari bagian dalam pemanggang roti), mengaktifkannya, dan menempelkannya pada sensor R-Beta-3 di panel kontrol Pak Brongkos.
4.  Jika suhu terlalu panas, lengan robot akan mengambil permen karet mint dari dispenser lain, (secara hipotetis) mengunyahnya menggunakan mekanisme penjepit khusus (bagian paling rumit dari desain), dan menempelkannya pada sensor T-Alpha-7.
5.  Kabel ungu neon? Kabel itu akan tetap terhubung ke laptop Wimbakarna, tapi tidak lagi ke termostat. Sebaliknya, ia akan berfungsi sebagai... antena pasif untuk "menyerap kelebihan energi dingin digital" di udara, atau setidaknya begitulah Wimbakarna akan menjelaskannya pada dirinya sendiri agar merasa kabel itu masih berguna.

Rencananya sangat rumit, penuh potensi kegagalan, dan kemungkinan besar akan membuat Pak Brongkos sangat bingung saat menemukan lengan robot kecil mengganti permen karetnya secara otomatis. Tapi bagi Wimbakarna, ini adalah puncak dari solusi teknologi absurd untuk masalah yang sama absurdnya. Ini adalah satu-satunya cara untuk mempertahankan suhu 24.7 derajat Celcius *dan* memuaskan hasratnya untuk otomatisasi yang berlebihan.

Beberapa hari kemudian, sistem itu berjalan. Ajaibnya, ia bekerja. Suhu di apartemen Wimbakarna stabil di angka idealnya. Suhu di apartemen Bu Menur kembali normal (meskipun ia sekarang punya teori baru tentang fluktuasi medan magnetik yang disebabkan oleh satelit mata-mata). Pak Brongkos tampak sedikit bingung mengapa persediaan permen karet mint dan plester hangatnya di ruang kontrol tampak berganti sendiri secara berkala, tapi ia mengaitkannya dengan "efek kuantum observasi" atau semacamnya dan memutuskan untuk tidak terlalu memikirkannya selama sistem berjalan lancar.

Wimbakarna Kutilang akhirnya bisa bersantai di suhu 24.8 derajat Celcius yang nyaman. Ia telah mengalahkan dingin, bukan dengan satu skrip sederhana, tapi dengan sistem otomatisasi multi-komponen yang melibatkan lengan robot, permen karet, plester hangat, dan kabel USB ungu neon misterius yang kini berfungsi sebagai jimat teknologi. Itu adalah solusi yang sangat tidak efisien, terlalu rumit, dan benar-benar konyol. Tapi, entah bagaimana, rasanya sangat tepat. Mungkin, pikirnya sambil menyesap kopi instan, inilah puncak dari rekayasa perangkat lunak: menciptakan solusi yang begitu rumit sehingga masalah aslinya tampak sederhana jika dibandingkan.

---
**Illustration:** "An overly complicated setup in a dingy apartment basement. A small, clumsy-looking robotic arm made from toaster parts is precariously sticking a piece of chewed mint gum onto a large, outdated electrical panel covered in blinking lights and weird labels. Nearby, a tall, thin building manager with an impressive mustache (Pak Brongkos) watches with a confused yet accepting expression, holding his sonic screwdriver (a regular screwdriver with an LED). In the foreground, a ridiculously bright purple neon USB cable snakes across the floor, glowing faintly. The overall atmosphere is absurdly technical yet low-tech."