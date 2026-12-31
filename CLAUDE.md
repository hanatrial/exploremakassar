# Checklist Kuliner (Makassar & Semarang)

PWA satu halaman (`index.html`), tayang lewat GitHub Pages dari `main`.
Pemilik menulis dalam bahasa Indonesia santai; jawab singkat dalam bahasa Indonesia.

## Kalau pemilik mengirim link Google Maps

1. Buka link untuk mendapat nama, alamat, dan koordinat (`!3d..!4d..` di URL).
2. Belum ada di daftar: tambahkan. Sudah ada: perbarui link, alamat, titik. Jangan buat entri ganda.
3. Kategori: `k` Kopi, `m` Makan, `d` Dessert. Ikuti kalau pemilik menyebutnya.
4. Isi catatan menu (lihat di bawah).
5. Naikkan versi cache di `sw.js`, commit, push ke `main`, lapor singkat.

## Catatan menu (`NOTES`)

- Hanya nama menu spesifik yang direkomendasikan, maksimal 5, daftar bernomor (`1. ...` per baris).
  Contoh: "Nasi brisket sayur ubi", bukan "Nasi". Tanpa info jam buka, WFC, harga.
- Sumber: ulasan Google Maps tempat di link itu; kalau kurang, Threads atau TikTok dengan kata "Makassar".
- Catatan yang ditulis pemilik diberi `* ` di baris atas dan tidak dihitung dalam 5 menu.
- Kalau menunya tidak ketemu, bilang; jangan menebak.

## Biaya Panggil.net

Boleh dipakai otomatis tanpa tanya untuk tempat baru, maksimal Rp50 per kiriman.
Di atas itu, tanya dulu.

## Data

- Tempat: `ALL` = `[kategori, nama, alamat, nama_cari, link]`; titik: `GEO[nama] = [lat, lon, 1 kalau perkiraan]`.
- Centang dan daftar hapus tersimpan di Firestore per nama tempat. Kalau ganti nama, pindahkan centangnya.

## Kota
- Filter kota: Makassar dan Semarang. Nama tempat Semarang didaftarkan di `SMG` (index.html); yang tidak terdaftar dianggap Makassar.
- Nama tempat harus unik antar kota (centang disimpan per nama).
- Semarang: hanya tempat halal. Jangan masukkan: Pak Supar, Tahu Gimbal Pak Edi, Lumpia Mbak Lien, Bakmie Serangkai, Soto Bokoran, Tahu Gimbal Lumayan, Toko Kopi Djuara, Moaci Gemini.
- Catatan menu tidak memuat: pisang goreng, cireng, ubi goreng, kerupuk, kentang goreng/loaded fries, ceker, bubur ketan hitam (pemilik tidak membelinya).
- Kategori `f` (Fine dining) dipakai di Semarang. Tempat yang ulasannya menyebut babi (mis. Mensa, Stoneaged) jangan dimasukkan.
- Minuman non-kopi: hanya matcha polos (latte/ceremonial), milk tea dan sejenisnya (earl grey milk tea, oolong, teh tarik, thai tea). Jangan matcha rasa lain, cokelat, teh biasa, sarabba/wedang, susu/soda/jus. Es dessert (pisang ijo, es teler, durian) boleh.
- Urutan sumber menu (termasuk pengganti): Threads dulu; kalau tidak ada, baru ulasan Google Maps.
- Pemilik tidak suka Mont Blanc: jangan pernah dicantumkan.
- Kategori `g` (Nasi goreng, Makassar): hanya nasi goreng non-merah.
- Pemilik tidak suka es teler dan umbi-umbian (ubi, singkong, ube, sop ubi): jangan dicantumkan.
- Kategori Nikkudon tidak dipakai lagi; KIN Niku2 masuk Makan.

## Link disimpan pemilik
- https://x.com/SujinBuilds/status/2137077635113254967

## Pengguna
- Dua pengguna: Imad dan Ami (pilih nama; Imad pakai kata sandi, hanya sidik SHA-256 di index.html, jangan tulis kata sandinya di repo). Ami hanya melihat Makassar. Tanda "sudah dikunjungi" terpisah (kolom `done` untuk Imad, `done_ami` untuk Ami di Firestore). Daftar tempat, yang dihapus, dan titik peta dipakai bersama.

## Cara cari di Threads
- Jangan berhenti di postingan: cari postingan yang BERTANYA hal itu (mis. "ke mana ya?", "rekomendasi dong"), lalu buka dan baca komentarnya. Jawabannya biasanya ada di komentar.
