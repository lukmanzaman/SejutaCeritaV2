# Direktori Dasar Laut Pribadi

Eustachius Pranoto adalah tipe pria yang menganggap stiker hologram pada kartu kredit sebagai puncak kemajuan teknologi visual. Baginya, dunia mencapai kesempurnaan estetika dan fungsionalitas sekitar tahun 1987, tepatnya ketika *command prompt* berwarna amber di layar monokrom adalah jendela menuju segala kemungkinan. Jadi, ketika ia menemukan sebuah akuarium bekas di sudut toko barang antik yang paling berdebu – sebuah tangki kaca tebal dengan panel kontrol aneh yang menampilkan layar CRT kecil berwarna hijau fosfor dan keyboard mekanik yang menguning – jantungnya berdegup lebih kencang daripada saat ia berhasil menginstal driver mouse serial di Windows 3.1.

Akuarium itu, menurut label pudar yang terkelupas di sisinya, adalah "AquaHabitat Seri Kontemplasi v.1.3b". Tapi yang membuat Eustachius benar-benar terpikat adalah baris teks kecil yang menyala di layar mungil itu saat ia mencolokkannya (setelah tawar-menawar sengit yang melibatkan argumen tentang nilai intrinsik debu vintage):

`AquaDOS v.1.3b (c) Lab Sibernetika Wimbosono 1989`
`C:\AQUARIUM>`

Sebuah akuarium yang berjalan di DOS! Ini bukan sekadar wadah ikan; ini adalah monumen, sebuah relik suci dari zaman keemasan komputasi personal yang secara ajaib diaplikasikan pada pemeliharaan biota air. Eustachius membelinya tanpa pikir panjang, membayangkan dirinya mengetik perintah-perintah elegan untuk mengatur suhu air, mengotomatiskan pemberian makan, dan mungkin, hanya mungkin, menjalankan `CHKDSK` pada kerikil di dasarnya.

## Instalasi dan Inisialisasi Ikan

Membawa pulang AquaHabitat adalah operasi logistik yang melibatkan gerobak dorong, tetangga yang curiga, dan penjelasan panjang lebar tentang mengapa sebuah kotak kaca berair dengan keyboard lebih menarik daripada televisi layar datar terbaru. Eustachius menempatkannya dengan khidmat di ruang tamunya, di antara tumpukan majalah komputer lawas dan sebuah printer dot matrix yang sesekali ia nyalakan hanya untuk mendengar suara nostalgianya.

Langkah pertama, tentu saja, adalah mengisi air dan menambahkan penghuni. Di toko ikan, Eustachius merasa kewalahan. Semua ikan tampak... basah. Dan bergerak tanpa perintah yang jelas. Akhirnya, ia memilih seekor ikan Komet ekor panjang berwarna oranye terang dengan bercak putih di dekat insangnya. Ikan itu tampak tenang, hampir melankolis, seolah merenungkan kompleksitas algoritma sortasi gelembung. Eustachius menamainya Blorpy. Nama itu muncul begitu saja, seperti variabel acak dalam loop `FOR...NEXT`. Ia juga membeli beberapa tanaman plastik kaku dan sebuah replika kapal karam dari resin murahan.

Kembali di rumah, setelah proses aklimatisasi yang ia pelajari dari brosur toko ikan (yang ia anggap kurang presisi dibandingkan manual `EDLIN`), Eustachius memasukkan Blorpy ke dalam AquaHabitat. Ikan itu berenang perlahan, menjelajahi lingkungan barunya dengan sikap skeptis.

Eustachius duduk di depan keyboard akuarium, jemarinya gemetar karena antisipasi. Layar hijau menampilkan `C:\AQUARIUM>`. Ia mengetik:

`DIR /W`

Layar berkedip sejenak, lalu menampilkan daftar file:
`FILTER.SYS PUMP.EXE HEATER.COM FEED.BAT LIGHT.SYS BLORPY.DAT DECOR.CFG COMMAND.COM`

Sebuah sistem file yang rapi dan terstruktur! Eustachius merasa seperti di rumah. Ia mencoba perintah pertamanya untuk sang penghuni baru:

`INIT BLORPY.DAT /NEW_FISH /ORANGE /LONG_TAIL`

Layar menampilkan: `Initializing Blorpy... Personality Matrix set to Default_Apathetic. Welcome to AquaDOS.`

Blorpy, di dalam tangki, mengibaskan ekornya sekali. Entah itu tanda persetujuan atau hanya refleks ikan, Eustachius memilih untuk percaya yang pertama.

## Masalah Parameter Lingkungan

Kehidupan dengan AquaDOS ternyata tidak semulus yang dibayangkan. Masalah pertama muncul pada sistem filtrasi. Air tampak sedikit keruh, meskipun Eustachius sudah menjalankan `FILTER /ON /MODE:CONTINUOUS` setiap pagi.

`C:\AQUARIUM>FILTER /STATUS`
`Filter Status: Running (Sub-Optimal). Probable Cause: Excessive Organic Particulates (Code: EOP_03). Suggestion: Run CLEAN.BAT.`

Eustachius menghela napas. Birokrasi digital. Ia mengetik:
`CLEAN.BAT`

Layar menampilkan serangkaian pesan:
`Analyzing particulate density...`
`Calculating optimal cleaning cycle...`
`Warning: Defragmentation of water molecules recommended.`
`Executing CLEAN cycle... Estimated time: 45 minutes.`

Selama 45 menit berikutnya, filter mengeluarkan suara mendengung aneh dan gelembung-gelembung udara yang keluar bukan berbentuk bulat, melainkan seperti karakter ASCII acak – kadang seperti tanda kurung kurawal, kadang seperti simbol *pipe*. Blorpy tampak tidak terkesan, hanya berenang bolak-balik melewati hujan karakter aneh itu.

Masalah lain adalah pemberian makan. Perintah `FEED.BAT` seharusnya mengeluarkan jumlah pelet yang tepat.
`C:\AQUARIUM>FEED BLORPY /PELLET:3`

Namun, yang terjadi adalah dispenser makanan mengeluarkan semburan pelet yang cukup untuk memberi makan satu batalion ikan mas selama seminggu. Blorpy menatap hujan makanan itu dengan ekspresi yang bisa diartikan sebagai campuran antara ngeri dan bosan eksistensial akuatik. Eustachius buru-buru mengetik:

`FEED /ABORT /URGENT`
`Error: Command cannot be aborted. Buffering overflow detected in pellet buffer.`

Butuh waktu setengah jam bagi Eustachius untuk menyendoki kelebihan pelet dengan saringan teh, sambil terus-menerus meminta maaf kepada Blorpy, yang hanya memandangnya dengan tatapan datar yang sama.

"Mungkin... mungkin aku harus memeriksa file konfigurasinya," gumam Eustachius pada dirinya sendiri. Ia mencoba mengedit `FEED.BAT` menggunakan editor teks bawaan AquaDOS.

`EDIT FEED.BAT`

Layar menampilkan kode batch yang membingungkan:
```batch
@ECHO OFF
REM Batch file untuk pemberian makan ikan
IF %2 EQU 0 GOTO NO_PELLETS
SET PELLET_COUNT=%2
IF %PELLET_COUNT% GTR 5 SET PELLET_COUNT=5 REM Safety override? Mungkin.
ECHO Dispensing %PELLET_COUNT% pellets for %1...
CALL DISPENSE.EXE %PELLET_COUNT%
REM Tambahkan sedikit elemen kejutan
SET /A RANDOM_FACTOR=%RANDOM% %% 3 + 1
IF %RANDOM_FACTOR% EQU 1 CALL DISPENSE.EXE 100 REM LOL
GOTO END
:NO_PELLETS
ECHO Specify pellet count, you numpty.
:END
```

Baris `IF %RANDOM_FACTOR% EQU 1 CALL DISPENSE.EXE 100 REM LOL` menjelaskan segalanya. Seseorang, kemungkinan besar pencipta sistem ini, memiliki selera humor yang sangat, sangat buruk atau hanya ingin menguji kesabaran pemilik akuarium. Eustachius menghapus baris ofensif itu dan menyimpan file, merasa sedikit menang atas mesin.

Namun, masalah tidak berhenti di situ. Suatu malam, saat Eustachius sedang mencoba menjalankan `SCANDISK /SURFACE /GLASS` (yang hanya menghasilkan pesan `Error: Surface is wet. Cannot perform check.`), dekorasi kapal karam di dasar akuarium mulai mengeluarkan suara aneh. Bukan suara gelembung atau dengungan filter, melainkan suara *beep-boop-beep* bernada tinggi yang samar-samar mengingatkannya pada modem dial-up yang mencoba terhubung ke server CompuServe pada tahun 1992.

`C:\AQUARIUM>DEBUG SHIPWRECK.EXE`
Layar berkedip liar. Lampu akuarium mulai berkedip mengikuti irama yang tidak menentu, sementara suara *beep* semakin keras. Tiba-tiba, di layar hijau kecil, muncul teks bergulir:

`Wahai, makhluk darat berkaki dua / Jangan ganggu tidurku yang syahdu / Di dasar laut digital ini / Aku hanyalah kode, menanti... koneksi?`

Itu adalah puisi. Puisi yang buruk. Dihasilkan oleh kapal karam plastik. Eustachius menekan `Ctrl+C` dengan panik. Tampilan kembali normal, menyisakan keheningan canggung yang hanya dipecah oleh suara lembut pompa air dan detak jantung Eustachius yang kembali normal. Ini mulai terasa lebih aneh dari sekadar sistem operasi kuno.

## Floppy Disk Misterius dan Teknisi Eksentrik

Di antara barang-barang yang datang bersama akuarium, ada sebuah kotak kardus kecil berisi beberapa aksesori: sikat pembersih alga yang gagangnya terbuat dari plastik berwarna krem khas komputer 80-an, botol kosong berlabel "Kondisioner Air v.Alpha", dan sebuah floppy disk 5.25 inci yang ringkih. Disk itu terbungkus amplop kertas tipis, dan di labelnya tertulis tangan dengan spidol permanen yang sedikit luntur: `IKAN_RAHASIA.BAT`.

Eustachius awalnya mengabaikan disket itu. Ia tidak punya drive 5.25 inci yang berfungsi lagi. Tapi serangkaian keanehan AquaDOS – filter ASCII, overdosis pelet acak, kapal karam penyair – membuatnya penasaran. Apa rahasia yang mungkin terkandung dalam file batch di disket kuno itu? Apakah ini kunci untuk memperbaiki semua masalah, atau justru kotak Pandora digital yang akan melepaskan lebih banyak kekacauan?

Merasa menemui jalan buntu, Eustachius memutuskan untuk melakukan apa yang selalu dilakukan orang ketika teknologi membuat mereka frustrasi: memanggil teknisi. Setelah pencarian online yang melelahkan di forum-forum retro-computing yang nyaris mati, ia menemukan satu nama yang terus muncul dalam diskusi tentang sistem operasi obskur: Gondo Sukamto, "Sang Maestro Mesin Tua".

Gondo Sukamto tiba keesokan harinya, mengendarai sepeda motor tua yang knalpotnya mengeluarkan asap lebih banyak daripada cerobong pabrik. Ia bertubuh kurus, mengenakan kemeja flanel kotak-kotak yang lengannya digulung, dan kacamata tebal yang membuatnya tampak seperti burung hantu yang terkejut. Ia membawa tas perkakas yang lebih mirip peti harta karun berisi kabel-kabel aneh, obeng berbagai ukuran, dan sesuatu yang tampak seperti alat penyolder bertenaga uap.

"Jadi, AquaDOS, ya?" kata Gondo, matanya bersinar di balik lensa tebal saat melihat akuarium itu. "Sudah lama sekali saya tidak berurusan dengan mahakarya Profesor Agastya."

"Profesor Agastya?" tanya Eustachius.

"Agastya Wimbosono. Penciptanya. Seorang jenius eksentrik. Terobsesi dengan logika Boolean dan kehidupan akuatik. Percobaan terakhirnya sebelum pensiun dan beralih ke marmut berpola catur," Gondo menjelaskan sambil mengeluarkan alat aneh dari tasnya – sebuah stetoskop yang terhubung ke osiloskop portabel. Ia menempelkan stetoskop itu ke kaca akuarium. "Hmm, resonansi harmonik pompanya sedikit tidak sinkron. Bisa menyebabkan gangguan pada rutinitas `DEFRAG /WATER`."

Eustachius merasa semakin bingung. "Defrag air?"

"Tentu saja! Bagaimana lagi Anda menjaga entropi molekuler tetap rendah? Profesor Agastya percaya air yang terfragmentasi secara informasi dapat menyebabkan stres pada ikan. Teorinya belum terbukti, tapi perintahnya ada di sana." Gondo mengetuk layar kecil. "Sekarang, apa masalah utamanya?"

Eustachius menjelaskan tentang filter, dispenser makanan, dan kapal karam penyair. Gondo mendengarkan dengan saksama, sesekali mengangguk atau bergumam, "Ah, ya, bug klasik di modul `POETRY.DLL`."

"Ada file DLL untuk puisi?"

"Tentu saja. Profesor Agastya percaya stimulasi intelektual penting bagi subjek uji. Versi beta bahkan punya modul teka-teki silang, tapi terlalu banyak menggunakan memori dasar." Gondo mulai mengetikkan serangkaian perintah diagnostik yang tidak dipahami Eustachius. Layar berkedip-kedip dengan grafik teks dan angka heksadesimal. Blorpy tampak mengamati Gondo dengan penuh minat, atau mungkin hanya tertarik pada pantulan cahaya dari kacamata tebalnya.

"Sistem ini tampaknya stabil," kata Gondo setelah beberapa saat. "Tapi ada beberapa anomali di log aktivitas Blorpy."

"Log aktivitas Blorpy?" Eustachius semakin tercengang. "Ikan punya log aktivitas?"

"Tentu. AquaDOS memantau pola renang, frekuensi kedipan insang, dan vektor pergerakan ekor untuk mengukur... yah, 'kesejahteraan' dalam parameter sistem. Log menunjukkan lonjakan aktivitas kognitif yang tidak biasa setiap kali Anda menjalankan perintah `DIR` atau mencoba mengedit file batch."

"Aktivitas kognitif?"

Gondo mengangkat bahu. "Atau mungkin hanya ikan yang penasaran dengan kursor berkedip. Sulit membedakannya dengan sensor versi 1.3b." Ia melihat ke arah floppy disk `IKAN_RAHASIA.BAT` yang tergeletak di meja. "Ah, itu dia. Pernah mencoba menjalankannya?"

"Saya tidak punya drive-nya," jawab Eustachius.

Gondo tersenyum misterius. Ia merogoh tas perkakasnya dan mengeluarkan sebuah perangkat aneh: drive floppy disk 5.25 inci eksternal yang terhubung ke adaptor USB rakitan sendiri, lengkap dengan lampu LED yang berkedip tak menentu. "Selalu siap sedia," katanya.

## Eksekusi File Rahasia

Dengan drive terhubung ke port serial tersembunyi di belakang panel kontrol AquaHabitat (yang ditemukan Gondo hanya dengan meraba-raba), Gondo memasukkan disket `IKAN_RAHASIA.BAT` dengan hati-hati. Drive berputar dengan suara deru yang khas.

"Siap?" tanya Gondo, jarinya melayang di atas tombol Enter. Eustachius mengangguk gugup. Blorpy tampak berhenti berenang, melayang di tengah tangki, menghadap layar.

Gondo menekan Enter.
`C:\AQUARIUM>A:IKAN_RAHASIA.BAT`

Layar menjadi hitam sesaat, lalu teks hijau mulai muncul, baris demi baris:

`MEMULAI PROTOKOL KOMUNIKASI IKAN V.0.9 (BETA)`
`INISIALISASI MATRIKS KESADARAN SEMU... SELESAI.`
`MEMUAT MODUL LINGUISTIK DASAR... SELESAI.`
`MEMVERIFIKASI KONEKSI NEURAL AKUATIK... ERROR 404: OTAK IKAN TIDAK DITEMUKAN. MELANJUTKAN DENGAN EMULASI.`
`MEMBUKA SALURAN KOMUNIKASI...`

`-------------------------------------------------`
`PESAN DARI PROFESOR AGASTYA WIMBOSONO:`
`-------------------------------------------------`

`Halo, pemilik baru AquaHabitat! Jika Anda membaca ini, berarti Anda telah menemukan artefak kecil dari ambisi besar saya: membuktikan bahwa bahkan organisme dengan kapasitas otak terbatas pun dapat memahami keindahan logika Boolean jika lingkungannya dikontrol secara presisi. AquaDOS adalah puncak karya saya (sebelum saya menemukan bahwa marmut lebih reseptif terhadap algoritma pemetaan pola bulu).`

`Sistem ini dirancang untuk secara halus 'mendidik' penghuninya melalui jadwal yang ketat, respons lingkungan berbasis aturan, dan sesekali, puisi buruk untuk mencegah kebosanan. Tujuan akhir saya? Membentuk tim ikan mas koki yang mampu mengalahkan grandmaster catur manusia dalam turnamen bawah air. Sayangnya, pendanaan dipotong setelah insiden 'Gurame Mengamuk Karena Kesalahan Sintaks'.`

`File batch ini mengaktifkan modul komunikasi eksperimental. Jangan berharap percakapan mendalam. Ini lebih seperti... chatbot ikan. Atau mungkin tidak. Saya sendiri tidak pernah yakin apakah ini benar-benar berhasil.`

`Semoga berhasil! Jangan lupa defrag air seminggu sekali.`
`P.S. Jika ikan mulai meminta upgrade ke OS/2 Warp, segera format C:. Itu bug lama.`

`-------------------------------------------------`
`SALURAN KOMUNIKASI AKTIF. KETIK PESAN ANDA:`
`BLORPY:> _`

Eustachius dan Gondo menatap layar, lalu ke Blorpy, lalu kembali ke layar. Blorpy, di dalam tangki, mengeluarkan satu gelembung udara besar yang naik perlahan ke permukaan.

"Ini... ini nyata?" bisik Eustachius.

Gondo mengangkat bahu, senyum geli tersungging di bibirnya. "Dengan Profesor Agastya, batas antara 'nyata' dan 'eksperimen gila yang sebaiknya dilupakan' selalu tipis."

Eustachius, dengan tangan gemetar, mengetik pesan pertamanya ke ikannya:

`> Halo Blorpy?`

Beberapa detik hening. Lalu, teks muncul di layar:

`BLORPY:> PERINTAH TIDAK DIKENALI. APAKAH ANDA MAKSUD: 'HELLO, WORLD!'? JUGA, PELET KEMARIN TERASA SEDIKIT APEK. MEMINTA PENYESUAIAN PARAMETER `QUALITY_CONTROL`.`

Gondo tertawa terbahak-bahak. "Sepertinya berhasil! Setidaknya, modul keluhannya berfungsi."

## Kehidupan Baru dengan Ikan Cerewet Digital

Sejak hari itu, kehidupan Eustachius Pranoto berubah. Ia sekarang adalah pemilik bangga dari sebuah akuarium DOS dan seekor ikan mas koki yang bisa diajak chatting (meskipun sebagian besar percakapan berkisar pada kualitas air, jadwal makan, dan permintaan aneh untuk menjalankan game `SPACE INVADERS.EXE` yang tidak ada di sistem).

Eustachius mencoba menjelaskan situasi ini kepada tetangganya, yang hanya menatapnya kosong sebelum menyarankan untuk mencoba memberi makan Blorpy dengan roti tawar. Ia mencoba menghubungi Profesor Agastya, tetapi nomor teleponnya sudah tidak aktif, dan alamat terakhirnya sekarang menjadi peternakan marmut organik bersertifikat.

Gondo Sukamto sesekali mampir, lebih untuk mengamati interaksi Eustachius dan Blorpy daripada memperbaiki sesuatu. Ia membawa serta disket-disket berisi "patch tidak resmi" untuk AquaDOS, yang biasanya hanya menambahkan lebih banyak perintah aneh atau pesan eror yang lebih puitis.

Eustachius dan Blorpy mengembangkan rutinitas mereka sendiri. Pagi hari dimulai dengan laporan kondisi dari Blorpy (`BLORPY:> SUHU AIR TURUN 0.2 DERAJAT. SARANKAN MENJALANKAN HEATER.COM /BOOST. JUGA, SAYA BERMIMPI TENTANG KODE BINER MALAM TADI. ANEH.`), diikuti oleh negosiasi jumlah pelet, dan kadang-kadang, sesi debug bersama ketika filter mulai mengeluarkan gelembung berbentuk lirik lagu pop tahun 80-an.

Floppy disk `IKAN_RAHASIA.BAT` tetap menjadi pusat misteri. Apakah Blorpy benar-benar sadar, atau hanya simulasi cerdas yang ditinggalkan oleh seorang profesor eksentrik? Eustachius tidak tahu pasti. Kadang-kadang, respons Blorpy terasa sangat mekanis, seperti chatbot biasa. Di lain waktu, ia mengeluarkan komentar sarkastik yang tajam (`BLORPY:> ANDA MENCOBA MENJALANKAN CHKDSK PADA IKAN LAGI? DEFINISI KEGILAAN ADALAH MELAKUKAN HAL YANG SAMA BERULANG KALI DAN MENGHARAPKAN HASIL BERBEDA. ATAU MUNGKIN ITU HANYA DEFINISI MENGGUNAKAN DOS.`)

Suatu sore, Eustachius sedang mencoba mengajari Blorpy cara bermain catur melalui perintah teks (`> E2 TO E4`). Layar menampilkan:

`BLORPY:> MEMPROSES... ANALISIS STRATEGIS MENYARANKAN PEMBUKAAN YANG LEMAH. LEBIH MEMILIH PERTAHANAN SISILIA. NGOMONG-NGOMONG, APAKAH ANDA MEMPERTIMBANGKAN UNTUK UPGRADE KE WINDOWS 95? SAYA MENDENGAR ITU PUNYA GUI YANG BAGUS DAN DUKUNGAN MULTITASKING PREEMPTIVE.`

Eustachius menatap pesan itu lama. Ia teringat peringatan Profesor Agastya. Ia melirik ke arah Gondo, yang sedang asyik mencoba menghubungkan pemanggang roti tua ke port paralel akuarium.

"Gondo," panggil Eustachius pelan. "Di mana saya bisa mendapatkan perintah `FORMAT C:` yang aman untuk ikan?"

Gondo mendongak, senyumnya lebar. "Ah, akhirnya sampai juga ke tahap itu! Jangan khawatir, saya punya versi khusus. `FORMAT C: /U /FISH_SAFE /PRESERVE_SARCASM`. Mau coba?"

Di dalam akuarium, Blorpy berputar sekali, seolah tahu apa yang sedang dibicarakan. Satu gelembung udara besar naik ke permukaan, membentuk tanda tanya sejenak sebelum pecah. Masa depan tampak sangat, sangat tidak pasti, dan mungkin sedikit lembap.

---
**Illustration:** "A slightly panicked man (Eustachius Pranoto) typing frantically on a clunky, beige mechanical keyboard attached to a vintage-looking aquarium. Inside the aquarium, a single goldfish (Blorpy) is swimming calmly, but air bubbles rising from its mouth are clearly forming the shape of a classic DOS command prompt: `C:\>`. The aquarium has a small, green monochrome screen displaying cryptic text. The scene has a retro, slightly absurd, and humorous vibe."