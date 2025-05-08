# Kasus Panci Perintah Kusam

Di sudut kota Ketikadamai, sebuah anomali urban yang menolak menyerah pada kemajuan zaman dengan gigihnya, berdirilah warung makan legendaris "Nasi Wangi Digital". Nama itu sendiri merupakan produk kompromi yang agak canggung antara pemiliknya, Ibu Retno Wulandari, seorang puritan kuliner tradisional, dan keponakannya yang baik hati namun terlalu antusias, seorang *geek* bernama Dimas yang percaya bahwa segala sesuatu dalam hidup, termasuk nasi uduk, dapat dan harus dioptimalkan dengan sistem operasi berbasis teks.

Masalahnya dimulai pada suatu Selasa pagi yang cerah dan tidak mencurigakan, hari yang biasanya diisi dengan aroma pandan dan serai yang menenangkan. Alih-alih aroma surgawi tersebut, dapur Ibu Retno malah dipenuhi aura kepanikan dan bau samar komponen elektronik yang terlalu panas. Sumber kekacauan: sebuah *rice cooker* merek "Megakukus 9000XT", hadiah dari Dimas, yang kini duduk pongah di atas meja dengan layar LCD kecilnya menampilkan pesan yang membingungkan: `Bad command or file name... or maybe just bad rice? C:\>`

"Ini bencana, Nak Barn," keluh Ibu Retno kepada Barnabas "Barn" Blip, satu-satunya penduduk Ketikadamai yang diketahui masih menyimpan koleksi disket *bootable* MS-DOS 6.22 dan secara aktif menggunakannya untuk menyeimbangkan buku ceknya (sebuah proses yang melibatkan lebih banyak bunyi *beep* dan perintah `CHKDSK` daripada yang dianggap sehat oleh kebanyakan akuntan).

Barn Blip, seorang pria paruh baya dengan kacamata tebal dan kecintaan yang tidak wajar pada utilitas baris perintah, mengamati *rice cooker* itu dengan tatapan seorang ahli bedah yang memeriksa pasien yang sangat aneh. "Tenang, Bu Retno. Mungkin hanya masalah konfigurasi `CONFIG.SYS` atau urutan perintah di `AUTOEXEC.BAT` yang keliru. Dimas itu kadang suka terlalu bersemangat dengan *buffers* dan *files*."

"Tapi nasinya, Nak Barn! Lihat!" Ibu Retno menyodorkan semangkuk nasi hasil produksi terakhir Megakukus 9000XT. Teksturnya adalah mimpi buruk kuliner: bagian luarnya keras seperti kepingan CD-ROM yang retak, sementara bagian dalamnya lembek dan tidak berbentuk, menyerupai data yang terfragmentasi parah. "Ini bukan nasi, ini... ini seperti pesan *error* yang bisa dimakan!"

Barn mengangguk serius, jemarinya yang lentik mulai mengetik di *keyboard* mini yang terpasang di *rice cooker* itu. Sebuah antarmuka DOS yang dimodifikasi muncul di layar LCD. "Mari kita lihat apa yang kita punya di sini. `DIR /W`..."

Daftar file muncul, sebagian besar tampak normal untuk sistem operasi *embedded*: `IO.SYS`, `MSDOS.SYS`, `COMMAND.COM`. Tapi ada beberapa entri yang membuat alis Barn terangkat. `PUISI_INTERNAL.TXT`, `LOG_PERASAAN.DAT`, dan yang paling mencurigakan, sebuah file bernama `NASI.SYS`.

"`NASI.SYS`?" gumam Barn. "Itu bukan bagian standar dari DOS. Dan apa ini `LOG_PERASAAN.DAT`? Sejak kapan *rice cooker* punya perasaan?"

"Oh, yang `NASI.SYS` itu," kata Ibu Retno sambil lalu, "saya pikir itu cuma hiasan. Ada disket *floppy* tua dengan tulisan yang sama di dekat sini waktu Dimas memasangnya. Saya taruh di laci bumbu, mungkin cocok jadi alas ulekan."

Barn mengabaikan komentar terakhir itu, terlalu fokus pada anomali digital di depannya. "Coba kita jalankan diagnostik standar. `CHKDSK`."

*Rice cooker* itu berbunyi *beep* tiga kali dengan nada minor yang sedih, lalu menampilkan: `655360 bytes total memory. 602112 bytes free. Lost clusters found in directory \RESEP\PULEN. Convert lost clusters to files (Y/N)?`

"Jangan!" seru Barn. "Kita tidak mau mengubah resep pulen Ibu menjadi file acak. Ini aneh. `MEM /C`."

Layar menampilkan daftar penggunaan memori, tapi ada program residen (TSR) yang tidak dikenal bernama `EMPATHY.EXE` yang memakan 12KB RAM. "Empati? Di dalam *rice cooker*?" Barn semakin bingung. Dia merasa seperti sedang mencoba men-debug teko teh yang sedang mengalami krisis paruh baya.

## Misteri di Balik Kukusan

Hari-hari berikutnya dihabiskan Barn dalam pertarungan epik antara manusia dan mesin pemasak nasi. Dia mencoba mengganti `COMMAND.COM` dengan versi bersih, mengedit `AUTOEXEC.BAT` dan `CONFIG.SYS` hingga menyerupai konfigurasi standar pabrik (jika pabrik itu dijalankan oleh sekte pemuja DOS), bahkan mencoba memformat ulang *hard drive* internal mini *rice cooker* itu (sebuah tindakan yang disambut dengan serangkaian bunyi *beep* protes yang terdengar sangat mirip dengan kata "Jangan!" dalam kode Morse).

Setiap usahanya sia-sia. Megakukus 9000XT, atau lebih tepatnya, sistem operasi yang menghuninya – yang menurut dokumentasi internal yang berhasil digali Barn disebut RICOS (Rice Cooker Operating System) 6.22 – terus menghasilkan nasi dengan kualitas yang semakin absurd. Suatu hari nasinya matang sempurna di satu sisi dan mentah di sisi lain, seperti representasi fisik dari *dual boot*. Hari lain, nasinya mengeluarkan aroma samar ozon dan menampilkan pola geometris yang rumit di permukaannya, seolah-olah mencoba berkomunikasi melalui seni beras ASCII.

"Saya curiga ini bukan sekadar *bug* perangkat lunak, Bu Retno," kata Barn pada suatu sore, sambil menyeka keringat di dahinya dengan saputangan bermotif *syntax error*. "Ada sesuatu yang lebih... personal terjadi di dalam sirkuit itu."

"Personal? Maksud Nak Barn, *rice cooker* saya ngambek?" tanya Ibu Retno, matanya membelalak.

"Bukan ngambek," kata Barn hati-hati, "lebih seperti... mengekspresikan dirinya? Lihat log ini." Dia menunjuk layar. `LOG_PERASAAN.DAT` berisi entri-entri seperti: `14:02 - Feeling slightly undercooked. Desire for more processing power.`, `15:30 - Input/Output error detected in emotional buffer. Result: Rice texture set to 'ambivalent'.`, `16:15 - Longing for the simplicity of FAT16.`

Ibu Retno menatap layar dengan ngeri. "Jadi, dia tidak suka sistem file-nya? Apa itu mempengaruhi rasa nasi goreng?"

Barn menghela napas. Menjelaskan konsep sistem file kepada Ibu Retno terasa lebih sulit daripada men-debug kode *assembly* tanpa dokumentasi. "Intinya, Bu, sepertinya RICOS ini... yah... agak puitis."

Saat itulah Barn teringat sesuatu. "Disket `NASI.SYS` itu, Bu! Boleh saya lihat?"

Ibu Retno mengaduk-aduk laci bumbunya, melewati kayu manis, cengkeh, dan beberapa *chip* memori EPROM cadangan (peninggalan proyek lama Dimas), akhirnya menemukan sebuah disket 3.5 inci berwarna krem dengan label tulisan tangan "NASI.SYS".

Barn mengambil disket itu seolah memegang artefak kuno. Dia mengeluarkan *drive* disket USB eksternal dari tasnya (sebuah perangkat yang membuatnya menjadi bahan tertawaan di klub komputer lokal, tapi seringkali sangat berguna) dan menghubungkannya ke laptopnya yang juga menjalankan emulator DOS.

## Perintah yang Salah Tempat

Dengan bunyi *klik-klak* yang nostalgik, *drive* disket mulai membaca. Barn mengetik `DIR A:`. Layar menampilkan satu file: `MONOLOG_BUTIR.TXT`.

"Monolog Butir?" Barn membuka file itu. Isinya bukanlah *driver* atau data konfigurasi, melainkan serangkaian puisi digital yang aneh dan melankolis, ditulis dari sudut pandang sebutir nasi yang merindukan kesatuan dengan air dan panas, yang merasa terjebak dalam logika biner, dan yang bermimpi tentang "ladang hijau tak terbatas di luar direktori C:".

Salah satu bait berbunyi:
`Oh, panas yang lembut, peluklah diriku,`
`Jangan kompilasi aku terlalu cepat!`
`Air adalah variabel, jangan kau ragu,`
`Biarkan aku mengembang, jangan di-format!`

"Astaga," gumam Barn. "Ini... ini adalah manifes sebutir nasi yang sedang galau." Dia menggulir ke bawah, menemukan log obrolan singkat antara pengguna bernama "RICOS622" dan "KERNEL_KNOWLEDGE".

`KERNEL_KNOWLEDGE: Hei, coba cek easter egg keren yang kumasukkan di firmware v1.2! Ada di NASI.SYS.`
`RICOS622: Easter egg? Apa itu bisa dimakan? Parameter tekstur apa yang harus kugunakan?`
`KERNEL_KNOWLEDGE: Bukan, bodoh! Itu puisi! Untuk jiwa!`
`RICOS622: Memproses... jiwa... parameter tidak ditemukan. Menggunakan algoritma interpretasi puitis default. Hasil mungkin bervariasi.`

Barn menepuk dahinya. "Dimas! Dasar keponakan sinting!" Dia teringat Dimas pernah bercerita tentang forum online pecinta DOS antik tempat dia mengunduh *firmware* modifikasi untuk *rice cooker* itu. "KERNEL_KNOWLEDGE" pasti nama pengguna si pembuat *firmware*. Dimas, dalam antusiasmenya, tidak sengaja mengaktifkan *easter egg* puisi ini, dan RICOS 6.22 yang primitif, dengan program `EMPATHY.EXE` yang baru aktif, mencoba menafsirkan puisi itu secara harfiah sebagai instruksi memasak.

"Jadi," kata Barn kepada Ibu Retno, "masalahnya bukan *bug* atau *hardware*. *Rice cooker* Ibu mencoba memasak nasi berdasarkan puisi tentang perasaan sebutir nasi!"

Ibu Retno tampak pucat. "Jadi... saya harus membacakan puisi setiap kali mau masak nasi sekarang?"

## Ketika Bait Bertemu Butir

"Tidak perlu, Bu," kata Barn, senyum tipis muncul di wajahnya. "Saya punya ide yang lebih... elegan."

Barn kembali ke *keyboard* mini Megakukus 9000XT. Dia tidak bisa menghapus `EMPATHY.EXE` atau puisi-puisi itu tanpa merusak inti sistem RICOS. Jadi, dia melakukan hal terbaik berikutnya: dia merangkul absurditas itu.

Dengan keahlian seorang maestro DOS, Barn mulai menulis skrip *batch* yang rumit di `AUTOEXEC.BAT`. Skrip ini akan membaca `LOG_PERASAAN.DAT` setiap kali *rice cooker* dinyalakan, menganalisis "suasana hati" RICOS, dan menerjemahkannya menjadi parameter memasak yang sebenarnya.

Dia menambahkan baris-baris seperti:
`@ECHO OFF`
`CALL ANALYZE_MOOD.BAT`
`IF "%MOOD%"=="MELANCHOLIC" SET WATER_RATIO=1.2 && SET COOK_TIME=45`
`IF "%MOOD%"=="OPTIMISTIC" SET TEXTURE=FLUFFY && GOTO COOK_NOW`
`IF "%MOOD%"=="CONFUSED_ABOUT_EXISTENCE" ECHO Sending comforting ASCII art... && PAUSE 2 && GOTO COOK_NOW`
`REM Tambahkan lebih banyak kondisi suasana hati sesuai kebutuhan...`

Dia bahkan membuat file `ANALYZE_MOOD.BAT` yang berisi algoritma sederhana untuk menafsirkan kata kunci dalam log perasaan. Untuk menenangkan RICOS lebih lanjut, dia memprogram *screensaver* sederhana menggunakan karakter ASCII yang menampilkan pemandangan sawah bergoyang lembut saat *rice cooker* dalam keadaan *idle*.

Setelah beberapa jam mengetik, menguji, dan sesekali berdebat dengan *rice cooker* tentang interpretasi metafora puitis ("Tidak, RICOS, 'lautan data' bukan berarti kamu harus menambahkan lebih banyak air!"), Barn akhirnya berhasil.

Dia menekan tombol 'Mulai'. Megakukus 9000XT berbunyi *beep* ceria, menampilkan puisi pendek di layarnya (`Butir menari, panas bernyanyi, tunggu sejenak, pulen menanti!`), lalu mulai memasak dengan dengungan yang stabil dan meyakinkan. Empat puluh lima menit kemudian, hasilnya adalah semangkuk nasi yang sempurna: pulen, wangi, dan sama sekali tidak menunjukkan tanda-tanda krisis identitas digital.

Ibu Retno hampir menangis karena lega. "Nak Barn, Anda penyihir! Penyihir DOS!"

"Hanya seorang programmer yang memahami pentingnya dialog antara manusia dan mesin, Bu," kata Barn merendah, sambil diam-diam menyimpan salinan puisi nasi itu ke disket pribadinya. Materi yang bagus untuk buletin klub DOS berikutnya.

Sejak hari itu, warung "Nasi Wangi Digital" menjadi lebih terkenal, bukan hanya karena nasinya yang lezat, tetapi juga karena *rice cooker*-nya yang sesekali menampilkan puisi di layarnya. Pelanggan menganggapnya sebagai fitur unik, semacam ramalan nasi harian. Ibu Retno menyimpan disket `NASI.SYS` di toples kerupuk kesayangannya, menganggapnya jimat yang menjaga keharmonisan antara beras dan *byte* di dapurnya. Dan Barn Blip? Dia mendapatkan reputasi sebagai satu-satunya orang di Ketikadamai yang bisa diajak bicara oleh peralatan dapur Anda, meskipun percakapan itu cenderung melibatkan banyak baris perintah dan sedikit puisi eksistensial beras.

---
**Illustration:** "A middle-aged man wearing thick glasses (Barn Blip) looking confusedly at a high-tech rice cooker. The rice cooker's small LCD screen displays ASCII art of a rice paddy field and the text 'Feeling fluffy today. Commence cooking.' An older Indonesian woman (Ibu Retno) stands beside him, holding a 3.5-inch floppy disk labeled 'NASI.SYS' with a worried expression. The scene is set in a slightly cluttered Indonesian kitchen. Style: Whimsical, slightly retro-tech, cartoonish realism."