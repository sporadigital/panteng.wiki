### KEBUTUHAN SERVER
* PHP >= 7.2.5
* BCMath PHP Extension
* Ctype PHP Extension
* Fileinfo PHP extension
* JSON PHP Extension
* Mbstring PHP Extension
* OpenSSL PHP Extension
* PDO PHP Extension
* Tokenizer PHP Extension
* XML PHP Extension

### INSTALASI
* Upload semua file ke direktori `public_html` yang ada di hosting
* Extract file yang telah di upload
* Siapkan tabel database di hosting
* Import database (file `*.sql`) yang ada di folder `!info`

### KONFIGURASI
1. Rename file `!.env` jadi `.env`
1. Edit file `.env`. Lakukan penyesuaian untuk variabel berikut:
* `DB_DATABASE=` >> Isi dengan nama tabel database
* `DB_USERNAME=` >> Isi dengan nama pengguna database
* `DB_PASSWORD=` >> Isi dengan kata sandi database
* `DESA_NAMA="BUL4N6"` >> Ganti dengan nama desa
* `DESA_KEC="PR4MB0N"` >> Ganti dengan nama kecamatan
* `DESA_KAB="S1D04RJ0"` >> Ganti dengan nama kabupaten
 