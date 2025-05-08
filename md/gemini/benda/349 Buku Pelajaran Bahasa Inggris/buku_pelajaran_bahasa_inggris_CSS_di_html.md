# Pedoman Gaya Bahasa Inggris Tingkat Menengah yang Membingungkan

## Bab Satu: Di Mana Semuanya Dimulai Dengan Sebuah Tag Div yang Keras Kepala

Bambang menatap layar komputernya dengan tatapan nanar yang biasanya hanya diperuntukkan bagi tagihan kartu kredit atau prospek harus bersosialisasi di pesta kantor. Di hadapannya terhampar sebuah mahakarya kekacauan digital: sebuah halaman web yang seharusnya menampilkan koleksi kenop pintu antik dengan elegan, namun kini lebih mirip kolase abstrak yang dibuat oleh seseorang yang sangat membenci simetri. Masalah utamanya, seperti biasa dalam kehidupan Bambang dan banyak pengembang web lainnya, adalah sebuah `div` yang menolak untuk berada di tempat yang seharusnya.

"Bergeserlah sedikit ke kiri, dasar kau kotak bandel," gumam Bambang, jemarinya menari di atas keyboard, mengetikkan properti CSS dengan keyakinan seorang alkemis yang mencoba mengubah timah menjadi keju. `margin-left: auto; margin-right: auto; display: block; position: relative; left: -5px;` – tidak ada yang berhasil. `Div` itu tetap terpaku di posisinya, seolah mengejek hukum fisika digital dan kesabaran Bambang yang sudah setipis kertas tisu murah.

Di sudut mejanya yang berantakan, di antara tumpukan kabel misterius dan cangkir kopi yang meragukan kebersihannya, tergeletak sebuah buku pelajaran tua: "Tata Bahasa Inggris Komprehensif untuk Jiwa yang Tersesat, Edisi Revisi Ketiga dengan Lampiran Kata Kerja Tak Beraturan yang Sangat Panjang". Buku itu adalah warisan dari seorang paman jauh yang percaya bahwa kunci kesuksesan di era digital adalah penguasaan *present perfect continuous tense*. Sampulnya kusam, halamannya menguning, dan dipenuhi coretan-coretan aneh dalam tinta ungu yang dibuat oleh sang paman – diagram panah yang menghubungkan kata benda dengan kata sifat, catatan pinggir tentang konjungsi subordinatif, dan sesekali, gambar seekor kucing yang tampak bingung. Bambang jarang membukanya, tapi entah kenapa, keberadaannya terasa menenangkan, seperti jangkar analog di lautan digitalnya yang bergolak.

Merasa frustrasi, Bambang memutuskan untuk meninggalkan komentar di kodenya, sebuah praktik yang konon katanya baik, meskipun biasanya komentarnya lebih mirip jeritan minta tolong daripada penjelasan logis. Terinspirasi oleh aura akademis buku di sebelahnya, dia mengetik:

`/* Wahai kontainer durjana, sudilah kiranya engkau menempatkan dirimu di tengah halaman ini, demi kewarasan pembuatmu! */`

Anehnya, saat dia menyimpan file CSS itu, `div` kenop pintu tersebut *bergeser*. Tidak persis ke tengah, memang, tapi bergerak beberapa piksel ke kiri, seolah dengan enggan mengakui perintah tersebut. Namun, ada efek samping yang aneh. Seluruh teks di halaman web itu tiba-tiba dilapisi filter sepia tipis, memberikan kesan nostalgia yang tidak pada tempatnya pada gambar-gambar kenop pintu modernis.

"Aneh," gumam Bambang. "Sejak kapan komentar bisa mempengaruhi `filter`?" Dia menghapus komentar itu, dan filter sepia menghilang. Dia mengetiknya lagi, filter itu kembali. Ini jelas bukan perilaku CSS yang normal, bahkan menurut standar web yang seringkali tidak bisa dijelaskan.

## Bab Dua: Eskalasi Gaya dan Anotasi yang Meresahkan

Dipicu oleh rasa ingin tahu dan keputusasaan, Bambang mulai bereksperimen. Dia mencoba komentar lain, kali ini menargetkan judul halaman:

`/* Perkenankanlah judul ini bersinar cemerlang, laksana bintang kejora di ufuk timur! */`

Seketika, teks `<h1>` di bagian atas halaman berubah menjadi warna emas menyilaukan (`color: gold;`) dan sedikit miring (`font-style: italic;`). Efek samping kali ini? Lampu meja Bambang mulai berkedip-kedip dengan pola yang tidak menentu, seolah sedang mencoba mengirimkan pesan Morse tentang bahaya mencampuradukkan sintaksis kode dengan prosa berbunga-bunga.

"Oke, ini sudah di luar nalar," kata Bambang pada dirinya sendiri, atau mungkin pada tumpukan kabel di mejanya. Perhatiannya kini tertuju pada buku pelajaran Inggris warisan itu. Dia membukanya secara acak. Halaman itu membahas tentang *adjective order* (urutan kata sifat), dan dipenuhi coretan tinta ungu sang paman. Tapi kali ini, Bambang melihatnya dengan cara berbeda. Coretan itu tidak sepenuhnya acak.

Di samping kalimat contoh "The *lovely little old rectangular green French silver whistling* bird," ada anotasi yang tampak mencurigakan:
```css
/* Rule Set 7b: Adjective Cascade */
noun.described[adjective-count > 3] {
  font-weight: bold !important;
  text-shadow: 1px 1px 2px rgba(128, 0, 128, 0.5); /* Purple hue indicates complexity */
  line-height: 1.8; /* Increased spacing for readability */
}
adj.sequence[type="opinion"] { order: 1; }
adj.sequence[type="size"] { order: 2; color: #ccc; }
/* ...dan seterusnya... */
```
Itu... CSS? Dicampur dengan notasi tata bahasa yang aneh? Bambang membalik halaman lain. Bab tentang *conditional sentences* (kalimat pengandaian) memiliki anotasi yang mirip `if`-`else` dalam kode, tapi diterapkan pada gaya visual:
```css
/* Clause Style Conditional */
sentence.conditional[type="type-1"] .verb-phrase {
  text-decoration: underline wavy green; /* Future possibility */
}
sentence.conditional[type="type-2"] .verb-phrase {
  font-style: italic;
  color: grey; /* Unreal present */
}
sentence.conditional[type="type-3"] .main-clause::before {
  content: "Regretfully: "; /* Past unreal consequence */
  color: maroon;
}
```
Jantung Bambang berdebar sedikit lebih cepat. Mungkinkah pamannya yang eksentrik itu, dalam usahanya memahami bahasa Inggris, secara tidak sengaja (atau sengaja?) menciptakan sistem di mana aturan tata bahasa bisa diterjemahkan menjadi aturan gaya visual? Dan mungkinkah sistem ini entah bagaimana terhubung ke komputernya melalui... yah, Bambang tidak tahu melalui apa. Mungkin melalui medan kuantum linguistik yang belum ditemukan, atau mungkin hanya karena buku itu diletakkan terlalu dekat dengan *router* Wi-Fi.

Dia kembali ke editor kodenya. Kali ini, dia mencoba komentar yang sangat formal dan netral, meniru gaya penulisan buku itu sendiri:

`/* The aforementioned container requires horizontal centering. */`

*Voila!* `Div` itu langsung melompat ke tengah halaman dengan presisi matematis. Tidak ada filter sepia, tidak ada lampu berkedip. Website kenop pintu itu kini tampak rapi, teratur, dan... sedikit kaku, seolah didesain oleh pustakawan yang sangat ketat.

## Bab Tiga: Kesimpulan yang Rapi dan Sedikit Mengecewakan

Bambang menghabiskan sisa sore itu dengan hati-hati menulis ulang semua komentarnya dalam bahasa Inggris formal yang kaku, seolah sedang menulis esai untuk ujian masuk universitas paling membosankan di dunia. Setiap kali dia menggunakan frasa seperti "It is imperative that the padding be adjusted" atau "Henceforth, the font size shall be 16 pixels," elemen-elemen halaman web itu patuh tanpa efek samping yang aneh.

Dia akhirnya menemukan sebuah catatan kecil yang terselip di antara halaman terakhir tentang kata kerja tak beraturan dan lampiran daftar pustaka. Catatan itu, ditulis dengan tinta ungu yang sama, berbunyi:

> *Proyek LinguaStyle: Sebuah Eksperimen Pribadi dalam Pemetaan Struktur Gramatikal ke Hierarki Gaya Visual Cascading. Aktivasi: Komentar kode yang mengandung ambiguitas puitis atau keputusasaan sintaksis tingkat menengah. Deaktivasi: Kepatuhan ketat pada prosa deskriptif formal. Peringatan: Dapat menyebabkan anomali visual minor dan fluktuasi elektromagnetik lokal. Gunakan dengan kebijaksanaan (atau tidak sama sekali).*
> *- Pamanmu yang Selalu Ingin Tahu, Alistair Q.*

Jadi, itulah jawabannya. Bukan bug CSS biasa, bukan gangguan hantu di dalam mesin, melainkan sistem gaya berbasis tata bahasa warisan dari paman yang terlalu banyak waktu luang. Bambang merasa lega sekaligus sedikit kecewa. Masalahnya terpecahkan, tetapi dengan cara yang begitu... biasa saja, setidaknya dalam skala absurditas yang baru saja dialaminya.

Website kenop pintu antik itu selesai tepat waktu. Kliennya sangat senang dengan tampilannya yang "bersih dan berwibawa", tanpa menyadari bahwa kewibawaan itu dicapai melalui penggunaan *subjunctive mood* yang cermat dalam komentar CSS.

Bambang menyimpan buku "Tata Bahasa Inggris Komprehensif untuk Jiwa yang Tersesat" itu di laci terkunci. Namun, sesekali, ketika menghadapi `div` yang sangat keras kepala atau klien yang menginginkan "sesuatu yang unik tapi saya tidak tahu apa," dia akan mengeluarkannya, membuka halaman acak, dan mengetik komentar seperti:

`/* Oh, elemen bandel, mengapa engkau menentang takdirmu untuk tampil menawan? */`

Biasanya itu cukup untuk menambahkan sedikit "pesona tak terduga" pada proyeknya. Dan jika lampu mejanya mulai berkedip lagi, yah, itu hanya harga kecil yang harus dibayar untuk sihir tata bahasa dalam dunia kode.

---
**Illustration:** "A stressed web developer sits at a messy desk, staring at a computer screen showing a chaotic website layout with antique doorknobs flying around. Next to the computer is a thick, old English textbook glowing faintly with purple annotations that look suspiciously like CSS code. A desk lamp flickers erratically above him, casting strange shadows."