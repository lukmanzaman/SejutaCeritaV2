# Kode Penata Gaya Penentu Nasib Karyawan

## Hari Pertama yang Terlalu Biasa

Budi Santoso, seorang pemuda dengan antusiasme yang melampaui kapasitas otaknya untuk memproses kafein, melangkah masuk ke lobi PT Solusi Digital Imajinatif Abadi (SDIA). Tempat itu terlihat... normal. Terlalu normal, sebenarnya. Dindingnya putih bersih, lantainya mengkilap steril, dan ada tanaman plastik di sudut yang tampak lebih hidup daripada beberapa karyawan yang lalu-lalang dengan tatapan kosong. Ini sedikit mengecewakan bagi Budi, yang mengharapkan setidaknya ada hologram resepsionis atau mesin kopi yang bisa meramal cuaca.

"Selamat datang di SDIA, Budi!" sapa seorang wanita dengan senyum yang membentang sedikit terlalu lebar, seolah-olah ditarik oleh dua tali tak kasat mata. Namanya Ibu Rini, dari departemen Sumber Daya Manusia atau mungkin Sumber Daya Misterius, Budi tidak yakin. "Anda akan bergabung dengan tim Penata Gaya Digital kami sebagai Anak Magang Unggulan. Tugas pertama Anda: berkenalan dengan Pak Tarno."

Pak Tarno tidak ditemukan di mejanya, melainkan di bawahnya, sedang bergumam pada kabel jaringan seolah-olah sedang bernegosiasi gencatan senjata. "Oh, anak magang," katanya tanpa mendongak, suaranya teredam oleh karpet kantor. "Sudah siap merapikan kekacauan kosmik dengan sintaks yang elegan?"

Budi, yang mengira 'Penata Gaya Digital' berarti bermain-main dengan warna dan font di website, hanya mengangguk bingung. "Siap, Pak! Saya sudah menguasai CSS dasar, *flexbox*, *grid*..."

"Bagus, bagus," potong Pak Tarno, akhirnya muncul dari bawah meja dengan sehelai kabel LAN menempel di rambutnya seperti hiasan kepala suku modern. "Lupakan *grid* sementara. Proyek pertama kita butuh sentuhan *absolute positioning* yang presisi. Buka file `struktur_internal_kantor.css`. Tugasmu sederhana: pastikan elemen `#kopiPagiPakBos` selalu `position: absolute; top: 8px; right: 10px;` relatif terhadap `#mejaPakBos`. Jangan sampai meleset. Konsekuensinya... yah, kita tidak ingin membahas konsekuensinya."

Budi mengerutkan kening. `struktur_internal_kantor.css`? Kedengarannya aneh, tapi mungkin ini hanya nama proyek internal yang unik. Dia membuka laptopnya, menemukan file tersebut, dan mulai mengetik kode dengan semangat '45.

## Ketika Float Mengapungkan Logika

Beberapa jam kemudian, Budi mulai merasa ada yang tidak beres. Setiap kali dia menyimpan perubahan pada file CSS itu, sesuatu yang ganjil terjadi di kantor.

Saat dia menerapkan `float: left;` pada elemen `#dispenserAir`, tiba-tiba galon air di ujung koridor mulai melayang beberapa senti dari dudukannya, berputar pelan seolah sedang mempertimbangkan untuk pindah ke departemen Akunting.

Ketika dia mencoba `display: none;` pada `#laporanBirokrasiMingguan`, tumpukan dokumen setebal kamus di meja Ibu Rini lenyap begitu saja, digantikan oleh kepulan asap tipis beraroma lavender. Ibu Rini hanya tersenyum lebih lebar. "Efisiensi," gumamnya.

Yang paling mengganggu adalah ketika Budi iseng mengubah `z-index` pada elemen `#semangatKerjaKaryawan` menjadi `-1`. Seketika, seluruh kantor dilanda kelesuan massal. Orang-orang mulai berjalan lebih lambat, mengetik dengan satu jari, dan menatap layar komputer dengan ekspresi ikan koi yang baru saja menyadari hidupnya hanya berputar di kolam yang sama.

"Pak Tarno," kata Budi dengan suara bergetar, menunjuk ke arah seorang kolega yang tertidur pulas di atas keyboardnya, "Sepertinya CSS ini... agak aneh?"

Pak Tarno menyesap kopinya, yang secara misterius selalu berada tepat di posisi `top: 8px; right: 10px;` di mejanya, tak peduli seberapa sering mejanya bergeser karena gempa mikro kantor yang entah kenapa sering terjadi. "Aneh? Tidak, Budi. Ini hanya... *styling* tingkat lanjut. Kau tahu, *Cascading Style Sheets*. Efeknya memang *cascading*, menyebar ke mana-mana. Fokus saja pada tugasmu. Coba tambahkan `border-radius: 50%;` pada `#fotoKaryawanTeladanBulanIni`. Kita lihat apa yang terjadi."

Dengan ragu, Budi melakukannya. Seketika, foto karyawan teladan di dinding berubah bentuk menjadi lingkaran sempurna, dan karyawan yang ada di foto itu, Mas Bambang dari divisi Keuangan, tiba-tiba mulai berputar-putar di kursinya sambil bersenandung lagu anak-anak.

"Menarik," komentar Pak Tarno datar. "Tampaknya properti itu memengaruhi rotasi personal."

## Pengungkapan yang Tidak HTML Sama Sekali

Hari-hari berlalu dalam siklus absurditas yang sama. Budi belajar bahwa mengatur `margin` pada `#jadwalMeeting` bisa memindahkan waktu rapat secara harfiah, sementara mengubah `font-family` pada `#memoInternal` bisa mengubah tulisan tangan semua orang di kantor. Dia mulai curiga bahwa CSS yang dia kerjakan bukanlah untuk halaman web. Itu terlalu... berpengaruh.

Suatu sore, saat mencoba memperbaiki bug aneh di mana elemen `#printerKantor` selalu menolak mencetak dokumen dengan properti `color: blue;` (printer itu akan mengeluarkan suara desisan marah dan memuntahkan kertas kosong), Budi tanpa sengaja melihat layar monitor Pak Tarno yang tidak terkunci. Di sana terpampang sebuah diagram rumit berjudul "Arsitektur Realitas Lokal Kantor SDIA v.3.7 - Dirender via CSS".

Jantung Budi berdegup kencang. Dia memperbesar diagram itu. Ada kotak-kotak berlabel `#aliranUdaraAC`, `#motivasiKaryawan`, `#stabilitasStrukturBangunan`, bahkan `#kemungkinanHujanMeteorLokal`. Semuanya terhubung dengan garis-garis putus-putus ke satu file pusat: `struktur_internal_kantor.css`.

"Pak?" tanya Budi pelan, suaranya nyaris tak terdengar di tengah dengungan konstan dari server di sudut ruangan (server yang, Budi sadari sekarang, berlabel `#intiRealitasStabilizer`).

Pak Tarno menghela napas panjang, seolah beban seluruh alam semesta—atau setidaknya beban kantor—ada di pundaknya. "Yah, kurasa kucingnya sudah keluar dari karung. Atau dalam kasus kita, `div`nya sudah keluar dari *container*."

Dia memutar kursinya menghadap Budi. "Begini, Nak. SDIA bukan sekadar perusahaan IT. Kami... kami adalah eksperimen. Eksperimen ambisius untuk membuktikan hipotesis gila pendiri kami: bahwa aspek fundamental dari realitas mikro lokal dapat dikendalikan dan ditata menggunakan sintaks Cascading Style Sheets."

Budi menatapnya kosong. "Jadi... CSS ini... bukan untuk website?"

"Website?" Pak Tarno tertawa kering. "Anak muda, kami tidak punya waktu untuk hal sepele seperti website. Kami sedang sibuk memastikan gravitasi di toilet lantai tiga tidak tiba-tiba memutuskan untuk mengambil cuti (`#gravitasiToiletLantai3 { position: sticky; top: 0; }`) atau mencegah agar ide-ide buruk dari rapat Senin pagi tidak memanifestasikan diri secara fisik (`.ideBurukRapatSenin { display: none !important; }`)."

"T-tapi kenapa saya?" tanya Budi. "Kenapa anak magang?"

"Ah," kata Pak Tarno, senyum tipis tersungging di bibirnya. "Karena programmer senior seperti saya sudah terlalu 'terkontaminasi' oleh logika konvensional. Kami butuh pikiran segar, seseorang yang belum tahu apa yang 'tidak mungkin'. Seseorang yang akan dengan polosnya mengetik `body { background-color: skyblue; }` tanpa mempertanyakan mengapa langit di luar jendela tiba-tiba berubah warna jadi biru cerah meskipun sedang badai."

Budi menoleh ke jendela. Langit memang berwarna biru cerah yang tidak wajar. Dia ingat pernah iseng mengetik kode itu kemarin.

"Jadi," lanjut Pak Tarno, menepuk pundak Budi. "Selamat datang di tim, Nak. Bukan sebagai Penata Gaya Digital, tapi sebagai... yah, kita sebut saja Pengatur Struktur Realitas Junior. Gajinya lumayan, tunjangan kesehatan mencakup dislokasi temporal minor. Bagaimana?"

Budi menatap layar laptopnya, lalu ke sekeliling kantor yang kini tampak seperti halaman web yang di-render dengan buruk tapi berfungsi secara ajaib. Dia memikirkan galon air yang melayang, Mas Bambang yang berputar, dan langit biru palsu. Entah kenapa, semua itu terasa lebih masuk akal daripada harus berurusan dengan *Internet Explorer* lagi.

"Oke, Pak," kata Budi akhirnya. "Tapi boleh saya minta akses *root* ke `#mesinKopi`? Saya ingin menambahkan properti `animation: infinite-coffee 1s linear infinite;`."

Pak Tarno tersenyum. "Anak ini punya potensi."

---
**Illustration:** "A frantic intern sitting at a computer desk inside a chaotic office. Around him, absurd things happen due to CSS code visible on his screen: a water cooler floats mid-air (`float: left;`), a pile of documents vanishes in a puff of lavender smoke (`display: none;`), a colleague spins uncontrollably in his chair (`border-radius: 50%;`), and outside the window, the sky is an unnatural bright blue despite visible storm clouds (`background-color: skyblue;`). The intern looks overwhelmed but determined, while his weary mentor watches with a knowing, slightly amused expression, holding a perfectly positioned coffee mug (`position: absolute;`). The overall style should be whimsical and surreal, capturing the Douglas Adams vibe."