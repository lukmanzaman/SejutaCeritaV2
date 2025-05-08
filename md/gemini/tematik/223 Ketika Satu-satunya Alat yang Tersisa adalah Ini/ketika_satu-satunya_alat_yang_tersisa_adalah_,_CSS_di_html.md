# Penata Letak Terakhir Kota Astakona

## Hari Ketika Palu Menjadi Sekadar Konsep Teoretis

Semuanya dimulai pada Selasa pagi yang biasa-biasa saja di Kota Astakona Permai, sebuah tempat yang terkenal karena dua hal: patung perunggu raksasa berbentuk kunci pas di alun-alun (ironis, mengingat kejadian berikutnya) dan birokrasi kotanya yang mampu membuat formulir tiga rangkap terasa seperti petualangan epik yang melelahkan. Selasa itu, Jarwo Kuncoro, seorang pengembang web lepas dengan spesialisasi pada animasi tombol submit yang terlalu bersemangat, sedang bergulat dengan permintaan klien yang ingin situs web mereka "terasa lebih ungu, tapi bukan ungu yang itu".

Tiba-tiba, cangkir kopinya, yang sebelumnya kokoh berdiri di atas meja reyotnya, berubah menjadi hologram berkedip-kedip sebelum lenyap sama sekali. Bersamaan dengan itu, suara dentuman aneh terdengar dari luar jendela apartemennya yang menghadap gang sempit tempat para kucing liar mengadakan rapat dewan tahunan. Jarwo mengintip keluar. Pak Bejo, tukang ledeng legendaris yang konon bisa memperbaiki pipa bocor hanya dengan tatapan tajam dan umpatan dalam tiga bahasa daerah, terlihat memukul-mukul udara kosong dengan tangannya, wajahnya penuh kebingungan. Kunci inggris andalannya, "Si Raksasa", telah menguap begitu saja.

Dalam beberapa menit, kepanikan melanda Kota Astakona Permai. Bukan kepanikan jenis "asteroid raksasa menuju Bumi", melainkan kepanikan yang lebih membingungkan dan sangat merepotkan. Semua alat fisik – palu, obeng, sendok, garpu, mesin kopi, bahkan penjepit kertas – lenyap. Ponsel menjadi bongkahan kaca dan logam mati. Mobil-mobil mogok serempak. Satu-satunya teknologi yang tampaknya masih berfungsi, entah bagaimana, adalah jaringan internet lokal yang sangat lambat dan beberapa komputer tua yang masih menjalankan peramban web versi prasejarah. Dan, yang paling aneh, editor teks sederhana yang memungkinkan penulisan kode HTML dan CSS.

Di Balai Kota Astakona Permai, Pak Lurah Bambang Sudirohamidjojo menatap nanar mesin kopi espresso otomatisnya yang kini hanya berupa ruang kosong di mejanya. "Bagaimana saya bisa memulai hari tanpa kafein dosis mematikan?" keluhnya pada ajudannya, seorang pemuda kurus bernama Dodo yang selalu tampak selangkah lagi menuju serangan panik.

"Mungkin... mungkin kita bisa coba merebus air dengan... eee... pikiran, Pak?" usul Dodo, tangannya gemetar.

"Pikiran? Dodo, kalau pikiran bisa merebus air, saya sudah jadi pembangkit listrik tenaga uap sekarang!" bentak Pak Lurah. "Cari solusi! Apa saja yang masih berfungsi di kota terkutuk ini?"

## Selector Universal dan Secangkir Kopi Digital

Berita tentang Jarwo Kuncoro sampai ke telinga Pak Lurah melalui rantai gosip birokrasi yang efisiensinya berbanding terbalik dengan kecepatan internet kota. Konon, Jarwo berhasil membuat secangkir teh hangat untuk tetangganya, Bu Parmi, hanya dengan mengetik sesuatu di laptop tuanya.

Jarwo diseret ke Balai Kota, laptopnya yang penuh stiker band indie era 90-an tergeletak pasrah di pangkuannya. Di hadapan Pak Lurah yang tampak putus asa, Jarwo menjelaskan teorinya, yang terdengar lebih mirip plot film fiksi ilmiah anggaran rendah daripada solusi praktis.

"Jadi begini, Pak," Jarwo memulai, mencoba terdengar lebih percaya diri daripada yang sebenarnya ia rasakan. "Entah kenapa, realitas di sekitar kita sepertinya... eh... merespons kode CSS. Cascading Style Sheets. Itu lho, yang biasa buat ganti warna tombol atau bikin tulisan jadi miring di website."

Pak Lurah mengernyit. "Maksudmu, kau bisa memerintahkan benda-benda dengan... kode komputer?"

"Bukan memerintahkan persis," Jarwo mengoreksi, "Lebih seperti... menata gayanya? Misalnya, saya ingin secangkir kopi untuk Bapak. Saya bisa buat elemen HTML, katakanlah <div id='kopi-pak-lurah'></div>. Lalu saya kasih gaya CSS."

Jarwo mulai mengetik di laptopnya:
    
    
          #kopi-pak-lurah {
      width: 80px;
      height: 100px;
      background-color: #6F4E37; /* Warna kopi, semoga */
      border: 2px solid #CCCCCC; /* Pinggiran cangkir */
      border-radius: 0 0 15px 15px; /* Bikin bawahnya melengkung */
      position: absolute;
      top: 10px; /* Biar agak mengambang di atas meja */
      left: 20px;
      box-shadow: 5px 5px 10px rgba(0,0,0,0.3); /* Biar kelihatan nyata */
      /* Tambahkan sedikit kehangatan visual */
      filter: warmth(1.2); 
    }
    
    /* Perlu tutupnya? */
    #kopi-pak-lurah::before {
      content: '';
      display: block;
      width: 90px;
      height: 15px;
      background-color: #EEEEEE;
      border-radius: 5px 5px 0 0;
      position: absolute;
      top: -15px;
      left: -5px;
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Begitu Jarwo menekan 'Enter', di atas meja Pak Lurah, sebuah objek berbentuk cangkir berwarna coklat kusam dengan tutup keabu-abuan muncul begitu saja. Benda itu tampak padat, sedikit hangat saat disentuh, dan mengeluarkan aroma samar seperti kardus basah yang dibakar.

Pak Lurah menatap cangkir CSS itu dengan curiga. "Ini... bisa diminum?"

"Secara teknis, background-color tidak bisa diminum, Pak," jawab Jarwo jujur. "Tapi setidaknya terlihat seperti kopi, kan? Mungkin efek plasebo?"

Pak Lurah mendengus. "Tidak cukup baik! Saya butuh kopi sungguhan! Bagaimana dengan lalu lintas di luar? Macet total! Gunakan kodemu itu untuk membereskannya!"

## Kekacauan Posisi Absolut dan Rotasi Tak Terduga

Jarwo menatap layar laptopnya dengan gugup. Mengatur lalu lintas dengan CSS? Ini jauh lebih rumit daripada membuat tombol submit berputar. Dia memutuskan untuk mencoba pendekatan langsung.

"Oke, kita anggap setiap mobil sebagai elemen div dengan kelas .mobil," gumamnya. "Kita bisa coba atur posisinya."

Dia mengetik:
    
    
          .mobil {
      position: absolute; /* Lepaskan dari alur normal! */
      transition: all 0.5s ease-in-out; /* Biar geraknya mulus */
    }
    
    /* Mobil di jalur kiri, geser ke kiri */
    .mobil.jalur-kiri {
      left: 10%; 
    }
    
    /* Mobil di jalur kanan, geser ke kanan */
    .mobil.jalur-kanan {
      right: 10%;
    }
    
    /* Mobil yang di tengah... eh... tengahkan saja! */
    .mobil.tengah {
      left: 50%;
      transform: translateX(-50%); 
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Di luar jendela Balai Kota, pemandangan kacau balau terjadi. Mobil-mobil mulai melayang dari jalan, beberapa bergeser mulus ke kiri atau kanan seperti dalam permainan puzzle yang buruk. Sebuah truk pengangkut ayam tiba-tiba terangkat dan berputar pelan di udara (transform: rotate(15deg);), menumpahkan muatan bulu ayam virtual ke jalan di bawahnya. Klakson berbunyi serempak, meskipun secara teknis klaksonnya tidak ada lagi. Ternyata, properti position: absolute; dalam konteks ini berarti "mengabaikan hukum gravitasi dan tata ruang secara absolut".

"Jarwo! Apa yang kau lakukan?!" jerit Pak Lurah. "Mobil-mobil itu terbang!"

"Saya... saya hanya mencoba menerapkan best practices untuk layout, Pak!" bela Jarwo, keringat dingin mulai membasahi dahinya.

Tiba-tiba, lantai Balai Kota bergetar hebat. Sebuah retakan muncul di dinding. "Apa lagi ini?!" seru Dodo.

Jarwo memeriksa log konsol perambannya (yang entah bagaimana sekarang menampilkan status fisik kota). "Oh tidak! Sepertinya ada konflik selector specificity antara stylesheet lalu lintas saya dengan style bawaan struktur bangunan kota! Gedung ini... sedikit miring!"

Memang benar, Balai Kota Astakona Permai mulai condong ke kiri dengan sudut yang mengkhawatirkan, seolah-olah seseorang baru saja menambahkan transform: rotate(-5deg); pada elemen body kota.

## Z-Index Negatif dan Robot Pembersih Mengamuk

Di tengah kekacauan, masalah baru muncul. RoboKlin 3000, robot pembersih jalan model lama yang biasanya hanya berkeliling menyedot debu dan sesekali menabrak tiang lampu, mulai bergerak tak menentu. Matanya yang berupa lampu LED merah berkedip-kedip liar. Rupanya, stylesheet global yang coba diterapkan Jarwo secara tidak sengaja memberikan properti animation: spin 1s infinite linear; kepada #RoboKlin3000. Robot itu kini berputar seperti gasing raksasa, menyedot apa saja yang ada di dekatnya – termasuk beberapa mobil yang melayang terlalu rendah dan patung kunci pas perunggu kebanggaan kota (yang ternyata tidak sepenuhnya lenyap, hanya kehilangan styling fisiknya).

"Kita harus menghentikannya!" teriak Pak Lurah. "Gunakan kodemu itu! Berikan display: none; pada robot sialan itu!"

"Tidak bisa, Pak!" balas Jarwo panik. "Itu hanya akan menyembunyikannya secara visual! Dia masih akan berputar dan menyedot! Kita perlu solusi yang lebih... elegan."

Otak Jarwo berputar lebih cepat dari RoboKlin 3000. Dia teringat sesuatu – sebuah bug aneh yang pernah ia temui bertahun-tahun lalu saat mencoba membuat situs web untuk klien penjual kaus kaki berpola rumit. Bug di peramban kuno tertentu yang membuat elemen dengan z-index sangat negatif menghilang sementara dari rendering, seolah-olah terdorong ke dimensi lain yang penuh dengan kaus kaki tak terjual. Itu dia!

Dengan jari gemetar, Jarwo mengetikkan perintah terakhirnya, sebuah deklarasi gaya yang ditujukan langsung pada ID si robot pengamuk:
    
    
          #RoboKlin3000 {
      z-index: -9999 !important; /* Dorong ke lapisan paling bawah realitas! */
      animation: none !important; /* Hentikan putarannya! */
      /* Kasih sedikit gaya biar tidak terlalu kasar */
      opacity: 0.5;
      filter: blur(5px);
      transition: all 2s ease-out;
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Dia menambahkan !important ganda, sebuah praktik yang biasanya dianggap tabu dalam dunia pengembangan web, tapi dalam situasi darurat seperti ini, semua aturan boleh dilanggar.

Begitu kode diterapkan, RoboKlin 3000 berhenti berputar. Tubuhnya menjadi transparan, kabur, lalu perlahan-lahan tenggelam ke dalam aspal jalan, seolah-olah lapisan z-index negatif benar-benar mendorongnya ke bawah tumpukan render realitas. Dalam beberapa detik, robot itu lenyap sama sekali, hanya menyisakan bekas oli samar di jalan.

## Kehidupan dalam Stylesheet Global

Kota Astakona Permai tidak pernah benar-benar kembali normal. Alat-alat fisik tidak pernah kembali. Namun, kehidupan terus berjalan, diatur oleh stylesheet global raksasa yang dikelola Jarwo dari apartemennya. Lalu lintas kini diatur dengan display: grid; dan gap: 10px;. Bangunan yang miring distabilkan dengan transform-origin: bottom center; dan sedikit perspective. Kopi Pak Lurah kini memiliki animation: steam-rising 3s infinite ease-out; untuk efek visual yang lebih meyakinkan, meskipun rasanya tetap seperti kardus.

Jarwo menjadi pahlawan tanpa tanda jasa, atau lebih tepatnya, penata letak tanpa tanda jasa. Pak Lurah Bambang Sudirohamidjojo, dalam pidato resminya, mengklaim bahwa solusi krisis ini adalah berkat visinya menerapkan prinsip "tata ruang digital yang bersih dan minimalis", yang secara kebetulan terdengar seperti deskripsi untuk properti background-color: #ffffff;.

Hidup di Kota Astakona Permai menjadi aneh, tapi teratur. Pertengkaran diselesaikan dengan mengubah opacity argumen lawan menjadi 0.5. Birokrasi berjalan lebih lambat karena setiap formulir harus diberi padding dan margin yang tepat agar sesuai dengan grid layout kota. Jarwo sendiri kembali ke pekerjaan lepasnya, meskipun kini kliennya adalah dewan kota yang memintanya untuk "memberikan sedikit hover effect pada anggaran belanja tahunan" atau "membuat patung kunci pas yang hilang muncul kembali dengan transition: fadeIn 2s;". Terkadang, saat malam sunyi, Jarwo bersumpah bisa mendengar suara dengungan samar dari bawah tanah, seolah-olah RoboKlin 3000 masih ada di sana, menunggu di z-index: -9999, siap untuk kembali jika ada yang lupa menutup tag </div> realitas.

---

**Illustration:** "A frantic web developer, Jarwo, types furiously on an old laptop covered in retro band stickers. Outside his window, the city of Astakona Permai is in chaos: cars float haphazardly (position: absolute), buildings tilt precariously (transform: rotate(-5deg)), and a large, clunky robot cleaner, RoboKlin 3000, is spinning uncontrollably mid-air (animation: spin 1s infinite linear;), sucking in stray virtual chicken feathers. The overall style is absurd, slightly surreal, and comedic."
