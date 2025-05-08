# Kode Ketat Kaki Lepas

## Sepatu Yang Terlalu Setia Pada Standar Web

Budi Santoso menatap layar komputernya dengan intensitas yang biasanya hanya diperuntukkan bagi serial drama Korea episode terakhir atau proses pemerasan jerawat yang sangat membandel. Di layar, baris-baris kode CSS menari-nari mengejeknya. Targetnya hari ini adalah footer halaman web produk terbaru perusahaan Alas Kaki Angkasa Raya: sepatu lari "AeroStride 9000 - Kini Dengan Lebih Sedikit Gravitasi!". Footer itu, elemen paling bawah yang seharusnya dengan sopan menempel di dasar jendela browser tak peduli seberapa jauh pengguna menggulir, malah melayang-layang seenaknya di tengah halaman seperti balon gas yang kehilangan arah tujuan hidupnya.

"Sialan kau, `position: sticky;`," gumam Budi, jemarinya mengetik dengan kecepatan panik. "Kenapa kau tidak mau menempel? Apa kau punya masalah komitmen?"

Di bawah meja, sesuatu terasa aneh. Kaki kanan Budi, yang terbungkus sepatu kets generik yang masa jayanya sudah lewat beberapa musim lalu, terasa... lengket. Bukan lengket seperti habis menginjak permen karet atau harapan palsu, tapi lengket statis yang ganjil, seolah sol sepatunya tiba-tiba mengembangkan afinitas mendalam pada karpet kantor berwarna beige yang membosankan itu.

"Mungkin cuma listrik statis," pikir Budi, mencoba mengabaikan sensasi itu dan kembali fokus pada footer pemberontak. Dia mencoba `position: fixed;`. Footer itu kini menempel permanen di tengah layar, menutupi gambar produk AeroStride 9000 yang seharusnya menjadi bintang utama. Di bawah meja, kaki kanannya kini terasa kaku, seolah solnya baru saja mengikuti kursus yoga intensif dan mencapai tingkat pencerahan papan kayu.

## Intervensi Manajemen dan Estetika Font

"Bagaimana perkembangan footer digital kita, Budi?" Suara riang Pak Haryono, CEO sekaligus Kepala Departemen Antusiasme Berlebihan Alas Kaki Angkasa Raya, memecah konsentrasi Budi. Pak Haryono adalah tipe pria yang percaya bahwa *cloud computing* melibatkan awan sungguhan dan *firewall* adalah dinding bata anti api di server.

"Sedang diusahakan, Pak," jawab Budi, mencoba menggerakkan kakinya yang terasa semakin aneh. "Properti `sticky` ini agak... alot."

"Alot?" Pak Haryono mendekat, mengintip layar Budi dengan ekspresi seorang arkeolog menemukan artefak kuno. "Sudah coba pakai CSS yang lebih *kuat*? Mungkin tipe industrial? Atau coba saja kau lem footer itu ke bawah pakai lem digital super! Pasti ada plugin untuk itu, kan?"

Budi menghela napas. Menjelaskan konsep *specificity* atau *box model* pada Pak Haryono sama efektifnya dengan mencoba mengajari seekor hamster bermain catur kuantum. "Saya akan coba beberapa pendekatan lain, Pak."

"Bagus! Oh iya," Pak Haryono menunjuk ke bawah meja. "Sepatumu... gayanya agak avant-garde hari ini, ya? Seperti ingin lepas landas sendiri."

Sebelum Budi sempat memproses komentar aneh itu, Brenda, desainer grafis residen yang memandang dunia melalui kacamata filter Instagram bernuansa sinis, melenggang mendekat. "Ini pasti gara-gara fontmu, Bud," katanya tanpa basa-basi, menunjuk sebaris kode. "Kenapa ada `font-family: 'Comic Sans MS';` di sini? Font itu punya aura kekacauan tingkat kosmik. Tidak heran elemenmu melayang dan sepatumu bertingkah aneh."

"Comic Sans?" Budi mengerutkan kening. Dia tidak ingat pernah mengetik font terkutuk itu. Mungkin sisa-sisa kode dari proyek sebelumnya, atau mungkin Brenda sendiri yang iseng menyisipkannya saat Budi mengambil kopi. "Masa font bisa mempengaruhi..."

"Tentu saja bisa!" potong Brenda. "Estetika itu energi, Budi. Energi! Comic Sans itu seperti lubang hitam tipografi, menyedot semua keteraturan di sekitarnya."

Merasa lelah berdebat, Budi memutuskan untuk bersih-bersih. Dia menghapus properti-properti aneh, mengganti Comic Sans dengan Helvetica yang sopan dan dapat diprediksi, lalu, dalam keadaan setengah sadar karena kurang tidur dan frustrasi footer, dia mengetik sesuatu yang seharusnya tidak pernah diketik di bagian HTML, bukan CSS:

`<div class="shoe-sole" style="margin-bottom: 20px;">`

Seharusnya itu `margin-bottom` untuk elemen di *atas* sol sepatu virtual di web, bukan properti inline style pada div `.shoe-sole` itu sendiri. Kesalahan sepele.

*PLOP.*

Bunyi lembut namun tegas terdengar dari bawah meja. Budi menunduk. Sol sepatu kanannya kini tergeletak manis di atas karpet, terpisah sempurna dari bagian atas sepatunya. Jarak antara sol dan sepatunya... yah, kelihatannya sekitar 20 piksel jika diterjemahkan ke skala dunia nyata yang membingungkan ini.

## Sebuah Fitur Bukan Bug

"Ah, Budi! Kerja bagus!" Pak Haryono kembali muncul entah dari mana, matanya berbinar melihat sol sepatu yang terkapar itu. "Kau berhasil mengaktifkan fitur 'Detachable Sole 2.0' kami! Lebih cepat dari jadwal! Seharusnya itu dipicu oleh *script backend* yang rumit, melibatkan algoritma kuantum dan sedikit doa, tapi kau melakukannya hanya dengan... apa itu tadi? CSS?"

Budi menatap kosong dari sol sepatunya ke layar, lalu kembali ke Pak Haryono. "Fitur... Detachable Sole?"

"Tentu saja! Inovasi terbaru kami! Bayangkan, sol yang bisa diganti sesuai mood atau cuaca, dikontrol langsung dari aplikasi ponselmu! Prototipe ini memang agak... sensitif. Kami tidak sengaja mengirim beberapa pasang ke gudang sepatu karyawan biasa. Sepertinya kau beruntung mendapat salah satunya!" Pak Haryono menepuk punggung Budi dengan antusias. "Bagaimana kau melakukannya hanya dengan kode tampilan? Jenius!"

Budi tidak merasa jenius. Dia merasa seperti korban lelucon kosmik yang sangat spesifik. Dia buru-buru menghapus `style="margin-bottom: 20px;"` dari HTML-nya. Sol sepatunya tetap diam di lantai, menolak untuk bersatu kembali dengan induknya.

Brenda menyeringai dari ambang pintu. "Sudah kubilang. Kekacauan Comic Sans sudah terlanjur menyebar. Tidak ada jalan kembali."

"Jangan khawatir!" seru Pak Haryono. "Ini bukan bug, ini fitur tak terduga! Kita bisa pasarkan ini! 'AeroStride 9000: Sepatu dengan Sol yang Bisa Lepas Secara Spontan Saat Anda Paling Tidak Mengharapkannya!' Pasti laku keras di kalangan pencari sensasi!"

## Kembali ke Titik Awal (Dengan Satu Kaki Dingin)

Malam itu, Budi berhasil membuat footer halaman web menempel patuh di bagian bawah layar menggunakan kombinasi `flexbox` dan sedikit sihir CSS yang dia sendiri tidak yakin bagaimana cara kerjanya. Namun, dia pulang dengan satu kaki hanya berkaus kaki, sementara sepatu kanannya kini memiliki ventilasi ekstra di bagian bawah. Solnya dia tinggalkan di kantor, tergeletak di bawah meja seperti pengingat bisu akan bahaya laten yang mengintai di setiap baris kode dan pilihan font yang ceroboh.

Saat berjalan menuju halte bus, merasakan dinginnya trotoar menusuk kaus kakinya, Budi merenung. Mungkin memang ada hubungan misterius antara Cascading Style Sheets dan lapisan karet di bawah alas kaki. Mungkin Brenda benar tentang energi kacau Comic Sans. Atau mungkin, hanya mungkin, dia benar-benar perlu membeli sepatu baru dan memastikan tidak ada prototipe aneh yang menyelinap ke dalam lemarinya lagi. Satu hal yang pasti, kakinya terasa sangat aneh malam ini, dan kali ini, alasannya sama sekali tidak virtual.

---
**Illustration:** "A disheveled office worker staring in disbelief at his computer screen showing CSS code, while one of his sneaker soles lies detached on the floor exactly 20 pixels below the shoe. His enthusiastic boss beams proudly nearby, mistaking the mishap for a feature. The scene has a slightly absurd, chaotic energy, maybe with faint outlines of the Comic Sans font haunting the air."