# Link corong Cak Slow Sekenan — jangan wa.me polos

Dibuat 16 Des 2026. Semua tautan keluar diarahkan ke domain dulu supaya asal
kunjungan terbaca dan menempel sebagai `[asal: X]` di pesan WhatsApp
(nomor WA 081252110549). Jangan pasang wa.me langsung di bio/deskripsi/caption.

Catatan: https cakslowsekenan.tech belum hidup per 16 Des 2026 sore
(sertifikat GitHub belum terbit); pakai http dulu, ganti ke https begitu
sertifikat terbit dan pengalihan wajib https dinyalakan.

## Siap pakai

- Bio Facebook (halaman Cak Slow + akun Mas Uuk): http://cakslowsekenan.tech/?ref=fb-bio
- Bio Instagram: http://cakslowsekenan.tech/?ref=ig-bio
- Deskripsi YouTube: http://cakslowsekenan.tech/?ref=yt-deskripsi
- Reel Facebook (arahkan penonton ke bio; jangan link di caption): http://cakslowsekenan.tech/?ref=fb-reel
- Status WhatsApp: http://cakslowsekenan.tech/?ref=wa-status
- TikTok (bio): http://cakslowsekenan.tech/?ref=tiktok

## Cara kerja

Script di index.html membaca `?ref=` / `?utm_source=` / `?utm_campaign=`,
menyimpan asal di localStorage, lalu saat tombol WA diklik menempelkan
`[asal: X]` ke teks pesan. Kunjungan tanpa kode tercatat `[asal: web]`.

Meta Pixel: BELUM terpasang — belum ada dataset Cak Slow (Pixel yang ada
milik Sambel Pecel Padangan, tidak dipakai di sini). Begitu dataset Cak Slow
dibuat di Events Manager, isi `META_PIXEL_ID` di index.html; PageView + Lead
(klik WA) langsung jalan.

## Yang masih wa.me dan harus diganti (di luar kendali script)

- Bio Facebook halaman Cak Slow Sekenan — ganti wa.me menjadi link fb-bio di atas (browser PC).
- Bio Facebook akun Mas Uuk — pasang link fb-bio (browser PC, akun Mas Uuk).
- Bio Instagram — ganti wa.me menjadi link ig-bio (hape/browser PC).
- Deskripsi channel + deskripsi video YouTube — ganti wa.me menjadi link yt-deskripsi.
- Bio TikTok — pasang link tiktok begitu akun siap.
- Caption lama yang sudah tayang tidak diubah; mulai sekarang caption FB tanpa link, arahkan ke bio.
