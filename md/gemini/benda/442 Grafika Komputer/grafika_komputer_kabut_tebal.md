# Resolusi Pandangan yang Menurun Drastis

Pak Binarjo, seorang pensiunan pemrogram grafika tiga dimensi yang kini menghabiskan hari-harinya dengan mencoba mengoptimalkan sudut jatuh sinar matahari ke jemuran kerupuk istrinya, pagi itu mengernyitkan dahi lebih dalam dari biasanya. Kampung Render-Kusam, tempat tinggal mereka yang biasanya cerah meski namanya menyiratkan sebaliknya, kini diselimuti kabut tebal yang aneh. Bukan kabut pagi biasa yang malu-malu, ini kabut pekat, solid, seolah seseorang lupa menekan tombol ‘render’ untuk lapisan atmosfer yang benar. Istrinya, Ibu Retno, hanya menggerutu soal jemuran yang tak kunjung kering, tapi Pak Binarjo melihat sesuatu yang lebih fundamental: sebuah kesalahan *rendering* skala masif. Dia yakin, dunia sedang mengalami *glitch* visual, dan entah bagaimana, dia merasa terpanggil untuk memperbaikinya, mungkin dengan sedikit penyesuaian *shader* atau *debugging* manual menggunakan galah bambu.

## Bab I: Diagnosa Awal dan Penyangkalan Tekstur

Kabut itu datang tanpa diundang, seperti tamu tak tahu diri yang membawa oleh-oleh berupa kelembapan universal dan jarak pandang setara layar monitor yang belum dinyalakan. Pak Binarjo berdiri di teras, memegang cangkir kopi tubruknya yang mulai dingin, matanya menyipit mencoba menembus selubung putih abu-abu itu.

"Retno," panggilnya, suaranya sedikit teredam oleh partikel-partikel air di udara. "Kau perhatikan tidak, tekstur kabut ini? Agak... *pixelated* di bagian tepi."

Ibu Retno muncul dari dapur, membawa lap dan ekspresi wajah yang menyiratkan kesabaran setipis kerupuk udang yang gagal mengembang. "Tekstur apanya, Pak? Ini kabut biasa. Mungkin semalam ada yang bakar sampah ban bekas lagi di ujung kampung."

"Bukan, bukan," bantah Pak Binarjo, mengabaikan kemungkinan logis tersebut. "Ini berbeda. Lihat, warnanya tidak gradatif sempurna. Ada *banding* seperti kalau kita pakai *color depth* 8-bit. Ini jelas masalah *rendering*. Mungkin ada *driver* cuaca yang *crash*."

Ibu Retno menghela napas. Sejak suaminya pensiun dari pekerjaannya merancang simulasi bentuk molekul obat batuk sirup dalam tiga dimensi, ia seringkali menerapkan jargon pekerjaannya pada realitas sehari-hari. Pernah suatu kali Pak Binarjo mencoba 'mengoptimalkan algoritma' cara Ibu Retno menyusun piring di rak, yang berakhir dengan tiga piring pecah dan larangan bagi Pak Binarjo untuk mendekati area dapur selama seminggu.

"Pak," kata Ibu Retno dengan nada datar, "Yang penting sekarang bagaimana caranya kerupuk opak ini bisa kering. Pelanggan Pak Lurah sudah pesan dua blek untuk hajatan."

"Prioritasmu sungguh... duniawi, Retno," gumam Pak Binarjo. "Ini masalah yang lebih besar! Bagaimana jika ini permanen? Bagaimana jika resolusi pandangan kita menurun permanen? Kita akan hidup di dunia *low-poly*!"

Tiba-tiba, seekor kucing kampung melintas dengan gaya berjalan yang agak kaku dan menyudut. Kucing itu berwarna belang tiga, tapi bentuk telinga dan ekornya tampak... geometris. Pak Binarjo menunjuk dengan jarinya yang gemetar.

"Lihat! Bahkan fauna lokal mulai menunjukkan artefak! Itu Si Polygon, bukan? Gerakannya tidak *smooth*. *Framerate*-nya rendah! Ini bukti!"

Ibu Retno melirik kucing yang dimaksud. "Itu kan si Meong Belang biasa, Pak. Mungkin kakinya keseleo habis mengejar tikus di gudang."

Si Polygon, seolah mendengar namanya disebut dengan cara yang salah, berhenti sejenak, memiringkan kepalanya dengan sudut 45 derajat yang presisi, lalu melanjutkan perjalanannya yang sedikit terpatah-patah menuju bawah bangku bambu.

Pak Binarjo menggelengkan kepala. "Kau tidak mengerti, Retno. Ini gejala awal. Kita harus bertindak sebelum seluruh kampung ini berubah jadi *wireframe*."

Dia masuk ke dalam rumah, menuju ruang kerjanya yang penuh dengan monitor-monitor usang, kabel-kabel tak teridentifikasi, dan tumpukan majalah komputer era 90-an. Dia kembali beberapa menit kemudian dengan membawa sebuah kacamata hitam besar model lama dan sebuah koleksi lensa berwarna-warni yang biasa ia gunakan untuk eksperimen fotografi anehnya.

"Langkah pertama," gumamnya pada diri sendiri, "Adalah mencoba mengoreksi *white balance* dan *gamma* lingkungan." Dia memasang lensa berwarna kuning ke kacamata hitamnya. "Mungkin sedikit penyesuaian *hue* bisa membantu *renderer* utama untuk memperbaiki *output*."

Dia melangkah keluar lagi ke teras, memakai kacamata berlensa kuningnya, dan memandang kabut dengan ekspresi seorang dokter yang sedang memeriksa pasien dengan penyakit langka. "Hmm, sedikit lebih baik. *Noise*-nya berkurang, tapi *ambient occlusion*-nya masih kacau."

Ibu Retno hanya bisa memijat pelipisnya. Hari ini akan menjadi hari yang panjang. Dan kerupuknya masih lembap.

## Bab II: Eksperimen Lapangan dan Debugging Manual

Berbekal keyakinan seorang nabi digital dan peralatan yang lebih mirip properti film fiksi ilmiah anggaran rendah, Pak Binarjo memulai misinya untuk 'men-debug' kabut Kampung Render-Kusam. Langkah pertamanya adalah melakukan 'pemindaian lingkungan'. Ini melibatkan berjalan pelan di sekitar halaman rumahnya sambil memegang sebuah antena radio transistor tua yang sudah tidak berfungsi, sesekali mengarahkannya ke kabut seolah sedang mencari sinyal anomali.

"Apakah kau mendeteksi adanya *vertex* yang salah tempat, Retno?" tanyanya serius, mendekatkan antena ke telinga Ibu Retno yang sedang sibuk membolak-balik jemuran ikan asin dengan harapan sia-sia.

"Yang saya deteksi cuma bau ikan asin saya yang mulai kurang sedap karena tidak kena matahari, Pak," jawab Ibu Retno tanpa mengalihkan pandangan.

Pak Binarjo menghela napas kecewa. "Perangkat deteksiku sepertinya kurang sensitif. Mungkin perlu *upgrade firmware*." Dia menatap antena radio butut itu dengan pandangan kritis. "Atau mungkin masalahnya ada pada *collision detection* antara partikel kabut dan gelombang radio imajinerku."

Tak puas dengan pemindaian pasif, ia beralih ke metode yang lebih proaktif: *debugging* manual. Dia mengambil sebuah galah bambu panjang yang biasanya digunakan untuk menjolok mangga. Dengan hati-hati, seolah takut menyebabkan *system crash*, dia mulai menusuk-nusuk kabut di depannya.

"Apakah terasa ada resistensi yang tidak wajar?" gumamnya. "Apakah ada *clipping*? Apakah bambu ini menembus *geometry* kabut dengan benar?"

Seorang tetangga, Pak Tejo, penjual bubur sumsum keliling, kebetulan lewat mendorong gerobaknya. Dia berhenti sejenak, menyaksikan Pak Binarjo menusuk udara kosong dengan bambu sambil mengenakan kacamata berlensa ungu (dia sudah mengganti lensanya lagi).

"Pagi, Pak Binarjo," sapa Pak Tejo ragu-ragu. "Sedang... olahraga pagi?"

Pak Binarjo menoleh, sedikit terkejut. "Oh, Pak Tejo. Bukan olahraga. Saya sedang mencoba mengidentifikasi *bounding box* dari entitas kabut ini. Sepertinya ada masalah dengan *z-buffer*."

Pak Tejo mengangguk pelan, meskipun jelas tidak mengerti sepatah kata pun. "Oh, begitu. Z-buffer ya... Kirain lagi ngusir makhluk halus." Dia tersenyum canggung. "Buburnya, Pak? Masih hangat."

"Ah, tidak, terima kasih," tolak Pak Binarjo halus. "Saya sedang tidak bisa mengonsumsi *input* eksternal. Bisa mengganggu proses *debugging*." Dia kembali fokus pada galah bambunya, kali ini mencoba menggerakkannya secara horizontal, seolah sedang 'menyeleksi' area kabut.

Pak Tejo mengangkat bahu dan mendorong gerobaknya menjauh, bergumam pelan, "Orang pintar memang kadang kelakuannya aneh. Mungkin Z-buffer itu nama jin penunggu pohon asem."

Sementara itu, Pak Binarjo merasa mendapatkan sedikit kemajuan. Ketika dia menggerakkan galahnya dengan cepat, dia merasa ada semacam 'jejak' visual yang tertinggal sesaat, seperti efek *motion blur* yang berlebihan.

"Aha! *Ghosting*!" serunya penuh kemenangan. "Ini jelas indikasi *refresh rate* realitas yang tidak sinkron! Atau mungkin... *overdraw* yang parah pada lapisan atmosfer!"

Dia mencatat temuannya ini di buku catatan kecilnya dengan pensil 2B, menggambar diagram-diagram aneh yang melibatkan kubus, panah, dan istilah seperti "Shader Kabut v.0.1 (Beta)".

Ibu Retno, yang mengamati dari teras, hanya bisa berdoa dalam hati semoga suaminya tidak mencoba 'me-reboot' sumur di belakang rumah. Pengalaman sebelumnya dengan 'optimalisasi aliran air' melibatkan banyak lumpur dan panggilan darurat ke tukang ledeng lokal.

Kegiatan *debugging* Pak Binarjo berlanjut sepanjang pagi. Dia mencoba berbagai metode: meniup kabut dengan kipas angin tangan bertenaga baterai ("Mencoba meningkatkan *airflow* untuk *cooling system* realitas"), menyinari kabut dengan senter besar yang dimodifikasi dengan filter warna-warni ("Kalibrasi *chromatic aberration*"), bahkan mencoba memutar musik dangdut koplo dengan volume maksimal dari radio tuanya ("Tes respons *audio engine* terhadap frekuensi rendah").

Si Polygon, kucing geometris itu, tampak tertarik dengan kegiatan Pak Binarjo. Ia duduk di dekat pagar, mengamati setiap gerakan dengan intensitas yang aneh, kepalanya bergerak patah-patah mengikuti arah galah bambu atau sorot senter. Pak Binarjo yakin kucing itu adalah semacam *debugger agent* yang menyamar, atau setidaknya *error log* berjalan dalam bentuk felin.

Menjelang siang, kabut belum juga menipis. Malah terasa semakin pekat. Pak Binarjo mulai tampak sedikit frustrasi.

"Ini lebih bandel dari *memory leak* di program simulasi fluida yang pernah kubuat," keluhnya sambil menyeka keringat di dahi dengan punggung tangan. "Mungkin ini bukan sekadar *glitch*. Mungkin ini... fitur?"

Ide itu membuatnya terdiam sejenak. Fitur? Kabut permanen sebagai fitur baru dari 'Realitas Versi 2.0'? Itu terdengar lebih mengerikan daripada *bug*.

## Bab III: Teori Konspirasi Komputasional dan Sambal Koreksi Warna

Frustrasi karena metode *debugging* langsungnya tidak membuahkan hasil signifikan, Pak Binarjo mundur ke ruang kerjanya untuk merumuskan teori baru. Dikelilingi tumpukan disket lawas dan diagram alir yang digambar di kertas buram, dia mulai menyusun hipotesis yang semakin kompleks dan, tentu saja, semakin absurd.

"Mungkin ini bukan *glitch* di *client-side*," gumamnya sambil menatap diagram pohon keputusan yang ruwet. "Mungkin ini masalah di *server-side*. Ya! *Server* utama realitas sedang mengalami penurunan performa!"

Dia membayangkan sebuah pusat data kosmik raksasa di suatu tempat, dengan barisan *server rack* yang berkedip-kedip, dan beberapa teknisi interdimensional yang kewalahan menangani lonjakan *traffic* atau serangan *Denial of Service* dari dimensi sebelah. Kabut ini, menurut teori barunya, adalah semacam *fallback mechanism*. Ketika *server* tidak mampu merender detail dunia dengan resolusi penuh, ia menggantinya dengan kabut generik berbiaya komputasi rendah.

"Seperti *Level of Detail* (LOD) yang agresif!" serunya, memukul meja pelan. "Sistem secara otomatis menurunkan kualitas visual objek yang jauh. Tapi sekarang, ambang batasnya jadi terlalu dekat! Bahkan jemuran Retno dianggap 'objek jauh' oleh *engine*!"

Teori ini memberinya semangat baru. Jika masalahnya ada di *server*, maka upaya *debugging* lokalnya sia-sia. Yang perlu dia lakukan adalah mengirimkan semacam 'sinyal permintaan peningkatan kualitas' ke *server* utama. Tapi bagaimana caranya?

Dia mondar-mandir di ruang kerjanya, melewati tumpukan *motherboard* bekas dan koleksi *joystick* antik. Matanya tertuju pada toples-toples berisi berbagai macam komponen elektronik kecil. Lalu, pandangannya beralih ke jendela, ke arah dapur, di mana Ibu Retno sedang mengulek sambal dengan semangat yang tampak berbanding lurus dengan tingkat kekesalannya pada kabut.

Sebuah ide gila melintas di benaknya. Ide yang menggabungkan teknologi usang, kearifan lokal, dan keputusasaan.

"Retno!" panggilnya, berlari kecil ke dapur. "Sambal apa yang sedang kau buat?"

Ibu Retno, sedikit terkejut oleh kemunculan tiba-tiba suaminya, berhenti mengulek. "Sambal terasi biasa, Pak. Kenapa? Mau coba?"

"Bukan, bukan," kata Pak Binarjo cepat. "Aku butuh sesuatu yang... lebih berani. Lebih... mengoreksi warna. Apakah kau punya bahan untuk membuat Sambal Koreksi Warna Andalanku?"

Ibu Retno mengerutkan dahi. "Sambal Koreksi Warna? Yang pakai campuran cabai rawit setan, kunyit bubuk, tinta cumi, dan sedikit serbuk fosfor dari lampu neon bekas itu?"

"Tepat sekali!" seru Pak Binarjo. "Sambal itu memiliki properti kromatik yang unik! Mungkin, hanya mungkin, jika kita memancarkan 'esensi' sambal itu ke atmosfer, *server* realitas akan mendeteksi anomali spektral dan melakukan kalibrasi ulang!"

Ibu Retno menatap suaminya lekat-lekat. "Pak, terakhir kali Bapak membuat sambal itu, satu kampung bersin-bersin selama tiga hari dan burung-burung gereja terbang terbalik."

"Itu karena dosisnya belum tepat! Kali ini aku punya perhitungan yang lebih akurat," bantah Pak Binarjo. "Aku sudah memperhitungkan indeks bias partikel kabut dan potensi *bandwidth* sinyal kromatik berbasis capsaicin!"

Meskipun ragu, Ibu Retno akhirnya mengalah. Mungkin sedikit kesibukan membuat sambal aneh akan mengalihkan perhatian suaminya dari menusuk-nusuk udara dengan bambu. Dia mulai mengumpulkan bahan-bahan eksotis tersebut, sementara Pak Binarjo kembali ke ruang kerjanya untuk merancang 'alat pemancar esensi sambal'.

Alat tersebut, yang kemudian dirakitnya dengan tergesa-gesa, terdiri dari: sebuah kipas angin meja tua, tabung karton bekas tisu gulung, beberapa lensa pembesar yang dilem jadi satu, dan sebuah wadah aluminium foil untuk menampung sambal super pedas nan berwarna aneh itu. Rencananya adalah memanaskan sambal sedikit (untuk melepaskan 'esensi volatil'-nya), lalu mengarahkan uapnya melalui tabung karton yang diperkuat lensa, dan meniupkannya ke arah kabut menggunakan kipas angin. Sebuah mahakarya rekayasa tingkat kampung yang absurd.

Sementara itu, Si Polygon duduk di ambang pintu dapur, mengamati proses pembuatan sambal dengan minat yang sama kakunya seperti gerakannya. Hidungnya sedikit berkedut, mungkin mencoba 'memproses data' aroma yang menusuk itu.

Ketika sambal akhirnya jadi – sebuah pasta berwarna oranye kehitaman yang mengeluarkan uap tipis beraroma pedas menyengat campur amis dan sedikit bau ozon – Pak Binarjo membawanya dengan hati-hati ke teras, diikuti Ibu Retno yang membawa segelas air putih besar (untuk berjaga-jaga) dan Si Polygon yang berjalan dengan gaya *frame-skip*.

"Baiklah," kata Pak Binarjo, menempatkan wadah sambal di depan kipas angin rakitannya. "Operasi Koreksi Spektrum Atmosfer siap dimulai. Mundur sedikit, Retno. Mungkin ada sedikit *back-scatter*."

Dia menyalakan kipas angin.

## Bab IV: Hasil Render yang Tidak Terduga

Kipas angin tua itu berputar dengan bunyi mendengung yang familiar, meniupkan udara melintasi permukaan sambal berwarna aneh. Uap tipis yang mengandung partikel capsaicin, kunyit, tinta cumi, dan entah apa lagi itu, diarahkan melalui tabung karton berlensa menuju kabut tebal di depan rumah.

Untuk beberapa saat, tidak terjadi apa-apa. Kabut tetap tebal dan monoton. Pak Binarjo mulai tampak kecewa lagi. Ibu Retno sudah bersiap untuk berkomentar sinis tentang pemborosan cabai rawit setan. Si Polygon menguap dengan gerakan rahang yang terlihat seperti animasi *keyframe* yang hilang.

Lalu, sesuatu yang aneh mulai terjadi.

Bagian kabut yang terkena 'pancaran esensi sambal' mulai berubah warna. Bukan menghilang, tapi warnanya berubah menjadi semburat oranye-kehitaman yang sama dengan sambal itu sendiri. Warna itu tidak menyebar luas, hanya terkonsentrasi di area selebar beberapa meter di depan kipas angin, menciptakan semacam 'lorong berwarna' di dalam kabut putih.

"Berhasil!" bisik Pak Binarjo tegang. "Ada respons! *Server* mendeteksi sinyal kita!"

Tapi kemudian, efeknya menjadi lebih aneh. Objek-objek yang terlihat melalui lorong berwarna itu tampak... terdistorsi. Pohon mangga di seberang jalan terlihat bengkok seperti dirender dengan *fisheye lens* yang salah. Gerobak Pak Tejo yang kebetulan lewat lagi (kali ini dari arah berlawanan) tampak meregang secara vertikal, membuatnya dan gerobaknya terlihat kurus dan tinggi seperti karakter kartun tahun 30-an.

"Oh," gumam Pak Binarjo. "Ini bukan kalibrasi. Ini... *shader override* yang tidak kompatibel."

Pak Tejo, melihat dunia melalui 'filter sambal' ciptaan Pak Binarjo, tampak kebingungan. Dia berhenti mendorong gerobaknya, mengucek matanya, lalu menatap tangannya sendiri yang tampak memanjang aneh.

"Astaga," gumam Pak Tejo. "Bubur sumsumku kebanyakan santan atau dunia memang lagi penyok?"

Sebelum Pak Binarjo sempat mematikan kipasnya, efek aneh lainnya muncul. Suara-suara yang melewati lorong berwarna itu juga terdistorsi. Suara klakson motor dari kejauhan terdengar seperti efek suara *pitch-shift* yang dimainkan mundur. Kokok ayam terdengar seperti rekaman rusak. Bahkan suara Ibu Retno yang berkata, "Pak, matikan itu!" terdengar menggema dengan *delay* yang aneh dan sedikit efek *flanger*.

"Ini buruk," kata Pak Binarjo, buru-buru mematikan kipas angin. "Interferensi audio-visual. Kita hampir menyebabkan *kernel panic* di *engine* realitas!"

Begitu kipas mati, lorong berwarna itu perlahan memudar, dan distorsi visual serta audio kembali normal. Namun, kabut tebalnya tetap ada, tidak berkurang sedikit pun.

Pak Tejo, yang kini melihat dunia kembali normal, menggelengkan kepalanya dan cepat-cepat mendorong gerobaknya pergi, memutuskan untuk mengambil jalan memutar lain kali.

Pak Binarjo terduduk lemas di kursi bambu. Eksperimennya gagal, bahkan mungkin memperburuk keadaan (setidaknya untuk Pak Tejo selama beberapa menit). Dia menatap kacamata berlensa warna-warni di tangannya – benda yang dia anggap sebagai alat diagnostik utamanya.

"Mungkin masalahnya bukan pada *output*," renungnya. "Mungkin masalahnya pada *input*. Pada cara kita memproses visualnya." Dia teringat koleksi kacamata hitamnya yang lain, bukan hanya yang berlensa warna-warni, tapi kacamata-kacamata dengan berbagai bentuk dan fungsi aneh yang ia kumpulkan selama bertahun-tahun. Ada kacamata dengan lubang-lubang kecil (pinhole), kacamata dengan prisma, bahkan kacamata 3D merah-biru jadul.

"Retno," katanya dengan nada baru yang lebih tenang. "Bawakan kotak kacamata eksperimental ku. Semuanya."

Ibu Retno menghela napas, tapi melihat secercah harapan bahwa ini mungkin akhir dari eksperimen aneh hari ini, dia masuk ke dalam untuk mengambil kotak kayu berisi koleksi kacamata absurd suaminya. Mungkin, pikirnya, jika Pak Binarjo memakai kacamata yang cukup aneh, dia akan melihat kabut itu sebagai kabut biasa dan berhenti mencoba 'memperbaikinya'.

## Bab V: Solusi Non-Algoritmik

Kotak kayu itu berisi harta karun optik yang aneh. Ada kacamata dengan lensa terpolarisasi ganda, kacamata berlensa cembung tebal, kacamata dengan penutup samping seperti kacamata tukang las, dan favorit Pak Binarjo: sebuah kacamata hitam model aviator klasik yang ia dapatkan sebagai hadiah perpisahan dari kantor lamanya. Kacamata ini tidak memiliki modifikasi aneh, hanya kacamata hitam biasa berkualitas baik.

Pak Binarjo mencoba satu per satu. Kacamata *pinhole* membuat kabut terlihat seperti kumpulan titik-titik abu-abu, "Meningkatkan *sampling rate* tapi menurunkan resolusi," komentarnya. Kacamata prisma memecah cahaya redup menjadi pelangi samar di tepi objek, "Aberasi kromatik yang disengaja, tidak membantu." Kacamata 3D merah-biru hanya membuatnya pusing.

Akhirnya, hampir putus asa, dia mencoba kacamata aviator hitam klasiknya. Dia memakainya dan memandang ke arah kabut.

Tidak ada yang berubah pada kabut itu sendiri. Masih tebal, masih abu-abu, masih menutupi pandangan. Tapi, entah bagaimana, dengan kacamata hitam itu, kabut tersebut terasa... tidak terlalu mengganggu. Kegelapan lensa sedikit mengurangi intensitas warna putih abu-abu yang monoton, membuatnya lebih nyaman dipandang. Sudut pandangnya yang lebar memberikan kesan ruang yang lebih luas meskipun jarak pandang terbatas.

"Hmm," gumam Pak Binarjo. Dia melepas kacamata, lalu memakainya lagi. Kabutnya sama, tapi persepsinya sedikit berbeda. Lebih tenang. Lebih bisa diterima.

Ibu Retno, melihat suaminya hanya berdiri diam memakai kacamata hitam kerennya, mendekat. "Bagaimana, Pak? Sudah ter-debug kabutnya?" tanyanya dengan nada sedikit sarkastis.

Pak Binarjo terdiam sejenak, lalu tersenyum tipis. "Tidak, Retno. Kabutnya masih sama. *Rendering engine*-nya sepertinya memang sedang begini hari ini." Dia menunjuk ke kacamata hitamnya. "Tapi ternyata, *interface* pengguna bisa dioptimalkan."

Dia berjalan ke tepi teras, masih memakai kacamata hitamnya, dan memandang ke arah jemuran kerupuk yang masih lembap. "Mungkin," katanya pelan, lebih pada dirinya sendiri, "Tidak semua masalah butuh solusi algoritmik yang kompleks. Kadang, yang dibutuhkan hanya penyesuaian pada cara kita melihatnya."

Dia menoleh pada Ibu Retno. "Ayo kita angkat saja kerupuknya. Kita goreng saja apa adanya. Mungkin kerupuk agak lembap bisa jadi tren baru. Kerupuk *al dente*."

Ibu Retno tertegun sejenak, lalu tersenyum lega. Akhirnya, suaminya kembali ke 'realitas' mereka, meskipun melalui logika yang tetap saja aneh. "Ya sudah, ayo, Pak. Bantuin angkat."

Saat mereka berdua mulai menurunkan jemuran, Si Polygon melompat ke pagar. Kucing itu duduk tegak, dan untuk sesaat, di bawah cahaya redup yang menembus kabut, bentuknya tidak lagi terlihat kaku atau geometris. Ia terlihat seperti kucing belang tiga biasa yang sedang mengamati pemiliknya. Mungkin *framerate*-nya sudah kembali normal, atau mungkin Pak Binarjo, dengan kacamata barunya, tidak lagi terlalu memperhatikan detail *vertex*-nya.

Kabut tebal masih menyelimuti Kampung Render-Kusam hingga sore hari. Tapi suasana di rumah Pak Binarjo terasa lebih ringan. Aroma kerupuk setengah matang yang digoreng memenuhi udara, bercampur dengan sisa aroma samar sambal koreksi warna. Pak Binarjo duduk di teras, menyeruput kopi, memakai kacamata hitamnya meskipun matahari tak tampak, tampak damai menerima 'resolusi pandangan yang menurun drastis' hari itu. Kadang, solusi terbaik untuk *glitch* realitas adalah dengan memakainya seperti aksesori fesyen terbaru.

---
**Illustration:** "A middle-aged Indonesian man, Pak Binarjo, wearing oversized, brightly colored sunglasses (one lens yellow, one purple) and earnestly poking a thick, grey, almost solid-looking fog with a long bamboo stick. Nearby, a slightly angular, calico cat (Si Polygon) sits rigidly, watching him with an unnervingly focused expression. In the background, a woman (Ibu Retno) looks exasperatedly at laundry hanging limply on a line, half-obscured by the fog."