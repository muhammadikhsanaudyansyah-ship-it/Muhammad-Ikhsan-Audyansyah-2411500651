# Submission Lab Week 12 — JWT Authentication & Protected API

## 1. Struktur JWT (Header, Payload, Signature)
JSON Web Token (JWT) terdiri dari tiga bagian utama yang dipisahkan oleh tanda titik (`Header.Payload.Signature`):
- **Header:** Berisi metadata tentang token, yaitu tipe token (`JWT`) dan algoritma hashing/kriptografi yang digunakan untuk tanda tangan, misalnya `HS256` (HMAC SHA-256).
- **Payload:** Berisi *claims* atau data informasi tentang entitas (pengguna) serta metadata tambahan seperti `sub` (subject/username), `iat` (issued at / waktu dibuat), dan `exp` (expiration / waktu kedaluwarsa). Bagian ini hanya di-encode menggunakan Base64Url (tidak dienkripsi), sehingga tidak boleh menyimpan data sensitif seperti password.
- **Signature:** Dibuat dengan menggabungkan Header dan Payload yang sudah di-encode, lalu ditandatangani menggunakan `JWT_SECRET` (kunci rahasia server). Signature berfungsi memastikan integritas token agar tidak dimodifikasi oleh pihak yang tidak berwenang.

## 2. Perbedaan Session-Based Authentication dan Token-Based (JWT) Authentication
- **Session-Based Authentication (Stateful):** Server menyimpan data sesi pengguna di memori atau database server setelah login, lalu mengirimkan `Session ID` ke browser melalui *cookie*. Setiap kali client mengirim request, server harus mencari dan memvalidasi `Session ID` tersebut di penyimpanan server.
- **Token-Based / JWT Authentication (Stateless):** Server tidak menyimpan status sesi apa pun. Setelah user berhasil login, server menandatangani dan mengirimkan JWT ke client. Client menyimpan token (misalnya di `localStorage`) dan mengirimkannya pada header `Authorization: Bearer <token>` di setiap request berikutnya. Server cukup memverifikasi tanda tangan digital token menggunakan `JWT_SECRET`.

## 3. Alur Kerja Filter Keamanan (`JwtAuthenticationFilter`) pada Spring Security
1. Setiap HTTP request masuk akan dicegat terlebih dahulu oleh `JwtAuthenticationFilter` (`OncePerRequestFilter`) sebelum mencapai Controller.
2. Filter memeriksa keberadaan header `Authorization` dan memastikan nilainya diawali dengan prefix `Bearer `.
3. Jika token ada, filter mengekstrak token dan memvalidasinya menggunakan `JwtUtils` (mengecek keaslian signature serta masa berlaku `exp`).
4. Jika token valid, filter mengambil `username` dari token, membuat objek `UsernamePasswordAuthenticationToken`, dan menyimpannya ke dalam `SecurityContextHolder` agar Spring Security mengenali bahwa request tersebut telah terautentikasi.
5. Jika token tidak ada atau tidak valid pada endpoint yang diproteksi (`/api/products/**`), request ditolak dengan status HTTP `401 Unauthorized`.

## 4. Mengapa `JWT_SECRET` Tidak Boleh di-Hardcode di dalam Kode Sumber?
Menyimpan `JWT_SECRET` secara langsung (*hardcode*) di dalam file konfigurasi seperti `application.properties` atau kode Java sangat berbahaya karena jika kode di-push ke repository publik (seperti GitHub), siapa pun dapat melihat kunci rahasia tersebut. Dengan memiliki `JWT_SECRET`, penyerang dapat memalsukan (*forge*) token JWT dengan hak akses admin. Oleh karena itu, `JWT_SECRET` harus disimpan melalui *environment variable* (`${JWT_SECRET}`) agar terpisah dari kode sumber.

## 5. Cara Frontend (`app.js`) Mengelola Token dan Menangani Status `401 Unauthorized`
- **Penyimpanan & Pengiriman Token:** Saat login berhasil (`POST /api/auth/login`), `login.html` menyimpan token ke `localStorage.setItem('jwt_token', data.token)`. Pada halaman katalog (`index.html`), `app.js` mengambil token tersebut dan menyertakannya pada setiap panggilan API `fetch` melalui header `Authorization: Bearer <token>`.
- **Penanganan `401 Unauthorized` & Logout:** Jika token tidak ditemukan di `localStorage` atau server merespons dengan status `401` (token kedaluwarsa/tidak valid), `app.js` otomatis menghapus token dari `localStorage` dan mengarahkan pengguna kembali ke `login.html`.
