Hallo Gallang disini, dan ini adalah langkah-langkah Membuat Aplikasi Buku Alamat Menggunakan Angular dan Codeigniter. Aplikasi yang kita buat kali ini memiliki beberapa fungsi dasar yang biasa dikenal dengan istilah CRUD (create, read, update, delete) sebuah data. Aplikasi Buku Tamu tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP. 

Kenapa memakai angular? Karena angular adalah framework berbasis NodeJS untuk membangun sistem berorientasi klien yang dibuat oleh Google. Aplikasi yang dibuat menggunakan angular dapat di deploy ke berbagai macam perangkat (cross platform). selebihnya bisa cari sendiri, buka google.
Setelah praktikum sebelumnya kita sudah belajar bagaimana instalasi angular, jadi kita langsung saja melaju ke langkah pertama

### Membuat project baru
Membuat project baru melalui cmd dengan perintah ‘ng new buku-alamat’, kemudian akan ada perintah lanjutannya `Would you like to add Angular routing? (y/N)` lalu pilih y dan untuk perintah `Which stylesheet format would you like to use?` pilih css

<img width="822" alt="1" src="https://user-images.githubusercontent.com/62320260/79224423-3ef1b700-7e85-11ea-8809-628e86eb4bec.PNG">

Jika sudah, maka akan terbentuk sebuah folder baru bernama buku-alamat, kemudian masuk ke folder tersebut melalui cmd kemudian jalankan project angularnya dengan perintah `ng serve`
<img width="819" alt="2" src="https://user-images.githubusercontent.com/62320260/79224149-d6a2d580-7e84-11ea-9c17-fc8bd2aa46ba.PNG">

Di bagian akan tertulis localhost:4200, buka localhost tersebut di browser anda, jika berhasil maka anda akan dibawa ke halaman dasar project angular anda.

### Memasang template
Kemudian langkah selanjutnya adalah memasang template, Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google. Sebelum memasangnya, keluar dulu dari ng serve jika anda masih menjalankan project angular anda dengan cara ctrl+c kemudian pilih y.

Jika sudah pastikan anda berada dalam folder project anda di cmd. Kemudian tuliskan perintah 
`ng add @angular/material`

<img width="811" alt="3" src="https://user-images.githubusercontent.com/62320260/79224163-db678980-7e84-11ea-86bf-6141c5df8ed4.PNG">

Disana akan ada 4 pilihan macam tema yang dapat digunakan, pilih tema yang sesuai dengan jatidiri anda

Kemudian kita akan menerapkan template pada aplikasi, buka text editor kesayangan anda lalu buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
`import {MatToolbarModule} from '@angular/material/toolbar'; // toolbar`
<img width="926" alt="5" src="https://user-images.githubusercontent.com/62320260/79224173-defb1080-7e84-11ea-9155-a73cdabe3ec2.PNG">

Modul Toolbar sudah dimasukkan. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:
```
<mat-toolbar color="primary">
  Aplikasi Buku Alamat
</mat-toolbar>
```
<img width="927" alt="6" src="https://user-images.githubusercontent.com/62320260/79224175-df93a700-7e84-11ea-86e9-491104cd70c6.PNG">

Hasilnya akan seperti ini, simple but elegant

<img width="960" alt="7" src="https://user-images.githubusercontent.com/62320260/79224178-e02c3d80-7e84-11ea-9e95-f12161caff3d.PNG">

### Membuat Desain UI, toolbar, Card Daftar Alamat
Lalu kita akan membuat desain untuk tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat dan juga setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.

Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol Buat Alamat, Tambahkan CSS pada file app.component.css dengan kode berikut ini:
```
.spacer {
	flex-grow: 1;
}
```

Tambahkan modul komponen Button pada app.module.ts

```import {MatToolbarModule} from '@angular/material/toolbar';
import {MatButtonModule} from '@angular/material/button';
...
.
.
imports: [
BrowserModule,
AppRoutingModule,
BrowserAnimationsModule,
MatToolbarModule,   
MatButtonModule,
MatCardModule,
]
```
Tambahkan button pada app.component.html didalam Toolbar
```<mat-toolbar color="primary">
<span>
Aplikasi Buku Alamat
</span>
<span class="spacer"></span>
<button mat-button>Tambah Alamat</button>
</mat-toolbar>
```
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.
Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
```
...
import {MatCardModule} from '@angular/material/card';
import {MatListModule} from '@angular/material/list';
import {MatIconModule} from '@angular/material/icon';
...
.
.
imports: [
..
MatCardModule,
MatListModule,
MatIconModule,
]
```
hasil coding dengan beberapa penyesuaian, beberapa saya tambahkan komentar supaya tidak pusing dalam melakukan modifikasi

<img width="718" alt="8" src="https://user-images.githubusercontent.com/62320260/79224181-e0c4d400-7e84-11ea-86fc-3ce7dd1460db.PNG">

Lalu membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat. Kali ini saya menggunakan foto saya cukup manarik perhatian :)
``` 
<div class="container">
<mat-card>
<mat-card-header>
  <mat-card-title>Daftar Alamat</mat-card-title>
</mat-card-header>
<mat-card-content>
  <mat-list>
    <mat-list-item>
      <img matListAvatar src="assets/avatar.png" alt="...">
      <h3 matLine> Nama Lengkap </h3>
      <p matLine>
        <span> nama@domain.com </span>           
      </p>           
    </mat-list-item>
  </mat-list>
 </mat-card-content>
</mat-card>
</div>
```
hasil coding dengan beberapa penyesuaian, perhatikan susunan penulisan kode!

<img width="716" alt="10" src="https://user-images.githubusercontent.com/62320260/79224188-e1f60100-7e84-11ea-8921-f033f588e4b2.PNG">

Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
```
.container{
padding: 50px 100px 50px 100px;
}
```

file css jadi bertambah jadi seperti ini
<img width="718" alt="9" src="https://user-images.githubusercontent.com/62320260/79224185-e15d6a80-7e84-11ea-94fc-d7431d1bdfa6.PNG">

hasilnya akan seperti ini

<img width="960" alt="11" src="https://user-images.githubusercontent.com/62320260/79224193-e3bfc480-7e84-11ea-992b-bf99e69aaa59.PNG">

kemudian membuat list menu, list menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan.

Desain yang akan dibuat adalah seperti pada gambar diatas. Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini pada app.module.ts

```
...
import {MatMenuModule} from '@angular/material/menu';
..
.
.

@NgModule({
  ...
  imports: [
    ...
    MatMenuModule
  ],
  ...
})
```
Hati-hati dalam menambahkan kode, beberapa kali terjadi error karena tidak teliti dalam menulis kode

<img width="716" alt="13" src="https://user-images.githubusercontent.com/62320260/79224206-e7ebe200-7e84-11ea-96bf-5c9055bb478c.PNG">

lalu tambahkan kode ini pada app.component.html
```
<mat-list>
        <mat-list-item>
          ...
          .
          .
          <button mat-icon-button [matMenuTriggerFor]="menu">
            <mat-icon>more_vert</mat-icon>
          </button>
          <mat-menu #menu="matMenu">
            <button mat-menu-item>Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item>Delete</button>
          </mat-menu>
        </mat-list-item>
 </mat-list>
```
hasil kode setelah penyesuaian dengan kode sebelumnya

<img width="717" alt="12" src="https://user-images.githubusercontent.com/62320260/79224198-e5898800-7e84-11ea-8d01-cf1576aca7e9.PNG"> 

Kemudian hasil dari list tersebut adalah seperti ini, amat ciamik!

<img width="960" alt="list" src="https://user-images.githubusercontent.com/62320260/79236221-e1666600-7e96-11ea-9bb0-67e369e71dba.PNG">

### Dialog Penambahan Alamat
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut, sangatlah memukau

<img width="952" alt="dialog alamat" src="https://user-images.githubusercontent.com/62320260/79236640-69e50680-7e97-11ea-86b2-adabcedff0f8.PNG">


