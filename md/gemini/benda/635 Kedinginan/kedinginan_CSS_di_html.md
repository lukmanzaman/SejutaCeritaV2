# Kegagalan Cascade Gaya Termal

Arjuna Wijayakusuma adalah seorang pria yang percaya pada keteraturan. Bukan keteraturan jenis ‘semua kaus kaki harus berpasangan di laci’ (meskipun itu juga penting baginya), tetapi keteraturan kosmik yang lebih mendasar, jenis keteraturan yang ia yakini hanya dapat dicapai melalui penerapan Cascading Style Sheets (CSS) yang tepat dan semantik. Baginya, alam semesta adalah sebuah dokumen HTML raksasa, dan tugasnya, sebagai seorang *freelance web developer* yang berdedikasi (dan sedikit kurang tidur), adalah memastikan semuanya tertata dengan baik, dengan *padding* yang cukup dan *margin* yang konsisten.

Masalahnya dimulai pada suatu Selasa pagi yang seharusnya biasa saja. Matahari bersinar dengan apa yang tampak seperti properti `opacity: 0.8;`, sedikit redup tapi cukup untuk dianggap ‘cerah’. Namun, di dalam apartemen Arjuna di Blok Mawar Merah Nomor 7, sebuah anomali termal sedang berlangsung. Dingin. Bukan dingin biasa karena lupa menutup jendela atau AC yang ngadat. Ini adalah dingin yang menusuk, dingin yang terasa… *sintaksis*.

"Ini tidak benar," gumam Arjuna pada dirinya sendiri, sambil menggosok-gosok lengannya yang tiba-tiba merinding. Ia melirik termometer digital di dinding, sebuah gadget canggih yang ia modifikasi sendiri untuk menampilkan suhu dalam format HSL (Hue, Saturation, Lightness). Angka yang tertera adalah `hsl(200, 100%, 50%)`, yang secara kasar diterjemahkan menjadi biru es yang sangat pekat. "Nilai *lightness*-nya terlalu rendah untuk jam segini. Seharusnya ada di kisaran `hsl(40, 80%, 70%)`."

Ia berjalan ke jendela, menarik tirai bermotif *syntax highlighting* kode Python favoritnya. Di luar, dunia tampak berjalan normal. Anak-anak bermain kejar-kejaran (`animation: run-around 2s infinite linear;`), mobil-mobil melaju dengan kecepatan standar (`transition: speed 0.5s ease-out;`), bahkan kucing oren milik Bu Retno, si Mochi, sedang meregangkan badan di bawah sinar matahari dengan pose yang sangat `display: block;`. Tapi dingin itu tetap ada, menggigit kulitnya seperti *bug rendering* yang paling menjengkelkan.

Arjuna kembali ke mejanya, tempat dua monitor besar menampilkan baris-baris kode yang rapi. Di sebelahnya, tergeletak sebuah *mousepad* baru yang baru dibelinya kemarin. Motifnya adalah galaksi spiral Andromeda, dengan detail bintang-bintang kecil yang konon bisa berpendar lembut dalam gelap. Arjuna sempat berpikir itu agak norak, tapi diskon 70% adalah argumen yang sulit dibantah. Ia mengabaikan *mousepad* itu dan membuka *developer console* imajiner di kepalanya. "Baiklah, mari kita debug ini. Apa yang berubah?"

## Inspeksi Elemen Realitas

Upaya awal Arjuna untuk mengatasi dingin itu bersifat pragmatis, meskipun dengan sentuhan *web development*-nya. Pertama, ia mengenakan jaket. Kemudian, karena masih dingin, ia menambahkan sweter rajutan neneknya (`z-index: 10;`). Masih kurang? Ia melapisinya lagi dengan jaket denim (`z-index: 20;`). Akhirnya, ia merasa seperti elemen `<div>` dengan terlalu banyak *padding* dan *border*, tapi setidaknya rasa dinginnya sedikit berkurang.

Langkah berikutnya adalah secangkir cokelat panas. "Kita butuh properti `color: warm;` di sini," gumamnya sambil mengaduk bubuk cokelat ke dalam susu panas. Rasanya memang menghangatkan, tapi hanya sementara. Sensasi dingin itu seperti *style* `!important` yang mengesampingkan semua upaya pemanasan lainnya.

Frustrasi mulai menjalari Arjuna seperti *JavaScript error* yang merusak seluruh *layout*. Ia memutuskan untuk melakukan 'inspeksi elemen' pada apartemennya. Berbekal kaca pembesar (yang biasanya ia gunakan untuk memeriksa kepadatan piksel layar) dan notes kecil, ia mulai berkeliling.

"Dinding ini," ia mengetuk dinding ruang tamu. "Terasa solid. `border: 1px solid #ccc;` standar. Tapi teksturnya... agak kasar di sisi sini. Mungkin ada *pseudo-element* `::before` dengan `content: 'brrr';` yang tidak terdefinisi?"

Ia memeriksa lantai. "Keramik biasa. `background-color: #f0f0f0;`. Tidak ada anomali *gradient* atau *box-shadow* yang mencurigakan."

Kemudian ia berhenti di depan rak buku. Buku-bukunya tersusun rapi berdasarkan tinggi dan warna, sebuah sistem yang ia sebut 'Algoritma Penataan Pustaka Pribadi v2.1'. Tapi ada sesuatu yang aneh. Salah satu buku, sebuah ensiklopedia tebal tentang jamur-jamur eksotis (hadiah ulang tahun dari bibinya yang eksentrik), tampak sedikit miring. `transform: rotate(-2deg);`.

"Aneh," pikir Arjuna. "Aku yakin kemarin posisinya lurus sempurna. `transform: none;`."

Ia meluruskan buku itu, tetapi sensasi dingin di ruangan tidak berubah. Kegagalan ini membuatnya semakin yakin bahwa masalahnya lebih fundamental, sesuatu yang berkaitan dengan *stylesheet* global yang mengatur realitas di Blok Mawar Merah.

## Dialog Tetangga dan Teori Alternatif

Merasa buntu, Arjuna memutuskan untuk mencari perspektif eksternal, sebuah langkah yang biasanya ia hindari kecuali *deadline* proyek sudah sangat mepet. Ia keluar dari apartemennya dan langsung bertemu dengan Bu Retno, tetangga sebelah sekaligus pemilik warung kelontong "Berkah Jaya Abadi Selamanya Amin" (nama yang terus bertambah panjang setiap kali ada promo baru).

Bu Retno sedang menyapu teras warungnya dengan sapu lidi yang gagangnya dihiasi stiker hologram bergambar boyband K-Pop. Wajahnya tampak lebih keruh dari biasanya.

"Pagi, Mas Arjuna," sapa Bu Retno, nadanya datar seperti halaman web tanpa CSS. "Dingin, ya?"

"Pagi, Bu Retno. Iya, dingin sekali. Menurut Ibu, ini kenapa ya?" tanya Arjuna, berharap mendapat pencerahan, atau setidaknya data empiris baru.

Bu Retno berhenti menyapu dan menatap Arjuna dengan tatapan penuh konspirasi. "Ini pasti gara-gara pohon mangga di ujung jalan itu, Mas. Saya dengar dari Mbah Surip penjual jamu, katanya penunggunya lagi marah. Mungkin sesajennya kurang kopi item sama pisang raja."

Arjuna mengernyit. "Penunggu pohon mangga? Bu, ini abad ke-21. Mungkin ada penjelasan ilmiah? Atau... teknis?"

"Teknis?" Bu Retno tertawa kecil. "Palingan juga sinyal Wi-Fi Mas Arjuna yang bocor lagi. Kemarin sinyal TV saya jelek banget pas Mas Arjuna lembur. Gelombangnya itu lho, Mas, bikin angin jadi anyep."

Arjuna ingin menjelaskan tentang perbedaan frekuensi radio dan fenomena termodinamika, tapi ia tahu itu akan sia-sia. Bu Retno punya *stylesheet* logikanya sendiri yang tampaknya kebal terhadap *override*.

"Ngomong-ngomong soal sinyal," lanjut Bu Retno, "itu lho, *banner* iklan baru yang gede banget di perempatan. Sejak itu dipasang minggu lalu, si Mochi jadi sering bersin-bersin. Mungkin radiasinya kuat?"

Sebuah *banner* iklan digital raksasa memang baru dipasang di perempatan jalan, menampilkan iklan silih berganti dengan warna-warna mencolok (`animation: flashy-ads 5s infinite alternate;`). Arjuna belum terlalu memperhatikannya.

"Mungkin saja, Bu," jawab Arjuna diplomatis, mencatat informasi tentang *banner* itu dalam benak *cache*-nya.

Saat Arjuna hendak kembali ke apartemennya, Pak Bejo, petugas keamanan kompleks yang lebih berdedikasi pada teka-teki silang (TTS) daripada patroli, berjalan melintas dengan langkah lambat. Di tangannya tergenggam koran edisi kemarin dan sebuah pulpen biru merek 'Tinta Abadi'.

"Pagi, Pak Bejo," sapa Arjuna. "Ada yang aneh dengan cuaca hari ini?"

Pak Bejo mengangkat kepalanya dari koran, matanya menyipit. "Aneh? Ndak juga, Mas. Cuma ini lho, TTS-nya susah banget hari ini. 'Elemen gaya visual situs web, tiga huruf'. Apa coba?"

"CSS, Pak," jawab Arjuna otomatis.

"Wah, bener juga!" seru Pak Bejo sambil buru-buru mengisi kolom TTS dengan pulpen 'Tinta Abadi'-nya. "Matur nuwun, Mas Arjuna. Jenius sampeyan." Ia kembali fokus pada TTS-nya, menggumamkan petunjuk lain, "Wadah digital untuk konten, tiga huruf?"

"DIV?" tebak Arjuna, tapi Pak Bejo sudah terlalu asyik.

Arjuna menghela napas. Tidak ada bantuan signifikan dari luar. Ia harus memecahkan misteri *bug* suhu ini sendirian. Ia kembali ke apartemennya, rasa dingin itu kini terasa seperti memiliki `position: fixed; top: 0; left: 0; width: 100%; height: 100%;`, menyelimuti segalanya.

## Eskalasi Bug dan Hipotesis Gila

Siang berganti sore, dan keanehan tidak berhenti pada suhu. Arjuna mulai memperhatikan anomali visual lainnya. Saat ia menuang air ke gelas, air itu tampak berhenti sesaat di udara sebelum jatuh, seolah ada `transition-delay: 0.5s;` yang diterapkan secara acak. Bayangan benda-benda di kamarnya tampak memiliki `box-shadow` yang terlalu tebal dan berwarna kebiruan. Bahkan suara dengungan halus dari kulkasnya terdengar berbeda, lebih mirip suara *white noise* statis daripada dengungan mekanis biasa (`background-noise: url('static.ogg');`).

"Ini sudah melampaui batas," gumam Arjuna. "Ini bukan sekadar *stylesheet* lokal yang bermasalah. Ini... ini seperti ada *bad deployment* di *server* realitas!"

Teorinya semakin liar. Mungkinkah seseorang secara tidak sengaja mengedit file `universe.css`? Atau ada *hacker* jahat yang menyuntikkan *malicious code* ke dalam struktur realitas Blok Mawar Merah? Ia membayangkan seorang *script kiddie* antardimensi tertawa terbahak-bahak sambil mengetik `body { filter: grayscale(100%) temperature(-10deg); }`.

Pikirannya kembali pada *banner* iklan digital raksasa yang disebutkan Bu Retno. Bagaimana jika *banner* itu tidak hanya menampilkan iklan, tapi juga memancarkan semacam... *CSS polusi*? Mungkin ada kesalahan ketik fatal dalam kodenya yang secara tidak sengaja memengaruhi properti termal lingkungan sekitarnya?

"Misalnya," pikir Arjuna sambil mondar-mandir di ruang tamunya yang dingin, "Bagaimana jika mereka salah mengetik `background-color: cool-breeze-blue;` menjadi `background-color: deep-freeze-blue;` dan entah bagaimana properti itu 'bocor' ke dunia nyata melalui gelombang elektromagnetik?" Itu adalah hipotesis yang sangat tidak masuk akal, tetapi dalam situasi ini, ketidakmasukakalan tampak menjadi satu-satunya logika yang tersisa.

Alternatif lain adalah *router* Wi-Fi Bu Retno. Mungkin perangkat tua itu sudah usang dan mulai memancarkan data sampah yang mengganggu 'medan CSS' lokal? Atau jangan-jangan, si Mochi, kucing oren itu, punya peran? Mungkin dengkurannya menghasilkan frekuensi resonansi yang aneh?

Arjuna menggelengkan kepala. Terlalu banyak variabel. Terlalu banyak kemungkinan *bug*. Ia butuh cara untuk mengisolasi masalah. Ia butuh... *developer tools* untuk realitas. Sayangnya, alat seperti itu belum tersedia di pasaran (setidaknya, belum diiklankan di *banner* digital raksasa itu).

Ia memutuskan untuk fokus pada tersangka utama: *banner* iklan. Ia harus memeriksanya lebih dekat.

## Operasi Pengintaian Banner

Dengan tekad membara (meskipun suhu tubuhnya masih mendekati titik beku), Arjuna mempersiapkan 'misi pengintaian'. Ia mengenakan kembali lapisan pakaiannya, menambahkan topi kupluk (`border-radius: 50%;`), dan kacamata hitam (untuk melindungi mata dari potensi `glare-effect: intense;`). Ia membawa teropong mainan anaknya (yang dipinjam tanpa izin) dan notes kecilnya.

Ia berjalan menuju perempatan, melewati warung Bu Retno (yang kini memasang tanda 'Diskon Es Batu! Beli 2 Gratis 1!') dan pos keamanan (di mana Pak Bejo tampak tertidur pulas di atas koran TTS-nya, pulpen 'Tinta Abadi' terselip di telinganya).

Semakin dekat ia ke perempatan, semakin ia merasakan hawa dingin yang intens. *Banner* iklan itu menjulang tinggi, menampilkan iklan deterjen terbaru dengan klaim `color-brightness: 110%;`. Layarnya begitu terang hingga sedikit menyakitkan mata.

Arjuna bersembunyi di balik semak-semak (`visibility: hidden; opacity: 0.8;`), mengangkat teropongnya, dan mulai mengamati *banner* itu dengan saksama. Ia mencari celah, panel yang rusak, kabel yang terkelupas, atau tanda-tanda anomali lainnya.

Setelah beberapa menit mengamati piksel-piksel raksasa yang menampilkan busa sabun hiper-realistis, ia melihat sesuatu yang aneh di sudut kanan bawah layar. Ada sebaris teks kecil, hampir tidak terlihat, yang tampak berkedip-kedip tidak beraturan. Itu bukan bagian dari iklan.

Dengan tangan gemetar karena dingin dan antisipasi, Arjuna memutar fokus teropongnya. Teks itu menjadi lebih jelas. Itu adalah pesan *error*.

`Warning: Temperature module v1.2 failed to load. Defaulting to ambient temperature override: -5°C. Style conflict detected near 'component_banner_ads.css:line 404'.`

Jantung Arjuna berdegup kencang. "Aku tahu!" bisiknya. "Ada *bug* di CSS *banner* itu! Dan entah bagaimana *override* suhunya bocor ke dunia nyata!"

Tapi bagaimana cara memperbaikinya? Ia tidak bisa begitu saja meretas sistem *banner* iklan raksasa dari balik semak-semak. Ia butuh solusi yang lebih... analog.

## Solusi Absurd dan Resolusi Tak Terduga

Arjuna kembali ke apartemennya, otaknya bekerja keras seperti CPU yang di-*overclock*. Bagaimana cara 'menonaktifkan' atau 'mengomentari' baris kode yang salah pada *banner* fisik dari jarak jauh?

Ia mondar-mandir, melewati mejanya. Pandangannya jatuh pada *mousepad* galaksi Andromeda yang baru. Dalam keremangan apartemen yang dingin, bintang-bintang kecil di permukaannya mulai berpendar lembut. Sebuah ide gila, lebih gila dari teori *CSS polusi*, mulai terbentuk.

Bagaimana jika... bagaimana jika pendaran lembut dari *mousepad* ini, yang mungkin memiliki frekuensi cahaya atau energi subtil tertentu, bisa 'mengganggu' sinyal *error* dari *banner* itu? Seperti menambahkan `!important` pada *style* yang benar untuk mengalahkan *style* yang salah?

Ini adalah lompatan logika yang sangat jauh, bahkan untuk Arjuna. Tapi ia sudah kehabisan pilihan.

Ia mengambil *mousepad* itu. Terasa dingin di tangannya. Ia berjalan ke balkon apartemennya, yang menghadap langsung ke arah perempatan (meskipun terhalang beberapa bangunan lain). Ia mengangkat *mousepad* itu tinggi-tinggi, mengarahkannya ke *banner* iklan di kejauhan, seperti sedang mempersembahkan artefak suci kepada dewa digital.

Tidak terjadi apa-apa.

Angin dingin masih bertiup (`wind-direction: banner-source;`). Rasa dingin masih menusuk (`temperature-value: persistent;`). Arjuna merasa konyol. Tentu saja ini tidak berhasil. Ini hanya *mousepad* dengan cat berpendar murahan.

Ia hampir menyerah ketika ponselnya berdering. Nomor tidak dikenal. Dengan enggan, ia menjawab.

"Halo? Arjuna Wijayakusuma?" suara di seberang terdengar panik. "Ini Budi dari Perusahaan Periklanan Megah Vision! Kami mendeteksi anomali aneh pada *banner* kami di Blok Mawar Merah. Tiba-tiba ada gangguan sinyal kuat dari arah apartemen Anda! Apa Anda sedang melakukan sesuatu dengan perangkat pemancar frekuensi tinggi?"

Arjuna terdiam. *Mousepad*?

"Eh... tidak," jawab Arjuna ragu. "Saya hanya... mengagumi pemandangan dengan... *mousepad* saya?"

"Mousepad?!" suara itu terdengar tidak percaya. "Apapun itu, tolong hentikan! Gangguannya menyebabkan sistem kami melakukan *reboot* darurat dan... astaga... sepertinya *reboot* itu memuat ulang *firmware* cadangan yang lama! Yang sebelum ada *bug* suhu itu!"

Arjuna menurunkan *mousepad*-nya perlahan. Ia merasakan sesuatu. Angin masih bertiup, tapi gigitannya tidak sedingin tadi. Ia melirik termometer HSL di dinding. Warnanya perlahan berubah, dari biru es (`hsl(200, 100%, 50%)`) menjadi kuning hangat (`hsl(50, 90%, 65%)`).

"Sistem kembali normal!" seru suara di telepon. "Suhunya kembali stabil! Terima kasih... entah bagaimana caranya, Pak Arjuna! Jangan lakukan itu lagi!" Telepon ditutup.

Arjuna berdiri terpaku di balkon, memegang *mousepad* galaksi Andromeda. Apakah benar benda ini yang menyebabkannya? Atau hanya kebetulan kosmik yang sangat aneh? Mungkin *reboot* itu memang sudah dijadwalkan? Ia tidak tahu pasti. Narasi realitas terasa sedikit tidak bisa diandalkan hari ini.

## Epilog: Cascade yang Lebih Hangat

Keesokan paginya, Blok Mawar Merah kembali normal. Suhu udara terasa menyenangkan (`temperature: comfortable;`), matahari bersinar cerah (`opacity: 1;`), dan tidak ada lagi anomali visual atau auditori yang aneh.

Arjuna duduk di mejanya, menyeruput kopi panas (yang kini terasa benar-benar panas). Ia menatap *mousepad* galaksi Andromeda dengan campuran rasa heran dan curiga. Ia memutuskan untuk menyimpannya di laci paling bawah (`display: none;`), untuk berjaga-jaga.

Bu Retno di warungnya tampak lebih ceria. "Nah, kan, Mas Arjuna! Pasti penunggu pohon mangganya sudah dikasih kopi kemarin sore. Langsung adem ayem lagi hawanya," katanya sambil menata dagangan. Si Mochi mendengkur puas di kakinya, tidak lagi bersin-bersin.

Pak Bejo juga tampak puas, setelah berhasil menyelesaikan TTS kemarin berkat bantuan Arjuna. Ia sedang memulai TTS hari ini. "Wahana air besar tempat bersenang-senang, delapan huruf, huruf kedua A," gumamnya. Arjuna hanya tersenyum.

Bagi Arjuna, insiden 'Kegagalan Cascade Gaya Termal' menjadi pengingat yang aneh bahwa dunia mungkin lebih kompleks dan saling terhubung daripada yang ia bayangkan. Mungkin CSS bukan hanya untuk *browser*. Mungkin ada *stylesheet* tak terlihat yang mengatur segalanya, penuh dengan potensi *bug*, *conflict*, dan *override* yang tak terduga. Dan mungkin, hanya mungkin, *mousepad* murahan dengan gambar galaksi bisa menjadi alat *debugging* yang paling efektif. Atau mungkin ia hanya butuh lebih banyak tidur. Sulit untuk memastikannya. Yang jelas, hari itu ia memutuskan untuk menambahkan komentar di bagian paling atas file `personal_life.css` imajinernya:

`/* Prioritas Utama: Jaga suhu tetap nyaman. Gunakan !important jika perlu. Dan awasi mousepad itu. */`

---
**Illustration:** "An Indonesian man, Arjuna Wijayakusuma, wearing three colourful mismatched layers of jackets and a knitted beanie, stands on his apartment balcony at dusk. He is holding up a cheap-looking mousepad with a glow-in-the-dark Andromeda galaxy print towards a giant, glitching digital advertising billboard in the distance which displays a blue screen with the error message: 'Warning: Temperature module v1.2 failed. Defaulting to -5°C. Style conflict detected.' Below on the street, a security guard, Pak Bejo, is asleep on a stool next to his post, a newspaper crossword puzzle covering his face. Next door, Bu Retno peeks suspiciously from behind her shop's curtain. The overall atmosphere is absurdly mundane yet strangely technical."