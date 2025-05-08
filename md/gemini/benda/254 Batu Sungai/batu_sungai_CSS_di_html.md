# Perkara Estetika Bebatuan Digital

## Sebuah Benda Keras dan Masalah Lunak

Budi menatap layar komputernya dengan intensitas yang biasanya hanya diperuntukkan bagi dua hal: kode yang menolak untuk bekerja dan sisa potongan pizza terakhir di dalam kotak. Kali ini, masalahnya adalah yang pertama, diperparah oleh kehadiran objek ketiga di mejanya: sebuah batu sungai. Bukan sembarang batu, tentu saja. Batu ini memiliki bentuk lonjong yang anehnya simetris, permukaan halus berbintik abu-abu dan krem, dan yang paling penting, memancarkan aura samar-samar ketidaksetujuan setiap kali Budi mencoba menerapkan properti `border-radius` pada tombol "Beli Sekarang" di situs web kliennya, Pak Harjo.

Pak Harjo, pemilik toko online "Serba Ada Tapi Kebanyakan Tidak Ada", adalah tipe klien yang berkomunikasi melalui serangkaian instruksi samar seperti "buat lebih *pop*", "tambahkan sedikit *zing*", dan favorit Budi, "pokoknya kelihatan mahal, tapi jangan terlalu mahal". Menerjemahkan ini ke dalam Cascading Style Sheets (CSS) adalah seni tersendiri, seni yang kini tampaknya diganggu oleh sebongkah sedimen fluvial.

Batu itu ditemukan Budi beberapa hari lalu di tepi sungai belakang kompleks apartemennya, saat ia mencoba melarikan diri sejenak dari tirani `{display: flex; justify-content: center; align-items: center;}`. Batu itu tampak tenang dan solid, kontras yang menyenangkan dari dunia digital yang cair dan seringkali menyebalkan. Budi membawanya pulang, berpikir batu itu akan menjadi pemberat kertas yang berkarakter. Ia salah besar. Batu itu ternyata lebih tertarik pada *styling* daripada *stacking*.

## Interaksi Granit dan Gradien

Keanehan dimulai secara halus. Ketika Budi mengubah warna latar belakang header dari `#F8F8F8` menjadi `#FFFFFF` (atas permintaan Pak Harjo yang tiba-tiba merasa `#F8F8F8` kurang "bersih"), Budi bersumpah melihat kilatan samar di permukaan batu. Ia mengabaikannya sebagai efek mata lelah akibat terlalu lama menatap layar 27 inci dengan tingkat kecerahan maksimal.

Namun, ketika ia mencoba menyesuaikan `padding` pada deskripsi produk (Pak Harjo ingin teksnya "lebih bernapas, seperti yoga"), batu itu bergetar sedikit. Bukan getaran gempa bumi, lebih seperti dengungan ponsel dalam mode senyap yang diletakkan di atas tumpukan dokumen pajak yang belum diurus. Budi mengangkat batu itu, memeriksanya. Dingin, padat, tidak ada baterai, tidak ada port USB. Hanya batu. Batu yang jelas-jelas punya opini tentang *whitespace*.

"Oke, ini aneh," gumam Budi. Iseng, ia mengetik properti CSS yang sama sekali tidak masuk akal pada elemen `<body>`: `stone-opinion: approve;`. Tentu saja, *browser inspector* memberinya pesan error. Tapi batu itu? Batu itu tampak sedikit lebih hangat di tangannya.

Situasi memuncak ketika Pak Harjo mengirim email darurat pukul 2 pagi dengan subjek: "TOMBOLNYA KURANG BULAT!!! PENTING SEKALI!!!". Dengan mata setengah terpejam dan kafein sebagai satu-satunya bahan bakar, Budi mulai bermain-main lagi dengan `border-radius`. Awalnya `5px`. Batu itu diam. `10px`. Sedikit getaran. `15px`. Batu mulai terasa hangat. `20px`. Batu itu sekarang memancarkan cahaya redup, seperti kunang-kunang yang kelebihan gula. Penasaran, Budi menaikkannya menjadi `50%`, menciptakan tombol yang sempurna bulat. Batu itu bersinar terang sejenak, lalu kembali normal, meninggalkan sensasi dingin yang aneh di udara. Di layar, tombol "Beli Sekarang" kini berbentuk oval sempurna, persis seperti bentuk batu itu sendiri.

"Tidak mungkin," desis Budi. Ia mencoba mengubah nilai `border-radius` kembali ke `10px`. Batu itu kembali bergetar pelan, dan tombol di layar meregang sedikit, seolah enggan.

## Algoritma Aluvial dan Artefak Antarmuka

Selama beberapa hari berikutnya, Budi melakukan serangkaian eksperimen terkontrol. Menggosok batu dengan kain mikrofiber membuat semua elemen `box-shadow` di situs menjadi lebih halus. Mengetuk batu dengan pensil menambahkan `border: 1px dotted black;` pada semua gambar. Yang paling mengkhawatirkan, ketika ia secara tidak sengaja menjatuhkan batu itu dari meja, seluruh *layout* situs web Pak Harjo runtuh menjadi tumpukan elemen yang tidak teratur, seolah-olah seseorang telah menerapkan `position: absolute;` pada semuanya tanpa koordinat. Butuh waktu tiga jam dan menempatkan kembali batu itu dengan hati-hati di posisi semula (yang ditandainya dengan selotip di atas meja) untuk memperbaikinya.

Budi mulai curiga. Ini bukan sekadar batu. Ini adalah *hardware interface* paling tidak intuitif yang pernah ada. Tapi untuk apa? Dan bagaimana?

Jawabannya datang dari sumber yang tidak terduga: artikel blog obskur tentang sejarah pemasangan kabel fiber optik di daerahnya. Artikel itu menyebutkan sebuah insiden aneh pada awal tahun 2000-an, di mana sebuah subkontraktor yang terkenal eksentrik dan sangat percaya pada feng shui, secara keliru mengubur beberapa bundel kabel *backbone* internet *tepat di bawah* dasar sungai, alih-alih menggunakan jalur pipa yang sudah ditentukan. Kontraktor itu berargumen bahwa "aliran data harus selaras dengan aliran air untuk harmoni digital". Ia dipecat, tentu saja, tetapi kabel-kabel itu terlalu mahal untuk digali kembali.

"Jadi," Budi bergumam pada batu itu, yang kini diletakkannya di atas alas beludru kecil, "kau semacam... *natural CSS preprocessor* yang terhubung ke jaringan global melalui kabel fiber optik yang dipasang oleh seorang ahli feng shui gila?"

Batu itu tidak menjawab, tetapi Budi merasa ada getaran persetujuan yang sangat halus. Atau mungkin itu hanya perutnya yang keroncongan.

## Properti Pamungkas

Kini Budi memiliki dilema. Di satu sisi, ia memiliki kendali CSS paling unik di dunia. Ia bisa saja membuat situs web paling 'organik' dan 'mengalir' yang pernah ada, hanya dengan memanipulasi sebuah batu. Di sisi lain, kliennya adalah Pak Harjo, yang baru saja mengirim email lagi: "Budi, saya pikir situsnya perlu sedikit... *kerikil*. Bisa tambahkan tekstur kerikil di latar belakang?"

Budi menatap batu di depannya. Ia menatap layar komputernya. Lalu ia mendapatkan ide cemerlang sekaligus mengerikan. Dengan jari gemetar, ia membuka *stylesheet* utama situs Pak Harjo dan mengetik sebuah *selector* baru:

`#the-river-stone {`
`  display: none;`
`}`

Sebelum ia sempat menekan Enter, batu di atas meja mulai bergetar hebat. Layar komputernya berkedip-kedip liar. Lampu di kamarnya meredup. Dari luar jendela terdengar suara gemuruh samar, seperti ribuan modem *dial-up* mencoba terhubung secara bersamaan.

Budi buru-buru menghapus kode itu. Getaran berhenti. Layar kembali normal. Batu itu kini terasa sangat dingin.

"Oke, oke," kata Budi pada batu itu. "Aku mengerti. Kau tidak suka disembunyikan. Bagaimana kalau `opacity: 0.8;`?"

Batu itu tetap diam. Mungkin itu artinya setuju. Atau mungkin ia hanya batu biasa yang kebetulan berada di tempat yang salah pada waktu yang salah, di atas meja seorang programmer yang terlalu banyak minum kopi dan terlalu sedikit tidur. Budi memutuskan untuk tidak memikirkannya lebih jauh. Ia hanya perlu menambahkan tekstur kerikil itu. Mungkin ia bisa memfoto batu ini dan menjadikannya *background-image*. Itu pasti akan membuatnya senang.

---
**Illustration:** "A frantic web developer staring wide-eyed at a smooth river stone sitting on his desk, the stone is faintly glowing. His computer screen behind him shows a chaotic mess of CSS code and bizarrely distorted website elements (like oval buttons and misaligned text). A fiber optic cable absurdly snakes out from under the stone and plugs into the wall socket."