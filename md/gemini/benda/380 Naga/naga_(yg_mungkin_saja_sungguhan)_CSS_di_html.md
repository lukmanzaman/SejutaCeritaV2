# Kegemparan Piksel dan Sisik Berkobar

## Ketika Div Tidak Mau Tengahan

Barnaby Fluttershy sedang berada di ambang krisis kemanusiaan skala personal. Bukan perang nuklir, bukan invasi alien (meskipun belakangan ini ada gosip aneh di desanya), tapi sesuatu yang jauh lebih fundamental dan mengganggu kedamaian batin: sebuah elemen `<div>` yang menolak keras untuk berada tepat di tengah halaman secara vertikal *dan* horizontal di semua peramban, termasuk peramban obskur yang mungkin hanya digunakan oleh tiga orang di Antartika dan seekor penguin yang penasaran.

"Ini tidak mungkin," gumam Barnaby, menatap layar komputernya dengan intensitas yang biasanya diperuntukkan bagi kode peluncuran rudal atau resep rahasia ayam goreng. "Klien ingin `align-items: perfectly-centered-but-subtly-leaning-towards-optimism;`. Bagaimana caranya aku menerjemahkan 'optimisme' ke dalam CSS? Pakai `transform: skewY(-2deg);` mungkin?"

Di tengah pergulatannya dengan sintaks dan semantik visual, ponselnya bergetar hebat di atas tumpukan buku tentang "Debugging JavaScript Seperti Seorang Zen Master" dan "Panduan Bertahan Hidup dari Klien Revisi Tak Terbatas". Grup WhatsApp "Warga Rukun Bumbleswick-upon-Avon" meledak dengan notifikasi. Biasanya isinya seputar jadwal arisan, keluhan tentang tempat sampah yang belum diangkut, atau foto kucing Pak Broto yang lagi-lagi nyangkut di pohon. Tapi kali ini berbeda. Jauh berbeda.

**Bu Agnes:** *ASTAGA! ADA NAGA DI BUKIT WILLOW!!! HIJAU MENGKILAP! BESAR SEKALI!*
**Pak RT:** *Tenang Bu Agnes, mungkin hanya layangan besar? Atau balon udara promosi sosis terbaru?*
**Mas Bejo (penjual gorengan):** *Balon udara bentuk naga? Yang bener aja Pak RT. Ini jelas naga sungguhan! Tadi nyembur api warna UNGU! Saya lihat sendiri pas lagi goreng bakwan!*
**Bu Agnes:** *BUKAN HIJAU! BIRU LANGIT DENGAN GARIS PERAK! SEPERTI GAUN MALAM SYAHRINI!*

Barnaby mendengus. "Naga? Dengan semburan api ungu? Mungkin `background-image: url('dragon.gif');` dengan `filter: hue-rotate(180deg) saturate(200%);`," pikirnya, lebih tertarik menganalisis potensi properti CSS penampakan itu daripada kenyataannya. Ia kembali fokus pada `div`-nya yang keras kepala. Naga bisa menunggu. `vertical-align: middle;` tidak.

## Investigasi Gaya Flexbox

Namun, desa kecil Bumbleswick-upon-Avon tidak bisa menunggu. Kepanikan menyebar lebih cepat dari `!important` dalam stylesheet yang berantakan. Beberapa warga mengunci diri di rumah, yang lain mulai membentuk kelompok ronda bersenjatakan sapu dan penggaruk daun. Ada juga yang mencoba menjual 'asuransi anti-naga' dengan premi yang mencurigakan murah.

Barnaby, yang akhirnya menyerah pada `div`-nya dan memutuskan untuk prokrastinasi dengan dalih 'riset lapangan', mulai mengumpulkan 'data'. Deskripsi naga itu sangat tidak konsisten, seperti mencoba membuat desain web yang sama persis di Netscape Navigator dan Google Chrome terbaru. Ada yang bilang bersisik zamrud (`#2ECC71`), ada yang bilang biru safir (`#0F52BA`), ada yang bilang sebesar truk gandeng (`width: 100vw; height: 300px;`), ada yang bilang sekecil kambing bandot (`max-width: 150px;`). Semburan apinya pun bervariasi dari merah membara (`#FF0000`) hingga ungu elektrik (`#8A2BE2`) bahkan hijau neon (`#39FF14`) – yang terakhir ini dilaporkan oleh Pak Tua Henderson yang terkenal buta warna.

"Ini tidak logis," pikir Barnaby sambil membuat sketsa kasar di belakang tagihan internet. "Kecuali... kecuali 'naga' ini menggunakan semacam *responsive design*. Mungkin ukurannya berubah tergantung *viewport* pengamat? Atau warnanya diatur oleh *media query* berdasarkan waktu?" Ide ini terasa jauh lebih masuk akal baginya daripada keberadaan makhluk mitologi yang melanggar hukum fisika dan termodinamika.

Di tengah 'analisis datanya', ia bertemu Nenek Mildred Periwinkle, seorang wanita sepuh dengan rambut ungu terang (`color: #800080;`) dan kacamata sebesar piring kecil. Nenek Mildred, mantan penata rambut yang kini mengklaim sebagai pakar kriptozoologi paruh waktu, mendekati Barnaby dengan tatapan serius.

"Anak muda," katanya dengan suara serak, "kau tampak seperti orang yang mengerti soal *styling*. Naga itu... gayanya agak... *kuno*. Sisiknya memang berkilau, tapi *layout*-nya kaku sekali. Terlalu *float-based*, kalau kau paham maksudku."

Barnaby mengerjap. "Maksud Nenek... `display: block;`?"

"Tepat! Seharusnya lebih *fluid*, lebih *grid-like*! Dan semburan apinya itu... aduh, warnanya terlalu *garish*. Butuh *gradient* yang lebih halus, mungkin sedikit *box-shadow* untuk kedalaman," Nenek Mildred melanjutkan, mengabaikan tatapan bingung Barnaby.

Didorong oleh rasa ingin tahu yang aneh dan komentar Nenek Mildred yang absurd, Barnaby memutuskan untuk memeriksa lokasi penampakan terakhir di Bukit Willow. Di sana, di antara semak belukar dan jejak kaki yang tampak seperti tapak ban traktor mini yang aneh, ia menemukan sesuatu yang berkilauan. Sebuah serpihan kecil, tipis, berwarna hijau terang.

Barnaby mengeluarkannya dari saku, alat *color picker* digital portabelnya (setiap web developer sejati punya satu, tentu saja). Alat itu berbunyi bip. `#32CD32` (Lime Green). Tapi ada sesuatu yang lain. "Hmm," gumam Barnaby, mendekatkan alatnya. "Ada semacam efek tambahan... `opacity: 0.8; box-shadow: 0 0 15px rgba(255, 215, 0, 0.7);`... Aneh. Sisik naga dengan *box-shadow* emas?" Ini adalah anomali CSS paling aneh yang pernah ia temui di dunia nyata.

## Debugging Naga di Gudang Tua

Nenek Mildred, dengan insting penata gaya alam liar yang entah dari mana datangnya, menunjuk ke arah sebuah gudang tua reyot di ujung bukit yang selama ini dihindari warga karena dikira berhantu atau setidaknya, pajaknya belum lunas. "Energi *styling* yang buruk berasal dari sana," bisiknya.

Barnaby, meskipun skeptis tentang 'energi styling', setuju bahwa gudang itu adalah satu-satunya tempat yang belum diperiksa dan cukup besar untuk menyembunyikan sesuatu—entah itu naga, traktor mini, atau tumpukan majalah rajut Nenek Mildred yang hilang tahun lalu.

Mereka mendorong pintu gudang yang berderit (suara yang mirip `transition: transform 0.5s ease-in-out;` yang kurang oli). Di dalamnya, di tengah debu dan sarang laba-laba seukuran topi, berdiri... bukan naga.

Itu adalah sebuah *drone* raksasa. Sangat raksasa. Seukuran mobil van kecil. Seluruh permukaannya dilapisi oleh panel-panel LED fleksibel yang kini menampilkan pola sisik hijau statis (`background-color: #32CD32;`) dengan beberapa panel yang berkedip-kedip rusak – sumber serpihan yang ditemukan Barnaby. Di depannya, sebuah proyektor holografik canggih dan beberapa nosel penyemprot air berwarna tergeletak tak berdaya.

Di sudut gudang, duduk seorang pria kurus dengan rambut acak-acakan dan kacamata tebal yang melorot, memegang tablet dengan antarmuka yang tampak seperti versi mimpi buruk dari Adobe Photoshop dicampur dengan terminal Linux. Ini adalah Reginald Splinter, seniman lokal eksentrik yang dikenal karena karya instalasinya yang... yah, membingungkan.

"Oh, hai," kata Reginald datar, tanpa mengalihkan pandangan dari tabletnya. "Kalian pasti datang karena naga itu ya? Maaf, sepertinya ada *bug* di *rendering engine*-nya. Aku mencoba membuat `gradient: linear-gradient(45deg, #FFD700, #FF4500, #8B0000);` untuk efek api, tapi malah jadi `filter: panic(100%) brightness(2) contrast(0.5);` di seluruh desa."

Barnaby dan Nenek Mildred saling pandang.

"Jadi... tidak ada naga?" tanya Barnaby, merasa sedikit kecewa sekaligus lega karena tidak perlu memikirkan *responsive design* untuk makhluk mitologi.

"Tentu saja tidak," jawab Reginald, akhirnya menoleh. "Ini proyek seni instalasi interaktif terbaruku. 'Persepsi Ambigu dalam Lanskap Rural: Sebuah Studi Kasus tentang Histeria Massa dan Pencahayaan Dinamis'. Aku ingin melihat bagaimana orang bereaksi terhadap stimulus visual yang tidak konsisten. Semacam *A/B testing* eksistensial, tapi dengan lebih banyak teriakan. Aku mengatur warna dan ukuran 'naga' ini pakai *script* sederhana, semacam... yah, CSS untuk realitas." Ia menunjuk tabletnya. "Lihat, ini *stylesheet*-nya."

Nenek Mildred mendekat, mengamati kode di tablet Reginald. "Hmm, sintaksmu agak berantakan, Nak. Tidak heran *rendering*-nya kacau. Kau seharusnya pakai `flexbox` untuk *positioning* apinya, bukan `absolute`! Dan deklarasi warnamu... tidak konsisten! Kau butuh *variable* CSS!"

## Ketika Realitas Butuh Refactoring

Kabar tentang 'naga drone' Reginald menyebar secepat gosip awal, mengubah kepanikan menjadi campuran antara rasa malu, kekesalan, dan sedikit kekaguman enggan pada tingkat kerumitan lelucon (atau karya seni?) tersebut. Koran lokal Bumbleswick Bugle memuat berita utama: "SENIMAN LOKAL CIPTAKAN NAGA DARI LAMPU DISKO DAN KABEL, WARGA NYARIS EVAKUASI MASSAL".

Reginald, bukannya ditangkap karena menyebabkan keresahan publik, malah menjadi selebriti dadakan. Ia diundang ke acara teh sore Balai Desa untuk menjelaskan 'visi artistiknya', meskipun sebagian besar warga lebih tertarik bertanya di mana ia membeli panel LED semurah itu.

Nenek Mildred menawarkan diri menjadi 'Konsultan Styling Kriptozoologi' untuk proyek Reginald berikutnya, dengan janji akan membuat 'makhluk' selanjutnya lebih *fashion-forward* dan *semantically correct*.

Barnaby Fluttershy kembali ke mejanya, ke `div`-nya yang masih membangkang. Dunia luar mungkin penuh dengan naga palsu, seniman gila, dan nenek-nenek pakar CSS, tapi baginya, tantangan terbesar tetaplah membuat elemen itu berada di tengah halaman. Ia menatap kode itu lagi, lalu ke jendela, memikirkan sisik LED `#32CD32` dengan *box-shadow* emas. Mungkin, pikirnya, CSS memang lebih misterius dan jauh lebih berbahaya daripada naga mana pun. Setidaknya naga (palsu) tidak peduli tentang kompatibilitas lintas peramban.

---
**Illustration:** "A comical scene inside a dusty, cluttered barn. In the center is a large, slightly malfunctioning drone covered in green LED panels, resembling a wonky dragon. A disheveled artist type (Reginald) is frantically typing on a tablet displaying CSS code. An elderly woman with bright purple hair (Nenek Mildred) is gesturing emphatically at the drone, seemingly giving styling advice. A bewildered web developer (Barnaby) is holding a small, shiny green LED panel and looking at it through a digital color picker tool, completely ignoring the giant drone."