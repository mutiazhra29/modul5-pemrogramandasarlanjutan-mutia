# Modul 5 - Pemrograman Dasar Lanjutan

Kumpulan contoh dan latihan Python untuk mempelajari tipe data, konversi tipe data (casting), input pengguna, koleksi data, dan penanganan error. Materi disusun sebagai program-program kecil agar setiap konsep bisa dicoba secara terpisah.

## Tujuan pembelajaran

Setelah mencoba program-program di folder ini, diharapkan Anda dapat:

- mengenali tipe data dasar: `int`, `float`, `str`, dan `bool`;
- mengubah nilai secara eksplisit menggunakan `int()`, `float()`, `str()`, dan `bool()`;
- memahami konversi tipe otomatis (implicit casting) pada operasi angka;
- membaca input pengguna dan mengonversinya sebelum dipakai dalam perhitungan;
- mengenali list, tuple, set, dan dictionary serta mengonversi data di antaranya;
- menangani kegagalan konversi menggunakan `try` dan `except`.

## Daftar materi dan berkas

| Berkas | Materi |
|---|---|
| `TipeData.py` | Contoh nilai integer, float, string, dan boolean. |
| `CastingEksplisit.py` | Mengubah string angka menjadi integer dengan `int()`. |
| `CastingImplisit.py` | Contoh Python mengubah hasil operasi integer dan float menjadi float secara otomatis. |
| `CastingInt().py` | Konversi string menjadi integer. |
| `CastingPloat().py` | Konversi string menjadi float. Nama berkas memakai ejaan `Ploat`; fungsi Python yang digunakan adalah `float()`. |
| `CastingStr().py` | Konversi integer menjadi string agar dapat digabungkan dengan teks. |
| `CastingBool().py` | Konversi integer ke boolean; nilai `0` menjadi `False`. |
| `CastingInput.py` | Membaca input, mengubahnya menjadi integer, dan menampilkan hasil. Berkas ini juga menunjukkan konversi angka ke string. |
| `KonversiList().py` | Mengubah string menjadi list karakter. |
| `KonversiTuple().py` | Mengubah list menjadi tuple. |
| `KonversiSet().py` | Mengubah list menjadi set sehingga nilai duplikat dihilangkan. |
| `KonversiDict().py` | Mengubah pasangan nilai dalam list menjadi dictionary. |
| `ErrorHandeling.py` | Menangani `ValueError` ketika teks non-numerik tidak dapat diubah menjadi integer. |
| `LatihanCasting.py` | Menghitung luas persegi panjang dari input panjang dan lebar. |
| `LatihanCasting2.py` | Membaca data pengguna, mengubah usia dan berat badan ke tipe angka, lalu menyimpannya dalam dictionary. |

## Konsep penting

### Tipe data dan variabel

Variabel adalah nama yang merujuk ke sebuah nilai. Contohnya, `umur = 20` menyimpan bilangan bulat, sedangkan `berat = 52.5` menyimpan bilangan desimal. Python mengenali tipe nilai seperti `int` (bilangan bulat), `float` (bilangan desimal), `str` (teks), dan `bool` (`True` atau `False`).

### Casting

Casting adalah proses mengubah nilai ke tipe data lain. Contohnya:

```python
int("45")       # 45
float("3.14")   # 3.14
str(100)        # "100"
bool(0)         # False
```

Teks yang diberikan ke `int()` atau `float()` harus memiliki format angka yang sesuai. Jika tidak, Python dapat memunculkan `ValueError`. Perlu diingat juga bahwa string kosong `""` bernilai `False`, sedangkan string tidak kosong seperti `"False"` bernilai `True` saat dikonversi dengan `bool()`.

Pada *implicit casting*, Python melakukan konversi secara otomatis dalam situasi tertentu. Misalnya, operasi `10 + 3.5` menghasilkan `13.5` bertipe float. Namun, Python tidak otomatis menganggap teks `"10"` sebagai angka.

### Input pengguna

Fungsi `input()` selalu menghasilkan string. Karena itu, jawaban yang akan dipakai untuk perhitungan perlu dikonversi, misalnya dengan `int(input(...))` untuk bilangan bulat atau `float(input(...))` untuk bilangan desimal.

### Koleksi data

- **List** ditulis dengan `[]`, berurutan, dan dapat diubah. List dapat berisi nilai yang sama lebih dari sekali.
- **Tuple** ditulis dengan `()`, berurutan, dan lazim dipakai untuk kumpulan nilai yang tidak perlu diubah.
- **Set** ditulis dengan `{}` atau dibuat dengan `set()`. Set menyimpan nilai unik dan tidak ditujukan untuk mempertahankan urutan seperti list.
- **Dictionary** menyimpan pasangan kunci dan nilai, misalnya `{"nama": "Mutia"}`. Nilai diakses menggunakan kuncinya, seperti `data["nama"]`.

### Penanganan error

Blok `try` menjalankan operasi yang mungkin gagal. Jika terjadi `ValueError`, blok `except ValueError` dapat menampilkan pesan yang lebih mudah dipahami. Ini berguna, misalnya, saat pengguna memasukkan teks yang bukan angka pada program yang meminta angka.

## Persiapan dan cara menjalankan

1. Pasang Python 3 dari [python.org](https://www.python.org/downloads/).
2. Buka terminal atau PowerShell pada folder proyek ini.
3. Jalankan salah satu berkas, misalnya:

   ```powershell
   python "CastingInt().py"
   ```

   Jika perintah `python` tidak tersedia, coba `py "CastingInt().py"`.
4. Untuk berkas yang menggunakan `input()`, ketik jawaban pada terminal ketika diminta.

Nama beberapa berkas mengandung tanda kurung. Mengapit nama berkas dengan tanda kutip membantu terminal membaca nama tersebut dengan benar.

Tidak ada paket pihak ketiga yang diperlukan untuk contoh-contoh dalam folder ini; program menggunakan fitur bawaan Python.

## Urutan belajar yang disarankan

1. Baca `TipeData.py`.
2. Coba `CastingInt().py`, `CastingPloat().py`, `CastingStr().py`, dan `CastingBool().py`.
3. Bandingkan `CastingEksplisit.py` dengan `CastingImplisit.py`.
4. Coba program-program `Konversi...`.
5. Jalankan `CastingInput.py` dan latihan `LatihanCasting.py` serta `LatihanCasting2.py`.
6. Pelajari `ErrorHandeling.py`, lalu coba ubah nilai input menjadi teks yang tidak valid untuk melihat penanganan error.

## Catatan latihan

Program-program ini dibuat untuk belajar dan mencoba konsep satu per satu. Pada latihan input, memasukkan teks yang tidak sesuai saat program meminta angka dapat menyebabkan `ValueError`, kecuali pada `ErrorHandeling.py` yang secara khusus menangani error tersebut. Cobalah mengubah nilai, menebak hasilnya, lalu jalankan program untuk memeriksa pemahaman.
