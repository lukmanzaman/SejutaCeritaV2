# Tabungan Berbentuk Poligon Rendah

## Bab Satu Dimana Sebuah Babi Keramik Mempertanyakan Hukum Fisika (Secara Halus)

Barnaby Finch adalah seorang pria yang hidupnya didedikasikan untuk efisiensi. Bukan efisiensi dalam arti bangun pagi atau membayar tagihan tepat waktu, melainkan efisiensi poligon. Sebagai seorang seniman grafika komputer lepas, Barnaby menghabiskan hari-harinya menatap layar, memanipulasi jaring-jaring digital, dan berjuang tanpa henti melawan pemborosan *vertex*. Baginya, sebuah model 3D dengan jumlah poligon lebih dari yang mutlak diperlukan adalah sebuah kejahatan terhadap estetika dan, mungkin, terhadap alam semesta itu sendiri.

Keyakinan ini merembes ke dalam kehidupan nyatanya. Cangkir kopinya memiliki sisi-sisi geometris yang tegas. Rak bukunya tampak seperti hasil *render* awal sebelum proses *smoothing*. Dan yang paling berharga, bertengger di sudut mejanya yang penuh kabel, adalah sebuah celengan keramik berbentuk babi. Babi ini bukanlah babi gemuk menggemaskan yang biasa Anda lihat. Tidak. Babi ini adalah mahakarya minimalisme poligonal. Hidungnya adalah prisma segitiga sederhana. Kakinya adalah empat silinder pendek yang nyaris tak berbentuk. Tubuhnya adalah kumpulan bidang datar yang bertemu pada sudut-sudut tajam yang memuaskan. Itu adalah celengan *low-poly* yang paling *low-poly* yang bisa dibayangkan, sebuah perwujudan fisik dari filosofi hidup Barnaby.

Celengan ini juga, secara teori, berfungsi sebagai tempat Barnaby menyimpan kembalian receh dari pembelian kopi darurat atau camilan tengah malam. Secara teori. Karena belakangan ini, Barnaby mulai curiga ada yang tidak beres dengan saldo keramiknya. Kadang-kadang, ketika ia memasukkan beberapa koin, suara gemerincing di dalamnya terdengar lebih penuh dari yang seharusnya. Di lain waktu, ia yakin telah memasukkan cukup banyak logam mulia untuk membeli pulau kecil (atau setidaknya pizza ukuran besar), tetapi ketika ia mengguncangnya, suaranya terdengar menyedihkan, seolah hanya dihuni oleh beberapa keping lima ratusan yang kesepian.

"Ini tidak logis," gumam Barnaby pada suatu Selasa pagi, setelah memasukkan koin seribu rupiah dan mendengar suara dentingan yang sama persis seperti kemarin ketika ia hanya memasukkan koin seratus perak. Ia menatap babi keramik itu dengan curiga. "Apakah ada *buffer overflow* di bagian bawahnya? Atau mungkin... *memory leak*?"

Pikirannya terganggu oleh bunyi notifikasi email yang melengking dari komputernya. Ah, Brenda. Klien terbarunya. Seorang wanita yang seleranya berbanding terbalik dengan Barnaby: dia menginginkan segalanya tampak "hiper-realistis", sebuah istilah yang membuat Barnaby bergidik. Proyek saat ini adalah merender gambar 3D untuk produk terbarunya: sebuah alat pemijat kaki elektrik berbentuk lumba-lumba dengan lampu disko internal.

"Barnaby sayang," email itu dimulai dengan nada yang terlalu ceria untuk jam sembilan pagi. "Aku sudah lihat draf lumba-lumbanya. Bagus sih, tapi kok sisiknya kurang *basah* ya? Aku ingin orang bisa *merasakan* kelembapannya hanya dengan melihat gambarnya. Bisa tambahkan efek tetesan air *dan* pantulan cahaya pelangi dari lampu disko di setiap tetesannya? Oh, dan pastikan tekstur kulit lumba-lumbanya sehalus sutra tapi juga sekuat baja. Terima kasih, muah!"

Barnaby menghela napas panjang, napas yang bisa mengisi sebuah balon udara kecil. Efisiensi poligon versus klien yang menginginkan render sekelas film Hollywood dengan bujet iklan koran lokal. Pertarungan abadi. Ia melirik celengan babinya lagi. Mungkin masalahnya bukan pada celengan itu. Mungkin masalahnya adalah pada realitas itu sendiri yang mulai menyerah pada permintaan tidak masuk akal.

## Bab Dua Tentang Klien dan Vertex yang Hilang

Beberapa hari berikutnya adalah kabut kafein dan klik mouse tanpa henti. Barnaby mencoba memuaskan keinginan Brenda akan lumba-lumba pemijat yang tampak lebih nyata daripada lumba-lumba asli. Ia menambahkan lapisan kilau, efek basah, pantulan cahaya kompleks, bahkan mencoba mensimulasikan pori-pori mikroskopis pada kulit karet lumba-lumba itu. Jumlah poligonnya meroket, melampaui batas kewarasan dan spesifikasi laptopnya.

Setiap kali komputernya mengeluarkan suara dengungan protes karena beban kerja yang berlebihan, Barnaby akan mengalihkan pandangannya ke celengan babi *low-poly* miliknya. Benda itu berdiri tegak, tenang, efisien. Sebuah oasis ketenangan geometris di tengah badai render yang kacau.

Namun, ketidakberesan saldo celengan terus menghantuinya. Suatu sore, setelah berhasil menambahkan efek "kilauan embun pagi" pada sirip lumba-lumba Brenda (permintaan terbaru via telepon yang berlangsung 45 menit), Barnaby memutuskan untuk melakukan investigasi serius.

Ia mengambil celengan itu dengan hati-hati, seolah memegang artefak kuno yang rapuh. Ia mengguncangnya pelan. Suaranya... penuh. Sangat penuh. Jauh lebih penuh daripada yang ia ingat. Padahal ia yakin belum memasukkan koin apa pun selama dua hari terakhir karena terlalu sibuk merender sisik lumba-lumba.

"Oke, babi," kata Barnaby pada celengan itu. "Mari kita lihat data mentahmu."

Dengan tekad seorang *debugger* yang menghadapi kode spaghetti, Barnaby menyalakan pemindai 3D genggamnya – sebuah alat yang biasanya ia gunakan untuk mengubah objek dunia nyata menjadi aset digital. Ia mulai memindai celengan babi itu dari setiap sudut, menciptakan replika virtual di layarnya.

Model 3D celengan itu muncul: sebuah kumpulan bidang datar dan sudut tajam yang familiar. Tapi saat Barnaby memperbesar tampilan *wireframe*-nya, sesuatu terasa aneh. Ada satu *vertex* di bagian perut babi itu yang tampak... sedikit keluar jalur. Hanya sepersekian milimeter, tapi cukup untuk mengganggu simetri kasarnya.

"Tidak mungkin," gumam Barnaby. "Aku ingat betul bentuk ini. *Vertex* itu seharusnya sejajar sempurna dengan bidang sebelahnya. Apakah... apakah celengan ini mengalami *mesh corruption*?"

Pikiran gilanya mulai berputar. Mungkinkah celengan ini bukan sekadar keramik? Mungkinkah ini semacam antarmuka fisik ke akun tabungan digitalnya, dan *glitch* perbankan menyebabkan perubahan bentuk fisik? Atau lebih buruk lagi, mungkinkah ini adalah *render* yang tidak stabil dalam matriks realitas yang lebih besar?

Tepat saat itu, teleponnya berdering. Brenda.

"Barnaby! Lumba-lumbanya hampir sempurna! Tapi aku baru kepikiran, bisa nggak kita buat dia sedikit... *berkilau* saat disentuh di layar? Semacam efek interaktif?"

Barnaby menutup matanya. "Brenda," katanya dengan suara datar. "Itu gambar statis. Bukan aplikasi interaktif."

"Oh, masa sih? Sayang sekali. Ya sudah, kalau begitu tambahkan saja latar belakang pantai tropis dengan matahari terbenam dan ombak yang bergerak. Jangan lupa pasirnya harus terlihat berkilauan!"

Barnaby menatap model 3D celengannya di layar, lalu ke celengan fisik di tangannya. Mana yang lebih tidak masuk akal? Kliennya, atau celengan keramik yang tampaknya memiliki *vertex* yang bandel?

## Bab Tiga Investigasi Geometris dan Secangkir Kopi Dingin

Obsesi Barnaby terhadap celengan babinya kini melampaui obsesinya pada efisiensi poligon. Proyek lumba-lumba Brenda terabaikan sejenak. Ia harus memecahkan misteri geometris ini.

Ia mencoba berbagai pendekatan. Pertama, ia mencetak model 3D celengan itu dalam skala 1:1 menggunakan printer 3D-nya (setelah menghabiskan satu jam mengkalibrasi ulang karena hasil cetakan pertamanya sedikit miring). Ia membandingkan cetakan plastik itu dengan celengan keramik asli. *Vertex* yang aneh itu memang ada di keduanya. Apakah ia salah ingat selama ini?

Kemudian, ia mencoba metode yang lebih analog. Ia mengambil jangka sorong dan busur derajat, mengukur setiap sudut dan panjang sisi celengan keramik itu dengan presisi seorang insinyur Swiss. Hasilnya ia catat dalam spreadsheet yang rumit, lengkap dengan grafik batang dan diagram lingkaran (yang ironisnya berbentuk sempurna). Data itu mengkonfirmasi adanya sedikit asimetri di area perut babi tersebut.

Ia mengguncang celengan itu lagi. Kali ini, suaranya terdengar hampir kosong. Padahal ia belum mengeluarkan sepeser pun.

"Ini pasti semacam anomali ruang-waktu lokal," pikir Barnaby, sambil menyeruput kopi dinginnya yang sudah terlupakan. "Mungkin celengan ini bertindak sebagai *cache* fisik untuk fluktuasi kuantum di pasar saham lokal? Atau mungkin... lubang cacing mini?"

Ia mulai mencari petunjuk lain. Ia membalik celengan itu dan memeriksa bagian bawahnya. Selain lapisan debu tipis dan bekas lecet kecil, ada sebuah cap samar yang tercetak di keramiknya. Bukan merek pabrik terkenal, bukan pula label harga. Hanya sebuah simbol aneh: spiral yang terputus dengan tiga titik di tengahnya. Di bawahnya, tulisan kecil yang nyaris tak terbaca: "Properti G'larbnik - Mohon Kembalikan Jika Tersesat Antar Dimensi (Opsional)".

Barnaby mengerjap. "G'larbnik? Kedengarannya bukan seperti nama toko gerabah di pojok jalan." Ia mencoba mencari nama itu di internet. Hasilnya nol. Seolah-olah nama itu tidak pernah ada di seluruh jaringan data manusia.

Pikiran liar kembali menyerbu: Mungkinkah celengan ini berasal dari... tempat lain? Dibeli dari toko barang antik aneh yang dikelola oleh entitas yang bosan dengan perjalanan intergalaksi dan memutuskan untuk pensiun di Bumi sambil menjual pernak-pernik kosmik murah? Gagasan itu begitu absurd sehingga hampir terasa masuk akal dalam konteks keanehan yang sedang terjadi.

Ia menatap babi keramik itu lagi. Bentuk *low-poly*-nya kini tampak bukan sebagai pilihan estetika, melainkan sebagai keterbatasan teknologi pembuatnya. Mungkin di tempat asalnya, ini dianggap sebagai *render* resolusi tinggi.

## Bab Empat Ketika Kebenaran Mungkin Lebih Absurd dari Bug Komputer

Setelah berjam-jam merenungkan cap G'larbnik dan kemungkinan asal-usul antar-dimensi celengannya, Barnaby mulai merasa lelah. Kepalanya pusing karena kafein, kurang tidur, dan perenungan metafisika tingkat rendah.

Ia memutuskan untuk menyerah sejenak pada misteri celengan itu. Mungkin ia hanya terlalu stres karena proyek Brenda. Mungkin *vertex* yang aneh itu memang sudah ada di sana sejak awal, dan fluktuasi jumlah koin hanyalah persepsinya yang terdistorsi oleh kelelahan. Ya, itu pasti penjelasan yang paling rasional.

Dengan enggan, ia kembali ke depan komputernya, siap untuk menambahkan efek kilauan pada pasir pantai virtual di belakang lumba-lumba pemijat kaki Brenda. Ia membuka file proyeknya, hanya untuk disambut oleh pemandangan yang membekukan darahnya (atau setidaknya membuatnya menumpahkan sisa kopi dinginnya).

Di layar, lumba-lumba hiper-realistis itu telah... berubah. Tekstur kulitnya yang halus kini menjadi bidang-bidang datar berwarna biru cerah yang bertemu pada sudut-sudut tajam. Efek basah dan pantulan pelangi lenyap, digantikan oleh *shading* datar sederhana. Lampu disko internalnya kini hanya sebuah poligon segi delapan berwarna merah muda. Seluruh model lumba-lumba itu kini tampak seperti sesuatu yang keluar dari video game era 90-an. Itu adalah lumba-lumba *low-poly*. Sangat *low-poly*.

Barnaby memeriksa riwayat revisi file. Tidak ada perubahan yang tercatat. Ia memeriksa log sistem. Tidak ada aktivitas mencurigakan. Seolah-olah file itu selalu seperti itu.

Ia menatap nanar pada lumba-lumba geometris di layarnya, lalu pada celengan babi geometris di mejanya. Apakah ini semacam... sinkronisasi estetika paksa? Apakah celengan G'larbnik itu memancarkan semacam medan pereduksi poligon yang mempengaruhi file digital di dekatnya?

Sebelum ia sempat merumuskan teori konspirasi baru yang melibatkan alien dan preferensi artistik mereka, sebuah notifikasi email baru muncul. Dari Brenda.

Subjek: PERUBAHAN MENDADAK! (PENTING!)

Isi: "Barnaby! Aku baru saja dapat pencerahan! Lupakan hiper-realisme! Itu sudah ketinggalan zaman! Aku ingin sesuatu yang lebih... *retro*! Lebih *edgy*! Aku ingin lumba-lumba pemijat kakiku terlihat seperti baru keluar dari game komputer jadul! Bisakah kamu membuatnya dalam gaya *low-poly* yang keren itu? Secepatnya ya! Aku yakin ini akan jadi tren besar!"

Barnaby terdiam, menatap layar dengan mulut sedikit terbuka. Ia melirik celengan babi *low-poly* di mejanya. Babi itu seolah balas menatapnya dengan tatapan keramiknya yang datar dan efisien. Jumlah koin di dalamnya? Tiba-tiba terdengar sangat pas. Tidak lebih, tidak kurang. *Vertex* yang aneh di perutnya? Tampaknya sudah kembali ke tempatnya semula, sejajar sempurna.

Mungkin, pikir Barnaby, beberapa misteri memang tidak perlu dipecahkan. Mungkin beberapa *mesh* memang tidak dimaksudkan untuk dioptimalkan. Dan mungkin, hanya mungkin, selera klien kadang-kadang bisa sama absurdnya dengan artefak dari G'larbnik.

---
**Illustration:** "A humorous scene inside a cluttered graphic designer's room. The designer, Barnaby, looking utterly bewildered, stares at his computer screen which displays a ridiculously low-polygon dolphin model against a simple sunset backdrop. On his desk, a starkly geometric, low-poly ceramic pig-shaped piggy bank sits innocently next to a spilled cup of cold coffee and scattered 3D modeling tools. The overall style is quirky and slightly surreal, emphasizing the clash between high-tech tools and low-poly aesthetics."