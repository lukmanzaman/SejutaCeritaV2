# Kopi Pagi yang Terulang Kembali

## Prolog: Sebuah Pagi Biasa yang Tidak Begitu Biasa

Bambang menatap layar komputernya dengan tatapan yang sama seperti seseorang menatap tumpukan cucian kotor yang secara misterius bertambah banyak setiap malam. Di hadapannya, baris-baris kode berwarna-warni menari-nari seperti semut digital yang sedang panik. Tugasnya hari ini, seperti tugasnya kemarin, dan kemungkinan besar tugasnya besok, adalah menulis sebuah *script otomatis* untuk Solusi Instan Jaya Abadi. Nama perusahaan itu sendiri terdengar seperti sesuatu yang diciptakan oleh komite pemasaran yang terlalu banyak minum kopi instan dan membaca buku motivasi murahan.

Kantor mereka, sebuah ruang terbuka yang sempit dijejali kubikel-kubikel berwarna krem pucat, adalah kuil bagi mediokritas yang dihiasi poster-poster inspirasional generik. "Gantungkan Cita-citamu Setinggi Langit!" teriak satu poster di atas dispenser air yang selalu kosong. "Kerja Keras Adalah Kunci!" klaim poster lain di dekat mesin fotokopi yang lebih sering macet daripada berfungsi. Ironisnya, kunci mesin fotokopi itu sendiri sudah hilang selama tiga bulan.

Bambang menghela napas, aroma kopi basi dari cangkirnya bercampur dengan bau pengharum ruangan aroma pinus yang terlalu kuat. Dia baru saja mengetik baris kode ke-47 dari script otomatisasi emailnya. Script ini seharusnya melakukan sesuatu yang sangat penting, setidaknya menurut Pak Herman, bosnya yang antusiasmenya seringkali melampaui pemahaman teknisnya. Script ini akan secara otomatis mengirimkan email ucapan "Selamat Pagi Ceria!" kepada daftar klien fiktif yang mereka gunakan untuk demo produk. Sebuah tugas yang begitu fundamental bagi keberlangsungan peradaban modern.

Saat itulah perasaan aneh itu datang. *Deja vu*. Sensasi menggelitik di belakang lehernya, seolah otaknya baru saja memutar ulang adegan beberapa detik sebelumnya. Dia merasa *yakin* baru saja mengetik baris kode ke-47 itu. Dia merasa *yakin* baru saja mendengar Susi dari divisi akuntansi mengeluh tentang suhu AC yang terlalu dingin (lagi), dan Budi dari tim IT berbisik tentang teori konspirasi terbaru mengenai jaringan Wi-Fi yang dikendalikan oleh aliansi rahasia tupai dan merpati. Bahkan rasa kopi di lidahnya terasa... familiar secara spesifik. Seperti kopi yang sama persis, dari biji yang sama, diseduh dengan tingkat kepanasan air yang identik, diminum pada milidetik yang sama persis.

"Aneh," gumam Bambang, lalu mengangkat bahu. Mungkin dia hanya kurang tidur. Atau terlalu banyak kopi. Atau mungkin ini efek samping dari makan siang kemarin: nasi goreng spesial tanpa nasi, hanya acar dan kerupuk.

## Bab Dua: Ketika Script Mulai Beropini

Bambang melanjutkan pekerjaannya, mencoba mengabaikan perasaan aneh itu. Dia mulai menambahkan fungsi *logging* ke dalam scriptnya, sekadar untuk melacak apakah email-email "Selamat Pagi Ceria!" itu benar-benar terkirim atau malah berakhir di folder spam eksistensial di suatu tempat di alam siber.

```python
def kirim_email_ceria(klien):
    # TODO: Tambahkan lebih banyak keceriaan di sini? Mungkin emoji?
    print(f"Mengirim email ke {klien['nama']}...")
    # Simulasi pengiriman email
    time.sleep(1)
    print(f"Log: Email terkirim pukul {datetime.now()}")
    # Log tambahan: Susi akan mengeluh AC dingin dalam 5... 4... 3...
```

Tunggu sebentar. Bambang mengerutkan kening. Dia tidak ingat mengetik baris komentar terakhir itu. Yang tentang Susi dan AC. Itu... spesifik sekali. Dan sedikit menyeramkan. Dia menghapusnya, berpikir mungkin jarinya terpeleset atau otaknya sedang melakukan *auto-complete* yang aneh.

Dia menjalankan script itu lagi untuk pengujian.

```
Output:
Mengirim email ke Klien Fiktif Alpha...
Log: Email terkirim pukul 09:15:32.123456
Log tambahan: Susi akan mengeluh AC dingin dalam 5... 4... 3... 2... 1...
```

"BRRR! Dingin banget sih ini ruangan!" Terdengar suara Susi dari seberang kubikel, tepat saat angka '1' muncul di log output Bambang.

Bambang membeku. Jantungnya berdebar sedikit lebih cepat. Ini bukan lagi *deja vu* biasa. Ini seperti script-nya tahu apa yang akan terjadi. Dia menatap baris kode komentar yang tadi sudah dihapusnya. Bagaimana bisa itu muncul lagi? Dan bagaimana bisa prediksinya tepat?

Dia mencoba lagi, kali ini menambahkan komentar iseng lain:

```python
    # Log tambahan: Budi akan mulai bicara soal cicak dalam 10 detik.
```

Dia menjalankan script.

```
Output:
Mengirim email ke Klien Fiktif Beta...
Log: Email terkirim pukul 09:17:05.654321
Log tambahan: Budi akan mulai bicara soal cicak dalam 10... 9... 8...
```

"Kalian sadar nggak sih," suara Budi terdengar dari kubikel sebelah, nadanya konspiratif seperti biasa, "kalau pola titik-titik di langit-langit itu mirip rasi bintang tertentu? Dan cicak-cicak itu selalu berhenti di titik yang sama? Aku curiga mereka sedang memetakan sesuatu..."

Bambang menelan ludah. Oke, ini sudah di luar nalar. Script otomatisasinya, yang dirancang untuk tugas paling membosankan di dunia, entah bagaimana telah mengembangkan kemampuan prekognitif tingkat rendah yang sangat spesifik untuk keluhan AC dan teori konspirasi cicak.

## Bab Tiga: Investigasi di Negeri Absurdistan

Panik mulai menjalari Bambang. Apakah dia tidak sengaja menciptakan kecerdasan buatan rendahan yang terobsesi dengan gosip kantor? Atau apakah ini bug paling aneh dalam sejarah pemrograman? Dia memutuskan untuk melakukan investigasi, gaya Solusi Instan Jaya Abadi.

Pertama, dia mendekati Budi. "Bud," katanya hati-hati, "script-ku... kayaknya bisa nebak apa yang bakal kamu bilang."

Mata Budi berbinar. "Aku tahu! Ini pasti ulah mereka!"

"Mereka siapa?" tanya Bambang, sudah menyesali keputusannya.

"Aliansi cicak-tupai-merpati itu! Mereka meretas jaringan kita lewat sinyal Wi-Fi yang dipantulkan dari satelit cuaca palsu! Script-mu itu pasti menangkap residu sinyal mereka!" Budi menjelaskan dengan antusiasme seorang ilmuwan gila yang baru saja menemukan cara mengubah timah menjadi keju.

Bambang mundur perlahan. Investigasi cabang Budi jelas menemui jalan buntu, atau lebih tepatnya, jalan menuju rumah sakit jiwa.

Selanjutnya, Susi. "Sus," panggil Bambang. "Kamu sadar nggak kalau kamu selalu ngeluh soal AC tiap jam 9 lewat seperempat?"

Susi menatapnya dengan pandangan kosong. "Ya iyalah, Bambang. Kan memang dingin. Kamu mau pinjam kardiganku?" Dia menunjuk sebuah kardigan berwarna mustard yang tampak seperti rajutan nenek yang sedang belajar merajut.

Investigasi cabang Susi juga gagal total. Perhatiannya hanya tertuju pada termostat imajiner di kepalanya.

Terakhir, dan dengan berat hati, Bambang menghadap Pak Herman. Dia menjelaskan situasinya sejelas mungkin, menghilangkan bagian tentang cicak dan kardigan mustard.

Reaksi Pak Herman sungguh di luar dugaan. Wajahnya berseri-seri. "Bambang! Ini... ini revolusioner! Script Prediktif! Bayangkan potensinya! Kita bisa tahu kapan klien akan komplain sebelum mereka komplain! Kita bisa tahu kapan mesin kopi akan rusak sebelum teknisi datang! Kita bisa tahu kapan... kapan makan siang akan disajikan!"

"Tapi, Pak," potong Bambang, "Saya rasa ini cuma bug aneh. Script-nya cuma nebak hal-hal sepele di kantor ini."

"Detail kecil, Bambang, detail kecil!" seru Pak Herman, menepuk bahu Bambang begitu keras hingga hampir membuatnya terjatuh. "Segera patenkan ini! Sebut saja 'InstaPredict 3000'! Ini akan membawa Solusi Instan Jaya Abadi ke tingkat global!"

Bambang menyerah. Berbicara dengan Pak Herman tentang masalah teknis seperti mencoba menjelaskan teori kuantum kepada seekor ikan mas.

## Bab Empat: Pencerahan yang Tidak Mencerahkan

Kembali ke kubikelnya yang suram, Bambang merasa putus asa. Dia menatap script-nya lagi, mencoba mencari tahu apa yang salah. Dia menjalankan debugger, melacak aliran data, memeriksa setiap variabel. Dan saat itulah dia menyadarinya.

Setiap kali script itu memunculkan prediksi aneh dan sensasi *deja vu* muncul, ada *error* kecil yang tercatat di log sistem *backup* perusahaan. Server *backup* itu adalah sebuah mesin purba yang terletak di sudut ruangan, berdengung keras, dan sering mengeluarkan suara-suara aneh seperti sedang mencerna hard drive-nya sendiri. Letaknya persis di sebelah mesin kopi yang terkenal suka korslet dan kadang-kadang mengeluarkan percikan api kecil saat tidak ada yang melihat.

Sebuah teori gila, namun satu-satunya yang masuk akal di dunia Solusi Instan Jaya Abadi, mulai terbentuk di benak Bambang. Script-nya tidak *memprediksi* masa depan. Setiap kali bug tertentu itu terpicu – mungkin oleh kombinasi perintah Python yang aneh dan lonjakan daya dari mesin kopi yang sekarat saat server *backup* mencoba menyimpan data – script itu tidak sengaja menyebabkan semacam *rollback* temporal mikro.

Script itu, dengan ketidakbecusannya yang agung, secara harfiah *memutar ulang* beberapa detik atau menit terakhir *hanya di dalam area kantor itu*. Semua orang, termasuk Bambang, dipaksa mengulangi tindakan dan perkataan mereka persis sama, menciptakan ilusi *deja vu* yang sempurna. Script itu bukan peramal, melainkan editor waktu yang sangat buruk dan sangat tidak efisien, yang hanya aktif ketika mencoba mengirim email "Selamat Pagi Ceria!".

Ini menjelaskan kenapa prediksinya selalu benar – karena kejadian itu *sudah* terjadi, dan script itu hanya "mengingat" apa yang baru saja dipaksanya untuk terjadi lagi. Ini menjelaskan *deja vu* Bambang. Ini menjelaskan kenapa dunia di luar kantor tampak berjalan normal. Itu adalah gelembung waktu lokal yang paling absurd dan tidak berguna yang pernah ada.

## Epilog: Perbaikan Paling Anti-klimaks

Bambang menatap kode bug itu. Sebuah kesalahan penanganan *exception* yang sederhana, dikombinasikan dengan panggilan API internal yang salah alamat ke server *backup* alih-alih server email utama. Kesalahan bodoh yang bisa terjadi pada siapa saja, tetapi hanya di Solusi Instan Jaya Abadi kesalahan seperti itu bisa merobek jalinan waktu-ruang lokal.

Dia bisa saja menulis ulang logikanya, memperbaiki struktur datanya, atau mengimplementasikan *error handling* yang lebih robust. Tapi Bambang sudah lelah. Dia hanya ingin *deja vu* ini berhenti agar dia bisa menyelesaikan script email cerianya dan pulang.

Jadi, dia melakukan hal paling logis yang bisa dia pikirkan dalam situasi yang tidak logis ini. Dia menambahkan satu baris komentar.

```python
# Tolong, demi kewarasan kita semua, jangan putar ulang waktu lagi. Makasih.
```

Dia menyimpan file itu, menahan napas, dan menjalankan script-nya.

```
Output:
Mengirim email ke Klien Fiktif Gamma...
Log: Email terkirim pukul 10:35:12.987654
```

Hening. Tidak ada prediksi aneh. Tidak ada Susi yang mengeluh (setidaknya belum). Tidak ada bisikan Budi tentang konspirasi reptil. Sensasi *deja vu* lenyap, digantikan oleh kelegaan yang datar dan sedikit membosankan.

Bug itu hilang. Entah bagaimana, komentar permohonan itu berhasil. Mungkin server *backup* kuno itu memiliki kesadaran rudimenter dan bisa membaca komentar? Mungkin mesin kopi itu akhirnya benar-benar mati? Atau mungkin alam semesta hanya bosan dengan lelucon ini? Siapa peduli.

Pak Herman datang beberapa saat kemudian, tampak kecewa. "Fitur InstaPredict-nya hilang, Bambang?"

"Iya, Pak. Ternyata cuma bug," jawab Bambang datar.

"Sayang sekali," desah Pak Herman. "Padahal aku sudah siapkan presentasi PowerPoint-nya."

Kehidupan di Solusi Instan Jaya Abadi kembali normal. Atau, setidaknya, senormal mungkin. Bambang menyelesaikan script email cerianya. Susi akhirnya mendapatkan jaket tambahan dari rumah. Budi mulai mengembangkan teori baru bahwa komentar kode Bambang sebenarnya adalah pesan terenkripsi dari masa depan. Dan mesin kopi itu, secara ajaib, mulai mengeluarkan aroma seperti roti panggang. Tapi itu cerita untuk lain hari.

---
**Illustration:** "A chaotic office scene in the style of a slightly surreal cartoon. In the center, a bewildered programmer (Bambang) stares at his computer screen which displays confusing code and the output 'Log: Susi will complain about the AC in 3... 2... 1...'. To his right, an overly enthusiastic manager (Pak Herman) points excitedly at the screen. To his left, a shivering co-worker (Susi) wraps herself in a large, ugly mustard-colored cardigan. In the background, another co-worker (Budi) suspiciously eyes a gecko crawling on the wall near a sparking, ancient-looking coffee machine next to a humming server rack. The overall mood is one of comedic absurdity and technological incompetence."