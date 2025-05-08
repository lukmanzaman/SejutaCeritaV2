# Render Pagi yang Lembek

## Algoritma Sarapan yang Rumit

Barnaby Grumbles adalah seorang pria yang percaya pada presisi. Bukan presisi biasa seperti "memarkir mobil di antara garis" atau "memotong roti tawar dengan ketebalan yang sama", melainkan presisi jenis *sub-pixel*. Sebagai seorang insinyur grafika komputer terkemuka (setidaknya menurut kartu namanya sendiri, yang ia desain dengan resolusi 1200 dpi), Barnaby menghabiskan hari-harinya bergelut dengan *shader*, *polygon count*, dan *ambient occlusion*. Baginya, alam semesta adalah render kasar yang menunggu optimasi. Masalahnya, ada satu objek di dunia nyata yang menolak untuk tunduk pada logika digitalnya: semangkuk bubur ayam dari warung Pak Dodo.

Bubur Pak Dodo bukanlah sekadar makanan; itu adalah anomali fisika fluida, sebuah mahakarya tekstural yang membuat algoritma *particle system* paling canggih pun terlihat seperti simulasi pasir tumpah yang dibuat anak TK. Kilauan butiran beras yang setengah hancur, cara kuah kaldu kuning menangkap cahaya pagi, pergerakan viskositas yang tampak menentang hukum Stokes – semuanya menjerit "tidak mungkin direplikasi!" kepada Barnaby setiap pagi saat ia mencoba sarapan sambil menganalisis.

"Pak Dodo," Barnaby pernah bertanya suatu pagi, sambil mengarahkan sendoknya seperti probe ilmiah, "Apakah Anda menggunakan model pencahayaan *Phong* atau *Blinn-Phong* untuk kilauan ini? Ada sedikit *specular highlight* yang menarik di gumpalan beras sebelah sana."

Pak Dodo, seorang pria berperawakan gempal dengan senyum yang tampak permanen terpatri di wajahnya, hanya terkekeh. "Oh, itu? Itu cuma... bubur, Nak Barnaby. Dikasih kaldu ayam kampung asli."

"Tapi bagaimana Anda mencapai *subsurface scattering* seperti ini pada potongan ayamnya?" desak Barnaby, mengabaikan jawaban sederhana itu. "Cahayanya menembus sedikit ke dalam daging, memberikan kesan lembut yang realistis. Apakah ayamnya di-*render* terpisah lalu di-*composite* ke dalam *scene* bubur?"

"Ayamnya direbus, Nak. Sampai empuk," jawab Pak Dodo sabar, sambil menuangkan kecap manis dengan gerakan yang menurut Barnaby memiliki *easing curve* yang mencurigakan mulusnya.

Ini tidak masuk akal. Barnaby yakin ada sesuatu yang lebih. Sesuatu yang... terkomputasi.

## Investigasi Viskositas Tinggi

Frustrasi karena simulasi buburnya di komputer selalu berakhir seperti lem kanji atau, lebih buruk lagi, sup encer bertekstur aneh, Barnaby memutuskan untuk mengambil tindakan drastis. Dia mulai membawa peralatan. Awalnya hanya *colorimeter* saku untuk mengukur spektrum warna kuah secara akurat (RGB: 245, 220, 115, dengan sedikit variasi tergantung sudut pandang dan tingkat kekeruhan lokal). Kemudian, ia mulai membawa viskometer portabel yang diselundupkan dari lab fisika universitas terdekat.

"Permisi, Pak Dodo," katanya suatu Selasa pagi, sambil mencelupkan alat itu ke mangkuknya dengan hati-hati. "Saya hanya perlu data *rheologi* dasar. Apakah ini fluida *shear-thinning* atau *shear-thickening*? Hasil pembacaan saya agak tidak konsisten."

Pelanggan lain mulai menatap. Pak Dodo hanya tersenyum lebih lebar. "Kalau diaduk terus jadi lebih encer, Nak. Kalau didiamkan, ya mengental lagi."

"Ah! Pseudo-plastisitas!" seru Barnaby, mencatat dengan cepat di tabletnya. "Tapi tingkat pemulihan *thixotropic*-nya luar biasa cepat! Bagaimana Anda mengontrol parameter ini? Apakah ada aditif *rheology modifier* berbasis silika koloidal tersembunyi?"

Pak Dodo mengelap meja. "Mungkin karena pakai beras pilihan, Nak."

Barnaby mendengus. Beras pilihan. Jawaban yang terlalu analog untuk masalah digital yang jelas. Dia mulai mencurigai sesuatu yang lebih canggih. Mungkinkah Pak Dodo adalah seorang jenius komputasi yang menyamar? Seorang *render farmer* bawah tanah yang menggunakan bubur sebagai *front-end* bisnisnya? Mungkin panci besar di belakang itu bukan untuk memasak, tapi rumah bagi *cluster supercomputer* yang didinginkan oleh kaldu ayam? Teori-teori itu mulai berputar di kepalanya seperti adukan bubur yang terlalu bersemangat.

Petunjuk palsu (atau setidaknya, Barnaby *yakin* itu petunjuk) semakin banyak. Suatu hari, ia melihat kilatan aneh di dasar mangkuk – hampir seperti *pixel* mati. Di hari lain, ia bersumpah mendengar suara *fan* komputer samar dari arah dapur, meskipun Pak Dodo bersikeras itu hanya kipas angin tua. Kecurigaannya memuncak ketika ia mencoba memotret bubur dengan kamera berdefinisi tinggi, hanya untuk menemukan bahwa *moire pattern* aneh muncul pada tekstur ayam suwir, seolah-olah itu adalah proyeksi dari layar beresolusi rendah.

"Ini pasti semacam *augmented reality* tingkat lanjut!" gumam Barnaby pada dirinya sendiri. "Bubur ini tidak nyata! Ini adalah proyeksi fotorealistik!"

## Pembongkaran Panci Besar

Malam itu, didorong oleh kafein dan keyakinan bahwa ia berada di ambang penemuan teknologi kuliner terbesar abad ini, Barnaby melakukan hal yang tak terpikirkan: ia menyelinap ke warung Pak Dodo setelah tutup. Dengan peralatan membobol kunci yang ia pelajari dari tutorial online (yang ironisnya, memiliki grafis instruksi yang buruk), ia berhasil masuk ke dapur remang-remang itu.

Di sana, di tengah ruangan, berdiri panci raksasa itu. Tidak ada kabel fiber optik, tidak ada lampu LED berkedip, tidak ada *liquid cooling system* yang berdengung. Hanya sebuah panci aluminium besar, sedikit penyok di sana-sini, dengan sisa-sisa bubur kemarin yang mengering di tepinya.

"Tidak mungkin..." bisik Barnaby, kekecewaan mulai merayapinya seperti lapisan kanji dingin.

"Mencari sesuatu, Nak Barnaby?"

Barnaby melonjak kaget. Pak Dodo berdiri di ambang pintu dapur, memegang senter dengan tatapan bingung, bukan marah.

Tertangkap basah, Barnaby memutuskan untuk jujur – atau setidaknya, versi jujurnya yang sudah terdistorsi oleh *shader* dan *polygon*. "Pak Dodo, saya tahu rahasia Anda! Bubur ini... ini adalah simulasi! Di mana *server farm*-nya? Bagaimana Anda bisa mencapai *real-time ray tracing* pada kuah dengan *refraction index* serendah ini tanpa *hardware* khusus?"

Pak Dodo mengerjap beberapa kali. "Nak... ini cuma dapur. Dan itu panci bubur."

"Tapi teksturnya! Viskositasnya! *Specular highlight*-nya! Tidak mungkin ini dibuat hanya dengan beras dan ayam!" protes Barnaby, hampir putus asa.

Pak Dodo menghela napas panjang, lalu berjalan ke arah panci. "Rahasia, ya? Baiklah. Rahasianya adalah..." Ia berhenti sejenak, membangun suspense yang bahkan Barnaby hargai dari sudut pandang naratif. "...saya ini agak rabun, Nak."

Barnaby terdiam. "...Rabun?"

"Iya. Kadang kalau menuang air, suka kelebihan sedikit. Kadang lupa sudah diaduk berapa lama. Jadi, setiap hari buburnya ya... sedikit beda," Pak Dodo menjelaskan sambil tersenyum malu-malu. "Kadang pas kentalnya, kadang agak encer. Kadang ayamnya empuk sekali, kadang agak alot. Mungkin itu yang bikin Nak Barnaby bingung?"

Dunia Barnaby runtuh. Bukan karena konspirasi teknologi canggih, bukan karena algoritma rahasia, tapi karena... rabun? Ketidaksempurnaan acak yang dihasilkan oleh keterbatasan manusia? Variasi tak terduga yang justru menciptakan ilusi kompleksitas yang ia coba kejar dengan *teraflop* komputasi?

Kesadaran itu menerpanya seperti *buffer overflow*. Semua analisisnya, semua teorinya, semua kecurigaannya terhadap *rendering* tingkat tinggi – semuanya hanyalah interpretasi otaknya yang terlalu terprogram pada presisi digital, mencoba menemukan pola kompleks dalam keacakan sederhana. Narator di kepalanya sendiri telah menyesatkannya.

## Epilog dalam Mangkuk

Barnaby tidak pernah lagi mencoba mereplikasi bubur Pak Dodo di komputernya. Ia malah menjadi pelanggan paling setia. Setiap pagi, ia duduk di sudut warung, menikmati semangkuk bubur yang teksturnya selalu sedikit mengejutkan, sebuah pengingat yang lezat bahwa tidak semua hal di dunia perlu di-*render* dengan sempurna untuk menjadi luar biasa. Kadang-kadang, ia masih membawa *colorimeter*-nya, tapi lebih untuk iseng daripada analisis serius. Ia bahkan mulai menghargai *moire pattern* aneh pada ayam suwir – mungkin itu hanya cara alam semesta memberitahunya untuk berhenti melihat terlalu dekat dan mulai menikmati sarapannya. Proyek berikutnya? Mungkin simulasi realistis remah kerupuk yang jatuh ke kuah. Itu pasti tantangan *physics engine* yang menarik.

---
**Illustration:** "A frantic-looking computer programmer wearing high-tech goggles poking a complex scientific instrument into a simple bowl of chicken porridge held by a kindly, smiling, slightly bewildered old street vendor in a humble food stall setting. Floating around the programmer's head are glowing wireframe models and mathematical formulas related to fluid dynamics, contrasting sharply with the mundane reality of the porridge."