### Cipher Gauntlet
Dalam soal tersebut terdapat sebuah file .txt yang berisi sejumlah baris bilangan biner dengan tampilan berikut

![biner](https://cdn.discordapp.com/attachments/719563511981670441/821006703070937129/unknown.png)

Setelah bilangan biner tersebut diterjemahkan didapat kalimat seperti berikut

![kalimat](https://cdn.discordapp.com/attachments/719563511981670441/821006757098029056/unknown.png)

Dari clue di kalimat tersebut maka bisa menerjemahkan cipher tersebut dengan Base64 format seperti berikut

![base64](https://cdn.discordapp.com/attachments/719563511981670441/821006803541557298/unknown.png)

Setelah ditemukan cipher berikutnya maka cipher berikutnya tersebut diterjemahkan lagi dengan vigenere cipher seperti berikut, dan akhirnya ditemukan flagnya

![vigenere](https://cdn.discordapp.com/attachments/719563511981670441/821006839398793256/unknown.png)

### SanityCheck
Dalam soal tersebut kita dipandu untuk join ke server discord dari UTCTF dan diarahkan untuk mencari flag di text chanel announcement, hasilnya didapatkan flag di deskripsi text chanel nya

![dc utctf](https://cdn.discordapp.com/attachments/719563511981670441/821008201964584990/unknown.png)

### HTML
Pada soal tersebut kita diarahkan ke laman utama dari UTCTF dan mencari flag di laman web tersebut. Hasilnya setelah di inspect ditemukan flag nya sebagai comment di web tersebut

![HTML](https://cdn.discordapp.com/attachments/719563511981670441/821008667725529088/unknown.png)

### Stringy Things
Pada soal tersebut terdapat file tanpa ekstensi yang apabila saya buka dengan notepad menunjukkan sejumlah karakter yang acak. Namun setelah saya cari, ditemukan flag diantaranya

![stringy things](https://cdn.discordapp.com/attachments/719563511981670441/821009333990195210/unknown.png)

### Run-ELF
Sama dengan soal Stringy Things, soal Run-ELF ini proses pengerjaan nya persis dengan soal tersebut. Terdapat sebuah file yang apabila saya buka dengan notepad dan dicari flagnya maka akan ditemukan diantaranya

![Run-ELF](https://cdn.discordapp.com/attachments/719563511981670441/821009787096662046/unknown.png)

### Source It
Pada soal tersebut terdapat sebuah link dan kita diharuskan untuk mencari flag pada link tersebut. Setelah saya inspect dan mencari, flag akhirnya ditemukan di bagian source dari page tersebut

![source](https://cdn.discordapp.com/attachments/719563511981670441/821011987512950834/unknown.png)

### Oinker
Pada soal tersebut dilampirkan laman website yang berisi sebuah form input. Apabila kita memasukkan sebuah input maka web tersebut memberi keluaran input yang kita masukkan. Setelah saya teliti, bagian akhir link terus bertambah setelah kita memasukkan sejumlah input. Setelah itu saya mencoba mengakses beberapa link dengan id yang berbeda dan akhirnya ditemukan flag pada id 2 pada link tersebut

![oinker](https://cdn.discordapp.com/attachments/719563511981670441/821012907013177375/unknown.png)

### Emoji Encryption
Pada soal tersebut terdapat beberapa emoji dengan format dari flag UTCTF. Terdapat 6 karakter sebelum kurung kurawal yang saya asumsikan sebagai kata "utflag". Setelah saya teliti ternyata tiap huruf awal tiap emoji melambangkan plain text nya sehingga flag nya ditemukan dengan mencari inisial tiap emoji

![emoji](https://cdn.discordapp.com/attachments/719563511981670441/821013701187469332/unknown.png)

### Shift
Pada soal tersebut dicantumkan sebuah gambar yang apabila saya lihat tampak seperti di tarik ke kanan. Setelah saya menarik gambar tersebut ke kiri, terlihatlah flag nya

![shift](https://cdn.discordapp.com/attachments/719563511981670441/821016127688933396/unknown.png)

### Cutest Cookie Clicker
Soal tersebut meminta kita untuk mendapat skor yang lebih tinggi dari best score nya. Dimana setelah saya melihat program js nya highscore adalah cookies pada website 

![js](https://cdn.discordapp.com/attachments/719563511981670441/821016800572735518/unknown.png)

sehingga yang diperlukan adalah mengedit cookies supaya bisa melampaui best score. Setelah waktu habis maka didapatkan flagnya

![cookie](https://cdn.discordapp.com/attachments/719563511981670441/821020045164544051/unknown.png)

![kuki flag](https://cdn.discordapp.com/attachments/719563511981670441/821020559520694312/unknown.png)

### Magic Bytes
Pada soal tersebut terdapat file .txt yang apabila kita buka dengan image viewer maka akan ditampilkan flagnya

![magic byte](https://cdn.discordapp.com/attachments/719563511981670441/821020992058556436/unknown.png)

![magic bytes](https://cdn.discordapp.com/attachments/719563511981670441/821021024068960296/unknown.png)

### Sizzling Bacon
Pada soal tersebut terdapat cipher dengan format flag dengan clue bacon. Dengan mengganti S besar sebagai A dan s kecil sebagai B maka didapatkan bacon cipher yang memiliki plain text flag nya

![bacon](https://cdn.discordapp.com/attachments/719563511981670441/821021969230069781/unknown.png)

