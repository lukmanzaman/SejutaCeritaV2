# Ritme Algoritma Pengantar Mimpi Buruk

## Ketika Kode Mulai Bernyanyi Fals

Budi Prakoso percaya pada logika. Dunia, menurutnya, adalah serangkaian instruksi IF-THEN-ELSE yang rapi, sebuah sistem operasi raksasa yang, jika dipelajari dengan saksama, akan selalu bisa diprediksi. Keyakinan inilah yang membuatnya bertahan di NinnaBobo Inc., sebuah perusahaan rintisan dengan ambisi setinggi Menara Eiffel (meskipun kantornya hanya menempati lantai tiga sebuah ruko yang terjepit di antara toko reparasi AC dan warung pecel lele). Misi NinnaBobo Inc., seperti yang terpampang dengan huruf berkilauan (yang sering korslet) di lobi mereka, adalah "Merevolusi Industri Tidur Global Melalui Solusi Audio Inovatif." Dalam bahasa manusia normal, mereka menjual mesin bernama AutoLullaby 3000, sebuah perangkat yang menjanjikan lagu pengantar tidur orisinal yang dihasilkan secara otomatis dan dipersonalisasi untuk setiap bayi.

Masalahnya, belakangan ini, algoritma personalisasi AutoLullaby 3000 mulai menunjukkan gejala yang oleh Budi, dalam laporannya yang sangat teknis, disebut sebagai "Anomali Lirik Minor dengan Potensi Disrupsi Narasi Tidur." Terjemahannya: mesin itu mulai menyanyikan hal-hal aneh. Dan tugas Budi, sebagai satu-satunya teknisi yang tidak sedang cuti hamil atau mencari pekerjaan lain, adalah memperbaikinya.

"Jadi, Budi," kata Pak Darmawan, CEO NinnaBobo Inc., sambil mondar-mandir di depan kubikel Budi yang sempit. Pak Darmawan adalah tipe pria yang memakai dasi kupu-kupu dengan kemeja lengan pendek dan percaya bahwa setiap masalah bisa diselesaikan dengan "pemikiran sinergis" dan rapat yang panjang. "Ada keluhan lagi. Ibu Sulastri dari Depok. Bayinya, si Kevin, katanya sekarang menolak minum susu kalau belum dijelaskan tentang fluktuasi suku bunga acuan Bank Indonesia."

Budi mengernyit. "Tapi, Pak, scriptnya sudah saya periksa. Secara teoritis, seharusnya hanya mengambil kata-kata dari database lirik standar: 'bintang', 'bulan', 'kelinci', 'mimpi indah'..."

"Teori itu bagus untuk di ruang kuliah, Budi," potong Pak Darmawan, menepuk pundak Budi dengan antusiasme berlebihan yang nyaris membuatnya terjungkal dari kursi. "Di dunia nyata, di medan perang bisnis tidur bayi ini, kita butuh hasil! Solusi! Inovasi disruptif! Mungkin scriptnya butuh... lebih banyak *jiwa*?"

Budi tidak yakin bagaimana cara meng-coding "jiwa" ke dalam Python, tapi dia mengangguk saja. "Saya coba jalankan simulasi lagi, Pak."

Budi mengetik beberapa perintah. Layar terminal berkedip. Lalu, suara sintetis yang lembut, yang dirancang untuk menenangkan bayi paling rewel sekalipun, mulai bernyanyi dari speaker komputer Budi:

*Twinkle, twinkle, little star,*
*How I wonder what you are.*
*Up above the world so high,*
*Jangan lupa perpanjang STNK-mu bulan depan, ya.*

Budi membeku. Pak Darmawan manggut-manggut. "Hmm, nadanya menenangkan. Tapi liriknya... kurang *holistik*. Coba lagi."

Budi menghela napas, mengubah beberapa parameter, berharap keajaiban terjadi. Simulasi kedua:

*Nina bobo, oh nina bobo,*
*Kalau tidak bobo...*
*Pastikan tekanan angin ban serep sesuai standar pabrikan.*

"Ini aneh," gumam Budi. "Sepertinya ada *cross-reference* data yang tidak terduga."

"Cross-reference?" Pak Darmawan tampak tercerahkan. "Itu dia! Kita butuh lebih banyak *cross-functional synergy* dalam liriknya! Brilian, Budi!"

Budi ingin menjelaskan bahwa bukan itu maksudnya, tapi Pak Darmawan sudah kembali mondar-mandir, kali ini sambil bergumam tentang "paradigma baru lagu pengantar tidur berbasis data utilitas."

## Debugging di Ambang Kewarasan

Hari-hari berikutnya menjadi kabur bagi Budi. Dia mencoba menelusuri ribuan baris kode, mencari tahu di mana letak kesalahannya. Sementara itu, AutoLullaby 3000 terus menghasilkan mahakarya lirik yang semakin membingungkan.

Satu simulasi menghasilkan: *Naik kereta api, tut tut tut... Siapa yang belum submit laporan pengeluaran minggu ini?*

Simulasi lain: *Pelangi-pelangi, alangkah indahmu... Merah, kuning, hijau, di langit yang biru... Ingat, rapat evaluasi kinerja hari Jumat pukul dua.*

Keluhan pelanggan menumpuk. Seorang ayah melaporkan anaknya tiba-tiba terobsesi memeriksa tanggal kedaluwarsa semua makanan di rumah. Seorang ibu lain panik karena putrinya yang berusia dua tahun mulai menggambar diagram alir proses klaim asuransi.

Pak Darmawan, bukannya khawatir, malah semakin bersemangat. "Ini bukan bug, Budi! Ini fitur! Kita tidak sengaja menciptakan lagu pengantar tidur yang juga mendidik anak tentang tanggung jawab orang dewasa! Kita bisa memasarkannya sebagai 'Early Achiever Lullabies'!"

Budi mulai curiga bahwa satu-satunya yang butuh tidur di perusahaan ini adalah kewarasannya sendiri. Dia memutuskan untuk melakukan tindakan drastis: memeriksa *seluruh* infrastruktur server, termasuk database yang tampaknya tidak berhubungan. Dan di sanalah dia menemukannya. Terselip di antara folder "Resep_Kue_UlangTahun_Kantor" dan "Foto_Liburan_Perusahaan_Ke_Puncak_2019", ada sebuah kesalahan pengetikan fatal dalam konfigurasi jalur direktori script otomatis. Alih-alih menunjuk ke `Database/Lirik/Anak/`, script itu malah menunjuk ke `Database/Dokumen_Internal/SEMUA/Folder_Sampah_Tapi_Jangan_Dihapus/`.

Folder itu adalah tempat pembuangan digital untuk semua hal di NinnaBobo Inc.: memo internal, draf email, notulen rapat, keluhan pelanggan, panduan pengguna mesin fotokopi, dan yang paling mengerikan, *manual instruksi perakitan lengkap untuk semua furnitur kantor dari Swedia*.

Tiba-tiba, semua lirik aneh itu masuk akal dalam konteks yang paling tidak masuk akal. "Pasang pasak A ke lubang B, tidurlah lelap anakku sayang." Itu bukan metafora filosofis, itu instruksi merakit lemari buku BILLY. "Periksa tekanan ban mobilmu" berasal dari memo pengingat perawatan kendaraan operasional. "Bayar tagihan listrikmu" jelas diambil dari email bagian keuangan.

Budi merasakan campuran antara lega dan ngeri. Dia telah menemukan bugnya.

## Epilog yang Sama Sekali Tidak Menenangkan

Budi mempresentasikan temuannya kepada Pak Darmawan, lengkap dengan diagram dan log kesalahan. Dia mengharapkan kelegaan, mungkin permintaan maaf, atau setidaknya pengakuan bahwa ide "Early Achiever Lullabies" itu konyol.

Pak Darmawan mendengarkan dengan saksama, dagunya bertumpu di tangan, matanya bersinar. Setelah Budi selesai, Pak Darmawan terdiam sejenak, lalu berdiri dan menepuk meja.

"Budi," katanya dengan nada penuh kekaguman. "Kamu... kamu jenius!"

Budi mengerjap. "Pak?"

"Jangan lihat ini sebagai kesalahan, Budi! Lihat ini sebagai... *serendipity*! Penemuan yang tidak disengaja! Bayangkan potensinya! Kita bisa membuat lini produk baru! 'Lullabies for Life Hacks'! 'Assembly Instruction Anthems'! 'Financial Reminder Rhapsodies'!" Pak Darmawan tampak seperti baru saja melihat masa depan, dan masa depan itu melibatkan bayi-bayi yang tertidur pulas sambil secara tidak sadar mempelajari cara mengelola reksa dana atau merakit meja kerja MICKE.

Dan begitulah NinnaBobo Inc. meluncurkan produk baru andalannya: "AutoLullaby Pro Series - Tidurkan Anak Anda, Optimalkan Hidup Anda." Produk itu, secara mengejutkan, laris manis di kalangan orang tua yang terlalu lelah untuk membaca manual instruksi *dan* menyanyikan lagu pengantar tidur.

Budi Prakoso mendapat promosi dan kenaikan gaji. Dia sekarang memimpin divisi "Algoritma Produktivitas Bawah Sadar." Malam itu, ketika Budi mencoba tidur, otaknya yang lelah tidak bisa berhenti memutar melodi baru yang menghantui:

*Satu tambah satu sama dengan dua...*
*Dua tambah dua sama dengan empat...*
*Pastikan semua kabel terpasang dengan benar sebelum menyalakan unit...*
*Selamat malam... dan jangan lupa defragmentasi hard drive-mu secara berkala...*

Logika, Budi menyadari dengan getir, ternyata tidak selalu menenangkan.

---
**Illustration:** "A frazzled office worker in a tiny cubicle, staring in horror at a computer screen displaying nonsensical lullaby lyrics mixed with IKEA assembly instructions (like 'Insert Peg A into Slot B, hush little baby don't say a word'). Next to him, a ridiculously cheerful boss in a bow tie gestures enthusiastically at the screen. Floating musical notes around them contain tiny icons of screwdrivers, tax forms, and car tires."