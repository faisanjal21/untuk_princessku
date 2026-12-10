# A Little Love Story for Brilian

Website confession responsif dengan HTML, CSS, dan JavaScript murni. Tidak membutuhkan Node.js, npm, database, atau proses build.

## Menjalankan website

1. Ekstrak folder proyek.
2. Buka folder `brilian-love-story` di VS Code.
3. Jalankan `index.html` menggunakan ekstensi Live Server, atau buka langsung di browser.
4. Untuk hosting statis, unggah seluruh folder proyek, bukan hanya `index.html`.

## Isi halaman

1. Opening quote.
2. A Little Love Story for Brilian.
3. The Beginning of Us — dua foto berbeda.
4. 3 Reasons Why — satu foto berbeda dan tiga alasan.
5. Surat confession.
6. A Little Gift for You — foto puzzle dengan tiga ruang kosong; tiga potongan foto berada di bawah.
7. The Final Panel — tombol Iya dan Belum. Setiap klik Belum hanya memperbesar tombol Iya; tombol Belum tidak mengirim jawaban atau berpindah halaman.
8. The End... or the Beginning? — kartu jawaban dengan Download Card, Share Card, dan Read Again.

## Enam foto yang berbeda

Keenam foto yang kamu kirim sudah dipasang satu kali masing-masing. File disimpan di `assets/images/`. Dua foto yang terkirim menyamping sudah diputar agar subjek tegak. Jangan mengganti nama file jika tidak sekaligus mengubah referensinya di HTML, CSS, dan JavaScript.

| Nama file | Dipakai pada halaman | Isi foto |
|---|---|---|
| `01-opening-story.webp` | 2 — A Little Love Story | Foto atasan merah muda bersama boneka teddy bear |
| `02-beginning-beach.webp` | 3 — The Beginning of Us, foto 1 | Foto kemeja garis-garis dengan tangan di dahi |
| `03-beginning-forest.webp` | 3 — The Beginning of Us, foto 2 | Foto cermin dengan kaus gelap |
| `04-three-reasons-lake.webp` | 4 — 3 Reasons Why | Foto pose tangan di bawah dagu |
| `05-puzzle-lavender.webp` | 6 — A Little Gift for You | Foto potret close-up; papan puzzle sekarang berorientasi potret 3:4 dan dibagi menjadi tiga bagian mendatar |
| `06-answer-starry-night.webp` | 8 — Kartu jawaban akhir | Foto atasan merah muda di dekat jendela |

**Catatan jumlah:** ada 6 foto unik yang tampil dari awal hingga akhir. Pada puzzle, satu foto digunakan lagi sebagai sumber tiga potongan karena memang puzzle harus membentuk satu gambar utuh. Foto puzzle tidak dihitung sebagai tiga foto berbeda.

### Cara mengganti foto nanti

1. Buka `assets/images/` di VS Code.
2. Pilih foto sesuai nama file pada tabel.
3. Ubah foto pengganti menjadi format WebP.
4. Timpa file lama dengan nama yang sama.
5. Refresh browser.

Contoh: untuk mengganti foto di halaman 3 Reasons Why, timpa `04-three-reasons-lake.webp` dengan foto Brilian yang sudah diubah ke WebP.

## Navigasi

Tombol Sebelumnya dan Berikutnya dikelompokkan di tengah bawah halaman. Pada puzzle, tombol Berikutnya aktif setelah ketiga potongan dipasang dengan urutan yang benar.

## Puzzle potret di laptop dan HP

- Papan puzzle berbentuk potret 3:4.
- Foto dibagi menjadi tiga potongan mendatar: bagian atas, tengah, dan bawah.
- Laptop: seret potongan foto dari area bawah ke ruang kosong pada foto.
- HP: ketuk potongan foto terlebih dahulu, lalu ketuk ruang kosong yang ingin diisi.
- Untuk mengembalikan potongan, ketuk slot yang sudah terisi.

## Musik opsional

Letakkan file musik milikmu dengan nama `music.mp3` di `assets/audio/music.mp3`. Tombol musik di kanan atas kemudian bisa memutar dan menjedanya. Website tidak menyertakan lagu bawaan.

## Catatan teknis

- Layout menyesuaikan layar laptop, iPhone, dan Android.
- Kartu jawaban dibuat di browser saat tombol Download Card ditekan; tidak ada data yang dikirim ke server.
- Tombol Share Card menggunakan fitur berbagi perangkat jika didukung browser.
- Website ini statis dan bisa di-hosting di GitHub Pages, Netlify, atau Vercel.

## Maskot dan animasi halaman
- Halaman pembuka menampilkan maskot anak anjing ilustrasi orisinal di kanan atas dan kiri bawah. Keduanya bergerak naik-turun dengan animasi CSS.
- Tombol Berikutnya dan Sebelumnya memicu efek lembar kertas tersobek yang menyapu halaman, disertai hati dan potongan kertas kecil.
- Aset maskot: `assets/images/mascot-puppy.webp`. Ganti file tersebut dengan ilustrasi milikmu sendiri bila diperlukan, tetapi pertahankan nama file agar referensi HTML tetap bekerja.
- Animasi akan dikurangi otomatis bila perangkat mengaktifkan pengaturan `Reduce Motion`.


## Musik dan tampilan mobile

- Lagu MP3 yang kamu lampirkan sudah disimpan sebagai `assets/audio/music.mp3`.
- Tekan tombol musik (♫) untuk memutar atau menjeda lagu. Browser Android dan iPhone biasanya memerlukan sentuhan pengguna sebelum audio boleh diputar; ini normal dan bukan error.
- Audio menggunakan MP3, dengan `playsinline` agar pemutaran tetap di halaman pada perangkat yang mendukungnya.
- Latar halaman pertanyaan terakhir dan halaman jawaban sekarang memakai gradien CSS romantis, bukan foto.
- Untuk hasil terbaik di Android/iPhone, buka situs melalui HTTPS atau localhost. Pastikan folder `assets` tetap satu folder dengan `index.html`.
