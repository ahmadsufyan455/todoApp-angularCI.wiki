Howdy, pada kesempatan yang baik ini saya akan membuat sebuah dokumentasi mengenai pembuatan web app menggunakan angular + codeiginter 4 yang di dalamnya memuat operasi CRUD.

Sebagai sampel project, disini saya akan membuatnya dengan tema **todoApp**. Halaman yang akan dibuat adalah login dan todo, jadi user akan login terlebih dahulu dengan username dan password yang sudah ditentukan kemudian baru bisa masuk dan mengakses crud todoApp.

Saya sudah memecah project ini menjadi beberapa bagian supaya lebih mudah untuk dikerjakan:
* Membuat front end (angular)
* Membuat back end (codeigniter)
* Integrasi front end dan back end

Oke let's code...

# Bagian 1 membuat front end

Untuk membuat front end kita mulai dari membuat beberapa halaman/component pada angular kemudian membuat tampilan atau UI desainnya.

### 1. Membuat component login dan todo

Komponen yang kita buat ini digunakan sebagai halaman utama aplikasi, untuk membuatnya masuk ke folder project, kemudian ketikkan perintah berikut:

```
ng g c login
ng g c todo
```

Maka akan tercipta dua buah folder untuk komponen login dan todo.

![todo](https://lh3.googleusercontent.com/1ws5uwZKS0YhHqjfG0US1Q5_7G8h19ZwsufLRBWaXHa_Kbu9qF3MJEAlBHelfMMMtItcBHQ4dT_MqyXpPkWliXI7E3lYCfm5CwvC4RidTVTfYrzMOj01zw5RaU31jIgOwmKkA9RIWyQPm6M2BokuYfmzV4f38gaKIR9dkDfXbhFerqG96tjneuXmtXmt9nG5U6natI0f-m8lfd3fwXLvVxH4vFJk7KYiXxq4UHEaBDWngdimUDIDwn0tOWyZuua4dalIStozn0MlKxP8ZfLYov9MwmqI7W2PMCDQLYF9CP4tFkrcnhGdVLBTkHdN8p3ez-mdTBzN--oP2M9GEa15RUJVIccSf_4basygyfayM0ih4yVsan34sE1yphjCmr_NJdoV6jLemPBAaxLJRiaJNsXWRK8Za0xtKGptSWAkRlnBUvHW5vZlw2i8dq6dIGiS1QjxuOfW8q0Hj5akPtCT9zeK6QIStw8_WYZCq5LSDLnsddDoXAMX7IHXiS-F7DDhFAuoW7pP2UksPdW6FrlJXPtJpT_61SyiwAOo3rHjIBiRrKYLjhOcrWnI8TFZqTd6xK4SUOvvhlRPVz1f-9gJxOoVa_sH0KwVDViyjQgI0Ji1oqYJKVCpu9c8wcDfvu6VSzTvT-8AbHg75C4VAVfcH4_ajWbKpuXOtbW3KRfhciMa2as9T1VPyalzoPXb7w=w229-h111-no?authuser=0)

![todo](https://lh3.googleusercontent.com/ycE8Rqn6e3kd4Vj3UkC_PE24WGodflnMTTZ1ARbEWvt_KeWKLCexbCMdd6ok-EQzTfhHKHZI85VpIrsYo-BPPHgnImcop3romilUfZBAcWuyYFFe9BuOPe_W7zjbsROYesQo9NGfUsrGaiWI1p1FPH8WfY5P7fDcFMTBcS0JaZUHzxG87t_gMkhZc2SzMwV0xvxhrOhzm4YrAiPofs91bwyUlsCp1udB5G1tldlLs98DkTLeK13Sv8pC2QqVYGewfaY2LqfgDHW_NDR0EbtOdCc-IUI8fmqUAu45gwih0j3Vdti152eBRgLRoNh7ZbSM4b6gslrJ39LKcTQUdWfLYKgAMy8wf2zkNYHPEBJSQfOvSzgFRE6VYFo-oPBtzWXVdTzVLprfAY0zxHDak6ieHPLYvCGwes1Qf8PyFZ3G5fJFosaXDHmUed5VqOb-aslg_gYPVTmPH3Xk0D9xGDFHXq6cPdJ_M2g2lMrqBnksdtEMsLW91Q3RJko52Q9-XlZjRRV83J_9BDXo8ARDHSZLW-dibXytIlT8DRlNd8lXiASKpiQJO30qFNCSdDbUI1VVjZP-WhZ0pAqUwspo2wPnWiYwZxLSWYDo7YOJjraLAY5xrtASD9fkVfGSwM0D2gRsuZ0GlfmpzPQidNygyzdvpaKoh0o-yxxxNc5S0fqKzpti6pMibKjEoIRwpUyRRA=w242-h108-no?authuser=0)

### 2. Menginstall material desain

Untuk membuat tampilan dari aplikasi, disini saya menggunakan material desain dari google. Untuk menggunakannya kita perlu menginstallnya dulu dengan perintah berikut.

```
ng add @angular/material
```

Kemudian buat folder `material` di dalam folder `app`, lalu di folder material tersebut kita buat sebuah file dengan nama `material.ts` untuk memasukkan beberapa komponen material angular, sesuaikan menjadi seperti ini.

```typescript
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatButtonModule } from '@angular/material/button';
import { MatInputModule } from '@angular/material/input';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatRadioModule } from '@angular/material/radio';
import { MatSelectModule } from '@angular/material/select';
import { MatSliderModule } from '@angular/material/slider';
import { MatSlideToggleModule } from '@angular/material/slide-toggle';
import { MatMenuModule } from '@angular/material/menu';
import { MatSidenavModule } from '@angular/material/sidenav';
import { MatToolbarModule } from '@angular/material/toolbar';
import { MatListModule } from '@angular/material/list';
import { MatGridListModule } from '@angular/material/grid-list';
import { MatCardModule } from '@angular/material/card';
import { MatStepperModule } from '@angular/material/stepper';
import { MatTabsModule } from '@angular/material/tabs';
import { MatExpansionModule } from '@angular/material/expansion';
import { MatButtonToggleModule } from '@angular/material/button-toggle';
import { MatChipsModule } from '@angular/material/chips';
import { MatIconModule } from '@angular/material/icon';
import { MatProgressSpinnerModule } from '@angular/material/progress-spinner';
import { MatProgressBarModule } from '@angular/material/progress-bar';
import { MatDialogModule } from '@angular/material/dialog';
import { MatTooltipModule } from '@angular/material/tooltip';
import { MatSnackBarModule } from '@angular/material/snack-bar';
import { MatTableModule } from '@angular/material/table';
import { MatSortModule } from '@angular/material/sort';
import { MatPaginatorModule } from '@angular/material/paginator';

export const MaterialDesign = [
   MatCheckboxModule,
   MatCheckboxModule,
   MatButtonModule,
   MatInputModule,
   MatAutocompleteModule,
   MatDatepickerModule,
   MatFormFieldModule,
   MatRadioModule,
   MatSelectModule,
   MatSliderModule,
   MatSlideToggleModule,
   MatMenuModule,
   MatSidenavModule,
   MatToolbarModule,
   MatListModule,
   MatGridListModule,
   MatCardModule,
   MatStepperModule,
   MatTabsModule,
   MatExpansionModule,
   MatButtonToggleModule,
   MatChipsModule,
   MatIconModule,
   MatProgressSpinnerModule,
   MatProgressBarModule,
   MatDialogModule,
   MatTooltipModule,
   MatSnackBarModule,
   MatTableModule,
   MatSortModule,
   MatPaginatorModule
]
```

Kemudian buka `app.module.ts` dan tambahkan module material desain yang sudah kita buat.

```typescript
...
...

// angular material design
import { MaterialDesign } from './material/material';

import { LoginComponent } from './login/login.component';
import { TodoComponent } from './todo/todo.component';

@NgModule({
  declarations: [
    AppComponent,
    LoginComponent,
    TodoComponent,
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MaterialDesign,
  ],

..
..
```

Selengkapnya tentang material desain angular bisa dibaca di dokumentasi resminya https://material.angular.io/

Untuk penggunaan material pada angular sendiri pernah saya dokumentasikan di video [Cara Menggunakan Material Desain Pada Angular](https://www.youtube.com/watch?v=V1vzSoB7GLY&t)

### 3. Mengatur routing

Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya.

Buka `app-routing.module.ts` kemudian import `LoginComponent` dan `TodoComponent` lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.

```typescript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { LoginComponent } from './login/login.component'
import { TodoComponent } from './todo/todo.component'


const routes: Routes = [
  {
    path: 'login',
    component: LoginComponent
  },
  {
    path: '',
    redirectTo: 'login',
    pathMatch: 'full'
  },
  {
    path: 'todo',
    component: TodoComponent
  }
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

Jadi ketika path nya kosong misal localhost, maka akan redirect otomatis ke localhost/login.

### 4. Membuat desain UI halaman utama

Nah, dibagian ini saya akan membuat desain tampilan untuk halaman utama, login, dan juga todo.

Pertama buka `app.component.html` hapus semua kode yang ada kemudian tambahkan sebuah toolbar.

```html
<mat-toolbar>
  <span>{{title}}</span>
</mat-toolbar>

<router-outlet></router-outlet>
```

`router-outlet` kita gunakan untuk menampung atau menampilkan halaman yang sudah kita routing.

Lanjut ke file `login.component.html` kita akan membuat tampilan form login sederhana, kodenya adalah berikut.

```html
<div class="login-form-flex">
  <mat-card>
    <mat-form-field>
      <mat-label>Username</mat-label>
      <input matInput [(ngModel)]="data.username">
    </mat-form-field>
    <mat-form-field>
      <mat-label>Password</mat-label>
      <input type="password" matInput [(ngModel)]="data.password">
    </mat-form-field>
    <mat-card-actions>
      <div class="button-flex-container">
        <button mat-raised-button color="primary" (click)="masuk(data)">Login</button>
      </div>
    </mat-card-actions>
  </mat-card>
</div>
```

Jangan lupa tambahkan css pada `login.component.css` dengan kode css berikut.

```css
.login-form-flex {
  display: flex;
  justify-content: center;
  margin-top: 160px;
}

.button-flex-container {
  display: flex;
  width: 100%;
  justify-content: flex-end;
}

mat-card {
  width: 30%;
}

mat-form-field {
  width: 100%;
}
```

Oiya, penting jangan lupa untuk menambahkan form module ke dalam `app.module.ts` supaya bisa memproses inputan pada form.

```typescript
..
import { FormsModule } from '@angular/forms'
..
..
imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MaterialDesign,
    FormsModule
  ],
```

Selanjutnya buka file `login.component.ts` disini kita akan menambahkan data dan fungsi untuk login ke aplikasi todo, kita pakai logika if disini, dan ini kita buat sementara saja sebelum nantinya kita masuk ke bagain backend dan database, oke sesuaikan kodenya seperti ini.

```typescript
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  styleUrls: ['./login.component.css']
})
export class LoginComponent implements OnInit {

  constructor(
    public router: Router
  ) { }

  ngOnInit(): void {
  }
  data: any = {};
  masuk(data) {
    if ((data.username == 'admin') && (data.password == 'admin')) {
      this.router.navigate(['/todo']);
    }
  }
}
```

Sekarang tampilan halaman login menjadi seperti ini.

![todo](https://lh3.googleusercontent.com/UxfTrclRJIqrVviRHyFr1xLWt23NX69UsY3G70QV7iDdlxfsECj8iZ9lGWznNArxyYaI4NNXbhEuFypE54cRK0rqb8nmcPLFWJ7pUBpc8lWBFwj2SoWIbs3dL_envrzl3D_20aGpxzVcQ-OLzWdwQnQ6d44KE6TaAbIcq_ePnlgPXO1zFzOInwQWxgSEUqN9H_NEbGgFELxUOlfCd8ZIo_jP8fpcL47OdsaIXExLmOUQ73zvfEJ2y68v6CkqcvwvoMWiR62pAeQkRsmgX3rxHaAnQWUpHz4vmWrMSeXiKduqqDAlGJkzHrKQ0Lh2U1UtQNnB_0wsz4ZUl-2A-ZdbUjH3aa6THCK8elETBzh2mFj0oh1Gtsed0B7nsbnwgRxOmay7nuem8mCMSDuTXQUrNdkVze0jtDycw27SjWf0S7Ny2OfJO0-agKOngzh6EZuxeiB9bzFS3_cKYnhjrOoOyZjcPZllL0Tz_WjKptNF7mu1xwlMh2nzPUapqucPXNF7MG3Xrp--y_kfihfG7-4U6_2tZ0Xh7mH5EK2e2ttrfpYxHTWty-CPHhAb2LNWPhXU9kWP87xP69-U3KixalvCU68c_4-cpdEB-MceN_F3JWbbMOBK9kDg2HqQbg7B_egL10ckdb0DohKyYX0zVRQcWajaGKWW8xQs_sQU5_s_tjCsrapyyGYOJ9csN3SuYg=w1184-h640-no?authuser=0)

Kemudian kita lanjut mengatur tampilan halaman todo, buka `todo.component.html` kemudian tambahkan kode html berikut.

```html
<div class="container">
  <button class="btn-tambah" mat-raised-button color="primary" (click)="buatKegiatan()">Add Activities</button>
  <mat-card>
    <mat-card-header>
      <mat-card-title>To Do List</mat-card-title>
    </mat-card-header>
    <mat-card-content>
      <mat-list>
        <mat-list-item>
          <img matListAvatar src="assets/todo.png" alt="...">
          <h3 matLine> UAS Tekweb Lanjut </h3>
          <p matLine>
            <span> Membuat aplikasi menggunakan angular dan codeigniter 4 yang memuat CRUD </span>
          </p>
          <p matLine>
            <span>Deadline : 28 juli 2020</span>
          </p>
          <button class="btn-edit" mat-raised-button color="accent">Edit</button>
          <button class="btn-selesai" mat-raised-button color="warn">Done</button>
        </mat-list-item>
      </mat-list>
    </mat-card-content>
  </mat-card>
</div>
```

Jangan lupa tambahkan css pada `todo.component.css`

```css
.container {
  padding: 50px 100px 50px 100px;
}

.btn-tambah {
  margin-bottom: 20px;
}

.btn-edit {
  margin-right: 10px;
}
```

Maka hasilnya akan seperti ini

![todo](https://lh3.googleusercontent.com/fFdzdngVhiXX7vfj7zoOxTGvmS84CfMUWYogiQZ73mW3sI9yhkXbEZ_553s5YUz7U-nxVWZTpRWu6qjmsDb29QlITX4LRf2P83CG0zflISlixFXdrTrouV48rd8mlQ6-2l5Eb3etX3uc3Zqr-XhaEMmZreeDKdP_ALBpbvKiybI77fjUPXRO9ukE-QPOwpb3lr71sG6XdBDCtzkAbaeD2sdjQsISVtYzcaisJoDesX7i45GU-04QJl15dhohqF9vukeBkANzj8V2J3i-drimhgeZ04l9bgHlmQ_Btr437gYfAWJWAkEQuQRsRFKQpAzNEV-DzDFfSok3EhWVUAe9HJfDStYZsLYEOUzPE421Wu2V1xJs44jGF69yWP8VgXrBGzytcy6XbDCvATtymJEj22zVGUl3KY7llmTSbvJVcnMWBExm_y4DSV_CYT84oOEVEnHEY-Lz2vxfO_4qQ5mKTUsXdhksYThannD_4yIpfVbTaOaeiDnVRasYiTVcLG_RWiZspY4blExKrbtFZvEfU-ezabb5V54xXfZJaj6d10QrT1pB6Lpj0Mj7r68PqRMqPlvcGSx7Rw88Jty8nYQdxUChgttDOB92RGYUWqPhihNh7ZJ_APxMucULkcFtN4csb42UiHeIK9b9PeqOYtkvlAWXmK2zqPYtYcE89Tl2A963qVHlLg89MCsYLYS3dw=w1257-h640-no?authuser=0)

Selanjutnya kita akan membuat dialog untuk menambahkan data / kegiatan. Saya menggunakan komponen dialog material desain.

Sebelumnya buat dulu komponen baru untuk tambah data, ketikka perintah berikut.

```
ng g c tambah-data
```

Setelah terbentuk filenya, buka `tambah-data.component.html` dan tambahkan kode berikut untuk mengatur tampilannya.

```html
<h3 mat-dialog-title>Add New Activities</h3>
<div mat-dialog-content>
  <mat-form-field style="width: 100%;">
    <mat-label>Title</mat-label>
    <input matInput>
  </mat-form-field>

  <mat-form-field style="width: 100%;">
    <mat-label>Description</mat-label>
    <input matInput>
  </mat-form-field>

  <mat-form-field style="width: 100%;">
    <mat-label>Deadline</mat-label>
    <input matInput>
  </mat-form-field>
</div>
<mat-dialog-actions>
  <span class="spacer"></span>
  <button mat-button mat-dialog-close>Cancel</button>
  <button mat-raised-button color="primary" [mat-dialog-close]="true">Save</button>
</mat-dialog-actions>
```

Karena kita akan menampilkan dialog, maka buka `app.module.ts` dan tambahkan `entryComponents` berikut.

```typescript
entryComponents: [
    TambahDataComponent
  ]
```

Next, pada `todo.component.ts` tambahkan kode berikut.

```typescript
import { Component, OnInit } from '@angular/core';
//import modul dialog
import { MatDialog, MatDialogRef, MAT_DIALOG_DATA } from '@angular/material/dialog';
//import halaman dialog yang sudah dibuat pada tahap sebelumnya
import { TambahDataComponent } from '../tambah-data/tambah-data.component';

@Component({
  selector: 'app-todo',
  templateUrl: './todo.component.html',
  styleUrls: ['./todo.component.css']
})
export class TodoComponent implements OnInit {

  constructor(
    public dialog: MatDialog //menambahkan variabel dialog
  ) { }

  ngOnInit(): void {
  }

  //fungsi untuk menampilkan dialog penambahan alamat baru
  buatKegiatan() {
    const dialogRef = this.dialog.open(TambahDataComponent, {
      width: '450px',
    });
    dialogRef.afterClosed().subscribe(result => {
      console.log('Dialog ditutup');
    });
  }

}
```

Fungsi `buatKegiatan()` berfungsi untuk menampilkan dialog tambah-data yang sudah kita buat, sehingga tampilannya menjadi seperti ini.

![todo](https://lh3.googleusercontent.com/B3ex23EYPu_Kpi7KO82FCBqdT9fE8QwYQmrs3BwWddAyIcqmAMclGuY0fdszH5QvHGo3yka2aHlwlBWGxyiL7YzpgC4ch2tKbr-0NaPDkDd-sZ4PRgWaFQ6_WbAKjtHE93pTOklXi40jq0YD7W6aRLiom_Ji3OZaEcCyVOksLx9M9aNER5KDwb75eE3IFQh9y_TMjrkMSD-rQfGfKqc6WM3aF4AKLgGgA3PHjbivmGCqD_StBDNmWkFUAbpt9BtYxtd7ZqYbrhoJzyUKK1hU45ZKbxWmBS_yBePPanlJEXM5aSHqd5tqgcEwPFsZUJp50rDvOe5ptcN8JnCEeo5jXYJmK7XNuLzQVKqhPdEUDB3E4qRKy4omLpl-QR2XTGuLVWnispYGTdKjvGItPFJCB0HFIVp-oYabP9v9uU7jNfU4CWyg53ylYn96swbdwzguyedb-inBD7HDRkDUqIyq-XkmCyrP2iLPvXRPePVY0QG0EtLfQ9DDxRWOTly-gMCxxMfogiaaX4ZaON_cHozopj2ahRnNWzYqHTLv_50TZx1QPCzFjwlp3YkOJ4Cx8XzliiRv4U5zT2tqNHoJRAJAtHb4X_H3dXBDBIN6oeYpzvgBNpZeF450qEELu-gMqkowtch6sgUOJVnkdLkRZseKeT-U9ykfVhIYxrbgH3M5LatdLYtNCQ-jFR0Uq5NTqw=w1344-h574-no?authuser=0)