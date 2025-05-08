# Ketika Tempe Mendoan Memiliki Normal Map Sendiri

Di sudut Kota Kawat Berduri, terjepit di antara toko reparasi kipas angin yang selalu berdebu dan kantor pos mini yang jam bukanya lebih misterius dari segitiga Bermuda, berdirilah Warung Pojok "Vertex Nikmat". Warung ini, sekilas pandang, tampak biasa saja: meja-meja kayu lapuk, kursi plastik aneka warna hasil sumbangan kampanye caleg gagal, dan aroma kopi tubruk yang beradu sengit dengan wangi minyak jelantah dari penggorengan. Namun, bagi segelintir pelanggan setianya, Vertex Nikmat adalah episentrum keanehan visual yang subtil namun persisten, seolah-olah warung itu sendiri sedang di-render secara *real-time* oleh komputer kuantum yang sedikit mabuk.

## Bab Satu: Anomali Cahaya Pagi dan Kopi Tubruk Berkilau

Pagi itu dimulai seperti biasa, kecuali kenyataan bahwa bayangan toples kerupuk di atas etalase tampak memiliki *aliasing* yang kasar di tepinya. Pak Broto, pemilik warung yang usianya tampak mengambang antara 60 dan photon tua dari Big Bang, sedang mengaduk kopi untuk Mbak Tini. Gerakannya lambat, penuh perhitungan, seolah sedang menyesuaikan parameter *specular map* pada permukaan kopi hitam pekat itu.

"Ini kopinya, Mbak," ujar Pak Broto datar, meletakkan cangkir di depan Mbak Tini.

Mbak Tini, seorang pegawai administrasi di kelurahan sebelah yang selalu tampak lelah bahkan sebelum jam kerja dimulai, mengerjap. "Pak Broto," katanya pelan, menunjuk ke cangkir kopinya. "Kenapa... kenapa pantulan lampu neon di kopi saya ada efek *lens flare*-nya?"

Memang benar. Di permukaan kopi hitam itu, pantulan lampu TL panjang yang menggantung di langit-langit warung tidak hanya terlihat, tapi juga memancarkan semburat cahaya bintang enam sudut yang dramatis, lengkap dengan cincin-cincin cahaya halus berwarna pelangi. Seolah-olah JJ Abrams secara pribadi menyutradarai pembuatan kopi tubruk tersebut.

Pak Broto mengamati cangkir itu dengan seksama, lalu mengangguk pelan. "Ah, itu. Mungkin efek lapisan minyak kopinya, Mbak. Atau mungkin... refraksi indeks bias kafein yang berinteraksi dengan spektrum cahaya tampak pada sudut tertentu. Biasa itu."

Mbak Tini tidak terlihat yakin. "Tapi kemarin nggak begini, Pak. Kemarin pantulannya biasa saja, kayak... kayak pantulan normal di air comberan."

"Perkembangan zaman, Mbak," jawab Pak Broto misterius, sambil kembali ke balik meja kasirnya yang di bawahnya tersembunyi sesuatu yang berdengung pelan dan memancarkan cahaya biru redup dari sela-sela triplek penutup. "Semua butuh *upgrade*. Bahkan refleksi."

Di sudut lain, Agus Pixel, pemuda kurus berkacamata tebal yang bercita-cita menjadi legenda di industri *game development* (saat ini portofolionya baru berisi satu game *endless runner* tentang kecoa menghindari sandal jepit), sedang menatap nanar layar laptop tuanya. Kode-kode berwarna-warni memenuhi layar, tapi perhatiannya teralih pada semangkuk bubur kacang hijau di sebelahnya.

"Pak Broto," panggil Agus tanpa mengalihkan pandangan dari bubur. "Ini... bubur kacang hijaunya kok kayak pakai *subsurface scattering* ya?"

Pak Broto mendekat. "Maksudnya bagaimana, Mas Agus?"

"Itu lho, Pak," Agus menunjuk dengan sendok. "Cahaya yang menembus permukaan santannya terus menyebar di dalamnya itu... kelihatan lembut dan realistis sekali. Kayak kulit karakter game AAA. Biasanya kan santan kalau disenter ya cuma mantul aja, nggak tembus cahaya se-elegan ini."

Pak Broto terkekeh pelan. "Itu karena santannya berkualitas, Mas Agus. Kelapa pilihan dari lereng Gunung Vertex. Translusensinya optimal." Ia menepuk pundak Agus. "Pelajari itu, Mas. Kadang realisme terbaik datang dari material yang paling sederhana, asal *shader*-nya pas."

Agus Pixel mengerjap, mencatat dalam hati: "Shader Santan Lereng Vertex". Mungkin bisa jadi inspirasi untuk *skin* karakter penyihir es di game RPG fantasi impiannya.

## Bab Dua: Tekstur Tempe dan Masalah UV Mapping

Masalah visual di Vertex Nikmat tidak terbatas pada pencahayaan dan refleksi. Tekstur objek sehari-hari pun mulai menunjukkan keanehan. Puncaknya terjadi ketika Pak Broto mengeluarkan *batch* terbaru tempe mendoan dari penggorengan.

Tempe mendoan itu tampak... terlalu sempurna. Setiap lekukan kedelai, setiap serat tepung yang renyah, terlihat begitu detail seolah memiliki *resolution map* 8K. Yang paling aneh adalah permukaannya. Jika dilihat dari sudut tertentu, permukaannya tampak memiliki relief halus yang menangkap cahaya dengan cara yang tidak wajar untuk sepotong gorengan.

"Ini tempe mendoannya, Mas Agus, Mbak Tini," kata Pak Broto bangga, menyajikan sepiring penuh di meja mereka.

Agus Pixel mengambil sepotong, memutarnya di bawah cahaya lampu neon. Matanya membelalak di balik kacamata. "Pak Broto! Ini... ini tempenya kayak punya *normal map* sendiri!"

"Normal map?" Mbak Tini mengernyit. "Itu semacam peta administrasi kelurahan versi baru?"

"Bukan, Mbak!" seru Agus, terlalu antusias. "*Normal map* itu teknik dalam grafika komputer untuk mensimulasikan detail permukaan tingkat tinggi tanpa menambah jumlah poligon! Jadi permukaan yang sebenarnya rata bisa kelihatan punya banyak tonjolan dan lekukan kecil kalau kena cahaya!" Ia menunjuk permukaan tempe. "Lihat ini! Kelihatannya bergelombang dan detail, tapi kalau diraba ya... lumayan rata. Ini efisiensi geometris yang luar biasa untuk sebuah gorengan!"

Pak Broto tersenyum tipis. "Teknik penggorengan rahasia keluarga, Mas Agus. Menggunakan pusaran minyak panas terkontrol untuk menciptakan mikro-relief pada lapisan tepung. Semuanya demi pengalaman tekstural yang maksimal."

Namun, tidak semua berjalan mulus di dunia grafis Vertex Nikmat. Beberapa hari kemudian, Agus memesan pisang goreng. Ketika Pak Broto meletakkannya di piring, sebagian ujung pisang goreng itu tampak tembus ke dalam piring keramik, seolah-olah terjadi *clipping error*.

"Pak, ini pisang gorengnya nembus piring," lapor Agus.

Pak Broto menghela napas. "Ah, iya. Itu kadang terjadi kalau *collision detection* antara objek pisang dan objek piring kurang presisi. Mungkin *bounding box* pisangnya sedikit terlalu besar di sumbu Z. Coba digeser sedikit."

Agus mencoba menggeser pisang goreng itu beberapa milimeter ke kiri. Ajaibnya, bagian yang tembus itu kembali normal, duduk manis di atas piring.

"Masalah *UV mapping* juga kadang muncul," gumam Pak Broto sambil membersihkan meja lain. "Kemarin saya lihat taplak meja ini, motif batiknya kayak ketarik di sudut. Jelas sekali *UV island*-nya tidak di-*unwrap* dengan benar sebelum tekstur diterapkan."

Mbak Tini, yang sedang menyeruput es teh manis (yang hari itu memiliki efek *caustics* yang memukau di dasar gelas), hanya bisa menggelengkan kepala. "Saya cuma mau minum teh, Pak. Nggak perlu tahu soal pulau Yuvi segala."

Seekor kucing oranye gemuk bernama Poligon, yang biasanya tidur di atas tumpukan koran bekas, tiba-tiba bangkit, berjalan ke arah taplak meja yang bermasalah, lalu mendorong sebuah cangkir kosong di sudut meja dengan hidungnya. Anehnya, motif batik yang tadinya meregang itu langsung terlihat proporsional kembali.

Pak Broto mengangguk pada Poligon. "Terima kasih atas koreksinya, Gon. Kamu memang punya mata yang jeli untuk distorsi tekstur."

Poligon hanya mengeong pelan, lalu kembali tidur, seolah mengoreksi *UV map* taplak meja adalah bagian rutin dari jadwal tidurnya.

## Bab Tiga: Debugging Soto Ayam dan Rendering Malam Hari

Keanehan di Warung Vertex Nikmat mencapai puncaknya saat malam hari. Lampu-lampu jalan di luar mulai menyala, dan interaksi antara cahaya buatan dari dalam dan luar warung menciptakan fenomena visual yang semakin kompleks.

Suatu malam, Agus Pixel sedang mencoba mengerjakan proyek game-nya, sebuah simulator beternak lele dumbo dengan elemen *soulslike*. Laptopnya mulai kepanasan, kipasnya berputar kencang. Di saat yang sama, ia memesan semangkuk soto ayam.

Ketika soto itu datang, kuahnya tampak bening keemasan, dengan butiran lemak kecil mengambang yang memantulkan cahaya lampu neon dengan kilauan intens. Namun, ada yang aneh. Beberapa potong suwiran ayam tampak berkedip-kedip halus, menghilang sesaat lalu muncul lagi, seperti objek yang mengalami *Z-fighting* dalam sebuah game.

"Pak Broto," keluh Agus. "Ini ayam di soto saya kok *flickering*?"

Pak Broto mendekat, membawa senter kecil yang cahayanya anehnya sangat fokus seperti *spotlight*. Ia menyinari mangkuk soto dari berbagai sudut. "Hmm, menarik. Sepertinya ada masalah *depth buffer precision*. Mungkin beberapa vertex ayam ini memiliki nilai kedalaman yang terlalu mirip dengan vertex kuah di bawahnya, jadi *renderer* bingung mana yang harus ditampilkan di depan."

"Renderer?" tanya Mbak Tini yang kebetulan lembur dan mampir untuk makan malam. "Bukankah yang masak soto ini Pak Broto sendiri?"

"Secara teknis iya," jawab Pak Broto sambil mengetuk-ngetuk pinggiran mangkuk dengan sendok. "Tapi setiap proses penciptaan, baik itu memasak soto atau membuat dunia virtual, melibatkan semacam proses *rendering*, Mbak. Pengaturan komposisi, pencahayaan, material... Coba saya tambahkan sedikit *ambient occlusion*."

Pak Broto mengambil sejumput bawang goreng dan menaburkannya secara strategis di sekitar suwiran ayam yang berkedip. Anehnya, kedipan itu berhenti. Ayam-ayam itu kini tampak solid, dengan bayangan lembut di bawahnya yang membuat mereka terlihat lebih 'membumi' di dalam kuah.

"Nah, kan," kata Pak Broto puas. "Sedikit *occlusion* untuk membantu *depth perception*. Klasik."

Agus Pixel ternganga. "Jadi... bawang goreng itu berfungsi sebagai *ambient occlusion pass*?"

"Bisa dibilang begitu," sahut Pak Broto. "Tekstur dan warna gelapnya menyerap sedikit cahaya sekitar, menciptakan kontras yang memperjelas posisi relatif objek. Prinsip dasar."

Malam itu, Agus tidak bisa tidur. Pikirannya dipenuhi oleh soto ayam dengan *Z-fighting*, kopi dengan *lens flare*, tempe dengan *normal map*, dan kucing oranye yang memahami *UV mapping*. Apakah Warung Vertex Nikmat ini nyata? Atau jangan-jangan ini adalah sebuah simulasi realitas tingkat lanjut yang dijalankan di 'Mesin Nggak Nyata 5'? Atau mungkin Pak Broto adalah seorang *arch-wizard* grafika yang menyamar, menggunakan warung kopinya sebagai laboratorium eksperimental?

Ia memutuskan untuk bertanya langsung pada Pak Broto keesokan harinya.

## Bab Empat: Rahasia Dibalik Meja Kasir dan Render Terakhir

Keesokan paginya, Agus datang lebih awal. Warung masih sepi, hanya ada Pak Broto yang sedang menyapu lantai dengan sapu lidi yang gagangnya tampak memiliki *anti-aliasing* temporal yang sangat halus.

"Pak Broto," Agus memulai dengan hati-hati. "Saya mau tanya sesuatu yang agak... aneh."

Pak Broto berhenti menyapu. "Silakan, Mas Agus. Selama tidak menyangkut matriks rotasi quaternion, saya mungkin bisa jawab."

"Warung ini... semua keanehan visual ini... kopi berkilau, tempe bertekstur aneh, soto berkedip... Apa yang sebenarnya terjadi, Pak?"

Pak Broto meletakkan sapunya, menghela napas panjang. Ia berjalan ke belakang meja kasir, menyingkirkan tumpukan nota lama dan kaleng biskuit kosong. Di bawah meja, terpasang sebuah unit komputer raksasa yang tampak seperti gabungan antara server NASA era Apollo dan mesin jahit antik. Kabel-kabel tebal berwarna-warni menjalar darinya, beberapa masuk ke dinding, beberapa lagi terhubung ke... penggorengan?

"Ini 'Si Jagat'," kata Pak Broto sambil menepuk casing logamnya yang berdengung. "Proyek pribadi saya. Saya sudah lama terobsesi dengan grafika komputer, Mas Agus. Sejak era *wireframe* pertama kali muncul di majalah *Sains Populer* tahun 80-an."

Agus terbelalak. "Jadi... Bapak seorang seniman CG?"

"Seniman? Mungkin terlalu tinggi. Saya lebih suka menyebut diri saya... penjahit realitas digital," Pak Broto tersenyum tipis. "Saya mencoba mencapai satu hal: *rendering* fotorealistik sempurna dari objek paling sederhana namun paling kompleks di alam semesta ini."

"Apa itu, Pak?" tanya Agus penasaran. "Lubang hitam? Kesadaran kuantum?"

Pak Broto menggeleng. "Bukan. Sesuatu yang jauh lebih menantang." Ia berjalan ke penggorengan, mengambil adonan pisang goreng mentah. "Ini."

Ia mencelupkan pisang ke dalam adonan, lalu memasukkannya ke dalam minyak panas yang segera bergolak. Tapi kali ini, ada yang berbeda. Cahaya biru redup berkedip dari bawah penggorengan, dan dengungan dari 'Si Jagat' meningkat. Di udara tipis di atas penggorengan, tampak garis-garis hijau tipis membentuk *wireframe* pisang goreng itu, yang perlahan terisi dengan tekstur emas kecoklatan.

"Saya mencoba me-*render* pisang goreng yang sempurna," jelas Pak Broto. "Teksturnya, interaksi cahayanya, deformasi saat digoreng, bahkan *physics simulation* percikan minyaknya. Sulit sekali, Mas Agus. Lebih sulit dari membuat simulasi galaksi."

"Jadi... semua efek aneh di warung ini..."

"Efek samping," potong Pak Broto. "Kebocoran *rendering test*. Kadang *shader* yang saya uji untuk pisang goreng ini tidak sengaja ter-apply ke kopi Mbak Tini. Kadang algoritma *tessellation* untuk adonan tempe mempengaruhi taplak meja. 'Si Jagat' ini kuat, tapi agak... eksentrik. Dan kucing saya, Poligon, entah bagaimana bisa merasakan anomali *vertex* dan kadang memperbaikinya."

Poligon, yang baru saja bangun, menguap lebar, memperlihatkan *mesh* mulutnya yang secara mengejutkan *low-poly*.

Saat itu, pisang goreng di penggorengan selesai di-*render*. Pak Broto mengangkatnya dengan saringan. Pisang goreng itu... tampak biasa saja. Tidak ada *normal map* yang berlebihan, tidak ada *bloom* yang dramatis. Hanya pisang goreng emas kecoklatan yang tampak lezat.

"Ini... render terakhir?" tanya Agus.

Pak Broto mengamatinya, lalu tersenyum. "Sepertinya begitu. Setelah bertahun-tahun mengejar fotorealisme, saya baru sadar. Kesempurnaan itu bukan pada detail pikselnya, tapi pada... rasanya." Ia menyerahkan pisang goreng itu pada Agus. "Coba."

Agus menggigitnya. Rasanya hangat, manis, sedikit renyah di luar, lembut di dalam. Itu adalah pisang goreng terenak yang pernah ia makan. Tidak ada efek grafis aneh, hanya rasa yang jujur dan memuaskan.

"Bagaimana, Mas Agus? Apakah *shader*-nya sudah pas?" tanya Pak Broto.

Agus mengangguk, mulutnya penuh. "Sudah, Pak. Resolusinya... sempurna."

Sejak hari itu, keanehan visual di Warung Pojok Vertex Nikmat perlahan berkurang. Kopi Mbak Tini kembali memiliki pantulan normal. Soto ayam tidak lagi berkedip. Tempe mendoan hanya sekadar renyah, tanpa *normal map*. Pak Broto tampak lebih santai, lebih sering mengobrol tentang cuaca daripada *ambient occlusion*. 'Si Jagat' di bawah meja kasir kini lebih sering diam, hanya sesekali berdengung pelan seperti sedang bermimpi tentang *wireframe*.

Namun, kadang-kadang, jika cahaya sore jatuh dengan sudut yang tepat, Agus Pixel bersumpah melihat sedikit efek *chromatic aberration* di tepi gelas es tehnya. Dan Poligon si kucing oranye masih sering terlihat menatap tajam pada pola keramik lantai, seolah sedang melakukan *debugging* pada *tileable texture* dunia nyata. Warung itu mungkin sudah tidak se-visual aneh dulu, tapi bagi Agus, Vertex Nikmat akan selalu menjadi tempat di mana realitas dan *rendering* bertemu dalam secangkir kopi tubruk dan sepiring gorengan hangat.

---
**Illustration:** "A slightly chaotic Indonesian corner stall (warung pojok) interior. An old man (Pak Broto) calmly serves coffee to a bewildered woman (Mbak Tini). The coffee in her cup has an exaggerated, cinematic lens flare effect reflecting the neon light above. In the background, a young man (Agus Pixel) stares intently at a piece of fried tempeh that seems to glow with detailed, unnatural surface textures (like a 3D model with a visible normal map). An orange cat (Poligon) sleeps peacefully on a stack of newspapers, oblivious to the subtle graphical glitches around the stall, like slightly aliased shadows or texture warping on a tablecloth."