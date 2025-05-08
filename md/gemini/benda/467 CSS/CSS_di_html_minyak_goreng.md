# Pergulatan Gaya Elemen Kuliner

## Ketika Kode Bertemu Kolesterol

Agus Purnomo bukanlah koki. Ini adalah fakta fundamental alam semesta yang sama pastinya dengan hukum gravitasi atau kecenderungan kaus kaki untuk menghilang secara misterius di mesin cuci. Agus adalah seorang *web developer*, seorang arsitek dunia maya yang hari-harinya dihabiskan untuk bergulat dengan tag `<div>`, properti `flexbox`, dan mimpi buruk abadi yang dikenal sebagai kompatibilitas lintas-peramban. Namun, pada hari Selasa yang naas itu, Agus memutuskan untuk menantang takdir dan menggoreng tempeh.

Masalahnya dimulai bukan dengan tempeh, yang sejujurnya cukup kooperatif dan tidak banyak tingkah, melainkan dengan elemen cair berwarna keemasan yang mendesis mengancam di dalam wajan: minyak goreng. Bagi orang normal, minyak goreng adalah medium untuk memasak. Bagi Agus, minyak goreng adalah sebuah elemen DOM¹ yang perilakunya sangat tidak bisa diprediksi dan, terus terang saja, melanggar setiap aturan tata letak yang pernah ia pelajari.

"Ini tidak benar," gumam Agus sambil memicingkan mata ke arah wajan. Kacamata tebalnya sedikit melorot. "Lihat percikannya? `padding`-nya terlalu besar. Seharusnya ada `margin` yang cukup antara gelembung dan tepi wajan, tapi ini... ini kacau. Seperti `div` tanpa `overflow: hidden`."

Bu Siti, pemilik indekos tempat Agus menyewa kamar sempit yang lebih mirip lemari server daripada tempat tinggal manusia, kebetulan lewat. Aroma minyak panas yang berpadu dengan nada frustrasi teknis menarik perhatiannya.

"Ada apa, Mas Agus? Kok kayak lagi debat sama wajan?" tanya Bu Siti, membawa aroma campuran antara bedak bayi dan bawang goreng.

"Minyaknya, Bu! Lihat ini!" Agus menunjuk dengan spatula seolah sedang mengidentifikasi *bug* kritis. "Dia tidak menghormati *box model* wajan sama sekali. Harusnya panasnya terdistribusi rata, seperti *gradient* yang halus, tapi ini lebih mirip `background-repeat: repeat-x` yang serampangan. Dan `z-index`-nya... jangan tanya soal `z-index`-nya. Tempehnya tenggelam begitu saja tanpa perlawanan!"

Bu Siti mengerjap. "Mungkin apinya kegedean, Mas?"

"Bukan apinya, Bu! Ini masalah *rendering engine* minyaknya! Saya curiga ada konflik *stylesheet*. Mungkin minyak ini punya *user agent stylesheet* bawaan yang bentrok dengan properti `material` wajan ini. Wajan ini kan... agak tua. Mungkin tidak *support* HTML5?"

"Ini wajan warisan simbah saya, Mas. Sudah *support* bikin gudeg sama opor ayam dari zaman Belanda."

"Ah, itu dia!" seru Agus. "Teknologi lawas! Pasti ada isu kompatibilitas. Mungkin minyak ini hanya *render* optimal di wajan dengan `border-radius` minimal 5px dan dukungan penuh untuk `box-shadow`." Ia menghela napas. "Saya harus cek dokumentasinya."

Agus meninggalkan wajan yang terus mendesiskan protesnya dan bergegas ke kamarnya, kembali beberapa saat kemudian membawa laptop yang layarnya penuh dengan baris kode berwarna-warni dan sebuah buku tebal berjudul "Standar Internasional Minyak Goreng Nabati Edisi CSS3". Bu Siti hanya bisa menggelengkan kepala dan bergumam tentang anak muda zaman sekarang yang lebih paham kode daripada resep bumbu dasar.

## Debugging Dunia Nyata

"Menurut spesifikasi," Agus membaca dari layar laptopnya, sesekali melirik ke arah wajan seolah sedang melakukan *live debugging*, "Minyak jenis 'Sawit Emas Murni 2.0' ini punya properti `viscosity` bawaan sekitar `15 poise` pada suhu kamar, dengan `transition: viscosity 0.5s ease-in-out` saat dipanaskan. Tapi yang saya lihat di sini... perilakunya lebih mirip `position: absolute` tanpa *parent container* yang jelas. Dia melayang dan muncrat ke mana-mana!"

Ia mengetik dengan cepat. "Mari kita coba *override* gayanya. Mungkin perlu deklarasi `!important`?"

Bu Siti menyela, "Mas, coba tambahin bawang putih geprek sedikit. Biasanya bikin minyak lebih tenang."

"Bawang putih? Itu kan... *content*, Bu. Menambah *content* tidak akan memperbaiki masalah *layout*. Kecuali... kecuali bawang putih itu berfungsi sebagai *clearfix hack*?" Mata Agus berbinar sejenak dengan kemungkinan absurd itu, sebelum kembali menggeleng. "Tidak, tidak mungkin. Itu melanggar Prinsip Pemisahan Konten dan Presentasi."

Dia kembali menatap wajan. Tempeh yang malang kini tampak sedikit gosong di satu sisi dan pucat pasi di sisi lain, sebuah metafora visual yang sempurna untuk proyek web yang tenggat waktunya sudah lewat.

"Mungkin masalahnya di *float*?" gumam Agus. "Gelembung-gelembung ini... mereka tidak `float: left` atau `right` dengan benar. Mereka menumpuk secara vertikal seperti elemen *block* tanpa `display: inline-block`."

Frustrasi, Agus mencoba solusi terakhir yang paling sering ia gunakan saat menghadapi *bug* CSS yang membandel: ia mematikan kompor (menghentikan *rendering process*), menunggu beberapa saat, lalu menyalakannya lagi. Anehnya, minyak tampak sedikit lebih tenang, meskipun Agus yakin ini lebih karena intervensi termodinamika daripada *cache refresh*.

Dia dengan hati-hati memasukkan potongan tempeh kedua. Kali ini, ia mencoba pendekatan berbeda. Sebelum memasukkannya, ia membisikkan sesuatu pada tempeh itu, seolah memberikan instruksi *inline style*.

"Baiklah, Tempeh," katanya lirih. "Dengarkan baik-baik. `vertical-align: middle; clear: both; display: block; margin: 0 auto;` Mengerti?"

Tempeh itu, tentu saja, tidak menjawab. Ia hanya meluncur masuk ke dalam minyak panas dengan suara desisan yang sama. Ajaibnya, kali ini percikannya sedikit berkurang, dan tempeh tampak mengapung lebih stabil.

"Berhasil!" pekik Agus, nyaris menumpahkan kopinya yang sudah dingin. "Ternyata masalahnya di *element styling*-nya tempeh, bukan minyaknya! Minyaknya hanya merespons properti elemen yang dimasukkan!"

Bu Siti menatapnya dengan campuran antara iba dan kebingungan total. "Jadi... sudah bisa dimakan, Mas?"

Agus mengangkat tempeh yang kini berwarna cokelat keemasan—agak terlalu gelap di beberapa tempat, memang—dengan bangga seorang *developer* yang baru saja menaklukkan Internet Explorer 6.

"Secara teknis, Bu," jawabnya sambil meneliti hasil karyanya dengan kritis, "Render-nya mungkin belum sempurna, masih ada sedikit *pixelation* di tepinya. Tapi setidaknya, *layout*-nya sudah *valid*."

Bu Siti hanya tersenyum tipis. Setidaknya, dapurnya tidak terbakar hari ini. Dan mungkin, hanya mungkin, suatu hari nanti Mas Agus akan belajar bahwa solusi untuk minyak yang terlalu panas terkadang memang sesederhana mengecilkan api, bukan menulis ulang *stylesheet* alam semesta.

---
**Illustration:** "A frantic web developer wearing thick glasses and a chef's apron, intensely inspecting sizzling cooking oil in a pan with a laptop open next to the stove displaying CSS code. The oil splashes erratically, visually represented as messy, overlapping `<div>` boxes with incorrect `padding` and `margin`. A confused elderly lady stands nearby, holding a garlic clove as if offering a mystical solution. The scene is brightly lit and absurdly chaotic."