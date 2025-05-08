# Pembalasan Div Yang Mengambang

## Penemuan Yang Seharusnya Tetap Terkubur

Digdo Prasojo bukanlah tipe orang yang Anda harapkan menemukan rahasia terdalam peradaban digital. Sehari-hari, ia bekerja sebagai "Penata Letak Arsip Digital" di Perpustakaan Nasional Sub-Basement H, sebuah pekerjaan yang terdengar jauh lebih megah daripada kenyataannya (sebagian besar melibatkan pemilahan file .zip yang korup dari era GeoCities). Namun, Digdo memiliki satu kebiasaan aneh: ia terobsesi dengan komentar dalam kode sumber lama. Baginya, baris-baris // TODO: Perbaiki ini nanti sebelum kiamat atau /* Kenapa ini berfungsi? Jangan tanya saya. */ adalah jendela menuju jiwa para pemrogram masa lalu.

Suatu Selasa pagi yang lembap dan berbau debu server, Digdo sedang menelusuri sisa-sisa situs web promosi untuk merek minuman soda yang sudah lama bangkrut (rasa unggulannya: "Kemangi Berkarbonasi"). Di tengah lautan tag <font> yang mengerikan dan GIF animasi hamster menari, ia menemukan sebuah blok komentar yang tidak biasa dalam file style.css yang tampak sepele:
    
    
          /*
    Dokumen Internal KPSS - Rahasia Tingkat Terasi Udang
    Properti 'position: absolute;' versi 0.9b
    PERINGATAN: Jangan pernah menetapkan nilai 'top', 'left', 'right', atau 'bottom'
    secara bersamaan ke bilangan prima yang berbeda dalam satu viewport.
    Konsekuensi: Ketidakstabilan Spasial Lokal Tingkat 3 (KSLT3).
    Lihat memo Z-47b untuk protokol penahanan darurat.
    Penghancuran dokumen ini diwajibkan setelah implementasi v1.0.
    Tertanda, BvP.
    */
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

"KPSS?" gumam Digdo. "Ketidakstabilan Spasial Lokal? Baron von Pixelburg?" Nama terakhir itu samar-samar dikenalnya dari berita-berita teknologi obskur – kepala Komite Penyelarasan Sintaks Semesta, sebuah badan internasional semi-pemerintah yang bertugas (secara teori) memastikan bahwa semua kode di internet berperilaku sopan dan tidak menyebabkan sakit kepala massal.

Ketidakstabilan Spasial Lokal Tingkat 3 terdengar... menarik. Penasaran, Digdo membuat sebuah halaman HTML sederhana di komputernya. Sebuah div kosong, diberi latar belakang merah menyala. Lalu, dengan jari gemetar karena campuran kafein dan antisipasi absurd, ia mengetik:
    
    
          #kotak-bahaya {
      position: absolute;
      top: 7px; /* Bilangan prima */
      left: 11px; /* Bilangan prima */
      right: 13px; /* Bilangan prima */
      bottom: 17px; /* Bilangan prima */
      width: 50px;
      height: 50px;
      background-color: red;
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Ia menyimpan file itu dan membukanya di peramban. Kotak merah itu muncul sejenak, lalu bergetar hebat. Monitor Digdo berkedip. Lampu neon di atas kepalanya berdengung dengan nada mengancam. Lalu, hal paling aneh terjadi: tumpukan map berisi formulir pajak tahun 2008 di sudut mejanya tiba-tiba melayang sekitar tiga sentimeter dari permukaan, berputar pelan, sebelum jatuh kembali dengan bunyi gedebuk yang lesu.

"Oh," kata Digdo pelan. "Ini mungkin menjelaskan kenapa kucing tetangga kemarin terlihat menempel di langit-langit."

## Eskalasi Eksponensial Elemen

Berita tentang fenomena aneh mulai menyebar seperti properti display: block; yang tidak diinginkan. Awalnya kecil-kecil. Cangkir kopi yang menolak diletakkan di tatakannya, melayang beberapa milimeter di atasnya. Stapler kantor yang tiba-tiba memutuskan untuk memposisikan dirinya secara absolut di tengah koridor, menyebabkan beberapa kecelakaan kecil yang melibatkan tulang kering dan sumpah serapah. Poster motivasi di dinding kantor yang mulai tumpang tindih satu sama lain, menciptakan kolase surealis dari kata-kata seperti "TIM KERJA" dan "GAPAI IMPIANMU" yang sebagian tertutup oleh gambar elang botak yang tampak bingung.

Media menyebutnya "Sindrom Elemen Mengambang" atau "Glitch Gravitasi Lokal". Para ilmuwan menggaruk-garuk kepala, mengeluarkan teori tentang anomali medan magnet atau partikel subatomik yang sedang iseng. Hanya Digdo yang tahu (atau setidaknya, mencurigai) penyebab sebenarnya: penyalahgunaan position: absolute; yang tidak disengaja namun meluas, dipicu oleh kerangka kerja CSS baru yang populer yang secara otomatis menghasilkan nilai posisi berdasarkan algoritma yang, sialnya, menyukai bilangan prima.

Di tengah kekacauan yang berkembang, Komite Penyelarasan Sintaks Semesta (KPSS) mengadakan konferensi pers darurat. Di podium berdiri Baron von Pixelburg, seorang pria dengan rambut perak disisir rapi ke belakang, kacamata berbingkai tebal, dan ekspresi wajah yang seolah-olah baru saja menelan kamus istilah teknis yang sangat kering.

"Warga dunia maya dan dunia nyata," Baron memulai, suaranya datar dan monoton, "Kami di KPSS sangat prihatin dengan laporan tentang... ketidakteraturan spasial yang baru-baru ini terjadi. Tim ahli kami sedang bekerja tanpa lelah untuk mengidentifikasi sumber anomali ini." Ia berhenti sejenak, menyesuaikan kacamatanya. "Kami menduga ini mungkin terkait dengan penggunaan berlebihan... gradient linier yang kompleks atau mungkin bayangan kotak (box-shadow) yang tidak dioptimalkan."

Digdo, menonton siaran langsung di monitornya yang sekarang sedikit miring, mendengus. "Bayangan kotak? Yang benar saja. Ini jelas KSLT3!"

Tapi Baron melanjutkan, "Kami mengimbau masyarakat untuk tetap tenang dan menghindari penggunaan properti CSS yang berpotensi menimbulkan ketidakstabilan visual. Sementara itu, KPSS akan meluncurkan Inisiatif Penyelarasan Global, mengerahkan sumber daya kami untuk memulihkan keteraturan visual di seluruh jaringan."

Pidato Baron dipenuhi jargon teknis yang meyakinkan namun samar. Ia berbicara tentang validasi W3C, pentingnya reset CSS, dan bahaya menggunakan !important secara sembrono. Semua perhatian tertuju pada kekacauan visual – elemen yang tumpang tindih, tata letak yang rusak, benda-benda yang melayang secara acak. Tidak ada yang memperhatikan detail kecil yang tersembunyi di balik layar.

## iframe Pencuri Kaus Kaki

Sementara dunia panik karena vas bunga mereka mencoba bergabung dengan lukisan dinding, Digdo melakukan penyelidikan lebih lanjut. Ia kembali ke kode sumber situs soda kemangi itu. Komentar tentang KSLT3 memang mengkhawatirkan, tapi ada sesuatu yang lain yang mengganggunya. Di bagian bawah file HTML, tersembunyi di antara tag-tag penutup, ada sebuah <iframe> yang hampir tak terlihat:
    
    
          <iframe src="https://kpssx-sockdata-survey.internal/collector.php?ref=soda-kemangi" style="width:1px; height:1px; opacity:0.01; z-index:-9999;"></iframe>
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Html

IGNORE_WHEN_COPYING_END

kpssx-sockdata-survey.internal? Survei data kaus kaki? Ini tidak masuk akal. Kenapa sebuah badan standar teknis peduli dengan preferensi kaus kaki orang?

Digdo mulai menggali lebih dalam. Ia menemukan <iframe> serupa yang tersembunyi di puluhan situs web lama lainnya, semuanya tampaknya ditanam sekitar waktu yang sama ketika spesifikasi position: absolute; versi 0.9b itu aktif. Setiap kali halaman dimuat, sebuah skrip kecil di dalam iframe itu tampaknya mencoba mendeteksi warna dominan pada layar pengguna – sebuah proxy kasar, mungkin, untuk warna pakaian yang sedang mereka lihat atau pakai.

Sebuah teori gila mulai terbentuk di benak Digdo. Kekacauan KSLT3 ini... apakah ini disengaja? Atau setidaknya, dimanfaatkan? Baron von Pixelburg, dengan penampilannya yang kaku dan birokratis, tiba-tiba tampak mencurigakan. Mungkinkah fokus pada kekacauan visual hanyalah pengalih perhatian raksasa?

Sementara itu, KPSS, di bawah arahan Baron, meluncurkan "solusi" mereka: sebuah patch CSS global yang didorong ke semua peramban. Patch itu memang sedikit mengurangi efek melayang, tetapi dengan efek samping yang aneh: semua elemen dengan properti border-radius tinggi (lingkaran atau bentuk sangat bulat) kini memancarkan cahaya hijau samar. Dan, yang lebih penting bagi Digdo, patch itu diam-diam menambahkan iframe pengumpul data kaus kaki versi baru ke setiap halaman web yang dimuat.

"Dia tidak mencoba memperbaikinya," bisik Digdo pada monitornya. "Dia membuatnya lebih buruk. Tapi kenapa... kaus kaki?"

## Gulir Sampai Mual

Digdo tahu dia harus bertindak. Mengungkap kebenaran tentang position: absolute; saja tidak cukup. Ia harus membongkar skema kaus kaki Baron von Pixelburg. Tapi bagaimana caranya? KPSS memiliki sumber daya yang hampir tak terbatas dan kendali atas infrastruktur inti web.

Ia kembali memikirkan penemuan awalnya. Komentar di file CSS soda kemangi. Memo Z-47b. Ia belum berhasil menemukan memo itu, tapi mungkin ada petunjuk lain di kode lama tersebut. Matanya tertuju pada sebuah tag yang sudah lama terlupakan, digunakan untuk membuat teks berjalan di situs web tersebut:
    
    
          <marquee behavior="scroll" direction="left" scrollamount="20">RASAKAN SENSASI KEMANGI BERKARBONASI!</marquee>
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Html

IGNORE_WHEN_COPYING_END

Tag <marquee>. Relik dari masa lalu web yang dianggap norak dan mengganggu. Tapi Digdo teringat pernah membaca catatan kaki di spesifikasi HTML 2.0 beta yang sangat obskur (yang biasanya hanya dibaca oleh orang-orang yang benar-benar tidak punya kehidupan sosial). Catatan kaki itu menyebutkan efek samping fisiologis yang aneh dari <marquee> dengan scrollamount tinggi – sesuatu tentang disonansi visual-vestibular yang dapat menyebabkan mual ringan jika dilihat terlalu lama. Itu dianggap sebagai bug minor dan dengan cepat dihapus dari draf berikutnya.

Sebuah ide, sangat absurd sehingga mungkin berhasil, muncul di benaknya.

Malam itu, Baron von Pixelburg sedang memberikan pidato kemenangan di markas besar KPSS (Gedung Monolitik Minus Satu, yang ironisnya sedikit miring akibat KSLT3). Layar raksasa di belakangnya menampilkan grafik rumit tentang "Indeks Stabilitas Visual Global" yang (secara fiktif) meningkat.

"Berkat kerja keras tanpa henti dari para insinyur kami," Baron berkata dengan nada puas, "Kita telah berhasil mengatasi krisis ketidakstabilan spasial. Keteraturan telah dipulihkan. Anda sekarang dapat kembali menikmati pengalaman menjelajah web yang aman dan... sejajar secara horizontal."

Tepat pada saat itu, semua layar di ruangan – termasuk layar raksasa di belakang Baron – tiba-tiba menjadi hitam. Lalu, teks hijau terang muncul, bergulir sangat cepat dari kanan ke kiri:

**< marquee behavior="scroll" direction="left" scrollamount="50" style="font-size: 72pt; color: lime;">BARON VON PIXELBURG ADALAH PENCURI DATA KAUS KAKI! DIA MEMANFAATKAN KSLT3 UNTUK MELUNCURKAN LINI BUSANA KAKI MONOKROMATIKNYA! LIHAT IFRAME TERSEMBUNYI DI SEMUA SITUS ANDA! BUKA SOURCE CODE-NYA SEKARANG!</marquee>**

Digdo, yang berhasil meretas sistem presentasi KPSS dari kafe internet murah di seberang jalan (menggunakan kerentanan SQL injection klasik di portal login tamu), tersenyum tipis. Ia telah menanam kode <marquee> itu di setiap template slide.

Efeknya instan. Ruangan itu dipenuhi erangan pelan. Para pejabat KPSS, teknisi, dan wartawan yang hadir mulai memegangi perut mereka. Warna wajah mereka berubah dari merah muda sehat menjadi hijau pucat yang tidak menyenangkan. Guliran teks yang sangat cepat dan terang itu, dikombinasikan dengan stres dan mungkin sisa-sisa efek KSLT3, bekerja lebih baik dari yang diharapkan Digdo.

Baron von Pixelburg sendiri adalah yang paling parah terkena dampaknya. Ia terhuyung mundur dari podium, matanya terpaku pada teks yang menuduhnya. Wajahnya memucat drastis. "Kaus... kaki... monokromatik..." gumamnya, sebelum akhirnya ambruk ke lantai dengan bunyi gedubrak yang tidak elegan, dikalahkan bukan oleh logika atau bukti, tetapi oleh tag HTML usang dan serangan mual hebat.

Kekacauan pun terjadi. Orang-orang mulai memeriksa kode sumber di ponsel mereka, menemukan <iframe> kaus kaki yang tersembunyi. Skandal itu meledak. Baron von Pixelburg ditangkap (setelah ia sadar dan diberi obat anti-mual). Lini busana kaus kakinya, "PixelSocks: Elegan dalam Setiap Langkah", dibatalkan sebelum sempat diluncurkan.

Adapun "Kesalahan Besar" position: absolute;, itu tidak pernah benar-benar diperbaiki. KPSS, dalam kekacauan pasca-skandal, hanya merilis patch lain yang lebih merupakan solusi sementara: properti CSS baru bernama position: mostly-stable;. Itu tidak sepenuhnya menghentikan benda-benda melayang, tetapi setidaknya mengurangi frekuensinya menjadi gangguan sesekali yang dapat ditoleransi, seperti lalat yang berdengung atau iklan pop-up yang terlalu agresif.

Digdo Prasojo kembali ke pekerjaannya di Sub-Basement H, sedikit lebih puas dengan dunia. Ia masih memilah .zip korup, tetapi sekarang ia melakukannya dengan kesadaran bahwa bahkan baris kode yang paling terlupakan pun dapat memiliki konsekuensi yang sangat aneh, dan bahwa terkadang, senjata paling ampuh melawan konspirasi teknologi global adalah tag <marquee> yang ditempatkan dengan baik. Dan sesekali, ketika tidak ada yang melihat, ia akan memeriksa apakah tumpukan formulir pajaknya masih sedikit melayang. Hanya untuk memastikan.

---

**Illustration:** "A chaotic office scene. A slightly tilted room. In the center, a man in a sharp suit (Baron von Pixelburg) lies dramatically fainted on the floor, looking nauseous. Behind him, a giant screen displays rapidly scrolling green text using the HTML marquee tag effect, reading 'BARON VON PIXELBURG IS A SOCK DATA THIEF!'. Around him, other office workers in suits look pale and hold their stomachs, clearly feeling sick from the scrolling text. Random office objects like a stapler and a coffee mug are floating slightly off the desks due to the lingering spatial instability. The overall style is absurd, slightly retro-tech, and comedic."
