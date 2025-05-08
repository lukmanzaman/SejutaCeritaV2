# Lemari Es Kode Etiket Makanan

Di kota antah-berantah bernama Rengginang Raya, di mana awan terkadang berbentuk seperti kerupuk udang dan halte bus sering memainkan lagu keroncong instrumental yang sedikit fals, hiduplah seorang ilmuwan kuliner sekaligus penggemar berat kode komputer, Profesor Algot Mangkuto. Laboratoriumnya, yang terletak di antara toko reparasi radio tabung dan warung soto dengan kuah berwarna jingga neon, lebih mirip ruang kerja pengembang web daripada dapur eksperimental. Kabel-kabel menjuntai seperti spaghetti al dente, monitor-monitor menampilkan baris-baris kode berwarna-warni di samping panci presto, dan bau ozon samar bersaing dengan aroma bawang goreng.

Profesor Algot sedang mengerjakan penemuan terbesarnya: metode pengawetan makanan yang revolusioner, yang dia sebut Pengawetan Stilistika Digital™, atau disingkat PSD™. Idenya sederhana namun gila: bagaimana jika makanan bisa diawetkan bukan dengan bahan kimia atau pendinginan ekstrem, melainkan dengan menerapkan aturan *Cascading Style Sheets* (CSS) langsung ke struktur molekulernya? Dengan kata lain, memberi gaya pada makanan agar tetap segar selamanya.

## ## Mesin Penata Gaya Kuliner™ dan Pisang Goreng Berbayang

Inti dari penemuan Profesor Algot adalah sebuah mesin rumit yang disebut Mesin Penata Gaya Kuliner™ (MPGK). Mesin ini tampak seperti persilangan antara oven microwave industri, printer 3D awal, dan unit pusat pemrosesan data dari film fiksi ilmiah anggaran rendah tahun 80-an. Di satu sisi, ada slot untuk memasukkan makanan. Di sisi lain, ada keyboard QWERTY yang sudah agak pudar hurufnya dan monitor tabung cembung yang menampilkan antarmuka baris perintah berwarna hijau-fosfor.

"Piko, coba ambilkan pisang goreng sisa kemarin," perintah Profesor Algot kepada asistennya yang setia namun sering bingung, Piko. Piko, seorang pemuda dengan kacamata setebal dasar botol limun dan rambut yang selalu tampak seperti baru saja terkena angin topan skala kecil, mengangguk patuh. Dia mengambil sebuah pisang goreng yang sudah agak layu dari piring di sudut lab. Warnanya kusam kecoklatan, teksturnya lembek.

"Masukkan ke slot spesimen," instruksi Algot, matanya berbinar penuh semangat ilmiah (dan mungkin sedikit kurang tidur). Piko memasukkan pisang goreng itu ke dalam slot MPGK yang terbuka dengan bunyi *klak* lembut.

Profesor Algot duduk di depan keyboard, jemarinya menari lincah di atas tuts. Di layar monitor, baris-baris kode mulai muncul:

```css
/* Gaya untuk Pisang Goreng Spesimen #PG001 */
.pisang-goreng#PG001 {
  background-color: #FFD700; /* Warna Emas Cerah */
  border-radius: 8px;
  opacity: 1;
  box-shadow: 3px 3px 5px rgba(0, 0, 0, 0.3);
  transition: all 0.3s ease-in-out; /* Untuk efek halus jika disentuh */
  /* Properti pengawetan inti */
  preservation-state: active !important;
  decay-rate: 0%;
  freshness-lock: true;
  texture-definition: crispy(outer) soft(inner);
}
```

Setelah menekan tombol 'Enter' dengan gaya dramatis, mesin MPGK berdengung keras, mengeluarkan cahaya biru lembut dari dalam slot spesimen, dan menghasilkan bau samar seperti roti panggang dan sirkuit terbakar. Beberapa detik kemudian, dengungan berhenti, dan slot terbuka kembali.

Piko, dengan hati-hati, menggunakan penjepit laboratorium untuk mengambil pisang goreng itu. Perubahannya luar biasa. Pisang goreng itu kini berwarna kuning keemasan yang sempurna, seolah baru diangkat dari wajan. Tepinya melengkung halus (`border-radius: 8px;`), permukaannya berkilau sehat (`opacity: 1;`), dan yang paling aneh, ia memiliki bayangan tipis di bawahnya, seolah-olah ada sumber cahaya tak kasat mata di atasnya (`box-shadow: 3px 3px 5px rgba(0, 0, 0, 0.3);`).

"Sentuh, Piko," kata Profesor Algot, nyaris berbisik. Piko menyentuh pisang goreng itu dengan ujung jarinya. Rasanya hangat dan renyah di luar, persis seperti yang didefinisikan `texture-definition`.

"Bagaimana rasanya?" tanya Profesor.
Piko ragu-ragu menggigit ujungnya. Matanya melebar. "Profesor... ini... ini rasanya persis seperti pisang goreng kemarin, tapi... tapi tampilannya sempurna! Dan teksturnya... segar sekali!"

"Tepat!" seru Profesor Algot, menepuk punggung Piko cukup keras hingga kacamata pemuda itu melorot. "Itulah kekuatan CSS! Kita tidak mengubah esensi makanannya, kita hanya *menata gayanya* agar tetap dalam kondisi prima! `preservation-state: active !important;` memastikan kesegarannya terkunci!"

Profesor Algot telah berhasil mengawetkan berbagai jenis makanan: tempe dengan `border: 2px dotted #A0522D;` (coklat berbintik), telur mata sapi dengan `yolk-position: center; yolk-runniness: 0.7;`, bahkan semangkuk bakso yang setiap baksonya diberi `margin: 5px;` agar tidak saling menempel. Namun, tantangan terbesarnya baru saja dimulai.

## ## Tantangan Roti Gandum Var {--ukuran-font: 16pt;}

Proyek ambisius Profesor Algot berikutnya adalah mengawetkan sepotong roti gandum utuh. Bukan sembarang roti gandum, tetapi sebuah spesimen khusus yang ia beri nama kode `Roti Gandum Var {--ukuran-font: 16pt;}`. Nama ini terinspirasi dari variabel CSS, karena Profesor ingin roti ini memiliki 'ukuran font' tekstur serat gandum yang spesifik dan konsisten.

Masalahnya, roti gandum adalah entitas yang kompleks. Ia memiliki gradien warna, tekstur yang bervariasi dari kerak hingga remah, dan kecenderungan alami untuk menjadi keras atau berjamur jika dibiarkan. Menerapkan satu set aturan CSS sederhana tidak cukup.

"Piko, kita butuh pendekatan yang lebih modular," gumam Profesor Algot, menatap roti gandum di depannya dengan intensitas seorang *debugger* yang menghadapi kode *spaghetti*. "Kita perlu mendefinisikan *pseudo-elements* untuk kerak dan remahnya. Mungkin `::before` untuk lapisan terluar kerak dan `::after` untuk inti remah?"

Selama berhari-hari, laboratorium dipenuhi aroma roti gandum dan suara ketukan keyboard yang tak henti-hentinya. Profesor Algot mencoba berbagai kombinasi properti:

```css
/* Gagal: Roti terlalu kaku */
.roti-gandum#RG-Var16pt {
  display: block;
  width: 100%;
  height: auto;
  background: linear-gradient(to bottom, #8B4513, #CD853F);
  border: 3px solid #A0522D;
  texture-stiffness: 0.9; /* Terlalu Kaku */
}

/* Gagal: Remah terlalu transparan */
.roti-gandum#RG-Var16pt::after { /* ::after untuk remah */
  content: '';
  display: internal-block; /* Properti kustom */
  opacity: 0.5; /* Terlalu tembus pandang */
  color: #F5DEB3; /* Warna remah pucat */
  font-family: "Serat Gandum Halus", sans-serif; /* Tekstur */
}
```

Setiap kali gagal, MPGK akan mengeluarkan roti gandum dengan properti yang salah. Satu kali, roti itu keluar dengan `border-style: dashed;`, membuatnya tampak seperti dijahit. Di kali lain, properti `color` salah diterapkan ke remah, membuatnya berwarna biru terang yang sama sekali tidak menggugah selera. Piko bertugas mendokumentasikan setiap kegagalan dengan foto dan catatan rinci ("Spesimen #RG-07b: Warna remah `aqua`, tekstur menyerupai styrofoam.").

Akhirnya, setelah begadang semalaman ditemani kopi instan dan sisa keripik singkong bergaya `border: 1px solid black;`, Profesor Algot berhasil. Ia menggunakan kombinasi variabel CSS kustom, *pseudo-elements*, dan properti `grid` yang rumit untuk menata setiap bagian roti secara individual.

```css
/* Sukses: Roti Gandum Var {--ukuran-font: 16pt;} */
:root {
  --ukuran-font-serat: 16pt; /* Variabel untuk tekstur */
  --warna-kerak-atas: #8B4513;
  --warna-kerak-bawah: #A0522D;
  --warna-remah: #F5F5DC; /* Beige lembut */
}

.roti-gandum#RG-Var16pt {
  display: grid;
  grid-template-areas:
    "kerak-atas"
    "remah"
    "kerak-bawah";
  width: 20cm;
  height: 10cm;
  preservation-state: active !important;
  decay-rate: 0%;
  freshness-lock: true;
}

.roti-gandum#RG-Var16pt::before { /* Kerak */
  grid-area: kerak-atas;
  content: '';
  background: var(--warna-kerak-atas);
  border-bottom: 1px solid var(--warna-kerak-bawah);
  texture-definition: crunchy(depth: 2mm);
}

.roti-gandum#RG-Var16pt::after { /* Remah */
  grid-area: remah;
  content: '';
  background: var(--warna-remah);
  font-size: var(--ukuran-font-serat); /* Menggunakan variabel */
  font-family: "Serat Gandum Konsisten", monospace;
  texture-definition: soft(elasticity: 0.6);
  padding: 15px; /* Memberi ruang internal */
}

/* ... definisi untuk kerak-bawah, dll ... */
```

MPGK berdengung lebih lama kali ini. Ketika slot terbuka, keluarlah sepotong roti gandum yang tampak sempurna. Warnanya gradasi coklat alami, tekstur seratnya tampak jelas dan konsisten (`font-size: 16pt;`), dan ketika Piko menekannya dengan lembut, roti itu kembali ke bentuk semula dengan sempurna (`elasticity: 0.6;`).

"Berhasil!" pekik Profesor Algot. "Lihat, Piko! Struktur CSS yang elegan untuk pengawetan yang sempurna! Roti ini akan tetap seperti ini selamanya!"

Namun, kegembiraan mereka terusik oleh suara ketukan keras di pintu laboratorium.

## ## Inspeksi dari Badan Pengawas Makanan Absurditas Regional

Di ambang pintu berdiri seorang wanita paruh baya dengan setelan berwarna krem yang kaku dan tatapan mata setajam pisau bedah. Di dadanya tersemat lencana mengkilap bertuliskan: "Bu Keti - Kepala Tim Investigasi - BPMAR (Badan Pengawas Makanan Absurditas Regional)". Di belakangnya berdiri dua ajudan berwajah datar yang memegang clipboard dan alat pengukur aneh yang tampak seperti termometer daging raksasa dengan antena.

"Profesor Algot Mangkuto?" suara Bu Keti terdengar datar dan efisien, seperti bunyi *beep* modem dial-up. "Kami menerima laporan tentang aktivitas pengolahan makanan yang tidak biasa di lokasi ini. Metode pengawetan non-standar, katanya?"

Profesor Algot, sedikit gugup tapi juga bersemangat memamerkan karyanya, mempersilakan mereka masuk. "Ah, selamat datang, Bu Keti! Ya, benar sekali! Saya telah mengembangkan metode revolusioner..."

Bu Keti memotongnya. "Kami lebih suka fakta daripada jargon, Profesor. Tunjukkan pada kami produk Anda." Matanya langsung tertuju pada Roti Gandum Var {--ukuran-font: 16pt;} yang tergeletak anggun di meja laboratorium.

Salah satu ajudan mendekati roti itu, mengarahkannya dengan termometer antena. "Suhu permukaan konsisten 22.3°C, Bu. Tidak ada fluktuasi termal yang terdeteksi. Kelembaban internal stabil di 45%. Tidak ada tanda-tanda aktivitas mikroba... atau aktivitas apa pun, sebenarnya."

Bu Keti menyipitkan matanya. "Tidak ada aktivitas sama sekali? Mencurigakan." Ia mengambil roti itu. Beratnya terasa normal. Ia menciumnya. Aromanya roti gandum segar. Ia mencoba mematahkannya. Roti itu melawan dengan kekenyalan yang terkontrol (`elasticity: 0.6;`), lalu kembali ke bentuk semula saat dilepaskan.

"Ini aneh," gumam Bu Keti. "Terlalu sempurna." Ia menoleh ke Profesor Algot. "Jelaskan metode Anda. Dan jangan gunakan kata-kata seperti 'elegan' atau 'revolusioner'. Gunakan istilah teknis yang bisa kami proses."

Profesor Algot mencoba menjelaskan konsep CSS pada makanan. Ia berbicara tentang `selector`, `property`, `value`, `inheritance`, dan `specificity`. Wajah Bu Keti tetap datar, tetapi alisnya sedikit berkerut ketika Profesor menyebutkan `z-index`.

"Indeks-Z?" tanya Bu Keti. "Apa hubungannya lapisan visual tumpang tindih dengan pengawetan roti?"

"Ah, itu..." Profesor Algot sedikit tergagap. "Itu untuk memastikan elemen roti tidak... uh... tidak berinteraksi secara visual yang tidak diinginkan dengan elemen lain di sekitarnya. Murni estetika dan stabilitas struktural digital."

Bu Keti tampak tidak yakin. "Kami akan mengambil sampel ini untuk pengujian lebih lanjut di laboratorium BPMAR," katanya, menyerahkan roti itu kepada ajudan kedua, yang dengan hati-hati memasukkannya ke dalam wadah transparan berlogo BPMAR. "Kami juga perlu melihat mesin Anda."

Sementara Bu Keti dan ajudannya memeriksa MPGK, mencatat nomor serinya dan mengambil sampel residu energi aneh yang dipancarkannya, Piko menyadari sesuatu yang ganjil. Di sudut meja laboratorium, sebuah Kerupuk Udang sisa eksperimen sebelumnya (`position: absolute; top: 10px; left: 50%; border: 1px solid pink;`) tampak sedikit bergetar. Aneh, karena tidak ada angin di laboratorium.

## ## Konflik `z-index` dan Roti yang Menuntut `margin`

Seminggu berlalu. Profesor Algot mondar-mandir di laboratoriumnya, menunggu kabar dari BPMAR. Ia mencoba menyibukkan diri dengan proyek baru: memberi gaya pada semangkuk sereal agar setiap kepingnya memiliki `animation: float 0.5s infinite alternate;`, tapi hatinya tidak tenang.

Tiba-tiba, telepon laboratorium berdering nyaring. Itu Bu Keti.
"Profesor Mangkuto," suaranya terdengar lebih bingung dari sebelumnya. "Ada masalah dengan sampel roti Anda."
"Masalah? Apa maksud Anda? CSS-nya rusak?" tanya Profesor Algot cemas.
"Bukan rusak... tapi... roti itu... bergerak."
"Bergerak?"
"Ya. Setiap kali kami mencoba meletakkan formulir laporan pengujian di atas wadahnya, roti itu seperti... *melayang* sedikit ke atas, menembus formulir itu. Seolah-olah ia berada di lapisan yang berbeda."

Profesor Algot terdiam sejenak, lalu matanya melebar. "`z-index`!"
"Apa katamu?"
"Roti itu kemungkinan memiliki properti `z-index` yang lebih tinggi daripada formulir Anda! Mungkin `z-index: 9999;` atau semacamnya. Saya pasti terlalu bersemangat saat mendefinisikan gayanya!"

Bu Keti terdiam di ujung telepon. "Profesor, saya tidak tahu apa itu indeks-z, tapi roti yang bisa menembus kertas laporan adalah pelanggaran serius terhadap setidaknya selusin peraturan keamanan pangan dan fisika dasar."

"Tapi itu bisa diperbaiki!" seru Profesor Algot. "Saya hanya perlu menyesuaikan nilai `z-index`-nya! Mungkin beri nilai `auto` atau `1` saja!"

"Ada lagi," lanjut Bu Keti, mengabaikan penjelasan teknis Profesor. "Roti itu... mengeluarkan bunyi dengungan rendah. Dan analis suara kami mendeteksi pola berulang yang jika diterjemahkan dari frekuensi rendah ke bahasa manusia, terdengar seperti... 'beri-aku-margin... beri-aku-margin...'"

Profesor Algot menepuk dahinya. "Astaga! Pasti ada konflik dengan properti `padding` internalnya! Mungkin `padding: 15px;` membuatnya merasa sesak dan membutuhkan `margin` eksternal untuk 'bernapas'! Ini klasik! Konflik *box model*!"

"Profesor," kata Bu Keti dengan nada lelah. "Roti Anda tidak seharusnya memiliki *box model* atau membutuhkan ruang pribadi. Ini makanan."

"Tapi Bu Keti," Profesor Algot memohon, "Ini adalah bukti bahwa sistem saya bekerja! Ia mempertahankan integritas struktural dan... uh... kepribadian gayanya! Saya bisa memperbaikinya! Saya punya Alat Inspeksi Kuliner!"

Ia menunjuk ke sebuah perangkat yang tampak seperti *remote control* TV universal dengan layar sentuh kecil dan antena aneh. "Saya bisa menggunakannya untuk men-debug CSS roti itu secara *real-time*!"

## ## Debugging Roti dan Masa Depan Pengawetan Stilistika

Setelah negosiasi alot (yang melibatkan janji Profesor Algot untuk tidak pernah lagi memberikan `z-index` tinggi pada produk makanan dan menandatangani formulir pernyataan bahwa roti tidak memiliki hak atas ruang pribadi), Bu Keti setuju untuk membawa kembali Roti Gandum Var {--ukuran-font: 16pt;} ke laboratorium untuk 'diperbaiki'.

Di bawah pengawasan ketat Bu Keti dan kedua ajudannya, Profesor Algot mengarahkan Alat Inspeksi Kulinernya ke roti yang kini tergeletak diam (tapi masih sedikit melayang di atas permukaan wadah). Layar kecil alat itu menampilkan kode CSS yang diterapkan pada roti.

"Aha!" seru Profesor Algot. "Di sini dia! `z-index: 9999 !important;`. Wah, saya benar-benar ingin roti ini tampil di atas segalanya ya." Dengan beberapa ketukan di layar sentuh, ia mengubah nilainya menjadi `z-index: 1;`. Seketika, roti itu turun sedikit dan mendarat dengan lembut di dasar wadah. Efek melayang menghilang.

"Sekarang, soal 'margin'," gumam Profesor. Ia menavigasi ke bagian *box model*. "Ya ampun, ada aturan gaya warisan dari eksperimen Kerupuk Udang (`position: absolute;`) yang entah bagaimana ikut terkompilasi! Aturan itu menetapkan `margin: -5px;` secara global! Pantas saja rotinya merasa terjepit!"

Ia menghapus aturan warisan yang konflik tersebut dan menambahkan `margin: 10px;` secara eksplisit pada elemen `.roti-gandum#RG-Var16pt`. Dengungan rendah dari roti itu berhenti. Salah satu ajudan Bu Keti mengarahkan alat pendengarannya lagi. "Frekuensi 'minta margin' sudah hilang, Bu. Sekarang hanya ada... dengungan statis normal tingkat rendah yang diharapkan dari karbohidrat kompleks yang distabilkan secara digital."

Bu Keti menatap roti itu, lalu Profesor Algot, lalu kembali ke roti. Ada keheningan panjang di laboratorium, hanya dipecahkan oleh suara dengungan rendah MPGK yang dalam mode siaga dan suara Piko yang tanpa sadar sedang mencoba menerapkan `border-radius` pada kukunya sendiri menggunakan ujung pulpen.

"Baiklah, Profesor," kata Bu Keti akhirnya, nadanya masih datar tapi mungkin ada sedikit nada... kekaguman absurd? "Metode Anda ini... tidak konvensional. Sangat tidak konvensional. Roti yang melayang dan meminta ruang pribadi jelas bukan standar kami."

Ia berhenti sejenak, tampak berpikir keras. "Namun, harus diakui, roti ini secara teknis... tidak busuk. Sama sekali. Dan setelah 'perbaikan' Anda, ia tampak stabil."

"Jadi...?" tanya Profesor Algot penuh harap.

"Kami akan memberikan izin percobaan terbatas," kata Bu Keti. "Dengan syarat: Tidak ada lagi `z-index` di atas 10. Tidak ada `position: absolute` atau `fixed` pada makanan yang bergerak bebas. Dan Anda harus menyertakan komentar kode (`/* ... */`) yang jelas pada setiap properti CSS yang berpotensi menyebabkan perilaku anomali pada makanan. Kami juga akan melakukan inspeksi mendadak setiap minggu untuk memastikan tidak ada lagi makanan yang mengembangkan opini tentang tata letaknya."

Profesor Algot hampir melompat kegirangan. "Tentu saja, Bu Keti! Kode yang bersih dan berkomentar baik adalah praktik terbaik! Terima kasih!"

Saat Bu Keti dan timnya pergi, Piko mendekati Profesor. "Jadi, Profesor, apa selanjutnya? Mengawetkan seluruh hidangan rijsttafel dengan *CSS Grid Layout*?"

Profesor Algot tersenyum lebar, matanya kembali berbinar. "Ide bagus, Piko! Tapi pertama-tama... aku ingin mencoba sesuatu yang lebih menantang. Bagaimana kalau kita coba terapkan *JavaScript* pada Sup Buntut? Mungkin kita bisa membuatnya... interaktif?"

Piko hanya bisa menghela napas, membayangkan sup yang merespons klik mouse atau menjalankan fungsi `fetch()` untuk meminta tambahan emping. Dunia pengawetan makanan di Rengginang Raya baru saja memasuki era baru yang sangat aneh, penuh gaya, dan mungkin sedikit terlalu interaktif. Di sudut ruangan, Kerupuk Udang (`position: absolute;`) tampak sedikit bergoyang, seolah sedang mempertimbangkan untuk mengajukan permintaan `margin` juga.

---
**Illustration:** "A slightly frazzled scientist, Profesor Algot, nervously aiming a TV-remote-like device with a small screen and antenna (Culinary Inspector Tool) at a perfect-looking loaf of brown bread sitting inside a clear container held by a stern-faced female official in a beige suit (Bu Keti). The bread is slightly glowing and the small screen on the remote shows lines of CSS code like `z-index: 1;` and `margin: 10px;`. In the background, a chaotic lab mixes kitchen appliances with computer monitors displaying code, and a lone pink shrimp cracker (`position: absolute;`) seems to vibrate slightly on a table."