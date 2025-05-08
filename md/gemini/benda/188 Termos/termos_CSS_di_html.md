# Keajaiban Estetika Wadah Minuman Panas

## Barnaby dan Kerapian Universal

Barnaby Klump adalah pria yang percaya pada keteraturan. Bukan keteraturan jenis membersihkan remah roti dari meja atau menyusun kaus kaki berdasarkan gradasi warna—meskipun ia juga melakukan itu dengan ketelitian yang mengkhawatirkan. Tidak, Barnaby percaya pada jenis keteraturan yang lebih fundamental, jenis yang mengatur alam semesta digital: Cascading Style Sheets, atau yang lebih dikenal sebagai CSS. Baginya, CSS bukanlah sekadar kode untuk membuat halaman web terlihat bagus; itu adalah cetak biru universal untuk bagaimana *seharusnya* segala sesuatu diatur. Mobilnya harus memiliki `margin` yang tepat saat parkir, roti panggangnya harus memiliki `border-radius` yang konsisten, dan percakapan harus mengikuti alur `flexbox` yang logis. Tentu saja, dunia nyata jarang sekali mau bekerja sama, sebuah fakta yang membuatnya sering menghela napas panjang dan bergumam tentang properti `!important` yang disalahgunakan oleh realitas.

Suatu Selasa pagi yang secara visual tidak menyenangkan (langitnya berwarna `#C8C8C8` yang membosankan), sebuah paket tiba untuk Barnaby. Isinya adalah termos. Bukan sembarang termos, tapi sebuah prototipe dari tetangganya yang eksentrik, Profesor Alistair Finch. Profesor Finch adalah tipe ilmuwan yang mungkin akan menciptakan mesin waktu hanya untuk memastikan tehnya diseduh pada suhu yang tepat secara retroaktif. Termos ini, menurut catatan tulisan tangan Profesor yang hampir tidak terbaca (`font-family: 'DokterResepObat', cursive;`), adalah "Wadah Termal dengan Antarmuka Penataan Gaya Dinamis v0.9b".

## Mendesain Pengalaman Termal

Termos itu sendiri tampak aneh. Bentuknya silinder standar, tetapi permukaannya dipenuhi tombol-tombol kecil, dial mini, dan beberapa panel sentuh mungil yang tidak berlabel. Di bagian bawah, ada port USB-C yang tampaknya tidak berfungsi dan sebuah stiker bertuliskan: "Peringatan: Hindari menerapkan status pseudo-interaktif tanpa dokumentasi yang memadai."

Barnaby, tentu saja, mengabaikan peringatan itu seperti ia mengabaikan komentar `<!-- TODO: Refactor this mess -->` dalam kode lamanya. Ia segera melihat potensi termos itu. Ini bukan hanya wadah untuk menjaga teh Earl Grey-nya tetap pada suhu `75deg Celsius`; ini adalah elemen `<div>` fisik yang menunggu untuk ditata!

Ia mulai bereksperimen. Sebuah dial kecil di dekat tutup, ketika diputar, mengubah warna permukaan termos. "Ah, `background-color`," gumam Barnaby puas. Tombol lain tampaknya mengontrol ketebalan garis dekoratif di sekitar bagian tengah. "`border-width`, jelas sekali." Ia menghabiskan satu jam berikutnya mengatur `padding` visual antara tutup dan badan termos, memberikan sedikit `border-radius` pada tepi bawah agar tidak terlihat terlalu kaku (`harsh edges are bad UX`, pikirnya), dan bahkan mencoba menerapkan `linear-gradient` dari biru kobalt ke perak halus.

Brenda, tetangganya yang lain (yang menganggap CSS adalah singkatan dari "Cara Super Sulit" untuk apa pun), mampir untuk meminjam gula. Ia menemukan Barnaby sedang menatap termosnya dengan intensitas seorang ahli bedah saraf yang sedang mengoperasi semut.

"Sedang apa kau, Barnaby?" tanya Brenda, matanya menyipit melihat termos aneh itu.

"Mengoptimalkan estetika wadah minumanku, Brenda," jawab Barnaby tanpa mengalihkan pandangan. "Aku mencoba mencapai kontras rasio minimal 4.5:1 antara warna latar depan virtual dan latar belakang termos sesuai standar WCAG, meskipun secara teknis tidak ada teks di sini. Tapi prinsip tetap prinsip."

Brenda hanya mengangguk pelan, mengambil gula, dan mundur perlahan. Ia sudah belajar untuk tidak bertanya lebih lanjut ketika Barnaby mulai menggunakan akronim yang terdengar seperti nama droid dari film fiksi ilmiah.

## Jebakan Status Pseudo-Interaktif

Selama beberapa hari, Barnaby puas dengan 'desain' termosnya. Warnanya elegan (`#333`), tepinya halus (`border-radius: 8px`), dan secara keseluruhan memancarkan aura efisiensi Skandinavia yang tenang. Tapi kemudian, ia mulai merasa ada yang kurang. Termosnya statis. Tidak ada interaksi. Tidak ada *kehidupan*.

Ia teringat stiker peringatan Profesor Finch. "Status pseudo-interaktif," gumamnya. Matanya berbinar. `:hover`! Tentu saja! Bagaimana ia bisa lupa? Setiap elemen yang baik membutuhkan status `:hover` untuk memberikan umpan balik visual kepada pengguna.

Ia menemukan satu set tombol geser kecil yang tersembunyi di bawah pegangan termos. Tidak ada label, hanya ikon aneh yang tampak seperti tangan menunjuk ke arah bintang meledak. "Ini pasti dia," pikir Barnaby dengan keyakinan yang biasanya hanya dimiliki oleh orang yang akan menekan tombol merah besar bertuliskan 'Jangan Ditekan'.

Ia mulai mengatur 'status hover'. Geseran pertama ia tetapkan untuk mengubah `background-color` menjadi hijau limau yang mencolok (`#32CD32`) saat didekati. Geseran kedua, ia putuskan, akan menambahkan efek `box-shadow` halus (`2px 2px 5px rgba(0,0,0,0.5)`). Geseran ketiga... yah, ikonnya tampak seperti gelombang suara, jadi ia berasumsi itu akan memicu semacam respons audio. Mungkin bunyi 'klik' yang memuaskan?

Dengan pengaturan `:hover` yang menurutnya sempurna, Barnaby meletakkan termos itu di meja dapurnya. Ia mengagumi karyanya sejenak, lalu mengulurkan tangan untuk mengambilnya.

Saat jarinya berjarak sekitar lima sentimeter dari permukaan termos, kekacauan terjadi.

Termos itu tidak hanya berubah menjadi hijau limau; warnanya berkedip-kedip liar antara hijau, ungu neon, dan pola kotak-kotak mengerikan yang mengingatkan pada taplak meja piknik tahun 1970-an. Efek `box-shadow` muncul bukan sebagai bayangan halus, tetapi sebagai aura hitam berdenyut yang membuat termos terlihat seperti artefak terkutuk. Dan respons audionya? Bukan 'klik' yang memuaskan, melainkan suara melengking bernada tinggi yang terdengar seperti gabungan kucing terjepit pintu dan modem dial-up yang sedang sekarat.

Barnaby menarik tangannya. Termos itu kembali ke tampilan `#333` yang tenang. Ia mencoba lagi. Hasilnya sama: disko visual yang memekakkan telinga.

"Menarik," gumam Barnaby, meskipun alisnya berkedut sedikit. "Sepertinya ada *conflict* dalam *specificity* atau mungkin *inheritance* yang tidak terduga dari *default browser styles*... maksudku, *default reality styles*."

Ia mencoba mendekatkan tangannya dari sudut berbeda. Kali ini, selain kekacauan visual dan audio, termos itu mulai bergetar hebat, menumpahkan teh panas ke seluruh denah dapur yang baru saja ia atur ulang menggunakan prinsip `grid layout`.

Brenda, tertarik oleh suara lengkingan yang mengerikan, muncul di ambang pintu dapur Barnaby, memegang pemukul lalat seolah-olah siap menghadapi invasi belalang mutan. "Astaga, Barnaby! Apa yang kau lakukan sekarang? Memanggil alien dengan teko tehmu?"

"Ini bukan teko, Brenda, ini wadah termal dengan antarmuka penataan gaya dinamis!" seru Barnaby, mencoba menghindari semburan teh berikutnya. "Dan aku tidak memanggil alien, aku hanya mencoba mengimplementasikan `:hover`!"

"Apapun itu, hentikan!" jerit Brenda saat termos itu mulai memancarkan kilatan cahaya strobo.

## Pengungkapan dan Penyesuaian Kembali

Butuh waktu dua puluh menit, satu obeng kecil, dan nasihat Brenda yang mengejutkan ("Coba matikan dan nyalakan lagi?" yang secara ajaib diterjemahkan Barnaby menjadi "Clear cache and hard refresh!") untuk akhirnya menonaktifkan tombol geser status pseudo-interaktif. Termos itu kembali normal, meskipun sedikit penyok dan berbau ozon.

Saat itulah Barnaby menemukan catatan kecil lain yang terselip di kompartemen baterai (yang ternyata kosong): "Barnaby, jika kau membaca ini, berarti kau mengabaikan peringatanku. Tombol ':hover' itu sebenarnya terhubung ke generator frekuensi sonik eksperimental dan proyektor holografik mini. Aku membuatnya untuk menakut-nakuti tupai dari tempat sampahku. Sepertinya aku salah menyolder beberapa kabel ke pengatur warna. Salam, Alistair. PS: Jangan coba `:active`."

Barnaby menatap catatan itu, lalu ke termosnya yang kini tampak biasa saja. Sebuah kesadaran baru menyingsing. Mungkin, hanya mungkin, tidak semua hal di dunia perlu diatur oleh CSS. Mungkin beberapa hal, seperti termos teh, memang lebih baik dibiarkan sederhana.

Tentu saja, pikiran itu hanya bertahan sekitar lima menit. Sore itu, Brenda melihat Barnaby di halaman belakang, sedang menatap serius pada pemanggang rotinya sambil memegang meteran dan buku catatan. "Aku sedang memikirkan *responsive design* untuk tingkat kematangan roti," jelasnya. "Kita perlu *media queries* untuk jenis roti yang berbeda..."

Brenda hanya menggelengkan kepala dan kembali ke rumahnya, bertanya-tanya apakah ada properti CSS untuk `sanity: required;`.

---
**Illustration:** "A man in a slightly-too-tidy kitchen recoiling in horror from a thermos that is flashing wildly between lime green and purple plaid patterns, emitting jagged sound waves and a pulsating black aura, while spilling tea everywhere. His neighbor stands in the doorway wielding a fly swatter with a look of utter exasperation. The thermos has tiny dials and buttons all over it. The style should be quirky and cartoonish, reminiscent of technical diagrams gone wrong."