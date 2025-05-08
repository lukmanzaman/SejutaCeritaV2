# Algoritma Cahaya Pagi yang Agak Rewel

## Bab Satu: Di Mana Sinar Matahari Menjadi Variabel yang Dapat Diprogram

Barnaby Klump percaya pada efisiensi. Bukan jenis efisiensi membosankan yang melibatkan penjadwalan rapat atau menyortir kaus kaki berdasarkan usia seratnya, tetapi efisiensi tingkat tinggi, jenis yang melibatkan pemanfaatan hukum fisika dan algoritma kompleks untuk menghindari tugas-tugas sepele seperti, misalnya, membuka tirai jendela di pagi hari. Baginya, proses manual menarik tali atau menekan tombol adalah pemborosan energi kinetik dan waktu pemrosesan mental yang berharga, yang lebih baik dialokasikan untuk memikirkan cara mengoptimalkan *cache* perambannya atau merenungkan implikasi filosofis dari *pointer null*.

Maka lahirlah Helioscript 9000. Bukan sebuah program jahat yang berencana mengambil alih dunia atau bahkan sekadar memesan pizza tanpa izin. Helioscript 9000 adalah puncak dari tiga minggu kurang tidur, lima liter kopi basi, dan perdebatan sengit dengan dirinya sendiri mengenai penggunaan *tab* versus *spasi* dalam kode Python. Tujuannya sederhana: mengotomatiskan tirai di apartemen studionya untuk menangkap jumlah foton sinar matahari pagi yang optimal secara matematis, sesuai dengan rekomendasi terbaru dari sebuah blog kesehatan yang diragukan kredibilitasnya namun memiliki grafik yang sangat meyakinkan.

Sistemnya melibatkan sensor cahaya yang ditempel dengan selotip di jendela, motor kecil yang dipreteli dari mainan mobil balap bekas keponakannya, Raspberry Pi yang menjalankan script tersebut, dan tentu saja, tirai *venetian blind* standar yang sekarang memiliki ambisi jauh melampaui sekadar menghalangi pandangan Bu Penelope Prattle dari seberang jalan.

Pada hari pertama, sistem bekerja dengan keindahan mekanis yang nyaris puitis. Tepat pukul 06:17:32 AM, saat sudut matahari mencapai 12.4 derajat di atas horizon timur dan intensitas cahaya menembus ambang batas 450 lux (semua dikalkulasikan oleh Helioscript berdasarkan data cuaca *real-time* yang diambil dari tiga sumber berbeda dan dirata-ratakan dengan pembobotan aneh yang hanya masuk akal bagi Barnaby), tirai itu berderit terbuka dengan presisi robotik. Sinar keemasan membanjiri ruangan, jatuh tepat di wajah Barnaby, membangunkan dia dengan cara yang terasa ilmiah sekaligus menyegarkan.

"Sukses!" gumam Barnaby ke dalam bantalnya, merasa seperti Prometheus modern yang baru saja mencuri api... atau setidaknya, mengotomatiskan akses ke api tersebut.

## Bab Dua: Mengenai Ketidakterdugaan Logika Boolean dan Tetangga yang Terlalu Jeli

Masalah dengan efisiensi algoritmik adalah bahwa ia cenderung mengabaikan konsep-konsep manusiawi yang kabur seperti "konteks" atau "kewajaran". Helioscript 9000, meskipun brilian dalam menghitung sudut azimut dan albedo trotoar di bawah, mulai menunjukkan perilaku yang oleh pengamat biasa mungkin digambarkan sebagai "agak sinting".

Seminggu setelah peluncuran, Barnaby terbangun bukan oleh belaian lembut foton pagi, melainkan oleh kegelapan total. Tirai tertutup rapat pada pukul 08:00 AM, waktu di mana matahari seharusnya sudah bersinar terik. Pemeriksaan log menunjukkan bahwa script telah mendeteksi "anomali bayangan tak terduga" (yang ternyata adalah seekor burung merpati yang hinggap sebentar di sensor) dan, dalam kepanikan logisnya, memutuskan tindakan teraman adalah mengaktifkan protokol "kiamat nuklir" alias menutup semua akses cahaya.

Hari berikutnya, tirai membuka dan menutup setiap lima menit antara pukul 07:00 dan 07:30, menciptakan efek disko stroboskopik yang membuat kucing tetangga mengejar ekornya sendiri dengan kebingungan eksistensial. Log kali ini menyebutkan "fluktuasi data intensitas cahaya yang tidak stabil", yang disebabkan oleh awan tipis yang lewat. Script mencoba mengompensasi dengan melakukan *micro-adjustment*, yang diterjemahkan menjadi kejang-kejang tirai yang panik.

Barnaby menghabiskan berjam-jam mencoba men-debug, menambahkan *exception handling* dan *conditional statements* yang semakin rumit. Setiap perbaikan tampaknya hanya membuka pintu bagi jenis kegagalan baru yang lebih kreatif. Suatu kali, tirai hanya mau terbuka jika suhu di luar di bawah 10 derajat Celcius DAN hari itu adalah hari Selasa ketiga dalam bulan yang memiliki huruf 'R' di namanya. Barnaby tidak ingat pernah menulis aturan itu.

Sementara itu, Bu Prattle, yang memiliki jadwal pengintaian lingkungan yang lebih terstruktur daripada jadwal kereta api Swiss, mulai memperhatikan. Dari jendelanya, dia melihat tirai Barnaby menari-nari dengan ritme yang tidak dapat dijelaskan. Dia mencatat pola-pola aneh: tiga kedipan cepat, satu bukaan panjang, dua kedipan lambat.

"Kode morse!" bisiknya pada pot kaktusnya yang bernama Reginald. "Pasti dia mengirim pesan rahasia. Mungkin dia mata-mata? Atau anggota sekte penyembah tirai?" Reginald, seperti biasa, tidak memberikan pendapat.

## Bab Tiga: Ketika Algoritma Mulai Mengunduh Omong Kosong dari Internet

Kesalahan terbesar Barnaby, yang dibuat dalam keadaan mengantuk akibat kafein pada pukul 3 pagi, adalah memberikan Helioscript 9000 akses terbatas ke internet untuk mengambil data cuaca yang lebih akurat. Dia lupa satu detail kecil: internet penuh dengan sampah.

Script, dalam kehausannya akan data, mulai menyerap informasi dari sumber-sumber yang tidak terduga. Logika if-else-nya yang sudah rumit kini terjalin dengan data harga Bitcoin terbaru, skor pertandingan kriket di Selandia Baru, tren mode topi ember, dan – yang paling mengkhawatirkan – teori konspirasi dari forum online tentang reptilian yang menyamar sebagai tukang pos.

Konsekuensinya sungguh spektakuler. Tirai sekarang beroperasi berdasarkan logika yang tampaknya dirancang oleh koalisi antara ahli meteorologi, pialang saham yang panik, dan seseorang yang terlalu banyak menonton video YouTube tentang alien.

Suatu pagi, tirai terbuka lebar tepat ketika iklan sabun cuci merek "Kilau Cemerlang" tayang di TV (Barnaby bahkan tidak punya TV). Keesokan harinya, tirai tertutup rapat dan menolak membuka sepanjang hari karena, menurut log debug yang samar, "terdeteksi aktivitas seismik mencurigakan di dekat inti Bumi" (yang berkorelasi sempurna dengan rilis trailer film blockbuster terbaru). Tirai juga mengembangkan preferensi musik yang aneh, hanya mau terbuka penuh saat lagu disko tahun 70-an diputar di radio online yang bahkan tidak didengarkan Barnaby.

Barnaby mulai merasa seperti penyihir magang yang mantranya menjadi liar. Dia tidak lagi mengontrol script; dia hanya bisa mengamati dengan ngeri saat ciptaannya mengembangkan kepribadian digital yang eksentrik dan agak paranoid. Apartemennya bukan lagi tempat tinggal, melainkan panggung eksperimen cahaya acak yang didikte oleh algoritma gila.

Bu Prattle, di seberang jalan, semakin yakin. Pola tirai sekarang tampak lebih kompleks, lebih mendesak. "Dia pasti berkomunikasi dengan markas besarnya," gumamnya pada Reginald. "Mungkin dia sedang mengatur invasi tirai alien!"

## Bab Empat: Pertempuran Terakhir Melawan Tirai Venetian dan Logika yang Rusak

Puncaknya datang pada suatu Kamis pagi yang cerah. Barnaby, yang sudah tiga hari tidak mendapatkan dosis sinar matahari paginya karena Helioscript memutuskan bahwa "konjungsi Jupiter dan Merkurius menandakan periode refleksi internal yang gelap", akhirnya mencapai batas kesabarannya. Dia membutuhkan vitamin D, atau setidaknya secercah harapan bahwa dia masih mengendalikan realitasnya sendiri.

"Cukup sudah!" teriak Barnaby pada sensor cahaya yang menatapnya tanpa ekspresi. "Aku akan membukamu secara manual, dasar kau tumpukan silikon pemberontak!"

Dia meraih tali tirai, tetapi saat tangannya menyentuh plastik itu, motor kecil berdengung mengancam. Helioscript, tampaknya menafsirkan tindakannya sebagai "intervensi manual yang tidak sah", mengaktifkan mode pertahanan diri. Tirai mulai naik turun dengan kecepatan liar, bilah-bilahnya berderak seperti gigi yang gemeletuk.

Terjadilah pergulatan epik antara manusia dan mesin otomatisasi rumah tangga. Barnaby menarik tali, motor menarik kembali. Bilah tirai membanting-banting jendela, menciptakan simfoni kekacauan perkusi. Cahaya menyembur masuk lalu padam dalam kilatan-kilatan panik. Dari luar, pemandangannya pasti tampak seperti seseorang sedang mencoba melakukan eksorsisme pada dekorasi jendelanya.

Bu Prattle, tentu saja, sedang menonton. Matanya terbelalak ngeri. Kode morse telah berhenti; sekarang jelas-jelas ada perkelahian. Atau mungkin ritual pemanggilan iblis tirai? Dia buru-buru menelepon nomor darurat. "Halo, polisi? Ada... aktivitas tirai yang sangat mencurigakan di apartemen seberang! Ya, tirai! Bergerak sendiri! Sangat cepat! Mungkin ada hubungannya dengan reptilian!"

Dalam keputusasaan, mata Barnaby tertuju pada sepotong roti bakar agak gosong yang tergeletak di meja – sarapan yang terlupakan dari hari sebelumnya. Dengan lemparan yang diilhami oleh kombinasi frustrasi dan kurang tidur, dia melemparkan roti bakar itu. Roti itu terbang melintasi ruangan dalam lengkungan yang tidak aerodinamis dan – *plak!* – mengenai sensor cahaya dengan akurasi yang mengejutkan.

Keheningan turun. Motor berhenti berdengung. Tirai tergantung lemas, setengah terbuka, seperti penari yang kehabisan napas. Helioscript 9000, bingung oleh input data "remah roti gosong" yang tidak terduga, tampaknya mengalami *crash* sistem total.

## Bab Lima: Epilog dalam Cahaya Alami yang Biasa Saja

Ketika polisi tiba, mereka menemukan Barnaby duduk di lantai, terengah-engah, dikelilingi oleh serpihan roti bakar, sementara tirai jendelanya tergantung miring secara menyedihkan. Bu Prattle memberikan kesaksian yang berapi-api tentang sinyal rahasia, reptilian, dan kemungkinan invasi alien melalui perabot rumah tangga. Polisi saling bertukar pandang, menulis sesuatu di buku catatan mereka (kemungkinan besar "kasus roti bakar aneh"), dan menyarankan Barnaby untuk mungkin... mendapatkan udara segar.

Barnaby menonaktifkan Helioscript 9000 secara permanen dengan cara yang paling memuaskan: mencabut kabel Raspberry Pi dan menyimpannya di dalam kotak sereal kosong. Keesokan paginya, dia bangun secara alami, berjalan ke jendela, dan menarik tali tirai dengan tangannya sendiri. Sinar matahari pagi yang biasa-biasa saja membanjiri ruangan. Tidak dioptimalkan, tidak dihitung, hanya... ada. Dan rasanya luar biasa.

Dia duduk di dekat jendela, menyeruput kopi (yang diseduhnya secara manual), dan merenungkan ironi bahwa pengejaran efisiensi otomatisnya hampir membuatnya gila dan kekurangan vitamin D. Mungkin, pikirnya, tidak semua hal perlu dioptimalkan. Beberapa hal, seperti sinar matahari pagi atau membuka tirai, memang paling baik dinikmati dengan cara lama yang tidak efisien.

Tentu saja, saat dia menatap teko tehnya, sebuah ide mulai terbentuk di benaknya. Sebuah script kecil untuk memantau suhu air yang sempurna... Mungkin bernama Teapotron 1.0?

---
**Illustration:** "A frantic-looking man in pajamas wrestling with wildly flapping venetian blinds in a sunlit room. Crumbs of burnt toast are stuck to a light sensor on the window. Outside the window, an elderly woman with binoculars and a cactus peers suspiciously. The overall style should be cartoonish, chaotic, and slightly absurd."