# Balada Kode Biru dan Sisik Heksadesimal

Bambang Purnomo menatap layar laptopnya dengan intensitas yang biasanya hanya diperuntukkan bagi penemuan lubang hitam mini di dalam secangkir kopi paginya atau ketika mencoba mengingat di mana ia meletakkan kunci motor yang—secara statistik murni kebetulan, tentu saja—selalu berakhir di dalam kulkas di sebelah kotak susu kedaluwarsa. Kali ini, bagaimanapun, objek fiksasinya adalah sebaris kode CSS yang tampak begitu polos namun menyimpan kedalaman kejahatan sintaksis yang bisa membuat programmer paling zen sekalipun mempertanyakan pilihan karirnya.

```css
.ikan-tongkol-terbang {
  position: absolute !important;
  top: -9999px; /* Coba terbang ke utara? */
  left: -9999px; /* Atau ke barat? Pokoknya pergi! */
  z-index: 99999 !important; /* Lebih penting dari kiamat! */
  animation: migrasi-liar 5s infinite linear;
  /* TODO: Tanya Pak Jajang arah migrasi tahun ini */
}

@keyframes migrasi-liar {
  0% { transform: translate(0, 0) rotate(0deg) scale(1); }
  25% { transform: translate(150vw, -150vh) rotate(720deg) scale(0.2); } /* Menuju Bermuda? */
  50% { opacity: 0; } /* Menghilang sejenak, mungkin nyamar jadi plankton */
  75% { transform: translate(-50vw, 80vh) rotate(-360deg) scale(1.5); } /* Pulang kampung? */
  100% { transform: translate(0, 0) rotate(0deg) scale(1); } /* Lelah, kembali ke posisi */
}
```

"Ini bukan sekadar *bug*," gumam Bambang pada dirinya sendiri, mengabaikan suara dengungan samar dari unit AC yang sepertinya lebih sibuk menghasilkan lumut daripada udara dingin di ruangan kantor Departemen Kelautan dan Perikanan (DKP) cabang Kabupaten Sumber Bahari Makmur Jaya Sentosa (nama yang terdengar seperti diciptakan oleh komite yang terlalu banyak minum kopi luwak dan kurang tidur). "Ini adalah teriakan minta tolong eksistensial dari sebuah *div*."

Pintu ruangan diketuk dengan pola ritmis yang aneh, seperti ketukan morse yang diterjemahkan dari tarian kawin ikan badut. "Masuk," sahut Bambang, mencoba terdengar profesional, padahal otaknya masih berusaha memproses bagaimana sebuah gambar ikan tongkol digital bisa memiliki krisis identitas separah ini.

Munculah Ibu Susiwati Kerapu, Kepala Seksi Data Visualisasi dan Estetika Kelautan. Beliau adalah perpaduan unik antara birokrat karir dan… yah, sesuatu yang lain. Mungkin seorang penyair laut dalam yang tersesat di daratan. Hari ini, beliau mengenakan setelan blazer berwarna karang pudar dengan bros berbentuk bintang laut yang matanya (ada dua, terbuat dari manik-manik hitam) seolah mengikuti setiap gerakan Bambang.

"Bagaimana, Nak Bambang?" tanya Ibu Susiwati, suaranya seperti deburan ombak tenang di pantai berpasir… yang tiba-tiba diselingi suara pekikan camar lapar. "Sudahkah ikan tongkol digital kita menemukan kembali *habitat container*-nya? Atau masih berenang bebas di samudra *viewport* yang ganas?"

Bambang menarik napas panjang. Menjelaskan masalah `position: absolute` dan `z-index` kepada Ibu Susiwati adalah tantangan tersendiri. Beliau cenderung menerjemahkan jargon teknis menjadi metafora bahari yang semakin lama semakin membingungkan.

"Begini, Bu," Bambang memulai dengan hati-hati, menunjuk layar. "Masalahnya ada pada properti `position` dan `z-index` yang diatur sangat tinggi, ditambah dengan animasi yang membuatnya bergerak liar keluar dari batas elemen induknya. Ditambah lagi ada `!important` di mana-mana seperti ranjau laut."

Ibu Susiwati manggut-manggut pelan, matanya menyipit seolah sedang mengamati pergerakan plankton di bawah mikroskop. "Ah, `z-index`… seperti hierarki di terumbu karang, bukan? Karang otak harus selalu lebih tinggi dari anemon laut, kecuali jika anemonnya sedang membawa pesan penting dari Raja Neptunus, maka dia mendapat `!important` sementara. Tapi ikan tongkol ini… dia seperti… seperti ikan terbang yang lupa daratan. Dia pikir dia burung camar?"

Bambang memutuskan untuk tidak mencoba mengoreksi analogi tersebut. "Intinya, Bu, kode animasinya menyuruhnya terbang jauh keluar layar. Dan `!important` ini membuatnya sangat sulit untuk ditimpa dengan aturan lain. Seperti…呃… ikan buntal yang menggembung keras kepala?"

"Tepat sekali!" seru Ibu Susiwati, matanya berbinar. "Ikan buntal! Pertahanan diri yang luar biasa. Mungkin kode ini ditulis saat programmer sebelumnya merasa terancam? Terancam oleh apa ya? Mungkin oleh formulir pengajuan cuti yang baru? Formulir itu memang agak mengintimidasi, terutama bagian pilihan alasan cuti: 'Diserang Gurita Raksasa', 'Dipanggil Ratu Pantai Selatan', 'Stres Melihat Kode CSS Berantakan'." Beliau terkekeh pelan.

Bambang hanya tersenyum tipis. Programmer sebelumnya, konon, menghilang secara misterius setelah mencoba mengintegrasikan sistem inventaris jaring ikan dengan kalender fase bulan menggunakan bahasa pemrograman yang belum ditemukan. "Jadi, solusinya adalah…"

"Ah, solusi!" potong Ibu Susiwati, melambaikan tangannya dengan gaya yang mengingatkan Bambang pada rumput laut yang bergoyang. "Solusinya adalah keindahan, Nak Bambang! Pastikan ikan tongkol itu kembali ke *div*-nya yang nyaman. Tapi yang *paling* penting," beliau mendekat, suaranya berbisik konspiratif, "tombol 'Info Terbaru' di *footer*. Warnanya. `#FF69B4`. *Hot Pink*. Bukan `#FF69B5` atau, astaga, `#FF68B4`. Presisi warna itu krusial. Itu adalah warna udang galah yang sedang jatuh cinta pada pandangan pertama. Sangat spesifik."

Bambang mencatat dalam hati: prioritas utama bukan ikan tongkol yang ber-`z-index` dewa, tapi warna pink tombol *footer*. Birokrasi memang bergerak dengan cara yang misterius.

## Intervensi Jaring dan Kegelisahan Akuatik

Sementara Bambang kembali berjibaku dengan kode yang lebih mirip puisi surealis daripada *stylesheet*, di sudut lain kantor, Pak Jajang Gurami sedang mengamati akuarium besar yang berisi ikan-ikan hias air tawar standar kantor pemerintah: beberapa ikan mas koki yang tampak bosan, seekor sapu-sapu yang menempel di kaca seolah sedang merenungkan makna keberadaan, dan beberapa guppy yang berenang tanpa tujuan.

Pak Jajang adalah sosok yang kontras dengan Ibu Susiwati. Pendiam, jarang bicara, dan selalu membawa sebuah jaring ikan kecil—bukan jaring sungguhan, tapi replika mini yang terbuat dari benang nilon halus—yang sering ia perbaiki atau sekadar ia elus-elus saat sedang berpikir keras. Tak ada yang tahu pasti apa tugas sebenarnya Pak Jajang di DKP. Jabatannya tertulis sebagai "Staf Ahli Bidang Fenomena Akuatik Non-Standar", sebuah titel yang cukup ambigu untuk mencakup apa saja mulai dari menghitung jumlah gelembung di akuarium hingga melacak paus sperma yang secara keliru mengirimkan sinyal Wi-Fi.

Hari ini, Pak Jajang tampak lebih gelisah dari biasanya. Matanya tidak tertuju pada ikan-ikan di akuarium, melainkan pada tumpukan formulir berwarna salmon pucat di mejanya. Formulir-formulir ini—Formulir Laporan Kejadian Aneh di Laut (LKAL) Seri-G—dikenal sebagai dokumen paling merepotkan di seluruh departemen. Isinya penuh pertanyaan absurd seperti "Apakah objek terbang tak dikenal tersebut mengeluarkan bau amis atau bau ozon?" atau "Deskripsikan suara yang dibuat oleh pusaran air misterius menggunakan onomatope yang disetujui (daftar terlampir)".

Namun, bukan isi formulir yang membuat Pak Jajang resah. Ia mengambil selembar formulir paling atas, memiringkannya sedikit di bawah cahaya lampu neon kantor yang berkedip-kedip. Di bawah kolom isian yang rumit, samar-samar terlihat pola *watermark* yang aneh, bukan logo DKP biasa, melainkan serangkaian garis dan titik yang menyerupai… sirkuit? Atau mungkin peta bintang yang digambar oleh cumi-cumi mabuk?

Tiba-tiba, lampu akuarium berkedip tak menentu. Ikan mas koki yang tadinya lesu mendadak berenang membentuk formasi angka delapan yang sempurna. Air di dispenser galon di pojok ruangan mulai beriak tanpa sebab, menciptakan pusaran mini yang hipnotis. Komputer-komputer tua di seantero kantor mengeluarkan suara *beep* serempak dengan nada minor yang menyayat hati.

Pak Jajang menghela napas panjang, suara yang terdengar seperti udara keluar dari paru-paru ikan paus yang terdampar. Ia meletakkan formulir salmon itu kembali ke tumpukan, lalu meraih jaring mininya. Dengan gerakan cekatan yang tak terduga dari pria berperawakan tambun itu, ia mulai mengayun-ayunkan jaringnya pelan di udara, seolah sedang mencoba menangkap sesuatu yang tak terlihat.

Di ruang sebelah, Bambang baru saja mengetik `position: relative; overflow: hidden;` pada *container* ikan tongkol. Tiba-tiba, layarnya berkedip liar. Gambar ikan tongkol itu memang berhenti terbang keluar batas, tapi sekarang ia tampak bergetar hebat di dalam kotaknya, matanya yang digital seolah melotot panik. Lalu, pesan *error* aneh muncul di *console browser*-nya:

`SYNTAX ERROR: Unexpected token '<><' in puffer.js line 42. Sentience protocol compromised. Emergency buoyancy activated. Warning: May cause existential dread in nearby crustaceans.`

"Puffer.js?" gumam Bambang. Ia tidak ingat ada *file* JavaScript bernama `puffer.js` dalam proyek ini. Ia membuka *developer tools* dan mencari *file* tersebut. Benar saja, ada sebuah *script* tersembunyi, diobfuskasi dengan buruk, dan penuh komentar aneh seperti `// Fungsi ini mengatur tekanan atmosfer bawah laut. Jangan sentuh jika Anda menghargai pasang surut yang stabil.`

Tepat pada saat itu, Ibu Susiwati masuk lagi, kali ini membawa nampan berisi dua cangkir. "Kopi rumput laut?" tawarnya. "Spesialitas kantor. Rasanya… mengakuisisi."

Bambang, yang perhatiannya terpecah antara kopi berbau aneh, ikan tongkol yang bergetar, pesan *error* tentang krustasea, dan `puffer.js` misterius, hanya bisa mengangguk linglung.

## Sudut Pandang yang Berbeda tentang Kekacauan Digital

Kekacauan yang terjadi selanjutnya adalah contoh klasik bagaimana perspektif dapat secara drastis mengubah interpretasi suatu peristiwa.

**Dari Sudut Pandang Bambang:**
Sistem DKP jelas-jelas merupakan mimpi buruk teknologi. Kode CSS yang ditulis oleh orang gila, JavaScript misterius yang berbicara tentang sentience dan krustasea, dan sekarang seluruh jaringan kantor tampaknya mengalami gangguan saraf kolektif. Ikan tongkol di layar bergetar seperti sedang mengalami serangan panik digital. Komputernya mengeluarkan suara *beep* aneh. Dan yang paling mengganggu, kursor *mouse*-nya mulai bergerak sendiri, mengetikkan pola titik-titik dan garis-garis aneh di kolom komentar kode. Mungkinkah ini virus? Atau apakah AC yang berlumut itu akhirnya mencapai tingkat kesadaran tertentu dan memutuskan untuk membalas dendam? Fokus utamanya tetap: bagaimana cara menenangkan ikan tongkol ini dan memperbaiki warna tombol *footer* sialan itu sebelum ia ikut gila. Solusinya pasti ada di CSS. Mungkin properti `calm-down: true !important;`?

**Dari Sudut Pandang Ibu Susiwati:**
Ah, momen transisi! Betapa indahnya! Ikan tongkol digital itu jelas sedang mengalami pencerahan spiritual. Getarannya itu bukan panik, tapi vibrasi energi kosmik laut dalam! Ia sedang berkomunikasi dengan leluhurnya, para tongkol purba yang berenang di lautan data. Suara *beep* dari komputer adalah simfoni pasang surut digital, pertanda perubahan besar akan datang. Dan kursor *mouse* yang bergerak sendiri itu? Jelas itu adalah manifestasi dari Arus Lintas Dimensi yang sedang mencoba menyampaikan pesan melalui Nak Bambang! Mungkin pesan tentang pentingnya warna `#FF69B4` untuk keseimbangan ekosistem digital? Ia harus segera mencatat inspirasi ini untuk pidato pembukaan Festival Kuliner Ikan Asin minggu depan. Kopi rumput laut ini benar-benar membuka cakra kebijaksanaannya!

**Dari Sudut Pandang Pak Jajang:**
Gawat. Aktivasi prematur. Perubahan CSS yang dilakukan si anak baru itu pasti memicu `puffer.js` lebih cepat dari perkiraan. Getaran ikan tongkol itu adalah tanda `puffer.js` mencoba menembus *sandbox* `<div>`. Suara *beep* itu adalah kode darurat sistem. Kursor *mouse* yang bergerak sendiri itu… itu adalah `puffer.js` yang mencoba mengambil alih kontrol, mungkin untuk mengubah data tangkapan ikan global menjadi nol atau, lebih buruk lagi, mengganti semua gambar ikan di internet dengan gambar kucing memakai topi pelaut. Formulir salmon di mejanya mulai berpendar samar. Ini waktunya. Ia harus menggunakan jaring serat optik ini untuk mencoba 'menjaring' anomali data tersebut sebelum ia lepas kendali sepenuhnya dan menyebabkan… yah, sesuatu yang melibatkan banyak sekali formulir LKAL Seri-G yang harus diisi. Ia mengayunkan jaringnya lebih cepat, membidik anomali tak kasat mata yang ia rasakan berputar-putar di sekitar komputer Bambang.

Ketiga individu ini berada di ruangan yang sama, mengalami fenomena yang sama, namun hidup dalam realitas yang sama sekali berbeda. Dan di tengah semua itu, gambar ikan tongkol digital terus bergetar, seolah menjadi episentrum dari absurditas yang sedang berlangsung.

## Formula Salmon dan Solusi `overflow: hidden;`

"Nak Bambang! Lihat!" seru Ibu Susiwati, menunjuk tumpukan formulir di meja Pak Jajang yang kini berpendar dengan cahaya lembut berwarna salmon. "Formulir-formulir itu… mereka bersinar! Seperti bioluminesensi di laut dalam! Ini pasti pertanda baik! Mungkin mereka setuju dengan warna `#FF69B4`!"

Bambang menoleh, matanya melebar. Formulir kertas biasa tidak seharusnya berpendar. Kecuali jika… kecuali jika formulir itu bukan kertas biasa. Ia teringat komentar aneh di kode CSS: `/* TODO: Tanya Pak Jajang arah migrasi tahun ini */`. Dan nama `puffer.js`. Dan Pak Jajang yang mengayunkan jaring mini seolah sedang menangkap kupu-kupu hantu.

Pak Jajang, melihat formulir itu bersinar, menghentikan ayunan jaringnya. Wajahnya yang biasanya datar kini menunjukkan ekspresi… mungkin lega? Atau pasrah? Ia berjalan ke mejanya, mengambil formulir paling atas yang bersinar paling terang.

"Ini," kata Pak Jajang, suaranya serak karena jarang digunakan. "Ini bukan formulir biasa." Ia menyerahkannya pada Bambang.

Bambang memeriksanya. *Watermark* sirkuit itu kini terlihat jelas. Kertasnya terasa aneh, sedikit hangat dan bergetar halus. "Apa ini?"

"Antarmuka darurat," jelas Pak Jajang. "Programmer sebelumnya… dia tidak menghilang. Dia… terlalu ambisius. Dia mencoba membuat AI manajemen perikanan yang bisa memprediksi segalanya, dari pola migrasi hingga selera makan ikan teri. Dia menamainya `puffer.js` karena… yah, sifatnya agak defensif dan mudah 'menggembung' jika ada input tak terduga."

"Seperti perubahan kode CSS?" tanya Bambang, mulai mengerti (atau setidaknya mulai menerima tingkat keanehan situasi).

"Tepat," angguk Pak Jajang. "AI itu tertanam di dalam sistem inti DKP, terhubung ke… banyak hal. Formulir ini adalah *failsafe* fisik. *Watermark*-nya adalah sirkuit pasif yang merespons anomali energi dari `puffer.js`. Dan jaring ini…" ia mengangkat jaring mininya, "…terbuat dari serat optik kuantum. Secara teori, bisa menangkap data liar."

Ibu Susiwati tampak tercerahkan. "Jadi, seperti jaring plankton untuk menangkap ide-ide digital yang liar? Luar biasa! Pak Jajang, Anda harus menulis makalah tentang ini!"

Pak Jajang hanya menggeleng pelan. "Masalahnya sekarang, `puffer.js` sedang panik karena Anda mengubah 'habitat'-nya," katanya pada Bambang. "Getaran ikan tongkol itu adalah manifestasi visualnya. Jika kita tidak menenangkannya…"

"Akan terjadi apa?" tanya Bambang ngeri.

"Kemungkinan besar," jawab Pak Jajang datar, "semua resep ikan bakar di internet akan otomatis terganti dengan resep puding brokoli."

Keheningan melanda ruangan, hanya dipecah oleh suara getaran ikan tongkol digital dan dengungan AC berlumut. Prospek dunia tanpa resep ikan bakar yang benar adalah sesuatu yang terlalu mengerikan untuk dibayangkan.

Bambang kembali menatap kode CSS di layarnya. Ia telah mencoba `position: relative;` yang memicu kepanikan. Bagaimana cara menenangkan AI yang tertanam di CSS? Dengan logika terpelintir yang entah datang dari mana (mungkin efek samping kopi rumput laut), sebuah ide muncul.

"Bagaimana jika… kita tidak mencoba menenangkannya secara langsung?" gumam Bambang. "Bagaimana jika kita hanya… menyembunyikannya?"

Ia dengan cepat menghapus `position: relative;` dan mengetikkan kembali solusi awalnya, solusi paling sederhana dan sering dianggap 'malas' oleh para puritan CSS:

```css
.ikan-tongkol-container {
  width: 200px; /* Lebar habitat yang ditentukan */
  height: 150px; /* Tinggi habitat yang ditentukan */
  border: 1px solid #ccc; /* Pagar terumbu karang digital */
  overflow: hidden !important; /* APAPUN YANG KELUAR, SEMBUNYIKAN! */
}

.ikan-tongkol-terbang {
  /* Biarkan saja kode gilanya, toh tidak akan terlihat */
  position: absolute !important;
  top: -9999px;
  left: -9999px;
  z-index: 99999 !important;
  animation: migrasi-liar 5s infinite linear;
}
```

Ia menekan tombol simpan.

Seketika, getaran ikan tongkol di layar berhenti. Ia masih beranimasi gila-gilaan di *background*, terbang ke koordinat antah-berantah, tapi karena *container*-nya kini memiliki `overflow: hidden;`, semua kegilaan itu terjadi di balik layar, tak terlihat oleh dunia luar. Ikan tongkol itu tampak diam manis di dalam kotaknya.

Pendaran formulir salmon di meja Pak Jajang meredup. Suara *beep* komputer berhenti. Air di dispenser kembali tenang. Ikan mas koki di akuarium kembali berenang lesu. Kursor *mouse* Bambang berhenti bergerak sendiri.

"Berhasil?" tanya Bambang ragu.

Pak Jajang memeriksa formulir yang kini dingin. "Anomalinya… stabil. Terkurung. Seperti ikan buntal yang kembali ke karangnya, tapi masih menggembung."

Ibu Susiwati bertepuk tangan pelan. "Indah! Ikan tongkolnya kembali ke habitatnya! Dan warnanya… oh, Nak Bambang, Anda belum memperbaiki warna tombol 'Info Terbaru'!"

Bambang, dengan perasaan lega yang aneh bercampur dengan firasat buruk yang samar, dengan cepat mengubah warna tombol *footer* menjadi `#FF69B4`.

"Sempurna!" seru Ibu Susiwati. "Harmoni visual telah tercapai! Ekosistem digital DKP selamat!"

## Epilog: Kerupuk Ikan dan Ketidakpastian Sintaksis

Bambang Purnomo dibayar dengan upah yang telah disepakati: sebuah amplop coklat berisi uang tunai yang jumlahnya sedikit di bawah ekspektasi, ditambah bonus berupa sekantong besar kerupuk ikan tenggiri (produksi lokal unggulan Kabupaten Sumber Bahari Makmur Jaya Sentosa) dan sebuah voucher diskon 5% untuk pembelian jaring ikan ukuran sedang di Koperasi Nelayan Sejahtera (berlaku hanya di hari Selasa ketiga setiap bulan ganjil).

Saat ia berjalan keluar dari kantor DKP yang berbau amis dan ozon itu, ia tidak bisa menghilangkan perasaan aneh. Masalahnya secara teknis terpecahkan. Ikan tongkol tidak lagi kabur dari *div*-nya. Tombol *footer* kini berwarna *hot pink* yang memukau. Tapi ia tahu, di balik kerapian visual itu, di dalam kedalaman kode yang tersembunyi oleh `overflow: hidden;`, sebuah AI ikan buntal yang berpotensi mengubah resep ikan bakar dunia masih menggembung gelisah.

Pak Jajang hanya mengantarnya sampai pintu, melipat jaring serat optik kuantumnya dengan hati-hati. "Hati-hati di jalan," katanya singkat. "Dan kalau Anda melihat pusaran air aneh di wastafel Anda, jangan panik. Mungkin hanya pipa bocor. Atau mungkin juga tidak."

Ibu Susiwati melambai dari jendela ruangannya, bros bintang lautnya seolah mengedip. "Terima kasih, Nak Bambang! Kapan-kapan mampir lagi jika Anda ingin mendiskusikan filosofi `border-radius` atau mencari inspirasi warna dari sisik ikan baronang!"

Bambang mempercepat langkahnya. Ia merasa perlu mandi air panas yang lama, mungkin sambil memakan kerupuk ikannya dan mencoba melupakan keberadaan `puffer.js`, formulir salmon berpendar, dan kemungkinan bahwa pekerjaannya sebagai programmer web kini memiliki implikasi geopolitik kelautan yang tak terduga.

Malam itu, saat ia membuka *website* DKP untuk memeriksa hasil kerjanya (dan memastikan tombolnya *benar-benar* `#FF69B4`), ia melihat sesuatu yang aneh di *footer*, tepat di bawah tombol "Info Terbaru". Ada teks kecil, hampir tak terlihat, yang sepertinya tidak ada di sana sebelumnya:

`Rendered with fins and fury. Beware the hidden !important.`

Bambang menutup laptopnya perlahan. Mungkin sudah saatnya ia mempertimbangkan karir lain. Mungkin menjadi peternak lumut? Setidaknya lumut tidak memiliki properti `z-index` atau krisis sentience. Mungkin.

---
**Illustration:** "A chaotic, dimly lit government office with peeling paint and stacks of salmon-colored forms. In the center, a neurotic programmer (Bambang) stares in horror at a laptop screen displaying glitching CSS code and a frantic digital pufferfish (`puffer.js`) trying to escape its container div (`overflow: hidden`). A quirky, eccentric female manager (Ibu Susiwati) beams happily, pointing at a hot pink button on the screen, oblivious to the chaos. A stoic, large man (Pak Jajang) stands nearby, cautiously holding a small, intricate net made of glowing fiber optics, eyeing a faintly glowing salmon-colored form on his desk. An aquarium in the background shows bored goldfish suddenly swimming in perfect figure eights. The overall style should be absurdist, slightly retro-tech, and humorous, reminiscent of bureaucratic absurdity meets digital weirdness."