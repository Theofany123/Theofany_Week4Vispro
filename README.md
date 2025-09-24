Refleksi:
A. Perbandingan Ephemeral State Management dan App State Management 
Ephemeral State Management mengacu pada pengelolaan data yang lokal dan sementara untuk tiap komponen UI yang tertentu saja. App State Management mencakup pengelolaan data yang lebih besar dan bisa diakses oleh  berbagai bagian dari aplikasi.



B. Perbedaan  Ephemeral State Management dan App State Management : 

jika dilihat dari perbedaan dari Ephemeral State Management dan App State Management : 
- Ephemeral State Management menggunakan StatefulWidget untuk mengolah atau memproses state yang kecil dan sederhana lalu hanya bisa dipakai disatu widget saja, sedangkan untuk App State Management menggunakan ScopModel untuk data besar dan bisa dipakai untuk banyak widget.
- Ephemeral State Management datanya bisa hilang saat widget ditutup atau saat berpindah page sedangkan App State Management data tetap tersimpan.
- Dari cara megelola state,  Ephemeral State Management menggunakan setState() untuk bisa mengubah data data. Pada App State Management menggunakan ScopeModel yang bisa memberi tahu ke widget lain jika ada suatu perubahan.
Jadi jika dilihat dari tabel perbedaannya, kurang lebih dia seperti ini

C. KEUNTUNGAN MENGGUNAKAN APP STATE MANAGEMENT
- Logika penggunaan App State dipisahkan dari tampilan UI nya jadi kode lebih muda untuk dibaca dan dikembangkan
- Tidak perlu lagi menuliskan setState() secara terus menerus ditiap page karena setiap kali terjadi perubahan di tampilannya, semua widget juga akan ikut berubah
- Kemudahan untuk debugging karena alur datanya menjadi lebih terstruktur dan lebih jelas serta rapih
- jIka aplikasi bertambah luas seperti semakin banyak page dan fiturnya, maka App State Management memudahkan mengatur state yang banyak dan yang saling berhubungan satu sama yang lain
- App State Management bisa mengetahui kondisi terakhir seperti posisi halaman yang user buk, tanpa harus diatur ulang. Jadi developer tidak perlu lagi membuat ulang alur logika jika setiap kali membuka page secara berulang.







