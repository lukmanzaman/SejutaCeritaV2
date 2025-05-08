# Elegi Sebuah Div yang Melayang Tak Tentu Arah

## Properti yang Tidak Diinginkan

Budi Santoso menatap sarapannya dengan intensitas seorang ahli bedah saraf yang sedang membedah pemikiran seekor platipus. Nasi gorengnya, entitas yang secara teori seharusnya berpusat di tengah piring keramik putihnya, tampak sedikit condong ke kiri. Hanya beberapa milimeter, mungkin, tapi bagi Budi, itu adalah pelanggaran fundamental terhadap hukum alam semesta—atau setidaknya, hukum tata letak yang baik.

"Retno," panggilnya pada istrinya, yang sedang sibuk mencoba membujuk mesin pembuat kopi agar tidak mengeluarkan suara seperti sekawanan burung camar yang sedang bertengkar soal ikan terakhir. "Piring ini... margin-left-nya terlalu besar. Atau mungkin margin-right-nya yang kurang. Kita perlu menerapkan margin: 0 auto; pada nasi goreng ini agar benar-benar berada di tengah container-nya."

Ibu Retno menghela napas, suara yang kini begitu familiar sehingga Budi hampir bisa menuliskannya dalam notasi hex. "# sighs {\n color: #tired;\n font-weight: heavy;\n animation: eye-roll 1s infinite;\n}". "Budi, itu nasi goreng. Bukan elemen <div>. Makan saja sebelum dingin dan berubah jadi display: none; dari nafsu makanmu."

Tapi Budi sudah terlanjur tenggelam. Sejak ia pensiun dini dari karirnya yang gemilang (dan sedikit membakar saraf) sebagai frontend developer spesialis perapian sudut-sudut pixel yang bandel, obsesinya pada Cascading Style Sheets tidak mereda. Malah, ia membawanya keluar dari layar monitor dan mencoba menerapkannya pada realitas fisik yang keras kepala dan seringkali tidak kooperatif. Upayanya untuk memberikan padding yang cukup antara sofa dan meja kopi mengakibatkan lorong sempit yang hanya bisa dilewati oleh orang dengan max-width: 400px;. Percobaannya menerapkan border-radius: 50%; pada roti tawar berakhir dengan remah-remah berbentuk aneh dan selai yang menolak terdistribusi secara merata.

"Tapi estetika, Retno! Konsistensi visual! Bayangkan jika semua elemen dalam hidup kita selaras sempurna, responsif di semua viewport..." Budi menggeser piringnya sedikit, membuat beberapa butir nasi tumpah dan mendarat dengan presisi yang menyakitkan di atas taplak meja bermotif bunga matahari yang sudah jelas-jelas melanggar prinsip flat design. Budi meringis. Taplak itu benar-benar butuh refactoring.

## Inspeksi Mendadak dan Pak Lurah yang Sensitif Terhadap Piksel

Masalah Budi diperparah oleh kenyataan bahwa ia tinggal di Kelurahan Sumber Makmur Sejahtera Sentosa (disingkat KMSSS, karena birokrasi menyukai akronim yang hampir mustahil diucapkan), yang dipimpin oleh Lurah Juminto. Pak Lurah adalah seorang pria dengan kumis melintang yang ketebalannya bisa menyaingi border: 5px solid black; dan memiliki obsesi yang anehnya sejajar dengan Budi: harmoni visual. Bukan dalam kode, tentu saja, tapi dalam tatanan fisik kelurahannya.

Setiap tahun, Pak Lurah mengadakan "Penilaian Harmoni Visual Kelurahan" (PHVK), sebuah ajang yang lebih ditakuti daripada musim pajak atau serangan belalang sembah mutan (yang pernah terjadi sekali, tapi itu cerita lain). Pak Lurah, berbekal alat ukur aneh yang tampak seperti persilangan antara penggaris laser dan alat pendeteksi hantu murahan, akan berkeliling menilai kesesuaian rumah warga dengan "Panduan Estetika Kelurahan Edisi 7.2 Revisi Minor 3b". Panduan ini setebal buku telepon kota metropolitan dan berisi aturan-aturan absurd tentang warna cat pagar (hanya hue antara #f0f0f0 dan #e0e0e0), tinggi rumput halaman (tidak boleh melebihi 50px, konversi ke cm silakan hitung sendiri), hingga sudut kemiringan antena TV (harus 37.5 derajat dari sumbu vertikal, toleransi +/- 0.1 derajat untuk memperhitungkan kelengkungan bumi dan mood Pak Lurah).

Tahun ini, rumor beredar bahwa Pak Lurah menambahkan bab baru tentang "Tata Letak Properti Eksternal", yang terdengar sangat mencurigakan seperti CSS untuk dunia nyata. Budi, bukannya gentar, malah melihat ini sebagai kesempatan.

"Ini dia, Retno!" serunya suatu sore, sambil memegang salinan Panduan yang baru didapatnya (dengan cara menukar sebungkus keripik singkong edisi terbatas dengan petugas kelurahan). "Lihat ini! Aturan nomor 77. subsection B, paragraf 3: 'Semua elemen dekoratif taman, seperti pot bunga dan patung kurcaci, harus memiliki margin yang konsisten minimal 15 satuan kelurahan (SK) dari tepi jalan setapak.' Ini kan jelas properti margin!"

Ibu Retno hanya bisa memijat pelipisnya. "Satuan Kelurahan itu apa lagi, Budi?"

"Aku belum tahu pasti," Budi mengakui, membolak-balik halaman. "Tapi aku yakin ada conversion rate ke piksel atau rem. Mungkin tergantung font-size dasar kelurahan ini?"

Maka dimulailah Proyek Besar Penyelarasan Rumah Budi Santoso Sesuai PHVK. Budi menghabiskan waktu berhari-hari mengukur jarak pot kembang sepatu dari pagar (margin-left: 15sk;), mengatur ulang posisi tempat sampah agar "secara visual terpusat" di bawah jendela dapur (text-align: center; diterapkan pada objek fisik, entah bagaimana), dan bahkan mencoba memberikan z-index yang lebih tinggi pada kucingnya, Si Belang, agar tidak tertutup oleh tanaman hias saat Pak Lurah lewat. Si Belang, yang tidak mengerti konsep lapisan tumpukan, hanya menatap Budi dengan pandangan menghina sebelum kembali tidur di atas tumpukan koran bekas yang jelas-jelas overflow: hidden; dari raknya.

## Pertemuan Dengan Sang Guru dan Cat yang Aneh

Dalam keputusasaannya memahami "Satuan Kelurahan" dan aturan ambigu lainnya, Budi mendengar tentang sosok misterius yang dikenal sebagai Ki Ageng Flexbox. Konon, ia adalah seorang pertapa modern yang tinggal di gubuk kecil di pinggir sungai dan hanya berbicara dalam metafora CSS.

Setelah perjalanan yang melibatkan salah belok tiga kali karena Budi mencoba menerapkan algoritma shortest path pada peta Google yang sedang offline, ia akhirnya menemukan gubuk Ki Ageng. Gubuk itu anehnya tampak rapi, dengan semua elemennya (dinding bambu, atap rumbia, bahkan batu-batu di halamannya) tertata dalam apa yang hanya bisa digambarkan sebagai grid layout yang sempurna.

Ki Ageng, seorang pria tua kurus dengan janggut panjang yang dikepang menyerupai kabel serat optik, sedang bermeditasi di depan sebuah laptop usang yang layarnya menampilkan... hanya warna latar belakang #fefefe.

"Salam, wahai pencari alignment," sapa Ki Ageng tanpa membuka mata.

"Ki Ageng," Budi memulai, "Saya Budi. Saya punya masalah dengan margin Satuan Kelurahan dan position: relative; dari kebahagiaan saya."

Ki Ageng terkekeh pelan. "Ah, properti duniawi. Ingatlah, anak muda, terkadang container lebih penting daripada item. Apakah display: flex; hatimu sudah kau atur? Sudahkah kau justify-content: center; pada niatmu dan align-items: baseline; dengan takdirmu?"

Budi bingung. "Saya... saya hanya ingin tahu berapa konversi SK ke piksel, Ki."

Ki Ageng membuka sebelah matanya. "Piksel itu ilusi, seperti box-shadow pada hari mendung. Satuan Kelurahan mengalir dari sumbernya, Pak Lurah. Perhatikanlah opacity niatnya, bukan border aturannya." Lalu ia kembali menutup mata, menggumamkan sesuatu tentang gap antar dimensi dan perlunya media query untuk kondisi spiritual.

Budi pulang dengan lebih banyak pertanyaan daripada jawaban, membawa sebongkah nasihat kriptik dan perasaan bahwa ia mungkin baru saja berbicara dengan chatbot yang sangat canggih atau orang yang benar-benar sudah kehilangan syntax highlighting-nya.

Sementara itu, beberapa warga mulai mengeluh tentang hal-hal aneh. Warna cat rumah mereka tampak sedikit berubah di bawah cahaya tertentu. Pagar yang kemarin lurus kini sedikit melengkung. Ada kesan... glitchy pada beberapa sudut kelurahan. Ibu Retno sendiri menyadari bahwa pot bunga kesayangannya yang sedikit retak tiba-tiba tampak mulus sempurna, seolah-olah dilapisi sesuatu yang transparan tapi... tidak benar-benar transparan. Ia ingat melihat Pak Lurah menyemprotkan sesuatu dari kaleng berlabel "Cat Transparan Semu V.404 - Properti Kelurahan" saat inspeksi pra-PHVK tempo hari. Aneh.

## Hari Penghakiman Visual dan Pemberontakan #important

Hari PHVK tiba. Pak Lurah Juminto berjalan angkuh didampingi dua staf yang membawa alat ukur dan papan klip. Ia mengenakan seragam baru berwarna abu-abu kebiruan (#6a737d, catat Budi dalam hati) dengan lencana emas besar yang box-shadow-nya agak berlebihan.

Ia berhenti di depan rumah Budi. Matanya menyipit, memindai fasad rumah dengan kritis. Budi menahan napas. Ia sudah melakukan segalanya. Ia bahkan menggunakan !important pada posisi keset selamat datangnya (secara verbal, tentu saja, dengan berteriak pada keset itu).

"Hmm," gumam Pak Lurah, mengarahkan alat ukurnya ke pot geranium Budi. Alat itu berbunyi bip-bip-bip pelan. "Jarak dari tepi... 14.8 SK. Kurang 0.2 SK dari standar minimal margin 15 SK."

"Tidak mungkin!" protes Budi. "Saya sudah ukur pakai meteran digital! Itu pasti rounding error di alat Anda! Atau mungkin box-sizing-nya belum diatur ke border-box!"

"Alat saya dikalibrasi dengan Standar Visual Kelurahan Internasional!" balas Pak Lurah, kumisnya bergetar karena marah. "Aturan adalah aturan! Ini pelanggaran minor, tapi tetap pelanggaran!"

Saat mereka berdebat sengit tentang presisi pengukuran dan interpretasi padding vs margin dalam konteks lansekap fisik, matahari sore mulai terbenam. Cahayanya yang keemasan menyinari rumah Budi dan rumah-rumah lain di sekitarnya.

Dan saat itulah terjadi.

Sesuatu yang aneh mulai tampak pada elemen-elemen yang sebelumnya 'diperbaiki' oleh Pak Lurah. Sudut-sudut yang tadinya tajam kini tampak berkedip, seolah-olah anti-aliasing-nya gagal. Warna-warna yang tadinya solid kini menunjukkan artefak kompresi aneh. Pot bunga Ibu Retno yang retaknya 'hilang' kini tampak berbayang transparan, memperlihatkan retakan aslinya di bawah lapisan cat aneh itu. Cat Transparan Semu V.404 bereaksi terhadap cahaya matahari terbenam dengan cara yang tidak terduga, seperti rendering bug massal di dunia nyata.

"Apa... apa itu?" tanya seorang warga, menunjuk pagar rumahnya yang kini tampak seperti gambar GIF berkualitas rendah.

Pak Lurah tampak panik. "Itu... eh... fitur! Efek visual dinamis! Untuk meningkatkan... user engagement!"

Tapi sudah terlambat. Warga mulai menyadari. Pak Lurah, dalam obsesinya akan harmoni visual yang kaku, diam-diam telah 'mengecat' ketidaksempurnaan kelurahan dengan lapisan kamuflase V.404 yang kini gagal total. Ia telah memaksakan stylesheet versinya sendiri pada realitas.

Kekacauan pecah. Warga berteriak protes. Ada yang marah karena warna kucingnya jadi agak keunguan, ada yang kesal karena garis lurus genteng rumahnya kini bergelombang seperti efek wave di editor gambar.

Di tengah keributan, Budi Santoso berdiri terpaku. Ia melihat kekacauan yang disebabkan oleh pemaksaan aturan visual yang kaku. Ia melihat absurditas mencoba menerapkan logika CSS pada dunia yang secara inheren messy dan tidak patuh grid. Ia memikirkan nasi gorengnya, mesin kopinya, taplak meja bunga mataharinya.

Perlahan, sebuah senyum tipis muncul di wajahnya. Mungkin, pikirnya, display: block; saja sudah cukup. Mungkin tidak semua hal perlu position: absolute;.

Ia berjalan pulang, melewati Pak Lurah yang sedang berusaha menjelaskan konsep graceful degradation kepada kerumunan yang marah. Ibu Retno menyambutnya di pintu.

"Keran dapur bocor lagi, Budi," katanya lelah.

Budi mengangguk. Kali ini, ia tidak berpikir tentang overflow: hidden; atau border-collapse;. Ia mengambil kunci inggris. Ada pekerjaan nyata yang harus dilakukan. Meskipun, ia tetap menyimpan contekan properti CSS di sakunya. Tak ada salahnya siap, kan? Siapa tahu suatu hari nanti ia perlu memberikan float: right; pada argumen yang menyebalkan.

---

**Illustration:** "An absurd scene in a suburban Indonesian village street during sunset. A mustachioed, uniformed village chief (Pak Lurah Juminto) panics as his bizarre laser measuring device sparks. Houses around him are visually glitching like a bad JPEG or rendering bug: colors flickering, straight lines becoming wavy, transparent overlays showing cracks underneath. A man (Budi Santoso) looks on with dawning realization amidst the chaos. Use a slightly exaggerated, humorous cartoon style with warm sunset lighting making the glitches more pronounced."
