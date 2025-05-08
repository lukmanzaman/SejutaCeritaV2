# Kode Salah Dunia Keliru

## Sebuah Pekerjaan yang Seharusnya Mudah

Budi menghela napas, jenis helaan napas yang biasanya Anda simpan untuk saat-saat ketika Anda menyadari bahwa susu di kulkas sudah basi *setelah* Anda menuangkannya ke sereal favorit Anda. Ia menatap layar laptopnya, lalu ke dinding di depannya yang dilapisi wallpaper berpola geometris oranye-cokelat yang sepertinya terakhir kali dianggap modis saat dunia masih hitam-putih dan semua orang merokok di dalam ruangan. Ia berada di ruang kontrol Museum Interpretasi Dinamis Audio-Visual Klasik, atau MIDAVK, sebuah institusi yang namanya lebih panjang dari rata-rata minat pengunjungnya.

Pekerjaannya, di atas kertas, terdengar sederhana: memperbaiki sedikit masalah CSS di situs web internal museum. “Hanya beberapa elemen yang tidak sejajar,” kata Ibu Puspita, kurator museum yang antusiasmenya terhadap tabung katoda hanya bisa disaingi oleh koleksi dasi kupu-kupu mendiang suaminya. Tapi Budi mulai curiga bahwa "sedikit masalah CSS" di MIDAVK adalah ungkapan halus untuk "portal menuju dimensi kekacauan bergaya retro".

Masalahnya bukan di situs web. Oh, tidak. Masalahnya ada pada *pameran* itu sendiri. Khususnya, Pameran 3B ("Kehangatan Keluarga Era Televisi Berwarna Awal") dan Pameran 4A ("Intrik Detektif Perkotaan Kelam"). Entah bagaimana, keduanya mulai... tumpang tindih.

## Selector yang Salah Arah dan Akibatnya

"Jadi," Ibu Puspita menjelaskan dengan semangat, menunjuk ke sebuah monitor yang menampilkan diagram alir yang lebih rumit dari silsilah kerajaan Eropa, "kami menggunakan sistem warisan yang sangat canggih untuk mengontrol suasana dan narasi mikro di setiap diorama pameran. Semuanya berbasis HTML semantik dengan penataan gaya CSS yang presisi."

Budi mengernyit. "Anda mengontrol diorama fisik... dengan CSS?"

"Tentu saja! Bagaimana lagi? Ini memungkinkan fleksibilitas maksimum! Misalnya, jika kita ingin mengubah warna taplak meja di ruang makan Keluarga Ceria secara dinamis, kita cukup mengubah properti `background-color` pada elemen `#keluarga-ceria-ruangmakan-meja-taplak`. Sangat efisien!" Ibu Puspita tersenyum bangga, seolah baru saja menjelaskan penemuan roda.

Budi menahan keinginan untuk bertanya mengapa ada orang yang ingin mengubah warna taplak meja diorama secara dinamis. "Dan... masalahnya di mana?"

"Ah, ya," wajah Ibu Puspita berubah muram. "Sepertinya ada konflik *selector*. Kami menduga ada *specificity war*. Akibatnya, beberapa gaya dari Pameran 4A, detektif itu, bocor ke Pameran 3B."

"Bocor?" Budi bertanya, membayangkan tumpahan cat digital atau semacamnya.

"Lebih buruk!" seru Ibu Puspita. "Kemarin, saat adegan sarapan pagi Keluarga Ceria, tiba-tiba lampu diorama meredup dramatis, muncul narasi *voice-over* bergaya *film noir* tentang telur mata sapi yang 'menyimpan rahasia kelam', dan Ayah Ceria mulai berbicara tentang 'kasus yang belum terpecahkan' alih-alih rencananya bermain golf."

Budi terdiam. Ini bukan sekadar `div` yang melayang ke tempat yang salah. Ini adalah krisis genre lintas platform.

## Debugging Dunia Analog

Berbekal laptop dan secangkir kopi yang rasanya seperti air bekas cucian kaus kaki lama, Budi mulai menyelami kode CSS museum. Itu adalah mahakarya horor pemrograman. Komentar yang tidak membantu ("// Jangan sentuh ini, mungkin penting?"), nama kelas yang ambigu (`.hal-penting-itu`), dan penggunaan `!important` yang begitu liberal sehingga kata itu sendiri kehilangan semua maknanya.

Ia menemukan biang keladinya: sebuah *selector* global yang ditulis dengan buruk, mungkin saat pemrogramnya sedang setengah tertidur atau mengalami krisis paruh baya yang mendalam. Selector `div > p` tanpa batasan konteks apa pun, secara tidak sengaja menerapkan gaya paragraf narasi detektif (`font-family: 'Courier New', monospace; color: #333; text-shadow: 1px 1px #000; line-height: 1.2;`) ke *semua* elemen paragraf di *semua* diorama, termasuk dialog ceria Keluarga Ceria.

"Ini dia," gumam Budi. "Seharusnya ada kelas spesifik, seperti `.pameran4A-narasi p` atau semacamnya."

"Ah, jadi hanya masalah penamaan?" tanya Ibu Puspita, mengintip dari balik bahu Budi.

"Lebih ke masalah struktur dan kehati-hatian," kata Budi. "Ini seperti mencoba mengecat satu ruangan di rumah Anda tapi malah menggunakan selang pemadam kebakaran yang diisi cat, lalu heran kenapa ruang tamu dan kamar mandi ikut berwarna merah."

Dia mulai mengetik, menambahkan kelas yang lebih spesifik, menguji perubahannya di lingkungan *staging* (yang secara harfiah adalah diorama miniatur di ruang kontrol). Saat dia menekan 'Simpan', terdengar bunyi 'klik' lembut dari pengeras suara diorama miniatur Keluarga Ceria. Suara Ayah Ceria kembali normal, terdengar cerah dan agak hampa, berbicara tentang potongan harga di toko perkakas. Di diorama Detektif Kelam, narasi kembali murung dan penuh firasat buruk tentang bayangan di gang belakang.

"Berhasil!" seru Ibu Puspita, hampir melompat-lompat. "Anda jenius, Nak! Anda telah menyelamatkan integritas naratif museum kami!"

## Epilog yang Sedikit Tidak Sejajar

Budi merasa sedikit lega, meskipun sedikit terguncang oleh pengalaman itu. Saat ia mengemasi laptopnya, ia melihat sesuatu yang aneh di sudut monitor kontrol utama. Ada notifikasi kesalahan kecil yang berkedip.

`Warning: Konflik properti 'z-index' terdeteksi antara #keluarga-ceria-anak-bungsu dan #detektif-kelam-informan-misterius. Elemen mungkin tidak tertampil sesuai urutan yang diharapkan.`

Budi mengangkat bahu. Mungkin hanya sisa *cache* atau sesuatu yang tidak penting. Lagipula, pekerjaannya sudah selesai. Apa hal terburuk yang bisa terjadi dari konflik `z-index` di diorama?

Di Pameran 3B, Keluarga Ceria sedang menikmati makan malam. Semuanya tampak normal, kecuali si anak bungsu, Bobby, yang entah kenapa tampak sedikit transparan dan sesekali berkedip-kedip, seolah-olah sedang berebut eksistensi spasial dengan sosok bayangan berjubah panjang yang samar-samar terlihat di belakangnya, membisikkan petunjuk tentang sindikat penyelundupan permata. Tapi tidak ada yang memperhatikan. Mereka terlalu sibuk mengagumi taplak meja yang warnanya baru saja diperbarui secara dinamis.

---
**Illustration:** "A slightly frazzled web developer types furiously on a laptop connected by a tangle of wires to a 1970s-style family diorama. Inside the diorama, the father figure, dressed in a bright yellow sweater vest, looks confused as dramatic noir-style shadows fall across the breakfast table. In the background, a museum curator beams proudly next to a ridiculously complex flowchart labeled 'CSS Driven Narrative Control System'. The overall style is quirky and slightly retro-futuristic in a clunky, analogue way."