# Misteri Diskette Perompak Janggut-Kabel

Raden Mas Adipati "Adi" Piringan Hitam, seorang pria yang namanya lebih panjang dari rata-rata struk belanjaan, meyakini satu hal: kemajuan teknologi mencapai puncaknya pada tahun 1988. Sejak saat itu, menurutnya, segalanya menurun drastis—terlalu banyak warna, terlalu banyak tombol mouse, dan yang paling parah, hilangnya keindahan mistis dari layar hitam berhuruf hijau atau putih. Adi, seorang kolektor barang antik digital yang berdedikasi, menemukan dirinya dalam pusaran petualangan aneh ketika sebuah warisan tak terduga mendarat di pangkuannya: sebuah disket 5.25 inci yang rapuh, berlabel "HARTA.BAT" dengan spidol permanen yang nyaris pudar. Bersama sahabat karibnya, seekor merpati pos bernama Profesor Pipit yang memiliki kecerdasan setara (atau mungkin melebihi) kalkulator saku, Adi memulai misi untuk mengungkap rahasia di balik perintah DOS kuno tersebut, berharap menemukan sesuatu yang lebih berharga daripada sekadar nostalgia piksel.

## Bab 1: Warisan Beraroma Debu dan Plastik Tua

Semua bermula di sebuah toko barang antik yang lebih mirip museum kegagalan teknologi daripada tempat jual beli. Nama tokonya "Memori Berkarat", terletak di gang sempit yang bahkan Google Maps pun enggan mengakuinya. Adi sedang tawar-menawar harga sebuah *mouse* bola (bukan *trackball*, tapi *mouse* yang benar-benar menggunakan bola karet seukuran bakso urat) ketika seorang kurir berpenampilan lelah menyerahkan sebuah paket kepadanya.

"Untuk Raden Mas Adipati Piringan Hitam?" tanya kurir itu, menyipitkan mata pada nama yang tertulis.

"Saya sendiri," jawab Adi bangga, mengabaikan dengusan geli dari pemilik toko.

Paket itu terasa ringan, dibungkus kertas cokelat kusam. Di dalamnya, selain surat wasiat singkat dari Paman jauh yang hampir tak pernah ia temui (Paman Hardi Diskiawan, seorang tokoh eksentrik yang dikabarkan menghabiskan masa tuanya mencoba mengajarkan BASIC kepada kucing), hanya ada satu benda: disket 5.25 inci itu. Label "HARTA.BAT" tercoret di atasnya.

"Harta karun?" gumam Adi, matanya berbinar. "Dalam format batch file? Sungguh efisien!"

Profesor Pipit, yang bertengger manis di bahu Adi, memiringkan kepalanya dan mengeluarkan bunyi "Kurrrr?" yang terdengar skeptis. Profesor Pipit bukan merpati biasa. Ia bisa membedakan antara kabel IDE dan SATA hanya dari baunya, dan konon pernah berhasil memenangkan turnamen catur melawan program *Chessmaster 2000* (meskipun ada rumor bahwa program itu mengalami *crash* fatal di tengah permainan).

Tantangan pertama muncul lebih cepat dari *loading* Windows Vista: menemukan komputer yang masih memiliki *drive* untuk membaca disket sebesar piring kue tersebut. Ini bukan perkara mudah di era *cloud storage* dan USB-C. Setelah berkeliling kota mengunjungi museum komputer yang tutup permanen, gudang universitas yang penuh sarang laba-laba digital, dan beberapa kolektor saingan yang menatapnya dengan curiga, Adi akhirnya menemukan harapannya di tempat yang tak terduga: bengkel reparasi jam tua milik Pak Tik Tak.

Di sudut bengkel yang paling berdebu, teronggok sebuah PC IBM XT berwarna krem kusam, lengkap dengan monitor monokrom hijau fosfor dan *keyboard* mekanis yang setiap tombolnya berbunyi seperti mesin ketik mini. Yang terpenting, ia memiliki *drive* 5.25 inci ganda.

"Ini... ini mahakarya!" seru Adi, hampir menitikkan air mata haru.

Pak Tik Tak, seorang pria tua dengan kacamata setebal dasar botol kecap, hanya mengangguk pelan. "Sudah tiga puluh tahun tidak dinyalakan. Dulu punya cucu saya, katanya buat main *Pangeran Persia*. Kalau mau diambil, silakan. Tapi listriknya bayar sendiri, ya."

Dengan hati-hati, Adi membersihkan debu dari mesin purba itu. Profesor Pipit mengawasinya dengan saksama, sesekali mematuk lembut kabel yang terlihat mencurigakan. Tantangan berikutnya: menghidupkan monster ini.

## Bab 2: Simfoni Bunyi 'Beep' dan Perintah Kriptik

Menyalakan IBM XT itu seperti membangunkan raksasa tidur yang sedang bermimpi buruk tentang kalkulus. Setelah serangkaian bunyi 'beep' yang membingungkan (satu panjang, dua pendek, lalu jeda aneh diikuti bunyi 'klak' keras), layar monokrom hijau akhirnya menyala, menampilkan kursor berkedip yang paling ditunggu-tunggu: `C:\>_`

"Dia hidup! Hidup!" pekik Adi, mirip Dr. Frankenstein versi hemat energi. Profesor Pipit bertepuk sayap pelan.

Dengan tangan sedikit gemetar, Adi memasukkan disket "HARTA.BAT" ke dalam *drive* A:. Bunyi mekanis yang keras dan agak serak terdengar, seolah mesin itu sedang batuk debu berusia puluhan tahun.

Ia mengetik: `A:` lalu tekan Enter.
Layar menampilkan: `A:\>_`
Ia mengetik lagi: `dir` lalu tekan Enter.

```
 Volume in drive A has no label
 Directory of A:\

HARTA    BAT       128 04-01-88  1:15p
PETUNJUK TXT      2048 04-01-88  1:16p
README   ME         64 04-01-88  1:17p
1 File(s)      2240 bytes
               358400 bytes free
```

"Menarik," gumam Adi. "Ada `PETUNJUK.TXT` dan `README.ME`." Logika sederhana menyuruhnya membaca petunjuk dulu.

`type PETUNJUK.TXT`

Layar berkedip sejenak, lalu menampilkan teks hijau:

```
SALAM, WAHAI PENEMU DISKET LAKNAT INI!

AKU ADALAH KAPTEN KURSOR BERKEDIP, PEROMPAK PALING DITAKUTI DI LAUTAN DIGITAL DAN SELAT DATA PADA MASANYA. JIKA KAU MEMBACA INI, BERARTI KAU CUKUP GILA (ATAU PUTUS ASA) UNTUK MEMILIKI PERANGKAT KERAS PURBA INI.

HARTAKU TERSEMBUNYI DI TEMPAT YANG HANYA BISA DIAKSES OLEH MEREKA YANG MEMAHAMI SENI PERINTAH YANG HILANG. JALANKAN HARTA.BAT UNTUK MEMULAI UJIANMU.

TAPI INGAT: SETIAP LANGKAH MEMBUTUHKAN PERINTAH YANG TEPAT. KESALAHAN BISA BERARTI SEKTOR RUSAK DI JIWAMU (ATAU SETIDAKNYA, DI DISKET INI).

OH, DAN ABAIKAN README.ME. ITU HANYA DAFTAR KELUHAN KEPADA PRODUSEN MONITOR YANG WARNA HIJAUNYA KURANG 'HIJAU'.

TERTANDA,
KAPTEN K.B. (YANG JANGGUTNYA SEPERTI KABEL PRINTER PARALEL KUSUT)
```

Adi tersenyum lebar. Ini lebih baik dari yang diharapkannya. Perompak digital! Harta karun berbasis DOS! Ia merasa seperti Indiana Joni yang baru saja menemukan *floppy disk* berisi peta ke Atlantis, bukan gulungan papirus.

"Baiklah, Kapten," bisik Adi. "Mari kita mulai permainanmu."

Ia mengetik: `HARTA.BAT` dan menekan Enter.

Layar menjadi hitam sejenak, lalu muncul teks baru:

```
SELAMAT DATANG DI PENCARIAN HARTA KAPTEN KURSOR BERKEDIP!
UJIAN PERTAMA: PULAU PIKSEL HILANG TERSEMBUNYI DI BALIK KORUPSI DATA.
GUNAKAN PERKAKAS BAWAAN DOS UNTUK MEMPERBAIKI FRAGMENTASI LOGIKA DI SEKTOR 7 PULAU INI.
PERINTAH APA YANG KAU GUNAKAN?

A:\>_
```

Adi mengerutkan kening. "Memperbaiki korupsi data... sektor 7... Fragmentasi logika?" Ini jelas bukan teka-teki silang biasa. Ia berpikir keras, mengingat-ingat perintah DOS yang pernah ia pelajari dari buku manual setebal kamus.

"Ah!" serunya tiba-tiba. "Mungkin ini ada hubungannya dengan pemeriksaan disk!"

Dengan percaya diri, ia mengetik: `CHKDSK A: /F`

Mesin berderak-derak sebentar, lalu menampilkan:

```
Lost clusters found in chain. Convert lost chains to files (Y/N)?
```

Adi mengetik `Y` dan menekan Enter.

Komputer bekerja lagi, lalu menampilkan pesan sukses dan kembali ke prompt `A:\>_`. Tak lama kemudian, teks baru muncul di layar:

```
KERJA BAGUS, MATA-MATA BYTE!
KOORDINAT PERTAMA TELAH DIPULIHKAN DARI KEKACAUAN DIGITAL:
LINTANG: ERROR 404 (BARIS TIDAK DITEMUKAN)
BUJUR: SEKUENS DEBUG DI ALAMAT MEMORI 0FFE:0100
TEMUKAN BUJURNYA! PERINTAH APA YANG MEMUNGKINKANMU MELIHAT ISI MEMORI SECARA LANGSUNG?

A:\>_
```

"Error 404?" Adi menggaruk kepalanya. "Itu kan kode error internet? Sejak kapan DOS punya itu? Dan Lintangnya tidak ditemukan?" Ini semakin absurd. "Tapi Bujurnya ada di alamat memori... oke, aku tahu ini."

Ia teringat sebuah perintah *debugging* yang kuat namun berbahaya jika salah digunakan. "Profesor Pipit, awas, ini mungkin sedikit rumit," katanya pada si merpati.

Ia mengetik: `DEBUG`

Layar menampilkan tanda hubung `-`, prompt khas DEBUG. Adi kemudian mengetik alamat yang diberikan: `D 0FFE:0100 L 8` (Dump memory at segment 0FFE, offset 0100, length 8 bytes).

Layar menampilkan serangkaian kode heksadesimal dan representasi ASCII-nya:

```
0FFE:0100  31 30 35 2E 33 30 45 00   105.30E.
```

"105.30E!" seru Adi. "Itu Bujurnya! Tapi Lintangnya masih Error 404... bagaimana aku bisa pergi ke suatu tempat dengan koordinat separuh?"

Teks baru muncul lagi:

```
TEPAT SEKALI, PENJELAJAH HEKSADESIMAL!
LINTANG MEMANG 'TIDAK DITEMUKAN'. PULAU PIKSEL HILANG TIDAK ADA DI PETA KONVENSIONAL. IA BERADA DI DIMENSI YANG SEDIKIT BERGESER, SEBUAH ANOMALI GEOGRAFIS YANG DISEBABKAN OLEH BUG PADA PEMBUATAN DUNIA VERSI BETA.
UNTUK MENCAPAINYA, KAU PERLU MENGAKTIFKAN 'PORT PARALEL REALITAS ALTERNATIF'.
KONFIGURASIKAN PORT LPT1 DENGAN BAUD RATE IMAJINER DAN PARITY ANEH.
PERINTAH APA YANG KAU GUNAKAN? PETUNJUK: INI TENTANG MENGATUR MODE PERANGKAT.

A:\>_
```

"Port Paralel Realitas Alternatif? Baud rate imajiner? Parity aneh?" Adi merasa kepalanya mulai berasap seperti CPU yang di-*overclock* tanpa pendingin. "Ini benar-benar di luar nalar." Ia menatap Profesor Pipit. "Ada ide, Prof?"

Profesor Pipit mematuk tombol `MODE` di keyboard beberapa kali, lalu menatap Adi dengan pandangan penuh arti.

"Mode... tentu saja! Perintah `MODE`!" seru Adi. Tapi bagaimana konfigurasinya? Baud rate imajiner? Parity aneh?

Ia memutuskan untuk mencoba sesuatu yang benar-benar absurd. Ia mengetik: `MODE LPT1: BAUD=???? PARITY=WTF DATA=8 STOP=1`

Secara mengejutkan, komputer tidak menampilkan pesan error. Sebaliknya, layar berkedip liar, warna hijau fosfornya berdenyut seolah sedang mengalami migrain digital. Lalu muncul teks terakhir:

```
KONFIGURASI DITERIMA! PORT TERBUKA!
KOORDINAT SEMU DITETAPKAN: LINTANG ERROR 404, BUJUR 105.30E.
LOKASI: PULAU PIKSEL HILANG, DI PERAIRAN ANTARA LOGIKA DAN KESALAHAN SISTEM.
BAWA DISKET INI! KAU AKAN MEMBUTUHKANNYA LAGI.
DAN BAWA PERANGKAT INPUT CADANGAN YANG... TIDAK BIASA. PERCAYALAH.
TRANSMISI BERAKHIR. UNTUK KELUAR DARI MODE INI, TEKAN CTRL+ALT+DEL TIGA KALI SAMBIL BERNYANYI LAGU ANAK-ANAK SECARA TERBALIK.

A:\>_
```

Adi menatap layar dengan mulut ternganga. "Pulau Piksel Hilang... di antara logika dan kesalahan sistem?" Ia melirik Profesor Pipit. "Sepertinya kita akan melakukan perjalanan yang sangat, sangat aneh, sobat."

Ia menyimpan sebuah *joystick* aneh dengan dua belas tombol dan sebuah *trackball* mini di atasnya yang ia temukan saat mencari komputer—benda itu tampak sangat tidak efisien, yang menurut Adi justru membuatnya menarik. Siapa tahu, mungkin itu yang dimaksud "perangkat input cadangan yang tidak biasa".

## Bab 3: Navigasi Absurd Menuju Pulau Tak Terpetakan

Mencarter kapal ke sebuah pulau dengan koordinat "Lintang Error 404" ternyata lebih sulit dari yang dibayangkan. Kebanyakan nahkoda hanya tertawa atau menganggap Adi sudah terlalu banyak menghirup asap solder timah. Akhirnya, ia menemukan Kapten Belimbing Wuluh, seorang pelaut tua bertopi kapten yang sedikit miring dan mata yang selalu tampak menerawang ke cakrawala yang tidak ada.

"Pulau Piksel Hilang?" Kapten Belimbing mengunyah sirih dengan santai. "Oh, pulau yang suka muncul dan menghilang itu? Yang udaranya berbau ozon dan kadang terdengar suara *modem dial-up* dari arah pantainya? Bisa. Tapi bayarannya di muka, dan pakai Dolar Zimbabwe edisi lama."

Adi, yang kebetulan menyimpan beberapa lembar uang tersebut dari hasil barter *motherboard* antik, setuju. Perjalanan pun dimulai. Lautan tampak normal pada awalnya, namun begitu mereka mendekati Bujur 105.30E, keanehan mulai terjadi. Kompas berputar tak menentu seperti sedang disko. Kawanan ikan terbang melintas dengan formasi piksel 8-bit. Dan di kejauhan, terdengar sayup-sayup suara... `chkdsk`?

"Kita hampir sampai," kata Kapten Belimbing tenang, sambil menunjuk ke arah kabut tebal yang berwarna hijau seperti layar monokrom yang baru dinyalakan. "Di balik kabut itulah Pulau Piksel Hilang."

Kapal menembus kabut, dan pemandangan di baliknya sungguh... berbeda. Pohon-pohon kelapa memiliki daun berbentuk kotak-kotak kaku. Pasir pantainya tampak memiliki resolusi rendah, seolah belum di-*render* sempurna. Dan udaranya memang berbau aneh, campuran antara bau laut, ozon, dan sedikit aroma plastik panas dari casing komputer tua.

Mereka mendarat di pantai yang sepi. Profesor Pipit segera terbang ke dahan pohon terdekat, mematuk sebutir kelapa yang tampak mencurigakan (kelapa itu mengeluarkan bunyi 'beep' pelan saat dipatuk).

"Selamat datang di Pulau Piksel Hilang," sebuah suara datar bergema entah dari mana. "Harap tunggu sementara sistem memuat data pengunjung."

Sesosok makhluk aneh muncul dari balik rerimbunan pohon pikselated. Tingginya sekitar satu meter, tubuhnya seperti tumpukan *hard drive* tua yang ditumbuhi lumut digital, dan kepalanya adalah sebuah monitor CRT kecil yang menampilkan wajah tersenyum `:)` statis.

"Saya adalah Penjaga Pulau RAM Acak," kata makhluk itu. Suaranya monoton seperti suara *text-to-speech* generasi awal. "Untuk melanjutkan pencarian harta Kapten Kursor Berkedip, Anda harus menjawab tiga teka-teki perangkat keras."

Adi menelan ludah. "Baiklah, saya siap."

"Teka-teki Pertama," kata Penjaga Pulau. "Aku memiliki pin, tapi tak bisa menjahit. Aku panas saat bekerja, tapi tak punya api. Aku adalah otak, tapi tak bisa berpikir sendiri. Apakah aku?"

Adi berpikir sejenak. "Pin... panas... otak..." Lalu ia teringat komponen utama komputer. "Sebuah CPU (Central Processing Unit)?"

Monitor si Penjaga menampilkan `:)`. "Jawaban diterima. Benar. Teka-teki Kedua: Aku menyimpan data, tapi tak punya memori. Aku berputar kencang, tapi tak punya roda. Aku bisa dibaca dan ditulis, tapi bukan buku. Apakah aku?"

Ini lebih mudah. "Sebuah *Hard Disk Drive*?"

`:)` "Benar lagi. Teka-teki Terakhir, yang paling sulit: Aku adalah jembatan antara dunia digital dan analog. Aku mengubah gambar menjadi sinyal, dan sinyal menjadi gambar. Tanpaku, layar hanya kotak gelap. Aku punya banyak memori sendiri, khusus untuk visual. Apakah aku?"

Adi mengerutkan kening. Ini lebih spesifik. "Kartu Grafis atau VGA Card?"

Wajah `:)` di monitor Penjaga Pulau berkedip-kedip gembira. "Luar biasa! Anda memiliki pengetahuan dasar yang cukup! Anda boleh lewat. Ikuti jalur data yang rusak ini menuju gua tempat terminal terakhir berada."

Penjaga itu menunjuk ke sebuah jalan setapak yang tanahnya tampak seperti *motherboard* retak, dengan beberapa kapasitor seukuran kelapa tergeletak di sisinya.

## Bab 4: Terminal Terakhir dan Hantu Komodor Amiga

Jalur data yang rusak membawa Adi dan Profesor Pipit melewati hutan yang semakin aneh. Pohon-pohon mengeluarkan suara *glitch* acak, dan beberapa batu tampak seperti *artifacting* grafis. Akhirnya, mereka tiba di sebuah gua yang gelap. Di tengah gua, di atas sebuah altar batu yang permukaannya halus seperti layar sentuh (tapi jelas bukan), berdiri sebuah terminal komputer yang lebih tua dan lebih aneh dari IBM XT di bengkel Pak Tik Tak.

Terminal itu tidak memiliki *keyboard* biasa. Hanya ada layar monokrom amber (bukan hijau!) dan sebuah port aneh yang belum pernah Adi lihat sebelumnya. Di sebelah port itu, terukir instruksi: "HANYA INPUT DARI PERANGKAT KURSOR NON-STANDAR YANG DITERIMA."

"Ah!" seru Adi, teringat pada *joystick* aneh yang dibawanya. Joystick dengan dua belas tombol dan *trackball* mini. Ia mencolokkan *joystick* itu ke port aneh tersebut. Ajaibnya, pas!

Layar terminal menyala, menampilkan:

```
SISTEM KAPTEN KURSOR BERKEDIP AKTIF
VERSI DOS - π (MINUS PI)
MASUKKAN DISKET HARTA UNTUK MEMULAI INTEROGASI FINAL

_:
```

"DOS versi Minus Pi?" gumam Adi. "Ini semakin tidak masuk akal." Ia memasukkan disket 5.25 inci ke dalam *slot* yang tersedia di sisi terminal.

Layar berkedip, lalu menampilkan teks:

```
DISKET DITERIMA. MEMUAT FRAGMEN JIWA KAPTEN...
......
......
BERHASIL.
ANDA SEKARANG DAPAT BERKOMUNIKASI DENGAN SISA-SISA KESADARAN KAPTEN KURSOR BERKEDIP.
KARENA KERUSAKAN PARAH PADA FILE SYSTEM ROH-NYA, KOMUNIKASI HANYA BISA MELALUI FILE .TXT SEDERHANA.
KETIK 'TANYA.TXT' UNTUK BERTANYA, LALU 'BACA JAWABAN.TXT' UNTUK MELIHAT RESPON.
HATI-HATI, GRAMMAR-NYA AGAK BERANTAKAN. SISA DARI EFEK LISTRIK STATIS DI ALAM BAKA.

_:
```

Adi, merasa seperti sedang melakukan sesi pemanggilan arwah digital, mengetik perintah (menggunakan *trackball* dan tombol-tombol *joystick* untuk meniru *keyboard*, sebuah proses yang luar biasa merepotkan): `EDIT TANYA.TXT`

Sebuah editor teks sederhana muncul. Adi mengetik: `Kapten, di mana harta karunmu?` Lalu ia menyimpan file itu.

Kemudian ia mengetik: `BACA JAWABAN.TXT`

Layar menampilkan:

```
HA! KAU PIKIR SEMUDAH ITU??
HARTA SEBENARNYA ADALAH... PENGETAHUAN! DAN SEDIKIT EMAS DIGITAL TENTUNYA.
TAPI KAU HARUS BUKTIKAN KELAYAKANMU DULU.
APA PERINTAH UNTUK MEMFORMAT TOTAL HARD DRIVE JIWA YANG RUSAK INI? AKU SUDAH LELAH DENGAN BAD SECTOR DI KENANGAN MASA LALUKU!
PETUNJUK: PERINTAHNYA MEMATIKAN. HARUS DENGAN PARAMETER YANG TEPAT AGAR BERSIH TOTAL.

_:
```

Adi tercengang. Jadi, hantu perompak ini hanya ingin hard drive jiwanya di-format? Ia berpikir keras. Perintah format yang paling 'bersih'...

Menggunakan *joystick* lagi, ia mengetik: `EDIT TANYA.TXT`
Ia menghapus pertanyaan lama dan mengetik: `FORMAT C: /U /S` (/U untuk Unconditional format, /S untuk menyalin file sistem agar bisa boot kembali... mungkin?)
Ia menyimpan file.

Lalu mengetik: `BACA JAWABAN.TXT`

Layar menampilkan:

```
AKHIRNYAAAAA! KEBEBASAN DARI FRAGMENTASI ABADI!
TERIMA KASIH, WAHAI TEKNISI ROH!
SEBAGAI HADIAH... HARTA SEBENARNYA ADA DI BALIK ALTAR INI.
GUNAKAN PERINTAH 'MOVE ALTAREM' UNTUK MEMINDAHKANNYA.
SEKARANG AKU BISA PERGI DENGAN TENANG MENUJU DEFRAGMENTASI AKHIR... Zzzzz...
(KONEKSI TERPUTUS)
```

"Move Altarem?" gumam Adi. "Itu bahkan bukan perintah DOS!" Tapi ia mencobanya juga.

Ia mengetik: `MOVE ALTAREM`

Ajaibnya, altar batu itu bergeser ke samping dengan suara gerindan pelan, mengungkapkan sebuah kompartemen tersembunyi di bawahnya.

## Bab 5: Harta Karun yang Sesungguhnya (dan Sedikit Mengecewakan)

Di dalam kompartemen itu, tidak ada peti penuh emas atau permata. Yang ada hanyalah:

1.  Satu tumpukan kecil koin emas... yang ternyata adalah *Bitcoin* fisik (benar-benar koin logam dengan logo Bitcoin terukir, mungkin hanya bernilai sebagai barang koleksi aneh).
2.  Sebuah buku resep tulisan tangan berjudul "Resep Indomie Goreng Sempurna Menggunakan Kode Assembly x86". Setiap langkah dijelaskan dalam instruksi `MOV`, `ADD`, `JMP` yang rumit.
3.  Sebuah kaset pita magnetik (bukan disket!) berlabel "Source Code: Perompak Janggut-Kabel vs Monster Bug - Game Petualangan Teks TERHEBAT (Tidak Pernah Dirilis)".
4.  Sebuah catatan kecil: "P.S. Lintang Error 404 sebenarnya adalah frekuensi radio untuk membuka portal. Gunakan modem tua dan panggil nomor itu. Semoga berhasil kembali!"

Adi menatap 'harta karun' itu. Bitcoin fisik, resep Indomie pakai Assembly, kode sumber game yang mungkin mengerikan, dan petunjuk pulang yang melibatkan modem. Ini adalah puncak dari absurditas.

Profesor Pipit mendarat di samping tumpukan itu, mematuk koin Bitcoin dengan curiga, lalu menatap Adi seolah berkata, "Ini saja?"

Adi tertawa. Bukan tawa kemenangan, tapi tawa geli karena seluruh situasi ini. Ia telah melakukan perjalanan ke pulau digital aneh, berbicara dengan hantu perompak melalui file .TXT, menjawab teka-teki perangkat keras, dan menggunakan perintah DOS untuk memperbaiki jiwa yang terfragmentasi, semua demi resep mi instan dalam bahasa mesin dan beberapa koin aneh.

"Yah, Profesor," kata Adi sambil mengambil buku resep itu. "Setidaknya kita punya makan malam yang menarik malam ini. Aku selalu ingin tahu bagaimana rasa Indomie yang di-compile dengan benar."

Mereka mengumpulkan 'harta' itu. Kembali ke pantai, Kapten Belimbing Wuluh sudah menunggu, tampak sama sekali tidak terkejut dengan hasil petualangan mereka. Adi memberinya salah satu koin Bitcoin fisik sebagai tambahan bayaran (Kapten menerimanya sambil bergumam tentang nilai tukar antar-dimensi).

Perjalanan pulang melibatkan pencarian modem tua dan mencoba menghubungi frekuensi "Error 404" – sebuah proses yang melibatkan lebih banyak bunyi *dial-up* dan pesan kesalahan sistem daripada yang ingin diingat Adi. Entah bagaimana, mereka berhasil kembali ke dunia 'normal', atau setidaknya, dunia dengan koordinat Lintang yang bisa ditemukan di peta.

Kembali di tokonya, "Memori Berkarat", Adi menatap disket "HARTA.BAT" yang kini tampak lebih rapuh dari sebelumnya. Petualangan itu aneh, melelahkan, dan hasilnya tidak spektakuler dalam artian konvensional. Tapi entah kenapa, Adi merasa puas. Ia telah membuktikan bahwa bahkan di era komputasi awan dan kecerdasan buatan, masih ada keajaiban—dan harta karun absurd—yang tersembunyi di balik perintah `C:\>_` sederhana.

Profesor Pipit hinggap di monitor IBM XT yang kini jadi pajangan berharga di kamar Adi. Ia mematuk layar dengan lembut, seolah mencoba mengetik sesuatu. Mungkin ia sedang mencoba menerjemahkan resep Indomie Assembly itu ke dalam bahasa merpati. Atau mungkin, ia hanya merindukan kesederhanaan layar hijau fosfor. Siapa tahu? Di dunia Raden Mas Adipati Piringan Hitam, logika adalah konsep yang fleksibel.

---
**Illustration:** "A dimly lit cave interior. In the center, on a stone altar resembling a circuit board, sits an ancient, amber monochrome computer terminal displaying cryptic green DOS commands. A man with slightly wild hair (Adi) is awkwardly using a bizarre, oversized joystick with too many buttons and a trackball to type. A pigeon (Professor Pipit) is perched on the terminal, curiously pecking at a floppy disk inserted into the drive. The cave walls subtly glitch like low-resolution graphics."