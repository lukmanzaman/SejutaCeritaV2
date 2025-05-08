# Hari Libur Butuh Penataan Ulang

## Kegelisahan Seorang Ahli Tata Letak Digital

Budi Santoso adalah pria yang hidupnya diatur oleh logika. Bukan logika filosofis yang rumit tentang keberadaan atau makna hidup, melainkan logika biner yang lebih sederhana: benar atau salah, 1 atau 0, `<div>` terbuka atau `<div>` tertutup. Sebagai seorang *front-end developer* handal, dunianya adalah dunia HTML yang terstruktur rapi dan CSS yang elegan, tempat setiap elemen duduk manis di tempatnya sesuai perintah. Kekacauan visual adalah musuh bebuyutannya. Margin yang salah satu piksel bisa membuatnya terjaga di malam hari.

Maka, bisa dibayangkan betapa tersiksanya Budi ketika ia menatap kalender dinding di dapurnya suatu Senin pagi. Bukan kalender digital canggih di layarnya, melainkan kalender kertas murah bergambar pemandangan air terjun generik yang didapat gratis dari toko bangunan langganannya. Masalahnya bukan pada gambar air terjunnya (meskipun Budi merasa komposisinya agak *off-center*), melainkan pada penandaan tanggal merah.

Sebuah kotak merah terang menandai hari Rabu minggu itu. Hari Kejepit Nasional (Harkitnas), sebuah perayaan yang asal-usulnya bahkan sudah dilupakan oleh Wikipedia, jatuh tepat di tengah minggu kerja. Bagi Budi, ini bukan sekadar hari libur tambahan. Ini adalah bencana *layout*. Sebuah elemen `<div>` merah menyala yang diletakkan sembarangan di tengah grid mingguan yang seharusnya mengalir mulus. "Ini properti `float`-nya pasti salah," gumamnya sambil mengaduk kopi tanpa gula (gula dianggapnya sebagai *bloatware* nutrisi). "Atau mungkin `display: block;` padahal seharusnya `inline-block` agar tidak mengganggu *flow* elemen lain."

Kegelisahannya tidak berhenti di situ. Semakin ia menatap kalender itu, semakin banyak 'bug' yang ia temukan. Kenapa Hari Pembaruan Perangkat Lunak Nasional (yang jelas-jelas penting bagi orang seperti Budi) tidak libur, sementara Hari Apresiasi Lumut Sedunia (yang ia yakini hanya dirayakan oleh para ahli botani eksentrik dan lumut itu sendiri) justru tanggal merah? Inkonsistensi ini, baginya, setara dengan menggunakan tag `<font>` yang sudah usang di tengah kode HTML5 yang modern. Tidak bisa dimaafkan.

"Sistem penanggalan ini butuh *refactoring*," putusnya. "Seseorang harus menjelaskan konsep *specificity* dan *inheritance* pada mereka yang bertanggung jawab atas kekacauan ini." Dan Budi memutuskan, orang itu adalah dirinya.

## Menghadapi Sumber Kode Kalender Nasional

Setelah melalui labirin birokrasi yang lebih rumit dari *nested callback* JavaScript, Budi akhirnya berhasil mendapatkan jadwal pertemuan dengan entitas misterius bernama Kepala Bagian Penentuan Hari Libur Nasional, atau disingkat Kabag PenHariLibNas. Kantornya terletak di sebuah gedung pemerintah tua yang sepertinya dirancang oleh seseorang yang percaya bahwa sudut siku-siku adalah manifestasi kejahatan.

Ruangan Pak Jatmiko, sang Kabag, adalah perpaduan antara kantor pejabat, toko barang antik, dan tempat praktik dukun modern. Di satu sisi dinding tergantung kalender Jawa kuno berukuran raksasa, di sisi lain diagram astrologi yang rumit dengan panah-panah menunjuk ke tanggal-tanggal tertentu. Di mejanya, di antara tumpukan map berwarna pastel dan stoples berisi batu akik, terdapat sebuah bola kristal (yang Budi curigai hanya *screensaver* 3D yang berjalan di tablet tersembunyi) dan miniatur Candi Borobudur yang berfungsi sebagai tempat pensil.

Pak Jatmiko sendiri adalah seorang pria paruh baya dengan kumis tebal yang ujungnya melengkung ke atas, seolah-olah menentang gravitasi (atau mungkin hanya diberi banyak *hairspray*). Ia menyambut Budi dengan senyum ramah yang menyiratkan bahwa ia tahu rahasia alam semesta tapi tidak akan memberitahukannya padamu kecuali kamu membawa sesajen yang tepat.

Budi, dengan laptop dan proyektor mini, memulai presentasinya. Ia mencoba menjelaskan analogi CSS dengan hati-hati. "Jadi, Pak, anggap saja satu tahun itu adalah sebuah halaman web, `<body>`. Setiap bulan adalah sebuah `section`, dan setiap hari adalah `div` kecil di dalamnya. Tanggal merah ini, seperti elemen yang ingin kita tonjolkan, perlu *styling* khusus. Tapi penempatannya saat ini, seperti Harkitnas di hari Rabu, itu seperti menggunakan `position: absolute;` tanpa koordinat yang jelas. Mengganggu alur dokumen!"

Pak Jatmiko mengangguk-angguk pelan, matanya menyipit seolah sedang menerima wangsit. "Ah, CSS... *Cascading Style Sheets*... Lembaran Gaya Bertingkat," ucapnya dengan nada berwibawa. "Saya pernah dengar. Itu yang bisa membuat tulisan berjalan di layar komputer, kan? Seperti mantra digital?"

Budi menghela napas. "Bukan, Pak. CSS itu untuk mengatur tampilan. Misalnya, kita punya aturan umum, `p { color: black; }`, semua paragraf hitam. Tapi jika ada aturan lebih spesifik, `.important { color: red; }`, paragraf dengan kelas 'important' akan jadi merah. Ini namanya *specificity*. Seharusnya, aturan hari libur juga begitu. Ada aturan dasar, tapi ada pengecualian yang logis, bukan acak." Budi menunjuk properti `float: left;` di slide-nya. "Ini contoh properti untuk membuat elemen 'mengambang' ke kiri, agar tidak mengganggu elemen setelahnya."

Pak Jatmiko manggut-manggut lagi. "Mengambang... Menarik. Seperti energi positif yang harus dibiarkan mengalir bebas?" Ia menoleh ke sekretarisnya, Ibu Ratna, yang sedang sibuk memilah dokumen berdasarkan warna stabilo yang digunakan, mengabaikan isinya. "Ratna, catat! Prinsip 'mengambang' dari CSS. Mungkin ini kunci keseimbangan kosmik kalender kita!"

Budi merasa ada kesalahpahaman fundamental di sini, tapi Pak Jatmiko sudah terlihat begitu antusias. "Jadi, Pak Budi," kata Pak Jatmiko, mencondongkan tubuhnya ke depan, "dengan CSS ini... bisakah kita, katakanlah, membuat hari Senin terasa lebih pendek? Atau mungkin menambahkan 'margin negatif' antara Sabtu dan Minggu agar akhir pekan terasa lebih menyatu?"

## Ketika Styling Menjadi Malapetaka

Beberapa minggu kemudian, Indonesia diguncang oleh pengumuman mendadak: Revisi Kalender Nasional Berbasis Prinsip CSS. Pak Jatmiko, dengan bangga, mengumumkan di konferensi pers (yang latarnya dihiasi diagram *wireframe* kalender yang tampak seperti digambar oleh anak TK yang baru belajar CorelDraw) bahwa berkat masukan dari 'ahli tata letak waktu', kalender nasional kini lebih 'dinamis', 'responsif', dan 'seimbang secara energetik'.

Hasilnya adalah kekacauan absolut.

Hari Buruh tiba-tiba 'mengambang' ke hari Kamis pertama bulan Mei, karena menurut Pak Jatmiko, `float: left;` berarti harus ada di kolom paling kiri yang tersedia setelah awal bulan. Hari Kemerdekaan, karena dianggap 'elemen penting' dengan *specificity* tinggi, diberi `padding` ekstra dua hari libur di sekelilingnya, menyebabkan tiga hari kerja hilang begitu saja di bulan Agustus. Yang paling parah, untuk menerapkan 'margin negatif' demi menyatukan akhir pekan, hari Sabtu terakhir di beberapa bulan dihapus sepenuhnya dari kalender, langsung melompat dari Jumat ke Minggu. Orang-orang yang lahir pada hari Sabtu itu secara teknis tidak pernah berulang tahun lagi.

Kantor-kantor lumpuh. Sistem penggajian error. Aplikasi kalender di ponsel seluruh negeri mengalami *crash* massal. Para pekerja kantoran berdiri bingung di depan gedung mereka, tidak yakin apakah hari itu mereka seharusnya bekerja atau menikmati 'margin negatif'.

Budi Santoso, sang 'ahli tata letak waktu', mendadak menjadi orang paling dicari di republik ini, bukan oleh polisi, tapi oleh gerombolan ibu-ibu arisan yang jadwal kumpulnya kacau balau dan para pegawai pabrik yang bonus lemburnya hilang karena 'optimasi flow'.

## Debugging Kalender Nasional

Dalam kepanikannya, Budi menyadari hanya ada satu cara untuk memperbaiki ini. Ia kembali menemui Pak Jatmiko, kali ini tidak membawa laptop, tapi sebuah buku tipis berjudul "Feng Shui untuk Pemula".

"Pak Jatmiko," Budi memulai dengan hati-hati, "setelah saya pelajari lebih dalam, ternyata 'styling' kalender yang lama itu sudah memiliki 'keseimbangan lima elemen' yang luar biasa. Penempatan tanggal merah di tengah minggu, seperti Harkitnas, itu ibarat 'elemen air' di tengah 'elemen kayu', menciptakan harmoni..." Budi terus mengoceh tentang arah mata angin, chi positif, dan naga pelindung kalender, semua omong kosong yang ia rangkai dari membaca cepat artikel di internet.

Ajaibnya, Pak Jatmiko mengangguk setuju. "Benar juga! Saya tidak mempertimbangkan aliran chi! Waduh, hampir saja saya merusak tatanan kosmik!" Ia segera mengadakan rapat darurat dengan Dewan Tetua Penentu Hari Libur (yang ternyata memang hanya sekumpulan pensiunan yang mangkal di pos ronda sambil main gaple) dan memutuskan untuk membatalkan Revisi Kalender Berbasis CSS.

Kalender nasional kembali ke 'styling' lamanya yang agak berantakan tapi setidaknya bisa diprediksi. Budi kembali ke dunianya yang terstruktur, merapikan `<div>` dan menyempurnakan *border-radius*. Namun, kini setiap kali ia melihat tanggal merah yang 'tidak logis' di kalender, ia tidak lagi merasa frustrasi. Ia hanya tersenyum tipis, membayangkan Pak Jatmiko sedang berkonsultasi dengan bola kristalnya, memastikan 'energi positif' hari libur tidak 'mengambang' ke tempat yang salah. Beberapa bug, Budi menyimpulkan, mungkin memang fitur alam semesta yang tidak perlu di-patch.

---
**Illustration:** "A frantic-looking office worker (Budi) desperately trying to explain CSS code on a laptop to a confused, mystical-looking old bureaucrat (Pak Jatmiko) in an office cluttered with astrological charts, crystals, and ancient calendars. The bureaucrat is pointing excitedly at a `float: left;` property on the screen, while outside the window, calendar pages are chaotically flying around the city like confused pigeons. Style: humorous cartoon, absurd, slightly surreal."