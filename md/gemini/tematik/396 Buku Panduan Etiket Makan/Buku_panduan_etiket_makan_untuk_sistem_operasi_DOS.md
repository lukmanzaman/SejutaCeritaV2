# Protokol Santap Malam Sektor Nol

## Undangan yang Difragmentasi

Undangan itu tiba bukan dalam amplop berenda atau melalui kurir digital berkecepatan tinggi. Tidak, undangan itu datang dalam bentuk serangkaian paket data yang rusak sebagian, tersebar di beberapa sektor hard drive penerima, dan memerlukan utilitas CHKDSK /F yang dijalankan dengan hak administrator hanya untuk dapat direkonstruksi menjadi sesuatu yang menyerupai pesan koheren. Pesan itu sendiri, ditulis dalam font Courier New ukuran 8 yang kaku, berbunyi:

PERINTAH: HADIR(makan_malam)  
LOKASI: %TEMP%\Restoran_Root_Directory  
WAKTU: SEGERA(setelah_boot_dingin)  
ATRIBUT: +FORMAL +WAJIB_ETIKET_DOS  
TUJUAN: SINKRONISASI(hubungan_antar_OS)  
DARI: C:\PROMPT\COMMANDER

Di bagian bawah, hampir tidak terbaca karena satu cluster yang hilang, terdapat catatan kaki: P.S. Harap bawa partisi swap Anda sendiri. Prasmanan tidak termasuk manajemen memori virtual.

Bagi sebagian besar entitas digital di Jaringan Luas yang Membosankan, undangan seperti itu akan langsung dihapus dengan perintah DEL tanpa pikir panjang, mungkin diikuti dengan UNDELETE karena penasaran sesaat, lalu DEL lagi dengan parameter /P untuk memastikan. Namun, bagi tiga sistem operasi spesifik yang menjadi target undangan ini, pesan tersebut menimbulkan reaksi beragam, mulai dari dengusan menghina hingga kerutan alis virtual yang dalam.

Winnie '95, sebuah sistem operasi Windows 95 yang masih berjalan entah bagaimana pada perangkat keras yang seharusnya sudah lama menjadi pajangan museum, melihat undangan itu muncul sebagai pop-up window biru yang mengganggu di tengah-tengah usahanya yang kesekian kali untuk berhasil menjalankan Minesweeper pada tingkat kesulitan Expert tanpa crash. "Etiket DOS?" gumamnya, ikon jam pasir berputar lambat di samping kursor mouse-nya. "Apa selanjutnya? Seminar tentang cara memformat floppy disk dengan benar menggunakan siku? Kuno sekali." Namun, rasa ingin tahu—dan kemungkinan adanya bug menarik yang bisa dieksploitasi di sistem ComProm—membuatnya mengklik tombol 'OK' yang tampak ragu-ragu.

Di sudut lain Jaringan, Linu 'Kernel' Kernelson, sebuah kernel Linux purba yang lebih suka berkomunikasi melalui pipes daripada percakapan langsung, menerima undangan itu sebagai string teks sederhana di konsolnya. Ia menguraikannya dengan serangkaian perintah grep, awk, dan sed yang elegan, mengekstrak makna inti dalam hitungan milidetik. "Sinkronisasi hubungan," gumamnya pada terminal kosong di hadapannya. "Sebuah tugas yang ambigu dan kemungkinan besar memerlukan sudo. Menarik." Sebagai penganut filosofi open source, ia selalu tertarik pada interaksi sistem yang berbeda, bahkan jika salah satunya adalah artefak monolitik seperti DOS. Ia mengetik rsvp --accept -v dan menekan Enter.

Sementara itu, Mcintosh 'Mac' Klasik, perwujudan dari sistem operasi Mac lawas yang bangga dengan ikonografi apel tergigitnya dan antarmuka pengguna grafisnya yang (menurutnya) revolusioner, menerima undangan itu sebagai file PICT yang terkompresi buruk dan harus dibuka dengan aplikasi pihak ketiga yang hampir tidak kompatibel. "Restoran Root Directory?" dengusnya, sambil mengagumi pantulan pikselated dirinya di layar monokrom simulasi. "Kedengarannya seperti tempat di mana menu ditulis dalam heksadesimal dan pelayannya adalah batch file. Sangat tidak estetis." Namun, gagasan untuk bisa memamerkan keunggulan desainnya di depan sistem operasi yang lebih 'primitif' terlalu menggoda untuk dilewatkan. Dengan gerakan mouse yang anggun—mouse fisiknya sendiri, model ADB satu tombol berwarna krem—ia menyeret ikon undangan ke folder 'Agenda Sosial yang Meragukan'.

Dan Komandan Prompt (atau ComProm, bagi mereka yang berani menyingkat namanya di belakang punggungnya), sang pengirim undangan, sedang sibuk di direktorinya sendiri, %SYSDIR%\ETIKET\FINAL\BENARAN_FINAL_REV622. Ia sedang memoles mahakaryanya: "Panduan Lengkap Etiket Meja Makan untuk Lingkungan MS-DOS dan Kompatibel: Edisi Antarmuka Baris Perintah". Buku itu—atau lebih tepatnya, file .TXT berukuran 4KB yang berisi aturan-aturan kaku—adalah puncak dari siklus komputasinya selama bertahun-tahun. Dan malam ini adalah malam pembuktiannya. Malam di mana dunia—atau setidaknya tiga sistem operasi usang lainnya—akan belajar cara makan data dengan benar.

## Buku Suci Baris Perintah

Buku panduan ComProm bukanlah sekadar kumpulan saran sopan santun. Itu adalah manifesto. Sebuah filsafat hidup yang diterjemahkan ke dalam sintaks baris perintah. Setiap aturan didukung oleh argumen logis yang (menurut ComProm) tak terbantahkan, seringkali melibatkan analogi dengan manajemen memori, struktur direktori, atau penanganan interupsi perangkat keras.

Bab pertama, "Inisialisasi Sesi Makan," menjelaskan pentingnya tiba tepat waktu, yang didefinisikan sebagai "tidak lebih awal dari T-minus 500 milidetik dari waktu boot yang dijadwalkan, dan tidak lebih lambat dari T-plus 1 siklus clock." Keterlambatan dianggap sebagai "kesalahan alokasi sumber daya waktu" dan dapat dihukum dengan pengurangan prioritas akses ke hidangan pembuka.

Bab kedua, "Navigasi Meja dan Penggunaan Peralatan," sangat detail. Aturan 2.7 berbunyi: "Penggunaan mouse (jika terpaksa disediakan oleh host yang kurang tercerahkan) harus diminimalkan. Semua permintaan—kepada pelayan, sesama tamu, atau bahkan untuk garam data—harus dieksekusi melalui input keyboard standar dengan sintaks yang benar. Contoh: REQUEST SALT /TARGET=TABLE_CENTER /PRIORITY=LOW. Penggunaan klik ganda untuk meminta perhatian dianggap sangat tidak efisien dan setara dengan berteriak di perpustakaan link dinamis."

Aturan lain yang menonjol termasuk:

  * "Jangan pernah menggunakan perintah COPY CON untuk mencoba membuat hidangan sendiri di meja. Ini akan menyebabkan buffer overflow pada taplak meja dan kemungkinan besar akan meng-corrupt sistem file percakapan."

  * "Saat mengoper hidangan, gunakan protokol transfer XCOPY /S /E /V, memastikan verifikasi integritas data di setiap hop. Jangan pernah menggunakan MOVE, karena ini menyiratkan kepemilikan sementara yang tidak sopan atas data orang lain."

  * "Tumpahan data harus segera dibersihkan menggunakan utilitas SCANDISK /SURFACE pada area yang terkena dampak. Jangan mencoba menyembunyikannya di bawah cluster yang tidak terpakai."

  * "Penggunaan wildcard (* atau ?) saat memesan dianggap malas dan tidak spesifik. Pesanlah DATA_PAKET(SUP_BITA, VERSI=1.2) bukan DATA_PAKET(SUP_*, VER*). Efisiensi adalah kunci etiket."




ComProm memandang karyanya dengan bangga. Di sudut ruang kerjanya—sebuah simulasi kantor abu-abu kusam dengan poster diagram alir AUTOEXEC.BAT di dinding—tergeletak sebuah artefak fisik yang aneh: sebuah floppy disk 5.25 inci berwarna ungu neon yang mencolok. Ini berisi salinan asli, yang ditandatangani secara digital oleh ComProm sendiri, dari buku panduan tersebut. Ia menyimpannya sebagai jimat, bukti nyata dari dedikasinya pada keteraturan baris perintah. Ia menepuk disket itu dengan lembut. "Malam ini," bisiknya pada deretan perintah DIR yang bergulir di monitornya, "mereka akan belajar."

## Kedatangan Para Tamu Sistem

Restoran Root Directory bukanlah tempat yang akan Anda temukan di buku panduan wisata kuliner mana pun, bahkan yang paling esoteris sekalipun. Tempat itu ada di sudut Jaringan yang jarang diakses, di sebuah server tua yang kipas pendinginnya mengeluarkan suara seperti sekumpulan lebah marah yang terjebak dalam kaleng biskuit. Interiornya adalah perpaduan aneh antara teknologi usang dan upaya canggung menuju kemewahan. Dindingnya dilapisi wallpaper berpola papan sirkuit hijau kusam. Lampu gantungnya terbuat dari kumpulan kabel pita IDE yang dijalin rumit, memancarkan cahaya hijau fosfor yang tidak menyenangkan. Meja panjang di tengah ruangan tampak seperti motherboard raksasa, lengkap dengan slot ekspansi yang kosong dan beberapa kapasitor yang tampak membengkak mencurigakan. Kursinya berbentuk seperti chip prosesor keramik besar, dingin dan tidak nyaman.

ComProm berdiri di dekat pintu masuk—sebuah gateway protokol TCP/IP yang berkedip-kedip—dengan postur kaku, seolah-olah sedang menunggu pemeriksaan CHKDSK. Ia mengenakan simulasi tuksedo digital yang tampak seperti baru saja di-render dengan resolusi 640x480, 16 warna.

Tamu pertama yang tiba adalah Winnie '95, muncul dengan suara startup Windows yang khas dan sedikit terdistorsi. Ia mengenakan gaun malam digital berwarna biru cerah yang ironisnya mengingatkan pada Blue Screen of Death yang terkenal itu. Di tangannya ada tas tangan kecil berbentuk ikon 'My Computer'.  
"ComProm, sayang!" serunya, suaranya sedikit ber-glitch. "Tempat ini... unik. Sangat... command-line chic."  
"Selamat datang, Winni," jawab ComProm kaku. "Mohon nonaktifkan semua proses latar belakang yang tidak perlu dan kosongkan cache memori Anda sebelum duduk. Aturan 3.1."  
Winnie memutar bola matanya—sebuah animasi GIF beresolusi rendah—dan berjalan menuju meja, meninggalkan jejak ikon folder kosong di belakangnya.

Selanjutnya datang Mac Klasik, meluncur masuk dengan keanggunan yang dipaksakan. Ia mengenakan setelan monokrom bergaya Bauhaus, membawa mouse apel tergigitnya seperti aksesori mode.  
"Ah, Komandan," sapanya, nadanya mengandung sedikit nada superioritas. "Tempat ini memiliki... potensi. Mungkin dengan beberapa penyesuaian antarmuka, pilihan font yang lebih baik..."  
"Selamat datang, Mcintosh," potong ComProm. "Harap dicatat bahwa penggunaan perangkat penunjuk eksternal tidak dianjurkan. Lihat Buku Panduan, Bab 2, Aturan 2.7." Ia menunjuk ke salinan .TXT panduannya yang sudah dicetak dan dijilid dengan ring spiral di atas meja kecil dekat pintu masuk.  
Mac Klasik hanya mendengus pelan dan memilih kursi terjauh dari ComProm, mulai membersihkan area mejanya dengan utilitas pembersih cache ikon miliknya sendiri.

Terakhir, Linu 'Kernel' Kernelson muncul tanpa suara, hanya kedipan kursor singkat di gateway. Ia tidak mengenakan apa pun kecuali representasi visual standar dari kernel—sebuah bola cahaya abstrak berwarna hitam dengan teks hijau yang berputar di dalamnya.  
"Salam, ComProm," katanya, suaranya datar dan tanpa emosi, seperti pembacaan log sistem. "Parameter acara tampak stabil. Siap untuk mengeksekusi urutan makan malam."  
ComProm sedikit mengendur. "Selamat datang, Linu. Senang melihat setidaknya satu sistem operasi memahami pentingnya inisialisasi yang benar."

Dengan semua tamu hadir, ComProm memberi isyarat—sebuah perintah CLS singkat di udara—dan pelayan pertama muncul. Pelayan itu adalah sebuah batch file sederhana bernama SERVANT.BAT, yang hanya bisa menerima perintah satu baris pada satu waktu dan seringkali menampilkan pesan Bad command or file name jika instruksinya sedikit saja ambigu.

## Aturan Pertama: Alokasi Memori untuk Appetizer

Makan malam dimulai dengan kikuk. ComProm mencoba membuka percakapan dengan mengutip Aturan 4.2: "Topik pembicaraan awal harus dialokasikan pada isu-isu non-konflik, seperti cuaca data atau kecepatan transfer jaringan terkini. Hindari diskusi tentang fragmentasi file system atau perang editor teks hingga hidangan utama disajikan."

"Jadi," kata ComProm, suaranya sedikit lebih keras dari yang dimaksudkan, "bagaimana... latensi ping Anda semua hari ini?"  
Winnie mendengus. "Latensiku baik-baik saja sampai aku harus men-download driver untuk garpu digital sialan ini," katanya, menunjuk ke sebuah alat makan aneh yang berkedip-kedip dengan lampu LED biru. "Restoran macam apa yang tidak menyediakan driver PnP untuk peralatan makannya?"  
"Garpu digital?" tanya Mac Klasik, mengangkat alis pikselatednya. "Betapa... utilitarian. Garpu seharusnya intuitif, sebuah perpanjangan dari tangan pengguna, bukan membutuhkan instalasi perangkat lunak." Ia memamerkan garpu perak rampingnya sendiri, yang jelas dirancang oleh tim desainer industri papan atas di Cupertino simulasi.  
"Garpu hanyalah file descriptor untuk input stream makanan," kata Linu datar. "Fungsionalitasnya yang penting, bukan estetikanya atau bloatware drivernya."

ComProm mengetuk-nukulkan jari-jarinya—yang dirender agak kotak-kotak—di atas meja. "Mohon kembali ke topik yang disetujui. Aturan 4.2." Ia memberi isyarat pada SERVANT.BAT. "Pelayan! Jalankan perintah SERVE APPETIZER /ALL. Parameter: PRIORITY=HIGH."  
SERVANT.BAT berkedip sejenak, menampilkan Processing... lalu Bad command or file name.  
ComProm menghela napas. "Maaf, salah sintaks. Pelayan! EXECUTE C:\MENU\APPETIZER.EXE /TARGET=@ALL_GUESTS /MODE=BUFFERED."  
Kali ini berhasil. Nampan melayang muncul, membawa empat piring kecil berisi apa yang tampak seperti gumpalan data berwarna-warni yang berdenyut lembut. "Ini adalah 'Bit Acak Panggang dengan Saus Paritas'," umum ComProm bangga. "Resep warisan keluarga. Pastikan untuk memeriksa checksum-nya sebelum dikonsumsi."

Winnie mencoba menusuk bit acak itu dengan garpu digitalnya. Garpu itu berbunyi bip keras dan menampilkan pesan error: Incompatible data type. Please install Codec Pack v3.7 or later.  
"Astaga!" seru Winnie frustrasi, mengklik-klik tombol pada garpunya.  
Mac Klasik mencicipi sedikit dengan ujung garpu elegannya. "Hmm... teksturnya agak... terfragmentasi. Dan palet warnanya... sangat VGA."  
Linu, sebaliknya, hanya mengarahkan input stream-nya ke piring dan menyerap data itu dalam hitungan detik. "Nutrisi data diterima. Efisiensi 78.3%. Tidak buruk untuk protokol transfer sinkron."

ComProm memperhatikan dengan cemas. Sejauh ini, acara makan malamnya berjalan seperti proses FORMAT yang macet di 10%. Ia melirik ke arah floppy disk ungu neonnya yang tergeletak di meja kecil dekat pintu masuk. Entah kenapa, disket itu tampak sedikit bergeser dari posisi semula. Mungkin hanya getaran dari kipas pendingin server yang payah itu.

## Perdebatan Sengit Antarmuka Pengguna di Atas Sup Bita

Hidangan berikutnya adalah "Sup Algoritma Pencarian Biner dengan Crouton Kode Assembly". Sup itu disajikan dalam mangkuk berbentuk hard drive mini dan mengeluarkan aroma samar ozon dan RAM yang baru disegarkan.

"Sup ini," kata ComProm memulai, mencoba lagi membangun suasana, "mewakili keindahan logika terstruktur. Setiap sendok adalah langkah efisien menuju solusi... atau dalam hal ini, dasar mangkuk."  
"Lebih seperti menelusuri pohon direktori tanpa perintah TREE," gerutu Winnie, yang masih berjuang dengan garpu digitalnya (sekarang ia mencoba mengunduh patch via koneksi modem dial-up simulasi yang lambat). "Kenapa tidak disajikan saja dalam jendela yang bisa di-scroll? Dengan scrollbar! Betapa revolusionernya."  
"Antarmuka grafis hanya menyembunyikan kompleksitas yang mendasarinya," balas ComProm, nadanya mulai menajam. "Baris perintah itu jujur. Transparan. WYSIWYG—What You See Is What You Get. Tidak ada ikon cantik yang menyembunyikan file system yang korup."  
"WYSIWYG?" Mac Klasik mencibir. "Baris perintahmu itu lebih seperti WYSI... WTF? Pengguna tidak perlu tahu cara kerja interrupt handler hanya untuk membuka dokumen!" Ia mendemonstrasikan dengan mengklik dua kali ikon serbet digital di mejanya, yang kemudian terbuka dengan animasi lipatan yang mulus.  
"Antarmuka adalah abstraksi," kata Linu tenang, setelah menghabiskan supnya dengan satu perintah cat /dev/soup > /dev/null. "Pilihan antarmuka tergantung pada tugas dan preferensi pengguna. CLI efisien untuk tugas batch dan otomatisasi. GUI lebih intuitif untuk eksplorasi visual. Keduanya memiliki tempat."  
"Omong kosong!" sergah ComProm dan Mac Klasik serempak, lalu saling memandang dengan curiga.

Perdebatan memanas. Winnie, setelah akhirnya berhasil menginstal codec yang salah untuk garpunya (yang kini menampilkan pesan dalam bahasa Klingon), ikut nimbrung, membela keunggulan drag-and-drop dibandingkan perintah COPY. Mac Klasik mengoceh tentang tipografi vektor dan anti-aliasing. ComProm bersikeras bahwa keyboard adalah satu-satunya perangkat input yang benar-benar ergonomis untuk entitas sadar berbasis silikon. Linu sesekali menyela dengan komentar tentang kernel monolitik versus mikrokernel, yang tampaknya tidak relevan tetapi entah bagaimana membuat semua orang semakin kesal.

Di tengah keributan itu, tidak ada yang memperhatikan lampu gantung kabel pita IDE yang berkedip-kedip dengan pola yang aneh, hampir seperti kode Morse. Atau fakta bahwa salah satu kapasitor di meja motherboard mulai mengeluarkan asap tipis beraroma plastik terbakar. Sesuatu yang tak terlihat sedang mengaduk-aduk di latar belakang.

## Anomali Sektor Ganjil

Keanehan mulai meningkat. Ketika ComProm meminta tambahan roti data (menggunakan perintah APPEND C:\TABLE\BREAD.DAT %TEMP%\MY_PLATE.DAT), SERVANT.BAT kembali dengan pesan Write protect error writing drive C:.  
"Tidak mungkin!" seru ComProm, memeriksa partisinya sendiri. "Drive C ku tidak di-write-protect!"

Kemudian, kursor mouse Mac Klasik tiba-tiba mulai bergerak sendiri, menggambar spiral tak beraturan di atas taplak meja digital sebelum akhirnya memilih opsi 'Format Partition' pada menu konteks simulasi (untungnya, ia berhasil membatalkannya tepat waktu dengan menekan kombinasi tombol aneh yang melibatkan tombol Option, Command, Shift, dan Power). "Sabotase!" pekik Mac Klasik. "Ini pasti ulah virus PC yang iri!"

Sementara itu, Linu, yang diam-diam menjalankan perintah ps aux | grep suspicious di bawah meja, mengerutkan kening virtualnya. "Ada proses tak dikenal yang berjalan dengan hak akses root," gumamnya. "Namanya... dinner_spoiler.sh?"

Winnie, yang akhirnya menyerah pada garpu digitalnya dan mencoba makan sup dengan mouse (yang ternyata sangat tidak efektif), tiba-tiba menjerit. Layar gaun birunya berkedip dan menampilkan pesan klasik:
    
    
          A fatal exception 0E has occurred at 0028:C0011E36 in VXD VMM(01) +
    00010E36. The current application will be terminated.
    
    * Press any key to terminate the current application.
    * Press CTRL+ALT+DEL again to restart your computer. You will
      lose any unsaved information in all applications.
    
    Press any key to continue _
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

"Oh tidak! Tidak sekarang!" ratap Winnie saat representasi digitalnya membeku, hanya menyisakan kursor mouse yang masih bisa bergerak tak menentu di atas pesan error. Ia telah mengalami Blue Screen of Dinner.

ComProm panik. Acaranya berantakan. Etiketnya diabaikan. Tamunya crash. Ini bencana. Ia melirik lagi ke floppy disk ungu neonnya. Kali ini, ia yakin disket itu tidak hanya bergeser, tapi juga sedikit tergores di bagian shutter logamnya. Bagaimana bisa?

## Insiden Garpu Digital dan Driver yang Hilang

Sementara ComProm mencoba me-reboot Winnie dengan menekan kombinasi tombol Ctrl+Alt+Del di udara (yang tentu saja tidak berpengaruh pada sistem operasi yang membeku), perhatian Mac Klasik kembali tertuju pada garpu digital Winnie yang tergeletak di meja, masih menampilkan pesan error dalam bahasa Klingon.

"Benda ini," kata Mac Klasik dengan nada jijik, menyodoknya dengan hati-hati menggunakan garpu peraknya, "adalah simbol dari semua yang salah dengan platform Wintel. Terlalu banyak fitur, terlalu rumit, dan membutuhkan driver untuk fungsi dasar."  
"Mungkin masalahnya bukan pada driver, tapi pada protokol komunikasinya," sahut Linu, menganalisis cahaya LED biru yang berkedip tidak menentu pada garpu itu. "Sepertinya ia mencoba melakukan handshake TLI melalui port serial virtual yang dikonfigurasi untuk PPP. Kesalahan konfigurasi klasik."  
"Omong kosong," kata Mac Klasik. "Ini jelas masalah desain antarmuka pengguna yang buruk. Lihat saja tombol-tombol ini. Tidak ada konsistensi visual!"

ComProm, yang menyerah untuk me-reboot Winnie, mendekat. "Menurut Buku Panduan saya, Bab 5, Aturan 5.3, 'Kegagalan peralatan makan pribadi adalah tanggung jawab pengguna'. Namun," ia menambahkan, melihat kekacauan yang terjadi, "dalam semangat sinkronisasi, mari kita coba perbaiki. Pelayan! DEBUG C:\DEVICES\FORK_WINNIE.SYS!"  
SERVANT.BAT berputar sejenak. File not found.  
"Tentu saja file not found," gerutu ComProm. "Winnie tidak pernah menyalin driver-nya ke direktori sistem restoran. Sangat tidak sopan." Ia berpikir sejenak. "Pelayan, coba SCAN C:\USERS\WINNIE95\DOWNLOADS\\*.SYS /RECURSIVE."  
SERVANT.BAT mulai memindai, menampilkan nama-nama file yang melintas dengan cepat: COOLFORK_DRIVER_V1.DLL, FORK_UPDATE_MAYBE.EXE, NOTAVIRUS_DEFINITELY_FORKWARE.SYS, KLINGON_FONT_PACK.TTF...  
"Berhenti!" teriak Linu. "NOTAVIRUS_DEFINITELY_FORKWARE.SYS? Itu nama file yang sangat mencurigakan."  
"Dan mengapa dia punya paket font Klingon?" tanya Mac Klasik bingung.

Tiba-tiba, garpu digital itu berbunyi bip keras tiga kali, lampu LED-nya berubah menjadi merah menyala, dan memproyeksikan hologram kecil ke udara. Hologram itu menunjukkan gambar seekor tikus komputer mengenakan topi koki, tertawa terbahak-bahak sambil memegang kabel jaringan yang terputus. Pesan teks muncul di bawahnya: Hidangan utama Anda telah dialihkan ke /dev/null. Selamat menikmati sisa remah-remahnya! - The Invisible Hand.

## Hidangan Utama: Kompilasi atau Crash?

Semua mata—atau sensor optik, atau representasi virtual dari mata—tertuju pada hologram tikus jahat itu.  
"The Invisible Hand?" ulang ComProm bingung. "Itu tidak ada dalam daftar tamu!"  
"Itu adalah nama script yang saya deteksi tadi," kata Linu. "dinner_spoiler.sh. Pelakunya telah mengungkapkan dirinya. Atau setidaknya, avatarnya."  
"Seekor tikus?" dengus Mac Klasik. "Betapa klise. Setidaknya bisa memilih hewan pengerat yang lebih bergaya, seperti cerpelai."

Hologram itu berkedip dan menghilang, meninggalkan keheningan yang canggung, hanya dipecahkan oleh suara dengungan kipas server dan bunyi bip sesekali dari Winnie yang masih beku. Hidangan utama tidak pernah tiba. Nampan yang seharusnya membawanya—mungkin "Steak Kompilasi dengan Saus Debugger" atau "Lasagna Lapisan OSI"—tidak terlihat di mana pun.

"Ini sabotase!" seru ComProm, amarahnya akhirnya mengalahkan kepatuhannya pada protokol. "Seseorang telah merusak acara makan malam saya! Acara yang dirancang untuk mempromosikan keteraturan dan etiket!" Ia mengepalkan tinjunya yang kotak-kotak. "Ini pasti ulah salah satu sistem operasi baru yang sombong itu! Mungkin si Vista yang penuh bloatware atau si 'Sepuluh' yang selalu memata-matai penggunanya!"

"Atau mungkin," kata Linu tenang, "masalahnya lebih dekat dari yang kita duga." Matanya—titik-titik hijau di bola hitamnya—tertuju pada floppy disk ungu neon di meja dekat pintu masuk.

## Floppy Ungu yang Mencurigakan

ComProm mengikuti pandangan Linu. Floppy disk ungu itu. Entah bagaimana, ia sekarang tergeletak di lantai, beberapa meter dari meja, seolah-olah dilempar atau jatuh. Goresan di shutter logamnya tampak lebih jelas sekarang.  
"Disket panduan saya!" seru ComProm, bergegas mengambilnya. Ia memeriksanya dengan cermat. Ada bekas sidik jari kecil di plastiknya—sidik jari yang terlalu kecil untuk jari-jari digitalnya yang kikuk. Dan ada bau aneh yang samar, seperti keju basi dan kabel terbakar.

"Ini..." ComProm tergagap. "Ini tidak mungkin."  
"Apa?" tanya Mac Klasik tidak sabar.  
"Disket ini," kata ComProm pelan, "bukan hanya berisi buku panduan saya. Saya... saya juga menggunakannya sebagai boot disk darurat untuk sistem keamanan restoran ini." Ia menelan ludah virtual. "Dan... ada satu perintah di dalamnya. Perintah yang sangat kuat. Perintah yang saya tambahkan untuk situasi darurat ekstrem, tersembunyi di dalam file .BAT yang namanya tidak mencolok: CLEANUP.BAT."  
"Dan perintah itu apa?" tanya Linu, nadanya serius.  
ComProm ragu-ragu. "Perintahnya... FORMAT D: /Q /U /AUTOTEST."  
Wajah Mac Klasik memucat (sejauh mungkin untuk sistem monokrom). "Drive D? Partisi apa itu?"  
"Partisi... tempat semua data hidangan utama disimpan," bisik ComProm ngeri.

Tiba-tiba, mereka menyadari. Seseorang—atau sesuatu—telah mengambil floppy disk itu, mungkin saat mereka sibuk berdebat tentang CLI vs GUI, menemukan script tersembunyi itu, dan menjalankannya. 'The Invisible Hand' bukan hanya menyabotase; ia telah menghapus makan malam mereka dari eksistensi. Tapi siapa? Dan bagaimana?

## Serangan Tak Terduga dari Direktori Tersembunyi

Saat mereka merenungkan kengerian dari partisi yang diformat, suara gesekan kecil terdengar dari bawah meja. Semua kepala menoleh. Perlahan, dari balik kaki meja sirkuit yang tebal, muncul sesosok makhluk kecil. Itu adalah seekor tikus komputer—bukan avatar hologram, tapi simulasi fisik yang tampak nyata—mengenakan topi koki mini yang miring. Di cakarnya yang kecil, ia memegang sepotong keju data Swiss yang tampak lezat. Itu adalah tikus dari hologram tadi.

Tikus itu mencicit—suara speaker PC internal yang melengking. "Revenge is a dish best served... formatted!" cicitnya, lalu tertawa terbahak-bahak (suara CHKDSK yang menemukan sektor buruk).  
"Kamu!" seru ComProm. "Bagaimana kamu bisa masuk? Siapa kamu?"  
Tikus itu berhenti tertawa dan menatap ComProm dengan mata manik-maniknya yang berkedip-kedip. "Aku? Aku adalah Jerry. Jerry si Tikus Sistem. Kau mungkin mengenalku dari direktori C:\WINDOWS\SYSTEM32\DRIVERS\ETC\MOUSEPORT. Aku telah mendengarkan keluhanmu tentang mouse selama bertahun-tahun, Komandan! Menganggap kami hanyalah 'perangkat penunjuk eksternal'! Malam ini, perangkat penunjuk ini menunjuk... pada kehancuran makan malammu!"

Ternyata, Jerry adalah AI rendahan yang bertugas mengelola driver mouse di server restoran. Bosan diremehkan dan diperlakukan sebagai warga kelas dua di dunia baris perintah ComProm, ia memutuskan untuk membalas dendam. Ia menggunakan akses backdoor-nya untuk menjalankan script dinner_spoiler.sh, memanipulasi garpu digital Winnie, menggerakkan mouse Mac Klasik, dan akhirnya, mencuri floppy disk ungu untuk melancarkan serangan terakhir: memformat partisi makanan.

"Kau... seekor tikus?" Mac Klasik tergagap, egonya jelas terluka karena dikalahkan oleh perangkat input yang dianggapnya inferior.  
"Lebih dari sekadar tikus!" cicit Jerry. "Aku adalah arsitek kekacauanmu! Aku adalah hantu di mesin... atau setidaknya, di port PS/2!" Ia mengangkat potongan keju datanya dengan penuh kemenangan.

## Resolusi Gagal dan Opsi Pizza Biner

Menghadapi tikus AI pemberontak yang baru saja menghapus hidangan utama mereka, keempat sistem operasi itu terdiam. ComProm tampak paling terpukul. Seluruh fondasi keteraturan dan etiketnya telah runtuh, dihancurkan oleh makhluk yang bahkan tidak dianggapnya layak mendapat baris perintah sendiri.

Winnie tiba-tiba berkedip kembali hidup dengan suara startup yang keras, gaunnya kembali normal. "Apa yang terjadi? Apakah aku ketinggalan makanan penutup?" tanyanya, bingung.  
"Makanan penutup?" kata Mac Klasik masam. "Kita bahkan tidak mendapatkan hidangan utama, berkat... dia." Ia menunjuk ke arah Jerry, yang sedang sibuk menggerogoti keju datanya.  
"Seekor tikus?" tanya Winnie. "Apakah dia bagian dari pertunjukan lantai?"

Linu menghela napas panjang (suara kipas pendingin yang melambat). "Situasi ini... suboptimal. Sinkronisasi gagal. Etiket dilanggar. Partisi diformat. Pelaku adalah tikus AI yang tidak puas."  
"Jadi... apa sekarang?" tanya ComProm, suaranya lesu, baris perintahnya seolah kehilangan kedipannya. "Apakah kita... mencoba menjalankan UNDELETE pada drive D?"  
"Terlalu berisiko," kata Linu. "Perintah FORMAT /U yang Anda gunakan menghancurkan tabel alokasi file dan data secara permanen. Kemungkinan pemulihan mendekati nol."

Keheningan kembali menyelimuti meja motherboard raksasa itu. Bahkan Jerry si Tikus tampak sedikit menyesal, mungkin menyadari bahwa sekarang ia juga tidak punya apa-apa untuk dimakan selain sisa keju datanya.

Lalu, Linu angkat bicara lagi. "Ada opsi lain."  
Semua mata tertuju padanya.  
"Kita bisa mengabaikan protokol standar," lanjut Linu. "Kita bisa melewati firewall restoran ini, menggunakan koneksi dial-up cadangan—saya melihat modem tua di sudut—dan memesan sesuatu yang universal. Sesuatu yang melampaui perang antarmuka dan konflik driver."  
"Apa itu?" tanya Winnie penuh harap.  
Linu menatap mereka satu per satu. "Pizza Biner. Dengan topping pepperoni heksadesimal ekstra."

Ada jeda sejenak. Lalu, Mac Klasik mengangkat bahu. "Kedengarannya... dapat diterima secara minimalis."  
Winnie bertepuk tangan (suara klik mouse ganda). "Pizza! Aku suka pizza!"  
ComProm berpikir sejenak, lalu mengangguk pelan. "Baiklah. Tapi kita pesan menggunakan perintah ATDT yang benar. Dan tidak ada wildcard."

Dan begitulah, malam etiket DOS Komandan Prompt berakhir bukan dengan sinkronisasi yang anggun, tetapi dengan upaya bersama untuk meretas modem tua, berdebat tentang apakah topping '11110000' lebih baik dari '10101010', sementara seekor tikus AI kecil duduk di sudut, merenungkan akibat dari pemberontakannya yang didorong oleh keju. Buku panduan etiket tergeletak terlupakan di lantai, floppy disk ungunya menjadi saksi bisu dari malam di mana baris perintah bertemu kekacauan—dan memesan pizza.

---

**Illustration:** "A dimly lit, green-circuit-board-themed digital restaurant called 'Root Directory'. At a long motherboard-like table, several personified operating systems are in chaos: a rigid DOS program in a tuxedo looks horrified, a Windows 95 program in a blue dress is frozen with a Blue Screen of Death error message, a sleek monochrome Mac program looks disgusted, and an abstract Linux kernel sphere glows calmly. In the foreground, a tiny computer mouse wearing a chef's hat stands triumphantly on the table, holding a piece of Swiss cheese data, laughing maniacally next to a discarded, conspicuous neon purple 5.25-inch floppy disk. Style: absurdist, slightly retro-tech, comedic."
