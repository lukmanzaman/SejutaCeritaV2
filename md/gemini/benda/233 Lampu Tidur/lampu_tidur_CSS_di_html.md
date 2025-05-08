# Cahaya Kode Tak Sengaja

## Spektrum Kepanikan Tengah Malam

Barnaby Klump adalah makhluk nokturnal yang bahan bakarnya terdiri dari kopi instan, sisa piza semalam, dan kepanikan samar-samar akan tenggat waktu yang mendekat. Sebagai seorang pengembang web lepas, habitat alaminya adalah ruangan remang-remang yang hanya diterangi oleh cahaya monitor dan sebuah lampu tidur murah meriah bernama LumiGlow 3000 Edisi Dasar. Lampu ini, yang dibelinya saat diskon kilat karena warnanya yang biru menenangkan (atau setidaknya itu yang tertulis di kotaknya), biasanya hanya berfungsi sebagai penanda visual bahwa ia belum benar-benar menyatu dengan kursi kerjanya.

Malam itu, Barnaby sedang berjibaku dengan proyek klien yang meminta skema warna "unik tapi profesional". Setelah berjam-jam mencoba kombinasi heksadesimal yang semakin absurd, ia mengetikkan baris CSS yang menentukan: `body { background-color: #FF00FF; }`. Seketika, bukan hanya latar belakang laman web di layarnya yang berubah menjadi magenta menyilaukan, tapi juga cahaya lembut yang dipancarkan oleh LumiGlow 3000 di sudut mejanya. Dari biru menenangkan, lampu itu kini memancarkan rona magenta yang agresif, seolah-olah ikut tersinggung dengan pilihan warna Barnaby.

Barnaby mengerjap. Ia menyalahkan kopi ketiga, atau mungkin piza yang topping nanasnya mulai terasa mencurigakan. Ia menghapus baris CSS itu. Laman web kembali putih. Lampu tidur... kembali biru.

"Oke," gumam Barnaby pada dirinya sendiri, karena tidak ada orang lain yang cukup gila untuk terjaga bersamanya pada pukul 3 pagi, "Ini pasti kebetulan."

Ia mencoba lagi. `background-color: #FFFF00;` Kuning cerah. Lampunya ikut berubah kuning. `background-color: #00FF00;` Hijau neon. Lampunya hijau neon.

"Ini bukan kebetulan," simpul Barnaby dengan logika seorang yang kurang tidur. "Ini... aneh." Ia meneguk sisa kopinya yang sudah dingin, yang rasanya kini mirip air bekas cucian kaus kaki yang sedikit berkafein.

## Eksperimen Gaya dan Kegilaan

Rasa kantuk Barnaby menguap, digantikan oleh rasa penasaran ilmiah yang berbahaya. Jika warna bisa berubah, bagaimana dengan properti CSS lainnya? Ia membuka file `style.css` baru, khusus untuk eksperimen lampu tidur.

Pertama, `opacity: 0.5;`. Cahaya LumiGlow meredup menjadi setengah kekuatan aslinya. Barnaby hampir bersorak. `opacity: 0.1;`. Hampir padam. `opacity: 1;`. Kembali terang benderang.

Selanjutnya, `display: none;`. Lampu itu padam seketika. Seolah-olah properti CSS itu adalah perintah ekskusi. Barnaby buru-buru menghapusnya, dan lampu itu menyala lagi dengan warna biru defaultnya, seolah baru kembali dari liburan singkat di kehampaan.

Ia mencoba `font-size: 72px;`. Tidak terjadi apa-apa. Lampu itu rupanya tidak peduli soal tipografi. `border: 5px solid red;`. Juga tidak ada efek. Mungkin lampu itu tidak punya 'batas' dalam arti harfiah.

Kemudian, iseng, ia mencoba `filter: blur(10px);`. Cahaya yang dipancarkan lampu itu tampak... sedikit kabur di tepiannya? Atau itu hanya imajinasinya yang mulai lelah? Ia mencoba `filter: hue-rotate(90deg);`. Warna birunya bergeser menjadi hijau kebiruan. `filter: invert(100%);`. Biru menjadi kuning pucat.

Puncaknya adalah ketika ia mencoba `animation: blink 1s infinite; @keyframes blink { 0% {opacity: 1;} 50% {opacity: 0;} 100% {opacity: 1;} }`. Lampu LumiGlow 3000 mulai berkedip-kedip panik setiap detik, seperti mercusuar miniatur yang sedang mengalami krisis identitas.

Barnaby bersandar di kursinya, menatap lampu yang berkedip dan kode di layarnya. Otaknya berusaha memproses informasi ini, tetapi gagal total. Ini melanggar setidaknya tiga hukum fisika dan semua prinsip dasar pengembangan web yang pernah ia pelajari (dan sebagian besar ia lupakan).

## Bantuan Teknis atau Halusinasi Digital

Keesokan paginya, setelah tidur tiga jam yang gelisah ditemani mimpi tentang tag `<div>` yang bisa menari, Barnaby memutuskan untuk menghubungi Bantuan Teknis LumiGlow. Setelah menavigasi sistem menu suara otomatis yang tampaknya dirancang oleh seekor bạchau yang sedang bad mood, ia akhirnya terhubung dengan seorang agen bernama Rina.

"Selamat pagi, terima kasih telah menghubungi LumiGlow, nama saya Rina, ada yang bisa saya bantu?" suara Rina terdengar datar dan terlalu ceria, seperti rekaman yang diputar berulang kali.

"Ya, halo," Barnaby memulai, mencoba terdengar rasional. "Lampu tidur LumiGlow 3000 Edisi Dasar saya... uh... sepertinya merespons kode CSS yang saya tulis di komputer saya."

Hening sejenak di ujung telepon. "Maaf, Pak. Merespons... bagaimana?"

"Ya, warnanya berubah sesuai properti `background-color`, bisa redup dengan `opacity`, bahkan berkedip kalau saya pakai animasi CSS."

Lebih hening lagi. Barnaby bisa mendengar suara ketikan lambat di latar belakang. "Pak," kata Rina akhirnya, "Apakah Anda sudah mencoba mematikan dan menyalakan kembali lampunya?"

"Sudah."

"Apakah koneksi Wi-Fi Anda stabil?"

"Sangat stabil."

"Apakah lampu terhubung ke aplikasi LumiGlow di ponsel Anda?"

"Ya, dan di aplikasi semuanya normal."

"Hmm," Rina bergumam. "Apakah Bapak baru-baru ini menggunakan warna... magenta, Pak? Di kode Bapak?"

Barnaby terkejut. "Iya! Bagaimana Anda tahu?"

"Kami mendapat beberapa laporan aneh tentang magenta," kata Rina, nadanya sedikit berkonspirasi. "Saran standar kami adalah untuk menghindari penggunaan warna magenta dalam jarak lima meter dari produk LumiGlow."

"Tapi... itu tidak masuk akal!" protes Barnaby. "Bagaimana bisa CSS di komputer saya mempengaruhi lampu fisik?"

"Pak," kata Rina dengan nada sabar yang dipaksakan, "LumiGlow 3000 dilengkapi dengan teknologi 'Cloud-Enhanced Ambiance'. Mungkin ada gangguan sementara pada awan... atau pada ambiance-nya. Coba saja hindari magenta dan lihat apakah masalahnya teratasi."

Panggilan berakhir dengan Barnaby yang merasa lebih bingung dan sedikit terhina karena disarankan untuk tidak menggunakan warna tertentu demi ketentraman lampu tidurnya.

## Menyelami Sumber Kode Nasib

Merasa tidak puas dengan solusi "jangan pakai magenta", Barnaby memutuskan melakukan apa yang paling ia kuasai: menyelam ke dalam kode dan mencari tahu apa yang sebenarnya terjadi. Ia mulai memeriksa log jaringan komputernya setiap kali ia menerapkan aturan CSS yang aneh itu.

Setelah berjam-jam menatap baris-baris teks kriptik yang melintas di layar, ia menemukan anomali. Setiap kali ia menguji CSS di lingkungan pengembangan lokalnya, ada permintaan jaringan aneh yang dikirim ke sebuah alamat IP yang tidak dikenal, yang mengarah ke domain bernama `kevins-css-test-thingy.xyz`.

Penasaran, ia membuka alamat itu di perambannya. Isinya adalah sebuah halaman web yang sangat sederhana, tampak seperti proyek iseng seorang pemula: sebuah kotak teks untuk memasukkan CSS dan sebuah kotak berwarna di bawahnya yang akan berubah sesuai input. Di bagian bawah halaman, dengan font kecil, tertulis: "Dibuat oleh Kevin W. Sekadar coba-coba. Jangan dianggap serius."

Barnaby mendapatkan firasat buruk. Ia membuka *view source* halaman Kevin. Di sana, tersembunyi di antara tag HTML yang berantakan, ada komentar: `// Endpoint ini juga dipakai buat narik data warna live buat... sesuatu? Lupa. Semoga nggak bentrok. LOL.`

Dan di situlah kepingan puzzle terakhir jatuh ke tempatnya, dengan bunyi debam yang memekakkan telinga di dalam kepala Barnaby. LumiGlow, dalam upaya penghematan biaya yang absurd, rupanya mengalihdayakan logika *rendering* warna firmware lampu Edisi Dasar mereka ke layanan web *gratis* milik Kevin ini. Dan karena konfigurasi jaringan Barnaby yang entah bagaimana unik (atau mungkin karena proksi VPN murah yang ia gunakan), setiap kali ia menguji CSS secara lokal, permintaannya secara tidak sengaja dialihkan dan menimpa parameter warna *live* di server Kevin. Lampu tidurnya bukan satu-satunya yang terpengaruh; kemungkinan besar ada ribuan LumiGlow 3000 Edisi Dasar lain di seluruh dunia yang warnanya ikut berubah setiap kali Barnaby memutuskan untuk mencoba gradien pelangi baru. Teknologi "Cloud-Enhanced Ambiance" yang disebut Rina? Itu adalah 'awan' milik Kevin, yang 'ambiance'-nya ditingkatkan (atau dirusak) oleh Barnaby.

## Percakapan dengan Pencipta Anomali

Untungnya, Kevin W. mencantumkan alamat emailnya di halaman web isengnya. Barnaby segera mengirim email dengan subjek: "PERIHAL MENDESAK: KODE CSS ANDA MENGONTROL LAMPU TIDUR SAYA (DAN MUNGKIN RIBUAN LAINNYA)".

Balasan datang dalam waktu kurang dari lima menit. "Hah? Serius? Server kecil itu masih nyala? Kirain udah mati setahun lalu."

Terjadilah percakapan email yang canggung dan surealis, di mana Barnaby mencoba menjelaskan konsep CSS yang secara tidak sengaja mengendalikan perangkat keras melalui endpoint server yang terlupakan, dan Kevin berusaha mengingat proyek iseng mana yang ia maksud.

"Oh, yang itu!" balas Kevin akhirnya. "Iya, dulu ada startup aneh nawarin bayaran $50 buat hosting endpoint JSON warna buat 'prototipe IoT revolusioner' mereka. Kayaknya mereka beneran make itu buat produk massal ya? Kocak."

Setelah memahami skala potensi kekacauan global yang disebabkan oleh server kecilnya, Kevin dengan senang hati mematikan `kevins-css-test-thingy.xyz`. Seketika, lampu LumiGlow 3000 di meja Barnaby kembali menjadi biru permanen, membosankan, dan sama sekali tidak responsif terhadap CSS.

Barnaby menatap lampu birunya yang kini normal. Ia merasa lega, sedikit lelah, dan sangat membutuhkan kopi lagi. Ia kembali ke proyek kliennya, kali ini dengan hati-hati memilih warna biru yang sangat konservatif. Ia tidak akan pernah lagi memandang properti `background-color` dengan cara yang sama. Di suatu tempat di luar sana, ribuan lampu tidur mungkin baru saja berhenti berkedip tanpa alasan yang jelas, pemiliknya sama sekali tidak menyadari drama CSS skala global yang baru saja berakhir di kamar Barnaby Klump.

---
**Illustration:** "A bewildered man in pajamas staring intensely at his laptop screen displaying CSS code, while beside him, a cheap plastic night light glows an aggressive, pulsating magenta, casting bizarre shadows in the dim room cluttered with pizza boxes and coffee mugs."