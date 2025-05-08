# Panas Dingin Urusan Perut dan Prosesor

## Departemen Teknologi Informasi dan Seni Memanaskan Panci

Budi Santoso, satu-satunya awak Departemen Teknologi Informasi (yang sebenarnya lebih mirip lemari sapu dengan tambahan beberapa kabel berjuntai) di "Solusi Digital Abadi Jaya Sentosa Megah Persada" (selanjutnya disingkat SD AJSMP, karena mengetik nama lengkapnya saja sudah menghabiskan separuh anggaran tinta printer tahunan), sedang menatap nanar pada monitor yang menampilkan grafik suhu server. Grafik itu menanjak lebih curam daripada harga bawang menjelang Lebaran. Ruang server, sebuah bilik pengap yang berbagi dinding dengan toilet pria, mengeluarkan dengungan konstan yang Budi curigai sebagai jeritan minta tolong dari para prosesor yang sedang dipanggang perlahan.

"Ini tidak baik," gumam Budi pada dirinya sendiri, atau mungkin pada tumpukan kardus berisi *router* bekas di sebelahnya. "Suhunya sudah mencapai 'Neraka Tingkat Pemula'. Sebentar lagi kita bisa memanggang sate langsung di atas *casing*."

Di tengah kontemplasinya tentang potensi kuliner perangkat keras, pintu kantornya (yang lebih mirip tirai manik-manik rusak) tersibak. Pak Herman Wijaya, CEO sekaligus pemilik SD AJSMP, sosok pria paruh baya dengan antusiasme yang berbanding terbalik dengan ukuran perusahaannya, masuk sambil membawa sesuatu yang tampak seperti... kompor induksi?

"Budi, anak muda penuh potensi!" sapa Pak Herman riang, meletakkan kompor itu di atas meja Budi yang sudah penuh dengan komponen komputer tak tentu nasib. "Saya punya solusi brilian untuk masalah panas server kita! Sekaligus meningkatkan kesejahteraan karyawan!"

Budi mengerjap. "Solusi? Kesejahteraan? Dengan kompor, Pak?"

"Tepat sekali!" Pak Herman menepuk kompor itu bangga. "Lihat, server kita menghasilkan panas berlebih, kan? Boros kalau pakai AC terus. Jadi, saya pikir, kenapa tidak kita salurkan saja panas itu ke sesuatu yang berguna? Seperti... kompor ini! Saya sudah minta teknisi pihak ketiga memodifikasinya. Kita sebut saja 'Kompor Termal Sinergis Berbasis Server'!"

Budi merasakan sebagian kecil jiwanya menguap bersama panas dari ruang server. "Jadi... kita akan memasak pakai panas buangan server, Pak?"

"Bukan sekadar memasak, Budi! Ini efisiensi energi! Ini inovasi! Dapur kantor kita kan jarang dipakai, sekarang bisa jadi pusat kuliner teknologi tinggi! Kamu tinggal atur saja lewat terminal. Ada *command line interface* khusus. Mudah, kan?" Pak Herman menyeringai, seolah baru saja menemukan obat flu biasa.

## Ketika Kode Bertemu Kecap

Mudah, kata Pak Herman. Budi kini tahu bahwa kata "mudah" dalam kamus Pak Herman memiliki definisi yang sama kompleksnya dengan teori string, namun dengan tingkat kepraktisan setara mencoba membuka kaleng sarden pakai sendok teh.

Kompor itu kini terpasang di dapur kantor yang sempit, tepat di sebelah dispenser air galon yang meragukan kebersihannya. Sebuah kabel jaringan berwarna ungu terang yang tampak sangat tidak pada tempatnya menjulur dari bawah kompor dan tersambung ke sebuah *port* di dinding, jauh dari *hub* jaringan utama. Budi sempat mencatatnya sebagai "anomali visual yang mengganggu estetika perkabelan minimalis," sebelum mengabaikannya karena ada masalah lebih mendesak: Susi dari bagian administrasi sudah berdiri di ambang pintu dapur dengan tatapan lapar yang bisa meluluhkan baja.

"Budi, katanya kompor baru bisa dipakai? Mau coba bikin mi instan, nih," kata Susi, memegang sebungkus mi rasa kari ayam edisi terbatas.

Budi menelan ludah. "Eh, iya, Sus. Tapi ini... agak beda cara pakainya." Dia membuka laptopnya, terhubung ke server via Wi-Fi kantor yang sinyalnya lebih plin-plan dari ramalan cuaca. "Oke, sebentar."

Dia mengetikkan perintah yang diberikan teknisi pihak ketiga: `set_cooktop_temp --zone=1 --level=medium_heat`

Kompor itu berdengung pelan, lalu... tidak terjadi apa-apa.

"Kok nggak panas, Bud?" tanya Susi, mulai tidak sabar.

"Sabar, Sus. Mungkin ada *latency*," jawab Budi, mengetikkan perintah lagi, kali ini dengan level `high_heat`. Kompor tetap diam membisu. Frustrasi, Budi mencoba `set_cooktop_temp --zone=1 --level=maximum_inferno`.

Tiba-tiba, kompor itu menyala dengan cahaya merah menyilaukan dan suara mendesis keras. Panci yang diletakkan Susi di atasnya mulai berasap hebat.

"Waduh! Gosong! Gosong!" pekik Susi.

Budi panik mengetik `set_cooktop_temp --zone=1 --level=off`. Kompor padam seketika. Tapi mi instan Susi sudah berubah menjadi arang beraroma kari.

"Yah, Budi..." Susi tampak kecewa.

"Maaf, Sus. Ini... teknologi baru," kilah Budi.

Kejadian serupa terus berulang. Kadang kompor tidak mau panas sama sekali, kadang langsung mengubah telur ceplok menjadi fosil karbon dalam hitungan detik. Agus dari marketing, yang awalnya skeptis, kini ikut penasaran dan mencoba merebus air untuk kopi. Hasilnya adalah air yang tetap dingin setelah sepuluh menit di-set `boiling_point_plus_plus`, atau panci yang hampir meleleh karena suhu tiba-tiba melonjak ke level `molten_lava`. Budi semakin pusing. Log server tidak menunjukkan *error* apa pun, hanya perintah suhu yang datang dan pergi. Dia melirik lagi kabel ungu itu. Terlalu mencolok. Terlalu... ungu. Tapi itu pasti hanya kabel data biasa, pikirnya. Masalahnya pasti ada di *script* server.

## Perang Dingin di Ruang Server, Perang Panas di Dapur

Hari-hari berikutnya adalah neraka bagi Budi. Ruang server semakin panas karena kompor jarang bisa digunakan secara efektif untuk menyalurkan panas. Rekan-rekan kerjanya mulai membawa bekal dari rumah atau memesan makanan daring, sambil sesekali melirik sinis ke arah dapur dan Budi. Reputasi Budi sebagai "Pawang Teknologi" terancam berubah menjadi "Juru Masak Gagal Berbasis Kode".

Dia mencoba segala cara: me-reboot server, memeriksa konfigurasi jaringan, bahkan membaca ulang manual kompor induksi standar (yang tentu saja tidak ada gunanya). Dia mulai curiga ada *bug* serius di *firmware* kompor atau *script* kontrolnya. Suatu sore, ketika sedang menatap log server dengan putus asa, dia melihat sesuatu yang aneh. Ada *script* otomatis berjalan setiap beberapa jam, bernama `auto_heat_adjust_v.0.1_by_Agus.sh`.

*Agus?* Batin Budi. Sejak kapan Agus bisa *coding*?

Dia memanggil Agus. "Gus, ini *script* apa?" tanya Budi, menunjuk layar.

Agus mendekat, menggaruk kepalanya yang tidak gatal. "Oh, itu. Kemarin gue lagi iseng ikut tutorial *coding* Python dari YouTube, Pak. Katanya bisa bikin otomatisasi keren. Gue coba bikin *script* buat atur suhu kompor biar stabil gitu, pake data suhu server. Biar bantu elu, Bud."

Budi memijat pelipisnya. "Kamu... menjalankan *script* ini di server utama? Tanpa bilang?"

"Hehe, iya. Keren kan?" Agus nyengir tanpa dosa. "Tapi kayaknya ada yang salah deh, kadang malah jadi aneh suhunya."

Budi menarik napas panjang. Dia membuka *script* buatan Agus. Isinya adalah perpaduan antara kode Python yang disalin-tempel secara acak, logika *loop* yang membingungkan, dan variabel bernama `suhu_biar_mantap`. Tidak heran kompor itu bertingkah seperti remaja labil. Script itu secara periodik mengirim perintah suhu yang tidak jelas ke kompor, bertabrakan dengan perintah manual Budi, dan mungkin menyebabkan *buffer overflow* di *interface* kompor.

## Sebuah Kabel, Sebuah Misteri, dan Omelet Setengah Matang

"Gus, kamu hampir membakar kantor dengan *script* 'biar mantap' ini," kata Budi datar. Dia menonaktifkan *script* Agus.

Namun, masalah belum selesai. Kompor kini merespons perintah manual, tapi tetap tidak stabil. Kadang panas, kadang dingin. Budi kembali melirik kabel ungu itu. Rasa penasarannya mengalahkan logika teknisnya. Mungkinkah kabel ini...?

Dia mengikuti kabel ungu itu ke colokan dinding. Tampak seperti *port* ethernet biasa, tapi terisolasi. Di sebelahnya, tertempel selotip kusam dengan tulisan tangan kecil yang hampir pudar: "*Interface Darurat Kompor v.0.9beta. Pakai jika API utama error. Hati-hati, tidak ada validasi input.*"

Budi ternganga. Jadi, selama ini dia mengontrol kompor lewat *interface* darurat yang tidak stabil, sementara *interface* utama (yang mungkin lebih baik) tidak pernah diaktifkan? Dan Pak Herman tidak bilang apa-apa?

Dia mencabut kabel ungu itu. Kompor langsung mati total, tidak merespons perintah apa pun. Tapi beberapa detik kemudian, alarm suhu dari ruang server meraung-raung. Tanpa kompor menyedot panas (meski tidak efektif), suhu server meroket ke level "Inti Matahari Skala Kantor".

## Epilog: Roti Panggang Kuantum dan Tagihan Listrik

Pak Herman muncul lagi, kali ini dengan wajah sedikit cemas mendengar alarm. "Ada apa lagi ini, Budi?"

Budi, dengan kesabaran setipis kertas tisu, menjelaskan tentang *script* Agus dan kabel ungu misterius.

"Oh, kabel ungu itu!" Pak Herman menepuk jidat. "Iya, teknisinya bilang itu *backup*. Saya lupa kasih tahu. Katanya API utamanya masih perlu *update firmware* dari pabriknya di Timbuktu atau mana gitu. Ya sudah, pakai yang ungu saja dulu, katanya."

Jadi, solusi brilian Pak Herman dibangun di atas *interface* darurat yang tidak stabil dan diperparah oleh *script* iseng seorang marketing. Luar biasa.

Sambil mencoba menstabilkan server yang kepanasan (dengan membuka paksa jendela ruang server dan mengarahkannya dengan kipas angin meja), Budi iseng mencoba menghubungkan kembali kabel ungu dan mengetik perintah asal-asalan: `toast_bread --slice=1 --quantum_level=perfect`. Dia bahkan tidak tahu perintah itu ada.

Ajaibnya, kompor menyala sebentar, dan sepotong roti tawar yang kebetulan tergeletak di dekatnya (bekas sarapan Susi yang gagal) terpanggang dengan sempurna. Warnanya keemasan merata, teksturnya renyah di luar lembut di dalam. Itu adalah roti panggang paling sempurna yang pernah Budi lihat. Dia mencoba mengulangi perintah itu, tapi kompor hanya diam. Roti panggang kuantum itu adalah anomali tunggal yang tak terulang.

Minggu berikutnya, tagihan listrik SD AJSMP datang. Jumlahnya cukup untuk membeli server baru atau membiayai ekspedisi ke Timbuktu untuk mencari *firmware* kompor. Pak Herman hanya tersenyum. "Lihat, Budi? Inovasi memang butuh biaya!"

Budi hanya bisa menghela napas, kembali menatap grafik suhu server yang mulai merangkak naik lagi, sambil bertanya-tanya apakah roti panggang kuantum tadi bisa dipatenkan.

---
**Illustration:** "A frantic IT technician in a cramped, messy server room, wearing an apron over his shirt, typing furiously on a laptop connected by a absurdly bright purple cable to a sleek induction cooktop perched precariously on top of a humming server rack. A single, perfectly golden-brown slice of toast sits triumphantly on the cooktop, while temperature alert lights flash red on the server behind it. Another office worker peeks in, looking hungry and confused."