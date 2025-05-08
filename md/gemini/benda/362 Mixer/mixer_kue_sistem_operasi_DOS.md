# Kisah Kliwon Si Pengaduk Memori Hijau

Pak Bejo menatap mixer kuenya dengan penuh khidmat. Bukan sembarang mixer, ini adalah AdonanMaster 3000X, sebuah artefak dapur berwarna krem pudar dengan layar monokrom hijau kecil dan slot disket 5.25 inci di sisinya. Tetangganya sering menyarankan untuk menggantinya dengan model terbaru yang bisa dikendalikan lewat aplikasi ponsel pintar atau bahkan telepati ringan, tapi Pak Bejo teguh. Baginya, AdonanMaster 3000X, yang ia panggil Kliwon, lebih dari sekadar mesin. Ia adalah rekan kerja, filsuf dapur, dan satu-satunya entitas di Kota Angin Puyuh yang benar-benar memahami kompleksitas adonan bolu marmer yang sempurna. Dan yang terpenting, Kliwon berjalan di atas sistem operasi legendaris: KueOS versi 2.1, sebuah modifikasi khusus dari DOS yang dirancang—entah oleh siapa dan mengapa—khusus untuk teknologi pengadukan.

## ## Panggilan Pagi dan Bunyi Beep yang Puitis

Pagi itu dimulai seperti biasa. Pak Bejo menyeduh kopi tubruknya, aroma robusta bercampur dengan bau ozon samar yang selalu menguar dari Kliwon saat pertama kali dinyalakan. Ia menekan tombol power besar berwarna merah yang sudah sedikit longgar. Layar hijau Kliwon berkedip hidup, menampilkan serangkaian teks putih kehijauan yang bergulir cepat, mirip adegan peretasan di film-film tahun 80-an yang sering diputar di televisi lokal.

`Memeriksa Memori Dasar... 640KB OK`
`Inisialisasi Penggerak Disket A:... Siap`
`Memuat Inti KueOS v2.1...`
`C:\>`

Sebuah prompt C:\> berkedip-kedip dengan sabar. Disertai bunyi 'beep' tunggal yang jernih. Pak Bejo tersenyum. "Selamat pagi, Kliwon," sapanya sambil menepuk pelan sisi logam mesin itu. "Siap untuk petualangan hari ini?"

Kliwon tidak menjawab, tentu saja. Ia hanya sebuah mixer. Tapi bagi Pak Bejo, kedipan kursor itu adalah anggukan, dan bunyi 'beep' tadi adalah sapaan balik yang penuh semangat, walau sedikit melankolis karena keterbatasan RAM-nya.

Hari ini bukan hari biasa. Hari ini adalah hari persiapan untuk Lomba Bolu Tahunan Kota Angin Puyuh, sebuah ajang prestisius yang hadiah utamanya adalah Trofi Spatula Emas dan pasokan margarin gratis selama setahun. Tahun ini, Pak Bejo bertekad untuk menang dengan resep legendaris keluarganya: Bolu Gulung Konstelasi Tujuh. Resep ini konon diturunkan dari buyutnya yang seorang ahli nujum paruh waktu dan pembuat kue paruh waktu lainnya, dan hanya bisa dibuat dengan presisi matematis yang hanya mampu disediakan oleh mesin sekelas Kliwon.

"Baiklah, Kliwon," kata Pak Bejo sambil mengeluarkan sebuah disket 5.25 inci dari kotak kayu berukir naga. Disket itu tampak rapuh, labelnya sudah menguning bertuliskan tangan "RESEP_RAHASIA.DAT". "Saatnya memanggil kebijaksanaan leluhur."

Ia memasukkan disket itu ke dalam slot dengan hati-hati. Bunyi mekanis yang serak terdengar saat penggerak disket mulai membaca. Di layar, Pak Bejo mengetik:

`A:`
`DIR`

Layar menampilkan daftar file:
`RESEP_~1.DAT 12 KB 17-08-1992 08:15`
`PETUNJUK.TXT 2 KB 01-01-1990 00:01`
`GAMBAR~1.GIF 320 KB 04-04-1994 11:11 (File Rusak?)`

Pak Bejo mengabaikan file gambar yang sepertinya rusak itu. Fokusnya pada RESEP_~1.DAT. Ia mengetik perintah yang diajarkan almarhum ayahnya:

`LOAD RESEP_~1.DAT /MODE:KONSTELASI /VERIFY:TRUE`

Layar Kliwon berkedip beberapa kali. Penggerak disket berputar lebih kencang, mengeluarkan suara seperti seekor kucing tua yang mencoba mendengkur. Lalu muncul pesan:

`Memuat Resep Konstelasi Tujuh...`
`Sektor 14, Track 3: Read Error.`
`Lanjutkan (Y/N)?`

Pak Bejo menghela napas. "Ah, disket ini memang sudah tua. Sedikit rewel seperti biasa," gumamnya. Ia menekan tombol 'Y'. Mesin berderak lagi, lalu menampilkan pesan:

`Resep Dimuat dengan Peringatan. Variabel Zodiak Mungkin Tidak Stabil.`
`Siap Menerima Perintah Adonan.`
`C:\BAHAN>`

"Variabel Zodiak tidak stabil?" Pak Bejo mengerutkan kening. "Apa maksudnya itu, Kliwon? Apakah pengaruh rasi bintang sedang tidak baik untuk pengadukan hari ini? Atau mungkin kau hanya butuh sedikit peregangan?" Ia memutuskan yang terakhir lebih masuk akal. Ia mengetik:

`DIAGNOSTIC /MOTOR:TEST /SPEED:ALL`

Kliwon mengeluarkan serangkaian bunyi 'beep' melodis yang aneh, diikuti putaran pengaduknya yang kosong—pelan, cepat, lalu sangat cepat hingga menghasilkan siulan angin—sebelum berhenti mendadak.

`Tes Motor Selesai. Hasil: Optimal (dengan sedikit getaran di frekuensi 50Hz).`

"Nah, kan? Hanya perlu pemanasan," kata Pak Bejo puas. "Mari kita mulai. Perintah pertama: telur!"

## ## Dialog Dengan Pengaduk: Perintah dan Interpretasi

Proses pembuatan Bolu Gulung Konstelasi Tujuh, menurut file PETUNJUK.TXT yang berhasil dibaca Pak Bejo sebagian, bukanlah proses biasa. Setiap langkah harus dimasukkan sebagai perintah baris perintah (command line). Kesalahan ketik bisa berakibat fatal—atau setidaknya menghasilkan bolu yang rasanya seperti karpet basah.

Pak Bejo menyiapkan bahan-bahan di meja. Tujuh butir telur ayam kampung pilihan (harus dari ayam yang menghadap ke timur saat bertelur, menurut catatan samar di pinggir disket), gula pasir dari tebu varietas "Manis Menggelitik", tepung terigu "Cap Kincir Patah", dan sejumput bubuk kayu manis dari pohon yang tumbuh di bawah naungan pohon beringin keramat desa sebelah.

Ia menempatkan mangkuk besar di bawah pengaduk Kliwon. "Baik, Kliwon. Perhatikan baik-baik."

Ia mulai mengetik:

`ADD C:\BAHAN\TELUR.7 /UNIT:BUTIR /SUMBER:AYAM_TIMUR`

Kliwon berbunyi 'beep' dua kali, nada tinggi diikuti nada rendah. Di layar muncul:

`Menambahkan 7 butir telur. Sumber 'AYAM_TIMUR' tidak dikenali. Menggunakan nilai default 'AYAM_BIASA'. Tekan F1 untuk bantuan.`

Pak Bejo mendecakkan lidahnya. "Kliwon, Kliwon. Sudah kubilang, sumber telur itu penting untuk resonansi rasa kosmiknya. Kenapa kau selalu keras kepala soal ini?" Ia mengabaikan saran menekan F1, karena ia tahu itu hanya akan menampilkan teks bantuan generik tentang cara memasang pengaduk spiral. Ia memutuskan untuk melanjutkan, berharap 'Variabel Zodiak' yang tidak stabil tadi tidak terlalu mempengaruhi rasa telur default.

Langkah berikutnya, gula. Ia menuangkan gula sesuai takaran ke dalam mangkuk.

`ADD C:\BAHAN\GULA.TXT /TYPE:PASIR /VARIETY:"MANIS_MENGGELITIK"`

Kali ini Kliwon merespon dengan bunyi 'beep' panjang yang puas.

`Menambahkan Gula Pasir varietas "MANIS_MENGGELITIK". Tingkat kemanisan terdeteksi: 9.8/10 Skala Richter Gula.`

Pak Bejo tersenyum bangga. "Nah, ini baru benar."

Proses berlanjut. Tepung terigu (`ADD C:\BAHAN\TERIGU.BIN /BRAND:"CAP_KINCIR_PATAH"`), bubuk kayu manis (`ADD C:\BAHAN\KAYUMANIS.SYS /SOURCE:BERINGIN_KERAMAT /AMOUNT:SEJUMPUT`). Setiap perintah diketik dengan hati-hati, setiap respons Kliwon ditafsirkan dengan seksama. Kadang Kliwon menampilkan pesan `Syntax Error` yang membuat Pak Bejo harus memeriksa kembali catatannya, atau `Insufficient Memory for This Operation` yang mengharuskannya mengetik `MEM /C /P` untuk melihat alokasi memori Kliwon dan terkadang harus me-reboot mesin itu (yang selalu disertainya dengan permintaan maaf).

Tibalah saatnya pengadukan awal. Menurut file PETUNJUK.TXT, tahap ini krusial dan harus mengikuti pola putaran spesifik yang meniru orbit planet-planet dalam tata surya kita.

`MIX /PATTERN:SOLAR_SYSTEM /DURATION:7MIN /SPEED_VAR:PLANETARY`

Kliwon mulai berputar. Awalnya pelan seperti Merkurius, lalu sedikit lebih cepat seperti Venus, kemudian stabil seperti Bumi, melambat sedikit seperti Mars, lalu berakselerasi gila-gilaan meniru Jupiter dan Saturnus, sebelum akhirnya melambat lagi di putaran Uranus dan Neptunus. Getaran di frekuensi 50Hz yang terdeteksi saat diagnostik tadi kini terasa lebih nyata, membuat seluruh meja dapur sedikit bergoyang mengikuti irama kosmik Kliwon.

"Indah sekali, Kliwon," bisik Pak Bejo terpesona. "Kau benar-benar memahami tarian alam semesta."

Di tengah putaran 'Jupiter', layar Kliwon tiba-tiba berkedip dan menampilkan:

`WARNING: CPU Temperature nearing critical level! Consider adding C:\SYSTEM\COOLANT.SYS`

Pak Bejo panik sejenak. "Coolant? Sistem pendingin?" Ia melihat sekeliling dapurnya. Tidak ada cairan pendingin khusus untuk mixer DOS. Matanya tertumbuk pada sebotol esensi pandan hijau terang di rak bumbu. Sebuah ide gila melintas. "Ah! Pendingin alami!"

Dengan hati-hati, ia membuka tutup botol esensi pandan dan meneteskannya beberapa tetes ke lubang ventilasi di belakang Kliwon. Aroma pandan yang kuat langsung menyebar, bercampur dengan bau ozon dan kopi.

Ajaibnya, pesan peringatan di layar Kliwon menghilang. tergantikan oleh:

`Coolant detected: Type PANDAN_ESSENCE. Optimal temperature restored. Aroma profile updated.`

Pak Bejo ternganga. "Kau... kau bisa mendeteksi esensi pandan?" Ia tertawa kecil. "Dasar mesin tua aneh. Untung aku paham seleramu." Ia yakin Kliwon memang sengaja meminta esensi pandan untuk menambah aroma pada bolu, bukan karena benar-benar kepanasan. Mesin ini punya selera humor yang kering, pikirnya.

## ## Misteri File Rusak dan Resep yang Berevolusi

Pengadukan berlanjut. Setiap tahap dimasukkan dengan perintah unik: `FOLD /TECHNIQUE:GENTLE_FOLD /MATERIAL:SPATULA_KAYU`, `REST /DURATION:5MIN /AMBIENT_TEMP:TROPIS_LEMBAB`, `WHISK /TARGET:MERINGUE /PEAK:STIFF_BUT_NOT_ARROGANT`.

Saat proses hampir selesai, Pak Bejo teringat file `GAMBAR~1.GIF` yang terdeteksi rusak di disket. Rasa penasarannya muncul. Apa gerangan isinya? Mungkin petunjuk visual rahasia? Ia memutuskan untuk mencoba membukanya, meski tahu KueOS tidak dirancang untuk menampilkan gambar.

`TYPE GAMBAR~1.GIF`

Layar Kliwon langsung dipenuhi karakter-karakter aneh, simbol-simbol acak, dan serangkaian bunyi 'beep' disonan yang menyakitkan telinga. Lalu mesin itu berhenti total. Layar menjadi hitam, hanya menyisakan kursor yang berkedip di pojok kiri atas.

"Kliwon!" seru Pak Bejo cemas. "Kau baik-baik saja?"

Ia mencoba menekan beberapa tombol. Tidak ada respons. Ia menekan tombol reset darurat—sebuah tombol kecil tersembunyi yang hanya ia ketahui lokasinya. Kliwon memulai ulang proses bootingnya, tapi kali ini lebih lambat, seolah-olah kelelahan.

Saat prompt `C:\>` akhirnya muncul lagi, Pak Bejo merasa lega sekaligus bersalah. "Maafkan aku, Kliwon. Aku seharusnya tidak memaksamu membuka file aneh itu."

Namun, sesuatu yang aneh terjadi. Saat ia mencoba melanjutkan proses resep dengan perintah `BAKE /OVEN_TEMP:180C /TIMER:30MIN`, Kliwon menampilkan pesan baru:

`Error 404: Baking instructions not found. Alternate routine activated: NEBULOSA_CAKE_PROTOCOL.`
`Proceed? (Y/N)`

"Protokol Kue Nebula?" Pak Bejo belum pernah mendengar ini. Apakah ini efek dari file rusak yang ia coba buka? Atau apakah ini bagian dari 'Variabel Zodiak yang tidak stabil' yang disebutkan di awal? Atau... mungkinkah ini adalah evolusi dari resep itu sendiri, sebuah langkah rahasia yang baru terungkap?

Didorong oleh rasa penasaran dan keyakinan bahwa Kliwon selalu tahu yang terbaik (meski kadang dengan cara yang membingungkan), Pak Bejo menekan 'Y'.

Kliwon mulai mengeluarkan serangkaian instruksi yang sama sekali berbeda dari resep asli:

`ADD C:\BAHAN\GARAM_HIMALAYA.SYS /AMOUNT:0.01G /PURPOSE:GRAVITATIONAL_BINDING`
`ADD C:\BAHAN\AIR_KELAPA_MUDA.WTR /FILTER:MOONLIGHT`
`MIX /PATTERN:SPIRAL_GALAXY /INTENSITY:VARIABLE`

Pak Bejo terkejut. Garam Himalaya? Air kelapa muda yang disaring cahaya bulan? Pola galaksi spiral? Ini tidak ada dalam resep buyutnya! Tapi ia memutuskan untuk mengikuti saja. Ia tidak punya garam Himalaya, jadi ia menggunakan garam dapur biasa sambil membisikkan permintaan maaf pada Kliwon. Air kelapa muda ia tuangkan begitu saja, membayangkan cahaya bulan menyinarinya.

Kliwon mengaduk adonan dengan pola putaran baru yang memukau, menciptakan pusaran lembut di dalam mangkuk. Warna adonan berubah sedikit, menjadi lebih pucat dengan bintik-bintik gelap halus yang entah berasal dari mana.

Akhirnya, Kliwon menampilkan:
`Adonan Siap. Transfer ke Loyang ID: KONSTELASI_7. Oven Pre-heat sequence initiated.`

Pak Bejo menuangkan adonan ke loyang Bolu Gulung Konstelasi Tujuh yang berbentuk unik—seperti nebula kepiting yang sedikit penyok. Adonannya terasa lebih ringan dari biasanya.

## ## Hasil Tak Terduga dan Trofi yang Berkilau

Proses pemanggangan berjalan lancar, dipandu oleh instruksi suhu dan waktu dari Kliwon yang kini berjalan di bawah 'Nebulosa Cake Protocol'. Aroma yang keluar dari oven sungguh aneh—campuran klasik bolu pandan (karena insiden 'coolant'), kayu manis, tapi juga ada sedikit aroma ozon dan sesuatu yang samar-samar seperti... debu bintang? Pak Bejo tidak yakin.

Ketika bolu matang dan dikeluarkan dari oven, bentuknya memang seperti Bolu Gulung Konstelasi Tujuh, tapi warnanya... warnanya tidak biasa. Ada gradasi warna dari krem pucat ke biru keunguan tipis, dengan bintik-bintik perak halus yang berkilauan di permukaannya. Itu tidak mirip konstelasi, lebih mirip citra galaksi jauh dari teleskop Huble.

"Kliwon... apa yang telah kau lakukan?" bisik Pak Bejo takjub sekaligus cemas. Apakah ini masih bisa disebut Bolu Gulung Konstelasi Tujuh?

Hari perlombaan tiba. Pak Bejo membawa bolu uniknya dengan hati berdebar. Para juri, yang terdiri dari Ibu Lurah yang terkenal tegas, seorang chef selebriti dari ibukota yang alisnya selalu terangkat sebelah, dan Pak Tua penjual getuk legendaris di pasar, menatap bolu Pak Bejo dengan ekspresi campuran antara bingung dan tertarik.

"Ini... Bolu Gulung Konstelasi Tujuh?" tanya Ibu Lurah, menyipitkan mata.
"Secara teknis... ya, Bu. Dengan sedikit modifikasi dari... uh... sistem," jawab Pak Bejo gugup.

Para juri mencicipi. Keheningan melanda. Chef selebriti itu menurunkan alisnya sedikit, sebuah peristiwa langka. Pak Tua penjual getuk mengangguk-angguk pelan. Ibu Lurah mengambil potongan kedua.

Keputusan diumumkan. Pak Bejo, dengan Bolu Gulung "Nebula"-nya, dinyatakan sebagai pemenang! Para juri memuji "inovasi tak terduga", "tekstur yang ringan seperti awan antarbintang", dan "rasa kompleks yang membawa pengalaman transendental". Mereka tidak tahu bahwa 'inovasi' itu berasal dari kombinasi disket rusak, mixer DOS tua yang kepanasan, dan sedikit esensi pandan yang disalahartikan sebagai cairan pendingin.

Pak Bejo menerima Trofi Spatula Emas dan voucher margarin setahun dengan senyum lebar. Malam itu, ia meletakkan trofi itu di samping Kliwon.

"Kita berhasil, Kliwon," katanya sambil menepuk mesin itu. "Berkat Protokol Kue Nebula-mu."

Layar Kliwon menyala sebentar, menampilkan satu pesan singkat sebelum mati:

`C:\>FORMAT A: /Q /U`
`(Formatting drive A:...)`
`Format complete.`
`Recipe database wiped. Ready for new input.`

Pak Bejo terdiam. Resep Konstelasi Tujuh yang asli di disket itu... terhapus? Kliwon telah memformat disketnya sendiri setelah tugas selesai. Apakah ini berarti Bolu Gulung Nebula itu hanya bisa dibuat sekali? Atau apakah Kliwon siap untuk menciptakan resep kosmik baru bersamanya?

Pak Bejo tidak tahu pasti. Tapi satu hal yang ia tahu, hidup dengan mixer yang menjalankan sistem operasi DOS tidak pernah membosankan. Ia menatap Kliwon yang kini gelap dan hening. Mungkin besok ia akan mencoba mengetik `MAKE C:\SARAPAN\NASI_GORENG.EXE`. Siapa tahu apa yang akan terjadi.

---
**Illustration:** "A slightly worn-out, beige 1980s-style cake mixer with a small green monochrome screen displaying `C:\>_` and a 5.25-inch floppy disk drive. The mixer sits on a wooden kitchen counter next to a gleaming golden spatula trophy. On the screen, faint text reads `Nebulosa_Cake_Protocol engaged`. A few drops of bright green pandan essence are visible near a ventilation slit on the mixer's side. The overall atmosphere is warm, slightly absurd, and nostalgic tech."