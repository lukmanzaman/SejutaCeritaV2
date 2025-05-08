# Algoritma Lembap di Ujung Jalan

## Ketika Aspal Menjadi Teka-Teki

Kompleks Perumahan Griya Asri Sejahtera Bersama Selamanya (nama yang dipilih oleh departemen pemasaran yang jelas-jelas kehabisan ide atau terlalu banyak minum kopi instan) memiliki satu fitur yang lebih konsisten daripada jadwal pengangkutan sampahnya: Genangan X-7. Tidak ada yang tahu mengapa disebut X-7. Mungkin karena muncul di depan rumah nomor 7, atau mungkin karena penemunya, Pak RT yang kini telah pensiun dan membuka usaha ternak jangkrik, merasa angka 7 terdengar lebih misterius daripada, katakanlah, "Genangan Becek di Depan Rumah Bu Lusi".

Genangan ini bukan genangan biasa. Ia muncul tanpa peringatan, biasanya setelah malam yang cerah tanpa setetes pun hujan, dan menghilang sama misteriusnya beberapa jam kemudian, meninggalkan permukaan aspal yang tampak malu-malu basah. Ukurannya bervariasi, kadang hanya sebesar piring makan, kadang cukup untuk menenggelamkan seekor kucing ukuran sedang (meskipun belum ada laporan kucing tenggelam, hanya beberapa keluhan tentang bulu basah dan tatapan penuh dendam dari arah fauna lokal).

## Sang Nabi Otomatisasi dan Tetangga Paranoidnya

Di rumah nomor 9, tepat dua pintu dari pusat fenomena akuatik ini, tinggallah Bambang Purnomo. Bambang adalah seorang programmer lepas yang menganggap interaksi manusia sebagai *bug* dalam sistem kehidupan. Solusinya? Otomatisasi. Segalanya. Mulai dari menyalakan lampu saat matahari terbenam (dengan toleransi *delay* 0.02 detik), memesan mi instan saat stok di dapur mencapai level kritis (terdeteksi oleh sensor berat di lemari), hingga mengatur jadwal kedipan matanya agar sesuai dengan ritme sirkadian optimal (ini masih dalam tahap beta dan kadang membuatnya terlihat seperti sedang mengirim kode Morse darurat).

Musuh bebuyutan efisiensi Bambang adalah Bu Lusi dari rumah nomor 7. Pemilik warung kelontong "Sumber Rejeki Barokah Jaya Abadi" ini memiliki teori untuk segala hal, terutama Genangan X-7. Teorinya berubah setiap minggu. Minggu lalu, ia yakin genangan itu adalah pintu gerbang ke dimensi lain yang ditinggalkan oleh peradaban kadal kuno. Minggu ini, ia curiga itu adalah efek samping dari satelit mata-mata pemerintah yang mencoba membaca pikiran warga melalui pantulan air. "Lihat saja bentuknya, Mas Bambang," katanya suatu pagi, menunjuk genangan yang hari itu berbentuk seperti roti tawar penyok. "Itu jelas simbol roti! Mereka mau mengontrol pasokan karbohidrat kita!"

Bambang hanya mengangguk, otaknya sibuk menghitung probabilitas Bu Lusi benar (mendekati nol absolut) versus probabilitas skrip pengatur kopinya gagal (juga mendekati nol absolut, tapi tetap perlu dipantau). Genangan itu sendiri mulai mengganggu Bambang. Bukan karena teori Bu Lusi, tapi karena lokasinya tepat di jalur lari paginya (yang, tentu saja, diatur oleh skrip yang menghitung rute optimal berdasarkan kondisi angin, polusi udara, dan kemungkinan bertemu tetangga cerewet). Genangan memaksanya melakukan deviasi 1.7 meter, merusak metrik lari dan algoritma pembakaran kalorinya. Ini tidak bisa dibiarkan.

## Debugging Sebuah Kebocoran Logika

Bambang memutuskan untuk menerapkan pendekatan logis pada masalah irasional ini. Pertama, ia memasang kamera mini dengan *motion detector* menghadap genangan. Hasilnya? Tidak ada. Genangan muncul begitu saja, seperti *pop-up* iklan yang mengganggu di situs web yang meragukan. Kedua, ia mencoba menganalisis sampel air genangan. Hasil lab (yang ia proses sendiri menggunakan kit kimia mainan yang dimodifikasi) menunjukkan komposisi air biasa, dengan sedikit jejak deterjen murah dan sesuatu yang samar-samar mirip aroma pupuk kandang. Ini hanya menambah kebingungan.

Sementara itu, Bu Lusi semakin bersemangat. "Saya menemukan bukti baru, Mas!" serunya suatu sore, menunjukkan tutup botol limun merek obskur. "Merek ini sudah tidak produksi sejak tahun 80-an! Jelas ini dari masa lalu! Atau dari dimensi lain yang masih tahun 80-an!"

Bambang mengabaikannya. Fokusnya tertuju pada anomali lain: skrip-skrip otomatisnya mulai menunjukkan perilaku aneh. Skrip pemantau cuaca melaporkan kelembaban 100% pada malam yang kering kerontang. Skrip pengatur suhu ruangan tiba-tiba menyalakan AC ke mode paling dingin tanpa alasan. Dan yang paling aneh, skrip penyiram bonsai otomatisnya, yang ia program untuk menyiram koleksi pohon kerdilnya di balkon lantai dua, tercatat aktif pada jam-jam ganjil, seperti pukul 02:13 dini hari.

"Tidak mungkin," gumam Bambang. "Aku sudah mengatur *timer*-nya dengan presisi atom."

Ia membuka log skrip penyiram bonsai. Benar saja. Tercatat aktivitas penyiraman sporadis, hampir selalu beberapa menit *sebelum* Genangan X-7 dilaporkan muncul oleh sensor kameranya. Korelasi yang mencurigakan. Bambang mencoba mengingat-ingat kapan ia terakhir kali mengutak-atik sistem penyiraman itu.

Ah, ya. Sekitar enam bulan lalu. Ia bosan mengisi ulang tangki air kecil untuk bonsainya. Solusinya? Sebuah mahakarya teknik ilegal berskala mikro: pompa air mini bertenaga USB, yang disamarkan sebagai hiasan taman berbentuk katak, terhubung ke selang tipis transparan yang menyelinap diam-diam ke... ke taman Pak Suryo di rumah nomor 8. Pak Suryo adalah pensiunan guru biologi yang terobsesi dengan anggrek langka dan menyiraminya secara berlebihan setiap malam. Bambang 'meminjam' sedikit kelebihan air itu untuk bonsainya.

Tapi kemana air buangannya? Skripnya dirancang untuk membuang sisa air melalui selang lain... selang yang seharusnya mengarah ke selokan di belakang rumah. Namun, saat instalasi tengah malam yang terburu-buru itu, ia mungkin... salah memasang ujung selang pembuangan. Mungkin selang itu tidak mencapai selokan. Mungkin selang itu... terjuntai begitu saja dari balkon lantai dua, tepat di atas...

*Oh, tidak.*

Wajah Bambang memucat, sebuah warna yang biasanya hanya muncul saat server *database*-nya *crash*.

## Epifani di Tepi Genangan

Semua potongan *puzzle* yang absurd itu tiba-tiba menyatu. Skrip penyiram bonsai otomatisnya, yang dipicu oleh sensor kelembaban tanah *ilegal* di taman Pak Suryo (yang mendeteksi penyiraman berlebih), mengaktifkan pompa mini *ilegal*, menyedot air *ilegal* dari tetangga, lalu membuang sisa airnya secara *ilegal* ke jalanan di depan rumah Bu Lusi, menciptakan Genangan X-7 yang misterius.

Ini bukan konspirasi pemerintah atau portal dimensi. Ini adalah *bug* fitur karyanya sendiri. Sebuah *cascade failure* otomatisasi yang memalukan.

Tepat saat Bambang mencapai pencerahan yang memalukan ini, Bu Lusi muncul lagi, matanya berbinar-binar. "Mas Bambang! Saya tahu sekarang! Genangan itu bukan portal, tapi proyektor holografik canggih! Dan skrip otomatis Mas Bambang itu pasti *remote control*-nya! Mereka mencoba mengirim pesan subliminal lewat bentuk genangan!"

Bambang menatap Bu Lusi, lalu menatap genangan (yang hari itu berbentuk seperti bebek karet yang sedang depresi), lalu kembali menatap Bu Lusi. Untuk pertama kalinya, teori Bu Lusi terdengar... hampir masuk akal, setidaknya lebih heroik daripada kebenaran yang sebenarnya.

Malam itu, dengan kecepatan dan ketelitian seorang *hacker* yang mencoba menutupi jejak digitalnya, Bambang memodifikasi skrip penyiram bonsainya. Pompa kini bekerja lebih senyap, mengambil air lebih sedikit, dan yang terpenting, selang pembuangannya kini benar-benar terpasang dengan aman di saluran pembuangan yang semestinya.

Keesokan paginya, Genangan X-7 tidak muncul. Dan tidak pernah muncul lagi.

Bu Lusi tampak kecewa sekaligus curiga. "Pasti 'mereka' tahu kita sudah curiga, Mas," bisiknya. "Mereka mematikan proyektornya. Tapi saya tidak akan menyerah. Saya akan cari tahu siapa 'mereka'!"

Bambang hanya tersenyum tipis. Ia merasa lega, sedikit bodoh, dan terinspirasi. Ia membuka laptopnya dan mulai mengetik kode baru. Nama filenya: `prediksi_teori_konspirasi_bulusi_v1.0.py`. Otomatisasi harus terus berjalan, bukan?

---
**Illustration:** "A slightly disheveled man in pajamas peering intently at a small, sad-looking puddle on a cracked pavement in front of a suburban house. Next to him, an eccentric middle-aged woman wearing a tin foil hat shaped like a colander is gesturing wildly at the puddle, holding up a blurry photo of what looks like a potato chip. In the background, a tiny, almost invisible hose snakes down from a second-floor balcony where miniature bonsai trees sit."