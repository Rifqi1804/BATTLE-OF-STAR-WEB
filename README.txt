BATTLE OF STAR – Website Perbaikan

CARA MENJALANKAN LOKAL:
1. Ekstrak ZIP.
2. Buka folder battle-of-star-site.
3. Buka index.html dengan Chrome atau Edge.
4. Website menggunakan project Supabase BATTLE OF STAR yang sudah dikonfigurasi.
5. Login Owner dengan akun yang sudah didaftarkan pada Supabase.

PERBAIKAN:
- Navigasi utama hanya 4 menu horizontal: Bracket, New Tournament, Info Tim, Input Hasil.
- Tampilan Bracket dipisahkan dari halaman New Tournament, Info Tim, dan Input Hasil.
- Halaman Bracket menampilkan bracket dan informasi turnamen yang dipilih.
- New Tournament mendukung jumlah tim berbeda (2–256), undian acak, bye otomatis, serta pengisian informasi event.
- Owner dapat mengedit nama event, game, mode, format, sistem BO1/BO3/BO5, jadwal, dan deskripsi.
- Daftar turnamen pada dashboard Owner memiliki ikon hapus.
- Penghapusan memerlukan konfirmasi awal dan pengetikan ulang nama turnamen. Turnamen terakhir tidak dapat dihapus.
- Info Tim untuk mengubah nama dan logo tim.
- Input Hasil untuk memasukkan skor, memilih pemenang, dan mereset hasil.
- Bracket publik tetap dapat dilihat tanpa login setelah website dipublikasikan.

CATATAN PENTING:
- File ini berjalan secara lokal dan belum memiliki URL publik. Untuk dibagikan kepada peserta, website harus di-deploy ke hosting.
- Database Supabase sudah ditambahkan kolom description dan best_of untuk informasi turnamen.
- Penghapusan turnamen akan menghapus tim dan pertandingan yang terkait pada turnamen tersebut karena relasi database menggunakan ON DELETE CASCADE.
- Jangan membagikan password Owner atau kunci rahasia.
