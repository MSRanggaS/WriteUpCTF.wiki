### Mod 26

Pada soal ini, terdapat format flag yang masih berbentuk cipher text dimana terdapat clue ROT13, dengan mencari ROT13 bisa ditemukan plain text nya

![mod26](https://cdn.discordapp.com/attachments/719563511981670441/823193241352536084/unknown.png)

### Obedient Cat

Soal tersebut melampirkan sebuah file yang dimana saat saya buka dengan notepad maka file tersebut menampilkan flag nya

![obedient cat](https://cdn.discordapp.com/attachments/719563511981670441/823193954740600902/unknown.png)

### Wave A Flag

Soal tersebut menyertakan file yang hanya bisa dibuka di linux, untung saja picoCTF menyediakan webshell dimana kita bisa membuka file nya lewat webshell tersebut. Dengan mengikuti langkah langkah yang terdapat di hint, maka kita bisa membuka flag dalam file tersebut

![](https://cdn.discordapp.com/attachments/719563511981670441/822008928581058590/unknown.png)

### Nice Netcat

Terdapat file yang bisa dibuka lewat webshell dan saat dibuka menampilkan sejumlah bilangan, setelah diteliti dapat disimpulkan bahwa angka angka itu adalah bilangan ASCII, sehingga tinggal men-decode ASCII tersebut dan didapatkan flagnya

![](https://cdn.discordapp.com/attachments/719563511981670441/823195794059558943/unknown.png)

![](https://cdn.discordapp.com/attachments/719563511981670441/823195937248772106/unknown.png)

### Static Ain't Always Noise

File yang tertera disana bisa di download dan setelah dibuka menggunakan notepad maka menunjukkan flagnya

![](https://cdn.discordapp.com/attachments/719563511981670441/823196922680180776/unknown.png)

### Tab, Tab, Attack

Terlampir file .zip yang didalamnya terdapat folder, dan seterusnya sampai terdapat sebuah file dan apabila dibuka maka akan mendapatkan flagnya

![](https://cdn.discordapp.com/attachments/719563511981670441/823197719219798016/unknown.png)

### Magikarp Ground Mission

Terdapat sebuah perintah berurutan di hint yang mengarahkan untuk login di webshell, kemudian kita tinggal mengakses akses file flag yang terdapat di penyimpanan user tersebut hingga mendapatkan flagnya

![](https://media.discordapp.net/attachments/719563511981670441/822006455514431488/unknown.png)

### Wireshark doo dooo do doo...

Soal tersebut membutuhkan sebuah aplikasi bernama wireshark untuk membuka file yang terlampir, Setelah melakukan beberapa percobaan dan mencari dari sejumlah sumber, maka bisa ditemukanlah flagnya

![](https://cdn.discordapp.com/attachments/719563511981670441/823191773119250452/unknown.png)

![](https://cdn.discordapp.com/attachments/719563511981670441/823201551052570664/unknown.png)

![](https://cdn.discordapp.com/attachments/719563511981670441/823192071165706260/unknown.png)

setelah didapatkan flag dalam format cipher text, tinggal men-decode dengan vigenere cipher dan didapatkanlah flagnya

![](https://cdn.discordapp.com/attachments/719563511981670441/823192771518791680/unknown.png)

### Some Assembly Required 1

Link tersebut setelah saya inspect di firefox tidak terdapat apa apa, namun setelah saya coba inspect di chrome, saya menemukan flagnya

![](https://cdn.discordapp.com/attachments/719563511981670441/823200848405594112/unknown.png)