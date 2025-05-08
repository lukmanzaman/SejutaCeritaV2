# Logika Cair Tak Terduga

## Kelahiran Sebuah Bahasa yang Basah

Di sudut sebuah gedung perkantoran yang tampak luar biasa generik, terjepit di antara Departemen Optimalisasi Kertas Toilet dan Divisi Pengembangan Rasa Permen Karet Yang Bertahan Lebih Lama Dari Semestinya, terdapat Laboratorium Hidrasi Canggih NutriTek Global Megacorp. Di sinilah Guntur Pangaribuan, seorang pria paruh baya dengan rambut yang mulai menipis di bagian depan tetapi mengembang secara misterius di bagian belakang, serta kacamata yang selalu bertengger di ujung hidungnya seolah sedang mempertimbangkan untuk terjun bebas, menghabiskan sebagian besar waktunya.

Guntur adalah seorang programmer. Bukan programmer biasa yang bergulat dengan JavaScript atau Python untuk membuat aplikasi kencan baru atau algoritma yang bisa memprediksi kapan Anda akan kehabisan sereal. Guntur adalah arsitek dari sesuatu yang jauh lebih… cair. Dia adalah pencipta tunggal H2O-Script, sebuah bahasa pemrograman yang, menurut brosur internal perusahaan yang ditulis dengan antusiasme berlebihan oleh departemen pemasaran (yang ruangannya bersebelahan dengan tempat uji coba saus barbekyu rasa wasabi), dirancang khusus untuk “berkomunikasi pada level sub-molekuler dengan Di-Hidrogen Monoksida”, atau yang oleh orang awam disebut: air putih.

Pagi itu, laboratorium terasa lebih lembap dari biasanya. Mungkin karena eksperimen semalam yang melibatkan usaha Guntur untuk mengajari segelas air melakukan looping sederhana. Hasilnya kurang memuaskan; airnya hanya terlihat sedikit lebih beriak dari biasanya, dan Guntur bersumpah mendengar suara desahan samar sebelum akhirnya kembali tenang.

Seruni Wulandari, mahasiswi magang yang baru seminggu bekerja di NutriTek dan masih membawa aura optimisme naif yang belum dihancurkan oleh rapat-rapat tanpa akhir dan memo-memo birokratis, masuk dengan membawa dua cangkir kertas berisi cairan bening. Satu untuknya, satu untuk Guntur.

“Selamat pagi, Pak Guntur!” sapanya riang. Matanya yang lebar memindai laboratorium yang dipenuhi tabung reaksi berisi air dengan berbagai tingkat kekeruhan, kabel-kabel yang menjuntai seperti tanaman rambat digital, dan sebuah dispenser air besar di sudut yang memiliki label tulisan tangan: “Sumber Air Kuantum – Jangan Diminum Jika Merasa Kurang Filosofis Hari Ini”.

Guntur mendongak dari layar monitornya yang menampilkan baris-baris kode yang tampak seperti puisi acak yang ditulis oleh robot penyair yang sedang mabuk. “Ah, Seruni. Pagi. Bawa air, bagus. Kita perlu bahan baku segar untuk sesi debugging pagi ini.”

Seruni meletakkan cangkir di sebelah tumpukan buku manual tebal berjudul “Struktur Ikat Hidrogen untuk Pemula” dan “Teori String dalam Konteks Kelembaban”. “Debugging air, Pak?” tanyanya, alisnya sedikit terangkat.

“Tentu saja!” sahut Guntur, menegakkan duduknya dengan semangat yang tampak sedikit dipaksakan. “H2O-Script versi 0.7-beta menunjukkan anomali tak terduga ketika kita mencoba menjalankan fungsi OPTIMALKAN_KEJERNIHAN(TARGET: 99.999%) pada sampel air dari dispenser ‘Sumber Air Kuantum’. Alih-alih menjadi lebih jernih, airnya malah… yah, sedikit cemberut.”

Seruni mengerjap. “Cemberut, Pak? Seperti… secara metaforis?”

“Tidak, tidak, secara literal!” Guntur menunjuk ke sebuah gelas kimia di meja lain. Air di dalamnya memang tampak sedikit… muram. Ada semacam getaran halus di permukaannya, dan jika dilihat dari sudut tertentu, tampak ada pola seperti bibir yang melengkung ke bawah. “Lihat? Jelas sekali ada bug dalam interpretasi perintah KEJERNIHAN. Mungkin ada konflik dengan variabel KELEMBABAN_AMBIEN atau mungkin… mungkin airnya memang sedang tidak mood.”

Seruni memutuskan untuk tidak mempertanyakan kemungkinan terakhir. “Jadi, H2O-Script ini… benar-benar bisa memengaruhi air, Pak?”

“Mempengaruhi?” Guntur tertawa kecil, suara serak seperti kerikil di dasar sungai kering. “Seruni, H2O-Script bukan sekadar ‘mempengaruhi’. Ini adalah dialog! Percakapan! Kita memberikan instruksi logis, dan air, dalam kebijaksanaannya yang cair, merespons. Tujuannya adalah mencapai tingkat hidrasi sempurna, rasa yang paling netral, dan mungkin, jika kita beruntung, membuat air bisa menyeduh kopinya sendiri di pagi hari. Itu target jangka panjang, tentu saja.”

Di mejanya, di antara tumpukan kertas dan komponen elektronik aneh, terdapat sebuah gelas minum biasa. Gelas itu tampak normal, kecuali satu detail kecil: sebuah retakan halus berbentuk seperti huruf ‘S’ yang malas di dekat bibir gelas. Guntur selalu menggunakan gelas ini untuk “mencicipi” hasil akhir dari setiap eksperimen H2O-Script-nya. Katanya, gelas itu punya “resonansi yang pas”. Seruni menganggapnya hanya kebiasaan eksentrik lainnya.

## Misteri Molekul yang Berputar dan Berdengung

Sesi debugging dimulai. Guntur mengetik dengan kecepatan jari yang mengagumkan, menghasilkan serangkaian perintah H2O-Script yang tampak semakin abstrak:
    
    
          DEFINE AIR_CONTOH_01 = AMBIL_SAMPEL(SUMBER: 'Kuantum', VOLUME: 250ml);
    
    PROCEDURE HALUSKAN_PERMUKAAN(AIR_TARGET) {
      ITERASI_MOLEKUL (m IN AIR_TARGET) {
        SET_SUDUT_IKAT(m, 104.45 DEG);
        GETARAN_HARMONIK(m, FREKUENSI: 'Rendah', AMPLITUDO: 'Sangat Lembut');
      }
      LOG_STATUS("Permukaan seharusnya sudah seperti cermin zen.");
    }
    
    // Eksperimen baru: Coba buat sedikit berputar untuk 'menyegarkan'
    PROCEDURE PUTARAN_LEMBUT(AIR_TARGET, ARAH: 'Searah Jarum Jam') {
      FOR i = 1 TO 100 {
        APLIKASIKAN_TORSI_SUBTLE(AIR_TARGET, KEKUATAN: 0.001 * i, ARAH: ARAH);
        TUNGGU(50ms);
      }
      LOG_STATUS("Air seharusnya berputar dengan anggun sekarang.");
      // Semoga tidak pusing.
    }
    
    // Jalankan prosedur pada sampel
    PANGGIL HALUSKAN_PERMUKAAN(AIR_CONTOH_01);
    PANGGIL PUTARAN_LEMBUT(AIR_CONTOH_01, ARAH: 'Berlawanan Jarum Jam'); // Ups, salah arah? Biarlah.
    
    // Cek hasil - Apakah airnya bahagia?
    QUERY_STATUS_EMOSIONAL(AIR_CONTOH_01); // Fitur eksperimental, sering error.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).H2oscript

IGNORE_WHEN_COPYING_END

Guntur menekan ‘Enter’ dengan penuh keyakinan. Di dalam sebuah wadah kaca yang terhubung ke komputer melalui serangkaian elektroda platinum dan sensor yang tampak seperti perhiasan alien, air sampel mulai beriak. Kemudian, secara perlahan, air itu mulai berputar, membentuk pusaran kecil yang elegan di tengah wadah.

“Aha!” seru Guntur. “Lihat, Seruni? Logika murni! Kita memberinya perintah putaran, dia berputar!”

Namun, setelah beberapa detik berputar anggun, air itu tiba-tiba berhenti. Kemudian, mulai bergetar hebat. Sebuah dengungan rendah yang aneh memenuhi laboratorium, seolah serangga raksasa sedang bermeditasi di dekatnya.

“Nah, itu dia bug-nya!” kata Guntur, sedikit kecewa tapi juga tertarik. “Seharusnya dia tetap berputar. Kenapa malah berdengung? Apakah ada interferensi dari Wi-Fi Departemen Permen Karet? Mereka sedang menguji coba rasa ‘Kopi Luwak Sintetis’ minggu ini, mungkin sinyalnya mengganggu ikatan hidrogen.”

Seruni mencondongkan tubuhnya lebih dekat ke wadah. Dengungan itu sepertinya berasal dari dalam air itu sendiri. Dan… apakah airnya sedikit bersinar kehijauan? “Pak, ini… normal?”

“Dalam konteks pengembangan bahasa pemrograman baru untuk entitas cair non-organik? Definisi ‘normal’ itu sendiri masih dalam tahap revisi,” jawab Guntur datar. “Yang jelas, ini tidak sesuai spesifikasi. Fungsi QUERY_STATUS_EMOSIONAL malah mengembalikan nilai NULL_INDIFFERENCE, yang biasanya berarti airnya tidak peduli, tapi dengungan ini menyiratkan sebaliknya.”

Tiba-tiba, pintu laboratorium terbuka dengan keras. Pak Broto Susanto, Kepala Departemen Riset & Pengembangan Minuman Masa Depan, masuk dengan langkah tergesa-gesa. Pak Broto adalah tipe pria yang setelannya selalu tampak satu ukuran terlalu mahal, rambutnya disisir ke belakang dengan gel dalam jumlah yang mencurigakan, dan senyumnya memiliki kualitas plastisitas tinggi yang sama dengan botol air mineral sekali pakai.

“Guntur! Seruni! Bagaimana progres Proyek AquaHarmoni kita?” tanyanya lantang, mengabaikan dengungan aneh dari wadah air. Matanya langsung tertuju pada grafik proyeksi penjualan di layar monitor lain, bukan pada keajaiban (atau kekacauan) ilmiah di depannya.

“Sedang debugging beberapa anomali minor, Pak Broto,” jawab Guntur, mencoba terdengar profesional. “Ada sedikit… resonansi tak terduga saat menjalankan prosedur rotasi.”

Pak Broto melambaikan tangannya dengan tidak sabar. “Resonansi, rotasi, proton, neutron, tidak penting! Yang penting, apakah kita sudah bisa membuat air yang rasanya lebih premium? Para investor menanyakan ROI (Return on Investment) dari hidrogen dan oksigen ini. Saya butuh deliverable! PowerPoint saya untuk rapat kuartalan butuh bullet point yang mengkilap!”

“Kami sedang mengusahakannya, Pak,” kata Seruni hati-hati. “H2O-Script berpotensi merevolusi…”

“Ya, ya, merevolusi,” potong Pak Broto. “Tapi bisakah revolusi itu terjadi sebelum jam makan siang? Dan bisakah kita membuat air yang, katakanlah, sedikit berkilauan? Seperti… air glitter tapi bisa diminum? Tim pemasaran bilang itu akan jadi hit besar di kalangan influencer.”

Guntur menghela napas panjang. “Pak Broto, H2O-Script bekerja pada level fundamental. Kita berbicara tentang struktur molekul, bukan menambahkan partikel kosmetik. Membuat air berkilau secara artifisial itu…”

“Inovatif?” sela Pak Broto penuh harap.

“…bertentangan dengan prinsip dasar netralitas air,” lanjut Guntur lelah. “Tapi, kami memang menemukan bahwa beberapa sekuens kode bisa menghasilkan efek luminesensi samar, meskipun itu efek samping yang belum kami pahami sepenuhnya.” Dia menunjuk air yang masih berdengung dan kini jelas-jelas bersinar hijau redup.

Mata Pak Broto berbinar. “Luminesensi! Bagus! Hijau? Hmm, mungkin bisa kita pasarkan sebagai ‘Air Energi Klorofil’? Kedengarannya sehat! Terus kerjakan itu! Saya butuh demo minggu depan. Di depan Dewan Direksi Global!” Dengan itu, Pak Broto berputar dengan tumit sepatunya yang mengkilap dan keluar secepat dia masuk, meninggalkan Guntur dan Seruni bersama air yang berdengung dan bersinar.

“Demo… minggu depan?” ulang Seruni, wajahnya pucat.

Guntur menggosok pelipisnya. “Sepertinya kita harus mempercepat fase ‘membuat air terlihat keren’ dan menunda fase ‘memahami apa yang sebenarnya kita lakukan’.” Dia kembali menatap layar, jarinya melayang di atas keyboard. “Mungkin jika kita mencoba fungsi PAKSA_TENANG(MODE: BRUTAL)?”

Air di wadah tiba-tiba berhenti berdengung dan berhenti bersinar. Permukaannya kembali tenang sempurna. Terlalu sempurna. Diamnya terasa lebih aneh daripada dengungannya. Gelas retak di meja Guntur bergetar sedikit tanpa alasan yang jelas.

## Catatan Tersembunyi dan Simfoni Hidrogen

Hari-hari berikutnya berlalu dalam kabut kafein, kode H2O-Script yang semakin rumit, dan permintaan aneh dari Pak Broto (“Bisakah airnya dibuat rendah kalori?” Guntur mencoba menjelaskan bahwa air memang nol kalori, tapi Pak Broto hanya menyuruhnya menambahkan bullet point itu di presentasi). Seruni, di sela-sela tugasnya menyalin data log dan memastikan dispenser ‘Sumber Air Kuantum’ tidak benar-benar mengembangkan kesadaran dan mulai mengutip filsuf stoik, mulai merasa ada yang lebih dari sekadar optimasi hidrasi di balik proyek ini.

Perilaku air yang diprogram semakin aneh. Kadang-kadang, air itu akan membentuk pola geometris kompleks di permukaannya selama beberapa milidetik sebelum kembali normal. Di lain waktu, ia akan menolak untuk keluar dari pipet, seolah-olah sedang mogok kerja. Dan dengungan itu, meskipun jarang, terkadang kembali, seringkali disertai dengan fluktuasi suhu yang tidak dapat dijelaskan.

Guntur tampak semakin terobsesi dan tertutup. Dia sering bergumam tentang “resonansi harmonik orde tinggi” dan “potensi koherensi kuantum makroskopik dalam medium cair”. Suatu sore, ketika Guntur sedang dipanggil untuk rapat darurat membahas “sinergi strategis antara air mineral dan keripik kentang rasa rumput laut”, Seruni memberanikan diri mengintip laci meja Guntur yang sedikit terbuka.

Di dalamnya, di bawah tumpukan diagram sirkuit usang dan bungkus permen jahe, dia menemukan sebuah buku catatan bersampul kulit imitasi berwarna biru pudar. Judulnya ditulis tangan dengan tinta yang agak luntur: “Proyek Siren: Catatan Awal”.

Penasaran, Seruni membukanya. Halaman-halamannya dipenuhi dengan persamaan matematika yang rumit, sketsa molekul air yang tampak seperti makhluk hidup kecil, dan catatan-catatan yang ditulis dengan tulisan tangan Guntur yang cakar ayam tapi penuh semangat.

“Hipotesis: Air bukan sekadar pelarut pasif. Ia adalah medium penyimpan informasi. Resonansi kolektif molekul H2O mungkin membentuk semacam… kesadaran dasar?”

“Eksperimen Awal: Memainkan frekuensi suara tertentu pada air murni. Hasil: Pola Chladni yang tidak terduga. Ada struktur tersembunyi di sana. H2O-Script harus bisa mengakses ini.”

“Pak Broto tidak mengerti. Dia pikir ini tentang membuat air lebih ‘menjual’. Ini tentang komunikasi. Tentang membuka kunci rahasia tertua di planet ini.”

Lalu, Seruni menemukan diagram yang membuatnya merinding. Itu adalah sketsa kasar dari laboratorium mereka, tetapi dengan fokus pada dispenser air ‘Sumber Air Kuantum’ dan gelas retak Guntur. Ada garis-garis bergelombang yang menghubungkan keduanya, diberi label “Saluran Resonansi Harmonik?” dan “Amplifier Getaran Mikro?”. Di bawahnya tertulis: “Apakah retakan itu kuncinya? Kebetulan yang aneh. Atau sinkronisitas?”

Dan yang paling membingungkan adalah halaman terakhir yang dia lihat sebelum buru-buru menutup buku catatan itu saat mendengar langkah kaki Guntur mendekat. Halaman itu hanya berisi satu baris kode H2O-Script, dilingkari berkali-kali:

PANGGIL_ENTITAS_AIR_PRIMORDIAL(MODE: KONTAK_AWAL, INTENSITAS: MINIMUM); // BERBAHAYA? PERLU TES LEBIH LANJUT!!!

Seruni merasa dingin menjalar di punggungnya. Proyek ini bukan hanya tentang membuat air lebih segar atau berkilau. Guntur Pangaribuan, programmer paruh baya yang tampak lelah dan sedikit eksentrik itu, sedang mencoba melakukan sesuatu yang jauh lebih besar, lebih aneh, dan mungkin… lebih berbahaya. Bug-bug aneh itu? Mungkin bukan bug sama sekali. Mungkin itu adalah… jawaban?

## Demo yang Basah dan Wahyu yang Menguap

Hari demo tiba secepat tenggat waktu yang tidak diinginkan. Ruang rapat dewan direksi NutriTek Global Megacorp adalah tempat yang mengintimidasi, didekorasi dengan gaya yang bisa digambarkan sebagai “kemewahan korporat yang steril bertemu ambisi firaun modern”. Para anggota dewan direksi duduk di kursi kulit hitam yang mahal, wajah mereka menunjukkan ekspresi campuran antara kebosanan tingkat tinggi dan kewaspadaan predatoris. Mereka adalah tipe orang yang bisa membahas restrukturisasi perusahaan triliunan dolar sambil memilih saus salad yang tepat dengan intensitas yang sama.

Guntur tampak gugup luar biasa. Kacamata melorot lebih jauh dari biasanya, dan dia terus menerus mengelap tangannya yang berkeringat di celana panjangnya. Seruni berdiri di samping proyektor, siap mengganti slide presentasi yang penuh dengan grafik 3D yang mengkilap dan jargon kosong yang disisipkan Pak Broto.

“Dan sekarang,” Pak Broto mengumumkan dengan suara yang dibuat seantusias mungkin, “rekan kita yang brilian, Guntur Pangaribuan, akan mendemonstrasikan teknologi revolusioner kita: H2O-Script! Sebuah lompatan kuantum dalam interaksi manusia-air!”

Guntur melangkah ke depan, mendekati sebuah tangki kaca besar berisi air jernih yang telah disiapkan di tengah ruangan. Tangki itu terhubung ke laptopnya melalui antarmuka yang tampak lebih rumit dari kokpit pesawat ruang angkasa mainan. Di samping laptop, tanpa disadari oleh siapa pun kecuali Seruni, Guntur meletakkan gelas retak kesayangannya.

“Eh, ya… terima kasih, Pak Broto,” Guntur memulai, suaranya sedikit bergetar. “H2O-Script memungkinkan kita… berkomunikasi… dengan air pada level fundamental. Untuk… mengoptimalkannya.” Dia melirik catatan di tangannya, lalu ke layar laptopnya. Dia tampak ragu sejenak.

“Langsung ke bagian yang berkilau, Guntur!” bisik Pak Broto dari samping.

Guntur menarik napas dalam-dalam. Dia mengetikkan serangkaian perintah. Bukan perintah untuk membuat air berkilau. Bukan perintah untuk optimasi kejernihan. Seruni, dari sudut matanya, bisa melihat sebagian kode di layar Guntur sebelum dia menekan Enter. Itu adalah kode yang dia lihat di buku catatan.

PANGGIL_ENTITAS_AIR_PRIMORDIAL(MODE: DARURAT, INTENSITAS: MAKSIMUM_OVERLOAD);

Dia menekan Enter.

Selama beberapa detik yang terasa seperti keabadian, tidak terjadi apa-apa. Para anggota dewan mulai berbisik. Pak Broto tampak seperti akan muntah PowerPoint.

Kemudian, air di dalam tangki mulai bergolak. Perlahan pada awalnya, lalu semakin hebat. Permukaannya beriak kencang, membentuk pola-pola aneh yang berubah-ubah dengan cepat. Dengungan rendah mulai terdengar lagi, kali ini jauh lebih kuat, memenuhi ruangan.

Gelas retak di sebelah laptop Guntur mulai bergetar hebat. Retakan berbentuk ‘S’ itu tampak bersinar redup, dan mengeluarkan suara melengking tinggi yang menyakitkan telinga.

“Apa ini?!” seru salah satu anggota dewan, mencoba melindungi telinganya.

Air di tangki berhenti bergolak. Dalam keheningan yang tiba-tiba, air itu mulai naik, melawan gravitasi, membentuk pilar cair di tengah tangki. Pilar itu kemudian mulai memadat, berubah bentuk. Bukan menjadi sesuatu yang jernih dan berkilau. Bentuknya tidak jelas, samar-samar menyerupai siluet humanoid yang terbuat dari air yang berputar, atau mungkin hanya kumpulan geometri mustahil yang membingungkan mata.

Ruangan menahan napas. Guntur menatap ciptaannya dengan campuran antara kekaguman dan kengerian.

Lalu, dengan suara ledakan teredam seperti balon air raksasa yang pecah, bentuk itu meledak. Bukan menjadi serpihan kaca, tetapi menjadi kabut tebal dan uap panas yang langsung memenuhi seluruh ruangan, membasahi semua orang dan segalanya dalam hitungan detik.

Teriakan, batuk, dan sumpah serapah memenuhi udara yang lembap. Para anggota dewan yang basah kuyup dan marah mencoba mencari jalan keluar dalam kabut. Pak Broto telah pingsan, wajahnya terkubur di karpet yang basah.

Di tengah kekacauan itu, Seruni melihat Guntur berdiri tak bergerak, menatap tangki yang kini kosong. Dia bergumam pelan, nyaris tak terdengar di tengah keributan, “Berhasil… tapi terlalu cepat. Kontainmen gagal.”

Seruni buru-buru melihat layar laptop Guntur yang secara ajaib masih menyala. Kode terakhir masih terlihat jelas. PANGGIL_ENTITAS_AIR_PRIMORDIAL.

Apa yang sebenarnya telah diciptakan Guntur? Bahasa pemrograman untuk air? Atau kunci untuk membuka sesuatu yang lain? Sesuatu yang kuno, cair, dan mungkin… tidak seharusnya dibangunkan? Apakah gelas retak itu semacam katalis, antena, atau hanya kebetulan yang sangat, sangat aneh? Apakah dengungan dan cahaya itu adalah bug, atau bisikan dari entitas yang baru saja mereka panggil dan langsung meledak menjadi uap?

Kabut mulai menipis, memperlihatkan kekacauan total. Seruni berdiri di sana, basah kuyup, menatap layar laptop, lalu ke arah Guntur yang kini tersenyum samar dengan tatapan kosong. Pertanyaan-pertanyaan berputar di benaknya sekuat air di tangki beberapa saat yang lalu. Tidak ada jawaban yang jelas, hanya genangan air di lantai dan aroma ozon yang aneh di udara. Logika cair memang tak terduga. Dan mungkin, sangat tidak disarankan.

---

**Illustration:** "An absurdly complex laboratory setting. In the center, a large glass water tank has just 'exploded' into thick steam, drenching several bewildered executives in expensive suits who are scrambling away. A middle-aged programmer (Guntur) with messy hair and crooked glasses stands calmly amidst the chaos, a faint, enigmatic smile on his face, next to a laptop displaying cryptic lines of code labeled 'H2O-Script'. Beside the laptop, a single, ordinary drinking glass with a noticeable S-shaped crack on it is vibrating intensely and glowing faintly. Another executive (Pak Broto) has fainted dramatically onto the wet floor. The overall style is a mix of high-tech absurdity and corporate satire, with a slightly unsettling, mysterious undertone."
