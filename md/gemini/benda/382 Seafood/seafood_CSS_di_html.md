# Santapan Laut Bergaya Lembar Riwayat

## Insiden Udang Melayang dan Kepiting Marjin Negatif

Restoran "Bahari Biru Binaria" bukanlah tempat makan seafood biasa. Orang tidak datang ke sana hanya untuk udang bakar madu atau kepiting saus Padang. Mereka datang untuk *pengalaman*. Pengalaman yang, belakangan ini, lebih sering melibatkan teriakan frustrasi dan piring yang dilempar daripada decak kagum kuliner. Masalahnya bukan pada kesegaran bahan baku – ikannya masih melompat girang beberapa jam sebelum disajikan – melainkan pada *presentasi*-nya, yang diatur oleh sistem yang dipinjam dari dunia yang sama sekali berbeda: Cascading Style Sheets, atau CSS.

Barnaby Pinter, sang pemilik sekaligus koki kepala (yang sebelumnya adalah *front-end developer* yang mengalami kejenuhan karir akut), percaya bahwa setiap hidangan adalah sebuah halaman web yang bisa disantap. Ide brilian, pikirnya. Praktiknya? Bencana absolut yang ditata dengan indah (atau kadang tidak indah sama sekali).

Malam itu, kekacauan dimulai ketika Tuan Purbawijaya, seorang kritikus makanan dengan kumis lebih lebat dari rumput laut nori, memesan "Simfoni Udang Windu Windu". Apa yang datang ke mejanya adalah sebuah piring porselen putih bersih, di atasnya lima ekor udang windu berukuran impresif melayang sekitar sepuluh sentimeter di udara, berputar pelan seolah terjebak dalam gaya tarik nol pribadi mereka.

"Permisi," panggil Tuan Purbawijaya dengan suara serak menahan amarah dan kebingungan. "Udang saya... mereka... mengambang?"

Barnaby muncul dari dapur, celemeknya tercoreng saus tiram dan sesuatu yang tampak mencurigakan seperti kode hex untuk warna #FF6347 (Coral). "Ah, ya! Itu `position: absolute;` dikombinasikan dengan sedikit `transform: rotate(360deg); animation: spin 5s linear infinite;`. Elegan, bukan? Menangkap esensi kebebasan laut!"

"Saya tidak ingin udang saya bebas! Saya ingin memakannya!" protes Tuan Purbawijaya, mencoba menusuk seekor udang dengan garpunya, yang tentu saja gagal karena udang itu terus berputar di luar jangkauan. "Bagaimana saya bisa memberi saus lemon jika targetnya terus bergerak?"

Barnaby menggaruk dagunya. "Hmm, *user experience issue*. Mungkin saya perlu menambahkan `cursor: pointer;` pada udang dan sedikit *JavaScript* untuk *event listener* `onClick` yang menghentikan animasi? Akan saya catat untuk *update* berikutnya."

Sebelum Tuan Purbawijaya sempat merespons dengan sesuatu yang mungkin melibatkan pelemparan piring (yang kemungkinan akan diintersep oleh aturan `overflow: hidden;` entah bagaimana), seorang wanita di meja sebelah menjerit. Pesanan kepiting saus tiramnya baru saja tiba, tetapi kepiting itu tampaknya telah salah memahami konsep ruang pribadi. Capitnya menjorok keluar piring, menembus taplak meja, dan sebagian tubuhnya tampak lenyap di bawah permukaan meja seolah-olah dunia fisik hanyalah lapisan tipis di atas *markup* yang mendasarinya.

"Ya Tuhan! Kepiting saya tenggelam!" pekiknya.

Barnaby bergegas ke sana. "Ah, bukan tenggelam, Nyonya. Itu hanya efek dari `margin-left: -50px;` dan mungkin sedikit masalah `z-index`. Seharusnya ia berada *di atas* meja, bukan menembusnya. Maaf, saya pasti salah mengetik selectornya. Mungkin saya tidak sengaja menargetkan `table` bukannya `#plate-crab-special`." Ia mengetuk-ngetuk meja seolah mencari panel *debug*. "Tenang, ini hanya masalah *rendering*. Kepitingnya secara teknis masih utuh."

## Kekacauan Kasaskade dan Debugging Langsung

Situasi memburuk dengan cepat. Sepiring kerang hijau tiba di meja lain dengan setiap kerang diberi `display: block;`, sehingga mereka menumpuk vertikal seperti menara reyot yang siap runtuh. Pesanan cumi goreng tepung muncul dengan setiap cincinnya memiliki `border: 5px dotted magenta;`, membuatnya tampak seperti artefak alien psikedelik daripada makanan. Seseorang memesan ikan bakar, dan ikan itu datang dengan `filter: grayscale(100%);`, tampak menyedihkan dan sama sekali tidak menggugah selera.

"Ini tidak bisa diterima!" seru seorang pelanggan, berdiri. "Saya datang ke sini untuk makan, bukan untuk menyaksikan krisis *deployment*!"

Barnaby mulai panik. Ia berlari kembali ke dapur, bukan untuk mengambil pisau, tetapi laptopnya. Ia membukanya di atas meja kasir yang sekarang dikelilingi pelanggan marah. "Tenang, tenang! Saya hanya perlu memeriksa *stylesheet* utamanya. Mungkin ada *override* yang tidak terduga atau masalah *specificity*!"

Ia mulai mengetik dengan panik, gumamannya dipenuhi istilah-istilah aneh. "`!important` sialan ini lagi! Siapa yang menaruh `padding: 200px;` pada semua elemen `.seafood`? Dan mengapa `font-family` ikan kakap ini diatur ke Comic Sans?!"

Tiba-tiba, lampu di restoran berkedip-kedip liar. Udang Tuan Purbawijaya berhenti berputar dan jatuh ke piring dengan bunyi 'plop' yang menyedihkan. Kepiting yang setengah menembus meja tiba-tiba muncul sepenuhnya, tetapi sekarang terbalik. Kerang hijau berhamburan ke lantai. Cumi goreng tepung kehilangan garis putus-putus magentanya dan menjadi transparan sepenuhnya.

"Apa yang terjadi?" tanya seorang pelayan muda bernama Dodo, yang tugasnya malam itu tampaknya hanya meminta maaf berulang kali.

Barnaby menatap layar laptopnya, matanya terbelalak ngeri. "Oh tidak. Bukan hanya *stylesheet* lokal. Ini... ini *cascade*-nya! Ada yang mengacaukan *User Agent Stylesheet* realitas itu sendiri!"

Tepat pada saat itu, sebuah detail kecil yang sebelumnya terabaikan menjadi pusat perhatian. Di sudut dapur, dekat tempat sampah, ada seember kecil berisi ikan teri segar. Ember itu sedikit bocor, dan tetesan air asin jatuh secara ritmis ke kabel daya usang yang terhubung ke server mini yang menjalankan sistem "Presentasi Kuliner Berbasis CSS" milik Barnaby. Setiap tetesan, tampaknya, menyebabkan lonjakan listrik mikro, mengirimkan karakter acak – titik, koma, kurung kurawal – langsung ke file CSS utama. Seekor ikan teri kecil, saksi bisu yang tak disengaja, telah melakukan *live debugging* pada kenyataan itu sendiri, dengan hasil yang bisa ditebak: kekacauan total.

## Resolusi Ember dan Gaya Standar Peramban

"Ember itu!" teriak Barnaby, menunjuk dengan jari gemetar. "Sumber *bug*-nya! Air asin itu menginterferensi dengan *input stream*!"

Dodo, tanpa menunggu instruksi lebih lanjut, menyambar ember ikan teri itu dan memindahkannya jauh dari kabel listrik. Seketika, lampu berhenti berkedip. Udang di piring Tuan Purbawijaya kembali normal, meskipun tampak sedikit pusing. Kepiting kembali tegak. Cumi goreng tepung kembali terlihat dan berwarna keemasan yang wajar. Semua hidangan di restoran mendadak kembali ke presentasi standar yang membosankan namun fungsional, seolah *stylesheet* kustom telah dihapus dan semuanya kembali ke *default browser style*.

Keheningan canggung menyelimuti restoran. Para pelanggan saling pandang, lalu menatap makanan mereka yang kini tampak... biasa saja.

Tuan Purbawijaya menusuk udangnya dengan mudah. "Yah," katanya setelah mengunyah sejenak. "Rasanya lumayan. Tapi terus terang, saya sedikit merindukan putarannya."

Barnaby Pinter menghela napas lega, lalu menatap ember ikan teri itu dengan pandangan baru. Mungkin, pikirnya, ada potensi di sini. Mungkin bukan CSS yang salah, tapi mediumnya. Mungkin sudah waktunya untuk mengeksplorasi "Presentasi Kuliner Berbasis Ikan Teri"? Ide itu menggelikan, tidak praktis, dan hampir pasti akan berakhir dengan bencana yang lebih besar. Sempurna.

---
**Illustration:** "A chaotic restaurant scene where seafood dishes are behaving bizarrely due to CSS rules: shrimp floating and spinning mid-air (`position: absolute; animation: spin`), a crab partially sunk into a table (`margin-left: -50px; z-index: -1`), calamari rings rendered invisible (`display: none;`), and a frantic chef (Barnaby) frantically typing CSS code on a laptop amidst angry customers. In the corner, a small, leaky bucket of anchovies is dripping onto a sparking power cord connected to a server, clearly labeled 'Reality Stylesheet Engine'."