# Kode Sumber Kolam Koi

## Proyek Pribadi Seorang Programmer Perfeksionis

Budi Santoso adalah seorang programmer web yang hidup dalam dunia piksel sempurna dan tag HTML yang tertata rapi. Baginya, kekacauan adalah musuh bebuyutan, dan kode yang tidak efisien adalah kejahatan terhadap kemanusiaan digital. Rumahnya, sebuah peninggalan sederhana dari kakeknya yang seorang pembudidaya ikan legendaris (legendaris setidaknya di tiga RT sekitar), berdiri anggun di tepi sebuah kolam ikan yang luasnya cukup untuk membuat angsa berpikir dua kali sebelum mendarat. Kolam ini, beserta isinya yang licin dan berlendir, adalah satu-satunya elemen dalam hidup Budi yang menolak untuk diatur dengan perintah `<div>` atau properti `margin: auto;`.

Suatu pagi, setelah begadang semalaman mencoba menengahkan perang saudara antara dua *framework* JavaScript yang berbeda pendapat tentang cara terbaik untuk membuat tombol berputar, Budi membaca sebuah artikel daring berjudul "Prinsip Desain Universal: Terapkan Kerapian Kode pada Kekacauan Hidup Anda!". Artikel itu, yang ditulis oleh seorang *guru lifestyle* yang mungkin lebih banyak menghabiskan waktu memilih *font* untuk blognya daripada benar-benar hidup, menancap di benak Budi seperti *tag* `!important` dalam *stylesheet* yang buruk.

"Tentu saja!" seru Budi pada monitornya, yang hanya membalas dengan dengungan rendah kipas pendingin. "Jika aku bisa mengatur *layout* situs web yang paling rumit sekalipun, mengapa aku tidak bisa mengatur... keramba ikan?"

Ide itu, begitu terbentuk, berkembang biak lebih cepat dari alga di musim kemarau. Kolam ikan warisan kakeknya kini bukan lagi sekadar genangan air berisi makhluk bersisik, melainkan sebuah *viewport* raksasa yang menunggu untuk distilisasi. Keramba-keramba bambu tua yang mengapung tak beraturan itu adalah elemen-elemen HTML mentah yang menjerit minta diatur oleh Cascading Style Sheets. Proyek Pribadi dimulai.

## Implementasi Lapangan Cascading Style Sheets

Langkah pertama, menurut logika pemrograman Budi, adalah mendefinisikan *box model* untuk setiap keramba. Dia memutuskan keramba utama, yang dihuni oleh sekawanan ikan mas yang tampak selalu curiga, membutuhkan `padding`. Tujuannya? Memberi ruang bernapas bagi ikan, tentu saja. Solusinya adalah melapisi bagian dalam keramba dengan lembaran styrofoam tebal yang dipotong dengan presisi menggunakan penggaris besi dan *cutter* pinjaman dari tukang bangunan sebelah. Hasilnya, volume internal keramba berkurang drastis, dan ikan-ikan mas itu sekarang berdesakan seperti penumpang KRL di jam sibuk, menatap Budi dengan tatapan yang jelas-jelas berkata, "Apa-apaan ini, Bung?"

Selanjutnya, `margin`. Setiap elemen yang baik membutuhkan ruang negatif di sekelilingnya agar tidak terasa sesak. Budi, dengan semangat seorang *front-end developer* yang baru menemukan properti `gap`, mengambil cangkul dan mulai menggali parit selebar tepat 15 sentimeter mengelilingi keramba styrofoam tersebut. Pak Ujang, tetangga sebelah yang sedang menjemur jala ikannya, mengamati dengan dahi berkerut.

"Mau bikin irigasi, Bud?" tanya Pak Ujang, suaranya serak oleh asap rokok kretek.

"Bukan, Pak," jawab Budi, menyeka keringat dengan punggung tangan sambil mengukur lebar parit dengan meteran laser yang biasa ia gunakan untuk memastikan *alignment* gambar di layar. "Ini `margin`. Untuk *visual hierarchy*."

Pak Ujang hanya mengangguk pelan, ekspresinya menyiratkan bahwa ia lebih paham fisika kuantum daripada logika Budi.

Properti berikutnya adalah `border`. Budi ingin memberikan batas visual yang jelas. Setelah riset mendalam di toko bangunan daring, dia memesan sekaleng cat perahu berwarna merah menyala (`#FF0000`, tentu saja) dan kuas berkualitas tinggi. Dengan hati-hati, dia mengecat bingkai bambu keramba. Sayangnya, cat perahu, meskipun dirancang untuk tahan air, ternyata tidak dirancang untuk diaplikasikan pada bambu basah di bawah terik matahari tropis. Sebagian cat mulai sedikit meleleh dan luntur ke air, menciptakan efek `box-shadow` yang tidak disengaja dan sedikit toksik. Ikan-ikan mas mulai berenang dengan pola yang agak aneh.

Tantangan terbesar datang saat Budi mencoba menerapkan `float: left;`. Dia ingin keramba utama menempel rapi di sisi kiri "viewport" kolam. Dia mendorong keramba itu ke posisi yang diinginkan, menahannya dengan galah bambu, lalu melepaskannya perlahan. Keramba itu, dipengaruhi oleh arus air mikro yang disebabkan oleh ikan lele yang kentut di dasar kolam (mungkin) dan angin sepoi-sepoi, perlahan tapi pasti bergeser beberapa sentimeter ke kanan.

"Tidak! Tidak! Kenapa tidak ada `clear: both` di dunia nyata?!" Budi meratap, frustrasinya setara dengan menemukan titik koma yang hilang setelah dua jam *debugging*.

Dia kemudian mencoba pendekatan `display: flex;` dengan beberapa keramba kecil berisi ikan cupang. Tujuannya adalah `justify-content: space-around;`. Dia menempatkan keramba-keramba itu dengan jarak matematis yang presisi. Namun, ikan-ikan cupang itu, makhluk individualistis yang tidak peduli pada estetika tata letak, segera menemukan sudut favorit mereka sendiri, mengabaikan sepenuhnya konsep distribusi ruang yang harmonis.

## Konflik Lintas Platform dan Debugging Akuatik

Di tengah usahanya menata ulang ekosistem kolam, ponsel Budi berdering. Itu Pak Wijaya, kliennya yang memesan situs web untuk perusahaan ekspor hasil lautnya.

"Bagaimana progres webnya, Budi?" tanya suara berat di seberang sana.

Budi, pikirannya masih terjebak antara properti CSS dan perilaku ikan yang tidak kooperatif, menjawab dengan sedikit linglung. "Oh, iya, Pak. *Layout*-nya hampir beres. Responsif di berbagai *viewport*, eh, maksud saya ukuran kolam. Tapi ini ada sedikit masalah dengan elemen mengapung (`float`) saat ada riak air... eh, maksud saya interaksi pengguna. Dan *border*-nya agak luntur, mungkin perlu *vendor prefix*... eh, cat ulang."

Hening sejenak di ujung telepon. "Budi," kata Pak Wijaya pelan, "Kita sedang bicara tentang situs web, kan? Bukan kolam ikan kakekmu?"

Budi tersadar. "Oh! Iya, Pak! Situs web! Tentu saja! Aman terkendali!"

Usaha paling ambisius Budi adalah menerapkan `z-index`. Di kolam itu ada ikan lele yang secara alami lebih suka bersembunyi di dasar (`z-index: 1`, pikir Budi) dan ikan koi yang anggun berenang di permukaan (`z-index: 10`). Budi, entah bagaimana, ingin membalik urutan visual ini tanpa benar-benar memindahkan ikannya. Solusinya? Membuat struktur jaring bertingkat di dalam keramba terbesar. Teorinya, lele bisa "terlihat" berada di lapisan atas jika mereka berenang melewati lubang jaring tertentu. Praktiknya adalah bencana akuatik. Jaringnya kusut, ikan koinya tersangkut, dan ikan lelenya malah semakin bersembunyi di bawah lapisan jaring paling bawah, seolah berkata, "Aku butuh `position: absolute; bottom: 0;` dan jangan ganggu aku!"

## Kesimpulan Sementara dan Iterasi Berikutnya

Pak Ujang datang lagi sore itu, membawa seember kecil udang sebagai umpan. Dia berhenti di tepi kolam, mengamati pemandangan surealis di hadapannya: keramba bercat merah luntur dikelilingi parit, styrofoam mengapung aneh, jaring kusut, dan Budi yang duduk bersila memegang tablet dengan diagram CSS sambil menatap ikan-ikannya yang tampak stres. Air kolam kini memiliki semburat merah muda samar di sekitar keramba utama.

"Bud," kata Pak Ujang datar, setelah mengamati dalam diam selama beberapa menit. "Itu ikan. Bukan elemen `<div>`."

Kata-kata sederhana itu menembus lapisan abstraksi di kepala Budi. Dia melihat cat merah yang luntur, ikan mas yang berenang miring, parit `margin` yang mulai terisi daun kering. Mungkin... mungkin Pak Ujang ada benarnya.

"Mungkin saya salah pendekatan," gumam Budi, lebih pada dirinya sendiri. "Seharusnya ini bukan masalah *styling*. Ini masalah struktur. Seharusnya saya pakai *Grid*, bukan *Flexbox*. Atau mungkin ini memerlukan pendekatan *backend*? *Server-side rendering* untuk keramba?"

Dia mengabaikan tatapan bingung Pak Ujang, membuka laptopnya yang selalu siaga, dan mulai mengetik di mesin pencari: "Keramba Framework JavaScript Library".

Pak Ujang hanya menggelengkan kepala, meletakkan ember udangnya, dan berjalan perlahan menuju gudang untuk mengambil jala. Beberapa hal di dunia ini, pikirnya, memang lebih baik dibiarkan tidak terstruktur.

---
**Illustration:** "A humorous scene by a fish pond. A frustrated young man (Budi) wearing glasses sits cross-legged on the grassy bank, staring intensely at a tablet displaying CSS code. In the pond before him is a chaotic bamboo fish cage: it's partially painted bright red (#FF0000) with some paint streaks bleeding into the water, has pieces of white styrofoam awkwardly attached to its inside walls, and is surrounded by a small, clumsily dug ditch (the 'margin'). Inside the cage, goldfish look stressed and confused. A fishing net is tangled inside. In the background, an older, traditional fisherman (Pak Ujang) shakes his head with a deadpan expression."