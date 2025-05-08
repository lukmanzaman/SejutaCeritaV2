# Kode Ketampanan Kelas Ekonomi

## Bab Satu: Di Mana Estetika Bertemu Anggaran Tipis

Baskoro Tanjung, seorang individu yang namanya terdengar jauh lebih megah daripada kondisi rekening banknya, adalah seorang desainer web paruh waktu dan penggemar berat barang-barang yang *terinspirasi* dari merek ternama paruh waktu lainnya. Sehari-hari, ia berjuang melawan permintaan klien yang menginginkan tampilan situs sekelas istana Buckingham dengan dana setara warung tegal. Pekerjaan ini, menurut Baskoro, mirip seperti mencoba membangun replika Taj Mahal menggunakan tusuk gigi dan lem kanji – menantang secara artistik, namun sangat mungkin berakhir dengan kekecewaan dan jari yang lengket.

Kantornya, yang lebih mirip lemari besar dengan jendela daripada ruang kerja profesional, dipenuhi artefak-artefak aspirasi KW. Ada jam tangan ‘Rollex’ (dengan dua L, untuk menegaskan keunikannya) yang jarum detiknya bergerak dengan semangat tersendat-sendat, seolah sedang mempertimbangkan ulang pilihan karirnya. Ada juga tas laptop ‘Prado’ (bukan Prada, mohon dicatat perbedaannya) yang resletingnya memiliki kecenderungan misterius untuk macet tepat saat dibutuhkan. Bagi Baskoro, barang-barang ini bukan sekadar imitasi; mereka adalah monumen pengingat bahwa selera tingginya beroperasi pada frekuensi yang berbeda dengan daya belinya.

Hari itu, Baskoro sedang menghadapi tantangan terberatnya: Nyonya Adiwangsa, seorang sosialita paruh baya yang percaya bahwa *font Comic Sans* adalah puncak keeleganan digital, menuntut sebuah website untuk lini produk *skincare* terbarunya ("Serum Anti-Gravitasi Plasenta Siput"). Permintaannya spesifik: website harus terlihat "mahal", "berkelas", dan "membuat orang lain merasa miskin hanya dengan melihatnya". Anggarannya? Cukup untuk membeli kopi dan donat selama seminggu, itupun jika Baskoro rela melewatkan donatnya.

## Bab Dua: Sebuah Penemuan yang Secara Sintaksis Meragukan

Dalam keputusasaan tingkat lanjut, biasanya dicapai setelah dosis kafein keempat dan tatapan kosong ke layar selama dua jam, Baskoro mulai bermain-main dengan kode CSS. Ia mencoba membuat *gradient* super kompleks yang meniru kilauan emas murni pada sebuah tombol virtual bertuliskan "Beli Sekarang (Jika Mampu)". Ia mengetik properti-properti aneh, kombinasi warna heksadesimal yang mungkin hanya masuk akal bagi lebah ultraviolet, dan menambahkan *selector* yang begitu spesifik hingga menarget elemen `<p>` ketiga dalam `<div>` kelima yang merupakan anak dari `<body>` hanya jika hari itu Selasa dan bulan sedang purnama.

```css
.tombol-kemewahan-maksimal:hover {
  background: linear-gradient(145deg, #FFD700, #E4C400, #B8860B, #F0E68C);
  box-shadow: 0 0 20px 5px rgba(255, 215, 0, 0.8), inset 0 0 10px #FFFACD;
  transform: scale(1.05) rotate(1deg); /* Sedikit miring untuk efek 'effortless chic' */
  font-family: 'Times New Roman', serif; /* Karena klasik selalu mahal, kan? */
  border: 1px dashed #DAA520; /* Garis putus-putus? Kenapa tidak? */
}
```

Saat itulah keanehan terjadi. Ketika *preview* kode itu aktif di layar monitornya yang sedikit berdebu, pantulan jam tangan ‘Rollex’ KW-nya di permukaan layar tiba-tiba tampak… berbeda. Kilauannya lebih tajam, warna emasnya lebih dalam, bahkan gerakan jarum detiknya yang biasanya ragu-ragu kini tampak lebih mantap dan berwibawa. Seolah-olah CSS yang ia tulis tidak hanya menata elemen HTML, tetapi juga merembes ke realitas piksel-piksel pantulan, khusus untuk objek-objek berkategori "aspiratif". Baskoro mengucek matanya. Pasti efek kafein. Tapi ketika ia menghapus kode CSS tadi, pantulan jamnya kembali kusam seperti biasa. Ia mengetiknya lagi, dan *voila!* Jam tangan KW itu kembali bersinar dalam pantulan.

"Ini… ini tidak mungkin," gumam Baskoro, merasakan campuran antara kegembiraan ilmiah dan ketakutan bahwa ia akhirnya benar-benar kehilangan kewarasannya.

## Bab Tiga: Eksperimen dalam Estetika Artifisial

Baskoro, didorong oleh penemuan yang berpotensi mengubah nasib barang-barang KW di seluruh dunia (atau setidaknya di mejanya), mulai bereksperimen liar. Ia membuat kelas CSS bernama `.tas-prado-upgrade` dan mengisinya dengan properti yang meniru tekstur kulit Italia asli, lengkap dengan `text-shadow` halus untuk mensimulasikan jahitan tangan yang presisi. Ia menempelkan *sticky note* dengan tulisan `<div class="tas-prado-upgrade"></div>` di layar, tepat di atas pantulan tas laptop ‘Prado’-nya. Hasilnya menakjubkan – dalam pantulan layar, tas itu kini tampak memiliki kilau kulit mewah yang meyakinkan, seolah baru saja keluar dari butik di Milan, bukan dari emperan toko di Mangga Dua.

Dia melanjutkan. Sepatu ‘Adidos’ (satu D saja, efisiensi!) miliknya mendapat kelas `.sepatu-lari-cepat-kaya` dengan properti `animation` yang membuatnya tampak selalu bersih mengkilap dalam pantulan. Bahkan mug kopinya yang bertuliskan "World's Okayest Web Designer" (hadiah dari dirinya sendiri) ia beri ID `#mug-keramik-kerajaan` dengan `border-radius` sempurna dan efek `filter: brightness(1.1)` agar terlihat seperti porselen Dinasti Ming.

Obsesinya berkembang. Ia mulai melihat dunia dalam kode. Macet di jalan? Itu pasti karena `z-index` mobil depannya terlalu tinggi. Hujan deras? Jelas `overflow: visible;` pada awan. Nyonya Adiwangsa menelepon lagi, mengeluhkan *font* yang kurang "berkilau"? Baskoro hampir saja menyarankan untuk menambahkan `text-shadow: 0 0 5px gold;` pada suara Nyonya Adiwangsa.

Ia bahkan menggunakan teknik ini untuk "memperbaiki" foto-foto liburannya yang diambil di pantai Ancol agar terlihat seperti di Maladewa, hanya dengan menerapkan CSS pada *thumbnail* di komputernya. (`body.ancol { background-image: url('maldives_beach.jpg') !important; }`). Tentu saja, ini hanya berfungsi di layarnya, menciptakan semesta paralel pribadi di mana Baskoro adalah jetset internasional yang terjebak dalam tubuh desainer web kelas menengah.

## Bab Empat: Presentasi yang Menyilaukan (Secara Literal dan Metaforis)

Hari presentasi final untuk website Nyonya Adiwangsa tiba. Baskoro merasa siap. Ia telah menyiapkan *slideshow* interaktif di mana setiap elemen, dari logo hingga tombol *checkout*, diberi sentuhan CSS KW-Enhancer ciptaannya. Ia yakin Nyonya Adiwangsa akan terpesona oleh kemewahan digital yang ia sulap.

Ruang rapat Nyonya Adiwangsa, tidak seperti kantor Baskoro, benar-benar mewah. Ada lukisan abstrak mahal di dinding, kursi kulit asli yang berderit lembut saat diduduki, dan meja mahoni solid yang mungkin lebih tua dari negara Indonesia. Nyonya Adiwangsa duduk di ujung meja, didampingi manajer pemasarannya yang tampak tegang, Tuan Hartono, yang mengenakan jam tangan Swiss asli yang harganya setara DP rumah Baskoro.

Baskoro menghubungkan laptopnya ke proyektor raksasa. Layar menyala, menampilkan halaman depan website *skincare* plasenta siput. Dan memang, tampilannya luar biasa. Tombol-tombol berkilauan, gambar produk tampak sebening kristal, *font* yang dipilih (bukan Comic Sans, syukurlah) memancarkan aura kemahalan. Nyonya Adiwangsa tampak terkesan, matanya berbinar.

Namun, saat Baskoro mengklik ke halaman 'Tentang Kami', sesuatu yang aneh terjadi. *Glitch*. Entah karena proyektor canggih itu memiliki resolusi terlalu tinggi, atau karena Baskoro lupa menambahkan `!important` pada salah satu properti CSS-nya, efek KW-Enhancer mulai bertingkah liar.

Alih-alih hanya mempengaruhi elemen website, kode CSS itu tampaknya bocor dan mulai "menata ulang" persepsi visual objek *di dunia nyata* yang tertangkap kamera laptop dan diproyeksikan ke layar. Tiba-tiba, jam tangan Swiss asli Tuan Hartono di layar proyektor tampak seperti plastik murahan, kilauannya pudar, mereknya terlihat seperti stiker yang salah tempel. Lukisan abstrak di dinding, melalui lensa proyektor, kini tampak seperti cetakan poster IKEA. Kursi kulit asli itu? Di layar, terlihat seperti sofa imitasi pecah-pecah dari toko furnitur diskon.

Sebaliknya, kemeja katun biasa Baskoro yang dibeli saat diskon lebaran, di layar proyektor, tampak ditenun dari sutra terbaik, dengan kerah yang begitu tajam seolah bisa memotong kertas. Jam tangan ‘Rollex’ KW-nya bersinar begitu terang hingga hampir menyilaukan, jarum detiknya bergerak dengan keanggunan presisi atomik. Tas laptop ‘Prado’ miliknya yang tergeletak di lantai, di layar, memancarkan aura kulit eksotis yang lembut.

Keheningan canggung menyelimuti ruangan, hanya dipecah oleh suara dengung proyektor dan detak jam tangan asli Tuan Hartono yang kini terdengar mengejek. Nyonya Adiwangsa menatap layar, lalu ke Baskoro, lalu kembali ke layar. Ekspresinya berubah dari terkesan menjadi bingung, lalu menjadi murka.

"Apakah ini... semacam lelucon, Tuan Tanjung?" desis Nyonya Adiwangsa, suaranya sedingin nitrogen cair. "Apakah Anda mencoba mengatakan bahwa barang-barang *saya* terlihat... murahan?"

Tuan Hartono hanya bisa menatap nanar pada pantulan jam tangannya yang terhina di layar raksasa. Baskoro membeku, menyadari bahwa CSS-nya tidak hanya meningkatkan tampilan KW, tapi juga secara brutal merendahkan yang asli. Ironi yang begitu pahit hingga ia bisa merasakannya di ujung lidah, seperti kopi basi tanpa gula.

## Bab Lima: Resolusi Rendah

Proyek itu, tentu saja, dibatalkan seketika. Baskoro diantar keluar gedung dengan sopan namun tegas, membawa serta laptopnya yang kini terasa seperti kotak Pandora berisi kode-kode berbahaya.

Dalam perjalanan pulang di bus kota yang penuh sesak (karena anggaran kini lebih tipis dari sebelumnya), Baskoro menatap jam tangan ‘Rollex’ KW-nya. Tanpa pantulan layar magis, jam itu kembali menjadi dirinya sendiri: sepotong logam dan plastik yang berusaha keras menjadi sesuatu yang bukan dirinya.

Malam itu, Baskoro melakukan hal yang paling membebaskan: ia menghapus semua file CSS KW-Enhancer dari komputernya. Ia memandang sekeliling apartemennya, melihat barang-barang KW-nya apa adanya. Tidak ada lagi ilusi digital, hanya realitas sederhana. Anehnya, rasanya tidak terlalu buruk. Mungkin, pikirnya, keindahan sejati tidak terletak pada `background-gradient` yang sempurna atau `box-shadow` yang halus, tetapi pada penerimaan terhadap `<div>` kehidupan yang apa adanya, bahkan jika `padding`-nya sedikit kurang dan `margin`-nya tidak rata.

Keesokan harinya, Baskoro mulai mengerjakan proyek pribadi: sebuah website sederhana untuk pengrajin batik lokal di kampung halamannya. Kodenya bersih, jujur, tanpa efek aneh. Tampilannya mungkin tidak "mahal", tapi asli. Dan entah kenapa, itu terasa jauh lebih memuaskan.

---
**Illustration:** "A chaotic meeting room scene where a giant projector screen displays a website, but hilariously makes the fancy real-world objects (a Swiss watch on a man's wrist, an abstract painting, a leather chair) look like cheap knock-offs, while the presenter's ordinary shirt and fake 'Rollex' watch shine brilliantly on the screen, causing confused and angry expressions from the clients."