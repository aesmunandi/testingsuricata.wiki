## NMAP
Nmap ("Network Mapper") adalah utilitas (lisensi) sumber gratis dan terbuka untuk penemuan jaringan dan audit keamanan. Banyak sistem dan administrator jaringan juga merasa berguna untuk tugas-tugas seperti inventaris jaringan, mengelola jadwal peningkatan layanan, dan memantau waktu aktif host atau layanan. Nmap menggunakan paket IP mentah dengan cara baru untuk menentukan host apa yang tersedia di jaringan, layanan apa (nama aplikasi dan versi) yang ditawarkan host tersebut, sistem operasi apa (dan versi OS) yang mereka jalankan, jenis paket filter / firewall apa sedang digunakan, dan puluhan karakteristik lainnya. Itu dirancang untuk secara cepat memindai jaringan besar, tetapi berfungsi dengan baik terhadap host tunggal. Nmap berjalan pada semua sistem operasi komputer utama, dan paket-paket biner resmi tersedia untuk Linux, Windows, dan Mac OS X. Selain garis perintah klasik yang dapat dieksekusi Nmap, paket Nmap mencakup GUI canggih dan penampil hasil (Zenmap), sebuah transfer data yang fleksibel, pengalihan, dan alat debugging (Ncat), sebuah utilitas untuk membandingkan hasil pemindaian (Ndiff), dan sebuah generasi paket dan alat analisis respons (Nping).

## NMAP Port Scanning
Memindai dalam mode verbose (-v), mengaktifkan deteksi OS, deteksi versi, pemindaian skrip, dan traceroute (-A), dengan deteksi versi (-sV) terhadap IP target (139.180.219.239):

![aes kali2](https://user-images.githubusercontent.com/32896293/73552589-160f7780-447b-11ea-8b88-872ec5b98c1f.jpeg)

Setelah proses nmap selesai di server Suricata, periksa log dengan perintah berikut: `tail -f /var/log/suricata/fast.log`

<img width="708" alt="Screen Shot 2020-01-31 at 22 43 53" src="https://user-images.githubusercontent.com/32896293/73552709-50791480-447b-11ea-8c87-c22f042dd3e6.png">

<img width="709" alt="Screen Shot 2020-01-31 at 22 44 03" src="https://user-images.githubusercontent.com/32896293/73552720-54a53200-447b-11ea-9b56-57ae3ba31efb.png">

