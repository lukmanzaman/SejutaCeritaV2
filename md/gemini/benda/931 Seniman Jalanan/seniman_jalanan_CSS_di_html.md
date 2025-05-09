# Kasus Selector Hilang di Gang Senggol

## Bab Satu: Tentang Tembok dan Ketidaksempurnaan Piksel

Baskoro Remang, seorang pria yang rambutnya menyerupai sarang burung pipit yang baru saja mengalami perselisihan internal, memandang Tembok Ratapan di Gang Senggol dengan intensitas seorang ahli bedah saraf yang hendak mengoperasi semangka. Tembok itu, campuran bata ekspos, plesteran retak, dan lumut abadi, adalah kanvasnya. Bukan sekadar kanvas, melainkan *dokumen objek model* perkotaan baginya.

"Lihat itu," gumam Baskoro pada kaleng cat semprot 'Biru Bingung' di tangannya, seolah kaleng itu adalah rekan diskusi yang kompeten. "Padding di sekitar lubang pembuangan itu jelas tidak konsisten. `margin-bottom` lebih besar dari `margin-top`. Ini bencana visual."

Bagi Baskoro, seni jalanan bukanlah soal pemberontakan atau ekspresi jiwa belaka. Itu adalah tentang *Cascading Style Sheets*—secara harfiah. Dia tidak melukis gambar; dia menulis *aturan gaya* di dinding kota. Mural terbarunya, yang sedang dalam proses, adalah upaya ambisius untuk menerapkan `display: grid;` pada fasad sebuah warung tegal yang secara arsitektural menentang segala bentuk keteraturan.

"Hei, Bas!" Suara serak datang dari gerobak kopi di seberang gang. Itu Maman Presso, barista lokal yang filosofinya tentang kopi mirip dengan pandangan Baskoro tentang tembok: kompleks, sering disalahpahami, dan sebaiknya dinikmati dengan sedikit kepahitan. "Mau bikin 'border-radius' lagi di tempat sampah?"

Baskoro mengabaikannya. Dia sedang fokus. Dia mengeluarkan kaleng 'Merah Marah Menggelora' dan mulai menyemprotkan serangkaian kurung kurawal dan titik koma yang rumit di sebelah grafiti kucing bergaya manga yang sudah ada sebelumnya. "Ini selector kelas `.kucing-melongo`," jelasnya pada udara kosong. "Perlu `transform: rotate(3deg);` biar tidak terlalu kaku."

Masalahnya, Kota Kembang Kusut memiliki 'validator' tidak resminya sendiri. Sosok itu adalah Inspektur Guntur Bloklevel dari Dinas Tata Ruang dan Kerapian Visual (yang departemennya lebih banyak diisi map kosong daripada pegawai). Pak Guntur adalah pria dengan kumis serapi garis pemisah `<div>` dan obsesi patologis terhadap keselarasan horizontal dan vertikal. Dia tidak melihat seni; dia melihat *markup* yang salah.

## Bab Dua: Inspektur dan Horor `!important`

Inspektur Guntur Bloklevel tiba di Gang Senggol dengan derap langkah yang presisi, seolah-olah kakinya secara otomatis mematuhi aturan `grid-template-columns: repeat(2, 1fr);` pada trotoar. Matanya yang tajam, terbingkai kacamata persegi sempurna, langsung tertuju pada karya Baskoro yang sedang berkembang.

"Aha!" serunya, mengeluarkan buku catatan kecil dan pensil mekanik 0.5mm. "Penggunaan `float: left;` tanpa `clear: both;` yang memadai! Ini menyebabkan *layout shift* pada komposisi visual gang secara keseluruhan!"

Baskoro berbalik, kaleng cat semprot di tangannya seperti pistol laser dalam film fiksi ilmiah anggaran rendah. "Itu sengaja, Pak Inspektur! Itu adalah representasi artistik dari kekacauan inheren dalam struktur DOM kehidupan urban!"

"Omong kosong!" balas Guntur, menunjuk ke sebuah titik koma yang sedikit miring. "Sintaksnya tidak rapi! Dan apa ini? Penggunaan `!important` pada properti `z-index`? Itu adalah praktik buruk, anak muda! Tidak *maintainable* sama sekali!"

Perdebatan mereka adalah tontonan rutin bagi Maman Presso dan beberapa merpati lokal yang tampaknya bertaruh remah roti pada siapa yang akan menang argumen kali ini. Merpati terdepan, seekor unggas dengan tatapan filosofis yang menamai dirinya (dalam benaknya sendiri) Kursor, tampak mencatat argumen CSS dengan anggukan kepala ritmis.

Guntur mendekati tembok, mengeluarkan sekaleng kecil cat primer abu-abu yang selalu dibawanya untuk 'debugging darurat'. "Selector ID `#tembok-ratapan` ini seharusnya memiliki `box-sizing: border-box;` agar padding tidak merusak dimensi elemen induk!" Dia mulai mengecat sebagian kecil dari kurung kurawal Baskoro.

"Jangan sentuh *pseudo-element* `::before` saya!" pekik Baskoro, melindungi karyanya seolah-olah itu adalah bayi panda langka yang baru lahir. "Itu krusial untuk *visual hierarchy*!"

Di tengah keributan itu, tak ada yang memperhatikan sebuah detail kecil: kaleng cat 'Kuning Kejut' milik Baskoro, yang terkenal sedikit bocor, tergeletak di dekat kakinya. Tutupnya sedikit longgar, mengeluarkan aroma kimiawi tajam yang membuat Kursor si merpati bersin.

## Bab Tiga: Perspektif Seorang Birokrat yang Terluka

Inspektur Guntur Bloklevel tidak selalu seperti ini. Jauh di lubuk hatinya (sebuah area yang ia coba tata ulang dengan `flex-direction: column;`), ada alasan untuk obsesinya. Bertahun-tahun lalu, saat masih menjadi pegawai junior yang penuh harapan, ia ditugaskan membuat situs web untuk Pameran Hamster Hias Tahunan tingkat kecamatan. Itu adalah mimpi buruk *frontend*. Tabel bersarang, GIF animasi hamster berputar, dan penggunaan tag `<blink>` yang berlebihan menghantuinya selama bertahun-tahun. Pengalaman traumatis itu menanamkan keyakinan kuat bahwa ketidakteraturan visual adalah akar dari segala kejahatan masyarakat.

Melihat karya Baskoro, dengan selectornya yang serampangan dan deklarasi gayanya yang anarkis, memicu PTSD digitalnya. Baginya, Gang Senggol bukanlah sekadar gang, tapi sebuah halaman web yang gagal dimuat dengan benar. Grafiti Baskoro adalah *console error* yang mencolok. Dan tugasnya adalah menekan F12 pada realitas dan memperbaikinya.

"Anda tidak mengerti, Nak," kata Guntur dengan nada lelah, berhenti sejenak dari upayanya mengecat primer. "Ini bukan hanya soal estetika. Ini soal struktur! Keterbacaan! Aksesibilitas visual! Bagaimana jika ada pengguna dengan *screen reader* visual (istilah yang baru saja ia ciptakan) mencoba menavigasi gang ini? Mereka akan tersesat dalam kekacauan `div` Anda!"

Baskoro hanya bisa melongo. "Tapi... ini tembok."

"Tembok adalah metafora!" tegas Guntur. "Metafora untuk antarmuka pengguna kehidupan!"

## Bab Empat: Insiden Tetesan Kuning dan Validasi Tak Terduga

Perdebatan semakin memanas. Istilah-istilah seperti `specificity`, `inheritance`, dan `media queries` beterbangan di udara seperti nyamuk digital. Maman Presso mulai menawarkan taruhan dengan peluang lebih baik pada seekor kucing yang tidur di atas tumpukan karung.

"Anda bahkan tidak menggunakan unit `rem` untuk *font-size* metaforis Anda!" tuduh Guntur.

"Unit `px` lebih presisi untuk kontrol level piksel di dunia nyata!" balas Baskoro.

Dalam kegembiraan argumennya, Baskoro mundur selangkah, menyenggol kaleng 'Kuning Kejut' yang bocor itu dengan tumitnya. Kaleng itu terguling, tutupnya terlepas, dan cat kuning cerah menyembur, menetes ke bawah tembok, tepat di atas area yang baru saja 'diperbaiki' oleh Guntur dengan primer abu-abu.

"Astaga! Variabel warna saya!" seru Baskoro.

Tapi kemudian, sesuatu yang aneh terjadi. Cat kuning itu, alih-alih hanya menetes lurus, mulai berinteraksi dengan primer abu-abu yang masih basah dan tekstur unik Tembok Ratapan. Ia menyebar dalam pola fraktal yang rumit, menciptakan gradien halus dari kuning cerah ke abu-abu lembut, dengan garis-garis tipis yang menyerupai *wireframe* tiga dimensi. Secara kebetulan yang murni absurd, tetesan itu membentuk pola yang secara visual menyeimbangkan komposisi keseluruhan mural Baskoro dengan cara yang tidak pernah ia bayangkan.

Guntur terdiam. Matanya melebar di balik kacamata perseginya. Dia mendekati tembok, menyipitkan mata. Dia mengeluarkan penggaris lipat dari sakunya, mengukur sudut-sudut pola kuning itu.

"Luar biasa..." bisiknya. "Ini... ini seperti menerapkan `filter: drop-shadow()` dengan *offset* dinamis yang dikombinasikan dengan `mask-image: linear-gradient(...)`! Secara teknis... ini... valid!"

Baskoro mengerjap. "Valid?"

Guntur mengangguk perlahan, seolah baru saja menyaksikan teorema matematika yang rumit terbukti dengan sendirinya melalui tumpahan cat. "Pola tetesan ini secara tidak sengaja menciptakan *negative space* yang mengikat elemen `.kucing-melongo` dengan blok `display: grid;` warung tegal itu. Ia mematuhi Prinsip Kedekatan Gestalt sambil secara implisit mendefinisikan ulang *viewport* lokal!"

Dia menatap Baskoro, bukan lagi dengan kemarahan seorang validator, tetapi dengan kekaguman seorang kolega (yang masih sedikit kesal). "Saya... saya salah. Ini bukan *bug*, ini *feature*. Mungkin sedikit tidak konvensional dalam implementasinya, tapi... berhasil."

Inspektur Guntur Bloklevel merogoh sakunya lagi, kali ini mengeluarkan bukan cat primer, melainkan sebuah formulir. Dengan tangan yang sedikit gemetar, ia menandatanganinya. "Ini," katanya, menyerahkan formulir itu kepada Baskoro. "Izin mural retroaktif. Dengan catatan: dokumentasikan teknik 'tetesan tak sengaja' ini untuk referensi di masa mendatang."

Baskoro menerima formulir itu dengan bingung. Dia menatap tembok, lalu pada kaleng kuning yang kini kosong, lalu pada Guntur yang tampak tercerahkan. Di atas mereka, Kursor si merpati, seolah merasa momen penting ini membutuhkan penutup yang sesuai, melepaskan 'kontribusi' kecilnya tepat di tengah tanda tangan Guntur pada formulir izin. Tak seorang pun, kecuali mungkin Kursor sendiri, menyadari ironi tersebut. Gang Senggol kembali tenang, kecuali suara Maman Presso yang menghitung kerugiannya dari taruhan merpati.

---
**Illustration:** "An eccentric street artist with messy hair (Baskoro Remang) stands bewildered in a chaotic alleyway (Gang Senggol), holding a spray paint can. In front of him, a stern-looking city inspector in a perfectly square suit (Guntur Bloklevel) is staring in awe at a brick wall covered in graffiti styled like CSS code (`{ } ; :`). A bright yellow paint splatter has accidentally created a complex, beautiful fractal pattern over the graffiti and grey primer patches. A philosophical-looking pigeon (Kursor) perches nearby, observing the scene intently. The style should be absurd, slightly surreal, and humorous, reminiscent of cartoonish urban chaos."