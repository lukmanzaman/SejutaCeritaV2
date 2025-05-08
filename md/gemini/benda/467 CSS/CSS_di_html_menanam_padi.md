# Tata Letak Sawah Berbasis Gaya

## Modul Wajib yang Dipertanyakan Relevansinya

Baskoro menatap petak sawah berlumpur di hadapannya dengan ekspresi yang biasa ia pasang saat menghadapi bug *Internet Explorer 6* yang legendaris. Alisnya bertaut, bibirnya mengerucut, dan di dalam kepalanya, serangkaian kode CSS sedang mencoba merender pemandangan itu menjadi sesuatu yang logis. Sayangnya, lumpur, air keruh, dan bibit padi hijau muda menolak untuk mematuhi aturan *box model*.

"Jadi," kata Pak Sastro, instruktur lapangan merangkap petani lokal paruh baya dengan wajah yang terukir oleh matahari dan kebingungan abadi terhadap generasi muda, "kalian sudah merancang *layout*-nya di komputer, kan? Sekarang waktunya implementasi."

Baskoro adalah salah satu dari dua puluh siswa di Akademi Koding Kilat "Cahaya Nusantara", sebuah institusi yang menjanjikan karir gemilang di bidang pengembangan web dalam enam bulan, dengan syarat tambahan yang baru terungkap di bulan kelima: Modul Wajib "Harmonisasi Alam Digital: Aplikasi HTML & CSS dalam Agronomi Praktis". Ide gila ini datang dari CEO akademi, seorang mantan *life coach* yang baru saja menemukan buku tentang *mindfulness* dan pertanian organik.

"Struktur `<div>` utama saya adalah petak sawah ini," gumam Dimas, teman sekelas Baskoro yang sama-sama tampak ingin segera menekan Ctrl+Z pada seluruh situasi ini. "Lalu ada *nested `<div>`* untuk setiap baris tanaman. Saya sudah atur `padding`-nya 15 sentimeter dan `margin` antar baris 30 sentimeter."

Pak Sastro menggaruk kepalanya yang tidak gatal. "Padding? Margin? Nak, ini sawah. Jarak tanam ya pakai perkiraan. Yang penting lurus dan jangan terlalu rapat."

"Tapi Pak," protes Baskoro, "jika tidak ada spesifikasi piksel atau persentase yang jelas, bagaimana kita bisa memastikan *responsiveness* tata letak ini? Bagaimana jika terjadi *viewport change*... maksud saya, jika petaknya diperluas atau menyempit?"

"Ya tinggal ditanami lagi atau dicabuti, toh?" jawab Pak Sastro, jelas tidak mengerti mengapa seseorang perlu memikirkan *responsiveness* petak sawah. Sawah, bagi Pak Sastro, adalah sawah. Ia tidak perlu beradaptasi dengan ukuran layar yang berbeda.

## Implementasi Gaya yang Menantang Gravitasi (dan Akal Sehat)

Kelompok Baskoro mendapat tugas mengimplementasikan desain sawah dengan tema "Elegan Minimalis". Ini berarti barisan padi yang rapi, jarak yang presisi, dan, menurut *stylesheet* yang mereka buat, `border-radius: 5px;` pada setiap rumpun padi.

"Bagaimana caranya kita membuat sudut tumpul pada rumpun padi?" tanya Baskoro pada Dimas, sambil memegang segenggam bibit padi yang basah dan berlumpur.

"Mungkin kita bisa memotong daunnya sedikit melengkung?" usul Dimas ragu. "Atau kita bisa atur properti `clip-path`... oh, tunggu, ini dunia nyata ya."

"Perintahnya jelas, Dimas," kata Baskoro tegas, seolah sedang melakukan *code review*. "Desainnya pakai `border-radius`. Kita harus menemukan cara. Mungkin dengan... cetakan?"

Sementara Baskoro dan Dimas berdebat tentang kemungkinan teknis mencetak lumpur agar memiliki sudut tumpul, kelompok lain menghadapi masalah implementasi yang berbeda. Kelompok "Futuristik Brutalis" mencoba menerapkan `float: left;` pada beberapa baris padi untuk menciptakan efek visual tertentu. Hasilnya adalah bibit-bibit padi yang mengambang tak tentu arah di atas air keruh, menabrak satu sama lain seperti elemen `<div>` yang kehilangan *parent container*-nya.

"Ini bukan `float` yang saya maksud!" seru ketua kelompok mereka, seorang gadis bernama Citra yang biasanya sangat tenang saat menghadapi *dependency hell* di Node.js. "Seharusnya mereka mengapung... tapi tetap di tempatnya! Mungkin kita perlu `clear: both;` di pematang sawah?"

Pak Sastro hanya bisa memijat pelipisnya. Ia mulai curiga bahwa "CSS" adalah semacam ilmu hitam perkotaan yang bisa membuat anak muda berbicara omong kosong sambil mengacaukan sawahnya.

## Debugging Lumpur dan Logika

Masalah terbesar muncul ketika Baskoro mencoba menerapkan properti `z-index`. Dalam desain mereka, ada beberapa rumpun padi "ornamental" yang seharusnya tampak "di atas" barisan padi utama.

"Menurut spesifikasi," jelas Baskoro pada Pak Sastro yang semakin tampak putus asa, "rumpun ini punya `z-index: 10;` sementara barisan utama `z-index: 1;`. Jadi, secara visual, rumpun ini harus *overlap* dan berada di lapisan depan."

"Nak," kata Pak Sastro pelan, berusaha sabar. "Ini padi. Ditanam di lumpur. Tidak ada lapisan depan atau belakang. Semuanya... di lumpur."

"Tapi W3C..."

"Saya tidak peduli apa kata WC!" potong Pak Sastro, kehilangan kesabarannya. "Tanam saja padinya! Lurus! Jangan mengambang! Jangan coba-coba dibikin bulat sudutnya!"

Baskoro menghela napas. Dunia fisik ini benar-benar tidak *well-documented*. Tidak ada *developer console* untuk memeriksa *computed styles* pada bibit padi. Ia menancapkan bibit pertama dengan gaya yang kaku, seolah sedang mengetik tag `<p>`. Lalu bibit kedua, mencoba menjaga `margin` yang tepat. Lumpur menyiprat ke celananya, melanggar prinsip *clean code*... eh, *clean clothes*.

Tiba-tiba, Dimas berteriak, "Baskoro, lihat! `Border-radius`!"

Baskoro menoleh. Di sudut petak sawah mereka, entah bagaimana, gundukan lumpur kecil secara alami membentuk lengkungan yang nyaris sempurna. Bukan 5 piksel, memang, tapi jelas tidak siku-siku.

"Itu..." Baskoro terdiam, otaknya mencoba memproses. "Mungkinkah... mungkinkah alam semesta ini punya *rendering engine* sendiri? Dengan *default stylesheet* yang berbeda?"

Pak Sastro menepuk pundak Baskoro. "Itu namanya erosi, Nak. Kena air hujan semalam."

Hari itu, tidak ada sawah yang tertata rapi sesuai *stylesheet* manapun. Ada padi yang mengambang, ada yang jaraknya aneh, dan ada lumpur di mana-mana. Namun, saat matahari terbenam mewarnai langit dengan gradasi oranye dan ungu (sebuah efek yang bahkan CSS murni sulit menirunya dengan sempurna), Baskoro merasa ada sesuatu yang berubah. Mungkin, pikirnya, tidak semua hal perlu diatur dengan `position: absolute;`. Beberapa hal memang lebih baik dibiarkan mengalir secara alami, seperti air di sawah, atau seperti bug yang muncul entah dari mana tepat sebelum *deadline*. Yang penting, setidaknya, tidak ada *runtime error* fatal. Dan celananya, meskipun kotor, masih bisa dicuci. Mungkin.

---
**Illustration:** "A confused farmer scratching his head while looking at a chaotic rice paddy where some seedlings are floating aimlessly (representing `float: left`), others are planted in absurdly perfect circles (representing `border-radius`), and two young programmers in muddy clothes are arguing intensely over a laptop displaying CSS code, pointing back and forth between the screen and the messy paddy, under a sunset sky."