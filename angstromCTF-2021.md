### Sanity Check

Soal berikut hanya sebagai pemanasan. Untuk mendapat flag hanya perlu masuk ke server discord, pada text-chanel general terdapat flag di deskripsi.

![sanity check](https://cdn.discordapp.com/attachments/710487716248289290/829288130347532298/unknown.png)

### Survey

Challenge berikut hanya memerlukan kita untuk mengisi form feedback. Saat sudah men-submit maka akan muncul flag nya.

![survey](https://cdn.discordapp.com/attachments/699230169222742117/829275847835910154/unknown.png)

### Fish

Soal berikut melampirkan sebuah link yang mengarahkan kita ke situs dengan sebuah gambar transparan. Setelah saya download gambar tersebut maka dapat terlihatlah flagnya.

![fish](https://cdn.discordapp.com/attachments/699230169222742117/829281946571112458/unknown.png)

### Archaic

Soal berikut melampirkan file dengan ekstensi .tar.gz. Setelah menacri tahu cara membuka file .tar.gz di linux adalah dengan mengetikkan pada shell tar xvf 'nama_file'. Maka didapatkan flag.txt, namun file tersebut tidak bisa dibuka sehingga diperlukan cara lain untuk membuka file .tar.gz tersebut. Dengan cara tar xvf 'nama_file' -O. Maka didapatkanlah flagnya.

![archaic](https://cdn.discordapp.com/attachments/710487716248289290/829629281155940352/unknown.png)

### Exclusive Cipher

Soal berikut mengharuskan kita untuk men-decrypt cipher text berbasis HEX tersebut dengan XOR cipher. Dengan diketahui panjang key adalah 5 byte maka kita bisa menggunakan tool decoder online dan didapatkanlah flagnya.

![exclusive cipher](https://cdn.discordapp.com/attachments/710487716248289290/829630824470544404/unknown.png)

### Relatively Simple Algorithm

Soal berikut menggunakan RSA cipher. Dengan diketahui n, p, q, e, dan c nya, maka kita bisa langsung memasukkannya ke rumus c^d mod n. Untuk mengetahui d nya adalah dengan phi = (p-1)*(q-1). Kemudian dengan library pycryptodome maka tinggal memasukkan d = inverse(e,phi) dan didapatkanlah sebuah bilangan. Kemudian bilangan tersebut dijadikan menjadi byte dan didapatkanlah flagnya

![RSA](https://cdn.discordapp.com/attachments/710487716248289290/829631744675151893/unknown.png)