# Petaka Selector Universal Pada Tumbuhan Polong

## Krisis Cascading di Sawah Sebelah

Budi Pranoto adalah seorang pria yang hidupnya diatur oleh dua hal: kafein dan Cascading Style Sheets. Sebagai seorang *freelance web developer* yang beroperasi dari sebuah kamar sempit yang disewanya di pinggiran kota—sebuah lokasi yang lebih dikenal karena aroma pupuk kandang daripada kecepatan internetnya—Budi menganggap CSS bukan sekadar kode, melainkan sebuah filosofi hidup. Baginya, `margin`, `padding`, dan `border-radius` adalah pilar-pilar peradaban digital. Ketidaksejajaran satu piksel saja bisa membuatnya terjaga semalaman, dihantui oleh visi elemen `div` yang tidak patuh.

Pagi itu, Budi terbangun dengan perasaan campur aduk antara kemenangan dan kelelahan akut. Semalaman ia bergulat dengan permintaan klien terbaru: sebuah website untuk Asosiasi Penggemar Filateli Langka dan Eksotis (APFLE), yang anggotanya tampaknya memiliki standar estetika yang setara dengan dewa-dewi Olympus yang sedang pilih-pilih wallpaper. Mereka menginginkan tampilan yang "modern namun klasik, minimalis tapi informatif, unik tapi familiar." Budi menerjemahkan ini sebagai "buat saya pusing tujuh keliling."

Untuk mencapai kemustahilan visual ini, Budi terpaksa menggunakan beberapa trik CSS yang agak… eksperimental. Termasuk penggunaan selector universal (`*`) dengan properti yang biasanya hanya digunakan untuk lelucon April Mop di forum developer, seperti `* { box-shadow: 5px 5px 15px rgba(128, 0, 128, 0.5); }` hanya untuk melihat apa yang terjadi. Dia juga sempat mencoba `* { transform: rotate(0.1deg); }` sebelum menyadari itu ide buruk. Akhirnya, setelah puluhan *commit* dan secangkir kopi kedelapan, website itu tampak… lumayan. Cukup untuk membuatnya bisa tidur barang tiga jam.

Namun, kedamaian Budi tidak bertahan lama. Saat ia sedang mencoba membuat sarapan—yang terdiri dari sisa mi instan kemarin dan harapan—pintu kamarnya digedor dengan kekuatan yang menyiratkan urgensi tingkat bencana alam atau setidaknya, kehabisan gula di warung sebelah.

Di depan pintu berdiri Pak Slamet, tetangga sekaligus pemilik lahan kedelai yang membentang tepat di belakang rumah kontrakan Budi. Wajah Pak Slamet, yang biasanya secerah matahari pagi di atas sawah, kini menyerupai kanvas ekspresionis yang menggambarkan kepanikan eksistensial.

"Bud! Budi! Gawat!" seru Pak Slamet, napasnya tersengal. "Kedelai saya! Mereka… mereka aneh!"

Budi, yang masih setengah terjaga dan otaknya masih merender *gradient* kompleks, mengernyit. "Aneh gimana, Pak? Diserang hama wereng ungu berpola polkadot?"

"Lebih buruk!" Pak Slamet menarik tangan Budi, menyeretnya ke halaman belakang. "Lihat sendiri!"

Pemandangan yang menyambut Budi memang, dalam terminologi teknis, *undefined*. Tanaman kedelai Pak Slamet, yang biasanya tumbuh tegak lurus dengan semangat agraris yang membara, kini tampak seperti baru saja menghadiri pesta dansa yang sangat liar. Beberapa batang miring ke kiri dengan sudut yang presisi (`transform: skewX(-10deg);`), yang lain condong ke kanan. Daun-daunnya, alih-alih hijau segar, kini memiliki semburat warna biru kehijauan yang aneh (`color: teal;`), dan beberapa bahkan memiliki bayangan tipis berwarna ungu di tepinya, persis seperti properti `box-shadow` yang Budi gunakan semalam. Yang paling membingungkan, polong-polong kedelai tampak bergerombol di sisi kiri setiap batang, seolah-olah seseorang telah menerapkan `float: left;` pada struktur botani mereka.

"Ini… ini tidak wajar, Pak," gumam Budi, matanya membelalak. Insting developernya mulai berkedut. Pola ini terasa familiar. Terlalu familiar.

## Debugging Fotosintesis

Pak Slamet meratap. "Tidak wajar gimana? Ini bencana! Sebentar lagi panen, Bud! Kalau begini terus, pabrik tempe langganan saya bisa mengira ini kedelai hasil rekayasa genetika alien! Bisa-bisa saya dituduh bersekongkol dengan makhluk luar angkasa untuk monopoli pasar tahu!"

Budi mencoba menenangkan Pak Slamet sambil otaknya bekerja keras. Mungkinkah? Tidak, itu absurd. Kode CSS tidak mungkin memengaruhi tanaman. Itu melanggar setidaknya tiga hukum fisika dan lima praktik *best practice* pemrograman. Tapi, pola itu… `skew`, `teal`, `box-shadow`, `float: left`… itu semua ada di *stylesheet* yang dia kerjakan semalam untuk APFLE.

"Pak," kata Budi ragu-ragu, "Bapak pakai pupuk baru? Atau mungkin ada… medan magnet aneh di sekitar sini?"

"Pupuk sama saja sejak zaman kakek saya masih pakai cangkul kayu jati!" bantah Pak Slamet. "Dan medan magnet apa? Paling banter sinyal Wi-Fi kamu yang sering putus-nyambung itu!"

Wi-Fi. Sinyal. Komputer. CSS. Kedelai. Pikiran Budi mulai menyusun sebuah teori yang begitu gila hingga mungkin saja benar, setidaknya dalam alam semesta di mana klien menginginkan website yang "unik tapi familiar".

"Pak, coba tunggu sebentar," kata Budi, lalu berlari kembali ke kamarnya. Dengan tangan gemetar, dia membuka laptopnya, mencari file `style.css` proyek APFLE. Dia menemukan baris kode eksperimental yang dia tambahkan semalam:

```css
* {
  /* box-shadow: 5px 5px 15px rgba(128, 0, 128, 0.5);  Ini pelakunya? */
  /* transform: skewX(-10deg); Juga mencurigakan */
  /* float: left; Kenapa ini ada di selector universal?! */
  /* color: teal !important; Oh tidak... */
}
```

Dia mengomentari semua properti aneh di dalam selector universal (`*`), menyisakan hanya properti standar yang aman. Lalu dia menekan `Ctrl + S`.

"Pak Slamet!" teriak Budi dari jendela. "Lihat tanamannya sekarang!"

Pak Slamet, yang sedang mencoba meluruskan sebatang kedelai secara manual, mendongak. Matanya melebar. Perlahan, tapi pasti, tanaman-tanaman kedelai itu mulai… meluruskan diri. Kemiringan anehnya berkurang. Semburat biru kehijauan di daunnya memudar kembali ke hijau normal. Polong-polongnya mulai menyebar lebih merata di sepanjang batang. Bayangan ungu menghilang. Seolah-olah seluruh ladang baru saja menerima *hotfix* CSS.

"Ya ampun, Bud!" seru Pak Slamet, takjub. "Kamu apakan? Kamu pakai ilmu hitam digital?"

Budi sendiri terpana. Teorinya benar. Entah bagaimana, melalui kombinasi gelombang radio dari routernya yang murah, monitor CRT tuanya yang bocor radiasi aneh, dan mungkin fase bulan yang tidak menguntungkan, kode CSS yang dia tulis di komputernya secara *real-time* memengaruhi struktur fisik tanaman kedelai di sebelahnya. Selector universal (`*`) telah menargetkan *setiap* molekul klorofil dalam jangkauan sinyal.

Ini adalah penemuan yang monumental. Juga sangat, sangat merepotkan.

## Algoritma Agrikultur yang Tak Terduga

Masalahnya, klien APFLE masih terus meminta revisi. "Bisakah kita buat headernya sedikit lebih… *majestic*?" tanya email terbaru mereka. Budi tahu persis apa artinya "majestic" dalam bahasa klien: lebih banyak `gradient`, `box-shadow`, dan mungkin sedikit `animation` yang berputar-putar. Setiap baris kode baru kini memiliki potensi bencana agrikultural.

Budi mencoba menjelaskan situasinya kepada Pak Slamet.

"Jadi, Pak," Budi memulai dengan hati-hati, "Kode komputer saya, yang untuk mengatur tampilan website… entah bagaimana… juga mengatur tampilan kedelai Bapak."

Pak Slamet mengangguk pelan, mencoba mencerna informasi itu. "Jadi, kalau kamu bikin tulisan di website jadi miring, kedelai saya ikut miring?"

"Secara teknis, iya, Pak. Terutama kalau saya pakai selector `*`."

"Selector bintang?"

"Iya, itu artinya 'berlaku untuk semua elemen'. Dalam kasus ini, semua elemen… kedelai."

Pak Slamet terdiam sejenak, lalu matanya berbinar. "Bud, ini bukan bencana! Ini peluang! Bagaimana kalau kita buat kedelai 'edisi terbatas'? Kedelai dengan warna emas metalik (`color: gold;`)? Atau kedelai yang polongnya berbentuk hati (`border-radius: 50%;`)? Kita bisa jual mahal!"

Budi meringis. "Saya tidak yakin itu cara kerjanya, Pak. Dan saya ragu BPOM akan setuju."

Hari-hari berikutnya menjadi neraka *debugging* yang unik. Budi harus menyeimbangkan permintaan klien yang semakin absurd ("Bisakah logonya berdenyut lembut seperti jantung filatelis yang bersemangat?") dengan kesehatan tanaman Pak Slamet. Dia menemukan bahwa *specificity* adalah kunci. Dengan menggunakan selector yang lebih spesifik (misalnya, `.header .logo` alih-alih `*`), dia bisa membatasi efek CSS hanya pada elemen website, bukan pada seluruh ekosistem kedelai lokal.

Dia juga menemukan beberapa *quirk* menarik. Properti `font-family: 'Comic Sans MS';` tampaknya membuat kedelai tumbuh sedikit lebih cepat tapi dengan rasa yang agak… hambar. Sementara `font-weight: bold;` menghasilkan kedelai yang lebih besar tapi keras seperti batu. Penggunaan `!important` adalah hal yang paling berbahaya; sekali Budi tidak sengaja mengetiknya, seluruh ladang kedelai langsung mengadopsi warna magenta menyala selama lima menit penuh, membuat beberapa burung pipit pingsan karena kaget.

## Ketika !important Menentukan Nasib Tempe

Akhirnya, setelah negosiasi alot dengan klien (yang melibatkan Budi mengirimkan sampel kedelai normal sebagai bukti bahwa "desain yang bersih dan sederhana lebih baik untuk semua pihak") dan penulisan ulang seluruh CSS dengan hati-hati menggunakan metodologi BEM (Block, Element, Modifier) yang diterapkan secara harfiah pada struktur tanaman (`.batang--atas .daun__ujung { color: green; }`), website APFLE berhasil diselesaikan. Yang lebih penting, ladang kedelai Pak Slamet kembali normal, bahkan tampak lebih subur dari sebelumnya.

Pak Slamet, yang kini memiliki pemahaman dasar tentang CSS (`padding` untuk jarak tanam, `height` untuk tinggi ideal batang), menepuk pundak Budi. "Terima kasih, Bud. Kamu menyelamatkan panen saya. Lain kali kalau ada proyek lagi, kabari saya. Siapa tahu kita bisa bikin tempe dengan `border` ukiran batik pakai CSS."

Budi hanya tersenyum lelah. Dia belajar satu hal penting dari pengalaman ini: kekuatan CSS jauh lebih besar dari yang pernah ia bayangkan. Dan mungkin, hanya mungkin, selector universal sebaiknya digunakan dengan sangat, sangat hati-hati. Atau setidaknya, jauhkan dari tanaman polong-polongan.

---
**Illustration:** "A frantic web developer (Budi) typing furiously on an old CRT monitor setup, while outside his window, a field of soybean plants are visibly skewed, glowing faintly teal, and have weird purple shadows, mirroring the chaotic CSS code displayed on his screen. A confused farmer (Pak Slamet) is standing in the field, scratching his head, looking at a particularly slanted soybean plant with floating pods."