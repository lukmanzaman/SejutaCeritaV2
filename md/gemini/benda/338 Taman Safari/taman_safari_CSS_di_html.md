# Kebun Binatang Itu Butuh Sedikit Padding

## Panggilan dari Habitat yang Salah Format

Barry Kusamanto adalah seorang pria yang hidupnya belakangan ini terasa seperti halaman web yang gagal dimuat. Karirnya sebagai *web developer freelance* sedang mengalami *error 404: Client Not Found*. Satu-satunya email yang masuk ke inbox-nya selama seminggu terakhir adalah penawaran pembesaran bagian tubuh yang bahkan tidak dia miliki dan notifikasi bahwa masa berlaku domain portofolionya akan segera habis, sebuah ironi digital yang menyakitkan.

Lalu, datanglah email itu. Subjeknya hanya: "Perbaikan Tampilan Mendesak - Prioritas Tinggi!" Pengirimnya adalah Taman Safari Lembah Nganga, sebuah tempat yang reputasinya lebih mirip legenda urban daripada destinasi wisata keluarga. Barry pernah mendengar desas-desus: tiketnya murah gila, hewannya agak… kaku, dan ada bau aneh seperti ozon bercampur kotoran kuda nil. Tapi pekerjaan adalah pekerjaan, terutama ketika tagihan internet mengancam akan memutuskan satu-satunya jendela Barry ke dunia luar (selain jendela apartemennya yang menghadap tembok bata).

Telepon wawancara dengan manajernya, seorang pria bernama Timbul Pranoto, berlangsung singkat dan membingungkan. Pak Timbul lebih banyak bicara tentang "konsistensi visual palet warna zebra" dan "masalah *responsiveness* kandang jerapah saat dilihat dari sudut berbeda" daripada kualifikasi Barry. Barry, yang mengira ini hanya metafora aneh untuk desain web, mengangguk setuju lewat telepon, membayangkan dirinya memperbaiki *slider* gambar hewan di beranda situs mereka. Dia tidak tahu betapa literalnya Pak Timbul.

## Inspeksi Elemen di Dunia Nyata

Taman Safari Lembah Nganga ternyata lebih aneh dari desas-desus. Terletak di lembah yang memang tampak menganga—seolah bumi sendiri bosan dan memutuskan untuk menguap—tempat itu sepi. Beberapa pengunjung tampak berkeliaran dengan ekspresi bingung, seperti baru saja mencoba memahami syarat dan ketentuan layanan yang ditulis dalam bahasa Klingon.

Hewan-hewannya… ada di sana. Zebra bergaris rapi, mungkin *terlalu* rapi. Singa yang berjemur tampak membeku dalam pose agung yang sama setiap kali Barry melirik. Seekor monyet di pohon terlihat menggaruk kepala dengan gerakan yang sedikit tersendat, seperti animasi GIF yang *buffering*. Dan benar saja, ada bau ozon samar di udara.

Pak Timbul menyambut Barry dengan jabat tangan erat dan senyum lebar yang tidak mencapai matanya. "Ah, Tuan Kusamanto! Akhirnya! *Layout* kita benar-benar kacau sejak developer terakhir… yah, menghilang begitu saja. Ayo, saya tunjukkan masalah `<div>` utama kita."

Pak Timbul tidak membawa Barry ke kantor ber-AC dengan komputer. Sebaliknya, dia membawanya langsung ke kandang zebra. "Lihat ini!" seru Pak Timbul, menunjuk seekor zebra yang salah satu garis hitamnya terlihat sedikit pudar di bagian tepi. "Ini jelas masalah `border-color` yang tidak konsisten! Dan perhatikan `margin` antar garisnya, terlalu rapat di bagian perut. Kita butuh lebih banyak `padding` di sana!"

Barry mengedipkan mata. "Maaf, Pak? Maksud Anda… kita akan mengecat ulang zebranya?"

"Mengecat?" Pak Timbul tertawa terbahak-bahak, suara yang terdengar seperti kerikil digiling dalam blender. "Tidak, tidak! Itu pendekatan kuno! Kita gunakan *Direct Styling Injection*! Ambil ini!" Dia menyodorkan alat aneh yang tampak seperti pistol cat mainan yang dimodifikasi dengan antena dan beberapa tombol berlabel aneh (`font-size`, `opacity`, `z-index`). "Arahkan ke area yang bermasalah, pilih properti CSS yang benar, dan terapkan!"

Barry ragu-ragu mengarahkan alat itu ke garis zebra yang pudar. Dia menekan tombol `border-color` dan memilih `#000000` dari palet warna kecil di layar alat. Garis itu seketika menjadi hitam pekat.

"Nah, begitu!" seru Pak Timbul puas. "Sekarang coba tambahkan `padding: 5px;` di antara garis-garis di perut itu."

Barry mencoba, dan secara ajaib, garis-garis hitam di perut zebra itu sedikit bergeser, menciptakan ruang putih yang lebih lebar di antaranya. Zebra itu sendiri tampak tidak peduli, masih mengunyah rumput dengan tatapan kosong yang sama. Di kejauhan, Barry samar-samar mendengar suara *bip* elektronik singkat.

"Itu hanya… sistem pendingin," kata Pak Timbul cepat, mengalihkan perhatian Barry ke kandang sebelah. "Sekarang, masalah jerapah ini. `height`-nya kadang tidak proporsional dengan `width` lehernya, terutama saat resolusi pengunjung rendah… maksud saya, saat mereka melihat dari jauh."

Hari-hari berikutnya berjalan dalam kabut absurditas. Barry mendapati dirinya "mengedit CSS" dunia nyata. Dia mengatur `float: right;` pada seekor badak agar tidak menghalangi pemandangan danau (badak itu meluncur mulus ke kanan). Dia mencoba menerapkan `animation: bounce;` pada kanguru, yang mengakibatkan hewan itu melompat-lompat dengan kaku dan tidak alami sebelum akhirnya *crash* dan kembali ke posisi diam. Dia menghabiskan satu sore penuh berdebat dengan Pak Timbul tentang apakah bulu flamingo lebih cocok menggunakan `background: linear-gradient(to right, #FFC0CB, #FF69B4);` atau cukup `background-color: #FFB6C1 !important;`. Suara *bip* misterius itu terdengar semakin sering.

Pak Timbul selalu punya penjelasan. Developer sebelumnya meninggalkan "kode warisan yang mengerikan", "komentarnya tidak jelas", dan "menggunakan terlalu banyak `!important` yang merusak segalanya". Dia adalah contoh sempurna dari klien mimpi buruk, kecuali klien ini memintamu mengatur `box-shadow` pada seekor tapir.

## Ketika `display: none;` Gagal Berfungsi

Keanehan memuncak di dekat kandang tapir. Tapir itu kadang terlihat transparan sebagian, seolah `opacity`-nya turun tanpa sebab. Suatu sore, saat mencoba memperbaiki `z-index` tapir yang membuatnya tampak tembus pandang di depan semak kecil, Barry melihat sesuatu di balik hewan itu. Dinding belakang kandang tampak berkedip-kedip, seperti elemen `<div>` yang `display: none;`-nya gagal diterapkan dengan benar.

Didorong rasa ingin tahu dan dosis kafein yang tidak sehat, Barry menunggu Pak Timbul pergi untuk "mengkalibrasi ulang `aspect-ratio` buaya". Dia mendekati dinding yang berkedip itu. Dengan sedikit dorongan, sebagian dinding itu bergeser, membuka celah ke sebuah ruangan gelap. Bau ozon di sini sangat kuat. Dan suara *bip* itu berasal dari dalam.

Ruangan itu bukan gudang pakan atau kantor. Di tengah ruangan berdiri sebuah mesin besar yang berdengung pelan, penuh kabel kusut dan lampu berkedip. Mesin itu memproyeksikan cahaya kompleks ke serangkaian lensa dan cermin, yang kemudian mengarah keluar, ke seluruh penjuru taman safari. Di salah satu layar monitor yang masih menyala, terlihat baris-baris kode yang mirip CSS, tapi dengan parameter aneh seperti `texture_mapping_algorithm`, `ambient_occlusion_level`, dan `fauna_behavior_script`.

"Ah, Tuan Kusamanto. Menemukan *backend*-nya, ya?" Suara Pak Timbul bergema dari belakang Barry. Pria itu berdiri di ambang pintu, senyumnya kini terlihat lebih menyeramkan daripada ramah.

"Ini… ini semua…?" Barry tergagap, menunjuk ke mesin dan proyeksi cahaya.

"Hologram," kata Pak Timbul datar. "Generasi ke-7. Sistem Proyeksi Habitat Imersif. Sedikit ketinggalan zaman, memang, tapi masih berfungsi. Sebagian besar." Dia menepuk mesin itu. "Hewan asli terlalu merepotkan. Mahal, berantakan, dan kadang menggigit. Hologram jauh lebih efisien. Tinggal atur 'CSS'-nya, dan voila! Kebun binatang instan."

Suara *bip* terdengar lagi, lebih keras kali ini. Lampu di mesin berkedip merah.

"Sistemnya mulai tidak stabil," gumam Pak Timbul. "Developer sebelumnya mencoba mencuri *source code*-nya. Terpaksa saya… nonaktifkan aksesnya. Secara permanen. Sekarang, Anda yang harus menjaga agar `<div>` singa tidak menimpa `<span>` antelop, mengerti?"

Kesadaran menghantam Barry seperti tag `<h1>` yang tidak ditutup dengan benar. Semua keanehan, instruksi absurd, developer yang menghilang, bau ozon—semuanya masuk akal dalam cara yang paling tidak masuk akal. Pak Timbul bukan sekadar manajer eksentrik, dia adalah ilmuwan gila yang menjalankan kebun binatang hantu.

## Debugging Eksistensial di Lembah Nganga

Barry kini tahu terlalu banyak. Pilihan ada dua: mencoba kabur dan kemungkinan berakhir sebagai *commented-out code* seperti pendahulunya, atau bermain sesuai aturan gila Pak Timbul.

Barry memilih opsi ketiga: bertahan hidup dengan gaya.

"Baik, Pak Timbul," kata Barry, mencoba terdengar profesional. "Saya lihat ada masalah serius dengan `render priority` di sektor primata. Dan `refresh rate` burung beo itu perlu dioptimalkan. Mungkin kita bisa coba `lazy loading` untuk hewan yang jarang terlihat?"

Pak Timbul tampak terkesan. "Ide bagus! Efisiensi! Saya suka cara berpikir Anda!"

Dan begitulah kehidupan baru Barry dimulai. Dia menjadi *Chief Styling Officer* untuk kebun binatang holografik. Siang hari dia berdebat tentang `border-radius` tanduk rusa atau `filter: blur(2px)` pada macan tutul agar terlihat lebih menyatu dengan latar belakang. Malam hari, diam-diam dia mencoba menyisipkan kode SOS ke dalam *script* perilaku burung beo, berharap ada satpam yang cukup bosan untuk memperhatikan seekor burung digital yang berkedip-kedip dengan pola aneh.

Pesan terakhir yang berhasil dia kodekan sebelum Pak Timbul mengajaknya membahas `gradient overlay` untuk bulu merak adalah: ".--. . .-. .-.. ..- / -.- --- .--. .. / -.. .- -. / .-. --- ..- - . .-. / -... .- .-. ..- / ... . --. . .-. .- .-.-.-" (PERLU KOPI DAN ROUTER BARU SEGERA). Apakah pesan itu akan sampai? Hanya waktu dan algoritma rendering burung beo itu yang tahu.

---
**Illustration:** "A hapless web developer, Barry, wearing a safari hat, nervously aiming a toy-like ray gun labeled 'CSS Injector' at a slightly glitchy, pixelated zebra in a zoo enclosure. The zebra looks blankly ahead. In the background, the zoo manager, Pak Timbul, beams maniacally while holding a clipboard with CSS code snippets."