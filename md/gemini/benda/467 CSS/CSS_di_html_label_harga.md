# Kode Merah di Lorong Tiga Belas

## Masalah Penempatan yang Ganjil

Barnaby Bumble bukanlah tipe orang yang mencari petualangan. Petualangan, menurut definisinya yang sangat pribadi, cenderung melibatkan hal-hal seperti dikejar anjing galak, terjebak dalam lift yang memainkan musik Kenny G tanpa henti, atau, yang paling parah, menyadari kaus kakinya bolong tepat saat harus melepas sepatu di rumah orang lain. Hari ini, misinya sederhana: membeli sepasang kaus kaki baru di "Serba Ada dan Serba Aneh," sebuah department store lokal yang namanya, sejujurnya, lebih banyak menimbulkan pertanyaan daripada jawaban.

Namun, begitu melangkah melewati pintu otomatis yang berderit seperti sedang mengeluhkan beban eksistensinya (padahal hanya perlu sedikit pelumas), Barnaby merasakan ada yang tidak beres. Bukan sekadar bau aneh campuran kapur barus dan harapan yang pupus yang biasa menyelimuti tempat itu. Rak-rak tampak... gelisah. Sebuah rak berisi pot bunga plastik murah terlihat sedikit melayang di sebelah kiri lorong, seolah-olah sedang mempertimbangkan untuk kabur. Barnaby mengucek matanya. Mungkin hanya efek kurang tidur.

Dia menuju bagian pakaian pria, melewati pajangan manekin yang posenya lebih mirip korban kecelakaan lalu lintas daripada model busana. Akhirnya, dia menemukan area kaus kaki. Tapi di sinilah keanehan benar-benar menampakkan diri. Di tempat yang seharusnya berisi tumpukan kaus kaki katun standar, hanya ada ruang kosong dan sebuah label harga digital kecil yang berkedip-kedip menampilkan pesan: `Error 404: Kaus Kaki Not Found`.

"Aneh," gumam Barnaby. Dia melihat sekeliling. Di rak sebelah, yang penuh dengan dasi kupu-kupu norak bermotif flamingo, label harganya justru bertuliskan: `Kaus Kaki Polos - Rp 25.000`. Dan di atas tumpukan syal wol (di tengah musim panas yang terik), sebuah label harga besar dengan bangga mengumumkan: `Diskon 150%! Anda Dibayar untuk Membawa Pulang!`

Barnaby merasa kepalanya mulai pening. Ini lebih membingungkan daripada mencoba merakit perabotan Swedia dengan instruksi yang hanya berisi gambar orang tersenyum misterius.

## Spesifikasi Adalah Segalanya

Seorang wanita berjas abu-abu ketat dengan kacamata berbingkai tebal dan ekspresi wajah yang menyiratkan bahwa senyum adalah pemborosan otot, mendekati Barnaby. Nametag-nya bertuliskan: "Agnes Periwinkle - Pengawas Hierarki Visual & Penata Letak Konten Fisik".

"Ada yang bisa saya bantu, Tuan...?" tanya Agnes, nadanya datar seperti permukaan meja yang baru diratakan.

"Ya, saya mencari kaus kaki," kata Barnaby, menunjuk ke rak kosong. "Tapi label harganya bilang 'not found', dan dasi kupu-kupu ini malah mengaku sebagai kaus kaki."

Agnes mengamati situasi dengan tatapan seorang ahli bedah yang mendiagnosis penyakit langka. "Ah, ya," katanya setelah hening sejenak yang terasa seperti tiga era geologi. "Tampaknya ada sedikit masalah *specificity* pada *selector* label harga kita. Kemungkinan besar, ada *inline style* yang meng-override *stylesheet* utama, atau mungkin ada konflik antara kelas `.produk-diskon` dan ID `#item-kaus-kaki-734`."

Barnaby hanya bisa mengerjap. "Maaf, apa?"

"CSS, Tuan," jelas Agnes, seolah itu menjelaskan segalanya. "Cascading Style Sheets. Fondasi dari semua presentasi visual yang tertata di alam semesta ini. Atau setidaknya, di department store ini. Kami baru saja melakukan *update* minor pada *framework* tata letak kami tadi malam. Mungkin ada *bug* kecil."

"Bug kecil?" ulang Barnaby, menunjuk ke rak pot bunga yang sekarang benar-benar melayang sekitar satu meter di udara. "Rak itu melanggar hukum gravitasi!"

Agnes mengikuti arah telunjuk Barnaby. "Hmm, sepertinya properti `position: absolute;` diaplikasikan ke elemen yang salah, atau mungkin ada masalah dengan `z-index` pada *parent container*-nya. Jangan khawatir, saya akan membuat *ticket* di sistem *bug tracking* kami. Prioritas: Medium."

Sebelum Barnaby bisa memprotes bahwa rak melayang seharusnya menjadi prioritas 'Tinggi' atau bahkan 'Tolong Lakukan Sesuatu Sebelum Menimpa Seseorang', Agnes sudah bergegas pergi, menggumamkan sesuatu tentang perlunya me-*refactor* *global stylesheet* dan pentingnya validasi W3C.

## Kekacauan Cascading

Keadaan tidak membaik. Malah, seolah-olah *bug* CSS itu memutuskan untuk mengadakan pesta liar di seluruh toko. Di bagian makanan, kaleng-kaleng sup mulai berputar-putar di raknya (`animation: spin 2s linear infinite;`). Lampu-lampu di langit-langit berkedip dalam pola yang aneh, seolah mencoba mengirimkan pesan morse tentang diskon deterjen (`@keyframes blinky { 0% { opacity: 1; } 50% { opacity: 0.2; } 100% { opacity: 1; }}`).

Sebuah troli belanja tiba-tiba meluncur dengan kecepatan tinggi ke arah Barnaby, berbelok tajam di tikungan terakhir dan berhenti tepat di depannya. Roda depannya sedikit terangkat. Barnaby curiga properti `float: left;` atau mungkin `transform: translateX(-500px);` terlibat.

Di tengah kekacauan itu, seorang pria tua bernama Reginald Piffle dengan tenang mencoba mengambil sekaleng biskuit dari rak yang label harganya dengan jelas menampilkan `display: none;`. Rak itu sendiri tampak transparan sebagian (`opacity: 0.5;`).

"Permisi, Pak," kata Barnaby ragu-ragu. "Saya rasa Anda tidak bisa..."

"Oh, tentu saja bisa, Nak," sahut Reginald riang, tangannya menembus rak seolah-olah itu hanya hologram murahan. "Biskuit ini selalu ada di sini setiap Selasa. Sistem boleh berubah, tapi tradisi biskuit Selasa itu sakral." Reginald berhasil 'mengambil' sekaleng biskuit tak terlihat dan memasukkannya ke keranjang belanja yang juga tak terlihat.

Barnaby memutuskan bahwa kewarasannya mungkin juga sedang mengalami `display: none;`.

## Penemuan Titik Koma yang Hilang

Frustrasi dan hampir menyerah pada ide kaus kaki baru, Barnaby bersandar pada sebuah pilar besar di tengah toko. Tiba-tiba, pilar itu bergeser sedikit ke kanan. Barnaby terlonjak kaget. Dia melihat lebih dekat. Di dasar pilar, tertempel selembar kertas A4 yang dicetak terburu-buru: `Pemberitahuan: Pilar ini sementara menggunakan margin-left: auto; margin-right: auto; untuk tujuan penataan ulang layout. Mohon maaf atas ketidaknyamanannya.`

"Ini gila," desah Barnaby. Dia memperhatikan sekeliling. Semua kekacauan ini... terasa seperti... pekerjaan seorang programmer yang kurang tidur dan terlalu banyak minum kopi. Seperti dirinya sendiri pada hari Selasa setelah *deployment* besar. Dan kemudian, sebuah ingatan samar muncul. Sesuatu yang pernah dia lihat di forum pengembang web tentang bug aneh yang disebabkan oleh...

Dia bergegas kembali ke area pakaian pria, melewati bagian elektronik di mana televisi layar datar menampilkan warna solid magenta (`background-color: #FF00FF !important;`) dan pengeras suara mengeluarkan suara statis bernada tinggi (`filter: noise(100%);`). Dia menemukan Agnes sedang panik di depan terminal komputer tua yang layarnya penuh dengan baris kode berwarna-warni.

"Tidak berhasil!" seru Agnes. "Saya sudah mencoba me-*reset* semua *style*, menambahkan `!important` di mana-mana, bahkan menggunakan *selector* universal `*`! Tapi kekacauan ini terus menyebar!"

Barnaby mengintip layar. Itu adalah file CSS raksasa bernama `global_styles_final_v2_really_final_this_time.css`. Matanya menyapu kode itu, mencari sesuatu... Dan di sana, di baris 3478, di antara deklarasi untuk `font-family` dan `border-radius`, ada satu baris yang tampak tidak pada tempatnya:

`body { transform: skewX(-5deg) scale(1.01); /* Eksperimen iseng, JANGAN AKTIFKAN - AP */ }`

Masalahnya, tanda komentar penutup (`*/`) hilang. Hanya ada `/*`. Artinya, seluruh sisa *stylesheet* setelah baris itu dianggap sebagai bagian dari komentar, dan properti `transform` yang aneh itu... aktif. Seluruh 'tubuh' toko, secara harfiah, sedikit miring dan diperbesar.

"Ini dia!" seru Barnaby. "Anda lupa menutup komentar!"

Agnes membelalak. "Tidak mungkin! Saya selalu teliti dengan sintaks saya!" Dia melihat ke layar, lalu ke Barnaby, lalu kembali ke layar. Wajahnya memucat (`color: #FFFFFF; transition: color 0.5s;`). "Oh. Ya ampun."

## Menyelami Sumber Kekacauan

Memperbaiki titik koma yang hilang seharusnya mudah. Tapi ini adalah "Serba Ada dan Serba Aneh". Saat Agnes mencoba menghapus karakter `*` dan `/` yang hilang itu, keyboard-nya tiba-tiba mulai mengetik sendiri, menambahkan lebih banyak properti CSS aneh: `text-shadow: 5px 5px 10px red;`, `cursor: wait;`, `user-select: none;`.

"Dia melawan!" pekik Agnes. "Sistem tidak mau diperbaiki!"

"Mungkin ini bukan sekadar bug," kata Barnaby, tiba-tiba teringat cerita lama tentang pendiri toko, seorang programmer eksentrik yang dikabarkan menghilang ke dalam 'kode sumber' toko itu sendiri. "Mungkin... sistem ini punya kemauan sendiri?"

Agnes menatapnya seolah Barnaby baru saja menyarankan untuk menggunakan Comic Sans sebagai font utama. "Jangan mengada-ada. Itu hanya *cache* peramban yang membandel atau mungkin masalah *server-side rendering*."

Mereka menghabiskan sepuluh menit berikutnya bertarung melawan keyboard yang tampaknya dirasuki hantu programmer yang frustrasi, mencoba menyelipkan `/` sebelum properti `filter: blur(5px);` mengambil alih seluruh layar. Akhirnya, dengan manuver ketik cepat yang melibatkan tiga jari Barnaby dan penghapus pensil milik Agnes, komentar itu berhasil ditutup.

## Resolusi (Semacam)

Perlahan, tapi pasti, toko mulai kembali normal. Rak pot bunga mendarat dengan bunyi gedebuk pelan. Kaleng sup berhenti berputar. Lampu-lampu kembali bersinar normal. Bahkan Reginald Piffle tampak sedikit terkejut ketika sekaleng biskuit nyata tiba-tiba muncul di tangannya.

Agnes merapikan jasnya. "Nah, sudah saya bilang. Hanya masalah *specificity* dan sintaks minor." Dia tampak lega, meskipun sedikit gemetar.

Barnaby merasa lelah luar biasa. Dia tidak lagi peduli dengan kaus kaki. Dia hanya ingin pulang dan memastikan rumahnya tidak tiba-tiba memutuskan untuk menerapkan `display: grid;` pada perabotannya.

Saat dia berjalan keluar, dia merasakan sesuatu di sakunya. Dia merogohnya dan mengeluarkan sebuah label harga digital kecil. Label itu tidak menampilkan harga atau nama produk. Hanya tiga huruf yang berkedip pelan: `NaN`. Not a Number. Entah bagaimana, rasanya itu adalah suvenir yang paling pas dari "Serba Ada dan Serba Aneh".

---
**Illustration:** "A chaotic department store scene in the style of a whimsical cartoon. Floating shelves (`position: absolute;`), spinning soup cans (`animation: spin;`), flickering lights (`@keyframes blinky;`), and a confused man (Barnaby) looking at a price tag displaying `Error 404: Socks Not Found`. In the background, a stern woman in a suit (Agnes) consults a giant, glowing CSS rulebook, while an old man (Reginald) phases his hand through a semi-transparent shelf (`opacity: 0.5;`). The overall feeling is absurd technological mayhem."