## Helper function 
berguna untuk mendebug variable, helper ini sangat bermanfaat untuk project skala besar maupun kecil. Dan hasil yang dihasilkan merepresentasikan data tersebut

### dd($var)
```php
$mahasiswa = [
  "nama" => "lintang",
  "status" => "mahasiswa",
  "pendidikan" => [
    "sd" => "kurmosari",
    "smp" => "domsav",
    "sma" => "sma3",
    "universitas" => "unika"
  ],
  "tinggi" => 170
];
dd($mahasiswa);
```
Akan menghasilkan output sebagai berikut
```
array:4 [▼
  "nama" => "lintang"
  "status" => "mahasiswa"
  "pendidikan" => array:4 [▼
    "sd" => "kurmosari"
    "smp" => "domsav"
    "sma" => "sma3"
    "universitas" => "unika"
  ]
  "tinggi" => 170
]
```