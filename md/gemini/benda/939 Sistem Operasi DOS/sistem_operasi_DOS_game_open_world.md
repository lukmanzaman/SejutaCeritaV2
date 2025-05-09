# Perintah Petualangan di Lembah Prompt Berkedip

Wawan Piksilarso tidak pernah meminta untuk didigitalisasi. Apalagi didigitalisasi ke dalam sesuatu yang tampak seperti mimpi buruk seorang desainer antarmuka pengguna yang baru saja menelan kamus teknis tahun 1987 dan kemudian memutuskan untuk mendekorasi ulang alam semesta. Namun, di sinilah dia berada, atau setidaknya, representasi tekstual dirinya, berkedip sabar di sebelah kursor putih solid yang ikonik itu: `C:\>`.

## Kebangkitan dalam Kode ASCII

Hal terakhir yang Wawan ingat adalah mencoba memasang kartu grafis baru yang menjanjikan "pengalaman *gaming* ultra-realistis generasi mendatang". Mungkin ada sedikit percikan api, mungkin juga tidak sengaja menumpahkan sekaleng soda rasa jeruk keprok ke *motherboard*. Detailnya agak kabur, seperti resolusi layar CGA pada monitor monokrom. Yang jelas, saat kesadarannya kembali, dunianya telah menyusut menjadi layar hitam legam dengan huruf-huruf hijau berpendar yang menyusun realitas barunya.

"Halo?" katanya, atau lebih tepatnya, mencoba berkata. Yang keluar malah serangkaian *beep* dari speaker PC internal imajiner, diikuti oleh teks `Bad command or file name` yang muncul di bawah prompt `C:\>`.

Wawan mencoba lagi, kali ini berkonsentrasi. Dia *memikirkan* kata "di mana", dan prompt itu merespons: `C:\>WHERE`. Ternyata, pikirannya kini berfungsi sebagai *input* langsung ke baris perintah yang tampaknya menguasai keberadaannya. Ini agak mengkhawatirkan, mengingat sebagian besar pikirannya saat itu berkisar antara panik ringan, keinginan kuat untuk sarapan lontong sayur, dan pertanyaan mendesak tentang garansi kartu grafisnya.

Dia mencoba *memikirkan* "lihat sekeliling". Prompt itu berkedip sejenak, lalu menampilkan:

```
 Volume in drive C has no label
 Volume Serial Number is 1987-BEEP

 Directory of C:\

COMMAND  COM     54,619  04-09-91   5:00a
CONFIG   SYS         42  11-23-23  10:15a
AUTOEXEC BAT         88  11-23-23  10:16a
GAMES    <DIR>          11-20-23   8:30p
SYSTEM   <DIR>          01-01-80  12:01a
WAWAN    TXT         12  11-24-23   Now
        4 file(s)     54,761 bytes
        2 dir(s)  32,485,376 bytes free
```

"Wawan... TXT?" gumam pikirannya. Teks itu muncul di bawah daftar: `C:\>WAWAN.TXT`. Layar berkedip, lalu menampilkan `File not found - WAWAN.TXT`. Rupanya, memikirkan nama *file* tidak sama dengan menjalankannya. Interaksi di dunia baru ini jelas membutuhkan tingkat ketelitian komputasi yang belum pernah Wawan kuasai sebelumnya. Dia merasa seperti mencoba merakit pesawat terbang dengan instruksi berbahasa Swahili yang ditulis mundur.

## Navigasi Berbasis Perintah: Lebih Sulit dari Parkir Paralel

Setelah beberapa percobaan yang membuat frustrasi (dan beberapa *beep* yang memekakkan telinga), Wawan mulai memahami dasar-dasar pergerakan. "Pergi ke direktori GAMES" diterjemahkan menjadi `C:\>CD GAMES`. Layar berkedip, prompt berubah menjadi `C:\GAMES>`. Sukses! Dia merasa seperti Columbus yang baru saja menemukan... sebuah folder.

Di dalam direktori `GAMES`, ada lebih banyak direktori: `DOOM`, `LEMURS_IN_SPACE`, `PONG_ULTIMATE_EDITION`. Setiap "lokasi" adalah sebuah direktori, dan "melihat isinya" memerlukan perintah `DIR`. Ini adalah *open world* paling literal dan paling membosankan yang bisa dibayangkan. Tidak ada pemandangan indah, hanya daftar *file* dan direktori. Tidak ada suara alam, hanya sesekali *beep* sistem. Dan sejauh yang dia tahu, satu-satunya interaksi yang mungkin adalah mengetik perintah.

Dia mencoba masuk ke `DOOM`. `C:\GAMES\DOOM>DIR`. Hasilnya mengecewakan. Bukan iblis dari neraka, melainkan:

```
README   TXT      1,024   Just kidding
RECIPE   DOC     15,360   Best damn lasagna
GROCERY  LST        512   Don't forget basil
```

Ini bukan *game*. Ini... daftar belanja digital? Wawan mulai curiga bahwa "ultra-realistis generasi mendatang" pada kotak kartu grafis mungkin merujuk pada simulasi pengelolaan *file* yang sangat detail dan sangat, sangat membosankan. Atau mungkin ini adalah semacam neraka pribadi bagi para *gamer* yang tidak membaca manual.

Dia mencoba "berlari", memikirkan `RUN`. Hasilnya? `Bad command or file name`. Tentu saja. Berlari terlalu canggih untuk lingkungan ini. Mungkin dia bisa mencoba `WALK SLOWLY`? Atau `AMBLE PURPOSEFULLY`? Tidak, kemungkinan besar hanya akan menghasilkan lebih banyak *beep*. Satu-satunya cara bergerak cepat adalah dengan mengetahui jalur direktori yang tepat dan mengetik `CD C:\PATH\TO\DESTINATION` dengan kecepatan kilat.

## Pertemuan Pertama dengan Entitas Sistem yang Cerewet

Saat sedang merenungkan absurditas mencoba "berjalan" dengan mengetik `CD..` berulang kali untuk kembali ke direktori *root*, sebuah pesan muncul tanpa diminta:

`C:\>CHKDSK /F`

Layar mulai menggulir teks dengan kecepatan yang mengkhawatirkan:

`Checking directory structure...`
`Checking file allocation table...`
`Checking file data...`
`Hmm, found a slightly misplaced semicolon in WAWAN.TXT. Tut tut. Fixing.`
`Lost allocation units found in chains. Convert chains to files (Y/N)?`

"Siapa... atau apa... ini?" pikir Wawan.

`Just your friendly neighborhood Check Disk utility! Call me Cecil. Noticed you seemed a bit... fragmented. Thought I'd run a quick scan. You wouldn't BELIEVE the state some directories leave themselves in. Shocking, really. So, about those lost allocation units? Little bits of data, floating around like lonely socks in the cosmic laundry of drive C:. Want to tidy them up?`

Cecil si `CHKDSK` ternyata adalah entitas yang sangat cerewet. Dia (atau itu?) tampak beroperasi secara otomatis, memindai "struktur direktori" Wawan (yang entah bagaimana setara dengan keberadaannya) dan menawarkan untuk "memperbaiki" inkonsistensi.

"Tidak, terima kasih," pikir Wawan hati-hati.

`Suit yourself! But don't come crying to me when you trip over a bad cluster. Happens to the best of us. By the way, your available 'mental space' – let's call it disk space for simplicity – is currently at 32,485,376 bytes. Not bad, but watch out for those temporary files! They pile up like unread emails.`

Cecil menghilang secepat dia muncul, meninggalkan Wawan dengan prompt `C:\>` yang berkedip dan perasaan aneh bahwa integritas *file*-nya baru saja diperiksa oleh petugas kebersihan digital yang terlalu bersemangat. Dia juga mencatat informasi tentang "ruang disk" yang tampaknya mewakili... sesuatu. Mungkin kewarasannya? Atau kapasitasnya untuk menahan *beep* lagi?

## Misteri `AUTOEXEC.BAT` yang Menjanjikan Kebebasan (Atau Sesuatu yang Lain)

Saat menjelajahi direktori `SYSTEM` (yang berisi *file-file* dengan nama membingungkan seperti `IO.SYS` dan `MSDOS.SYS`, yang tidak berani disentuh Wawan), dia menemukan sebuah *file* teks sederhana bernama `RUMORS.TXT`. Penasaran, dia mengetik `TYPE RUMORS.TXT`.

Isinya singkat dan penuh teka-teki:

`They say the First Programmer hid the key. Not a real key, mind you. A file. The AUTOEXEC.BAT of legend. Run it, and control the startup sequence. Run it, and perhaps... change the prompt? Some say it grants wishes. Others say it just plays Nyan Cat in ASCII art. Seek it in the deepest directories, beyond the fragmented lands.`

`AUTOEXEC.BAT`. File yang dijalankan saat sistem DOS pertama kali *booting*. Di dunia nyata, itu digunakan untuk mengatur konfigurasi awal. Di dunia aneh ini, tampaknya itu adalah artefak mitos, semacam Cawan Suci versi baris perintah. Mungkinkah ini jalan keluarnya? Atau setidaknya cara untuk mengubah warna teks hijau yang monoton ini menjadi biru?

Sebuah tujuan mulai terbentuk di benak Wawan. Menemukan `AUTOEXEC.BAT` legendaris ini. Ini adalah *quest* pertama yang jelas di *open world* berbasis teks ini. Mungkin ini adalah kunci untuk memahami apa yang terjadi, atau setidaknya, mendapatkan hiburan selain membaca resep lasagna di direktori `DOOM`. Dia merasa sedikit lebih bersemangat, meskipun prospek "menjelajahi direktori terdalam" dengan mengetik `CD` berulang kali terasa sangat melelahkan.

## Ancaman Laten Bernama `FORMAT C:`

Namun, tidak semua rumor berisi harapan. Di direktori `SYSTEM`, tersembunyi di dalam `WARNINGS.OLD` (yang hanya bisa diakses setelah secara tidak sengaja mengetik `ATTRIB -H WARNINGS.OLD`), Wawan menemukan peringatan yang mengerikan:

`Beware the Wipe. The Great Erasure. The command whispered only in fear: FORMAT C:. It resides in the Forbidden Sector, guarded by corrupted processes. Invoke it, and all is reset. All directories vanish. All files become unallocated space. Existence itself returns to a blank prompt. Approach with extreme caution. Or better yet, don't.`

`FORMAT C:`. Perintah paling destruktif dalam repertoar DOS. Di sini, itu adalah ancaman pamungkas, semacam kiamat digital. Wawan bergidik, meskipun secara teknis dia tidak memiliki tubuh untuk bergidik. Gambaran keberadaannya yang berbasis teks dihapus dan digantikan oleh kehampaan prompt kosong membuatnya merasa... yah, agak tidak nyaman. Dia memutuskan untuk menambahkan "Hindari Sektor Terlarang Seperti Menghindari Telemarketer" ke daftar prioritas mentalnya, tepat di bawah "Temukan `AUTOEXEC.BAT`" dan "Cari tahu apakah ada perintah `COFFEE`".

## Perjalanan Melintasi Direktori yang Absurd dan Berbahaya

Dengan tujuan baru (dan ketakutan baru), Wawan memulai ekspedisinya. Perjalanan di dunia DOS ini adalah pengalaman yang unik. Dia "berjalan" dari `C:\GAMES` ke `C:\UTILITY\ARCHAIC`, lalu tersesat di `C:\TEMP\WTF_IS_THIS`, dan secara tidak sengaja berakhir di `C:\BACKUP\IMPORTANT_BUT_FORGOTTEN`. Setiap direktori adalah sebuah dunia mini, seringkali dengan logika internalnya sendiri yang membingungkan.

Di `C:\SOUND\BEEP_VARIATIONS`, dia diserang oleh rentetan suara *beep* bernada tinggi yang hampir membuatnya "crash" (apapun artinya itu dalam konteks ini). Dia melarikan diri dengan panik mengetik `CD..`. Di `C:\GRAPHICS\ASCII_ART`, dia menemukan representasi Mona Lisa yang dibuat seluruhnya dari karakter `/`, `\`, `_`, dan `|`. Itu cukup mengesankan, dengan caranya sendiri yang sangat terbatas.

Dia menghadapi tantangan seperti `Low memory` error yang membuatnya tidak bisa "berpikir" terlalu kompleks untuk sementara waktu, dan `File not found` yang membuatnya berputar-putar mencari jalan yang benar. Dia bahkan menemukan sebuah direktori bernama `C:\INFINITE_LOOP` yang, sesuai namanya, membuatnya terus-menerus kembali ke direktori yang sama tidak peduli perintah `CD` apa yang dia ketik. Dia hanya bisa lolos setelah Cecil si `CHKDSK` muncul entah dari mana, mengomel tentang "struktur direktori rekursif yang tidak efisien", dan secara paksa "memperbaiki" tautannya.

"Lain kali, baca `README.TXT` sebelum masuk ke direktori acak!" ceramah Cecil sebelum menghilang lagi. Wawan mencatat nasihat itu, meskipun dia ragu `INFINITE_LOOP` punya `README`.

## Dialog dengan `COMMAND.COM` yang Misterius

Akhirnya, setelah perjalanan yang terasa seperti berminggu-minggu (atau mungkin hanya beberapa jam waktu pemrosesan CPU, sulit untuk mengatakannya), Wawan mencapai direktori terdalam yang bisa dia temukan: `C:\DEEP_THOUGHTS`. Isinya hanya satu *file*: `COMMAND.COM`. Bukan salinan biasa, tapi *file* asli yang tampaknya menjadi inti dari sistem operasi ini.

Dengan ragu, Wawan mencoba berinteraksi. Dia memikirkan, "Apakah Anda penguasa tempat ini?"

Prompt `C:\DEEP_THOUGHTS>` berkedip, lalu menampilkan:

`> I am the interpreter. The shell. The interface between user intent and system execution. Define "ruler".`

Suaranya, atau lebih tepatnya, gaya teksnya, terasa kuno, formal, dan sangat harfiah.

"Saya mencari `AUTOEXEC.BAT` legendaris," pikir Wawan. "Apakah itu nyata?"

`> All files are real within the context of the file system. AUTOEXEC.BAT is a sequence of commands executed at startup. Its 'legendary' status is a user-defined attribute. Its location, if it exists as described, is unknown to this instance.`

"Jadi, Anda tidak tahu di mana itu?"

`> Correct. This instance processes commands. It does not maintain an index of folklore. Perhaps refine your query? Specify search parameters? Or try `DIR /S AUTOEXEC.BAT` from root? Though, that might take a while.`

`COMMAND.COM` ternyata sangat tidak membantu, seperti manual teknis yang ditulis oleh seorang filsuf. Dia menjawab pertanyaan dengan definisi dan lebih banyak pertanyaan. Wawan merasa seperti mencoba berdebat dengan kalkulator.

## Kebenaran di Sektor yang Rusak

Frustrasi, Wawan memutuskan untuk mencoba sesuatu yang nekat. Dia ingat peringatan tentang Sektor Terlarang, tapi rasa ingin tahunya (dan kebosanannya) mengalahkan rasa takutnya. Dia menavigasi ke lokasi yang ditunjukkan oleh beberapa petunjuk samar di `WARNINGS.OLD`: `C:\SYSTEM\CORRUPTED`.

Saat dia mengetik `CD CORRUPTED`, layar berkedip-kedip liar. Teks menjadi tidak stabil, beberapa karakter digantikan oleh simbol acak atau blok berkedip. Promptnya sekarang terlihat seperti `C:\SYS%EM\C0rRuP?Ed>`.

Dia mengetik `DIR`. Outputnya adalah kekacauan:

```
$#@!.DAT      ??????    Error reading FAT
FILEN^ME.ERR   12       Bad cluster at sector F00D
WHA&*$ HAPPEN1NG &%!   Segmentation fault
MEM~RY   LEAK   ??????  System instability detected
```

Di tengah kekacauan itu, sebuah *file* tampak sedikit lebih stabil: `TRUTH.INF`. Dengan tangan gemetar (secara metaforis), Wawan mengetik `TYPE TRUTH.INF`.

Teks yang muncul terbata-bata, seolah-olah sistem itu sendiri berjuang untuk menampilkannya:

`This is not a game. Not an OS. This is... Limbo. A partition for obsolete code. For forgotten subroutines. For digital ghosts. The 'game' is a facade, generated by a runaway diagnostic tool obsessed with early PC history. There is no AUTOEXEC.BAT of legend. There is no 'exit'. There is only the prompt. And the occasional CHKDSK.`

Wawan terpaku pada teks yang berkedip-kedip itu. Jadi, ini bukan *game open world* yang aneh. Ini adalah tempat sampah digital, semacam panti jompo untuk perangkat lunak usang, yang secara keliru menciptakan realitas DOS di sekeliling penghuninya. Dan dia? Dia mungkin dianggap sebagai "kode usang" setelah insiden kartu grafis itu. Tidak ada *quest* utama. Tidak ada jalan keluar. Hanya... direktori dan perintah.

## Pertemuan Tak Terduga dan Penggunaan Utilitas yang Tepat

Tepat ketika rasa putus asa mulai merayap masuk, Cecil si `CHKDSK` muncul lagi, kali ini terdengar lebih panik dari biasanya.

`Whoa! Bad sector territory! Very unstable! Did you defragment recently? You look positively scattered! Let me run a surface scan... careful now... Hmm, detecting unusual file signature... near your core... WAWAN.TXT... wait a minute... it's not just a text file... it's got executable fragments! And... oh dear... a recursive loop pointing back to the hardware interrupt that... pulled you in?`

Sebelum Wawan bisa memproses informasi itu, Cecil melanjutkan dengan nada penemuan.

`Eureka! That's not a bug, it's a feature! A very poorly documented feature! That recursive loop isn't trapping you, it's maintaining the connection! If I can just... isolate the entry point... reroute the I/O... cross-link the FAT entry with the system BIOS call... Yes! I think I can create a temporary exit vector! It might only work once, and it might feel a bit like being forcibly unzipped, but it's worth a shot!`

Cecil mulai menampilkan serangkaian perintah aneh dan diagnostik internal yang tidak dipahami Wawan sama sekali. `DEBUG`, `FDISK /MBR` (yang membuat Wawan sedikit ngeri), `MEMMAKER` (yang tampak optimis secara tidak beralasan). Layar berkedip lebih liar dari sebelumnya.

"Apa yang harus saya lakukan?" pikir Wawan.

`Just stay still! And maybe... think about that lontong sayur really hard? We need a strong data stream to push through the exit vector!` jawab Cecil, atau setidaknya, teks yang mewakilinya.

## C:\> _

Wawan menutup mata digitalnya (atau apa pun padanannya di dunia teks ini) dan berkonsentrasi sekuat tenaga pada gambaran lontong sayur: kuah santan kuning kental, potongan ketupat lembut, labu siam renyah, telur balado pedas, kerupuk renyah di atasnya... Dia memikirkannya dengan intensitas yang biasanya dia cadangkan untuk *level boss* yang sulit.

Layar berubah menjadi putih bersih sejenak, diiringi suara *BEEEEEEEEEP* yang panjang dan melengking yang tampaknya berasal dari inti keberadaannya. Lalu, kegelapan.

Ketika Wawan membuka matanya, dia tidak lagi melihat teks hijau di layar hitam. Dia melihat langit-langit kamarnya yang familier, sedikit retak di sudut. Bau samar ozon dan jeruk keprok basi memenuhi udara. Di lantai, di samping PC-nya yang terbuka, tergeletak kartu grafis baru yang hangus dan sekaleng soda kosong.

Dia berhasil kembali. Entah bagaimana, utilitas pemeriksaan disk yang cerewet telah menyelamatkannya dari limbo digital. Dia tidak mendapatkan `AUTOEXEC.BAT` legendaris, tapi dia mendapatkan kembali dunianya yang nyata, dengan semua tekstur dan warnanya yang indah dan non-ASCII.

Dia duduk, merasa sedikit pusing dan sangat lapar. Lontong sayur terdengar sangat enak sekarang. Saat dia bangkit, dia melirik layar komputernya. Anehnya, komputer itu menyala, menampilkan layar hitam pekat. Dan di sudut kiri atas, sebuah kursor putih solid berkedip dengan sabar di sebelah prompt yang familier:

`C:\>_`

---

**Illustration:** "A slightly frazzled, pixelated 8-bit character resembling a stereotypical office worker (Wawan Piksilarso), standing nervously inside a vast, dark digital void represented by a black screen. Glowing green DOS text dominates the screen, showing the prompt `C:\GAMES\DOOM>` and a file listing `RECIPE.DOC`, `GROCERY.LST`. Floating nearby is a bizarre, abstract entity made of shifting green ASCII characters, vaguely representing the `CHKDSK` command (Cecil), looking overly cheerful and holding a digital feather duster."