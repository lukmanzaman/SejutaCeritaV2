# Perintah Dasar di Tengah Rerimbunan Pinus

Jumadi menatap tumpukan ranting di hadapannya dengan pandangan nanar. Seharusnya ini mudah. Kayu kering, kertas koran bekas berita kenaikan harga bawang bombay, korek api cap Gunung Meletus yang legendaris. Formula klasik api unggun. Tapi entah kenapa, setelah tiga kali percobaan yang menghasilkan lebih banyak asap daripada harapan, ranting-ranting itu tetap dingin dan angkuh, seolah mengejek gelar S1 Teknik Informatika yang susah payah diraihnya dua dekade silam. Ia berada di Hutan Pinus Kibernetika, tempat yang konon udaranya begitu bersih sampai-sampai algoritma pencarian jodoh di ponselnya mulai merekomendasikan tupai pohon ek sebagai pasangan potensial.

Kegagalan menyalakan api secara konvensional ini mulai menggerogoti egonya. Ia, Jumadi Santoso, yang pernah berhasil memformat ulang *hard disk* berisi data skripsi teman sekamarnya hanya dengan mata tertutup dan panduan suara *beep* dari *motherboard*, kini takluk oleh seonggok kayu bakar. Frustrasi, ia mengeluarkan benda pusaka dari tas ranselnya: sebuah laptop Kompak Presarioff seri 486DX, berwarna krem kusam, dengan bobot setara bayi tapir sehat. Baterainya sudah lama menyerah pada entropi, tapi Jumadi selalu membawa kabel rol panjang kemana-mana, sebuah kebiasaan aneh yang sering membuatnya jadi bahan tertawaan di reuni alumni, tapi terbukti berguna saat ia menemukan colokan listrik misterius di balik batu besar bertuliskan "PLN: Powered by Lumut".

Dengan dengungan khas kipas prosesor yang serak, layar monokrom kehijauan itu menyala, menampilkan kursor berkedip yang familiar: C:\>. Sebuah ide gila, mungkin hasil dari terlalu banyak menghirup udara hutan yang terlalu bersih atau sisa kafein dari kopi saset tiga-rasa-dalam-satu tadi pagi, melintas di benaknya. Apa salahnya mencoba?

## ## Bab Satu: Inisialisasi Percikan Api

Jumadi mengarahkan layar laptopnya ke tumpukan kayu, seolah-olah monitor CRT itu adalah semacam lensa pembesar kosmik. Jarinya ragu-ragu menari di atas *keyboard* yang tombolnya sudah agak lengket karena tumpahan es teh manis tahun 1998.

`C:\>IGNITE.BAT`

Ia menekan Enter. Terdengar bunyi *beep* singkat dari *PC speaker* laptop. Tidak terjadi apa-apa. Tentu saja tidak, pikirnya. Ini konyol. Ia baru saja mencoba menjalankan *batch file* fiktif untuk menyalakan api sungguhan. Mungkin sudah waktunya mempertimbangkan rekomendasi pasangan tupai itu.

Namun, sepersekian detik kemudian, ujung salah satu ranting mulai berasap tipis. Lalu, dengan percikan kecil yang malu-malu, api menyala. Bukan api besar, hanya seukuran lilin ulang tahun yang tertiup angin sepoi-sepoi, tapi itu api. Nyata. Menyala.

Jumadi ternganga. Mulutnya membentuk huruf 'O' sempurna, seperti logo sistem operasi cincin merah yang pernah populer sebentar sebelum dilupakan sejarah. Ia menatap layar, lalu ke api, lalu kembali ke layar. Mungkin ada kebocoran gas metana alami di sini? Atau efek lensa aneh dari atmosfer hutan? Tapi penjelasan paling sederhana, sekaligus paling tidak masuk akal, adalah bahwa perintah DOS barusan benar-benar bekerja.

"Tidak mungkin," gumamnya. Ia mencoba lagi, kali ini dengan perintah yang lebih spesifik, seolah sedang mengatur parameter *driver printer* dot matrix.

`C:\>IGNITE.BAT /FLAME:MEDIUM /WOOD:PINUS /SMOKE:MINIMAL`

Enter. Api kecil itu tiba-tiba membesar sedikit, nyalanya lebih stabil, dan asapnya berkurang signifikan. Warna apinya bahkan tampak sedikit lebih oranye, seolah resolusinya meningkat dari CGA ke EGA.

Jantung Jumadi berdegup kencang, campuran antara takjub dan khawatir kalau-kalau hutan ini adalah semacam *sandbox environment* raksasa yang dijalankan oleh programmer iseng di dimensi lain. Ia memutuskan untuk bereksperimen lebih jauh. Keamanan siber mungkin penting, tapi keamanan api unggun berbasis DOS jelas merupakan prioritas baru.

## ## Bab Dua: Menjelajahi Direktori Kayu Bakar

Rasa penasarannya mengalahkan kehati-hatian. Jika `IGNITE` berfungsi, bagaimana dengan perintah lain?

`C:\>DIR`

Enter. Layar menampilkan daftar yang aneh:

```
Volume di drive API tidak memiliki label.
Nomor Seri Volume adalah 1A2B-3C4D

Direktori dari C:\API_UNGGUN

KAYU_PINUS     <DIR>          10-10-23  10:15a
KAYU_JATI      <DIR>          10-10-23  10:15a (Kosong)
KAYU_RANDOM    <DIR>          10-10-23  10:15a (Rusak)
NYALA          SYS       1,024 10-10-23  10:17a Intensitas: Medium
ASAP           SYS         512 10-10-23  10:17a Level: Rendah
SUHU           DAT       4,096 10-10-23  10:17a Estimasi: 65C
BUNYI_KRETEK   WAV         128 10-10-23  10:17a Status: Aktif
README         TXT          64 10-10-23  10:15a Baca Saya!
       6 File(s)      5,824 bytes
       3 Dir(s)   (Kapasitas Tersisa Tidak Diketahui) bytes free
```

Jumadi terperangah. Sistem ini tidak hanya menyalakan api, tapi juga mengkatalogkan jenis kayu yang ada (atau tidak ada) di tumpukan dan parameter api itu sendiri seolah-olah itu adalah *file system*. `KAYU_JATI` kosong, masuk akal, ia hanya mengumpulkan pinus. `KAYU_RANDOM` rusak? Mungkin ranting lembab yang ikut tercampur. Dan ada `README.TXT`? Tanpa ragu ia mengetik:

`C:\>TYPE README.TXT`

Layar menampilkan:

`Selamat datang di ApiUnggunOS v0.8b (Beta). Gunakan dengan bijak. Jangan pakai FORMAT.`

Peringatan yang cukup jelas, pikir Jumadi. Ia pernah secara tidak sengaja memformat *drive* C:-nya sendiri saat mencoba menginstal gim "Pangeran Persia" bajakan. Pengalaman itu meninggalkan trauma digital yang mendalam. Tapi rasa ingin tahu tetap lebih besar. Bagaimana jika...?

`C:\>COPY NYALA.SYS NYALA_BACKUP.SYS`

`1 file(s) copied.`

Aman. Sekarang, mari coba sesuatu yang lebih menarik.

`C:\>COPY CON SMOKESIGNAL.TXT`
`ASAP=BENTUK:SPIRAL;WARNA:BIRU_MUDA;PESAN:BUTUH_KOPI`
`^Z`

Enter. `1 file(s) copied.`

Seketika, asap dari api unggun yang tadinya tipis mulai menebal dan membubung ke atas. Asap itu tidak menyebar seperti biasa, melainkan membentuk spiral yang rapi, berwarna biru muda pucat, dan samar-samar, jika dilihat dari sudut yang tepat dan dengan imajinasi yang cukup liar, tampak membentuk tulisan "BUTUH KOPI" dalam font Courier New versi berasap.

"Ini gila," bisik Jumadi pada dirinya sendiri, lalu pada tupai yang sedang mengamatinya dari dahan pohon dengan tatapan penuh penghakiman. "Benar-benar gila."

Tiba-tiba, terdengar suara ranting patah di belakangnya. Jumadi menoleh kaget, hampir menjatuhkan laptop Kompak Presarioff-nya yang berharga (setidaknya baginya).

## ## Bab Tiga: Pertemuan dengan Administrator Hutan

Seorang lelaki tua berdiri di sana, mengenakan seragam penjaga hutan yang warnanya sudah pudar dimakan waktu dan sinar matahari, ditambah peci hitam yang sedikit miring. Wajahnya keriput seperti peta topografi kuno, tapi matanya bersinar jenaka. Di tangannya ada sebatang tongkat kayu yang ujungnya diukir membentuk kepala burung hantu dengan ekspresi bosan.

"Selamat sore, Nak," sapa lelaki tua itu dengan suara serak tapi ramah. "Api unggunnya unik. Pakai *driver* versi berapa?"

Jumadi terdiam sesaat, mencoba memproses pertanyaan itu. "Maaf, Mbah?"

"Api unggunnya," ulang lelaki tua itu, menunjuk api unggun berasap biru dengan dagunya. "Itu pakai protokol komunikasi asap yang mana? Yang standar ITU-T atau yang proprietary Hutan Kibernetika?"

"Saya... saya tidak sengaja, Mbah," jawab Jumadi gugup. "Saya hanya... mengetik beberapa perintah di laptop tua saya, dan..."

Lelaki tua itu terkekeh pelan. "Ah, klasik. Selalu dimulai dengan 'tidak sengaja'. Nama saya Rekso. Mbah Rekso kalau mau lebih akrab. Saya semacam... *sysadmin* tidak resmi di area ini."

"Sysadmin... hutan?" tanya Jumadi, semakin bingung.

"Bisa dibilang begitu," kata Mbah Rekso, mendekat ke api unggun. Ia mengendus asap biru itu. "Hmm, request kopi, ya? Antrean permintaannya sedang panjang hari ini. Mungkin baru besok pagi diproses oleh divisi perkopian awan."

Jumadi memutuskan untuk menerima saja keabsurdan ini. "Jadi... Mbah tahu soal ini? Api yang merespon perintah DOS?"

"Tentu saja. Ini kan Hutan Pinus Kibernetika," jawab Mbah Rekso seolah itu menjelaskan segalanya. "Pohon-pohon pinus di sini punya resonansi khusus terhadap frekuensi prosesor 80486 dan sistem operasi berbasis *command-line*. Semacam... *firmware* alami. Belum stabil memang, masih versi beta. Makanya hati-hati kalau pakai perintah `DEBUG`. Bisa bikin *kernel panic*... eh, maksud saya, kebakaran hutan tak terkendali."

"DEBUG?" ulang Jumadi. Ia memang melihat perintah itu di direktori sistem DOS-nya, tapi tidak pernah berani memakainya karena reputasinya yang rumit dan berbahaya.

"Iya. Jangan dipakai kecuali benar-benar terpaksa," Mbah Rekso menasihati. "Lebih baik pakai `CHKDSK /F` sesekali untuk memeriksa integritas tumpukan kayu. Dan jangan lupa `DEFRAG` kalau apinya mulai lambat merespon."

Sebelum Jumadi sempat bertanya lebih lanjut tentang defragmentasi api unggun, Mbah Rekso sudah berbalik. "Saya permisi dulu, Nak. Mau patroli, memastikan tidak ada yang coba *overclocking* aliran sungai atau memasang *firewall* ilegal di jalur semut." Ia berjalan pergi, menghilang di antara pepohonan secepat kemunculannya, meninggalkan Jumadi dengan api unggun berasap biru dan seribu pertanyaan baru.

Sebuah tupai – mungkin tupai yang sama dengan yang tadi – tiba-tiba melompat turun, menyambar disket 3.5 inci berisi koleksi *driver mouse* antik milik Jumadi yang tergeletak di tanah, lalu kabur ke atas pohon.

"Hei! Itu disket langka!" seru Jumadi, tapi tupai itu sudah lenyap. Rupanya, selain *sysadmin* hutan, ada juga pencuri data fisik berkaki empat di Hutan Pinus Kibernetika.

## ## Bab Empat: Badai, Bug, dan Debug

Langit yang tadinya cerah perlahan mulai diselimuti awan kelabu. Angin bertiup lebih kencang, membawa aroma tanah basah. Tetesan air pertama mulai jatuh, mengenai daun-daun pinus dengan bunyi ritmis yang mengkhawatirkan. Hujan. Musuh bebuyutan api unggun manapun, baik yang konvensional maupun yang dikendalikan DOS.

Jumadi panik. Ia mencoba perintah-perintah yang ia tahu:

`C:\>API_UNGGUN\SET NYALA=MAKSIMAL`
`Perintah atau nama file tidak benar.`

`C:\>MODE API: INTENSITY=HIGH`
`Fungsi tidak didukung oleh perangkat.`

Api unggun mulai meredup terkena tetesan hujan yang semakin deras. Asap biru "BUTUH KOPI" sudah lama menghilang, digantikan kepulan asap putih basah yang menyedihkan. Jumadi mencoba perintah yang lebih mendasar.

`C:\>IGNITE.BAT /FORCE`
`Error: Sumber daya api sedang digunakan oleh proses lain (HUJAN.EXE).`

`HUJAN.EXE`? Sistem ini bahkan punya proses untuk hujan? Keputusasaan mulai menjalari Jumadi. Ia teringat peringatan Mbah Rekso. `DEBUG`. Perintah berbahaya itu. Tapi api unggunnya sekarat. Dalam kondisi normal, ia akan membiarkannya padam dan berlindung. Tapi ini bukan api unggun biasa. Ini adalah artefak teknologi-alami yang aneh, dan ia merasa bertanggung jawab untuk menjaganya.

Dengan tangan gemetar, ia mengetik:

`C:\>DEBUG`

Layar menampilkan tanda hubung (`-`), *prompt* khas `DEBUG`. Jumadi tidak tahu harus berbuat apa. Ia hanya mengetik perintah acak yang terlintas di benaknya, berharap pada keberuntungan.

`-d 0100`

Enter. Tidak terjadi apa-apa di layar, tapi api unggun tiba-tiba berkedip liar. Nyalanya berubah warna cepat dari merah ke hijau ke biru, seperti lampu disko murahan. Lalu, dari dalam api, muncul proyeksi ASCII art sederhana: gambar tengkorak dengan tulisan "Bad Command or File Name" di bawahnya.

Hujan semakin deras. Api semakin kecil. Jumadi mencoba lagi.

`-f C800:0 L100 55 AA`

Enter. Kali ini, api unggun mengeluarkan suara *beep* keras dari *PC speaker* laptop, diikuti serangkaian nada monofonik yang samar-samar terdengar seperti lagu tema gim "Tetris" versi api unggun. Proyeksi ASCII art berubah menjadi gambar blok-blok berjatuhan.

"Ini tidak membantu!" teriak Jumadi frustrasi, suaranya hampir tenggelam oleh deru hujan.

Tiba-tiba, tupai pencuri disket tadi muncul kembali di dahan rendah, tepat di atasnya. Di mulutnya tergenggam sebuah disket 3.5 inci berwarna biru pudar. Dengan gerakan cepat, tupai itu menjatuhkan disket tersebut. Disket itu mendarat dengan mulus di atas *keyboard* laptop Jumadi.

Labelnya sudah agak usang, tapi tulisannya masih terbaca: `UTIL_API_DARURAT.BAT`.

Ini pasti semacam intervensi ilahi versi tupai, pikir Jumadi. Atau mungkin tupai itu adalah agen rahasia Mbah Rekso. Tanpa pikir panjang, ia keluar dari `DEBUG` (mengetik `q` dan Enter), memasukkan disket itu ke *floppy drive* A:, dan mengetik:

`A:\>UTIL_API_DARURAT.BAT`

Enter. Layar berkedip. Terdengar suara *drive* membaca disket dengan berisik. Api unggun mengeluarkan kepulan asap tebal sejenak, lalu tiba-tiba nyalanya membesar dan stabil, membentuk semacam perisai panas tak terlihat yang membuat air hujan menguap sebelum sempat menyentuh api. Di layar laptop muncul pesan: `Stabilisasi Api Berhasil. Mode Anti-Hujan Aktif. Terima kasih telah menggunakan Layanan Darurat TupaiNet™.`

Hujan masih turun deras di sekelilingnya, tapi api unggun itu kini menyala terang dan hangat, seolah berada dalam gelembung kekeringan pribadi.

## ## Bab Lima: Pemulihan Sistem dan Kesimpulan Sementara

Hujan reda secepat datangnya, meninggalkan udara segar dan aroma pinus basah yang khas. Api unggun masih menyala stabil berkat `UTIL_API_DARURAT.BAT`, meskipun sekarang kadang-kadang mengeluarkan percikan api berwarna pelangi dan suara *klik* mouse entah dari mana.

Jumadi merasa lelah tapi lega. Ia menatap laptop Kompak Presarioff-nya dengan campuran rasa hormat dan ngeri. Benda tua ini, relik dari masa lalu digital, ternyata memiliki kekuatan tersembunyi di hutan keramat ini.

Mbah Rekso muncul lagi, kali ini membawa termos dan dua cangkir seng. "Sepertinya ada sedikit insiden," katanya tenang, menuangkan kopi hitam panas ke cangkir. Aromanya harum, jauh lebih memuaskan daripada asap biru tadi. "Sudah saya duga `DEBUG` akan menyebabkan efek samping. Untung TupaiNet™ sigap."

"TupaiNet™?" tanya Jumadi sambil menerima cangkir kopi.

"Unit Reaksi Cepat Kehutanan Berbasis Hewan Pengerat," jelas Mbah Rekso. "Mereka yang mengelola *backup* darurat dan pengiriman *patch* via disket. Efisien, ramah lingkungan, walau kadang suka minta bayaran berupa kacang."

Mereka duduk dalam diam sejenak, menikmati kopi dan kehangatan api unggun yang ajaib. Api itu sekarang menampilkan pola gelombang sinus yang berfluktuasi pelan di intinya, seolah sedang menjalankan screen saver.

"Jadi, apa yang harus saya lakukan sekarang?" tanya Jumadi. "Apakah saya harus melaporkan bug ini? Atau mendaftarkan api unggun saya?"

Mbah Rekso tersenyum. "Tidak perlu serumit itu, Nak. Anggap saja ini pengalaman unik. Hutan ini punya caranya sendiri untuk berinteraksi dengan teknologi. Kadang berhasil, kadang error, seringnya aneh. Nikmati saja selagi bisa." Ia menyesap kopinya. "Tapi kalau boleh saran, lain kali bawa kayu bakar sendiri yang sudah di-*scan* antivirus."

Jumadi mengangguk pelan. Ia menatap api unggun DOS-nya, lalu ke hutan di sekelilingnya. Mungkin memang lebih baik tidak terlalu banyak bertanya. Beberapa hal di dunia ini, seperti mengapa sistem operasi kuno bisa mengendalikan api atau kenapa tupai bisa menjalankan layanan pengiriman disket, memang lebih baik dibiarkan menjadi misteri yang absurd.

Ketika hari mulai gelap, Jumadi memutuskan untuk mematikan api unggunnya. Ia ragu sejenak, lalu mengetik perintah terakhir:

`C:\>SHUTDOWN /F /T:0`

Api unggun berkedip tiga kali, mengeluarkan bunyi *beep* perpisahan yang lembut, lalu padam seketika, hanya menyisakan bara merah kecil dan segenggam pengalaman yang sulit dijelaskan. Ia membereskan laptopnya, memastikan tidak ada disket lain yang tertinggal untuk dicuri TupaiNet™.

Dalam perjalanan pulang meninggalkan Hutan Pinus Kibernetika, Jumadi merenung. Mungkin lain kali ia akan mencoba berkemah secara tradisional lagi. Membawa lebih banyak kertas koran, mungkin belajar teknik gesekan kayu. Tapi ia tetap akan membawa laptop Kompak Presarioff dan kabel rol panjangnya. Bukan untuk menyalakan api, tentu saja. Tapi... yah, siapa tahu ada colokan listrik di balik air terjun atau pohon beringin yang butuh di-*reboot*? Di dunia yang absurd ini, persiapan ekstra tidak pernah sia-sia.

---
**Illustration:** "A slightly frazzled man in camping gear (Jumadi) stares in disbelief at a campfire in a pine forest at night. The campfire is emitting bright blue smoke that forms the words 'BUTUH KOPI' in a pixelated font. His ancient, beige laptop sits open on the ground nearby, screen glowing green with DOS commands (`C:\>COPY CON SMOKESIGNAL.TXT`). A squirrel wearing a tiny, official-looking badge labeled 'TupaiNet™' peeks from behind a tree, holding a floppy disk."