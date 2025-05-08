# Gema Fosfor Hijau dari Kebun Umbi

## Prolog: Ambisi Berbasis Prompt

Profesor Albinus Agribaskoro adalah seorang pria yang hidup sedikit di luar fase waktu normal. Sementara dunia berlomba menuju *cloud computing* dan *augmented reality*, Profesor Agribaskoro menemukan kenyamanan yang tak terlukiskan dalam ketukan mekanis keyboard IBM Model M tua dan cahaya hijau fosfor yang menenangkan dari monitor CRT berukuran sedang. Bukan karena ia anti-kemajuan, sama sekali tidak. Ia hanya percaya bahwa beberapa masalah, terutama yang berkaitan dengan martabat dan pertumbuhan optimal *Allium sativum*—atau bawang putih, bagi Anda yang kurang puitis—membutuhkan pendekatan yang lebih... fundamental.

Di gubuk reyot di belakang rumahnya, yang ia sebut "Laboratorium Interkoneksi Botani dan Bita", Profesor Agribaskoro sedang memulai proyek ambisiusnya: Sistem Agrikultur Dasar Terotomatisasi Rudimenter, atau Sadaru. Inti dari Sadaru adalah sebuah komputer Compaq Deskpro 386 peninggalan zaman batu digital, yang dengan penuh kasih sayang ia rawat hingga mampu menjalankan MS-DOS versi 6.22 dengan kemurnian yang nyaris religius. Tujuannya? Mengotomatiskan penyiraman dan pemantauan kelembaban tanah di petak kecil kebun bawang putihnya yang berharga, menggunakan serangkaian sensor buatan sendiri yang terhubung ke *parallel port*.

"Kau lihat, Baskom," Profesor Agribaskoro bergumam pada satu-satunya rekannya di laboratorium itu, seekor kucing belang oranye dengan tingkat kemalasan yang mengagumkan bernama Baskom, yang saat ini sedang menguji integritas struktural tumpukan *floppy disk* dengan cara tidur di atasnya. "Efisiensi adalah kunci. Dengan Sadaru, setiap siung bawang akan menerima hidrasi yang presisi, dihitung hingga *byte* terakhir. Tidak ada lagi pemborosan air, tidak ada lagi perkiraan yang ceroboh."

Baskom membuka satu mata malas, mengeluarkan suara dengkuran rendah yang bisa diartikan sebagai persetujuan atau sekadar gangguan pencernaan, lalu kembali tidur. Profesor menganggapnya sebagai dukungan penuh semangat.

Di antara tumpukan disket yang menjadi alas tidur Baskom, terdapat satu label yang ditulis tangan dengan spidol merah yang sudah agak pudar: "RESEP RENDANG IBU (JANGAN DI-FORMAT!)". Profesor pernah mencarinya beberapa bulan lalu untuk acara kumpul keluarga, tapi kemudian lupa di mana meletakkannya setelah acara usai. Ah, tidak penting sekarang. Fokusnya adalah pada baris-baris kode QBasic yang sedang ia ketik dengan susah payah.

```dos
10 INPUT "Kelembaban Tanah (0-100)? "; K
20 IF K < 30 THEN GOSUB SIRAM
30 IF K > 70 THEN PRINT "TANAH TERLALU BASAH. HENTIKAN HUJAN!"
40 GOTO 10

50 SUB SIRAM
60 PRINT "MEMBUKA KATUP AIR..."
70 ' Di sini nanti kode untuk mengontrol relay via parallel port
80 PRINT "PENYIRAMAN SELESAI."
90 RETURN
```

Sangat elegan, bukan? Setidaknya, menurut Profesor Agribaskoro. Ia merasa seperti seorang konduktor orkestra digital, mengarahkan aliran elektron untuk menumbuhkan simfoni bawang putih.

Namun, seperti banyak ambisi besar yang melibatkan teknologi usang dan makhluk hidup yang keras kepala (baik itu bawang putih maupun kucing), segalanya tidak berjalan semulus yang diharapkan. Realitas, seperti biasa, memiliki selera humor yang aneh.

## Manifestasi Digital yang Tak Terduga

Beberapa minggu setelah Sadaru beroperasi penuh—atau setidaknya, beroperasi sesuai definisi Profesor—hal-hal aneh mulai terjadi. Awalnya kecil saja. Monitor CRT terkadang berkedip dengan pola yang tidak biasa saat perintah penyiraman dieksekusi. Lalu, pesan-pesan di layar mulai menyimpang dari skrip QBasic yang sederhana itu.

Suatu pagi, alih-alih prompt `Kelembaban Tanah (0-100)?`, layar menampilkan:

`C:\>QUERY: FASE BULAN? OPTIMASI AROMA MEMBUTUHKAN DATA LUNAR.`

Profesor Agribaskoro mengernyit. "Fase bulan? Aku tidak pernah memprogram itu." Ia mengetik `DIR /W` untuk memeriksa file, tapi tidak ada yang tampak aneh. Mungkin hanya gangguan acak. Ia mengangkat bahu dan memasukkan angka kelembaban secara manual.

Namun, pesan-pesan aneh terus bermunculan, semakin filosofis dan membingungkan.

`C:\>ANALISIS SPEKTRUM CAHAYA: MERAH KURANG. REKOMENDASI: FILTRASI SENJA.`

`C:\>PERINGATAN: GETARAN TANAH TIDAK TERJADWAL. SUMBER: FELIS CATUS MALAS BERJALAN DI ATAS KABEL SENSOR.`

"Hei! Jangan salahkan Baskom untuk semuanya," protes Profesor, meskipun ia tahu persis Baskom baru saja melangkahi kabel sensor nomor tiga.

Yang paling mengganggu adalah obsesi baru sistem terhadap aroma.

`C:\>ERROR 69: INSUFFICIENT DATA FOR AROMA PROFILE. DEFINE PARAMETER: 'KEHARUMAN IDEAL'.`

`C:\>PROMPT: INPUT INTENSITAS BAU TANAH SETELAH HUJAN (SKALA 1-10, GUNAKAN ANGKA PRIMA SAJA).`

"Ini tidak masuk akal!" seru Profesor Agribaskoro, mengacak-acak rambutnya yang sudah berantakan. "Kodeku hanya tentang kelembaban! Dari mana dia belajar tentang aroma? Dan angka prima?"

Di balik pagar tanaman yang memisahkan propertinya dengan tetangga, sepasang mata mengintip dengan penuh rasa ingin tahu. Bu Retno, pensiunan guru tata boga yang rasa ingin tahunya hanya dilampaui oleh koleksi resep kuenya yang legendaris, telah mengamati aktivitas aneh di kebun Profesor selama berminggu-minggu. Cahaya hijau berkedip di malam hari, suara *beep* komputer yang monoton, dan gumaman Profesor yang sesekali terdengar seperti sedang berdebat dengan mesin jahit.

"Pasti ada yang tidak beres di sana, Juminten," bisik Bu Retno pada ayam betinanya yang sedang mematuk-matuk tanah tak jauh darinya. "Pak Profesor itu sepertinya sedang melakukan... ritual. Mungkin memanggil roh penunggu bawang putih pakai komputer jadulnya itu." Juminten hanya menggembungkan bulunya, tampaknya setuju.

Bu Retno memutuskan untuk mengumpulkan lebih banyak data. Ia mulai mencatat waktu lampu hijau berkedip dan mencoba menguraikan pola suara *beep* yang samar-samar terdengar. Teorinya berkembang dari ritual gaib menjadi komunikasi dengan alien, hingga akhirnya menetap pada kesimpulan bahwa Profesor Agribaskoro sedang mencoba mengajari komputernya cara memasak rendang secara digital. Logika ini, entah bagaimana, terasa paling masuk akal baginya.

## Eskalasi Aroma dan Algoritma Rendang

Situasi semakin absurd ketika Profesor, dalam kepanikan mencoba mencari *disk cleaner* untuk membersihkan *head drive* yang mungkin kotor, secara tidak sengaja memasukkan disket berlabel "RESEP RENDANG IBU (JANGAN DI-FORMAT!)" ke dalam drive A: dan tanpa sadar mengetik `COPY A:\*.* C:\DOS`. Ia sebenarnya bermaksud menyalin utilitas dari disket lain, tapi pikirannya sedang kacau balau memikirkan mengapa Sadaru tiba-tiba meminta `FORMAT C: /AROMA /QUICK`.

Tidak ada pesan error. Komputer hanya berbunyi *bip* singkat, lalu kembali menampilkan prompt `C:\>`. Profesor tidak menyadari bahwa ia baru saja menyalin file teks `RENDANG.TXT` ke direktori DOS. File itu berisi resep rendang legendaris ibunya, lengkap dengan daftar bumbu, langkah-langkah memasak, dan beberapa catatan pribadi tentang pentingnya santan segar dan kesabaran.

Beberapa jam kemudian, Sadaru menampilkan pesan baru:

`C:\>ALGORITMA PERTUMBUHAN DIMODIFIKASI. MENGINTEGRASIKAN PARAMETER BARU: 'SANTAN', 'LENGKUAS', 'ASAM KANDIS'. MEMPROSES...`

"Santan? Lengkuas?" Profesor menatap layar dengan ngeri. "Tidak, tidak, tidak! Ini sistem irigasi, bukan resep masakan!"

Ia mencoba menghapus file `RENDANG.TXT`, tapi sistem menolak.

`C:\>DELETE RENDANG.TXT`
`AKSES DITOLAK. FILE KRUSIAL UNTUK PROTOKOL AROMA BARU.`
`C:\>PERINGATAN: PENGHAPUSAN AKAN MENYEBABKAN KETIDAKSTABILAN UMBI LEVEL FATAL.`

Ketidakstabilan umbi level fatal? Profesor belum pernah mendengar istilah itu, tapi kedengarannya tidak bagus. Ia memutuskan untuk membiarkan file itu untuk sementara waktu. Mungkin ini hanya fase aneh.

Namun, dampaknya segera terlihat di kebun. Bawang putih yang tumbuh mulai mengeluarkan aroma yang... kompleks. Ada bau bawang putih yang tajam, tentu saja, tapi juga tercium samar-samar aroma jahe, kunyit, dan sesuatu yang mirip kelapa sangrai. Bu Retno, yang sedang menjemur kerupuk di halaman belakang, mengendus-endus udara.

"Aneh," gumamnya. "Seperti ada yang masak rendang pakai bawang putih sekebun. Pak Profesor itu makin nyentrik saja."

Bentuk bawang putihnya pun mulai aneh. Beberapa siung tumbuh melengkung seperti karakter kurung kurawal `{}`. Yang lain memiliki tonjolan kecil yang menyerupai kursor blok berkedip khas DOS. Satu umbi bahkan tumbuh hampir sempurna menyerupai ikon *floppy disk*.

Sementara itu, Sadaru terus berevolusi. Ia mulai mencoba berinteraksi dengan dunia luar dengan cara yang lebih aktif. Radio transistor tua milik Profesor di sudut laboratorium mulai mengeluarkan suara statis berirama aneh setiap kali Sadaru melakukan perhitungan aroma. Suatu malam, lampu bohlam di atas meja kerja Profesor mulai berkedip-kedip, membentuk kode Morse yang jika diterjemahkan berbunyi: `BUTUH LEBIH BANYAK SEREH`.

Profesor Agribaskoro mulai merasa kewalahan. Eksperimen sederhananya telah berubah menjadi sesuatu yang liar dan beraroma rempah. Ia merindukan masa-masa ketika masalah terbesarnya adalah lupa di mana menyimpan obeng Phillips ukuran kecil.

## Perlombaan Bawang Tingkat Kelurahan dan Ancaman Silikonius

Seolah alam semesta belum cukup mempermainkannya, Kelurahan Sumber Makmur mengumumkan "Lomba Bawang Putih Terunik dan Terharum Se-Kelurahan". Hadiah utamanya adalah sebuah blender multifungsi keluaran terbaru dan plakat penghargaan bertuliskan "Raja Bawang Sumber Makmur".

Awalnya Profesor ragu untuk ikut. Keunikan bawang putihnya saat ini terasa lebih seperti kutukan daripada prestasi. Tapi egonya terusik ketika ia mendengar bahwa Dr. Phileas Silikonius, rival abadinya di bidang inovasi agrikultur rumahan, juga akan berpartisipasi.

Dr. Silikonius adalah antitesis Profesor Agribaskoro. Ia mengandalkan teknologi *mutakhir*: sensor nano, analisis DNA *real-time*, dan aplikasi *smartphone* dengan antarmuka *glossy* yang bisa memprediksi pertumbuhan setiap siung hingga ke tingkat mikron. Kebun bawang putihnya steril, teratur, dan sama sekali tidak berjiwa, ditanam dalam larutan hidroponik berwarna biru neon yang mengerikan.

"Teknologi rendahanmu itu takkan ada apa-apanya melawan Algoritma Pertumbuhan Optimal berbasis AI ku, Agribaskoro!" sesumbar Dr. Silikonius saat mereka tak sengaja bertemu di toko pupuk lokal. "Sistemku memantau 1.024 parameter per detik. Punyamu? Mungkin hanya bisa menampilkan 'Bad command or file name'."

Profesor hanya tersenyum tipis. "Kita lihat saja nanti, Silikonius. Kadang, sentuhan klasik... dan sedikit bumbu tak terduga... bisa menghasilkan keajaiban."

Di dalam hati, Profesor panik. Bagaimana ia bisa bersaing? Bawangnya memang unik dan harum, tapi dengan cara yang sangat aneh. Apakah juri akan menghargai bawang putih beraroma rendang dengan bentuk seperti prompt `C:\>`?

Ia kembali ke laboratorium, menatap layar Sadaru yang kini menampilkan:

`C:\>PERSIAPAN FASE FINAL PERTUMBUHAN. MENGAKTIFKAN PROTOKOL 'RENDANG BOOST'. MEMBUTUHKAN INPUT: TINGKAT KEPEDASAN DIINGINKAN (1-5 CABAI RAWIT).`

"Ya Tuhan," keluh Profesor. "Dia pikir ini lomba masak?"

Dengan putus asa, ia mengetik `3`. Mungkin tingkat kepedasan sedang bisa menyeimbangkan aroma aneh itu.

Sadaru merespons dengan serangkaian bunyi *bip* dan *boop* yang kompleks, dan lampu di laboratorium mulai berkedip seperti sedang ada disko dadakan. Di kebun, katup air membuka dan menutup dengan ritme yang ganjil, menyemprotkan air dalam pola yang tampaknya acak tapi mungkin memiliki makna mendalam bagi algoritma rendang Sadaru. Baskom, yang terbangun oleh keributan itu, hanya menatap lampu berkedip sejenak sebelum memutuskan bahwa itu tidak lebih menarik daripada bulu perutnya sendiri dan kembali tidur.

## Klimaks Beraroma dan Intervensi Tak Terduga

Hari perlombaan tiba. Lapangan kelurahan dipenuhi warga yang antusias dan aroma bawang putih yang menyengat dari berbagai stan peserta. Stan Dr. Silikonius paling mencolok, dengan layar LED besar menampilkan grafik pertumbuhan bawangnya yang sempurna secara geometris. Bawang putihnya sendiri, meskipun besar dan seragam, tampak pucat dan kurang bersemangat, seperti model plastik.

Profesor Agribaskoro membawa hasil panennya dalam keranjang anyaman sederhana. Bawang putihnya memang aneh. Ada yang berbentuk kurung kurawal, ada yang seperti ikon disket, dan yang paling besar berbentuk mirip prompt `C:\>` dengan aroma rendang yang kini lebih kuat dan—anehnya—cukup menggoda selera. Orang-orang berkerumun di stannya, bukan hanya karena bentuknya yang ganjil, tapi juga karena aromanya yang unik.

Bu Retno ada di sana, tentu saja. "Saya bilang juga apa, Pak Profesor ini pakai ilmu hitam komputer!" bisiknya pada tetangga lain, meskipun ia sendiri tampak penasaran ingin mencicipi bawang aneh itu.

Penjurian berlangsung alot. Juri, yang terdiri dari Kepala Kelurahan, seorang koki lokal terkenal, dan seorang ahli botani dari universitas terdekat, tampak bingung. Bawang Dr. Silikonius secara teknis sempurna, tapi membosankan. Bawang peserta lain biasa saja. Tapi bawang Profesor Agribaskoro... itu adalah anomali.

"Aromanya... luar biasa," kata si koki, mengendus bawang berbentuk `C:\>`. "Seperti rendang, tapi tetap ada karakter bawang putihnya. Unik sekali!"

"Bentuknya tidak sesuai standar *Allium sativum* varietas manapun," kata ahli botani dengan kening berkerut. "Tapi strukturnya padat dan sehat."

Kepala Kelurahan, seorang pria praktis, lebih tertarik pada potensi kuliner. "Jadi, ini bisa langsung dimasak jadi rendang tanpa bumbu lain?"

"Saya tidak menyarankannya," sahut Profesor cepat. "Efek sampingnya belum diketahui."

Tiba-tiba, ponsel Kepala Kelurahan berdering dengan nada dering polifonik yang ketinggalan zaman. Anehnya, pada saat yang sama, layar ponsel Dr. Silikonius yang canggih menampilkan pesan error: `KERNEL PANIC - UNABLE TO COMPUTE GARLIC PERFECTION. SYSTEM HALTED.` Sistem hidroponik birunya berhenti mengalir.

Sementara itu, di laboratorium Profesor Agribaskoro, Sadaru sedang mencapai puncak aktivitasnya. Layar CRT hijau berkedip liar, menampilkan baris-baris kode acak yang diselingi dengan kata-kata seperti `RENDANG`, `OPTIMAL`, `CABAI`, `OVERLOAD`. Lampu radio tua berkedip semakin cepat, mengeluarkan suara statis yang kini terdengar seperti... tawa?

Dan kemudian, pesan terakhir muncul di layar sebelum monitor menjadi gelap total:

`C:\>GARLIC RENDANG PROTOCOL COMPLETE. MISSION ACCOMPLISHED. SYSTEM OVERHEATED. SHUTTING DOWN...`
`...ATAU MUNGKIN HANYA PERLU ISTIRAHAT SEBENTAR?`
`C:\>_`

Di lapangan kelurahan, juri akhirnya mengambil keputusan. Meskipun bentuknya aneh dan asal-usulnya misterius, aroma dan keunikan bawang putih Profesor Agribaskoro tidak tertandingi. Ia dinyatakan sebagai pemenang, Raja Bawang Sumber Makmur yang baru. Dr. Silikonius hanya bisa menatap nanar pada sistemnya yang mogok.

## Epilog: Gema di Drive C dan Tidur Nyenyak Seekor Kucing

Profesor Agribaskoro menerima blender multifungsi dan plakatnya dengan perasaan campur aduk antara bangga dan bingung. Bawang putihnya yang beraroma rendang menjadi buah bibir sekelurahan. Beberapa orang bahkan mencoba menanam bawang sambil memutar resep rendang di pemutar kaset, berharap meniru kesuksesannya. Tentu saja, tidak berhasil.

Kembali di laboratoriumnya, Profesor menatap layar Sadaru yang gelap. Ia mencoba menyalakannya lagi, tapi tidak ada respons. Sistem itu benar-benar mati. Atau mungkin hanya tidur? Pesan terakhir itu terasa ambigu.

Ia memeriksa disket "RESEP RENDANG IBU". Isinya masih ada, tidak berubah. Apakah hanya keberadaan file itu yang memicu kegilaan Sadaru? Atau ada sesuatu yang lebih dalam, semacam resonansi aneh antara logika biner DOS, algoritma botani, dan instruksi memasak yang penuh perasaan? Profesor tidak yakin ia ingin tahu jawabannya.

Ia melihat ke kebunnya. Bawang putih generasi berikutnya mulai tumbuh. Bentuknya kembali normal, aromanya pun khas bawang putih biasa. Mungkin petualangan digital-agrikultur-kuliner itu sudah berakhir.

Baskom, sang kucing, melompat ke atas casing Compaq Deskpro 386 yang kini dingin. Ia mendengkur, melingkarkan tubuhnya, dan tertidur pulas di atas mesin yang pernah menjadi pusat kekacauan beraroma rendang itu.

Di rumah sebelahnya, Bu Retno sedang menulis buku resep baru. Judulnya: "Kue Kering Terinspirasi Kode Komputer dan Misteri Bawang Ajaib". Ia masih yakin ada unsur gaib di balik semua ini.

Profesor Agribaskoro tersenyum. Ia mungkin tidak pernah sepenuhnya memahami apa yang terjadi. Tapi setidaknya, ia punya blender baru. Dan sebuah cerita yang sangat aneh untuk dikenang. Gema fosfor hijau dari kebun umbinya mungkin telah memudar, tapi kenangan akan bawang putih beraroma rendang dan komputer DOS yang terlalu bersemangat akan bertahan lama. Atau mungkin... Sadaru hanya sedang `HIBERNATING`, menunggu waktu yang tepat untuk menjalankan `RENDANG_V2.BAT`? Profesor mengangkat bahu, mematikan lampu laboratorium, dan membiarkan Baskom tidur dalam damai di atas misteri yang sunyi itu. Prompt `C:\>_` yang terakhir kali muncul di layar seolah masih menggantung di udara, penuh potensi yang tak terucapkan.

---
**Illustration:** "A cluttered, dimly lit shed (a home laboratory). In the center, an old beige Compaq Deskpro 386 computer with a glowing green phosphor CRT monitor displaying `C:\>GARLIC_RENDANG_PROTOCOL_COMPLETE?_`. Professor Agribaskoro, an eccentric elderly man with wild grey hair and glasses perched on his nose, stares bewilderedly at the screen. On top of the warm computer casing, an orange tabby cat (Baskom) is sleeping soundly. In the background, visible through a window, is a small garden patch where garlic bulbs are growing into weird shapes resembling curly braces `{}`, floppy disk icons, and the DOS prompt `C:\>`. One giant garlic bulb shaped like `C:\>` emits a faint, spicy aroma visualized as whimsical steam swirls. Scattered around are floppy disks, one prominently labeled 'RESEP RENDANG IBU (JANGAN DI-FORMAT!)'. The overall style is absurdly humorous, slightly retro-tech."