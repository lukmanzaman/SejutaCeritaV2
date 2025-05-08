# Kode Sumber Kekacauan Soda

## Epifani di Tengah Keputusasaan Sintaksis

Budi menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi penampakan hantu nenek buyut atau tagihan kartu kredit yang membengkak. Di hadapannya terhampar sebuah monstrositas digital yang dikenal umat manusia sebagai HTML, yang kini sedang dihias (atau lebih tepatnya, dirusak) oleh sesuatu yang bahkan lebih jahat: CSS. Cascading Style Sheets. Tiga kata yang terdengar cukup lugu, tetapi dalam praktiknya mampu mendorong seorang desainer web yang paling waras sekalipun ke jurang keputusasaan eksponensial.

Proyek kali ini tampak sederhana: sebuah halaman web untuk toko roti lokal yang khusus menjual roti berbentuk hewan mitologi. Naga gandum utuh, griffin gandum hitam, centaur croissant. Konsepnya brilian, eksekusinya... yah, mari kita bilang saja elemen `<div>` untuk kepala naga bersikeras untuk muncul *di bawah* ekornya, dan tombol "Pesan Sekarang" untuk centaur croissant malah melayang entah ke mana di sudut kanan atas, seolah malu dengan keberadaannya sendiri.

"Kenapa?! Kenapa `float: left;` malah membuatnya melayang ke kanan atas?!" Budi menggeram, jemarinya mengetik dengan amarah yang hanya bisa dipahami oleh sesama penderita sindrom penataan elemen web. "Dan kenapa `margin: auto;` malah mendorong semuanya ke tepi, seolah-olah pusat halaman adalah lava panas?"

Pixel, kucing belang tiga kesayangannya yang memiliki filosofi hidup "tidur adalah solusi segalanya", hanya mendengkur cuek dari atas tumpukan buku referensi CSS yang sudah usang. Jelas, Pixel tidak mengerti penderitaan eksistensial yang disebabkan oleh properti `z-index` yang bertingkah seperti remaja labil.

Merasa butuh penambah semangat—atau setidaknya sesuatu untuk mengalihkan perhatian dari kode yang memberontak—Budi meraih sebuah minuman kaleng berwarna biru elektrik mencolok dari meja. Labelnya menampilkan gambar sesuatu yang tampak seperti persilangan antara buah leci, gurita, dan bola disko, dengan tulisan dalam font futuristik: "GalactiFizz: Rasa Nebulosa Kuark!" Dia membelinya kemarin dari sebuah toko kelontong kecil yang dikelola oleh seorang pria tua dengan tatapan mata yang seolah mengetahui rahasia alam semesta (atau setidaknya di mana menemukan kaus kaki yang hilang).

*Tsssssk!* Suara desisan soda saat kaleng dibuka terdengar seperti bisikan janji kelegaan instan. Budi menenggak isinya. Rasanya... aneh. Seperti perpaduan antara permen karet rasa anggur, baterai 9 volt, dan sedikit rasa penyesalan. Tapi setidaknya rasanya kuat, cukup untuk membuat otaknya sedikit berdengung.

## Ketika Kode Menjadi Terlalu Nyata

Kembali ke depan monitor, Budi memutuskan untuk mencoba pendekatan radikal. "Baiklah, dasar kotak sialan!" gumamnya sambil mengetik, "Bagaimana kalau kuberi kau `position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);`? Ha! Sekarang kau benar-benar di tengah, kan?!"

*KLANG!*

Suara dentuman logam yang cukup keras membuat Budi dan Pixel (yang kini terbangun dengan ekspresi terhina) melompat. Anehnya, suara itu datang dari tengah ruangan. Di sana, tepat di tempat karpet berbulu Budi seharusnya berada, kini berdiri sebuah... kotak. Kotak transparan setinggi lutut, berdenyut dengan cahaya biru redup, persis di tengah ruangan. Secara *absolut* di tengah.

"Oke," kata Budi pelan, matanya melebar. "Itu... baru." Dia menggerakkan mouse-nya, menghapus baris CSS tadi.

*WUSH!* Kotak itu menghilang secepat kemunculannya.

Jantung Budi berdegup kencang. Dia menatap kaleng GalactiFizz di tangannya, lalu kembali ke layar. Mungkinkah? Tidak, itu konyol. Minuman soda tidak mungkin mematerialisasikan kode CSS. Itu melanggar setidaknya selusin hukum fisika dan akal sehat.

Tapi rasa penasaran mengalahkan logika. Dengan tangan sedikit gemetar, dia mengetik properti lain. Sesuatu yang sederhana. `body { background-color: #FF0000; }` (Merah terang).

Seketika, dinding apartemennya berubah menjadi merah menyala. Bukan dicat merah, tapi *memancarkan* cahaya merah yang intens, seolah seluruh ruangan dicelupkan ke dalam inti matahari versi diskon. Pixel, yang kebetulan sedang menjilati bulunya, kini tampak seperti iblis kucing mini berwarna merah darah. Dia berhenti menjilat, menatap bulunya sendiri dengan ekspresi bingung yang tak terlukiskan.

"Astaga," bisik Budi. Dia buru-buru mengubah kodenya menjadi `background-color: #FFFFFF;` (Putih). Dinding kembali normal. Pixel tetap merah. Rupanya, properti `background-color` tidak berlaku surut pada makhluk hidup yang kebetulan berada di dalam `<body>`.

Panik mulai merayap. Ini bukan lagi sekadar bug CSS biasa. Ini adalah bug CSS yang merambah ke realitas. Budi mencoba properti lain.

`img { border-radius: 50%; }`

Semua bingkai foto di dindingnya seketika berubah bentuk menjadi lingkaran sempurna, memotong sebagian besar wajah tersenyum di dalamnya. Foto wisudanya kini hanya menampilkan bagian dahi dan sedikit rambut.

`p { font-family: "Comic Sans MS"; }`

Tulisan di poster band favoritnya, yang tadinya bergaya gothic metalik, kini berubah menjadi Comic Sans yang ceria dan sama sekali tidak metal. Budi merasa ingin muntah.

`div#sofa { float: right; }`

Sofa kesayangannya, yang baru dicicil tiga bulan, tiba-tiba meluncur melintasi ruangan dan menabrak dinding kanan dengan bunyi *gedebuk* yang menyedihkan. Pixel, yang masih merah, melompat kaget dan mendarat di atas keyboard.

*ASDFGHJKL;’()*&^%$#@!

Serangkaian karakter acak muncul di editor kode Budi. Dan dunia di sekitarnya menjadi... kacau balau. Lampu gantung mulai berputar seperti gasing (`animation: spin 1s infinite linear;`?), lantai berubah menjadi pola kotak-kotak hitam putih (`background-image: repeating-linear-gradient(...)`?), dan sebuah elemen `<h1>` raksasa bertuliskan "ASDFGHJKL" muncul melayang di udara (`font-size: 200px; position: fixed;`?).

## Menemukan Penawar Kekacauan (atau Setidaknya Mengurangi Kegilaan)

"Hentikan! Hentikan!" teriak Budi, lebih kepada alam semesta daripada kepada komputernya. Dia mencoba menghapus semua kode CSS, tapi entah bagaimana, setiap kali dia menekan tombol 'Delete', efek aneh lainnya malah muncul. Sebuah pot tanaman tiba-tiba memakai topi (`::before { content: '🎩'; }`?), dan karpet mulai merayap ke dinding (`position: sticky; top: 0;`?).

Di tengah keputusasaan total, matanya tertuju pada kaleng GalactiFizz yang kini kosong. Di bagian paling bawah, dengan huruf super kecil yang nyaris tak terbaca, ada sebuah peringatan: "Peringatan: Dapat menyebabkan manifestasi meta-tekstual sementara pada pengguna dengan afinitas tinggi terhadap bahasa markup. Jika terjadi realitas bocor, konsumsi H₂O murni dalam jumlah besar. Jangan digunakan saat mengoperasikan alat berat atau menulis ulang konstitusi."

"H₂O murni?" gumam Budi. "Maksudnya... air putih?"

Sebuah harapan kecil muncul. Dia berlari ke dapur, mengabaikan sofa yang kini mencoba memanjat rak buku (`order: -1;`?), dan mengisi gelas terbesar yang dia punya dengan air keran. Dia menenggaknya dalam sekali tegukan, lalu dua, lalu tiga.

Perlahan, sangat perlahan, kekacauan mulai mereda. Kotak-kotak di lantai memudar. Poster band kembali sangar. Lampu gantung berhenti berputar. Elemen `<h1>` raksasa berkedip beberapa kali sebelum lenyap. Sofa meluncur kembali ke tempatnya dengan desahan lega (atau mungkin itu hanya suara pegasnya).

Dan yang terpenting, Pixel perlahan kembali ke warna belang tiganya yang normal, meskipun dia sekarang menatap Budi dengan pandangan penuh tuduhan.

Budi terduduk di lantai yang kini kembali solid dan membosankan. Apartemennya berantakan, tapi setidaknya tidak lagi melanggar hukum fisika dasar. Dia menatap layar komputernya, di mana kursor berkedip sabar di file CSS yang kosong.

Dia mengambil kaleng GalactiFizz, memandangnya sejenak, lalu dengan hati-hati memasukkannya ke tempat sampah daur ulang. Mungkin sudah waktunya mempertimbangkan karir baru. Mungkin sesuatu yang lebih stabil. Seperti pawang ular kobra. Atau akuntan untuk sirkus keliling. Apa saja, asalkan tidak melibatkan CSS dan minuman soda dari galaksi lain.

---
**Illustration:** "A chaotic living room where furniture is floating haphazardly (a sofa stuck halfway up a wall, a lamp spinning wildly), the walls glow an alarming shade of pixelated red, and a bright red cat stares in utter confusion at its own paws. In the center, a bewildered young man in a hoodie holds an empty, electric-blue soda can labeled 'GalactiFizz' with an alien fruit logo, while a translucent blue box flickers ominously mid-air. Random HTML tags like `<div>` and `<h1>ASDFGHJKL</h1>` float around like debris. The style should be cartoonish and absurdly panicked."