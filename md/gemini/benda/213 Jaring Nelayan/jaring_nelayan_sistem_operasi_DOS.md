# Perintah Aneh di Tengah Lautan Piksel

Pak Sobirin menatap layar monokrom laptop Kompaq Portable Laut edisi tahan air miliknya dengan kening berkerut. Cahaya hijau redup dari layar memantul di permukaan air laut yang tenang pagi itu, menciptakan pemandangan surealis yang hanya bisa disaingi oleh fakta bahwa ia sedang mencoba menjalankan sebuah *batch file* untuk menebar jaring ikan. Di sekeliling perahu jongkongnya yang diberi nama "Prosesor Bahari", keheningan hanya dipecah oleh suara ombak lembut dan bunyi ketukan jari Pak Sobirin di papan ketik yang dilindungi lapisan karet tebal. Usaha nelayan lain mungkin melibatkan otot dan intuisi, tapi usaha Pak Sobirin melibatkan sintaks yang benar.

Cerita ini bermula dari warisan aneh kakek buyutnya, seorang penemu eksentrik yang percaya bahwa efisiensi puncak penangkapan ikan hanya bisa dicapai melalui otomatisasi berbasis *Disk Operating System*. Hasilnya adalah Jaring DOSkan 5.25", satu-satunya di dunia, sebuah jalinan nilon yang terhubung ke serangkaian *microcontroller* kedap air dan hanya bisa dioperasikan melalui antarmuka baris perintah yang sudah sangat usang. Ini adalah perpaduan antara teknologi bahari abad ke-19 dan teknologi komputasi akhir abad ke-20 yang tidak pernah diminta oleh siapa pun, namun kini menjadi tumpuan hidup Pak Sobirin di Desa Muara Floppy.

## ## Bab Satu: Galat Sintaks di Perairan Tenang

Pagi itu, target Pak Sobirin adalah Ikan Tongkol Hibrida, terkenal karena rasanya yang sedikit mirip *bacon* asap jika dimasak dengan benar. Ia mengetik dengan hati-hati:

`C:\Jaring\> TEBAR.EXE /TARGET:TONGKOL_HIBRIDA /AREA:7B /KEDALAMAN:25M`

Layar berkedip sejenak. Terdengar bunyi 'bip' lemah dari *speaker* laptop. Lalu muncul pesan yang paling ia benci:

`Galat Sintaks.`

Pak Sobirin menghela napas. "Lagi?" gumamnya pada camar laut yang bertengger di ujung perahunya, seolah burung itu adalah *debugger* pribadinya. Camar itu hanya memiringkan kepala, mungkin berpikir ini saat yang tepat untuk meminta bagian dari tangkapan yang belum tertangkap.

Ini sudah ketiga kalinya pagi ini. Kemarin, perintah yang sama bekerja dengan sempurna, menghasilkan tangkapan Tongkol Hibrida yang cukup untuk membeli sebungkus kerupuk udang ukuran jumbo dan satu *floppy disk* baru (merek Bunga Matahari, terkenal karena daya tahannya terhadap air garam).

"Mungkin parameternya berubah?" Pak Sobirin bergumam lagi. Ia mencoba variasi lain.

`C:\Jaring\> CASTNET.BAT -f TONGKOL_HIBRIDA -d 25 -zone 7B`

`Nama berkas tidak ditemukan.`

"Ah, tentu saja," keluhnya. "Itu kan sintaks Unix. Kakek buyut tidak akan pernah serendah itu."

Ia mencoba mengingat-ingat lagi. Apakah ada pembaruan sistem operasi LautOS v2.1 yang ia lewatkan? Apakah jaringnya perlu di-*defrag*? Atau mungkin, hanya mungkin, lautnya sendiri yang sedang mengalami *segmentation fault*? Kemungkinan terakhir ini selalu membuatnya sedikit merinding. Ia pernah mendengar cerita dari nelayan tua tentang hari ketika laut menampilkan layar biru kematian (*Blue Screen of Death*), tapi ia selalu menganggapnya sebagai metafora mabuk tuak.

Ia memutuskan untuk mencoba perintah diagnostik dasar.

`C:\> CHKDSK J: /F`

Di sini, `J:` secara logis mewakili jaringnya. Laptop berderit sejenak, lampu indikator *hard drive* (yang sebenarnya terhubung ke sensor jaring) berkedip-kedip.

`Memeriksa struktur Jaring...`
`Integritas Nilon diperiksa.`
`Sensor Kedalaman OK.`
`Sensor Salinitas melaporkan nilai sedikit asin (normal).`
`Ditemukan 3 simpul longgar pada Sektor 4, Baris 17.`
`Memperbaiki simpul secara otomatis... Selesai.`
`Ruang Jaring Tersedia: 98.7%`

"Hmm, ada simpul longgar," pikir Pak Sobirin. "Mungkin itu masalahnya." Ia merasa sedikit lega. Masalah fisik lebih mudah dipahami daripada galat logis yang abstrak. Ia membayangkan *byte-byte* ikan yang tersangkut di *cluster* jaring yang rusak.

Dengan keyakinan baru, ia mengetik ulang perintah awalnya.

`C:\Jaring\> TEBAR.EXE /TARGET:TONGKOL_HIBRIDA /AREA:7B /KEDALAMAN:25M`

Layar kembali berkedip. Pesan yang sama muncul:

`Galat Sintaks.`

Pak Sobirin memukul pelan sisi laptopnya. "Ayolah, Kompaq tua. Bekerjasamalah." Ia melirik ke arah timur, di mana perahu Pak Dengklik, rivalnya yang menggunakan jaring konvensional dan metode membosankan seperti 'melihat ke air', sudah terlihat menarik hasil tangkapan yang lumayan. Pak Sobirin curiga Pak Dengklik menggunakan semacam *jammer* analog primitif untuk mengganggu frekuensi DOS jaringnya. Sebuah kecurigaan yang tidak berdasar tapi terasa menghibur.

## ## Bab Dua: Konsultasi dengan Teknisi Gaib dan Floppy Disk Misterius

Merasa frustrasi dan kehabisan ide (serta kopi di termosnya), Pak Sobirin memutuskan untuk kembali ke darat dan berkonsultasi dengan Bu Parmi, yang dikenal di Desa Muara Floppy sebagai "Teknisi Gaib Merangkap Dukun Komputer". Bu Parmi adalah seorang wanita paruh baya yang menjalankan warung kelontong kecil, namun di belakang rak-rak mi instan dan sabun colek, ia memiliki koleksi *motherboard* antik, kristal penguat sinyal Wi-Fi (yang menurutnya ditenagai oleh jin), dan tumpukan *floppy disk* berisi mantra-mantra digital yang meragukan.

Warung Bu Parmi berbau unik, perpaduan antara kapur barus, dupa, dan ozon dari monitor CRT tua yang selalu menyala menampilkan *screensaver* pipa-pipa 3D.

"Ada masalah lagi dengan Jaring DOSkan-mu, Sobirin?" tanya Bu Parmi tanpa menoleh, sibuk menyolder sebuah kapasitor ke papan sirkuit sambil menggumamkan sesuatu yang terdengar seperti campuran doa dan spesifikasi teknis.

"Iya, Bu Parmi. Perintah `TEBAR.EXE` tidak mau jalan. Selalu muncul 'Galat Sintaks', padahal kemarin baik-baik saja." Pak Sobirin meletakkan laptop Kompaq-nya di atas meja kasir yang penuh dengan obeng dan jimat penangkal virus (komputer dan influenza).

Bu Parmi akhirnya menoleh, kacamatanya melorot di hidung. Ia mengambil laptop itu, membuka *command prompt*, dan mengetik `VER`.

`LautOS Versi 2.1 (Rilis Stabil Pantai Utara)`

"Versi masih sama," gumam Bu Parmi. Ia lalu mengetik `MEM /C`. "Memori konvensional cukup lega. Tidak ada TSR aneh yang makan sumber daya." Ia terdiam sejenak, matanya menerawang. "Apakah kau sudah mencoba mengganti *font* di layar? Kadang-kadang, entitas digital laut sensitif terhadap estetika tipografi."

Pak Sobirin mengernyit. "Mengganti *font*? Bagaimana itu bisa mempengaruhi jaring?"

"Kau tidak pernah tahu, Sobirin. Dunia digital itu penuh misteri. Mungkin saja ikan-ikan sekarang lebih menyukai Comic Sans daripada Terminal." Bu Parmi mengangkat bahu. "Atau, coba *defrag* lautnya."

"Defrag laut?" Pak Sobirin semakin bingung.

"Ya. Ketik saja `DEFRAG C:\LAUT\*.* /FULL`. Mungkin data ikan terfragmentasi secara spasial."

Pak Sobirin ragu. Perintah itu terdengar berbahaya. Ia membayangkan ikan-ikan tiba-tiba tersusun rapi berdasarkan abjad atau ukuran *file* di dasar laut. "Saya tidak yakin, Bu Parmi. Terakhir kali saya coba perintah eksperimental dari Kakek Buyut, saya tidak sengaja memformat Teluk Cumi-Cumi menjadi FAT16."

Bu Parmi terkekeh. "Ah, ya. Aku ingat. Cumi-cuminya jadi agak... *pixelated* selama seminggu." Ia lalu merogoh laci kasirnya, melewati tumpukan koin kuno dan kabel serial, lalu mengeluarkan sebuah *floppy disk* 5.25 inci berwarna krem pudar. Labelnya ditulis tangan dengan spidol permanen yang hampir luntur: `IKAN_RAHASIA.TXT`.

"Ini," kata Bu Parmi, menyerahkan disket itu kepada Pak Sobirin. "Peninggalan kakekmu juga. Aku menemukannya terselip di dalam manual *printer dot matrix* tua miliknya. Mungkin ada petunjuk di dalamnya. Tapi hati-hati, Sobirin. File teks dari kakekmu kadang lebih membingungkan daripada pesan galat itu sendiri."

Pak Sobirin menerima disket itu dengan perasaan campur aduk antara harapan dan waswas. Ia tahu reputasi kakek buyutnya. Petunjuknya bisa jadi berupa resep gulai ikan atau puisi filosofis tentang hubungan antara *byte* dan umpan.

## ## Bab Tiga: Badai Mendekat dan Perintah yang Tak Terduga

Kembali di atas perahu "Prosesor Bahari", awan gelap mulai berkumpul di cakrawala. Angin bertiup lebih kencang, membawa aroma garam dan ozon—pertanda badai akan segera datang. Pak Sobirin tahu waktunya hampir habis. Jika ia tidak segera menebar jaring dengan benar, ia akan pulang dengan tangan hampa, atau lebih buruk lagi, terjebak badai dengan laptop yang baterainya hampir habis.

Ia menatap *floppy disk* `IKAN_RAHASIA.TXT` di tangannya. Disket itu terasa tipis dan rapuh, artefak dari masa lalu yang entah bagaimana masih relevan dengan masalahnya saat ini. Dengan hati-hati, ia memasukkannya ke dalam *floppy drive* eksternal yang terhubung ke Kompaq-nya melalui kabel paralel yang sudah getas.

Drive berputar dengan suara mekanis yang khas, seperti kenangan yang sedang dimuat. Pak Sobirin mengetik:

`A:\>`
`A:\> TYPE IKAN_RAHASIA.TXT`

Layar menampilkan teks berikut:

`Wahai pencari nafkah digital di samudera data,`
`Jika perintah tak lagi kuasa,`
`Dan target menolak nama,`
`Janganlah kau paksa dengan kata kerja biasa.`

`Bukan `TEBAR` yang membuka gerbang rezeki,`
`Bukan `CAST` yang menarik simpati,`
`Laut ini mendengar, ia menunggu tanya,`
`Gunakanlah `ASK`, ungkapkan keinginanmu secara terbuka.`

`Parameter bukan sekadar nama dan angka,`
`Tapi pertanyaan yang menyentuh jiwa (jika ikan memilikinya).`
`Formatnya? Ah, pikirkan sendiri. Petunjuk sudah diberi.`
`(P.S. Jangan lupa ganti oli mesin perahu setiap 5000 mil laut)`

Pak Sobirin membaca teks itu berulang kali. Puisi? Petunjuk teknis dalam bentuk puisi? Dan ada pengingat ganti oli? Kakek buyutnya memang aneh. Tapi inti pesannya jelas: gunakan perintah `ASK`, bukan `TEBAR` atau `CAST`. Dan pertanyaannya harus spesifik.

Ia teringat legenda lokal tentang Ikan Mas Koki Cerdas v3.1. Seekor ikan mas koki yang konon memiliki kecerdasan buatan setara kalkulator ilmiah, mampu memprediksi cuaca, dan—yang paling penting—memiliki rasa yang luar biasa lezat jika dimasak dengan bumbu `CONFIG.SYS` yang tepat. Selama ini ia menganggapnya hanya dongeng nelayan. Tapi mungkin... mungkin Jaring DOSkan ini dirancang khusus untuk target yang tidak biasa seperti itu?

Dengan secercah harapan terakhir sebelum badai benar-benar mengamuk, Pak Sobirin mulai mengetik perintah baru, mengikuti logika puisi aneh itu.

`C:\Jaring\> ASK /Q:"APAKAH_DI_AREA_7B_KEDALAMAN_25M_TERDAPAT_IKAN_MAS_KOKI_CERDAS_V3.1_YANG_BERSEDIA_DITANGKAP_UNTUK_MAKAN_MALAM?" /A /Y`

Parameter `/Q` untuk *query* (pertanyaan), `/A` untuk *acknowledge* (mengakui kemungkinan adanya kesadaran pada target), dan `/Y` untuk konfirmasi otomatis (karena ia tidak punya waktu untuk dialog lebih lanjut).

Ia menekan Enter dengan jantung berdebar.

Tidak ada pesan galat.

Sebaliknya, laptop mengeluarkan serangkaian bunyi bip-bip-bup yang merdu, hampir seperti nada sambung modem kuno. Lampu-lampu indikator di sepanjang tepi jaring mulai berkedip dalam pola yang kompleks. Dan kemudian, dengan desisan hidrolik lembut yang tidak pernah ia dengar sebelumnya, Jaring DOSkan 5.25" itu meluncur mulus ke dalam air, menebar dirinya dengan presisi geometris yang sempurna.

Angin semakin kencang. Hujan mulai turun. Tapi Pak Sobirin hanya bisa menatap takjub pada jaringnya yang kini tenggelam perlahan ke kedalaman yang dituju, seolah ditarik oleh logika digital yang tak terlihat.

## ## Bab Empat: Negosiasi dengan Hasil Tangkapan Berbasis Teks

Penantian terasa lama, diiringi deru angin dan hujan. Pak Sobirin menatap layar laptopnya, yang kini menampilkan bilah kemajuan (`Progress Bar`) bergaya ASCII:

`MENUNGGU RESPON TARGET... [#######...........]`

Tiba-tiba, bilah kemajuan terisi penuh. Laptop mengeluarkan bunyi 'ding!' yang nyaring. Tali jaring mulai menegang. Ada sesuatu yang tertangkap! Sesuatu yang terasa... berat secara komputasional.

Dengan susah payah, menggunakan tuas engkol manual (karena fitur `RETRACT.EXE` memerlukan *patch* yang belum ia instal), Pak Sobirin menarik jaringnya. Semakin dekat ke permukaan, ia melihat kilatan emas di antara jalinan nilon. Bukan sekumpulan ikan, tapi satu sosok saja.

Saat jaring terangkat sepenuhnya dari air, Pak Sobirin ternganga. Di tengah jaring, terjerat dengan sopan, duduk seekor ikan mas koki berwarna emas cemerlang. Ukurannya tidak terlalu besar, tapi yang membuatnya luar biasa adalah sepasang kacamata kecil berbingkai kawat yang bertengger di hidungnya (atau bagian yang menyerupai hidung) dan sebuah batu tulis mini yang dipegangnya dengan sirip. Di batu tulis itu, tertulis dengan kapur basah:

`QUERY DITERIMA. SAYA V3.1. SIAP NEGOSIASI.`

Pak Sobirin mengucek matanya. Hujan dan air laut mungkin memengaruhi penglihatannya. Tapi tidak, ikan itu nyata. Kacamata itu nyata. Batu tulis itu nyata.

Laptop berbunyi bip lagi. Pesan baru muncul di layar:

`TARGET TERIDENTIFIKASI: Ikan Mas Koki Cerdas v3.1`
`STATUS: Bersedia Berkomunikasi (Antarmuka Teks Aktif)`
`MENUNGGU INPUT PENGGUNA:`

Pak Sobirin menatap ikan itu. Ikan itu balas menatapnya (atau begitulah kelihatannya di balik kacamata). Keheningan yang canggung menyelimuti perahu, hanya dipecah suara badai yang semakin menjadi.

"Err... Halo?" kata Pak Sobirin ragu-ragu ke arah laptop, merasa konyol berbicara pada ikan melalui baris perintah.

Layar menampilkan: `INPUT DITERIMA. MOHON GUNAKAN SINTAKS YANG BENAR.`

Pak Sobirin menghela napas. Tentu saja. Ia mengetik:

`C:\> MSG /TARGET:IKAN_V31 "APA KABAR?"`

Batu tulis ikan itu terhapus secara misterius, lalu muncul tulisan baru: `BAIK. SEDIKIT LEMBAB. PARAMETER PENANGKAPAN ANDA CUKUP SOPAN. APA MAU ANDA?`

Pak Sobirin berpikir sejenak. Awalnya ia ingin menangkap ikan ini untuk makan malam. Tapi sekarang... rasanya aneh. Ia mengetik:

`C:\> QUERY /TARGET:IKAN_V31 "TUJUAN AWAL ADALAH KONSUMSI. NAMUN SITUASI BERKEMBANG. APAKAH ADA ALTERNATIF KERJASAMA?"`

Ikan itu tampak berpikir (siripnya mengetuk-ngetuk batu tulis). Tulisan baru muncul: `ALTERNATIF DIMUNGKINKAN. SAYA MEMILIKI KEMAMPUAN ANALISIS DATA KELAUTAN TINGKAT LANJUT & PREDIKSI STOK IKAN. SAYA MEMBUTUHKAN AKSES KE SUMBER DAYA INFORMASI (INTERNET VIA JARING ANDA?) DAN PAKAN BERKUALITAS (NON-GENERIC).`

Pak Sobirin tercengang. Ikan ini menawarkan diri menjadi konsultan perikanan pribadinya? Ini jauh lebih baik daripada makan malam sekali saja (meskipun ia masih penasaran soal rasa *bacon* asap itu).

`C:\> AGREE /TARGET:IKAN_V31 /TERMS:"AKSES_INTERNET_TERBATAS_VIA_MODEM_JARING_56K, PAKAN_PREMIUM_DIET_KHUSUS, KERJASAMA_ANALISIS_TANGKAPAN"`

Tulisan di batu tulis: `DEAL. MOHON SAYA DILEPASKAN DARI JARING DAN DITEMPATKAN DI WADAH YANG LAYAK DENGAN KONEKTIVITAS DATA.`

Pak Sobirin tersenyum lebar, untuk pertama kalinya hari itu. Ia berhasil mendapatkan sesuatu yang jauh lebih berharga daripada sekadar ikan tangkapan biasa. Ia mendapatkan mitra bisnis—yang kebetulan bersisik dan berkacamata.

## ## Bab Lima: Era Baru Perikanan Berbasis DOS dan Pop-Up Iklan Rumput Laut

Beberapa minggu kemudian, kehidupan Pak Sobirin berubah drastis. Ikan Mas Koki Cerdas v3.1, yang kini dipanggil "Koki" (karena lebih mudah diketik daripada nama lengkapnya), tinggal dengan nyaman di sebuah akuarium khusus di atas perahu "Prosesor Bahari", lengkap dengan antena Wi-Fi mini yang terhubung ke modem Jaring DOSkan.

Setiap pagi, sebelum melaut, Pak Sobirin akan memulai sesi konsultasi:

`C:\Konsultasi\> RUN ANALISIS_CUACA_LOKAL.BAT /TARGET:KOKI`
`C:\Konsultasi\> ASK /TARGET:KOKI /Q:"REKOMENDASI_TARGET_IKAN_HARI_INI_BERDASARKAN_PROFITABILITAS_DAN_KEBERLANJUTAN?"`

Koki, melalui antarmuka teks di layar Kompaq, akan memberikan analisis mendalam, lengkap dengan grafik ASCII sederhana tentang kepadatan plankton dan pola migrasi ikan teri. Hasil tangkapan Pak Sobirin melonjak. Ia kini bisa menangkap ikan sesuai pesanan pasar dengan presisi luar biasa ("Tiga Kerapu, ukuran sedang, preferensi: sedikit pemalu").

Pak Dengklik hanya bisa melongo melihat kesuksesan Pak Sobirin yang mendadak dan tak dapat dijelaskan. Ia mencoba mengamati dari jauh, tapi yang ia lihat hanyalah Pak Sobirin yang sibuk mengetik di laptop tuanya dan sesekali berbicara pada akuarium. Pak Dengklik akhirnya menyimpulkan bahwa Pak Sobirin mungkin sudah sedikit gila, tapi jelas gila yang menguntungkan.

Tentu saja, sistem ini tidak sempurna. Kadang-kadang, saat Pak Sobirin sedang serius mengetik perintah `RETRIEVE.EXE` untuk menarik jaring berisi kakap merah pilihan, layar laptopnya tiba-tiba menampilkan:

`--- PESAN SPONSOR ---`
`DISKON 15% UNTUK RUMPUT LAUT KERING MERK 'SAMUDERA SEGAR'!`
`Ketik 'RUMPUT_ENAK' untuk info lebih lanjut!`
`----------------------`

Koki, rupanya, telah menemukan cara memonetisasi koneksi internet terbatasnya dengan menjual ruang iklan pop-up kepada pedagang rumput laut antar-karang. Pak Sobirin hanya bisa pasrah. Setidaknya, ia kini tahu di mana mendapatkan rumput laut dengan harga bagus.

Sore hari, setelah selesai bekerja, Pak Sobirin terkadang iseng mengetik:

`C:\Games\> GORILLA.BAS`

Dan di layar monokrom itu, ia dan Koki (yang memberikan saran sudut dan kecepatan lemparan via batu tulisnya) akan bermain game klasik itu, dua makhluk dari dunia yang sangat berbeda, dipersatukan oleh logika aneh Jaring DOSkan dan keajaiban baris perintah di tengah lautan luas. Desa Muara Floppy mungkin tidak pernah mengerti, tapi bagi Pak Sobirin, masa depan perikanan telah tiba, dan ia berbau sedikit seperti ozon dan disket tua.

---
**Illustration:** "An old Indonesian fisherman (Pak Sobirin) in a small wooden boat ('Prosesor Bahari') at sea under a slightly stormy sky, anxiously typing on a rugged, waterproof old laptop (Kompaq Portable Laut). The laptop screen shows green DOS text `C:\Jaring\> ASK /Q:"APAKAH_ADA_IKAN_MAS_KOKI_CERDAS..."`. Connected to the laptop is a complex fishing net ('Jaring DOSkan 5.25"') half-submerged in the water, with small indicator lights blinking along its edges. Nearby, a rival fisherman (Pak Dengklik) in a simple boat looks on with suspicion and confusion. The overall mood is absurdly technical meets traditional fishing."