# Kemelut Di Balik Tanda Kurung Kurawal

## Babak Pertama: Sebuah Div Menolak Berada di Tengah, Dunia Pun Berguncang

Barnaby "Barns" Wibisono, seorang pria yang memperkenalkan dirinya sebagai *Frontend Alchemist* (sebuah gelar yang ia ciptakan sendiri setelah membaca terlalu banyak novel fantasi dan terlalu sedikit dokumentasi CSS), sedang menatap layar laptopnya dengan intensitas yang biasanya hanya diperuntukkan bagi negosiator sandera atau orang yang mencoba membuka bungkus keripik tanpa suara di bioskop. Di hadapannya, sebuah elemen `div` sederhana, kotak digital polos yang seharusnya menampilkan gambar kaos kaki bergambar wajah walikota sedang tersenyum kikuk, dengan keras kepala menolak untuk berada di tengah halaman. Ia menempel di sisi kiri layar seperti permen karet pada sepatu baru di hari pertama kerja.

"Tidak... tidak mungkin," desis Barns, jemarinya melayang di atas keyboard seolah takut menyentuh kombinasi tombol yang salah dan secara tidak sengaja memformat ulang seluruh internet. "Ini... ini penghinaan! Sebuah pemberontakan digital!"

Tempat kejadian perkara adalah "Koneksi Kendor", sebuah *co-working space* yang namanya terdengar seperti peringatan daripada janji. Tempat itu berbau campuran antara kopi basi, keputusasaan samar, dan semprotan serangga yang tampaknya lebih menarik bagi nyamuk daripada mengusirnya. Di sekeliling Barns, sesama pejuang digital lainnya mengetik dengan lesu, sebagian besar tampak lebih tertarik pada meme kucing terbaru daripada nasib tragis `div` Barns.

Bagi Barns, ini bukan sekadar masalah *layout*. Ini adalah drama kosmik yang terwujud dalam kode. CSS, baginya, bukanlah sekadar lembaran gaya; itu adalah bahasa jiwa sebuah halaman web, simfoni properti dan nilai yang menentukan takdir setiap piksel. Dan saat ini, simfoninya sumbang. Sangat sumbang. Seolah-olah Beethoven memutuskan untuk memasukkan suara klakson truk gandeng di tengah-tengah *Moonlight Sonata*.

## Babak Kedua: Penyelidikan Forensik pada Selektor dan Deklarasi

"Baiklah, mari kita periksa alibimu, Tuan Div," gumam Barns, menyipitkan mata pada baris kode `margin: 0 auto;`. "Kau seharusnya berada di tengah. Perintahnya jelas. Apa yang kau sembunyikan?"

Ia mencoba segalanya. `display: flex; justify-content: center; align-items: center;` – trio suci pemusatan modern. Tidak berhasil. `position: absolute; left: 50%; transform: translateX(-50%);` – manuver putus asa yang seringkali berakhir dengan elemen tersebut melayang entah ke mana, mungkin memutuskan untuk memulai hidup baru di *tab browser* lain. Tetap tidak mau. Div itu tetap menempel di kiri, mengejeknya dengan keberadaannya yang statis.

"Mungkin... mungkin ini konspirasi?" pikir Barns, matanya melirik liar ke sekeliling ruangan. "Mungkinkah peramban ini? Apakah Chrome sengaja melakukan ini padaku? Apakah mereka tahu aku kemarin menggunakan Bing untuk mencari 'cara tercepat merebus telur'?"

Dia membuka *developer tools*, jendela kebenaran digital, penuh dengan tab-tab misterius seperti "Elements", "Console", "Network", dan "Performance" (yang terakhir selalu menunjukkan performa laptopnya yang menyedihkan). Tidak ada pesan kesalahan yang mencolok di *console*, hanya peringatan samar tentang *cookie* pihak ketiga yang akan segera punah – sebuah drama lain untuk hari lain.

Rekannya, Sandra, yang duduk di seberang meja sambil mengunyah kerupuk dengan semangat yang mengkhawatirkan, melirik sekilas. "Masalah lagi, Barns?" tanyanya, mulut penuh remah.

"Ini bukan 'masalah lagi', Sandra," jawab Barns dengan nada terluka, seolah Sandra baru saja mempertanyakan integritas artistiknya. "Ini adalah krisis! Krisis pemusatan! Elemen ini menolak kodratnya! Ini seperti... seperti menyuruh kucing untuk tidak tidur di atas keyboard!"

Sandra hanya mengangkat bahu dan kembali ke kerupuknya. Jelas, dia tidak memahami gravitasi situasi.

Barns mulai mencurigai *framework* CSS yang dia gunakan, "Bootstrap Banalitas 5". Mungkin ada *bug* tersembunyi, sebuah cacat fundamental dalam struktur alam semesta Bootstrap yang menyebabkan `div` ini berperilaku anomali. Atau mungkin ini adalah ulah CSS Grid, teknologi tata letak yang kuat namun terkadang terasa seperti mencoba merakit furnitur IKEA dengan instruksi dalam bahasa alien. Dia menyalahkan semuanya, mulai dari spesifikasi W3C yang ambigu hingga medan magnet bumi yang mungkin sedang sedikit tidak sinkron hari itu.

## Babak Ketiga: Momen Pencerahan yang Antiklimaks

Berjam-jam berlalu dalam siklus keputusasaan dan eksperimen kode yang sia-sia. Barns sudah mencoba menulis ulang seluruh aturan CSS dari awal, menggunakan nama kelas yang semakin panjang dan deskriptif seperti `.kotak-kaos-kaki-walikota-yang-seharusnya-di-tengah-tapi-tidak-mau-dasar-elemen-bandel`, dan bahkan mempertimbangkan untuk kembali menggunakan tabel HTML untuk tata letak (sebuah dosa besar di dunia *web development* modern, setara dengan memakai sandal jepit ke pemakaman kenegaraan).

Kopi keempatnya sudah tandas, meninggalkan ampas pahit di dasar cangkir yang mencerminkan perasaannya. Dia hampir menyerah, siap untuk memberi tahu klien bahwa kaos kaki walikota memang ditakdirkan untuk berada di sisi kiri halaman, mungkin sebagai pernyataan politik tentang kecenderungan sang walikota.

Lalu, matanya menangkap sesuatu. Sesuatu yang begitu kecil, begitu sepele, sehingga otaknya yang sudah lelah oleh drama CSS hampir mengabaikannya. Di file HTML, di dalam tag `div` yang menjadi sumber segala penderitaannya, tertulis:

`<div clas="wadah-kaos-kaki-utama">`

*Clas*. Bukan *class*. Huruf 's' kedua telah menghilang, mungkin kabur karena tidak tahan dengan atmosfer tegang di Koneksi Kendor.

Barns terdiam. Seluruh drama Shakespearian yang telah berkecamuk di benaknya selama berjam-jam – konspirasi peramban, *bug framework*, pemberontakan elemen – semuanya runtuh dalam sekejap karena satu kesalahan ketik bodoh. `Margin: 0 auto;` tidak berfungsi karena tidak ada elemen dengan *class* `wadah-kaos-kaki-utama` yang bisa ditargetkan. CSS-nya sempurna; HTML-nya yang sedikit... disleksia.

Dia menambahkan huruf 's' yang hilang itu. Halaman di-*refresh*. Dan *voila*. Kotak `div` dengan gambar kaos kaki walikota tersenyum itu meluncur dengan anggun ke tengah halaman, duduk manis seolah tidak pernah terjadi apa-apa.

Barns tidak bersorak. Dia tidak merasa lega. Dia hanya menatap layar, kosong. Lalu, perlahan, sebuah senyum tipis muncul di wajahnya.

"Ah," katanya pelan pada dirinya sendiri, "Ternyata... dramanya ada di detail."

Dia baru saja akan menutup laptopnya ketika sebuah email masuk. Dari klien. Subjeknya: "PERUBAHAN MENDADAK!!! KAMI TIDAK JADI PAKAI KAOS KAKI WALIKOTA!"

Barns menutup laptopnya dengan pelan. Sangat pelan. Drama baru saja dimulai.

---
**Illustration:** "A highly dramatic, almost theatrical scene inside a dingy co-working space. A man (Barnaby) is on his knees before a glowing laptop screen displaying CSS code. Lines of CSS code float eerily around him like spectral ribbons. In the background, his colleague (Sandra) munches loudly on crackers, utterly oblivious, maybe playing solitaire on her own computer. The lighting is overly dramatic, focusing on Barnaby's despair over a simple centering issue."