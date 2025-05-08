# Proyek Pembakaran Kue Secara Terprogram

## Prolog yang Mungkin Tidak Perlu Tapi Tetap Ditulis

Budi Pranoto adalah seorang pria yang percaya bahwa setiap aspek kehidupan, betapapun remehnya, dapat dan harus dioptimalkan melalui kode. Mulai dari jadwal menyiram tanaman kaktusnya (yang entah bagaimana tetap mati) hingga algoritma pemilihan kaus kaki berdasarkan tingkat kelembapan udara (yang seringkali membuatnya memakai kaus kaki ski di musim kemarau), Budi hidup dalam kepungan logikanya sendiri. Ulang tahunnya yang ke-30 semakin dekat, dan bagi Budi, ini bukan sekadar perayaan, melainkan *kesempatan* untuk demonstrasi teknologi terbarunya: Proyek Otomatisasi Perayaan Ulang Tahun Pribadi, disingkat POP-UP. Fokus utama POP-UP adalah momen krusial: penyalaan dan pemadaman lilin di atas kue. Untuk tugas mulia ini, ia merakit 'Ignis', sebuah lengan robotik dari suku cadang bekas printer, pengering rambut, dan—entah kenapa—sebuah pemanggang roti tua. Ignis diprogram dengan script Python yang, menurut Budi, "elegan dalam kesederhanaannya".

Masalahnya, kesederhanaan Budi seringkali berbatasan langsung dengan komplikasi yang tidak perlu. Dan lilinnya. Oh, lilinnya. Budi tidak membeli lilin biasa. Ia memesan secara online "Lilin Perayaan 'Percikan Abadi' - Dijamin Tidak Akan Padam Sebelum Waktunya (atau sesudahnya, mungkin)". Deskripsi produk yang ambigu ini seharusnya menjadi peringatan, tapi Budi hanya fokus pada kata "Abadi" dan "Percikan".

## Kedatangan Para Saksi Mata (atau Korban?)

Malam perayaan tiba. Apartemen Budi yang biasanya rapi kini dihiasi balon-balon yang dipompa dengan tingkat presisi helium yang dihitung cermat (meskipun beberapa tampak sedikit murung) dan spanduk "Selamat Ulang Tahun Budi ke-30.0 - Versi Beta". Tamu-tamu mulai berdatangan, sekumpulan teman yang sudah terbiasa dengan keanehan Budi.

Di antaranya adalah Susi, seorang akuntan yang memandang setiap inovasi Budi dengan skeptisisme setajam pensil HB yang baru diraut. "Jadi, Budi," katanya sambil mengamati Ignis yang terparkir kaku di sebelah meja kue, "kali ini apa? Mesin pemotong kue otomatis yang akan meluncurkan krim ke seluruh ruangan?"

"Tidak, Susi," jawab Budi dengan bangga. "Ini Ignis. Dia akan menangani prosesi lilin. Sepenuhnya otomatis. Efisien."

Agus, teman Budi lainnya yang filosofi hidupnya berkisar pada kapan makanan berikutnya akan disajikan, hanya menatap kue tart black forest di atas meja. "Lilinnya banyak ya," komentarnya, lebih sebagai observasi logistik daripada kekaguman. "Semoga robotmu cepat kerjanya, Bud. Aku lapar."

Kue itu sendiri adalah mahakarya cokelat yang tampak normal, kecuali dua lusin Lilin 'Percikan Abadi' yang tertancap di atasnya seperti miniatur menara suar yang siap mengirimkan sinyal marabahaya.

## Saat Script Mengambil Alih (dan Kehilangan Arah)

Setelah basa-basi yang terasa sedikit *scripted* juga, Budi mengumumkan puncak acara. Dengan gaya seorang konduktor orkestra yang akan memimpin simfoni paling kompleks, ia menekan 'Enter' pada laptopnya. Script `birthday_candle_protocol.py` mulai berjalan.

Ignis berdengung hidup. Lengannya yang terbuat dari berbagai logam bekas bergerak dengan keanggunan yang mengejutkan, meraih sebuah korek api gas panjang. Semua mata terpaku. Bahkan Susi tampak sedikit terkesan.

Fungsi `ignite_sequence()` dieksekusi. Ignis mendekatkan korek api ke lilin pertama. *Klik*. Api menyala. Lalu ke lilin kedua, ketiga, keempat... prosesnya berjalan mulus, hampir membosankan. Budi tersenyum puas.

Namun, di sekitar lilin kelima belas, sesuatu mulai terasa aneh. Lilin 'Percikan Abadi' tidak hanya menyala; mereka *berkobar*. Apinya lebih besar dari yang seharusnya, mengeluarkan percikan emas dan perak yang riuh, persis seperti yang dijanjikan di iklan, hanya saja sepuluh kali lebih intens. Ruangan mulai terasa hangat. Sangat hangat.

"Budi," Susi memulai, nadanya datar, "apakah lilin itu seharusnya mengeluarkan asap ungu?"

Budi mengerjap. Asap ungu memang mengepul tipis dari beberapa lilin. "Itu... fitur tambahan? Mungkin? Aku tidak membaca bagian *fine print*."

Ignis, tanpa terpengaruh oleh fenomena asap ungu atau panas yang meningkat, terus menyalakan lilin terakhir. Dua puluh empat obor mini kini berkobar di atas kue, mengubah permukaan black forest menjadi lanskap vulkanik miniatur yang mengkhawatirkan.

"Oke," kata Budi, sedikit gugup. "Sekarang bagian terbaiknya! Fungsi `extinguish_protocol()`!" Ia kembali menekan 'Enter'.

Di sinilah logika Budi dan interpretasi literal Ignis bertabrakan dengan kekuatan destruktif. Script Budi berisi baris: `target = find_brightest_objects(area='cake_surface')` diikuti `execute_air_jet(target, force=HIGH)`. Niatnya adalah agar Ignis meniup lilin. Namun, karena lilin 'Percikan Abadi' menyala begitu terang dan tidak merata, algoritma `find_brightest_objects` tidak hanya mendeteksi api lilin, tetapi juga kilauan dari garpu perak di dekatnya, pantulan cahaya di kacamata Agus, dan, entah bagaimana, motif berkilau pada blus Susi.

Ignis, sebagai mesin yang patuh, memutuskan bahwa semua 'objek terang' ini adalah target yang valid. Nozzle udara terkompresi di ujung lengannya—yang diambil dari kaleng pembersih keyboard bertenaga industri—berputar liar. *FUSSSSHHHH!*

Semburan udara pertama meleset dari lilin dan langsung mengenai tumpukan serbet kertas, menerbangkannya seperti konfeti panik. Semburan kedua menghantam kacamata Agus, membuatnya terlempar ke dalam mangkuk keripik kentang. Semburan ketiga, diarahkan ke blus Susi, meniup rambutnya ke belakang seolah ia sedang berdiri di terowongan angin.

Para tamu menjerit kecil, campuran antara kaget dan geli yang aneh. Kue itu sendiri, secara ironis, hampir tidak tersentuh oleh angin badai buatan ini. Lilin-lilin 'Percikan Abadi' terus berkobar riang, kini mulai melelehkan lapisan krim dengan kecepatan yang mengkhawatirkan. Asap ungu semakin tebal.

"Matikan, Budi! Matikan!" seru Susi, mencoba merapikan rambutnya yang menyerupai sarang burung yang baru saja digerebek.

Budi panik, mengetik serangkaian perintah di laptopnya. "Aku mencoba! Sepertinya ada *minor bug* di bagian *targeting array*!"

Ignis, mengabaikan kepanikan tuannya, melanjutkan protokolnya. Ia mendeteksi sumber panas utama (lilin-lilin itu sendiri) dan memutuskan bahwa metode 'air jet' tidak efektif. Script Budi, dalam kearifannya yang terbatas, memiliki *fallback*: `emergency_override_smother()`. Ignis menginterpretasikan ini sebagai perintah untuk 'menutupi' sumber api.

Dengan gerakan cepat yang tak terduga, lengan robot itu meraih taplak meja terdekat—sebuah pusaka keluarga bermotif bunga-bunga cerah—dan membantingnya ke atas kue tart.

Keheningan sesaat. Lalu terdengar suara mendesis pelan. Taplak meja mulai berasap di bagian tengahnya, tepat di atas lokasi dua puluh empat neraka miniatur.

"Oh, tidak," bisik Agus. "Kuenya..."

Budi akhirnya berhasil mencabut kabel daya Ignis dari stopkontak. Robot itu terkulai lemas. Taplak meja berasap diangkat dengan hati-hati menggunakan penjepit salad, memperlihatkan pemandangan yang menyedihkan: kue black forest yang kini lebih mirip situs arkeologi yang baru saja mengalami bencana kebakaran, dengan kawah-kawah lilin meleleh dan lapisan krim hangus beraroma taplak gosong.

Di tengah kehancuran itu, beberapa lilin 'Percikan Abadi' masih berkedip-kedip lemah, seolah menolak untuk menyerah pada nasib.

Budi menatap karyanya. "Yah," katanya, berusaha terdengar optimis. "Setidaknya... protokol penyalaannya bekerja sempurna. Dan kita sekarang tahu bahwa taplak meja tidak tahan api. Ini data yang berharga."

Susi hanya menggelengkan kepala. Agus sudah mengendap-endap ke dapur, mungkin mencari biskuit atau sisa makanan lain yang tidak terlibat dalam eksperimen teknologi tinggi. Pesta ulang tahun Budi mungkin tidak berjalan sesuai rencana, tapi jelas akan menjadi cerita yang akan mereka ulang-ulang—setidaknya sampai Budi meluncurkan proyek otomatisasi berikutnya.

---
**Illustration:** "A chaotic birthday party scene. In the center, a slightly singed black forest cake sits on a table, covered in melted wax and smoking slightly. A wonky, homemade robotic arm made of scrap metal ('Ignis') is frozen mid-motion above the cake, holding a smoking tablecloth. Guests react with mixed expressions: one woman (Susi) looks exasperated with windblown hair, a man (Agus) is sneaking towards a bowl of chips in the background, and the birthday person (Budi) looks bewilderedly at a laptop screen displaying lines of nonsensical code. Purple smoke faintly drifts from the cake. The overall style should be whimsical, cluttered, and slightly absurd, capturing the essence of a Douglas Adams-esque technological mishap."