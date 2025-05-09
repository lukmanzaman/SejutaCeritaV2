# Riwayat Warung Kopi dan Selector Universal

Pak Jatmiko memiliki satu harapan sederhana dalam hidupnya di Kota Rengginang Asin: secangkir kopi buatannya yang tidak terlalu pahit. Bukan pahit elegan seperti dark chocolate atau kenangan mantan terindah, melainkan pahit menyebalkan yang membuat lidah mengerut seperti dompet di akhir bulan. Masalahnya, di Kota Rengginang Asin, rasa pahit kopi—bersama dengan warna langit senja, kelancaran lalu lintas sepeda ontel, dan tingkat kekenyalan bakso gerobak—diatur oleh Sistem Penataan Realitas (SPR), sebuah jaringan kode berbasis HTML dan CSS yang rumit dan seringkali temperamental. Harapan Pak Jatmiko terbungkus dalam sintaks kode yang benar, tersembunyi di antara tag-tag aneh dan properti CSS yang membingungkan.

## ## Kode Pahit di Pagi Hari

Pagi itu, seperti ratusan pagi sebelumnya, Pak Jatmiko duduk di depan Terminal SPR Kuno miliknya—sebuah perangkat mirip mesin tik yang terhubung ke teko kopi perak via kabel serabut warna-warni. Di layar hijaunya yang berkedip-kedip, terpampang struktur dasar warungnya dalam format pseudo-HTML:

```html
<warung-kopi id="jatmiko-jaya">
  <area-pelanggan class="sedikit-lengket">
    <meja kayu="jati-imitasi" status="goyang"/>
    <kursi plastik="merah-pudar" jumlah="4"/>
  </area-pelanggan>
  <dapur-mini>
    <kompor sumbu="satu-setengah"/>
    <teko-kopi id="pusaka-keluarga" bahan="perak-lapis-timah">
      <kopi class="pahit-persisten robusta-murah"/>
    </teko-kopi>
    <gula id="toples-semut" jenis="pasir-agak-coklat"/>
  </dapur-mini>
</warung-kopi>
```

"Baiklah, teko keramat," gumam Pak Jatmiko, jemarinya menari ragu di atas papan ketik. "Hari ini kita coba `sweetness-boost: 15%;`."

Ia mengetikkan baris CSS di jendela terpisah:

```css
#pusaka-keluarga .kopi-pahit-persisten {
  bitterness: moderate; /* Semoga kali ini berhasil */
  sweetness-boost: 15%;
  aroma: pleasing !important; /* Dicoba saja, siapa tahu */
}
```

Setelah menekan tombol 'Terapkan Perubahan' yang besar dan berwarna merah pudar, terdengar bunyi *'plink'* lembut dari teko. Pak Jatmiko menuang kopi ke cangkir kalengnya. Warnanya tampak normal, hitam pekat. Aromanya... lumayan. Ia menyeruput sedikit.

Matanya terbelalak. Bukan karena enak. Kopinya kini terasa seperti air gula yang terbakar, dengan *aftertaste* samar-samar seperti kaus kaki basah. Di layar SPR, pesan eror berkedip: `WARNING: Properti 'sweetness-boost' deprecated. Gunakan 'sugar-simulation-level'. Value '15%' tidak valid untuk 'sweetness-boost'. Fallback ke default: 'rasa-karamel-gosong'.`

"Astaga Naga Raksasa!" seru Pak Jatmiko, menggebrak meja pelan (takut properti `status="goyang"` pada meja menjadi `status="patah"`). "Kenapa dokumentasinya tidak pernah diperbarui?!"

Inilah realitas hidup di Kota Rengginang Asin. Kota yang didirikan oleh seorang visioner eksentrik bernama Profesor Santoso Serbaguna, yang percaya bahwa estetika dan fungsionalitas kehidupan sehari-hari bisa dikendalikan dengan logika pemrograman web. Awalnya sistem ini hanya mengatur warna cat tembok gedung balai kota dan jadwal mekar bunga sepatu di taman. Namun, seiring waktu, dan melalui serangkaian pembaruan kode yang kacau balau oleh Departemen Estetika Realitas (DER), SPR menyusup ke hampir setiap aspek kehidupan. Dari rasa makanan hingga pola cuaca lokal (properti `rain-intensity` seringkali bertabrakan dengan `desired-sunshine-hours`, menyebabkan gerimis berwarna jingga).

Pak Jatmiko menghela napas, menghapus kode CSS tadi, dan mencoba pendekatan lain. "Mungkin masalahnya di *selector*? Mungkin kelas `.kopi-pahit-persisten` terlalu spesifik?"

Ia mencoba selector yang lebih umum:

```css
#jatmiko-jaya coffee { /* Harusnya menarget semua kopi di warung */
  taste-profile: balanced-and-slightly-sweet;
  temperature: comfortably-hot;
}
```

Bunyi *'plonk'* yang lebih keras terdengar. Kali ini, bukan hanya kopi di teko yang berubah. Gelas berisi air putih di meja pelanggan tiba-tiba terasa manis samar, dan sebungkus keripik singkong di etalase mendadak mengeluarkan uap panas tipis.

"Bukan begini!" keluh Pak Jatmiko. Ia lupa bahwa di versi SPR terbaru, elemen `<kopi>` telah diganti dengan elemen custom `<minuman-berkafein type="kopi">` untuk alasan birokrasi yang hanya dipahami oleh DER. Menggunakan selector `coffee` secara generik malah memengaruhi elemen lain secara tak terduga melalui sistem *cascade* yang membingungkan.

## ## Tetangga Sebelah dan Tag Misterius

Di seberang jalan, Warung Kopi "Senyum Pagi" milik Bu Siti tampak selalu ramai. Kopi Bu Siti terkenal nikmat, pas manisnya, pas pahitnya, dengan aroma yang konon bisa membuat burung gereja bernyanyi lagu keroncong. Pak Jatmiko sering mengintip, mencoba menebak kode CSS apa yang digunakan Bu Siti.

"Pasti dia pakai `!important` di semua propertinya," gumam Pak Jatmiko iri. Properti `!important` dalam dunia SPR Kota Rengginang Asin adalah legenda urban. Konon, ia bisa menimpa aturan CSS paling keras kepala sekalipun, tapi sangat berisiko. Salah penggunaan bisa menyebabkan realitas lokal berkedip seperti lampu neon rusak atau, dalam kasus ekstrem yang tercatat di arsip DER, mengubah semua kucing di radius 5 meter menjadi adonan donat.

Suatu sore, saat warungnya sepi—seperti biasa—Pak Jatmiko memberanikan diri bertanya pada Bu Siti yang sedang menyapu teras warungnya.

"Bu Siti," sapanya ragu, "anu... kopi Ibu itu... CSS-nya bagaimana ya? Bisa pas begitu?"

Bu Siti tersenyum ramah, senyum yang menurut rumor diatur dengan `facial-expression: warm-and-genuine;`. "Oh, biasa saja, Pak Jatmiko. Tidak ada yang spesial."

"Tapi..." Pak Jatmiko mendekat, berbisik, "Apakah Ibu pakai... `!important`?"

Bu Siti tertawa kecil, suara tawanya seperti `audio-feedback: pleasant-chime;`. "Astaga, Pak Jatmiko, ya tidak lah! Berbahaya itu. Saya cuma pakai... yah, resep biasa."

Pak Jatmiko pulang dengan perasaan lebih bingung. Resep biasa? Di Kota Rengginang Asin, tidak ada yang 'biasa'. Pasti Bu Siti menyembunyikan sesuatu. Mungkin sebuah *selector* rahasia? Atau *pseudo-class* aneh seperti `:kopi-hampir-habis`?

Putus asa, Pak Jatmiko memutuskan mencari bantuan Mbah Gugel, seorang pensiunan DER yang terkenal eksentrik dan tinggal di pinggir kota, di sebuah rumah yang CSS-nya tampak sengaja dibuat kacau—dindingnya kadang transparan, atapnya berganti warna setiap jam.

Mbah Gugel, seorang pria tua dengan kacamata setebal dasar botol kecap dan rambut putih acak-acakan (`hair-style: chaotic-wisdom;`), sedang menyirami tanaman kaktus yang anehnya berdaun selada (`plant-species: cactus; override-leaf-texture: lettuce;`).

"Ah, Pak Jatmiko," sapa Mbah Gugel tanpa menoleh. "Masalah kopi lagi?" Sistem notifikasi Mbah Gugel tampaknya terhubung langsung ke jaringan gosip kota (`information-source: local-rumor-network; update-frequency: real-time;`).

"Benar, Mbah. Saya sudah coba berbagai *selector*, properti, bahkan *pseudo-element* `::after-taste`, tapi kopi saya tetap saja..."

"...seperti air cucian arang?" potong Mbah Gugel, akhirnya menoleh. Matanya bersinar jenaka. "Kode CSS itu seperti sambal, Nak Jatmiko. Terlalu banyak bumbu malah merusak rasa. Kadang, yang kau butuhkan bukan *selector* yang rumit atau properti `!important`, tapi tag HTML yang tepat."

"Tag HTML?" Pak Jatmiko bingung. "Bukankah struktur warung saya sudah standar?"

"Standar itu membosankan!" seru Mbah Gugel. "DER terus menambahkan tag-tag baru yang aneh bin ajaib. Pernah dengar tag `<rujak-cingur-pedas-level-berapa>`? Atau `<kucing-oren-tidur-di-atas-genteng>`? Itu semua ada di dokumentasi, kalau kau mau membacanya ribuan halaman."

Pak Jatmiko merasa pusing. "Lalu... tag apa yang relevan untuk kopi?"

Mbah Gugel tersenyum misterius. "Coba perhatikan sekelilingmu. Apa yang paling khas dari warungmu selain kopi pahit itu?"

Pak Jatmiko berpikir keras. Warungnya biasa saja. Meja goyang, kursi plastik... Oh! Di sudut dapur, ada setoples besar sambal terasi buatan istrinya yang terkenal sangat pedas. Pelanggan jarang ada yang berani mencoba.

"Sambal terasi saya, Mbah? Pedasnya level 5!" kata Pak Jatmiko bangga.

Mbah Gugel mengangguk puas. "Nah! Pernah coba deklarasikan itu di struktur HTML-mu? Pakai tag `<sambal-terasi-level-5>` di dalam `<dapur-mini>`."

"Untuk apa, Mbah?"

"Coba saja," kata Mbah Gugel, kembali menyirami kaktus seladanya. "Kadang, realitas butuh konteks yang spesifik untuk merender rasa dengan benar. Dan jangan lupakan *specificity*!"

Pak Jatmiko pulang dengan membawa nasihat aneh itu. Menambahkan tag `<sambal-terasi-level-5>` ke dalam struktur HTML warungnya terasa konyol. Apa hubungannya sambal super pedas dengan kopi pahit? Tapi ia sudah kehabisan akal.

## ## Style Jam Kota dan Selector Ajaib

Beberapa hari kemudian, pengumuman dari DER ditempel di tiang-tiang listrik (yang warnanya berubah-ubah sesuai `mood-kota-hari-ini`): "Kompetisi Style Jam Kota Rengginang Asin! Tunjukkan keahlian CSS-mu! Ubah aspek realitas paling membosankan di sekitarmu menjadi luar biasa! Pemenang utama akan mendapatkan konsultasi eksklusif selama 15 menit dengan Kepala Styler DER!"

Inilah kesempatan Pak Jatmiko. Konsultasi 15 menit dengan Kepala Styler! Mungkin dia bisa bertanya langsung bagaimana cara memperbaiki rasa kopinya. Harapan kembali membuncah (`emotion-state: hopeful; intensity: 75%; duration: temporary;`).

Ia memutuskan untuk menjadikan kopinya sebagai proyek Style Jam-nya. Targetnya: mengubah `.kopi-pahit-persisten` menjadi `.kopi-nikmat-legendaris`.

Ia mulai dengan menerapkan saran Mbah Gugel. Ia menambahkan tag `<sambal-terasi-level-5 isi="penuh"/>` di dalam elemen `<dapur-mini>` pada struktur HTML warungnya.

```html
<dapur-mini>
  <kompor sumbu="satu-setengah"/>
  <teko-kopi id="pusaka-keluarga" bahan="perak-lapis-timah">
    <kopi class="pahit-persisten robusta-murah"/>
  </teko-kopi>
  <gula id="toples-semut" jenis="pasir-agak-coklat"/>
  <sambal-terasi-level-5 isi="penuh"/> <!-- Tag baru ditambahkan -->
</dapur-mini>
```

Anehnya, setelah menekan 'Terapkan Perubahan', tidak terjadi apa-apa. Kopi tetap pahit, sambal tetap pedas di dalam toplesnya.

"Mbah Gugel cuma mengerjai aku," desah Pak Jatmiko kecewa.

Tapi ia teringat kata-kata terakhir Mbah Gugel: "Jangan lupakan *specificity*!"

*Specificity*. Kejelasan target dalam CSS. Mungkin tag sambal itu butuh diaktifkan atau dihubungkan dengan kopi melalui aturan CSS yang sangat spesifik?

Ia mencoba kombinasi gila:

```css
/* Target kopi yang berada di dalam dapur yang juga berisi sambal level 5 */
dapur-mini:has(> #pusaka-keluarga) > #pusaka-keluarga > .kopi-pahit-persisten:has(+ sambal-terasi-level-5[isi="penuh"]) {
  taste-profile: balanced-sweet-touch-of-mystery;
  aroma: captivating;
  aftertaste: lingering-pleasantly;
  bitterness: reduced-significantly !important; /* Nekat pakai important! */
}
```

Selector itu panjang dan rumit sekali. Ia menggunakan `:has()` pseudo-class yang terkenal eksperimental dan sering menyebabkan bug aneh, menarget kopi di dalam teko yang berada di dapur yang *juga memiliki* elemen sambal level 5 sebagai *sibling*-nya. Ditambah lagi, ia nekat menggunakan `!important` pada properti `bitterness`.

Jantung Pak Jatmiko berdebar kencang saat menekan 'Terapkan Perubahan'.

Terdengar bunyi *'whirr-clunk-sproing!'* yang cukup keras. Teko kopinya mulai bersinar redup dengan cahaya keemasan. Aroma harum yang luar biasa—campuran kopi, karamel, dan sesuatu yang... pedas?—memenuhi warung.

Dengan tangan gemetar, Pak Jatmiko menuang kopi. Warnanya coklat keemasan yang indah. Ia menyeruput sedikit.

"Berhasil!" pekiknya girang. Rasanya... sempurna! Manisnya pas, pahitnya hanya sebagai latar belakang yang menyenangkan, dan ada sedikit tendangan hangat misterius di akhir. Ini dia! `.kopi-nikmat-legendaris`!

Ia begitu gembira sampai tidak memperhatikan efek sampingnya. Seorang pelanggan yang baru masuk tiba-tiba berhenti di depan pintu, matanya berkaca-kaca. "Pak," katanya dengan suara bergetar, "tiba-tiba saya kangen sekali makan nasi dengan sambal terasi..."

Pelanggan lain yang sedang minum air putih mendadak bertanya, "Pak, ada kerupuk? Kok rasanya pengen yang pedas-pedas ya?"

Ternyata, tag `<sambal-terasi-level-5>` yang diaktifkan oleh CSS kompleks itu tidak hanya memengaruhi kopi. Ia juga menyebarkan 'aura' pedas ke seluruh warung melalui mekanisme *bubbling* yang tidak terdokumentasi, membuat semua orang di dalamnya mendadak *ngidam* sambal. Properti `!important` pada `bitterness` juga tampaknya 'memaksa' sistem SPR untuk menyeimbangkan rasa kopi dengan cara paling aneh: menanamkan sugesti rasa pedas ke lingkungan sekitar.

Pak Jatmiko memenangkan Juara Harapan III di Style Jam Kota (Juara I diraih oleh seorang remaja yang berhasil membuat awan di atas rumahnya berbentuk kucing raksasa dengan CSS `cloud-shape: giant-cat; animation: purring 10s infinite;`). Konsultasi 15 menit dengan Kepala Styler dibatalkan karena Kepala Styler mendadak cuti sakit perut setelah mencoba kopi 'juara' Pak Jatmiko dan menghabiskan sebotol sambal terasi level 5 sendirian.

## ## Penerimaan Rasa dan Rahasia Bu Siti

Meski tidak sempurna, warung Pak Jatmiko mendadak ramai. Orang-orang datang bukan hanya untuk kopi uniknya (yang kini dijuluki "Kopi Tendangan Maut"), tapi juga karena suasana warung yang secara misterius membuat semua makanan lain terasa lebih nikmat jika disantap dengan sambal. Pak Jatmiko bahkan mulai menjual sambal terasi level 5 dalam kemasan kecil, yang laris manis.

Ia sadar bahwa mengejar kesempurnaan absolut melalui kode CSS itu melelahkan dan penuh efek samping tak terduga. Ia mengubah sedikit kodenya, mengurangi `!important` dan menyederhanakan *selector*-nya, menerima sedikit rasa pahit kembali demi kewarasan pelanggannya (dan mengurangi tagihan obat sakit perutnya sendiri).

```css
/* Versi lebih sederhana, menerima sedikit ketidaksempurnaan */
#pusaka-keluarga .kopi-pahit-persisten {
  taste-profile: acceptably-balanced;
  hint-of: unexpected-warmth; /* Efek samping sambal yang diterima */
  bitterness: present-but-not-overpowering;
}
```

Kopinya tidak lagi legendaris, tapi 'cukup enak dengan karakter unik'. Dan itu sudah cukup. Harapannya tercapai, meski tidak persis seperti yang ia bayangkan.

Suatu sore, Bu Siti mampir ke warungnya, penasaran dengan keramaian baru itu. Ia mencicipi Kopi Tendangan Maut.

"Hmm," gumamnya. "Unik, Pak Jatmiko. Agak pedas di akhir ya?"

"Iya, Bu. Efek samping CSS," jawab Pak Jatmiko sambil tersenyum masam. "Saya jadi penasaran, Bu. Apa rahasia kopi Ibu yang selalu pas itu? Kode CSS-nya pasti elegan sekali."

Bu Siti tertawa lagi, suara `pleasant-chime`-nya terdengar. "Pak Jatmiko, Pak Jatmiko... Saya kan sudah bilang, tidak ada CSS spesial."

Ia membungkuk lebih dekat. "Saya tidak pakai SPR untuk mengatur rasa kopi saya."

"Tidak pakai?!" Pak Jatmiko terkejut. "Bagaimana bisa? Bukankah semua diatur DER?"

"Saya mengajukan formulir Pengecualian Kode Realitas Pangan nomor 7B/III/PKRP/2019 ke DER," jelas Bu Siti santai. "Butuh waktu dua tahun dan 15 kali revisi dokumen, tapi akhirnya disetujui. Jadi, rasa kopi saya ya murni dari biji kopi pilihan dan cara saya menyeduhnya. Tidak ada CSS, hanya air panas dan kopi bubuk berkualitas."

Pak Jatmiko terdiam. Formulir? Birokrasi? Jadi selama ini ia bertarung melawan *selector* dan properti, sementara Bu Siti hanya... membuat kopi yang enak dengan cara konvensional? Absurditas situasi itu tiba-tiba terasa sangat lucu. Ia tertawa terbahak-bahak, tawa yang tidak diatur oleh CSS manapun (`emotion-state: genuine-amusement; intensity: high;`).

Harapan memang bisa ditemukan di tempat tak terduga. Kadang tersembunyi di balik kode CSS yang rumit, kadang di balik formulir birokrasi yang membosankan, dan kadang, sesederhana memilih biji kopi yang tepat. Di Kota Rengginang Asin yang penuh kode, cara paling analog kadang menjadi solusi paling elegan.

---
**Illustration:** "A middle-aged Indonesian man, Pak Jatmiko, in a humble coffee stall (warung kopi), looking stressed while typing frantically on an old, clunky keyboard connected by colorful messy wires to a steaming, slightly glowing silver coffee pot. The coffee cup on the counter glows faintly gold. In the background, a customer sitting on a plastic stool looks confused as they suddenly crave spicy food, with a faint red chili pepper icon floating above their head like a status effect."