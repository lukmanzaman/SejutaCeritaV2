# Margin Kanan Kiamat

## Ketika Titik Koma Lebih Penting dari Denyut Nadi

Budi Santoso adalah seorang seniman. Bukan jenis seniman yang bermain dengan cat minyak atau pahatan tanah liat, melainkan seniman yang kuasnya adalah tag `<div>` dan paletnya adalah properti CSS. Baginya, perbedaan antara `margin: 15px;` dan `margin: 16px;` adalah jurang pemisah antara peradaban dan kekacauan barbar. Saat ini, peradaban sedang dipertaruhkan di layar monitor 27 incinya, tepatnya pada sebuah *pop-up modal* yang tombol "Konfirmasi"-nya melenceng 2 piksel ke kiri pada resolusi tablet *landscape*. Ini adalah tragedi kemanusiaan skala kecil yang hanya bisa dipahami oleh sesama penganut aliran *Pixel Perfection*.

Di luar jendela kantor lantai 12 gedung "TeknoHarapan Tower 3" (nama yang terdengar optimis secara ironis, mengingat kondisi saat ini), pemandangan Jakarta berubah menjadi sesuatu yang menyerupai lukisan abstrak karya seniman yang sedang sangat, sangat marah. Sirene meraung-raung seperti paduan suara malaikat pencabut nyawa yang kehilangan kunci nada, asap membubung dari beberapa titik seperti cerobong pabrik kesedihan, dan sesekali terdengar teriakan yang kualitas vokalnya jauh di bawah standar Indonesian Idol.

Budi mengabaikan semua itu. Fokusnya terpaku pada baris kode: `button.confirm { padding-left: 22px !important; }`. Penggunaan `!important` adalah sebuah dosa kardinal dalam kitab suci CSS yang ditulisnya sendiri di dalam hati, tapi klien bersikeras. Klien selalu benar, bahkan ketika mereka salah secara fundamental dalam hal *styling*.

"Bud! BUDI!" Suara Rina, *backend developer* yang biasanya tenang seperti danau di pagi hari, kini terdengar seperti knalpot bocor yang dipaksa ikut lomba lari. Ia menggedor kubikel Budi dengan kepanikan yang membuat partisi triplek itu bergetar hebat.

"Sebentar, Rin. Ini `padding`-nya nggak mau nurut di Firefox versi 87," gumam Budi, matanya masih terpaku pada *inspector tool* peramban. "Mungkin masalah *specificity* atau jangan-jangan *box-sizing*-nya?"

Rina menerobos masuk, wajahnya pucat pasi seperti halaman HTML yang gagal memuat CSS-nya. "Bukan `padding`, Budi! Itu... di luar! Mereka... mereka kayak di film-film itu!"

Budi akhirnya mengangkat kepala, sedikit kesal karena alur kerjanya terganggu. "Film apa? Film tentang *framework* JavaScript baru yang *overhyped* itu? Aku sudah bilang, kita tetap pakai Vue.js saja, lebih stabil."

"Bukan, Bodoh! Film ZOMBIE!" Rina menunjuk ke jendela dengan tangan gemetar. "Lihat!"

Budi mengikuti arah telunjuk Rina. Di jalanan di bawah, memang terlihat... kerumunan. Orang-orang berjalan dengan gaya yang aneh, seperti baru pertama kali mencoba sepatu hak tinggi di atas lantai licin. Beberapa tampak sedang... mengunyah sesuatu dengan antusiasme yang mengkhawatirkan. "Oh," kata Budi datar. "Macet parah, ya? Biasa jam segini memang. Mungkin ada demo lagi."

"Itu bukan demo, Budi! Mereka makan orang!"

"Makan orang?" Budi mengerutkan kening. "Itu jelas tidak higienis. Dan pasti mengganggu arus lalu lintas. Harusnya ada sistem pengaturan *flow* yang lebih baik." Ia kembali menatap monitornya. "Nah, ini dia! Sepertinya ada *conflict* dengan *global style*..."

## Menyelaraskan Tampilan di Tengah Kekacauan

Rina menarik paksa kursi Budi agar menghadapnya. "Dengar! Kita harus pasang sistem peringatan darurat di intranet perusahaan! Pak Hendra (CEO yang sekarang mungkin sedang menjadi menu pembuka di lobi) sempat bikin *prototype*-nya sebelum... yah, sebelum dia lari sambil teriak soal 'investasi berisiko tinggi'."

Rina membuka laptopnya dan menunjukkan sebuah halaman web yang... mengerikan. Bukan karena kontennya (meskipun pesan "BAHAYA! JANGAN KELUAR! MEREKA LAPAR!" cukup jelas), tapi karena desainnya. Teks merah menyala di atas latar belakang kuning stabilo, *font* Comic Sans bertebaran seperti confetti di pemakaman, dan gambar tengkorak berkualitas rendah yang sepertinya diambil dari stok foto tahun 90-an.

Budi membelalak. "Ya Tuhan! Siapa yang mendesain ini? Kontras warnanya menyakiti mata! *Alignment*-nya berantakan! Dan... apakah itu... tag `<marquee>`?"

Memang benar, tulisan "SELAMATKAN DIRI ANDA SEKARANG!!!" bergerak dari kanan ke kiri di bagian atas layar, sebuah artefak digital dari zaman kegelapan internet.

"Ini darurat, Budi! Bukan waktunya mikirin estetika!" seru Rina frustrasi.

"Justru karena darurat, informasinya harus jelas dan mudah dibaca!" balas Budi tak kalah sengit. "Bagaimana orang bisa panik dengan benar kalau antarmukanya seburuk ini? Ini melanggar prinsip *usability* paling dasar! Beri aku lima belas menit."

Sebelum Rina sempat protes, Budi sudah menyambar laptop Rina dan mulai mengetik dengan kecepatan seorang pianis konser yang dikejar lebah. Baris-baris CSS mengalir dari jemarinya. `body { background-color: #f8f9fa; color: #212529; font-family: 'Roboto', sans-serif; }`, `.alert-danger { background-color: #dc3545; color: white; padding: 1rem; border-radius: .25rem; text-align: center; }`. Ia bahkan sempat menambahkan sedikit *subtle shadow* pada kotak peringatan.

"Apa yang kau lakukan?" tanya Rina, bingung antara ingin marah dan terkesan.

"Membuatnya terlihat profesional," jawab Budi. "Kesan pertama itu penting, bahkan saat kiamat."

Tiba-tiba, terdengar suara benturan keras di pintu utama kantor, diikuti geraman rendah yang jelas bukan berasal dari *server* yang kepanasan.

## Properti CSS yang Tak Terduga dan Gunanya

"Mereka dobrak pintu!" pekik Rina.

Budi masih sibuk. "Sial! Kenapa *border-radius* ini nggak konsisten di Edge versi lama? Harusnya Pak Hendra *update browser* kantor."

Benturan semakin keras. Kaca di pintu mulai retak.

"Budi, kumohon!"

"Oke, oke! Tapi aku tetap tidak suka ini," gerutu Budi. Dalam kepanikannya (atau mungkin karena iseng?), dia menambahkan sebuah properti aneh pada elemen utama peringatan. Sesuatu yang dia ingat pernah lihat di artikel tentang "CSS Tricks Terlarang":

```css
@keyframes spinAndFlash {
  0% { transform: rotate(0deg); background-color: #dc3545; }
  25% { background-color: #ffc107; }
  50% { transform: rotate(180deg); background-color: #28a745; }
  75% { background-color: #17a2b8; }
  100% { transform: rotate(360deg); background-color: #dc3545; }
}

.alert-danger {
  /* ... styles sebelumnya ... */
  animation: spinAndFlash 1s linear infinite;
  font-size: 2.5rem; /* Biar lebih dramatis */
  font-weight: bold;
  text-shadow: 2px 2px 4px #000000; /* Sedikit sentuhan akhir */
}
```

Hasilnya adalah kotak peringatan yang berputar liar sambil berubah warna seperti lampu disko murahan. Pesan "BAHAYA!" kini berkedip dan berputar dengan kecepatan yang bisa memicu migrain.

"Apa-apaan ini?" tanya Rina, matanya menyipit menahan pusing.

"Entahlah," kata Budi. "Terlihat... dinamis?"

Pintu akhirnya jebol. Sesosok makhluk dengan pakaian kantor compang-camping dan tatapan kosong menyerbu masuk, mulutnya menganga, siap menyantap *programmer* sebagai hidangan penutup. Makhluk itu – sebut saja Zombie Akuntan – melangkah maju, matanya tertuju pada Rina.

Namun, saat pandangannya tak sengaja menyapu layar laptop yang menampilkan peringatan berputar warna-warni itu, Zombie Akuntan berhenti. Kepalanya miring. Ekspresi laparnya berubah menjadi... kebingungan? Ia tampak terpaku pada animasi norak tersebut, seolah sedang mencoba memahami logika *rendering engine* di balik kekacauan visual itu. Geramannya melunak menjadi dengungan pelan.

Zombie kedua, yang dulunya mungkin *marketing manager*, masuk dan mengalami nasib serupa. Ia berdiri di samping Zombie Akuntan, keduanya kini menatap layar laptop dengan intensitas seorang *debugger* yang menemukan *bug* aneh di malam Jumat.

"Mereka... berhenti?" bisik Rina tak percaya.

Budi mengamati fenomena itu dengan minat akademis. "Menarik. Sepertinya kombinasi rotasi `transform` dan perubahan `background-color` yang cepat dalam *infinite loop* menyebabkan semacam *cognitive overload* pada... *user* tipe ini. Mungkin ada hubungannya dengan *refresh rate* visual mereka?"

Ia mulai mencatat di buku kecilnya. "Hipotesis: Animasi CSS kompleks dapat berfungsi sebagai *non-lethal deterrent* untuk entitas biologis yang terdegradasi secara neurologis. Perlu A/B testing lebih lanjut dengan *timing function* yang berbeda. Mungkin `ease-in-out` lebih efektif?"

Rina hanya bisa menatap Budi, lalu ke para zombie yang terhipnotis, lalu kembali ke Budi. Dunia berakhir, dan rekan kerjanya sedang merencanakan *framework* CSS anti-zombie. Entah ini jenius atau gila. Mungkin keduanya. Yang jelas, untuk saat ini, *bad design* secara tidak sengaja telah menyelamatkan mereka. Setidaknya sampai baterai laptopnya habis.

---
**Illustration:** "A slightly panicked programmer (Budi) typing frantically on a laptop displaying wildly spinning, color-changing CSS code and alert messages. Outside the office window, several confused-looking zombies in tattered office clothes are staring blankly at the laptop screen, mesmerized by the chaotic animation, ignoring the terrified colleague (Rina) hiding behind Budi."