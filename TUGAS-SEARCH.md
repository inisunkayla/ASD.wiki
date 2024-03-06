## ALGORITMA
Algoritma merupakan sekumpulan instruksi untuk menyelesaikan suatu tugas tertentu. Algoritma ini dipilih karena dapat cepat, menyelesaikan masalah yang menarik, atau kombinasi keduanya. Algoritma yang ada di buku ini dapat digunakan di berbagai bahasa pemrograman, terutama Python. Implementasi algoritma bisa tidak berguna apabila kita tidak dapat membandingkan kelebihan dan kekurangannya.

## Binary Search (2log n)
Binary Search melakukan pencarian dengan cara mencari dari nilai tengah (misal K) dari list. Elemen-elemen dalam list harus terurut. Apabila elemen yang dicari berada dalam list, Binary Search akan mengembalikannya pada posisi awal. Jika tidak ditemukan, makan akan kembali ke **_null_** (nilai kosong).

![image](https://github.com/inisunkayla/ASD/assets/162317214/bd1ec152-ff5c-4fa8-acec-00e2ee17e653)


### Logaritma
Merupakan kebalikan dari eksponensial (bilangan berpangkat). Pada Big O Notation, log selalu mengacu pada 2log

## Simple Search (n)
Algoritma Simple Search akan mencari satu persatu elemen di list untuk menemukan elemen yang dicari. Sehingga, algoritma ini memerlukan waktu yang lebih lama dari Binary Search.

## Running Time
Jumlah pengecekan maksimum akan sama dengan elemen yang ada di list disebut **Linear Time**. Berbeda dengan Binary Search yang menggunakan **Logaritma Time** untuk melakukan pengecekan pada elemen di list.

## Big O Notation  -> O(n)
Notasi khusus yang bisa digunakan untuk mendeskripsikan seberapa cepat algoritma berjalan. Setelah dilakukan studi kasus, diketahui bahwa Binary Search akan berjalan lebih cepat dibanding Simple Search. Daftar Big O Notation dari yang tercepat sama yang terlama:
1. Log Time = O(log n), contoh Binary Search
2. Linear Time = O(n), contoh Simple Search
3. O(nlogn), contoh Quick Sort
4. O(n**2), contoh Selection Sort
5. O(n!), algoritma yang sangat lambat sekali