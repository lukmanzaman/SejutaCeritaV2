# Pementasan Kode Gaya Berjenjang

## Prolog Lampu yang Terlalu Antusias

Teater Komunitas Pinggiran Kota Antah Berantah sedang dalam kondisi yang bisa digambarkan sebagai "optimistis secara struktural". Artinya, jika Anda terlalu optimistis, bangunannya mungkin akan runtuh menimpa Anda. Di tengah kondisi inilah Barnaby Finch, sutradara dengan syal lebih panjang dari daftar kredit filmnya, mencoba mementaskan adaptasi radikal dari dongeng klasik: "Putri Tidur: Insomnia Profesional". Masalahnya bukan pada naskah (yang menurut Barnaby "menantang konvensi naratif linier dengan berani"), bukan pula pada aktor (yang sebagian besar adalah pensiunan akuntan yang mencari pelarian), melainkan pada lampu sorot. Lebih spesifik lagi, pada Brenda Pixel, teknisi pencahayaan baru mereka.

Brenda adalah produk dari generasi yang percaya bahwa jika sesuatu tidak bisa dikendalikan melalui setidaknya tiga lapisan abstraksi perangkat lunak, itu tidak layak ada. Dia baru saja meyakinkan dewan teater (yang anggotanya lebih paham soal merajut daripada megabyte) untuk menginvestasikan sisa dana mereka pada sistem lampu sorot LED digital terbaru. Canggih, efisien, dan, menurut Brenda, "sepenuhnya dapat dikendalikan melalui antarmuka web intuitif". Antarmuka web ini, sayangnya, adalah halaman HTML statis yang terakhir diperbarui pada tahun 1998, lengkap dengan tag `<blink>` dan gambar latar belakang ubin yang mengerikan.

"Ini sempurna!" seru Brenda pada pertemuan teknis pertama, matanya berbinar menatap layar CRT kuno yang menampilkan kode sumber halaman tersebut. "Kita hanya perlu sedikit suntikan CSS di sini... dan *voila*! Kontrol pencahayaan granular berbasis kelas!"

Barnaby, yang pemahamannya tentang teknologi berakhir pada cara menyalakan pemanggang roti, mengangguk penuh semangat. "Ah, CSS! Kedengarannya sangat... *avant-garde*! Apakah itu singkatan dari 'Cahaya Spektakuler Sekali'?"

Agnes Periwinkle, manajer panggung yang sudah melihat lebih banyak drama di belakang panggung daripada di atasnya, hanya bisa memijat pelipisnya. Firasat buruknya mulai berdenting seperti lonceng alarm kebakaran.

## Kekacauan Kelas dan Gaya

Latihan pertama dengan sistem baru adalah bencana yang ditulis dalam sintaks yang buruk. Putri Tidur (diperankan oleh Nyonya Gable, mantan bendahara klub berkebun) seharusnya disinari cahaya lembut berwarna mawar saat ia menusukkan jarinya pada jarum pintal (yang untuk alasan keamanan diganti dengan kaktus kecil dalam pot). Sebaliknya, ia mendapati dirinya diterangi oleh strobo hijau neon yang intensitasnya cukup untuk memicu migrain pada kelelawar.

"Brenda!" teriak Barnaby, berusaha terdengar artistik di tengah kekacauan. "Ini... menarik! Sebuah metafora visual tentang gejolak batin sang Putri?"

"Sebentar, Pak Finch!" balas Brenda dari bilik kontrol, jari-jarinya menari di atas keyboard yang menguning. "Saya yakin ini hanya masalah *specificity*! Sepertinya gaya `.efek-tidur-lembut` saya ditimpa oleh `.promo-tiket-akhir-pekan`! Sialan tag `!important` di tombol donasi itu!"

Di panggung, Pangeran Tampan (Pak Henderson, yang bergabung dengan teater untuk mengatasi rasa malunya) seharusnya mendapatkan sorotan heroik saat ia mendekati sang Putri. Alih-alih, lampu sorot memutuskan untuk fokus pada ember pel di sudut panggung, memberinya aura dramatis yang biasanya diperuntukkan bagi protagonis Shakespeare.

"Mungkin ember itu simbolis?" gumam Barnaby, mencatat sesuatu di buku catatannya. "Simbolisme kerja keras yang terlupakan dalam narasi romantis?"

Agnes mendekati bilik kontrol. "Brenda, apa tidak ada tombol manual saja?"

"Tombol manual?" Brenda menatap Agnes seolah ia baru saja menyarankan untuk mengoperasikan reaktor nuklir menggunakan kentang. "Itu tidak elegan! Tidak *scalable*! Bagaimana jika kita ingin menambahkan efek gradien dinamis berdasarkan sentimen penonton yang dideteksi AI nanti? Semuanya harus lewat CSS! Ini masa depan!"

Masalahnya, "masa depan" Brenda dibangun di atas fondasi HTML yang lebih rapuh dari rumah kartu di tengah gempa. Setiap kali Brenda mencoba menerapkan gaya CSS baru untuk mengontrol lampu – misalnya, `.sorot-pangeran { filter: brightness(150%); }` – ia secara tidak sengaja memicu aturan gaya lain yang tersembunyi di kedalaman kode, seperti `.iklan-sponsor-pupuk { display: none; }` yang entah bagaimana terhubung ke relay lampu di atas panggung sebelah kiri. Akibatnya, Pangeran terus-menerus masuk dan keluar dari kegelapan, tampak seperti sedang bermain petak umpet dengan foton.

## Konflik !important dan Wahyu Div

Situasi memuncak saat adegan klimaks. Putri Tidur terbangun, Pangeran bersorak, dan penjahat (diperankan oleh pustakawan lokal yang sangat pemalu, Nona Quill) seharusnya diliputi cahaya merah jahat.

"Sekarang, Brenda!" seru Barnaby. "Berikan aku merah membara! Merah seperti api penyucian birokrasi!"

"Siap!" Brenda mengetik dengan kecepatan panik. `"#penjahat-utama .sorot-merah { background-color: crimson !important; box-shadow: 0 0 50px red !important; }"`

Tidak terjadi apa-apa. Panggung tetap remang-remang. Bahkan, semua lampu perlahan meredup hingga benar-benar padam, kecuali satu lampu sorot kecil yang kini menyorot plakat kuningan bertuliskan "Toilet Pria" di pintu keluar darurat.

"Brenda?" suara Barnaby bergetar karena campuran kepanikan dan kekecewaan artistik. "Apakah ini... bagian dari konsep?"

Di bilik kontrol, Brenda menatap layar dengan horor. "Tidak... tidak mungkin! Saya menggunakan `!important` ganda! Seharusnya ini menimpa segalanya!"

Agnes mencondongkan tubuh ke depan, menyipitkan mata pada kode HTML yang ditampilkan di layar Brenda. Itu adalah lautan tag `<div>` bersarang tanpa akhir, sisa-sisa dari era ketika *web designer* dibayar per `<div>`.

"Tunggu sebentar," kata Agnes, menunjuk ke suatu baris. "Elemen `#penjahat-utama` ini... bukankah kemarin ada di dalam `div` dengan kelas `.konten-utama`? Sekarang sepertinya ada di dalam `.sidebar-iklan-lama` setelah pembaruan kecil di header situs."

Mata Brenda melebar. Skrip antarmuka aneh yang ia tulis bertahun-tahun lalu untuk menghubungkan CSS ke *hardware controller* lampu ternyata sangat bergantung pada struktur DOM spesifik itu. Dengan bergesernya elemen `#penjahat-utama` ke dalam induk yang berbeda, *selector* CSS-nya yang rumit (`body > div#wrapper > main#content.konten-utama > section#plot-utama > div#penjahat-utama`) tidak lagi cocok. Dan karena aturan CSS default untuk `.sidebar-iklan-lama` adalah `display: none;`, seluruh logika pencahayaan untuk penjahat (dan rupanya, sebagian besar lampu lainnya karena efek domino *specificity*) kini secara efektif dimatikan. Penggunaan `!important` secara berlebihan hanya memperparah keadaan, menciptakan konflik gaya yang tidak dapat diatasi yang memicu mode *failsafe* sistem: mematikan semuanya kecuali lampu toilet.

"Jadi," kata Agnes pelan, "seluruh sistem pencahayaan canggih ini pada dasarnya dikendalikan oleh posisi sebuah `<div>` iklan pupuk di situs web teater?"

Brenda tidak menjawab. Dia hanya menatap kosong ke layar, gumaman tentang *refactoring* dan *dependency hell* keluar dari bibirnya.

Di panggung yang gelap gulita, Barnaby Finch tiba-tiba mendapat ilham. "Brilian!" serunya ke dalam kehampaan. "Kegelapan total! Ini adalah pernyataan mendalam tentang kefanaan ketenaran panggung dan kekosongan tepuk tangan! Kita pertahankan! Agnes, catat: pertunjukan berakhir dalam kegelapan total, hanya diterangi oleh cahaya penunjuk arah toilet!"

Pak Henderson tersandung kabel mikrofon dalam gelap. Nyonya Gable mulai meraba-raba mencari kaktusnya. Dan di suatu tempat di server web teater yang terlupakan, sebuah tag `<div>` terus duduk dengan tenang di tempat yang salah, tidak menyadari kekacauan CSS dan krisis pencahayaan yang baru saja ditimbulkannya.

---
**Illustration:** "A frantic theatre technician with wild hair, surrounded by glowing old computer monitors displaying messy CSS code, desperately typing on a yellowed keyboard. On a dimly lit stage below, actors in bizarre costumes look confused as spotlights randomly illuminate props like a potted cactus and a mop bucket instead of them. One single bright spotlight shines directly onto a 'Men's Toilet' sign on an exit door. The style should be comical, slightly exaggerated, and chaotic."