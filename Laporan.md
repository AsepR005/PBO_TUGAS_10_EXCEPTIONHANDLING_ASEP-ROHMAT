# Laporan Praktikum Exception Handling

**Nama:** Asep Rohmat  
**NIM:** 20240040122  
**Kelas:** TI24J

# Percobaan 1

## Output

```text
Terjadi pelanggaran memory
```

## Analisis

Pada program ini terjadi error karena program mencoba mengakses indeks array yang melebihi batas. Array hanya memiliki indeks 0 sampai 4, sedangkan program mengakses indeks ke-5 sehingga muncul ArrayIndexOutOfBoundsException.

Setelah ditambahkan try-catch, error tersebut dapat ditangani sehingga program tidak langsung berhenti. Saat exception terjadi, blok catch akan dijalankan dan menampilkan pesan "Terjadi pelanggaran memory" sebagai tanda bahwa error berhasil ditangani.

# Percobaan 2

## Output

```text
Hello World
No, I mean it
Hello World
Resetting index value
```

## Analisis

Program menampilkan isi array menggunakan perulangan. Saat nilai i menjadi 3, program mencoba mengakses indeks yang tidak ada sehingga terjadi ArrayIndexOutOfBoundsException. Exception tersebut ditangkap oleh blok catch, kemudian program menampilkan pesan "Resetting index value" dan mengembalikan nilai i menjadi 0 agar program dapat melanjutkan proses tanpa berhenti karena error.

# Percobaan 3

## Output

```text
Ini Menghandle eror yang terjadi
```

## Analisis

Program melakukan operasi pembagian 10/0 sehingga terjadi ArithmeticException. Karena kode berada di dalam blok try, error tersebut ditangkap oleh blok catch sehingga program tidak berhenti. Setelah exception ditangani, program menampilkan pesan "Ini Menghandle eror yang terjadi".

# Percobaan 4

## Output

```text
Terjadi Aritmatika error
```

## Analisis

Program pertama kali menjalankan operasi pembagian 10/0 sehingga terjadi ArithmeticException. Karena exception langsung terjadi, perintah untuk mengakses array tidak sempat dijalankan. Error tersebut ditangkap oleh blok catch yang sesuai sehingga program menampilkan pesan "Terjadi Aritmatika error" dan tidak berhenti secara tiba-tiba.

# Percobaan 5

## Output

```text
Pesan error:
/ by zero
Info stack erase
java.lang.ArithmeticException: / by zero
    ...
```

## Analisis

Program melakukan pembagian 10/0 sehingga terjadi ArithmeticException. Exception tersebut ditangkap oleh blok catch yang sesuai. Method getMessage() menampilkan penyebab error yaitu "/ by zero", sedangkan printStackTrace() menampilkan informasi lokasi terjadinya error sehingga memudahkan proses debugging.

# Percobaan 6

## Output

```text
Exception in thread "main" java.lang.Error: Unresolved compilation problem:
    Unreachable code

    at ThrowExample.demo(ThrowExample.java:8)
    at ThrowExample.main(ThrowExample.java:14)
```

## Analisis

Program tidak dapat dijalankan karena terdapat error Unreachable code. Hal ini terjadi karena setelah perintah throw masih ada perintah System.out.println() yang tidak mungkin dijalankan. Akibatnya compiler menolak program dan menampilkan error tersebut. Percobaan ini menunjukkan bahwa setelah throw dijalankan, alur program langsung berpindah ke proses penanganan exception sehingga kode setelahnya tidak boleh ditulis.

# Percobaan 7

## Output

```text
Caught Exception
e.getMessage(): Here's my Exception
e.toString(): java.lang.Exception: Here's my Exception
e.printStackTrace():
java.lang.Exception: Here's my Exception
    at ThrowExample2.main(ThrowExample2.java:...)
```

## Analisis

Pada percobaan ini, exception dibuat secara manual menggunakan throw dengan pesan "Here's my Exception". Exception tersebut langsung ditangkap oleh blok catch. Method getMessage() menampilkan isi pesan error, toString() menampilkan jenis exception beserta pesannya, sedangkan printStackTrace() menampilkan detail lokasi terjadinya error sehingga memudahkan proses debugging.

# Percobaan 8

## Output

```text
Method A
Error di Method B
Ini selalu dicetak
```

## Analisis

Program menjalankan methodA() terlebih dahulu sehingga menampilkan "Method A". Saat methodB() dijalankan, terjadi ArithmeticException karena melakukan pembagian 20 dengan 0. Exception tersebut ditangkap oleh blok catch sehingga program tidak berhenti dan menampilkan pesan "Error di Method B". Setelah itu, blok finally tetap dijalankan dan menampilkan "Ini selalu dicetak", karena blok finally akan selalu dieksekusi baik terjadi error maupun tidak.

# Percobaan 9

## Output

```text
gnirts a si sihT
All done
```

## Analisis

Program memanggil method reverse() untuk membalik isi string. Karena string yang diberikan tidak kosong, proses pembalikan berhasil dilakukan dan hasilnya ditampilkan. Setelah itu, blok finally tetap dijalankan sehingga muncul pesan "All done". Blok finally akan selalu dieksekusi, baik terjadi exception maupun tidak.

# Percobaan 10

## Output

```text
Satu 1920
Dua 1230
test
```

## Analisis

Program berhasil membuat file `books.txt`, kemudian menyimpan data buku beserta tahunnya. Setelah itu, program membaca kembali dua data pertama dan menampilkannya ke layar. Karena tidak terjadi IOException, blok catch tidak dijalankan. Setelah proses selesai, program menampilkan pesan "test" sebagai tanda bahwa program telah berjalan hingga akhir.

# Percobaan 11

## Output

```text
Range error: Position 1
This is the last program.
```

## Analisis

Program membuat exception sendiri dengan class `RangeErrorException` yang merupakan turunan dari `Throwable`. Karena nilai `position` lebih dari 0, program melempar exception dan langsung ditangkap oleh blok catch. Setelah pesan error ditampilkan, program tetap melanjutkan eksekusi dan mencetak "This is the last program." sehingga program selesai dengan normal.

# Percobaan 12

## Output

```text
Tampil
OK!
Tampil
Exception generated by: amir
Tangkap: MyException
```

## Analisis

Program membuat exception sendiri dengan class MyException yang merupakan turunan dari Exception. Saat method tampil() dipanggil dengan nilai "ali", program berjalan normal dan menampilkan "OK!". Namun saat dipanggil dengan nilai "amir", program melempar MyException sehingga proses berpindah ke blok catch. Exception tersebut kemudian ditangkap dan program menampilkan pesan bahwa exception berhasil ditangani.