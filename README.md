# Bot Layar
AI (Gemini) membaca screenshot lalu tap, swipe, atau ketik. Butuh Android 10+. Di Android 10, setujui izin rekam layar saat diminta.

## Bikin APK
1. Ekstrak zip, upload semua isinya ke repo GitHub baru. Kalau folder .github tidak ikut,
   buat manual file .github/workflows/build.yml lalu tempel isinya.
2. Tab Actions > Build APK > tunggu hijau > unduh BotLayar-apk di Artifacts, lalu ekstrak.

## Pakai
1. Instal APK. Buat API key di aistudio.google.com.
2. Isi API key dan tugas, ketuk "Aktifkan Aksesibilitas", nyalakan Bot Layar.
   Kalau diblokir: Info aplikasi > titik tiga > Izinkan setelan terbatas.
3. Ketuk "Tampilkan tombol bot", buka aplikasi tujuan, ketuk MULAI.
   STOP untuk berhenti, tahan tombol untuk menyembunyikan.

## Catatan
- Screenshot dikirim ke Google. Jangan dipakai di layar berisi password, OTP, atau bank.
- Kuota gratis terbatas (1 langkah = 1 request). Kena limit? Coba model gemini-flash-lite-latest.
- Game online bisa mem-banned akun yang pakai bot.
- Matikan layanan Aksesibilitas kalau tidak dipakai.
- Versi baru gagal diinstal? Uninstall yang lama dulu.
