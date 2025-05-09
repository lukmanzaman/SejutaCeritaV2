# Hari Ketika Langit Lupa Tag Penutupnya

Di Kota Tirai Kusam, matahari telah menjadi mitos urban. Awan kelabu pekat menggantung rendah, bukan sekadar mendung biasa, melainkan gumpalan atmosferik dengan properti `opacity: 0.8; filter: grayscale(100%); pointer-events: none;` yang membuat segalanya terasa seperti di dalam film noir yang lupa membayar tagihan listrik. Warga kota sudah terbiasa, namun Pak Tikno, seorang pensiunan pemrogram Cobol yang kini mendedikasikan hidupnya pada seni merapikan kabel charger, merasa ada yang fundamental salah dengan *styling* langit.

## Bab 1: Inspeksi Elemen Langit

Pak Tikno menyeruput teh jahenya yang sudah dingin ketiga pagi itu. Matanya menyipit, menatap langit dari jendela apartemennya di lantai 17½ Gedung Roti Tawar. Langit itu… tidak benar. Bukan mendung musiman. Ini lebih seperti… *render error*.

"Lihat, Jumi," katanya pada kaktus hiasnya yang bernama Jumi (singkatan dari 'Juni tapi Agak Berduri'). "Awan itu jelas-jelas punya `margin-bottom: -50px;` yang berlebihan. Menempel terlalu rendah. Dan perhatikan gradasi warnanya. Itu bukan `linear-gradient(#cfcfcf, #888888);`. Itu lebih mirip `#777` solid yang diaplikasikan dengan `!important` serampangan."

Jumi, tentu saja, tidak menjawab. Ia sibuk berfotosintesis dengan khidmat, mengabaikan krisis estetika atmosferik yang melanda kota.

Pak Tikno menghela napas. Obsesinya pada keteraturan dan *markup* yang semantik membuatnya resah. Dulu, saat masih aktif di Perusahaan Sandal Jepit Digital Interglobal, ia dikenal sebagai 'Pak Rapi' karena kemampuannya men-debug ribuan baris kode Cobol hanya dengan menatap layar sambil mengunyah keripik singkong. Kini, keahlian itu ia terapkan pada dunia nyata, yang seringkali, secara mengecewakan, tidak dilengkapi *developer tools*.

Ia meraih teropong bintang lawasnya, warisan dari kakek buyutnya yang seorang pengamat burung dara profesional. Tapi alih-alih mengarahkannya ke bintang (yang toh tak terlihat), ia mengarahkannya ke awan paling mencurigakan di atas Gedung Arsip Resep Nenek.

"Aha!" gumamnya. Dengan bantuan lensa pembesar tambahan yang ia selotipkan sekenanya, ia bisa melihat sesuatu yang aneh. Seperti ada… teks transparan yang samar-samar melayang di antara gumpalan kelabu itu.

```css
/* TODO: Refactor nanti, ini cuma buat sementara biar gelap - Budi */
.sky-region-7B {
  background-color: #6a6a6a; /* Warna kurang dramatis? */
  cloud-density: 95%;
  precipitation-potential: HIGH; /* AKTIFKAN HUJAN? JANGAN DULU */
  mood-selector: perpetual-gloom;
  z-index: 9999 !important; /* Biar nutupin matahari sialan itu */
}
```

Pak Tikno hampir tersedak teh jahenya. Itu… itu *CSS comments*? Di langit? Dan siapa Budi ini? Apakah ini semacam proyek iseng dewa junior yang baru belajar *frontend*?

"Jumi," katanya lagi, kali ini dengan nada gentar. "Sepertinya kita punya masalah *styling* global."

## Bab 2: Pertemuan dengan Ahli Metafisika Awan

Frustrasi karena Jumi tidak memberikan solusi *scalable*, Pak Tikno memutuskan mencari ahli. Bukan ahli meteorologi – mereka terlalu sibuk menjelaskan tentang tekanan rendah dan front dingin, hal-hal yang jelas-jelas *legacy code*. Pak Tikno butuh seseorang yang mengerti *the underlying architecture*.

Ia teringat pada Bu Retno, tetangga lantai bawahnya yang dikenal sebagai "Peramal Awan Digital". Bu Retno adalah seorang wanita paruh baya eksentrik yang menghabiskan hari-harinya di balkon, berbicara pada awan menggunakan bahasa isyarat yang rumit dan sesekali meneriakkan perintah seperti "Tambah `padding`-nya sedikit di sebelah barat!" atau "Itu `border-radius`-nya kurang konsisten!". Kebanyakan orang menganggapnya tidak waras, tapi Pak Tikno mulai curiga Bu Retno mungkin satu-satunya orang waras di kota ini.

Ia menemukan Bu Retno sedang duduk bersila di balkonnya, mengenakan kacamata las yang dimodifikasi dengan prisma pelangi. Di tangannya ada sebuah remot TV universal yang tombol-tombolnya sudah dilabeli ulang dengan istilah seperti `font-family: 'Nimbus Sans'`, `text-shadow: 2px 2px #333`, dan `display: flex`.

"Bu Retno," sapa Pak Tikno hati-hati. "Maaf mengganggu ritual… uh… pengamatan Ibu."

Bu Retno menurunkan kacamatanya, menatap Pak Tikno dengan mata yang seolah bisa melihat *source code* jiwa seseorang. "Pak Tikno. Akhirnya Anda menyadarinya juga. `Syntax error` di lapisan stratosfer, bukan?"

Pak Tikno terkejut. "Ibu tahu?"

"Tentu saja," kata Bu Retno sambil menunjuk remotnya. "Saya sudah mencoba me-*override* *style*-nya selama berbulan-bulan. Tapi sepertinya ada `!important` yang sangat keras kepala di *stylesheet* utama. Ditambah lagi, koneksi *wireless* saya ke *CloudFlare* (plesetan dari Cloudflare, sengaja dimiripkan untuk parodi) versi langit agak lambat akhir-akhir ini."

"Jadi, ini benar-benar… kode?" tanya Pak Tikno, masih tak percaya.

"Kode, Pak Tikno. Kode," Bu Retno mengangguk serius. "Alam semesta ini, pada dasarnya, adalah sebuah *Document Object Model* raksasa. Dan langit kita ini, sepertinya, sedang dikelola oleh seorang *developer* yang agak… ceroboh. Atau mungkin sedang *deadline*."

Pak Tikno teringat komentar kode yang dilihatnya. "Ada nama 'Budi' disebut di sana."

Mata Bu Retno membelalak. "Budi? Budi dari divisi *Celestial Frontend Development*? Ya ampun, anak itu lagi! Terakhir kali dia magang di bagian konstelasi, Rasi Bintang Biduk jadi mirip sendok penyok selama tiga minggu karena salah mengatur `grid-template-columns`."

"Jadi… apa yang bisa kita lakukan?" tanya Pak Tikno. "Saya tidak tahan lagi dengan `background-color: #6a6a6a` ini. Saya butuh setidaknya `background-image: url('sunshine.png');` sesekali."

Bu Retno tampak berpikir keras, jemarinya mengetuk-ngetuk tombol `box-shadow` di remotnya. "Kita perlu menemukan *source code* utamanya, Pak Tikno. File `global-sky.css` itu. Kemungkinan besar, itu tersimpan di suatu tempat yang logis tapi absurd."

"Di mana?"

"Menurut perhitungan algoritma awan saya dan data dari *cache* langit lokal," Bu Retno menatap awan dengan saksama, "kemungkinan besar… di server Perpustakaan Kota."

## Bab 3: Ekspedisi ke Perpustakaan Kota yang Terlupakan

Perpustakaan Kota Tirai Kusam bukanlah tempat yang populer. Sejak internet menjadi secepat kilat dan buku fisik dianggap sebagai *legacy media* yang tidak *responsive*, perpustakaan itu lebih sering dikunjungi oleh debu dan laba-laba daripada manusia. Namun, menurut Bu Retno, di sanalah *server* tua yang entah bagaimana masih terhubung ke *mainframe* pengatur cuaca kota berada.

Pak Tikno dan Bu Retno mempersiapkan ekspedisi mereka. Pak Tikno membawa tas ransel berisi laptop tua dengan *dial-up modem* cadangan, beberapa rol kabel LAN, obeng set presisi, dan sebungkus keripik singkong untuk keadaan darurat. Bu Retno membawa remot langitnya, kacamata las prismatik, sebuah kompas yang jarumnya selalu menunjuk ke arah sinyal Wi-Fi terkuat, dan sekantong permen rasa embun pagi.

Perpustakaan itu terletak di ujung kota, sebuah bangunan megah bergaya *brutalist* yang tampak seperti `<div>` raksasa tanpa *padding* yang cukup. Pintu masuknya tertutup rapat, dilapisi debu setebal kamus Oxford.

"Bagaimana kita masuk?" tanya Pak Tikno.

Bu Retno tersenyum misterius. Ia mendekati pintu dan mulai mengetukkan jari-jarinya pada panel kayu lapuk dengan ritme tertentu. Bunyinya seperti ketukan kode Morse, tapi lebih kompleks. Terdengar bunyi *klik* dari dalam, lalu *derit* panjang saat pintu terbuka perlahan.

"Konami code, versi akustik," jelas Bu Retno. "Selalu berhasil untuk pintu-pintu tua yang *deprecated*."

Bagian dalam perpustakaan itu gelap dan pengap, berbau kertas lapuk dan nostalgia yang basi. Rak-rak buku menjulang tinggi seperti *skyscraper* teks, lorong-lorongnya remang-remang seperti *pseudo-element* `::before` yang salah konfigurasi.

"Menurut kompas Wi-Fi saya," kata Bu Retno, mengangkat kompasnya yang berputar liar, "sinyal terkuat ada di… Ruang Arsip Mikrofilm."

Mereka berjalan melewati lorong-lorong senyap, langkah kaki mereka bergema seperti *event listener* yang tidak diinginkan. Di dinding, tergantung potret-potret pustakawan masa lalu yang tatapannya seolah berkata, "Anda yakin sudah membersihkan *cache* browser Anda?"

Ruang Arsip Mikrofilm terletak di basement, di balik pintu baja bertuliskan "AWAS! Informasi Berpotensi Kadaluwarsa". Di dalamnya, alih-alih rak mikrofilm, berdiri sebuah *server rack* tua yang berkedip-kedip lemah. Dengungannya rendah dan monoton, seperti mantra penenang bagi para *sysadmin*.

"Ini dia," bisik Bu Retno. "Jantung *rendering* langit kota kita."

Pak Tikno mendekat, mengeluarkan laptopnya. "Ada port Ethernet?"

"Tidak perlu," kata Bu Retno. Ia mengarahkan remotnya ke *server*. "Saya akan coba injeksi *style* via inframerah. Protokol lama, tapi kadang masih manjur untuk *hardware* keras kepala."

Ia mulai menekan tombol-tombol di remotnya dengan cepat. `display: block !important;`, `visibility: visible;`, `background: linear-gradient(to bottom, #87CEEB, #FFFFFF) !important;`.

Lampu-lampu di *server rack* mulai berkedip lebih cepat. Dengungannya berubah menjadi nada yang lebih tinggi dan cemas.

"Berhasil?" tanya Pak Tikno penuh harap.

"Sebentar," gumam Bu Retno, matanya terpejam, berkonsentrasi. "Ada semacam *firewall*… atau mungkin hanya *div* yang tidak tertutup dengan benar. Ah, ini dia!"

Tiba-tiba, layar monitor tua yang terhubung ke *server* menyala. Bukan menampilkan *command prompt* atau *login screen*, melainkan sebuah halaman web sederhana dengan latar belakang biru cerah dan tulisan berkedip warna-warni:

**"Selamat Datang di Halaman Pribadi Budi! (Under Construction Sejak 1999)"**

Di bawahnya, ada *guestbook*, *hit counter* yang macet di angka 17, dan… sebuah *iframe* kecil yang menampilkan cuplikan langit kelabu di atas Kota Tirai Kusam.

## Bab 4: Debugging Langit Melalui Halaman Web Pribadi

Pak Tikno dan Bu Retno menatap layar dengan mulut ternganga. Jadi, seluruh sistem pengendali cuaca kota, *styling* langit yang menentukan nasib cahaya matahari, terhubung ke… halaman web pribadi seorang pria bernama Budi yang tampaknya ditinggalkan sejak era Geocities?

"Ini… ini lebih buruk dari yang saya bayangkan," kata Pak Tikno. "Ini bukan hanya *bad code*, ini *spaghetti code* kosmik!"

Bu Retno mengklik kanan pada *iframe* langit kelabu itu. "Lihat sumber elemen."

Sebuah jendela *pop-up* muncul, menampilkan kode HTML dan CSS yang mengatur *iframe* tersebut. Di sana, di antara tag `<blink>` dan `<marquee>` yang sudah usang, terselip sebuah baris:

`<link rel="stylesheet" href="http://budis-cool-stuff.angelfire.com/styles/global-sky.css">`

"Angelfire?" seru Pak Tikno. "Server itu masih aktif?"

"Rupanya begitu," kata Bu Retno. "Dan file `global-sky.css` itu… sepertinya Budi tidak sengaja menautkannya ke sistem *rendering* langit kita saat sedang mencoba membuat *widget* cuaca untuk halaman webnya dua puluh tahun lalu. Dan karena tidak ada yang memperbarui sistemnya sejak itu…"

"...kita terjebak dengan *stylesheet* miliknya," Pak Tikno menyelesaikan kalimat itu dengan nada ngeri. "Termasuk komentar `/* TODO: Refactor nanti */` yang tidak pernah dikerjakannya."

"Kita harus mengedit file CSS itu," kata Bu Retno tegas. "Tapi bagaimana caranya? Kita tidak punya akses ke akun Angelfire Budi."

Pak Tikno berpikir sejenak, jemarinya mengetuk-ngetuk *touchpad* laptopnya. "Mungkin… mungkin kita tidak perlu mengedit *file* aslinya. Mungkin kita bisa me-*override*-nya dari sini."

Ia membuka *developer console* di browser tua yang terpasang di komputer *server*. "Jika halaman ini memuat *stylesheet* itu, kita bisa mencoba menginjeksikan *style* baru langsung ke DOM halaman ini. Karena *iframe* itu bagian dari halaman ini, *style* yang kita injeksikan mungkin bisa memengaruhi isinya."

Ini adalah teori yang agak gila, mengandalkan *quirks mode* browser kuno dan celah keamanan yang mungkin sudah ditambal di peradaban digital normal. Tapi di basement perpustakaan yang terlupakan ini, di depan *server* yang terhubung ke langit via halaman web pribadi, logika normal terasa seperti konsep yang jauh.

Pak Tikno mulai mengetik dengan cepat di *console*:

```javascript
let skyFrame = document.querySelector('iframe');
let styleOverride = document.createElement('style');
styleOverride.innerHTML = `
  body, .sky-region-7B { /* Target elemen di dalam iframe */
    background: linear-gradient(to bottom, #87CEEB 0%, #f0f8ff 100%) !important;
    filter: none !important;
    opacity: 1 !important;
    mood-selector: cheerful-and-bright !important;
    precipitation-potential: LOW !important; /* Matikan hujan sialan itu */
    /* Hapus bayangan aneh itu */
    box-shadow: none !important;
    /* Beri sedikit ruang bernapas */
    margin-bottom: 0 !important;
    /* Pesan untuk Budi */
    content: "Budi, tolong rapikan kodemu lain kali!"; 
    display: block;
    color: transparent; /* Sembunyikan pesannya */
  }
  /* Mari kita tambahkan matahari kecil sebagai bonus */
  body::after {
    content: '☀️';
    font-size: 50px;
    position: absolute;
    top: 20px;
    right: 30px;
    animation: gentle-pulse 5s infinite ease-in-out;
  }
  @keyframes gentle-pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.1); }
  }
`;
skyFrame.contentDocument.head.appendChild(styleOverride);
console.log('CSS override attempt sent. Semoga berhasil...');
```

Ia menekan Enter. *Server* berdengung lebih keras sejenak, lalu kembali ke dengungan normalnya. Layar *iframe* berkedip.

## Bab 5: `Render` Baru di Atas Kota Tirai Kusam

Pak Tikno dan Bu Retno menahan napas. Mereka saling pandang, lalu serempak menoleh ke arah tangga menuju lantai atas perpustakaan, seolah mengharapkan cahaya matahari menerobos masuk. Tidak ada yang terjadi.

"Gagal?" tanya Pak Tikno kecewa.

"Mungkin perlu waktu untuk *cache*-nya ter-*refresh*," kata Bu Retno, mencoba optimis. "Atau mungkin koneksi Angelfire memang separah itu."

Mereka memutuskan untuk kembali ke permukaan. Saat mereka membuka pintu utama perpustakaan yang berat, sesuatu yang aneh terjadi. Bukan cahaya matahari terang benderang yang menyambut mereka, tapi… dunia luar tampak sedikit… berbeda.

Langit tidak lagi kelabu pekat. Warnanya kini biru cerah—bahkan terlalu cerah, seperti warna `#87CEEB` yang dipilih Pak Tikno secara harfiah. Awan-awan putih bersih menggumpal rapi, tampak seperti memiliki `border-radius: 50%;` yang sempurna. Dan di sudut kanan atas langit, benar-benar ada… emoji matahari (☀️) kuning besar yang berdenyut lembut.

Warga Kota Tirai Kusam keluar dari rumah dan kantor mereka, menatap langit dengan campuran kebingungan dan kekaguman. Anak-anak menunjuk ke arah emoji matahari. Beberapa orang mencoba mengambil foto *selfie* dengan latar belakang langit baru yang sureal.

"Berhasil!" seru Pak Tikno, setengah tak percaya. "Kita berhasil me-*override* CSS langit!"

Bu Retno tersenyum lebar, kacamata lasnya berkilauan di bawah cahaya biru artifisial. "Saya tahu logika *frontend* pada akhirnya akan menang. Sekarang, kota kita punya langit yang *well-rendered*. Mungkin sedikit terlalu… literal, tapi jauh lebih baik daripada `mood-selector: perpetual-gloom;`."

Tiba-tiba, ponsel Pak Tikno berdering. Nomor tidak dikenal. Ia menjawabnya dengan ragu.

"Halo? Pak Tikno?" suara seorang pria muda terdengar dari seberang, sedikit panik. "Ini Budi. Saya tidak tahu bagaimana Anda melakukannya, tapi tolong kembalikan *stylesheet* lama saya! Halaman web pribadi saya jadi aneh sekali sekarang! Dan kenapa ada emoji matahari di *header* saya?"

Pak Tikno tersenyum tipis. Ia menatap Bu Retno, yang mengedipkan sebelah matanya.

"Budi," kata Pak Tikno dengan nada tenang. "Kita perlu bicara tentang praktik *coding* yang bertanggung jawab dan dampak global dari file CSS yang tidak terawat."

Hari itu, Kota Tirai Kusam berubah nama menjadi Kota Langit Biru Literal. Meskipun emoji matahari terkadang sedikit mengganggu saat mencoba tidur, warga kota setuju bahwa langit yang di-*debug* jauh lebih baik daripada langit yang rusak. Pak Tikno dan Bu Retno menjadi pahlawan lokal, sering diundang untuk memberikan seminar tentang "Metafisika CSS" dan "Menyelaraskan Chakra dengan Flexbox". Dan Budi? Setelah sesi *code review* yang panjang dan sedikit memalukan dengan Pak Tikno, ia akhirnya belajar pentingnya komentar kode yang jelas dan tidak pernah lagi menautkan proyek isengnya ke infrastruktur atmosferik. Langit tetap biru cerah, meskipun sesekali, saat Bu Retno iseng dengan remotnya, awan-awan bisa terlihat memiliki `box-shadow` berwarna pelangi atau bergerak dengan animasi `transition: all 0.5s ease-in-out;`.

---
**Illustration:** "A slightly confused middle-aged man (Pak Tikno) and an eccentric older woman wearing modified welding goggles (Bu Retno) looking up from a dusty library basement server room towards a comically bright blue sky (`#87CEEB`) visible through a high window, where a large, gently pulsing sun emoji (☀️) hangs in the upper right corner like a misplaced UI element."