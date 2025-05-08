# Manifesto Memasak Dengan Sintaksis

## Teori Besar Penyatuan Kode dan Kuliner

Di sudut sebuah apartemen yang pencahayaannya lebih mirip gua filsuf daripada tempat tinggal manusia modern, Barnaby Finch sedang merevolusi dunia. Atau setidaknya, dia sedang mencoba merevolusi sarapannya, yang sejujurnya, merupakan ambisi yang lebih dapat dicapai bagi sebagian besar spesies di galaksi ini. Barnaby bukan koki biasa. Dia, dalam terminologinya sendiri yang sangat presisi, adalah seorang "Arsitek Gastronomi Berbasis Tampilan"—sebuah jabatan yang terdengar mengesankan sampai kau menyadari itu pada dasarnya berarti dia mencoba menggoreng telur menggunakan bahasa pemrograman yang dirancang untuk membuat teks di internet terlihat sedikit lebih cantik.

Inti dari filosofi Barnaby, yang sering ia jelaskan dengan antusiasme berapi-api kepada teman serumahnya, Brenda (yang biasanya hanya ingin tahu di mana sereal jagungnya), adalah bahwa Cascading Style Sheets (CSS), tulang punggung estetika web, sebenarnya memiliki potensi tersembunyi untuk memanipulasi materi fisik. "Kau lihat, Brenda," katanya suatu pagi, sambil menunjuk layar laptopnya yang menampilkan baris-baris kode berwarna-warni di sebelah sebutir telur mentah yang diletakkan dengan hati-hati di atas tatakan gelas, "Semua ini tentang selector dan properties. Jika kau bisa menargetkan elemen <div> dan memberinya background-color: red;, mengapa kau tidak bisa menargetkan protein dalam albumin telur ini dan memberinya thermal-state: cooked;?"

Brenda, yang sedang berjuang membuka karton susu yang tampaknya dirancang oleh insinyur yang sama yang merancang teka-teki kubus Rubik, hanya mendengus. "Barnaby, itu telur. Itu CSS. Yang satu untuk dimakan, yang satu untuk membuat tombol di website jadi bulat. Tolong bedakan."

"Ah, tapi di situlah kau salah!" seru Barnaby, matanya berbinar seperti LED yang baru dinyalakan. "Energi! Semuanya tentang energi! Render piksel di layar ini menghasilkan panas mikro. Jika kita bisa mengarahkan energi itu dengan presisi kuantum melalui selector yang tepat—katakanlah, .egg-white[data-protein-chain='ovalbumin']—kita bisa memulai proses denaturasi! Ini fisika dasar, Brenda, hanya saja dibungkus dengan sintaksis yang elegan!"

Brenda akhirnya berhasil membuka karton susu, hanya untuk menemukan isinya sudah sedikit mengental. "Fisika dasar juga mengatakan telur butuh panas nyata, bukan properti box-shadow," gumamnya.

## Eksperimen di Medan Perang Dapur Digital

Pagi itu, Barnaby memutuskan untuk membuktikan teorinya. Proyek ambisiusnya: Telur Mata Sapi Sempurna Menggunakan HTML Semantik dan CSS Dinamis.

Langkah pertama, tentu saja, adalah HTML. Di layar laptopnya, ia mengetik:
    
    
          <div class="frying-pan" style="--ambient-temp: 22degC;">
      <div class="egg" id="sunnySideUpAttempt1">
        <div class="egg-yolk" data-viscosity="runny"></div>
        <div class="egg-white" data-protein-chain="ovalbumin" data-state="raw"></div>
      </div>
    </div>
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Html

IGNORE_WHEN_COPYING_END

"Struktur semantik adalah kunci," gumam Barnaby pada dirinya sendiri, meskipun tidak ada orang lain di ruangan itu selain Brenda yang sekarang sedang menatap nanar ke arah roti tawar seolah-olah sedang mempertimbangkan potensi aerodinamisnya jika dilempar. "Kau harus memberi tahu browser—maksudku, alam semesta—apa yang sedang kau coba masak."

Kemudian datanglah bagian yang paling menarik: CSS.
    
    
          .frying-pan {
      display: block; /* Tentu saja, wajan harus terlihat */
      width: 200px; /* Ukuran wajan virtual, tidak terlalu penting */
      height: 200px;
      border: 2px solid #ccc;
      background-color: #eee;
      /* Properti krusial untuk konduktivitas termal virtual */
      thermal-conductivity-index: 0.8; /* Ini properti custom, sangat eksperimental */
    }
    
    .egg {
      position: relative;
      top: 50px;
      left: 50px;
      width: 100px;
      height: 100px;
    }
    
    .egg-yolk {
      width: 40px;
      height: 40px;
      background-color: yellow; /* Warna awal */
      border-radius: 50%; /* Harus bulat, jelas */
      position: absolute;
      top: 30px;
      left: 30px;
      transition: background-color 5s ease-in-out; /* Transisi warna saat 'matang' */
    }
    
    .egg-white {
      width: 100px;
      height: 100px;
      background-color: rgba(255, 255, 255, 0.5); /* Putih telur mentah transparan */
      border-radius: 45% 55% 40% 60% / 60% 50% 55% 45%; /* Bentuk tidak beraturan alami */
      position: absolute;
      transition: background-color 8s linear, opacity 8s linear; /* Transisi pemasakan */
      /* Di sinilah keajaiban terjadi! */
      protein-denaturation-speed: moderate; /* Properti custom lainnya */
      target-thermal-state: cooked @ 70degC; /* Menentukan target suhu 'memasak' */
    }
    
    /* Memicu proses memasak dengan pseudo-class atau JavaScript... atau pikiran? */
    .frying-pan:hover .egg-white {
      background-color: white;
      opacity: 1;
      /* Efek mendesis virtual! */
      animation: sizzle 0.1s infinite alternate;
    }
    
    .frying-pan:hover .egg-yolk {
      background-color: orange; /* Kuning telur matang */
    }
    
    @keyframes sizzle {
      from { box-shadow: 0 0 1px 1px rgba(255,255,255,0.2); }
      to { box-shadow: 0 0 2px 2px rgba(200,200,200,0.1); }
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Barnaby mengarahkan kursor mouse-nya ke elemen .frying-pan di layar. Di dunia nyata, di atas tatakan gelas, telur itu tetap mentah, dingin, dan sama sekali tidak terpengaruh oleh krisis identitas digital yang sedang dialaminya. Namun, di layar, keajaiban terjadi. Putih telur virtual berubah dari transparan menjadi putih pekat, bentuknya sedikit beriak seolah terkena panas. Kuning telurnya berubah menjadi oranye yang lebih matang. Bahkan ada animasi box-shadow halus yang berkedip-kedip, mensimulasikan suara desisan—sesuatu yang Barnaby sebut sebagai "umpan balik audio-visual sinkronisasi termal".

"Lihat, Brenda! Lihat!" seru Barnaby penuh kemenangan, menunjuk ke layar. "Berhasil! Sintaksis telah menaklukkan materi!"

Brenda mendekat, mengintip layar, lalu melirik telur asli di tatakan gelas. Telur itu masih menatap langit-langit dengan tatapan kosong dan mentah yang sama.

"Barnaby," kata Brenda pelan, nadanya campuran antara kelelahan dan kekhawatiran yang tulus. "Yang matang itu... gambarnya. Di layar. Telur yang ini masih bisa kau gunakan untuk melukis cat air."

## Epifani yang Sedikit Lengket

Barnaby terdiam. Dia menatap layar, lalu ke telur asli. Perlahan, sebuah kerutan muncul di dahinya, bukan karena konsentrasi coding, tetapi karena proses mental yang terasa seperti mencoba menjalankan Windows 95 di kalkulator.

"Jadi... properti protein-denaturation-speed... hanya... mengubah background-color?" tanyanya, suaranya lebih lirih sekarang.

"Sepertinya begitu," jawab Brenda, sambil dengan hati-hati mengambil telur asli itu. "Mau ku buatkan telur dadar biasa? Pakai kompor?"

Barnaby mengangguk pelan, semangatnya sedikit kempis, seperti balon helium sehari setelah pesta. Dia menyaksikan Brenda memecahkan telur ke dalam mangkuk—sebuah tindakan fisik yang brutal dan analog. Tidak ada HTML, tidak ada CSS, hanya gaya gravitasi dan momentum.

Namun, saat Brenda mulai mengocok telur dengan garpu, secercah harapan kembali ke mata Barnaby. "Tunggu!" serunya. "Bagaimana jika kita bisa mengoptimalkan gerakan garpu itu dengan algoritma JavaScript? Mungkin menggunakan event listener pada pergelangan tanganmu dan mengatur kecepatan kocokan berdasarkan viskositas telur secara real-time? Kita bisa menyebutnya... Dynamic Whisking Framework!"

Brenda berhenti mengocok, menatap Barnaby, lalu kembali mengocok, sedikit lebih cepat, seolah mencoba menyelesaikan sarapan sebelum ide gila berikutnya muncul. Di sudut ruangan, laptop Barnaby masih menampilkan telur mata sapi virtual yang sempurna, mendesis tanpa suara dalam keabadian digitalnya, sebuah monumen bisu untuk ambisi kuliner yang terlalu dekat dengan fiksi ilmiah dan terlalu jauh dari wajan sungguhan.

---

**Illustration:** "A slightly frazzled man (Barnaby) hunched over a messy desk with a laptop displaying complex CSS code next to a real, raw egg sitting precariously on a coaster. The laptop screen shows a perfectly rendered digital sunny-side-up egg with subtle glowing effects, while the real egg remains stubbornly raw. Barnaby has a look of intense, slightly mad concentration, perhaps pointing excitedly at the screen, oblivious to the uncooked reality beside him. The background is cluttered with wires, empty coffee mugs, and maybe a stray piece of uncooked pasta stuck to the monitor. Whimsical, slightly chaotic, tech-meets-kitchen vibe."
