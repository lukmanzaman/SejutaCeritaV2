# Tragedi Magenta di Blok Ketiga

## Sebuah Visi di Tengah Dengungan Kipas CPU

Algernon "Algy" Piffle bukanlah sekadar programmer. Oh, tidak. Ia adalah seorang dramaturge digital, seorang maestro piksel, seorang Sutradara Web-Dramatis – gelar yang ia cetak sendiri pada kartu nama yang dibuatnya dengan susah payah menggunakan tabel HTML bersarang (sebuah praktik yang dianggap tabu bahkan oleh web developer paling konservatif sekalipun, tapi Algy bersikeras itu menambah ‘kedalaman struktural’). Tempat kerjanya, sanggar kreatifnya, adalah sudut remang-remang di Warung Internet "Kilat Jaya Net", sebuah institusi lokal yang lebih terkenal karena kecepatan unduh file-file-yang-sebaiknya-tidak-dibicarakan daripada sebagai pusat seni avant-garde.

"Perhatikan, Brenda," Algy berujar dengan nada khusyuk, matanya terpaku pada layar CRT 14 inci yang berkedip-kedip dengan warna yang agak terlalu antusias. Monitor itu, sebuah veteran perang dot-com bubble yang selamat secara ajaib, mengeluarkan desisan samar seolah setuju dengan kejeniusan yang terpancar darinya. "Ini adalah momen krusial. Momen di mana protagonis kita, Budi (diwakili oleh <div id="budi-hancur">), harus menyampaikan kepedihan terdalamnya setelah mengetahui hamster kesayangannya, Sir Reginald Fluffernutter III (direpresentasikan oleh variabel $hamster_takdir), ternyata alergi terhadap serbuk gergaji cedar."

Brenda {display: block;}, asisten Algy yang dibayar dengan janji persentase keuntungan dari "lisensi adaptasi interaktif" (sebuah konsep yang sama kaburnya dengan arti hidup bagi seekor amuba), mengangguk pelan. Matanya sedikit menyipit, mencoba memahami bagaimana serangkaian kurung sudut dan titik koma bisa menyampaikan nuansa kesedihan yang menghancurkan jiwa. "Jadi... bagaimana Budi... div ini... akan menangis, Pak Algy?" tanyanya hati-hati. Brenda belajar bahwa pertanyaan langsung tentang logika di balik proyek ini seringkali memicu monolog tiga puluh menit tentang 'semantik emosional tag' dan 'psikologi warna heksadesimal'.

"Ah, pertanyaan bagus, Brenda!" seru Algy, jemarinya menari di atas keyboard yang tombol ‘Caps Lock’-nya sudah menyerah pada takdir beberapa tahun lalu. "Kita tidak akan menggunakan <marquee> murahan atau GIF berkedip. Itu terlalu... rendahan. Tidak, kita akan menggunakan kekuatan murni CSS! Lihat ini!"

Algy mengetik dengan kecepatan seorang pianis konser yang dikejar tenggat pajak.
    
    
          #budi-hancur::after {
      content: '💧';
      position: absolute;
      font-size: 2em;
      color: #ADD8E6; /* Light Blue - Air mata standar */
      animation: berlinang-airmata 3s ease-in-out infinite alternate;
      left: 50%;
      transform: translateX(-50%);
      bottom: -30px;
      opacity: 0;
    }
    
    @keyframes berlinang-airmata {
      0% { opacity: 0; transform: translateY(0) translateX(-50%); }
      50% { opacity: 1; transform: translateY(10px) translateX(-50%); }
      100% { opacity: 0; transform: translateY(20px) translateX(-50%); }
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

"Lihat?" Algy bersandar dengan bangga. "Elegan. Subtil. Setiap tetes air mata digital (content: '💧') muncul, melayang sebentar dalam kesedihan yang menggantung, lalu menghilang ke dalam kehampaan eter digital. Ini bukan sekadar animasi, Brenda. Ini adalah puisi visual."

Di layar, sebuah emoji tetesan air memang muncul di bawah kotak abu-abu polos berlabel "Budi Hancur", bergoyang naik turun dengan ritme yang lebih mirip cegukan daripada tangisan memilukan. Brenda mengangguk lagi, kali ini lebih karena kasihan daripada pengertian. "Sangat... puitis, Pak Algy."

Narator, yang diam-diam mengamati dari sudut pandang seekor lalat buah yang kebetulan hinggap di kabel LAN kusut, merasa perlu menambahkan: Visi Algy Piffle seringkali disalahpahami oleh jiwa-jiwa dangkal. Mereka hanya melihat kode dan piksel, gagal menangkap getaran emosional halus yang ditenun Algy ke dalam struktur DOM itu sendiri. Mungkin hanya generasi mendatang, yang dibesarkan dalam realitas virtual berlapis augmented reality, yang akan sepenuhnya menghargai karya monumental ini. Atau mungkin juga tidak. Lalat buah tidak terlalu peduli.

## Munculnya Entitas Magenta yang Misterius

Proyek "Ratapan Digital Budi" berjalan lancar selama sekitar tujuh menit – waktu yang cukup lama dalam skala pengembangan web-dramatis. Algy mulai mengerjakan adegan berikutnya: dialog internal Budi yang penuh penyesalan, yang akan diwakili oleh serangkaian elemen <p> yang muncul dan menghilang dengan efek transition: opacity 0.5s;.

Tiba-tiba, tanpa peringatan, tanpa sebab yang jelas dalam struktur kode yang (menurut Algy) sempurna, layar monitor berkedip liar. Lalu, ia menetap pada warna solid. Warna yang bukan biru kesedihan, bukan abu-abu keputusasaan. Warna itu adalah... magenta. Magenta yang agresif, menusuk mata, seolah layar itu sendiri sedang mengalami krisis identitas paruh baya yang sangat mencolok.

"APA INI?!" raung Algy, melompat dari kursinya yang rodanya sudah lama desersi. "Magenta? Siapa yang mengizinkan magenta masuk ke dalam palet emosional saya? Ini seharusnya tragedi, bukan pesta disko tahun 80-an yang gagal!"

Brenda memeriksa kode. Tidak ada #FF00FF atau magenta di mana pun. CSS-nya bersih, setidaknya sebersih kode yang mencoba mensimulasikan tangisan dengan emoji. "Tidak ada magenta di sini, Pak Algy," lapornya.

"Tidak mungkin!" bantah Algy, wajahnya memerah hampir semagenta layar di depannya. "Ini pasti sabotase! Brenda, apakah kau diam-diam mengubah stylesheet universal browser ini? Apakah kau iri dengan kejeniusan saya?"

"Saya bahkan tidak tahu bagaimana melakukan itu, Pak," jawab Brenda datar, sambil diam-diam memeriksa lowongan pekerjaan sebagai penata bunga di ponselnya.

Algy mondar-mandir di ruang sempit antara CPU dan tumpukan majalah komputer usang. "Atau mungkin... mungkin ini adalah manifestasi artistik dari bug itu sendiri! Ya! Magenta ini melambangkan kemarahan Budi yang terpendam! Kepalsuan dunia materialistis yang memberinya hamster alergi! Ini... ini jenius!" serunya, matanya berbinar sesaat sebelum kembali panik. "Tapi bagaimana cara mengendalikannya? Bagaimana membuat magenta ini bermakna?"

Narator (masih dari sudut pandang lalat buah, yang kini mempertimbangkan untuk pindah ke kabel USB yang tampak lebih stabil) mencatat: Kemampuan Algy untuk menemukan makna artistik dalam kesalahan teknis acak sungguh luar biasa. Itu adalah bakat langka, mirip dengan kemampuan beberapa orang untuk melihat bentuk kelinci di awan atau menemukan pola konspirasi dalam struk belanjaan. Apakah ini kejeniusan atau delusi? Batasnya setipis lapisan debu pada kipas pendingin Pak Hardjono.

Upaya Algy untuk "mengendalikan" magenta terbukti sia-sia. Menambahkan !important pada setiap properti warna lain hanya membuat magenta itu seolah mengejeknya. Mengganti nama kelas CSS menjadi sesuatu yang lebih menenangkan seperti <div class="tolong-jangan-magenta"> juga tidak berpengaruh. Magenta itu tetap ada, berdenyut dengan intensitas yang mengganggu.

## Intervensi Tak Terduga dan Resolusi Monitor Bekas

Di tengah kekacauan magenta, pintu warung internet terbuka dan masuklah Pak Hardjono, pemilik "Kilat Jaya Net". Pak Hardjono adalah pria dengan filosofi hidup sederhana: selama koneksi internet stabil dan tagihan listrik terbayar, dunia baik-baik saja. Ia membawa sebuah obeng besar dan tatapan lelah.

"Lagi masalah sama monitor itu, Mas Algy?" tanyanya tanpa basa-basi, menunjuk ke layar magenta yang menyala terang.

"Ini bukan masalah monitor, Pak Hardjono!" sergah Algy. "Ini adalah krisis artistik! Entitas magenta misterius telah menyusup ke dalam karya saya!"

Pak Hardjono mengabaikan penjelasan Algy dan berjalan menuju meja. "Oh, si magenta. Dia suka muncul kalau lagi kumat. Biasanya saya pukul sedikit di bagian sini," katanya sambil mengetuk sisi monitor dengan gagang obeng.

BLITZ!

Layar berkedip putih, lalu kembali normal sesaat. Emoji air mata kembali bergoyang dengan ritme cegukannya yang menyedihkan. Algy ternganga.

"Lihat? Normal lagi," kata Pak Hardjono puas.

Tapi kepuasan itu berumur pendek. Beberapa detik kemudian, layar berkedip lagi, dan kali ini, seluruh layar dipenuhi garis-garis vertikal berwarna magenta dan cyan, berkedip-kedip seperti iklan kasino yang terlalu bersemangat.

"Wah, makin parah," gumam Pak Hardjono. Ia menghela napas. "Ya sudah, mau gimana lagi. Ini kan monitor bekas dari tempat judi di Puncak yang bangkrut itu. Kata orangnya sih bekas mesin slot 'Buah Keberuntungan'. Mungkin masih ada sisa-sisa programnya."

Keheningan melanda sudut warnet itu, hanya dipecah oleh dengungan CPU dan kedipan liar layar. Brenda menatap Pak Hardjono, lalu ke Algy. Algy menatap layar, lalu ke Pak Hardjono, lalu kembali ke layar.

"Monitor... bekas... mesin... judi?" ulang Algy pelan.

Di sinilah detail kecil yang terabaikan – fakta bahwa Pak Hardjono sering mengeluhkan monitor tua itu di awal-awal Algy menyewa sudut warnet – tiba-tiba menjadi pusat perhatian. Itu bukanlah bug kode. Itu bukanlah sabotase. Itu adalah hantu dari mesin slot masa lalu.

Narator (yang kini telah menetap di dekat stopkontak, merasakan kehangatan samar yang menenangkan) merenung: Sungguh ironis. Obsesi Algy pada teknologi web termutakhir (menurut standarnya) untuk menciptakan drama tinggi, ternyata digagalkan oleh teknologi usang dari industri hiburan yang sama sekali berbeda. Sebuah metafora? Mungkin. Atau mungkin hanya kebetulan konyol. Sulit dibedakan di "Kilat Jaya Net".

Alih-alih marah atau kecewa, wajah Algy justru bersinar dengan pencerahan baru. Matahari terbit di cakrawala ide-idenya yang aneh.

"Pak Hardjono," katanya dengan suara bergetar karena inspirasi. "Anda... Anda jenius!"

Pak Hardjono hanya mengangkat bahu. "Saya cuma bilang itu monitor bekas."

"Tidak, tidak! Anda tidak mengerti!" seru Algy, mengabaikan kedipan magenta-cyan yang kini mulai membentuk pola spiral aneh. "Magenta ini... garis-garis ini... ini bukan gangguan! Ini adalah tema! Film drama saya berikutnya! Bukan tentang Budi dan hamsternya. Tapi tentang perjuangan jiwa modern melawan daya pikat keberuntungan semu, tentang algoritma kasino yang menghantui kehidupan kita sehari-hari! Judulnya... 'Elegi Mesin Slot yang Terlupakan'! Kita akan menggunakan monitor ini sebagai kanvas utamanya!"

Brenda memejamkan mata dan menghela napas panjang. Ia membuka aplikasi pencari kerja di ponselnya lagi. Kali ini, ia mencari posisi sebagai penjaga mercusuar. Setidaknya di sana, satu-satunya kedipan yang harus ia hadapi punya tujuan yang jelas.

Algy, sementara itu, sudah mulai mengetik lagi, kali ini mencoba membuat elemen <header> terlihat seperti tuas mesin slot menggunakan border-radius dan box-shadow. Tragedi magenta mungkin telah berakhir, tetapi komedi absurd Algernon Piffle jelas baru saja dimulai.

---

**Illustration:** "A disheveled man (Algy Piffle) with wild eyes stares intently at a glitching, old CRT monitor displaying aggressive magenta and cyan vertical stripes in a dim, cluttered internet cafe corner. Next to him, a woman (Brenda) sighs with deadpan exasperation, looking at her phone. In the background, an older man (Pak Hardjono) nonchalantly holds a large screwdriver near the monitor. Wires tangle everywhere. Style: whimsical, slightly chaotic, digital art."
