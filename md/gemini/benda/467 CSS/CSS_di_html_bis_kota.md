# Kode Berjalan Kota Metropolis

## Prolog: Ketika Div Menolak Berbaris Rapi

Barnaby Mulia bukan sekadar pengembang web front-end. Ia adalah seorang Kustodian Kerapian Digital, seorang Pendeta Tata Letak Sempurna, seorang ksatria yang berperang melawan margin yang tidak konsisten dan padding yang serampangan. Baginya, dunia nyata hanyalah sebuah halaman HTML raksasa yang ditulis dengan buruk, sebuah DOM (Document Object Model) kosmik yang dipenuhi tag-tag usang dan aturan CSS yang saling bertabrakan seperti dua badak mabuk di lorong sempit.

Dan tidak ada elemen yang lebih menyebalkan, lebih *ngawur* dalam penataannya, selain sistem transportasi bis kota Metropolis.

"Lihat itu!" seru Barnaby pada suatu Selasa pagi yang cerah namun secara struktural kacau, menunjuk ke arah persimpangan yang tampak normal bagi mata awam. "Bis 7B itu jelas-jelas memiliki `z-index` yang lebih rendah dari Bis 3A, tapi entah bagaimana ia berhasil merender *di atasnya* saat berbelok. Ini pelanggaran fundamental terhadap *stacking context*! Seseorang perlu memeriksa properti `position`-nya, mungkin disetel ke `relative` tanpa alasan yang jelas!"

Orang di sebelahnya, seorang wanita paruh baya yang sedang asyik merajut sesuatu yang tampak seperti penutup teko teh berbentuk gurita, hanya mengangguk sopan tanpa mengalihkan pandangan dari rajutannya. Mungkin ia menganggap Barnaby sedang membahas ramalan cuaca dengan metafora yang tidak biasa. Barnaby mendengus. Orang awam tidak akan pernah mengerti. Mereka hidup dalam ketidaktahuan yang nyaman, menerima begitu saja kekacauan visual di sekitar mereka. Tapi tidak Barnaby. Ia tahu ada *kode* yang salah di suatu tempat. Dan ia bertekad untuk menemukannya.

## Investigasi Tingkat Piksel di Halte Harmoni

Misinya dimulai di Halte Harmoni, sebuah titik pusat yang seharusnya menjadi contoh tata letak yang baik (`display: flex; justify-content: center; align-items: center;`), tetapi dalam praktiknya lebih mirip sekumpulan elemen `<span>` yang dilempar secara acak ke dalam `<body>`.

Barnaby mengeluarkan alat andalannya: bukan laptop atau tablet, melainkan sebuah kaca pembesar antik milik kakeknya dan buku catatan kecil berisi kode hex warna-warna umum. Ia mulai 'menginspeksi' Bis 5C yang baru saja berhenti dengan cara yang sangat mencurigakan – terlalu dekat dengan garis kuning (`margin-left: -5px !important;` duga Barnaby).

"Hmm, warna bodinya `#FFD700`, emas standar," gumamnya sambil mencatat. "Tapi perhatikan bayangan di bawahnya. Itu bukan `box-shadow` yang rapi. Terlalu blur, `spread-radius`-nya pasti terlalu tinggi. Dan lihat tekstur pintunya! Itu jelas bukan gradien linear yang halus, lebih mirip *noise* Perlin yang diterapkan asal-asalan sebagai `background-image`."

Seorang sopir bis, Pak Kumis namanya (setidaknya begitulah tulisan di lencana namanya yang sedikit miring, atau mungkin itu properti `transform: rotate(-3deg);`), menatap Barnaby dengan curiga dari balik kemudi. "Ada yang bisa dibantu, Mas?"

"Ah, ya!" sahut Barnaby, matanya berbinar. "Saya sedang menganalisis *rendering engine* armada Anda. Bisakah Anda konfirmasi apakah sistem Anda menggunakan *hardware acceleration* untuk transisi pintu? Terasa sedikit *janky*, mungkin ada masalah dengan properti `will-change`?"

Pak Kumis mengerjap. "Transisi pintu? Maksudnya buka-tutup biasa, Mas? Ya... pakai angin kompresor, kayaknya."

Barnaby mencatat: *"Kemungkinan besar tidak ada akselerasi GPU. Performa bisa ditingkatkan dengan optimasi layer rendering."* Ini jelas lebih rumit dari yang ia duga.

Sebagai langkah putus asa, Barnaby mencoba menempelkan secarik kertas Post-it bertuliskan `overflow: visible !important;` di jendela halte, berharap itu akan 'meng-override' aturan aneh yang membuat bis kadang-kadang tampak 'memotong' penumpang yang terlalu dekat dengan pintu. Kertas itu langsung diterbangkan angin. Jelas, *specificity* aturan CSS kota ini terlalu tinggi.

## Debugging Rute 7B: Sebuah Studi Kasus Ketidaksejajaran

Fokus Barnaby kemudian beralih ke Rute 7B, bis terkenal yang perilakunya paling tidak konsisten. Kadang ia melaju cepat seperti animasi dengan `ease-in-out`, kadang tersendat seperti GIF yang *corrupt*. Dan yang paling membingungkan, ia sering berhenti di lokasi antah berantah yang jelas tidak ada dalam 'sitemap' rute resmi.

"Ini pasti masalah `position: absolute;`," hipotesis Barnaby saat ia mengikuti Bis 7B dengan sepedanya (yang ia anggap sebagai elemen `inline-block` yang gesit). "Koordinat `top` dan `left`-nya pasti dihitung secara dinamis oleh JavaScript yang buruk, mungkin ada *race condition* atau *memory leak*."

Ia menyaksikan dengan ngeri ketika Bis 7B tiba-tiba berhenti di tengah jalan layang, menyebabkan kemacetan yang merambat seperti fungsi rekursif tanpa *base case*. Sopir keluar, menggaruk kepala, lalu masuk lagi dan melanjutkan perjalanan seolah tidak terjadi apa-apa.

"Sebuah *breakpoint* yang tidak terduga!" seru Barnaby. "Atau mungkin... sebuah *event listener* global yang menangkap *event* yang salah? Mungkin sensor parkir mobil di dekatnya memicu fungsi `stopBus()` secara tidak sengaja?"

Ia mencoba mendekati sopir Bis 7B saat istirahat di terminal. Sopirnya, seorang wanita muda bernama Lusi yang tampak lelah dan memegang konsol game genggam model lama, hanya mengangkat bahu ketika ditanya tentang pemberhentian aneh itu.

"Oh, itu? Lagi coba *speedrun* level 3 game *Urban Transit Tycoon* edisi '98. Ada *glitch* kalau kita berhenti tepat di koordinat X:1024, Y:768 di peta game, bisa *skip* separuh rute. Kadang berhasil, kadang macet total kayak tadi," jelasnya santai.

Barnaby ternganga. Jadi, ini bukan *bug* CSS atau JavaScript? Ini... ini *gameplay exploit* yang diterapkan di dunia nyata? Konteksnya berubah drastis. Ini bukan masalah *rendering*, ini masalah *user behavior*!

## Pertemuan dengan Sang Arsitek (atau Mungkin Hanya Sopir Lelah)

Namun, penjelasan Lusi belum menjawab semua keanehan. Bagaimana dengan bis yang tumpang tindih di persimpangan? Atau bis yang menolak menaikkan penumpang bertopi merah?

Penyelidikan Barnaby membawanya ke kantor pusat Dinas Perhubungan Metropolis, sebuah bangunan beton brutalist yang tampak seperti `<div class="container-fluid bg-secondary text-white p-5">`. Ia berhasil mendapatkan audiensi (setelah mengisi formulir F-47B/rev.3 dalam rangkap lima dan menunggu selama durasi yang setara dengan waktu render situs web pemerintah era GeoCities) dengan Bapak Herman, Kepala Divisi Penjadwalan dan Optimalisasi Rute (atau setidaknya itulah yang tertulis di plakat mejanya yang agak miring).

Bapak Herman, seorang pria paruh baya dengan kacamata setebal dasar botol soda dan tumpukan kertas yang tingginya menyaingi Gunung Semeru di mejanya, mendengarkan teori Barnaby tentang `z-index`, `float`, dan `flexbox` dengan ekspresi yang sulit diartikan.

"Ah, ya, `z-index`," kata Pak Herman akhirnya, sambil menyesuaikan kacamatanya. "Kami memang baru menerapkan sistem prioritas baru. Berdasarkan... sebentar..." Ia mengaduk-aduk tumpukan kertas. "Ah, ini dia! Berdasarkan *Algoritma Penataan Buku Perpustakaan Sistem Dewey Decimal* yang dimodifikasi. Jadi, bis dengan nomor rute lebih rendah secara teknis memiliki 'prioritas' lebih tinggi di persimpangan tertentu, kecuali jika bis lain membawa lebih dari... hmm... 37 penumpang atau ada penumpang yang memakai topi berwarna primer. Itu aturan 3B-sub-bagian-7."

Barnaby merasa otaknya melakukan *hard reset*. Dewey Decimal? Topi berwarna primer?

"Dan... dan bagaimana dengan pemberhentian absolut yang aneh itu?" tanya Barnaby lemah.

"Oh, itu sistem GPS baru kami!" seru Pak Herman ceria. "Super canggih, buatan lokal! Kadang sinyalnya sedikit... kreatif. Kemarin ia mengira salah satu bis kami adalah kapal feri dan menyuruhnya belok ke sungai. Untung sopirnya cukup waras. Kami masih memperbaiki *bug*-nya. Mungkin ada sedikit *buffer overflow* saat menghitung lintang dan bujur secara bersamaan."

Jadi, kombinasi dari sopir yang main game jadul, sistem penjadwalan berbasis klasifikasi perpustakaan, dan GPS yang sedikit delusi. Tidak ada konspirasi CSS global. Hanya kekacauan manusiawi dan teknologi yang berlapis-lapis, seperti `<div>` bersarang yang tak berkesudahan tanpa *class* atau *ID* yang jelas.

## Epilog: Margin Auto dan Takdir yang Tak Terhindarkan

Barnaby keluar dari gedung Dinas Perhubungan dengan perasaan campur aduk. Di satu sisi, ia kecewa karena tidak menemukan *stylesheet* rahasia yang mengatur kota. Di sisi lain, ia merasa... tercerahkan. Kekacauan itu sendiri adalah sistemnya. Mungkin alam semesta tidak ditulis dengan HTML dan CSS yang rapi, melainkan dengan bahasa pemrograman esoteris yang penuh *goto* dan variabel global.

Ia tidak bisa 'memperbaiki' kode kota Metropolis. Tapi ia bisa mengubah cara ia melihatnya. Ia mulai membayangkan setiap keanehan sebagai *easter egg* yang disengaja, setiap kemacetan sebagai *loading screen* yang tak terhindarkan, setiap rute yang berubah sebagai *update patch* minor.

Dalam perjalanan pulang (kali ini naik sepeda, ia belum siap menghadapi Bis 7B lagi), ia berhenti di depan sebuah toko roti. Etalasenya tertata berantakan, roti-roti saling menempel tanpa aturan. Dulu, pemandangan seperti itu akan membuatnya ngeri. Sekarang, ia hanya tersenyum.

"Hmm," gumamnya. "Mungkin mereka hanya mencoba menerapkan `display: grid;` dengan `grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));`. Cukup berani."

Dunia mungkin tidak akan pernah menjadi `pixel-perfect`, tapi mungkin, hanya mungkin, itu tidak apa-apa. Mungkin sedikit `margin: auto;` dalam menerima ketidaksempurnaan adalah kunci untuk tidak menjadi gila di tengah *render* kehidupan yang kadang sedikit... kacau.

---
**Illustration:** "A slightly frazzled web developer wearing thick glasses, Barnaby, is on his hands and knees beside a bright yellow city bus (`#FFD700`), peering intently at the bus tire through an antique magnifying glass as if inspecting HTML code. The bus driver, Pak Kumis, with a prominent mustache and a slightly tilted name tag, looks down at him from the driver's seat with a utterly bewildered expression. In the background, another bus seems to be partially phased through a lamppost (`low z-index` issue). The overall style is quirky, cartoonish, and absurd."