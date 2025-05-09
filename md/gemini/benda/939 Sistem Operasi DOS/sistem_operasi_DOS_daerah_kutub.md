# Ketika Kutub Bertemu Kursor Berkedip

Probo Sutejo, seorang pria paruh baya yang dedikasinya pada sistem operasi MikroSofft-DUS melampaui batas kewajaran dan geografi, mendapati dirinya berada dalam situasi yang agak... dingin. Bukan dingin karena AC kantornya di bilangan Kebayoran Baru rusak lagi, melainkan dingin Arktik. Atau Antartika? Probo tidak yakin; peta dalam direktori C:\UTILITY\MAPS miliknya tidak mencakup lanskap yang didominasi warna putih dan biru pucat sejauh mata memandang ini. Satu hal yang pasti, laptop tuanya yang setia, sebuah Toshiwa Satellite Pro 486DX dengan layar monokrom oranye redup, masih menyala di pangkuannya, menampilkan prompt C:\> yang menenangkan.

Bagaimana ia sampai di sini adalah misteri yang setara dengan mengapa perintah `UNDELETE` kadang berhasil, kadang tidak. Ingatan terakhirnya adalah mencoba mengoptimalkan *autoexec.bat* sambil menyeruput kopi tubruk sisa semalam di meja kerjanya yang penuh tumpukan disket 3.5 inci. Mungkin ada hubungannya dengan utilitas `TIMETRAVL.EXE` yang ia unduh dari BBS obskur kemarin malam? Deskripsinya hanya "Mempercepat alur kerja Anda melintasi dimensi waktu!". Probo menduga ada sedikit *lost in translation* di sana. Yang jelas, kini ia duduk di atas gundukan salju yang mencurigakan, mengenakan kemeja batik lengan pendek dan celana bahan, sementara angin membekukan tulang rusuknya satu per satu.

## Bab I: Inisialisasi Lingkungan Baru

Hal pertama yang dilakukan Probo, setelah memastikan baterai laptopnya secara ajaib masih terisi (mungkin efek samping `TIMETRAVL.EXE`?), adalah mencoba memahami lingkungan barunya melalui kacamata MikroSofft-DUS. Ia mengetik `DIR` dan menekan Enter. Layar menampilkan:

`Volume in drive C has no label`
`Volume Serial Number is BEEF-CAFE`
`Directory of C:\`

`(Tidak ada file)`

`0 file(s) 0 bytes`
`1 dir(s) 14,336,000 bytes free`

"Hm," gumam Probo, mengabaikan hawa dingin yang mulai membuat bibirnya bergetar. "Kosong. Benar-benar instalasi baru. Atau mungkin... *root directory* yang berbeda?" Ia menatap hamparan salju di sekelilingnya. "Mungkin aku harus mencoba `CHKDSK`?"

Sebuah suara "Ngok!" yang keras memecah keheningan. Seekor penguin berukuran sedang, dengan ekspresi yang bisa dibilang skeptis jika penguin bisa mengekspresikan skeptisisme, berdiri beberapa meter darinya, memiringkan kepala.

Probo menatap penguin itu. Penguin itu balas menatap Probo. Keheningan yang canggung menyelimuti mereka, hanya dipecahkan oleh suara *klik-klik* samar dari *hard drive* laptop Probo yang sedang bekerja keras entah untuk apa.

"Permisi," kata Probo akhirnya, merasa sedikit konyol berbicara pada seekor burung yang memakai tuksedo permanen. "Apakah Anda tahu... direktori saat ini? `CD ..` sepertinya tidak berfungsi di sini."

Penguin itu mengeluarkan suara "Ngok!" lagi, sedikit lebih keras, lalu berbalik dan berjalan terhuyung-huyung menjauh, seolah baru saja mendengar lelucon paling tidak lucu sepanjang sejarah per-penguin-an.

"Tidak membantu sama sekali," keluh Probo. "Tipikal *user*. Tidak membaca manual." Ia kembali menatap layar laptopnya. "Baiklah, mari kita coba pendekatan sistematis. `ATTRIB -H -S *.* /S`? Mungkin ada file tersembunyi."

Angin bertiup lebih kencang, menerbangkan butiran salju halus yang menyengat wajah Probo. Laptopnya berkedip sejenak, menampilkan pesan `Bad command or file name`.

"Tentu saja," desah Probo. "Utilitas eksternal. Aku lupa menyalinnya ke *path*." Ia mulai merasa bahwa menerapkan logika MikroSofft-DUS pada realitas kutub mungkin lebih rumit dari yang ia bayangkan. Mungkin ia perlu *driver* khusus? `SNOW.SYS`? `PENGUIN.DRV`? Ide-ide mulai bermunculan di kepalanya yang mulai membeku.

## Bab II: Manajemen File Fauna Lokal

Hari berganti—atau setidaknya, cahaya berubah sedikit—dan Probo masih bertahan hidup, sebagian besar berkat keajaiban termodinamika yang tidak dapat dijelaskan dan sebungkus biskuit Gabin yang secara misterius ada di saku kemejanya. Ia telah menemukan ceruk kecil di antara dua bongkahan es yang memberinya sedikit perlindungan dari angin. Laptopnya, sumber cahaya dan satu-satunya koneksi ke dunia yang ia pahami, diletakkannya dengan hati-hati di atas permukaan es yang rata.

Ia tidak sendirian. Sekelompok penguin—mungkin keluarga dari penguin skeptis yang pertama kali ia temui—tampak sibuk di dekatnya. Mereka melakukan sesuatu yang aneh dengan kerikil berwarna-warni. Setiap penguin akan mengambil kerikil dari satu tumpukan, memeriksanya dengan saksama, lalu meletakkannya di tumpukan lain yang lebih terorganisir. Prosesnya tampak metodis, hampir... algoritmik.

"Manajemen data!" seru Probo dalam hati, matanya berbinar. "Mereka sedang melakukan semacam *sorting* atau *indexing*! Mungkin ini sistem database primitif berbasis kerikil?"

Dengan semangat baru, Probo mendekati kelompok penguin itu. Laptopnya ia bawa serta, dibuka seperti perisai logika. "Permisi, rekan-rekan!" sapanya dengan nada ceria yang dipaksakan. "Saya lihat Anda sedang mengelola data. Sangat mengesankan. Tapi saya perhatikan sistem Anda tampak sedikit... terfragmentasi."

Para penguin berhenti sejenak, menatap Probo dengan kepala miring serempak. Suara "Ngok?" terdengar beberapa kali, kali ini bernada kebingungan.

"Jangan khawatir," lanjut Probo, menunjuk tumpukan kerikil yang tampak paling berantakan. "Dengan beberapa perintah sederhana, kita bisa mengoptimalkan ini. Coba kita jalankan `DEFRAG` pada *cluster* kerikil ini." Ia mulai menirukan gerakan mendefragmentasi hard drive dengan tangannya, memindahkan kerikil imajiner. "Kita akan menyatukan *file* kerikil yang terpisah-pisah, meningkatkan kecepatan akses..."

Seekor penguin yang lebih besar, mungkin sang *sysadmin*, maju selangkah dan mengeluarkan suara "NGOOOOK!" yang sangat keras dan tegas. Ia kemudian mematuk pelan layar laptop Probo.

Probo tersentak mundur. "Hei! Hati-hati! Itu layar LCD monokrom pasif! Sulit dicari gantinya!" Ia melihat ke layar. Prompt C:\> masih berkedip dengan setia. "Baiklah, baiklah. Mungkin Anda lebih suka pendekatan manual. Bagaimana kalau kita coba `XCOPY /S /E` untuk menyalin struktur direktori kerikil Anda ke lokasi yang lebih aman?"

Penguin *sysadmin* itu menatap Probo, lalu ke laptopnya, lalu kembali ke Probo. Ia kemudian mengambil kerikil berwarna biru langit yang paling mengkilap dari tumpukannya dan meletakkannya dengan hati-hati di atas *keyboard* laptop Probo, tepat di tombol F1 (tombol Bantuan Universal). Setelah itu, seluruh kelompok penguin berbalik dan kembali ke aktivitas mereka, mengabaikan Probo sepenuhnya.

Probo menatap kerikil di tombol F1. "Ini... ini semacam *hotkey*? Atau... *token* akses? Apakah F1 sekarang berarti 'minta bantuan penguin'?" Ia mencoba menekan tombol F1. Tidak terjadi apa-apa, kecuali kerikil itu sedikit bergeser. "Sistem yang membingungkan. Dokumentasinya pasti mengerikan."

## Bab III: Perintah Mencari Tempat Tinggal

Kebutuhan dasar mulai mendesak. Probo kedinginan, lapar (biskuit Gabin tidak akan bertahan selamanya), dan sangat membutuhkan tempat berlindung yang lebih permanen daripada ceruk es sementara. Tentu saja, solusi pertamanya adalah MikroSofft-DUS.

"Baik," katanya pada laptopnya. "Kita perlu membuat direktori baru untuk tempat tinggal. `MD IGLOO`." Ia mengetik perintah itu dengan jari-jari yang kaku karena dingin.

`Unable to create directory`

"Kenapa tidak bisa?" Probo mengerutkan kening. "Apakah nama direktorinya tidak valid? Mungkin perlu format 8.3? Coba `MD RUMAH_KU`."

`Unable to create directory`

"Aneh. Mungkin *root directory* ini *read-only*? Atau aku tidak punya *permission*?" Ia menatap hamparan es di sekitarnya. "Bagaimana cara `CHKDSK` pada lanskap ini? Aku curiga ada *bad sector* di gletser itu." Ia menunjuk ke arah formasi es besar yang tampak retak-retak di kejauhan. Obsesi untuk menjalankan pemeriksaan disk pada gletser itu mulai tumbuh di benaknya.

Sebuah suara menyembur dari air di dekatnya. Seekor anjing laut besar dengan kumis yang mengesankan muncul ke permukaan, menatap Probo dengan mata bulat besar yang tampak ramah. Anjing laut itu menggonggong pelan, lalu menunjuk dengan siripnya ke arah gua es kecil di kaki tebing es tak jauh dari sana.

Probo menatap anjing laut, lalu ke gua. "Ah! Sebuah petunjuk! Terima kasih, เอ่อ... `SEAL.EXE`?" Anjing laut itu hanya berkedip. "Jadi, gua itu... apakah itu semacam `SUBDIR` yang sudah ada? Atau mungkin... `ARCHIVE`?"

Probo berjalan tertatih-tatih menuju gua itu, laptopnya dipeluk erat. Gua itu memang kecil, tapi cukup untuk melindunginya dari angin terburuk. Dindingnya berkilauan seperti kristal.

"Oke," gumam Probo, duduk di dalam gua. "Sekarang kita perlu membuatnya nyaman. `COPY WARMTH.TXT C:\IGLOO`."

`File not found`

"Tentu saja tidak ada file kehangatan," Probo mendengus. "Itu bodoh. Mungkin aku perlu mengedit `CONFIG.SYS`? Menambahkan `DEVICE=C:\DRIVERS\HEATER.SYS /ON`?"

Anjing laut itu muncul lagi di pintu masuk gua, kali ini membawa seekor ikan besar di mulutnya. Ia meletakkan ikan itu di depan Probo, lalu menyenggolnya pelan dengan hidungnya, seolah berkata, "Makan ini, bodoh."

Probo menatap ikan itu, lalu ke anjing laut. "Ini... ini semacam *input data*? Apakah aku harus mem-parsing ikan ini? Formatnya apa? ASCII? Binary? Atau mungkin... `FISH.DAT`?"

Anjing laut itu mendesah (suara desahan anjing laut terdengar seperti balon kempes perlahan) dan menghilang kembali ke dalam air.

"Komunikasi antar-spesies ini benar-benar tidak efisien," keluh Probo. "Mereka semua perlu standarisasi protokol. Mungkin TCP/IP? Atau setidaknya... Kermit." Ia menatap ikan itu lagi. Perutnya keroncongan. Mungkin... mungkin ia bisa mencoba `TYPE FISH.DAT > PRN`? Tapi ia tidak punya printer.

## Bab IV: Obsesi CHKDSK dan Bad Sector Glasial

Hari-hari berlalu dalam kabut dingin dan perintah DOS yang gagal. Probo bertahan hidup dengan kombinasi aneh antara sisa biskuit Gabin, ikan mentah yang sesekali diberikan oleh anjing laut (yang ia coba proses dengan perintah `EDIT FISH.DAT`, tanpa hasil), dan kehangatan minimal dari laptopnya yang menyala terus-menerus.

Namun, satu hal yang terus mengganggunya adalah gletser retak di kejauhan. Semakin ia melihatnya, semakin ia yakin bahwa gletser itu adalah manifestasi fisik dari *hard drive* yang rusak. Retakan-retakan itu jelas merupakan *bad sector*. Fragmentasi data dalam skala geologis. Itu *perlu* diperbaiki.

"Aku harus menjalankan `CHKDSK /F` di sana," gumamnya berulang kali, seperti mantra. "Hanya itu satu-satunya cara. Memperbaiki *lost allocation unit*, mengkonversi *lost chain* menjadi file... mungkin akan mengungkapkan sesuatu."

Para penguin, yang tampaknya sudah terbiasa dengan kehadirannya yang aneh, kadang-kadang mengawasinya dari jauh saat ia mondar-mandir di depan gua esnya, menatap gletser sambil bergumam, "`CHKDSK /F C:`... eh, bukan C:, mungkin `G:` untuk Gletser? `CHKDSK G: /F`."

Anjing laut dermawan sesekali muncul, mencoba mengalihkan perhatiannya dengan ikan yang lebih besar atau dengan melakukan trik-trik air yang mengesankan, tapi Probo terlalu fokus pada masalah integritas data gletser.

"Anda tidak mengerti!" serunya pada anjing laut suatu hari. "Jika *File Allocation Table* gletser ini rusak, seluruh sistem bisa *crash*! Bayangkan jika sektor penting—seperti yang menyimpan data tentang lokasi ikan terbaik—hilang! Ini bukan hanya masalah teknis, ini masalah kelangsungan hidup ekosistem!"

Anjing laut itu hanya meniup gelembung dan menyelam lagi, mungkin berpikir bahwa manusia ini telah kehilangan beberapa *cluster* penting di otaknya sendiri.

Probo bahkan mencoba membuat semacam antena darurat dari tulang ikan dan kabel pengisi daya laptop cadangannya, berharap bisa "memancarkan" perintah `CHKDSK` ke arah gletser. Tentu saja, itu tidak berhasil. Laptopnya hanya menampilkan `General failure reading drive G`. "Tentu saja gagal," keluh Probo. "Aku belum memformatnya! Tapi bagaimana cara memformat gletser? `FORMAT G: /S`? Perintah itu terlalu berbahaya..."

Kegilaan MikroSofft-DUS-nya mencapai puncaknya. Ia mulai melihat prompt `C:\>` dalam pola retakan es, mendengar suara *beep* BIOS dalam panggilan burung laut, dan mencurigai aurora borealis sebagai semacam *screensaver* sistem yang berjalan lambat.

## Bab V: Badai, Perintah Putus Asa, dan Resolusi yang Ganjil

Lalu badai datang. Bukan sekadar angin kencang dan salju biasa, tapi badai kutub yang sesungguhnya. Angin menderu seperti modem *dial-up* yang gagal terhubung, salju turun begitu lebat hingga jarak pandang menjadi nol. Gua es Probo menawarkan perlindungan, tetapi suara gemuruh di luar terdengar mengerikan.

Laptopnya berkedip-kedip tak menentu. Pesan aneh mulai muncul di layar oranye:
`SYSTEM HALTED: IO ERROR ON INPUT DEVICE 'WIND'`
`SNOW.SYS NOT FOUND OR CORRUPTED`
`ARCTIC KERNEL PANIC: PENGUIN STACK OVERFLOW`

"Tidak, tidak, tidak!" Probo panik. "Sistemnya *crash*!" Ia mencoba mengetik perintah acak: `CLS`, `VER`, `MEM`. Tidak ada yang merespons. Satu-satunya hal yang masih berfungsi adalah kursor yang berkedip di sebelah pesan error terakhir.

Di luar, suara retakan keras terdengar, bahkan di atas raungan badai. Gletser! Pasti gletser itu! *Bad sector*-nya akhirnya menyebabkan kegagalan katastropik!

Dalam keputusasaan, didorong oleh campuran rasa takut dan obsesi `CHKDSK`-nya, Probo melakukan satu-satunya hal yang terpikir olehnya. Ia mengangkat laptopnya, mengarahkannya ke pintu masuk gua yang tertutup badai salju, ke arah gletser yang tak terlihat, dan dengan jari gemetar, ia mengetik perintah keramatnya:

`CHKDSK G: /F`

Ia menekan Enter.

Untuk sesaat, tidak terjadi apa-apa. Badai masih mengamuk. Layar laptop masih menampilkan pesan error. Lalu... sesuatu yang aneh terjadi.

Bukan ledakan atau perubahan dramatis. Tapi suara gemuruh retakan di luar tampak sedikit mereda. Layar laptop berkedip hebat, lalu menampilkan:

`CHKDSK is verifying files and directories...`
`Lost chain found in sector 666. Convert chain to file (Y/N)?`

Probo, terlalu terkejut untuk berpikir, secara refleks menekan 'Y' dan Enter.

`CHKDSK is verifying file allocation table (FAT)...`
`Errors found, F parameter specified. Corrections will be written to disk.`
`1 Hidden File(s) recovered.`
`Volume Serial Number is ICE-CUBE`
`Processing...`

Tiba-tiba, terdengar suara *klik* keras dari arah gletser, diikuti oleh keheningan singkat yang aneh di tengah badai. Kemudian, badai kembali mengamuk seperti semula. Namun, layar laptop Probo sekarang kembali normal, menampilkan prompt `C:\>` yang solid dan menenangkan. Di bawahnya ada satu baris baru:

`FILE0001.CHK created.`

Badai akhirnya mereda beberapa jam kemudian, meninggalkan lanskap putih bersih yang berkilauan di bawah cahaya kutub yang aneh. Probo, gemetar karena dingin dan adrenalin, memberanikan diri keluar dari gua.

Gletser itu masih berdiri di sana, masih retak-retak. Tidak ada perubahan dramatis. Tapi... ada sesuatu yang berbeda. Di kaki gletser, tempat retakan terbesar berada, sebuah gua baru yang sebelumnya tidak ada telah terbuka. Gua itu tampak gelap dan dalam.

Probo menatap laptopnya. `FILE0001.CHK`. Apakah perintahnya... benar-benar melakukan sesuatu? Apakah ia baru saja "memulihkan" sebuah gua dari *lost cluster* gletser? Logika normal menjerit tidak, tapi di tempat ini, logika MikroSofft-DUS tampaknya memiliki bobotnya sendiri.

Ia tidak pernah menjelajahi gua itu. Ia juga tidak pernah sepenuhnya memahami bagaimana atau mengapa ia bisa bertahan hidup. Ia akhirnya menemukan semacam keseimbangan yang absurd di Kutub Aneh itu. Para penguin mulai menggunakan layar laptopnya yang hangat (karena selalu menyala) sebagai tempat berkumpul untuk menetaskan telur mereka, memperlakukannya seperti inkubator komunal bertenaga MikroSofft-DUS. Anjing laut terus membawakannya ikan, yang akhirnya Probo pelajari cara memakannya tanpa mencoba menjalankan `DEBUG FISH.DAT`.

Probo Sutejo tidak pernah berhasil kembali ke Kebayoran Baru. Ia menjadi bagian dari lanskap kutub yang aneh itu, seorang pertapa digital di negeri es, masih sering bergumam tentang `CHKDSK` pada gletser, sesekali mencoba menjelaskan konsep *batch file* kepada anjing laut yang sabar, dan selamanya terjebak dengan prompt `C:\>` di bawah langit kutub yang tak berujung. Ia bahkan mulai menyusun `AUTOEXEC.BAT` baru untuk rutinitas hariannya, yang selalu dimulai dengan `PROMPT $P$G` dan diakhiri dengan harapan samar untuk menemukan `WARMTH.COM` suatu hari nanti.

---
**Illustration:** "A middle-aged Indonesian man in a short-sleeved batik shirt and office trousers, sitting inside a small ice cave in a polar landscape. He is hunched over an ancient, orange-screen laptop displaying a C:\> prompt. A large, friendly-looking seal is at the cave entrance, offering him a large fish. In the background, several penguins are huddled around the glowing laptop screen as if warming themselves by a fire. Visible in the distance is a large, cracked glacier."