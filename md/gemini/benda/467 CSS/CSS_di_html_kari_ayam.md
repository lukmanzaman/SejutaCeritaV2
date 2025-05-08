# Kode Merah Marun dan Sendok Kari

## Sebuah Senin Pagi yang Sangat Inline-Block

Budi Santosa, atau Budos sebagaimana ia lebih suka (atau lebih tepatnya, terpaksa suka karena nama itu telanjur menempel seperti `position: sticky;` yang salah konfigurasi), sedang menatap layar komputernya dengan intensitas yang biasanya hanya diperuntukkan bagi acara final kejuaraan dunia menatap dinding atau kompetisi siapa yang bisa menahan napas paling lama sambil memikirkan arti angka 42. Di layar, sebuah halaman web menolak untuk bekerja sama. Lebih spesifik lagi, sebuah kotak berwarna merah marun (`#800000`) bersikeras untuk melayang ke pojok kiri atas, menutupi logo klien yang harganya mungkin setara dengan PDB sebuah negara kecil di Pasifik.

"Ini tidak mungkin," gumam Budos, jemarinya menari panik di atas keyboard, mencoba segala kombinasi properti CSS yang bisa ia pikirkan. `float: none;`, `clear: both;`, `position: relative !important;`, bahkan `display: none;` yang putus asa, yang tentu saja menghilangkan kotaknya sama sekali, yang juga bukan solusi.

Ponselnya berdering dengan nada dering standar yang terdengar seperti jeritan elektronik minta tolong. Bu Laras, atasannya.

"Budos! Bagaimana progres *website* Pak Handoko? Beliau ingin *launching* besok pagi! Dan pastikan warna merah marunnya itu benar-benar marun, ya? Bukan merah hati, bukan merah bata. Marun! Seperti warna sofa beludru di ruang tamunya. Penting!" Suara Bu Laras terdengar seperti campuran antara desibel alarm kebakaran dan semangat motivator yang baru minum tiga gelas espresso.

"Iya, Bu. Sedang saya kerjakan. Ada sedikit... uhm... anomali visual dengan elemen marunnya, Bu," jawab Budos, mencoba terdengar tenang padahal di dalam kepalanya terjadi perang saudara antara logika dan keputusasaan.

"Anomali? Tidak ada anomali dalam kamus Pak Handoko, Budos! Adanya hanya 'sempurna' atau 'Anda saya pecat'. Bereskan!" Klik. Panggilan berakhir.

Budos menghela napas panjang yang terdengar seperti ban kempes. Merah marun `#800000`. Kenapa harus warna itu? Warna itu seolah memiliki kehendak sendiri, menentang hukum fisika digital, dan secara aktif berusaha merusak karirnya. Ia butuh pelarian. Ia butuh makan siang. Ia butuh sesuatu yang tidak berwarna `#800000`.

## Intermezzo Santan dan Selector

Lorong-lorong belakang kawasan perkantoran adalah labirin beton dan aroma masakan yang meragukan. Namun, di salah satu tikungan yang paling tidak menjanjikan, terselip sebuah warung makan kecil tanpa papan nama, hanya aroma kari ayam yang begitu kuat hingga mampu menarik molekul udara dari hidung pejalan kaki yang berjarak tiga blok. Ini adalah warung legendaris Pak Karmin, tempat yang menurut rumor hanya bisa ditemukan oleh mereka yang benar-benar lapar atau benar-benar tersesat.

Budos masuk. Interiornya sempit, hanya beberapa meja reyot dan dinding yang dihiasi kalender tahun 1997. Pak Karmin sendiri, seorang pria tua dengan senyum penuh teka-teki dan celemek yang warnanya sudah menyerah pada identitas aslinya, sedang sibuk di dapur terbuka kecilnya.

"Kari ayam satu, Pak," pesan Budos.

Pak Karmin mengangguk tanpa menoleh, tangannya bergerak lincah menuangkan santan, menaburkan rempah, mengaduk dengan sendok kayu besar yang tampak setua kalender di dinding. Yang menarik perhatian Budos adalah buku catatan kumal di sebelah kompor. Pak Karmin sesekali melirik buku itu, lalu menambahkan sesuatu ke dalam wajan. Penasaran, Budos mencoba mengintip.

Tulisannya aneh. Bukan daftar bahan biasa. Terlihat seperti...

```css
.ayam-potong {
  padding: 2 ruas jari jahe;
  margin-bottom: 1 sdt ketumbar bubuk;
  border-radius: 5 lembar daun jeruk; /* Agak melengkung rasanya */
  background-color: kunyit;
}

#kuah-santan ::before {
  content: "Serai geprek";
  display: block;
  font-weight: bold; /* Harus terasa kuat! */
}
```

Budos mengucek matanya. Apakah ia salah lihat? Resep kari ayam ditulis dalam sintaks mirip CSS? Pak Karmin menangkap basah Budos yang sedang melongo.

"Ah, ini? Catatan lama," kata Pak Karmin sambil tersenyum misterius. "Keseimbangan properti itu penting, Nak. Terlalu banyak `padding` jahe, nanti rasanya jadi aneh. `Margin` antar bumbu juga harus pas."

Budos hanya bisa mengangguk kaku, otaknya mencoba memproses informasi yang tidak kompatibel ini. Kari ayam disajikan. Aromanya surgawi. Rasanya... luar biasa. Lupakan CSS, lupakan Bu Laras, lupakan `#800000`. Ini adalah kebahagiaan dalam mangkuk.

## Korelasi Kausalitas Kuliner Komputasi

Kembali ke kantor dengan perut kenyang dan semangat baru (yang ironisnya didorong oleh sesuatu yang mirip dengan pekerjaannya), Budos kembali menghadapi si kotak merah marun durjana. Ia mencoba pendekatan baru, menggunakan `grid` alih-alih `flexbox`. Ia menekan F5. Halaman dimuat ulang. Kotak merah marun itu... masih di pojok kiri atas, seolah mengejeknya.

Tiba-tiba, Budos teringat rasa kari ayam tadi siang. Entah kenapa, ada sedikit rasa getir yang aneh di ujung lidahnya setelah suapan terakhir. Apakah hanya perasaannya saja?

Besoknya, Budos kembali ke warung Pak Karmin. Kali ini, sebelum makan, ia iseng mencoba solusi lain untuk bug CSS-nya di laptop kantor via remote desktop. Ia mengganti `#800000` dengan `maroon` (nama warna CSS). Hasilnya sama saja, kotak itu tetap membangkang. Ia lalu memesan kari ayam.

Aneh. Kari ayam hari ini terasa hambar. Seperti ada elemen penting yang hilang. Pak Karmin tampak sedikit murung. "Keseimbangan properti agak terganggu hari ini, Nak," gumamnya.

Hari ketiga, Budos mencoba trik CSS paling kotor: membungkus kotak merah marun itu dalam tiga lapis `div` kosong dan menerapkan transformasi `translate(0,0)` yang tidak perlu. Ia menekan F5. Gagal total. Siangnya, ia ke warung Pak Karmin lagi. Kari ayamnya? Pedas luar biasa. Lidahnya serasa terbakar, butuh `z-index: 9999;` untuk air putih. Pak Karmin mengeluh tentang "rempah yang terlalu dominan".

Sebuah bola lampu imajiner, mungkin bertenaga kentang dan kabel jumper, menyala di atas kepala Budos. Pola ini terlalu aneh untuk jadi kebetulan. Setiap kali ia mencoba memperbaiki bug CSS `#800000`, rasa kari ayam Pak Karmin berubah! Mungkinkah... mungkinkah ada hubungan kausal antara kode hex merah marun dan resep kari ayam legendaris itu? Ini gila. Ini absurd. Ini... sangat mungkin terjadi di dunia yang juga menghasilkan Bu Laras dan kalender tahun 1997.

## Debugging di Dunia Nyata

Budos memutuskan untuk melakukan investigasi. Bukan investigasi kode, tapi investigasi dunia nyata. Ia mulai sering nongkrong di warung Pak Karmin, bukan hanya untuk makan, tapi untuk mengamati. Ia bertanya pada Pak Karmin tentang "properti" dan "elemen" dalam masakannya.

"Oh, semua harus selaras, Nak," jawab Pak Karmin sambil mengaduk santan. "Seperti alam semesta. Jika satu elemen terlalu kuat, yang lain akan terpengaruh. Misalnya, jika 'api' kompor terlalu besar (`font-size: large;` kalau pakai istilahmu), 'air' santan bisa pecah (`display: broken;`). Keseimbangan!"

Jawaban itu sama sekali tidak membantu, tapi malah memperkuat kecurigaan absurd Budos. Ia kembali ke kantor, kali ini bukan untuk memperbaiki CSS, tapi untuk memeriksa log server. Kantornya menempati gedung tua yang sistemnya campur aduk antara teknologi baru dan artefak zaman batu digital. Setelah menggali berjam-jam melewati laporan error yang tidak relevan dan peringatan sistem yang sudah basi, ia menemukan sebuah entri aneh dari beberapa tahun lalu di log server utama yang terletak di ruang bawah tanah:

`WARN: Anomali Frekuensi Rendah Terdeteksi saat Rendering Heksadesimal Tertentu (rentang #7Fxxxx - #81xxxx). Sumber tidak diketahui. Rekomendasi: Abaikan.`

Rentang `#7Fxxxx - #81xxxx`. Itu mencakup `#800000`! Anomali frekuensi rendah? Budos bergegas ke ruang bawah tanah, sebuah tempat lembap yang lebih mirip gua daripada ruang server, dipenuhi dengungan mesin dan bau debu purba. Di sana, server utama berdenyut seperti jantung mekanis yang kelelahan. Dan di dekatnya, tersembunyi di balik tumpukan kabel, ada... sebuah microwave tua berkarat yang entah kenapa tersambung ke stop kontak yang sama dengan server.

Tunggu dulu. Warung Pak Karmin berada persis di atas ruang bawah tanah ini! Mungkinkah...

Sebuah teori liar terbentuk: Server utama kepanasan setiap kali memproses warna merah marun sialan itu. Panas berlebih menghasilkan frekuensi aneh. Frekuensi itu mengganggu microwave tua di dapur Pak Karmin, yang (dan ini bagian paling absurd) Pak Karmin gunakan secara diam-diam untuk menghangatkan *pasta bumbu rahasia* kari ayamnya sebelum dicampur ke kuah! Setiap kali Budos memicu bug, microwave itu mengacaukan molekul bumbu Pak Karmin!

## Solusi Kipas Angin dan Akhir yang Lezat

Ini adalah momen penentuan. Budos bisa saja melaporkan temuan gilanya ini ke Bu Laras, yang mungkin akan mengirimnya ke evaluasi kejiwaan. Atau... ia bisa melakukan apa yang selalu dilakukan oleh para insinyur sejati: mencari solusi praktis yang tidak melibatkan penjelasan rumit.

Ia melihat kipas angin kecil di sudut ruangan, mungkin peninggalan teknisi sebelumnya yang juga menyerah pada panas. Budos mencabut kabel microwave (maaf, Pak Karmin), lalu mengarahkan kipas angin itu langsung ke unit pendingin server utama. Ia kembali ke mejanya. Dengan jantung berdebar, ia mengganti semua instance `#800000` menjadi `#8B0000` (DarkRed, yang cukup mirip). Ia menekan F5.

Kotak itu... tetap di tempatnya! Tidak melayang! Tidak menutupi logo! Halaman web itu akhirnya patuh!

Siangnya, Budos nyaris berlari ke warung Pak Karmin. Ia memesan kari ayam dengan perasaan campur aduk antara harapan dan ketakutan akan delusi total. Mangkuk disajikan. Aromanya sempurna. Ia menyendok suapan pertama.

Rasanya... kembali normal! Kaya, gurih, seimbang sempurna. Harmoni properti telah kembali! Pak Karmin tersenyum lebar. "Ah, hari ini alam semesta selaras kembali, Nak!"

Bu Laras menelepon sore itu. "Bagus, Budos! Pak Handoko suka sekali websitenya! Warna merahnya pas katanya! Akhirnya kamu bisa juga ya!"

"Iya, Bu. Cuma butuh... penyesuaian sedikit di *backend*," jawab Budos, menahan senyum. Ia tidak pernah menyentuh backend sama sekali. Ia hanya butuh kipas angin dan sedikit penyesuaian heksadesimal. Rahasia koneksi antara CSS dan kari ayam akan tetap aman bersamanya, tersembunyi di balik firewall kewarasan yang tipis. Setidaknya, sampai server itu kepanasan lagi.

---
**Illustration:** "A slightly frazzled office worker (Budos) wearing headphones is secretly aiming a small desk fan at a large, overheating, old computer server in a damp basement. Next to him, unseen by Budos, the ghost-like apparition of an old, smiling chef (Pak Karmin) floats contentedly while holding a steaming, glowing bowl of chicken curry. The server rack has a faint `#800000` hex code blinking erratically on a tiny screen. The style should be whimsical, slightly absurd, cartoonish yet detailed, reminiscent of humorous sci-fi book covers."