# Matriks Perbandingan Strategi Rendering Modern

- **Tanggal:** 2026-12-06
- **Nama:** Suci Indah Sari
- **NIM:** 60900124066
- **Kelas:** C
- **Proyek / Repositori:** TokoKampus Rendering Lab

## 1. Tabel Perbandingan Strategi Rendering

| Dimensi Evaluasi | CSR (Client-Side Rendering) | SSR (Server-Side Rendering) | SSG (Static Site Generation) | ISR (Incremental Static Regeneration) | Streaming (SSR + React Suspense) |
|---|---|---|---|---|---|
| **Mekanisme Kerja Utama** | Browser menerima HTML awal, menjalankan JavaScript, kemudian mengambil data API untuk menampilkan konten. | Server merender halaman menjadi HTML pada setiap request, kemudian mengirimkannya ke browser. | HTML dibuat saat proses build dan disajikan sebagai konten statis. | Halaman dibuat secara statis dan diperbarui kembali melalui proses revalidasi setelah interval tertentu. | Server mengirimkan bagian utama halaman terlebih dahulu, kemudian bagian tambahan dikirim secara bertahap. |
| **Peran Hydration, Streaming, dan Caching** | Hydration dan pengambilan data banyak bergantung pada JavaScript di browser. Cache dapat digunakan untuk aset dan respons API. | HTML dibuat di server lalu di-hydrate di browser agar komponen interaktif dapat digunakan. | HTML statis dapat disimpan di CDN sehingga pengiriman konten lebih cepat. | Menggunakan HTML statis yang disimpan dalam cache. Revalidasi memperbarui hasil secara berkala. | Menggunakan React Suspense untuk mengirim konten secara bertahap. Hydration mendukung komponen interaktif. |
| **Dampak Performa dan Core Web Vitals (LCP, INP, CLS, TBT)** | Baseline CSR: LCP 1,4 detik; TBT 140 ms; CLS 0,122; INP 332 ms. | LCP 2,1 detik; TBT 60 ms; CLS 0; INP belum diukur. | LCP 2,1 detik; TBT 50 ms; CLS 0; INP belum diukur. | LCP 2,1 detik; TBT 60 ms; CLS 0; INP belum diukur. | LCP 1,9 detik; TBT 40 ms; CLS 0; INP belum diukur. |
| **TTFB Hasil Pengujian** | 581,21 ms | 991,34 ms | 591,96 ms | 586,38 ms | 579,07 ms |
| **Kesiapan SEO** | Sedang. Konten yang baru muncul setelah JavaScript dijalankan membuat pengindeksan lebih bergantung pada kemampuan crawler. | Tinggi. HTML berisi konten sudah dikirim dari server sehingga lebih mudah dibaca crawler. | Tinggi. Konten tersedia dalam HTML statis sejak awal dan mudah diakses crawler. | Tinggi. Konten disajikan sebagai HTML statis dan dapat diperbarui melalui revalidasi. | Tinggi. Konten utama dapat dikirim lebih awal sebagai HTML dari server. |
| **Beban Server & Infrastruktur** | Beban rendering dan sebagian pemrosesan berpindah ke browser. Server tetap menangani API dan pengiriman aset. | Server melakukan rendering pada setiap request sehingga membutuhkan sumber daya lebih besar ketika trafik meningkat. | Rendering utama terjadi saat build. Server/CDN terutama mengirim file statis sehingga beban request relatif rendah. | Rendering dilakukan saat build dan ketika revalidasi. Beban server bertambah pada proses pembaruan. | Server mengelola pengiriman konten secara bertahap dan membutuhkan pengaturan komponen streaming. |
| **Kesesuaian Frekuensi Perubahan Data** | Dinamis atau real-time, terutama jika browser mengambil data terbaru dari API. | Real-time atau dinamis karena halaman dapat dirender ulang pada setiap request. | Statis atau periodik; perubahan konten umumnya memerlukan build ulang. | Periodik; cocok untuk data yang boleh diperbarui berdasarkan interval revalidasi. | Cocok untuk halaman dengan konten utama yang dapat ditampilkan lebih dahulu dan bagian tambahan yang membutuhkan waktu. |
| **Kelebihan Utama** | 1. Cocok untuk halaman interaktif. 2. Sebagian proses rendering dilakukan di browser. 3. Dapat mengambil data terbaru melalui API. | 1. HTML tersedia sejak respons server. 2. Cocok untuk data yang perlu selalu terbaru. 3. Konten awal tidak harus menunggu seluruh rendering di browser. | 1. HTML siap dikirim saat halaman diakses. 2. Beban request relatif rendah. 3. Cocok untuk konten yang jarang berubah. | 1. Konten dapat disajikan dari cache. 2. Pembaruan dapat dilakukan berkala tanpa build penuh setiap kali. 3. Mengurangi rendering pada setiap request. | 1. Konten utama dapat tampil lebih dahulu. 2. Bagian tambahan dapat dimuat kemudian. 3. Pengguna tidak harus menunggu seluruh bagian halaman selesai. |
| **Kekurangan / Trade-off Utama** | 1. Pengguna perlu mengunduh dan menjalankan JavaScript. 2. Pengambilan data setelah halaman dibuka dapat menunda konten. 3. JavaScript berat dapat mengganggu interaktivitas. | 1. Server merender pada setiap request. 2. TTFB dapat meningkat karena proses di server. 3. Membutuhkan kapasitas server sesuai trafik. | 1. Data dapat tidak terbaru sampai build berikutnya. 2. Perubahan memerlukan build/deploy. 3. Kurang cocok untuk data yang berubah setiap saat. | 1. Data dapat tidak terbaru sampai revalidasi. 2. Interval revalidasi perlu disesuaikan. 3. Pembaruan dapat menambah beban server sesaat. | 1. Implementasi lebih kompleks. 2. Membutuhkan pengaturan komponen Suspense. 3. Perlu memperhatikan pengalaman loading bagian tambahan. |
| **Contoh Halaman di Proyek (Cocok)** | Bagian interaktif seperti keranjang belanja atau kontrol yang membutuhkan respons langsung dari pengguna. | Halaman yang menampilkan stok atau informasi produk yang harus mencerminkan data terbaru saat request. | Halaman panduan belanja dan kebijakan garansi yang jarang berubah. | Katalog atau detail produk yang berubah berkala, tetapi tidak harus diperbarui pada setiap request. | Halaman produk yang menampilkan informasi utama terlebih dahulu, sementara ulasan pembeli dimuat kemudian. |
| **Contoh Halaman di Proyek (Tidak Cocok)** | Halaman artikel/panduan yang statis dan tidak membutuhkan banyak interaksi. | Halaman panduan yang jarang berubah; merender ulang setiap request tidak memberi banyak manfaat. | Informasi stok yang harus benar-benar real-time. | Informasi yang harus selalu terbaru, misalnya stok yang berubah sangat cepat. | Halaman sederhana yang seluruh kontennya dapat ditampilkan langsung tanpa proses pemuatan bertahap. |

**Catatan Pengukuran:**
- Hasil Lighthouse dapat berubah antar sesi pengujian.
- INP 332 ms berasal dari rekaman Performance Baseline CSR.
- INP dan TBT merupakan dua metrik yang berbeda.
- INP pada halaman lain belum diukur secara terpisah.
- TTFB dicatat dari Waiting for server response pada tab Network > Timing dengan Disable Cache aktif dan jaringan Slow 4G.

## 2. Analisis Trade-off pada Konteks Proyek

Pada proyek TokoKampus Rendering Lab, tantangan utamanya adalah menyeimbangkan kecepatan tampilan awal, interaktivitas, SEO, dan kesegaran data.

Baseline CSR membutuhkan browser untuk menjalankan JavaScript dan mengambil data API sebelum seluruh konten tampil. Hasil pengujian menunjukkan Performance Score 95, LCP 1,4 detik, TBT 140 ms, CLS 0,122, dan INP 332 ms. Banner promo yang muncul terlambat dapat menggeser konten dan menyebabkan layout shift.

SSG cocok untuk halaman informasi seperti panduan belanja dan kebijakan garansi karena kontennya jarang berubah dan HTML dapat disiapkan saat build.

ISR cocok untuk konten yang perlu diperbarui secara berkala, sedangkan SSR lebih sesuai untuk informasi dinamis seperti stok produk yang perlu mencerminkan kondisi terbaru ketika halaman diminta.

Streaming cocok ketika halaman memiliki konten utama yang dapat dikirim lebih dahulu, sementara bagian tambahan seperti ulasan pembeli membutuhkan waktu lebih lama untuk dimuat.

Dengan demikian, strategi rendering sebaiknya dipilih berdasarkan kebutuhan setiap halaman: konten statis menggunakan SSG, konten yang berubah berkala menggunakan ISR, informasi dinamis menggunakan SSR, dan konten yang perlu ditampilkan bertahap menggunakan Streaming. Komponen interaktif tetap perlu diperhatikan agar JavaScript tidak membebani interaksi pengguna.

## 3. Referensi

- Dokumentasi Next.js: https://nextjs.org/docs
- Dokumentasi Next.js Data Fetching: https://nextjs.org/docs/pages/building-your-application/data-fetching
- web.dev – Web Vitals: https://web.dev/articles/vitals
- Hasil pengujian Chrome DevTools Lighthouse, Performance, dan Network pada proyek TokoKampus Rendering Lab.