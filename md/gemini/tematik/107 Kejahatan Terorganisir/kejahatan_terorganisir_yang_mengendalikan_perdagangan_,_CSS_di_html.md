# Perang Properti Visual Tak Kasatmata

## Beige yang Meresahkan Jiwa

Budi Santoso adalah seorang pria yang hidupnya didefinisikan oleh piksel. Bukan sembarang piksel, tapi piksel yang tertata rapi, yang jarak antar elemennya konsisten, yang palet warnanya harmonis—atau setidaknya, tidak membuat mata ingin mengajukan surat pengunduran diri dari tengkoraknya. Sebagai desainer web lepas di kota metropolitan semi-fiktif Bandar Rapi, Budi menghabiskan sebagian besar jam sadarnya menatap layar, bergulat dengan klien yang permintaannya seringkali berada di spektrum antara “tidak mungkin secara teknis” hingga “secara estetika merupakan kejahatan terhadap kemanusiaan”.

Namun, beberapa minggu terakhir ini, ada tren baru yang meresahkan Budi lebih dari permintaan klien untuk menggunakan font Comic Sans pada situs korporat. Tren itu adalah warna. Lebih spesifik lagi, warna beige. Bukan sembarang beige, tapi kode hex spesifik #F5F5DC. Warna ini, yang oleh Budi secara pribadi dikategorikan sebagai “warna dinding rumah sakit yang menyerah pada kehidupan”, tiba-tiba muncul di mana-mana. Klien barunya, sebuah startup penjual kaus kaki bergambar tapir, bersikeras menggunakan #F5F5DC sebagai latar belakang utama situs mereka. Portal berita lokal, BandarRapiNews.com, tempat Budi kadang mendapat proyek sampingan, tiba-tiba mengubah header-nya menjadi gradasi halus dari #F5F5DC ke #F4F4DB (yang pada dasarnya masih beige). Bahkan warung pecel lele langganannya mengganti spanduk hijaunya yang ikonik dengan spanduk baru berwarna… ya, Anda bisa tebak. Beige.

“Ini tidak alami,” gumam Budi pada monitornya, yang menampilkan inspector tool peramban yang sedang menyorot kode CSS sebuah situs iklan baris lokal. “Popularitas warna tidak menyebar secepat ini, kecuali jika ada… konspirasi.” Tentu saja, Budi sering berpikir ada konspirasi di balik banyak hal—mulai dari mengapa harga bandwidth internetnya naik lagi, hingga mengapa kucing tetangganya selalu menatapnya dengan pandangan menghakimi. Tapi kali ini, rasanya berbeda. Rasanya… terorganisir.

## Kode CSS Misterius di Balik Layar

Kegelisahan Budi memuncak saat ia sedang melakukan debugging rutin untuk BandarRapiNews.com. Ada keluhan bahwa halaman artikel kadang terasa sedikit ‘berkedip’ saat dimuat, sebuah fenomena yang oleh pengguna awam digambarkan sebagai “agak aneh, tapi mungkin laptop saya sudah uzur”. Budi, dengan insting pemburu bug-nya yang terlatih, menyelam ke dalam lautan kode CSS situs tersebut. Dan di sanalah ia menemukannya, tersembunyi di antara deklarasi font-family dan margin, sebaris kode yang tampak janggal:
    
    
          body::after {
      content: '';
      position: fixed;
      top: 0; left: 0;
      width: 1px; height: 1px;
      background-color: #F5F5DC;
      opacity: 0.001;
      z-index: -9999;
      transition: background-color 0.001ms ease-in-out !important;
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Kode ini aneh. Sangat aneh. Ia menciptakan elemen pseudo ::after pada body yang ukurannya hanya 1x1 piksel, nyaris tak terlihat, tersembunyi di belakang segalanya (z-index: -9999), dengan tingkat transparansi hampir nol (opacity: 0.001), dan diberi warna #F5F5DC. Yang paling mencurigakan adalah properti transition dengan durasi 0.001 milidetik. Itu adalah transisi yang begitu cepat sehingga mustahil dilihat mata, tapi cukup untuk ‘menyentuh’ properti background-color secara teknis.

“Untuk apa ini?” Budi menggaruk kepalanya, sebuah aktivitas yang biasanya ia lakukan ketika berhadapan dengan permintaan klien untuk membuat tombol ‘buat lebih besar’ pada logo. Setelah penelusuran lebih lanjut, ia menemukan variasi kode serupa di hampir semua situs populer yang berbasis di Bandar Rapi. Semuanya mengarah ke warna #F5F5DC, disajikan dengan cara yang hampir subliminal. Ini bukan sekadar tren. Ini adalah… injeksi gaya terorganisir.

Upaya Budi untuk mencari pencerahan menemui jalan buntu. Forum developer lokal menganggap pertanyaannya sebagai lelucon atau kebingungan pemula. Polisi Siber Polda Bandar Rapi, setelah mendengarkan penjelasan Budi yang penuh istilah teknis selama lima belas menit, hanya menyarankan agar ia mencoba clear cache perambannya.

## Pertemuan Tak Terduga dengan Paddington dan Marginoto

Putus asa dan sedikit paranoid, Budi memutuskan untuk menenangkan diri di warung kopi favoritnya, ‘Kafein & Kerning’. Saat sedang meratapi nasib dunia desain web sambil menyeruput kopi tubruk, dua sosok berbadan tegap menghampirinya. Yang satu lebar bahunya, yang lain agak kurus tinggi. Mereka memperkenalkan diri sebagai Paddy Lebar dan Marji Sempit.

“Mas Budi, kan? Yang jago CSS itu?” tanya Paddy dengan suara serak. Budi mengangguk ragu, otaknya langsung membayangkan skenario terburuk—apakah ini penagih utang karena ia lupa bayar lisensi software?

“Kami ada masalah kecil, Mas,” sambung Marji, mencondongkan tubuhnya. “Logo di web internal kami kok agak miring ke kiri ya? Kata Bos, alignment-nya kacau. Bisa tolong benerin?”

Mereka menyodorkan sebuah laptop butut yang layarnya menampilkan halaman login sederhana dengan logo bergambar jangka sorong dan kuas cat yang membentuk huruf ‘CC’. Latar belakangnya? Tentu saja, #F5F5DC. Budi, yang naluri perfeksionisnya langsung terusik oleh logo yang memang miring sekitar 3 piksel itu, tanpa sadar mengambil alih laptop.

“Ini padding-nya nggak konsisten,” gumam Budi sambil mengetik cepat. “Dan margin-nya harus di-set auto biar ke tengah. Siapa yang bikin ini?”

“Anu… itu… si Didin bagian IT, tapi dia lagi cuti sakit gigi,” jawab Paddy sambil melirik Marji.

Dalam lima menit, Budi sudah memperbaiki layout halaman login tersebut. Sebagai ucapan terima kasih, Paddy mentraktirnya bakwan jagung. Saat mereka hendak pergi, Marji tak sengaja nyeletuk, “Wah, Nyonya Esmeralda pasti senang logonya udah rapi lagi.”

Nama itu—Esmeralda—terngiang di kepala Budi. Dari halaman login yang sempat ia lihat, Budi berhasil mengintip alamat IP server internal mereka yang tertera di footer (sebuah kecerobohan keamanan siber level pemula, mungkin ulah Didin si sakit gigi). Sebuah nama dan sebuah alamat IP. Konspirasi beige ini mulai terlihat bentuknya.

## Markas Besar Estetika Sentosa

Pelacakan IP membawa Budi ke sebuah ruko tua di pinggiran Bandar Rapi. Plang nama yang sudah pudar bertuliskan “CV. Estetika Sentosa - Dulu Toko Bahan Bangunan”. Pintunya sedikit terbuka. Didorong oleh rasa penasaran yang mengalahkan rasa takutnya (dan mungkin sedikit efek kafein berlebih), Budi menyelinap masuk.

Di dalam, ia menemukan sebuah ruang kontrol dadakan. Puluhan monitor menampilkan berbagai situs web lokal, heatmap pergerakan mata pengguna, dan yang paling aneh, sebuah peta digital kota Bandar Rapi yang ditandai dengan grid overlay dan persentase saturasi warna #F5F5DC di tiap kecamatan. Di tengah ruangan, seorang wanita paruh baya dengan tatanan rambut geometris yang presisi dan kacamata berbingkai tebal sedang menatap peta itu dengan intens.

“Selamat datang, Tuan Santoso,” katanya tanpa menoleh. “Saya sudah menduga Anda akan menemukan kami. Saya Nyonya Esmeralda Flexbox.”

Budi terdiam, separuh kagum separuh ngeri.

“Anda pasti bertanya-tanya, mengapa beige?” Nyonya Flexbox berbalik, senyum tipis tersungging di bibirnya. “Karena beige adalah kanvas netral! Fondasi dari harmoni visual! Selama bertahun-tahun, kota ini tercabik-cabik oleh perang tren warna yang tak berkesudahan. Merah menyala bulan ini, biru elektrik bulan depan. Kekacauan! Saya, melalui The Cascade Cartel, hanya ingin membawa kedamaian. Ketenangan estetika universal. Dengan menyuntikkan #F5F5DC secara subliminal melalui kode CSS di situs-situs yang paling sering dikunjungi warga, kami secara perlahan tapi pasti membentuk preferensi bawah sadar mereka. Menuju kesatuan visual!”

Dia menunjuk ke sebuah grafik. “Lihat! Penjualan cat tembok warna beige naik 400% dalam tiga bulan! Permintaan seragam kantor warna beige melonjak! Ini bukan sekadar kejahatan, Tuan Santoso. Ini adalah… penataan ulang persepsi massal.” Dia mengakui adanya keuntungan finansial sampingan dari pabrik cat “Beige Abadi” miliknya, tapi itu dianggapnya bonus semata. Tujuan utamanya murni: order through CSS.

## Klimaks Kabel dan Kekacauan Default

Saat Nyonya Flexbox sedang berapi-api menjelaskan visinya tentang dunia yang semua elemen visualnya ter-align sempurna sesuai golden ratio, Paddy dan Marji masuk membawa sekotak donat. Marji, dalam upayanya meraih donat berlapis meses terakhir, secara tidak sengaja menyenggol seikat kabel tebal yang menjuntai dari rak server utama.

Terjadi percikan api kecil, diikuti suara ‘bzzt’ yang menyedihkan, dan kemudian… keheningan. Semua monitor di ruangan itu mati.

Di seluruh Bandar Rapi, efeknya seketika. Situs BandarRapiNews.com kembali ke tampilan default peramban—latar putih, teks hitam Times New Roman, link biru standar. Toko online kaus kaki tapir tiba-tiba tampak seperti situs dari era GeoCities. Kekacauan visual total melanda lanskap digital kota. Injeksi #F5F5DC lenyap tanpa jejak.

Nyonya Esmeralda Flexbox mematung, ekspresinya campuran antara syok dan kemarahan seorang art director yang master file-nya baru saja korup.

Epilognya agak antiklimaks. Nyonya Flexbox ditangkap bukan karena mendalangi konspirasi CSS terbesar dalam sejarah Bandar Rapi, melainkan karena CV. Estetika Sentosa ternyata menunggak Pajak Bumi dan Bangunan selama lima tahun terakhir. Paddy dan Marji, karena dianggap menunjukkan bakat dalam ‘mengatur ulang barang’ (meskipun secara destruktif), secara ironis direkrut oleh Dinas Kebersihan Kota.

Budi Santoso kembali ke kehidupan freelance-nya, kini dengan paranoia baru terhadap warna beige dan kecenderungan untuk memeriksa kode sumber setiap situs yang ia kunjungi. Bandar Rapi kembali menjadi kota dengan estetika visual yang semrawut, penuh warna-warni norak, dan iklan pop-up yang mengganggu—sebuah kekacauan yang, Budi sadari dengan enggan, terasa jauh lebih hidup daripada harmoni paksa berwarna beige. Perang properti visual mungkin telah usai untuk saat ini, tapi pertempuran piksel akan selalu berlanjut.

---

**Illustration:** "A chaotic scene inside a makeshift command center in an old shop. Monitors are dead, showing default browser styles (Times New Roman text on white background). A stylishly dressed middle-aged woman (Nyonya Flexbox) looks horrified. Two clueless-looking thugs (Paddy and Marji) stand near a sparking server rack, one holding a donut box. A nerdy web designer (Budi) stands awkwardly in the middle of the room, looking confused but slightly relieved. The overall style is quirky and slightly absurd, with visible CSS code snippets floating faintly in the air."
