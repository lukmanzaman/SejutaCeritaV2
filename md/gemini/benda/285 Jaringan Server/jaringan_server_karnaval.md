# Festival Ping Tertinggi di Kota Ini

## Perihal Balon dan Bandwidth

Bagi sebagian besar umat manusia, kata "karnaval" membangkitkan citra bianglala berputar malas di bawah langit senja, aroma popcorn mentega yang terlalu manis, dan suara tawa anak-anak yang kehilangan gigi susu saat mencoba memenangkan boneka beruang seukuran anak kuda poni. Namun, di Departemen Infrastruktur Teknologi Global Megacorp Cabang Cawang (atau DITGMCBC, nama yang bahkan para pegawainya enggan menyebut lengkap karena lidah bisa terkilir), "karnaval" memiliki makna yang jauh lebih… spesifik. Dan, terus terang saja, jauh lebih menyedihkan.

Hari ini adalah hari besar: peluncuran "Proyek Chimera", sebuah jaringan server baru yang konon akan merevolusi cara kami bertukar meme kucing dan spreadsheet anggaran yang membosankan. Pak Suryo, kepala departemen kami yang antusiasmenya seringkali melampaui batas kewajaran teknis, memutuskan bahwa acara ini tidak cukup hanya dengan presentasi PowerPoint dan kopi basi. Tidak, peluncuran server sekelas Chimera membutuhkan *pesta*. Sebuah *festival*. Sebuah *karnaval*. Lengkap dengan balon. Banyak sekali balon.

"Bayangkan saja, Budi!" seru Pak Suryo pagi itu, matanya berbinar seperti lampu indikator router yang baru di-boot. "Energi! Sinergi! Para *stakeholder* akan merasakan getaran positif dari infrastruktur baru kita!"

Saya, Budi Santoso, Teknisi Jaringan Tingkat Madya yang lebih nyaman berbicara dengan kabel UTP daripada manusia, hanya bisa mengangguk pelan sambil memastikan tidak ada confetti yang masuk ke dalam *cooling fan* server cadangan. Getaran positif yang saya rasakan hanyalah dengungan samar dari rak server dan firasat buruk yang mulai merayap di tulang punggung saya. Firasat buruk ini biasanya muncul setiap kali kata "sinergi" dan "balon" digunakan dalam kalimat yang sama di lingkungan kantor.

## Stan Permen Kapas dan Kegagalan Sistemik

Ruang server utama, biasanya tempat yang sunyi dan dingin penuh dengan kedipan lampu LED yang menenangkan, kini telah diubah menjadi sesuatu yang menyerupai persilangan antara pusat data dan pesta ulang tahun anak usia tujuh tahun yang sedikit kelebihan anggaran. Ada spanduk bertuliskan "Selamat Datang di Era Konektivitas Tanpa Batas!", balon helium berbentuk awan (cloud, paham kan? Sungguh jenaka), dan bahkan sebuah stan kecil di sudut yang menyajikan permen kapas berwarna biru muda, warna korporat kami. Dioperasikan oleh petugas kebersihan gedung yang tampak sama bingungnya dengan saya.

"Ini untuk meningkatkan *morale* tim," jelas Pak Suryo, sambil menjejalkan segumpal permen kapas ke mulutnya. "Lagipula, siapa yang tidak suka gula dan serat optik?"

Saya bisa memikirkan beberapa orang, terutama mereka yang harus membersihkan sisa lengketnya dari lantai anti-statis nanti. Rekan saya, Rina, seorang *sysadmin* veteran yang tingkat sinismenya hanya bisa disaingi oleh kemampuan *coding*-nya, berdiri di samping saya, menatap nanar ke arah stan permen kapas.

"Aku bersumpah, Bud," desisnya, "kalau ada satu helai benang gula itu masuk ke ventilasi Server 04, aku akan menggunakan kabel *fiber optic* itu untuk tujuan yang tidak tercantum dalam buku manual."

Acara dimulai dengan pidato Pak Suryo yang penuh semangat, diselingi oleh tepuk tangan sopan dari beberapa manajer departemen lain yang jelas-jelas hanya datang untuk kopi gratis (yang hari ini ironisnya disajikan dalam gelas kertas bertema sirkus). Kemudian, momen puncak: penekanan tombol merah besar (yang sebenarnya tidak terhubung ke mana pun, itu hanya properti dramatis) untuk secara simbolis mengaktifkan Proyek Chimera.

Lampu-lampu berkedip lebih cepat. Musik tekno generik mulai mengalun dari speaker portabel. Beberapa orang bahkan mencoba berdansa canggung di antara rak server. Semuanya tampak… berhasil?

Tentu saja tidak. Karena alam semesta memiliki selera humor yang aneh, terutama ketika menyangkut proyek IT yang terlalu ambisius.

## Ketika Router Menjadi Badut

Sekitar lima belas menit setelah "peluncuran" simbolis, layar monitor utama yang menampilkan status jaringan mulai berkedip-kedip aneh. Grafik *bandwidth* yang seharusnya menunjukkan garis hijau stabil kini melompat-lompat seperti badut di atas trampolin. Angka *latency* melonjak drastis. Email mulai gagal terkirim. Bahkan mesin kopi pintar di pantry, yang entah bagaimana terhubung ke jaringan baru ini, menolak mengeluarkan espresso dengan alasan "kesalahan sintaks pada permintaan kafein".

Kepala Pak Suryo berubah dari merah jambu ceria menjadi ungu pucat karena panik. "Ada apa ini, Budi? Rina? Bukankah ini seharusnya… mulus?"

"Mulus seperti jalanan Jakarta setelah hujan lebat, Pak," gumam Rina, jemarinya sudah menari di atas keyboard, mencoba mendiagnosis masalah di tengah keriuhan musik tekno dan aroma permen kapas.

Saya mulai memeriksa log sistem. Semuanya tampak normal pada awalnya. Tidak ada serangan dari luar, tidak ada *hardware failure* yang jelas. Hanya lalu lintas data yang tiba-tiba menjadi sangat lambat dan tidak menentu. Rasanya seperti seluruh jaringan memutuskan untuk mogok kerja dan pergi menonton sirkus. Ironis sekali.

Lalu mata saya menangkap sesuatu yang aneh di log akses salah satu *switch* utama. Ada lonjakan aktivitas jaringan yang tidak biasa, berasal dari… sudut ruangan. Sudut tempat stan permen kapas berdiri.

"Rina," kata saya pelan, "mesin permen kapas itu dicolokkan ke mana?"

Rina mengangkat alis. "Stopkontak dinding biasa, kurasa. Kenapa?"

"Tidak," sela petugas kebersihan yang sejak tadi diam-diam menyapu confetti. "Stopkontak dinding di sana rusak, jadi saya pakai kabel ekstensi. Dicolokkan ke UPS darurat di belakang Rak Server 3."

UPS. Darurat. Yang juga menyuplai daya ke *switch* jaringan inti. Mesin permen kapas, dengan elemen pemanasnya yang rakus daya dan motor pemintalnya yang menghasilkan medan elektromagnetik aneh, rupanya telah menciptakan gangguan listrik subtil yang cukup untuk membuat *switch* jaringan berperilaku seperti remaja labil yang baru putus cinta.

"Pak Suryo," kata saya dengan suara datar, mencoba menahan keinginan untuk tertawa histeris. "Saya pikir kita perlu mencabut mesin permen kapas itu. Segera."

Pak Suryo tampak bingung. "Tapi… tapi bagaimana dengan *morale*?"

"Persetan dengan *morale*, Pak!" seru Rina, akhirnya kehilangan kesabarannya. "Cabut benda itu sebelum seluruh infrastruktur kita berubah menjadi gumpalan gula digital!"

Dengan enggan, petugas kebersihan mencabut steker mesin permen kapas. Ada bunyi *klik* pelan dari UPS, diikuti oleh dengungan yang lebih stabil dari rak server. Di layar monitor utama, grafik *bandwidth* kembali normal. Angka *latency* turun drastis. Mesin kopi di pantry tiba-tiba mengeluarkan suara mendesis puas.

Keheningan canggung menyelimuti ruang server, hanya dipecahkan oleh suara musik tekno yang lupa dimatikan. Pak Suryo menatap mesin permen kapas yang kini diam dengan ekspresi campuran antara kebingungan dan kekecewaan.

"Jadi," katanya perlahan, "bukan serangan siber canggih dari kompetitor?"

"Bukan, Pak," jawab saya. "Hanya gula. Banyak sekali gula."

Rina mendengus. "Selalu gula. Atau balon. Lain kali, kalau mau meluncurkan server baru, bagaimana kalau kita coba… tidak melakukan apa-apa?"

Pak Suryo tampak mempertimbangkan usulan itu sejenak, lalu wajahnya kembali cerah. "Ide bagus, Rina! Mungkin kita bisa adakan 'Karnaval Minimalis' tahun depan! Hanya… server dan keheningan. Pasti revolusioner!"

Saya bertukar pandang dengan Rina. Sepertinya firasat buruk saya akan terus berlanjut. Setidaknya, untuk saat ini, jaringan sudah stabil. Dan saya punya cerita bagus tentang bagaimana permen kapas hampir meruntuhkan sebuah perusahaan multinasional. Mungkin tidak sebagus memenangkan boneka beruang seukuran kuda poni, tapi cukup menghibur bagi seorang teknisi jaringan.

---
**Illustration:** "A chaotic scene inside a server room ridiculously decorated like a cheap carnival. A flustered IT technician (Budi) points accusingly at a cotton candy machine plugged into a power strip connected to a server rack's UPS. His overly enthusiastic boss (Pak Suryo) looks confused, holding a half-eaten blue cotton candy. Another cynical technician (Rina) facepalms nearby. Balloons shaped like clouds float aimlessly among blinking server lights and tangled cables. The main monitor shows erratic network graphs resembling clown juggling patterns."