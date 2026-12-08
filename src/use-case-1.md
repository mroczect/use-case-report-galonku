# Use Case 1 - Login

## Identifikasi

| Atribut           | Deskripsi                                                                              |
| :---------------- | :------------------------------------------------------------------------------------- |
| **Nomor**         | UC-001                                                                                 |
| **Nama**          | Login                                                                                  |
| **Deskripsi**     | Rumah tangga (Konsumen), Agent, atau Admin masuk ke sistem menggunakan akun terdaftar. |
| **Aktor**         | Konsumen, Agent, Admin                                                                 |
| **Kondisi Awal**  | Pengguna memiliki akun terdaftar dan belum login.                                      |
| **Kondisi Akhir** | Pengguna berhasil masuk dan menu ditampilkan sesuai role.                              |

## Skenario Utama (Basic Flow)

1. Pengguna memasukkan email/no_hp & kata sandi.
2. Sistem memvalidasi kredensial pengguna.
3. Pengguna menekan tombol "Masuk".
4. Sistem membuat sesi login dan menampilkan menu sesuai role (Konsumen/Agent/Admin).

## Skenario Alternatif (Alternative Flow)

- **A1. Kredensial salah** _(dari langkah 2)_
  - **A1.1** Sistem menampilkan pesan error: _"Email/No HP atau kata sandi salah"_.
  - **A1.2** Pengguna mengulang input, lalu kembali ke langkah 1.

- **A2. Akun tidak ditemukan** _(dari langkah 2)_
  - **A2.1** Sistem menampilkan pesan error: _"Akun tidak ditemukan"_.

---

oke sekarang kita buktikan semuanya

## Bukti Login Sebagai Beberapa Role

### Halaman Login

![halaman login](img/halaman-login.png)

---

### Konsumen


![demo_user_login](img/demo-user-login.png)

![demo_user_after_login](img/demo-user-after-login.png)

---

### Agent

![Demo Agent](image.png)

![Demo Agent After login](image_1.png)

---
### Admin

![Demo Admin](image_3.png)

![Demo Admin After Login](image_4.png)

---

oke jadi dari 3 role itu fix bisa login ygs

---

oke trsu sekarnag kita mau tetsing bagian skenario alternaitf

### Kredensial Salah
![Kredensial Salah](image_5.png)

ini credential slah amsih salah ygy, ajdi fiks ssue nya di [#6](https://github.com/abielloktaa/PBL/issues/6) 


## AKun tidak di temukan

nah ajdi codenya itu anenha ginsi

![ss](image_6.png)

di formtla laproan ada statemt ini

tapi di relanya ga ada jadi aku ga tau mana yang di prootirastkan apakah yang di format laporan atau yang di repo

tolong baca juga di [#7](https://github.com/abielloktaa/PBL/issues/7) soalnay ini di bahas disana

oke mungkin gitu aja