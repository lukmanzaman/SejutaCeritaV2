# Titik Kursor Yang Berkedip di Persimpangan Takdir

Di Kota Kedondong Digital, sebuah metropolis yang membanggakan koneksi serat optik secepat kilat dan aplikasi pemesanan ojek berbasis kecerdasan buatan yang kadang suka merekomendasikan rute melewati dimensi lain, berdiri sebuah anomali teknologi. Tepat di jantung Persimpangan Kelap-Kelip, persimpangan tersibuk tempat nasib dan angkot bertemu, menjulang papan reklame digital terbesar se-Asia Tenggara (menurut brosur pariwisata kota). Namun, di balik layar LED beresolusi tinggi yang mampu menampilkan iklan mi instan dengan detail kuah yang nyaris membuat perut keroncongan, bersemayam sebuah jiwa purba: sistem operasi berbasis DOS, yang oleh pembuatnya dulu dengan bangga dinamai ReklameOS Versi 3.11a.

## ## Sang Penjaga Gerbang Piksel

Pak Tugiman adalah satu-satunya orang di Kota Kedondong Digital—bahkan mungkin di belahan bumi ini, meskipun ia terlalu rendah hati untuk mengklaimnya—yang masih memegang sertifikasi resmi "Spesialis Pemeliharaan Tingkat Lanjut ReklameOS 3.11a (dengan Pengetahuan Tambahan tentang Perintah `CHKDSK` yang Misterius)". Usianya sudah kepala lima, rambutnya mulai memutih di bagian pelipis, dan kacamatanya sering melorot ke ujung hidung setiap kali ia harus membungkuk untuk meniup debu dari sebuah *floppy disk drive* 5.25 inci yang terhubung ke panel kontrol papan reklame.

Pekerjaannya sederhana namun rumit: memastikan papan reklame raksasa itu menampilkan iklan sesuai jadwal, yang berarti ia menghabiskan sebagian besar harinya di ruang kontrol sempit di belakang papan reklame, menatap layar monitor CRT hijau monokrom, dan mengetikkan perintah-perintah seperti `COPY IKLAN_MIE_AYAM.BMP C:\ADS\CURRENT /V` atau `DEBUG`. Perintah terakhir ini jarang ia gunakan, karena konon bisa memicu respons tak terduga dari sistem, seperti menampilkan puisi ASCII tentang kesepian atau, dalam satu insiden yang terkenal, mengganti semua iklan dengan gambar kucing pixelated yang sedang bermain *game* Pong melawan dirinya sendiri.

"Pagi, Pak Tugiman!" sapa Mas Bayu, intern baru dari jurusan Teknik Informatika Lanjutan dan Filsafat Komputasi Universitas Kedondong Jaya. Mas Bayu masih belum bisa memahami mengapa perusahaan periklanan multi-nasional tempatnya magang masih mempertahankan teknologi ini.

"Pagi, Mas Bayu," jawab Pak Tugiman tanpa mengalihkan pandangan dari kursor hijau yang berkedip stabil di layar. `C:\>` menunggu perintahnya dengan kesabaran abadi. "Hari ini jadwalnya Bu Retno dari Mie Sedap Nikmat Cap Jempol Kaki. Beliau mau ada revisi warna kuning di kemasan mi-nya."

Mas Bayu mengintip layar. "Revisi warna, Pak? Bukannya ini cuma bisa 16 warna EGA?"

Pak Tugiman menghela napas panjang, sebuah ritual yang biasa ia lakukan sebelum menjelaskan kompleksitas ReklameOS kepada generasi muda. "Betul, Mas. Tapi Bu Retno bersikeras kuningnya harus 'lebih cerah ceria, seperti matahari pagi di ladang gandum sintetis'. Saya sudah jelaskan bahwa palet warna kita terbatas pada Kuning Standar (kode warna E), Kuning Cerah (juga kode warna E, tapi kita bilang ke klien itu beda), dan Coklat Muda yang kadang bisa dianggap kuning kalau mata agak jereng (kode warna 6)."

"Jadi, gimana caranya, Pak?"

"Kita akan coba trik lama," kata Pak Tugiman sambil meraih sebuah disket bertuliskan `PALET_RAHASIA.DAT`. "Kita jalankan utilitas kecil ini, yang pada dasarnya hanya mengatur *dithering* piksel kuning dan putih secara acak. Kadang berhasil, kadang malah jadi warna ungu. Kita lihat saja mood komputernya hari ini."

Komputer papan reklame ini memang terkenal punya "mood". Kadang ia bekerja tanpa cela, menampilkan iklan silih berganti dengan presisi milidetik. Di lain waktu, ia bisa tiba-tiba menampilkan pesan `BAD COMMAND OR FILENAME` di layar raksasa setinggi lima lantai itu, tepat di tengah jam sibuk, menyebabkan kemacetan karena para pengendara berhenti untuk mencoba menebak *command* apa yang salah.

## ## Misteri Kuning Sempurna dan Kursor yang Menari

Bu Retno tiba di ruang kontrol tepat pukul sembilan pagi, membawa aura ketidakpuasan yang tercium bahkan sebelum parfum mahalnya terdeteksi. Beliau adalah Direktur Pemasaran Mie Sedap Nikmat Cap Jempol Kaki, sebuah merek yang popularitasnya berbanding terbalik dengan keunikan namanya.

"Pak Tugiman," sapanya dengan nada datar yang menyimpan ancaman tenggat waktu. "Bagaimana kuningnya? Sudah sesuai arahan saya? Kuning ceria ladang gandum sintetis?"

Pak Tugiman, dengan bantuan Mas Bayu yang bertugas memegang senter karena lampu neon di ruang kontrol berkedip-kedip mengikuti irama yang hanya diketahui olehnya, sedang sibuk mengetik. `LOADPAL PALET_RAHASIA.DAT /MODE:CERIA /TARGET:MIENUDEL.BMP`.

Layar CRT berkedip, menampilkan serangkaian kode heksadesimal yang bergerak cepat. Di layar raksasa di luar, iklan mi instan yang tadinya berwarna kuning standar kini berkedip sejenak, lalu berubah menjadi... semburat warna yang sulit didefinisikan. Bukan kuning ceria, bukan ungu, tapi lebih seperti campuran antara mustard basi dan lumpur kering.

"Ini dia, Bu," kata Pak Tugiman, berusaha terdengar optimis. "Bagaimana menurut Ibu?"

Bu Retno menyipitkan matanya ke monitor kecil yang menampilkan pratinjau. "Hmm... Belum. Kurang 'pop'. Kurang terasa sensasi 'kriuk' visualnya. Coba... bisa tidak dibuat sedikit... berkedip?"

"Berkedip, Bu?" tanya Mas Bayu, ngeri membayangkan perintah apa yang harus diketik untuk membuat satu warna spesifik berkedip dalam sistem DOS 16 warna.

"Ya, berkedip. Seperti bintang kecil di malam hari. Supaya menarik perhatian!"

Pak Tugiman memijat pelipisnya. "Bu, sistem ini agak... fundamental. Membuat bagian spesifik dari gambar berkedip secara independen itu di luar kapabilitas standar ReklameOS 3.11a. Mungkin kita bisa buat seluruh iklannya berkedip?"

"Tidak! Nanti konsumen pusing! Hanya kuningnya saja!" tegas Bu Retno.

Di tengah perdebatan sengit tentang fisibilitas kedipan piksel kuning, kursor di layar CRT Pak Tugiman mulai bergerak sendiri. Bukan berkedip stabil seperti biasa, tapi menari-nari acak di sekitar prompt `C:\>`. Ia bergerak ke atas, ke bawah, membentuk pola spiral kecil, lalu kembali diam.

"Eh?" Mas Bayu menunjuk layar. "Pak, itu kursornya..."

Pak Tugiman terdiam. Ia pernah melihat ini sekali, bertahun-tahun lalu, saat sistem mengalami *glitch* parah setelah tersambar petir tidak langsung. "Komputernya... sedang berpikir," gumamnya lebih pada dirinya sendiri. Atau mungkin sedang mencoba berkomunikasi. Sebuah pemikiran absurd yang selalu muncul saat ia terlalu lama di ruang kontrol ini.

Tiba-tiba, tanpa ada yang mengetik apa pun, serangkaian perintah muncul di layar:
`C:\> DEBUG`
`-A 100`
`MOV AH, 09`
`MOV DX, OFFSET PESAN_RAHASIA`
`INT 21`
`RET`
`-N PESAN.COM`
`-W`
`Writing 000A bytes`
`-Q`
`C:\> PESAN.COM`

Dan di layar raksasa di luar, menggantikan iklan mi instan berwarna lumpur mustard, muncul tulisan hijau besar dengan font System standar: `FORMAT C: COMPLETE. JUST KIDDING. HAVE A NICE DAY :)`

Hening sejenak di ruang kontrol. Bu Retno melongo. Mas Bayu lupa cara bernapas. Pak Tugiman merasakan keringat dingin mengalir di punggungnya.

"Apa... apa artinya itu?" tanya Bu Retno, suaranya bergetar antara marah dan bingung.

"Itu... semacam... fitur keamanan tersembunyi, Bu," improvisasi Pak Tugiman. "Untuk memastikan tidak ada yang mencoba memformat hard disk utama. Humornya agak... *vintage*." Ia cepat-cepat mengetik perintah untuk menampilkan kembali iklan mi instan (yang masih berwarna lumpur mustard).

Namun kejadian itu meninggalkan kesan. Kursor yang menari, perintah aneh yang muncul sendiri. Pak Tugiman melirik ke sudut ruangan, ke sebuah kotak besi terkunci tempat ia menyimpan koleksi disket-disket tua. Di antaranya ada satu disket 5.25 inci yang labelnya sudah pudar, bertuliskan tangan: `JANGAN DIBUKA KECUALI DARURAT SEMESTA`. Ia selalu menganggapnya sebagai lelucon dari teknisi sebelumnya. Tapi sekarang...

## ## Sabotase Pixelated atau Sekadar Bug Kuno?

Berita tentang pesan `FORMAT C:` yang muncul di papan reklame terbesar kota menyebar seperti gosip di grup WhatsApp ibu-ibu kompleks. Beberapa menyalahkan peretas internasional, yang lain menduga itu ulah mahasiswa iseng. Ada juga teori konspirasi yang menyebut keterlibatan Mie Instan Cap Kecoak Terbang, pesaing utama Mie Sedap Nikmat Cap Jempol Kaki, yang iklannya dijadwalkan tayang minggu depan.

"Tidak mungkin ini sabotase," kata Pak Tugiman kepada Mas Bayu keesokan harinya, sambil membersihkan *head drive* disket dengan cairan alkohol isopropil dan *cotton bud*. "Untuk menyabotase sistem ini, orang perlu tahu perintah `DEBUG`, bisa *coding assembly* dasar, dan yang paling penting, punya akses fisik ke ruang kontrol ini. Kuncinya hanya saya yang pegang."

"Tapi Pak," sahut Mas Bayu, "kemarin kursornya bergerak sendiri. Dan perintah itu muncul begitu saja. Bagaimana kalau... ada semacam *worm* atau virus kuno di dalamnya?"

Pak Tugiman terdiam. Virus di sistem DOS? Mungkin saja. Ia ingat cerita-cerita lama tentang virus Stoned atau Michelangelo yang menyebar lewat disket. Tapi sistem ini relatif terisolasi. Satu-satunya cara memasukkan data baru adalah lewat *drive* disket 5.25 inci itu. Dan ia sangat berhati-hati dengan disket yang ia gunakan.

Kecuali... disket `JANGAN DIBUKA KECUALI DARURAT SEMESTA` itu. Ia tidak pernah tahu isinya. Mungkinkah teknisi sebelumnya tanpa sengaja meninggalkan semacam kode berbahaya di sana, yang entah bagaimana aktif? Ide ini terasa seperti plot film mata-mata murahan, tapi di dunia ReklameOS, segalanya mungkin. Ini adalah sebuah dunia di mana *error handling* terbaik adalah menampilkan pesan `Abort, Retry, Fail?` yang membingungkan.

Sementara itu, Bu Retno terus menelepon, menanyakan kemajuan "kedipan kuning" dan mengeluhkan pesan `FORMAT C:` yang dianggapnya tidak profesional (meskipun diam-diam ia mengakui itu cukup menarik perhatian).

Pak Tugiman memutuskan untuk melakukan diagnostik menyeluruh. Ia menjalankan `CHKDSK /F`, `SCANDISK`, bahkan `DEFRAG` (meskipun ia tahu itu tidak akan banyak membantu untuk masalah *glitch* aneh). Semuanya tampak normal. Tidak ada *bad sector*, tidak ada *cross-linked files*. Sistem itu, menurut standar DOS, dalam kondisi prima.

"Mungkin memang komputernya lelah saja, Mas," kata Pak Tugiman akhirnya, menyerah pada logika konvensional. "Bayangkan, bekerja 24/7 selama hampir tiga puluh tahun, hanya menampilkan iklan berulang-ulang. Kalau saya jadi dia, saya juga mungkin iseng menampilkan pesan aneh sesekali."

Mas Bayu menatap Pak Tugiman dengan pandangan campuran antara kasihan dan kagum. Orang tua ini benar-benar menganggap mesin tua itu punya perasaan. Di sisi lain, argumennya ada benarnya. Bekerja tanpa henti menampilkan visualisasi mi instan memang terdengar... melelahkan secara konseptual.

Tiba-tiba, telepon di ruang kontrol berdering. Dari pihak manajemen gedung. "Pak Tugiman? Ada laporan papan reklame menampilkan... gambar ayam menari?"

Pak Tugiman dan Mas Bayu bergegas melihat monitor pratinjau. Benar saja. Iklan mi instan hilang, digantikan oleh animasi *looping* kasar seekor ayam pixelated berwarna hijau dan magenta yang sedang melakukan gerakan tarian yang aneh, mirip *breakdance* versi 8-bit. Di bawahnya, tulisan berkedip: `SYSTEM PAUSED FOR CHICKEN BREAK. PLEASE WAIT.`

"Ini... ini tidak ada di jadwal," gumam Mas Bayu.

Pak Tugiman menatap layar CRT. Prompt `C:\>` tampak normal. Tidak ada perintah aneh yang terlihat. Kursor berkedip tenang. Seolah-olah tidak terjadi apa-apa. Kecuali fakta bahwa layar iklan terbesar di kota sedang menampilkan ayam menari.

"Saya rasa," kata Pak Tugiman pelan, matanya tertuju pada kotak besi di sudut ruangan, "kita sudah memasuki kategori 'Darurat Semesta'."

## ## Disket Penyelamat atau Lelucon Terakhir?

Mengambil keputusan terasa seperti memilih antara memotong kabel merah atau biru dalam film aksi, kecuali di sini pilihannya adalah antara membiarkan ayam pixelated menari tanpa batas waktu atau membuka disket misterius yang mungkin berisi malapetaka digital atau solusi ajaib. Pak Tugiman memilih yang terakhir. Dengan tangan sedikit gemetar, ia membuka kunci kotak besi dan mengambil disket 5.25 inci yang rapuh itu. Labelnya nyaris tak terbaca: `JANGAN DIBUKA KECUALI DARURAT SEMESTA`.

"Mas Bayu, siapkan perintah `DIR A:`," instruksi Pak Tugiman. "Kita lihat dulu isinya apa."

Mas Bayu dengan gugup memasukkan disket itu ke dalam *drive*. Suara mekanis *drive* yang berputar dan membaca disket terdengar sangat keras di keheningan ruang kontrol yang tegang. Di layar CRT, muncul daftar file:

`Volume in drive A has no label`
`Directory of A:\`

`AYAM.BAT         128 04-01-93  1:00a`
`AYAM.EXE       12345 04-01-93  1:01a`
`README.TXT        64 04-01-93  1:02a`
`RESET_ALL.COM    256 04-01-93  1:03a`
        `4 File(s)      12793 bytes`
                     `348160 bytes free`

"Ayam.bat?" gumam Mas Bayu. "Jangan-jangan..."

"Ketik `TYPE A:README.TXT`," perintah Pak Tugiman.

Mas Bayu mengetik, dan teks berikut muncul di layar:

`Kalau kamu baca ini, berarti sistem lagi ngaco parah atau kamu iseng.`
`AYAM.BAT itu cuma buat hiburan kalau stres. Jangan dianggap serius.`
`Kalau mau reset total (dan berdoa semoga berhasil), jalankan RESET_ALL.COM.`
`Semoga beruntung! - teknisi sebelum kamu (yang sudah pensiun ke pantai)`

Pak Tugiman terkekeh pelan. Jadi, ini bukan sabotase, bukan virus canggih, bukan pula pesan dari dimensi lain. Hanya lelucon dan utilitas darurat dari pendahulunya. Ayam menari itu... sengaja ditaruh di sana. Dan mungkin saja, sistem yang "lelah" ini entah bagaimana secara acak mengeksekusi `AYAM.BAT`.

"Baiklah," kata Pak Tugiman, kini lebih tenang. "Mari kita akhiri pesta ayam ini. Mas Bayu, ketik `A:RESET_ALL.COM`."

Mas Bayu mengetik perintah itu dan menekan Enter. Layar CRT menjadi hitam sejenak, lalu muncul logo ReklameOS 3.11a, diikuti serangkaian teks inisialisasi sistem. Di luar, layar raksasa berkedip, lalu kembali menampilkan... iklan Mie Sedap Nikmat Cap Jempol Kaki, dengan warna kuning lumpur mustard yang sama seperti sebelumnya.

Tepat pada saat itu, telepon berdering lagi. Kali ini Bu Retno.

"Pak Tugimaaaan!" suaranya terdengar antusias, sesuatu yang jarang terjadi. "Saya tidak tahu apa yang Bapak lakukan tadi, tapi itu jenius! Ayam menari! Sungguh *avant-garde*! Viral di media sosial! Semua orang membicarakannya! Mereka pikir itu bagian dari kampanye *teaser* kami! Pertahankan ayam itu! Eh, tidak, maksud saya, kembalikan iklan mi saya, tapi... wow! Pertemuan kita selanjutnya bahas strategi ayam pixelated ya!"

Pak Tugiman menutup telepon, menatap layar CRT yang kini menampilkan prompt `C:\>` dengan tenang. Ia tersenyum tipis. Di dunia periklanan modern yang penuh algoritma kompleks dan analisis data *real-time*, solusi terbaik terkadang datang dari disket berusia 30 tahun yang berisi ayam menari dan perintah reset sederhana. Mungkin ReklameOS ini tidak seprimitif itu. Mungkin ia hanya... punya selera humor yang unik.

"Mas Bayu," kata Pak Tugiman sambil meregangkan punggungnya. "Tolong buatkan saya kopi. Sepertinya hari ini akan panjang. Kita harus mencari cara membuat warna kuning lumpur mustard ini terlihat seperti 'kuning ceria ladang gandum sintetis'."

Kursor hijau di layar berkedip sabar, menunggu perintah selanjutnya di persimpangan takdir antara teknologi usang dan tuntutan pemasaran modern. Dan entah mengapa, bagi Pak Tugiman, kedipan itu terasa sedikit lebih... ceria.

---
**Illustration:** "A giant, slightly pixelated, green and magenta ASCII art chicken doing an 8-bit breakdance on a massive city billboard screen at a busy intersection. Below the chicken, the text 'SYSTEM PAUSED FOR CHICKEN BREAK. PLEASE WAIT.' is flashing. Cars below are stopped, drivers looking up in confusion and amusement. In the foreground, slightly visible, is the back of an old CRT monitor showing a green `C:\>` prompt in a dimly lit control room."