# Kekacauan Penataan Gaya Ruang Santai

## Epidemi Biskuit Melayang dan Kopi Pahit Tak Terduga

Di lantai tujuh Gedung Menara Abadi Jaya Sentosa Megah Persada (atau GM AJ SMP, karena efisiensi adalah napas perusahaan, terutama dalam hal akronim yang membingungkan), terdapat sebuah ruang istirahat. Ruangan ini, secara teori, dirancang untuk relaksasi, tempat para karyawan bisa sejenak melupakan tumpukan laporan performa kuartalan atau email dari divisi legal yang selalu diawali dengan "Dengan berat hati kami informasikan...". Namun, dalam praktiknya, ruang istirahat ini lebih mirip laboratorium eksperimen fisika kuantum yang dikelola oleh komite sosial yang kurang dana dan terlalu antusias.

Masalahnya dimulai secara halus. Awalnya hanya dispenser air yang kadang mengeluarkan air soda rasa jeruk nipis padahal isinya air mineral biasa. Lalu mesin kopi, yang dibeli dengan anggaran tahun lalu setelah perdebatan sengit selama tiga bulan mengenai merek dan jumlah tombol yang ideal, mulai memproduksi minuman yang rasanya seperti campuran arang dan keputusasaan, tapi hanya setiap hari Selasa antara pukul 10:03 dan 10:07 pagi.

Bambang, seorang programmer junior yang baru tiga minggu bekerja dan masih berusaha membedakan mana pintu toilet pria dan mana lemari penyimpanan server cadangan (keduanya dicat dengan warna abu-abu korporat yang identik), adalah orang pertama yang menyadari ada pola yang lebih aneh. Saat itu ia sedang berusaha menikmati biskuit kelapa kiriman ibunya ketika toples biskuit itu tiba-tiba melayang sekitar lima sentimeter dari meja dan bergeser perlahan ke kiri, seolah didorong oleh hantu minimalis yang hanya tertarik pada kudapan.

"Permisi," gumam Bambang pada Rina, analis data senior yang duduk di seberangnya, tampak asyik menusuk-nusuk layar tabletnya seolah sedang mencoba mengeluarkan serangga digital. "Toples biskuit saya... agak... mengambang?"

Rina mendongak, alisnya terangkat sedikit, ekspresi yang menandakan antara "Apakah kamu baru saja bicara padaku?" dan "Apakah kamu baru saja menumpahkan kopi ke keyboardku lagi?". "Oh, itu? Itu properti `float: left;`. Abaikan saja. Biasanya kembali normal setelah *cache* dibersihkan."

Bambang mengerjap. "`float: left;`? Seperti di... CSS?"

"Tentu saja," jawab Rina, kembali fokus pada tabletnya. "Gedung ini kan 'pintar'. Semua terintegrasi. Termasuk ruang istirahat. Ada yang iseng menautkan *style sheet* internal ke sistem kontrol lingkungan ruangan ini beberapa tahun lalu. Manajemen bilang itu 'inovasi disruptif'. Kami menyebutnya 'Selasa pagi yang menyebalkan'."

## Misteri Properti CSS dan Dampaknya pada Realitas Fisik

Bambang merasa otaknya mencoba melakukan *reboot* tanpa izin. Sebuah *Cascading Style Sheet*, serangkaian instruksi yang biasanya digunakan untuk membuat teks di website menjadi biru atau tombol menjadi bulat, kini mengatur perilaku fisik objek di ruang istirahat? Itu terdengar... absurd. Lebih absurd dari rapat mingguan tim yang selalu membahas "sinergi strategis" tapi berakhir dengan debat siapa yang menghabiskan susu kedelai terakhir di kulkas.

Penasaran, Bambang membuka laptopnya dan, setelah melalui serangkaian otentikasi dua faktor yang melibatkan sidik jari, pemindaian retina, dan sampel air liur (kebijakan keamanan baru setelah insiden peretasan database resep kantin tahun lalu), ia berhasil menemukan file `ruang_istirahat_styles.css`. Isinya adalah mimpi buruk.

Kode itu berantakan. Ada deklarasi yang saling tumpang tindih, penggunaan `!important` yang serampangan, dan nama-nama kelas yang tampaknya dipilih oleh seseorang yang sedang demam tinggi: `.kursi-hijau-agak-miring`, `.dispenser-kadang-soda`, `.meja-kopi-jangan-sentuh-setelah-jam-3`.

Dia menemukan baris ini:
```css
.toples-biskuit-bambang {
  position: relative;
  float: left;
  margin-bottom: -5cm; /* Kenapa ada unit sentimeter di CSS?! */
  transition: all 0.5s ease-in-out;
}
```
Dan tepat di bawahnya:
```css
/* TODO: Perbaiki ini nanti, mungkin setelah makan siang - Dedi, 2019 */
.mesin-kopi-utama:tuesday(10:03-10:07) { /* Pseudoclass macam apa ini?! */
  filter: grayscale(100%) bitterness(200%);
  font-weight: bold; /* Membuat kopi lebih 'bold'? Serius? */
}
```
Ada juga ini:
```css
#lampu-tengah {
  animation: flicker-bug 1s infinite alternate;
  opacity: 0.8;
}

@keyframes flicker-bug {
  from { box-shadow: 0 0 5px #FFFF00; }
  to { box-shadow: none; } /* Ini yang bikin kedip-kedip! */
}
```

Semakin dalam Bambang menggali, semakin jelas bahwa setiap anomali di ruang istirahat – kursi yang tiba-tiba terasa lebih empuk (`padding: 20px;`), suhu ruangan yang mendadak turun saat seseorang membuka *tab* berita gosip di browsernya (`body.sedang-baca-gosip { temperature: 18deg; }`), bahkan tanaman hias di sudut yang daunnya berubah warna sesuai dengan *trending topic* di Twitter (`.tanaman-pojok[data-trend="politik"] { color: red; }`) – semuanya disebabkan oleh properti CSS yang ditulis dengan sembrono.

## Upaya Penyelamatan Melalui Refactoring Kode

"Ini gila," bisik Bambang. "Kita harus memperbaikinya."

Rina, yang entah bagaimana mendengar bisikan itu dari seberang ruangan di tengah suara dengungan AC yang anehnya mengikuti irama lagu pop terbaru, mendengus. "Sudah dicoba. Terakhir kali ada yang mencoba 'merapikan' kode itu, seluruh sofa di lobi berubah menjadi jeli selama seminggu. Pak Herman dari HRD masih trauma."

Tapi Bambang adalah programmer muda yang penuh idealisme (dan belum cukup lama bekerja untuk menjadi sinis total). Dia melihat ini sebagai tantangan, sebuah *bug* raksasa yang menunggu untuk dihancurkan. Dia mulai bekerja, membuat *branch* baru di Git (tentu saja, sistem kontrol versi juga terhubung), dan dengan hati-hati mulai melakukan *refactoring*.

Dia mengganti `float: left;` pada toples biskuit dengan `display: block;` dan `margin: auto;`. Dia menghapus *pseudo-class* `:tuesday()` yang absurd dan properti `bitterness` yang jelas-jelas tidak standar. Dia menormalkan `margin-bottom` yang menggunakan sentimeter. Dia menonaktifkan animasi `@keyframes flicker-bug`.

Setiap kali dia menyimpan perubahan dan melakukan *commit*, terjadi sesuatu di ruang istirahat. Toples biskuit mendarat dengan bunyi 'tuk' yang memuaskan di tengah meja. Lampu berhenti berkedip. Mesin kopi mengeluarkan secangkir kopi yang... normal. Terlalu normal, mungkin. Sedikit membosankan.

Tepat ketika Bambang hendak menekan tombol 'Merge to Master', Pak Budiman, manajer divisi yang terkenal karena optimismenya yang tak tergoyahkan (dan dasinya yang selalu sedikit miring), masuk ke ruangan.

"Ah, Bambang! Kerja bagus!" serunya, menunjuk ke arah mesin kopi. "Lihat? Saya bilang juga apa, mesin kopi itu hanya perlu sedikit 'pemikiran positif'! Tidak ada yang salah dengan sistem kita. Semuanya berjalan sesuai koridor sinergi perusahaan!"

Bambang menelan ludah. "Sebenarnya, Pak..."

"Tidak perlu dijelaskan!" potong Pak Budiman, menepuk bahu Bambang cukup keras hingga laptopnya hampir terlepas. "Yang penting hasilnya! Sekarang, kalau permisi, saya mau ambil kopi dulu. Rapat evaluasi lima tahunan sebentar lagi dimulai."

Pak Budiman menekan tombol 'Espresso Dobel'. Mesin itu berdengung normal. Cangkir terisi dengan cairan hitam pekat yang beraroma... kopi. Bukan arang, bukan keputusasaan. Hanya kopi.

Namun, saat Pak Budiman mengangkat cangkir itu, sesuatu yang aneh terjadi. Karena Bambang baru saja menghapus properti `font-weight: bold;` yang secara tidak sengaja (atau sengaja?) juga mengatur 'kekuatan' atau 'kepadatan' kopi, minuman itu kini memiliki konsistensi yang mendekati air berwarna. Cangkir itu, yang dirancang untuk menahan berat espresso kental, terasa ringan secara tidak wajar di tangan Pak Budiman.

Tanpa sadar, Pak Budiman mengangkat cangkir itu terlalu cepat. Kopi encer itu menyiprat, tidak hanya ke kemeja putihnya yang bersih, tetapi juga langsung ke wajahnya.

Keheningan menyelimuti ruangan, hanya dipecahkan oleh suara tetesan kopi dari hidung Pak Budiman.

Bambang perlahan menutup laptopnya. Mungkin Rina benar. Mungkin beberapa *bug* lebih baik dibiarkan saja. Setidaknya, biskuit yang melayang tidak pernah menyiram wajah manajer dengan kopi encer. Dia membuat catatan mental: segera revert *commit* terakhir. Dan mungkin, tambahkan sedikit `z-index` pada dasi Pak Budiman agar tidak miring lagi. Siapa tahu berhasil.

---
**Illustration:** "An office break room in chaos: a biscuit jar floats awkwardly to the left, the coffee machine brews a dark, menacing liquid labeled with CSS code `filter: bitterness(200%);`, a ceiling lamp flickers erratically casting strange shadows like a CSS `@keyframes` animation gone wrong, and a confused junior programmer stares at a laptop displaying messy CSS code with comments like `/* TODO: Fix this later - Dedi, 2019 */`, while a cynical senior analyst ignores everything, intensely focused on her tablet."