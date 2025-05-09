# Perkara Wadah Plastik dan Selector Universal di Rak Paling Bawah

Budi Pengkor menatap pintu kulkas dengan tatapan nanar seorang filsuf yang baru saja kehilangan argumennya melawan seekor kecoa terbang. Bukan sembarang kulkas, ini adalah Kulkas Ajaib Merk "Dingin Maksimal", sebuah peninggalan dari penghuni kos sebelumnya yang kabur sambil berteriak tentang *padding* yang tidak responsif dan *margin* antar telur yang membuatnya pusing tujuh keliling. Di dalamnya, tersimpan harapan terakhir Budi untuk makan malam: sisa rendang pemberian ibunya, terbungkus rapi dalam wadah plastik berwarna oranye cerah. Masalahnya, kulkas ini punya aturan. Aturan yang sangat spesifik, membingungkan, dan tampaknya ditulis dalam bahasa pemrograman yang hanya dipahami oleh desainer web yang terlalu banyak minum kopi luwak oplosan.

## Bab Satu: Di Mana Selector `#rendang-budi` Bersembunyi?

Budi membuka pintu kulkas. Hawa dingin yang menusuk disertai dengungan halus menyambutnya. Rak-rak di dalamnya tersusun rapi, terlalu rapi malah, seperti halaman web yang baru saja dioptimalkan oleh seorang perfeksionis gila. Botol-botol kecap dan saus berdiri tegak dalam formasi `display: flex; justify-content: space-between;`. Telur-telur ayam kampung tersusun dalam pola `grid` yang presisi, masing-masing dengan `gap: 0.5em;` yang konsisten. Sekumpulan tomat ceri tampak mengelompok dengan properti `border-radius: 50%;` yang sempurna.

Namun, wadah rendang oranye kesayangannya tidak terlihat. Padahal Budi yakin seratus persen meletakkannya di rak tengah, tepat di sebelah tahu sutra yang kemarin tampak memiliki `opacity: 0.8;` karena hampir kedaluwarsa.

"Permisi," Budi bergumam pada kulkas, kebiasaan yang muncul setelah seminggu tinggal di kosan Bu Sumiarti yang penuh keanehan ini. "Saya cari elemen dengan ID `#rendang-budi`. Bisa tolong tampilkan?"

Kulkas itu hanya mendengung lebih keras, lampu di dalamnya berkedip sejenak seolah sedang memproses *query*. Lalu, tidak terjadi apa-apa. Rendangnya tetap lenyap.

"Mungkin... `visibility: visible !important;`?" coba Budi lagi, merasa konyol.

Sebagai respons, seikat daun bawang di pojok bawah tiba-tiba melayang sedikit (`transform: translateY(-5px);`) sebelum kembali ke posisi semula. Jelas bukan itu yang Budi maksud.

Frustrasi, Budi mulai menggeser barang-barang lain. Sebuah botol yogurt dengan label "Yogurt Enak Sekali" (parodi terang-terangan dari merek terkenal) tampak memiliki `position: sticky; top: 10px;`, karena ia selalu menempel di bagian atas rak meskipun Budi mendorongnya ke bawah. Sekotak susu UHT ukuran liter jelas-jelas disetel dengan `display: block; width: 100%;`, memakan seluruh lebar rak tanpa ampun.

"Ini pasti gara-gara *z-index*," gerutu Budi. "Rendangku pasti tertimpa elemen lain dengan *z-index* lebih tinggi. Mungkin si terong ungu itu? Tampangnya memang mencurigakan, selalu pakai `box-shadow` aneh."

Ia mencoba menggeser terong ungu yang dimaksud. Terong itu terasa solid dan berat, seolah memiliki properti `user-select: none; pointer-events: none;`. Tidak bisa digerakkan. Budi menghela napas. Mencari rendang di Kulkas Ajaib ini lebih sulit daripada mencari *bug* di kode *legacy* tanpa dokumentasi.

## Bab Dua: Konsultasi dengan Ahli Lokal dan Digital

Merasa kalah, Budi menutup pintu kulkas dan berjalan gontai ke ruang tengah, tempat Bu Sumiarti, sang ibu kos, sedang asyik merajut sesuatu yang bentuknya ambigu antara taplak meja dan topi untuk kucing.

"Bu Sum," sapa Budi lesu. "Kulkasnya... lagi-lagi menyembunyikan makanan saya."

Bu Sumiarti mendongak, kacamatanya melorot di ujung hidung. "Oh, si Dingin Maksimal? Rendangmu yang hilang?" tanyanya dengan nada seolah itu hal paling lumrah di dunia. "Kamu salah taruh kali, Bud."

"Nggak, Bu! Saya yakin taruh di tengah. Tapi sekarang kayak di-`display: none;` gitu."

Bu Sumiarti terkekeh. "Kamu ini ngomongnya aneh-aneh saja. Coba kamu taruh sesajen kecil di depannya. Sepotong biskuit atau permen. Kadang dia suka gitu kalau merasa kurang diperhatikan."

Budi mengernyit. Sesajen? Untuk kulkas? "Itu... bekerja, Bu?"

"Ya kadang kerja, kadang nggak. Tergantung *mood*-nya dia. Atau coba kamu puji warnanya. Bilang saja 'Wah, Dingin Maksimal, warna putihmu hari ini elegan sekali, seperti `background-color: #FFFFFF;` yang murni'."

Logika Bu Sumiarti sama absurdnya dengan kulkas itu sendiri. Budi memutuskan mencari bantuan lain. Ia mengetuk pintu kamar sebelah, kamar Siti Penjaga Warung Kopi Digital. Siti adalah mahasiswi IT semester akhir yang merangkap jadi barista di kafe *hipster* dengan nama "Kafein & Kode".

"Sit, ganggu nggak?" tanya Budi ketika Siti membuka pintu. Kamarnya dipenuhi poster *cheat sheet* berbagai bahasa pemrograman dan tumpukan buku dengan judul seperti "Algoritma Asmara" dan "Debugging Kehidupan".

"Kenapa, Bud? Kulkas lagi?" tebak Siti, sudah hafal masalah klasik Budi.

"Iya. Rendang gue ilang. Gue curiga kena properti `position: absolute;` terus koordinatnya ngaco, atau mungkin `overflow: hidden;` di kontainer raknya."

Siti manggut-manggut serius. "Coba kita inspeksi elemennya." Ia mengambil laptopnya yang ditempeli stiker "CTRL+S Selamatkan Harimu" dan berjalan bersama Budi ke dapur. Dibukanya pintu kulkas.

"Oke," kata Siti sambil menyipitkan mata, laptopnya terbuka di meja terdekat. "Mari kita lihat *source code*... eh, maksudnya isi kulkas ini."

Ia mulai mengamati tata letak makanan. "Hmm, ini menarik. Lihat botol soda ini? Dia punya *pseudo-class* `:hover` yang aneh. Kalau tanganmu mendekat, dia kayak ngasih `transform: scale(1.05);`. Dan coba lihat deretan sosis itu, jelas pakai `flex-direction: row;` tapi kok ada satu yang `align-self: flex-end;`? Dia nyempil sendiri di bawah."

"Rendang gue gimana?" desak Budi.

Siti mengetik sesuatu di laptopnya, seolah sedang mencari solusi di TumpukanMeluap (situs tanya jawab *coding* favoritnya yang namanya sedikit diplesetkan). "Menurut hipotesis gue, rendang lo itu mungkin kena *specificity war*. Ada aturan CSS lain yang lebih spesifik yang nge-override aturan buat `#rendang-budi`. Mungkin aturan global kayak `* { display: none; }` yang aktif secara nggak sengaja?"

"Maksudnya semua isi kulkas bisa hilang?" tanya Budi panik.

"Secara teori... iya. Tapi tenang, biasanya itu cuma berlaku sesaat kalau ada *bug* di *stylesheet* utamanya." Siti menunjuk sepotong keju edam yang tampak sedikit transparan. "Lihat keju itu? Kemarin dia `opacity: 1;` kok. Hari ini jadi `opacity: 0.75;`. Mungkin ada *update* semalam?"

Siti lalu mencoba menerapkan "solusi" versinya. "Coba kita tambahkan *inline style*," gumamnya. Ia mengambil spidol permanen dan menulis di wadah plastik rendang lain (yang kosong) milik Budi: `style="display: block !important; position: relative !important; z-index: 9999 !important;"`.

"Ini buat jaga-jaga kalau lo nemu rendangnya nanti," jelas Siti. "Dengan `!important`, kita memaksa aturan ini jadi prioritas tertinggi."

Budi menatap spidol dan wadah plastiknya. "Jadi... aku harus nulis kode di semua Tupperware-ku sekarang?"

"Untuk amannya sih, iya," jawab Siti kalem.

## Bab Tiga: Kegilaan Semantik dan Tag yang Salah Tempat

Hari-hari berikutnya menjadi semakin aneh. Budi, mengikuti saran Siti (dan sedikit dari Bu Sumiarti), mulai memperlakukan kulkas dan isinya seperti proyek *frontend development*. Ia memberi label pada setiap wadah makanan dengan penanda yang mirip *class* dan *ID* HTML.

Wadah telur diberi label `.item-telur.protein.mudah-pecah`. Botol susu mendapat `#susu-uht-utama`. Sayuran hijau dikelompokkan dalam `div` imajiner dengan *class* `.kelompok-sayuran.segar`. Bahkan sambal terasi kesayangan Bu Sumiarti diberi *ID* `#sambal-legendaris` dengan catatan tambahan `/* Jangan disentuh atau diubah posisinya! */`.

Anehnya, ini sedikit berhasil. Barang-barang yang diberi label cenderung lebih stabil posisinya. Namun, Kulkas Dingin Maksimal juga mulai menunjukkan perilaku baru yang lebih kompleks.

Suatu pagi, Budi menemukan semua makanan berwarna merah (tomat, paprika merah, apel) berkumpul di satu sudut dengan properti `border: 2px solid red;`. Hari lain, semua minuman bersoda tampak bergetar halus, seolah menjalankan animasi CSS `keyframes` bernama `getar-bahagia`.

Yang paling mengganggu adalah ketika Budi mencoba menyimpan sisa nasi goreng semalam. Ia meletakkannya di wadah biru berlabel `#nasi-goreng-sisa`. Ketika ia menutup pintu kulkas dan membukanya lagi beberapa jam kemudian, nasi goreng itu sudah pindah ke rak paling bawah, terjepit di antara botol air mineral dan sekantong jahe layu. Di wadahnya, seperti ada tulisan tak kasat mata yang hanya bisa dirasakan Budi: `/* Error: Element 'nasi-goreng-sisa' tidak seharusnya berada di dalam kontainer 'rak-tengah'. Dipindahkan ke 'footer-kulkas' */`.

"Dia pikir nasi goreng ini *footer* apa?!" protes Budi pada Siti.

Siti menggaruk dagunya. "Mungkin karena wadahnya biru? Biru sering diasosiasikan dengan *link* atau elemen *non-content* di web. Kulkas ini mungkin salah interpretasi semantik."

"Jadi aku harus ganti warna wadah?"

"Atau bungkus pakai elemen lain," saran Siti. "Coba masukkan wadah biru itu ke dalam kantong plastik bening. Anggap saja itu *wrapper div*."

Budi mencobanya. Ia membungkus wadah nasi goreng biru dengan kantong plastik transparan. Ajaibnya, keesokan harinya nasi goreng itu tetap berada di rak tengah. Kulkas itu tampaknya menganggap kantong plastik sebagai `<div>` generik yang bisa diletakkan di mana saja.

Namun, masalah utama Budi, rendang oranye itu, masih belum terpecahkan. Wadah itu seolah lenyap ditelan bumi—atau lebih tepatnya, ditelan *stylesheet* kulkas yang rumit.

## Bab Empat: Debugging dengan Cahaya dan Aroma

Budi mulai putus asa. Ia sudah mencoba mendeklarasikan ulang *ID* rendangnya, mencoba mencari dengan *selector* atribut (`[data-makanan="rendang"]`), bahkan mencoba trik Bu Sumiarti dengan menempelkan permen jahe di pintu kulkas (yang hanya membuat semut berdatangan).

Suatu malam, saat sedang menatap nanar ke dalam kulkas yang menyala temaram, Budi memperhatikan sesuatu yang aneh. Di rak paling bawah, di belakang deretan botol sirup dan acar, ada sebatang daun bawang yang bersinar redup. Bukan sinar lampu kulkas, tapi sinar dari dalam daun bawang itu sendiri. Warnanya hijau neon lembut.

Budi teringat pernah membeli daun bawang itu beberapa minggu lalu karena tertarik dengan labelnya yang bertuliskan "Daun Bawang Spesial: Mengandung Iluminasi Alami (Non-GMO)". Ia pikir itu hanya gimik pemasaran.

Perlahan, Budi meraih daun bawang bercahaya itu. Anehnya, tidak ada perlawanan dari kulkas. Tidak ada `transform` atau `z-index` yang menghalangi. Begitu daun bawang itu berada di tangannya, cahaya hijaunya sedikit menerangi bagian belakang rak bawah.

Dan di sanalah ia melihatnya. Terselip di sudut paling belakang, terjepit di antara dinding kulkas dan kompresor (yang secara metaforis mungkin adalah bagian *backend* kulkas ini), adalah wadah oranye berisi rendang kesayangannya. Wadah itu tampak sedikit penyok dan warnanya agak pudar, seolah terkena properti `filter: brightness(0.8) saturate(0.7);`.

"Ketemu!" seru Budi pelan.

Tapi bagaimana cara mengambilnya? Celahnya terlalu sempit. Tangan Budi tidak muat. Sepertinya rendang itu sengaja ditempatkan di area dengan `padding: 0; margin: 0;` dan dikelilingi elemen lain yang `float: left;` dan `float: right;`, menciptakan ruang negatif yang mustahil dijangkau.

Budi berpikir keras. Bagaimana cara menarget elemen yang terjepit seperti ini? Ia teringat pelajaran CSS dasar dari Siti. *Selector*! Tapi *selector* apa yang bisa menembus kekacauan ini?

Ia melihat daun bawang bercahaya di tangannya. Cahaya hijaunya seolah memberinya ide. Bagaimana jika... cahaya ini bisa berfungsi sebagai *pointer* atau *cursor*?

Dengan hati-hati, Budi mengarahkan ujung daun bawang bercahaya itu ke arah wadah rendang. Ia membayangkan sedang menulis *selector* di kepalanya: `#rak-bawah > .sudut-tersembunyi > #rendang-budi`.

Tiba-tiba, daun bawang itu berkedip lebih terang. Terdengar bunyi *klik* halus dari dalam kulkas, seperti suara *event listener* yang terpicu. Dan perlahan, sangat perlahan, wadah rendang oranye itu mulai bergeser. Ia meluncur keluar dari celah sempit itu seolah sedang menjalankan animasi `transition: transform 0.5s ease-out;`. Wadah itu berhenti tepat di depan Budi, di area rak yang lapang.

Budi ternganga. Ia berhasil. Entah bagaimana, daun bawang bercahaya itu berfungsi sebagai alat *debug* atau mungkin *remote control* super spesifik untuk Kulkas Dingin Maksimal.

## Bab Lima: Kesimpulan Sementara dan Martabak Keju

Budi segera menyambar wadah rendangnya. Aromanya masih surgawi, meskipun sedikit dingin. Ia menutup pintu kulkas dengan perasaan lega sekaligus bingung. Misteri hilangnya rendang terpecahkan, tapi misteri kulkas itu sendiri semakin dalam.

Apakah daun bawang itu semacam *admin access*? Apakah kulkas ini sebenarnya adalah antarmuka fisik ke dimensi lain yang diatur oleh CSS? Pertanyaan-pertanyaan itu berputar di kepala Budi.

Ia membawa rendangnya ke meja makan, siap untuk menghangatkannya. Tapi kemudian ia berhenti. Setelah semua perjuangan ini, setelah berurusan dengan *selector*, *pseudo-class*, *z-index*, dan daun bawang bercahaya... ia tiba-tiba merasa lelah. Keinginan makan rendangnya entah kenapa menguap.

Budi meletakkan wadah rendang itu di meja. Ia mengambil ponselnya.

"Halo, Bang Martabak?" sapanya ke telepon. "Pesen martabak manis keju satu, ya. Ekstra keju, susunya dibanyakin. Antar ke Kosan Bu Sumiarti, kamar nomor 3. Iya, yang kulkasnya suka ngatur-ngatur itu."

Mungkin, pikir Budi, terkadang solusi paling elegan bukanlah memahami sistem yang rumit, tapi mengabaikannya sama sekali dan memesan martabak. Kulkas Dingin Maksimal bisa terus mengatur `display` dan `position` isinya sesuka hati. Malam ini, Budi akan menikmati `<div>` martabak keju dengan `padding` kebahagiaan yang melimpah. Rendang itu? Mungkin besok ia akan memberinya `class="prioritas-rendah"` dan melihat apa yang terjadi. Atau mungkin tidak. Mungkin ia akan membiarkannya saja, sebagai monumen kecil untuk absurditas kehidupannya di kosan itu.

---
**Illustration:** "An overhead view inside a refrigerator. Eggs are arranged in a perfect CSS grid layout. Bottles stand neatly aligned via flexbox. A single spring onion glows with a soft green neon light in the corner. In the very back, barely visible behind other items, a bright orange Tupperware container labeled '#rendang-budi' is squished into an impossibly tight space, looking slightly faded."