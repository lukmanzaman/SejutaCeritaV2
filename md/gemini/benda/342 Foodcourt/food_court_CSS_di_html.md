# Warung Kode Santap Siang

## Prolog Bukan Prolog

Barnaby Gulch memasuki area pujasera yang megah—atau setidaknya, begitulah brosurnya mendeskripsikan "Plaza Pangan Sentosa"—dengan satu tujuan mulia: menaklukkan rasa lapar yang telah menggerogoti perutnya sejak rapat anggaran pagi tadi, rapat yang ironisnya membahas pemotongan anggaran untuk konsumsi rapat. Ia mendambakan sesuatu yang sederhana, mungkin roti lapis keju panggang dengan ekstra acar mentimun, sebuah puncak pencapaian kuliner bagi seseorang yang menganggap membuka kaleng sarden sebagai 'memasak'.

Namun, Plaza Pangan Sentosa bukanlah pujasera biasa. Barnaby segera menyadari hal ini ketika meja yang tadi ia incar di sudut ruangan tiba-tiba meluncur dengan anggun ke tengah, bertabrakan pelan dengan pot tanaman pakis yang tampak sama terkejutnya. Papan nama gerai "Soto Surga Dunia" berkedip-kedip sebelum berubah menjadi "Mie Ayam Akhirat", lalu kembali lagi. Ada aura ketidakteraturan yang terstruktur di tempat ini, seolah-olah seorang desainer interior yang terlalu banyak minum kopi diberi kebebasan penuh dengan anggaran tak terbatas dan pemahaman yang sangat terbatas tentang fisika dasar.

"Permisi," Barnaby mencoba bertanya pada seorang wanita berseragam ketat yang sedang menatap tajam pada sebuah tablet, seolah-olah tablet itu baru saja menghina ibunya. "Apakah... mejanya memang suka jalan-jalan?"

Wanita itu, yang lencana namanya bertuliskan "Agnes P. - Koordinator Alur Spasial", mendongak dengan tatapan yang bisa membekukan lahar. "Itu bukan 'jalan-jalan', Pak. Itu adalah implementasi dari properti `position: relative;` dengan penyesuaian `margin: auto;` dinamis berdasarkan kepadatan pengunjung. Semuanya ada di dalam *Style Guide* Operasional Pujasera, Bab 3, Sub-bagian 12b."

Barnaby mengerjap. "Maaf, *Style Guide*?"

"Tentu saja," sahut Agnes, kembali menatap tabletnya. "Bagaimana lagi kita bisa memastikan pengalaman bersantap yang optimal dan terstruktur secara visual tanpa Cascading Style Sheets yang tepat?"

## Navigasi Menu dan Perang Selector

Barnaby memutuskan untuk mengabaikan meja nomaden dan langsung menuju konter terdekat, "Warung Nasi Nusantara", yang tampak paling tidak mungkin untuk tiba-tiba melakukan transformasi kuantum. Di belakang konter, seorang pria berkumis lebat sedang mengutak-atik terminal kasir yang layarnya menampilkan baris-baris kode hijau yang membingungkan.

"Saya mau nasi rendang," kata Barnaby dengan hati-hati.

Pria berkumis, Pak Bejo namanya menurut lencana yang disematkan miring, menghela napas panjang. "Ah, `id='rendang-special'` ya? Maaf, Pak. Ada konflik *selector specificity*. Aturan `#promo-hari-senin .menu-utama` menimpa `div.daftar-lauk > span.item-populer`. Jadi, secara teknis, rendang kami sekarang `display: none;`."

"Jadi... tidak ada?" tanya Barnaby, perutnya mulai mengeluarkan protes yang lebih vokal.

"Bukan tidak ada," koreksi Pak Bejo sabar, seolah menjelaskan teori relativitas pada seekor hamster. "Hanya saja *rendered visibility*-nya terpengaruh oleh *cascade*. Mungkin Bapak bisa coba `ayam-bakar-madu`? *Selector*-nya lebih sederhana, `.lauk-umum.tersedia`, kemungkinan konfliknya kecil."

Barnaby merasa otaknya mulai meleleh. Ia hanya ingin makan siang, bukan melakukan *debugging* pada sistem menu sebuah warung nasi. Ia melirik ke gerai sebelah, "Burger Barokah", berharap menemukan keselamatan dalam bentuk patty daging sapi yang sederhana. Namun, antreannya tampak aneh. Orang-orang tidak berdiri dalam garis lurus, melainkan mengambang secara acak di area depan konter, sesekali saling bertabrakan pelan.

"Jangan hiraukan mereka," bisik seorang wanita di sebelahnya, yang sedang berusaha memesan kentang goreng melalui mikrofon yang terhubung ke laptop tua. "Itu efek `float: left;` pada elemen `.antrean-pelanggan` tanpa *clearfix* yang benar. Manajernya bilang itu 'menambah dinamika ruang', saya bilang itu mimpi buruk ergonomis."

## Insiden Dinding dan Titik Koma yang Hilang

Merasa putus asa dan semakin lapar, Barnaby bersandar pada dinding terdekat, merenungkan nasibnya. Haruskah ia menyerah dan kembali ke kantor untuk mengunyah biskuit gandum sisa kemarin? Saat itulah sikunya tanpa sengaja menekan sebuah ubin dinding yang sedikit longgar. Alih-alih suara debu berjatuhan yang ia harapkan, terdengar bunyi 'klik' lembut, dan sebagian dinding bergeser ke samping, memperlihatkan layar sentuh besar yang menampilkan... ya, ribuan baris kode CSS.

Di bagian atas layar, tertulis: `/* MAIN_STYLESHEET_PLAZA_PANGAN_SENTOSA_v3.1.4_DO_NOT_EDIT_AGNES!!! */`.

Agnes si Koordinator Alur Spasial tiba-tiba muncul di sampingnya, wajahnya memerah karena panik. "Jangan disentuh! Itu *Core Layout Engine*!"

Tetapi Barnaby, didorong oleh rasa lapar dan rasa ingin tahu yang berbahaya, sudah melihatnya. Di antara lautan kurung kurawal, titik koma, dan nama-nama properti yang aneh, matanya menangkap sesuatu di bagian yang mengatur tata letak umum (`body, html`): `padding-bottom: 500pxx;`. Dua 'x'. Sebuah kesalahan ketik sederhana namun berpotensi menimbulkan kekacauan spasial yang luar biasa.

"Ini," gumam Barnaby, menunjuk ke layar. "Seharusnya hanya satu 'x', kan?"

Agnes menyipitkan mata. "Mustahil! Saya sudah memeriksanya tiga kali! Fungsi *linting* otomatis..."

Sebelum Agnes bisa menyelesaikan kalimatnya tentang keandalan perangkat lunak otomatis, Barnaby, dengan keberanian yang lahir dari perut kosong, menyentuh layar, menghapus satu 'x' yang berlebih, dan menekan tombol 'Simpan Perubahan' virtual yang berkedip menggoda.

Sesaat, tidak terjadi apa-apa. Lalu, terdengar serangkaian bunyi 'klik', 'wusss', dan 'plop' yang memuaskan dari seluruh penjuru pujasera. Meja-meja meluncur kembali ke posisi yang tampak logis. Antrean di "Burger Barokah" membentuk garis lurus yang rapi. Papan nama "Soto Surga Dunia" berhenti berkedip dan menetap dengan tenang. Bahkan pot tanaman pakis tampak lebih tegak.

Pak Bejo dari "Warung Nasi Nusantara" tiba-tiba berseru, "Rendangnya kembali terlihat! `display: block;`! Terima kasih, Dewa *Refactoring*!"

## Akhir yang Bisa Dimakan

Agnes menatap Barnaby, lalu ke tabletnya, lalu ke sekeliling pujasera yang kini tampak... normal. Sangat normal. Hampir membosankan. Ekspresinya berubah dari panik menjadi kebingungan, lalu menjadi semacam penghargaan yang enggan.

"Bagaimana... bagaimana Anda tahu?" tanyanya pelan.

"Saya pernah salah ketik saat mengatur *margin* di blog resep kucing saya," jawab Barnaby jujur. "Hasilnya tidak separah ini, tapi cukup membuat semua gambar kucing jadi miring."

Agnes terdiam sejenak, memproses informasi itu. "Baiklah," katanya akhirnya. "Sebagai ucapan terima kasih karena telah melakukan *hotfix* tanpa otorisasi pada infrastruktur inti kami... apa yang Anda inginkan?"

Barnaby tersenyum, senyum pertama yang tulus hari itu. "Satu roti lapis keju panggang. `z-index: 9999;`, kalau bisa. Saya tidak mau lauk lain tiba-tiba muncul di atasnya."

Agnes mengangguk serius, mengetikkan sesuatu di tabletnya. "Pesanan diterima. `element: roti-lapis; attributes: { keju: 'cheddar', panggang: 'true', acar: 'ekstra' }; position: absolute; top: 0; left: 0; z-index: 9999; /* Permintaan Prioritas Pelanggan */`."

Beberapa menit kemudian, roti lapis itu tiba, disajikan di atas piring persegi minimalis. Rasanya? Biasa saja. Tapi bagi Barnaby, setelah melewati kekacauan CSS di dunia nyata, rasanya seperti hidangan para dewa. Setidaknya, piringnya tidak mencoba melayang pergi.

---
**Illustration:** "A chaotic food court scene where tables are sliding around, people are floating randomly in a queue line labeled '.antrean-pelanggan { float: left; }', and a man in a cheap suit is desperately pointing at a flickering digital menu displaying CSS code like 'display: none;', while a stern woman in uniform glares at a tablet showing error messages. In the background, a loose wall tile reveals a glowing screen filled with CSS code, with a visible typo 'padding-bottom: 500pxx;' highlighted."