# Perintah Gagal di Jalur Air Galon

Di Kota Aglomerasi Ganjil, sebuah metropolis yang trotoarnya terbuat dari spekulas-spekulas filosofis dan lampu merahnya berkedip mengikuti irama detak jantung kolektif warganya yang sedang cemas memikirkan cicilan, berdiri sebuah gedung perkantoran megah bernama Graha Presisi Abstrak. Di lobi gedung inilah, tepat di sebelah tanaman plastik yang daunnya lebih sering dibersihkan daripada jendela direktur utama, bersemayam sebuah dispenser air merek "Tirta Abadi 8-bit". Dispenser ini bukan sembarang dispenser; ia adalah sumber air minum sekaligus sumber kebingungan baru bagi para karyawan, terutama sejak ia mulai menunjukkan gejala aneh: mengeluarkan bunyi *beep* khas *booting* komputer lawas dan menolak mengeluarkan air kecuali jika seseorang bisa menjawab teka-teki logika Boolean yang muncul di layar LCD kecilnya yang biasanya hanya menampilkan suhu air.

## ## Babak Pertama: Panggilan untuk Sang Teknisi Arkais

Semua bermula pada Senin pagi yang sewajarnya muram. Bu Retno, manajer personalia yang terkenal dengan kesabarannya yang setipis kertas faksimili, mendekati dispenser Tirta Abadi 8-bit dengan gelas kosong dan harapan penuh. Alih-alih suara gemericik air yang menenangkan, ia disambut layar LCD yang menampilkan: `C:\>INPUT YES/NO (WATER_AVAILABLE = TRUE AND THIRSTY = TRUE): _`

Bu Retno menghela napas. Ini sudah ketiga kalinya minggu ini. Upaya sebelumnya melibatkan menekan semua tombol secara acak, mencabut dan memasang kembali kabel daya (yang hanya menghasilkan pesan `FATAL ERROR: IMPROPER SHUTDOWN DETECTED. RUN SCANDISK? (Y/N)`), dan bahkan mencoba menyogok dispenser dengan koin receh (yang ditolak dengan pesan `ERROR: INVALID CURRENCY FOR H2O PROTOCOL`).

"Pak Joko!" panggil Bu Retno ke arah resepsionis, yang sedang sibuk merapikan koleksi kliping koran tentang teori konspirasi kadal menguasai dunia. "Tolong telepon lagi teknisi dispenser itu! Yang kemarin datang bawa obeng segede gagang pintu itu!"

Pak Joko mengangguk, meletakkan guntingnya. "Yang namanya Purnomo Kipasangin itu ya, Bu? Yang bajunya selalu bau debu elektronik dan kapur barus?"

"Iya, dia! Suruh cepat datang. Saya sudah hampir dehidrasi memikirkan performa kuartalan departemen IT," keluh Bu Retno, memijat pelipisnya.

Purnomo Kipasangin adalah sosok legendaris di kalangan teknisi barang-barang elektronik uzur di Kota Aglomerasi Ganjil. Ia spesialis dalam memperbaiki perangkat yang oleh orang normal sudah dianggap layak museum atau tempat sampah. Radio tabung, mesin tik elektrik, proyektor *overhead*, dan kini, tampaknya, dispenser air yang kerasukan roh sistem operasi kuno. Ia tiba satu jam kemudian, mengendarai sepeda motor bebek yang knalpotnya mengeluarkan asap beraroma nostalgia sirkuit terbakar. Ia membawa tas perkakas kulit imitasi yang menggembung penuh dengan alat-alat aneh: pembuka *casing* komputer AT, *chip puller*, satu set lengkap *floppy disk* 5.25 inci, dan tentu saja, obeng andalannya yang memang sebesar gagang pintu bergaya kolonial.

"Ada masalah apa lagi dengan unit Tirta Abadi ini, Bu Retno?" tanya Purnomo dengan nada datar, matanya yang sedikit sayu menatap dispenser seolah bertemu kawan lama.

"Masalahnya? Dia pikir dia komputer, Mas Purnomo! Dia minta *input* logika Boolean kalau mau air dingin!" seru Bu Retno, menunjuk layar LCD dengan dramatis.

Purnomo mendekat, mengamati pesan di layar. Bibirnya membentuk senyum tipis, nyaris tak terlihat. "Ah... Disk Operating System. Klasik." Ia mengeluarkan sebuah *floppy disk* dari tasnya, yang bertuliskan `UTILITAS DIAGNOSTIK SERBAGUNA v2.1 (Jangan diformat!)`. "Sepertinya *kernel* hidrasinya mengalami konflik *interrupt request* dengan modul pendingin."

## ## Babak Kedua: Dialog dengan Dispenser Berbasis Teks

Purnomo dengan cekatan membuka panel samping dispenser menggunakan obeng pipih kecil (bukan yang sebesar gagang pintu, itu untuk kasus darurat). Di dalamnya, bukan hanya tabung pendingin dan selang air yang terlihat, tetapi juga sebuah *motherboard* mini berwarna hijau kusam dengan sebuah *chip* besar bertuliskan `AquaChip 8088`. Beberapa kabel pita terhubung ke layar LCD dan sebuah... *floppy disk drive* 3.5 inci yang tersembunyi di balik kompartemen galon.

"Saya curiga ini bukan dispenser standar pabrik," gumam Purnomo, lebih pada dirinya sendiri. Ia mengeluarkan keyboard mini lipat dari tasnya, menyambungkannya ke sebuah port serial tersembunyi di belakang dispenser. Layar LCD berkedip, menampilkan kursor `C:\>_` yang solid.

"Permisi," kata Purnomo, mengetik dengan hati-hati. `dir`

Layar menampilkan daftar file yang aneh:
`AQUA_COLD.EXE 128 KB`
`AQUA_HOT.EXE 110 KB`
`CONFIG.SYS 1 KB`
`AUTOEXEC.BAT 1 KB`
`FILTER_CHECK.COM 5 KB`
`THIRST_QUERY.DLL 22 KB`
`H2O_CORE.SYS 512 KB`
`ERRORLOG.TXT 1024 KB`
`PUISI_AIR.DOC 3 KB`

"Puisi Air?" Bu Retno mengintip dari balik bahu Purnomo. "Dispenser ini punya file puisi?"

Purnomo mengangguk. "Sistem operasi yang baik selalu memiliki ruang untuk seni. Coba kita lihat isinya." Ia mengetik: `type PUISI_AIR.DOC`

Layar menampilkan:
`Wahai molekul bening,`
`Mengalir di pipa hening,`
`Dari galon ke gelas pening,`
`Hidrogen dua, oksigen satu, sungguh penting.`
`Jangan tanya dingin atau panas,`
`Jawab dulu: Logikamu lunas?`

Bu Retno mendengus. "Saya tidak punya waktu untuk puisi dispenser. Bisa diperbaiki tidak, Mas?"

Purnomo mengabaikannya, terhanyut dalam eksplorasi sistem. Ia mencoba menjalankan `AQUA_COLD.EXE`. Layar menampilkan: `ERROR: RESOURCE CONFLICT WITH MODULE 'PENDINGIN_PRIMER'. RUN DIAGNOSTIC? (Y/N)`

Purnomo mengetik `Y`. Serangkaian teks *scrolling* cepat memenuhi layar, diakhiri dengan: `DIAGNOSTIC COMPLETE. ALL SYSTEMS NOMINAL. USER BRAIN CAPACITY ESTIMATED: SUFFICIENT FOR BASIC HYDRATION. REQUIRE EXTERNAL COMMAND FILE 'RESEP_AIR_MURNI.BAT' ON DRIVE A:. INSERT DISK AND PRESS ANY KEY.`

"Nah, ini dia masalahnya," kata Purnomo. "Dia mencari sebuah file *batch* spesifik di *floppy drive*."

"File apa itu? Resep Air Murni?" tanya Bu Retno. "Memangnya air galon ini kurang murni?"

"Ini bukan soal kemurnian harfiah, Bu," jelas Purnomo sabar. "Dalam bahasa DOS, 'resep' bisa berarti sekumpulan perintah, sebuah algoritma. Dispenser ini tidak mau bekerja tanpa instruksi spesifik dari file itu."

"Jadi, Mas Purnomo punya disketnya?"

Purnomo menggeleng. "Saya punya banyak disket utilitas, tapi tidak ada yang namanya `RESEP_AIR_MURNI.BAT`. Ini sepertinya file kustom."

Di sudut lain lobi, lampu neon panjang berkedip-kedip tak menentu. Pak Joko menunjuk ke arahnya. "Mungkin itu penyebabnya, Bu? Lampunya sering begitu sejak dispenser ini error. Jangan-jangan dia mengirimkan sinyal kode Morse alien ke dispenser?"

Purnomo melirik lampu neon itu sekilas. "Kedipan lampu neon jarang sekali mengganggu *boot sector* sebuah sistem berbasis DOS, Pak Joko. Kecuali jika spektrum cahayanya secara spesifik termodulasi untuk mengeksploitasi *bug* di *driver* layar CGA emulasi, tapi kemungkinan itu..." Purnomo terdiam, berpikir sejenak. "...sangat kecil. Abaikan saja lampunya."

## ## Babak Ketiga: Perburuan Disket Legendaris

"Jadi, kita harus mencari disket ini?" Bu Retno terdengar putus asa. "Di mana kita bisa mencari disket antik bernama Resep Air Murni?"

Purnomo mengelus dagunya. "Biasanya, file kustom seperti ini dibuat oleh teknisi sebelumnya, atau mungkin... oleh pencipta dispenser ini sendiri."

"Penciptanya? Siapa yang iseng memasang DOS di dispenser?"

"Ada komunitas penggemar *retro-computing* yang suka melakukan modifikasi aneh. Mungkin ini salah satu proyek mereka," jawab Purnomo. Matanya bersinar redup, membayangkan kemungkinan tersebut. "Saya kenal beberapa kolektor di Kota Aglomerasi Ganjil. Mungkin salah satu dari mereka punya atau tahu tentang disket ini."

Maka, dimulailah perburuan paling absurd dalam sejarah Graha Presisi Abstrak: mencari sebuah *floppy disk* 3.5 inci berisi file `.BAT` untuk memuaskan dahaga sebuah dispenser yang filosofis. Purnomo, dengan Bu Retno yang mengekor dengan cemas (dan haus), mulai menelepon kolega-koleganya sesama pecinta barang uzur.

Telepon pertama adalah ke Pak Bronto Saurus, pemilik toko reparasi "Jaya Elektronika Masa Lalu". "Resep Air Murni? Hmmm," gumam Pak Bronto di ujung telepon, suaranya seperti radio AM yang kurang sinyal. "Tidak pernah dengar. Saya punya disket *game* *Prince of Persia* asli, mau? Atau disket *driver* printer *dot matrix* Epson LX-800?"

Telepon kedua ke Mbak Sinta Memori, seorang seniman digital yang karyanya dibuat hanya menggunakan perangkat lunak dari era 80-an. "Disket? Oh, *darling*, aku sekarang pakai *zip drive*! Lebih *chic*! Tapi coba tanya Kakek Komputer, dia gudangnya barang aneh."

"Kakek Komputer" adalah nama panggilan untuk Pak Timbul Piksel, seorang pensiunan programmer COBOL yang tinggal di pinggiran kota, di rumah yang dipenuhi tumpukan *mainframe* bekas dan monitor CRT. Purnomo dan Bu Retno memutuskan untuk mendatanginya langsung, berharap Kakek Komputer adalah harapan terakhir mereka.

Perjalanan ke rumah Kakek Komputer terasa seperti perjalanan waktu. Jalanan semakin sempit, aspal berganti paving block yang ditumbuhi lumut. Rumah Pak Timbul tersembunyi di balik rerimbunan pohon sawo, pagarnya terbuat dari *casing* PC bekas yang disusun artistik.

Mereka menemukan Pak Timbul sedang duduk di teras, ditemani secangkir teh tubruk dan sebuah laptop *grid compass* (salah satu laptop pertama di dunia).

"Purnomo! Tumben main ke gubuk saya," sapa Pak Timbul ramah. "Ada *byte* apa gerangan?"

Purnomo menjelaskan situasi dispenser DOS dan pencarian disket `RESEP_AIR_MURNI.BAT`. Pak Timbul manggut-manggut, matanya yang keriput berbinar geli.

"Dispenser pakai DOS, ya? Kreatif sekali!" komentarnya. "Resep Air Murni... Resep Air Murni... Sebentar." Pak Timbul masuk ke dalam rumahnya yang remang-remang, terdengar suara barang-barang tua bergeser dan debu beterbangan. Beberapa menit kemudian, ia kembali membawa sebuah kotak sepatu usang.

Di dalamnya, berjejal ratusan *floppy disk*. Setelah mengaduk-aduk beberapa saat, tangannya berhenti pada sebuah disket berwarna biru pudar. Labelnya ditulis tangan dengan spidol permanen yang mulai luntur: `Proyek TirtaLogika - Resep Air Murni v1.0 (FINAL_FINAL)`.

"Ini dia!" seru Pak Timbul bangga. "Dulu saya pernah iseng ikut proyek teman, namanya Guntur. Dia terobsesi membuat 'peralatan rumah tangga cerdas' pakai teknologi lawas. Dispenser itu salah satu prototipenya. Saya yang bantu buat *script* dasarnya."

Bu Retno hampir menangis karena lega. "Jadi, ini disketnya?"

"Betul. Isinya cuma beberapa baris perintah untuk mengatur suhu dan memeriksa sensor galon. Tidak ada yang spesial sebenarnya," kata Pak Timbul merendah. "Guntur itu orangnya agak puitis, makanya nama filenya begitu."

## ## Babak Keempat: Eksekusi Perintah dan Hidrasi Filosofis

Dengan disket berharga di tangan, Purnomo dan Bu Retno bergegas kembali ke Graha Presisi Abstrak. Suasana lobi masih tegang. Pak Joko masih menatap curiga pada lampu neon yang terus berkedip-kedip. Beberapa karyawan lain tampak bergerombol di dekat dispenser, berharap keajaiban terjadi.

Purnomo mendekati dispenser Tirta Abadi 8-bit dengan khidmat, seolah hendak melakukan ritual kuno. Ia meniup debu dari permukaan disket biru pudar itu, lalu dengan hati-hati memasukkannya ke dalam *floppy drive* tersembunyi. Bunyi *klik* lembut terdengar, diikuti suara deru motor *drive* yang khas.

Di layar LCD, Purnomo mengetik `A:` lalu menekan Enter. Kursor berpindah ke `A:\>_`. Ia mengetik `dir`.

`RESEP_AIR~1.BAT 1 KB`

"Itu dia," bisik Purnomo. Tangannya sedikit gemetar saat mengetik perintah final: `RESEP_AIR_MURNI.BAT`

Enter.

Layar LCD menjadi gelap sesaat, lalu menampilkan:
`MEMPROSES RESEP_AIR_MURNI.BAT...`
`SET TEMP_COLD=8C`
`SET FLOW_RATE=NORMAL`
`CHECK GALON_SENSOR... OK`
`CHECK FILTER_LIFE... 78% REMAINING`
`HYDRATION PROTOCOL ENGAGED.`
`C:\>READY`

Terdengar suara *klik* mekanis dari dalam dispenser, diikuti suara dengung lembut kompresor pendingin. Lampu indikator air dingin menyala hijau terang.

Bu Retno menahan napas, lalu menekan tombol air dingin. Gemericik air jernih dan sejuk mengalir deras ke dalam gelasnya. Ia meminumnya dalam satu tegukan panjang. "Akhirnya!" serunya lega.

Para karyawan yang menonton bertepuk tangan pelan. Pak Joko berhenti menatap lampu neon dan mengangkat jempolnya ke arah Purnomo.

Purnomo tersenyum tipis. Ia merasa puas, bukan hanya karena berhasil memperbaiki dispenser, tapi karena berhasil 'berkomunikasi' dengan sebuah entitas digital yang unik. Ia menekan tombol `Esc` pada keyboard mininya.

Layar menampilkan: `C:\>THANK YOU, TECHNICIAN. WATER IS LOGIC MADE LIQUID. DO YOU AGREE? (Y/N)_`

Purnomo berpikir sejenak. Air adalah logika cair? Sebuah konsep yang menarik. Ia mengetik `Y`.

Layar menampilkan: `RESPONSE ACCEPTED. LOGGING OFF.` Dan kembali ke tampilan suhu standar.

"Jadi... sudah beres?" tanya Bu Retno, masih sedikit tak percaya.

"Sudah, Bu. Sistemnya hanya butuh file konfigurasi aslinya," jawab Purnomo sambil merapikan peralatannya. "Tapi saran saya, simpan baik-baik disket ini. Tanpanya, dia bisa 'ngambek' lagi."

"Akan saya simpan di brankas bersama dokumen penting perusahaan," kata Bu Retno serius.

Saat Purnomo hendak pamit, lampu neon di atas mereka tiba-tiba berhenti berkedip dan menyala normal.

"Nah, kan! Saya bilang juga apa!" seru Pak Joko. "Pasti ada hubungannya! Mungkin sinyalnya berhenti setelah dispensernya benar!"

Purnomo melirik ke atas, lalu ke dispenser, lalu kembali ke Pak Joko. "Atau mungkin... hanya kebetulan ballast lampunya akhirnya benar-benar rusak dan berhenti mencoba menyala," katanya datar, sebelum berjalan keluar dari lobi Graha Presisi Abstrak, meninggalkan Bu Retno yang sedang menikmati gelas air keduanya dan dispenser Tirta Abadi 8-bit yang kini kembali berfungsi normal, meski mungkin menyimpan pemikiran-pemikiran logis tentang hidrasi di dalam sirkuit 8-bitnya. Dunia kembali normal, setidaknya senormal mungkin di Kota Aglomerasi Ganjil.

---
**Illustration:** "A slightly melancholic technician, Purnomo Kipasangin, wearing a dusty technician jacket and holding a comically large screwdriver, kneels before a water dispenser. The dispenser has a small LCD screen showing 'C:\>READY' in green text. A 3.5-inch floppy disk drive is visible on its side. Next to him, an exasperated office manager, Bu Retno, is finally drinking a glass of water with immense relief. In the background, a flickering fluorescent light has just stopped flickering."