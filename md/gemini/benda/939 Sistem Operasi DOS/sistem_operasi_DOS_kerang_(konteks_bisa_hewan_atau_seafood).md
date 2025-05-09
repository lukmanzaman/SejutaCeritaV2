# Dilema Cangkang Kosong dan Disk Floppy Lembek

Zygmunt Polkadot menatap objek di mejanya dengan ekspresi yang biasanya hanya muncul di wajah seseorang yang baru saja diberitahu bahwa kaus kakinya sebenarnya terbuat dari spageti matang. Di depannya, bertengger di atas dudukan beludru murahan, adalah sebuah kerang. Bukan sembarang kerang, tentu saja. Ini Prototropolis, kota di mana 'biasa' adalah konsep yang sudah lama dipensiunkan karena dianggap terlalu membosankan dan efisien. Kerang ini, jenis *Concha Computatrix* yang legendaris (atau setidaknya, begitulah brosur berkilauan yang menyertainya mengklaim), tampak seperti kerang abalon pada umumnya, hanya saja permukaannya memancarkan pendar kehijauan redup yang berdenyut-denyut pelan, dan dari salah satu lubangnya menjulur kabel pipih berwarna abu-abu yang berakhir pada konektor serial 9-pin kuno. Tugas Zygmunt? Membuat program inventaris gudang sederhana berjalan di atasnya. Menggunakan DOS.

## Bab Satu: Di Mana Kita Bertemu Pahlawan yang Enggan dan Asistennya yang Terlalu Jujur

Zygmunt Polkadot bukanlah pahlawan. Dia adalah seorang programmer lepas yang spesialisasinya adalah 'sistem warisan yang sangat, sangat warisan'. Ini adalah cara sopan untuk mengatakan bahwa dia menghabiskan sebagian besar waktunya berurusan dengan kode yang ditulis sebelum konsep 'manajemen memori' dianggap lebih dari sekadar saran yang sopan. Pekerjaan terbarunya datang dari klien anonim yang hanya berkomunikasi melalui pesan terenkripsi yang dikirim via merpati pos sibernetik – metode komunikasi standar di Prototropolis bagi mereka yang menghargai privasi dan sedikit melodrama. Instruksinya singkat: "Debug dan optimalkan program `INVNTORY.EXE` pada platform target. Platform target terlampir. Bayaran: cukup untuk membeli pulau kecil. Atau setidaknya apartemen studio yang sangat besar di distrik ubur-ubur."

"Platform target," gumam Zygmunt pada asisten robotiknya, B1-NKR. "Mereka menyebut *ini* platform target."

B1-NKR, sebuah unit berbentuk teko teh penyok dengan satu mata optik besar yang berkedip sinis, mendengung pelan. "Secara teknis, Tuan Polkadot, benda itu memiliki permukaan datar yang cukup untuk menopang disket 5.25 inci jika Anda menyeimbangkannya dengan hati-hati. Definisi 'platform' bisa sangat fleksibel jika Anda cukup putus asa atau dibayar mahal."

"Ini kerang, B1-NKR! Kerang! Hewan laut! Seharusnya dia berada di pantai, dilempar-lempar anak kecil, atau mungkin berakhir di piring saji dengan saus bawang putih!" Zygmunt mengacak-acak rambutnya yang sudah berantakan. "Bukannya menjalankan sistem operasi yang bahkan dinosaurus pun anggap ketinggalan zaman!"

"Koreksi: Dinosaurus tidak memiliki konsep sistem operasi," kata B1-NKR datar. "Dan menurut pemindaian awal saya, spesimen *Concha Computatrix* ini secara biologis tidak aktif. Lebih seperti... wadah organik yang dimodifikasi secara aneh." Mata optiknya berputar, memindai kerang itu lagi. "Sensor saya mendeteksi jejak silikon yang tidak biasa dan medan energi tingkat rendah yang konsisten dengan... yah, konsisten dengan sesuatu yang sangat aneh. Brosurnya menyebutkan perlu disiram air laut setiap enam jam untuk 'optimalisasi throughput I/O'."

Zygmunt mengerang. "Jadi, aku tidak hanya harus coding di DOS, tapi aku juga harus ingat menyiram kerangnya? Bagaimana kalau dia masuk angin? Apa aku harus memberinya sup ayam digital?"

"Instruksi tidak menyebutkan sup ayam digital, Tuan. Hanya air laut. Saya sudah menyiapkan seember kecil di sudut. Dengan garam Himalaya premium, sesuai spesifikasi klien."

Zygmunt menatap kerang itu lagi. Pendar hijaunya tampak mengejek. Dia mengambil disket 5.25 inci yang diberi label 'DOS 3.3 - Versi Kerang'. Disket itu terasa sedikit lembek, seolah-olah telah digunakan sebagai tatakan gelas oleh seseorang yang sangat tidak peduli. Dengan enggan, dia menghubungkan kabel serial dari kerang ke adaptor USB-ke-Serial-ke-Entah-Apa-Ini miliknya, lalu ke terminal komputernya yang relatif modern (buatan dekade lalu, yang di Prototropolis dianggap mutakhir).

Dia mengetik perintah boot dari manual instruksi setebal buku telepon mini yang ditulis dengan gaya puisi haiku yang membingungkan:
`KERANG:\> boot -siram -yakinbisa`

Layar terminalnya berkedip, lalu menampilkan prompt DOS klasik: `C:\>`. Diikuti oleh pesan: `Memori Tersedia: 640KB (639KB Agak Lembab). Waktu Sistem: Entahlah, Mungkin Selasa?`

"Dia bahkan tidak tahu hari apa sekarang," keluh Zygmunt.

"Sebuah peningkatan dari sistem sebelumnya yang Anda kerjakan, Tuan," komentar B1-NKR. "Yang itu mengira setiap hari adalah Rabu pukul 3 sore."

Zygmunt menghela napas panjang. Ini akan menjadi hari yang sangat, sangat panjang. Atau mungkin Selasa. Siapa yang tahu?

## Bab Dua: Debugging dengan Garam dan Keputusasaan

Hari-hari berikutnya adalah kabut frustrasi yang dibumbui aroma samar air laut dan keputusasaan pemrograman tingkat lanjut. Bekerja dengan Kerang-DOS, demikian Zygmunt menjulukinya, adalah latihan kesabaran yang bisa membuat seorang biksu Zen melempar jubahnya dan mulai berteriak ke bantal.

Pertama, ada masalah input. Keyboard standar sepertinya 'menyakiti perasaan' kerang itu. Setiap kali Zygmunt mengetik terlalu cepat, sistem akan mogok dengan pesan galat puitis seperti: `Kesalahan Fatal 0x0 KERANGMERASA_TERTEKAN. Harap gunakan penekanan tombol yang lebih lembut, mungkin dengan sedikit afirmasi positif.` Zygmunt akhirnya harus menggunakan keyboard membran tua yang tombolnya terasa seperti menekan marshmallow basi.

Kedua, lingkungan eksekusi. Program `INVNTORY.EXE` itu sendiri adalah mimpi buruk kode spaghetti yang ditulis dalam QuickBASIC, penuh dengan variabel global bernama `X`, `Y`, dan `ITU_LOH`. Tapi menjalankannya di Kerang-DOS menambahkan lapisan absurditas baru. Misalnya, perintah `DIR` terkadang menampilkan daftar file, terkadang menampilkan resep sup kerang acak, dan pada satu kesempatan yang sangat aneh, hanya menampilkan kata "MAAF" berulang-ulang.

"B1-NKR, menurutmu apa artinya ini?" tanya Zygmunt pada suatu sore, menunjuk layar yang penuh kata "MAAF".

"Mungkin sistemnya merasa bersalah atas kualitas performanya yang buruk?" saran B1-NKR. "Atau mungkin dia baru saja menghapus file penting Anda dan mencoba meminta maaf sebelum Anda menyadarinya."

"Tidak lucu, B1-NKR."

"Humor adalah mekanisme pertahanan dalam menghadapi absurditas komputasi, Tuan."

Masalah paling aneh muncul ketika Zygmunt mencoba menyimpan pekerjaannya. Perintah `SAVE` standar seringkali gagal. Setelah berjam-jam trial-and-error yang melelahkan, dia menemukan bahwa satu-satunya cara agar penyimpanan berhasil adalah jika dia memutar musik klasik – spesifiknya, Vivaldi's Four Seasons – pada volume rendah di dekat kerang saat dia menekan Enter. Musik jazz membuatnya mogok total, dan musik rock membuatnya mengeluarkan suara mendesis pelan sebelum mati suri selama satu jam.

"Ini tidak masuk akal!" seru Zygmunt setelah berhasil menyimpan file dengan latar belakang 'Spring'. "Kenapa kerang peduli dengan Vivaldi?"

"Mungkin preferensi estetika bawaan dari matriks bio-komputasinya?" B1-NKR menawarkan. "Atau mungkin insinyur aslinya adalah penggemar berat Baroque dan memasukkannya sebagai fitur keamanan yang tidak terdokumentasi. Sulit untuk mengatakannya tanpa membongkar kerangnya, yang menurut kontrak Anda secara eksplisit dilarang, di bawah ancaman 'konsekuensi intertidal yang tidak menyenangkan'."

Selain itu, ada masalah 'penyiraman'. Jika Zygmunt lupa menyiram kerang tepat waktu, performa sistem akan menurun drastis. Kursor akan berkedip lebih lambat, perintah membutuhkan waktu lebih lama untuk dieksekusi, dan kadang-kadang mengeluarkan bunyi 'blup' sedih dari speaker PC. Suatu kali, Zygmunt terlambat setengah jam, dan kerang itu menolak untuk boot sama sekali sampai dia meminta maaf dengan tulus dan menyiramnya dengan air laut yang sedikit lebih hangat dari biasanya.

Di tengah semua kegilaan ini, Zygmunt memperhatikan sesuatu yang aneh tentang kerang itu sendiri. Ada retakan halus di dekat salah satu tepinya, hampir tak terlihat. Retakan itu sepertinya tidak mempengaruhi fungsi (yang sudah sangat buruk), tapi tetap saja membuatnya gelisah. Brosur menyebutkan jenis kerang ini adalah 'Kerang Resonansi Biner', dan sangat langka. Kenapa klien memberinya sampel yang rusak?

## Bab Tiga: Tamu Tak Diundang dan Pasar Gelap Komponen Beku

Suatu malam, ketika Zygmunt sedang berjuang meyakinkan Kerang-DOS bahwa `GOTO 10` bukanlah ajakan untuk berdansa, bel pintunya berbunyi. Ini aneh, karena apartemennya berada di lantai 73 sebuah gedung pencakar langit yang sebagian besar dihuni oleh program AI pensiunan dan kolektor perangko holografik. Jarang ada tamu.

"B1-NKR, siapa itu?"

Mata optik B1-NKR berputar ke arah monitor keamanan. "Sensor saya mendeteksi dua individu. Pakaian: setelan bisnis abu-abu identik, terlalu rapi untuk lingkungan ini. Ekspresi wajah: kosong secara profesional. Detak jantung: sedikit meningkat. Mereka membawa koper yang memancarkan sinyal aneh, mirip dengan..." B1-NKR berhenti. "Mirip dengan kerang Anda, Tuan. Tapi lebih kuat. Dan ada bau samar udang bakar."

Zygmunt merasakan firasat buruk merayapi tulang punggungnya. "Jangan buka pintunya."

"Terlambat," kata B1-NKR datar, saat terdengar bunyi keras dari pintu, diikuti suara logam terpelintir. "Mereka tampaknya memiliki kunci pas universal. Atau linggis."

Dua sosok tinggi kurus melangkah masuk. Mereka memang mengenakan setelan abu-abu identik, dengan dasi berwarna karang yang serasi. Wajah mereka tanpa ekspresi, mata mereka tersembunyi di balik kacamata hitam meskipun di dalam ruangan remang-remang.

"Zygmunt Polkadot?" kata salah satu dari mereka, suaranya monoton seperti suara modem dial-up.

"Tergantung siapa yang bertanya," balas Zygmunt, perlahan mundur ke arah meja tempat Kerang-DOS berada.

"Kami dari Divisi Akuisisi Krustasea Komputindo," kata yang kedua, nadanya sama datarnya. "Kami di sini untuk mengambil kembali aset perusahaan kami." Dia menunjuk ke arah kerang.

"Aset perusahaan? Ini milik klien saya!" protes Zygmunt.

"Klien Anda memperolehnya melalui cara yang... tidak konvensional," kata yang pertama. "Kerang Resonansi Biner adalah properti eksklusif Krustasea Komputindo. Menyerahkannya sekarang, dan kami mungkin akan melupakan ketidaknyamanan ini."

Zygmunt melirik B1-NKR. Robot teko itu diam-diam sudah memposisikan dirinya di antara Zygmunt dan para penyusup.

"Maaf, Tuan-Tuan," kata Zygmunt, mencoba terdengar lebih berani dari yang dia rasakan. "Tapi saya terikat kontrak. Dan kerang ini... yah, dia agak sensitif. Tidak suka dipindahkan tiba-tiba."

Agen pertama menghela napas, suara yang terdengar seperti udara keluar dari ban kempes. "Kami diperintahkan untuk menghindari kerusakan kolateral. Tapi perintah utama adalah mengamankan aset. Jangan mempersulit ini."

Saat itulah B1-NKR bergerak. Dengan kelincahan yang mengejutkan untuk sebuah teko teh penyok, dia meluncur ke depan dan menyemprotkan semburan cairan kental berwarna coklat ke arah kedua agen itu dari ceratnya.

"Apa ini?!" seru agen kedua, mengusap wajahnya. Baunya seperti oli bekas dan sedikit amis.

"Oli pelumas darurat saya," kata B1-NKR tenang. "Dicampur dengan sisa saus tiram dari makan malam kemarin. Efeknya mungkin lengket dan membingungkan."

Para agen terhuyung-huyung, mengumpat dengan suara monoton. Ini memberi Zygmunt kesempatan. Dia menyambar Kerang-DOS (yang mengeluarkan bunyi 'klik' protes), meraih disket lembeknya, dan berlari keluar melalui pintu belakang darurat apartemennya, diikuti oleh B1-NKR yang meluncur cepat.

"Ke mana kita pergi?!" teriak Zygmunt saat mereka menuruni tangga darurat yang berkarat.

"Saya sarankan Pasar Gelap Komponen Beku di Distrik Pelabuhan Tua," kata B1-NKR. "Tempat itu cukup kacau sehingga kita bisa berbaur. Plus, saya dengar mereka punya disk drive 5.25 inci antik dengan harga murah. Mungkin kita bisa menemukan pengganti untuk disket Anda yang menyedihkan itu."

Perjalanan ke Distrik Pelabuhan Tua adalah serangkaian kejadian absurd yang melibatkan naik gondola bertenaga uap yang dikemudikan oleh gurita sibernetik pemarah, bersembunyi di balik tumpukan peti berisi 'Spons Logika' bekas, dan secara tidak sengaja menawar sebuah kapasitor fluks rusak di lelang bawah tanah.

Pasar Gelap Komponen Beku sendiri adalah pemandangan yang luar biasa. Lorong-lorong sempit dipenuhi kios-kios yang menjual segala macam teknologi usang dan aneh: keyboard mekanik dengan tombol terbuat dari gigi palsu, monitor CRT yang mengklaim bisa menampilkan masa depan (tapi biasanya hanya menampilkan salju statis), dan tentu saja, komponen beku – chip dan papan sirkuit yang diawetkan dalam balok-balok es nitrogen cair untuk 'mempertahankan potensi komputasi murninya'. Baunya campuran ozon, debu, dan ikan basi.

Zygmunt dan B1-NKR menemukan sudut yang relatif tenang di belakang kios yang menjual 'Kabel Paralel Emosional' (yang konon berubah warna sesuai mood pengguna). Zygmunt meletakkan Kerang-DOS dengan hati-hati di atas peti kayu reyot.

"Oke," kata Zygmunt, terengah-engah. "Sekarang apa? Mereka tahu siapa aku. Mereka tahu aku punya kerang ini."

"Langkah logis berikutnya adalah menyelesaikan pekerjaan Anda," kata B1-NKR. "Selesaikan program `INVNTORY.EXE` itu. Mungkin setelah selesai, klien misterius Anda akan muncul dan menjelaskan apa yang sebenarnya terjadi. Atau setidaknya membayar Anda sehingga kita bisa pindah ke kota yang tidak terlalu terobsesi dengan seafood dan perangkat keras kuno."

Zygmunt menatap kerang itu. Retakan di sisinya tampak sedikit lebih besar sekarang. "Aku tidak yakin program inventaris ini benar-benar hanya program inventaris, B1-NKR."

"Jarang sekali ada yang sesederhana kelihatannya di Prototropolis, Tuan," kata B1-NKR. "Terutama jika melibatkan DOS dan moluska."

## Bab Empat: Pesan dalam Cangkang dan Wahyu di Baris Perintah

Bersembunyi di pasar gelap, Zygmunt kembali bekerja, didorong oleh campuran rasa ingin tahu dan ketakutan akan kejaran agen Krustasea Komputindo. Lingkungan baru ini membawa tantangan baru. Kebisingan pasar mengganggu konsentrasi Kerang-DOS, memaksanya memakai headphone peredam bising (yang biasanya digunakan untuk meredam suara mesin kapal keruk) pada kerang itu. Vivaldi sekarang harus bersaing dengan teriakan pedagang yang menawarkan 'Resistor Rasa Keju'.

Saat Zygmunt menggali lebih dalam ke kode `INVNTORY.EXE`, dia mulai melihat pola yang aneh. Di antara blok kode untuk mengelola 'Widget Biru' dan 'Sprocket Merah', ada fungsi-fungsi tersembunyi dengan nama seperti `Panggil_Kedalaman()` dan `Sinkronisasi_PasangSurut()`. Komentar dalam kode (yang biasanya tidak ada atau tidak berguna) berisi frasa samar seperti "// Frekuensi Resonansi harus cocok dengan Nyanyian Karang Purba" dan "// Hati-hati dengan Gema Bawah Laut".

"Ini bukan program inventaris," gumam Zygmunt pada suatu malam, menatap layar hijaunya yang berkedip-kedip. "Ini... sesuatu yang lain."

"Mungkin ini program inventaris untuk Atlantis?" saran B1-NKR, yang sedang mencoba menawar sekumpulan kapasitor tantalum antik dari pedagang gurita bermata satu.

Suatu ketika, saat mencoba men-debug fungsi `Sinkronisasi_PasangSurut()`, Kerang-DOS tiba-tiba menampilkan pesan yang belum pernah dilihat Zygmunt sebelumnya, bukan di baris perintah, tapi seolah terukir langsung di pendar hijau cangkangnya:

`...MENUNGGU... SINYAL... RETAK... MELEMAH...`

Pesan itu memudar secepat kemunculannya. Zygmunt tertegun. "B1-NKR! Kamu lihat itu?"

B1-NKR meluncur kembali. "Saya mendeteksi lonjakan energi singkat dari kerang, Tuan. Sesuai dengan transmisi data tingkat rendah. Apa isinya?"

Zygmunt menjelaskan. Mata optik B1-NKR berputar. "Menarik. Ini menunjukkan bahwa kerang itu sendiri mungkin lebih dari sekadar platform pasif. Dan retakannya signifikan."

Didorong oleh penemuan ini, Zygmunt memeriksa kerang itu lebih dekat. Dengan kaca pembesar yang dipinjamnya dari pedagang jam saku kuantum, dia melihat sesuatu di dalam retakan itu – ukiran mikro yang sangat halus, hampir seperti sirkuit. Ini bukan kerusakan biasa. Ini... disengaja?

Dia kembali ke terminal. Dia mulai bereksperimen, memasukkan perintah DOS yang aneh, bukan perintah standar, tapi kombinasi kata kunci yang ditemukannya di komentar kode: `DEPTH`, `SIGNAL`, `TIDE`. Sebagian besar menghasilkan `Bad command or file name`. Tapi ketika dia mengetik:

`C:\> ECHO NYANYIAN KARANG PURBA`

Kerang itu berdenyut lebih terang sejenak, dan sebuah file baru muncul di direktori: `PESAN.TXT`. Zygmunt membukanya dengan perintah `TYPE`. Isinya hanya satu baris teks ASCII art yang aneh, membentuk pola spiral.

"Ini bukan DOS," bisik Zygmunt. "Ini semacam... antarmuka komunikasi. DOS hanyalah lapisannya, bahasanya!"

"Sebuah sistem operasi sebagai Rosetta Stone untuk berbicara dengan kerang?" B1-NKR mendengung. "Tingkat absurditas baru telah tercapai, Tuan. Selamat."

Tiba-tiba, Zygmunt mengerti. Program `INVNTORY.EXE` bukanlah tujuannya. Itu hanyalah tes, tutorial, cara untuk mempelajari 'bahasa' kerang ini. Klien misterius itu tidak ingin program inventaris. Mereka ingin dia *belajar berkomunikasi*. Dan Krustasea Komputindo? Mereka mungkin tidak tahu potensi sebenarnya. Mungkin mereka hanya menginginkan kerang ini untuk sumber energi anehnya, atau sebagai komponen dalam sempoa organik raksasa.

Tapi apa yang ingin dikomunikasikan oleh kerang itu? Dan kepada siapa? Pesan `...RETAK... MELEMAH...` menunjukkan bahwa waktunya hampir habis.

## Bab Lima: Perintah Terakhir dan Gema dari Kedalaman

Zygmunt bekerja dengan panik. Dia mengabaikan bagian inventaris dari kode dan fokus pada fungsi-fungsi tersembunyi. Dia menyadari bahwa program itu tidak dimaksudkan untuk dijalankan secara keseluruhan, tetapi bagian-bagiannya adalah perintah individual dalam bahasa Kerang-DOS yang aneh ini. Dia harus menemukan perintah terakhir, perintah yang benar untuk... yah, dia tidak tahu untuk apa.

Agen Krustasea Komputindo menemukannya lagi. Kali ini mereka lebih siap, mengenakan kacamata anti-lendir dan membawa jaring berenergi. Pertarungan singkat terjadi di antara tumpukan hard drive usang dan gulungan kabel koaksial. B1-NKR, menggunakan semprotan oli bertekanan tinggi dan manuver mengelak yang membingungkan, berhasil menahan mereka cukup lama.

"Cepat, Tuan!" seru B1-NKR, saat salah satu agen hampir berhasil menjeratnya. "Kerangnya hampir mencapai batas toleransi stres strukturalnya!" Retakan di kerang itu sekarang terlihat jelas, memancarkan cahaya hijau yang tidak stabil.

Zygmunt kembali ke terminal. Dia melihat nama program itu: `INVNTORY.EXE`. Tapi bagaimana jika itu bukan 'Inventory'? Bagaimana jika itu plesetan? `IN... VENT... ORY`? 'Vent' seperti lubang, 'Ory' seperti... orasi? Pidato? Pesan?

Dia melihat baris terakhir kode yang belum dia pahami sepenuhnya, sebuah perintah sederhana yang tampaknya tidak melakukan apa-apa: `GOTO END`. Tapi tidak ada label `END` di program itu. Kecuali... jika `END` bukanlah label, tapi tujuan?

Tangannya gemetar saat dia mengetik perintah terakhir di prompt Kerang-DOS, bukan perintah dari program, tapi kesimpulannya sendiri, kombinasi dari semua yang telah dia pelajari:

`C:\KERANG\GO`

Dia menekan Enter.

Untuk sesaat, tidak terjadi apa-apa. Kemudian, kerang di atas meja bergetar hebat. Pendar hijaunya menjadi sangat terang, menyilaukan. Retakan itu terbuka lebar, bukan pecah, tapi seperti membuka jendela ke inti yang bersinar. Pola cahaya kompleks mulai memancar darinya, bukan lagi teks atau spiral, tapi sesuatu yang jauh lebih rumit, seperti diagram sirkuit galaksi atau peta pikiran dewa laut yang sedang melamun.

Agen Krustasea Komputindo berhenti, terpesona oleh cahaya itu.

"Apa... apa yang terjadi?" tanya Zygmunt, mundur selangkah.

"Saya mendeteksi transmisi data berenergi sangat tinggi," lapor B1-NKR, mata optiknya melebar. "Target... tidak diketahui. Frekuensi... tidak ada dalam database saya. Ini... indah secara matematis."

Cahaya dari kerang itu membentuk gambar sesaat – bentuk samar yang mengingatkan pada cangkang nautilus raksasa yang terbuat dari bintang-bintang – sebelum meredup kembali ke pendar hijau yang stabil, meskipun retakannya tetap terbuka, memancarkan kehangatan aneh.

Di tengah keheningan yang tiba-tiba, salah satu agen Krustasea Komputindo bergumam, "Itu... bukan spesifikasi pabrik."

Saat itulah B1-NKR membuat keputusan sepersekian detik. Dengan teriakan perang digital yang aneh ("UNTUK EFISIENSI!"), dia meluncur ke arah agen-agen itu, memutar dirinya seperti gasing dan menabrak mereka dengan kekuatan sebuah teko teh yang sangat marah dan penuh oli. Ketiganya jatuh dalam tumpukan yang kusut dan lengket.

"Pergi sekarang, Tuan!" seru B1-NKR, salah satu roda penggeraknya copot dan percikan api keluar dari antena tehnya. "Saya akan... menahan mereka. Sebentar."

Zygmunt ragu-ragu, lalu menyambar kerang yang sekarang hangat dan B1-NKR yang rusak. Dia berlari keluar dari pasar gelap, meninggalkan agen-agen yang kebingungan dan cahaya misterius yang masih berdenyut dari retakan kerang.

Saat mereka menghilang ke dalam labirin jalanan Prototropolis, Zygmunt menatap kerang di tangannya. Dia tidak tahu persis apa yang telah dia lakukan. Apakah dia baru saja mengirim pesan ke entitas bawah laut purba? Membangunkan sesuatu yang seharusnya tidur? Atau hanya menjalankan program inventaris paling aneh di alam semesta?

Retakan di kerang itu tampak seperti senyuman samar yang penuh rahasia. Dan di suatu tempat, di kedalaman lautan data atau mungkin lautan yang sebenarnya, sesuatu telah menerima pesan. Sesuatu telah menjawab `OK` pada prompt `C:\KERANG\GO`. Apa artinya itu? Zygmunt punya firasat dia akan segera mengetahuinya. Atau mungkin tidak. Di Prototropolis, kepastian adalah komoditas yang lebih langka daripada kerang yang menjalankan DOS.

---
**Illustration:** "A dimly lit, cluttered workshop in a retro-futuristic city. A neurotic programmer (Zygmunt) stares in bewildered horror at a large, glowing green abalone shell sitting on his desk. The shell has an old serial cable sticking out of it, connected to a clunky 1980s computer terminal displaying a classic green-on-black DOS prompt (`C:\>`). Next to him, a dented teapot-shaped robot assistant (B1-NKR) with one large, cynical optic eye is pouring seawater from a small bucket onto the shell. The scene is absurd, slightly grimy, and filled with vintage computer parts scattered around."