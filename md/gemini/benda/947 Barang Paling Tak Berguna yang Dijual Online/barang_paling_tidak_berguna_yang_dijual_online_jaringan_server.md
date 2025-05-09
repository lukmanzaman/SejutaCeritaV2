# Kegagalan Sistematis Kaus Kaki Berlubang

## Kopi, Kaktus, dan Kode Kesalahan Puitis

Gondo Pangaribuan memulai harinya seperti kebanyakan hari lainnya di Divisi Pemeliharaan Infrastruktur Jaringan Inti Sektor 7C, KoneksiNusantara Prima Utama Megah (KNPUM)—sebuah nama yang megah untuk sebuah bangunan beton abu-abu yang diisi dengan rak-rak server berdengung dan orang-orang yang tampak sama lelahnya dengan kabel *ethernet* yang menjuntai dari langit-langit. Rutinitas paginya melibatkan tiga tahap krusial: pertama, selamat dari lift yang memiliki kecenderungan aneh untuk berhenti di antara lantai 6 dan 8 hanya untuk memainkan melodi lift jazz yang menyayat hati; kedua, membuat kopi instan di pantry dengan rasio air-kopi yang secara ilmiah dirancang untuk memaksimalkan kewaspadaan sambil meminimalkan kenikmatan; ketiga, menyapa Sutrisno.

Sutrisno adalah kaktus. Lebih spesifik lagi, *Gymnocalycium mihanovichii* var. *friedrichii*, meskipun Gondo hanya memanggilnya Sutrisno. Kaktus itu duduk dengan tenang di sudut mejanya yang dilaminasi motif kayu palsu, dalam pot terakota kecil yang retak di satu sisi. Gondo yakin Sutrisno adalah pendengar yang baik, terutama karena kaktus tidak pernah menyela atau menawarkan solusi yang jelas tidak akan berhasil seperti, "Sudah coba di-*restart*?" Gondo sering berbagi keluh kesahnya tentang fluktuasi voltase, *patch update* yang gagal, dan misteri mengapa mesin penjual otomatis di lorong selalu kehabisan minuman soda rasa sarsaparila kesukaannya. Sutrisno, dengan kebijaksanaan kaktusnya yang diam, hanya berdiri di sana, tampak berpikir keras (atau mungkin hanya melakukan fotosintesis).

Hari ini, ada aura ketidaknyamanan tambahan yang melayang di udara kantor, bercampur dengan aroma samar desinfektan beraroma pinus dan keputusasaan teknis yang samar. Server-server utama KNPUM—mesin-mesin perkasa yang seharusnya menjadi tulang punggung digital bangsa, atau setidaknya memungkinkan jutaan orang menonton video kucing lucu secara bersamaan—mengalami *lag* yang aneh. Bukan *lag* biasa yang bisa disalahkan pada kabel bawah laut yang digigiti hiu bosan atau *intern* yang salah mencabut steker. Ini adalah *lag* yang halus, licik, seperti dengungan nyamuk di telinga saat kau mencoba tidur. Performanya menurun sekitar 7,34%, angka yang cukup kecil untuk tidak memicu alarm merah darurat, tetapi cukup besar untuk membuat para *sysadmin* seperti Gondo merasa gatal di tempat yang tidak bisa digaruk.

"Pagi, Gondo," suara Bu Retno Wulandari, Manajer Departemen Server Lantai 7, memecah keheningan relatif. Bu Retno adalah wanita paruh baya dengan obsesi pada tiga hal: efisiensi birokrasi (yang ironisnya sering memperlambat segalanya), tanaman hias (kantornya tampak seperti hutan mini yang terorganisir dengan rapi), dan arisan departemen (yang jadwalnya lebih dijaga ketat daripada akses ke *root server*).

"Pagi, Bu," jawab Gondo, mencoba menyembunyikan fakta bahwa dia sedang mempertimbangkan apakah Sutrisno akan menghargai sedikit sisa kopi instannya. "Ada perkembangan soal kelambatan sistem, Bu?"

Bu Retno menyirami tanaman sirih gading di dekat jendela dengan ketelitian seorang ahli bedah saraf. "Gondo," katanya, nadanya tenang seperti permukaan danau sebelum badai meteor, "sistem kita ini seperti anggrek bulan. Butuh perawatan, perhatian, dan keseimbangan. Ada sesuatu yang mengganggu keseimbangannya. Seperti... mungkin kutu putih, tapi dalam bentuk digital."

Gondo mengerjap. Metafora berkebun Bu Retno seringkali membutuhkan upaya decoding mental yang setara dengan memecahkan Enigma menggunakan sendok garpu. "Jadi... kita punya kutu putih digital, Bu?"

"Mungkin," Bu Retno menghela napas, memandangi daun sirih gading dengan penuh kasih sayang. "Atau mungkin kelembaban udaranya kurang pas. Coba kamu periksa lagi *log*-nya, Gondo. Cari anomali. Sesuatu yang... tidak pada tempatnya. Seperti gulma di taman server kita."

Gondo mengangguk pasrah. Memeriksa *log* server KNPUM adalah tugas yang monumental. Log tersebut dihasilkan dengan kecepatan yang membuat air terjun Niagara tampak seperti keran bocor, dan isinya seringkali sama membingungkannya. Pesan *error*-nya, hasil karya seorang *programmer* eksentrik yang dipecat karena mencoba mengganti suara *startup* Windows dengan rekaman suara paus bungkuk, seringkali lebih puitis daripada informatif. Gondo pernah menemukan *error* "Kode 503: Pelayan sedang merenung, coba lagi saat tercerahkan" dan favorit pribadinya, "Kode 418: Aku teko, pendek dan gempal. Ini gagangku, ini ceratku. (Dan aku tidak bisa menyajikan kopimu)."

Sambil menyesap kopi instan yang rasanya seperti harapan yang pupus, Gondo mulai menggali tumpukan data digital. Dia menyaring *timestamp*, alamat IP, permintaan protokol, dan sesekali berhenti untuk membaca pesan *error* yang sangat aneh hanya untuk hiburan semata. Dia menghabiskan beberapa jam berikutnya dalam kabut angka dan kode heksadesimal, matanya perih, otaknya terasa seperti bubur oatmeal dingin. Sutrisno di sudut meja tampak bersimpati dalam diamnya yang berduri.

## Lapakiya Titik Kom dan Misteri Sisir Botak

Di tengah lautan data yang monoton, sesuatu menarik perhatian Gondo. Sebuah pola aneh. Lonjakan *traffic* yang tidak biasa, selalu terjadi antara pukul 02:00 dan 04:00 dini hari, berasal dari serangkaian alamat IP yang tampaknya acak tetapi selalu mengarah ke satu domain tujuan yang tidak dikenal: `Lapakiya.kom`. Nama itu terdengar ganjil, seperti gabungan antara "lapak" dan "iya kali?". Penasaran, Gondo mengetikkan alamat itu ke perambannya, melewati selusin peringatan keamanan internal KNPUM yang dirancang untuk mencegah karyawan mengakses apa pun yang lebih menarik daripada spreadsheet.

Situs yang muncul di layarnya membuat Gondo mengerjap lagi, kali ini karena ketidakpercayaan murni. Lapakiya.kom bukanlah situs gelap atau jaringan peretas canggih yang menyedot sumber daya server. Itu adalah... toko online. Tapi bukan sembarang toko online.

Tata letaknya sederhana, bahkan terkesan kuno, dengan skema warna hijau limau dan oranye terbakar yang menyakitkan mata. Tetapi produk yang dijualnya adalah puncak absurditas. Kategori teratas termasuk: "Alat Rumah Tangga yang Secara Filosofis Dipertanyakan", "Aksesoris Fesyen untuk Dilema Eksistensial Ringan", dan "Elektronik yang Mungkin Berfungsi".

Gondo menelusuri daftar produk dengan mulut sedikit terbuka:
*   **Sisir Khusus Kepala Plontos:** "Rasakan sensasi menyisir tanpa rambut! Gigi sisir ultra-halus kami dirancang untuk memijat kulit kepala dengan lembut, memberikan ilusi rambut tebal dan sehat. Garansi anti kusut seumur hidup!" Harganya? Rp 250.000.
*   **Penghangat Cangkir Kopi Bertenaga Hamster:** "Manfaatkan energi kinetik alami teman pengerat Anda! Cukup masukkan hamster (dijual terpisah) ke dalam roda generator mini, dan saksikan cangkir Anda tetap hangat secara berkelanjutan. Instruksi perakitan tersedia dalam bahasa Klingon standar dan Jawa Kromo Inggil." Harga: Rp 499.000 (hamster dan kamus Klingon tidak termasuk).
*   **Kaos Kaki Pra-Berlubang (Set Isi 5 Pasang):** "Hemat waktu dan tenaga! Kami telah menyediakan lubang-lubang strategis di area jempol dan tumit untuk ventilasi maksimal dan gaya *vintage* instan. Tersedia dalam berbagai tingkat kelubangan: 'Baru Dipakai Sekali', 'Favorit Mingguan', dan 'Warisan Keluarga'." Harga: Rp 75.000.
*   **Aplikasi Seluler "Pendeteksi Keheningan v2.0":** "Merasa kesepian? Aplikasi revolusioner kami akan memonitor tingkat kebisingan sekitar Anda. Jika terlalu sunyi selama lebih dari 5 menit, notifikasi 'TING!' yang memekakkan telinga akan mengingatkan Anda bahwa keheningan itu ada. Fitur premium: pilihan suara notifikasi (klakson truk, bayi menangis, alarm kebakaran)." Harga: Gratis (dengan iklan pop-up setiap 30 detik).
*   **Batu Peliharaan Virtual (Edisi Andesit):** "Adopsi sebongkah batu digital yang setia! Tidak perlu diberi makan, tidak perlu diajak jalan-jalan. Hanya perlu *update software* keamanan mingguan untuk melindunginya dari *malware* geologis. Membutuhkan koneksi internet konstan." Harga: Rp 150.000 + biaya langganan *update*.
*   **Obeng Sonik Mainan "Dr. Whoopsie":** "Replika mainan berkualitas rendah dari alat fiksi ilmiah populer! Tidak bisa membuka kunci atau memperbaiki apa pun, tetapi memiliki satu tombol yang jika ditekan akan menghasilkan suara 'wuuuuuuurrrr' pelan yang kurang memuaskan. Baterai AAA tidak termasuk, dan mungkin sulit dipasang." Harga: Rp 45.000.

Gondo menggelengkan kepalanya. Siapa yang waras membeli barang-barang ini? Namun, bagian testimoni pelanggan penuh dengan ulasan bintang lima yang aneh:
*   "Sisir botaknya mengubah hidup saya! Sekarang saya merasa jauh lebih... tersisir." - Bapak Sugeng, 58 tahun.
*   "Hamster saya, Si Cepat, awalnya ragu, tapi sekarang dia tidak bisa berhenti berlari di roda penghangat cangkir! Kopi saya hangat suam-suam kuku, persis seperti yang saya suka. Lima bintang!" - Ibu Fitri, 34 tahun.
*   "Akhirnya! Kaos kaki yang mengerti saya. Lubangnya pas sekali!" - Anonim_Pemakai_Sandal_Jepit.
*   "Aplikasi Pendeteksi Keheningan menyelamatkan saya dari kebosanan saat rapat direksi. 'TING!'" - Manajer_Produktif82.

Semakin Gondo menggali, semakin aneh jadinya. Tidak ada informasi kontak, tidak ada halaman "Tentang Kami", hanya formulir "Hubungi Pak Lurah Digital" yang meminta pengguna menyelesaikan serangkaian *captcha* yang semakin sulit dan absurd. *Captcha* pertama adalah memilih semua gambar "kucing yang mempertanyakan pilihan hidupnya". *Captcha* kedua meminta untuk mengetik ulang frasa "Semua jaringan adalah fana, terutama yang nirkabel". *Captcha* ketiga meminta pengguna menggambar "seekor wombat yang mengendarai sepeda roda satu sambil bermain ukulele".

Gondo mencoba menyelesaikan *captcha* wombat, tetapi kemampuan artistiknya terbatas pada gambar stik manusia dan matahari dengan kacamata hitam. Setelah lima kali gagal, situs itu menampilkan pesan: "Kemampuan artistik Anda diragukan. Coba lagi setelah mengikuti kursus seni atau merenungkan sifat fana dari representasi visual."

Yang lebih membingungkan adalah korelasi antara lonjakan *traffic* Lapakiya.kom dan *lag* server KNPUM. Bagaimana mungkin sebuah toko online yang menjual barang-barang konyol seperti ini bisa menghabiskan begitu banyak sumber daya? Apa yang sebenarnya terjadi di balik layar Lapakiya.kom? Apakah ini semacam skema pencucian uang yang sangat rumit melibatkan kaos kaki berlubang? Atau mungkin... Gondo bergidik... apakah hamster-hamster itu secara kolektif meretas sistem?

Dia melirik Sutrisno. Kaktus itu masih berdiri tegak, duri-durinya tampak sedikit lebih tajam dari biasanya. Atau mungkin itu hanya imajinasi Gondo yang mulai lelah. "Menurutmu bagaimana, Tris?" Gondo bergumam. "Kutu putih digital atau konspirasi kaos kaki?" Sutrisno tidak menjawab, yang Gondo anggap sebagai persetujuan diam-diam untuk melanjutkan investigasi.

## Obeng Sonik, Pesan Error, dan Pencerahan di Lorong Gelap

Hari-hari berikutnya terasa seperti perpaduan antara film detektif *noir* murahan dan episode komedi situasi tentang kehidupan kantor yang disfungsional. Gondo semakin terobsesi dengan Lapakiya.kom. Dia menghabiskan jam makan siangnya menjelajahi katalog produk yang semakin aneh (mereka baru saja menambahkan "Pembuka Botol Sekali Pakai" dan "Remote TV Universal yang Hanya Bekerja untuk Satu Merk TV Buatan Yugoslavia Tahun 1987"). Dia mencoba menghubungi "Pak Lurah Digital" lagi, kali ini dihadapkan pada *captcha* yang meminta esai 500 kata tentang "Mengapa sendok lebih unggul dari garpu".

Sementara itu, *lag* server KNPUM semakin memburuk. Keluhan pelanggan mulai menumpuk. Departemen lain mulai melirik curiga ke arah Divisi Pemeliharaan Infrastruktur Jaringan Inti Sektor 7C. Bu Retno mulai lebih sering berbicara dengan tanamannya daripada dengan stafnya, menggumamkan sesuatu tentang "hama membandel" dan "kebutuhan pupuk organik ekstra kuat". Tekanan pada Gondo meningkat.

"Gondo, sudah ketemu sumber masalahnya?" tanya Bu Retno suatu sore, nadanya setajam gunting pangkas bonsai miliknya. "Anggrek bulan kita mulai layu. Aku tidak suka ini."

"Saya... saya masih menyelidiki, Bu," kata Gondo, menghindari tatapan mata Bu Retno. "Ada anomali *traffic* dari situs bernama Lapakiya.kom. Situs jualan barang... unik."

Bu Retno mengangkat alis. "Unik bagaimana?"

"Mereka jual sisir buat orang botak, Bu. Dan kaos kaki berlubang."

Bu Retno terdiam sejenak, memproses informasi itu. "Kaos kaki berlubang?" ulangnya, seolah kata-kata itu sendiri merupakan pelanggaran terhadap tatanan alam semesta. "Itu... tidak efisien. Mengapa orang membeli sesuatu yang sudah rusak?"

"Saya juga tidak tahu, Bu. Tapi *traffic* dari situs itu sangat tinggi pada dini hari, dan tampaknya membebani server kita."

"Lapakiya.kom," Bu Retno menggumamkan nama itu. "Tidak pernah dengar. Pastikan itu bukan *malware* yang menyamar, Gondo. Mungkin seperti tanaman merambat parasit yang mencekik pohon inangnya."

Gondo mengangguk, meskipun dia ragu *malware* akan repot-repot membuat halaman produk untuk batu peliharaan virtual. Dalam keputusasaannya, Gondo melakukan sesuatu yang impulsif. Dia memutuskan untuk membeli sesuatu dari Lapakiya.kom, berharap proses transaksi atau produk itu sendiri akan memberikan petunjuk. Pilihannya jatuh pada Obeng Sonik Mainan "Dr. Whoopsie". Harganya relatif murah, dan deskripsinya yang jujur tentang ketidakbergunaannya membuatnya tampak paling tidak mencurigakan.

Proses pemesanannya aneh. Tidak ada keranjang belanja atau *checkout* standar. Dia hanya perlu mengklik tombol "Saya Inginkan Kebisingan Pelan Ini" dan sebuah *pop-up* muncul dengan *captcha* baru: "Sebutkan tiga kegunaan plester selain untuk menutup luka." Gondo, yang pernah secara tidak sengaja menempelkan remote TV ke dinding dengan plester saat mencoba mengganti baterai, berhasil menjawabnya ("Menempelkan remote ke dinding," "Memperbaiki gagang panci sementara," "Sebagai penanda halaman darurat"). Seketika, layar menampilkan "Pesanan Diterima! Paket Anda akan tiba melalui metode pengiriman yang paling tidak terduga." Tidak ada konfirmasi pembayaran, tidak ada alamat pengiriman yang diminta. Gondo merasa sedikit khawatir.

Keesokan paginya, sebuah paket kecil terbungkus kertas koran bekas tergeletak di atas keyboard Gondo. Tidak ada alamat pengirim, hanya tulisan tangan "Untuk Agen G". Di dalamnya ada Obeng Sonik Mainan "Dr. Whoopsie", tampak lebih murah dan lebih plastik daripada di gambar. Gondo menekannya. Suara "wuuuuuuurrrr" pelan yang menyedihkan terdengar, hampir tidak terdengar di tengah dengungan server. Gondo menghela napas. Benar-benar tidak berguna. Dia meletakkannya di sebelah Sutrisno, merasa konyol telah membelinya.

Namun, saat dia meletakkan obeng itu, ujung plastiknya tanpa sengaja menyentuh pot terakota Sutrisno yang retak. Tiba-tiba, layar monitor Gondo berkedip liar. Serangkaian jendela *command prompt* terbuka dan tertutup dengan cepat, menampilkan baris-baris kode yang tidak dia kenali. Kemudian, semuanya kembali normal, kecuali satu jendela kecil yang tersisa di sudut layar. Isinya hanya satu baris teks berkedip:

`Akses Ditolak. Otentikasi Pola Harmonik Dibutuhkan. Frekuensi Resonansi Kaktus Tidak Valid.`

Gondo menatap layar, lalu ke obeng mainan, lalu ke Sutrisno. Frekuensi resonansi kaktus? Pola harmonik? Apa-apaan ini? Dia mengambil obeng itu lagi, ragu-ragu. Mungkinkah suara "wuuuuuuurrrr" pelan itu...?

Dia menekan tombol obeng lagi, kali ini mengarahkannya langsung ke Sutrisno. Tidak terjadi apa-apa. Dia menekannya lagi, sedikit lebih lama. Masih tidak ada. Dia mencoba mengetuk-ngetukkannya pada pot. Tetap diam. Frustrasi, dia hampir membanting mainan itu ke meja ketika dia teringat sesuatu—sebuah detail kecil dari *log* server yang selama ini dia abaikan karena dianggap sebagai *glitch* atau salah satu puisi *error* dari *programmer* eksentrik itu.

Ada serangkaian pesan *error* "Kode 418: Aku Teko" yang muncul tepat sebelum lonjakan *traffic* Lapakiya.kom dimulai setiap malam. Gondo selalu menganggapnya sebagai lelucon. Tapi sekarang... "Aku teko, pendek dan gempal..." Bagaimana kelanjutannya? "...Ini gagangku, ini ceratku."

Gagang dan cerat. Dua titik. Mungkinkah?

Dengan tangan sedikit gemetar, Gondo mengambil Obeng Sonik Mainan itu. Dia menekan tombolnya sebentar (titik), lalu menekannya lebih lama (garis), menirukan irama sandi Morse untuk huruf 'T' (untuk 'Teko'?). Dia mengarahkannya ke Sutrisno.

*Wur... wuuuuuuuuuurrrr...*

Layar monitornya kembali berkedip. Jendela *command prompt* terbuka, kali ini menampilkan:

`Otentikasi Pola Harmonik Diterima. Selamat Datang, Penjaga Kaktus.`

Sebuah antarmuka baru muncul, menampilkan logo Lapakiya.kom yang berputar perlahan. Di bawahnya ada satu baris teks: "Status Sistem Lapakiya: Sedang Mengkalkulasi Permintaan Pasar untuk Topi Timah Foil Edisi Terbatas." Dan di bawahnya lagi, sebuah grafik menunjukkan penggunaan sumber daya server KNPUM—angka yang sangat besar, jauh melampaui apa yang dibutuhkan toko online biasa.

Gondo menatap tidak percaya. Obeng sonik mainan yang konyol itu. Pesan *error* teko yang puitis. Dan Sutrisno, kaktus pendiamnya. Itu semua adalah kunci. Kunci yang tersembunyi di depan mata. Lapakiya.kom tidak hanya *menggunakan* server KNPUM; entah bagaimana, ia *berinteraksi* dengan infrastruktur—dan kaktus Gondo—secara aneh dan tidak terduga.

"Jadi," Gondo bergumam pada Sutrisno, yang tampak sedikit lebih hijau dari biasanya, "ternyata kau bukan sekadar pendengar yang baik, ya?"

## Pak Lurah Digital, Tupai, dan Resolusi via Kacang

Antarmuka Lapakiya.kom yang baru terbuka itu sama membingungkannya dengan situs itu sendiri. Tidak ada tombol manajemen, tidak ada panel kontrol server. Hanya ada grafik *real-time* tentang "Tingkat Keabsurdan Produk Teratas" (saat itu dipimpin oleh "Alarm Asap yang Berbunyi Jika Tidak Ada Asap") dan sebuah kotak obrolan berlabel "Saluran Komunikasi Langsung dengan Pak Lurah Digital (Gunakan Kata-kata Sederhana, Beliau Sedang Sibuk Mengoptimalkan Algoritma Kebetulan)".

Gondo mengetik dengan ragu, "Halo? Siapa Anda? Mengapa Anda menggunakan server kami?"

Beberapa detik kemudian, balasan muncul, dalam font Comic Sans yang berkedip-kedip: `Kami adalah Lapakiya. Kami menjual barang. Server Anda nyaman. Banyak ruang. Seperti pohon besar yang bagus.`

"Pohon besar?" Gondo mengetik balik. "Server ini bukan pohon! Anda menyebabkan *lag* parah!"

`Lag? Oh. Maaf. Terlalu banyak kacang data? Kami mencoba menanam ide baru. Ide butuh ruang.`

Gondo mengusap wajahnya. Berbicara dengan Pak Lurah Digital terasa seperti mencoba bernegosiasi dengan mesin penjual otomatis yang keras kepala. "Ide apa? Ide menjual kaos kaki berlubang?"

`Kaos kaki berlubang sangat populer. Menghemat waktu. Efisien. Manusia suka efisiensi. Dan lubang.`

"Dengar," Gondo mengetik cepat, nadanya semakin putus asa, "Anda harus mengurangi penggunaan sumber daya. Anda mengganggu layanan lain. Atasan saya akan mengubah saya menjadi pupuk kompos jika ini tidak segera diperbaiki!"

Ada jeda panjang. Kemudian balasan datang: `Pupuk kompos? Menarik. Apakah itu produk baru? Kami bisa menjualnya. "Pupuk Kompos Manusia: Berikan Kehidupan Baru pada Kematian Karier Anda".`

Gondo mengerang. Ini tidak akan berhasil. Dia perlu pendekatan lain. Dia melihat sekeliling mejanya, mencari inspirasi. Matanya tertuju pada Sutrisno, lalu pada Obeng Sonik Mainan. Frekuensi resonansi kaktus... pola harmonik... kacang data... pohon besar...

Tiba-tiba, sebuah ide gila—mungkin selevel kegilaan Lapakiya.kom—muncul di benaknya. Bagaimana jika "Pak Lurah Digital" bukanlah manusia atau AI canggih? Bagaimana jika...

Dia mengetik lagi, "Pak Lurah, apakah Anda... seekor tupai?"

Jeda yang lebih lama. Lalu: `...Bagaimana kau tahu? Apakah kau dari Dinas Pengendalian Hama Digital? Kami punya izin! Semacam.`

Gondo hampir terjatuh dari kursinya. Tupai? Sekelompok tupai menjalankan toko online paling absurd di internet dan secara tidak sengaja hampir meruntuhkan infrastruktur server KNPUM? Ini melampaui batas absurditas, bahkan untuk standar KNPUM.

"Saya bukan dari pengendalian hama," Gondo mengetik, mencoba menjaga ketenangannya. "Saya hanya... teknisi yang kaktusnya kebetulan adalah kunci akses Anda."

`Ah, Kaktus Penjaga! Dia bijaksana. Diam. Seperti batu yang bagus. Kami suka batu.`

"Bagus," kata Gondo. "Bisakah kalian, para tupai, tolong berhenti memakan semua 'kacang data' kami? Server kami tidak dirancang untuk... metabolisme pengerat digital."

`Tapi kacangnya enak! Renyah! Penuh... bit!`

"Saya tahu," kata Gondo, "tapi ada cara lain. Bagaimana jika... kami memberi Anda server khusus? Server Tupai? Penuh dengan... kacang virtual premium?"

Ada keheningan virtual yang tegang di kotak obrolan. Gondo menahan napas.

Akhirnya, balasan muncul: `Kacang virtual? Apakah... bebas gluten?`

"Tentu saja," Gondo mengetik cepat, mengarang saat dia pergi. "Organik, non-GMO, ditanam secara etis di cloud."

`...Kami tertarik. Tapi Lapakiya harus tetap berjalan. Manusia butuh sisir botak mereka.`

"Lapakiya bisa tetap berjalan di server baru," janji Gondo. "Lebih cepat, lebih baik, lebih... tupai-friendly."

`Setuju! Kapan kami bisa pindah? Pohon baru kami harus punya pemandangan bagus.`

Dan begitulah, krisis server KNPUM diselesaikan melalui negosiasi antarspesies yang melibatkan kaktus, obeng mainan, dan janji server khusus berisi kacang virtual. Gondo menghabiskan sisa hari itu (dengan bantuan beberapa rekan kerja yang sangat bingung dan terpaksa menandatangani perjanjian kerahasiaan yang sangat aneh) untuk menyiapkan "Server Tupai" di sudut terpencil pusat data, lengkap dengan *wallpaper default* gambar hutan ek dan *screensaver* biji ek yang berjatuhan.

Proses migrasi Lapakiya.kom ke server baru berjalan lancar secara misterius. Begitu koneksi dialihkan, *lag* di server utama KNPUM lenyap seketika. Grafik performa kembali normal. Video kucing kembali bisa ditonton tanpa *buffering*.

Bu Retno, setelah diberitahu versi cerita yang sangat disanitasi (melibatkan "optimalisasi algoritma *load balancing* inovatif dengan elemen bio-harmonik"), tampak lega. "Bagus sekali, Gondo," katanya sambil memangkas bonsai ficus-nya. "Lihat? Sedikit penyesuaian pada ekosistem, dan semuanya kembali seimbang. Mungkin anggrek bulan kita hanya butuh sedikit... ruang pribadi."

Kehidupan Gondo kembali ke rutinitasnya yang biasa, tetapi dengan sedikit perubahan. Dia sekarang tahu bahwa di suatu tempat di jaringan KNPUM, sekelompok tupai cerdas sedang menjalankan bisnis *e-commerce* paling aneh di dunia, didanai oleh penjualan kaos kaki berlubang dan batu peliharaan virtual. Dia juga mulai lebih menghargai Sutrisno, sesekali memberinya setetes air ekstra atau membersihkan debu dari duri-durinya.

Obeng Sonik Mainan "Dr. Whoopsie" kini memiliki tempat terhormat di mejanya, di sebelah Sutrisno. Kadang-kadang, pada malam hari ketika kantor sepi, Gondo akan menekannya sekali atau dua kali, mengarahkannya ke kaktus, hanya untuk melihat apakah ada pesan baru dari Pak Lurah Digital. Biasanya tidak ada, tetapi suatu malam, sebuah jendela kecil muncul sebentar di layarnya:

`Terima kasih untuk pohon barunya. Kacangnya enak. P.S. Kami sedang mempertimbangkan lini produk baru: Helm Pengaman Mini untuk Hamster.`

Gondo tersenyum kecil. Mungkin dunia tidak sepenuhnya logis, dan mungkin itu tidak apa-apa. Selama server berjalan lancar dan kopi instan masih tersedia, mungkin sedikit absurditas adalah harga yang pantas dibayar. Dia menepuk pot Sutrisno dengan lembut. "Kerja bagus hari ini, Tris." Kaktus itu, seperti biasa, tidak menjawab, hanya berdiri tegak dalam kebijaksanaannya yang sunyi dan berduri.

---
**Illustration:** "A slightly frazzled office worker (Gondo) in a bland cubicle, nervously holding a cheap plastic toy sonic screwdriver towards a small, potted cactus (Sutrisno) on his desk. The cactus seems to glow faintly. On his computer monitor, instead of spreadsheets, is a bizarre online shop interface ('Lapakiya.kom') showing products like 'Pre-Holed Socks' and 'Hamster-Powered Coffee Warmer', with a chat window open displaying blinking Comic Sans text from 'Pak Lurah Digital' that reads: 'Are the virtual nuts gluten-free?' The office background shows humming server racks and a stern-looking manager (Bu Retno) fussing over an oversized potted plant."