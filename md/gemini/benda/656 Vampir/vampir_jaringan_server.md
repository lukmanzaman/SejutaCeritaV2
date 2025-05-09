# Algoritma Aliran Arteri

## Selamat Datang di BitPuter Nusantara atau Semacamnya

BitPuter Nusantara menempati tiga lantai sebuah gedung perkantoran yang dulunya mungkin dirancang oleh seorang arsitek yang sangat menyukai labirin dan warna beige kusam. Gedung itu sendiri tampak seperti seseorang mencoba membangun replika besar dari sebuah modem ADSL tahun 1998, lengkap dengan ventilasi udara yang mengeluarkan suara desahan putus asa secara berkala. Di sinilah, di tengah keriuhan *start-up* teknologi yang berambisi mengubah dunia (atau setidaknya cara orang memesan lotek secara daring), Vladislav Pustakadentia menemukan dirinya terjebak dalam purgatori modern yang dikenal sebagai "pekerjaan kantor penuh waktu".

Vladislav, atau Vlad sebagaimana ia lebih suka (dan terpaksa) dipanggil di lingkungan yang terlalu akrab ini, bukanlah tipikal karyawan Anda. Untuk permulaan, usianya, jika dihitung dengan benar menggunakan kalender Gregorian dan beberapa asumsi tentang periode pra-Kristen di Wallachia, akan membutuhkan setidaknya empat digit. Kulitnya memiliki warna pucat seperti kertas perkamen mahal yang terlalu lama disimpan di ruang bawah tanah yang lembap, dan matanya menyimpan kedalaman yang biasanya hanya ditemukan di sumur tua atau laporan bug perangkat lunak yang sangat rumit. Pakaian kerjanya selalu berupa setelan tiga potong berwarna arang yang sempurna, bahkan pada hari Jumat kasual ketika rekan-rekannya muncul dengan kaus bergambar kucing bermain *synthesizer*.

Mengapa seorang bangsawan vampir kuno dengan silsilah yang dapat ditelusuri kembali ke masa ketika "jaringan" berarti sekelompok pemburu membawa tombak, berakhir mengurus *server farm* yang berisik dan berdebu di Jakarta Selatan? Jawabannya, seperti banyak tragedi besar dalam sejarah, melibatkan ekonomi dan koneksi internet yang buruk. Kastil leluhurnya di Pegunungan Carpathian, yang telah bertahan dari serbuan Ottoman, wabah pes, dan setidaknya dua kali renovasi interior gaya Baroque yang dipertanyakan, ternyata tidak dapat menahan gempuran tagihan WiFi fiber optik modern. Menjadi makhluk malam abadi ternyata tidak memberinya kekebalan terhadap kenaikan harga layanan data. Maka, dengan berat hati dan desahan yang bisa membekukan secangkir kopi panas, Vlad terpaksa mencari sumber penghasilan. Dan entah bagaimana, melalui serangkaian kesalahpahaman birokrasi daring dan CV yang sedikit "dipercantik" (pengalaman "manajemen aset berpendingin" selama berabad-abad terdengar cukup relevan untuk posisi *data center engineer*, bukan?), ia diterima di BitPuter Nusantara.

Departemen IT adalah jantung BitPuter, tempat keajaiban digital terjadi, atau lebih tepatnya, tempat di mana kepanikan dan kafein bercampur dalam dosis yang kurang sehat. Tim inti terdiri dari Jatmiko "Jet" Prabuwisesa, seorang programmer jenius yang bahan bakarnya tampaknya 90% kopi hitam dan 10% sarkasme, dan Sri "Riri" Laksmiwati, seorang *sysadmin* yang memiliki ketertiban seorang pustakawan arsip perang dunia dan kecintaan pada *spreadsheet* yang nyaris patologis. Riri adalah satu-satunya orang di perusahaan yang tahu di mana letak kabel LAN berwarna pelangi yang aneh itu, sebuah anomali visual di tengah lautan kabel abu-abu dan hitam yang membosankan, yang tampaknya menghubungkan sesuatu yang penting ke sesuatu yang lain yang sama pentingnya, meskipun tidak ada yang yakin apa persisnya. Kabel itu selalu menjadi bahan keluhan Jet, yang menganggapnya sebagai penghinaan estetika terhadap kesucian *server room*.

Lalu ada Vlad. Keahliannya dalam merapikan kabel memang tak tertandingi – ia menanganinya dengan keanggunan seorang konduktor orkestra yang mengatur senar biolanya, mungkin karena mengingatkannya pada struktur vena dan arteri yang rumit. Namun, ia memiliki kelemahan fatal bagi seorang teknisi IT: alergi parah terhadap debu (yang menurutnya terasa seperti "abu dari harapan yang pupus") dan kepekaan akut terhadap cahaya biru dari monitor, yang membuatnya merasa seperti baru saja menatap langsung ke matahari melalui teleskop.

"Pak Vlad, bisa tolong cek *latency* di *cluster* B?" suara Jet memecah kesunyian ruang server yang sejuk dan remang-remang, tempat favorit Vlad di seluruh kantor karena paling mirip dengan ruang bawah tanah kastilnya.

Vlad, yang sedang mengagumi susunan kabel *fiber channel* yang baru saja ia rapikan dengan presisi geometris, sedikit tersentak. "Ah, Tuan Jet. *Latency*? Maksud Anda… keterlambatan respons sistem? Seperti ketika seorang pelayan membutuhkan waktu terlalu lama untuk membawakan anggur darah pilihan?"

Jet menghela napas, menggosok pelipisnya. "Ya, Pak Vlad. Seperti itu. Tapi ini lebih ke milidetik daripada menunggu pelayan lamban. Cukup jalankan perintah `ping` ke alamat IP ini." Jet menyodorkan selembar catatan Post-It dengan serangkaian angka.

Vlad menatap catatan itu dengan tatapan kosong sesaat, lalu ke keyboard. Jari-jarinya yang panjang dan ramping melayang ragu di atas tombol. "Ping... Apakah itu semacam ritual pemanggilan modern? Seperti mengetuk tiga kali pada peti mati?"

Riri, yang sedang khusyuk memperbarui *spreadsheet* inventaris aset di laptopnya di sudut ruangan, mendongak. "Itu perintah dasar jaringan, Pak Vlad. Packet Internet Groper. Mengirim paket data kecil untuk melihat apakah server tujuan merespons dan seberapa cepat."

"Ah, *groper*," gumam Vlad, sedikit bergidik. "Kedengarannya agak tidak sopan." Namun, ia mengetikkan perintah itu dengan hati-hati. Hasilnya muncul di layar. "Tampaknya… ia merespons. Dengan kecepatan yang… cukup," lapornya, mencoba terdengar kompeten.

Jet melirik layar. "Cukup? Pak Vlad, *latency*-nya 300 milidetik ke server di rak sebelah! Itu bukan 'cukup', itu bencana! Seharusnya di bawah 5 milidetik! Ini seperti pelayan Anda bukan hanya lambat, tapi dia pergi ke kebun anggur dulu untuk memetik buahnya sendiri!"

Vlad mengerutkan kening. "Mungkin servernya sedang merenung. Mesin juga butuh waktu untuk introspeksi, Tuan Jet."

Sebelum Jet bisa menjawab dengan argumen yang mungkin melibatkan diagram jaringan dan peningkatan volume suara, pintu ruang server terbuka dan masuklah Bapak Baskoro Adiwignyo, CEO dan Visioner Utama BitPuter Nusantara. Bapak Baskoro adalah tipe pemimpin yang menghadiri konferensi teknologi di Bali hanya untuk sesi yoga pagi dan kembali dengan ide-ide revolusioner seperti "kantor tanpa meja" atau "mengganti semua *password* dengan afirmasi positif".

"Tim! Bagaimana *vibes* digital kita hari ini?" tanya Bapak Baskoro ceria, merentangkan tangannya seolah ingin memeluk seluruh rak server. Ia mengenakan kemeja batik sutra dengan motif *QR code* abstrak.

"Buruk, Pak Bos," sahut Jet masam. "*Latency* ke *cluster* B melonjak lagi. Dan ini bahkan bukan malam bulan purnama."

Ah, ya. Malam bulan purnama. Sumber dari segala masalah, atau setidaknya, masalah terbaru yang menghantui departemen IT BitPuter Nusantara. Selama tiga bulan terakhir, tepat pada malam ketika bulan bersinar penuh seperti koin perak raksasa di langit Jakarta yang berkabut, seluruh jaringan perusahaan akan mengalami *downtime* total selama beberapa jam. Tidak ada log kesalahan yang jelas, tidak ada tanda-tanda serangan *hacker*, tidak ada penjelasan logis. Server-server itu hanya… berhenti bekerja. Seolah-olah mereka tiba-tiba memutuskan untuk mogok kerja serempak demi mengagumi pemandangan langit malam.

"Bulan purnama?" Bapak Baskoro mengelus dagunya yang dihiasi janggut tipis. "Menarik. Sangat primal. Mungkin server kita merasakan tarikan energi kosmik? Sudah coba kita lakukan *grounding* spiritual pada rak server?"

Jet hanya bisa memijat pangkal hidungnya. Riri menghela napas pelan dan menambahkan catatan baru di *spreadsheet*-nya: "Investigasi potensi interferensi energi kosmik pada infrastruktur jaringan (arahan CEO)".

Vlad, sementara itu, berusaha keras untuk tidak terlihat gelisah. Bulan purnama memang memiliki efek… tertentu padanya. Semacam kegelisahan kuno, dorongan untuk melolong ke langit (yang untungnya bisa ia tahan), dan terkadang, sedikit kecerobohan saat menangani perangkat elektronik sensitif. Mungkinkah ia secara tidak sengaja… ah, tidak. Pasti ada penjelasan lain. Mungkin kualitas udara di Jakarta memburuk saat bulan purnama? Atau efek gravitasi bulan pada medan elektromagnetik lokal? Ia harus tetap tenang dan tidak menarik perhatian.

"Mungkin," Vlad angkat bicara dengan hati-hati, "masalahnya ada pada… debu? Saya perhatikan ada akumulasi partikel halus di sekitar unit pendingin *server* utama. Debu, seperti keraguan, bisa menyumbat aliran energi positif." Ia menunjuk ke arah sebuah rak server besar di tengah ruangan.

Jet mendengus. "Debu? Kita membersihkan ruangan ini setiap minggu, Pak Vlad. Lagipula, bagaimana debu bisa menyebabkan *downtime* hanya saat bulan purnama?"

"Mungkin itu... debu bulan?" celetuk Bapak Baskoro dengan antusias. "Debu kosmik yang terbawa angin matahari dan tertarik oleh gravitasi bulan! Kita bisa mematenkannya! 'LunarDust Server Cleanser'!"

Riri mencatat lagi: "Riset potensi komersialisasi produk pembersih debu berbasis partikel bulan (arahan CEO)".

Vlad mengabaikan ide CEO yang, terus terang, bahkan menurut standar vampir kuno, terdengar konyol. Ia mengeluarkan sesuatu dari tas kerjanya yang terbuat dari kulit kelelawar (imitasi, tentu saja, ia peduli lingkungan… sampai batas tertentu). Benda itu adalah sebuah pembersih debu antik, terbuat dari perak berukir halus dengan bulu-bulu hitam legam yang entah berasal dari makhluk apa. "Ini adalah pusaka keluarga," jelas Vlad, memegangnya dengan bangga. "Sangat efektif untuk menghilangkan jenis debu yang paling membandel sekalipun. Mungkin saya bisa mencoba membersihkan area sekitar server utama?"

Jet memutar bola matanya. "Terserah, Pak Vlad. Lakukan apa saja yang membuat Anda sibuk selagi saya dan Riri mencoba mencari tahu penyebab sebenarnya."

Riri menatap pembersih debu itu dengan curiga sejenak, lalu kembali ke *spreadsheet*-nya. Kabel LAN pelangi di sudut ruangan tampak berkilat sesaat di bawah cahaya lampu neon.

Dan begitulah hari-hari berlalu di BitPuter Nusantara. Jet semakin frustrasi, Riri semakin detail dalam mencatat anomali, Bapak Baskoro semakin banyak mengeluarkan ide-ide *new age* yang tidak praktis, dan Vlad semakin ahli dalam berpura-pura memahami jargon IT sambil diam-diam merindukan keheningan makam dan segelas darah O negatif berkualitas.

## Kegelapan, Data, dan Seekor Kucing Bernama Kernel Panic

Bulan purnama berikutnya menjelang dengan kepastian astronomis yang sama sekali tidak menghibur bagi tim IT BitPuter Nusantara. Ketegangan di kantor terasa lebih kental dari kopi Jet yang sudah dingin. Jet telah memasang monitor tambahan yang menampilkan grafik *real-time* dari setiap metrik server yang bisa ia pikirkan. Riri telah membuat *checklist* prosedur darurat sepanjang tiga halaman (dicetak rangkap empat, tentu saja). Bapak Baskoro menyarankan sesi meditasi bersama di ruang server untuk "menyelaraskan chakra digital kita dengan frekuensi lunar". Saran ini ditolak dengan sopan namun tegas oleh Jet dan Riri.

Vlad, di sisi lain, merasa semakin tidak nyaman. Selain kegelisahan bawaan malam bulan purnama, ia mulai mencurigai sesuatu. *Downtime* selalu terjadi sekitar pukul 02:00 dini hari. Itu adalah waktu ketika Pak Bejo, petugas kebersihan malam yang pendiam dan bermata lelah, biasanya melakukan ronda pembersihan di lantai mereka. Pak Bejo sering melaporkan hal-hal aneh – suara desisan dari rak server, bayangan bergerak di sudut mata, dan suatu kali, ia bersumpah melihat kabel data "menari seperti ular kobra". Tentu saja, tidak ada yang menanggapinya serius.

Malam itu, tim IT memutuskan untuk berjaga di kantor. Jet membawa termos kopi seukuran tabung pemadam kebakaran. Riri menyiapkan kantong tidur dan bantal leher ergonomis di samping rak *backup tape*. Vlad, karena tidak butuh tidur, hanya berdiri diam di sudut paling gelap ruang server, mencoba menyatu dengan bayangan dan berharap tidak ada yang memintanya untuk me-*reboot router* jiwa. Bapak Baskoro, setelah gagal meyakinkan tim untuk meditasi, memutuskan untuk pulang dan "memantau energi dari jarak jauh" menggunakan aplikasi *wellness* di ponsel pintarnya.

Sekitar pukul 01:45, suasana menjadi tegang. Grafik di monitor Jet mulai menunjukkan fluktuasi aneh. *Latency* melonjak, *throughput* menurun. Alarm sistem mulai berbunyi bip dengan nada panik yang semakin cepat.

"Mulai lagi!" seru Jet, jari-jarinya menari liar di atas keyboard. "Sistem pendingin cadangan gagal merespons! Suhu inti *server* utama naik!"

"Aku coba *failover* manual ke *cluster* C!" balas Riri, matanya terpaku pada layar laptopnya. "*Command rejected*! Akses ditolak!"

"Apa maksudmu ditolak? Siapa yang menolaknya?" tanya Jet, nadanya naik satu oktaf.

Di tengah kekacauan itu, Vlad menyipitkan matanya. Ia melihat sesuatu bergerak di atas rak *server* utama, tepat di bawah ventilasi AC yang sering ia keluhkan karena terlalu dingin. Bukan bayangan. Sesuatu yang solid. Sesuatu yang berbulu.

"Tunggu," kata Vlad pelan, suaranya nyaris tak terdengar di tengah bunyi alarm. "Ada… sesuatu di atas sana."

Jet dan Riri mengalihkan pandangan mereka dari layar sejenak, mengikuti arah pandangan Vlad. Di puncak rak *server* utama, meringkuk dengan nyaman di atas *casing* logam yang mulai menghangat, adalah seekor kucing gemuk berwarna hitam legam dengan sebercak putih di dadanya. Kucing itu mendengkur keras, tampak sama sekali tidak terganggu oleh kiamat digital mini yang sedang berlangsung di sekitarnya.

"Kernel Panic!" seru Riri. "Turun dari situ, nakal!"

Kernel Panic adalah kucing kantor tidak resmi yang diadopsi oleh departemen pemasaran setelah ditemukan berkeliaran di tempat parkir. Namanya diberikan oleh Jet dalam momen ironi pahit setelah *server crash* besar beberapa bulan sebelumnya. Kucing itu biasanya berkeliaran di lantai lain, jarang terlihat di ruang server yang dingin.

"Bagaimana dia bisa masuk ke sini?" tanya Jet bingung. "Dan kenapa dia tidur di atas *server* paling penting?"

Vlad mendekat perlahan. Saat ia semakin dekat, ia melihat sesuatu yang lain. Tepat di bawah tempat Kernel Panic tidur, ada genangan kecil air. Ventilasi AC di atasnya menetes pelan. Dan tetesan itu jatuh tepat ke…

"...kabel LAN pelangi itu," bisik Vlad. Kabel aneh yang dikeluhkan Jet, yang menghubungkan *server* utama ke sistem kontrol pendingin cadangan. Kabel itu kini basah, dan tampaknya menyebabkan korsleting halus yang hanya menjadi signifikan ketika beban sistem pendingin meningkat drastis… seperti yang terjadi ketika *server* bekerja lebih keras karena…

"Efek gravitasi bulan purnama," gumam Vlad, menyatukan kepingan puzzle yang absurd itu. "Entah bagaimana, tarikan gravitasi bulan mempengaruhi sistem drainase gedung tua ini, menyebabkan kondensasi berlebih pada ventilasi AC tepat di atas rak ini. Air menetes ke kabel pelangi itu, menyebabkan gangguan pada sistem pendingin. Server kepanasan, lalu *crash*. Dan kucing ini…" Vlad menatap Kernel Panic, yang kini menjilati kakinya dengan acuh tak acuh. "...tertarik pada kehangatan ekstra dari *server* yang mulai *overheat*."

Jet dan Riri terdiam, mencerna penjelasan yang begitu konyol namun, dalam konteks BitPuter Nusantara, terasa sangat masuk akal.

"Jadi… bukan *hacker*? Bukan sabotase? Bukan energi kosmik?" tanya Jet, terdengar sedikit kecewa.

"Hanya pipa bocor, kabel norak, dan seekor kucing yang suka tempat hangat," simpul Riri datar, sudah membuka laptopnya lagi, mungkin untuk menambahkan kolom baru di *spreadsheet*: "Risiko Downtime Akibat Interaksi Fauna Domestik dan Infrastruktur Hidrolik Gedung".

Vlad merasa lega sekaligus sedikit kesal. Lega karena ia tidak secara tidak sengaja menyebabkan kekacauan. Kesal karena penjelasan yang begitu duniawi dan… basah. Ia lebih suka jika pelakunya adalah goblin digital atau semacamnya.

Tiba-tiba, Vlad teringat sesuatu. Pembersih debu antiknya. Ia mengambilnya dari tasnya. "Mungkin ini bisa membantu mengeringkan kabel itu?" usulnya ragu. Bulu-bulu hitam legam di ujung pembersih itu tampak menyerap kelembapan di udara sekitarnya.

Jet menatap pembersih debu itu, lalu ke kabel pelangi, lalu ke kucing. "Yah," katanya sambil mengangkat bahu. "Lebih masuk akal daripada meditasi server."

Dengan hati-hati, Vlad menggunakan pembersih debu antiknya untuk menyeka kabel pelangi itu hingga kering. Anehnya, bulu-bulu itu menyerap air dengan sangat efisien. Begitu kabel kering, alarm berhenti berbunyi. Grafik di monitor Jet kembali normal. Suhu *server* mulai turun.

Riri mengangkat Kernel Panic dari atas rak. Kucing itu mendengkur dan menggosokkan kepalanya ke dagu Riri.

"Masalah terpecahkan?" tanya Jet, masih tampak tidak percaya.

"Untuk malam ini," kata Riri. "Besok kita harus memindahkan *server* itu atau memperbaiki AC-nya. Atau keduanya. Dan mungkin memasang tanda 'Dilarang Tidur di Atas Server' untuk Kernel Panic."

Vlad menghela napas lega. Krisis telah berakhir. Ia memasukkan kembali pembersih debu antiknya ke dalam tas. Benda itu terasa sedikit lebih berat, seolah-olah tidak hanya menyerap air, tetapi juga sedikit energi… atau mungkin hanya imajinasinya saja.

## Epilog di Ruang Fotokopi

Keesokan paginya, suasana di kantor kembali normal, yang berarti sedikit kacau tapi fungsional. Bapak Baskoro sangat gembira mendengar bahwa masalah "energi lunar" telah teratasi, meskipun ia tampak sedikit kecewa karena solusinya tidak melibatkan kristal atau nyanyian mantra. Ia segera mengusulkan produk baru: "CatGuard 3000", sebuah sistem penghalang kucing berbasis laser untuk rak server.

Jet dan Riri sibuk merencanakan pemindahan rak server dan menulis laporan insiden yang dengan hati-hati menghilangkan detail tentang peran kucing dan gravitasi bulan, menggantinya dengan jargon teknis tentang "fluktuasi lingkungan mikro yang tidak terduga mempengaruhi integritas konektor".

Vlad berdiri di dekat mesin fotokopi, menunggu dokumen spesifikasi *firewall* baru selesai dicetak. Ia merasa puas, meskipun sedikit lelah. Setidaknya ia bisa membuktikan nilainya, bahkan jika itu melibatkan penggunaan alat pembersih debu abad ke-17 untuk memperbaiki masalah IT abad ke-21.

Pak Bejo muncul di sampingnya, membawa keranjang sampah. "Selamat pagi, Pak Vlad," sapanya pelan. "Semalam ramai sekali ya di ruang server?"

"Ah, ya, Pak Bejo. Sedikit… masalah teknis," jawab Vlad diplomatis.

Pak Bejo mengangguk pelan. "Saya lihat kucing hitam itu lagi semalam. Tidur nyenyak dia di atas mesin yang berisik itu. Tapi yang aneh," Pak Bejo merendahkan suaranya, "saya lihat kabel yang warna-warni itu, kok kayaknya… bersinar sedikit ya pas kena air tadi malam? Kayak ada listrik kecil gitu."

Vlad berhenti. Bersinar? Ia tidak melihat itu. Mungkin hanya pantulan cahaya? Atau mungkin… kabel pelangi itu memang bukan kabel biasa? Dan pembersih debu antiknya… apa sebenarnya yang telah diserapnya?

Pertanyaan-pertanyaan itu melayang di benak Vlad saat mesin fotokopi mengeluarkan halaman terakhir. Ia mengambil dokumen-dokumen itu, berterima kasih pada Pak Bejo, dan berjalan kembali ke mejanya. Dunia modern memang penuh misteri. Setidaknya, ia masih punya pekerjaan untuk membayar tagihan WiFi kastilnya. Dan mungkin, hanya mungkin, pekerjaan di BitPuter Nusantara ini tidak akan terlalu membosankan. Selama ia selalu membawa pembersih debu antiknya. Untuk berjaga-jaga.

---
**Illustration:** "In a dimly lit, chaotic server room filled with racks of blinking computer servers, a pale, impeccably dressed ancient vampire (Vlad) with slightly pointed ears awkwardly uses an ornate, antique silver feather duster to gently dry a single, brightly colored rainbow-striped network cable dripping water from an overhead leaking AC vent. Nearby, a grumpy, coffee-fueled programmer (Jet) stares in disbelief at a monitor displaying crashing graphs, while a calm system administrator (Riri) meticulously takes notes on a clipboard, ignoring the fat black cat (Kernel Panic) sleeping peacefully atop the overheating main server rack directly under the dripping vent. The overall mood is a blend of high-tech panic and absurd normalcy."