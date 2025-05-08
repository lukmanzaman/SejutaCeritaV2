# Ketika Div Melayang dan Margin Mengacau

Guntur "Gonzo" Prahara bukanlah tipe orang yang mudah terkesan oleh sensasi internet terbaru. Ia telah melihat semuanya: tantangan makan kayu manis, tarian aneh yang melibatkan mengibas-ngibaskan anggota badan seolah kesetrum listrik tegangan rendah, hingga upaya kolektif untuk membuat foto telur mendapatkan lebih banyak 'suka' daripada selebriti kelas teri. Baginya, semua itu hanyalah gangguan digital, kebisingan latar dalam simfoni sunyi apartemennya yang berbau samar mi instan dan keputusasaan ringan. Namun, pada suatu Selasa pagi yang warnanya kelabu seperti layar monitor yang belum dibersihkan selama enam bulan, Guntur menemukan sesuatu yang berbeda di kedalaman forum daring bernama KodeKeramat.null.

Forum itu sendiri sudah merupakan anomali. Desainnya tampak seperti dibuat oleh seseorang yang belajar HTML pada tahun 1998 dan memutuskan bahwa tag <blink> adalah puncak pencapaian estetika web. Latar belakangnya adalah pola bintang berulang yang menyakitkan mata, dan kursornya berubah menjadi ikon disket 3.5 inci setiap kali melewati tautan. Di tengah kekacauan visual itu, sebuah utas berjudul "TANTANGAN PENATAAN ULANG SEMESTA (VERSI BETA)" menarik perhatian Guntur.

Penulis utas itu, yang hanya dikenal sebagai "Sang Arsitek Tag," mengklaim telah menemukan cara untuk menerapkan prinsip-prinsip Cascading Style Sheets (CSS) dan HyperText Markup Language (HTML) ke... yah, ke segala sesuatu. Bukan hanya halaman web, tapi objek fisik. Udara. Mungkin juga perasaan bersalah eksistensial ringan yang sering menghantui Guntur setelah makan malam.

"Ini omong kosong paling absolut yang pernah kubaca," gumam Guntur, sambil menyeruput kopinya yang sudah dingin. "Menerapkan margin: auto; pada kucing? Memberi border-radius: 50%; pada bulan? Orang ini jelas sudah terlalu banyak menghirup asap solder."

Namun, ada sesuatu dalam nada Sang Arsitek Tag yang membuatnya penasaran. Ada semacam keyakinan tenang, seperti seorang insinyur perangkat lunak senior yang menjelaskan mengapa menggunakan tab alih-alih spasi adalah kejahatan terhadap kemanusiaan terorganisir. Tantangannya sederhana, namun absurd: pilih objek fisik di sekitarmu, tulis kode HTML untuk 'merepresentasikannya' dan CSS untuk 'menatanya', lalu jalankan melalui... nah, di sinilah bagian yang kabur. Sang Arsitek Tag hanya menyediakan tautan unduhan ke sebuah program kecil bernama RealitasRenderer.exe dan instruksi samar untuk "mengarahkan output ke entitas terdekat yang memiliki kemampuan resonansi kuantum laten."

"Resonansi kuantum laten?" Guntur tertawa getir. "Kedengarannya seperti sesuatu yang akan dikatakan oleh router Wi-Fi tuaku jika ia bisa bicara." Ia melirik ke sudut ruangan, ke arah perangkat berwarna krem pudar yang telah menemaninya sejak era internet dial-up hampir berakhir. Router itu hadiah dari pamannya yang bekerja di departemen TI sebuah perusahaan yang bangkrut secara spektakuler. Pamannya mengklaim router itu adalah prototipe rahasia yang bisa "menyeduh kopi dan menghitung pajak secara bersamaan," meskipun sejauh ini Guntur hanya berhasil membuatnya terhubung ke internet dengan kecepatan yang mengingatkan pada siput yang sedang mabuk.

Iseng, Guntur mengunduh RealitasRenderer.exe. Program itu anehnya kecil, hanya beberapa kilobyte. Tidak ada antarmuka mewah, hanya jendela terminal hitam berkedip. Ia memutuskan untuk mencobanya pada objek paling tidak penting di mejanya: sebuah pot kaktus kecil yang tampak sekarat secara perlahan dan menyedihkan.

## Eksperimen Pertama dengan Flora Berduri

Guntur membuka editor teks favoritnya. Ia mulai mengetik, merasa konyol sekaligus sedikit bersemangat, seperti anak kecil yang mencoba mantra sihir dari buku komik.
    
    
          <!DOCTYPE html>
    <html>
    <head>
      <title>Pot Kaktusku yang Malang</title>
      <link rel="stylesheet" href="kaktus_gaya.css">
    </head>
    <body>
      <div class="pot-kaktus" id="si-duri">
        <span class="tanah">Tanah Gembur (Secara Teori)</span>
        <span class="tanaman-kaktus">
          Duri-duri Tajam Kebahagiaan
        </span>
      </div>
    </body>
    </html>
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Html

IGNORE_WHEN_COPYING_END

Kemudian, ia membuat file kaktus_gaya.css:
    
    
          .pot-kaktus {
      width: 100px;
      height: 120px;
      background-color: terracotta; /* Warna standar pot */
      border: 2px solid #8B4513; /* Coklat tua, biar solid */
      padding: 10px;
      position: relative; /* Biar bisa diutak-atik posisinya nanti */
    }
    
    .tanah {
      display: block;
      background-color: #A0522D; /* Sienna, warna tanah */
      height: 30px;
      margin-bottom: 5px;
      text-align: center;
      color: white; /* Biar tulisannya kelihatan, entah kenapa */
      font-size: 8px; /* Kecil saja, tidak penting */
    }
    
    .tanaman-kaktus {
      display: block;
      background-color: #228B22; /* Hijau hutan, warna kaktus sehat (harapan) */
      height: 60px;
      width: 40px;
      margin: 0 auto; /* Tengahkan kaktusnya */
      border-radius: 10px 10px 0 0; /* Agak melengkung di atas */
      text-align: center;
      padding-top: 15px;
      color: #F5F5DC; /* Beige, warna duri? */
      font-size: 9px;
      font-family: 'Comic Sans MS', cursive, sans-serif; /* Pilihan font yang sangat buruk, sengaja */
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

"Oke, representasi dasar sudah," gumam Guntur. Sekarang bagian yang aneh. Ia membuka RealitasRenderer.exe. Kursor hitam berkedip menantang. Ia mengetikkan perintah sesuai instruksi samar Sang Arsitek Tag, mengarahkan output ke alamat MAC router Wi-Fi tuanya.
    
    
          ./RealitasRenderer.exe --input index.html --style kaktus_gaya.css --target AA:BB:CC:11:22:33 --quantum-resonance=enabled
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Bash

IGNORE_WHEN_COPYING_END

Ia menekan Enter.

Untuk sesaat, tidak terjadi apa-apa. Router Wi-Fi itu hanya berdengung pelan seperti biasanya, lampu-lampu LED-nya berkedip dalam pola yang tampaknya acak namun mungkin menyimpan rahasia alam semesta, atau mungkin juga tidak. Guntur mendesah. "Sudah kuduga. Buang-buang waktu."

Saat itulah pot kaktus di mejanya bergetar.

Getarannya halus pada awalnya, seperti ponsel dalam mode senyap di atas meja kayu. Lalu semakin kuat. Tanah di dalam pot tampak bergolak. Guntur menahan napas.

"Tidak mungkin," bisiknya.

Ia kembali ke editor teksnya, adrenalin mulai memompa. Dengan tangan sedikit gemetar, ia menambahkan beberapa properti CSS lagi.
    
    
          /* Tambahan di kaktus_gaya.css */
    .pot-kaktus {
      /* ... Properti sebelumnya ... */
      transition: all 0.5s ease-in-out; /* Animasi halus */
      box-shadow: 5px 5px 15px rgba(0,0,0,0.3); /* Beri bayangan dramatis */
    }
    
    .pot-kaktus:hover { /* Efek saat 'di-hover', entah bagaimana caranya */
      transform: translateY(-20px) rotate(5deg); /* Angkat sedikit dan miringkan */
      background-color: lightblue; /* Ubah warna jadi biru muda saat 'di-hover' */
    }
    
    .tanaman-kaktus {
      /* ... Properti sebelumnya ... */
      animation: berdenyut 2s infinite alternate; /* Buat kaktusnya berdenyut */
    }
    
    @keyframes berdenyut {
      from { transform: scale(1); }
      to { transform: scale(1.1); }
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Ia menyimpan file itu dan menjalankan ulang perintah di RealitasRenderer.exe. Kali ini, efeknya instan dan dramatis. Pot kaktus itu terangkat sekitar dua sentimeter dari meja, melayang di udara dengan kemiringan lima derajat yang congkak. Warnanya berubah menjadi biru muda cerah, dan bayangan gelap muncul di permukaan meja di bawahnya. Tanaman kaktus di dalamnya mulai membesar dan mengecil secara ritmis, seolah-olah bernapas.

Guntur melompat mundur dari kursinya, menabrak rak buku reyot yang memuntahkan beberapa novel fiksi ilmiah usang ke lantai. "Ini... ini nyata?"

Router Wi-Fi di sudut ruangan tiba-tiba mengeluarkan suara bloop lembut, suara yang biasanya diasosiasikan dengan notifikasi pesan instan dari tahun 2005. Di layar terminal Guntur, sebuah pesan baru muncul, seolah diketik oleh hantu di dalam mesin:
    
    
          OUTPUT RENDERED KE ENTITAS FISIK. STATUS: STABIL.
    SANG ARSITEK TAG MENGAPRESIASI PARTISIPASI ANDA.
    SARAN: COBA `display: flex;` PADA SEKUMPULAN MERPATI. HASILNYA SERINGKALI MENGEJUTKAN.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Guntur menatap pesan itu, lalu ke pot kaktus yang melayang dan berdenyut. Lalu kembali ke pesan. "Flexbox... pada merpati?" Otaknya mencoba memproses implikasinya, dan gagal total.

## Intervensi Tetangga dan Eskalasi yang Tak Terhindarkan

Ketukan di pintu apartemennya mengejutkan Guntur dari keterpakuannya. Ia buru-buru mencoba menyembunyikan pot kaktus melayang itu di bawah tumpukan kertas tagihan, sebuah tindakan yang sia-sia dan absurd.

"Guntur? Kamu di dalam? Boleh pinjam garam sedikit? Punya saya habis, dan saya sedang membuat rendang eksperimental dengan bahan dasar ubi jalar," suara ceria namun sedikit melengking milik Wati "Wobble" Sutisna, tetangga sebelahnya, terdengar dari balik pintu.

Wati adalah pensiunan guru senam ritmik yang energinya tampaknya berbanding terbalik dengan usianya. Ia sering muncul di pintu Guntur untuk meminjam hal-hal sepele atau sekadar berbagi teori konspirasi terbarunya (yang terbaru melibatkan dugaan bahwa semua kucing di kompleks apartemen mereka sebenarnya adalah drone pengintai yang dikendalikan oleh perusahaan produsen makanan kucing).

Guntur membuka pintu dengan ragu-ragu. "Oh, halo, Bu Wati. Garam, ya? Sebentar..."

Mata Wati langsung tertuju pada pot kaktus biru muda yang melayang dan berdenyut di atas meja Guntur. Alisnya terangkat. "Wah, Guntur, dekorasi barumu unik sekali. Semacam instalasi seni kinetik, ya? Agak mengingatkan saya pada gerakan pita dalam rutinitas 'Angin Musim Gugur' saya dulu. Tapi pitanya tidak berdenyut, tentu saja. Hanya meliuk indah."

Guntur tergagap. "Eh, iya. Itu... proyek sampingan. Eksperimental."

Wati mendekat, mengamati kaktus itu dengan saksama. "Biru muda, ya? Pilihan warna yang menarik. Tapi kalau menurut saya, mungkin akan lebih dramatis kalau ada sedikit kontras. Mungkin... ungu neon?" Ia mengedipkan mata. "Seperti pita senam keberuntungan saya. Saya selalu merasa warna ungu neon itu punya semacam... getaran kosmik."

Tanpa diminta, Wati mengeluarkan sesuatu dari tas jinjingnya yang bermotif bunga matahari. Itu adalah sebuah pita senam panjang berwarna ungu neon yang menyilaukan. Pita itu tampak usang di beberapa bagian, tapi warnanya masih sangat mencolok. "Ini dia! Legendaris! Pita ini sudah membawa saya menjuarai Kejuaraan Senam Ritmik Tingkat Kecamatan Cijerah tahun 1987." Ia mengibaskan pita itu sedikit, menciptakan pusaran warna ungu di udara apartemen Guntur yang suram.

Guntur hanya bisa melongo. Otaknya yang sudah kacau mencoba menghubungkan CSS, kaktus melayang, router Wi-Fi misterius, dan kini pita senam ungu neon legendaris. Koneksi itu tidak terbentuk.

"Ungu neon..." gumam Guntur tanpa sadar. Sebuah ide gila mulai terbentuk. Bagaimana jika... bagaimana jika warna pita ini bisa direplikasi dengan kode? background: linear-gradient(to right, #DA70D6, #FF00FF, #9400D3);? Atau mungkin properti filter: hue-rotate(180deg) saturate(200%) brightness(150%); pada warna dasar ungu?

Wati, salah mengartikan tatapan kosong Guntur sebagai ketertarikan pada senam ritmik, mulai berceramah tentang pentingnya peregangan sebelum melakukan gerakan split. Guntur mengangguk-angguk saja, pikirannya sudah melayang ke kemungkinan-kemungkinan CSS yang lebih liar.

Setelah Wati akhirnya mendapatkan garamnya dan pergi (sambil meninggalkan pita ungu neonnya "untuk inspirasi," katanya), Guntur kembali ke komputernya dengan semangat baru yang berbahaya. Jika ia bisa membuat pot kaktus melayang, apa lagi yang bisa ia 'tata ulang'?

Ia mencoba pada lampu jalan di luar jendela apartemennya. Dengan beberapa baris kode yang melibatkan position: fixed; top: -50px; left: 200px; transform: rotate(90deg);, lampu jalan itu tiba-tiba miring ke samping dan mulai bersinar langsung ke jendela kamar tidur Pak RT, yang terkenal suka tidur siang.

Kemudian ia mencoba pada seekor kucing liar berwarna oranye yang sering berkeliaran di halaman. Perintah display: grid; grid-template-columns: repeat(3, 1fr); gap: 5px; menghasilkan kucing yang tampak... terfragmentasi secara visual. Kucing itu mengeong bingung, terlihat seperti puzzle jigsaw yang belum selesai dirakit, sebelum akhirnya berkedip dan kembali normal, lalu lari terbirit-birit seolah baru saja melihat hantu algoritma.

"Oke, mungkin grid agak berlebihan untuk makhluk hidup," catat Guntur dalam hati.

Pesan dari Sang Arsitek Tag muncul lagi di terminalnya:
    
    
          HASIL YANG MENARIK. KONSISTENSI ADALAH KUNCI.
    PERTIMBANGKAN EFEK `z-index` PADA STRUKTUR SOSIAL YANG HIERARKIS.
    TANTANGAN BERIKUTNYA: TERAPKAN `overflow: hidden;` PADA KEMACETAN LALU LINTAS JAM PULANG KANTOR.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Guntur merasa sedikit mual. overflow: hidden pada kemacetan? Apa artinya itu? Mobil-mobil akan menghilang begitu saja saat mencapai batas 'elemen' kemacetan? Ini mulai terasa tidak terkendali.

## Kekacauan Transportasi Publik dan Pita yang Beresonansi

Guntur memutuskan untuk mencoba sesuatu yang (menurutnya) lebih terstruktur: jadwal bus kota. Ia menemukan situs web perusahaan transportasi publik lokal, yang desainnya tidak jauh lebih baik dari KodeKeramat.null. Ia menyalin struktur HTML jadwal bus rute 5A, yang kebetulan melintas di depan apartemennya.

Ia membuat tag HTML fiktif <jadwal-bus> dan <rute-waktu>. Lalu, dengan keberanian seorang koboi kode yang mabuk kafein, ia menulis CSS berikut:
    
    
          jadwal-bus[rute="5A"] {
      --warna-kacau: linear-gradient(45deg, red, orange, yellow, green, blue, indigo, violet);
      border: 5px dashed hotpink;
      padding: 20px;
      font-family: "Wingdings", fantasy; /* Pilihan font yang sengaja dibuat kacau */
    }
    
    rute-waktu {
      display: block;
      margin-bottom: 10px;
      animation: lompat-jadwal 3s infinite ease-in-out;
      background-image: var(--warna-kacau);
      color: white;
      text-shadow: 1px 1px black;
    }
    
    @keyframes lompat-jadwal {
      0% { transform: translateX(0) rotate(0deg); opacity: 1; }
      25% { transform: translateX(50px) rotate(15deg); opacity: 0.5; }
      50% { transform: translateX(-50px) rotate(-15deg); opacity: 1; }
      75% { transform: translateX(30px) rotate(10deg); opacity: 0.7; }
      100% { transform: translateX(0) rotate(0deg); opacity: 1; }
    }
    
    /* Dan yang paling berbahaya: */
    bus[nomor-lambung^="5A"] {
      position: absolute; /* Lepaskan dari aliran dokumen normal... atau aliran lalu lintas normal? */
      animation: reroute-acak 10s linear infinite alternate;
    }
    
    @keyframes reroute-acak {
      from { left: 0; top: 0; }
      to { left: calc(100vw - 100px); top: calc(100vh - 50px); } /* Pindah ke posisi acak di layar... atau kota? */
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Ia menjalankan perintah RealitasRenderer.exe, menargetkan... yah, ia tidak yakin menargetkan apa. Mungkin jaringan server perusahaan bus? Atau bus-bus itu sendiri?

Hasilnya adalah kekacauan instan.

Di luar jendelanya, bus rute 5A yang seharusnya melaju lurus, tiba-tiba berbelok tajam ke kiri, menabrak tempat sampah dengan bunyi dentuman meriah, lalu melaju mundur sebentar sebelum berputar-putar di tempat seperti gasing raksasa. Laporan mulai bermunculan di berita lokal: bus-bus di seluruh kota berperilaku aneh. Ada yang mencoba memanjat pohon, ada yang terjebak dalam putaran tak berujung di bundaran lalu lintas, dan satu bus dilaporkan terlihat "melayang rendah" di atas sungai.

Departemen Perhubungan panik. Para ahli teori konspirasi berspekulasi tentang serangan alien atau eksperimen pemerintah yang salah. Di KodeKeramat.null, Sang Arsitek Tag hanya memposting emoji tersenyum misterius.

Guntur merasa ngeri sekaligus sedikit bangga. Ia telah mengacaukan sistem transportasi sebuah kota hanya dengan beberapa baris CSS. Ini adalah kekuatan yang menakutkan.

Saat ia sedang merenungkan implikasi moral dari tindakannya (atau ketiadaannya), Wati Sutisna mengetuk pintu lagi. Kali ini wajahnya tampak khawatir.

"Guntur, maaf mengganggu lagi," katanya, suaranya sedikit bergetar. "Tapi ada yang aneh dengan pita senam saya."

Guntur mempersiapkan diri untuk mendengar teori konspirasi baru. "Aneh bagaimana, Bu Wati?"

"Itu... bergerak sendiri," bisik Wati. "Sejak saya tinggalkan di sini tadi, pita ungu neon itu terus melayang-layang kecil di udara. Kadang berputar pelan, kadang bergetar. Seperti... seperti sedang menangkap sinyal."

Guntur tertegun. Ia melihat ke arah pita ungu neon yang tergeletak di atas tumpukan majalah lama. Benar saja, ujung pita itu sedikit terangkat dari permukaan, bergetar halus seolah ditiup angin yang tak terlihat. Warnanya tampak lebih intens dari sebelumnya, hampir menyakitkan mata.

"Menangkap sinyal?" ulang Guntur. Ia teringat instruksi samar Sang Arsitek Tag tentang "resonansi kuantum laten." Ia melihat ke arah router Wi-Fi tuanya, lalu ke pita ungu neon itu. Sebuah koneksi yang mengerikan mulai terbentuk di benaknya.

Router itu. Router prototipe misterius dari pamannya. Apakah router itu yang memiliki "resonansi kuantum laten"? Dan apakah pita senam ungu neon Wati, dengan "getaran kosmik"-nya, secara tidak sengaja bertindak sebagai... antena? Antena untuk menerjemahkan kode CSS/HTML menjadi manipulasi realitas fisik?

Pikiran itu begitu absurd, begitu tidak masuk akal, namun dalam konteks beberapa jam terakhir, itu adalah satu-satunya penjelasan yang paling mendekati logis.

Tepat pada saat itu, terminal Guntur berkedip lagi. Pesan baru dari Sang Arsitek Tag:
    
    
          PERFORMA MEMUASKAN. ANDA SIAP UNTUK TANTANGAN FINAL.
    TEMA: TATA ULANG ORBIT BULAN.
    GUNAKAN CSS GRID UNTUK PRESISI. HTML SEMANTIK DIHARGAI.
    DEADLINE: SAAT BULAN PURNAMA BERIKUTNYA MENCAPAI ZENITH.
    KEGAGALAN DAPAT MENYEBABKAN KETIDAKSTABILAN PASANG SURUT DAN GANGGUAN JADWAL ASTROLOGI GLOBAL. SEMOGA BERHASIL.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Guntur membaca pesan itu dua kali. Menata ulang orbit bulan. Dengan CSS Grid. Wajahnya pucat pasi. Ini bukan lagi lelucon atau eksperimen iseng. Ini adalah kegilaan skala kosmik.

"Bu Wati," kata Guntur dengan suara serak. "Saya rasa... saya rasa kita punya masalah besar. Dan entah bagaimana, pita senam ungu neon Anda mungkin satu-satunya harapan kita."

Wati menatapnya, lalu ke pitanya yang masih bergetar halus. "Oh, begitu?" Ia tersenyum tipis. "Saya selalu tahu pita ini istimewa."

## Reset Darurat dan Resolusi Sementara

Komputer Guntur mulai bertingkah aneh. Editor teksnya membuka dan menutup sendiri. File-file CSS acak muncul di desktopnya, berisi properti seperti lunar-trajectory: wobble(幅度大); dan gravity-well-alignment: center center;. Router Wi-Fi di sudut ruangan mulai mengeluarkan suara dengungan yang lebih keras, dan lampu-lampunya berkedip dalam pola yang sinkron dengan denyutan pita ungu neon Wati.

"Dia mengambil alih!" seru Guntur panik. "Sang Arsitek Tag, dia mencoba menjalankan kode bulan itu melalui router saya!"

"Kita harus menghentikannya!" kata Wati dengan tekad seorang juara senam kecamatan. "Bagaimana caranya?"

Guntur berpikir cepat. Jika pita itu adalah antena, dan router itu adalah pemancar/penerima, mungkin ia bisa mengirimkan sinyal 'reset' universal? Perintah CSS yang paling mendasar, paling kuat untuk membatalkan segalanya?

"* { all: revert !important; }" gumam Guntur. Perintah untuk mengembalikan semua properti ke nilai bawaan browser... atau dalam kasus ini, nilai bawaan realitas?

"Bu Wati, saya butuh bantuan Anda," kata Guntur. "Pegang pita itu. Arahkan ujungnya tepat ke router. Saya akan coba mengetik kode pembatalan. Mungkin... mungkin pita ini bisa memfokuskan sinyalnya."

Wati mengangguk mantap. Ia mengambil pita ungu neon itu dengan kedua tangannya, merasakan getaran aneh mengalir melaluinya. Dengan gerakan yang mengingatkan pada rutinitas senamnya dulu, ia mengarahkan ujung pita yang bersinar itu lurus ke arah router Wi-Fi yang berdengung keras.

Guntur kembali ke komputernya, jari-jarinya terbang di atas keyboard, berpacu dengan kode aneh yang terus bermunculan di layarnya. Ia membuka RealitasRenderer.exe sekali lagi.
    
    
          ./RealitasRenderer.exe --inline-style "* { all: revert !important; }" --target AA:BB:CC:11:22:33 --force-override=true --antenna-boost=neon_purple_ribbon
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Bash

IGNORE_WHEN_COPYING_END

Ia menambahkan parameter \--antenna-boost secara impulsif, berharap itu akan berhasil. Ia menekan Enter.

Untuk sesaat, terjadi keheningan total. Dengungan router berhenti. Kedipan lampu melambat menjadi pola normal. Pita di tangan Wati berhenti bergetar, cahayanya meredup kembali menjadi ungu neon biasa.

Di luar jendela, bus rute 5A yang tadi berputar-putar, kini berhenti dengan normal di halte. Lampu jalan Pak RT kembali tegak lurus. Pot kaktus di meja Guntur jatuh kembali ke permukaan dengan bunyi gedebuk pelan, warnanya kembali menjadi terakota kusam. Bahkan kucing oranye yang tadi tampak terfragmentasi, kini terlihat berjalan santai melintasi halaman, utuh dan tidak peduli.

Di layar terminal Guntur, sebuah pesan terakhir muncul sebelum program itu menutup sendiri:
    
    
          PERINTAH RESET DITERIMA. SEMUA ANOMALI CSS LOKAL DIKEMBALIKAN.
    SANG ARSITEK TAG TELAH LOG OUT.
    SESI DITUTUP. SELAMAT TINGGAL (UNTUK SAAT INI).
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Forum KodeKeramat.null tiba-tiba menampilkan pesan "404 Not Found." Sang Arsitek Tag menghilang dari internet seolah tak pernah ada.

Guntur bersandar di kursinya, lemas karena lega dan kebingungan. Wati menurunkan pitanya perlahan.

"Sudah selesai?" tanya Wati.

"Saya... saya rasa begitu," jawab Guntur. "Untuk saat ini." Ia menatap router Wi-Fi tua itu dengan curiga baru. Lalu ia melihat ke arah pita ungu neon di tangan Wati.

"Terima kasih, Bu Wati," kata Guntur tulus. "Dan terima kasih... pitanya."

Wati tersenyum. "Sama-sama, Guntur. Selalu senang membantu. Omong-omong, rendang ubi jalar saya sepertinya berhasil. Mau coba?"

Guntur memutuskan bahwa setelah hari yang dialaminya, rendang ubi jalar mungkin adalah hal paling normal yang bisa terjadi. Ia juga memutuskan untuk mengambil cuti panjang dari segala sesuatu yang berhubungan dengan kode. Mungkin ia akan mencoba hobi baru. Merajut, mungkin. Atau berkebun. Sesuatu yang analog dan tidak memiliki potensi untuk secara tidak sengaja menata ulang orbit bulan.

Pita senam ungu neon itu disimpan kembali oleh Wati Sutisna di dalam kotak kenang-kenangannya. Namun, sesekali, terutama saat ada pembaruan besar pada sistem operasi global atau ketika tetangga sebelah menyalakan microwave model lama, pita itu masih tampak bersinar sedikit lebih terang dari seharusnya, seolah menyimpan rahasia tentang sifat fleksibel dari realitas dan bahaya laten dari CSS yang ditulis dengan buruk. Guntur, ketika menceritakan kembali kisah ini (yang sering ia lakukan setelah beberapa gelas limun fermentasi), cenderung menggambarkannya sebagai serangkaian kebetulan aneh dan mungkin bug perangkat lunak yang sangat, sangat aneh pada routernya. Namun, jauh di lubuk hatinya, ia tidak pernah bisa sepenuhnya yakin.

---

**Illustration:** "An eccentric middle-aged woman (Wati Sutisna) in workout clothes dramatically points a glowing neon purple rhythmic gymnastics ribbon towards an old, beige, buzzing Wi-Fi router in a messy apartment. In the foreground, a panicked young man (Guntur Prahara) types frantically on a computer displaying bizarre CSS code. Next to the computer, a terracotta potted cactus hovers slightly off the table, glowing faint blue. The scene has a chaotic, humorous, and slightly surreal atmosphere."
