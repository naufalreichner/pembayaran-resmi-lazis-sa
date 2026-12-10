# Pembayaran Resmi LAZIS Sultan Agung (Terminal Pembayaran)

Halaman terminal saluran pembayaran resmi donasi lintas program **LAZIS Sultan Agung Semarang** (Zakat, Infaq, Sedekah, Fidyah, Kafarat, Kemanusiaan, Khitan, dan Wakaf).

## Informasi Live
- **URL Live:** https://kreatf.id/pembayaran-resmi-lazis-sultan-agung
- **Scalev Page ID:** `390176` (HTML Mode, Display ID `4461299`)
- **Repository LP Kafarat:** https://github.com/naufalreichner/lp-kafarat-lazis-sa
- **WhatsApp Konfirmasi Resmi:** `+62 851-1136-8053` (`6285111368053`)

## Parameter URL yang Didukung
- `?program=` — Kode/nama program (contoh: `kafarat-sumpah`, `kafarat-nadzar`, `kafarat-jima-ramadhan`, `kafarat`, `fidyah`, `zakat`, `infaq`)
- `?amount=` atau `?nominal=` — Nominal donasi otomatis dalam Rupiah (contoh: `200000`, `1200000`)
- `?name=` — Nama donatur / *Hamba Allah*
- `gclid`, `wbraid`, `gbraid`, `fbclid`, `utm_*` — Parameter atribusi iklan yang dipersistensikan di `sessionStorage`

## Perilaku Khusus Program Kafarat
- Saat `program` berisi `kafarat`, pilihan paket nominal Sedekah generik (`.nominal-grid`) otomatis disembunyikan dan nominal terisi sesuai nilai dari kalkulator (`Rp200.000` atau `Rp1.200.000`).

## Tracking & Atribusi (Meta + Google)
- **Google Tag Manager:** `GTM-K8LZLQZ4`
- **Meta Pixel:** `1348134807336234` (single-init via Scalev Pixel Engine `fb_pixel_ids: [61428]`)
- **Event yang Dikirim:**
  - `ViewContent` / `view_item` — Saat terminal dimuat dengan program & nominal aktif
  - `SelectDonationProgram` / `select_program` & `SelectDonationPackage` / `select_item` — Saat ganti program atau paket
  - `select_payment_method` — Saat berganti tab `QRIS` vs `Transfer Bank`
  - `AddPaymentInfo` + `Donate` / `add_payment_info` — Per metode bayar (Unduh QRIS, Salin Rekening, Konfirmasi WA) lengkap dengan `eventID` & `value`
  - `Lead` + `Contact` / `generate_lead` — Saat klik konfirmasi WhatsApp, menyertakan `Kode Ref` sesi di teks WA serta `value` & `currency: 'IDR'`
- **Catatan Server-Side:** Event `Purchase` / konversi Google Ads (`AW-18577455461/...`) tidak lagi ditembak saat klik tombol WA, melainkan dicadangkan untuk transfer yang terverifikasi via **Meta CAPI** dan **Google Ads Data Manager**.

## Struktur File
- `index.html` — Source lengkap HTML/CSS/JS halaman terminal pembayaran (Scalev HTML Mode).
- `README.md` — Dokumentasi parameter, perilaku program, dan arsitektur tracking.
