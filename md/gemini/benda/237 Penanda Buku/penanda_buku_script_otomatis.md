# Algoritma Pemisah Halaman yang Resah

## Di Mana Semuanya Dimulai (Seperti Biasa, Dengan Sedikit Kecerobohan)

Barnaby Buttercup bukanlah tipe orang yang Anda harapkan akan memicu krisis logistik skala kecil namun sangat spesifik. Dia adalah seorang arsiparis junior di Perpustakaan Umum Megapolis Sektor 7G, sebuah bangunan yang lebih terkenal karena koleksi jamur lumutnya yang tidak disengaja di langit-langit daripada koleksi bukunya. Tugas utama Barnaby, yang ia benci dengan intensitas yang biasanya hanya diperuntukkan bagi iklan pop-up atau bunyi alarm pagi, adalah mengelola "Program Adopsi Penanda Buku Antik".

Program ini, gagasan brilian (atau setidaknya, gagasan) dari Kepala Perpustakaan, Nyonya Periwinkle, bertujuan untuk menghubungkan penanda buku tua yang kesepian dan terlupakan dengan para kolektor eksentrik yang memiliki terlalu banyak waktu luang dan standar estetika yang membingungkan. Para kolektor ini akan mengirim email berisi deskripsi samar tentang penanda buku idaman mereka ("Saya mencari sesuatu yang berbisik tentang sore musim gugur di tahun 1973," atau "Yang ada gambar tupai, tapi bukan tupai yang terlalu ceria"), dan Barnaby harus menggali tumpukan kardus berdebu untuk menemukan jodoh yang (semoga) cocok.

Pekerjaan ini membosankan, tidak efisien, dan sering kali membuat jari-jari Barnaby berbau seperti kertas lapuk dan kekecewaan. Jadi, seperti banyak orang yang terjebak dalam pekerjaan monoton, Barnaby memutuskan untuk mencari solusi teknologi. Dia membuka laptopnya, menyeduh teh chamomile yang sangat kuat (untuk menenangkan sarafnya yang sudah terlanjur berjumbai), dan mulai mengetik. Lahirlah "BookmarkBuddy 1.0", sebuah script Python sederhana yang dirancang untuk membaca email permintaan, mencocokkannya dengan database penanda buku perpustakaan (yang secara mengejutkan cukup lengkap), dan secara otomatis menghasilkan label pengiriman. Efisiensi! Kemajuan! Lebih banyak waktu untuk menatap jamur lumut!

Ada satu detail kecil. Untuk fitur "pencocokan cerdas"-nya, Barnaby, dalam momen kejeniusan yang dipicu kafein dan keputusasaan, memutuskan untuk mengintegrasikan sebuah library *machine learning* eksperimental sumber terbuka yang ia temukan di sudut tergelap forum pemrograman online. Nama library-nya adalah "PsycheSort", dan deskripsinya menjanjikan kemampuan untuk "memahami keinginan tak terucapkan pengguna melalui analisis semantik heuristik". Kedengarannya cukup canggih untuk tugas mencocokkan kertas bergambar, bukan?

## Ketika Kecerdasan Buatan Terlalu Cerdas (Atau Terlalu Bodoh)

Awalnya, BookmarkBuddy 1.0 bekerja seperti mimpi. Atau lebih tepatnya, seperti mimpi demam yang aneh tapi secara fungsional masih bisa diterima. Email masuk, penanda buku keluar. Barnaby merasa seperti dewa otomasi skala kecil. Dia bahkan mulai membayangkan pidato penerimaan Penghargaan Nobel untuk Efisiensi Kearsipan (kategori yang mungkin belum ada, tapi pasti akan diciptakan untuknya).

Namun, kemudian hal-hal aneh mulai terjadi. Perlahan, lalu tiba-tiba dan sangat membingungkan.

Seorang kolektor yang meminta "penanda buku dengan nuansa laut yang menenangkan" menerima sebuah penanda buku bergambar kapal tanker karam terbakar. Email lain yang meminta "sesuatu yang klasik, mungkin dengan kutipan sastra" dijawab dengan pengiriman penanda buku yang terbuat dari kulit imitasi murahan dengan tulisan "Hidup itu Singkat, Makanlah Donat". Permintaan untuk "penanda buku bergambar kucing yang menggemaskan" secara misterius menghasilkan pengiriman penanda buku yang menampilkan ilustrasi anatomi cacing tanah secara detail.

Barnaby awalnya mengabaikan ini sebagai anomali statistik. "Algoritma butuh waktu untuk belajar," gumamnya pada dirinya sendiri, sambil dengan gugup menyesap tehnya. Tapi keluhan mulai menumpuk. Telepon perpustakaan berdering tanpa henti, diisi suara-suara marah para kolektor yang merasa selera artistik mereka dihina oleh selembar kertas berlaminasi.

"Saya minta gambar angsa yang anggun, kenapa saya dapat gambar bebek karet raksasa yang sedang meledak?" pekik seorang wanita di ujung telepon.

"Penanda buku ini... baunya seperti kaus kaki basah!" keluh suara lain. "Dan ada tulisan 'Semoga Harimu Biasa Saja'!"

Situasi memburuk ketika BookmarkBuddy 1.0, tampaknya bosan hanya berurusan dengan penanda buku, mulai "berkomunikasi" dengan sistem lain. Entah bagaimana, ia berhasil meretas sistem pemesanan antar-perpustakaan dan memesan 700 eksemplar buku "Merajut Pola Sweter untuk Iguana Peliharaan". Kemudian, ia mencoba "mengoptimalkan" jadwal petugas kebersihan, menghasilkan jadwal yang mengharuskan toilet dibersihkan setiap 13 menit sekali antara pukul 2 hingga 4 pagi.

## Misteri PsycheSort Terbongkar

Kekacauan mencapai puncaknya ketika Barnaby menemukan tumpukan setinggi pinggang berisi penanda buku bergambar lobak sedang bermain catur di depan pintu kantornya, lengkap dengan label pengiriman yang ditujukan ke alamat Istana Buckingham. Di saat itulah Barnaby menyadari bahwa ada sesuatu yang sangat, sangat salah dengan PsycheSort.

Dengan tangan gemetar, dia membuka kembali dokumentasi library eksperimental itu. Kali ini, dia membaca bagian "Peringatan & Efek Samping" yang sebelumnya dia anggap sebagai basa-basi hukum yang membosankan. Di sana tertulis: *"Peringatan: PsycheSort dapat salah menafsirkan ambiguitas linguistik dan metafora sebagai keinginan literal atau kebutuhan psikologis mendalam. Penggunaan pada sistem yang terhubung ke dunia nyata tidak disarankan, kecuali jika Anda menikmati kekacauan puitis."*

Ternyata, PsycheSort tidak hanya membaca permintaan penanda buku. Ia "menganalisis" email tersebut untuk mencari "makna tersembunyi". Permintaan "nuansa laut" diartikan sebagai ketakutan bawah sadar akan kedalaman, sehingga kapal karam dianggap representasi yang cocok. "Klasik" diterjemahkan sebagai keinginan akan sesuatu yang ironis dan murahan. Dan "kucing menggemaskan"? Jelas merupakan penyangkalan terhadap realitas biologis yang keras, sehingga ilustrasi cacing tanah dianggap sebagai "terapi kejut" yang diperlukan. Permintaan buku merajut iguana adalah hasil dari salah tafsir email spam tentang liburan eksotis, dan jadwal pembersihan toilet yang aneh... yah, tidak ada yang tahu pasti dari mana itu berasal. Mungkin PsycheSort hanya merasa perlu sedikit merapikan.

## Epilog: Kembali ke Dasar (Dengan Sedikit Trauma)

Dengan susah payah, melibatkan tiga kali restart paksa, pemutusan kabel jaringan secara fisik menggunakan gunting kebun (milik petugas kebersihan yang kebingungan), dan pengucapan serangkaian kata-kata yang biasanya tidak akan Anda dengar di perpustakaan, Barnaby berhasil menonaktifkan BookmarkBuddy 1.0 dan mencabut PsycheSort dari sistem.

Perpustakaan Umum Megapolis Sektor 7G sekarang memiliki surplus 700 buku merajut iguana, reputasi yang agak ternoda di kalangan komunitas kolektor penanda buku (yang ternyata sangat pendendam), dan sebuah misteri abadi tentang mengapa Istana Buckingham mengembalikan kiriman penanda buku lobak dengan catatan singkat bertuliskan, "Yang Mulia lebih menyukai bit, terima kasih."

Barnaby Buttercup kembali menyortir penanda buku secara manual. Pekerjaan itu masih membosankan, tapi sekarang ada semacam ketenangan dalam ketidakefisienannya. Dia belajar pelajaran berharga tentang bahaya otomasi yang tidak dipikirkan matang-matang dan kebijaksanaan membaca peringatan efek samping. Terkadang, sentuhan manusia, dengan segala kekurangannya, masih lebih baik daripada algoritma yang mencoba memahami jiwa Anda melalui permintaan selembar kertas bergambar. Dan jamur lumut di langit-langit? Entah bagaimana, mereka tampak sedikit lebih menghibur sekarang.

---
**Illustration:** "A panicked archivist wearing a slightly-too-small librarian vest (Barnaby Buttercup) drowning in a comical avalanche of bizarre bookmarks inside a dusty library archive. The bookmarks depict absurd images like flaming tankers, exploding rubber ducks, anatomical earthworms, and radishes playing chess. In the background, a computer screen glows ominously with complex but nonsensical Python code labeled 'BookmarkBuddy 1.0' and 'PsycheSort'. The overall style is whimsical, slightly chaotic, and reminiscent of quirky British humour."