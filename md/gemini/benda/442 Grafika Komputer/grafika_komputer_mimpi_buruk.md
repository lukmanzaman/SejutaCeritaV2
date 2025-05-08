# Rendering Kegelisahan di Monitor Keempat

Budi Polygon menghela napas panjang, udara beraroma debu sirkuit dan kopi basi memenuhi paru-parunya. Mimpi buruk semalam masih terasa lengket di pelipisnya, bukan karena seram, tapi karena resolusinya yang memalukan. Sesosok entitas mengerikan—setidaknya Budi *menganggapnya* mengerikan—mengejarnya melintasi koridor tak berujung yang teksturnya pecah dan mengulang secara janggal. Yang paling mengganggu Budi bukanlah potensi ancaman jiwa, melainkan fakta bahwa entitas itu hanya memiliki sekitar 200 poligon. Sangat tidak efisien untuk standar horor modern.

Kisah ini mengikuti Budi, seorang seniman grafis 3D yang terobsesi, saat mimpi buruknya mulai merembes ke dunia nyata dalam bentuk artefak visual yang aneh dan menggelikan. Dihantui oleh monster *low-poly* dan dikejar tenggat waktu dari bosnya yang sama sekali tidak memahami apa itu *ambient occlusion*, Budi harus menemukan cara untuk me-render ulang realitasnya sebelum semuanya menjadi *crash*.

## Bab Satu: Vertex yang Menyesatkan

Kantor PT Grafika Imaji Nusantara terletak di lantai tiga sebuah ruko yang dulunya adalah toko grosir alat pancing. Sisa-sisa kejayaan masa lalunya masih terlihat dari beberapa kail berkarat yang menggantung di langit-langit dan bau samar umpan pelet yang muncul setiap kali AC sentral rewel, yang mana sering terjadi. Budi Polygon duduk di depan empat monitornya yang disusun melingkar seperti kokpit pesawat luar angkasa versi anggaran terbatas. Monitor keempat, sebuah CRT tua yang diselamatkan dari gudang, khusus menampilkan log *rendering* dan, belakangan ini, pesan-pesan aneh yang tampak seperti *error code* dari alam bawah sadarnya.

"Budi! Laporan progresi proyek Klien Kecap Manis Cap Tapir Terbang sudah sampai mana?" Suara Pak Silinder, kepala divisi yang bentuk kepalanya memang agak silindris, memecah keheningan yang hanya diisi dengungan komputer.

Budi tersentak. "Eh, iya, Pak! Sedang proses *baking texture*, Pak. Sedikit lagi selesai," jawabnya, buru-buru meminimalkan jendela forum daring berjudul "Mengatasi Nightmare Rendering Glitches pada Otak Manusia v. Beta".

Pak Silinder mendekat, mengernyitkan dahi melihat layar Budi yang dipenuhi garis-garis dan angka. "Saya tidak mau tahu soal *baking-baking* itu. Pokoknya besok pagi, botol kecap itu harus terlihat... *menggiurkan*. Seperti benar-benar ingin diminum langsung dari botolnya."

Budi menelan ludah. "Tapi, Pak, itu kecap manis. Bukan minuman..."

"Detail!" potong Pak Silinder. "Yang penting *appetizing*! Berkilau! Kalau perlu, tambahkan efek *lens flare* seperti di film-film Star Battles itu!"

Budi mengangguk pasrah. Menjelaskan prinsip pencahayaan realistis kepada Pak Silinder sama efektifnya dengan mencoba menginstal driver kartu grafis terbaru pada mesin ketik. Fokusnya kembali terpecah ketika monitor keempat berkedip menampilkan pesan baru: `WARNING: Low polygon count detected in Sector 7G (Subconscious). Potential emotional clipping imminent.`

"Sial," gumam Budi. "Pasti gara-gara Genderuwo semalam. *UV mapping*-nya berantakan sekali."

Mimpi buruk Budi memang unik. Sejak ia secara tidak sengaja menumpahkan sekaleng minuman energi merek "Voltase!" ke *motherboard* komputernya saat sedang melakukan *overclocking* gila-gilaan sambil menonton dokumenter tentang geometri non-Euclidean, mimpinya berubah menjadi semesta 3D yang belum selesai di-render. Hantu-hantu tampak seperti model kasar dari tutorial awal "Belender untuk Pemula", tekstur lingkungan sering kali hilang digantikan warna magenta solid penanda *error*, dan hukum fisika terasa seperti diatur oleh *physics engine* yang masih dalam tahap *alpha*.

Semalam, misalnya, ia dikejar oleh sesuatu yang seharusnya Pocong, tapi karena *rigging*-nya bermasalah, hantu itu bergerak dengan cara melayang beberapa senti di atas tanah sambil melakukan *T-pose* permanen. Itu lebih membingungkan daripada menakutkan. Lalu ada Kuntilanak yang rambutnya kaku seperti terbuat dari beberapa bidang datar hitam dengan *alpha channel* yang gagal dimuat, memperlihatkan latar belakang mimpi yang seharusnya tertutup.

Yang lebih mengkhawatirkan, efek samping mimpi buruk ini mulai bocor ke dunia nyata. Pagi itu, saat menyeduh kopi, Budi bersumpah melihat *wireframe* cangkirnya selama sepersekian detik. Kemudian, bayangan kucing tetangga di tembok tampak memiliki *aliasing* yang jelas di tepiannya.

Mbak Retno Raster, rekan kerjanya yang duduk di kubikel sebelah—dipisahkan oleh partisi triplek yang ditempeli poster motivasi bergambar kucing memakai helm proyek—mencondongkan tubuhnya. "Kenapa, Bud? Kelihatan kusut kayak *mesh* yang di-*subdivide* kebanyakan."

"Mimpi buruk lagi, Mbak," keluh Budi. "Dan resolusinya makin parah. Semalam ada Tuyul, tapi teksturnya cuma 128x128 piksel. Blur banget."

Mbak Retno menyesap teh melatinya. "Sudah coba di-*defragment* otaknya sebelum tidur? Atau mungkin perlu *update driver* spiritual? Kata Mbah Google, kadang mimpi buruk itu sinyal dari leluhur yang minta dibelikan pulsa data."

Budi menghela napas lagi. Saran Mbak Retno sering kali merupakan perpaduan aneh antara teknologi informasi dan kearifan lokal yang dipahaminya separuh-separuh. "Saya rasa masalahnya lebih teknis, Mbak. Mungkin ada *memory leak* di lobus temporal saya."

Monitor keempat kembali berkedip: `ERROR 404: Nightmare Entity 'Genderuwo_LowPoly_v2' not found. Replaced with default cube.`

Budi membelalak. "Nah, kan! Ada aset yang korup!"

## Bab Dua: Debugging Kuntilanak dan Deadline Kecap

Hari-hari Budi menjadi semakin aneh. Efek visual dari mimpi buruknya semakin sering muncul di dunia nyata, meski hanya sekilas dan sering kali hanya dilihat olehnya. Saat rapat pagi, ia melihat *bounding box* hijau tipis mengelilingi kepala Pak Silinder setiap kali beliau berbicara terlalu keras. Ketika makan siang di warteg seberang kantor, kuah rendang di piringnya sesaat tampak memiliki *shader* metalik yang aneh.

"Ini tidak bisa dibiarkan," gumam Budi pada suatu sore, sambil menatap pantulan dirinya di layar monitor yang mati. Matanya sedikit cekung, rambutnya acak-acakan seperti model rambut karakter figuran yang dibuat terburu-buru. "Aku harus memperbaiki *rendering engine* mimpiku."

Ia memutuskan untuk melakukan pendekatan sistematis, layaknya men-debug sebuah program. Pertama, ia mencoba mengidentifikasi *trigger*-nya. Apakah minuman energi "Voltase!"? Ia berhenti meminumnya, tapi mimpi buruk *low-poly* tetap datang. Apakah karena terlalu lama menatap layar? Ia mencoba bekerja dengan kacamata anti-radiasi khusus yang lensanya berwarna kuning stabilo, membuatnya tampak seperti lalat raksasa yang modis, tapi tidak ada perubahan.

Kemudian ia mencoba menganalisis konten mimpi itu sendiri. Ia mulai mencatat detail setiap mimpi buruk: entitas apa yang muncul, bagaimana kualitas modelnya, teksturnya, animasinya, dan *bug* visual apa saja yang terjadi.

*   **Malam ke-1:** Dikejar Kuntilanak. Model: sekitar 500 poligon. Tekstur rambut: 256x256, tiling error terlihat jelas. Bug: Sesekali menembus geometri dinding.
*   **Malam ke-2:** Terjebak di rumah kosong bersama Genderuwo. Model: 700 poligon (peningkatan!), tapi *normal map* terbalik, membuatnya tampak penyok di tempat yang salah. Bug: *Physics ragdoll* aktif saat tersandung, membuatnya terjatuh dengan cara yang komikal.
*   **Malam ke-3:** Ujian Matematika Dimensi Keempat diawasi oleh Dosen Siluman Ular. Model Dosen: Cukup detail (sekitar 5000 poligon), tapi tekstur kulit ularnya tampak seperti *placeholder* bertuliskan "Texture\_Ular\_Final\_FIXED\_v3.jpg". Bug: Formula di papan tulis sering mengalami *Z-fighting* dengan papan tulis itu sendiri.

"Pola apa ini?" Budi bergumam sambil menatap catatannya. "Kualitas modelnya naik turun, tapi selalu ada *bug* visual. Rasanya seperti ada yang mencoba mengoptimalkan performa mimpi dengan mengorbankan kualitas aset."

Di kantor, tekanan dari proyek Kecap Manis Cap Tapir Terbang semakin meningkat. Pak Silinder mondar-mandir di belakang Budi, sesekali memberikan komentar "konstruktif" seperti, "Kurang *shiny*, Budi!" atau "Itu bayangannya kok gitu? Harusnya lebih... *dramatis*!"

"Pak, ini simulasi pencahayaan studio standar. Kalau terlalu dramatis nanti tidak realistis," Budi mencoba menjelaskan dengan sabar.

"Realisme itu membosankan!" sergah Pak Silinder. "Klien kita jualan kecap, bukan dokumenter alam! Tambahkan saja kilauan bintang di tutup botolnya!"

Budi memijat pelipisnya. Antara Pak Silinder dan mimpi buruknya, ia tidak yakin mana yang lebih surealis. Sore itu, saat sedang mencoba mengatur *specular map* pada botol kecap agar terlihat "menggiurkan" tanpa membuatnya tampak seperti terbuat dari krom cair, monitor keempatnya menampilkan pesan yang lebih mengkhawatirkan: `CRITICAL ERROR: Unstable Nightmare Geometry leaking into Reality Buffer. Potential for polygon overflow.`

Tiba-tiba, *mouse* di tangan Budi terasa aneh. Ia mengangkatnya dan melihat ujung kabelnya tampak sedikit... bergerigi. Seperti *aliasing* pada tepi objek 3D. Lalu, sudut meja kerjanya terlihat sedikit patah-patah, seolah-olah terdiri dari beberapa poligon besar, bukan permukaan halus.

"Oke, ini mulai serius," bisik Budi. Ia melirik ke arah Mbak Retno, yang sedang asyik merapikan koleksi kaktus mininya di meja. "Mbak Retno, lihat deh sudut meja saya. Agak aneh nggak?"

Mbak Retno mendekat, memicingkan mata. "Hmm? Biasa aja, Bud. Mungkin kamu kurang piknik. Mata kamu jadi kayak kamera VGA zaman baheula."

Budi panik. Apakah hanya dia yang melihatnya? Apakah *rendering engine* realitasnya sendiri yang mulai bermasalah?

Ia teringat sesuatu. Kartu grafis di komputernya, sebuah "GeoForce RTX 9090 Super Ultra OC Edition" KW yang dibelinya dari forum daring dengan harga mencurigakan murah. Mungkinkah kartu grafis itu penyebabnya? Mungkin *overclocking* gila-gilaan tempo hari tidak hanya merusak mimpi buruknya, tapi juga persepsinya terhadap realitas?

"Aku harus memeriksanya," tekad Budi.

## Bab Tiga: Operasi Jantung GeoForce KW

Malam itu, Budi tidak langsung pulang. Ia menunggu sampai kantor sepi, hanya diterangi lampu darurat yang berkedip-kedip dan dengungan server di sudut ruangan yang kadang mengeluarkan suara seperti orang menggerutu. Dengan hati-hati, ia membuka *casing* komputernya yang penuh stiker band indie dan logo perangkat lunak bajakan.

Di jantung mesin itu, bertengger kartu grafis GeoForce KW-nya. Warnanya sedikit pudar, dan beberapa kapasitor tampak agak menggembung. Budi menyinari dengan senter ponselnya. Ada bekas hangus samar di dekat salah satu *chip memory*.

"Aha!" bisik Budi. "Pasti ini biang keroknya."

Ia mengambil obeng set presisi yang selalu dibawanya di tas—bersama sekotak permen jahe dan buku manual tebal tentang *topology optimization*—dan mulai membongkar kartu grafis itu dengan keahlian seorang ahli bedah jam. Setiap sekrup dilepas dengan hati-hati, setiap komponen diperiksa di bawah cahaya senter.

Saat itulah ia menemukan anomali. Di balik pendingin aluminium yang agak bengkok, tertempel sebuah *chip* kecil yang tidak terlihat seperti komponen standar. Warnanya hitam kusam, tanpa merek atau nomor seri. Hanya ada sebuah simbol aneh terukir di permukaannya: spiral yang terputus-putus.

"Apa ini?" Budi bergumam. Ia mencoba mencari informasi tentang *chip* aneh itu di internet menggunakan tabletnya, tapi tidak menemukan apa pun. Seolah-olah *chip* itu tidak seharusnya ada.

Tiba-tiba, monitor keempatnya, yang masih terhubung meski komputer utama mati, menyala sendiri. Layarnya menampilkan gambar statis—noise putih dan hitam—tapi Budi merasa ada pola tersembunyi di dalamnya. Ia memicingkan mata. Pola itu... tampak seperti denah. Denah koridor tak berujung dari mimpi buruknya.

Dan di tengah denah itu, ada titik merah berkedip, tepat di lokasi di mana entitas 200 poligon itu biasanya muncul. Di bawah titik itu, ada teks: `Primary Nightmare Node: Active. Signal Source: Unknown Chipset [UID: Spiral_Patah]`.

Jantung Budi berdegup kencang. Jadi, *chip* aneh inilah sumber masalahnya? Apakah ini semacam... *hardware* mimpi buruk? Teknologi macam apa ini? Siapa yang membuatnya? Dan kenapa berakhir di kartu grafis KW yang dibelinya dari akun bernama "GudangKomponenAjaib69"?

Pertanyaan-pertanyaan itu berputar di kepalanya seperti *loading screen* yang macet. Ia harus melepaskan *chip* itu. Tapi bagaimana? *Chip* itu tampak tersolder langsung ke papan sirkuit kartu grafis.

Budi teringat sesuatu yang dikatakan Mbak Retno tempo hari, saat komputernya *crash* di tengah *rendering* penting. "Coba diketok pelan-pelan, Bud. Kadang komponen yang longgar bisa balik ke tempatnya." Saran itu terdengar bodoh secara teknis, tapi dalam situasi absurd ini, mungkin saja berhasil.

Dengan sangat hati-hati, Budi mengambil gagang obengnya dan mengetuk *chip* hitam itu beberapa kali. Tidak terlalu keras, hanya cukup untuk menimbulkan getaran.

*Tuk... tuk... tuk...*

Tiba-tiba, terdengar suara *glitch* audio yang keras dari speaker komputernya yang seharusnya mati. Monitor keempat menampilkan serangkaian karakter acak sebelum layarnya menjadi hitam. Lalu, lampu di ruangan kantor berkedip-kedip hebat. Udara terasa dingin.

Dari sudut matanya, Budi melihat sesuatu bergerak di dekat mesin fotokopi tua di ujung ruangan. Sosok itu buram dan tidak jelas, seperti hologram yang sinyalnya buruk. Bentuknya... seperti Genderuwo. Tapi kali ini, poligonnya jauh lebih banyak. Teksturnya lebih detail, meskipun masih ada sedikit *seam* yang terlihat di bagian bahunya.

Sosok itu menoleh ke arah Budi. Matanya merah menyala, seperti LED indikator *error*. Ia membuka mulutnya, dan suara yang keluar adalah campuran geraman rendah dan suara *static* modem *dial-up*.

"Kenapa... resolusiku... diperbaiki?" Suara itu terdengar serak dan digital. "Aku... lebih suka... *low-poly*. Lebih... retro."

Budi terpaku. Genderuwo itu tampak kesal karena *upgrade* visualnya. Ini adalah tingkat absurditas baru yang bahkan Budi belum pernah bayangkan.

"Ma-maaf," gagap Budi, sambil tanpa sadar mencengkeram obengnya. "Saya cuma coba memperbaiki *bug*..."

"Bug?" Genderuwo itu melangkah maju, gerakannya kini lebih halus, tidak lagi *ragdoll* saat tersandung kabel. "Itu bukan *bug*, itu *fitur*! Karakter! Sekarang aku terlihat generik! Seperti monster rendahan dari game AAA murahan!"

Di belakang Genderuwo itu, Budi melihat sosok lain muncul dari balik lemari arsip. Kuntilanak. Rambutnya kini tergerai indah, setiap helai tampak di-render dengan *shader* rambut canggih. Wajahnya tidak lagi buram, memperlihatkan detail yang... cukup menyeramkan, tapi juga agak membosankan menurut standar Budi.

"Dia benar," kata Kuntilanak itu, suaranya jernih tapi dingin. "Keunikan kami hilang. Kami sekarang hanya... aset horor resolusi tinggi."

Budi mundur perlahan. Rupanya, memperbaiki *rendering engine* mimpi buruknya memiliki konsekuensi yang tidak terduga. Para penghuni mimpi itu tidak suka di-*upgrade*. Mereka lebih nyaman dengan estetika *low-poly* yang penuh *glitch*.

"Jadi... kalian mau apa?" tanya Budi, mencoba terdengar tenang padahal lututnya terasa seperti *jelly*.

Genderuwo itu menggeram. "Kembalikan *setting*-an kami! Turunkan lagi resolusinya! Beri kami *aliasing*! Beri kami *texture popping*!"

"Kami ingin *bug* kami kembali!" timpal Kuntilanak.

Budi menatap kartu grafis di tangannya, lalu ke arah dua entitas mimpi buruk beresolusi tinggi yang menuntut *downgrade*. Ini benar-benar situasi paling aneh dalam hidupnya. Mungkin lebih aneh dari saat ia mencoba menjelaskan konsep *subsurface scattering* kepada neneknya.

## Bab Empat: Rollback ke Resolusi Rendah

Situasi semakin genting. Genderuwo HD dan Kuntilanak HQ kini berdiri mengancam di depannya, menuntut pengembalian ke era grafis mimpi buruk yang lebih primitif. Budi harus berpikir cepat. Bagaimana cara me-*rollback* kualitas visual makhluk-makhluk ini?

"Oke, oke! Tenang!" seru Budi, mengangkat tangannya. "Mungkin... mungkin saya bisa membalikkan prosesnya."

Ia melirik ke *chip* hitam misterius di kartu grafisnya. Mengetuknya tadi tampaknya memperbaiki sinyal, meningkatkan resolusi mimpi. Mungkin jika ia... melakukan sesuatu yang berlawanan?

"Saya perlu... mengganggu sinyalnya lagi!" pikir Budi. Tapi bagaimana? Mengetuknya lagi mungkin hanya akan membuatnya lebih stabil. Ia perlu sesuatu yang bisa menyebabkan interferensi.

Matanya tertuju pada kaleng minuman energi "Voltase!" yang setengah kosong di mejanya, sisa dari sebelum ia memutuskan berhenti meminumnya. Ide gila melintas di benaknya. Ide yang sangat buruk dari sudut pandang teknis, tapi dalam dunia yang logikanya sudah terbalik ini, mungkin saja berhasil.

"Maafkan aku, GeoForce KW," gumam Budi pada kartu grafisnya. Lalu, dengan gerakan cepat, ia menuangkan sisa minuman energi itu langsung ke atas *chip* hitam misterius.

*Cssssshhh...*

Asap tipis berbau gula gosong dan ozon mengepul dari kartu grafis. Lampu kantor kembali berkedip liar. Genderuwo dan Kuntilanak berteriak, suara mereka terdistorsi menjadi pekikan digital yang menyakitkan telinga.

Perlahan, wujud mereka mulai berubah. Tepi-tepi tubuh mereka kembali bergerigi. Tekstur kulit Genderuwo mulai pecah menjadi piksel-piksel besar. Rambut Kuntilanak kembali menjadi bidang-bidang hitam kaku dengan *alpha channel* yang aneh. Dalam beberapa detik, mereka kembali ke wujud *low-poly* mereka yang familiar.

Genderuwo itu melihat tangannya sendiri yang kini hanya terdiri dari beberapa poligon kasar. Ia menggeram, tapi kali ini terdengar lebih... puas? "Ah... ya... ini baru nyaman. Terasa otentik."

Kuntilanak itu melayang dengan gerakan patah-patah, sesekali menembus meja terdekat. "Jauh lebih baik. Resolusi tinggi itu melelahkan."

Mereka berdua menoleh ke arah Budi. Anehnya, tidak ada kemarahan di mata piksel mereka.

"Terima kasih, manusia teknisi," kata Genderuwo *low-poly*. "Kau telah mengembalikan estetika kami."

"Lain kali, jangan sembarangan meng-*update driver* mimpi," tambah Kuntilanak *low-poly*, sebelum perlahan memudar menjadi *noise* statis dan menghilang.

Budi terduduk lemas di kursinya, menatap kartu grafisnya yang kini basah oleh minuman energi dan mungkin sudah rusak permanen. Monitor keempat mati total. Suasana kantor kembali sunyi, hanya menyisakan bau gula gosong.

Apakah semua itu nyata? Atau hanya halusinasinya yang disebabkan oleh kurang tidur dan terlalu banyak menatap layar? Ia tidak yakin.

Pagi harinya, Budi datang ke kantor dengan perasaan campur aduk. Ia berhasil menyelesaikan render kecap manis Cap Tapir Terbang semalam suntuk menggunakan laptop cadangannya (yang spesifikasinya menyedihkan, tapi setidaknya tidak dihuni *chip* mimpi buruk). Hasilnya tidak spektakuler, tapi cukup untuk memuaskan Pak Silinder (setelah Budi menambahkan efek *lens flare* palsu di Photoshop, yang ia sebut 'Fotomplop').

Kartu grafis GeoForce KW-nya tergeletak mati di laci meja. Ia tidak berani menyalakannya lagi. Monitor keempat tetap hitam.

Anehnya, sejak insiden malam itu, mimpi buruk Budi kembali normal. Normal dalam artian mimpi buruk biasa: dikejar bayangan tak berbentuk, jatuh dari ketinggian, lupa celana saat presentasi. Tidak ada lagi monster *low-poly* atau *texture error*. Kualitas visual mimpinya kembali ke standar definisi tinggi yang kabur dan tidak logis, sebagaimana mestinya sebuah mimpi.

Efek visual aneh di dunia nyata juga menghilang. Sudut meja kembali mulus, bayangan kucing tampak normal. *Bounding box* di kepala Pak Silinder tidak pernah muncul lagi.

Mbak Retno menepuk pundaknya. "Nah, gitu dong, Bud! Kelihatan segeran sekarang. Udah nggak kayak *shader* yang *compile*-nya gagal."

"Iya, Mbak," kata Budi sambil tersenyum tipis. "Sepertinya saya cuma butuh... *reboot* sistem."

Ia tidak pernah tahu pasti apa sebenarnya *chip* hitam itu, atau siapa yang menaruhnya di kartu grafis KW-nya. Mungkin itu adalah prototipe gagal dari teknologi antah-berantah, atau mungkin hanya komponen rusak yang kebetulan bereaksi aneh dengan otaknya yang kelelahan dan minuman energi.

Apapun itu, Budi belajar satu hal: terkadang, resolusi rendah dan *bug* visual memiliki keindahan tersendiri. Dan bahwa Genderuwo pun bisa memiliki preferensi estetika yang kuat. Ia memutuskan untuk menyimpan kartu grafis rusak itu di lacinya, sebagai pengingat akan petualangan *rendering* paling aneh dalam hidupnya. Sesekali, ia mengeluarkannya, menatap *chip* hitam yang kini berkerak gula itu, dan bertanya-tanya apakah entitas *low-poly* itu baik-baik saja di alam mimpi mereka yang penuh *glitch*. Mungkin mereka sedang bahagia, menikmati *clipping error* dan *texture popping* mereka dengan damai.

---
**Illustration:** "An Indonesian office worker named Budi Polygon, looking stressed and confused, is pouring a can of bright green energy drink labeled 'Voltase!' onto a smoking, glitching graphics card held in his hand inside a dimly lit, messy office at night. In the background, a low-polygon, poorly textured ghost (Kuntilanak) and a blocky Bigfoot-like creature (Genderuwo) are visibly glitching, surrounded by digital artifacts, looking annoyed rather than scary."