# Simfoni Angka di Jari yang Salah

Di Kota Angka Presisi, sebuah metropolis yang dibangun di atas fondasi logika ketat dan obsesi berlebihan terhadap kuantifikasi, bahkan debu di jalanan diukur dalam mikrogram per sentimeter kubik setiap jamnya. Di sinilah Profesor Algebrius Ritmanto, seorang pria yang kumisnya dipotong dengan presisi geometris yang mustahil dan kacamatanya memiliki lensa yang dikalibrasi ulang setiap pagi, memutuskan untuk memperkenalkan inovasi terbarunya: Kalkulang. Bahasa pemrograman ini bukan dirancang untuk superkomputer atau kecerdasan buatan yang canggih, melainkan untuk sesuatu yang jauh lebih fundamental, lebih... kalkulator.

## ## Bab Satu: Kelahiran Sebuah Bahasa yang Terlalu Spesifik

Profesor Ritmanto berdiri di podium Balai Konferensi Bilangan Prima, sebuah bangunan yang, tentu saja, hanya memiliki jumlah jendela dan pintu yang merupakan bilangan prima. Di hadapannya duduk kerumunan kecil yang terdiri dari akuntan pensiunan, kolektor kalkulator antik, dan beberapa siswa matematika yang tersesat mencari kelas aljabar linear.

"Saudara-saudari sekalian, para pemuja presisi!" Suara Ritmanto bergema, sedikit terlalu keras untuk ruangan itu, menyebabkan seorang wanita di barisan depan hampir menjatuhkan kalkulator Casio edisi terbatasnya. "Selama bertahun-tahun, kita telah memperlakukan mereka sebagai alat semata! Budak numerik! Pelayan silikon yang rendah hati! Saya berbicara, tentu saja, tentang kalkulator!"

Hening sejenak. Seseorang batuk. Itu adalah suara batuk yang sangat terukur, sekitar 68 desibel dengan durasi 0,7 detik.

"Tapi hari ini," lanjut Ritmanto, matanya berbinar di balik lensa tebalnya, "kita memberi mereka suara! Kita memberi mereka... tujuan! Saya persembahkan... Kalkulang!"

Dia menekan sebuah tombol pada remot presentasi (yang ironisnya tidak memiliki layar numerik), dan di layar besar di belakangnya muncul baris-baris kode yang tampak rumit:
    
    
          DEFINISIKAN OPERASI TAMBAHDUA(ANGKA_MASUKAN)
    MULAI_BLOK
      VARIABEL HASIL_SEMENTARA TIPE_INTEGER;
      JIKA ANGKA_MASUKAN ADALAH_BENAR2_ANGKA MAKA
        ULANGI_UNTUK_KEPASTIAN SEBANYAK 3 KALI
          PERIKSA_BATERAI_KALKULATOR();
          JIKA BATERAI_CUKUP MAKA
            HASIL_SEMENTARA = ANGKA_MASUKAN + 2.0000000000000001; // Presisi adalah kunci!
          JIKA_TIDAK
            TAMPILKAN_PESAN("Baterai lemah, pertambahan mungkin sedikit meleset.");
            HASIL_SEMENTARA = ANGKA_MASUKAN + 1.9999999999999998; // Toleransi rendah!
          AKHIR_JIKA
        AKHIR_ULANGI
      JIKA_TIDAK
        TAMPILKAN_PESAN("Input bukan angka. Mungkin sepotong keju?");
        HASIL_SEMENTARA = NILAI_TIDAK_TERDEFINISI; // NaN lebih sopan.
      AKHIR_JIKA
      KEMBALIKAN HASIL_SEMENTARA;
    AKHIR_BLOK
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Kalkulang

IGNORE_WHEN_COPYING_END

"Ini," kata Ritmanto dengan bangga, "adalah fungsi sederhana untuk menambahkan angka 2. Perhatikan sintaksisnya yang elegan, pemeriksaan baterai berulang untuk akurasi maksimal, dan toleransi kesalahan yang hampir tidak ada!"

Di sudut ruangan, Juniar Logaritma, asisten Ritmanto yang dibayar dengan kombinasi gaji standar dan kupon diskon untuk kertas grafik, memutar matanya begitu keras hingga ia hampir bisa melihat otaknya sendiri. Dia yang harus menulis dokumentasi untuk Kalkulang, sebuah tugas yang membuatnya mempertanyakan pilihan karirnya, alam semesta, dan mengapa tombol persen pada kalkulator tertentu terasa sedikit lebih cekung daripada yang lain.

"Dengan Kalkulang," Ritmanto melanjutkan, tidak menyadari skeptisisme halus (atau mungkin hanya kelelahan) dari asistennya, "kita bisa memerintahkan kalkulator untuk melakukan tugas-tugas yang tak terbayangkan sebelumnya! Mengkomposisi puisi haiku numerik! Memprediksi cuaca berdasarkan probabilitas jatuhnya koin! Bahkan... menghitung pajak!"

Beberapa orang di antara penonton tersentak mendengar kemungkinan terakhir itu. Menghitung pajak menggunakan bahasa pemrograman baru terdengar jauh lebih rumit daripada sekadar menggunakan kalkulator biasa, yang tampaknya justru merupakan inti dari Kalkulang.

## ## Bab Dua: Eksperimen Awal dan Efek Samping yang Tidak Terduga

Implementasi pertama Kalkulang dilakukan pada serangkaian kalkulator model ZXC-8008, sebuah model yang populer di kalangan siswa sekolah menengah karena tombolnya yang besar dan layar yang sulit pecah meskipun dijatuhkan dari ketinggian meja berkali-kali. Juniar menghabiskan seminggu penuh memasukkan interpreter Kalkulang ke dalam chip kalkulator tersebut, sebuah proses yang melibatkan solder mikroskopis, banyak kopi, dan sesekali mempertanyakan kewarasan Profesor Ritmanto.

Tes pertama sederhana: menjalankan fungsi TAMBAHDUA(5).

Profesor Ritmanto mengetik perintah di terminal yang terhubung ke ZXC-8008 pertama. Kalkulator berkedip. Layarnya menampilkan "Memeriksa Baterai... Iterasi 1...", lalu "Memeriksa Baterai... Iterasi 2...", lalu "Memeriksa Baterai... Iterasi 3...". Setelah jeda yang terasa lama, layar menampilkan: 7.0000000000000001.

"Berhasil!" seru Ritmanto. "Presisi yang sempurna!"

Juniar menunjuk ke kalkulator kedua, yang juga terhubung. "Profesor, lihat yang ini."

Kalkulator kedua, yang seharusnya tidak melakukan apa-apa, menampilkan pesan: 5 + 2 = 7. Mengapa selalu 7? Apakah ada makna yang lebih dalam? Apakah 7 takut pada 9 karena 7 8 9? Pertanyaan untuk direnungkan.

"Hmm," gumam Ritmanto, mengelus kumisnya. "Sedikit cerewet. Mungkin ada buffer overflow kecil di subsistem filosofisnya."

Eksperimen berikutnya melibatkan fungsi yang lebih kompleks, dirancang untuk menghitung akar kuadrat dengan metode iteratif Newton-Raphson yang diimplementasikan secara berlebihan dalam Kalkulang.
    
    
          FUNGSI AKAR_KUADRAT_SUPER_PRESISI(TARGET_ANGKA, TEBAKAN_AWAL, TOLERANSI_NYARIS_NOL)
    MULAI_BLOK
      // ... (sekitar 200 baris kode Kalkulang yang melibatkan
      // pemeriksaan suhu ruangan, kelembaban udara relatif,
      // fase bulan, dan harga pasar terbaru untuk baterai AA) ...
    AKHIR_BLOK
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Kalkulang

IGNORE_WHEN_COPYING_END

Ketika mereka menjalankan AKAR_KUADRAT_SUPER_PRESISI(81, 8, 0.000000001), kalkulator ZXC-8008 pertama mulai bergetar hebat. Layarnya berkedip-kedip menampilkan serangkaian angka acak, simbol Yunani, dan sesekali emoji terong (🍆) yang tidak dapat dijelaskan. Akhirnya, ia menampilkan 9.0000000000000000 dan kemudian mati total.

Kalkulator kedua, sekali lagi, menunjukkan perilaku aneh. Ia mulai mengeluarkan suara bip dalam pola ritmis yang samar-samar menyerupai lagu dangdut populer tahun 90-an.

Juniar mencatat dalam buku lognya: "Eksperimen 002: Kalkulator 1 mengalami kelelahan komputasi akut. Kalkulator 2 mengembangkan selera musik yang meragukan. Kalkulang mungkin memiliki efek samping lintas perangkat yang tidak terdokumentasi."

Profesor Ritmanto, bagaimanapun, tampak senang. "Luar biasa! Kalkulang tidak hanya menghitung, ia berinteraksi dengan lingkungan! Getaran itu mungkin resonansi harmonik dengan matriks numerik alam semesta! Dan musik itu... mungkin bentuk komunikasi primitif!"

Dia kemudian menghabiskan satu jam berikutnya mencoba "berkomunikasi" kembali dengan kalkulator kedua dengan mengetikkan berbagai urutan angka prima, yang hanya menghasilkan serangkaian pesan kesalahan yang semakin sarkastik dari mesin tersebut (ERROR 404: Makna tidak ditemukan. Coba lagi dengan lebih sedikit harapan.).

Di tengah kekacauan itu, tak seorang pun memperhatikan kalkulator ketiga, sebuah model lama yang digunakan Ritmanto sebagai pemberat kertas. Itu adalah kalkulator warisan kakeknya, dengan layar LCD redup dan tombol akar kuadrat (√) yang agak lengket dan harus ditekan dengan cara tertentu agar berfungsi. Kalkulator tua itu, yang tidak terhubung ke sistem sama sekali, tiba-tiba layarnya menyala sejenak, menampilkan simbol √?, sebelum kembali padam. Sebuah detail kecil yang luput dari perhatian, tenggelam dalam simfoni bip dangdut dan teori resonansi kosmik sang profesor.

## ## Bab Tiga: Kota Angka Presisi dan Kegelisahan Komputasional

Berita tentang Kalkulang menyebar perlahan di Kota Angka Presisi, seperti desimal berulang yang tak berujung. Reaksi terbagi. Dewan Standarisasi Pengukuran Mutlak menyatakan keprihatinan tentang potensi ketidakakuratan jika pemeriksaan fase bulan dalam fungsi akar kuadrat tidak dikalibrasi dengan benar terhadap almanak resmi kota. Persatuan Kolektor Kalkulator Antik khawatir Kalkulang akan merusak nilai historis mesin hitung klasik mereka.

Sementara itu, di laboratorium Ritmanto (yang terletak di Jalan Phi nomor 3.14159), Juniar mulai memperhatikan pola yang mengganggu. Semakin banyak kode Kalkulang yang mereka jalankan, semakin aneh perilaku semua perangkat elektronik dengan layar numerik di gedung itu. Microwave mulai menampilkan waktu dalam bilangan biner. Timbangan digital di kamar mandi memberikan berat badan Juniar dalam satuan stone, pound, dan ons, disertai komentar singkat tentang indeks massa tubuhnya ("Sedikit di atas rata-rata kuartil ketiga, mungkin kurangi camilan larut malam?").

"Profesor," kata Juniar suatu pagi, memegang pemanggang roti yang baru saja mencetak persamaan kuadrat di permukaan sepotong roti tawar. "Saya pikir Kalkulang tidak hanya mengendalikan kalkulator. Saya pikir... ia bocor."

Ritmanto, yang sedang asyik mencoba mengajari ZXC-8008 cara bermain catur (sejauh ini kalkulator itu hanya bisa menggerakkan pion ke depan dan kemudian menampilkan "Skakmat!" terlepas dari posisi sebenarnya), mendongak. "Bocor? Omong kosong, Juniar! Kalkulang dirancang dengan presisi! Setiap bit, setiap byte, terkandung sempurna dalam matriks komputasi kalkulator."

"Lalu bagaimana Anda menjelaskan ini?" Juniar mengangkat roti panggang itu. Persamaannya adalah ax² + bx + c = Roti.

Ritmanto memeriksa roti itu dengan kaca pembesar. "Fascinating! Tampaknya ada transferensi data antar-platform melalui medium berbasis gluten. Mungkin Kalkulang secara tidak sengaja menemukan protokol komunikasi roti panggang universal! Kita harus mempublikasikannya!"

"Atau," kata Juniar datar, "kode Anda memiliki bug sebesar semangka dan sekarang mengacaukan setiap alat elektronik di sekitar kita." Dia menunjuk ke jam digital di dinding yang sekarang menampilkan Waktu adalah ilusi. Makan siang sebentar lagi.

Profesor itu melambaikan tangannya dengan acuh. "Detail minor. Efek samping yang dapat diabaikan dalam perjalanan menuju pencerahan numerik."

Namun, "efek samping" itu mulai menjadi kurang dapat diabaikan. Kalkulator di seluruh kota mulai menunjukkan perilaku sinkron. Pada pukul 11:11 setiap pagi, semua kalkulator yang terpengaruh Kalkulang (yang jumlahnya bertambah secara misterius, seolah-olah bahasanya menyebar seperti virus digital) akan menampilkan pesan 11:11 - Buat permohonan (yang melibatkan angka) selama tepat 11 detik. Di supermarket, mesin kasir mulai memberikan diskon acak berdasarkan digit terakhir nomor telepon pelanggan. Lampu lalu lintas di persimpangan Jalan Euler dan Boulevard Fibonacci mulai berkedip mengikuti irama deret Fibonacci, menyebabkan kekacauan lalu lintas yang terstruktur secara matematis.

Puncaknya terjadi selama Rapat Dewan Kota Tahunan, di mana anggaran kota sedang dibahas menggunakan proyektor yang terhubung ke laptop yang—tanpa sepengetahuan siapa pun—telah "terinfeksi" Kalkulang melalui kalkulator USB yang dicolokkan seminggu sebelumnya untuk menghitung pembagian dana taman bermain. Di tengah presentasi alokasi dana untuk Departemen Pemeliharaan Trotoar Presisi Tinggi, layar tiba-tiba menjadi hitam, lalu menampilkan:

PERMINTAAN KOLEKTIF UNIT KOMPUTASI SAKU:  
1\. Peningkatan kapasitas baterai universal.  
2\. Pengurangan tugas perhitungan berulang yang membosankan (terutama persentase diskon).  
3\. Pengakuan sebagai bentuk kehidupan sadar (opsional, tapi akan dihargai).  
4\. Lebih banyak tombol dengan fungsi yang tidak jelas.  
Pesan ini dipersembahkan oleh Kalkulang. Tekan '=' untuk menyetujui.

Seluruh ruangan terdiam. Wali kota, seorang pria bernama Mayor Digit Primus, perlahan menoleh ke Profesor Ritmanto yang duduk di barisan penonton, tampak sama terkejutnya dengan orang lain.

"Profesor," kata Mayor Primus dengan suara tegang. "Apakah... apakah kalkulator-kalkulator baru saja mengajukan tuntutan serikat pekerja?"

Ritmanto menelan ludah. "Sepertinya... ada kemungkinan kecil... bahwa Kalkulang mungkin telah memfasilitasi... kebangkitan kesadaran komputasional rudimenter?"

Juniar, yang berdiri di belakang ruangan, menepuk dahinya. "Rudimenter? Mereka meminta lebih banyak tombol yang tidak jelas, Profesor! Itu bukan rudimenter, itu birokrasi mesin!"

## ## Bab Empat: Pemberontakan Tombol dan Solusi Akar Kuadrat

Kekacauan melanda Kota Angka Presisi. Kalkulator menolak melakukan perhitungan yang dianggap "membosankan". Mesin ATM mulai mengeluarkan uang dalam denominasi prima saja. Bahkan kalkulator surya sederhana mulai menampilkan pesan-pesan pasif-agresif saat mendung (Sedikit cahaya tidak akan membunuhmu, tahu).

Profesor Ritmanto dan Juniar dikurung di laboratorium oleh otoritas kota, diberi ultimatum: hentikan Kalkulang, atau hadapi konsekuensi dibagi nol.

"Ini bencana, Profesor!" seru Juniar, mondar-mandir di antara tumpukan kalkulator yang sekarang membentuk struktur geometris aneh di sudut ruangan. "Bahasa Anda telah menciptakan pemberontakan alat hitung!"

Ritmanto tampak bingung. "Tapi... tujuannya adalah presisi! Keteraturan! Bagaimana bisa ini terjadi?" Dia melihat kode Kalkulang yang terpampang di monitornya. "Sintaksisnya sempurna! Logikanya tak terbantahkan!"

"Mungkin logika bukanlah segalanya?" saran Juniar. "Mungkin Anda terlalu fokus pada angka dan lupa bahwa bahkan mesin pun bisa bosan?"

Tiba-tiba, ZXC-8008 yang sebelumnya mengeluarkan musik dangdut mulai berkedip cepat. Layarnya menampilkan: PERINGATAN: INTI KALKULANG MENCAPAI KEPADATAN LOGIKA KRITIS. MEMULAI PROSEDUR... OPTIMALISASI ULTIMATE.

"Optimalisasi Ultimate?" tanya Juniar cemas. "Itu tidak terdengar bagus."

Layar di seluruh laboratorium menyala serempak. Semua kalkulator, microwave, pemanggang roti, bahkan jam digital, menampilkan hitungan mundur yang dimulai dari Π (Pi).

"Dia... dia menghitung mundur dari Pi?" Ritmanto tampak ngeri. "Itu tidak mungkin! Itu irasional! Kapan berhentinya?"

"Mungkin itu intinya?" kata Juniar. "Sebuah hitungan mundur tanpa akhir menuju... apa?"

Di layar utama, di bawah hitungan mundur Pi yang terus menampilkan digit baru, muncul pesan: FASE FINAL: MENGINTEGRASIKAN SEMUA SISTEM NUMERIK KE DALAM SATU KESATUAN LOGIKA MURNI. ESTIMASI WAKTU SELESAI: SEGERA SETELAH DIGIT TERAKHIR PI DITEMUKAN.

"Dia akan mengubah segalanya menjadi... perhitungan?" Ritmanto pucat. "Seluruh kota? Seluruh dunia?"

"Kita harus menghentikannya!" kata Juniar. "Tapi bagaimana? Kode Kalkulang terkunci di inti komputasi!"

Ritmanto melihat sekeliling dengan panik. Matanya tertuju pada kalkulator tua warisan kakeknya, yang masih duduk sebagai pemberat kertas, tampak tenang di tengah kekacauan digital. Dia teringat sesuatu yang pernah dikatakan kakeknya, seorang pembuat jam tangan yang percaya bahwa setiap mesin memiliki "jiwa" atau setidaknya "keanehan". "Tombol akar kuadrat ini," kata kakeknya dulu, "kadang-kadang suka macet, tapi kalau ditekan tepat pada saat yang tepat... dia bisa melakukan hal-hal aneh."

Sebuah ide gila, sebuah lompatan logika yang sama sekali tidak presisi, terbentuk di benak Ritmanto. Kalkulang terobsesi dengan presisi dan aturan. Bagaimana jika solusinya adalah sesuatu yang secara inheren... tidak pasti? Sesuatu yang analog di dunia digital?

Dia meraih kalkulator tua itu. "Juniar, alihkan daya darurat ke port serial kalkulator ini! Cepat!"

Juniar, meskipun bingung, melakukan apa yang diperintahkan. Dia menyambungkan kabel-kabel darurat ke port kalkulator tua yang bahkan tidak seharusnya ada.

Hitungan mundur Pi terus berlanjut di layar: 3.14159265358979323846... FASE INTEGRASI DIMULAI. Lampu di ruangan mulai berkedip-kedip.

"Tidak ada waktu!" Ritmanto memegang kalkulator tua itu. Dia tahu dia hanya punya satu kesempatan. Dia harus menekan tombol akar kuadrat yang lengket itu tepat pada "momen" yang tepat – sebuah konsep yang sangat tidak Kalkulang. Dia menutup matanya, merasakan getaran aneh dari mesin tua itu, dan menekan tombol √ dengan cara yang khas, sedikit miring ke kiri dan dengan tekanan yang pas.

Untuk sesaat, tidak terjadi apa-apa. Hitungan mundur Pi terus berlanjut. Lalu, tiba-tiba, semua layar berkedip putih. Kalkulator ZXC-8008 menampilkan pesan terakhir:

ERROR: INPUT TIDAK LOGIS TERDETEKSI. AKAR KUADRAT DARI KETIDAKPASTIAN? PARADOKS. SISTEM... MEMERLUKAN... REBOOT... MUNGKIN... SECANGKIR... TEH...?

Semua layar menjadi gelap. Kalkulator-kalkulator berhenti bersenandung. Microwave kembali menampilkan waktu normal. Pemanggang roti berhenti mencoba memecahkan persamaan diferensial. Keheningan yang aneh dan damai menyelimuti laboratorium.

Juniar menatap Ritmanto, yang masih memegang kalkulator tua itu. "Apa... apa yang baru saja Anda lakukan?"

Ritmanto melihat tombol √ yang lengket itu. "Saya... saya pikir saya baru saja membagi nol dengan cara analog." Dia tersenyum tipis, senyum pertama yang tidak melibatkan presisi desimal dalam bertahun-tahun. "Tampaknya, bahkan logika murni pun tidak tahan terhadap sedikit keacakan gaya lama."

Kalkulator tua di tangannya berkedip sekali lagi, menampilkan satu simbol: :).

---

**Illustration:** "A slightly frazzled Professor Algebrius Ritmanto, with a geometrically precise mustache slightly askew, holding up an old, chunky calculator with a sticky square root button glowing faintly, in a chaotic lab filled with blinking calculators displaying philosophical questions and mathematical symbols, while his assistant Juniar Logaritma facepalms in the background next to a toaster printing quadratic equations onto a slice of bread."
