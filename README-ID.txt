SPOTIFY PLAYLIST ARRANGER — PWA ANDROID

ISI
- Aplikasi web installable (PWA) untuk mengatur posisi lagu di playlist Spotify.
- Aturan posisi lagu disusun di browser, lalu diterapkan setelah konfirmasi.
- Autentikasi Spotify menggunakan Authorization Code with PKCE (tanpa client secret).

PENTING
Aplikasi ini adalah starter yang perlu dipasang pada hosting HTTPS dan dikonfigurasi dengan Spotify Developer Client ID milikmu. File statis tidak bisa langsung mengakses playlist Spotify tanpa konfigurasi OAuth.

LANGKAH SETUP
1. Buat aplikasi di https://developer.spotify.com/dashboard
2. Salin Client ID.
3. Pada pengaturan aplikasi Spotify, tambahkan Redirect URI persis sama dengan URL tempat aplikasi di-host, misalnya:
   https://username.github.io/spotify-playlist-arranger/
4. Upload seluruh isi folder ini ke hosting HTTPS (misalnya GitHub Pages, Netlify, atau hosting web sendiri).
5. Buka URL aplikasi di Chrome Android.
6. Tempel Client ID pada kolom Spotify Client ID, simpan, lalu tekan Hubungkan Spotify.
7. Pilih playlist, tekan + Aturan, pilih lagu dan posisi, preview, lalu Terapkan susunan.
8. Untuk memasang di HP: menu Chrome (⋮) > Tambahkan ke layar utama / Install app.

CATATAN TEKNIS
- Redirect URI harus sama persis, termasuk garis miring akhir.
- Playlist milik akun sendiri dan playlist kolaboratif yang dapat diedit didukung sesuai izin Spotify.
- Akun hanya diminta izin baca playlist dan ubah playlist.
- Token akses disimpan dalam sessionStorage; Client ID disimpan di localStorage.
- PWA dapat dibuka offline, tetapi login dan perubahan playlist memerlukan internet.
- Aplikasi tidak berjalan sebagai proses latar belakang. Untuk menerapkan perubahan, buka aplikasi dan tekan Terapkan susunan.
- Jika Spotify mengubah kebijakan/API atau endpoint, aplikasi mungkin memerlukan penyesuaian.
- Lagu lokal atau item tanpa Spotify track ID tidak dapat dipindahkan melalui API.
