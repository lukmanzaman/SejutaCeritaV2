# Operasi Kedelai Berbasis Perintah Baris

## Dentuman Pagi di Direktorat Fermentasi

Pagi di kantor Direktorat Jenderal Fermentasi Kedelai Berbasis Perintah Baris (DJFKBPB) selalu dimulai dengan simfoni yang unik. Bukan kicauan burung atau deru lalu lintas metropolitan, melainkan paduan suara ketukan ritmis kibor model M era IBM, dengungan monitor CRT yang beresonansi dengan frekuensi yang hanya bisa didengar oleh kelelawar dan pegawai golongan II/A yang kurang tidur, serta aroma khas – perpaduan antara ozon dari mesin fotokopi uzur, debu arsip berusia puluhan tahun, dan tentu saja, semerbak halus namun persisten dari fermentasi kedelai alias tempe.

Sugondo Pusponegoro, Staf Pelaksana Sub-Bagian Input Data Aroma dan Tekstur (SPSIADT), menyesap kopi paginya yang terasa seperti air bekas cucian kaus kaki yang direbus dengan sedikit optimisme palsu. Di mejanya, sebuah komputer beige legendaris merk ‘Kapal Keruk Turbo XT’ berdengung pelan, menampilkan *prompt* C:\> yang berkedip-kedip hipnotis pada layar monokrom hijaunya. Tugasnya hari ini, seperti hari-hari lainnya selama tujuh tahun terakhir, adalah memasukkan data sensori tempe dari berbagai pelosok nusantara ke dalam sistem mahakarya teknologi akhir abad ke-20: Basis Data Tempe Nasional Terintegrasi (BDTNETT), yang seluruhnya berjalan di atas sistem operasi MS-DOS 6.22.

"Sugondo!" Suara melengking Ibu Pertiwi Lestari Ningrum, Kepala Sub-Bagiannya, memecah keheningan relatif. Ibu Pertiwi adalah perwujudan birokrasi dalam bentuk manusia; rambut disasak tinggi menentang gravitasi, kacamata berbingkai tebal bertengger di hidung, dan selalu membawa map berisi formulir-formulir penting yang jumlah rangkapnya melampaui logika akal sehat. "Sudah kau `CHKDSK` drive D: tempat data spora kemarin? Laporan triwulanan Inspektorat Jenderal Fermentasi meminta validasi integritas data sebelum jam makan siang!"

Sugondo menghela napas panjang, nyaris tersedak aroma kopi paginya. "Sudah, Bu," jawabnya sambil mengetikkan `CHKDSK D: /F` dengan kecepatan yang hanya bisa dicapai melalui latihan bertahun-tahun dan kepasrahan total. Layar menampilkan serangkaian teks hijau yang bergerak cepat. "Hasilnya… `655360 bytes total disk space`, `51200 bytes in 3 hidden files`, `102400 bytes in 12 directories`, `486400 bytes in 345 user files`, `15360 bytes in bad sectors`... dan `102400 bytes available on disk`."

Ibu Pertiwi menyipitkan matanya. "Ada *bad sector*? Di sektor mana? Jangan-jangan itu data sampel tempe dari Wonosobo yang terkenal alot tapi gurih itu! Kalau hilang, bisa terjadi destabilisasi pasar tempe regional!"

"Tenang, Bu," Sugondo mencoba menenangkan, meskipun ia sendiri tidak yakin sektor mana yang rusak. Komputer ini lebih tua dari sebagian besar staf magang di kementerian sebelah. "Perintah `/F` sudah mencoba memperbaikinya. Mungkin hanya data log *error* printer dari tahun 1997, Bu."

Di sudut ruangan, dekat lemari besi tempat menyimpan disket-disket *backup* (yang beberapa di antaranya, rumornya, masih berukuran 8 inci), tampak tumpukan disket 3.5 inci yang lebih modern. Di antara disket-disket hitam dan biru standar, terselip satu disket berwarna ungu neon yang mencolok. Labelnya ditulis tangan dengan spidol permanen yang tintanya sudah agak pudar: "**SISTEM INTI TEMPE V.3.14 – JANGAN DIFORMAT!!! (SERIUS, JANGAN!!!)**". Sugondo sering melihatnya, menganggapnya sebagai salah satu keanehan kantor yang tak perlu dipertanyakan, seperti mesin faksimili yang kadang mengirim puisi cinta secara acak atau tanaman hias di lobi yang diam-diam berpindah tempat setiap malam Rabu Kliwon.

## Perintah yang Membekukan Darah (dan Tempe)

Rutinitas pagi berjalan seperti biasa, penuh dengan perintah `COPY`, `DIR`, `EDIT`, dan sesekali `DEL` untuk file-file sementara yang menggunung seperti tumpukan kedelai sebelum direbus. Sugondo sedang asyik mencoba menjalankan program visualisasi data tempe berbasis ASCII art (sebuah program legendaris bernama `TEMPEVIEW.EXE`) ketika tiba-tiba layar komputernya berkedip liar. Prompt C:\> menghilang, digantikan oleh pesan yang belum pernah ia lihat sebelumnya:

`FATAL ERROR: Ragi Kernel Integrity Compromised. System Halted.`
`Attempting Emergency Fermentation Protocol... Failed.`
`CODE: 0xDEADBEEF - Possible Soy String Corruption.`
`INSERT BOOT DISK AND PRESS ANY KEY WHEN READY (PREFERABLY F1)`

Sugondo membeku. Jantungnya berdebar lebih kencang daripada saat ia pertama kali berhasil menginstal driver mouse serial di Windows 3.1 dulu. Ini bukan sekadar *error* biasa. Ini adalah *crash* sistem total. Dan kata-kata "Ragi Kernel Integrity Compromised" terdengar sangat, sangat tidak baik dalam konteks DJFKBPB.

Ia mencoba menekan F1. Tidak ada respons. Ia menekan Enter. Tetap diam. Spasi? Juga tidak. Bahkan tombol ajaib Ctrl+Alt+Del yang biasanya menjadi solusi pamungkas untuk segala masalah komputer era itu pun tidak membuahkan hasil. Komputer Kapal Keruk Turbo XT miliknya kini tak lebih dari sebuah kotak beige mahal yang menampilkan pesan kiamat digital versi kedelai.

"Bu Pertiwi!" seru Sugondo, suaranya sedikit bergetar.

Ibu Pertiwi, yang sedang sibuk menstapler formulir pengajuan cuti tahunan rangkap delapan, mendongak. "Ada apa, Sugondo? Jangan bilang kau tak sengaja me-`FORMAT C:` lagi seperti bulan lalu?"

"Lebih buruk, Bu! Sistemnya… sistemnya *crash* total! Ada pesan tentang 'Ragi Kernel'!"

Wajah Ibu Pertiwi memucat pasi, kontras dengan warna lipstiknya yang merah menyala. "Ragi Kernel? Itu… itu kan inti dari BDTNETT! Tidak mungkin! Prosedur *backup* mingguan kan sudah dijalankan?"

Sugondo menelan ludah. "Seharusnya begitu, Bu. Tapi…"

Sebelum Sugondo sempat melanjutkan, komputer-komputer lain di ruangan itu mulai menunjukkan gejala serupa. Layar berkedip, menampilkan pesan *error* yang sama, atau bahkan hanya *blank screen* dengan kursor yang membeku. Kepanikan mulai menjalar seperti jamur Rhizopus oligosporus pada substrat kedelai yang hangat dan lembap.

"Panggil Djoko!" perintah Ibu Pertiwi, suaranya kini satu oktaf lebih tinggi. "Sekarang juga! Ini darurat tingkat fermentasi nasional!"

## Sang Pawang Disk Killer dan Teori Konspirasi Kedelai

Djoko "Disk Killer" Purnomo adalah sosok legendaris di DJFKBPB. Ia menjabat sebagai Teknisi Sistem Senior Satu-satunya, sebuah jabatan yang diciptakan khusus untuknya karena tidak ada orang lain yang mau (atau mampu) mengurus infrastruktur IT purba direktorat itu. Djoko memiliki penampilan yang eksentrik: rambut gondrong dikuncir kuda, kemeja batik lengan pendek yang warnanya selalu pudar, dan selalu membawa obeng multi-fungsi serta sekaleng semprotan kontak elektrik di saku celananya. Ia juga memiliki teori-teori aneh tentang hubungan antara medan elektromagnetik, fase bulan, dan kualitas fermentasi tempe.

Djoko tiba di ruangan SPSIADT dengan langkah santai, seolah dipanggil untuk memperbaiki *paper jam* di printer, bukan krisis eksistensial sistem data tempe nasional. Ia mengamati layar komputer Sugondo yang menampilkan pesan *error*.

"Hmm," gumamnya sambil menggaruk-garuk dagunya yang tidak bercukur. "Ragi Kernel Integrity Compromised. Kode 0xDEADBEEF. Ini jelas bukan *error* biasa, Mas Gondo."

"Kau tahu penyebabnya, Djoko?" tanya Ibu Pertiwi dengan nada mendesak.

Djoko menatap langit-langit sejenak, lalu ke arah tumpukan disket di sudut ruangan, sebelum akhirnya menjawab dengan nada serius. "Ada beberapa kemungkinan, Bu. Pertama, fluktuasi medan magnetik akibat badai matahari kemarin mengganggu paritas RAM di server utama kita, si 'FERMENTO-TRON 386'."

"Server utama?" Sugondo mengerutkan kening. "Bukankah server kita hanya PC 386 biasa yang ditaruh di lemari pendingin bekas menyimpan ragi?"

"Secara teknis, ya," sahut Djoko. "Tapi saya sudah melakukan beberapa *upgrade* spiritual. Kemungkinan kedua," lanjutnya, mengabaikan kebingungan Sugondo, "adalah interferensi dari frekuensi radio ilegal yang digunakan oleh pedagang tahu bulat di sekitar gedung ini. Sinyal mereka bisa mengacaukan *clock cycle* prosesor."

Ibu Pertiwi tampak semakin frustrasi. "Yang lebih masuk akal, Djoko!"

"Baiklah, baiklah," kata Djoko sambil mendekat ke komputer Sugondo. Ia mengeluarkan disket pembersih *head drive* dari sakunya. "Kemungkinan ketiga, dan ini yang paling saya curigai, adalah adanya sabotase. Mungkin ada pihak yang tidak senang dengan hegemoni tempe kita."

"Sabotase?" ulang Ibu Pertiwi, matanya membelalak. "Siapa yang mau menyabotase data tempe?"

Djoko mengangkat bahu secara teatrikal. "Bisa jadi sindikat produsen oncom internasional, Bu. Atau mungkin…," ia merendahkan suaranya, "ada `TEMPE.EXE` jenis baru yang menyusup. Virus Trojan Horse yang menyamar sebagai data tekstur tempe, tapi diam-diam menggerogoti Ragi Kernel dari dalam."

Teori Djoko yang semakin liar membuat Sugondo merasa pusing. Fokus kecurigaan kini mulai mengarah pada sang teknisi eksentrik itu sendiri. Mungkinkah Djoko, dengan pengetahuannya yang mendalam tentang sistem usang ini, sengaja menyebabkan kekacauan? Mungkin sebagai bentuk protes karena permintaannya untuk *upgrade* ke Pentium II selalu ditolak? Atau mungkin ia hanya bosan dan ingin sedikit 'bermain'? Ini adalah umpan yang sempurna; menyalahkan si aneh selalu lebih mudah.

"Djoko," kata Ibu Pertiwi dengan nada curiga, "kau yakin tidak ada hubungannya dengan 'eksperimen optimasi `AUTOEXEC.BAT`' yang kau lakukan semalam di ruang server?"

Djoko tampak tersinggung. "Bu Pertiwi, eksperimen saya murni untuk meningkatkan efisiensi akses data fermentasi sebesar 0.001%! Tidak mungkin menyebabkan kerusakan sebesar ini. Ini pasti ulah eksternal! Atau…," ia berhenti sejenak, "roh penunggu disket lama marah karena kita terlalu sering me-`RECOVER` file yang sudah dihapus."

## Eskalasi Menuju Krisis Ragi Nasional

Berita tentang lumpuhnya BDTNETT menyebar lebih cepat daripada spora jamur di udara lembap. Telepon di kantor DJFKBPB berdering tanpa henti. Para pengepul tempe di daerah mengeluh tidak bisa mengakses data kuota produksi harian. Lembaga riset pangan panik karena data historis varian tempe langka tidak bisa diakses. Bahkan redaksi "Koran Sore Spesialis Fermentasi" sudah mengirim wartawan investigasinya, seorang pria berkumis tebal bernama Pak Jenggot, yang kini mondar-mandir di lobi sambil mencoba mewawancarai pot tanaman hias.

Ibu Pertiwi Lestari Ningrum berada di ambang krisis syaraf. Ia mondar-mandir di ruangannya, mengeluarkan serangkaian memo internal yang semakin tidak koheren. Memo pertama memerintahkan semua staf untuk me-restart komputer mereka (tidak berguna). Memo kedua menginstruksikan pengecekan manual semua formulir input data tempe sejak tahun 1988 (tidak mungkin). Memo ketiga adalah permintaan resmi kepada Kementerian Komunikasi dan Informatika untuk memblokir semua frekuensi radio pedagang tahu bulat di radius lima kilometer dari gedung DJFKBPB (tidak masuk akal).

"Ini bencana!" ratap Ibu Pertiwi kepada Sugondo, yang dipanggil ke ruangannya untuk memberikan laporan kemajuan (yang nihil). "Jika data Ragi Kernel benar-benar rusak, seluruh sistem klasifikasi dan standardisasi tempe nasional bisa runtuh! Bisa terjadi anarki tempe! Bayangkan, tempe mendoan disamakan dengan tempe bacem! Tempe gembus dianggap setara dengan tempe semangit! Ini akhir dari peradaban berbasis kedelai seperti yang kita kenal!"

Sugondo hanya bisa mengangguk ngeri, membayangkan kekacauan di pasar-pasar tradisional di seluruh negeri. Di tengah kepanikan Ibu Pertiwi dan teori konspirasi Djoko, sebuah ingatan samar muncul di benak Sugondo. Sesuatu yang ia lihat setiap hari tapi tak pernah benar-benar perhatikan. Sesuatu yang berwarna... ungu.

Disket ungu neon di sudut ruangan. Dengan label "**JANGAN DIFORMAT!!! (SERIUS, JANGAN!!!)**".

Mungkinkah? Mungkinkah disket aneh itu adalah kuncinya? Itu tampak seperti harapan terakhir yang paling tidak masuk akal, yang justru membuatnya terasa sangat mungkin dalam logika absurd DJFKBPB.

## Perburuan Disket Ungu dan Kebenaran yang Mengejutkan

Dengan tekad baru yang didorong oleh keputusasaan dan sedikit kafein dari kopi pagi yang buruk, Sugondo bergegas kembali ke ruangannya. Tumpukan disket di sudut masih ada di sana, tidak tersentuh di tengah kekacauan. Ia mulai mengobrak-abrik tumpukan itu, mengabaikan debu dan bau apek khas penyimpanan data magnetik lawas. Disket hitam, disket biru, disket dengan label tulisan tangan yang memudar, disket berisi game `Prince of Persia` versi shareware, disket backup data entah apa dari tahun 1995...

Dan di sana dia. Berkilauan dengan warna ungu sintetik yang hampir menyakitkan mata di bawah lampu neon kantor yang redup. Disket "**SISTEM INTI TEMPE V.3.14 – JANGAN DIFORMAT!!! (SERIUS, JANGAN!!!)**".

Tepat ketika Sugondo meraih disket itu, Djoko muncul di pintu. Matanya tertuju pada disket ungu di tangan Sugondo.

"Jangan sentuh itu, Mas Gondo!" seru Djoko dengan nada panik yang tidak seperti biasanya. "Itu berbahaya! Bisa merusak matriks fermentasi lebih parah!"

"Berbahaya bagaimana?" tanya Sugondo, menggenggam disket itu erat-erat. Kecurigaannya pada Djoko kembali menguat. Mungkinkah Djoko tahu isi disket ini dan sengaja menyembunyikannya?

"Itu… itu berisi kode eksperimental! Belum stabil! Bisa menyebabkan *infinite loop* pada prosesor Zilog Z80 di sistem pengendali suhu fermentasi!" dalih Djoko, maju selangkah.

"Tapi sistem kita pakai Intel 80386, Djoko," bantah Sugondo, ingatannya pada spesifikasi komputer kantor tiba-tiba menjadi jernih.

Wajah Djoko memerah. "Eh, iya, maksud saya itu… Pokoknya berbahaya! Berikan padaku!" Djoko mencoba merebut disket itu. Terjadilah perebutan singkat yang sangat kikuk dan tidak heroik, melibatkan banyak gerakan menghindar yang canggung dan hampir menyenggol tumpukan formulir Ibu Pertiwi.

"HENTIKAN!" Suara Ibu Pertiwi menggelegar dari ambang pintu. Ia berdiri di sana, wajahnya tegang, memegang sebuah map berwarna merah jambu dengan label "SANGAT RAHASIA - PROSEDUR DARURAT `TEMPEGEDDON`".

Perebutan terhenti. Sugondo dan Djoko berdiri mematung, disket ungu masih berada di antara mereka.

Ibu Pertiwi berjalan mendekat, mengambil disket ungu itu dari tangan mereka. Ia menghela napas panjang. "Saya kira hari ini tidak akan pernah datang," gumamnya. "Djoko, kau benar. Disket ini memang berbahaya jika digunakan sembarangan. Tapi ini juga satu-satunya harapan kita."

Ia menatap Sugondo, lalu Djoko. "Kebenarannya adalah… krisis ini bukan disebabkan oleh badai matahari, frekuensi tahu bulat, atau virus `TEMPE.EXE`."

Ia membuka map merah jambu itu. Di dalamnya ada selembar kertas ketik yang sudah menguning, berisi satu baris perintah DOS.

"Penyebabnya," kata Ibu Pertiwi dengan suara pelan, nyaris berbisik, "adalah saya. Tadi pagi, saya mencoba menghapus file resep rahasia tempe bacem nenek saya dari direktori `C:\RAHASIA\PRIBADI` di server. Tapi karena terburu-buru oleh panggilan telepon dari Inspektorat, saya tidak sengaja mengetik `DELTREE /Y C:\BDTNETT\KERNEL\`."

Hening seketika. Sugondo dan Djoko saling pandang dengan ngeri. `DELTREE /Y`. Perintah paling mematikan di alam semesta DOS, yang bisa menghapus seluruh direktori beserta isinya tanpa konfirmasi. Ibu Pertiwi, dalam usahanya menghapus resep bacem, secara tidak sengaja telah melenyapkan jantung digital dari sistem data tempe nasional.

"Disket ungu ini," lanjut Ibu Pertiwi sambil mengangkat disket itu, "adalah *backup* Ragi Kernel orisinal, yang dibuat oleh pendiri DJFKBPB, almarhum Profesor Bambang Kedelai Suprapto. Beliau sangat paranoid, sekaligus eksentrik. Prosedur *restore*-nya... agak tidak konvensional."

Ia menunjukkan kertas dari map merah jambu itu. Instruksinya tertulis jelas:
1.  Masukkan Disket Ungu ke Drive A:.
2.  Restart komputer dalam mode `Safe Mode Command Prompt Only`.
3.  Ketik: `A:\INSTALL.BAT /OVERWRITE /FORCE /DENGAN_PERASAAN`
4.  Selama proses instalasi berjalan, WAJIB menyanyikan lagu "Bengawan Solo" versi keroncong dengan penuh penghayatan. Kesalahan nada dapat menyebabkan *data corruption*.
5.  Setelah selesai, persembahkan tiga potong tempe goreng hangat ke arah monitor sebagai tanda terima kasih kepada roh leluhur programmer DOS.

## Pemulihan dengan Iringan Keroncong dan Aroma Tempe Goreng

Suasana di ruang server – yang sebenarnya adalah lemari pendingin ragi yang dimodifikasi – menjadi tegang sekaligus absurd. Djoko, dengan wajah serius, memasukkan disket ungu neon ke dalam drive A: FERMENTO-TRON 386. Sugondo berdiri di sampingnya, memegang selembar lirik lagu "Bengawan Solo" yang baru saja dicetak dengan printer dot matrix. Ibu Pertiwi menyiapkan tiga potong tempe goreng hangat di atas piring kecil.

"Siap?" tanya Djoko.

Sugondo mengangguk. Ibu Pertiwi mengacungkan jempol dengan tangan gemetar.

Djoko me-restart server. Layar menampilkan teks boot standar, lalu masuk ke prompt `Safe Mode`. Djoko mengetikkan perintah `A:\INSTALL.BAT /OVERWRITE /FORCE /DENGAN_PERASAAN` dengan hati-hati.

*Progress bar* berbasis karakter ASCII muncul di layar, bergerak sangat lambat.

"Sekarang, Mas Gondo!" perintah Djoko.

Sugondo menarik napas dalam-dalam dan mulai bernyanyi, "Bengawan Solo... riwayatmu ini... sedari dulu jadi... perhatian insani..." Suaranya sedikit fals, tapi penuh penghayatan, persis seperti instruksi.

Proses instalasi berjalan lambat. Setiap baris teks yang muncul di layar terasa seperti satu langkah menuju penyelamatan atau kehancuran total. Di luar ruangan, suara Pak Jenggot dari Koran Sore Spesialis Fermentasi terdengar samar-samar mencoba mewawancarai gagang pintu.

Akhirnya, setelah bait terakhir "Bengawan Solo" dinyanyikan dengan nada penutup yang agak gemetar, layar menampilkan pesan: `Ragi Kernel Restoration Complete. System Integrity Verified. Rebooting.`

Komputer me-restart. Kali ini, prompt C:\> yang familiar muncul kembali. Djoko dengan cepat mengetikkan `DIR C:\BDTNETT\KERNEL\`. Daftar file inti sistem muncul, utuh dan lengkap.

"Berhasil!" seru Djoko.

Ibu Pertiwi segera meletakkan piring berisi tiga potong tempe goreng di depan monitor server, sesuai instruksi kelima. Aroma gurih tempe goreng seketika memenuhi ruangan, bercampur dengan bau ozon dan plastik panas.

Krisis Tempe Nasional berhasil dihindari, bukan oleh teknologi canggih atau prosedur birokrasi yang rumit, melainkan oleh sebuah disket ungu neon, lagu keroncong, dan tiga potong tempe goreng.

## Kenormalan yang Absurd Kembali

Kehidupan di DJFKBPB kembali normal, atau setidaknya, senormal mungkin di tempat seperti itu. Komputer-komputer kembali berdengung, printer dot matrix kembali berderit, dan aroma fermentasi kembali mendominasi udara. Ibu Pertiwi Lestari Ningrum harus mengisi laporan insiden rangkap dua belas, yang detailnya tentu saja diubah sedemikian rupa untuk menghilangkan jejak perintah `DELTREE /Y` yang memalukan itu. Djoko "Disk Killer" Purnomo kembali ke rutinitasnya merawat mesin-mesin purba, sesekali menggumamkan teori baru tentang pengaruh fase bulan terhadap kecepatan transfer data floppy disk.

Sugondo Pusponegoro kembali ke mejanya, menatap prompt C:\> yang berkedip di layar Kapal Keruk Turbo XT-nya. Ia baru saja selesai menginput data sensori tempe dari Papua, yang dilaporkan memiliki "aroma pinus samar dengan aftertaste lumut". Entah bagaimana, setelah insiden kemarin, pekerjaan ini terasa sedikit lebih... bermakna? Atau mungkin hanya lebih absurd.

Ia melirik ke sudut ruangan. Disket ungu neon itu sudah kembali ke tempatnya, terselip di antara tumpukan disket lainnya, seolah tidak pernah terjadi apa-apa. Sebuah pengingat bisu tentang betapa rapuhnya sistem yang menopang salah satu pilar kuliner bangsa, dan betapa anehnya solusi yang kadang diperlukan untuk menjaganya tetap berjalan. Mungkin, pikir Sugondo sambil mengetik perintah `TEMPEVIEW.EXE`, memang benar apa kata orang: dalam dunia birokrasi dan teknologi usang, logika adalah konsep yang sangat relatif, seperti halnya tingkat kekenyalan tempe yang sempurna. Dan mungkin, itu tidak apa-apa. Setidaknya, selama masih ada tempe goreng hangat sebagai persembahan.

---
**Illustration:** "An old, beige 1980s personal computer with a green monochrome screen displaying the MS-DOS prompt `C:\>`. In front of the monitor, a plate holds three pieces of freshly fried tempeh, still steaming slightly. Next to the computer, a nervous-looking office worker in a batik shirt (Sugondo) is singing earnestly while holding a sheet of paper with lyrics. An eccentric technician with long hair tied back (Djoko) watches the screen intently. In the background, a stern-looking woman in a power suit (Ibu Pertiwi) nervously clutches a bright pink folder labeled 'TEMPEGEDDON'. The office looks dated and slightly chaotic, with stacks of floppy disks, including a single bright neon purple floppy disk visible in a pile. The overall mood is a mix of high tension and utter absurdity. Style: Retro cartoonish, slightly exaggerated features, reminiscent of bureaucratic satire."