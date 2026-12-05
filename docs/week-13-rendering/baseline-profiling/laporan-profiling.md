
# Laporan Profiling Baseline CSR
**Tanggal:** 2026-12-06
**Nama:** Suci Indah Sari  
**NIM:** 60900124066  
**Kelas:** C  
**Proyek:** TokoKampus Rendering Lab

## 1. Tujuan Pengujian

Pengujian dilakukan untuk mengetahui performa halaman Baseline CSR menggunakan Chrome DevTools Lighthouse, Performance, dan Network. Hasil pengujian digunakan sebagai dasar perbandingan dengan strategi rendering SSG, ISR, SSR, dan Streaming.

## 2. Hasil Lighthouse

Pengujian dilakukan pada perangkat simulasi Mobile dengan kondisi jaringan Slow 4G.

| Metrik | Hasil |
|---|---:|
| Performance Score | 95 |
| SEO Score | 100 |
| First Contentful Paint (FCP) | 0,8 detik |
| Largest Contentful Paint (LCP) | 1,4 detik |
| Total Blocking Time (TBT) | 140 ms |
| Cumulative Layout Shift (CLS) | 0,122 |
| Speed Index | 1,3 detik |

## 3. Hasil Performance Profiling

Hasil pengamatan pada tab Performance menunjukkan:

| Metrik | Hasil |
|---|---:|
| Interaction to Next Paint (INP) | 332 ms |
| Input Delay | 14 ms |
| Processing Duration | 295 ms |
| Presentation Delay | 23 ms |

Nilai INP sebesar 332 ms menunjukkan bahwa respons interaksi masih perlu ditingkatkan. Processing Duration sebesar 295 ms merupakan bagian terbesar dari waktu interaksi.

## 4. Identifikasi Bottleneck

Berdasarkan hasil pengujian, ditemukan beberapa kendala:

1. **JavaScript Processing:** Processing Duration sebesar 295 ms menunjukkan bahwa pemrosesan JavaScript menjadi bagian terbesar dari waktu interaksi.
2. **Layout Shift:** CLS sebesar 0,122 menunjukkan adanya pergeseran tata letak ketika banner promo muncul terlambat.
3. **Interaksi:** INP sebesar 332 ms menunjukkan respons interaksi masih perlu ditingkatkan.

## 5. Hasil Pengukuran TTFB

Pengukuran dilakukan melalui Chrome DevTools pada tab Network, dengan Disable Cache aktif dan jaringan Slow 4G. Nilai dicatat dari bagian Waiting for server response pada tab Timing.

| Halaman | TTFB |
|---|---:|
| Baseline CSR | 581,21 ms |
| SSG | 591,96 ms |
| ISR | 586,38 ms |
| SSR | 991,34 ms |
| Streaming | 579,07 ms |

**Catatan:** Nilai TTFB merupakan hasil pengukuran pada saat pengujian dilakukan. Nilai tersebut dapat berbeda pada pengujian lain karena dipengaruhi oleh kondisi jaringan dan respons server.

## 6. Perbandingan Hasil Pengujian

| Metrik | Baseline CSR | SSG | ISR | SSR | Streaming |
|---|---:|---:|---:|---:|---:|
| Performance Score | 95 | 97 | 97 | 97 | 98 |
| SEO Score | 100 | 100 | 100 | 100 | 100 |
| LCP | 1,4 detik | 2,1 detik | 2,1 detik | 2,1 detik | 1,9 detik |
| TBT | 140 ms | 50 ms | 60 ms | 60 ms | 40 ms |
| CLS | 0,122 | 0 | 0 | 0 | 0 |
| INP | 332 ms | Belum diukur | Belum diukur | Belum diukur | Belum diukur |
| TTFB | 581,21 ms | 591,96 ms | 586,38 ms | 991,34 ms | 579,07 ms |

Catatan:
- INP Baseline CSR sebesar 332 ms diperoleh dari rekaman Performance.
- INP dan TBT merupakan dua metrik yang berbeda.
- INP pada halaman SSG, ISR, SSR, dan Streaming belum diukur secara terpisah.
- Hasil Lighthouse dapat berubah antar sesi pengujian.
- Nilai TTFB diambil dari Waiting for server response pada tab Network > Timing.

## 7. Kesimpulan

Hasil pengujian menunjukkan bahwa Baseline CSR memperoleh Performance Score 95 dan SEO Score 100. Namun, masih terdapat kendala pada pemrosesan JavaScript, respons interaksi, dan pergeseran tata letak.

Halaman Streaming memperoleh Performance Score tertinggi sebesar 98 dengan TBT 40 ms dan CLS 0. Sementara itu, halaman SSR memiliki nilai TTFB tertinggi sebesar 991,34 ms pada sesi pengujian ini.

Hasil pengujian menunjukkan bahwa setiap strategi rendering memiliki karakteristik performa yang berbeda. Pemilihan strategi perlu disesuaikan dengan kebutuhan halaman dan karakteristik datanya.

## 8. Bukti Pengujian

Bukti pengujian disimpan pada folder `baseline-profiling/`:

- `lighthouse-baseline-csr.png`
- `performance-flamechart-csr.png`
