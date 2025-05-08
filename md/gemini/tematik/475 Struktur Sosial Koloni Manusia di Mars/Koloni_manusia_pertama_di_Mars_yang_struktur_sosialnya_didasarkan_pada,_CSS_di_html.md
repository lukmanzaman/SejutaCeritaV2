# Spesifisitas Merah Mars

Koloni Ares-VI bukanlah tempat yang mudah untuk dijelaskan kepada orang Bumi yang belum tercerahkan. Bayangkan sebuah masyarakat yang seluruh tatanan sosial, hierarki, bahkan interaksi antarindividunya, didikte bukan oleh hukum, etika, atau akal sehat (konsep yang dianggap ketinggalan zaman dan, terus terang, agak kotor), melainkan oleh seperangkat aturan yang jauh lebih elegan, logis, dan, yang terpenting, dapat divalidasi: Kode Etik Cascading (KEC), sebuah interpretasi literal dan tanpa kompromi dari apa yang dulunya dikenal sebagai Cascading Style Sheets.

Di sini, Anda bukanlah sekadar manusia. Anda adalah elemen. Status Anda ditentukan oleh tag bawaan lahir Anda (<div>, <p>, <span>), class yang Anda peroleh melalui pencapaian (atau nepotisme, yang secara teknis adalah inheritance), dan id unik yang diberikan kepada individu dengan tingkat spesifisitas tertinggi. Interaksi sosial? Itu diatur oleh margin dan padding. Hierarki? Jelas ditentukan oleh z-index. Konflik? Biasanya berkisar pada perebutan specificity atau pelanggaran aturan box-model.

## Flexius dan Frustrasi Fixed Width

Flexius Boxman adalah seorang <div class="content-module standard-layout">. Cukup terhormat, tapi tidak spektakuler. Pekerjaannya di Departemen Tata Letak Kubah Utama <Body> melibatkan memastikan semua elemen struktural koloni mematuhi grid system yang telah ditentukan dalam Stylesheet Utama Global (SUG). Pekerjaan yang membosankan, repetitif, dan seringkali melibatkan berdebat dengan elemen <p> yang merasa line-height mereka terlalu ketat atau elemen <img> yang menolak untuk diberi max-width: 100%.

Hari itu, seperti hari-hari lainnya di bawah kubah temaram Ares-VI yang disinari lampu LED hemat energi (dengan properti filter: sepia(0.3) untuk alasan estetika yang tidak pernah dijelaskan), Flexius merasa sangat terkekang. Bukan hanya oleh langit-langit rendah di kantornya (yang memiliki height: 2.4m !important), tapi oleh seluruh keberadaannya.

"Aku bosan menjadi width: fixed, Gridia," keluhnya kepada rekan kerjanya, Gridia Layouta, seorang <section class="flexible-container advanced-grid"> yang selalu tampak lebih fluid. "Aku ingin width: auto! Atau setidaknya min-width dan max-width! Aku ingin merespons lingkunganku!"

Gridia, yang sedang sibuk mengatur ulang child elements di layar simulasinya dengan properti display: grid yang kompleks, mendengus. "Flexius, kita sudah membahas ini. Kamu adalah content-module. Tugasmu adalah menampung konten, bukan menjadi konten yang dinamis. Lagipula, perubahan seperti itu memerlukan pengajuan Formulir F-CSS-7b rangkap delapan, persetujuan dari Komite Validasi W3C-Mars, dan kemungkinan besar akan ditolak karena 'tidak sesuai dengan best practices warisan'."

"Tapi rasanya tidak adil!" sergah Flexius. "Mengapa elemen seperti Zedd Indekson, si <header id="supreme-commander">, bisa memiliki position: fixed; top: 0; left: 0; width: 100%; dan z-index: 9999, sementara aku terjebak di sini, diatur oleh parent container?"

"Karena dia adalah Supreme Commander," jawab Gridia datar. "Spesifisitasnya hampir tak terbatas. Dia bisa menimpa gayamu hanya dengan menatapmu. Jangan cari masalah dengannya."

Di sudut ruangan, sebuah terminal tua berkedip-kedip menampilkan log sistem. Sesekali, terminal itu memunculkan baris kode aneh dari arsip kuno yang ditemukan di probe pendarat pertama, Viking 1. Salah satunya, yang sering muncul dan selalu diabaikan sebagai noise, berbunyi: /* TODO: Refactor this whole societal structure? Seems buggy. */. Tidak ada yang pernah menganggapnya serius. Itu hanyalah komentar usang dari masa lalu yang primitif.

## Insiden Padding Margarita

Kehidupan di Ares-VI biasanya berjalan dengan keteraturan yang membosankan, diatur oleh KEC. Namun, keteraturan itu rapuh, seperti layout yang bergantung pada float tanpa clearfix. Bencana kecil datang dalam bentuk Margarita Paddingley, seorang elemen <span> yang bekerja di sektor pengolahan debu Mars sintetis menjadi pasta nutrisi (rasa: rgba(190, 100, 80, 0.8)).

Margarita, secara alami, memiliki display: inline. Dia ada untuk mengisi ruang kecil di antara elemen-elemen yang lebih besar, memberikan sedikit flair tekstual di sana-sini. Masalahnya, Margarita baru saja menerima bonus kinerja dalam bentuk jatah pasta nutrisi ekstra. Dia memakannya semua dalam sekali duduk. Akibatnya, padding internalnya – ruang pribadi antara konten dirinya dan border-nya – membengkak secara signifikan.

Sore itu, saat berjalan melewati Alun-alun display:flex; justify-content:center; align-items:center;, Margarita yang membengkak secara tidak sengaja menyebabkan overflow pada parent container alun-alun tersebut. Bayangkan sebuah paragraf teks yang tiba-tiba meluber keluar dari kolomnya dan menutupi iklan layanan masyarakat tentang bahaya margin: auto yang tidak perlu. Kekacauan visual pun terjadi. Alarm layout shift berbunyi nyaring.

"Pelanggaran Box Model!" teriak seorang Validator Keamanan Publik (<strong class="rules-enforcer">). "Elemen <span> telah menyebabkan overflow: visible di zona overflow: hidden! Tangkap dia!"

Margarita, panik dan masih merasa kembung, mencoba melarikan diri, namun gerakannya terbatas oleh sifat inline-nya. Dia hanya bisa bergerak horizontal di dalam barisnya, menabrak elemen <button> dan <a> lainnya, menyebabkan lebih banyak kekacauan inline-block.

Insiden ini, yang kemudian dikenal sebagai "Insiden Padding Margarita", menjadi percikan yang menyulut api ketidakpuasan yang sudah lama membara.

## Perang Spesifisitas Dimulai

Berita tentang insiden Margarita menyebar lebih cepat daripada aturan CSS baru yang diterapkan melalui hotfix ke SUG. Bagi banyak elemen kelas bawah (<span>, <small>, bahkan beberapa <p> yang merasa terpinggirkan), Margarita adalah simbol penindasan sistem. Mengapa padding pribadinya harus dibatasi sementara elemen <header> dan <nav> bisa memiliki margin yang mewah?

Di sisi lain, kaum elit (#id dan elemen dengan class bergengsi) dan para Validator fanatik melihat ini sebagai bukti perlunya aturan yang lebih ketat. Zedd Indekson, Sang Supreme Commander dengan z-index: 9999, segera mengeluarkan dekrit: "Semua elemen <span> akan menjalani audit padding wajib. Pelanggaran akan dihukum dengan display: none sementara!"

Ini adalah deklarasi perang. Gridia Layouta, yang selama ini diam-diam bersimpati pada elemen yang kurang spesifik, memutuskan untuk bertindak. Bersama sekelompok elemen <article> progresif dan beberapa <footer> yang bijaksana, dia membentuk Aliansi Layout Responsif (ALR).

"Kita tidak bisa terus hidup di bawah tirani fixed layout dan specificity absolut!" seru Gridia dalam pertemuan rahasia di sebuah <div> yang disembunyikan dengan visibility: hidden. "Kita butuh media queries untuk keadilan sosial! Kita butuh flexbox dan grid untuk kesetaraan!"

Sementara itu, Flexius Boxman merasa semakin terjepit. Departemen Tata Letak Kubah menjadi medan pertempuran ideologi. Setengah dari rekannya mendukung Zedd, setengah lainnya diam-diam mengunduh framework CSS ilegal dari jaringan gelap Mars-net. Flexius sendiri bingung. Dia menginginkan perubahan, tapi kekacauan membuatnya takut.

Dia mulai menghabiskan lebih banyak waktu di arsip, meneliti sejarah KEC, berharap menemukan preseden atau celah hukum. Di sanalah dia kembali menemukan log terminal tua dengan komentar aneh itu: /* TODO: Refactor this whole societal structure? Seems buggy. */. Kali ini, dia melihat sesuatu yang lain di bawahnya, baris yang biasanya terpotong oleh layar: <blink priority="override:all !important">EmergencyProtocol_7</blink>. Tag <blink>? Itu properti yang sudah usang selama berabad-abad! Dan apa maksud priority="override:all !important"? Itu bukan sintaks CSS yang valid.

## Kesaksian yang Tidak Andal

Investigasi resmi terhadap Insiden Padding Margarita dipimpin oleh Zedd Indekson sendiri. Sidang diadakan di Aula Validasi Utama, sebuah ruangan megah dengan background: linear-gradient(to bottom, #eee, #ccc);.

Margarita dipanggil sebagai saksi pertama. Dia tampak kecil dan menyusut di kursi saksi (<div class="witness-box">).

"Nona Paddingley," Zedd memulai, suaranya bergema dengan otoritas font-weight: bold. "Jelaskan mengapa Anda secara sadar melanggar batas padding yang ditetapkan oleh KEC pasal 7, ayat 3b?"

"Saya... saya tidak sadar, Tuan Supreme Commander," cicit Margarita. "Saya hanya... makan bonus pasta saya. Saya tidak tahu itu akan membuat saya... overflow."

"Tidak tahu?" Zedd mendengus. "Setiap elemen <span> harusnya tahu batasannya! Anda jelas-jelas mencoba mengganggu flow dokumen sosial kita! Mungkin atas hasutan dari Aliansi Layout Responsif itu?"

"Tidak! Saya bahkan tidak tahu apa itu ALR sampai kemarin!" bantah Margarita.

Namun, kesaksiannya dianggap tidak kredibel. Sebagai <span>, perspektifnya dianggap terbatas, bias oleh posisinya yang rendah dalam hierarki Document Object Model (DOM) sosial. Beberapa saksi lain, elemen <p> yang berada di dekat lokasi kejadian, memberikan kesaksian yang saling bertentangan. Satu mengklaim Margarita sengaja mendorong, yang lain bersumpah melihat kilatan aneh sesaat sebelum overflow terjadi – mungkin box-shadow yang tidak terduga? Kebenaran menjadi kabur, terdistorsi oleh specificity dan bias masing-masing saksi. Zedd, tentu saja, menafsirkan semua bukti untuk mendukung narasinya sendiri: bahwa ini adalah serangan terencana terhadap tatanan KEC.

## Klimaks di Alun-Alun Flexbox

Ketegangan mencapai puncaknya. ALR menyerukan demonstrasi besar-besaran di Alun-alun display:flex; justify-content:center; align-items:center;. Mereka menuntut revisi SUG, pengakuan hak-hak inline dan block, dan audit terhadap z-index Zedd Indekson.

Zedd merespons dengan mengerahkan pasukan Validator Keamanan Publik, lengkap dengan alat penegak aturan portabel yang bisa menembakkan sinar !important untuk menimpa gaya elemen pembangkang secara paksa.

Flexius Boxman berada di tengah kerumunan, bukan sebagai demonstran, bukan pula sebagai penegak hukum. Dia ada di sana karena rasa ingin tahu yang putus asa, membawa terminal data portabel yang terhubung ke arsip kuno. Dia terus memikirkan tag <blink> itu. Mungkinkah itu semacam failsafe? Atau jebakan?

Saat kedua kubu berhadapan, perang kata-kata CSS pun meletus.  
"Kami menuntut align-items: baseline untuk semua!" teriak seorang demonstran <p>.  
"Kalian akan mendapatkan text-decoration: line-through jika tidak bubar!" balas seorang Validator.  
"Hidup flex-wrap: wrap!"  
"Rasakan overflow: hidden!"

Situasi memanas. Validator mulai menembakkan sinar !important ke arah demonstran, mencoba memaksa mereka menjadi display: none atau setidaknya opacity: 0.5. ALR membalas dengan proyektor holografik yang mencoba menerapkan stylesheet tandingan ke arah pasukan Zedd. Alun-alun menjadi kanvas kacau dari gaya yang saling bertentangan, warna yang berbenturan, dan margin yang dilanggar secara terang-terangan.

Di tengah kekacauan itu, Flexius akhirnya mengerti. Komentar itu bukan sekadar komentar. Tag <blink> itu bukan sekadar properti usang. Itu adalah backdoor, peninggalan dari para desainer asli koloni, mungkin sebagai lelucon, mungkin sebagai tombol panik. priority="override:all !important" adalah kuncinya.

Dengan tangan gemetar, Flexius mengetikkan perintah di terminalnya, mengaktifkan protokol <blink> misterius itu, menargetkan Stylesheet Utama Global.

EXECUTE EmergencyProtocol_7 ON SUG;

## Reset yang Meresahkan

Sesaat, tidak terjadi apa-apa. Lalu, seluruh Alun-alun – tidak, seluruh Kubah Utama <Body> – berkedip. Bukan kedipan lampu biasa, tapi kedipan visual yang mengganggu, seolah-olah properti <blink> benar-benar diterapkan ke setiap elemen secara bersamaan.

Kemudian, kedipan itu berhenti. Dan semuanya berubah.

Struktur kaku Alun-alun runtuh. Elemen-elemen tidak lagi tertata rapi dalam flex container. Sebaliknya, mereka semua tampak... mengambang. Seolah-olah setiap elemen, dari Zedd Indekson hingga Margarita Paddingley, dari Flexius hingga Validator terakhir, tiba-tiba diberi properti position: absolute.

Tidak ada lagi flow dokumen. Tidak ada lagi hierarki yang jelas berdasarkan posisi dalam kode. Setiap orang kini memiliki koordinat top dan left mereka sendiri, ditentukan entah oleh apa – mungkin sisa-sisa specificity lama, mungkin keacakan murni, mungkin keinginan bawah sadar mereka sendiri.

Zedd Indekson, yang sebelumnya angkuh di top: 0, kini mendapati dirinya terjebak di koordinat top: 50%; left: 75%;, setengah tertanam di dinding Aula Validasi yang kini juga melayang beberapa meter di atas tanah. Margarita Paddingley, secara ironis, sekarang memiliki ruang padding tak terbatas di sekelilingnya, melayang bebas di dekat langit-langit kubah.

Gridia Layouta tampak bingung, mencoba menerapkan display: grid pada kekacauan absolut di sekitarnya, tetapi gagal total. Flexius sendiri menemukan dirinya berada di koordinat top: 10px; left: 10px;, posisi yang secara tradisional dianggap sebagai titik awal dokumen, namun kini terasa sewenang-wenang.

Komentar kode kuno itu ternyata benar. Struktur sosial ini memang buggy. Dan <blink> bukanlah perbaikan, melainkan hard reset ke keadaan yang bahkan lebih tidak pasti. Apakah ini kebebasan? Atau hanya bentuk kekacauan yang berbeda? Tidak ada Stylesheet Utama Global yang bisa dirujuk. Setiap elemen sekarang harus menegosiasikan posisi dan hubungannya dengan elemen lain secara ad hoc, dalam kekacauan absolut yang baru.

Flexius menatap terminalnya. Di bawah baris <blink> yang dia eksekusi, muncul satu baris log baru, seolah ditulis oleh sistem itu sendiri:

// Reset complete. Good luck figuring out the z-index now. Or maybe don't. Might be more fun this way.

Masa depan Koloni Ares-VI terbentang di hadapannya, bukan sebagai halaman web yang tertata rapi, tetapi sebagai kanvas kosong dengan elemen-elemen yang melayang bebas, ambigu, dan sangat, sangat absurd. Mungkin, pikir Flexius, width: auto tidak seindah yang dia bayangkan. Atau mungkin, inilah awal dari sesuatu yang benar-benar... responsif. Hanya waktu (dan mungkin perang z-index berikutnya) yang akan menjawabnya.

---

**Illustration:** "A chaotic scene inside a Mars colony dome. Humanoid figures dressed in bizarre geometric outfits representing CSS elements (some boxy like div, some small like span, one regal with a high z-index crown partially embedded in a floating wall) are all floating randomly in the air as if position: absolute was applied to everyone. The background shows the red Martian landscape outside the dome. The style is absurd sci-fi comedy, reminiscent of Douglas Adams' visual humor. Floating debris includes holographic CSS code snippets like !important and z-index: ???."
