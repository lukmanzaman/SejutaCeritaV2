# Perintah Tak Terduga di Baris Kedelapan

Guntur Prahara menatap layar monitor CRT berwarna kuning fosfor dengan tatapan yang sama kuningnya, atau setidaknya, sama kusamnya. Di layar itu, terpampang megah nan minimalis sebuah prompt: C:\>. Inilah puncak peradaban digital, mahakarya konektivitas global yang dibanggakan oleh Kementerian Komunikasi dan Informatika Absolut (Kemenkominfo Absolut): Internet DOS. Sebuah jaringan luas yang menghubungkan ribuan, mungkin jutaan, komputer di seluruh negeri, memungkinkan mereka semua untuk... yah, untuk melihat prompt C:\> yang sama.

Guntur bekerja di Divisi Pemeliharaan Prompt dan Kedipan Kursor, sebuah nama yang terdengar jauh lebih penting daripada kenyataannya. Pekerjaan sehari-harinya melibatkan menjawab telepon dari pengguna yang bingung, frustrasi, atau sekadar ingin tahu apakah perintah DELTREE /Y C:\WINDOWS bisa digunakan untuk menghapus kenangan mantan pacar dari hard drive biologis mereka. (Jawabannya, setelah konsultasi panjang dengan Bagian Psikologi Terapan dan Manajemen File Sementara, adalah "tidak disarankan, berpotensi menyebabkan layar biru pada jiwa").

Hari itu dimulai seperti biasa. Secangkir kopi dari mesin otomatis di lorong – sebuah mesin rewel yang hanya mau berfungsi jika kau menekan tombolnya mengikuti irama tertentu yang secara kebetulan mirip dengan kode Morse untuk kata "kafein" – menemani Guntur menatap tumpukan formulir keluhan pengguna setinggi Gunung Semeru versi miniatur. Formulir KRJ-007B (Keluhan Rutin Jaringan, Revisi 2, Sub-revisi Beta), dicetak di atas kertas buram berwarna krem pucat yang sepertinya didaur ulang dari surat cinta yang ditolak dari era 80-an.

"Selamat pagi, Divisi Pemeliharaan Prompt," suara Guntur terdengar monoton, seperti suara modem yang sedang bernegosiasi kecepatan koneksi dengan enggan.

Di ujung telepon, terdengar suara gemerisik dan napas terengah-engah. "Halo? Halo? Ini Guntur? Saya Ibu Puspita dari Rukun Tetangga sebelah. Saya mau tanya, ini kenapa ya, setiap saya coba PING ke alamat suami saya, kok balasannya Request timed out terus? Apa dia sedang tidak di rumah?"

Guntur menghela napas pelan, cukup pelan agar tidak terdengar seperti keputusasaan. "Ibu Puspita, mohon maaf sebelumnya. Perintah PING itu untuk mengecek koneksi jaringan, bukan keberadaan suami Ibu secara fisik."

"Oh," terdengar jeda. "Jadi... tidak bisa dipakai untuk cek dia lagi main gaple di pos ronda?"

"Secara teknis... tidak, Bu. Kecuali pos rondanya punya alamat IP statis dan menjalankan server ICMP Echo Request." Guntur sendiri tidak yakin apa artinya itu, tapi kedengarannya cukup teknis untuk mengakhiri percakapan.

"Ah, begitu ya. Yasudah kalau begitu. Ngomong-ngomong, kemarin saya coba FORMAT C: di komputer Pak RT lewat internet ini, kok tidak bisa ya? Katanya Access denied. Padahal saya kan bendahara RT, masa tidak punya akses?"

Guntur memijat pelipisnya. "Ibu, mohon jangan mencoba memformat hard drive orang lain lewat jaringan. Selain tidak sopan, itu juga melanggar Peraturan Menteri No. 404/KOMINFO-ABS/II/1991 tentang Etika Penggunaan Perintah Destruktif Jarak Jauh."

Telepon ditutup dengan bunyi 'klik' yang tegas. Guntur kembali menatap tumpukan formulir. Keluhan standar: tidak bisa COPY file film bajakan dari server kelurahan, CHKDSK selalu menemukan bad sector di direktori C:\GOSIP\, atau pertanyaan filosofis seperti "Jika pohon tumbang di hutan digital dan tidak ada yang mengetik DIR, apakah pohon itu benar-benar ada?".

## Misteri di Gudang Server 386

Kebosanan Guntur mencapai tingkat yang biasanya hanya dialami oleh batu nisan atau pegawai pajak di bulan April. Untuk memecah monoton, ia memutuskan melakukan sesuatu yang sedikit di luar rutinitas: memeriksa log aktivitas "server" utama internet DOS.

Server utama ini bukanlah menara berkilauan berisi rak-rak berdengung seperti yang mungkin dibayangkan orang awam. Server utama Kemenkominfo Absolut adalah sebuah komputer pribadi IBM PC/AT 386 berwarna krem-kekuningan yang sama dengan monitor Guntur, ditempatkan di sebuah gudang berdebu di lantai basement minus dua, bersebelahan dengan ruang penyimpanan sapu ijuk cadangan dan arsip formulir KRJ-001A (Keluhan Tidak Rutin Jaringan, Versi Alfa, Hampir Ditolak).

Guntur menuruni tangga berderit menuju basement, melewati lorong remang-remang yang di dindingnya terpampang poster-poster motivasi usang bergambar disket 5.25 inci dengan tulisan seperti "CAPAILAH CITA-CITAMU SEPERTI MENGCAPAI AKHIR SEBUAH FILE BATCH!" atau "KERJA KERAS ADALAH AUTOEXEC.BAT MENUJU SUKSES!".

Di dalam gudang server, aroma debu bercampur dengan bau ozon samar dari monitor tua dan suara dengungan rendah kipas pendingin PC 386 yang bekerja keras memproses ribuan permintaan C:\> setiap detiknya. Guntur duduk di kursi plastik reyot di depan konsol, mengetikkan perintah LOGIN GUNTURP dengan kata sandi PASSWORD123 (kebijakan keamanan siber Kemenkominfo Absolut memang legendaris karena kesederhanaannya).

Prompt C:\> muncul. Guntur mulai mengetikkan perintah-perintah diagnostik standar: DIR, CHKDSK, MEM. Semuanya tampak normal, membosankan seperti biasa. Namun, saat ia iseng mengetik DIR /A untuk melihat file tersembunyi, sesuatu yang aneh muncul di antara daftar file sistem standar seperti IO.SYS, MSDOS.SYS, dan COMMAND.COM. Sebuah direktori tersembunyi bernama RAHASIA.

Jantung Guntur berdegup sedikit lebih kencang. Ini di luar prosedur. Tidak ada direktori bernama RAHASIA dalam manual operasi standar setebal bantal guling itu. Dengan jari gemetar karena campuran antara antusiasme dan ketakutan akan teguran dari atasannya, ia mengetik: CD RAHASIA.

Prompt berubah menjadi C:\RAHASIA>. Guntur menahan napas, lalu mengetik DIR.

Hanya ada satu file di dalamnya: PUISI.TXT.

Kekecewaan menyergap Guntur seperti tagihan kartu kredit di akhir bulan. Rahasia? Puisi? Ia mengetik TYPE PUISI.TXT.

Di layar muncul baris-baris teks:

Disket berputar, melodi sunyi,  
Di bawah langit DOS yang abadi.  
Bit dan byte menari ria,  
Oh, betapa indahnya data.

Kabel serial, penghubung jiwa,  
Kecepatan baud, cinta membara.  
Error 67, jaringan terputus,  
Hatiku hancur, bagai disket tergores.

Guntur mendengus. Puisi yang buruk sekali. Siapa yang repot-repot menyembunyikan puisi sejelek ini di server utama? Ini pasti kerjaan iseng salah satu teknisi magang yang kelebihan waktu luang dan kekurangan apresiasi sastra. Guntur mengangkat bahu, mengetik CD.. dan LOGOUT, lalu kembali ke mejanya, merasa sedikit lebih hampa dari sebelumnya. Misteri yang ternyata hanya sekumpulan bait payah.

## Bisikan Baud Rate Rendah

Namun, rasa penasaran Guntur tidak sepenuhnya padam. Sesuatu tentang direktori RAHASIA itu terasa janggal. Kenapa disembunyikan jika isinya hanya puisi buruk? Keesokan harinya, saat jam makan siang, ia menyelinap ke ruang kerja Seruni Lembayung, teknisi modem eksentrik di Divisi Perangkat Keras Antik dan Konektivitas Tak Lazim.

Ruang kerja Seruni lebih mirip laboratorium ilmuwan gila daripada kantor teknisi. Dindingnya dipenuhi rak-rak berisi modem-modem dari berbagai zaman, mulai dari akustik coupler besar hingga modem internal ISA card yang sudah menguning. Kabel-kabel menjuntai seperti tanaman rambat elektronik, dan udara dipenuhi aroma solder panas dan debu komponen tua. Di tengah ruangan, Seruni sedang khusyuk "berbicara" dengan sebuah modem eksternal US Robotics Sportster 28.8k yang mengeluarkan serangkaian bunyi bip dan derit ritmis.

"Dia bilang," Seruni bergumam tanpa menoleh, "bahwa fluktuasi tegangan di jalur telepon nomor 7 disebabkan oleh tupai yang sedang mencoba mengubur kacang di kotak persimpangan."

Guntur sudah terbiasa dengan keanehan Seruni. "Seruni, aku perlu bantuanmu."

Seruni akhirnya menoleh, matanya berbinar di balik kacamata tebal berlensa bulat. "Ah, Guntur! Ada masalah dengan protokol V.42bis lagi? Atau mungkin handshaking MNP 5 yang tidak mau bersalaman?"

"Bukan," kata Guntur. "Ini tentang sesuatu yang kutemukan di server utama. Direktori tersembunyi bernama RAHASIA."

Ia menceritakan penemuannya tentang PUISI.TXT. Seruni mendengarkan dengan saksama, jari-jarinya mengetuk-ngetuk ritmis casing modem di depannya.

"Puisi?" Seruni mengerutkan kening. "Itu aneh. Sangat tidak efisien. Kenapa tidak disimpan dalam format .DOC atau setidaknya .WRI? Menyimpannya sebagai .TXT polos itu seperti mengirim surat penting tanpa amplop."

"Itulah yang kupikirkan," kata Guntur. "Rasanya ada yang tidak beres. Seperti ada sesuatu di baliknya."

Seruni tiba-tiba berdiri tegak. "Mungkin... mungkin itu bukan sekadar teks!" Matanya membelalak. "Bagaimana jika itu adalah data yang disamarkan? Data yang hanya bisa dibaca dengan cara yang benar?"

"Maksudmu?"

"Pernah dengar tentang steganography tingkat rendah?" tanya Seruni, mulai mondar-mandir di antara tumpukan modemnya. "Menyembunyikan informasi bukan di dalam bit-bit data itu sendiri, tapi dalam cara data itu ditransmisikan atau ditampilkan?"

Guntur menggeleng. Kedengarannya seperti sesuatu dari novel spionase murahan.

"Bagaimana jika," lanjut Seruni, nadanya semakin bersemangat, "puisi itu hanya umpan? Bagaimana jika informasi sebenarnya hanya muncul jika kau mengakses file itu dengan parameter yang sangat spesifik? Parameter yang tidak standar?"

Guntur teringat sesuatu. Di rumah, di dalam kotak kayu tua warisan kakeknya, ia menyimpan koleksi modem antik. Kakeknya adalah seorang radio ham dan penggemar awal bulletin board system (BBS). Di antara koleksi itu, ada satu modem yang sangat aneh, sebuah prototipe eksperimental yang berjalan pada kecepatan baud rate yang tidak pernah diadopsi secara massal: 75.1 bps. Angka yang ganjil dan sangat lambat, membuatnya praktis tidak berguna untuk apa pun. Sampai sekarang, mungkin?

"Aku punya ide," kata Guntur. "Tapi ini agak gila."

## Perintah Tersembunyi di Balik Bait

Malam itu, Guntur dan Seruni menyelinap kembali ke gudang server 386. Guntur membawa modem 75.1 bps antik miliknya, sebuah kotak logam berat dengan lampu-lampu indikator yang berkedip redup. Seruni membawa tas penuh kabel adapter, null modem, dan sebuah laptop Toshiba T1000 tua yang layarnya monokrom biru kehijauan.

Dengan hati-hati, mereka menghubungkan laptop Seruni ke port serial server 386 menggunakan kabel null modem. Kemudian, Guntur menghubungkan modem 75.1 bps ke laptop. Seruni mengetikkan serangkaian perintah AT yang rumit di program terminal laptopnya, memaksa koneksi serial berjalan pada kecepatan super lambat 75.1 bps.

"Oke," bisik Seruni. "Sambungan terjalin. Kecepatan dikunci pada 75.1 bps. Sekarang, coba akses file itu lagi."

Guntur, melalui terminal laptop Seruni, kembali login ke server. Ia mengetik CD RAHASIA, lalu ragu sejenak. "Bagaimana kita menampilkannya?"

"Jangan pakai TYPE biasa," kata Seruni. "Itu terlalu cepat. Coba pakai opsi /P untuk page by page. Mungkin jeda antar halaman itu kuncinya."

Guntur mengetik: TYPE PUISI.TXT /P.

Layar terdiam sejenak. Kemudian, baris pertama puisi muncul: Disket berputar, melodi sunyi,

Di bawahnya, alih-alih baris kedua, muncul sesuatu yang lain: 2°15'LS 108°30'BT

Guntur dan Seruni saling pandang. Itu koordinat geografis.

Guntur menekan spasi. Baris kedua puisi muncul: Di bawah langit DOS yang abadi.

Di bawahnya: CHKDSK /F

Spasi lagi. Baris ketiga puisi: Bit dan byte menari ria,

Di bawahnya: 5°40'LU 95°20'BT

Spasi. Baris keempat: Oh, betapa indahnya data.

Di bawahnya: CHKDSK /F

Mereka melanjutkan, menekan spasi perlahan. Setiap baris puisi diikuti oleh sebaris koordinat atau perintah CHKDSK /F yang berulang. Puisi buruk itu ternyata hanyalah lapisan tipis yang menyembunyikan pesan aneh ini.

"Koordinat... dan perintah untuk memeriksa dan memperbaiki disk," gumam Seruni. "Apa artinya ini?"

"Aku tidak tahu," kata Guntur. "Tapi koordinat pertama itu... sepertinya tidak terlalu jauh dari sini. Dekat pantai selatan."

Tiba-tiba, pintu gudang berderit terbuka. Sosok tinggi kurus berdiri di ambang pintu, siluetnya tergambar di bawah cahaya lampu lorong yang redup. Itu adalah Bapak Rekso Wadono, Kepala Sub-Bagian Pengelolaan Titik Koma dan Garis Miring, atasan Guntur secara tidak langsung dan sosok paling birokratis sekaligus misterius di seluruh kementerian.

Pak Rekso melangkah masuk, sepatunya tidak menimbulkan suara di lantai beton. Wajahnya yang penuh kerutan tampak tenang, hampir seperti topeng. "Selamat malam, Guntur, Seruni. Sedang melakukan lembur untuk DEFRAG arsip lama?" tanyanya dengan suara datar yang khas.

Guntur dan Seruni membeku. Seruni dengan cepat mencoba menutup laptop, tapi terlambat. Pak Rekso sudah melihat layar.

"Ah," katanya, mendekat. "Menemukan file konfigurasi sekunder saya, rupanya."

"File... konfigurasi?" tanya Guntur gugup.

Pak Rekso tersenyum tipis, senyum yang tidak mencapai matanya. "Tentu saja. PUISI.TXT. Sangat puitis, bukan? Sebuah metafora untuk keteraturan yang coba saya tanamkan." Ia menunjuk ke layar. "Koordinat itu? Hanya penanda lokasi warung pecel lele favorit saya. Saya sering lupa alamatnya."

Guntur dan Seruni saling pandang, bingung. Pecel lele?

"Lalu... perintah CHKDSK /F itu?" tanya Seruni hati-hati.

"Oh, itu," Pak Rekso melambaikan tangannya dengan santai. "Hanya rutinitas pemeliharaan sistem. Memastikan semua 'sektor' di jaringan ini berfungsi dengan baik. Semacam... penyesuaian mental."

Penyesuaian mental? Guntur merasa bulu kuduknya berdiri.

"Anda lihat," lanjut Pak Rekso, nadanya menjadi sedikit lebih bersemangat, seperti seorang profesor yang menjelaskan teori favoritnya. "Internet DOS ini bukan sekadar jaringan komunikasi. Itu adalah alat. Alat untuk membawa keteraturan pada kekacauan pikiran kolektif bangsa ini. Setiap kali pengguna login dan melihat prompt C:\>, sebuah paket CHKDSK /F kecil dikirimkan ke alam bawah sadar mereka."

"Apa... apa efeknya?" tanya Guntur ngeri.

"Efeknya minimal tapi signifikan," jawab Pak Rekso bangga. "Meningkatkan kepatuhan pada prosedur standar. Mendorong pemikiran linear. Menumbuhkan apresiasi terhadap formulir yang diisi dengan benar. Membuat orang secara naluriah ingin mengurutkan koleksi perangko mereka berdasarkan warna dan denominasi. Memperbaiki 'bad sector' dalam pemikiran yang tidak disiplin."

Jadi itu sebabnya rapat RT di kompleks Guntur akhir-akhir ini selalu membahas efisiensi penjadwalan siskamling dengan diagram alir dan analisis SWOT. Itu sebabnya tetangganya tiba-tiba terobsesi melipat pakaian dalam berdasarkan tanggal kadaluwarsa (jika ada). Internet DOS adalah alat kontrol pikiran massal yang sangat, sangat birokratis dan aneh.

"Tapi... kenapa DOS?" tanya Seruni. "Kenapa tidak pakai teknologi yang lebih canggih?"

Pak Rekso mendengus. "Terlalu rumit. Terlalu banyak grafis, terlalu banyak distraksi. DOS itu murni. Logis. Terstruktur. Seperti birokrasi yang ideal. CHKDSK /F adalah perintah yang elegan, sederhana, langsung ke intinya: temukan kesalahan, perbaiki. Apa lagi yang Anda butuhkan?"

Guntur merasa mual. Selama ini ia hanyalah pion kecil dalam skema gila seorang birokrat tua yang ingin men-defrag otak seluruh negeri.

"Anda tidak bisa melakukan ini!" seru Guntur.

Pak Rekso menatapnya dengan dingin. "Kenapa tidak? Keteraturan adalah keindahan, Guntur. Kepatuhan adalah efisiensi. Dan CHKDSK /F adalah kuasnya." Ia berbalik. "Sekarang, jika kalian permisi, saya harus mengisi laporan insiden keamanan ini. Butuh tujuh rangkap, tentu saja."

## Format C Pembebasan

Saat Pak Rekso berjalan menuju pintu, Guntur bertukar pandang panik dengan Seruni. Mereka tidak bisa membiarkan ini terus berlanjut. Kontrol pikiran melalui DOS? Itu terlalu absurd, bahkan untuk standar Kemenkominfo Absolut.

"Modemnya!" bisik Seruni mendesak. "Masih terhubung?"

Guntur mengangguk.

"Apa ada perintah DOS yang bisa... mengacaukan semuanya?" tanya Seruni.

Guntur berpikir keras. Perintah destruktif? Sesuatu yang bisa membatalkan efek CHKDSK /F? Sesuatu yang... kacau? Lalu ia teringat keluhan Ibu Puspita tadi pagi.

FORMAT C:

Itu dia! Perintah paling ditakuti di era DOS. Tapi apa efeknya jika dikirim ke "server" utama yang sebenarnya adalah pusat kontrol pikiran?

"Aku punya ide," bisik Guntur. "Tapi ini sangat berisiko."

"Lebih berisiko daripada hidup di negara yang terobsesi mengurutkan laci kaus kaki?" balas Seruni.

Guntur menarik napas dalam-dalam. Dengan tangan gemetar, ia mengetikkan perintah itu di terminal laptop Seruni, melalui koneksi 75.1 bps yang lambat namun kini terasa seperti satu-satunya harapan:

FORMAT C: /Y

Ia menekan Enter.

Untuk sesaat, tidak terjadi apa-apa. Pak Rekso sudah hampir mencapai pintu. Lalu, dari speaker PC 386 tua itu, terdengar bunyi beep yang aneh, disusul serangkaian bunyi klik dan derit yang tidak biasa. Lampu indikator hard drive berkedip-kedip tak menentu.

Di luar gudang, di seluruh kota, sesuatu yang aneh mulai terjadi. Orang-orang yang sedang khusyuk merapikan rak buku berdasarkan tinggi dan warna sampul tiba-tiba berhenti. Para birokrat yang sedang menyusun memo internal dengan margin presisi 0.1 mm mendadak merasa ingin melakukan sesuatu yang... tidak terstruktur.

Di sebuah taman kota, sekelompok pensiunan yang sedang bermain catur dengan langkah-langkah terukur tiba-tiba bangkit dan mulai menari poco-poco tanpa musik. Di kantor polisi, petugas yang sedang mengisi laporan kehilangan kucing dengan formulir rangkap lima tiba-tiba mulai meneriakkan, "COPY CON LAPORAN.TXT! CTRL+Z! ENTER!"

Kekacauan merebak. Bukan kekacauan anarkis, tapi kekacauan yang riang dan absurd. Perintah FORMAT C: yang dikirim melalui koneksi lambat itu tidak menghapus data server, tapi sepertinya telah mengacaukan logika inti program kontrol pikiran Pak Rekso, mengganti rutinitas CHKDSK /F dengan semacam subrutin tarian poco-poco massal dan teriakan perintah DOS acak.

Pak Rekso berbalik, wajahnya pucat pasi saat mendengar suara samar tarian poco-poco dari luar. Ia menatap Guntur dan Seruni dengan pandangan tidak percaya. "Apa... apa yang telah kalian lakukan?"

"Hanya melakukan sedikit... pemformatan ulang," jawab Guntur, mencoba terdengar berani.

Pak Rekso menghela napas panjang, tampak lelah tiba-tiba. Ia berjalan ke meja terdekat, mengambil setumpuk formulir kosong (Formulir LKA-001: Laporan Kerusakan Aset Negara), dan mulai menulis. "Baiklah. Sepertinya saya harus menjelaskan anomali tarian massal ini kepada Menteri. Semoga saja beliau sedang tidak sibuk men-defrag jadwal golfnya."

## Epilog di Era Prompt Baru

Beberapa minggu kemudian, suasana di Kemenkominfo Absolut kembali normal, atau setidaknya, senormal mungkin di tempat seperti itu. Kegilaan poco-poco massal perlahan mereda, meskipun beberapa warga dilaporkan masih suka meneriakkan COPY CON saat memesan makanan.

Pak Rekso Wadono dipindahtugaskan ke Bagian Arsiparis Dokumen Tidak Aktif di lantai basement minus empat, sebuah tempat yang bahkan lebih terpencil dari gudang server. Kabarnya, ia menghabiskan hari-harinya mencoba menerapkan sistem FAT16 pada tumpukan dokumen kertas.

Guntur Prahara, secara mengejutkan, dipromosikan. Bukan karena keberaniannya (yang secara resmi diklasifikasikan sebagai "kesalahan prosedur yang tidak disengaja namun menghasilkan efek samping positif yang tidak terduga"), tetapi karena tidak ada orang lain yang mengerti cara kerja modem 75.1 bps itu. Ia kini menjabat sebagai Kepala Sub-Bagian Pemeliharaan Bunyi Beep Startup dan Konektivitas Non-Standar. Pekerjaannya tidak kalah membingungkan, tapi setidaknya ia punya ruangan sendiri, meskipun bersebelahan dengan ruang penyimpanan toner bekas.

Seruni Lembayung kembali ke laboratorium modemnya, kini yakin bahwa modem tidak hanya bisa berkomunikasi dengan tupai, tapi juga memiliki selera humor yang aneh.

Internet DOS tetap ada, masih menampilkan prompt C:\> yang ikonik. Namun, ada satu perubahan kecil. Berkat campur tangan Guntur dan Seruni (yang tidak pernah diakui secara resmi), jika pengguna yang beruntung mengetikkan perintah rahasia POCOPOCO.EXE dan menekan Enter, layar akan menampilkan animasi ASCII sederhana: sesosok orang tongkat menari poco-poco dengan gembira diiringi bunyi beep internal speaker PC. Sebuah pengingat kecil bahwa bahkan dalam sistem yang paling kaku dan absurd sekalipun, kadang-kadang yang dibutuhkan hanyalah perintah FORMAT C: yang tepat waktu.

---

**Illustration:** "A dimly lit, dusty basement server room. In the center, an old, yellowed IBM PC AT 386 computer with its monitor displaying C:\>FORMAT C: /Y. Standing nervously beside it are a young man in a slightly-too-large office shirt (Guntur) and a woman with wild hair and thick glasses (Seruni) holding a strange, bulky antique modem with blinking lights connected by messy cables. In the doorway, an elderly, stern-looking bureaucrat in a suit (Pak Rekso) looks on in horror as outside the doorway, faint silhouettes of people can be seen inexplicably dancing the poco-poco under dim hallway lights. The overall style should be absurd, slightly retro-tech, and comedic."
