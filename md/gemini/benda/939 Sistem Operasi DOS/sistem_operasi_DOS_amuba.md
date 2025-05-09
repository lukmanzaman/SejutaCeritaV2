# Perintah Makan Malam Dalam Struktur Direktori

Bachtiar Purnomo adalah seorang pria yang hidup dalam zona waktu yang sedikit bergeser dari mayoritas populasi. Bukan karena ia seorang penjelajah waktu, meskipun kadang ia berharap demikian agar bisa kembali ke masa kejayaan prosesor 80286, tetapi karena dunianya secara eksklusif berjalan di atas fondasi kokoh bernama Disk Operating System, atau DOS. Di era *smartphone* yang bisa memesan pizza dengan kedipan mata dan *smartwatch* yang bisa memprediksi cuaca lebih akurat daripada dukun lokal, Bachtiar masih memulai harinya dengan bunyi *beep* khas POST (Power-On Self Test) dari komputernya yang, sejujurnya, lebih mirip tumpukan besi tua yang secara ajaib masih berfungsi.

Komputer kesayangannya, sebuah rakitan mandiri yang intinya adalah Pentium II yang dipaksa bekerja lembur jauh melewati masa pensiunnya, berdiri megah di sudut kamar kerjanya. Monitor CRT tabung yang memancarkan cahaya hijau fosfor lembut menerangi tumpukan disket 3.5 inci berbagai warna, buku manual `MS-DOS 6.22` yang sampulnya sudah lecek dan penuh coretan, serta kaleng biskuit kosong yang kini berfungsi sebagai tempat menyimpan *jumper* dan sekrup cadangan. Bagi Bachtiar, antarmuka grafis (GUI) adalah bentuk penghinaan terhadap efisiensi. Mengklik ikon adalah untuk mereka yang jarinya terlalu malas mengetik `COPY A:\*.* C:\KERJAAN`. Menjalankan `CHKDSK /F` di akhir pekan adalah ritual yang menenangkan jiwa, setara dengan yoga bagi orang lain.

## Insiden di Batas Kompatibilitas

Suatu Selasa pagi yang cerah, atau setidaknya secerah yang bisa ditampilkan oleh monitor CRT Bachtiar, terjadi sebuah peristiwa yang akan mengguncang fondasi dunia DOS-nya. Keponakannya, seorang remaja bernama Dimas yang berkomunikasi nyaris sepenuhnya melalui emoji dan singkatan internet yang membingungkan, secara misterius berhasil menyalin sebuah folder bernama `SIM_BIO_ULTRA_HD.zip` ke dalam direktori `C:\TAMU` di komputer Bachtiar saat kunjungan terakhirnya. Bachtiar, yang biasanya sangat waspada terhadap file-file asing (ia menganggap file `.EXE` yang tidak ia kompilasi sendiri sebagai potensi agen mata-mata asing), hari itu merasa sedikit... ingin tahu.

Nama file itu menggoda. "Simulasi Biologi Ultra HD". Terdengar canggih. Mungkin ini bisa dijalankan di DOS? Tentu saja bisa, pikir Bachtiar dengan optimisme naif seorang puritan teknologi. Ia mengekstrak file zip tersebut (menggunakan `PKUNZIP` versi *shareware* dari tahun 1994, tentu saja) dan menemukan sebuah file `.EXE` bernama `AMOEBATRON_9000.EXE`. Ukurannya mencurigakan, hampir 5 megabyte. Itu lebih besar dari seluruh sistem operasi DOS itu sendiri!

"Hmph, pasti banyak grafik tidak berguna," gumam Bachtiar. Ia mencoba menjalankannya langsung. Layar menjadi hitam, kursor berkedip-kedip penuh harap selama beberapa detik, lalu kembali ke *prompt* `C:\>`. Tidak terjadi apa-apa.

"Kurang memori, mungkin," pikirnya. Ia mulai mengetik serangkaian perintah untuk mengoptimalkan memori konvensional, membebaskan *upper memory block*, dan mengedit `CONFIG.SYS` serta `AUTOEXEC.BAT` dengan semangat seorang ahli bedah saraf yang sedang melakukan operasi rumit. Ia bahkan mencoba menjalankannya melalui sebuah *emulator* DOS yang ia temukan di disket bonus majalah komputer lawas, bernama `DOSBoxWannabe 0.1 alpha`.

Kali ini, ada reaksi. Layar berkedip liar dengan warna-warna aneh yang belum pernah dihasilkan monitor CRT-nya. Speaker PC mengeluarkan serangkaian bunyi *beep* yang tidak harmonis, seperti sekumpulan robot kecil sedang bertengkar soal siapa yang giliran mengisi daya. Lalu, hening. Komputer itu *restart* sendiri.

Setelah proses *booting* yang terasa lebih lama dari biasanya, *prompt* `C:\>` muncul kembali. Bachtiar menghela napas lega. "Program sampah modern," gerutunya, sambil mengetik `DEL C:\TAMU\AMOEBATRON\*.* /Y` dengan penuh kepuasan. Seharusnya, itulah akhir dari cerita. Namun, alam semesta, atau setidaknya bagian kecil darinya yang bersemayam di dalam *hard drive* Seagate 4GB milik Bachtiar, punya rencana lain.

## Keanehan di Sistem Berkas

Beberapa hari kemudian, Bachtiar mulai merasakan ada yang tidak beres. Bukan jenis ketidakberesan yang jelas seperti layar biru kematian (atau dalam kasusnya, layar hitam dengan pesan teks putih kematian), melainkan serangkaian anomali kecil yang mengganggu.

Pertama, saat ia mencoba mengakses direktori andalannya, `C:\KERJAAN\PENTING`, perintah `DIR` hanya menampilkan sebagian kecil dari file yang seharusnya ada di sana. File `LAPORAN_KEUANGAN_BULANAN_FINAL_REVISI_3_FIX.DOC` yang sangat krusial (dibuat menggunakan `WordPerfect 5.1 for DOS`, tentu saja) lenyap begitu saja. Sebagai gantinya, ada file aneh bernama `MAKAN.YUM`.

"Makan.yum?" Bachtiar mengerutkan kening. "Perintah apa ini? Virus?"

Ia segera menjalankan antivirus andalannya, sebuah program bernama `VIRUSCAN_TERMINATOR_2000` yang terakhir diupdate tahun 1999. Setelah proses *scanning* yang memakan waktu hampir sepuluh menit (sebuah keabadian dalam waktu DOS), program itu dengan bangga melaporkan: "Tidak ditemukan virus. Sistem Anda 100% bersih dan siap untuk tugas berikutnya! Selamat bekerja!"

Bachtiar merasa sedikit lebih tenang, namun tetap curiga. Ia mencoba mencari file yang hilang menggunakan perintah `FIND`. Tidak ada hasil. Ia lalu memeriksa *free space* di *hard drive* menggunakan `CHKDSK`. Hasilnya membuatnya terbelalak. Ruang kosongnya berkurang hampir 100 megabyte sejak kemarin. Padahal ia tidak menginstal atau menyalin apapun.

Selama beberapa hari berikutnya, keanehan semakin menjadi-jadi. File-file di direktori lain mulai menghilang secara acak. Beberapa direktori berganti nama menjadi rangkaian karakter aneh seperti `C:\GBLRGH` atau `C:\NOMNOM`. File-file baru mulai muncul di berbagai tempat, dengan nama-nama seperti `MEMBELAH.001`, `MEMBELAH.002`, `DUPLIKAT_DIRIKU.TMP`, dan yang paling sering, `BAIK.AMO`. File `BAIK.AMO` ini ukurannya bervariasi, kadang hanya beberapa byte, kadang membengkak hingga puluhan megabyte. Ketika Bachtiar mencoba membukanya dengan editor teks `EDIT.COM`, isinya hanyalah tumpukan karakter acak yang tampak seperti kode mesin yang sedang mabuk berat.

Puncaknya adalah ketika ia mendapatkan pesan error yang tidak biasa. Saat mencoba menjalankan program *spreadsheet* favoritnya (`Lotus 1-2-3`), alih-alih pesan "File not found" yang familiar, layar menampilkan: "Bad command or file name... or perhaps just feeling a bit peckish?".

"Peckish? Lapar?" Bachtiar menggaruk kepalanya yang mulai terasa gatal. "Komputerku tidak mungkin lapar. Ini mesin. Logika murni. Kecuali..." Ia teringat insiden dengan `AMOEBATRON_9000.EXE`. Mungkinkah program itu meninggalkan sesuatu? Semacam... sisa digital?

## Diagnosa Gaya Zaman Batu

Bachtiar memutuskan ini saatnya mengeluarkan senjata pamungkas. Ia membuka lemari besinya (yang sebenarnya hanya laci meja yang terkunci) dan mengeluarkan sebuah kotak disket berwarna krem bertuliskan "UTILITAS SUPER CANGGIH - JANGAN DISENTUH!". Di dalamnya terdapat harta karun berupa program-program diagnostik dan perbaikan DOS yang paling obskur dan kuat dari era keemasannya.

Ia mencoba `Norton Disk Doctor`. Program itu berjalan, menganalisa setiap sektor *hard drive* dengan grafis teks yang memukau (pada masanya), lalu melaporkan bahwa struktur file "agak tidak konvensional" tetapi "secara teknis masih berfungsi". Ia mencoba `PC Tools Deluxe`. Hasilnya mirip, menyebutkan adanya "aktivitas fragmentasi yang sangat dinamis dan sedikit anarkis".

Merasa frustrasi, Bachtiar kembali ke perintah dasar. Ia menjalankan `DEFRAG` dengan harapan merapikan kembali kekacauan itu. Proses defragmentasi berjalan sangat lambat, peta cluster di layar menunjukkan blok-blok data bergerak liar seperti semut yang sarangnya disiram air panas. Beberapa kali, proses itu berhenti sendiri dengan pesan "Error: Cluster map seems to be... replicating?".

Ia mencoba perintah `ATTRIB` untuk melihat atribut file-file aneh itu. Kebanyakan `BAIK.AMO` memiliki atribut *Hidden* dan *System*, seolah-olah mereka adalah bagian penting dari sistem operasi. Ia mencoba menghapusnya dengan `DEL BAIK.AMO /F /A:HS`. Perintah itu sepertinya berhasil, tapi beberapa menit kemudian, file-file itu muncul lagi, kadang dalam jumlah lebih banyak.

Komputer mulai mengeluarkan bunyi *beep* aneh secara berkala. Bukan *beep* error biasa, tapi pola ritmis yang ganjil. Bip... bip bip... bip... Bip... bip... Bip bip bip... Bachtiar, yang kebetulan seorang penggemar radio amatir di masa mudanya, menyadari pola itu mirip kode Morse. Setelah mencatat dan menerjemahkannya dengan susah payah, pesannya adalah: `L-A-P-A-R`.

"Ini tidak mungkin," gumam Bachtiar. "Aku pasti mulai gila."

## Konsultasi di Pusat Kearifan Lokal

Merasa buntu dan sedikit ketakutan (meskipun ia tidak akan pernah mengakuinya), Bachtiar memutuskan untuk mencari perspektif lain. Ia pergi ke tempat pelarian favoritnya: Warung Kopi Pak Slamet. Pak Slamet, pemilik warung yang bijaksana dan selalu tersenyum (mungkin karena terlalu banyak menghirup aroma kopi), adalah pendengar setia keluh kesah Bachtiar tentang dunia digital yang semakin tidak ia pahami.

"Pak Slamet," Bachtiar memulai sambil menyeruput kopi hitamnya yang kental, "Komputer saya... aneh."

Pak Slamet mengangguk penuh pengertian, seperti biasa. "Aneh bagaimana, Mas Bachtiar? Perlu di-install ulang Windows-nya?"

"Bukan Windows, Pak! Ini DOS!" sergah Bachtiar, sedikit tersinggung. "Masalahnya... ada 'sesuatu' di dalam *hard disk* saya. Dia makan file. Dia bikin file baru sendiri. Dia... lapar."

Pak Slamet manggut-manggut lagi, kali ini sambil mengelap meja dengan lap yang warnanya ambigu. "Oh, kayak piaraan gitu ya, Mas?"

"Piaraan?" Bachtiar mengerutkan dahi. "Ini program komputer, Pak. Kode. Bukan kucing."

"Ya tapi kan sama aja, Mas," kata Pak Slamet dengan logika sederhananya yang kadang brilian. "Kalau ada makhluk di rumah kita, entah itu kucing, ayam, atau program komputer yang lapar, kan harus diurus. Coba dikasih makan aja, Mas. Siapa tahu jadi jinak."

"Dikasih makan?" Bachtiar terdiam. Ide itu terdengar sangat konyol. Bagaimana cara memberi makan program komputer? Dengan disket rasa ayam goreng? Tapi kemudian ia teringat disket-disket tua di lemarinya. Ada satu disket yang sangat istimewa, yang ia simpan entah kenapa. Disket berwarna ungu neon, hadiah dari pameran komputer tahun 1992, berisi sebuah program *screensaver* aneh bernama `DIGI-PET: FEED THE BLOB!`. Program itu menampilkan sebuah gumpalan pixel berwarna hijau yang akan membesar jika 'diberi makan' dengan menekan tombol spasi.

Sebuah ide gila mulai terbentuk di benak Bachtiar.

## Eksperimen Memberi Makan Gumpalan Digital

Kembali ke kamarnya, Bachtiar memasukkan disket ungu neon itu ke dalam *floppy drive* dengan tangan sedikit gemetar. Bunyi *drive* berputar dan membaca data terasa seperti musik di telinganya. Ia menyalin program `FEEDBLOB.EXE` ke *hard drive*, ke dalam direktori `C:\EKSPERIMEN`.

Ia ragu sejenak. Apakah ini akan berhasil? Atau hanya akan membuat keadaan semakin buruk? Tapi pesan `L-A-P-A-R` itu terus terngiang. Dengan tekad bulat, ia mengetik `C:\EKSPERIMEN\FEEDBLOB.EXE` dan menekan Enter.

Tidak terjadi apa-apa di layar. Tidak ada gumpalan hijau, tidak ada permintaan menekan spasi. Tapi sesuatu yang lain terjadi. Bunyi *beep* aneh dari speaker PC berhenti total. Dan ketika Bachtiar memeriksa direktori `C:\KERJAAN\PENTING`, ia melihat sesuatu yang luar biasa. File `LAPORAN_KEUANGAN_BULANAN_FINAL_REVISI_3_FIX.DOC` yang hilang itu... kembali! Utuh, tidak kurang satu byte pun. Di sebelahnya, ada file baru: `TERIMA.KSH`.

Bachtiar ternganga. Program *screensaver* kuno itu entah bagaimana 'memuaskan' entitas digital di komputernya. Ia mencoba lagi. Kali ini, ia membuat sebuah file teks kosong bernama `MAKANAN.TXT` di direktori `C:\EKSPERIMEN`. Lalu ia menjalankan `FEEDBLOB.EXE` lagi. File `MAKANAN.TXT` menghilang, dan *free space* di *hard drive* bertambah sedikit. Sebagai gantinya, muncul file `LAGI.DNG`.

"Jadi... dia benar-benar makan?" Bachtiar merasa seperti Dr. Frankenstein yang baru saja berhasil menghidupkan monsternya, hanya saja monsternya adalah gumpalan data tak berbentuk yang tinggal di *hard drive*-nya dan berkomunikasi melalui nama file.

Selama beberapa hari berikutnya, Bachtiar melakukan serangkaian eksperimen yang semakin absurd. Ia menemukan bahwa 'Amoeba-DOS' (nama yang ia berikan pada entitas itu) tampaknya menyukai file-file teks (`.TXT`, `.DOC`, `.BAT`) dan membenci file gambar (`.BMP`, `.PCX`). Ia juga sangat tidak suka dengan file kompresi (`.ZIP`, `.ARJ`). Jika 'diberi makan' file kompresi, komputer akan mengeluarkan bunyi *beep* protes yang melengking dan beberapa file acak akan terhapus sebagai 'hukuman'.

Bachtiar mulai 'menggembalakan' Amoeba-DOS. Ia membuat direktori khusus bernama `C:\KANDANG_AMUBA` dan secara rutin memindahkan file-file sampah atau duplikat ke sana menggunakan perintah `MOVE`. Lalu ia akan menjalankan `FEEDBLOB.EXE` untuk 'memberi tahu' amuba bahwa makanan sudah siap. Anehnya, strategi ini berhasil. Aktivitas aneh di direktori lain berhenti. File-file pentingnya aman. Amoeba-DOS tampak 'puas' tinggal di kandangnya dan memakan apa yang disediakan.

Ia bahkan menemukan (setelah secara tidak sengaja salah mengetik perintah) bahwa menjalankan `CHKDSK C:\KANDANG_AMUBA /F` memiliki efek menenangkan pada amuba, mirip seperti mengelus-elus kucing. Sementara menjalankan `DEFRAG` di direktori itu membuatnya 'bersemangat', ditandai dengan munculnya banyak file kecil bernama `HORE.!!!`.

Salah satu penemuan paling aneh adalah ketika Bachtiar mencoba memberikan file berisi puisi-puisi jelek yang ia tulis di masa muda (disimpan di `C:\RAHASIA\PUISI_PAYAH.TXT`). Amoeba-DOS tidak hanya 'memakannya' dengan cepat, tapi juga menghasilkan sebuah file baru bernama `INDAH.SKL`, yang berisi variasi acak dari kata-kata dalam puisi tersebut, seolah-olah mencoba mengapresiasi (atau mengejek) karya sastra Bachtiar.

## Hidup Berdampingan dengan Peliharaan Digital

Kehidupan Bachtiar Purnomo menemukan ritme baru yang aneh. Pagi hari dimulai dengan memeriksa `C:\KANDANG_AMUBA`, memastikan 'peliharaan' digitalnya tidak kelaparan atau mencoba 'kabur' ke direktori sistem. Ia sekarang rutin mengunduh (menggunakan koneksi *dial-up* yang menyakitkan lambatnya) arsip *mailing list* lama atau *log file* server yang sudah tidak berguna, menyimpannya sebagai `.TXT`, dan memberikannya sebagai 'santapan' untuk Amoeba-DOS.

Ia bahkan menyimpan disket ungu neon berisi `FEEDBLOB.EXE` itu di tempat yang aman, melabelinya ulang menjadi "PAKAN DARURAT". File itu, yang tadinya hanya *screensaver* iseng, kini menjadi alat komunikasi vital antara dirinya dan penghuni tak kasat mata di komputernya. Sebuah detail kecil dari masa lalu yang ternyata memegang kunci untuk mengatasi kekacauan digital masa kini. Fokusnya yang semula adalah membasmi 'virus' kini bergeser menjadi merawat 'makhluk' ini.

Di Warung Kopi Pak Slamet, Bachtiar tidak lagi mengeluh. Ia malah berbagi tips.

"Pak Slamet tahu tidak," katanya suatu sore, "Ternyata amuba digital saya itu tidak suka data terkompresi. Sensitif pencernaannya."

Pak Slamet mengangguk-angguk sambil menuang kopi. "Oh ya? Kalau ayam saya malah suka dedak dicampur sisa nasi kemarin, Mas. Mungkin beda selera ya, makhluk digital sama makhluk kandang."

Bachtiar tersenyum tipis. Mungkin dunia tidak sepenuhnya meninggalkannya. Mungkin hanya saja ia menemukan cara unik untuk berinteraksi dengannya, melalui baris perintah, file teks berisi puisi jelek, dan seekor amuba digital yang tinggal di dalam *hard drive* Pentium II miliknya, yang sesekali memberitahunya kalau ia lapar atau sekadar ingin mengatakan `HORE.!!!`. Hidup di dunia DOS ternyata tidak membosankan sama sekali.

---
**Illustration:** "An old, beige Pentium II computer tower with a CRT monitor displaying a green text DOS prompt `C:\KANDANG_AMUBA>`. Beside the computer sits a middle-aged man with glasses (Bachtiar), looking slightly bewildered but content, holding a neon purple 3.5-inch floppy disk labeled 'PAKAN DARURAT'. On the computer screen, instead of normal text, there's a file list showing nonsensical filenames like `MAKAN.YUM`, `MEMBELAH.001`, `BAIK.AMO`, `TERIMA.KSH`, and `HORE.!!!`. A subtle, translucent, amoeba-like digital shape seems to faintly overlay the text on the screen. Style: Whimsical, slightly absurd cartoonish realism, reminiscent of 90s tech illustrations but with a humorous twist."