# Perintah Letupan Jagung Kering

Agus Purnomo memandang tumpukan relik teknologi di sudut ruang kerjanya dengan tatapan yang biasanya hanya diperuntukkan bagi cinta pertama atau diskon besar-besaran di toko perangkat keras langka. Di antara monitor CRT berwarna krem kusam yang ukurannya bisa menyaingi lemari es mini dan tumpukan disket 5.25 inci yang rapuh laksana fosil digital, tergeletak sebuah anomali: sekantung kertas cokelat berdebu, agak menggembung curiga, dengan tulisan tangan pudar yang nyaris tak terbaca, "Jagung Letup Warisan Eyang Galaksi - Jangan Dimasak Dengan Api Biasa".

Agus, seorang pria yang detak jantungnya mungkin lebih sinkron dengan bunyi *booting* BIOS daripada irama lagu pop modern, mengangkat kantung itu dengan hati-hati. Isinya bergemeletuk pelan, suara kering ribuan potensi letupan yang belum terwujud. Eyang Galaksi adalah panggilan sayang untuk kakek buyutnya, seorang penemu eksentrik yang dikabarkan pernah mencoba membangun mesin waktu dari pemanggang roti dan jam weker. Instruksi "Jangan Dimasak Dengan Api Biasa" selalu dianggap sebagai lelucon keluarga, atau mungkin peringatan halus tentang kualitas jagung yang meragukan setelah puluhan tahun.

Tapi bagi Agus, instruksi itu adalah sebuah tantangan. Sebuah bisikan dari masa lalu, sebuah kode yang menunggu untuk dipecahkan. Api biasa? Tentu saja tidak. Itu terlalu... analog. Terlalu membosankan. Otaknya, yang sebagian besar dialokasikan untuk mengingat perintah-perintah DOS obskur dan diagram *pinout* kabel serial, mulai berputar. Ada cara yang lebih elegan, lebih... terkomputasi.

Dia menoleh ke arah altarnya, pusat dari alam semesta digital pribadinya: Kompudo 286DX. Sebuah mesin perkasa berwarna tulang yang menjalankan sistem operasi legendaris, Disk Operating System, atau DOS. Layar monokrom hijaunya yang setia menampilkan kedipan kursor C:\> yang menenangkan, sebuah janji stabilitas di dunia yang terus berubah. Di sebelahnya, teronggok monitor CRT raksasa yang baru saja ia selamatkan dari tempat sampah elektronik sebuah universitas – layarnya cekung seperti mangkuk salad kosmik dan mengeluarkan dengungan frekuensi tinggi yang menenangkan bagi telinga Agus.

"Kompudo," gumam Agus, mengelus casing plastik mesin itu. "Kurasa kita punya proyek baru."

Kursor C:\> berkedip sekali, seolah mengangguk setuju. Atau mungkin hanya kebetulan. Dengan Agus, batas antara interpretasi dan delusi seringkali setipis lapisan termal pada prosesor.

## Persiapan Protokol Popcorn

Langkah pertama, menurut logika Agus yang unik, adalah menyiapkan "lingkungan eksekusi". Ini bukan sekadar memasukkan jagung ke dalam panci. Ini adalah *interface* antara dunia organik dan digital. Agus mengambil sebuah *disk drive* 5.25 inci cadangan – sebuah mekanisme presisi berwarna hitam dengan slot menganga lapar – dan dengan hati-hati membongkarnya. Ia membuang kepala baca/tulis dan motor penggerak, menyisakan cangkang plastik kosong.

"Wadah input jagung," jelasnya pada Kompudo, meskipun Kompudo, sejauh yang diketahui ilmu pengetahuan modern, tidak memiliki organ pendengaran. "Versi 1.0."

Kemudian, ia menuangkan segenggam biji jagung antik dari kantung Eyang Galaksi ke dalam cangkang *disk drive* tersebut. Biji-biji itu tampak lebih kecil dan lebih keriput dari jagung popcorn modern, seolah menyimpan rahasia kuno atau sekadar dehidrasi parah.

Langkah kedua adalah "kode eksekusi". Agus duduk tegak di depan keyboard mekanisnya yang berbunyi klik-klak memuaskan setiap kali ditekan. Jari-jarinya menari di atas tuts, mengetikkan perintah dengan keyakinan seorang komposer yang menulis simfoni.

`C:\> LOAD POPCORN.SYS`

Kompudo merespons dengan bunyi 'bip' singkat dan pesan: `Bad command or file name`.

Agus mengernyit. "Tentu saja, belum ada *driver*-nya." Ia bergumam, mulai mengetik lagi.

`C:\> MKDIR C:\POP`
`C:\> CD POP`
`C:\POP> EDIT CONFIG.POP`

Sebuah layar editor teks biru sederhana muncul. Di sinilah keajaiban, atau setidaknya, upaya keajaiban, akan terjadi. Agus mulai mengetikkan serangkaian perintah pseudo-DOS yang ia ciptakan sendiri, sebuah bahasa pemrograman kuliner dadakan:

```
DEVICE=C:\DOS\KERNEL.SYS /HEAT=HIGH
DEVICEHIGH=C:\COMPONENTS\SOUNDBLASTER.DLL /SOUND=POP_FX
FILES=99
BUFFERS=KERNELS, 20
SHELL=COMMAND.COM C:\COMMAND /P /MSG="Initializing Popcorn Sequence..."
INSTALL=POPCORN_AGITATOR.EXE /DRIVE=A: /INTENSITY=MAX
RUN=C:\POP\MAKE_POP.BAT
```

Ia menatap karyanya dengan bangga. Terlihat sangat teknis. Sangat *benar*. Meskipun `KERNEL.SYS` tidak ada hubungannya dengan panas, `SOUNDBLASTER.DLL` hanya bisa mengeluarkan suara bip generik, dan `POPCORN_AGITATOR.EXE` adalah file yang bahkan belum ia bayangkan bagaimana cara membuatnya. Tapi dalam dunia Agus, niat dan sintaks yang terlihat meyakinkan adalah separuh pertempuran.

Ia menyimpan file itu (`Ctrl+S`, tentu saja) dan kembali ke prompt perintah. Sekarang, ia perlu menghubungkan "wadah input jagung" (bekas *disk drive*) ke Kompudo. Ini bagian yang rumit. Ia tidak bisa begitu saja memasukkannya ke slot A:. Itu terlalu... biasa.

Sebagai gantinya, ia mengambil beberapa kabel pita IDE cadangan dan dengan hati-hati menyambungkannya ke pin-pin acak di *motherboard* Kompudo, sementara ujung lainnya ia selipkan di antara biji-biji jagung di dalam cangkang *disk drive*. Logikanya? "Menyalurkan energi komputasi langsung ke matriks jagung," bisiknya. Ilmuwan sungguhan mungkin akan menyebutnya "resep pasti korsleting".

Monitor CRT raksasa di sebelah Kompudo, yang sejauh ini hanya menampilkan duplikat layar hijau monokrom utama, tiba-tiba berkedip liar, menampilkan pola garis-garis acak sebelum kembali normal. Agus mengabaikannya. "Sedikit interferensi. Wajar dalam eksperimen terobosan."

## Interupsi Tak Terjadwal

Agus baru saja akan mengetikkan perintah final `RUN MAKE_POP.BAT` ketika bel pintu berbunyi nyaring, memecah konsentrasi teknokulinernya. Ia tersentak. Kunjungan tak terduga adalah anomali dalam jadwalnya yang terstruktur rapi, setara dengan *blue screen of death* dalam kehidupan sosialnya.

Dengan enggan, ia beranjak dari kursi dan mengintip melalui lubang intip. Bu Ratih, tetangga sebelah rumahnya yang selalu ingin tahu dan tampaknya memiliki indra keenam untuk mendeteksi aktivitas aneh, berdiri di teras dengan senyum lebar dan sebuah piring berisi kue lapis di tangannya.

"Sial," desis Agus. Ia buru-buru mencoba merapikan kekacauan kabel dan komponen yang berserakan, menendang beberapa *motherboard* bekas ke bawah meja. Ia melirik Kompudo. Kursor C:\> masih berkedip sabar. Monitor CRT raksasa itu kembali berdengung normal, meskipun Agus merasa ada sedikit getaran halus yang tidak ada sebelumnya.

Ia membuka pintu dengan senyum kaku. "Oh, Bu Ratih. Ada apa ya?"

"Ini, Gus," kata Bu Ratih riang, menyodorkan piring kue lapis. "Saya bikin kebanyakan. Kamu kelihatan sibuk sekali di dalam, ada suara klik-klak aneh dari tadi. Lagi merakit sesuatu lagi?"

Mata Bu Ratih mencoba melirik ke dalam rumah melewati bahu Agus. Agus secara refleks sedikit menggeser tubuhnya untuk menghalangi pandangan.

"Oh, itu... eh... sedang melakukan *defragmentasi* data penting," jawab Agus, mencoba terdengar santai. "Prosesnya cukup intensif, butuh konsentrasi tinggi dan... bunyi klik-klak yang optimal."

"Defrag-mentasi?" Bu Ratih mengulang kata itu seolah mencicipinya. "Bunyinya canggih sekali. Seperti di film-film fiksi ilmiah?"

"Persis!" seru Agus, sedikit terlalu antusias. "Kami sedang mencoba... mengoptimalkan... *throughput* data antar-dimensi. Sangat rahasia."

Bu Ratih tampak terkesan, meskipun jelas tidak mengerti sepatah kata pun. "Wah, hebat kamu, Gus. Tetangga saya seorang ilmuwan antar-dimensi! Kalau begitu saya tidak mau ganggu. Ini kuenya dimakan, ya."

"Terima kasih banyak, Bu," kata Agus, menerima piring itu dengan cepat dan berusaha menutup pintu.

"Oh, satu lagi, Gus," Bu Ratih menahan pintu. "Bau apa ya ini? Agak aneh. Seperti... keju gosong dicampur... bunga melati?"

Agus mengendus udara. Benar saja. Ada aroma samar yang ganjil merayap dari ruang kerjanya. Tidak seperti bau komponen elektronik terbakar yang familiar baginya. Ini sesuatu yang lain. "Itu... eh... efek samping dari pergeseran dimensi. Partikel eksotis terionisasi. Tidak berbahaya, kok. Mungkin."

Bu Ratih menyipitkan matanya, tampak ragu sejenak, tapi kemudian mengangguk. "Baiklah kalau begitu. Hati-hati ya, Gus. Jangan sampai tersedot ke dimensi lain sebelum kuenya habis."

Dengan itu, Bu Ratih akhirnya pergi. Agus menutup pintu dengan lega, menyandarkan dahinya sejenak di kayu pintu yang dingin. Interupsi berhasil ditangani dengan tingkat kepanikan minimal. Sekarang, kembali ke misi utama. Bau aneh itu... mungkin dari biji jagung antik? Atau Kompudo mulai memprotes perlakuan tidak lazim ini?

## Eksekusi Perintah Letupan

Agus kembali ke singgasananya. Bau aneh itu semakin kuat, campuran manis, gurih, dan sedikit bau ozon. Monitor CRT raksasa kini bergetar lebih nyata, cukup untuk membuat tumpukan disket di atasnya bergeser sedikit. Agus menganggapnya sebagai tanda antusiasme dari sistem.

Ia menarik napas dalam-dalam, meletakkan piring kue lapis Bu Ratih di tempat yang aman (di atas tumpukan manual printer dot matrix), dan mengetikkan perintah keramat itu:

`C:\POP> RUN MAKE_POP.BAT`

Ia menekan Enter dengan mantap.

Seketika, ruang kerja Agus berubah menjadi simfoni kekacauan multisensorik.

Pertama, suara. Speaker PC internal Kompudo, yang biasanya hanya mampu mengeluarkan 'bip' monoton, tiba-tiba memekikkan serangkaian nada tinggi dan rendah yang kacau, seperti modem dial-up yang sedang mengalami kejang-kejang sambil mencoba menyanyikan lagu mars. Itu mungkin upaya Kompudo untuk memainkan `POP_FX` dari `SOUNDBLASTER.DLL` imajiner.

Kedua, visual. Layar monokrom hijau Kompudo berkedip-kedip liar. Teks mulai bergulir tak terkendali, menampilkan campuran perintah DOS yang valid, pesan error yang tidak masuk akal (`Error 666: Infernal Kernel Panic`), dan simbol-simbol ASCII acak. Lalu, tiba-tiba, layar menjadi hitam pekat selama beberapa detik, sebelum menampilkan... sebuah mahakarya. ASCII art sederhana namun jelas: gambar jagung popcorn yang sedang meletup, lengkap dengan tanda bintang (*) yang melayang keluar.

Ketiga, getaran. Monitor CRT raksasa di sebelah Kompudo mulai bergetar hebat sekarang, dengungannya berubah menjadi raungan bernada rendah. Gambar di layarnya berdistorsi menjadi pusaran warna psikedelik yang hipnotis, meskipun seharusnya hanya menampilkan duplikasi layar monokrom. Debu beterbangan dari ventilasinya.

Keempat, bau. Aroma keju gosong dan bunga melati kini bercampur dengan bau baru yang lebih tajam: bau plastik panas, sedikit bau karamel terbakar, dan sesuatu yang samar-samar seperti... sirkuit listrik yang bahagia? Sulit dideskripsikan.

Dan akhirnya, kelima, dan yang paling penting: letupan.

Bukan letupan popcorn biasa yang ceria di dalam panci. Oh, tidak. Ini adalah letupan *DOS*. Dari dalam cangkang *disk drive* 5.25 inci yang terhubung dengan kabel pita serampangan itu, beberapa biji jagung Eyang Galaksi mulai meletup. Tapi tidak mengembang menjadi bunga kapas putih yang empuk.

Beberapa biji pecah dengan suara 'pak!' keras, melontarkan serpihan keras berwarna coklat ke segala arah seperti pecahan peluru mini. Satu mengenai kacamata Agus, untungnya tidak pecah. Beberapa biji lain mengembang sedikit, tapi menjadi keras seperti batu dan berwarna kuning kehijauan yang mencurigakan, seperti warna layar Kompudo. Beberapa lagi hanya mengeluarkan desisan pelan dan asap tipis berbau aneh.

Dan yang paling spektakuler: beberapa biji jagung benar-benar meletup menjadi bentuk popcorn yang bisa dikenali, tetapi warnanya... hijau berpendar samar. Dan mereka tidak jatuh ke bawah. Mereka melayang perlahan di udara selama beberapa detik sebelum akhirnya mendarat dengan lembut di atas keyboard atau di rambut Agus yang mulai menipis.

Kekacauan itu berlangsung selama mungkin tiga puluh detik yang terasa seperti keabadian digital. Kabel pita yang terhubung ke *disk drive* berasap tipis. Kompudo mengeluarkan satu 'bip' panjang yang sedih, lalu layarnya kembali menampilkan prompt C:\> yang solid dan menenangkan, seolah-olah tidak ada hal luar biasa yang baru saja terjadi. ASCII art popcorn lenyap. Monitor CRT raksasa berhenti bergetar, dengungannya kembali normal, layarnya kembali menampilkan duplikasi prompt C:\>. Bau aneh perlahan memudar, meninggalkan aroma samar ozon dan... mungkin sedikit mentega?

## Analisis Pasca-Letupan

Agus Purnomo duduk terpaku di kursinya, napasnya sedikit terengah. Ruang kerjanya berantakan. Ada serpihan jagung keras di mana-mana. Beberapa popcorn hijau berpendar bertengger di atas monitor. Kabel pitanya tampak sedikit meleleh di beberapa bagian. Tapi di dalam cangkang *disk drive* yang kini dingin, tergeletak sekitar selusin popcorn hijau berpendar yang tampak... berhasil?

Ia mengambil satu dengan hati-hati. Warnanya benar-benar hijau, seperti teks di layar Kompudo. Dan sedikit hangat. Dengan keraguan sesaat, ia memasukkannya ke mulut.

Rasanya... aneh. Tidak seperti popcorn biasa. Ada rasa gurih asin yang familiar, tapi juga ada *aftertaste* logam samar, sedikit rasa manis seperti karamel terbakar, dan entah kenapa, sedikit sensasi statis di lidah. Tidak buruk. Hanya... sangat, sangat aneh. Popcorn rasa *syntax error*, mungkin.

"Berhasil," bisik Agus, senyum lebar perlahan merekah di wajahnya. "Kompudo, kau berhasil!"

Di layar, seolah merespons, Kompudo menampilkan satu baris teks lagi sebelum kembali ke prompt C:\>:

`OPERATION POPCORN COMPLETE. FILES=12. ERRORS=88. INSERT NEXT DISKETTE FOR BUTTER MODULE?`

Mata Agus berbinar. "Modul mentega! Tentu saja! Kompudo memikirkannya!" Ia sama sekali tidak memperhatikan jumlah error yang jauh lebih banyak daripada file yang berhasil (popcorn?). Baginya, ini adalah validasi mutlak. Teknologi DOS kuno, di tangan yang tepat (atau setidaknya, sangat antusias), bisa melakukan apa saja. Bahkan memasak.

Ia melirik monitor CRT raksasa itu. Getarannya tadi... mungkin itu kunci pemanasannya? Energi dari tabung katoda? Agus mulai merumuskan teori baru yang melibatkan frekuensi resonansi layar dan struktur molekul pati jagung. Itu jauh lebih masuk akal daripada kemungkinan bahwa ia baru saja nyaris membakar rumahnya karena korsleting listrik akibat menghubungkan kabel secara acak ke biji jagung.

Ia meraih popcorn hijau berpendar lainnya, mengunyahnya dengan penuh kemenangan. Mungkin Eyang Galaksi benar. Jagung ini memang tidak boleh dimasak dengan api biasa. Ia membutuhkan sesuatu yang lebih... logis. Sesuatu yang lebih... terstruktur. Sesuatu seperti DOS.

Di luar jendela, matahari mulai terbenam, mewarnai langit dengan gradasi oranye dan ungu yang membosankan jika dibandingkan dengan kehijauan berpendar dari popcorn buatannya. Agus Purnomo, sang pionir kuliner digital, sudah memikirkan proyek berikutnya. Mungkin membuat kopi dengan *port parallel*? Atau memanggang roti menggunakan panas dari *chipset*? Kemungkinannya tak terbatas, selama masih ada colokan dan prompt C:\> yang setia menanti perintah berikutnya.

---

**Illustration:** "An overly enthusiastic middle-aged man (Agus Purnomo) with slightly messy hair and glasses, sitting triumphantly in front of a vintage DOS computer (Kompudo 286DX). The monochrome green screen displays flickering ASCII art of popping popcorn. Weird, faintly glowing green popcorn pieces are flying out of a jury-rigged 5.25-inch disk drive connected by chaotic ribbon cables to the PC motherboard. Some green popcorn lands on his hair and keyboard. A giant, old, bulky CRT monitor next to the main PC is slightly vibrating, showing distorted psychedelic colors. In the background, peering cautiously through the slightly ajar doorway, a curious neighbor woman (Bu Ratih) holding a plate of layered cake looks on with a bewildered and slightly horrified expression. The room is cluttered with old computer parts. The overall mood is absurdly chaotic yet strangely triumphant. Style: Whimsical, slightly cartoonish, detailed retro tech."