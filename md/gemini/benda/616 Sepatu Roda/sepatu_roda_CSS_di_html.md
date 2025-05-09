# Algoritma Keseimbangan Aspal

Gigih Prasojo, seorang pria yang pendekatan hidupnya lebih mirip *debugging* kode daripada menjalani eksistensi organik, baru saja menemukan obsesi baru: sepatu roda. Ini bukan sekadar hobi akhir pekan baginya. Oh, tidak. Bagi Gigih, yang menghabiskan sebagian besar jam bangunnya bergulat dengan hierarki elemen HTML dan spesifisitas aturan CSS yang kejam, sepatu roda adalah metafora fisik dari dunia digital yang ia geluti. Ia yakin, seyakin-yakinnya bahwa prinsip-prinsip Cascading Style Sheets bisa, dan *harus*, diterapkan pada seni bergulir di atas delapan roda kecil yang berbahaya itu.

"Logikanya sederhana, Pak Sobirin," jelas Gigih pada suatu sore yang lengket di kios sepatu roda bekas milik Pak Sobirin, seorang pria dengan kumis yang tampaknya memiliki properti `position: absolute; top: -10px;` relatif terhadap bibir atasnya. "Setiap objek di dunia nyata, termasuk saya di atas benda ini," Gigih menunjuk sepatu roda barunya yang berwarna oranye menyakitkan mata, "adalah sebuah elemen. Dan setiap elemen perlu di-styling."

Pak Sobirin, yang sedang mengelap sepasang sepatu roda antik dengan kain yang mencurigakan mirip peta konstelasi yang salah cetak, hanya mengangguk pelan. "Ah, ya, Nak Gigih. *Styling*. Seperti memberi `border-radius` pada jiwa, mungkin?"

"Bukan! Maksud saya *literal*," Gigih menghela napas, frustrasi karena metafora puitis Pak Sobirin mengganggu analogi teknisnya. "Misalnya, saat meluncur, saya perlu `margin` yang cukup dari pejalan kaki lain. Mungkin `margin: 15px auto;` untuk pemusatan otomatis di jalur. Lalu ada `padding` – ruang internal antara saya dan tepi bahaya, seperti selokan. Dan tentu saja, `position: relative;` agar saya bisa menggunakan `top`, `right`, `bottom`, `left` untuk penyesuaian mikro!"

Pak Sobirin berhenti mengelap. "Jadi kalau Nak Gigih mau belok kiri... itu `float: left;` atau `transform: translateX(-100%);`?"

"Nah, itu yang masih saya riset!" seru Gigih antusias, sama sekali tidak menyadari tatapan bingung campur kasihan dari Pak Sobirin. "Mungkin tergantung *specificity*-nya? Atau apakah elemen induk, yaitu trotoar, punya `display: flex;`?"

Kegiatan baru Gigih ini tentu saja tidak berjalan mulus. Upaya awalnya menerapkan `position: absolute;` membuatnya menabrak tiang lampu (`z-index` tiang itu jelas lebih tinggi). Percobaannya dengan `transition: all 0.5s ease-in-out;` saat mencoba berhenti malah membuatnya meluncur mulus ke dalam tumpukan karung berisi kulit durian (yang tampaknya memiliki `box-shadow` yang sangat tajam). Dan jangan tanya soal usahanya menerapkan `display: inline-block;` pada dirinya dan seekor kucing yang sedang tidur siang di tengah jalan. Hasilnya melibatkan banyak desisan, cakaran, dan deklarasi `!important` dari si kucing.

## Departemen Penataan Gaya Pergerakan Urban

Kehidupan Gigih yang sudah cukup rumit dengan usahanya men-debug dunia fisik melalui lensa CSS, menjadi semakin absurd ketika ia menemukan selebaran kumal tertempel di tiang listrik yang sama dengan yang tadi ia tabrak. Selebaran itu, dengan desain yang mengingatkan pada halaman web dari tahun 1998 yang dibuat dengan FrontPage, mengumumkan "Kompetisi Gaya Meluncur Kota Harmonis Tahunan ke-3". Sponsornya? Sebuah entitas yang namanya saja sudah membuat dahi Gigih berkerut: Departemen Penataan Gaya Pergerakan Urban (DPGPU).

DPGPU, menurut legenda urban dan beberapa artikel blog yang sangat tidak terverifikasi, adalah badan semi-pemerintah yang didirikan oleh seorang mantan desainer web frustrasi yang percaya bahwa kekacauan lalu lintas dan ketidakteraturan pejalan kaki bisa diatasi jika semua orang mengikuti satu *stylesheet* universal. Misinya: menerapkan prinsip desain web pada mobilitas perkotaan. Hasilnya, tentu saja, adalah sebuah birokrasi yang lebih membingungkan daripada mencoba menengahkan elemen secara vertikal di CSS tanpa Flexbox.

Yang paling menarik perhatian Gigih adalah bagian "Peraturan & Kriteria Penilaian". Alih-alih bahasa hukum yang membosankan, peraturannya ditulis dalam sintaks yang anehnya mirip CSS:

```css
/* Stylesheet Kompetisi Gaya Meluncur v3.0 */

peserta.umum {
  display: block;
  padding: 10px;
  border: 1px dashed #ccc;
}

peserta[status="pemula"] {
  animation: wobble 1.5s infinite ease-in-out;
  filter: grayscale(50%);
}

peserta[status="pro"] {
  text-decoration: underline wavy hotpink; /* Interpretasi visual diserahkan pada juri */
  box-shadow: 0 0 10px rgba(255, 255, 0, 0.8);
}

#zona_aman > * {
  z-index: -1; /* Keselamatan adalah ilusi */
  opacity: 0.7;
}

.rintangan.bergerak:hover {
  transform: scale(1.2) rotate(15deg);
  cursor: not-allowed;
}

/* Aturan Spesial - Harap Diperhatikan */
#area_final #garis_finish::before {
  content: "Kejutan!";
  display: block;
  position: absolute;
  bottom: -20px;
  font-size: 5px; /* Sangat kecil, perhatikan baik-baik */
  color: transparent; /* Semoga berhasil melihatnya */
}

/* Aturan Keseimbangan Fundamental - WAJIB */
#keseimbangan {
  display: none !important;
}
```

"Ini... ini jenius!" gumam Gigih, matanya berbinar seperti layar monitor yang baru dibersihkan. "Mereka *mengerti*! Mereka menggunakan CSS untuk mengatur kompetisi sepatu roda! Ini adalah puncak peradaban!"

Aturan terakhir, `#keseimbangan { display: none !important; }`, sedikit membingungkannya. Menghilangkan keseimbangan? Dengan `!important`? Itu tampak kontraproduktif untuk kompetisi sepatu roda. "Mungkin ini metafora?" pikirnya. "Mungkin maksudnya kita tidak boleh terlalu bergantung pada keseimbangan fisik, tapi pada 'keseimbangan' gaya dan aturan? Atau mungkin ini hanya *placeholder* yang lupa dihapus oleh developernya?" Gigih memutuskan untuk mengabaikannya untuk saat ini, sebuah keputusan yang nantinya akan ia sesali dengan tingkat kepanikan setara dengan lupa menutup tag `<div>`.

## Latihan dan Teori Selektor

Berbekal semangat baru dan keyakinan bahwa CSS adalah kunci alam semesta (atau setidaknya kunci untuk tidak jatuh saat pakai sepatu roda), Gigih memulai latihannya dengan intensitas seorang *frontend developer* yang mengejar *deadline* rilis.

Setiap sesi latihan adalah eksperimen. Ia mencoba menerapkan `flex-grow: 1;` pada langkahnya saat menanjak, berharap mendapatkan dorongan ekstra (hasilnya hanya kram betis). Ia mencoba `overflow: hidden;` saat mendekati kerumunan, berharap bisa melewati mereka tanpa gangguan (ia hanya menabrak lebih banyak orang). Ia bahkan mencoba menggunakan *pseudo-element* `::after` pada dirinya sendiri, berharap bisa meninggalkan jejak cahaya keren di belakangnya (tidak berhasil, tapi ia berhasil menginjak permen karet yang lengketnya minta ampun).

Di tengah kegilaannya, ia sering kembali ke kios Pak Sobirin untuk mencari pencerahan atau sekadar mengeluh.

"Pak Sobirin," kata Gigih pada suatu sore, sambil memegangi sikunya yang lecet setelah gagal menerapkan `border-radius: 50%;` saat berbelok tajam. "Saya tidak mengerti *specificity*. Kenapa aturan `peserta[status="pemula"]` dari DPGPU selalu meng-override gaya `gaya-meluncur: keren-sekali;` yang coba saya terapkan pada diri saya sendiri?"

Pak Sobirin, yang kali ini sedang mencoba menyeimbangkan tumpukan roda sepatu roda di atas kepalanya (`vertical-align: top;` mungkin?), menjawab dengan nada meditatif. "Ah, *specificity*, Nak Gigih. Itu seperti takdir. Beberapa aturan lebih kuat dari yang lain. Atribut `id` selalu mengalahkan `class`. Dan `style` inline? Wah, itu seperti keinginan keras yang mengalahkan segalanya. Tapi jangan lupakan kekuatan *selector universal* (`*`) dan warisan (`inheritance`). Kadang, aturan datang dari leluhur elemen, dari trotoar itu sendiri."

"Trotoar?" Gigih mengerutkan dahi. "Maksud Bapak, `body` atau `html` dalam konteks ini?"

"Mungkin," Pak Sobirin tersenyum misterius, nyaris kehilangan keseimbangan tumpukan rodanya. "Atau mungkin maksud saya... perhatikan saja sekelilingmu. Kadang, solusi bukan menambahkan aturan baru, tapi memahami aturan yang sudah ada. Dan ingat," ia menurunkan tumpukan roda dengan hati-hati, "ada kekuatan besar dalam `!important`. Gunakan dengan bijak, atau ia akan menghancurkan *layout* hidupmu."

Nasihat Pak Sobirin, seperti biasa, lebih puitis daripada praktis, tetapi Gigih mencatatnya. `!important`. Sesuatu tentang aturan itu terasa... penting.

Sementara itu, desas-desus tentang kompetisi mulai menyebar. Muncul seorang rival tangguh: Surtini Glow-in-the-Dark. Namanya bukan sekadar julukan; sepatu roda dan jaketnya benar-benar berpendar hijau neon redup di senja hari, hasil dari modifikasi ilegal menggunakan cat strontium aluminat dan baterai jam tangan bekas. Surtini meluncur dengan keanggunan yang menyebalkan, gerakannya halus seperti animasi CSS yang dioptimalkan GPU. Ia sering terlihat meluncur dengan gaya `float: right;`, menyalip semua orang dari sisi yang tak terduga dan meninggalkan mereka dalam kebingungan `clear: both;`.

"Dasar elemen `inline-block` tanpa *clearfix*!" gerutu Gigih saat Surtini melesat melewatinya suatu hari, nyaris membuatnya kehilangan `margin-bottom`.

Surtini hanya tertawa, suara tawanya terdengar seperti *error* validasi W3C. "Belajarlah tentang *specificity*, Pemula! Gayaku punya `z-index: 9999;`!"

Gigih mulai curiga. Ada sesuatu yang aneh dengan beberapa insiden belakangan ini. Suatu kali, seorang pejalan kaki tiba-tiba menjadi transparan (`opacity: 0;`) tepat saat Gigih hendak melewatinya. Di lain waktu, seluruh blok trotoar mendadak berubah warna menjadi magenta (`background-color: magenta;`) tanpa alasan jelas. Gigih awalnya mengira ini adalah *bug* dalam implementasi *stylesheet* DPGPU di dunia nyata. Mungkin ada *typo* dalam kode mereka? Atau konflik *selector*? Ia sibuk mencoba men-debug lingkungan sekitarnya, tanpa menyadari bahwa fokusnya dialihkan dari masalah sebenarnya.

## Hari Kompetisi: Kekacauan Cascading

Hari Kompetisi Gaya Meluncur Kota Harmonis tiba. Udara dipenuhi antisipasi dan bau samar ozon dari sepatu roda Surtini. Para pejabat DPGPU, dengan seragam abu-abu kusam mereka (`background-color: #eee; border: 1px solid #ccc;`), berdiri kaku di garis start, memegang tablet yang tampaknya mengendalikan *stylesheet* lintasan secara *real-time*.

Lintasan itu sendiri adalah mahakarya (atau bencana) desain perkotaan interaktif. Jalanan biasa telah diubah menjadi kanvas dinamis. Marka jalan berkedip-kedip seperti properti `animation: blink 1s infinite;`. Beberapa bagian trotoar tiba-tiba meninggi (`transform: translateY(-20px);`) atau miring (`transform: skewX(15deg);`). Ada zona di mana semua peserta mendadak bergerak lebih lambat (`transition-duration: 5s;`) dan zona lain yang membuat penglihatan kabur (`filter: blur(3px);`).

"Selamat datang di Kompetisi Gaya Meluncur Kota Harmonis!" suara seorang pejabat DPGPU menggema dari pengeras suara, terdengar datar seperti properti `line-height: 1;`. "Ingatlah untuk mematuhi *stylesheet* yang berlaku. Pelanggaran *specificity* akan dikenakan penalti `padding` negatif! Lintasan akan menerapkan aturan secara dinamis. Semoga *rendering engine* Anda kuat!"

Balapan dimulai. Kekacauan langsung terjadi. Peserta pemula bergoyang-goyang tak terkendali (`animation: wobble...`). Peserta pro mencoba melakukan gaya `text-decoration: underline wavy hotpink;` dengan gerakan pinggul yang aneh. Surtini, tentu saja, meluncur dengan mulus, menghindari rintangan bergerak (`.rintangan.bergerak:hover`) seolah-olah ia memiliki *event listener* bawaan.

Gigih berjuang keras. Ia mencoba menerapkan semua teorinya. Saat melewati zona `filter: blur(3px);`, ia mencoba mendeklarasikan `filter: none !important;` dengan berteriak, tapi tidak berhasil. Ketika sebuah pot bunga raksasa (`position: absolute;`) tiba-tiba muncul di tengah jalan (`display: block;`), ia nyaris menabrak sebelum secara refleks melakukan gerakan menghindar yang ia putuskan setara dengan `margin-left: -9999px;`.

Kemudian, ia memasuki area yang ditandai sebagai `#area_final`. Semuanya tampak normal, kecuali sensasi aneh di bawah kakinya. Ia melirik ke bawah. Tidak ada apa-apa. Tapi kemudian ia ingat aturan `#keseimbangan { display: none !important; }`. Dan ia merasakannya. Perasaan ganjil bahwa hukum fisika dasar tentang pusat gravitasi baru saja dihapus dari *stylesheet* pribadinya.

Tiba-tiba, semua peserta di sekitarnya (kecuali Surtini yang entah bagaimana tetap stabil) mulai oleng hebat. Mereka jatuh seperti elemen `<div>` tanpa `height` yang ditentukan. Gigih sendiri merasakan kakinya menjadi jeli, dunianya miring seperti monitor CRT tua. Aturan `#keseimbangan { display: none !important; }`! Itu bukan metafora! Itu adalah jebakan harfiah yang di-hardcode ke dalam sistem!

Saat itulah, di tengah kepanikannya mencoba menerapkan `position: sticky;` pada dirinya sendiri terhadap aspal, ia melihat sesuatu. Surtini, sambil meluncur anggun melewati para peserta yang berjatuhan, diam-diam menempelkan sesuatu seperti stiker kecil ke bagian belakang sepatu roda seorang rival yang baru saja ia lewati. Stiker itu berkilauan sesaat, menampilkan teks samar: `style="position: fixed; bottom: 0; left: 0; z-index: -1;"`.

"Gaya inline!" Gigih tersentak. Itu dia! Surtini tidak hanya mengandalkan keahliannya, dia menyabotase peserta lain dengan menerapkan gaya inline yang membuat sepatu roda mereka 'terpaku' ke tanah atau berperilaku aneh! Insiden pejalan kaki transparan dan trotoar magenta... itu mungkin bukan *bug* DPGPU, tapi ulah Surtini yang menguji coba 'serangan CSS' -nya! Semua fokus pada aturan DPGPU yang aneh hanyalah pengalih perhatian.

Gigih sekarang menghadapi dua masalah: aturan `!important` DPGPU yang melumpuhkan keseimbangannya, dan sabotase gaya inline Surtini. Ia teringat nasihat Pak Sobirin: `!important` bisa dilawan. Bagaimana caranya? Dengan *specificity* yang lebih tinggi!

## Meng-override !important dengan Gaya yang Lebih Spesifik

Gigih perlu mendeklarasikan aturan keseimbangan versinya sendiri, dengan *selector* yang lebih spesifik daripada sekadar `#keseimbangan`. Tapi bagaimana menerjemahkan itu ke tindakan fisik?

Dalam keputusasaan yang didorong oleh adrenalin dan terlalu banyak membaca dokumentasi MDN, Gigih mendapat ide gila. Ia perlu menjadi *lebih spesifik*. Ia adalah Gigih Prasojo, di atas sepatu roda oranye menyakitkan mata, di #area_final, pada hari kompetisi ini!

Ia mulai bergumam pada dirinya sendiri sambil mencoba berdiri tegak, "Oke, oke... `body #kompetisi_hari_ini #area_final peserta#gigih_prasojo[sepatu-roda="oranye-menyakitkan"] { display: block !important; /* Kembalikan keseimbanganku, sialan! */ }`"

Ajaibnya, atau mungkin karena efek plasebo yang luar biasa kuat, atau mungkin karena alam semesta kadang-kadang memiliki selera humor yang aneh, sensasi keseimbangan itu perlahan kembali. Rasanya seperti *browser cache* yang baru saja dibersihkan. Ia bisa berdiri tegak lagi, meskipun sedikit gemetar.

Sekarang, masalah Surtini. Bagaimana cara menghapus gaya inline dari jarak jauh? Tidak mungkin. Tapi mungkin... mungkin ia bisa meng-override-nya? Gaya inline memiliki *specificity* tertinggi, tapi masih bisa dilawan oleh... `!important` lain dalam *stylesheet* pengguna atau *author*!

Gigih melihat Surtini mendekati garis finis. Ia harus bertindak cepat. Ia mengambil napas dalam-dalam, membayangkan dirinya adalah *developer console* berjalan. Ia perlu menerapkan aturan `!important` universal pada semua peserta yang disabotase.

"DENGARKAN SEMUANYA!" teriak Gigih, suaranya serak tapi bergema aneh di antara bangunan. "Terapkan gaya ini pada diri kalian! `* [style*="position: fixed"] { position: static !important; bottom: auto !important; left: auto !important; z-index: auto !important; }` HAPUS GAYA TETAP ITU!"

Beberapa peserta yang masih setengah sadar menatapnya bingung. Tapi beberapa yang lain, mungkin karena putus asa atau karena teriakan Gigih terdengar sangat meyakinkan secara teknis, mencoba meniru gerakannya yang aneh – sedikit membungkuk, tangan membentuk kurung kurawal imajiner.

Dan lagi-lagi, sesuatu yang aneh terjadi. Beberapa peserta yang tadinya terpaku di tanah tiba-tiba bisa bergerak lagi. Seolah-olah stiker sabotase Surtini kehilangan kekuatannya, di-override oleh deklarasi `!important` massal yang diteriakkan Gigih.

Surtini, yang sudah hampir mencapai garis finis, menoleh ke belakang dengan kaget melihat para korbannya bangkit. Keterkejutannya membuatnya kehilangan fokus sejenak, dan ia tersandung pada `::before` kecil tak terlihat dari aturan `#garis_finish` DPGPU – konten "Kejutan!" yang ditulis dengan `font-size: 5px; color: transparent;`. Ia jatuh dengan gaya yang sama sekali tidak elegan, sepatu rodanya berputar seperti *loading spinner* yang macet.

Pada akhirnya, tidak ada yang benar-benar 'menang' dalam kompetisi itu. Sebagian besar peserta didiskualifikasi karena 'pelanggaran *layout* fundamental'. Surtini didiskualifikasi karena 'penggunaan gaya inline yang tidak sah dan tidak etis'. DPGPU kemudian mengumumkan bahwa mereka akan meninjau kembali seluruh *stylesheet* kompetisi karena terbukti 'terlalu rentan terhadap *cross-site scripting* fisik'.

Gigih sendiri finis di urutan ke-17 (dari 20 peserta yang memulai), tapi ia merasa seperti pemenang. Ia telah men-debug situasi, meng-override `!important`, dan mengungkap sabotase. Ia bahkan mendapat anggukan samar dari Pak Sobirin di pinggir lintasan, yang memberinya acungan jempol sambil bergumam, "Itu baru *refactoring* yang bagus, Nak Gigih."

Dalam perjalanan pulang, sambil mendorong sepatu rodanya yang sedikit penyok, Gigih merenung. Mungkin, hanya mungkin, mencoba menerapkan CSS pada setiap aspek kehidupan bukanlah ide terbaik. Mungkin beberapa hal lebih baik dibiarkan tanpa *styling* eksplisit, berjalan sesuai *default browser style* alam semesta.

Meskipun begitu, keesokan paginya, ia tidak bisa menahan diri untuk mencoba menerapkan `border-radius: 10px;` pada roti tawar sarapannya menggunakan pisau mentega. Hasilnya tidak terlalu rapi, tapi setidaknya tidak ada yang jatuh atau menempel di tanah.

---
**Illustration:** "An absurdly chaotic rollerblading competition on a city street. The protagonist, a clumsy young man named Gigih in oversized glasses, is shouting CSS code while struggling to stay upright on bright orange rollerblades. Other racers around him are falling over in bizarre ways or stuck to the pavement with glowing green code snippets attached to their skates. A rival skater, Surtini Glow-in-the-Dark, trips dramatically near the finish line over an invisible obstacle. Grey-suited bureaucrats frantically type on keyboards connected to flickering traffic lights and distorted buildings. The overall style is whimsical, colorful, highly detailed, and surreal, capturing the Douglas Adams-esque humor."