# Shader Error di Stasiun Berikutnya

## Sebuah Loket yang Terlalu Polygonal untuk Kebaikan Sendiri

Alkisah, di sebuah sudut kota yang lebih dikenal karena lubang di jalannya ketimbang kemajuan teknologinya, berdirilah sebuah loket tiket bus antarkota. Loket ini, secara arsitektur, adalah sebuah mahakarya mediokritas tahun 1970-an: beton brutalist yang mulai lumutan, jendela kaca buram yang entah kenapa selalu terasa lengket, dan aroma samar campuran disinfektan murah dan keputusasaan. Namun, di balik fasad yang menjemukan itu, tersembunyi sebuah anomali teknologi yang begitu mencengangkan, begitu tidak pada tempatnya, sehingga keberadaannya saja sudah cukup untuk membuat alis para filsuf terangkat—jika saja ada filsuf yang cukup sial untuk ingin naik bus dari terminal ini.

Di dalam bilik sempit itu, duduklah seorang pria bernama Bardi. Bardi adalah tipe pria yang wajahnya seolah dirancang oleh komite yang tidak pernah akur. Ekspresinya permanen di antara kebingungan ringan dan iritasi mendalam. Yang membuatnya semakin menarik (atau menyedihkan, tergantung sudut pandang Anda) adalah kenyataan bahwa di depannya, alih-alih mesin tiket tua yang berderit atau buku kas kusam, terhampar sebuah stasiun kerja grafis canggih. Layar ultra-lebar melengkung menampilkan antarmuka yang kompleks, penuh dengan slider, tombol, dan jendela-jendela yang menampilkan wireframe tiga dimensi dari… entahlah, mungkin model molekuler dari kesabaran yang menipis. Ini adalah perangkat lunak rendering 3D dan simulasi fisika kelas atas, jenis yang biasanya Anda temukan di studio efek visual Hollywood atau laboratorium penelitian partikel subatomik, bukan di loket tiket bus yang melayani rute ke Puncak atau Cianjur.

Hari itu, seperti hari-hari lainnya, Bardi sedang bergulat dengan Binatang Teknologi ini. Bukan karena dia ingin menciptakan efek ledakan spektakuler atau mensimulasikan pembentukan galaksi. Tidak, Bardi hanya mencoba menjual tiket bus.

## Dialog Wireframe dan Tekstur yang Hilang

"Selamat siang," ujar seorang pria bernama Ardi, yang baru saja mencapai bagian depan antrean yang secara mencurigakan bergerak lambat. Ardi adalah individu yang memancarkan aura 'saya-hanya-ingin-ini-cepat-selesai'. "Saya mau tiket ke Sukabumi, berangkat sore ini."

Bardi mendongak dari layar, matanya sedikit menyipit seolah mencoba melakukan *ray tracing* pada wajah Ardi. "Sukabumi, ya? Sebentar," gumamnya, jemarinya mulai menari canggung di atas keyboard beriluminasi RGB. Di layar, sebuah model 3D bus yang sangat detail muncul. Terlalu detail, sebenarnya. Anda bisa melihat pantulan awan di jendela (yang aneh, karena di luar sedang mendung), tekstur karat mikroskopis di bemper, bahkan simulasi partikel debu yang melayang malas di dalam kabin virtual.

"Baik," kata Bardi, lebih kepada monitor daripada Ardi. "Sistem meminta saya untuk mengoptimalkan *mesh* penumpang terlebih dahulu. Apakah Anda keberatan jika saya melakukan *retopology* cepat pada representasi avatar Anda?"

Ardi mengerjap. "Reto-apa? Saya cuma mau tiket. Satu lembar. Kertas."

"Ah, tapi ini prosedur," desak Bardi, mengklik beberapa tombol dengan ragu. "Untuk memastikan pengalaman perjalanan yang mulus secara algoritmik. Nah, menurut data biometrik Anda—yang secara otomatis dipindai saat Anda menginjak ubin ke-tujuh dari pintu masuk, ngomong-ngomong—sistem menyarankan kursi nomor 12B. Ini adalah kursi dengan *occlusion culling* optimal untuk pemandangan sisi kiri dan *shader* anti-mabuk darat terbaru."

Di layar, avatar 3D Ardi yang tampak aneh (dengan proporsi kepala yang sedikit terlalu besar dan tekstur jaket yang tampak seperti pola kamuflase digital yang gagal) ditempatkan di kursi 12B bus virtual. Tiba-tiba, avatar itu mulai bergerak-gerak tak menentu, lengannya menembus sandaran kursi seolah-olah hukum fisika hanyalah saran opsional.

"Ups," gumam Bardi. "Sepertinya ada *clipping error* pada *bounding box* avatar Anda. Atau mungkin *inverse kinematics*-nya perlu di-debug. Sebentar, saya coba jalankan simulasi *ragdoll*."

Avatar Ardi di layar langsung ambruk lemas di kursi, kepalanya terkulai dengan sudut yang mustahil secara anatomis.

"Sudahlah!" seru Ardi, kesabarannya mulai menipis seperti lapisan ozon di atas Antartika. "Lupakan avatarnya, lupakan shader-nya! Saya hanya butuh tiket fisik!"

"Tiket fisik?" Bardi tampak terkejut, seolah Ardi baru saja meminta untuk membayar dengan kulit kerang langka. "Tapi… resolusi cetaknya mungkin tidak optimal jika *anti-aliasing*-nya belum dikonfigurasi dengan benar. Bisa-bisa tujuan Anda terlihat *pixelated* nanti."

## Antrean Absurditas yang Dirender

Di belakang Ardi, antrean mulai bergolak. Seorang wanita tua mengeluh bahwa *bump map* pada simulasi wajahnya membuatnya terlihat lebih tua sepuluh tahun. Seorang pria berkumis tebal bersikeras bahwa *particle effect* simulasi asap knalpot bus terlalu realistis dan membuatnya batuk sungguhan. Suasana semakin tegang, seperti adegan *render* yang hampir kehabisan memori.

Tiba-tiba, sebuah notifikasi muncul di layar Bardi, diiringi suara 'ping' yang nyaring. Bunyinya: "Peringatan: Lisensi 'Simulasi Cuaca Dinamis untuk Rute Antarkota' akan kedaluwarsa dalam 24 jam. Perbarui sekarang untuk terus menikmati fitur hujan meteor acak dan invasi alien sporadis."

"Ah, ini dia masalahnya," kata Bardi dengan nada lega yang aneh. Dia menunjuk sebuah poster kecil yang tertempel di dinding bilik loket, yang selama ini terabaikan oleh semua orang. Poster itu menampilkan gambar seekor tapir yang tersenyum sambil memegang kunci inggris raksasa, dengan tulisan: "Proyek 'Revitalisasi Transportasi Publik Melalui Visualisasi Fotorealistik Tahap III' - Didanai oleh Hibah Pengembangan Urban Eksperimental Walikota (dan Sedikit Anggaran Sisa dari Proyek Monorel Gagal)."

Ardi membaca tulisan itu dua kali. "Jadi… semua ini… karena…"

"Ya," potong Bardi, kini tampak sedikit bangga. "Ternyata, sistem ini awalnya dirancang oleh Departemen Perencanaan Kota untuk membuat simulasi lalu lintas super realistis. Tapi kemudian anggarannya dipotong, dan satu-satunya departemen yang mau menerima alih teknologinya adalah kami di bagian tiket bus. Sedikit penyesuaian di sana-sini, dan voilà! Loket tiket paling canggih se-Jawa Barat!"

"Penyesuaian?" ulang Ardi tak percaya. "Anda menyebut ini penyesuaian? Ini seperti menggunakan teleskop Hubble untuk mencari kunci mobil yang hilang!"

Bardi mengangkat bahu, yang dalam bahasa tubuh birokrat berarti 'bukan masalah saya'. "Prosedur adalah prosedur. Nah, bagaimana dengan tiketnya? Apakah Anda mau versi *low-poly* untuk keberangkatan lebih cepat, atau menunggu *full render* dengan *global illumination*?"

Ardi menghela napas panjang, merasakan kewarasannya mulai mengalami *decompilation*. "Yang mana saja yang bisa membawa saya keluar dari sini paling cepat."

Bardi mengangguk paham, lalu dengan beberapa klik terakhir, sebuah mesin printer di sampingnya berderak hidup. Perlahan, selembar kertas keluar. Bukan tiket bus biasa. Itu adalah cetakan berwarna berkualitas tinggi yang menampilkan gambar bus 3D tadi, dengan avatar Ardi yang masih terkulai lemas di kursi 12B, dikelilingi oleh kode-kode aneh dan diagram vektor. Di bagian bawah, tertulis: "Bukti Konseptual Perjalanan - Render #734 - Tujuan: Sukabumi (Approx.) - Valid jika tidak terjadi *kernel panic*."

Ardi menatap 'tiket' itu, lalu ke Bardi, lalu ke antrean yang menatapnya penuh harap sekaligus putus asa. Dia merasa seperti karakter dalam sebuah game petualangan absurd yang bug-nya lebih banyak dari fitur aslinya. Tanpa berkata apa-apa lagi, dia mengambil kertas itu dan berjalan gontai menuju peron, bertanya-tanya apakah bus yang akan datang nanti benar-benar nyata, atau hanya aset 3D yang lupa di-render dengan benar.

---
**Illustration:** "A cramped, dingy bus ticket booth from the 1970s. Inside, a bewildered-looking clerk (Bardi) is struggling with an absurdly oversized, glowing, futuristic computer workstation displaying complex 3D bus models and confusing graphs. Outside the booth, a queue of impatient and bizarrely rendered people (Ardi at the front, looking exasperated, an old lady complaining about her facial 'bump map') waits under a flickering neon sign. A small, faded poster on the booth wall shows a smiling tapir holding a giant wrench with incomprehensible bureaucratic text below it. The overall mood is a comical clash of outdated infrastructure and bewilderingly complex, misused technology."