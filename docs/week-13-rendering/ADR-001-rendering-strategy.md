# ADR-001: Pemilihan Strategi Rendering Modern

- **Tanggal:** 2026-12-06
- **Nama:** Suci Indah Sari
- **NIM:** 60900124066
- **Kelas:** C
- **Proyek / Repositori:** TokoKampus Rendering Lab
- **Tautan Git Repositori:** [https://github.com/suciindahsari03012006-jpg/tokokampus-rendering-lab]

## 1. Context (Konteks & Permasalahan)

TokoKampus Rendering Lab merupakan proyek contoh aplikasi katalog toko yang digunakan untuk membandingkan strategi rendering modern pada Next.js. Aplikasi menyediakan lima rute pengujian, yaitu `/baseline-csr`, `/ssg`, `/isr`, `/ssr`, dan `/streaming`. Kebutuhan setiap halaman berbeda: halaman informasi yang jarang berubah dapat dibuat statis, sedangkan data yang lebih dinamis memerlukan pembaruan lebih sering. Halaman yang menampilkan konten publik juga perlu menyajikan HTML yang dapat dibaca mesin pencari.

### Ringkasan Kebutuhan Aplikasi

- **Jenis Aplikasi:** Aplikasi katalog toko / e-commerce demonstrasi.
- **Kebutuhan SEO:** Sedang hingga tinggi untuk halaman publik seperti informasi produk dan panduan belanja/kebijakan garansi, karena kontennya perlu dapat ditemukan melalui mesin pencari.
- **Karakteristik Data:** Konten panduan dan kebijakan relatif statis; data katalog dapat berubah berkala; informasi yang harus selalu terbaru lebih sesuai dirender pada setiap request. Rute ISR pada proyek menggunakan interval revalidasi 30 detik.

### Temuan Baseline Profiling (Kondisi Awal)

Pengujian Lighthouse dilakukan pada perangkat simulasi mobile untuk rute `/baseline-csr`. Pengukuran INP diperoleh dari rekaman Performance yang terpisah. Pengukuran TTFB dilakukan melalui Chrome DevTools pada tab Network dengan Disable Cache aktif dan jaringan Slow 4G. Hasil pengukuran Waiting for server response adalah Baseline CSR 581,21 ms, SSG 591,96 ms, ISR 586,38 ms, SSR 991,34 ms, dan Streaming 579,07 ms. Nilai tersebut merupakan hasil pengamatan pada sesi pengujian.

| Halaman / Rute | Strategi Awal | LCP | INP | CLS | Hambatan Utama (Bottleneck) |
|---|---|---:|---:|---:|---|
| `/baseline-csr` | CSR | 1,4 detik | 332 ms | 0,122 | Banner promo muncul terlambat dan menggeser konten; pemrosesan JavaScript saat interaksi berkontribusi pada keterlambatan interaksi. |

Data pendukung Lighthouse Baseline CSR: Performance Score 95, SEO Score 100, FCP 0,8 detik, TBT 140 ms, dan Speed Index 1,3 detik. Nilai INP 332 ms berasal dari rekaman Performance. TBT dan INP merupakan metrik yang berbeda.

Bukti pengujian disimpan pada folder `./baseline-profiling/`, yaitu `lighthouse-baseline-csr.png`, `performance-flamechart-csr.png`, dan `laporan-profiling.md`.

## 2. Decision (Keputusan Arsitektur)

Keputusan yang digunakan adalah pendekatan **hybrid rendering**. Strategi dipilih sesuai karakteristik masing-masing rute pada proyek:

| Halaman / Rute | Strategi Terpilih | Teknik Pendukung (Caching / Streaming / Hydration) |
|---|---|---|
| `/baseline-csr` | CSR (khusus sebagai baseline pembanding) | JavaScript browser menjalankan hydration dan mengambil data dari API. Rute ini dipertahankan untuk menunjukkan karakteristik CSR yang belum dioptimalkan, bukan sebagai pilihan utama untuk semua halaman produksi. |
| `/ssg` | SSG | HTML dibuat saat build dan dapat disajikan sebagai konten statis. Hydration hanya diperlukan untuk bagian yang interaktif. Cocok untuk konten panduan belanja dan kebijakan garansi yang jarang berubah. |
| `/isr` | ISR | Menggunakan revalidasi berkala 30 detik sesuai konfigurasi rute proyek. Hasil halaman statis disimpan dalam cache dan diperbarui melalui proses revalidasi. |
| `/ssr` | SSR | Halaman dirender di server pada setiap request agar informasi dinamis dapat diperbarui saat halaman diminta. Hydration dijalankan di browser untuk bagian interaktif. |
| `/streaming` | SSR dengan Streaming | Menggunakan React Suspense untuk mengirim konten utama lebih dahulu dan menampilkan bagian ulasan setelah siap. Hydration mendukung interaksi pada sisi browser. |

## 3. Justification (Justifikasi Metrik & Arsitektur)

1. **Rute `/baseline-csr` menggunakan CSR sebagai baseline.**
   - **Alasan Performa:** Hasil baseline menunjukkan LCP 1,4 detik, INP 332 ms, dan CLS 0,122. Rekaman menunjukkan pemrosesan interaksi menjadi bagian yang perlu diperhatikan. Banner promo yang muncul terlambat berpotensi menggeser konten.
   - **Alasan Bisnis/SEO:** Rute ini digunakan sebagai pembanding eksperimen, bukan pola yang harus diterapkan pada semua halaman. Ketergantungan pada JavaScript browser perlu dipertimbangkan untuk konten publik.

2. **Rute `/ssg` menggunakan SSG.**
   - **Alasan Performa:** HTML yang telah dibuat saat build dapat langsung dikirim, sehingga server tidak perlu merender ulang konten pada setiap request.
   - **Alasan Bisnis/SEO:** Halaman panduan belanja dan kebijakan garansi jarang berubah, sehingga sesuai disajikan sebagai konten statis dan mudah dibaca crawler.

3. **Rute `/isr` menggunakan ISR dengan revalidasi 30 detik.**
   - **Alasan Performa:** Halaman dapat disajikan dari cache seperti halaman statis, sementara pembaruan dilakukan secara berkala.
   - **Alasan Bisnis/SEO:** Strategi ini sesuai untuk informasi katalog yang dapat berubah, tetapi tidak harus diperbarui pada setiap request.

4. **Rute `/ssr` menggunakan SSR.**
   - **Alasan Performa:** Server membuat HTML berdasarkan request terbaru. Konsekuensinya, waktu pemrosesan server dapat memengaruhi TTFB.
   - **Alasan Bisnis/SEO:** SSR sesuai untuk informasi dinamis yang perlu mencerminkan kondisi terbaru ketika halaman diminta.

5. **Rute `/streaming` menggunakan SSR dengan Streaming.**
   - **Alasan Performa:** React Suspense memungkinkan konten utama dikirim lebih dahulu sementara bagian ulasan dimuat kemudian, sehingga pengguna tidak harus menunggu seluruh bagian halaman selesai.
   - **Alasan Bisnis/SEO:** Konten utama dapat tersedia lebih awal, sedangkan bagian tambahan dapat menyusul sesuai kesiapan datanya.

Keputusan tersebut mengikuti perbandingan pada `./matriks-perbandingan.md`: SSG dipilih untuk konten statis, ISR untuk konten yang berubah berkala, dan SSR/Streaming untuk konten yang perlu dirender berdasarkan request atau ditampilkan bertahap.

## 4. Consequences (Konsekuensi & Mitigasi)

### Dampak Positif

- Halaman informasi yang jarang berubah dapat disajikan sebagai HTML statis melalui SSG.
- ISR memungkinkan konten diperbarui berkala tanpa merender ulang halaman pada setiap request.
- SSR dapat menyajikan data yang lebih baru ketika halaman diminta.
- Streaming memungkinkan konten utama tampil sebelum bagian tambahan selesai dimuat.
- Pembagian strategi berdasarkan rute membuat kebutuhan performa dan kesegaran data dapat ditangani secara lebih tepat.

### Dampak Negatif (Trade-off) & Rencana Mitigasi

- **Risiko 1:** Pada ISR, pengguna dapat melihat data cache yang belum diperbarui sampai proses revalidasi berjalan.
  - **Mitigasi:** Sesuaikan interval revalidasi dengan kebutuhan kesegaran data. Untuk perubahan yang harus segera terlihat, pertimbangkan mekanisme revalidasi berdasarkan peristiwa jika didukung aplikasi.

- **Risiko 2:** SSR melakukan rendering pada setiap request sehingga dapat menambah beban server dan memengaruhi TTFB.
  - **Mitigasi:** Gunakan SSR hanya pada halaman yang memang membutuhkan data terbaru. Pantau TTFB dan kapasitas server.

- **Risiko 3:** Streaming dan komponen interaktif menambah kompleksitas pengelolaan komponen serta hydration.
  - **Mitigasi:** Pisahkan komponen yang perlu interaksi dari konten utama, dan uji kembali pengalaman pengguna melalui Chrome DevTools.

- **Risiko 4:** Konten CSR dapat terlambat tampil jika JavaScript atau pengambilan data API membutuhkan waktu, dan elemen yang muncul terlambat dapat menyebabkan CLS.
  - **Mitigasi:** Optimalkan ukuran JavaScript, kurangi pekerjaan berat pada main thread, dan sediakan ruang untuk elemen seperti banner sebelum konten dimuat.

## 5. Referensi & Lampiran

- Matriks Perbandingan: `./matriks-perbandingan.md`
- Hasil Baseline Profiling: `./baseline-profiling/`
- Dokumentasi Next.js: https://nextjs.org/docs
- web.dev — Web Vitals: https://web.dev/articles/vitals

**Hasil Perbandingan TTFB:**

Berdasarkan pengukuran Chrome DevTools pada tab Network, nilai TTFB Baseline CSR adalah 581,21 ms, SSG 591,96 ms, ISR 586,38 ms, SSR 991,34 ms, dan Streaming 579,07 ms. Hasil tersebut menunjukkan bahwa SSR memiliki waktu Waiting for server response paling tinggi pada sesi pengujian ini. Nilai TTFB dapat berubah bergantung pada kondisi jaringan dan respons server.