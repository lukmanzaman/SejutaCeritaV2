# Balada Div di Tengah Pusaran Bebek Angsa

## Krisis Pusat Gravitasi Digital

Bambang "CSS-Master" Wijaya menatap layar komputernya, Si Renta, dengan intensitas yang biasanya hanya diperuntukkan bagi objek-objek astronomi yang berpotensi menabrak bumi atau tagihan kartu kredit di akhir bulan. Matanya merah, bukan karena menangis (meskipun godaan itu ada), melainkan karena kombinasi mematikan antara kurang tidur, terlalu banyak kafein dari kopi sasetan promo beli-dua-gratis-satu, dan pantulan cahaya biru dari monitor CRT tua yang mulai menunjukkan gejala penuaan dini—mirip pemiliknya.

Masalahnya, seperti biasa dalam hidup seorang *front-end developer* yang mendedikasikan hidupnya pada keindahan piksel sempurna, adalah CSS. Cascading Style Sheets. Tiga kata yang terdengar sederhana, namun menyimpan kerumitan yang bisa membuat filsuf paling bijak sekalipun mempertanyakan makna keberadaan. Spesifiknya, sebuah elemen `div`—kotak tak berdosa berisi logo klien (sebuah perusahaan pembuat penjepit kertas ergonomis dengan ambisi menguasai pasar global)—menolak dengan keras kepala untuk berada tepat di tengah halaman.

Ia sudah mencoba segalanya. `margin: 0 auto;` yang legendaris? Gagal. `display: flex; justify-content: center; align-items: center;`? Si `div` hanya bergeser sedikit ke kiri, seolah mengejek. `position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%);`? Hampir berhasil, tapi meninggalkan jejak anomali *rendering* yang aneh pada *browser* Internet Explorer 8 (karena klien bersikeras *website*-nya harus kompatibel dengan komputer peninggalan dinosaurus di gudang mereka). Bambang merasa seperti Sisyphus digital, mendorong batu `div` ke puncak gunung *layout*, hanya untuk melihatnya menggelinding kembali ke posisi acak yang menyebalkan.

"Kenapa?!" gumamnya pada Si Renta, yang menjawab dengan suara dengungan rendah dan sesekali bunyi 'klik' misterius dari dalam *casing*-nya. "Kenapa kau tidak mau ke tengah, hah? Apa masalahmu dengan pusat? Apakah kau seorang anarkis digital? Pemberontak *layout*?"

## Interupsi Melodis yang Mengganggu

Di tengah pergumulannya dengan tirani `div`, pintu kamarnya terbuka pelan. Sesosok kepala kecil dengan dua kuncir kuda yang sedikit miring muncul. Itu Lila, keponakannya yang berusia enam tahun, dengan senyum lebar yang memamerkan ompong di gigi depannya.

"Om Bambang lagi main komputer, ya?" tanyanya dengan nada ceria yang kontras dengan aura gelap keputusasaan yang mengelilingi Bambang.

"Bukan main, Lila," desah Bambang, mencoba terdengar sabar. "Om lagi... bernegosiasi. Dengan kotak bandel."

Lila tampak tidak peduli dengan konsep negosiasi kotak. Ia masuk ke kamar, duduk di lantai dekat kaki Bambang, dan mulai melakukan aktivitas favoritnya saat ini: menyanyikan lagu "Potong Bebek Angsa" secara berulang-ulang. Nadanya sedikit meleset, temponya naik turun seperti grafik *bandwidth* internet di jam sibuk, tapi semangatnya luar biasa.

"Potong bebek angsa, masak di kuali..." Lila mulai bernyanyi.

Bambang mencoba mengabaikannya. Ia kembali menatap kode. Mungkin ia salah mengetik titik koma? Atau lupa menutup kurung kurawal? Ia memeriksa baris demi baris, karakter demi karakter.

"...Nona minta dansa, dansa empat kali..." Lila melanjutkan, kali ini sedikit lebih keras.

Fokus Bambang mulai terpecah. Suara Lila yang ceria namun monoton itu mulai merayap masuk ke dalam pikirannya, seperti *malware* audio.

"...Sorong ke kiri, sorong ke kanan..."

*Kiri... kanan...* pikir Bambang. *Flexbox? Grid? Float? Clearfix?*

"...La la la la la la la la la la..."

*La la la... layout?* Otak Bambang yang lelah mulai membuat koneksi-koneksi aneh.

## Pencerahan Absurd di Tengah Kekacauan

Entah bagaimana, ritme lagu anak-anak itu mulai menyatu dengan baris-baris kode di kepalanya. "Sorong ke kiri, sorong ke kanan..." Irama itu... seperti properti `justify-content: space-between;` atau mungkin `space-around;`? Atau jangan-jangan ini adalah metafora untuk *padding* dan *margin*?

"Potong bebek angsa..." (`display: block;`?)
"...masak di kuali..." (`border-radius: 50%;`? Tidak, itu kuali, bukan bebek.)
"...nona minta dansa..." (`animation: spin 4s linear infinite;`?)
"...dansa empat kali..." (`grid-template-columns: repeat(4, 1fr);`?)
"...sorong ke kiri..." (`float: left;`?)
"...sorong ke kanan..." (`float: right;`?)

"Tunggu sebentar!" seru Bambang tiba-tiba, membuat Lila kaget dan berhenti bernyanyi sejenak. Matanya melebar. Sebuah ide gila, ide yang sangat tidak masuk akal namun terasa benar, mulai terbentuk.

Bagaimana jika... bagaimana jika struktur lagu itu sendiri adalah kunci? Bukan liriknya secara harfiah, tapi pola ritmisnya? Kiri, kanan, tengah (implisit saat dansa?). Ini seperti... seperti *alignment* dalam konteks yang berbeda!

Dengan semangat baru yang didorong oleh keputusasaan dan gula dari kopi sasetan ketiga, Bambang mulai mengetik dengan kecepatan tinggi, jemarinya menari di atas *keyboard* Si Renta yang sudah menguning. Ia tidak lagi hanya mengetik properti CSS; ia *menggumamkannya* selaras dengan irama lagu Lila yang kini kembali terdengar.

"`display: grid;`..." gumamnya, "...`place-items: center;`... masak di kuali... eh, bukan... `align-items: center;`... nona minta dansa... `justify-content: center;`... dansa empat kali... sorong ke kiri... `margin-left: auto;`... sorong ke kanan... `margin-right: auto;`... La la la la..."

Ia menekan Enter. Si Renta mengerang sejenak, layarnya berkedip. Dan kemudian... keajaiban terjadi. `Div` logo penjepit kertas itu kini duduk manis, sempurna, tepat di tengah halaman. Tidak kurang, tidak lebih. Simetris. Harmonis. Indah.

Bambang ternganga. Ia berhasil. Entah bagaimana, kombinasi antara sintaks CSS dan lagu anak-anak telah memecahkan masalah yang telah menyiksanya selama berjam-jam.

## Kunjungan Tak Terduga dan Ritual Pengusiran Setan Digital

Tepat pada momen kemenangan itu, pintu kamar kembali terbuka. Kali ini bukan Lila, melainkan Pak RT Sugeng, seorang pria paruh baya dengan kumis tebal dan peci yang sedikit miring, membawa buku catatan iuran keamanan.

"Permisi, Mas Bambang," kata Pak RT dengan nada formal. "Ini mau nagih..."

Perkataan Pak RT terhenti saat melihat pemandangan di depannya. Bambang masih menatap layar dengan ekspresi tak percaya, sambil tanpa sadar bergumam, "...sorong ke kiri, sorong ke kanan, `justify-content: space-between;` bekerja! La la la..." Lila, di lantai, melanjutkan nyanyiannya seolah tak terjadi apa-apa. Si Renta mengeluarkan bunyi 'ngiiiik' panjang.

Pak RT mengerutkan kening. Ia mendekat dengan hati-hati. "Mas Bambang... baik-baik saja?" tanyanya pelan, seolah takut membangunkan sesuatu.

Bambang menoleh, matanya masih berkaca-kaca karena kelegaan (dan kafein). "Oh, Pak RT! Alhamdulillah! Akhirnya ke tengah juga! Berkat bebek angsa!"

Pak RT tampak semakin bingung dan khawatir. "Bebek... angsa? Di komputer?" Ia melirik Si Renta dengan curiga. "Jangan-jangan... kemasukan?"

Tanpa menunggu jawaban, Pak RT mengambil tindakan. Dengan keyakinan penuh, ia mendekatkan mulutnya ke lubang ventilasi CPU Si Renta dan mulai meniup-niup dengan kencang sambil menggumamkan doa-doa yang biasa ia gunakan saat ada warga yang kesurupan. Debu beterbangan. Bambang dan Lila hanya bisa melongo.

"Sudah, sudah!" kata Pak RT setelah beberapa tiupan kuat. "Semoga 'bebek angsa'-nya keluar ya, Mas."

Bambang tidak tahu harus berkata apa. Ia hanya mengangguk pelan, terlalu lelah dan terlalu bingung untuk menjelaskan bahwa 'bebek angsa' itu adalah inspirasi metaforis untuk solusi *layouting* CSS, bukan entitas gaib yang merasuki komputernya. Ia membayar iuran keamanan dengan tangan sedikit gemetar.

Setelah Pak RT pergi, meninggalkan awan debu dan keheningan yang canggung, Bambang kembali menatap layar. `Div` itu masih di tengah. Sempurna. Ia melirik Lila, yang kini sudah beralih ke lagu "Naik-Naik ke Puncak Gunung".

"Naik... naik... ke puncak..." gumam Bambang curiga. *Jangan-jangan... ini ada hubungannya dengan z-index?* Pikirannya mulai berputar lagi. Mungkin dunia *web development* memang lebih musikal daripada yang ia kira selama ini.

---
**Illustration:** "A stressed middle-aged man with messy hair staring intensely at an old CRT monitor displaying confusing CSS code, while his young niece sings cheerfully next to him, oblivious. In the background, a bewildered traditional neighborhood chief wearing a peci is attempting to blow air into the computer's CPU vents as if performing an exorcism. The scene should look chaotic, slightly surreal, and humorous, capturing the clash between technology, childhood innocence, and traditional beliefs."