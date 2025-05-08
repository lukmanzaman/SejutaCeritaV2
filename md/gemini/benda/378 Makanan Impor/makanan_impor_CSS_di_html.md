# Keju Meluber dan Kode Kusut

## Di Mana Div Berakhir dan Keju Dimulai

Budi menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi orang yang mencoba membaca tanggal kedaluwarsa pada kemasan yogurt di supermarket yang remang-remang. Di hadapannya, sebuah gambar keju Brie Prancis yang tampak lezat dan mahal – produk andalan terbaru dari kliennya, PT Gourmet Global Impor Sejahtera Jaya Abadi (atau disingkat GG, karena siapa yang punya waktu?) – dengan keras kepala menolak untuk tetap berada di dalam kotak pembatasnya di halaman web. Gambar itu seolah memiliki kehendaknya sendiri, meluber keluar dari *div container* yang telah dirancang Budi dengan penuh perhitungan, seperti tamu pesta yang terlalu banyak minum anggur dan memutuskan untuk tidur di taman tetangga.

"Oke, oke," gumam Budi pada dirinya sendiri, jari-jarinya menari di atas keyboard seperti seekor kepiting yang mencoba memainkan harpa. "Kita coba lagi. `max-width: 100%; height: auto; display: block; overflow: hidden;` Kalau ini tidak berhasil, aku bersumpah akan beralih profesi jadi peternak ulat sutra."

Ia menekan F5. Halaman web dimuat ulang. Untuk sepersekian detik yang penuh harapan, keju Brie itu tampak jinak, berdiam manis di dalam kotaknya. Lalu, seolah-olah tersinggung oleh pembatasan tersebut, ia mulai… mengembang? Tidak, tidak mungkin. Itu hanya ilusi optik, pasti karena kurang tidur dan terlalu banyak kafein. Tapi tidak, tepi kanan gambar itu perlahan tapi pasti merayap melewati batas *div*, seperti siput digital yang sedang bermigrasi.

"Ini tidak masuk akal!" seru Budi, membanting *mouse*-nya (dengan lembut, karena *mouse* gaming itu mahal). "Ini hanya gambar JPEG! Seharusnya ia patuh pada CSS! Apa yang terjadi? Apa keju ini dikutuk oleh penyihir web kuno?" Ia mencoba properti lain: `object-fit: contain;`, `box-sizing: border-box;`, bahkan `position: absolute;` dengan nilai `top`, `left`, `right`, `bottom` yang presisi. Hasilnya? Sama saja. Keju itu tetap meluber, mengejek hukum-hukum tata letak web yang selama ini ia yakini.

Email dari Pak Santoso, Manajer Impor GG, tidak membantu. Isinya hanya, "Budi, klien VIP kami mengeluh gambar kejunya terlihat ‘agak berantakan’ di situs. Tolong segera diperbaiki. Oh, dan pastikan warnanya sesuai dengan *brand guideline* terbaru halaman 17 sub-bagian 4 paragraf 6." Budi curiga Pak Santoso bahkan tidak tahu apa itu *brand guideline*, apalagi CSS.

## Birokrasi, Keju, dan Margin yang Mencurigakan

Sementara Budi bergulat dengan elemen HTML yang membangkang, Pak Santoso sedang menghadapi pergulatannya sendiri di kantor pusat GG yang ber-AC terlalu dingin. Di seberang mejanya duduk Frau Helga Schmidt, auditor dari Badan Pengawasan Makanan Internasional (BPMI), seorang wanita dengan tatapan setajam pisau laser dan efisiensi yang bisa membuat robot pabrik merasa malas.

"Herr Santoso," kata Frau Schmidt dengan aksen Jerman yang kental, suaranya datar seperti lanskap Bavaria Utara, "Saya menemukan beberapa ketidaksesuaian dalam dokumentasi impor untuk produk *Brie de Meaux*, nomor batch F77-QXB-alpha."

Pak Santoso menelan ludah. Ketidaksesuaian adalah kata yang dalam kamus BPMI berarti "siap-siap kena denda besar atau produk Anda kami kubur di bawah gunung garam."

"Ketidaksesuaian, Frau Schmidt? Saya yakin semua sudah sesuai prosedur…"

Frau Schmidt mengangkat selembar kertas dengan ujung jarinya, seolah-olah kertas itu membawa wabah. "Di sini, di bagian spesifikasi fisik, tercantum deskripsi yang tidak lazim. Di bawah 'Dimensi Produk', tertulis: 'Diameter Rata-rata: 25cm (dapat bervariasi)', dan catatan kaki menambahkan: 'Memiliki *margin ekspansi dinamis* hingga 0.75% tergantung kondisi atmosferik.'" Ia berhenti sejenak, membiarkan kata-kata itu menggantung di udara seperti spora jamur berbahaya. "Herr Santoso, apa sebenarnya arti dari 'margin ekspansi dinamis' untuk sebuah keju?"

Pak Santoso merasa otaknya mencoba melakukan *reboot* paksa. Margin ekspansi dinamis? Ia hanya menandatangani dokumen-dokumen itu. Detail teknis adalah urusan tim di Prancis. "Eh, itu… itu istilah teknis kuliner, Frau Schmidt," ia mencoba berkilah, berharap terdengar meyakinkan. "Artinya… eh… fleksibilitas rasa? Tekstur yang… berkembang?"

Frau Schmidt menatapnya tanpa berkedip. "Herr Santoso, dalam pengalaman saya selama 25 tahun mengaudit makanan impor dari seluruh dunia, dari kaviar Beluga hingga durian fermentasi, saya belum pernah mendengar keju yang memiliki 'fleksibilitas rasa' yang terukur dalam persentase dimensi fisik. Keju seharusnya stabil. Keju tidak 'berkembang' kecuali jika ia mulai membusuk, dan keju ini dinyatakan segar."

Pak Santoso mulai berkeringat dingin, meskipun suhu ruangan mendekati titik beku. Ia punya firasat buruk bahwa masalah ini lebih dari sekadar istilah aneh di formulir.

## Percakapan Lintas Disiplin yang Sia-sia

Malam itu, Budi mengirim email putus asa ke Pak Santoso.

**Subjek:** Re: Re: Re: URGENT: Gambar Keju Berantakan!

*Pak Santoso,*

*Saya sudah mencoba SEMUA properti CSS yang ada di alam semesta ini. Gambar keju Brie itu tetap tidak mau masuk ke dalam kotaknya. Saya curiga ada masalah dengan file gambarnya sendiri, atau mungkin server kita dihuni gremlin digital. Bisakah Bapak mengirim ulang file gambar asli dari Prancis? Mungkin yang ini korup? Atau mungkin keju ini punya properti CSS sendiri yang meng-override kode saya? (Saya bercanda… sebagian.)*

*Salam CSS Frustrasi,*
*Budi*

Balasan dari Pak Santoso datang keesokan paginya.

**Subjek:** Fwd: Audit BPMI - Spesifikasi Keju F77-QXB-alpha

*Budi,*

*Saya tidak mengerti apa itu CSS atau gremlin, tapi kami sedang ada masalah lebih besar. Auditor BPMI mempermasalahkan spesifikasi keju Brie itu. Ada istilah 'margin ekspansi dinamis' yang aneh. Apakah ini ada hubungannya dengan 'override' yang kamu sebut? Apakah keju ini secara digital bisa 'berkembang'? Tolong jelaskan dengan bahasa sederhana, saya bukan orang IT.*

*P.S. Klien VIP mau lihat demonya jam 10 pagi ini. Pastikan kejunya sudah 'rapi'.*

*Salam Birokrasi Bingung,*
*Santoso*

Budi membaca email itu tiga kali. Margin ekspansi dinamis? Apakah Pak Santoso mengigau? Apakah ini semacam kode rahasia? Atau… mungkinkah…? Tidak, itu terlalu absurd.

## Momen Pencerahan Keju Mengembang

Pukul 10.00 tepat, Budi melakukan *video call* dengan Pak Santoso dan Frau Schmidt yang tampak skeptis. Budi membagikan layarnya, menunjukkan halaman produk keju Brie yang bermasalah.

"Lihat, Pak, Frau," kata Budi, suaranya sedikit bergetar. "Saya atur `width: 250px;` dan `height: 250px;` pada *container*. Gambarnya saya paksa masuk dengan `object-fit: cover;`. Seharusnya ia terpotong rapi."

Di layar, gambar keju itu memang tampak terpotong di dalam kotak. Tapi kemudian, saat Budi berbicara, sesuatu yang aneh terjadi. Di *feed video* dari kantor Pak Santoso, Budi melihat Frau Schmidt sedang memegang keju Brie F77-QXB-alpha yang asli – sampel fisik yang ia minta – dan mengukurnya dengan kaliper digital presisi tinggi.

"Seperti yang saya duga," kata Frau Schmidt ke Pak Santoso, tidak menyadari mikrofonnya masih menyala. "Diameternya sekarang 25.18 cm. Ini 0.72% lebih besar dari spesifikasi dasar 25cm. Ini tidak dapat diterima!"

Saat itulah Budi melihatnya. Di layar komputernya, secara *real-time*, gambar keju Brie di halaman web itu mulai sedikit merayap keluar dari batas *div* 250px-nya. Itu bukan ilusi. Itu bukan bug CSS. Itu bukan gremlin.

"Tunggu sebentar!" seru Budi, membuat Pak Santoso dan Frau Schmidt terlonjak. "Frau Schmidt, barusan Anda bilang diameter kejunya 25.18 cm?"

"Ja, tepat sekali," jawab Frau Schmidt, sedikit terganggu.

"Dan spesifikasi dasarnya 25 cm?"

"Ja."

"Dan gambar di web ini," kata Budi, menunjuk layarnya dengan gemetar, "dibuat berdasarkan ukuran standar 25 cm! Tapi jika keju aslinya benar-benar bisa mengembang… berarti dimensi gambar ini secara *metafisik* ikut berubah! Itu sebabnya ia terus meluber keluar dari *div*! Masalahnya bukan CSS saya, masalahnya adalah keju ini secara harfiah… dinamis!"

Keheningan melanda *video call* itu. Pak Santoso tampak seperti baru saja melihat hantu birokrasi. Frau Schmidt mengerutkan kening, mencoba memproses informasi yang bertentangan dengan semua hukum fisika keju yang ia ketahui.

## Resolusi yang Agak Lembek

Pada akhirnya, tidak ada solusi yang benar-benar memuaskan. Budi, dalam puncak keputusasaan jenius, menulis skrip JavaScript rumit yang terus-menerus memonitor ukuran *file* gambar (dengan asumsi ukuran file berubah seiring dimensi fisik keju yang *entah bagaimana* terhubung ke server) dan secara dinamis menyesuaikan `padding` *div* setiap milidetik. Hasilnya adalah halaman web yang berkedip-kedip sedikit, seolah-olah gugup, tetapi setidaknya keju itu (sebagian besar waktu) tetap di dalam kotaknya.

Keju Brie F77-QXB-alpha ditarik dari pasar Indonesia oleh BPMI karena dianggap "tidak stabil secara dimensi" dan "berpotensi menyebabkan kebingungan struktural pada platform digital". Pak Santoso harus mengisi formulir penarikan produk setebal novel perang Rusia. Frau Schmidt kembali ke Jerman, yakin bahwa dunia sudah gila.

Budi? Ia mengambil cuti panjang dan memutuskan untuk serius mempertimbangkan beternak ulat sutra. Setidaknya ulat sutra tidak memiliki 'margin ekspansi dinamis' yang mengacaukan kode CSS-nya. Atau setidaknya, ia berharap begitu.

---
**Illustration:** "A frantic web developer staring in horror at a computer screen where a photorealistic image of a French Brie cheese is visibly oozing out of its designated square container on a webpage, defying the CSS code displayed next to it. In the background, a stern-looking German woman in a lab coat is measuring the actual Brie cheese with a high-tech caliper, looking equally puzzled. The overall style should be comically absurd and slightly surreal, capturing the developer's panic and the cheese's strange behavior."