# Div Dalam Div Sampai Kiamat

## Misteri Struktur Tak Berujung dan Secangkir Kopi Basi

Budi menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi orang yang mencoba memahami mengapa kucingnya bersikeras tidur di atas keyboard tepat saat deadline mendekat. Di hadapannya terbentang sebuah artefak digital dari zaman purba—atau setidaknya dari era ketika *blink tag* dianggap sebagai puncak inovasi desain web. Ini adalah situs internal PT Maju Mundur Sejahtera, sebuah perusahaan yang namanya menyiratkan ambivalensi filosofis yang mendalam mengenai arah geraknya. Tugas Budi, sebagai anggota termuda di divisi "Optimalisasi Sinergi Digital" (sebuah nama yang diciptakan oleh komite yang tampaknya dibayar per suku kata), adalah memperbaiki layout halaman "Formulir Pengajuan Cuti Sakit Gigi Bagian Kanan Atas". Masalahnya? Sebuah tombol "Ajukan" melayang misterius di tengah samudra *whitespace*, seolah sedang mempertimbangkan untuk kabur dari seluruh kekacauan ini.

Sumber masalahnya, setelah penyelidikan forensik digital yang melibatkan tiga cangkir kopi instan yang rasanya seperti air cucian kaus kaki dan satu sesi curhat singkat pada pot kaktus di mejanya, adalah struktur HTML yang... aneh. Bukan aneh dalam artian "desainer avant-garde", melainkan aneh dalam artian "seseorang secara tidak sengaja menahan tombol 'paste' selama tiga jam". Halaman itu terdiri dari sebuah elemen `<div>`, yang di dalamnya ada `<div>` lain, yang di dalamnya ada `<div>` lagi, dan seterusnya, seolah-olah sedang berusaha menciptakan fraktal paling membosankan di alam semesta.

"Pak Joko," panggil Budi pada seniornya, seorang pria yang rambutnya tampak menyerah pada gravitasi beberapa dekade lalu. "Ini... div-nya kok banyak banget, ya?"

Pak Joko menyesap kopinya, yang aromanya mirip campuran aspal panas dan penyesalan. "Ah, itu," katanya, matanya menerawang ke arah poster motivasi di dinding yang bertuliskan "Hari Ini Adalah Kemarinnya Besok". "Beberapa div memang lebih dalam dari yang lain, Budi. Seperti sumur harapan di tengah gurun birokrasi." Nasihat yang sangat membantu, pikir Budi, dalam artian sama sekali tidak membantu.

Masalahnya diperparah oleh file CSS yang menyertainya. Isinya adalah perang saudara antar *selector*. Ada `.container > div > div > .content`, diikuti oleh `#main div div div:nth-child(3) p`, dan yang paling mengerikan, sebuah selector yang panjangnya hampir menyaingi nama lengkap seorang bangsawan Eropa abad ke-18, menargetkan sebuah `div` di kedalaman yang tak terbayangkan. Setiap upaya Budi untuk menerapkan CSS baru dimentahkan oleh spesifisitas aturan yang sudah ada, seperti mencoba berdebat dengan tembok yang bersenjatakan buku peraturan setebal kamus.

## CSS, Rekursi, dan Departemen Pemrosesan Formulir Lapisan 7G

Frustrasi, Budi memutuskan untuk melakukan tindakan radikal: membaca dokumentasi. Atau setidaknya, komentar dalam kode. Di bagian paling bawah file HTML, terselip di antara tag `</body>` dan `</html>` seperti catatan kaki yang terlupakan, ada sebuah blok `<style>` yang aneh. Isinya bukan CSS biasa, melainkan sesuatu yang tampak seperti campuran CSS dan mantra kuno. Dan di dalamnya, sebuah komentar: `<!-- Prosedur Standar Lapisan Tak Terhingga. JANGAN DIUBAH TANPA FORMULIR 77B/IX Revisi Omega -->`.

"Formulir 77B/IX Revisi Omega?" gumam Budi. Kedengarannya seperti nama band metal progresif, bukan prosedur kantor. Rasa ingin tahunya, yang biasanya hanya aktif saat ada diskon pizza, kini terusik. Dia mulai bertanya-tanya. Rekan kerjanya, seorang wanita bernama Rini yang berkomunikasi utamanya melalui serangkaian helaan napas pasrah, akhirnya memberikan pencerahan.

"Oh, situs itu," kata Rini, sambil memutar bola matanya begitu keras hingga Budi khawatir bola mata itu akan lepas landas. "Itu bukan *sekadar* situs, Budi. Itu adalah manifestasi digital dari struktur birokrasi perusahaan kita. Setiap lapisan `div` itu mewakili satu lapisan departemen atau sub-departemen atau komite ad-hoc untuk membahas warna staples."

Kepala Budi mulai pusing. Jadi, `div` di dalam `div` di dalam `div`... itu bukan kesalahan coding, tapi *fitur*? Struktur HTML itu secara harfiah adalah peta organisasi? Dan CSS yang rumit itu adalah... hukum perusahaan yang ditulis dalam bahasa styling?

"Jadi, kalau saya mau mengubah `padding` tombol 'Ajukan' itu..." Budi memulai.

"Kamu harus mengajukan permohonan perubahan CSS melalui sistem," potong Rini. "Permohonan itu akan diproses oleh `div` yang relevan. Dalam kasusmu, tombol itu ada di kedalaman... yah, coba hitung saja. Mungkin sekitar lapisan 7G?"

Lapisan 7G. Budi bahkan tidak tahu ada lantai 7 di gedung itu, apalagi sub-bagian G. Ini mulai terasa seperti petualangan birokrasi yang absurd.

## Perdebatan Sengit Tentang Padding dan Hakikat Keberadaan

Berbekal tekad nekat dan selembar formulir yang baru dicetak (yang ironisnya harus dia unduh dari situs yang ingin dia perbaiki), Budi memulai perjalanannya mencari Departemen Pemrosesan Formulir Lapisan 7G. Setelah bertanya pada tiga satpam yang berbeda (yang pertama mengarahkannya ke toilet, yang kedua ke kantin, yang ketiga hanya mengangkat bahu), dia akhirnya menemukan sebuah pintu tanpa tanda di sub-basement 3, diapit oleh mesin fotokopi yang meratap pelan dan tumpukan map berwarna krem yang menggunung seperti peradaban yang terlupakan.

Ruangan di baliknya persis seperti yang dibayangkan Budi jika Salvador Dali diminta mendesain kantor pajak. Meja-meja melengkung aneh, lampu neon berkedip dengan ritme yang tidak menyenangkan, dan udaranya berbau debu arsip dan keputusasaan ringan. Di salah satu meja duduk seorang pria berkacamata tebal yang sedang menatap selembar kertas dengan konsentrasi seorang filsuf yang merenungkan makna keberadaan semesta, atau mungkin hanya daftar belanjaan.

"Permisi," kata Budi ragu. "Saya dari Optimalisasi Sinergi Digital. Saya perlu persetujuan untuk mengubah CSS di Lapisan 7G."

Pria itu mendongak, matanya membesar di balik lensa tebalnya. "Lapisan 7G? CSS? Perubahan? Apakah Anda sudah mengisi Formulir 77B/IX Revisi Omega, dengan lampiran persetujuan dari Komite Peninjauan Estetika Tombol Sub-Bagian F?"

"Saya... saya punya ini," kata Budi, menyodorkan formulirnya.

Pria itu mengambilnya dengan hati-hati, seolah itu adalah artefak rapuh. Dia membacanya, lalu mengerutkan kening. "Anda ingin mengubah `padding-left` dari `10px` menjadi `12px`?" tanyanya, nadanya menyiratkan bahwa Budi baru saja mengusulkan untuk melukis ulang Monas dengan cat kuku warna pink.

"Iya, Pak. Supaya tombolnya tidak terlalu ke kiri," jelas Budi.

"Tapi `10px` adalah standar yang telah ditetapkan oleh Sub-Komite Tata Letak Digital Lapisan 6H pada kuartal ketiga tahun fiskal 1998!" seru pria itu. "Mengubahnya menjadi `12px` bisa menimbulkan preseden berbahaya! Bagaimana jika semua orang mulai menginginkan `padding` 12 piksel? Kekacauan! Anarki visual!"

Terjadilah perdebatan sengit selama hampir satu jam, bukan tentang efisiensi atau kegunaan, tetapi tentang implikasi filosofis dari dua piksel tambahan, sejarah penggunaan `padding` ganjil versus genap dalam tradisi desain korporat, dan apakah perubahan ini akan mengganggu keseimbangan *feng shui* digital perusahaan. Budi merasa otaknya mulai meleleh. Konsep bilangan tak berhingga terasa jauh lebih sederhana daripada logika birokrasi ini.

## Ketika Selector Terakhir Akhirnya Dipanggil

Entah bagaimana, setelah menjanjikan untuk mengisi tiga formulir tambahan dan menghadiri seminar wajib selama setengah hari tentang "Pentingnya Konsistensi Padding dalam Membangun Budaya Perusahaan yang Solid", Budi akhirnya mendapatkan stempel persetujuan yang tampak seperti hieroglif Mesir kuno. Kembali ke mejanya, dengan tangan gemetar karena kafein dan frustrasi eksistensial, dia mengetikkan selector CSS pamungkas yang menyasar lapisan terdalam yang bisa dia identifikasi, tepat sebelum struktur itu tampak menghilang ke dalam singularitas digital:

`body #wrapper > .main-container > div > ...[76 lapisan div lagi]... > .tombol-aneh-itu { padding-left: 12px !important; /* Demi Kemanusiaan! */ }`

Dia menekan Enter. Layar berkedip. Untuk sesaat, tidak terjadi apa-apa. Lalu, sesuatu yang aneh terjadi. Alih-alih tombol "Ajukan" bergeser 2 piksel ke kanan, seluruh halaman web mulai bergetar. Struktur `div` yang tadinya tak terlihat mulai runtuh, satu per satu, seperti domino kosmik. Teks dan gambar yang tersembunyi di lapisan-lapisan dalam mulai bermunculan—memo-memo lama, draf kebijakan yang terlupakan, notulen rapat tentang warna karpet lobi dari tahun 1987.

Ternyata, `div` itu tidak benar-benar tak berhingga. Hanya *sangat, sangat, sangat* banyak, akumulasi dari puluhan tahun prosedur, aturan, dan lapisan manajemen yang ditambahkan tanpa pernah ada yang dihapus. Situs itu bukan hanya representasi birokrasi; itu adalah *penjara digital* untuk semua kerumitan yang tidak perlu itu. Dengan mengubah CSS di lapisan terdalam yang *masih relevan*, Budi secara tidak sengaja menarik sumbat penyangga terakhir. Seluruh struktur runtuh ke dalam dirinya sendiri, seperti lubang hitam birokratis yang akhirnya menyerah pada entropi.

Hasilnya? Situs internal menjadi sangat sederhana. Hanya ada satu halaman utama dengan tautan ke formulir cuti. Tidak ada lagi lapisan 7G. Tidak ada lagi perdebatan tentang padding. Semuanya efisien dan bersih.

Tentu saja, Budi segera dipanggil ke HRD dan dipecat dengan alasan "menyebabkan restrukturisasi organisasi fundamental tanpa otorisasi melalui manipulasi kode Cascading Style Sheet".

Kini, duduk di sebuah kafe independen yang menyajikan kopi yang benar-benar enak, Budi merenung. Mungkin memang benar apa kata Pak Joko. Beberapa div memang lebih dalam dari yang lain. Dan beberapa pekerjaan lebih absurd dari yang lain. Tapi setidaknya, sekarang dia punya waktu luang tak terbatas—konsep yang jauh lebih menyenangkan daripada `div` tak berhingga.

---
**Illustration:** "A disheveled office worker, Budi, looking bewildered as he stares at a computer screen showing infinitely nested square `<div>` code collapsing like digital dominoes into a vortex, revealing bizarre old memos and forgotten forms floating out. Next to him, a steaming mug of terrible coffee sits beside a wilting cactus. The office background should look absurdly bureaucratic and slightly surreal, maybe with files stacked to the ceiling."