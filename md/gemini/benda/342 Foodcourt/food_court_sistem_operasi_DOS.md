# Perintah Makan Malam Piksel

Pusat jajanan serba ada (pusjasera) di Mal Megah Meriah Kota Kecipak seharusnya menjadi tempat peristirahatan yang menyenangkan. Namun, di bawah lampu neon yang berkedip sayu dan aroma campuran antara rendang dan pembersih lantai, sebuah sistem kuno berkuasa. Sistem Operasi Dapur Otomatis Sentral, atau SODOS, menjalankan segalanya dengan logika teks kaku era informatika purba, mengubah setiap pesanan makanan menjadi pertarungan antara manusia dan kursor berkedip. Pak Dirman, manajer pusjasera yang rambutnya mulai menipis di bagian depan, adalah garda terdepan dalam pertempuran ini.

## Bab 1: Kesalahan Sintaksis Pada Sambal Terasi

`C:\PUSJASERA\PESANAN>`

Kursor hijau itu berkedip tanpa henti di layar CRT kuno yang terpasang di dinding dekat kasir utama. Pak Dirman menatapnya dengan pandangan lelah. Di depannya, seorang pelanggan—sebut saja Mas Bingung, karena ekspresinya selalu sama—tampak gelisah.

"Jadi... nasi goreng seafood, Pak. Pedas sedang," kata Mas Bingung untuk ketiga kalinya.

Pak Dirman menghela napas. Ia meraih keyboard yang tombolnya sudah banyak yang pudar, sebagian bahkan digambar ulang dengan spidol permanen. Jari-jarinya menari dengan kaku.

`ORDER NASI_GORENG /JENIS:SEAFOOD /PEDAS:SEDANG /NOTE:"JANGAN_PAKAI_ACAR"`

*BEEP!* Layar menampilkan pesan merah menyala: `Kesalahan sintaksis.`

Pak Dirman menggerutu. "Lagi? Apanya yang salah?" Ia mencoba lagi.

`INPUT PESANAN: NASGOR_SEAFOOD PEDAS_LVL=2 NO_ACAR=TRUE`

*BEEP!* `Perintah tidak dikenali.`

Mas Bingung menggigit bibir. "Pak, apa... apa sistemnya lagi ngambek?"

"Sistem ini tidak punya perasaan, Mas," jawab Pak Dirman datar. "Dia hanya punya protokol dan kebencian terselubung terhadap kata 'sedang'. Coba saya pakai kode numerik."

`EXECUTE ORDER_ITEM ID:003 ARG1:SEAFOOD SPICY:2 OPT:NO_ACAR`

*BEEP!* `Parameter tidak valid.` Bunyi bip kali ini terdengar lebih mengejek, hampir seperti suara dari permainan video lawas berjudul "Duum" ketika karakter utama menginjak jebakan.

Dari Gerobak Gado-Gado Istimewa di sudut, Mbak Tini terkekeh pelan. Ia sedang mengulek bumbu kacang dengan ritme yang tenang, seolah tidak terpengaruh oleh krisis komputasi yang terjadi beberapa meter darinya.

"Pak Dirman," panggilnya tanpa menghentikan ulekannya. "Coba pakai perintah `SET SPICY_MODE=ANALOG`. Kadang dia lebih suka deskripsi daripada angka kalau lagi musim hujan."

Pak Dirman menatap Mbak Tini dengan ragu, lalu kembali ke keyboard. Ia tahu Mbak Tini punya semacam pemahaman intuitif—atau mungkin akses ilegal—ke dalam sistem SODOS yang membingungkan ini.

`SET SPICY_MODE=ANALOG`

Layar berkedip sejenak. `Mode pedas diatur ke analog. Tingkat kepedasan sekarang diterima sebagai: TIDAK_PEDAS, SEDIKIT_PEDAS, LUMAYAN_NENDANG, PEDAS_MAMPUS, BUTUH_PEMADAM.`

Pak Dirman mengangkat alis. "Lumayan Nendang? Sejak kapan ada level itu?"

`ORDER NASI_GORENG /JENIS:SEAFOOD /PEDAS:LUMAYAN_NENDANG /NOTE:"JANGAN_PAKAI_ACAR"`

*KLIK!* Layar menampilkan: `Pesanan #7832 diterima. Estimasi penyelesaian: 7 menit 32 detik +/- 120 detik (tergantung kondisi lalu lintas data dapur). Mencetak struk...` Sebuah printer dot matrix di sebelahnya mulai berderit, mencetak struk dengan suara yang bisa membangunkan orang dari tidur lelap.

Mas Bingung tampak lega. "Akhirnya! Terima kasih, Pak. Terima kasih, Mbak!"

Pak Dirman hanya bisa menggelengkan kepala. "Sama-sama, Mas. Semoga sesuai selera 'Lumayan Nendang'-nya." Ia bergumam pelan, "Dan semoga sistem tidak salah mengartikannya sebagai perintah format partisi C."

Mbak Tini tersenyum simpul sambil terus mengulek. Di layar kecil di gerobaknya, sebuah jendela teks tersembunyi menampilkan log sistem SODOS. Ia baru saja mengetikkan sesuatu yang mirip `DEBUG SPICY_OVERRIDE=TRUE`, tapi tak seorang pun melihatnya.

## Bab 2: Fragmen Memori dan Resep yang Hilang

Hari berjalan seperti biasa di Pusjasera Megah Meriah: penuh dengan bunyi bip aneh, perintah yang salah ketik, dan pelanggan yang mencoba memesan "Es Teh Manis Tanpa Gula" yang selalu menghasilkan pesan `Error Logika: Kontradiksi Terdeteksi`. Namun, sore itu, sesuatu yang lebih serius terjadi.

Saat Pak Dirman mencoba menjalankan perintah rutin `CHKDSK /F /DAPUR` untuk memeriksa integritas data resep mingguan, layar utama SODOS berkedip liar, menampilkan serangkaian karakter acak sebelum akhirnya membeku pada sebuah pesan tunggal yang mengerikan:

`Kesalahan Fatal: Kernel Dapur Tidak Ditemukan. Sistem berhenti.`

Seluruh layar di food court—di kasir, di setiap gerobak yang terhubung, bahkan layar menu digital di atas pintu masuk—menjadi hitam, hanya menyisakan kursor putih yang berkedip di sudut kiri atas. Keheningan yang canggung menyelimuti pusjasera, hanya dipecahkan oleh suara minyak mendesis dari warung pecel lele yang masih menggunakan kompor gas manual (sebuah tindakan pemberontakan teknologi yang disengaja).

"Pak Dirman! Apa ini?" seru Bang Ucup dari gerai Soto Betawi Digital. "Layar saya kosong! Saya tidak bisa memproses pesanan kuah santan atau bening!"

Pak Dirman merasakan keringat dingin mulai membasahi kerahnya. Ini bukan sekadar kesalahan sintaksis biasa. Ini adalah bencana skala penuh versi DOS. "Tenang semua! Mungkin hanya perlu di-restart," katanya, mencoba terdengar meyakinkan.

Ia menekan kombinasi tombol legendaris Ctrl+Alt+Del pada keyboard utama. Tidak ada respons. Ia mencobanya lagi. Tetap hening. Kursor putih itu terus berkedip, seolah mengejek usahanya.

Mbak Tini mendekat, wajahnya serius. "Ini bukan sekadar hang, Pak. Sepertinya file inti sistem rusak atau hilang. Mungkin `COMMAND.COM` versi dapurnya korup."

"COMMAND.COM? Maksudnya file `PERINTAH.DPR`?" tanya Pak Dirman panik. File itu berisi semua perintah dasar operasional dapur, dari cara merebus mi hingga standar kematangan sate kambing.

"Bisa jadi," kata Mbak Tini. "Atau mungkin file konfigurasi utamanya, `CONFIG.SYS`... eh, maksud saya `KONFIG.DPR`."

Pelanggan mulai bergumam. Mas Bingung, yang baru saja kembali untuk memesan es jeruk, terlihat lebih bingung dari biasanya. "Jadi... tidak bisa pesan lagi, Pak?"

"Sebentar, Mas, sebentar," kata Pak Dirman, otaknya berputar kencang. "Backup! Kita pasti punya backup!"

Ia bergegas ke ruang belakang, sebuah gudang kecil yang berbau kapur barus dan minyak jelantah basi. Di sudut, di bawah tumpukan celemek kotor dan kaleng kerupuk kosong, terdapat sebuah lemari besi berkarat bertuliskan "ARSIP PENTING (JANGAN DIBUANG, TAPI LUPAKAN SAJA)". Dengan sedikit susah payah, ia berhasil membukanya.

Di dalamnya, berdebu dan tampak menyedihkan, ada setumpuk disket 3.5 inci. Masing-masing diberi label tulisan tangan yang hampir tidak terbaca: "BACKUP JAN 98", "UPDATE MENU LEBARAN 99", "RESEP AYAM BAKAR RAHASIA (JGN BUKA)", dan yang paling menarik perhatiannya, sebuah disket berwarna biru pudar bertuliskan: `RESEP_RAHASIA_RENDANG.IMG`.

"Ini dia!" seru Pak Dirman. "Backup sistem inti pasti ada di salah satu disket ini!"

Mbak Tini menyusul ke gudang. "Disket? Pak, kita butuh komputer dengan floppy drive untuk membacanya. Komputer SODOS utama itu sudah tidak punya floppy drive sejak upgrade tahun 2005."

Pak Dirman terdiam. Harapannya pupus secepat kursor yang menghilang dari layar. Namun, Mbak Tini tiba-tiba menunjuk ke sudut lain gudang, ke arah tumpukan kardus berisi peralatan makan plastik sekali pakai.

"Tunggu," katanya. "Saya ingat sesuatu. Gerobak Es Campur Pelangi yang sudah bangkrut itu... bukankah mereka dulu pakai komputer kasir super tua? Yang masih ada bunyi 'ngiiing' waktu dinyalakan?"

## Bab 3: Arkeologi Digital di Balik Es Campur

Menyingkirkan tumpukan mangkuk plastik dan sendok es krim yang lengket membutuhkan usaha bersama. Di baliknya, tersembunyi di bawah lapisan debu setebal kamus, memang ada sebuah komputer desktop berwarna krem kekuningan. Monitornya besar dan cembung, dan yang terpenting, di bagian depannya terdapat sebuah slot tipis dengan tombol eject: sebuah floppy disk drive 3.5 inci.

"Semoga saja masih berfungsi," gumam Pak Dirman sambil meniup debu dari casing komputer. Stiker di atasnya bertuliskan "Komputindo Perkasa 486DX - RAM 4MB!". Sebuah spesifikasi yang membuat ponsel pintar termurah sekalipun tampak seperti superkomputer.

Mereka berhasil menemukan kabel power dan monitor yang cocok (setelah mencoba tiga kabel yang salah). Dengan napas tertahan, Pak Dirman menekan tombol power. Komputer itu mengeluarkan suara 'ngiiing' yang familiar, diikuti serangkaian bunyi bip dan teks putih muncul di layar hitam.

`Komputindo BIOS v1.2`
`Memory Test: 4096 KB OK`
`Detecting Primary Master... HDD Komputindo 200MB`
`Detecting Floppy Drive A:... 1.44MB`

"Drive A terdeteksi!" seru Mbak Tini. "Ada harapan!"

Sistem operasi bawaan komputer itu ternyata adalah versi awal "Menang 95" (sebuah sistem operasi jendela yang populer pada masanya, dengan sedikit modifikasi lokal yang aneh). Setelah menunggu beberapa menit untuk proses booting yang terasa seperti keabadian, desktop dengan wallpaper gambar pantai generik muncul.

Pak Dirman dengan hati-hati memasukkan disket berlabel "BACKUP SISTEM INTI 01". Komputer berderak dan mengerang. Lampu indikator floppy drive menyala hijau.

Muncul jendela file explorer. Di dalam disket itu hanya ada beberapa file: `PERINTAH.DPR`, `KONFIG.DPR`, `AUTOEKSEK.DPR`, dan beberapa file dengan ekstensi `.SYS` dan `.OVL` yang tampak penting.

"Ini dia!" kata Pak Dirman lega. "Sekarang bagaimana cara memindahkannya ke sistem SODOS utama?"

Mbak Tini berpikir sejenak. "Sistem SODOS utama tidak punya floppy drive, tapi dia punya port serial kuno di belakang panel kontrol utama. Dulu katanya dipakai untuk diagnostik. Mungkin kita bisa mentransfer file lewat kabel serial?"

Menemukan kabel serial yang tepat adalah tantangan berikutnya. Setelah menggeledah laci-laci penuh dengan kabel tak dikenal (USB jenis A, B, mini, micro, tipe C yang entah kenapa ada di sana, kabel telepon, kabel antena TV), mereka akhirnya menemukan kabel serial DB9 jantan-betina yang tampak sesuai.

Menghubungkan komputer tua ke panel kontrol SODOS yang mati terasa seperti melakukan transplantasi organ lintas generasi teknologi. Mbak Tini kemudian membuka program terminal bawaan Menang 95.

"Saya akan coba mengakses SODOS lewat port serial. Mungkin masih ada shell darurat yang aktif," jelasnya sambil mengetikkan perintah `MODE COM1:9600,N,8,1`.

Layar terminal kosong sesaat, lalu muncul teks:

`SODOS Emergency Shell v0.9b`
`Masukkan perintah diagnostik:`
`_`

"Berhasil!" bisik Mbak Tini. "Sekarang kita bisa coba salin filenya."

Ia mengetikkan perintah transfer file kuno, sesuatu yang melibatkan protokol XMODEM atau ZMODEM, istilah yang membuat Pak Dirman merasa sangat tua. Proses transfer berjalan sangat lambat. Bar kemajuan di layar terminal merangkak maju piksel demi piksel.

Sementara itu, di area makan pusjasera, suasana mulai tidak kondusif. Beberapa pelanggan mencoba memesan langsung ke koki, menyebabkan kekacauan karena koki hanya terbiasa menerima perintah dari layar SODOS. Bang Ucup mencoba menjelaskan konsep "soto tanpa sistem" kepada seorang ibu yang ngotot ingin soto dengan "kuah yang di-generate secara default". Mas Bingung hanya duduk termenung menatap layar hitam di gerobak terdekat, seolah berharap kursor itu akan hidup kembali.

## Bab 4: Kata Sandi 'PASSWORD' dan Rendang Rahasia

Proses transfer file sistem inti memakan waktu hampir setengah jam. Setiap kilobyte terasa seperti perjuangan melawan entropi digital. Akhirnya, pesan `Transfer Selesai` muncul di layar terminal.

"Oke, file sistem inti sudah di tempatnya," kata Mbak Tini. "Sekarang kita perlu me-reboot SODOS dari shell darurat ini."

Ia mengetik `REBOOT /FORCE`. Layar utama SODOS yang tadinya hitam legam berkedip, menampilkan logo SODOS versi awal (gambar piring dan sendok garpu dalam gaya seni ASCII), lalu mulai menampilkan serangkaian teks booting.

`Memuat Kernel Dapur... OK`
`Menginisialisasi Modul Memasak... OK`
`Memeriksa Koneksi Perangkat (Penggorengan, Panci, Kompor)... OK`
`Memuat KONFIG.DPR... Error!`
`File KONFIG.DPR ditemukan, tetapi membutuhkan kata sandi untuk akses penuh.`
`Masukkan Kata Sandi Konfigurasi:`
`********`

Pak Dirman mengerang. "Kata sandi? Siapa yang ingat kata sandi sistem dari dua puluh tahun lalu?"

Mereka mencoba berbagai kemungkinan: "ADMIN", "SODOS123", "PUSJASERA", "KECIPAK", bahkan "MAKANENAK". Semuanya ditolak dengan bunyi bip yang semakin menyebalkan.

Mbak Tini menatap layar dengan kening berkerut. "Tunggu sebentar. Dulu waktu sistem ini pertama dipasang, teknisinya orangnya agak... santai. Saya ingat dia pernah bergumam sesuatu waktu mengatur konfigurasi awal."

Ia mendekati keyboard utama SODOS, menarik napas dalam-dalam, dan mengetik:

`PASSWORD`

Layar membeku sesaat, lalu menampilkan: `Kata Sandi Diterima. Memuat Konfigurasi Default.`

Pak Dirman melongo. "Passwordnya... 'PASSWORD'?"

Mbak Tini mengangkat bahu. "Keamanan siber tahun 90-an memang penuh kejutan."

Sistem SODOS melanjutkan proses booting dan akhirnya kembali ke layar utama `C:\PUSJASERA\PESANAN>`. Layar di seluruh food court menyala kembali, menampilkan menu standar. Terdengar sorak sorai lega dari para pemilik gerai dan beberapa pelanggan yang setia menunggu.

Namun, ada masalah baru. Semua menu kembali ke konfigurasi default pabrik. Resep-resep spesial, penyesuaian harga, bahkan nama-nama gerai yang unik hilang, digantikan nama generik seperti "GERAI01", "GERAI02".

"Resep rendang saya!" seru Ibu Ani dari Gerai Padang Otentik (sekarang bernama GERAI07). "Resep warisan keluarga saya hilang!"

Pak Dirman teringat disket biru di sakunya. `RESEP_RAHASIA_RENDANG.IMG`.

"Tenang, Bu Ani!" katanya sambil mengeluarkan disket itu. "Saya punya backup resep rendang!"

Ia kembali ke komputer tua di gudang, memasukkan disket biru itu. Ternyata, file `.IMG` itu adalah image disket mentah. Mbak Tini dengan cekatan berhasil me-mount image itu menggunakan utilitas kuno yang entah bagaimana masih ada di Menang 95. Di dalamnya ada satu file: `RENDANG.REC`.

Mereka mencoba mengunggahnya ke SODOS menggunakan perintah `UPLOAD RESEP /TARGET:GERAI07 /FILE:A:\RENDANG.REC`.

SODOS merespons: `Error: Format resep tidak dikenali. File .REC usang. Sistem sekarang menggunakan format .XML terstruktur dengan skema DapurML v2.1.`

"XML?" Pak Dirman hampir putus asa. "Kita harus konversi resep tulisan tangan yang di-scan ini ke XML?"

Mbak Tini memeriksa isi file `RENDANG.REC`. Ternyata itu bukan scan, melainkan file teks biasa yang ditulis dengan gaya yang sangat deskriptif dan sedikit puitis.

`# Resep Rendang Pusaka Keluarga #`
`Ambil daging sapi pilihan, potong melawan serat dengan perasaan hormat.`
`Siapkan bumbu: bawang merah sejumlah ganjil, bawang putih seikhlasnya, cabai sebanyak keberanian Anda.`
`Santan kental dari kelapa tua yang bijaksana.`
`Masak dengan api kecil dan kesabaran setingkat menunggu sistem booting.`
`Aduk perlahan, jangan sampai gosong di bagian memori... eh, dasar wajan.`
`Biarkan bumbu meresap hingga daging mencapai kondisi 'lembut namun berkarakter'.`
`Estimasi waktu: Sekitar durasi film "Star Battles" episode awal, tanpa iklan.`

"Ini... ini bukan format data, ini prosa!" seru Pak Dirman.

Mbak Tini tersenyum licik. "Mungkin SODOS juga punya sisi puitis." Ia kembali ke terminal darurat dan mengetikkan perintah yang tidak ada di manual manapun:

`PARSE RESEP /MODE:PUITIS /SOURCE:A:\RENDANG.REC /TARGET:GERAI07`

Layar berkedip. `Menganalisa struktur naratif resep... Mengidentifikasi metafora kuliner... Mengonversi ke DapurML v2.1... Proses mungkin memakan waktu, tergantung tingkat keindahan bahasa.`

Setelah beberapa saat yang menegangkan, muncul pesan: `Resep Rendang Pusaka berhasil diimpor ke GERAI07. Catatan: Beberapa ambiguitas puitis ('bawang putih seikhlasnya') diinterpretasikan menggunakan algoritma rata-rata pasar tradisional.`

Ibu Ani langsung mengecek layar menunya. Nama "Rendang Pusaka" muncul kembali. Ia hampir menangis haru.

## Bab 5: Normalitas Baru Berbasis Teks

Sistem SODOS kembali beroperasi, meskipun dengan beberapa keanehan baru akibat pemulihan dari backup kuno dan intervensi puitis. Nama-nama gerai harus dimasukkan ulang secara manual (`RENAME GERAI01 TO "SOTO BETAWI DIGITAL"`). Beberapa perintah lama tidak berfungsi, sementara beberapa perintah baru yang aneh muncul (seperti `DEFRAG WOK` yang menghasilkan suara wajan digoyang-goyang secara otomatis).

Semua pesanan es teh manis sekarang secara otomatis menambahkan sedikit garam, sebuah sisa dari file `AUTOEKSEK.DPR` yang entah kenapa memiliki baris `SET GULA_BALANCE=TEH_GARAM_SEDIKIT`. Tidak ada yang tahu cara menghapusnya tanpa risiko merusak sistem lagi.

Mas Bingung akhirnya berhasil memesan es jeruknya. Ketika struknya keluar, di bagian bawah tercetak pesan tambahan: `Terima kasih telah menggunakan SODOS. Hari ini disponsori oleh huruf C dan tanda titik dua.`

Pak Dirman duduk di kursinya, memandang layar `C:\PUSJASERA\PESANAN>` yang kini tampak sedikit lebih ramah, atau mungkin ia hanya sudah terlalu lelah untuk merasa kesal. Ia meraih keyboard.

`STATUS SISTEM /VERBOSE`

SODOS merespons: `Sistem Operasi Dapur Otomatis Sentral v1.3b (Patch Darurat). Memori Tersedia: Cukup untuk membuat 100 porsi bakso kuah. Suhu Prosesor Dapur: Hangat, seperti sup buntut segar. Kondisi Disk Resep: Sedikit terfragmentasi, tapi masih bisa diandalkan. Jumlah Kesalahan Sintaksis Hari Ini: 47. Status Humor Sistem: Tidak Terdeteksi.`

Pak Dirman tersenyum tipis. Setidaknya sistem itu jujur.

Mbak Tini kembali ke gerobak gado-gadonya, mengulek bumbu dengan tenang. Di layar kecilnya, ia menutup jendela terminal darurat dan membuka file teks bernama `CATATAN_SODOS.TXT`. Isinya penuh dengan perintah aneh, cheat code, dan observasi lucu tentang perilaku sistem. Ia menambahkan baris baru: "Hari ini SODOS belajar puisi. Hasil: Rendang dengan sedikit ambiguitas filosofis."

Kehidupan di Pusjasera Megah Meriah kembali normal, dalam artian normal menurut standar mereka: tempat di mana memesan makanan terasa seperti berdebat dengan filsuf digital yang hanya mengerti bahasa perintah kuno, dan di mana resep rahasia bisa diselamatkan oleh disket biru dan sedikit pemahaman tentang puisi mesin. Kursor hijau terus berkedip, menunggu perintah berikutnya.

---

**Illustration:** "A weary Indonesian man (Pak Dirman) in a slightly stained food court manager uniform stares helplessly at an old CRT monitor displaying a green DOS-like prompt `C:\PUSJASERA\PESANAN>_` and the error message `Kesalahan sintaksis.` in red text. Beside him, a perpetually confused customer (Mas Bingung) looks on anxiously. In the background, a woman (Mbak Tini) at a gado-gado stall calmly grinds peanuts with a mortar and pestle, a small, hidden command prompt window visible on a tiny screen near her, subtly hinting she's manipulating the system."