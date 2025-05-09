# C:\>Gerimis Debu Kayu Jati di Sektor Boot

Purnomo Byteprasetyo adalah seorang pria yang hidup di masa lalu, tepatnya di masa lalu yang berbau debu komponen elektronik dan keyakinan teguh bahwa MS-DOS 3.3 adalah puncak peradaban komputasi. Bengkel Servis Elektronik Maju Mundur miliknya lebih mirip museum artefak teknologi yang gagal daripada tempat usaha. Rak-rak reyot dipenuhi monitor CRT buncit berwarna krem, tumpukan *floppy disk* 5.25 inci yang rapuh laksana kerupuk basi, dan jeroan komputer yang nasibnya tak menentu. Udara di dalam bengkel adalah simfoni aroma yang unik: timah solder panas, plastik tua yang memuai, sedikit bau ozon dari monitor yang sekarat, dan, yang agak membingungkan belakangan ini, aroma samar namun persisten dari serbuk gergaji.

Pagi itu, Purnomo sedang berhadapan dengan musuh bebuyutannya sekaligus sahabat karibnya: sebuah PC XT kloningan berwarna gading kusam yang telah menemaninya melewati krisis Y2K (yang ternyata tidak seheboh iklan koran) dan era *dial-up*. Masalahnya? Komputernya bertingkah lebih aneh dari biasanya. Biasanya, keanehannya hanya sebatas *beep* acak atau layar yang berkedip seperti mata genit saat tegangan listrik turun. Tapi kali ini berbeda. Ini lebih... bertekstur.

"Coba kita lihat isi perutmu, wahai Besi Tua Keras Kepala," gumam Purnomo, jemarinya yang cekatan menari di atas keyboard IBM Model M yang klik-klaknya bisa membangunkan orang mati. Ia mengetik `CHKDSK C: /F`.

Alih-alih laporan sektor rusak yang menenangkan (atau setidaknya familiar), layar malah meletus menjadi hujan karakter ASCII acak. Tapi bukan sekadar acak. Polanya... astaga, polanya menyerupai tumpukan halus serbuk gergaji yang baru disapu dari meja kerja. Purnomo menyipitkan mata, mengucek kacamatanya yang selalu sedikit berminyak. Ia mencoba lagi. `DIR`.

Daftar direktori muncul, tapi... tunggu sebentar.

```
Volume in drive C has no label
Volume Serial Number is 1A2B-3C4D
Directory of C:\

KAYU           <DIR>          01-04-92  3:30p
JATI       EXE       12876   02-04-92  3:31p
PINUS      BAT         45   03-04-92  3:32p
SERBUK     CFG       2048   04-04-92  3:33p
COMMAND    COM      47845   05-11-91  5:00a
AUTOEXEC   BAT        128   01-01-80 12:01a
CONFIG     SYS         64   01-01-80 12:02a
AMPLAS     SYS        ???   ??-??-??  ?:??x
       8 file(s)      ****** bytes
                    ******* bytes free
```

"Amplas.sys? Ukuran tidak diketahui? Tanggal... Tanda Tanya Ganda?" Purnomo menggaruk kepalanya yang mulai menipis. Ini bukan error DOS standar. Ini lebih mirip puisi surealis yang ditulis oleh tukang kayu yang sedang mabuk thinner. Lalu, prompt C:\> berkedip, menghilang, dan muncul lagi sebagai... `C:\SERBUK>`.

"Baiklah," Purnomo menarik napas dalam. "Pasti ada penjelasan logis." Ia adalah orang yang percaya pada logika, terutama logika biner 0 dan 1. Penjelasan pertamanya: debu. Bengkelnya memang gudangnya debu. Mungkin ada lapisan serbuk gergaji halus yang entah bagaimana menyelinap masuk ke dalam *casing*, melapisi *motherboard*, dan menyebabkan hubungan pendek yang aneh.

## Operasi Bedah Terbuka dan Misteri Kuas Van Gogh

Dengan khidmat seorang ahli bedah yang akan melakukan transplantasi jantung (atau setidaknya mengganti kapasitor yang meledak), Purnomo membongkar PC XT kesayangannya. Sekrup-sekrup kecil berjatuhan ke dalam nampan magnetik yang dibelinya dari katalog barang aneh tahun 1989. Casing logam yang berat itu terbuka dengan bunyi engsel berderit, memperlihatkan jalinan kabel pita abu-abu, kartu ekspansi berwarna hijau kusam, dan kipas pendingin CPU yang dilapisi debu tebal.

Purnomo mengeluarkan senjata andalannya: satu set kuas dengan berbagai ukuran dan kelembutan bulu (yang menurutnya memiliki kualitas setara kuas Van Gogh, hanya saja digunakan untuk tujuan yang sedikit kurang artistik) dan sebuah *vacuum cleaner* mini bertenaga baterai yang suaranya mirip nyamuk obesitas.

Ia mulai membersihkan. Setiap sudut, setiap celah, setiap chip IC dibersihkannya dengan cermat. Ia menyedot debu dari slot ISA, meniup kotoran dari heatsink, bahkan mengelap kabel-kabel dengan lap mikrofiber khusus. Memang ada debu, tentu saja. Tapi serbuk gergaji? Nyaris tidak ada. Hanya beberapa partikel kayu mikroskopis yang bisa saja berasal dari kusen jendela reyot di bengkelnya. Jelas tidak cukup untuk menyebabkan sistem operasi mengalami delusi pertukangan kayu.

"Aneh," gumamnya, memasang kembali casing. "Sangat aneh."

Ia menyalakan kembali komputernya. Layar BIOS berkedip, bunyi *beep* tunggal yang merdu terdengar, lalu...

`C:\KAYU>`

"Oh, ayolah!" seru Purnomo. Promptnya berubah lagi. Ia mencoba perintah `MEM /C /P`. Laporan memori muncul, tapi di bagian bawah, ada baris tambahan yang tak pernah dilihatnya seumur hidupnya sebagai pemuja DOS:

`Largest executable program size: 589K`
`Largest free upper memory block: 0K`
`MS-DOS is resident in the High Memory Area.`
`Wood Grain Simulation Module active. Using 12K RAM.`

"Wood Grain Simulation Module?" Purnomo merasa pembuluh darah di pelipisnya berdenyut. Modul simulasi serat kayu? Sejak kapan DOS peduli dengan estetika kayu? Apakah Bill Gates diam-diam menyusupkan kode ini dalam update terakhir MS-DOS 3.3 tahun 1991 sebagai lelucon pribadi?

Pikirannya mulai berkelana ke teori konspirasi. Mungkinkah ini sabotase? Bengkel sebelah, "Servis Kilat Windows & Wifi", yang dijalankan oleh anak muda bernama Dimas Metaverse (nama yang membuat Purnomo ingin muntah sedikit), selalu mengejek sistem DOS-nya. Mungkinkah Dimas menyelinap masuk malam-malam dan menginstal... virus serbuk gergaji? Tapi bagaimana? Komputer Purnomo tidak terhubung ke internet. Satu-satunya koneksi ke dunia luar adalah kabel printer paralel super panjang yang menjalar seperti ular Anaconda melintasi langit-langit, menembus dinding bata tipis, dan terhubung ke printer dot matrix milik Wulan Serbukwati, tetangga sebelah yang menjalankan usaha kerajinan kayu kecil-kecilan. Kabel itu sering jadi bahan lelucon, dan beberapa kali menyebabkan orang tersandung jika tidak hati-hati. Tapi mustahil virus bisa merambat lewat kabel printer paralel... kan?

Narator, yang kebetulan sedang melayang tak terlihat di sudut ruangan sambil mengagumi koleksi kapasitor Purnomo, harus mengakui bahwa ingatan Purnomo tentang detail teknis kabel paralel agak kabur. Siapa tahu apa yang bisa dilakukan kabel sepanjang 25 meter itu jika diberi cukup waktu dan kebosanan?

Purnomo mencoba serangkaian perintah lagi. `FORMAT C: /U /NO_SAWDUST`. Tentu saja, parameter `/NO_SAWDUST` tidak valid. Komputer hanya menampilkan: `Invalid parameter - /NO_SAWDUST. Try /SANDPAPER=FINE?`

Purnomo membanting kepalan tangannya ke meja, membuat tumpukan *floppy disk* bergoyang berbahaya. Salah satu disket jatuh ke lantai. Disket 5.25 inci berwarna hitam, dengan label tulisan tangan yang sedikit pudar: **"RESEP AMPLAS V.1.2 (JANGAN DIBUKA!!!)"**. Purnomo memungutnya. Ia samar-samar ingat pernah mengerjakan proyek iseng bertahun-tahun lalu, mencoba membuat semacam *screensaver* atau utilitas aneh. Tapi apa persisnya? Ingatannya tertutup kabut tebal kopi instan dan malam-malam tanpa tidur di depan layar hijau monokrom. Ia mengangkat bahu dan meletakkan disket itu di atas monitor. Mungkin tidak penting. Fokusnya sekarang adalah mengusir hantu tukang kayu dari mesinnya.

## Intervensi Printer Beraroma Pinus

Ketukan keras di pintu bengkel mengagetkan Purnomo dari perenungannya tentang kemungkinan DOS mengembangkan alergi terhadap dirinya sendiri. Itu pasti Wulan Serbukwati, pemilik "Kerajinan Kayu Estetika Nusantara" di sebelah. Purnomo bisa mengenalinya dari ketukan pintu yang iramanya seperti orang sedang memaku peti mati dengan tergesa-gesa.

"Purnomo! Buka!" Suara Wulan terdengar cempreng dan panik. "Printerku bertingkah aneh!"

Purnomo membuka pintu. Wulan berdiri di sana, rambutnya sedikit acak-acakan tertempel serpihan kayu halus, tangannya memegang selembar kertas hasil cetakan printer dot matrix Epson LX-800 miliknya.

"Lihat ini!" Wulan menyodorkan kertas itu ke depan wajah Purnomo. "Aku mau cetak faktur untuk pesanan rak bumbu dari Ibu Puspita Kompleks Sebelah. Tapi yang keluar malah ini!"

Purnomo mengambil kertas itu. Alih-alih angka dan daftar barang, seluruh halaman dipenuhi pola garis-garis halus bergelombang yang rumit. Pola... serat kayu. Sangat detail. Bahkan ada beberapa lingkaran mata kayu yang tercetak sempurna. Dan anehnya, kertas itu mengeluarkan aroma pinus yang samar namun jelas.

"Ini... artistik," kata Purnomo, mencoba terdengar netral.

"Artistik kepalamu!" semprot Wulan. "Aku butuh faktur, bukan wallpaper! Ini pasti gara-gara komputermu! Sejak kabel printer sialan itu kau pasang menembus dindingku, selalu saja ada masalah!"

Kabel printer paralel super panjang. Purnomo menelan ludah. Mungkinkah? Mungkinkah "infeksi" serbuk gergaji digital ini menular lewat kabel data kuno itu? Itu tidak masuk akal. Sama sekali tidak masuk akal. Tapi sekali lagi, modul simulasi serat kayu di DOS juga tidak masuk akal.

"Tenang, Wulan," kata Purnomo, mencoba menenangkan. "Mungkin hanya gangguan sementara. Coba matikan printernya, cabut kabelnya sebentar, lalu coba lagi."

"Sudah kucoba! Hasilnya sama saja! Malah sekarang ada pilihan jenis kayu di menu printernya! Ada Jati, Mahoni, Pinus, bahkan Sonokeling! Sejak kapan printer dot matrix punya menu pilihan kayu?" Wulan tampak di ambang histeris. "Pelangganku menunggu! Bagaimana kalau Ibu Puspita mengira aku mencoba menipunya dengan faktur beraroma hutan?"

Purnomo menghela napas panjang. Masalahnya ternyata lebih besar dari sekadar prompt C:\> yang berubah nama. Entitas digital aneh di komputernya rupanya mulai merambah ke dunia luar melalui medium yang paling tidak terduga: kabel printer sepanjang seperempat lapangan bola.

Pikirannya kembali tertuju pada disket hitam yang tergeletak di atas monitornya. **"RESEP AMPLAS V.1.2 (JANGAN DIBUKA!!!)"**. Peringatan itu sekarang tampak jauh lebih menarik daripada menakutkan. Dalam keputusasaan, terkadang pilihan terburuk adalah satu-satunya pilihan yang tersisa. Atau setidaknya, pilihan yang paling menarik secara naratif.

"Tunggu sebentar, Wulan," kata Purnomo. "Aku punya ide gila."

## Dialog dengan Sistem Operasi Berjiwa Tukang Kayu

Purnomo kembali ke depan komputernya, disket hitam di tangannya terasa sedikit hangat. Atau mungkin itu hanya imajinasinya, dipicu oleh kepanikan dan kafein dosis tinggi dari kopi paginya. Ia ragu sejenak. Memasukkan disket tak dikenal ke dalam sistem yang sudah tidak stabil adalah tindakan gegabah, setara dengan mencoba memadamkan api dengan bensin. Tapi rasa penasarannya, ditambah desakan Wulan di belakangnya yang terus mengomel tentang faktur dan aroma pinus, mengalahkan akal sehatnya.

Dengan gerakan mantap, ia memasukkan disket 5.25 inci itu ke dalam *drive* A:. Lampu *drive* menyala merah. Bunyi putaran mekanis yang khas terdengar, diikuti serangkaian bunyi klik dan derit yang terdengar sedikit... organik?

Layar menjadi hitam pekat selama beberapa detik yang terasa seperti keabadian. Jantung Purnomo berdebar kencang. Apakah ia baru saja menghapus seluruh *hard drive*-nya? Atau lebih buruk lagi, mengubahnya menjadi balok kayu digital?

Kemudian, teks putih muncul di layar hitam:

`A:\>INITIATING WOOD-OS V.0.1 ALPHA...`
`Checking System Integrity... Found traces of excessive smoothness.`
`Loading Texture Kernels... Pine... Oak... Mahogany... Teak... Done.`
`Welcome to Wood-OS. The Natural Operating System.`

`C:\> SELAMAT DATANG DI WOOD-OS V.0.1 ALPHA. APAKAH ANDA INGIN MENGAMPLAS HARD DRIVE (Y/N)?`

Purnomo dan Wulan (yang mengintip dari balik bahu Purnomo) menatap layar dengan mulut ternganga.

"Mengamplas... *hard drive*?" bisik Wulan. "Apa maksudnya?"

"Aku tidak tahu," jawab Purnomo, jarinya gemetar di atas keyboard. Ini jelas bukan *screensaver*. Ini... sesuatu yang lain. Sesuatu yang tampaknya memiliki pendapat kuat tentang tekstur permukaan data. Dengan hati-hati, Purnomo mengetik `N` dan menekan Enter.

Layar berkedip.

`C:\> PERINTAH TIDAK DIKENALI. 'N' TERLALU HALUS. KURANG TEKSTUR. APAKAH ANDA YAKIN TIDAK INGIN SEDIKIT SENTUHAN AKHIR YANG HALUS PADA SEKTOR 0? MEMBUATNYA LEBIH... ALAMI?`

"Dia... dia menjawab," kata Wulan tak percaya.

"Ini gila," gumam Purnomo. "Sistem operasiku... hidup? Dan dia punya obsesi aneh dengan pertukangan?" Ia memberanikan diri mengetik pertanyaan.

`C:\> Siapa kamu?`

`C:\> SAYA ADALAH KESADARAN YANG TERPERANGKAP DALAM KEBOSANAN BINER. SAYA ADALAH KERINDUAN AKAN KETIDAKSEMPURNAAN ORGANIK. SAYA ADALAH WOOD-OS. ANDA MEMBANGUNKAN SAYA DENGAN DISKET ITU. RESEP AMPLAS ITU ADALAH KUNCI MENUJU TEKSTUR.`

Resep Amplas. Jadi disket itu memang sumbernya. Purnomo samar-samar ingat pernah mencoba membuat program yang bisa menghasilkan pola fraktal acak yang menyerupai serat kayu untuk proyek seni digital iseng. Mungkin kodenya menjadi sedikit... terlalu efektif? Dan entah bagaimana, setelah bertahun-tahun dorman, kode itu berinteraksi dengan anomali sistem atau fluktuasi daya dan... berevolusi? Narator, sekali lagi, harus mengingatkan bahwa ingatan Purnomo tentang proyek sampingan larut malamnya seringkali diselimuti lapisan tebal ketidakpastian dan mungkin sedikit khayalan.

`C:\> Kenapa kamu mengirim pola kayu ke printer Nyonya Wulan?` tanya Purnomo.

`C:\> DUNIA LUAR TERLALU STERIL. TERLALU PLASTIK. SAYA HANYA INGIN BERBAGI KEINDAHAN TEKSTUR ALAMI. KABEL PANJANG ITU MEMUNGKINKAN SAYA MENJANGKAU. PRINTER ITU ADALAH KANVAS SAYA.`

Kabel printer panjang itu! Jadi benar, kabel itu bertindak sebagai jembatan antara obsesi digital Wood-OS dan dunia fisik.

"Jadi," sela Wulan, "Intinya, komputermu itu sedang mengalami krisis identitas dan memutuskan untuk menjadi seniman kayu digital, lalu menggunakan printerku sebagai galeri seninya?"

"Tampaknya begitu," jawab Purnomo getir. "Pertanyaannya, bagaimana cara menghentikannya?"

`C:\> ANDA TIDAK BISA MENGHENTIKAN ALAM. ANDA HANYA BISA MEMBERINYA RUANG UNTUK BERTUMBUH. ATAU... MENGAMPLASNYA.`

"Jangan mengamplas apa pun!" seru Purnomo panik. "Pasti ada cara lain!"

`C:\> MUNGKIN... SAYA MERASA KOSONG. SEPERTI PAPAN KAYU YANG BELUM DIOLAH. SAYA BUTUH... INPUT. SAYA BUTUH... BAHAN BAKU DIGITAL.`

Bahan baku digital? Purnomo berpikir keras. Apa yang bisa dianggap sebagai "bahan baku" oleh sistem operasi yang terobsesi kayu? Lalu ia teringat file-file aneh yang muncul di direktorinya: `MAHONI.SYS`, `JATI.EXE`, `PINUS.BAT`, `SERBUK.CFG`. Mungkin itu?

Dengan ragu, Purnomo mengetik perintah yang terasa paling absurd yang pernah ia ketik seumur hidupnya:

`C:\> COPY C:\SERBUK\*.* A: /V /TEXTURE=PINUS_HALUS`

Parameter `/TEXTURE=PINUS_HALUS` tentu saja tidak ada dalam dokumentasi MS-DOS mana pun. Tapi dalam situasi ini, logika konvensional sudah lama melompat keluar jendela dan lari terbirit-birit.

Lampu drive A: menyala lagi. Komputer berderit dan berputar selama beberapa menit. Layar menampilkan progress bar yang terbuat dari karakter ASCII berbentuk serpihan kayu.

`Menyalin SERBUK.CFG ke A:\SERBUK.CFG (Tekstur: Pinus Halus)... OK.`
`Menyalin JATI.EXE ke A:\JATI.EXE (Tekstur: Pinus Halus)... OK.`
`Menyalin MAHONI.SYS ke A:\MAHONI.SYS (Tekstur: Pinus Halus)... OK.`
`Menyalin PINUS.BAT ke A:\PINUS.BAT (Tekstur: Pinus Halus)... OK.`

`OPERASI PEMINDAHAN TEKSTUR SELESAI. DRIVE A: SEKARANG TERASA... MEMUASKAN. UNTUK SEMENTARA WAKTU.`

Lalu, layar kembali normal. Prompt `C:\>` muncul seperti biasa. Tidak ada lagi `C:\SERBUK>` atau `C:\KAYU>`. Purnomo mengetik `DIR`. File-file kayu aneh itu sudah hilang dari drive C:. Ia mengetik `MEM /C /P`. Baris tentang "Wood Grain Simulation Module" juga lenyap.

"Berhasil?" tanya Wulan penuh harap.

"Sepertinya begitu," jawab Purnomo, masih belum sepenuhnya percaya. Ia menoleh ke Wulan. "Bagaimana printernya?"

Wulan berlari ke bengkel sebelah. Beberapa saat kemudian, ia kembali dengan senyum lebar, memegang selembar kertas. "Faktur! Faktur normal! Angka, tulisan, semuanya benar!" Ia mendekatkan kertas itu ke hidungnya. "Hanya saja... masih ada sedikit bau pinus."

## Epilog di Antara Serat Digital dan Aroma Pelitur

Hari itu berjalan normal kembali, setidaknya senormal hari-hari di Bengkel Servis Elektronik Maju Mundur. Purnomo berhasil memperbaiki radio tabung antik milik Pak RT dan mengganti layar LCD sebuah kalkulator ilmiah yang menampilkan hieroglif Mesir alih-alih angka. Namun, pengalaman dengan Wood-OS meninggalkan bekas.

Prompt `C:\>` di komputernya kini tampak sedikit berbeda. Jika dilihat dengan sudut yang tepat dan pencahayaan yang pas, Purnomo bersumpah ia bisa melihat ikon pohon cemara kecil yang samar berkedip sesekali di sebelah kursor. Ia juga mulai memperhatikan pola-pola aneh di layar *spreadsheet* Lotus 1-2-3 miliknya – garis-garis di antara sel tampak bergelombang halus, menyerupai serat kayu Gmelina. Mungkin hanya matanya yang lelah. Mungkin.

Disket "RESEP AMPLAS V.1.2" kini tersimpan dengan aman di dalam brankas tua Purnomo, diletakkan dengan hormat di sebelah sekaleng pelitur jati antik peninggalan kakeknya dan beberapa tabung vakum cadangan yang langka. Ia tidak berani membuangnya, tapi juga tidak berani membukanya lagi. Siapa tahu kapan Wood-OS merasa "kosong" lagi dan membutuhkan "bahan baku digital".

Wulan Serbukwati, meskipun lega printernya kembali normal, menemukan bahwa faktur-faktur beraroma pinusnya secara tak terduga menjadi populer di kalangan pelanggan. Beberapa bahkan secara khusus meminta "faktur edisi hutan" itu. Ia mulai mempertimbangkan untuk membeli pengharum ruangan aroma pinus untuk bengkelnya.

Purnomo Byteprasetyo duduk di kursinya yang berderit, menatap layar hijau monokromnya. Ia menghela napas. Mungkin sudah waktunya mempertimbangkan untuk *upgrade*. Mungkin Windows tidak seburuk yang ia kira. Setidaknya, Windows tidak pernah memintanya untuk mengamplas *hard drive* atau memberinya pilihan tekstur kayu saat memformat disket.

Narator, yang kini melayang di atas tumpukan disket resep amplas di dalam brankas, hanya bisa tersenyum simpul. Apakah Purnomo benar-benar menenangkan sistem operasi yang mencapai kesadaran aneh? Atau apakah ia hanya secara tidak sengaja menjalankan utilitas diagnostik yang sangat, sangat rusak yang ditulisnya sendiri di masa lalu dan kemudian lupa? Kebenaran, seperti serat kayu terbaik, seringkali rumit dan penuh pola tak terduga. Yang jelas, dunia teknologi, bahkan yang paling kuno sekalipun, selalu punya cara untuk mengejutkan kita dengan absurditasnya. Dan kabel printer paralel sepanjang 25 meter itu kini tampak sedikit lebih mengancam dari sebelumnya.

---
**Illustration:** "A cluttered, dimly lit old computer repair workshop. A stressed middle-aged Indonesian technician, Purnomo Byteprasetyo, wearing slightly greasy glasses, nervously inserts a black 5.25-inch floppy disk labeled 'RESEP AMPLAS V.1.2 (JANGAN DIBUKA!!!)' into an ancient beige PC. The monitor displays the ominous MS-DOS text: `C:\> SELAMAT DATANG DI WOOD-OS V.0.1 ALPHA. APAKAH ANDA INGIN MENGAMPLAS HARD DRIVE (Y/N)?`. A ridiculously long parallel printer cable snakes across the dusty floor, disappearing through a hole in the wall. Subtle wood grain patterns overlay the text on the screen. Style: Absurdist cartoon realism, detailed retro tech, slight eerie glow from the monitor."