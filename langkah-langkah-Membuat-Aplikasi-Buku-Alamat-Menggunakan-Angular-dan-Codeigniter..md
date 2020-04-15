Hallo Gallang disini, dan ini adalah langkah-langkah Membuat Aplikasi Buku Alamat Menggunakan Angular dan Codeigniter. Aplikasi yang kita buat kali ini memiliki beberapa fungsi dasar yang biasa dikenal dengan istilah CRUD (create, read, update, delete) sebuah data. Aplikasi Buku Tamu tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP. 

Kenapa memakai angular? Karena angular adalah framework berbasis NodeJS untuk membangun sistem berorientasi klien yang dibuat oleh Google. Aplikasi yang dibuat menggunakan angular dapat di deploy ke berbagai macam perangkat (cross platform). selebihnya bisa cari sendiri, buka google.

### Daftar Isi

[Membuat Project Baru](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#membuat-project-baru)

[Memasang template](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Memasang-template)

[Membuat Desain UI, toolbar, Card Daftar Alamat](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Membuat-Desain-UI-toolbar-Card-Daftar-Alamat)

[Dialog Penambahan Alamat](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Dialog-Penambahan-Alamat)

[Membuat Dialog Konfirmasi Hapus Data](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Membuat-Dialog-Konfirmasi-Hapus-Data)

[Membuat Dialog Edit Data](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Membuat-Dialog-Edit-Data)

[Komunikasi Angular dengan Server](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Komunikasi-Angular-dengan-Server)

[Membuat API menggunakan Codeigniter](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Membuat-API-menggunakan-Codeigniter)

[Menampilkan Data Server](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Menampilkan-Data-Server)

[Menambahkan Data Baru](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Menambahkan-Data-Baru)

[Menampilkan Data](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Menampilkan-Data)

[Memperbarui Data](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Memperbarui-Data)

[Menghapus Data](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Menghapus-Data)

[Mendistribusikan Aplikasi ke Website](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Mendistribusikan-Aplikasi-ke-Website)

[Tentang Penulis](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Tentang-Penulis)

[Unggah ke Repository Github](https://github.com/gallangsdw/tekweblanjut-1800016063/wiki/langkah-langkah-Membuat-Aplikasi-Buku-Alamat-Menggunakan-Angular-dan-Codeigniter.#Unggah-ke-Repository-Github)

Setelah praktikum sebelumnya kita sudah belajar bagaimana instalasi angular, jadi kita langsung saja melaju ke langkah pertama

### Membuat project baru
Membuat project baru melalui cmd dengan perintah 
```
ng new buku-alamat
```
kemudian akan ada perintah lanjutannya `Would you like to add Angular routing? (y/N)` lalu pilih y dan untuk perintah `Which stylesheet format would you like to use?` pilih css

<img width="822" alt="1" src="https://user-images.githubusercontent.com/62320260/79224423-3ef1b700-7e85-11ea-8809-628e86eb4bec.PNG">

Jika sudah, maka akan terbentuk sebuah folder baru bernama buku-alamat, kemudian masuk ke folder tersebut melalui cmd kemudian jalankan project angularnya dengan perintah
```
ng serve
```
<img width="819" alt="2" src="https://user-images.githubusercontent.com/62320260/79224149-d6a2d580-7e84-11ea-9c17-fc8bd2aa46ba.PNG">

Di bagian akan tertulis localhost:4200, buka localhost tersebut di browser anda, jika berhasil maka anda akan dibawa ke halaman dasar project angular anda.

### Memasang template
Kemudian langkah selanjutnya adalah memasang template, Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google. Sebelum memasangnya, keluar dulu dari ng serve jika anda masih menjalankan project angular anda dengan cara ctrl+c kemudian pilih y.

Jika sudah pastikan anda berada dalam folder project anda di cmd. Kemudian tuliskan perintah 
```
ng add @angular/material
```

<img width="811" alt="3" src="https://user-images.githubusercontent.com/62320260/79224163-db678980-7e84-11ea-86bf-6141c5df8ed4.PNG">

Disana akan ada 4 pilihan macam tema yang dapat digunakan, pilih tema yang sesuai dengan jatidiri anda

Kemudian kita akan menerapkan template pada aplikasi, buka text editor kesayangan anda lalu buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
```
import {MatToolbarModule} from '@angular/material/toolbar'; // toolbar
```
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

Untuk menambahkan dialog ikuti langkah berikut:

Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
```
import {MatDialogModule} from '@angular/material/dialog';
 import {MatFormFieldModule} from '@angular/material/form-field';
 import {MatInputModule} from '@angular/material/input';
 ...
 @NgModule({
  ...
  imports: [
    ...
    MatDialogModule,
    MatFormFieldModule,
    MatInputModule,
    ...
  ],
 ...
 })
```
Membuat Component baru untuk membuat desain dialog melalui cmd,tuliskan perintah berikut.
```
ng generate component tambah-alamat
```

<img width="825" alt="15" src="https://user-images.githubusercontent.com/62320260/79224219-ec17ff80-7e84-11ea-8f60-0719668d142a.PNG">

nah, jika sudah seperti itu maka akan membuat folder baru pada project, kemudian buka file app.module.ts maka otomatis akan tertambah kode seperti
``` 
import { TambahAlamatComponent } from './tambah-alamat/tambah-alamat.component';
 @NgModule({
  declarations: [
    AppComponent,
    TambahAlamatComponent
  ],
  ...
 })
```
hasilnya akan seprti dibawah ini, untuk {detailalamatcomponent} anggap saja belum ada 

<img width="708" alt="16" src="https://user-images.githubusercontent.com/62320260/79224306-0e118200-7e85-11ea-9c8c-779ac062e8eb.PNG">

kemudian tambahkan pada bagian atribut EntryComponents yang ada pada app.module.ts, jangan sampai tertukar dengan atribut lain
```
@NgModule({
 ...
 entryComponents:[
    TambahAlamatComponent
  ]
  ...
  })
```
sekali lagi, untuk {detailalamatcomponent} anggap saja belum ada 

<img width="658" alt="17" src="https://user-images.githubusercontent.com/62320260/79224328-18cc1700-7e85-11ea-9acb-ce8a75ec2f21.PNG">

Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
```
<h3 mat-dialog-title>Tambah Alamat Baru</h3>
<div mat-dialog-content>
    <mat-form-field style="width: 100%;">
        <mat-label>Nama</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Alamat</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kota</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Propinsi</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kode Pos</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Nomer HP</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Email</mat-label>
        <input matInput >
    </mat-form-field>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="primary" [mat-dialog-close]="true">Simpan</button>
  </mat-dialog-actions>
```
perhatikan dalam menambahkan kode, kemarin dialog yang keluar amburadul dan setelah diteliti ternyata ada kesalahan dalam penulisan bagian `[mat-dialog-close]="true"` penulisan yang benar seperti dibawah ini

<img width="714" alt="18" src="https://user-images.githubusercontent.com/62320260/79224330-19fd4400-7e85-11ea-8bc2-005ac1c0ebeb.PNG">

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts. Perintah dibawah ini berguna untuk memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

```
 import { Component } from '@angular/core';
 //import modul dialog
 import {MatDialog, MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
 //import halaman dialog yang sudah dibuat pada tahap sebelumnya
import {TambahAlamatComponent} from './tambah-alamat/tambah-alamat.component';
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
  public dialog:MatDialog //menambahkan variabel dialog
  ){}
  //fungsi untuk menampilkan dialog penambahan alamat baru
  buatAlamat()
  {
		const dialogRef = this.dialog.open(TambahAlamatComponent, {
			width: '450px',      
		});
		dialogRef.afterClosed().subscribe(result => {
			console.log('Dialog ditutup');     
		});
  	}
}
```
perhatikan sususan kode agar tidak keliru dan menjadi error

<img width="710" alt="19" src="https://user-images.githubusercontent.com/62320260/79224337-1d90cb00-7e85-11ea-9d2d-6f2ac3872799.PNG">

Kemudian menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini, sesuaikan dengan kode berikut:
```
<mat-toolbar color="primary">
  <span>
    Aplikasi Buku Alamat
  </span>
  <span class="spacer"></span>
  <button mat-button (click)="buatAlamat()">Tambah Alamat</button>
</mat-toolbar>
``` 
penambahannya ada di `(click)="tambahAlamat()"` untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.
jika berhasil maka akan keluar kotak dialog seperti ini

<img width="952" alt="dialog alamat" src="https://user-images.githubusercontent.com/62320260/79236640-69e50680-7e97-11ea-86b2-adabcedff0f8.PNG">

### Dialog Detail Alamat
Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:
```
 ng generate component detail-alamat
```
<img width="848" alt="21" src="https://user-images.githubusercontent.com/62320260/79224359-25506f80-7e85-11ea-8db4-948614763b8e.PNG">

Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
```
<h3 mat-dialog-title>Haryanto Effendi</h3>
<div mat-dialog-content>
<mat-list>
    <h3 matSubheader>Detail Alamat</h3>
    <mat-list-item>
        <mat-icon matListIcon>call</mat-icon>
        <h3 mat-line>087730300127</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>email</mat-icon>
        <h3 mat-line>email@domain.com</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>place</mat-icon>
        <h3 mat-line>Jl. Gaza no 34</h3>
        <p mat-line>Kota Yogyakarta</p>
        <p mat-line>Daerah Istimewa Yogyakarta</p>
        <mat-divider></mat-divider>
    </mat-list-item>
</mat-list>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Tutup</button>
  </mat-dialog-actions>
```
dikarenakan saya tidak mengenal Haryanto Effendi, maka saya melakukan sedikit perubahan kode menjadi seperti ini

<img width="712" alt="22" src="https://user-images.githubusercontent.com/62320260/79224380-2da8aa80-7e85-11ea-993f-b2ff10b4cf5a.PNG">

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
```
...
import {DetailAlamatComponent} from './detail-alamat/detail-alamat.component';
...
export class AppComponent {
  constructor(public dialog:MatDialog){}
  ...
  //membuka dialog detail alamat
	  detailAlamat()
	  {
	    const dialogRef = this.dialog.open(DetailAlamatComponent, {
	      width: '450px',      
	    });	
	    dialogRef.afterClosed().subscribe(result => {
	      console.log('The dialog was closed');     
	    });
	  }
}
```
kodenya akan seperti ini

<img width="444" alt="23" src="https://user-images.githubusercontent.com/62320260/79224382-2ed9d780-7e85-11ea-8e44-bc50fa7310e9.PNG">

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
```
 ...
  <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item>Delete</button>
 </mat-menu>
 ...
```
jika berhasil, maka hasilnya akan seperti ini. Menarik perhatian para kawula muda tentunya

<img width="608" alt="24" src="https://user-images.githubusercontent.com/62320260/79224383-2ed9d780-7e85-11ea-9e42-6be6c1fdc5ab.PNG">

### Membuat Dialog Konfirmasi Hapus Data

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.

Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
```
ng g c dialog-konfirmasi
```
<img width="805" alt="25" src="https://user-images.githubusercontent.com/62320260/79224386-2f726e00-7e85-11ea-9ee9-69bb1af590b0.PNG">

Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.

<img width="721" alt="26" src="https://user-images.githubusercontent.com/62320260/79224393-3305f500-7e85-11ea-9c4f-531c2e217ff7.PNG">

Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
```
...
 import {DialogKonfirmasiComponent} from './dialog-konfirmasi/dialog-konfirmasi.component';
 .
 .
 ...
 konfirmasiHapus()
 {
		const dialogRef = this.dialog.open(DialogKonfirmasiComponent, {
			width: '450px',      
		});
		dialogRef.afterClosed().subscribe(result => {
			if(result == true)
			{
				console.log('Menghapus data');
			}
		});
 }
 ...
```
kode yang sudah disesuaikan dengan sebelumnya.

<img width="677" alt="27" src="https://user-images.githubusercontent.com/62320260/79224396-34372200-7e85-11ea-9b5a-17981b588bde.PNG">

Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
```
<div mat-dialog-content>   
<p>Apakah Anda yakin akan menghapus data?</p>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="warn" (click)="konfirmasi()">Ya, hapus!</button>
</mat-dialog-actions>
```
Kodenya akan seperti ini.

<img width="718" alt="28" src="https://user-images.githubusercontent.com/62320260/79224398-34cfb880-7e85-11ea-8cf7-7133dc247e21.PNG">

Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
```
...
 import { MatDialogRef} from '@angular/material/dialog';
 .
 .
 .
 konfirmasi()
  {
    	this.dialogRef.close(true);
  }
```
contoh kodenya seperti berikut ini,

<img width="720" alt="29" src="https://user-images.githubusercontent.com/62320260/79224400-34cfb880-7e85-11ea-96c8-fb775010a726.PNG">

Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar, seperti gambar dibawah ini.

<img width="960" alt="30" src="https://user-images.githubusercontent.com/62320260/79224404-35684f00-7e85-11ea-905a-355a5bebd7ec.PNG">

### Membuat Dialog Edit Data

Dialog edit data para prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit/memperbarui data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.

### Komunikasi Angular dengan Server
Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.

Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.

### Membuat API menggunakan Codeigniter
Pada tahap ini saya asumsikan Anda sudah memiliki Apache web service. Jika aplikasi tersebut belum terpasang pada perangkat Anda maka Anda dapat menggunakan aplikasi XAMPP yang dapat membantu Anda membuat web service dengan mudah. Bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/ jika membutuhkan.
Saat menginstall xampp beberapa kali saya menghadapi error, namun saya terus berpikir sampai menemukan solvednya yaitu sebelum menginstall atur terlebih dahulu uacnya seperti dibawah ini.

<img width="681" alt="uac" src="https://user-images.githubusercontent.com/62320260/79306865-25ea1400-7f20-11ea-8eaa-f0ff8f18ef3a.PNG">

Namun, tidak sampai disitu saja, error terus saja menghampiri, kali ini saat membuka xampp control panel keluar sebuah warning bertuliskan 
```
Error:Cannot create file "C:\xampp\xampp-control.ini". Access denied. 
```
setelah itu saya mencari di stackoverflow dan ternyata solusinya adalah menjalankan xampp control panel dengan `run as administrator`. panjang umur para founder https://stackoverflow.com

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)

#### Instalasi Codeigniter
Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.

Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
Isi folder rest-api seperti berikut ini

<img width="678" alt="rest" src="https://user-images.githubusercontent.com/62320260/79307609-5e3e2200-7f21-11ea-925b-402532716e38.PNG">

isi folder htdocs setelah diisi oleh rest-api

<img width="461" alt="htdocs" src="https://user-images.githubusercontent.com/62320260/79307842-bf65f580-7f21-11ea-9cd0-2ae9d1d1e97a.PNG">

### Mengatur Koneksi HTTP Angular
Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
```
...
import { HttpClientModule } from '@angular/common/http';
.
.
.
@NgModule({
  declarations: [
    AppComponent,
    TambahAlamatComponent,
    DetailAlamatComponent,
    DialogKonfirmasiComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    HttpClientModule, //tambahan modul baru
    ...
  ],
  providers: [],
  bootstrap: [AppComponent],
  entryComponents:[
    TambahAlamatComponent,
    DetailAlamatComponent,
    DialogKonfirmasiComponent
  ]
})
export class AppModule { }
```
kodenya akan seperti ini

<img width="604" alt="http" src="https://user-images.githubusercontent.com/62320260/79308761-66975c80-7f23-11ea-82a6-8201c07f004b.PNG">

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
```
ng g service api
```
<img width="830" alt="31" src="https://user-images.githubusercontent.com/62320260/79224406-3600e580-7e85-11ea-90c0-82ef39ae1541.PNG">

erintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts
```
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
@Injectable({
  providedIn: 'root'
})
export class ApiService {

  constructor(private http: HttpClient) { }
}
```
Selanjutnya adalah membuat fungsi pada api.service.ts. Perhatikan kode berikut:
```
...
  export class ApiService {
  constructor(private http: HttpClient) { }
  apiUrl:any='http://localhost/rest-api/index.php/api/';
  status()
  {
      return this.http.get(this.apiUrl+'status');
  }
  }
```
Kode pada api.service.ts akan seperti ini

<img width="715" alt="api" src="https://user-images.githubusercontent.com/62320260/79309403-6f3c6280-7f24-11ea-9d3d-bd653635d08a.PNG">

Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
```
...
 import {ApiService} from './api.service'; //kode tambahan
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
    public dialog:MatDialog,
    public api:ApiService
    )
  {
    this.getData(); //kode tambahan
  } 
    //mengambil data pada server (kode tambahan)
	getData()
	{
		this.api.status().subscribe(res=>{
			console.log(res);
		})
	}
  .
  .
  .
 }
```
dengan beberapa penyesuaian maka kode akan seperti berikut ini, ada sedikit perbedaan karena ada kode yang berguna untuk mengirimkan data item ke komponen dialog detail data.

<img width="710" alt="app" src="https://user-images.githubusercontent.com/62320260/79309662-d8bc7100-7f24-11ea-9b11-159848448426.PNG">

Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan preview pada status akan berbunyi "OK"

### Menampilkan Data Server
Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Ikuti langkah berikut.
#### Menyediakan Data pada API

Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.

<img width="959" alt="php" src="https://user-images.githubusercontent.com/62320260/79310338-f6d6a100-7f25-11ea-9fc7-cb1de1421efd.PNG">

Buatlah data sample dengan mengeksekusi kode sql berikut ini:
```
INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');
```
Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
```
$db['default'] = array(
	'dsn'	=> '',
	'hostname' => 'localhost',
	'username' => 'root',
	'password' => '',
	'database' => 'buku_alamat',
	'dbdriver' => 'mysqli',
	'dbprefix' => '',
	'pconnect' => FALSE,
	'db_debug' => (ENVIRONMENT !== 'production'),
	'cache_on' => FALSE,
	'cachedir' => '',
	'char_set' => 'utf8',
	'dbcollat' => 'utf8_general_ci',
	'swap_pre' => '',
	'encrypt' => FALSE,
	'compress' => FALSE,
	'stricton' => FALSE,
	'failover' => array(),
	'save_queries' => TRUE
);
```
penyesuaian kodenya seperti ini

<img width="711" alt="mbuh" src="https://user-images.githubusercontent.com/62320260/79310655-80866e80-7f26-11ea-9c37-e6c7d3ab9939.PNG">

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
```
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
class Api extends BD_Controller {
    function __construct()
    {
        parent::__construct();
        header("Access-Control-Allow-Origin: *");
        $this->methods['users_get']['limit'] = 500; // 500 requests per hour per user/key
        $this->methods['users_post']['limit'] = 100; // 100 requests per hour per user/key
        $this->methods['users_delete']['limit'] = 50; // 50 requests per hour per user/key        
        $this->load->helper(array('form', 'url'));        
        date_default_timezone_set('Asia/Jakarta');
    }
    publick function status_get()
    {
    		$this->response('OK',200);
    }
	public function data_get()
	{
		//mengambil tabel alamat pada database buku_alamat
		$data=$this->db->get('alamat');		
		$this->response($data->result(),200);
	}
	public function data_post()
	{
		$data=$this->post();
		$result=$this->db->insert('alamat',$data);
		$this->response($result,200);
	}
	public function data_put()
	{
		$data=$this->put();
		$id=$this->uri->segment(3);
		$this->db->where('id',$id);
		$result=$this->db->update('alamat',$data);
		$this->response($result,200);
	}
	public function data_delete()
	{
		$id=$this->uri->segment(3);
		$this->db->where('id',$id);
		$result=$this->db->delete('alamat');
		$this->response($result,200);
	}	
}
```
Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.

#### Menampilkan Data pada Aplikasi Angular
Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:

Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:
```
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders } from '@angular/common/http';
@Injectable({
  providedIn: 'root'
})
export class ApiService {
  apiUrl:any='http://localhost/rest-api/index.php/api/';
  constructor(private http: HttpClient) { }
  status()
  {
      return this.http.get(this.apiUrl+'status');
  }
  baca()
  {
    return this.http.get(this.apiUrl+'data');
  }  
}
```
kodenya akan menjadi seperti ini

<img width="699" alt="api2" src="https://user-images.githubusercontent.com/62320260/79311220-4d90aa80-7f27-11ea-984a-8a8a0f5b3638.PNG">

kedua, Update file app.component.ts. yang sebelumnya seperti ini:
```
//Sebelum
  getData()
  {
    this.api.status().subscribe(res=>{
      console.log(res);
    })
  }
```
diganti menjadi
```
//ganti menjadi
  dataAlamat:any=[];
  getData()
  {
    this.api.baca().subscribe(res=>{
      this.dataAlamat=res;
    })
  }
```
Ketiga, update file app.component.html sehingga seperti pada kode berikut:
```
 .
 .
 ...
  <mat-list>
        <mat-list-item *ngFor="let item of dataAlamat">
          <img matListAvatar src="assets/avatar.png" alt="...">
          <h3 matLine> {{item.nama}} </h3>
          <p matLine>
          {{item.kota}}           
          </p>
          <p matLine>
            {{item.email}}
          </p>
          <button mat-icon-button [matMenuTriggerFor]="menu">
            <mat-icon>more_vert</mat-icon>
          </button>
          <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item (click)="konfirmasiHapus()">Delete</button>
          </mat-menu>
        </mat-list-item>
      </mat-list>
 ...
```
kode akan seperti dibawah ini, (item) akan ditambahkan pada langkah selanjutnya

<img width="707" alt="app compo" src="https://user-images.githubusercontent.com/62320260/79312031-82e9c800-7f28-11ea-8e93-e39cf57ab42f.PNG">

Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

<img width="960" alt="ganteng" src="https://user-images.githubusercontent.com/62320260/79312303-e96ee600-7f28-11ea-9552-aa61e1567c43.PNG">

### Menambahkan Data Baru
Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Ikuti langkah berikut:

Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
```
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders } from '@angular/common/http';
@Injectable({
  providedIn: 'root'
})
export class ApiService {
  apiUrl:any='http://localhost/rest-api/index.php/api/';
  constructor(private http: HttpClient) { }
  status()
  {
      return this.http.get(this.apiUrl+'status');
  }
  baca()
  {
    return this.http.get(this.apiUrl+'data');
  }
  simpan(data)
  {
    return this.http.post(this.apiUrl+'data',data);
  }  
}
```
Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

<img width="699" alt="api2" src="https://user-images.githubusercontent.com/62320260/79314172-9d717080-7f2b-11ea-9179-51b8d1eb1a3e.PNG">

Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
```
import { Component, OnInit } from '@angular/core';
import { MatDialogRef} from '@angular/material/dialog';
import {ApiService} from '../api.service';
@Component({
  selector: 'app-tambah-alamat',
  templateUrl: './tambah-alamat.component.html',
  styleUrls: ['./tambah-alamat.component.css']
})
export class TambahAlamatComponent implements OnInit {
  constructor(public api:ApiService, public dialogRef:MatDialogRef<TambahAlamatComponent>) { }
  data:any={};
  ngOnInit() {}  
  simpan(data)
  {
    this.api.simpan(data).subscribe(res=>{
      this.dialogRef.close(true);
    })
  }
}
```
ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).

Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
```
<h3 mat-dialog-title>Tambah Alamat Baru</h3>
<div mat-dialog-content>      
   <mat-form-field style="width: 100%;">
        <mat-label>Nama</mat-label>
        <input matInput  [(ngModel)]="data.nama">
    </mat-form-field>
    <mat-form-field style="width: 100%;">
        <mat-label>Alamat</mat-label>
        <input matInput [(ngModel)]="data.alamat">
    </mat-form-field>
    <mat-form-field style="width: 100%;">
        <mat-label>Kota</mat-label>
        <input matInput [(ngModel)]="data.kota">
    </mat-form-field>
    <mat-form-field style="width: 100%;">
        <mat-label>Propinsi</mat-label>
        <input matInput [(ngModel)]="data.propinsi">
    </mat-form-field>
    <mat-form-field style="width: 100%;">
        <mat-label>Kode Pos</mat-label>
        <input matInput [(ngModel)]="data.kodepos">
    </mat-form-field>
    <mat-form-field style="width: 100%;">
        <mat-label>Nomer HP</mat-label>
        <input matInput [(ngModel)]="data.hp">
    </mat-form-field>
    <mat-form-field style="width: 100%;">
        <mat-label>Email</mat-label>
        <input matInput [(ngModel)]="data.email">
    </mat-form-field>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="primary"  (click)="simpan(data)">Simpan</button>
  </mat-dialog-actions>
```
maka kodenya akan seperti ini

<img width="710" alt="tambah" src="https://user-images.githubusercontent.com/62320260/79314623-1cff3f80-7f2c-11ea-832e-74aa1eb0decd.PNG">

Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).

Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).

Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
```
 ...
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
...
.
.
.
@NgModule({
  ...
  imports: [
    ...
    FormsModule,
    ...
  ],
  ...
})
export class AppModule { }
```
kodenya akan seperti ini

<img width="714" alt="form" src="https://user-images.githubusercontent.com/62320260/79315075-c1818180-7f2c-11ea-8998-156ef904682b.PNG">

#### Membuat List Daftar Alamat Otomatis Diperbarui
Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:
```
...
 buatAlamat()
  {
    const dialogRef = this.dialog.open(TambahAlamatComponent, {
      width: '450px',      
    });
    dialogRef.afterClosed().subscribe(result => {
      this.getData(); // data diambil lagi dari server saat dialog tertutup
    });
  }
 ...
```
seperti ini nanti kodenya.

<img width="560" alt="buat" src="https://user-images.githubusercontent.com/62320260/79315436-2210be80-7f2d-11ea-89a4-5774508054c1.PNG">

### Menampilkan Data
Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:

Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
```
...
 <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat(item)">Detail</button>
            <button mat-menu-item (click)="editAlamat(item)">Edit</button>
            <button mat-menu-item (click)="konfirmasiHapus(item)">Delete</button>
 </mat-menu>
 ...
```
pada dibawah ini ada kode yang ketambahan .id, nanti akan dijelaskan di langkah berikutnya

<img width="707" alt="html" src="https://user-images.githubusercontent.com/62320260/79317369-d875a300-7f2f-11ea-8af3-e879f07c631f.PNG">

Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).

Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:
```
detailAlamat(item)
  {
    const dialogRef = this.dialog.open(DetailAlamatComponent, {
      width: '450px',
      data:item // tambahan kode
    });
    dialogRef.afterClosed().subscribe(result => {
      console.log('The dialog was closed');     
    });
  }
```
Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.

Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
```
import { Component, OnInit, Inject } from '@angular/core';
import {MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
@Component({
  selector: 'app-detail-alamat',
  templateUrl: './detail-alamat.component.html',
  styleUrls: ['./detail-alamat.component.css'],  
})
export class DetailAlamatComponent implements OnInit {
  constructor(
    public dialogRef:MatDialogRef<DetailAlamatComponent>,
    @Inject(MAT_DIALOG_DATA) public data :any
  ) {}
  ngOnInit() {
  }
}
```
maka kodenya akan seperti ini

<img width="710" alt="app" src="https://user-images.githubusercontent.com/62320260/79309662-d8bc7100-7f24-11ea-9b11-159848448426.PNG">

Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.

Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
```
<h3 mat-dialog-title>{{data.nama}}</h3>
<div mat-dialog-content>
<mat-list>
    <h3 matSubheader>Detail Alamat</h3>
    <mat-list-item>
        <mat-icon matListIcon>call</mat-icon>
        <h3 mat-line>{{data.hp}}</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>email</mat-icon>
        <h3 mat-line>{{data.email}}</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>place</mat-icon>
        <h3 mat-line>{{data.alamat}}</h3>
        <p mat-line>{{data.kota}}</p>
        <p mat-line>{{data.propinsi}}</p>
        <mat-divider></mat-divider>
    </mat-list-item>
</mat-list>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Tutup</button>
  </mat-dialog-actions>
```
{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

<img width="707" alt="html" src="https://user-images.githubusercontent.com/62320260/79317369-d875a300-7f2f-11ea-8af3-e879f07c631f.PNG">

### Memperbarui Data
Sebelumnya untuk menghindari kesalahan, cek terlebih dahulu pada api.service apakah sudah ada fungsi ubah, jika belum tambahkan terlebih dahulu ketimbang error terus seperti saya. fungsi ini tidak ada pada modul.
```
ubah(data)
  {
    return this.http.put(this.apiUrl+'data/' + data.id ,data);
  }
```
Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:

Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
```
<mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat(item)">Detail</button>
            <button mat-menu-item (click)="editAlamat(item)">Edit</button>
            <button mat-menu-item (click)="konfirmasiHapus()">Delete</button>
 </mat-menu>
```
hasil screenshot bisa dilihat di langkah sebelumnya.

Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
```
editAlamat(data)
  {
    const dialogRef = this.dialog.open(TambahAlamatComponent, {
      width: '450px',
      data:data
    });
    dialogRef.afterClosed().subscribe(result => {
      this.getData();    
    });
  }
```
maka kodenya akan seperti ini

<img width="667" alt="edit" src="https://user-images.githubusercontent.com/62320260/79322085-87b57880-7f36-11ea-91ea-88bf12e8ee5d.PNG">

Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.

Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
```
import { Component, OnInit, Inject } from '@angular/core';
import { MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
import {ApiService} from '../api.service';
@Component({
  selector: 'app-tambah-alamat',
  templateUrl: './tambah-alamat.component.html',
  styleUrls: ['./tambah-alamat.component.css']
})
export class TambahAlamatComponent implements OnInit {
  data:any={};
  constructor(
    public api:ApiService, 
    public dialogRef:MatDialogRef<TambahAlamatComponent>,
    @Inject(MAT_DIALOG_DATA) public itemData:any
    )
    {
      if(itemData != null)
      {
        this.data=itemData;
      }
    }  
  ngOnInit() {}  
  simpan(data)
  {
    if(data.id == undefined)
    {
      this.api.simpan(data).subscribe(res=>{
        this.dialogRef.close(true);
      });
    }else{
      this.api.ubah(data,data.id).subscribe(res=>{
        this.dialogRef.close(true);
      })
    }
  }
}
```
maka akan seperti ini kodenya:

<img width="704" alt="edit2" src="https://user-images.githubusercontent.com/62320260/79322313-da8f3000-7f36-11ea-94a5-ce928166170b.PNG">

Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:
```
buatAlamat()
  {
    const dialogRef = this.dialog.open(TambahAlamatComponent, {
      width: '450px',
      data:null
    });
    dialogRef.afterClosed().subscribe(result => {
      this.getData();
    });
  }
```
Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.

### Menghapus Data
Sebelumnya untuk menghindari kesalahan, cek terlebih dahulu pada api.service apakah sudah ada fungsi ubah, jika belum tambahkan terlebih dahulu ketimbang error terus seperti saya. fungsi ini tidak ada pada modul.
```
hapus(id)
  {
    return this.http.delete(this.apiUrl+'data/' + id);
  }
```
Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
```
konfirmasiHapus(id)
  {
    const dialogRef = this.dialog.open(DialogKonfirmasiComponent, {
      width: '450px',      
    });
    dialogRef.afterClosed().subscribe(result => {
      if(result == true)
      {
        console.log('Menghapus data');
        this.api.hapus(id).subscribe(res=>{
          this.getData();
        })
      }   
    });
  }
```
Maka kodenya akan seperti ini.

<img width="714" alt="apus" src="https://user-images.githubusercontent.com/62320260/79322693-61440d00-7f37-11ea-9deb-d64c1a3fab3c.PNG">

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data, dilangkah sebelumnya sudah ada contoh html yang ada terdapat parameter id, itu berguna untuk memanggil menghapus data.

<img width="707" alt="html" src="https://user-images.githubusercontent.com/62320260/79317369-d875a300-7f2f-11ea-8af3-e879f07c631f.PNG">

### Mendistribusikan Aplikasi ke Website
Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
```
ng build --base-href ./
```
prosesnya seperti ini

<img width="810" alt="33" src="https://user-images.githubusercontent.com/62320260/79224416-3ac59980-7e85-11ea-8ab7-8bc60135cc49.PNG">

maka akan terbentuk folder baru pada folder project yang isinya seperti berikut

<img width="750" alt="dist" src="https://user-images.githubusercontent.com/62320260/79323340-46be6380-7f38-11ea-83b5-5a808030b912.PNG">

ile-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.

hasil dari localhost/buku-alamat, indah sekali bukan?

<img width="959" alt="local" src="https://user-images.githubusercontent.com/62320260/79325550-8c306000-7f3b-11ea-9908-4b53cc0107ea.PNG">

### Unggah ke Repository Github

Jika aplikasi sudah berhasil melakukan fungsi CRUD dan sudah di distribusikan ke website, maka langkah selanjutnya adalah mengunggah ke github dengan membuat repository baru, jika sudah membuat repository baru, kemudian push file-file buku-alamat melalui gitbash seperti praktikum yang lalu.Di halaman awal repository baru akan ada perintah-perintah untuk mempush

<img width="949" alt="git" src="https://user-images.githubusercontent.com/62320260/79331060-c81bf300-7f44-11ea-8a28-708c1a502ccf.PNG">

berikut proses push melalui gitbash

<img width="732" alt="gitbash" src="https://user-images.githubusercontent.com/62320260/79331065-c94d2000-7f44-11ea-8fdf-3661a281a7b1.PNG">

jika sudah berhasil, maka anda bisa melakukan modifikasi/push langsung ke repository yang baru melalui visual studio code

### Tentang Penulis
> Wiki ini ditulis oleh Gallang Sadewa, beberapa langkah yang disertai dengan screenshot ada yang sedikit berbeda karena ada penyesuaian agar tidak terjadi error

> Made with love by [@gallangsdw](https://www.instagram.com/gallangsdw/)