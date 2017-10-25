### Installation
Jika belum terinstall composer, maka install dulu composer di [Get Composer](https://getcomposer.org)

- Masuk ke directory project anda
- Masuk ke terminal jalankan ```composer require lintangtimur/steldb```

## Penggunaan
### Membuat file ```.env```
Buat file dengan ekstensi ```.env``` dan isi dengan format sesuai dengan contoh file .env-example

Contoh
```
DB_DRIVER="mysql"
DB_HOST="localhost"
DB_NAME="cerdas"
DB_USER="root"
DB_PASS=""
```

***
### Usage
Jangan lupa untuk require autoload.php

```php
require "vendor/autoload.php"
```
initialize code dibawah
```php
use Dotenv\Dotenv;
use Steldb\DB;

$dotenv = new Dotenv(__DIR__);
$dotenv->load();

$db = new DB;
```

***
## Method
- Select seluruh field dari table, selectAll membutuhkan 1 parameter yaitu nama table

```$db->selectAll('contohTable')->get();```

- Mengambil berapa banyak baris yang masuk

```php
$data = $db->selectAll('contohTable')->get();
$data['rowCount'];
```

- Mengambil hanya data pertama

```php
$data = $db->selectAll('contohTable')->first();
```

- Mengambil data terakhir

```php
$data = $db->selectAll('contohTable')->latest();
```

- Custom Query menggunakan RAW function
syntax untuk  ```RAW($query, array $parameter)```, jika pada table siswa ada kolom id,nama,nim maka di parameter tersebut

```php
$data = $db->RAW("select * from siswa where id >= ?", [
  "nama" => "lintang",
  "nim" => "1599"
]);
```
jika kolom terdapat autoincrement maka tidak diberikan kedalam parameter seperti diatas, dan jika ada kolom tanggal di table, maka di skip saja