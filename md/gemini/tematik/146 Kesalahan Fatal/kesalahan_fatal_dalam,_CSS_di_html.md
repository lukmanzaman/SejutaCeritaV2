# Ketika Titik Koma Memutuskan Berlibur

Sebuah kekacauan berskala kota metropolitan ternyata bisa dipicu oleh hal sepele: secangkir kopi yang tumpah di keyboard pada jam tiga pagi dan sebuah properti CSS yang lupa ditutup dengan titik koma. Juminten, seorang freelance web developer yang beroperasi dari apartemen tipe studio-nya yang menghadap langsung tempat pembuangan sampah sementara, tidak menyangka bahwa proyek terbarunya untuk blog "Merpati Juara: Panduan Lengkap Adu Balap Paruh Bengkok" akan mengubah lanskap Jakarta secara literal.

## Bab Satu: Kejanggalan Marginal di Pagi Hari

Semua dimulai dengan halus. Sangat halus, malah. Seperti properti opacity: 0.99; yang nyaris tak kentara. Ketika Juminten terbangun oleh suara alarm ponselnya yang entah kenapa terdengar seperti klakson kapal feri Merak-Bakauheni dalam format MIDI, ia melihat ke luar jendela. Monumen Nasional (Monas) tampak sedikit... miring ke kiri. Bukan miring seperti Menara Pisa yang memang dirancang (atau tidak sengaja) begitu, tapi lebih seperti properti margin-left: -15px; yang diterapkan tanpa sengaja pada elemen terpenting di halaman utama sebuah negara.

"Mungkin semalam anginnya kencang," gumam Juminten sambil mengucek mata. Ia menyeduh kopi instan saset favoritnya (rasa "Durian Latte Gula Aren") dan membuka laptopnya, berniat memeriksa live preview situs Merpati Juara yang semalam ia unggah revisi terakhirnya. Anehnya, peramban "Rubah Api" miliknya menampilkan semua teks dalam font Wingdings. Bahkan error message-nya sendiri berupa serangkaian simbol tangan, tengkorak, dan bom.

"Ini pasti gara-gara update otomatis," keluhnya. Ia mencoba membuka "Gugle Krome", tapi ikonnya malah berputar-putar seperti properti animation: spin 2s linear infinite;. Di luar, suara klakson bersahutan terdengar lebih kacau dari biasanya. Beberapa mobil tampak sedikit transparan, memperlihatkan kerangka mesin dan pengemudi yang menggaruk-garuk kepala. Sebuah bajaj berwarna biru tiba-tiba berubah menjadi jingga terang, lalu kembali biru, seolah properti background-color miliknya sedang mengalami konflik :hover yang berkepanjangan.

Juminten mengangkat bahu. Jakarta memang sering aneh. Mungkin hari ini tingkat keanehannya sedikit di atas rata-rata kuartal ini. Ia memutuskan untuk turun membeli sarapan, bubur ayam langganannya di ujung gang. Namun, saat ia keluar dari gedung apartemennya, pemandangan yang menyambutnya membuatnya berhenti melangkah. Jalanan aspal di depannya kini memiliki tekstur seperti background-image: url('kerikil_kasar_ulang.jpg'); repeat; yang resolusinya terlalu rendah, membuatnya tampak pecah-pecah dan artifisial. Beberapa pohon palem di pinggir jalan daunnya berwarna magenta terang (color: #FF00FF !important;), kontras dengan batangnya yang tetap coklat normal.

"Selamat pagi, Mba Jum!" sapa Pak Bejo, penjual bubur ayam yang gerobaknya kini tampak memiliki border: 5px dashed yellow;. Ukuran huruf pada spanduk gerobaknya ("Bubur Ayam Spesial 'Anti Galau'") terus berubah-ubah, dari font-size: 12pt; menjadi font-size: 48pt; lalu kembali lagi, dalam interval yang tidak beraturan.

"Pagi, Pak Bejo," jawab Juminten, mencoba terdengar normal. "Biasa satu, nggak pake kacang, kerupuknya dipisah."

"Siap, Mba!" sahut Pak Bejo. Anehnya, saat ia mengambil mangkuk, tangannya tampak sedikit blur, seolah filter filter: blur(2px); sedang aktif. "Tapi ini ayamnya kok jadi agak... gepeng ya, Mba?"

Juminten melihat ke dalam panci besar. Suwiran ayam di sana memang tampak penyet secara horizontal, seperti gambar yang rasio aspeknya dipaksa berubah menggunakan width: 150%; height: 50%;.

"Mungkin... ayamnya lagi diet karbohidrat?" Juminten mencoba berkelakar, meskipun perutnya mulai terasa tidak enak. Bukan karena lapar, tapi karena firasat buruk yang mulai merayap, terasa seperti syntax error di ulu hati.

## Bab Dua: Debugging Realitas Menggunakan Indomie

Kembali ke apartemennya dengan semangkuk bubur ayam yang ayamnya lebih mirip keripik daripada daging, Juminten mencoba menenangkan diri. Ia membuka kembali laptopnya. Situs Merpati Juara kini menampilkan layout yang benar-benar rusak. Gambar merpati pos tumpang tindih dengan teks artikel tentang "Teknik Pernapasan Merpati Balap Tingkat Lanjut". Kolom navigasi samping kini melayang horizontal di tengah halaman, menutupi judul utama. Warnanya pun kacau balau – latar belakang hijau stabilo dengan teks kuning neon. Itu adalah mimpi buruk aksesibilitas dan estetika.

"Astaga naga!" pekik Juminten. Ia buru-buru membuka file style.css yang terakhir ia edit. Baris demi baris kode ia periksa dengan teliti. Semuanya tampak normal, rapi, bahkan ia sudah menggunakan metodologi BEM (Block, Element, Modifier) dengan cukup disiplin, meskipun kadang ia lebih suka menyebutnya metodologi JUM (Juminten, Uhuy, Mantap).

Lalu matanya terpaku pada baris ke-478, di bagian styling untuk footer.
    
    
          .footer-merpati {
      background-color: #333;
      color: #ccc;
      padding: 20px;
      text-align: center /* Nah, ini dia! */
      font-family: 'Merpati Sans', sans-serif;
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Css

IGNORE_WHEN_COPYING_END

Sebuah titik koma. Sebuah titik koma kecil yang hilang setelah text-align: center. Seharusnya tidak fatal. Paling banter hanya membuat properti font-family setelahnya tidak terbaca oleh peramban. Tapi... bagaimana jika?

Bagaimana jika server tempat blog Merpati Juara di-hosting secara tidak sengaja terhubung ke semacam... Mesin Render Universal? Bagaimana jika stylesheet yang ia unggah tidak hanya mengatur tampilan blog merpati, tapi juga... tampilan Jakarta? Pikiran itu begitu absurd, begitu tidak masuk akal, sehingga Juminten merasa perlu memvalidasinya dengan tindakan yang sama absurdnya.

Ia membuka laci dapurnya, mengambil sebungkus Indomie Goreng Rasa Ayam Bawang Kesukaan Nenek. Ia merebus mi seperti biasa, tapi alih-alih mencampur bumbu di piring, ia menuangkannya langsung ke keyboard laptopnya. Bubuk cabai masuk ke sela-sela tombol Shift, minyak bawang menyelinap di bawah Spasi, dan kecap manis membentuk pola abstrak di atas tombol F5 hingga F8.

"Oke, Mesin Render Universal, atau apapun kau," gumam Juminten pada laptopnya yang kini lengket dan beraroma mi instan. "Jika kau memang ada, dan kau membaca CSS-ku, perbaiki dirimu!"

Ia kemudian menambahkan titik koma yang hilang di baris 478, lalu dengan jari telunjuk yang gemetar dan sedikit berminyak, menekan Ctrl+S untuk menyimpan, lalu mengunggah ulang file style.css tersebut menggunakan koneksi internet apartemennya yang kecepatannya setara siput mabuk. Proses unggah terasa berlangsung selamanya. Indikator progres di layar tampak membeku di 99% selama hampir sepuluh menit.

Di luar jendela, kekacauan CSS tampak semakin parah. Beberapa gedung tinggi mulai berkedip-kedip antara visibility: visible; dan visibility: hidden;. Sebuah jembatan penyeberangan orang (JPO) tiba-tiba melengkung ke bawah seperti terkena properti border-radius: 50%; yang berlebihan. Warna langit berubah menjadi pola checkerboard abu-abu putih, penanda klasik bahwa sebuah gambar latar gagal dimuat.

"Ayolah..." bisik Juminten, menatap nanar layar laptopnya. Keringat dingin bercampur aroma bawang goreng mulai membasahi dahinya.

Tiba-tiba, notifikasi "Upload Complete!" muncul di layar.

## Bab Tiga: Efek Domino Titik Koma dan Kemunculan Profesor Ardi

Sesaat setelah notifikasi itu muncul, tidak ada yang terjadi. Juminten menahan napas. Apakah teorinya salah? Apakah ini semua hanya halusinasi akibat kurang tidur dan terlalu banyak kafein rasa durian?

Lalu, perlahan tapi pasti, perubahan mulai terasa.

Getaran lembut terasa di lantai apartemennya. Di luar, Monas yang tadinya miring, perlahan tegak kembali ke posisi margin-left: 0;. Mobil-mobil yang transparan kembali solid. Bajaj jingga kembali menjadi biru secara permanen. Jalanan aspal kehilangan tekstur repeat-nya yang kasar dan kembali tampak normal (yah, senormal jalanan Jakarta yang penuh lubang). Pohon palem magenta kembali hijau.

Gerobak Pak Bejo di ujung gang kehilangan border kuning putus-putusnya. Ukuran font spanduknya stabil di font-size: 24pt;. Bahkan ayam di panci buburnya, menurut laporan Pak Bejo via WhatsApp beberapa menit kemudian, sudah kembali ke bentuk tiga dimensi yang semestinya.

Langit kembali biru cerah. Gedung-gedung berhenti berkedip. JPO kembali lurus. Peramban Rubah Api dan Gugle Krome di laptop Juminten kembali berfungsi normal, menampilkan situs Merpati Juara dengan layout yang sempurna, lengkap dengan footer berwarna abu-abu gelap dan teks putih (#ccc) menggunakan font 'Merpati Sans'.

Juminten terkulai lemas di kursinya, lega sekaligus ngeri. Teorinya benar. Entah bagaimana, sebuah titik koma yang hilang di stylesheet blog merpati hampir meruntuhkan struktur visual ibu kota. Ia buru-buru membersihkan keyboard-nya dari sisa-sisa Indomie sebelum bumbunya mengering dan menyebabkan sticky keys permanen.

Namun, kejadian aneh itu tidak luput dari perhatian. Sore harinya, saat Juminten sedang mencoba melupakan trauma pagi itu dengan menonton serial drama Korea tentang cinta segitiga antara CEO kaya, gadis miskin, dan kimchi lobak yang bisa bicara, bel apartemennya berbunyi.

Di depan pintu berdiri seorang pria paruh baya berkacamata tebal dengan rambut acak-acakan yang tampak seperti baru saja tersengat listrik statis. Ia mengenakan jas lab putih di atas kemeja batik motif parang rusak, sebuah kombinasi gaya yang hanya bisa dijelaskan dengan display: flex; justify-content: space-between; align-items: center; /* mungkin? */.

"Selamat sore," kata pria itu dengan nada datar namun penuh rasa ingin tahu. "Saya Profesor Ardi Widyanto dari Institut Fisika Terapan dan Fenomena Digital Absurd (IFTFDA). Bolehkah saya masuk? Saya mendeteksi anomali rendering berskala masif yang berpusat di sekitar koordinat ini tadi pagi. Dan data kami menunjukkan lonjakan penggunaan properti !important yang tidak wajar."

Juminten menelan ludah. "Ano... mali... rendering?"

"Tepat sekali!" Profesor Ardi masuk tanpa menunggu dipersilakan, matanya memindai seisi ruangan seolah sedang melakukan inspect element pada source code apartemen Juminten. "Kami menyebutnya Fenomena DKB – Distorsi Kerangka Bidang. Tadi pagi, konstanta visual alam semesta di area Jakarta Pusat dan sekitarnya mengalami fluktuasi hebat. Indeks bias udara berubah-ubah, beberapa objek mengalami reflow spasial yang tidak terduga, dan ada laporan tentang palet warna lingkungan yang tiba-tiba mengadopsi skema warna web-safe era 90-an."

Ia berhenti di depan laptop Juminten yang masih sedikit berbau Indomie. "Dan semuanya kembali normal sekitar pukul 10:37 WIB, bertepatan dengan terdeteksinya packet data kecil yang diunggah dari alamat IP ini, berisi koreksi sintaks pada sebuah file... style.css?"

Mata Profesor Ardi di balik kacamata tebalnya menatap tajam ke arah Juminten. "Nona... apakah Anda baru saja melakukan hotfix pada realitas?"

## Bab Empat: Penjelasan Pseudo-Ilmiah dan Ancaman Semiotik

Juminten, terjebak antara ingin mengaku atau berpura-pura hanya sedang bereksperimen dengan resep mi instan baru, akhirnya memutuskan untuk jujur (sebagian). Ia tidak menyebutkan soal blog Merpati Juara, hanya mengatakan bahwa ia sedang menguji coba beberapa kode CSS eksperimental untuk proyek pribadi.

Profesor Ardi mendengarkan dengan saksama, sesekali mengangguk dan bergumam, "Ah, z-index negatif yang tak terduga..." atau "Tentu saja, konflik specificity pada skala makroskopik!"

"Anda tahu, Nona," kata Profesor Ardi setelah Juminten selesai, sambil membersihkan kacamatanya dengan ujung jas labnya. "Teori kami di IFTFDA sudah lama mencurigai bahwa realitas, pada level fundamental, mungkin saja beroperasi berdasarkan semacam... markup language dan styling rules. Sebut saja HTRL – HyperText Reality Language, dan CSS – Cascading Spacetime Sheets."

Ia mulai berjalan mondar-mandir di ruangan sempit itu, hampir menabrak tumpukan kardus berisi kabel-kabel tak terpakai. "Bayangkan alam semesta sebagai sebuah dokumen HTRL raksasa. Materi adalah tag, energi adalah attributes, dan hukum fisika adalah script yang berjalan di latar belakang. Nah, CSS ini mengatur presentasi visual dan spasial dari elemen-elemen tersebut. Gravitasi? Mungkin hanya position: sticky; dengan offset yang dihitung berdasarkan massa. Warna objek? Properti background-color atau filter: hue-rotate();. Pergerakan? transform: translate(); atau bahkan animation."

Juminten mencoba mencerna penjelasan itu. "Jadi... kesalahan titik koma saya... merusak stylesheet alam semesta?"

"Secara lokal, ya!" seru Profesor Ardi, tampak antusias. "Entah bagaimana, server tempat Anda mengunggah kode itu memiliki backdoor ke root directory dari rendering engine Sektor 7G-Jakarta. Kesalahan sintaks kecil Anda menyebabkan parser CSS realitas gagal membaca instruksi selanjutnya, mengakibatkan fallback ke default styles yang... yah, cukup kacau. Anda beruntung itu hanya kesalahan titik koma. Bayangkan jika Anda tidak sengaja mengetik body { display: none; }!"

Jantung Juminten berdegup kencang membayangkannya. Jakarta menghilang begitu saja?

"Tapi ada masalah yang lebih besar, Nona," lanjut Profesor Ardi, nadanya berubah serius. "Tindakan Anda, meskipun memperbaiki situasi, telah menarik perhatian. Bukan hanya dari kami di IFTFDA."

"Perhatian siapa?" tanya Juminten cemas.

"Entitas semiotik," jawab Profesor Ardi dengan suara pelan. "Makhluk yang berdiam di lapisan abstraksi antara kode dan presentasi. Mereka adalah... bug yang menjadi sadar. Glitch yang memiliki kehendak. Dan salah satu yang paling merepotkan adalah Kolektor Titik Koma yang Hilang."

"Kolektor... Titik Koma... yang Hilang?" ulang Juminten, tidak yakin apakah ia sedang berada dalam seminar fisika kuantum atau sesi terapi kelompok yang sangat aneh.

"Ya. Entitas ini terobsesi dengan kesempurnaan sintaksis. Setiap titik koma yang hilang, setiap kurung kurawal yang tidak ditutup, setiap tag yang tidak berpasangan, adalah luka baginya. Dan ia akan memburu sumber ketidaksempurnaan itu untuk... 'mengoleksi' kesalahannya." Profesor Ardi menatap Juminten lekat-lekat. "Dan tadi pagi, Anda menciptakan, lalu memperbaiki, sebuah ketidaksempurnaan sintaksis yang sangat signifikan. Anda ada di radarnya sekarang."

Tiba-tiba, lampu apartemen Juminten berkedip-kedip. Laptopnya menyala sendiri, menampilkan kursor teks yang berkedip-kedip di layar hitam kosong. Lalu, satu per satu, karakter mulai muncul, membentuk sebuah pesan:

;_; M3NC4R1Moe ;_;

Juminten dan Profesor Ardi saling berpandangan. Sang Kolektor Titik Koma yang Hilang telah mengirim pesan pertamanya. Dan sepertinya, ia menggunakan emoticon menangis yang agak dramatis. Masalah Juminten ternyata belum selesai. Ia mungkin telah memperbaiki CSS Jakarta, tapi ia baru saja memicu event listener dari entitas digital yang sangat, sangat peduli pada tata bahasa pemrograman.

---

**Illustration:** "A slightly panicked female web developer (Juminten) looking at her laptop screen which displays the cryptic message ';; M3NC4R1Moe ;;'. In the background, through her apartment window, the Jakarta cityscape looks slightly glitchy: the Monas monument is faintly visible with a CSS bounding box around it (border: 1px dashed red;), and a nearby skyscraper flickers subtly between solid and transparent (opacity: 0.8;). Remnants of instant noodle seasoning are visible on her keyboard."
