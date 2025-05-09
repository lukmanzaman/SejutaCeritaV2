# Optimasi Horizon di Kota Kembang Jepun

Pak Bambang Renderprawiro memiliki masalah fundamental dengan matahari terbenam di Kota Kembang Jepun. Bukan karena warnanya kurang jingga, atau siluet pegunungannya kurang dramatis. Masalahnya, menurut Pak Bambang, murni teknis. Render cahayanya tidak efisien, *atmospheric scattering*-nya terlalu boros komputasi, dan ada indikasi kuat penggunaan *shader* yang ketinggalan zaman. Sebagai pensiunan insinyur grafika komputer terkemuka (setidaknya di gang rumahnya), beliau merasa terpanggil untuk melakukan optimasi. Kota Kembang Jepun, yang ironisnya terkenal akan keindahan senja alaminya, tidak menyadari bahwa salah satu warganya sedang merencanakan *patch update* besar-besaran untuk fitur unggulan kota tersebut.

## ## Keluhan Seorang Pensiunan Grafis

"Lihat itu, Joko! Lihat!" seru Pak Bambang suatu sore, menunjuk ke arah horizon barat dari balkon lantai dua rumahnya yang dipenuhi tumpukan buku manual perangkat lunak lawas dan beberapa *motherboard* yang sudah dipensiunkan. Jari telunjuknya yang kurus gemetar, bukan karena usia, tapi karena indignasi teknis.

Mas Joko Pixel, pemuda kurus berkaus "Gamer Sejati Tidak Pernah Mati, Hanya Respawn" yang sedang khusyuk menatap layar ponselnya, mendongak malas. "Lihat apa, Pak? Matahari mau tenggelam? Biasa aja, kan?"

"Biasa saja katamu?" Pak Bambang membetulkan letak kacamatanya yang tebal. "Perhatikan *gradient* warnanya! Transisinya kasar! Seperti pakai *8-bit color depth*! Dan awan itu," beliau menunjuk gumpalan awan kumulus yang tampak megah bagi mata awam, "lihat *edge*-nya! Terlalu halus! Mana *anti-aliasing*-nya? Ini jelas bukan *supersampling*, paling banter FXAA murahan!"

Mas Joko menghela napas. Sejak ia setuju menjadi asisten paruh waktu Pak Bambang (lebih tepatnya, karena ibunya Mas Joko adalah keponakan jauh istri Pak Bambang dan merasa kasihan pada pemuda pengangguran itu), sore harinya selalu diisi kuliah gratis tentang kekurangan teknis fenomena alam. "Pak, itu awan beneran, bukan model 3D di aplikasi Blender Kuno atau 3D Studio Min," gumam Mas Joko, kembali fokus pada pertempuran sengit di *Mobile Legends: Pertarungan Alam Baka*.

"Justru itu masalahnya!" Pak Bambang mondar-mandir di balkon. "Alam ini bekerja dengan prinsip fisika yang bisa dimodelkan secara matematis. Cahaya, partikel, atmosfer. Itu semua variabel! Dan variabel itu bisa dioptimasi! Matahari terbenam ini adalah *real-time rendering* skala kolosal, Joko! Dan performanya buruk! Boros sumber daya alam!"

Pak Bambang berhenti, menatap Mas Joko lekat-lekat. "Kau tahu berapa *frame rate* matahari terbenam ini? Kurasa tidak lebih dari 24 FPS, itupun dengan *frame drop* saat awan terlalu kompleks. Memalukan untuk sebuah sistem planetari!"

Mas Joko hanya bisa mengangguk pasrah. Diskusi tentang *ray tracing* vs *rasterization* dalam konteks pantulan cahaya di permukaan Sungai Cikapundung Purba yang mengalir tenang di kejauhan sudah menjadi santapan sehari-harinya. Kadang ia curiga, jangan-jangan Pak Bambang melihat dunia ini sebagai simulasi komputer raksasa yang perlu di-*debug*.

## ## Paguyuban Pecinta Senja Meradang

Tentu saja, tidak semua warga Kota Kembang Jepun berbagi pandangan teknokratis Pak Bambang. Di gardu ronda ujung kompleks perumahan Bougenville Asri, Paguyuban Pecinta Senja (PPS) sedang mengadakan rapat darurat. Dipimpin oleh Ibu Susi Cahyani, seorang guru TK purnabakti dengan kecintaan membara pada gradasi warna jingga dan ungu alami, suasana terasa tegang. Asbak penuh puntung rokok kretek dan gelas-gelas kopi hitam setengah kosong menjadi saksi bisu keresahan mereka.

"Saudara-saudara pecinta keindahan!" Suara Ibu Susi bergetar penuh emosi, syal batik motif mega mendungnya berkibar dramatis tertiup angin malam sepoi-sepoi (yang sebenarnya berasal dari kipas angin merek Maspion di sudut gardu). "Ada anomali! Senja kita... senja tercinta kita... terasa... berbeda!"

Pak Karjo, pensiunan masinis kereta api, mengangguk setuju. "Betul, Bu Susi! Kemarin sore, saya lihat warna jingganya agak... kotak-kotak? Seperti gambar di televisi tabung saya yang sudah mau rusak."

Bu Lilis, penjual gorengan di depan SD Negeri Harapan Bangsa 3, menimpali, "Dan awannya, Bu! Awan sebelah barat itu kok pinggirannya jadi aneh? Kayak digaris pakai spidol hitam? Biasanya kan lembut kayak kapas!"

Ibu Susi mengepalkan tangannya. "Ini pasti ulah seseorang! Ada yang mencoba mengusik kesakralan momen pergantian hari! Jiwa senja kita sedang diganggu!" Beliau berhenti sejenak, menatap tajam ke arah rumah Pak Bambang di kejauhan, yang kebetulan satu-satunya rumah di kompleks itu dengan antena parabola berukuran ganjil yang lebih mirip senjata rahasia di film-film *Star Battles*.

"Saya curiga..." Ibu Susi merendahkan suaranya, "...ini ada hubungannya dengan Tuan Insinyur Aneh itu! Siapa namanya? Bambang Render... Render... ah, sudahlah! Yang selalu bicara tentang poligon dan tekstur saat kita sedang menikmati keindahan alam!"

Seluruh anggota PPS mengangguk serempak. Pak Bambang, dengan obsesinya pada efisiensi grafis, memang sudah lama menjadi sosok eksentrik yang sering jadi bahan gunjingan halus di antara para penikmat senja. Mereka belum tahu sejauh mana 'ulah' Pak Bambang kali ini.

## ## Eksperimen Awal: Modulator Atmosfer 3000

Di balkonnya, Pak Bambang sedang sibuk menyetel sebuah perangkat aneh yang tampak seperti persilangan antara proyektor film tua, mesin las, dan dispenser air galon. Ini adalah mahakarya terbarunya: Atmosfer Modulator 3000.

"Joko, putar kenop *refraction index* ke 1.0005!" perintah Pak Bambang, matanya terpaku pada layar laptop yang menampilkan grafik-grafik rumit dan kode-kode tak terbaca.

Mas Joko, yang lebih tertarik pada notifikasi diskon *skin* hero di ponselnya, memutar kenop asal-asalan. "Yang ini, Pak?"

"Bukan yang itu, bodoh! Itu kenop intensitas *chromatic aberration*! Mau bikin pelangi palsu di tengah kota?" Pak Bambang menggerutu. "Yang ini!" Beliau menunjuk kenop berwarna biru langit dengan label tulisan tangan "Indeks Bias Udara (Jangan Disentuh Jika Tidak Paham Fisika Optik!)".

Atmosfer Modulator 3000 berdengung pelan, lalu memancarkan seberkas cahaya tak kasat mata ke arah langit barat yang mulai menguning. Di kejauhan, beberapa anggota PPS yang sedang berjaga di gardu ronda saling berpandangan.

"Kok... kok awan itu kayak ada garis bantunya ya?" bisik Pak Karjo, menyipitkan mata.

Bu Lilis menimpali, "Dan warna oranyenya... agak terlalu... tajam? Kayak di gambar kalender murah?"

Ibu Susi Cahyani menghela napas panjang. "Firasatku benar. Ada yang tidak beres."

Sementara itu, Pak Bambang tersenyum puas. "Lihat, Joko? *Subsurface scattering* pada partikel debu atmosfer sedikit lebih teratur! Efek *bloom*-nya juga lebih terkontrol, tidak berlebihan seperti bawaan pabrik alam."

Mas Joko hanya mengangkat bahu. Baginya, matahari terbenam tetaplah matahari terbenam. Yang penting sinyal internet lancar untuk main gim. Namun, ia harus mengakui, ada sesuatu yang sedikit... aneh. Cahaya senja yang biasanya lembut kini terasa sedikit lebih 'digital'. Hampir seperti melihat dunia melalui filter "Vivid" di aplikasi PhotoChop.

## ## Eskalasi Menuju Senja Beresolusi Rendah

Hari-hari berikutnya, Pak Bambang semakin berani dengan eksperimennya. Tidak puas hanya dengan mengatur indeks bias dan *bloom*, beliau mulai mencoba teknik yang lebih canggih.

"Hari ini kita coba simulasi *Global Illumination* secara *real-time*, Joko!" umum Pak Bambang suatu sore, sambil mengkalibrasi ulang lensa kristal pada Modulator Atmosfer 3000. "Kita akan menghitung pantulan cahaya tidak langsung dari setiap molekul udara! Dijamin bayangan di bawah awan akan lebih akurat secara fisik!"

Mas Joko hanya menguap. "Pak, kemarin sore ayam tetangga pada bingung. Katanya bayangan mereka jadi ada dua."

"Itu *bug* minor!" tukas Pak Bambang cepat. "Sudah saya *patch* tadi pagi dengan *firmware update* versi 1.2b. Harusnya sekarang bayangan sudah konsisten, walau mungkin sedikit lebih... *pixelated*."

Benar saja, sore itu, matahari terbenam di Kota Kembang Jepun menampilkan fenomena baru yang membingungkan. Warna-warnanya memang tampak lebih kaya, namun ada efek kotak-kotak halus yang terlihat jelas jika orang memicingkan mata. Beberapa awan tampak memiliki tekstur yang berulang, seperti *wallpaper* komputer yang dipasang secara *tiled*. Yang paling aneh, sesekali muncul artefak visual ganjil: kilatan cahaya singkat berbentuk geometris aneh, seperti segi delapan melayang atau bahkan, menurut beberapa saksi mata yang panik, bentuk teko teh transparan yang melintas cepat di horizon.

Paguyuban Pecinta Senja semakin panik. Ibu Susi Cahyani mengorganisir ronda malam untuk mengawasi aktivitas Pak Bambang. Mereka membawa senter, termos kopi, dan spanduk bertuliskan "Kembalikan Senja Kami yang Analog!" dan "Tolak Digitalisasi Horizon!".

"Ini sudah keterlaluan!" seru Ibu Susi dalam rapat darurat kedua di gardu ronda. "Senja kita sekarang seperti layar komputer murahan! Kemarin saya lihat ada *lens flare* aneh bentuknya kayak logo perusahaan minuman soda!"

"Dan burung-burung gereja terbangnya jadi patah-patah, Bu!" tambah Pak Karjo. "Kayak animasi *stop-motion*!"

"Kita harus bertindak!" pekik Ibu Susi. "Besok sore, kita demo ke rumah Tuan Render itu! Bawa angklung dan puisi protes!"

## ## Klimaks: *Blue Screen of Death* di Cakrawala

Pak Bambang, tidak menyadari (atau tidak peduli) dengan keresahan warga, justru merasa ini saatnya untuk langkah pamungkas: menerapkan *full ray tracing* pada seluruh panorama senja.

"Ini akan merevolusi pengalaman menikmati matahari terbenam, Joko!" jelas Pak Bambang berapi-api, sambil menghubungkan Modulator Atmosfer 3000 ke sebuah *supercomputer* rakitan yang terdiri dari puluhan konsol *PlaysTation* lawas yang dimodifikasi. "Setiap foton akan disimulasikan lintasannya secara akurat! Pantulan, pembiasan, kaustik! Hasilnya akan *photorealistic*... yah, lebih realistik dari realitas itu sendiri!"

Mas Joko, yang sedang mencoba mengunduh *update* gim berukuran 5GB menggunakan Wi-Fi rumah Pak Bambang yang kini sering terinterferensi oleh Modulator Atmosfer, hanya bergumam, "Asal jangan bikin *lag*, Pak."

Sore itu, saat matahari mulai condong ke barat, Pak Bambang menekan tombol 'Enter' pada *supercomputer*-nya. Modulator Atmosfer 3000 berdengung lebih keras dari biasanya, memancarkan energi aneh yang membuat bulu kuduk berdiri.

Di langit, keajaiban (atau kekacauan) terjadi.

Awalnya, warna senja menjadi luar biasa indah, begitu jernih dan detail hingga terasa tidak nyata. Setiap helai daun di pohon di kejauhan tampak jelas. Pantulan cahaya di permukaan sungai berkilauan dengan presisi matematis.

Namun, beberapa detik kemudian, sistem mulai kewalahan.

Warna-warna mulai berkedip acak antara ungu neon, hijau limau, dan biru elektrik. Matahari yang bulat sempurna tiba-tiba berubah bentuk menjadi polihedron kasar dengan sisi-sisi datar yang terlihat jelas, seperti model 3D yang belum di-*smooth*. Awan-awan kehilangan volumenya, beberapa tampak seperti kerangka kawat (*wireframe*) transparan. Artefak visual berbentuk teko teh muncul lagi, kali ini melayang-layang statis di beberapa titik. Lalu, momen yang paling mengerikan: seluruh langit barat tiba-tiba berubah menjadi biru solid selama sepersekian detik, dengan tulisan putih samar yang tampak seperti:

`KERNEL_PANIC - ATMOSPHERIC_RENDER_FAILURE`
`Error Code: 0x00DECAF`
`Rebooting Celestial Sphere... (Attempt 1 of 3)`

Kota Kembang Jepun gempar. Orang-orang berhamburan keluar rumah, menatap langit dengan ngeri dan bingung. Sirine mobil pemadam kebakaran meraung-raung tanpa tujuan jelas. Di jalanan, demonstrasi PPS pimpinan Ibu Susi yang baru saja dimulai sontak berubah menjadi kepanikan massal. Ibu Susi sendiri berdiri terpaku, angklung di tangannya terlepas, menatap horor pada "layar biru kematian" raksasa di cakrawala.

Di balkonnya, Pak Bambang menggaruk-garuk kepalanya. "Hmm... sepertinya ada *memory leak* di *shader* awan. Atau mungkin *driver* partikel atmosfernya tidak kompatibel dengan simulasi *ray tracing* skala penuh ini. Perlu *debugging*."

## ## Pemulihan Parsial dan Normalitas Baru yang Absurd

Di tengah kekacauan, Mas Joko, yang frustrasi karena koneksi internetnya putus total akibat anomali atmosferik, menggebrak salah satu konsol *PlaysTation* yang menjadi bagian *supercomputer* Pak Bambang. Tanpa sengaja, tangannya menyenggol sebuah tuas darurat berlabel "Kembali ke Pengaturan Pabrik Alam Semesta (Jangan Ditarik Kecuali Kiamat)".

Tuas itu bergeser sedikit. Modulator Atmosfer 3000 mengeluarkan suara seperti orang tersedak, lalu pancaran energinya meredup.

Perlahan, kekacauan di langit mulai mereda. Warna-warna kembali normal, meskipun mungkin sedikit lebih pudar dari sebelumnya. Matahari kembali bulat, walau kadang tampak sedikit bergetar di tepinya. Artefak teko teh menghilang. Langit biru kematian berganti menjadi gradasi jingga yang familiar.

Namun, tidak semuanya kembali seperti semula. Satu gumpalan awan besar di dekat horizon kini secara permanen tampak seperti model *wireframe* tiga dimensi. Garis-garis putih tipis membentuk kerangka awan itu, kontras dengan awan-awan lain yang tampak normal. Selain itu, jika diperhatikan baik-baik, kadang-kadang di sudut kanan bawah langit senja, muncul ikon kecil berkedip sesaat: lingkaran berputar dengan tulisan "Memuat..."

Pak Bambang memeriksa log sistem di laptopnya. "Hm, *rollback* ke *stable build* sebelumnya, tapi ada beberapa aset yang korup. Awan *wireframe* itu... anggap saja fitur artistik. Dan ikon 'memuat' itu... fitur *preload* untuk hari berikutnya. Sub-optimal, tapi setidaknya stabil."

Ibu Susi dan PPS, setelah kepanikan mereda, menginterpretasikan awan *wireframe* itu sebagai "cetak biru ilahi" atau "tanda kebesaran sang pencipta yang melampaui pemahaman manusia". Mereka mengklaim kemenangan, menyatakan bahwa doa dan protes mereka telah "memulihkan kesucian senja", meskipun kini dengan tambahan fitur aneh tersebut.

Pak Bambang, meskipun sedikit kecewa karena proyek *ray tracing*-nya gagal total, memutuskan untuk tidak melanjutkan eksperimennya. Perawatan *supercomputer* rakitannya ternyata cukup mahal, dan tagihan listriknya bulan itu membengkak secara astronomis.

Kota Kembang Jepun perlahan kembali normal, atau setidaknya, ke sebuah normalitas baru yang sedikit lebih absurd. Warganya mulai terbiasa dengan senja yang sesekali menampilkan ikon "memuat" dan satu awan permanen yang terlihat seperti bocoran dari proses pembuatan film animasi. Pak Bambang kembali ke rutinitasnya mengeluhkan *anti-aliasing* pada pola batik taplak meja, sementara Mas Joko akhirnya bisa kembali bermain *Mobile Legends: Pertarungan Alam Baka* dengan tenang, sesekali melirik ke awan *wireframe* di langit dan bertanya-tanya berapa jumlah poligonnya. Senja di Kota Kembang Jepun mungkin tidak lagi murni analog, tapi setidaknya, ia tetap menjadi tontonan yang unik.

---
**Illustration:** "A chaotic sunset scene over an Indonesian town. The sun is shaped like a low-poly sphere. Colors are flickering glitchily between neon purple and electric blue. Strange, transparent teapot-shaped lens flare artifacts float in the sky. One large cloud is rendered as a white wireframe model against the chaotic sky. Below, tiny figures of people look up in panic, while on a balcony, an old man in glasses (Pak Bambang) calmly analyzes the scene on a laptop next to a strange machine emitting faint light beams."