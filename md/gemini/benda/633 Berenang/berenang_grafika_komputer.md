# Tragedi Kedalaman Piksel Biru Laut

## Algoritma Cipratan Sempurna

Jarwo Pringgodigdo adalah seorang pria yang melihat dunia melalui kacamata yang, meskipun secara fisik terbuat dari plastik murah dan lensa standar, secara metaforis dilapisi dengan algoritma rendering *real-time*, shader kompleks, dan penghitungan vektor yang tak berkesudahan. Baginya, matahari terbenam bukanlah pemandangan indah, melainkan sebuah demonstrasi *ray tracing* yang agak tidak efisien dengan masalah *aliasing* di awan-awan kumulonimbus. Hujan gerimis adalah simulasi partikel yang buruk dengan *collision detection* yang meragukan. Dan istrinya... yah, sebaiknya tidak dibahas bagaimana Jarwo mencoba 'mengoptimalkan' argumen rumah tangga menggunakan diagram *finite state machine*.

Frustrasi terbesarnya adalah ketidaksempurnaan dunia fisik. Semuanya tampak begitu... *low-poly*. Teksturnya berulang. Animasinya seringkali *jerky*. Dan jangan mulai bicara soal *physics engine*-nya; benar-benar tidak konsisten. Suatu Selasa pagi yang lembap dan tidak bersemangat, setelah semalaman mencoba men-debug mengapa bayangan kucing tetangga tampak memiliki *z-fighting* dengan pot bunga di terasnya, Jarwo mendapatkan pencerahan. Atau lebih tepatnya, sebuah ide buruk yang menyamar sebagai pencerahan.

"Berenang!" gumamnya pada layar monitor yang menampilkan baris-baris kode tak berarti. "Aktivitas paling kacau, paling tidak terstruktur, paling... analog! Jika aku bisa menerapkan prinsip grafika komputer pada berenang, aku bisa menaklukkan apa saja!"

Maka, dengan semangat seorang penemu yang baru saja menemukan cara membuat roti panggang menggunakan reaktor fusi dingin, Jarwo mempersiapkan misinya. Tujuannya: Kolam Renang Umum Tirta Ambyar. Sebuah fasilitas yang namanya secara akurat menggambarkan kondisi airnya pada hari-hari tertentu, dan dikelola dengan tingkat birokrasi yang biasanya hanya ditemukan pada formulir pengajuan izin mendirikan bangunan antar-galaksi.

## Pertemuan dengan Penjaga Paradigma

Kolam Renang Tirta Ambyar menyambut Jarwo dengan aroma klorin yang menusuk dan suara anak-anak berteriak yang memantul dari ubin-ubin retak dengan akustik yang mengerikan. Jarwo, mengabaikan pemandangan—atau lebih tepatnya, 'aset visual berkualitas rendah'—di sekitarnya, berjalan menuju tepi kolam. Di lengannya tergenggam sebuah tas renang yang menggembung aneh. Isinya bukan hanya handuk dan celana renang, tetapi juga serangkaian sensor gerak mini yang telah ia modifikasi, sebuah *heads-up display* (HUD) darurat yang dipasang di kacamata renangnya, dan sebuah *power bank* yang cukup besar untuk menghidupkan sebuah desa kecil selama beberapa jam.

Di tepi kolam, berdiri sesosok figur tegap berkemeja biru pudar dengan tulisan "PENJAGA KOLAM" di punggungnya. Namanya Pak Tejo Sutarman, seorang pria yang memandang dunia sebagai serangkaian aturan yang harus ditegakkan tanpa pertanyaan, terutama aturan nomor 37b: "Dilarang memasukkan benda asing berbentuk geometris kompleks ke dalam area kolam tanpa izin tertulis dari Manajemen Tirta Ambyar (formulir tersedia di loket, jam operasional terbatas)."

"Selamat pagi," sapa Pak Tejo, matanya menyipit curiga pada tas Jarwo. "Mau berenang?"

"Secara teknis, ya," jawab Jarwo, sibuk memasang HUD di kacamata renangnya. "Tapi lebih tepatnya, saya sedang melakukan studi empiris tentang dinamika fluida dan interaksi biomekanik dalam lingkungan akuatik dengan parameter visual yang sub-optimal."

Pak Tejo mengerjap. "Jadi... mau berenang?"

"Bisa dibilang begitu," kata Jarwo, menyalakan HUD-nya. Serangkaian angka dan grafik hijau transparan muncul di lensanya. "Ngomong-ngomong, Pak, resolusi air di sini berapa ya? Tampaknya ada *aliasing* yang cukup parah di sekitar tangga. Dan *shader* klorinnya agak terlalu jenuh, membuat *refraction index*-nya sulit dihitung."

Pak Tejo memiringkan kepalanya. "Resolusi? Maksudnya kedalamannya? Di ujung sana 2 meter, di sini 1 meter. Cukup dalam untuk tenggelam kalau tidak hati-hati. Itu resolusi yang penting." Ia menunjuk ke arah sebuah bebek karet kuning cerah yang terapung sendirian di sudut kolam, milik seorang anak yang baru saja ditarik ibunya karena mencoba minum air kolam. "Dan itu bebek. Bukan *shader*."

"Bebek," gumam Jarwo, HUD-nya mencoba menganalisis bentuk geometris bebek itu. "Objek non-esensial dengan *polygon count* rendah. Mengganggu pemandangan."

"Itu milik Doni," kata Pak Tejo tegas. "Dan jangan macam-macam dengan bebek Doni. Aturan 42c."

## Debugging Gaya Kupu-Kupu

Jarwo akhirnya masuk ke dalam air, yang terasa dingin dan... basah. Sangat tidak efisien. HUD-nya langsung menampilkan data: suhu air, perkiraan viskositas, tingkat pH (berdasarkan warna kehijauan yang meragukan), dan lintasan prediktif dari seorang anak yang sedang belajar gaya batu.

Dia mencoba melakukan gaya bebas. Lengannya bergerak kaku.
"Error: Inverse kinematics calculation failed. Joint rotation exceeds tolerance," bisik suara sintetis dari *earpiece* kecil yang terhubung ke sistemnya.
Jarwo berhenti. Mengapung. Menatap lengannya dengan frustrasi. "Kenapa *latency*-nya tinggi sekali?" keluhnya pada diri sendiri. "Perintah dari otak ke aktuator lengan ini butuh beberapa milidetik! Tidak bisa diterima!"

Dari tepi kolam, Pak Tejo mengamatinya dengan saksama, peluit tergenggam erat di tangannya. Setiap kali Jarwo berhenti atau bergerak aneh, peluit itu berbunyi nyaring.
*Priiit!* "Dilarang berhenti mendadak di jalur cepat!" (Padahal hanya ada Jarwo dan bebek Doni di jalur itu).
*Priiit!* "Dilarang menggerakkan kepala dengan sudut lebih dari 45 derajat saat mengapung! Itu mencurigakan!"
*Priiit!* "Dilarang bergumam tentang *shader* atau *latency*! Itu membingungkan perenang lain!" (Padahal perenang lain jauh di ujung kolam dan mungkin lebih bingung oleh peluit Pak Tejo).

Narator cerita ini, yang kebetulan sedang berlibur dari tugasnya menceritakan kisah kepahlawanan antarplanet dan terjebak di Kolam Renang Tirta Ambyar karena salah belok di persimpangan dimensi, merasa sedikit kasihan pada Jarwo. Atau mungkin pada Pak Tejo. Sulit memutuskan siapa yang lebih menyedihkan dalam komedi kesalahan ini. Yang jelas, bebek karet Doni tampak menikmati perhatian itu, terapung dengan tenang seolah menyimpan rahasia alam semesta. Atau mungkin hanya rahasia mengapa air kolam rasanya agak aneh hari ini.

Jarwo mencoba gaya kupu-kupu. Ini adalah bencana komputasi. HUD-nya dipenuhi peringatan *buffer overflow* dan *collision warnings* saat tangannya hampir menabrak permukaan air dengan cara yang tidak terduga. "Ini bukan fisika Newton!" serunya frustrasi. "Ini seperti *physics engine* yang ditulis oleh programmer magang yang mabuk kopi!"

## Anomali Rendering Tirta Ambyar

Tiba-tiba, sesuatu yang aneh mulai terjadi. Air di sekitar Jarwo tampak... berkedip. Bukan kilauan normal dari pantulan cahaya matahari pada riak air, tapi lebih seperti *glitch* grafis. Selama sepersekian detik, permukaan air tampak terbuat dari kotak-kotak biru kecil yang tidak pas, sebelum kembali normal. Kemudian, ombak kecil yang dibuat oleh gerakan Jarwo tampak membeku sesaat di udara, seperti *frame* yang hilang dalam animasi.

"Astaga!" pekik Jarwo, matanya melebar di balik kacamata renang ber-HUD. "Algoritma optimasi saya! Pasti bocor ke matriks realitas kolam ini! Saya telah merusak *rendering pipeline* lokal!"

Pak Tejo, yang juga melihat kedipan aneh itu, langsung menuding Jarwo. "Nah! Itu pasti gara-gara alat elektronikmu! Kau membawa gelombang komputasi liar ke dalam air suci Tirta Ambyar!"

"Ini bukan gelombang komputasi liar!" bantah Jarwo panik. "Ini... ini *artifacting*! Mungkin *driver* fisika kolam ini perlu di-update! Pak! Di mana tombol *reset*-nya?!"

"Tombol *reset* apa?" tanya Pak Tejo bingung. "Yang ada hanya tombol pompa dan tombol lampu bawah air, dan keduanya sering rusak!"

Air kolam sekarang benar-benar bertingkah aneh. Warnanya berubah dari biru kehijauan menjadi magenta terang, lalu kembali biru, tapi dengan pola kotak-kotak seperti papan catur. Beberapa perenang lain mulai berteriak, bukan karena panik, tapi lebih karena pusing melihat efek visual yang membingungkan itu. Seorang ibu bahkan mengeluh bahwa air kolam membuat anaknya terlihat seperti karakter game 8-bit.

Jarwo mencoba 'me-reboot' sistem dengan cara yang paling logis menurutnya: berteriak perintah kode ke dalam air. "sudo rm -rf /kolam/glitch! systemctl restart water_physics.service! Flush DNS cache!" teriaknya, sambil memercikkan air dengan putus asa. Tentu saja, tidak ada yang terjadi, kecuali Pak Tejo meniup peluitnya lebih keras.

## Bebek Karet Penyelamat (Atau Bukan)

Di tengah kekacauan visual dan auditori itu, pandangan Jarwo tertuju pada satu-satunya objek yang tampak stabil dan tidak terpengaruh oleh anomali: bebek karet kuning Doni. Bebek itu terapung dengan tenang di tengah pusaran warna psikedelik, paruhnya yang oranye seolah tersenyum mengejek.

"Tentu saja!" seru Jarwo, sebuah ide gila (bahkan menurut standarnya) terbentuk di benaknya. "Itu bukan bebek biasa! Itu pasti... *debug tool*! Sebuah artefak fisik yang ditinggalkan oleh *developer* untuk mengatasi *glitch* semacam ini!"

Dengan semangat baru, dia berenang secepat yang *latency*-nya izinkan menuju bebek itu. Pak Tejo berteriak, "Jangan sentuh bebek Doni! Aturan 42c!"

Jarwo mengabaikannya. Dia meraih bebek itu. Paruhnya terasa kenyal. Dia memeriksanya dengan cermat. "Pasti ada urutan penekanan tertentu," gumamnya. "Mungkin kode Konami? Atas, Atas, Bawah, Bawah, Kiri, Kanan, Kiri, Kanan, B, A, Start?" Dia mulai menekan-nekan paruh bebek dengan jari-jarinya yang keriput.

Saat itulah Pak Tejo, yang akhirnya memutuskan untuk turun tangan secara fisik daripada hanya mengandalkan otoritas peluitnya, melompat ke dalam air (dengan gaya yang sangat tidak anggun). Dia merebut bebek itu dari Jarwo. Saat dia mengangkat bebek itu tinggi-tinggi, sesuatu yang kecil dan berlumpur jatuh dari lubang di bagian bawah bebek. Benda itu adalah gumpalan daun, rambut, dan sesuatu yang tampak mencurigakan seperti permen karet bekas.

Pak Tejo menatap gumpalan itu, lalu ke arah saringan filter utama di sisi kolam yang sekarang mengeluarkan suara tersedak. Dia mengambil gumpalan itu dan melemparkannya keluar kolam. Seketika, suara pompa air kembali normal. Kedipan dan perubahan warna aneh di air kolam perlahan mereda, kembali ke warna biru kehijauan yang biasa (dan meragukan).

Ternyata, bebek Doni yang malang itu, dalam perjalanannya mengelilingi kolam, entah bagaimana berhasil menyumbat sebagian besar lubang masuk filter utama. Pompa yang bekerja keras dengan aliran tersumbat menciptakan tekanan balik dan kavitasi yang tidak normal, menyebabkan gelembung-gelembung mikro dan aliran turbulen aneh yang, bagi mata Jarwo yang terlatih secara digital (dan mungkin sedikit terganggu), tampak seperti *glitch* grafis.

## Epilog Poligonal

Jarwo Pringgodigdo berdiri menggigil di tepi kolam, hanya berbalut celana renang dan rasa malu (yang tidak terdeteksi oleh HUD-nya). Pak Tejo berdiri di depannya, memegang bebek Doni seolah itu adalah piala kemenangan.

"Anda," kata Pak Tejo dengan nada datar namun tegas, "dilarang masuk ke Kolam Renang Tirta Ambyar sampai Anda bisa berjanji untuk berenang seperti manusia normal, bukan seperti kalkulator basah yang sedang mengalami krisis paruh baya."

Jarwo hanya bisa mengangguk pelan. Dia mengumpulkan peralatannya yang basah kuyup. Saat berjalan keluar, dia bergumam, "Dunia nyata ini benar-benar platform yang payah. Dokumentasinya tidak jelas, API-nya tidak konsisten, dan *bug fixing*-nya melibatkan bebek karet. Konyol."

Konon, bebek Doni tidak pernah dikembalikan kepada pemiliknya. Pak Tejo Sutarman menyimpannya di kantor kecilnya, di atas tumpukan formulir izin 37b, sebagai pengingat permanen akan hari ketika Kolam Renang Tirta Ambyar hampir mengalami 'kerusakan render' gara-gara seorang programmer grafis yang terlalu bersemangat dan penyumbatan saluran air yang sangat biasa. Narator cerita ini? Dia berhasil menemukan jalan kembali ke dimensinya, bersumpah tidak akan pernah lagi salah belok di dekat fasilitas rekreasi air bumi. Terlalu banyak variabel yang tidak bisa diprediksi.

---
**Illustration:** "A humorous cartoon scene at a public swimming pool called 'Tirta Ambyar'. A nerdy man (Jarwo) wearing high-tech swimming goggles with a glowing green HUD is arguing frantically with a stern-looking, uniformed pool guard (Pak Tejo) at the edge of the pool. The pool water behind them looks glitchy and pixelated, shifting between blue and magenta checkerboard patterns. A bright yellow rubber duck floats nearby, looking innocent amidst the chaos. Other swimmers in the background look confused and dizzy."